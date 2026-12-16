# Háttérfolyamatok

Az app push-szerver nélkül dolgozik: minden értesítést és widget-frissítést maga a telefon számol ki. Ehhez három eszközt használ: WorkManager feladatokat (periodikus lekérdezés), Android riasztásokat (pontos idejű események) és natív `BroadcastReceiver`-eket. Ez az oldal ezeket mutatja be, és azt is, hol fut a kód külön izolátumban.

{% hint style="warning" %}
A háttérmunka csak Androidon él. A `BackgroundWorker.isSupported` hamis weben, Linuxon és iOS-en, és a legtöbb osztály (`ClassSilence`, `LiveClass`, `NativeCalendarSync`, `HomeWidgets`) ugyanígy kilép, ha nem Androidon fut.
{% endhint %}

## WorkManager: `lib/background_worker.dart`

Három periodikus feladat van, mindegyiknek külön egyedi neve:

| Egyedi név | Feladat azonosító | Mikor fut | Mit csinál |
| --- | --- | --- | --- |
| `nhnk-grade-check` | `hu.bali0531.nhnk.gradecheck` | a beállított időközönként (alap 60 perc) | jegyek, megajánlott jegyek, üzenetek, vizsgafigyelők |
| `nhnk-timetable-sync` | `hu.bali0531.nhnk.timetable` | 15 percenként | órarend frissítése, widgetek és ütemezések |
| `nhnk-outage-watch` | `hu.bali0531.nhnk.outagewatch` | 15 percenként, csak figyelés közben | a Neptun újra elérhető-e |

Az időköz a **Beállítások** oldal **Értesítések** szakaszában, az **Ellenőrzés a háttérben** soron választható. A választható értékek (`BackgroundWorker.intervalSteps`): 15, 30, 60, 120, 180, 360, 720 perc, vagy 0 (kikapcsolva). A 15 perc az Android alsó határa a periodikus munkára, ennél rövidebbet a rendszer úgyis 15-re emel (`register()` is ezt teszi).

### Ki hívja a `sync()`-et

A `BackgroundWorker.sync()` a "hozd összhangba a feladatokat a beállításokkal" hívás. Meghívja a `HomePage` induláskor (`lib/Pages/main_page.dart`), a beállítások kapcsolói, a vizsgaközpont (amikor figyelőt veszel fel), és a `AccountStore.switchTo` is. A logika:

* Az időzített órarend-feladat akkor él, ha be vagy lépve (nem demó, nem csak naptárfájl) **és** vagy az óra-értesítés be van kapcsolva, vagy van elhelyezett widget (`TimetableSync.hasWidgets()`).
* A jegyellenőrző feladat akkor él, ha be vagy lépve, az időköz nagyobb nullánál, és legalább egy ok van rá: jegy-, megajánlottjegy- vagy üzenetértesítés, esetleg aktív vizsgafigyelő.
* Különben `cancelByUniqueName` törli a feladatot.

A feladatok hálózat nélkül nem indulnak (`NetworkType.connected`), a kimaradás ellen exponenciális visszalépés van (`BackoffPolicy.exponential`, 15 perc).

### A közös belépési pont

Mindhárom feladat ugyanabba a függvénybe fut be (`backgroundCallbackDispatcher`, `@pragma('vm:entry-point')`). Ez **külön Dart izolátum**, ahol egyetlen statikus mező sincs feltöltve, ezért az elején újra be kell állítani, amit használ:

```dart
WidgetsFlutterBinding.ensureInitialized();
MailAlertLedger.source = 'bg';
api.InstitutesRequest.isBackgroundIsolate = true;
await installBundledIntermediateCerts();
AppStrings.initialize();
await (await SharedPreferences.getInstance()).reload();
await storage.DataCache.loadData();
```

A `SharedPreferences.reload()` azért kell, mert minden izolátum saját memóriamásolatot tart. Az `isBackgroundIsolate` jelző azt jelzi az `api_coms.dart`-nak, hogy nincs felület, ahol 2FA kódot lehetne bekérni.

### Védőfeltételek (guard-ok)

A feladat a következő esetekben azonnal `true`-val tér vissza, és nem hív hálózatot:

| Feltétel | Miért |
| --- | --- |
| nincs bejelentkezés (`getHasLogin()` hamis) | nincs mit ellenőrizni |
| demó fiók (`getIsDemoAccount()`) | a demónak nincs szervere |
| csak naptárfájl mód (`getHasICSFile()`) | nincs belépés |
| `getCredentialsRejected()` igaz | a Neptun elutasította a jelszót, a háttérből ismételt belépés a fiók felfüggesztéséhez vezethet. Az app bejelentkezést kér a felhasználótól |
| a jegyellenőrzésnél: mindegyik értesítés ki van kapcsolva és nincs vizsgafigyelő | felesleges kérés |
| a leállásfigyelőnél: `NeptunOutageWatchActive` hamis | nem figyelünk |

Ezen felül az `api_coms.dart` munkamenet-megújítása is óvatosabb a háttérben: ELTE esetén, ha nincs tárolt TOTP titok, nem indít belépést, mert 2FA kódot nem tud bekérni, és egy új portál-munkamenet érvénytelenítené azt a kódot, amit éppen gépelsz. A korlátozás (`loginBackoffActive()`) alatt sem lép be.

### Mit ellenőriz az egyes feladat

**Jegyellenőrzés (`nhnk-grade-check`)**, ha a megfelelő kapcsoló be van kapcsolva:

1. **Jegyek**: `MarkbookRequest.getMarkbookSubjects()`, összehasonlítás a mentett jegyekkel (`GradeAlerts.readCachedGrades` / `findNewGrades`), értesítés (`GradeAlerts.notify`), majd cache-írás (`writeCache`). A `findNewGrades` csak olyan tárgyat jelez, amely már ismert volt és a jegye ténylegesen megváltozott, így az első szinkron nem önt el értesítéssel.
2. **Megajánlott jegyek**: `OfferedGrades.checkAndNotify()` a `OfferedGrades/GetOfferedGrades` végpontról. Az első futás némán feltölti a "látott" listát (`seen == null`).
3. **Üzenetek**: az 1. oldal (`MailRequest.getMails(1)`), `MailAlerts.findNewMails` és `MailAlerts.notify`. Az olvasatlan darabszámot a gyors végpont adja (`getUnreadCountFast`), különben a teljes lista.
4. **Vizsgafigyelők**: `ExamWatches.runBackgroundCheck()`, ha az **Értesítések** között a vizsgafigyelő be van kapcsolva és van legalább egy figyelő (`BackgroundWorker.examWatchActive()`).

Ha bármelyik rész kivételt dob, a feladat `false`-t ad, és a WorkManager újrapróbálja a visszalépés szerint.

**Órarend-szinkron (`nhnk-timetable-sync`)**: `TimetableSync.refresh()` lekéri az aktuális és a következő hetet, és csak akkor ír, ha közben nem váltottál fiókot (a munkamenet `Username`, `URL`, `HasLogin` hármasát előtte és utána összeveti). Utána frissíti az óra-emlékeztetőket (`scheduleClasses`), a csendes mód ablakokat, az élő óra adatot, a naptár-szinkront, és a `HomeWidgets.publishAll()` az **Átlagok** és **Közelgő** widgetet. A feladat szándékosan nem kér újrapróbálást: az újrapróbálkozó egyszeri feladat blokkolta a widget frissítés gombját.

**Leállásfigyelő (`nhnk-outage-watch`)**: `NeptunOutageWatch.probeOnce()`. Ha az intézmény szervere 500 alatti státusszal válaszol, értesítést küld ("A Neptun újra elérhető!"), és a feladatot törli.

## Értesítések

A `lib/notifications.dart` (`AppNotifications`) két csatornát használ:

| Csatorna | Azonosító | Használat |
| --- | --- | --- |
| **NHNK Időzített** | `0` | időzített emlékeztetők (`scheduleNotification`, `zonedSchedule`) |
| **NHNK Azonnali** | `1` | azonnali értesítések (`showNotification`, `showMailNotification`) |

Az időzített értesítések `payload`-ja `nhnk:scheduled:<vödör>`, ahol a vödör azonosítja a típust: **0** vizsga, **1** óra, **2** befizetés, **3** időszak, **4** kézi ZH (`ManualExams`). A `cancelScheduledNotifsId(vödör, keep: ...)` így csak az adott típust cseréli le. Az értesítés azonosítója a tartalomból és az időpontból számolt stabil hash (`_stableId`), ezért ugyanaz az emlékeztető nem duplázódik.

Pontos riasztás csak akkor kerül be, ha az Android engedi (`canScheduleExactNotifications()`), különben pontatlan (`inexactAllowWhileIdle`). A pontos riasztás engedélyét (`requestExactAlarms`) a háttérellenőrzés bekapcsolásakor kéri az app, a háttérből sosem, mert az a rendszerbeállításokat nyitná meg (`initializeHeadless()` ezt kerüli).

### Jegyértesítés (`lib/grade_alerts.dart`)

A `GradeAlerts` közös a felület és a háttér között. A korábban értesített `tárgy|jegy` párokat egy naplóban tartja (`GradeAlert_notified_<hash>` és hostfüggetlen `GradeAlertUser_notified_<hash>`), így egy 0-ra és vissza ugráló jegy sem értesít kétszer. A `notify()` egy sorba fűzi a hívásokat (`_notificationQueue`), hogy két párhuzamos hívás ne duplázzon.

### Üzenetértesítés (`lib/mail_alerts.dart`, `lib/mail_alert_ledger.dart`)

Ugyanaz a minta, de itt a duplikáció komoly gond volt: a háttér és az app külön izolátum, és a `SharedPreferences` izolátumonként külön példányban él. Ezért a döntést a `MailAlertLedger` hozza: egy JSON fájl az application support mappában (`mail_alert_ledger.json`), amit atomikusan írunk (`.tmp` + `rename`), és fájlzárral védünk, mert a Dart saját fájlzára csak folyamaton belül működik. A `claim()` csak azokat az azonosítókat engedi bejelenteni, amelyeket még senki sem jelentett. Legfeljebb 2000 azonosítót és 200 naplósort tart, csak rövidített azonosítókat (az első 8 karakter) és darabszámokat naplóz, tárgyat és feladót nem. A napló a fejlesztői oldalon olvasható.

Az értesítésen van egy **Megjelölés olvasottként** gomb (`markMailReadAction`). A háttérben a `onNotificationBackgroundResponse` kezeli: betölti a tárolt munkamenetet, meghívja a `MailRequest.setMailRead()`-et, és frissíti a gyorsítótárat.

### Vizsgafigyelő (`lib/exam_center.dart`)

Két fajta figyelő van (`ExamWatchKind`): `seat` (egy kiírt vizsganap, szól, ha felszabadul hely) és `newDate` (egy tárgyhoz új időpont jelent meg). A figyelők az `ExamWatches_v1` kulcson vannak. Az `ExamWatches.evaluate()` tiszta függvény, ezért tesztelhető. A hely felszabadulását egyszer jelzi, a teli-szabad váltásonként. A `runBackgroundCheck()` félévenként (`termId`) letölti a kiírt és a jelentkezett vizsgákat, és minden félév után ment, hogy egy összeomlás ne ismételjen értesítést. Előtérbeli frissítés után a pillanatképek csendben tovább lépnek (`refreshSnapshots`).

### Leállásfigyelő (`lib/neptun_outage_watch.dart`)

Az `outageNotifier` igaz, ha a közös szállító hálózati hibát jelzett (és van hálózat). A `watchingNotifier` azt jelzi, hogy kérted a visszatérési értesítést. A figyelés alatt előtérben egy 60 másodperces `Timer`, a háttérben a WorkManager feladat próbálgat. A próbacím: az intézmény URL-je a `/MobileService.svc` nélkül, a `/hallgato` végűeknél a `.../api/Account/Authenticate` (`buildProbeUri`).

### Élő óra értesítés

A **Beállítások** oldalon kapcsolható be (a kapcsoló a `getLiveClassNotificationEnabled()`), a natív oldalon él (lásd lent). A Dart oldali `LiveClass` a következő nyolc nap óráit (legfeljebb 80) írja a `LiveClassPayload` kulcsra, a rejtett órák és az óravég-felülírások figyelembevételével, majd megrántja a receivert (`HomeWidget.updateWidget(qualifiedAndroidName: 'hu.bali0531.nhnk.app.LiveClassReceiver')`). Ha mindkét funkció ki van kapcsolva, az órák listája üres marad, hogy ne maradjon felesleges órarend a tárban.

## Kezdőképernyő-widgetek

Három widget van. A Dart az adatot a `home_widget` csomaggal JSON-ként teszi a közös `SharedPreferences`-be, a natív `AppWidgetProvider` onnan olvassa.

| Widget | Dart oldal | Natív oldal | Kulcs |
| --- | --- | --- | --- |
| Mai órák | `TimetableSync.publish()` | `TodayWidgetProvider.java` | `calendar_snapshot` |
| **Átlagok** | `HomeWidgets.publishAverages()` | `AveragesWidgetProvider.java` | `averages_snapshot` |
| **Közelgő** | `HomeWidgets.publishUpcoming()` | `UpcomingWidgetProvider.java` | `upcoming_snapshot` |

Néhány szabály, ami mindhárom widgetre igaz:

* **A fiókhoz kötött pillanatkép.** Minden JSON-ban benne van az `account` és az `institution`. A natív oldal (`WidgetSupport.snapshot`) elveti azt a pillanatképet, ami másik fiókhoz vagy intézményhez tartozik, és "Jelentkezz be az appban." szöveget mutat.
* **Nincs hálózat a kiadásnál.** A `HomeWidgets.publish*` csak a gyorsítótárat olvassa, ezért a háttérben is biztonságos. Ha nincs elhelyezett widget (`HomeWidget.getInstalledWidgets()`), nem csinál semmit.
* **A szöveg nyelve** a pillanatképben utazik (`language`), így a widget az app nyelvét követi, nem a rendszerét.
* **Visszaszámlálás natívan.** A **Közelgő** widget a `countdown` szöveget a Java oldalon újraszámolja (`UpcomingWidgetProvider.countdown`), hogy az app megnyitása nélkül is naprakész legyen. A Dart `HomeWidgets.countdownText` ugyanazt a szabályt követi, a kettőt együtt kell tartani.
* **Frissítés gomb és első elhelyezés.** A `WidgetSupport.requestRefresh()` a `HomeWidgetBackgroundIntent`-en át az `nhnk://refresh` címet hívja, ezt a Dart oldalon az `onWidgetRefresh` (`lib/background_worker.dart`) fogja meg. Ez `BackgroundWorker.sync()`-et és `refreshTimetable()`-t futtat. A `refreshTimetable` egyszeri feladatot regisztrál `ExistingWorkPolicy.keep` szabállyal, így a gyors egymás utáni koppintások egy futást osztanak.
* **Újraindítás, időváltozás.** A providerek a `BOOT_COMPLETED`, `MY_PACKAGE_REPLACED`, `TIME_SET` és `TIMEZONE_CHANGED` eseményekre újrarajzolják magukat (`WidgetSupport.shouldRefresh`).
* **Határváltás.** A `TodayWidgetProvider` riasztást állít a következő óra határára (`BOUNDARY` akció, pontos riasztás, ha az Android engedi), hogy az óra végén a widget magától frissüljön.

Kijelentkezéskor a `DataCache.fullCleanReset()` az `_clearWidget()` hívással nullázza az összes widget adatát, a `HomeWidgets.clear()` pedig újrarajzoltatja őket a bejelentkezés-kérő állapottal.

### A `HiddenClasses` és a widget

Az elrejtett órák a widgetről is eltűnnek (`HiddenClasses.forWidget`), kivéve ha az **Elrejtett órák** oldalon bekapcsoltad, hogy a widget mutassa őket (`HiddenClasses.showInWidget`). Az elrejtés változása a `HiddenClasses.onChanged` visszahíváson át `TimetableSync.reapply()`-t futtat, ami hálózat nélkül újraépíti a widgetet, az emlékeztetőket, a csendes módot, az élő órát és a naptárat.

## Csendes mód órák alatt

Három réteg dolgozik együtt.

{% stepper %}
{% step %}
### Dart: ablakok kiszámítása (`lib/class_silence.dart`)

A `ClassSilence.computeWindows()` az órákból összefüggő ablakokat készít: kihagyja a feladatokat és az elrejtett órákat, a saját óravéget használja (`ClassEndOverrides.effectiveEndMs`), legfeljebb 14 napra előre néz, és összevonja azokat az órákat, amelyek között legfeljebb egy perc a szünet. Legfeljebb 40 ablakot ad. A `sync()` a `hu.bali0531.nhnk/class_silence` csatornán a `scheduleWindows` hívással adja át a natív oldalnak, a mód (`vibrate` vagy `dnd`) a `DataCache.getClassSilenceMode()`.
{% endstep %}
{% step %}
### Java: riasztások (`ClassSilenceReceiver.java`)

A `scheduleWindows` minden ablakhoz két riasztást állít: `CLASS_SILENCE_START` és `CLASS_SILENCE_END`, pontosat, ha a rendszer engedi (`setExactAndAllowWhileIdle`), különben `setAndAllowWhileIdle`-t. Az ablakokat a `windows_json` kulcson is elmenti a saját `nhnk_class_silence` beállításfájljába.
{% endstep %}
{% step %}
### Java: bekapcsolás és visszaállítás

A START előtt a receiver elmenti az előző csengetési módot és megszakítási szűrőt (`prev_ringer_mode`, `prev_interruption_filter`), majd rezgőre vált, vagy ha a mód `dnd` és megvan a Ne zavarjanak hozzáférés (`isNotificationPolicyAccessGranted`), a `INTERRUPTION_FILTER_PRIORITY`-t állítja. Az END visszaállítja az elmentetteket (`restorePrevious`).
{% endstep %}
{% endstepper %}

Néhány döntés, amit érdemes ismerni:

* **Újraindítás után újraállítás.** A riasztások nem élik túl a telefon újraindítását. A manifestben a `ClassSilenceReceiver` a `BOOT_COMPLETED`, `MY_PACKAGE_REPLACED`, `TIME_SET` és `TIMEZONE_CHANGED` eseményre feliratkozik, és a `rearmFromSaved()` az elmentett ablakokból újra beállítja őket. Nélküle egy óra közbeni újraindítás a telefont örökre rezgőn hagyná.
* **Óránként egyszer silence.** Minden órarend-frissítés újra szinkronizál. A `silenced_window_start` és `silenced_window_mode` kulcsok miatt az app egy órán belül csak egyszer némít, tehát ha közben visszahangosítod a telefont, a következő frissítés nem némítja újra. A módváltás az óra közben is érvényesül.
* **Időváltozásnál nem némít újra.** Az óraállításból vagy újraindításból jövő újraállítás (`applyIfActive` hamis) csak akkor némít, ha a telefon éppen nincs elnémítva.
* **Kijelentkezéskor visszaállít.** A `ClassSilence.cancelAll(restoreIfActive: true)` a `AccountStore._stopAccountServices()` része.
* **Csempe.** A `NextClassTileService` Quick Settings csempe koppintásra, ha a csendes mód be van kapcsolva, kapcsolja a némítást, különben megnyitja az appot.

A **Ne zavarjanak (DND)** módhoz az appnak hozzáférés kell a rendszerbeállításokban (`ClassSilence.hasPolicyAccess()` / `openPolicyAccessSettings()`). Ha nincs meg, a Java oldal rezgésre vált helyette (`applySilence`).

## Élő óra értesítés és csempe (natív oldal)

A `LiveClassManager.java` nem pollol. A folyamat:

1. A Dart a `LiveClassPayload` JSON-t írja (`v`, `writtenAt`, `language`, `account`, `institution`, `notification`, `tile`, `leadMinutes`, `classes`).
2. A `LiveClassReceiver` a `APPWIDGET_UPDATE`, a `LIVE_CLASS_REFRESH` akció, a `BOOT_COMPLETED`, `MY_PACKAGE_REPLACED`, `TIME_SET` és `TIMEZONE_CHANGED` eseményekre `LiveClassManager.refresh()`-t hív. A Dart ezt a `home_widget` `updateWidget` hívásán át éri el, mert az a Workmanager izolátumból is működik (egy `MainActivity` csatorna nem).
3. A `refresh()` beolvassa az állapotot (fiók- és intézményellenőrzéssel), be- vagy kikapcsolja a csempét (`setTileEnabled`), és a következő határra (óra előtt 10 perc, kezdés, vég) pontos riasztást állít. Óra közben 15 percenként egy pontatlan riasztás frissíti a folyamatjelzőt.
4. Az értesítés a kezdés előtt 10 perccel jelenik meg, visszaszámláló kronométerrel, a következő óra sorával ("Következő:" / "Next:") ugyanazon a napon. Android 16-on a `POST_PROMOTED_NOTIFICATIONS` jogosultsággal Live Update-ként is megjelenhet.

A Dart oldali `LiveClass.current`, `upcoming` és `nextSameDay` ugyanazt a logikát tükrözi, mint a Java megfelelői, ezeket együtt kell módosítani.

## Natív naptár-szinkron

A **Beállítások** oldalon az **Automatikus Android naptár szinkron** kapcsoló egy dedikált, helyi "NHNK Órarend" naptárat tart fenn az Android `CalendarProvider`-ében. Ehhez `READ_CALENDAR` és `WRITE_CALENDAR` jogosultság kell, amit a kapcsoló bekapcsolásakor kér az app (`NativeCalendarSync.requestPermission`).

Az eljárás idempotens, ezért nem duplázódnak az események:

* A Dart oldal (`lib/native_calendar_sync.dart`) minden órához stabil **szinkronkulcsot** készít: `nhnk:inst:<classInstanceId>`, ha van ilyen, különben a típus, cím és kezdés SHA-256 hash-éből `nhnk:slot:<hash>`.
* Mellé tartalom-hash-t számol (cím, hely, leírás, kezdés, vég), ezt a Java oldal az eseményen tárolja.
* A `planReconcile()` a meglévő és a kívánt eseményeket összeveti: új kulcsra beszúrás, azonos kulcsú, de eltérő hash-ű eseményre módosítás, a változatlanra semmi, a többszörös vagy kulcs nélküli sorokra törlés. A törlés csak az ablakon belül történik, a lefedett hetek hétfőtől a következő hétfőig. Így az elmaradt első vagy utolsó óra eseménye sem marad ott.
* A tényleges műveletet a `CalendarSyncManager.java` végzi `syncEvents` csatornahívásra, sync adapterként, `ACCOUNT_TYPE_LOCAL` fiókkal. A kulcs a `SYNC_DATA1`, a hash a `SYNC_DATA2` mezőben van.
* Kijelentkezéskor a `NativeCalendarSync.clear()` törli a naptárat.

Az elrejtett órák és az óravég-felülírások itt is érvényesek.

## ICS export és import

Az `.ics` kétféle irányban fordul elő, ne keverd össze őket.

| Irány | Kód | Mit csinál |
| --- | --- | --- |
| Export a telefonod felé | `IcsExportHelper` (`lib/local_file_actions.dart`) | A **Órarend exportálása** gomb `NHNK-orarend.ics` fájlt ír az ideiglenes mappába (RFC 5545 sortöréssel, `UID:nhnk-<kezdés>-<index>@nhnk.bali0531.hu`), és megnyitja a naptáralkalmazásoddal. A fájl írásához nem kell naptár-jogosultság |
| Import | `IcsImportHelper`, `ICSCalendar` | Csak naptárfájl mód: egy `.ics` fájlt választasz, az `OfflineUserCalendar.ics` néven az app tárhelyére kerül, és az `ICSStreamConverter` folyamszerűen olvassa. Ilyenkor nincs belépés (`HasIcsUpload`). Jelenleg egyetlen képernyő sem hívja az `IcsImportHelper.onCalendarUploadAction` metódust, ezért a felhasználó nem éri el ezt a módot |
| Neptun naptárlink | `CalendarRequest._fetchIcsFallback()` | Ha a Neptun JSON végpontja üres hetet ad, az app a személyes iCal exportlinkből (`Calendar/GetLinksForCalendarExport`) pótol. A link önmagában hitelesít, ezért a biztonságos tárban van, és sosem kerül naplóba. A fallback eredményét 6 óráig tartja memóriában |

{% hint style="info" %}
A `IcsExportHelper` kódkommentje szerint szándékosan nem használ eszköznaptár-pluginokat, hogy az app ne kérjen naptárjogosultságot. Azóta a natív naptár-szinkron miatt a manifest már tartalmazza a `READ_CALENDAR` és `WRITE_CALENDAR` jogosultságot, de az export útvonal ettől még jogosultság nélkül fut.
{% endhint %}

## Teljesítmény és akkumulátor

A gyártók (Xiaomi, Huawei, Honor, Samsung, OnePlus, Oppo, Vivo, Asus) saját háttérfolyamat-korlátozói miatt a háttérmunka megbízhatatlan lehet. A `PowerSettings` (`lib/power_settings.dart`) a `hu.bali0531.nhnk/power` csatornán négy dolgot tud: kiderít, hogy az app ki van-e véve az akkumulátor-optimalizálásból, megnyitja a rendszer beállítását, jelzi, hogy a gyártónak van-e külön "védett appok" képernyője, és megnyitja azt. A `MainActivity.OEM_SCREENS` táblája adja a gyártó csomagneveit, a manifest `<queries>` blokkjának ugyanezeket kell tartalmaznia, különben az Android 11+ csomaglátási szabálya elrejti őket. Ezek a **Beállítások** oldalon az **Akkumulátor-korlátozás** és a **Gyártói háttérkorlátozás** soron jelennek meg.

{% hint style="warning" %}
A **Ellenőrzés a háttérben** beállítás leírása szerint a feladat alacsony töltöttségnél kimarad, a `register()` viszont `requiresBatteryNotLow: false` értékkel regisztrálja. Jelenleg tehát alacsony töltöttségnél is lefut, a szöveg és a kód közül az egyiket igazítani kell.
{% endhint %}
