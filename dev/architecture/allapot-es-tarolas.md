# Állapot és tárolás

Az app nem használ állapotkezelő keretrendszert a perzisztens adatokhoz. Az állapot két helyen él: a memóriában (statikus mezők a `DataCache` osztályban), és a lemezen két tárban. A felületi állapotot a `StatefulWidget`-ek tartják, egyedül a téma megy `provider`-en keresztül (`ThemeNotifier`).

## Két tár, két szabály

| Tár | Mi kerül bele | Hol van a kódban |
| --- | --- | --- |
| `flutter_secure_storage` (Android KeyStore) | jelszó, tokenek, sütik, `.ics` exportlink, TOTP titok, mentett fiókok | `DataCache` titkos getterei és setterei, `lib/storage.dart` |
| `shared_preferences` | beállítások, gyorsítótár, jelzők, a felhasználónév és az intézmény URL-je | `DataCache` + `Pref` osztályok, `lib/prefs.dart` |

A szabály egyszerű: **ami hitelesít, az a biztonságos tárba megy, minden más a `SharedPreferences`-be.** A felhasználónév és az intézmény URL-je nem titok, ezért a `SharedPreferences`-ben van (`Username`, `URL`, `URL_Fallbacks`). A `SharedPreferences` kulcsait a `KeyPolicy` (`lib/dev/dev_diagnostics.dart`) osztályozza, mielőtt a fejlesztői oldal megmutatná őket.

### A titkos kulcsok

A biztonságos tárban ezek a kulcsok vannak (`lib/storage.dart`):

| Kulcs | Tartalom | Getter / setter |
| --- | --- | --- |
| `neptun_password` | jelszó | `DataCache.getPassword()` / `setPassword()` |
| `neptun_jwt_token` | access token | `getAccessToken()` / `setAccessToken()` |
| `neptun_refresh_token` | refresh token | `getRefreshToken()` / `setRefreshToken()` |
| `neptun_session_cookie` | `name=value` süti a `GetNewTokens` híváshoz | `getSessionCookie()` / `setSessionCookie()` |
| `neptun_ics_url` | a személyes naptár-exportlink (önmagában hitelesít) | `getIcsExportUrl()` / `setIcsExportUrl()` |
| `neptun_totp_secret` | a 2FA titkos kulcs | `getTotpSecret()` / `setTotpSecret()` |
| `devicecookie_<NEPTUNKÓD>` | a "megbízható eszköz" süti | `getDeviceCookie(username)` / `setDeviceCookie()` |
| `nhnk_saved_accounts_v1` | a többi mentett fiók JSON-ban | `AccountStore` (`lib/accounts.dart`) |

A titkos getterek `async` függvények, és `await secureValues()`-ra várnak. Ez azért kell, mert a KeyStore első olvasása lassú (a kódkommentár szerint az indulás 251 ms-ából 128 ms volt). Ezért az indulás nem várja meg: a `main()` már elindítja a `DataCache.prewarmSecureStorage()` hívással, az órarend pedig a titok nélkül is kirajzolható a `SharedPreferences` gyorsítótárból.

```dart
static Future<String?> getPassword() async {
  await secureValues();
  return _instance._password;
}
```

A nem titkos adatok **szinkron** getterek, azonnal a memóriából válaszolnak (például `DataCache.getUsername()`, `getHasLogin()`).

{% hint style="info" %}
A TOTP titkot a felület sosem olvassa vissza a build metódusban. A `DataCache.hasTotpSecret()` egy külön `SECURE_HasTotpSecret` jelzőt ad vissza, így egy widgetnek nem kell KeyStore-olvasás ahhoz, hogy tudja, van-e tárolt kulcs.
{% endhint %}

### Sérült tár és migráció

A `_loadSecure()` és a Java oldali `MainActivity` együtt kezeli a régi és a sérült tárat:

* A `flutter_secure_storage` v9 még `RSA/ECB/PKCS1Padding` + `AES/CBC` titkosítást használt, a v11 `RSA-OAEP` + `AES-GCM`-et. A `_migrateLegacyV9SecureStorage()` a `readLegacySecureStorage` csatornahívással kérdezi el a régi bejegyzéseket, újra titkosítja őket, majd a `clearLegacySecureStorage` törli a régi kulcsot.
* Ha a `readAll()` kivételt dob (egyetlen visszafejthetetlen bejegyzés is elég), a `_readAllSecure()` kulcsonként újra próbálja. Ha ekkor sem kapott semmit, meghívja a `hardResetSecureStorage` csatornahívást.
* A `DataCache.isSessionCorrupted()` akkor igaz, ha a `SharedPreferences` szerint be vagy lépve, de a felhasználónév, az URL vagy a jelszó hiányzik. Ilyenkor a főoldal felajánl egy tiszta újrakezdést (`InstitutesRequest.onCorruptedSessionDetected`).
* A régebbi, sima `Password` és `AccessToken` kulcsokat (még a biztonságos tár bevezetése előttről) a `_loadSecure()` átmásolja a KeyStore-ba, és törli a `SharedPreferences`-ből.

## A `Pref` osztályok

A beállítások típusos objektumok. Mindegyik tudja a kulcsát, az alapértékét, az aktuális értékét, és azt, hogy kijelentkezéskor megmarad-e. Ezt a mintát a `lib/prefs.dart` adja, a lista a `DataCache` privát `_Prefs` osztályában van.

```dart
abstract class Pref<T> {
  Pref(this.key, this.fallback, {this.keepOnLogout = false}) : _value = fallback;
  final String key;
  final T fallback;
  final bool keepOnLogout;
  T get value => _value;
  Future<void> set(T value) async { /* memória + SharedPreferences */ }
  Future<void> afterClear() async {
    if (keepOnLogout) { await set(_value); } else { _value = fallback; }
  }
}
```

| Osztály | Tárolás | Megjegyzés |
| --- | --- | --- |
| `FlagPref` | `int` (0 vagy 1) | A régi formátum, a `setInt(int?)` setter az örökölt hívásokhoz kell |
| `BoolPref` | `bool` | Az újabb kulcsok (`CALENDAR_Display*`, `THEME_LiquidGlass`) |
| `IntPref` | `int` | pl. `SETTING_BackgroundGradeCheckMinutes` |
| `DoublePref` | `double` | `FontScale`, egész számból is olvas |
| `StringPref` | `String` | pl. `THEME_AppTheme`, `SETTING_ClassReminderMinutes` (`"10,0"`) |
| `StringListPref` | `List<String>` | Növelhető lista, hibás tartalomnál üres |

Ha a tárolt érték típusa nem egyezik, a `read()` az alapértéket adja vissza. Új beállítás felvétele négy lépés a `lib/storage.dart` fájlban:

{% stepper %}
{% step %}
### Vedd fel a mezőt a `_Prefs` osztályba

Válaszd a megfelelő `Pref` típust, adj kulcsot és alapértéket. Ha a beállítás az eszközé és nem a fiókodé, add meg a `keepOnLogout: true` paramétert.
{% endstep %}
{% step %}
### Add hozzá az `all` listához

A `_Prefs.all` listán megy végig a `_loadData()` (betöltés), a `_localWipe()` (törlés) és minden más. Ami kimarad belőle, azt nem tölti be az app.
{% endstep %}
{% step %}
### Írj getter/setter párt a `DataCache`-be

Például `static bool getExamSeatWatch() => _p.examSeatWatch.value;`.
{% endstep %}
{% step %}
### Ha mentésbe is kell, vedd fel a `LocalBackupService` listájába

A `.nhnk` visszaállítás csak engedélyezett kulcsokat ír vissza (lásd `biztonsag.md`).
{% endstep %}
{% endstepper %}

### Fiókadat vagy eszközbeállítás

A `keepOnLogout` jelzi, hogy egy érték a bejelentkezett fiókhoz vagy az eszközhöz tartozik.

* **Fiókadat** (kijelentkezéskor elfelejtjük): `IsModernApi`, `HasLogin`, `IsDemoAccount`, a `HasCached*` jelzők, `FirstWeekOfSemesterEpoch`, `FinancialStatus`, `ICS_FileLocation`, `ICS_HasIcsUpload`, `NativeCalendarLastSyncAt`, `CredentialsRejected`, `LoginBackoffUntil`, `DegreeCreditTarget`, `DegreeCreditTargetServer`.
* **Eszközbeállítás** (megmarad): minden `SETTING_*` (értesítések, háttérellenőrzés, csendes mód, biometrikus zár stb.), a `CALENDAR_Display*`, a `CONFIG_*`, a letöltött nyelvek és témák, a `THEME_AppTheme`, a `THEME_LiquidGlass` és a `FontScale`.

A `getHasAcceptedTerms()`/`HasAcceptedTerms` fiókadat, de az `AccountStore` a váltáskor visszaállítja (`setHasAcceptedTerms(1)`), hogy a váltás ne dobjon vissza az onboardingra.

### Fontos jelzők a hitelesítéshez

| Jelző | Jelentés |
| --- | --- |
| `CredentialsRejected` | A Neptun elutasította a jelszót. Az automatikus belépések leállnak, amíg be nem írsz új jelszót (`InstitutesRequest.retryWithNewPassword`). Egy elutasított jelszó ismétlése a fiók felfüggesztéséhez vezethet |
| `LoginBackoffUntil` | A Neptun korlátoz (captcha, túl sok próbálkozás). `loginBackoffActive()` addig igaz, amíg ez az időpont el nem telik. A munkamenet-megújítás 45 percet vár (`startLoginBackoff(Duration(minutes: 45))`) |
| `IsDemoAccount` | A `DEMO` / `DEMO` fiók. Ilyenkor nincs hálózati hívás, az `api_coms.dart` fixture-öket ad |
| `ICS_HasIcsUpload` | Csak naptárfájl mód: nincs belépés, az órarend egy importált `.ics` fájlból jön |

## Fiókok: `accounts.dart`

Egy telefonon több Neptun-fiók is lehet, de **egyszerre csak egy aktív**. A többi "parkol".

```mermaid
flowchart LR
    A[Aktív fiók] -->|_parkCurrent| B[(biztonságos tár: nhnk_saved_accounts_v1)]
    A -->|saját adatok JSON| C[(documents/accounts/&lt;id&gt;.json)]
    B -->|switchTo| D[_clearActive: fullCleanReset]
    D --> E[identity: felhasználó, jelszó, URL]
    E --> F[applyBackup: beállítások és a fiók adatai]
```

A főbb típusok:

* `SavedAccount`: felhasználónév, jelszó, intézmény URL, tartalék URL-ek, `isModernApi`, opcionálisan TOTP titok, access/refresh token, munkamenet- és eszközsüti. Az `id` a `NEPTUNKÓD@host` alak. A `sameAs()` ugyanannak a hallgatónak tekinti azt is, akinek a szervere közben átváltott másik node-ra (`ws01` helyett `ws03`), ezért nem keletkezik kétszer ugyanaz a fiók. Az egyetemek, amelyek egy hoston osztoznak, az útvonalrész alapján különböznek (`host.sdakft.hu/bhfhw` és `/gfehw`).
* `AccountStore.current()`: az aktív belépést adja vissza `SavedAccount`-ként, vagy `null`-t, ha nincs mit parkoltatni (demó, naptárfájl, sérült állapot).
* `AccountStore.others()`: a nem aktív mentett fiókok.
* `AccountStore.switchTo(target)`: parkolja az aktívat, törli az állapotot, visszaállítja a célt.
* `AccountStore.prepareForNewAccount()`: parkol és kijelentkeztet, hogy új fiókkal léphess be.
* `AccountStore.logoutActiveKeepOthers()`: csak az aktív fiókot törli.
* `AccountStore.forget(account)`: egy mentett fiókot és az adatfájlját távolítja el.
* `AccountStore.logoutEverything()`: a teljes kijelentkezés.

A fiók saját adatait (kézi ZH-k, elrejtett órák, óravég-felülírások) a `LocalBackupService.collectCurrentData()` gyűjti össze, és a `documents/accounts/<id>.json` fájlba kerül. A fényképek útvonala marad, a tartalmuk nem másolódik be. A beállítások megosztottak a fiókok között, kivéve a `DegreeCreditTarget` kulcsot, amely a hallgatóhoz tartozik (`_accountPreferences`).

{% hint style="warning" %}
Az `AccountStore` műveletei a `withSessionsPaused()` burkolóban futnak (`lib/API/api_coms.dart`). Ez megvárja a folyamatban lévő munkamenet-megújítást és szerverváltást, és amíg a váltás tart, nem enged újat indítani. Enélkül egy késő 401 válasz az előző fiók munkamenetét írná a következő fiók alá.
{% endhint %}

### Kijelentkezés és `fullCleanReset`

A `logoutEverything()` ezt teszi (`lib/accounts.dart`):

1. `_stopAccountServices()`: törli az ütemezett értesítéseket (`AppNotifications.cancelScheduledNotifs`), leállítja a háttérfeladatokat (`BackgroundWorker.cancel`), a csendes módot visszaállítja (`ClassSilence.cancelAll(restoreIfActive: true)`), kiüríti a naptár-szinkront (`NativeCalendarSync.clear`), leállítja a leállásfigyelőt, érvényteleníti a képzések gyorsítótárát, és törli a hálózati naplót (`NetTrace.clear`).
2. `deleteAllData()`: törli a `documents/accounts/` mappát.
3. `DataCache.fullCleanReset()`: ez a "nukleáris" törlés.

A `fullCleanReset()` lépései:

* növeli az `_accountGeneration` számlálót,
* törli az importált `.ics` fájlt,
* Androidon meghívja a `hardResetSecureStorage` csatornát, majd `deleteAll()`-t a biztonságos táron,
* nullázza a memóriabeli titkokat,
* törli a `MailAlertLedger` fájlt,
* `prefs.clear()` és `reload()`,
* a `_localWipe()` a `Pref`-eket a `keepOnLogout` szerint visszaállítja,
* leveszi a widgeteket és a Live Class adatot (`_clearWidget()`).

### `accountGeneration`

A `DataCache.accountGeneration` egy szám, amely minden törléssel (kijelentkezés, fiókváltás) nő. A hosszú, aszinkron munka az elején megjegyzi, és az eredmény mentése előtt összeveti. Ha közben megváltozott, eldobja az eredményt, így egy késve érkező válasz nem kerülhet a következő fiókba. A `HomePage` ezt `_accountChanged` néven használja a lekérések után.

A `CalendarRequest.sessionGeneration` ettől független: minden új munkamenet (belépés, token frissítés, képzésváltás) növeli, mert a Neptun minden belépéskor új `studentTrainingId`-t ad.

## Gyorsítótár és offline mód

Az app "gyorsítótár először" elven működik. A `HomePage` minden tabnál ellenőrzi a `HasCached*` jelzőt és a kor időbélyeget. Ha a gyorsítótár friss, abból tölt be. Ha nincs hálózat és nincs gyorsítótár sem, nem csinál semmit. Különben lekéri a Neptuntól, és elmenti.

| Adat | `SharedPreferences` kulcsok | Frissesség |
| --- | --- | --- |
| Órarend (aktuális hét) | `CachedCalendar_<i>`, `CachedCalendarLength`, `CalendarCacheTime`, `CalendarCacheWrittenAt` | 24 óra, csak az aktuális hétre |
| Órarend (két hét, háttérnek) | `BackgroundCalendarEntries` | a háttérfrissítés írja |
| Közelgő | `UpcomingCacheEntries`, `UpcomingCacheTime` | 3 óra a fejlesztői oldal szerint |
| Jegyek | `CachedMarkbook_<i>`, `CachedMarkbookLength`, `MarkbookCacheTime` | 24 óra |
| Félévek | `TermCache_<id>`, `TermCacheTime_<id>`, `TermHistoryIds`, `TermHistoryNames` | 30 nap (`_termCacheTtlMs`), az utolsó félévet nem veszi a gyorsítótárból |
| Befizetések | `CachedPayments_<i>`, `CachedPaymentsLength`, `PaymentsCacheTime`, `CachedScholarshipsJson`, `CachedItemsToPayJson` | 24 óra, az idővonal forrásai 6 óra |
| Időszakok | `CachedPeriods_<i>`, `CachedPeriodsLength`, `PeriodsCacheTime` | 24 óra |
| Üzenetek | `CachedMails_<i>`, `CachedMailsLength`, `CachedMailsUnread`, `CachedMailsTotal`, `MailCacheTime` | 24 óra, olvasatlan-szám egyeztetéssel |
| Óra részletei | `room_<classInstanceId>`, `roomAt_*`, `teacher_*`, `task_sub_*`, `task_type_*`, `task_res_*` | tartós |
| Vizsgaközpont | `ExamCenterCache_v1`, `ExamWatches_v1` | hálózati hiba esetén a mentett példány |
| Megajánlott jegyek | `OfferedGrades_cache`, `OfferedGrades_seen` | a háttérellenőrzés frissíti |
| Képesség-gyorsítótár | `ModernSupport_<útvonal>` | tartós, `ModernApi.forgetCapabilities()` törli |

A tabok listái a cache-ből a `fillWithExisting()` metódussal épülnek vissza, amit a modellek (`CalendarEntry`, `Subject`, `MailEntry` stb.) kínálnak a `toString()` ellenpárjaként. Ha a lekérés hibázik, a "régi még mindig jobb, mint az üres" elv érvényesül: a `getMarkbookSubjects` hibájánál a már elmentett lista látszik tovább.

Az órarendnél a mentés mellékhatásokkal jár: a `TimetableSync.writeCurrentWeek()` ugyanabból az adatból frissíti a widgetet, az értesítéseket, a csendes mód ablakokat, a Live Class adatot és a naptár-szinkront.

### Online állapot

A `DataCache.getHasNetwork()` a `connectivity_plus` alapján dönt (`_loadData()` iratkozik fel a változásra). Offline állapotban a tabok a mentett adatot mutatják, és az **OfflineBanner** (`lib/Misc/offline_notice.dart`) jelzi, mikor frissült utoljára ("az imént frissítve", "3 órája frissítve"). Ugyanez a sáv jelenik meg Neptun-leállásnál is (`NeptunOutageWatch.isServerOutage`), és itt kapcsolhatod be a visszatérési értesítést.

A leállást a közös szállító jelzi: egy sikeres válasz `NeptunOutageWatch.reportSuccess()`, egy hálózati hiba (amikor van hálózat) `reportOutage()`. A demó és a naptárfájl mód kimarad belőle.

### Szerver-átváltás (failover)

Ha egy hívás időtúllép, vagy a válasz 502, 503 vagy 504, az `InstituteFailover.trySwitch()` megpróbál átváltani egy tartalék node-ra. A tartalék URL-ek az `URL_Fallbacks` kulcsban vannak (`DataCache.getInstituteFallbackUrls()`), és az intézménylista `Fallbacks` tömbjéből jönnek. Csak olyan node-ra vált, amelyik egy 6 másodperces `GET /api/Account/Authenticate` próbára JSON-nal (nem HTML-lel) válaszol, és ott újra belép a mentett adatokkal, mert a tokenek hostonként érvényesek. Nem vált, ha a jelszót elutasították, ha a belépés korlátozott, vagy ha egy fiókváltás zajlik.

## Fájlalapú tárolás

Néhány adat nem a `SharedPreferences`-be kerül:

| Fájl | Mi ez |
| --- | --- |
| `documents/accounts/<id>.json` | A parkoló fiókok saját adatai |
| `OfflineUserCalendar.ics` az app tárhelyén | Az importált naptár (`IcsImportHelper.ICSFILENAME`). Az app tárhelyén van, nem a gyorsítótár mappában, mert az Android "Gyorsítótár törlése" kiürítené |
| `mail_alert_ledger.json` (+ `.lock`) az application support mappában | A már bejelentett üzenetek naplója (`MailAlertLedger`), lásd `hatterfolyamatok.md` |
| `exams/` a documents alatt | A kézi ZH-k csatolt fényképei |
| a "Mi újdonság?" médiagyorsítótára | `WhatsNewService.mediaFile`, legfeljebb 40 MB |

A kézi ZH-k (`ManualExams_v1`), az óravég-felülírások (`ClassEndOverrides_v1`), az oktatói névjegyzék (`TeachersDirectory_v1`) és az elrejtett órák (`HiddenClasses_<hash>` és hostfüggetlen `HiddenClassesUser_<hash>`) JSON-ként a `SharedPreferences`-ben vannak. A hostfüggetlen kulcs azért kell, hogy a szerverváltás ne törölje a felhasználó elrejtett óráit. Ugyanezt a kettős kulcsot használja a jegy- és üzenetértesítés is (`GradeAlertUser_notified_*`, `MailAlertUser_*`).

## Mentés és visszaállítás

A `LocalBackupService` (`lib/local_backup.dart`) a beállításokat, a kézi ZH-kat, az óravég-felülírásokat, az elrejtett órákat és a letöltött témákat menti `.nhnk` fájlba. Jelszó, token és TOTP titok sosem kerül bele. A visszaállítás engedélyezőlistából dolgozik, részletek a `biztonsag.md` fájlban. A fiókváltás ugyanezt a szerializálást használja, ezért a mentés formátuma a fiókok adatformátuma is (`LocalBackupPayload.schemaVersion`, jelenleg 1).
