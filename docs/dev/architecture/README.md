# Áttekintés

Az NHNK (Nem Hivatalos Neptun Kliens) egy Flutter alapú Android alkalmazás, amely közvetlenül az egyetemed Neptun-szerveréhez kapcsolódik. Nincs köztes szerver: a belépési adatok, a tokenek és a gyorsítótár a telefonodon maradnak. Ez az oldal azt mutatja meg, hogyan áll össze az app, hogy el tudj igazodni a kódban.

{% hint style="info" %}
A leírás a `lib/`, az `android/` és a `web/` mappára vonatkozik. Az iOS app (`ios-app/`) külön, Expo / React Native alapú kliens, amelyet másik közreműködő tart karban. Ebben a dokumentációban csak említjük, a kódjával nem foglalkozunk.
{% endhint %}

## Mit csinál az app

Az alkalmazás a Neptun adatait mutatja mobilbarát felületen: órarend, jegyek, befizetések, időszakok, üzenetek. Erre épülnek a kényelmi funkciók: háttérértesítések, kezdőképernyő-widgetek, csendes mód órák alatt, naptár-szinkron, vizsgafigyelő, tárgygráf, félévtervező.

Az app szándékosan szinte csak olvas. Három hívás ír a Neptunba, és egyik sem nyúl a tanulmányi adataidhoz: az üzenet olvasottnak jelölése (`POST Messages/{id}/Posts/Processed`), a felület nyelvének beállítása (`POST SetLanguage`) és az aktív képzés kiválasztása több képzésnél (`POST MyTrainings/{id}`, `lib/API/training_switcher.dart`). Tárgyfelvétel, vizsgajelentkezés vagy tárgyleadás nincs benne.

## Technológiai stack

| Terület | Amit használunk |
| --- | --- |
| Nyelv, keretrendszer | Dart (`sdk: '>=3.5.0 <4.0.0'` a `pubspec.yaml`-ban), Flutter 3.47.7 |
| CI | GitHub Actions, a Flutter verziót a `FLUTTER_VERSION` változó rögzíti a `.github/workflows/release.yml` és `betabuild.yml` fájlban |
| Android natív rész | Java (nem Kotlin), `android/app/src/main/java/hu/bali0531/nhnk/app/`, Java 17 forrás-kompatibilitás, a Gradle buildhez Java 21 ajánlott |
| Verzió | `version: 2.1.2-dev+51` a `pubspec.yaml`-ban (a `-dev` kiadás előtt lekerül) |

A `pubspec.yaml` függőségei és a kódbeli szerepük:

| Csomag | Mire használjuk |
| --- | --- |
| `http` | Minden Neptun-hívás (`lib/API/api_coms.dart`), intézménylista, téma- és nyelvcsomag letöltés |
| `dio` | Csak az APK letöltése a frissítőben (`lib/Misc/auto_updater.dart`) |
| `shared_preferences` | Gyorsítótár és beállítások (`lib/storage.dart`, `lib/prefs.dart`) |
| `flutter_secure_storage` | Jelszó, tokenek, sütik, TOTP kulcs, mentett fiókok (Android KeyStore) |
| `provider` | A téma (`ThemeNotifier`) értesítése, `lib/main.dart` és `lib/colors.dart` |
| `connectivity_plus` | Online / offline állapot (`DataCache.getHasNetwork()`) |
| `workmanager` | Háttérfeladatok (`lib/background_worker.dart`) |
| `home_widget` | Adatátadás a natív kezdőképernyő-widgeteknek és a Live Class modulnak |
| `flutter_local_notifications`, `timezone`, `flutter_timezone` | Azonnali és időzített értesítések (`lib/notifications.dart`) |
| `dynamic_color` | A **Dinamikus (Material You)** téma (`lib/material_you.dart`) |
| `in_app_update` | Google Play frissítés a `playstore` buildben |
| `package_info_plus`, `device_info_plus` | Verzió, telepítési forrás, ABI-választás a frissítőhöz, fejlesztői oldal |
| `file_picker`, `path_provider`, `open_filex` | `.ics` import, `.nhnk` mentés, exportált fájlok megnyitása |
| `crypto` | SHA-256 (frissítő ellenőrzőösszeg, naplóhelyek kulcsai) és HMAC-SHA1 a TOTP-hoz (`lib/API/totp.dart`) |
| `qr` | QR-kód a szabad idősávok megosztásához és a 2FA kulcs exportjához |
| `vibration` | Haptika (`lib/haptics.dart`) |
| `url_launcher` | Külső linkek, hibabejelentés |
| `fluttertoast`, `linked_scroll_controller`, `flutter_native_splash` | Toast üzenetek, a két navigációs sáv közös görgetése, indítóképernyő |
| `flutter_localizations` | A Flutter saját widgetjeinek (dátumválasztó stb.) fordítása |

A `cupertino_icons` még benne van a `pubspec.yaml`-ban, de a `lib/` sehol nem használja a `CupertinoIcons` osztályt, így törölhető.

## Platformok

| Platform | Állapot |
| --- | --- |
| Android | A fő cél. Két build flavor van: `github` (beépített frissítővel) és `playstore` (Google Play, frissítő nélkül) |
| Web | Csak kipróbálható demó. A `tool/build_web_demo.sh` építi, a weboldal ágyazza be. Indításkor automatikusan a `DEMO` fiókkal lép be (`lib/Pages/startup_page.dart`), valódi belépés nincs |
| Linux | Van `linux/` runner és a `flutter_local_notifications` Linux beállítása, de a háttérmunka és a widgetek Android-only. Fejlesztői célra használható |
| iOS | Külön app az `ios-app/` mappában (Expo / React Native), másik közreműködő kezeli, a Flutter kódhoz nem tartozik |

A platformfüggő ágakat az `AppPlatform` osztály (`lib/platform_support.dart`) kezeli: `isWeb`, `isAndroid`, `isIOS`, `isMobile`. A `dart:io` `Platform` osztályát nem szabad használni, mert weben kivételt dob.

{% hint style="warning" %}
A web build nem tud valódi Neptunhoz kapcsolódni: a Neptun-szerverek nem küldenek CORS fejlécet, és az oldal nem is akar jelszót kérni. A demó fiókot az `InstitutesRequest.validateLoginCredentialsUrl` ismeri fel (`DEMO` / `DEMO`), az adatokat az `api_coms.dart` fixture függvényei adják.
{% endhint %}

## Adatfolyam dióhéjban

Az app négy rétegre bontható. A hálózati réteg (`lib/API/`) beszél a Neptunnal. A tárolási réteg (`lib/storage.dart`, `lib/prefs.dart`) a titkokat a KeyStore-ban, minden mást a `SharedPreferences`-ben tart. A logikai modulok (`lib/*.dart`) ebből számolnak: értesítés, widget, csendes mód. A felület (`lib/Pages`, `lib/Misc`, `lib/Popups`) a gyorsítótárból rajzol először, és csak utána frissít.

```mermaid
flowchart TD
    A[Indítás: main.dart] --> B[Splitter: startup_page.dart]
    B --> C{Van mentett belépés?}
    C -- nem --> D[Onboarding és setup_page]
    D --> E[InstitutesRequest.validateLoginCredentialsUrl]
    C -- igen --> F[BiometricLockGate]
    F --> G[HomePage: main_page.dart]
    E -->|accessToken, sütik| H[(DataCache: flutter_secure_storage)]
    G --> I{Friss a gyorsítótár?}
    I -- igen --> J[(SharedPreferences cache)]
    I -- nem --> K[api_coms.dart: CalendarRequest, MarkbookRequest, MailRequest ...]
    K -->|401 vagy HTML válasz| L[_renewSession: GetNewTokens, majd újra belépés]
    L --> K
    K -->|időtúllépés vagy 502, 503, 504| M[InstituteFailover: tartalék szerver]
    K --> N[Neptun szerver]
    K -->|siker| J
    J --> O[UI: tabok, oldalak, popupok]
    J --> P[TimetableSync, HomeWidgets, LiveClass, ClassSilence]
    P --> Q[Natív rész: widgetek, riasztások, naptár]
    R[WorkManager: background_worker.dart] --> K
    R --> S[Értesítések: GradeAlerts, MailAlerts, ExamWatches]
```

A főbb lépések szövegesen:

1. A `main()` (`lib/main.dart`) beállítja a fejlesztői naplót, előmelegíti a biztonságos tárat (`DataCache.prewarmSecureStorage()`), betölti a témát, és elindítja az appot.
2. A `Splitter` (`lib/Pages/startup_page.dart`) betölti az adatokat (`DataCache.loadData()`), és eldönti, hova menjen: onboarding, biometrikus zár (`BiometricLockGate`) vagy közvetlenül a főoldal.
3. A főoldal (`HomePage`, `lib/Pages/main_page.dart`) a gyorsítótárból tölt be, és csak akkor kérdez a Neptuntól, ha a gyorsítótár régi (az órarendnél, jegyeknél, befizetéseknél és üzeneteknél 24 óra), vagy ha frissítesz.
4. A Neptun-hívások az `api_coms.dart` közös szállítóján (`_APIRequest`) mennek át, kivéve az ELTE belépést, ami saját HTTP klienst használ. Ez időkorlátot, szerver-átváltást (failover) és munkamenet-megújítást kezel.
5. A sikeres válasz bekerül a `SharedPreferences`-be, ebből készülnek a widgetek, értesítések, csendes mód ablakok és a naptár-szinkron is.
6. A háttérben a WorkManager ugyanezeket a hívásokat futtatja külön izolátumban, a felület nélkül.

## Hogyan olvasd tovább

A dokumentáció többi része ugyanezt a sorrendet követi:

* **Repó felépítése** (`repo-felepites.md`): melyik mappa és fájl mire való.
* **Állapot és tárolás** (`allapot-es-tarolas.md`): `DataCache`, `Pref` osztályok, több fiók, offline mód.
* **Háttérfolyamatok** (`hatterfolyamatok.md`): WorkManager, értesítések, widgetek, csendes mód, naptár.
* **UI és témák** (`ui-es-temak.md`): navigáció, oldalak, témák, fordítások, betűtípus, What's New.
* **Biztonság** (`biztonsag.md`): TLS, hitelesítő adatok tárolása, zár, naplók, frissítő.

Fejlesztői parancsok (a `CONTRIBUTING.md` alapján):

```bash
flutter pub get
flutter analyze
flutter test
flutter build apk --debug --no-shrink --flavor github --dart-define=NHNK_DISTRIBUTION=github
```

A `NHNK_DISTRIBUTION` fordítási idejű érték dönti el, hogy a beépített frissítő él-e (`AppUpdater.isSupported`). A `NHNK_DEBUG_LOG=true` csak az előzetes (prerelease) buildekben kapcsolja be a lépésnaplót (`lib/API/diag_log.dart`).
