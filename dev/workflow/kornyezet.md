# Fejlesztői környezet

Ez az oldal azt írja le, mit kell telepítened, hogy a `lib/`, `android/` és `web/` mappákban lévő Flutter-kliens lefusson a gépeden. Az `ios-app/` mappa külön projekt (Expo / React Native), azzal itt nem foglalkozunk.

## Amit telepítened kell

| Eszköz | Verzió | Honnan tudjuk |
| --- | --- | --- |
| Flutter SDK | 3.47.7 (stabil csatorna) | a CI ezt rögzíti (`FLUTTER_VERSION` a `.github/workflows/*.yml` fájlokban) |
| Dart | 3.13.5 (a Flutterrel jön) | a `pubspec.yaml` csak `>=3.5.0 <4.0.0` tartományt kér |
| JDK | 21 (Temurin) | a CI így állítja be, a `CONTRIBUTING.md` is ezt ajánlja |
| Android SDK | `compileSdkVersion 36` | `android/app/build.gradle` |
| Gradle | 9.8.1 (a wrapper letölti) | `android/gradle/wrapper/gradle-wrapper.properties` |
| Android Gradle Plugin | 9.4.1 | `android/settings.gradle` |
| Kotlin | 2.4.21 | `android/settings.gradle` |

A Gradle-fájlok Java 17 forrás- és célkompatibilitást kérnek (`sourceCompatibility JavaVersion.VERSION_17`), a build viszont JDK 21-gyel fut a CI-n, ezért érdemes ugyanazt használnod.

{% hint style="info" %}
A `CONTRIBUTING.md` "3.47.x vagy újabb stabil" Fluttert ír. A CI viszont pontosan a 3.47.7-et használja, ezért ha valami csak nálad hibázik, először ezt a verziót próbáld.
{% endhint %}

A `minSdkVersion` és a `targetSdkVersion` nincs kézzel beírva, a Flutter Gradle plugin adja őket (`flutter.minSdkVersion`, `flutter.targetSdkVersion`). Az NDK verzió is a Flutteré (`flutter.ndkVersion`).

## Klónozás és függőségek

```bash
git clone https://github.com/Bali0531-RC/NHNK.git
cd NHNK
flutter pub get
```

A repóban van egy `nhnk-web` almodul is (`.gitmodules`), ez a nhnk.hu weboldal forrása. Az alkalmazás buildjéhez nincs rá szükség, ezért a sima `git clone` elég.

Az `android/local.properties` fájlt a Flutter eszköz hozza létre, benne van a `flutter.sdk` útvonal. A `android/settings.gradle` megáll, ha ez hiányzik. A fájl a `.gitignore`-ban van, nem kerül be a commitba.

Ha olyat nyúlsz, ami az ARB-fájlokat érinti, a generált szövegfájlt is újra kell csinálnod (`dart run tool/gen_strings.dart`). Erről az [Eszközök](eszkozok.md) oldalon olvasol.

## Futtatás telefonon vagy emulátoron

A projektben két Android flavor van (`github` és `playstore`), ezért a `flutter run` csak flavorral működik. Flavor nélkül a Gradle `app-<flavor>-debug.apk` fájlt készít, a Flutter pedig `app-debug.apk`-t keres (ezt a `betabuild.yml` megjegyzése is leírja).

```bash
flutter devices
flutter run --flavor github --dart-define=NHNK_DISTRIBUTION=github
```

Egy konkrét eszközre:

```bash
flutter run -d <eszköz-azonosító> --flavor github --dart-define=NHNK_DISTRIBUTION=github
```

Fejlesztéshez a `github` flavor a kényelmesebb, mert abban van meg a beépített frissítő is. Ha a Google Play-es viselkedést akarod látni, használd a `playstore` flavort és a `NHNK_DISTRIBUTION=playstore` értéket.

### Debug és release csomagnév

| Build típus | Csomagnév (applicationId) |
| --- | --- |
| release és profile | `hu.bali0531.nhnk.app` |
| debug | `hu.bali0531.nhnk.app.debug` |

A debug build szándékosan külön csomagnevet kap (`applicationIdSuffix ".debug"`). Így a telefonodon egymás mellett él a valódi NHNK és a fejlesztői példány, és a debug telepítés nem írja felül a valódit. Ez azért fontos, mert a felülírás kijelentkeztetne a saját Neptunodból.

{% hint style="warning" %}
A `profile` build a release kulccsal van aláírva (ha van), hogy egy már telepített release fölé fel lehessen tenni. A debug build a Gradle debug kulcsával íródik alá, ezért más kulcsú release fölé nem telepíthető, és fordítva sem.
{% endhint %}

## Build flavorök

| Flavor | Terjesztés | Beépített frissítő | `REQUEST_INSTALL_PACKAGES` |
| --- | --- | --- | --- |
| `github` | GitHub Releases, sideload, Obtainium | van | van |
| `playstore` | Google Play | nincs | nincs |

A Google Play tiltja az önmagukat frissítő APK-kat, ezért a Play-es buildből ki kell maradnia a frissítőnek és az engedélynek. Az engedély a `android/app/src/github/AndroidManifest.xml` fájlban van, a `playstore` flavornak nincs saját manifestje. A közös `android/app/src/main/AndroidManifest.xml` a Play által nem kedvelt, külső függőségek által behúzott jogosultságokat (`READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO`, `READ_MEDIA_AUDIO`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SHORT_SERVICE`) `tools:node="remove"` jelöléssel kiveszi.

A `debug` buildhez az `android/app/src/debug/AndroidManifest.xml` hozzáadja az `INTERNET` engedélyt, amely a hot reloadhoz és a töréspontokhoz kell.

Release buildek:

```bash
# GitHub / sideload APK, ABI-nként külön
flutter build apk --release --split-per-abi --flavor github --dart-define=NHNK_DISTRIBUTION=github

# Google Play App Bundle
flutter build appbundle --release --flavor playstore --dart-define=NHNK_DISTRIBUTION=playstore
```

Debug APK, ahogy a CI is építi:

```bash
flutter build apk --debug --no-shrink --flavor github --dart-define=NHNK_DISTRIBUTION=github
```

## Dart-define értékek

A `lib/` mappában két fordítási idejű érték van (`String.fromEnvironment` és `bool.fromEnvironment`). Mást nem olvas a kód.

| Név | Típus | Alapérték | Mit csinál |
| --- | --- | --- | --- |
| `NHNK_DISTRIBUTION` | szöveg | `github` | Megmondja, honnan jön a build: `github` vagy `playstore`. |
| `NHNK_DEBUG_LOG` | logikai | `false` | Bekapcsolja a megtisztított lépésnaplót (`DiagLog`) és a másolás / mentés gombokat. |

### `NHNK_DISTRIBUTION`

Ezeken a helyeken számít:

| Fájl | Hatás |
| --- | --- |
| `lib/Misc/auto_updater.dart` | Az `AppUpdater.isSupported` hamis lesz, ha az érték `playstore` (vagy nem Android a platform). |
| `lib/Pages/main_page.dart` | A Play-es értékelés-kérés (`_maybePromptPlayStoreReview`) csak `playstore` buildben, vagy Play-ről telepített appban fut le. |
| `lib/Pages/setup_page.dart` | A `distribution=...` sor bekerül a bejelentkező képernyőről másolt tesztnapló fejlécébe. |
| `lib/dev/dev_diagnostics.dart` | A fejlesztői diagnosztika `distribution` mezője. |

Az alapérték a frissítőnél és a `main_page.dart`-ban `github`, a diagnosztikai helyeken `unset`. Ha elfelejted megadni, a frissítő tehát úgy viselkedik, mintha GitHub-os build lenne, a diagnosztika viszont `unset`-et mutat.

### `NHNK_DEBUG_LOG`

A `lib/API/diag_log.dart` olvassa. Fordításkor `true` esetén az app memóriában, megtisztított formában vezeti a bejelentkezési lépéseket (hosztok, útvonalak, státuszkódok, mezőnevek), és a bejelentkező képernyőn megjelenik a naplómásolás / mentés gomb. A jelszavakat, tokeneket, sütiket, Neptun-kódokat és e-mail-címeket a `sanitize` kiszűri. Éles buildben a `release.yml` és a `betabuild.yml` nem állítja be, csak a `prerelease.yml`:

```bash
flutter build apk --release --flavor github \
  --dart-define=NHNK_DISTRIBUTION=github --dart-define=NHNK_DEBUG_LOG=true
```

## Gradle környezeti változók

Ezek nem dart-define értékek, hanem a Gradle olvassa őket (`android/app/build.gradle`):

| Változó | Mire jó |
| --- | --- |
| `NHNK_KEYSTORE`, `NHNK_KEYSTORE_PASSWORD`, `NHNK_KEY_ALIAS`, `NHNK_KEY_PASSWORD` | A release aláírás adatai környezetből (a `key.properties` helyett). |
| `NHNK_ALLOW_DEBUG_SIGNED_RELEASE` | Ha be van állítva, kulcs nélkül is lefut a release build, debug aláírással. |
| `NHNK_NO_SHRINK` | Kikapcsolja az R8 kódzsugorítást és az erőforrás-zsugorítást, ha azt kell kideríteni, mit vág ki az R8. |

### Aláírás helyben

Release buildhez aláírókulcs kell. A Gradle előbb a környezeti változókat nézi, utána az `android/key.properties` fájlt. A fájl sablonja az `android/key.properties.example`, az igazi fájl a `.gitignore`-ban van (a `*.jks` is), és soha nem kerülhet be a commitba.

A sablon a kulcs létrehozásához ezt a parancsot adja:

```bash
keytool -genkeypair -v -keystore ~/nhnk-release.jks -keyalg RSA -keysize 4096 \
        -validity 10000 -alias nhnk
```

A `.jks` fájlt a repón kívül tartsd, és tarts róla biztonsági másolatot. Ha elveszik, egyetlen jövőbeli build sem telepíthető frissítésként a már meglévő telepítés fölé.

Ha nincs kulcs, a Gradle figyelmeztet, és a `release` build a debug kulccsal írna alá. Ezt viszont a build megtagadja (`GradleException`), hacsak nem állítod be az `NHNK_ALLOW_DEBUG_SIGNED_RELEASE=1` értéket. Ez véd attól, hogy véletlenül debug aláírású kiadás készüljön. Egy eldobható helyi tesztbuildhez nyugodtan használhatod:

```bash
NHNK_ALLOW_DEBUG_SIGNED_RELEASE=1 flutter build apk --release --flavor github \
  --dart-define=NHNK_DISTRIBUTION=github
```

{% hint style="info" %}
A hivatalos kiadásokat a CI írja alá, GitHub által üzemeltetett futtatón. Az igazi kulcs sosem kerül a fejlesztői gépre és a saját üzemeltetésű futtatóra sem. A részleteket a [CI és kiadás](ci-es-kiadas.md) oldalon találod.
{% endhint %}

## Demó fiók: DEMO / DEMO

Neptun-belépés nélkül is kipróbálhatod az appot. A `lib/API/api_coms.dart` a `DEMO` felhasználónévvel és `DEMO` jelszóval nem küld hálózati kérést, hanem a beépített mintaadatokat használja (`setIsDemoAccount(1)`).

Az appban ez az **Előbb körülnéznék** gombbal érhető el az első indítás üdvözlő lépésén. A gomb a `startDemoMode` függvényt hívja a `lib/Pages/onboarding/onboarding_steps.dart` fájlban, az pedig a `validateLoginCredentialsUrl('', 'DEMO', 'DEMO')` hívással kapcsolja be a demó módot.

Amit érdemes tudnod a demóról:

* A demó adatok kitaláltak, a `test/neptun_extras_test.dart` és a `test/training_switcher_test.dart` ellenőrzi őket (profil, kérelmek, dokumentumok, kérdőívek, valamint külön BSc és MSc órarend, jegyek, befizetések, levelek).
* A biometrikus zár demó fióknál nem kérdez (`test/biometric_lock_test.dart`).
* A Play-es értékelés-kérés demó fióknál nem jelenik meg.
* A webes build mindig a demóba indul, lásd lejjebb.

Ha új funkciót írsz, gondolj a demóra is: a `getIsDemoAccount()` ágon adj mintaadatot, különben a web demóban üres lesz az oldal.

## Webes demó

A nhnk.hu oldalon élő demó fut, ez ugyanennek a Flutter kódnak a webes buildje. A webes build nem enged valódi bejelentkezést: a Neptun szerverek nem küldenek CORS fejléceket, és az oldal nem hívhat senkit arra, hogy intézményi jelszót írjon be egy weboldalra. Ezért a `lib/Pages/startup_page.dart` a web buildben automatikusan a `DEMO` fiókkal lép be, és felvesz egy minta ZH-t is.

Építeni a `tool/build_web_demo.sh` szkripttel kell:

```bash
tool/build_web_demo.sh
```

Mit csinál:

1. Elmenti a `pubspec.yaml`-t, és kilépéskor visszaállítja (`trap`).
2. Átmenetileg kiveszi a `pubspec.yaml`-ból a Noto Color Emoji betűtípust. A betűtípus 23 MB, a böngésző mohón letölti, egy kipróbálós demóhoz ez sok. A böngésző a saját emoji-betűjét használja, a mobil buildek megtartják a betűtípust.
3. Lefuttatja ezt: `~/flutter/bin/flutter build web --release --no-wasm-dry-run --base-href=/demo/`.
4. Törli a `build/web/canvaskit` mappát. A bootstrap a `gstatic.com` címről tölti a CanvasKitet, a helyi 20 MB-ot sosem kérné le. Ezt a külső kérést az adatvédelmi tájékoztató is megemlíti.
5. A kimenetet a `$HOME/Documents/NHNK-web/public/demo` mappába másolja.

{% hint style="warning" %}
A szkriptben három útvonal be van égetve: `APP_DIR="$HOME/Documents/Neptun-Mobile"`, `OUT_DIR="$HOME/Documents/NHNK-web/public/demo"` és a `~/flutter/bin/flutter`. Más gépen, vagy más mappaszerkezetnél ezeket át kell írnod. A szkript a repóban lévő `pubspec.yaml`-t ideiglenesen módosítja, ezért futás közben ne szerkeszd azt a fájlt.
{% endhint %}

Ha csak ki akarod próbálni böngészőben, szkript nélkül is megy:

```bash
flutter run -d chrome
```

A web nem ismeri az androidos flavoröket, ezért itt nem kell `--flavor`. A demó szkript is így buildel.

## Linux

A repóban van `linux/` mappa (GTK alapú Flutter runner, `APPLICATION_ID` értéke `hu.bali0531.nhnk`, a futtatható neve `nhnk`). Az `analysis_options.yaml` ezt a mappát kizárja az elemzésből.

Linuxra a Flutter szokásos előfeltételei kellenek (CMake, Ninja, GTK fejlécek, `pkg-config`), mert a `linux/CMakeLists.txt` GTK-t keres a `PkgConfig` segítségével:

```bash
flutter run -d linux --flavor github --dart-define=NHNK_DISTRIBUTION=github
```

A flavorral a build a `build/linux/x64/github/debug/bundle/nhnk` útvonalra kerül.

A Linux nem kiadási célplatform, kiadás nem készül belőle. A `lib/platform_support.dart` csak az Androidot, iOS-t és a webet ismeri, így Linuxon az Android-specifikus funkciók (widgetek, értesítések, naptár-szinkron, Play-frissítés) nem működnek. Fejlesztéshez az asztali ablak gyors kipróbálásra jó, a valódi viselkedést mindig Androidon ellenőrizd.

## Fejlesztői lap az appban

Az appban van egy rejtett fejlesztői fül. A **Névjegy** oldalon a verziószámra kell koppintanod 7-szer (`DevMode.tapsToUnlock`), ekkor kapcsol be. Mutatja a tárolt kulcsokat (az értékeket nem mindig, lásd `test/key_policy_test.dart`) és a hálózati forgalmat megtisztítva. Kikapcsoláskor a napló törlődik. A kód a `lib/dev/` mappában van.

## Splash képernyő újragenerálása

Az indítóképernyőt a `flutter_native_splash.yaml` írja le (háttérszín `#1f292b`). Ha módosítod, a Flutter csomag parancsával kell újragenerálni:

```bash
dart run flutter_native_splash:create
```
