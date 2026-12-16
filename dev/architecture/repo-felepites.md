# Repó felépítése

Ez az oldal végigvezet a repón: először a gyökérmappán, aztán a `lib/` minden almappáján és modulján, végül az Android natív részen. Ha egy funkció kódját keresed, itt valószínűleg megtalálod, melyik fájlban lakik.

{% hint style="info" %}
A repó mérete miatt a leírás fájlonként egy-két mondat. A részletes viselkedést mindig a fájl elején lévő `///` megjegyzések magyarázzák, ezeket érdemes elolvasni, mielőtt módosítasz valamit.
{% endhint %}

## Gyökérmappa

| Útvonal | Mire való |
| --- | --- |
| `lib/` | A Flutter alkalmazás Dart kódja. Lásd lent |
| `android/` | Az Android projekt: Gradle, manifest, a natív Java osztályok, widget layoutok |
| `web/` | A Flutter web runner (`index.html`, `manifest.json`, ikonok). Ebből készül a demó |
| `linux/` | A Flutter Linux runner (CMake, `my_application.cc`) |
| `test/` | Egységtesztek, kb. 65 fájl (`flutter test`) |
| `tool/` | Segédszkriptek: `gen_strings.dart`, `subset_emoji_font.sh`, `build_web_demo.sh`, `list_emoji.py`, `contrast_check.py`, `sample_pixels.py`, `json_shape.py`, `totp_check.dart`, `week_window_check.dart`, valamint a teljes emoji font (`noto_color_emoji_full.ttf`) |
| `assets/` | `nhnk_logo.png`, a szűkített `noto_color_emoji.ttf`, a font licence (`OFL-NotoColorEmoji.txt`), `certs/sectigo_ov_r36.pem` |
| `whats-new/` | A "Mi újdonság?" tartalom JSON fájljai és médiái. Az app a `main` ágról tölti le |
| `Themes/` | A letölthető témák: `supportedThemes.json` (lista) és `ThemeExtentions/*.json` (E-Ink, Forest, Gum, Blu) |
| `Languages/` | A letölthető nyelvi csomagok listája (`supportedLanguages.json`) és az angol csomag (`applanguage_english.json`). A lista most üres (`"languagesMap": []`) |
| `API-DOCS/` | A Neptun REST API megfigyelt végpontjai: `endpoints.md`, `schemas.md`, `discovery.md`, `elte-auth.md`. Csak anonimizált adat kerülhet bele |
| `universityNameUrlPairs.json` | Az intézménylista. Az app futásidőben tölti le a `main` ágról |
| `appMinimumAllowedVersion.json` | Minimális engedélyezett build szám. A `Generic.getAppUpdateHelper()` olvasná, de jelenleg nem hívja senki, ezért nincs hatása |
| `ios-app/` | A külön iOS kliens (Expo / React Native). **Csak olvasható referencia**, nem a Flutter kód része |
| `nhnk-web/` | Git submodule a weboldal repójára (`Bali0531-RC/NHNK-web`) |
| `.github/` | CI workflow-k (`release.yml`, `betabuild.yml`, `prerelease.yml`, `ios-assign.yml`), PR sablon, issue sablonok |
| `.gitlab-ci.yml` | Biztonsági vizsgálatok a GitLab tükrön |
| `pubspec.yaml` | Függőségek, verzió, assetek, a Noto Color Emoji font bejegyzése |
| `analysis_options.yaml` | Dart lint szabályok (`flutter_lints`) |
| `flutter_native_splash.yaml` | Az indítóképernyő beállítása |
| `README.md`, `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTORS.md`, `LICENSE` | Projektdokumentáció és MIT licenc |

A `build/` és a `dist/` mappa a `.gitignore`-ban van, ezek buildkimenetek.

## `lib/` felépítése

A `lib/` egy síkban tartalmazza a logikai modulokat (`lib/*.dart`), mellette almappákban a hálózati réteget, a felületet és a segédeket. A csomagnév `nhnk`, ezért a legtöbb import `package:nhnk/...` alakú.

| Mappa | Tartalma |
| --- | --- |
| `lib/API/` | Hálózat, modellek, bejelentkezés |
| `lib/Pages/` | Teljes oldalak (`home/` és `onboarding/` almappával) |
| `lib/Popups/` | Középre rajzolt kártya-popupok |
| `lib/Navigator/` | A főoldal alsó és felső navigációs sávja |
| `lib/Misc/` | Vegyes segédek: frissítő, fiókváltó, oldalsó menü, biztonságos HTML nézet |
| `lib/Widgets/` | Általános rajzoló widgetek (`glass_surface.dart`) |
| `lib/TimetableElements/`, `MarkbookElements/`, `PaymentsElements/`, `PeriodsElements/`, `MailElements/` | Egy-egy listaelem widgetje |
| `lib/dev/` | Fejlesztői mód, naplók, diagnosztika |
| `lib/l10n/` | ARB fordítások és a generált `strings.g.dart` |

### `lib/main.dart`

Belépési pont. A `main()` sorrendje számít: `StartupTrace.begin()`, `DevLog.install()`, `DataCache.prewarmSecureStorage()`, majd egyszerre fut a `DataCache.loadThemeOnly()`, az `installBundledIntermediateCerts()` és a `MaterialYou.load()`. Ezek után `AppColors.initialize()`, `AppStrings.initialize()` és a `runApp`. Itt él a `NhnkApp` (rendszer-világos/sötét váltás, Material You újratöltés előtérbe lépéskor) és a `ThemeNotifier`, amely a `ThemeData`-t építi a palettából.

### `lib/API/`

| Fájl | Szerep |
| --- | --- |
| `api_coms.dart` | A hálózati réteg magja (kb. 3700 sor). Tartalmazza a közös szállítót (`_APIRequest`: POST/GET, időkorlát, 401 kezelés), az `InstituteFailover` osztályt, az `InstitutesRequest` osztályt (intézménylista, belépés, 2FA, munkamenet-megújítás), a `CalendarRequest`, `MarkbookRequest`, `CashinRequest`, `PeriodsRequest`, `MailRequest`, `ProgressRequest`, `SubjectDetailsRequest`, `FinancingRequest` osztályokat, a `ModernApi` képességgyorsítótárat, az `NeptunModernClient`-et, a `Language` és `Coloring` letöltőket, valamint a `NeptunCerts` `HttpOverrides`-t |
| `legacy_client.dart` | A régi `MobileService.svc` API kliense (`LegacyNeptunClient`). Csak azoknál az intézményeknél fut, ahol `DataCache.getIsModernApi()` hamis |
| `models.dart` | Adatmodellek: `CalendarEntry`, `Subject`, `SemesterResult`, `CashinEntry`, `MailEntry`, `PeriodEntry`, a félévrendező `NeptunTermOrder` |
| `neptun_extras_api.dart` | A későbbi funkciók végpontjai: profil, befizetés (top-up), kérvények, dokumentumok, kérdőívek, nyelv beállítása (`NeptunExtrasApi`) |
| `neptun_feed.dart` | A dashboard feladatai és hírei (`NeptunFeed`, `FeedTask`, `FeedNews`) |
| `training_switcher.dart` | Több párhuzamos képzés kezelése (`TrainingSwitcher`, `StudentTraining`) |
| `elte_outer_login.dart` | Az ELTE Q-tér belépés teljes HTML/SSO folyamata (`ElteOuterLogin`, `ElteHtmlParser`, `ElteCookieJar`) |
| `elte_http_client_io.dart`, `elte_http_client_stub.dart` | Az ELTE login saját HTTP kliense, ami a HARICA gyökértanúsítványt is ismeri. A stub a web buildhez kell |
| `renewal_prompt_gate.dart` | Eldönti, mikor indulhat újabb belépés, amíg a 2FA popup nyitva van (`RenewalPromptGate`) |
| `totp.dart` | RFC 6238 TOTP generátor és `otpauth://` URI építő (`Totp`) |
| `ics_calendar.dart` | Az importált `.ics` fájl adatfolyamos olvasása (`ICSCalendar`, `ICSStreamConverter`) |
| `diag_log.dart` | A lépésnapló az előzetes tesztbuildekhez, erős tisztítással (`DiagLog`) |

### `lib/Pages/`

A `HomePage` (`main_page.dart`, kb. 1850 sor) a központ: öt tabot tart, itt van a gyorsítótár-logika és a frissítés. Az oldalak listája az `ui-es-temak.md` fájlban van. Az almappák:

| Mappa | Tartalma |
| --- | --- |
| `lib/Pages/home/` | A főoldal tabjai: `calendar_tab.dart`, `markbook_tab.dart`, `payments_tab.dart`, `periods_tab.dart`, `mails_tab.dart`, a listalogika (`home_lists.dart`) és a hétfelépítő (`week_builder.dart`) |
| `lib/Pages/onboarding/` | Az első indítás: `onboarding_shell.dart` (közös keret), `onboarding_steps.dart` (feltételek, üdvözlő, URL-lépések), `institute_search.dart` (ékezetfüggetlen keresés) |

### `lib/*.dart` logikai modulok

Itt él az app logikája, UI nélkül, ezért tesztelhető. A legtöbb modul ugyanazt a mintát követi: tiszta függvények a számoláshoz, külön `sync` vagy `publish` metódus a mellékhatásokhoz.

**Adat, állapot, fiókok**

| Fájl | Szerep |
| --- | --- |
| `storage.dart` | A `DataCache`: titkos adatok (secure storage), a típusos `Pref` mezők, `fullCleanReset`, `accountGeneration`. Lásd `allapot-es-tarolas.md` |
| `prefs.dart` | A `Pref<T>` alaposztály és a `FlagPref`, `BoolPref`, `IntPref`, `DoublePref`, `StringPref`, `StringListPref` |
| `accounts.dart` | Több fiók egy telefonon (`SavedAccount`, `AccountStore`) |
| `local_backup.dart` | A `.nhnk` mentés és visszaállítás (`LocalBackupService`, `LocalBackupPayload`) |
| `local_file_actions.dart` | Fájlválasztó, `.ics` import (`IcsImportHelper`), `.ics` export (`IcsExportHelper`) |
| `platform_support.dart` | `AppPlatform`: web-biztos platformellenőrzések |
| `startup_trace.dart` | Indulási időmérés (`StartupTrace`) és a hálózati napló (`NetTrace`, `NetEntry`) |
| `tls_certs.dart`, `tls_certs_io.dart`, `tls_certs_stub.dart` | A csomagolt köztes CA és a HARICA gyökér regisztrálása (feltételes export, web alatt üres) |

**Órarend és órák**

| Fájl | Szerep |
| --- | --- |
| `timetable_sync.dart` | Az órarend mentése és a hozzá kötődő mellékhatások: widget, értesítések, csendes mód, élő óra, naptár (`TimetableSync`) |
| `hidden_classes.dart` | Az elrejtett órák (`HiddenClasses`), kizárja őket az órarendből, widgetből, emlékeztetőkből |
| `class_end_overrides.dart` | Saját órakezdet/vég felülírás tárgyanként és típusonként (`ClassEndOverrides`, `CourseKind`) |
| `class_silence.dart` | Csendes mód ablakok kiszámítása, hívja a natív oldalt (`ClassSilence`) |
| `live_class.dart` | Az "épp tartó óra" értesítés és a Quick Settings csempe adatai (`LiveClass`) |
| `native_calendar_sync.dart` | Szinkron az Android naptárba (`NativeCalendarSync`, `ReconcilePlan`) |
| `study_week.dart` | Tanulmányi hét számozása a Szorgalmi időszakból (`StudyPeriod`, `StudyWeek`) |
| `timetable_share.dart` | Szabad idősávok kódolása és összevetése QR-kóddal (`TimetableFreeSlotCodec`, `WeeklyBusyMask`, `TimetableGridModel`) |
| `teachers.dart` | Oktatói névjegyzék az órarendből és helyi jegyzet (`TeachersDirectory`, `TeacherContact`) |

**Tanulmányok, vizsgák, pénz**

| Fájl | Szerep |
| --- | --- |
| `exam_center.dart` | Vizsgaközpont: kiírt és jelentkezett vizsgák, ütközés-elemzés, helyfigyelő (`ExamCenterApi`, `ExamAnalysis`, `ExamWatches`) |
| `manual_exams.dart` | Kézzel felvett ZH-k fényképpel és emlékeztetővel (`ManualExams`) |
| `offered_grades.dart` | Megajánlott jegyek figyelése (`OfferedGrades`) |
| `subject_graph.dart` | Tárgygráf: előkövetelmények elemzése, DAG, "mi lenne, ha" szimuláció (`PrerequisiteParser`, `SubjectGraphEngine`, `SubjectGraphRepository`) |
| `semester_planner.dart` | Félévtervező: jogosultság-motor és ütközésmentes órarend-keresés (`PlannerEligibilityEngine`, `SolverRequest`, `PlannerPlan`) |
| `payments_timeline.dart` | A befizetések idővonala és a határidő-emlékeztetők tiszta logikája (`PaymentsTimeline`, `TimelineItem`) |

**Értesítések és háttér**

| Fájl | Szerep |
| --- | --- |
| `background_worker.dart` | WorkManager feladatok regisztrálása és a háttér-belépési pontok (`BackgroundWorker`, `backgroundCallbackDispatcher`) |
| `notifications.dart` | Értesítések megjelenítése és ütemezése (`AppNotifications`) |
| `grade_alerts.dart` | Új jegy észlelése és értesítés (`GradeAlerts`) |
| `mail_alerts.dart` | Új üzenet észlelése és értesítés (`MailAlerts`) |
| `mail_alert_ledger.dart` | Fájlalapú, izolátumok közötti napló az már bejelentett üzenetekről (`MailAlertLedger`) |
| `neptun_outage_watch.dart` | Neptun-leállás figyelő (`NeptunOutageWatch`) |
| `home_widgets.dart` | Az **Átlagok** és **Közelgő** widget adatai (`HomeWidgets`) |
| `power_settings.dart` | Akkumulátor-optimalizálás és gyártói háttérkorlátozás beállító oldalai (`PowerSettings`) |

**Felhasználói felület, nyelv, biztonság**

| Fájl | Szerep |
| --- | --- |
| `colors.dart` | `AppColors`, `AppPalette`, `AppRadius`: a témák és színek |
| `material_you.dart` | A **Dinamikus (Material You)** téma (`MaterialYou`) |
| `language.dart` | `AppStrings`, `LanguagePacks`, `LanguageManager`: fordítások és letölthető nyelvek |
| `haptics.dart` | Rezgés visszajelzés (`AppHaptics`) |
| `biometric_lock.dart` | Biometrikus / PIN zár (`BiometricLock`, `BiometricLockGate`) |
| `whats_new.dart` | A "Mi újdonság?" modellje és megjelenítési szabályai |

### `lib/Misc/`

| Fájl | Szerep |
| --- | --- |
| `app_drawer.dart` | Az oldalsó menü (**Adatlap**, **Közelgő**, **Vizsgák** stb.), a képzésváltó |
| `account_switcher.dart` | Fiókváltó kártyák, váltás és eltávolítás megerősítéssel |
| `auto_updater.dart` | A sideload frissítő (`AppUpdater`), csak a `github` flavorban él |
| `whats_new_service.dart` | A "Mi újdonság?" fájlok letöltése, gyorsítótára, médiakezelés |
| `two_factor_prompt.dart` | A 2FA kód bekérő popup |
| `html_message_view.dart` | A Neptun HTML üzenetek biztonságos megjelenítése |
| `offline_notice.dart` | Az offline és leállás sáv (`OfflineBanner`) |
| `demo_notice.dart` | A demó mód sávja |
| `average_calculator.dart` | Átlagszámító: milyen átlag kell a hátralévő kreditekből a célhoz, és a `calculateMarkbookAverages` |
| `text_search.dart` | Kis- és nagybetű, ékezet nélküli keresés (`TextSearch.fold`) |
| `neptun_item_list.dart` | Általános, lenyitható lista a kérvények, dokumentumok és kérdőívek oldalhoz |
| `copy_row.dart`, `clickable_text_span.dart`, `emojirich_text.dart`, `custom_snackbar.dart`, `cheer.dart` | Kisebb UI segédek: másolható sor, kattintható szöveg, emoji-szöveg, snackbar, óra végi biztató mondatok |

### `lib/dev/`

| Fájl | Szerep |
| --- | --- |
| `dev_mode.dart` | A rejtett fejlesztői mód (`DevMode`), a memóriabeli napló (`DevLog`), a `FrameStats` és a `NetTraceBridge` |
| `dev_diagnostics.dart` | A tárolt kulcsok osztályozása (`KeyPolicy`), gyorsítótár-korok, build adatok |
| `proc_stats.dart` | CPU és memória a `/proc` fájlokból (`ProcStats`), Androidon és Linuxon |

### Mappák a többi része

* `lib/Navigator/`: `bottomnavigator.dart` (ikonos tabsáv, húzással lapozható) és `topnavigator.dart` (fejléc a lapozóval).
* `lib/Popups/`: `app_popup.dart` (`showAppPopup`, `PopupHeader`, `PopupPrimaryButton`), `popups.dart` (szellemjegy, értékelés, tárgy- és vizsgaadatlap, üzenet popup), `password_retry_dialog.dart` (új jelszó, ha a Neptun elutasította a régit).
* `lib/Widgets/glass_surface.dart`: a **Liquid Glass** felület és hatókör (`GlassSurface`, `LiquidGlass`, `LiquidGlassScope`). A `timeremaining_homescreen_widget.dart` csak egy üres helyőrző (`HomeScreenWidget`, "Hello, Home Screen Widget!"), sehol nincs használatban.
* `lib/TimetableElements/`: `timetable_element_widget.dart` (egy óra vagy vizsga kártyája), `class_text.dart` (terem és oktató szöveg tisztítása).
* `lib/PaymentsElements/`, `PeriodsElements/`, `MailElements/`, `MarkbookElements/`: az adott lista elemei. A befizetéseknél az idővonal nézet is itt van (`payments_timeline_view.dart`).
* `lib/l10n/`: `app_hu.arb`, `app_en.arb`, és a belőlük generált `strings.g.dart`.

## Android natív rész

Az `android/app/src/main/java/hu/bali0531/nhnk/app/` alatt **Java** osztályok vannak, nem Kotlin.

| Fájl | Szerep |
| --- | --- |
| `MainActivity.java` | A `FlutterActivity`. Négy `MethodChannel`-t szolgál ki: `hu.bali0531.nhnk/power`, `/biometrics`, `/class_silence`, `/calendar_sync`. Itt van az OEM háttérkorlátozás-kereső, a `BiometricPrompt`, a régi secure storage migráció és a KeyStore egészségellenőrzés |
| `TodayWidgetProvider.java` | A mai órák widgetje, az óraváltásokhoz igazított riasztásokkal |
| `AveragesWidgetProvider.java` | Az **Átlagok** widget (súlyozott átlag, kreditindex, kreditek) |
| `UpcomingWidgetProvider.java` | A **Közelgő** widget (legközelebbi vizsgák és határidők visszaszámlálóval) |
| `WidgetSupport.java` | A két újabb widget közös segédje: bejelentkezés-ellenőrzés, pillanatkép olvasás, koppintások |
| `ClassSilenceReceiver.java` | Csendes mód indítás és visszaállítás riasztásokkal, újraindítás utáni újraállítás |
| `LiveClassManager.java`, `LiveClassReceiver.java` | Az "épp tartó óra" értesítés és az ébresztők |
| `NextClassTileService.java` | A következő óra Quick Settings csempéje |
| `CalendarSyncManager.java` | Az NHNK helyi naptár fenntartása a `CalendarProvider`-ben, idempotens módon |

A `src/` alatt négy forráskészlet van: `main`, `github` (csak a `REQUEST_INSTALL_PACKAGES` jogosultságot adja hozzá), `debug` és `profile`. A manifest a `main`-ben van (`android/app/src/main/AndroidManifest.xml`), és eltávolítja a feleslegesen beolvadó jogosultságokat (`READ_MEDIA_*`, `FOREGROUND_SERVICE`).

{% hint style="warning" %}
A `res/xml/time_remaining_homescreen_widget_info.xml` egy `TimeRemainingHomescreenWidgetProvider` nevű osztályra hivatkozik, ilyen osztály viszont nincs a Java forrásban, és a manifestben sem szerepel. Ez örökölt maradvány, a widgetválasztóban nem jelenik meg.
{% endhint %}
