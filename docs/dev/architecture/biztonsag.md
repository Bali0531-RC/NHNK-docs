# Biztonság

Az app a Neptun jelszavadat, a munkamenet-tokeneket és adott esetben a 2FA titkos kulcsodat kezeli. Ez az oldal fejlesztőknek szól: megmutatja, mit véd a kód, hol, és mire kell figyelni módosításkor. A felhasználói oldali garanciák (nincs köztes szerver, nincs telemetria) a `SECURITY.md` fájlban vannak, itt a megvalósítás a lényeg.

{% hint style="danger" %}
Soha ne kerüljön be commitba, issue-ba, PR-be vagy képernyőképre valódi Neptun-kód, jelszó, 2FA kulcs, Bearer token, munkamenet- vagy `devicecookie-*` süti, személyes `.ics` exportlink, vagy nyers válasz valódi jegyekkel és üzenetekkel (`CONTRIBUTING.md`). Példákban `ABC123` és `minta.hallgato` szerepeljen. Biztonsági hibát ne nyilvános issue-ban jelents, hanem a GitHub Security Advisories oldalon vagy a `SECURITY.md` címén.
{% endhint %}

## Fenyegetési modell dióhéjban

| Mit védünk | Ellen | Hogyan |
| --- | --- | --- |
| Jelszó és tokenek lemezen | másik app, ellopott biztonsági mentés | Android KeyStore, `allowBackup="false"` |
| Jelszó az átvitelben | közbeékelődéses támadás (MITM) | platform TLS ellenőrzés, https-only URL-ek |
| Jelszó rossz címre küldése | hamisított intézménylista, elgépelt URL | URL-validáció |
| Zárolt telefon | kíváncsi kéz | biometrikus / PIN zár |
| Fiók felfüggesztése | ismételt rossz belépés | `CredentialsRejected`, `LoginBackoffUntil`, kliens-oldali visszatartás |
| Naplók | jelszó vagy token kiszivárgása | allowlist alapú fejlesztői oldal, redakció |
| Backup fájl | hamisított `.nhnk` | allowlist és tartományellenőrzés |
| Üzenet HTML | adathalász link | séma-szűrés és címke-egyeztetés |
| Frissítés | kicserélt APK | host- és útvonal-ellenőrzés, SHA-256, Android aláírás |

## TLS és hálózat

### Alap: a platform ellenőrzése

A `NeptunCerts` (`lib/API/api_coms.dart`) egy `HttpOverrides`, amely **szándékosan nem** írja felül a tanúsítvány-ellenőrzést. Csak a kapcsolódási időkorlátot állítja 20 másodpercre:

```dart
@override
HttpClient createHttpClient(SecurityContext? context) {
  // Certificate validation is left at the platform default on purpose:
  // accepting any certificate here would expose the Neptun password to MITM.
  final client = super.createHttpClient(context);
  client.connectionTimeout = const Duration(seconds: 20);
  return client;
}
```

Ezt az `_APIRequest` minden kérés előtt beállítja (`HttpOverrides.global = NeptunCerts.getCerts()`), weben kihagyja. A kérések időkorlátja: 45 másodperc a válasz kezdetéig (`neptunRequestTimeout`), és legfeljebb 3 perc a törzs letöltésére (`neptunBodyTimeout`).

{% hint style="warning" %}
Ne adj hozzá `badCertificateCallback`-et vagy bármilyen "minden tanúsítványt elfogadok" kivételt. A projekt története ezzel indult: az eredeti kód mindent vakon elfogadott, és ezt cserélte a mostani platform-ellenőrzésre.
{% endhint %}

### Csomagolt tanúsítványok

Két nyilvános CA-t tölt be az app (`lib/tls_certs_io.dart`, `installBundledIntermediateCerts()`), mert egyes szerverek hibásan állítják be a láncot, vagy a régi telefonok nem ismerik a gyökeret. Mindkettő megtartja a gazdagép-, lejárat- és aláírás-ellenőrzést.

| Tanúsítvány | Miért kell | Hol van |
| --- | --- | --- |
| Sectigo OV R36 (köztes CA) | a Semmelweis `neptunweb.semmelweis.hu` nem küldi el a láncában | `assets/certs/sectigo_ov_r36.pem` |
| HARICA TLS RSA Root CA 2021 (gyökér) | az ELTE a GEANT/HARICA láncon van, amit az Android 11 és régebbi telefonok gyökértára nem ismer | `harica2021RsaRootPem` az `lib/API/elte_http_client_io.dart` fájlban |

A tanúsítványok az alapértelmezett `SecurityContext`-be kerülnek (`registerIntermediateCertBytes`). A HARICA gyökér ezen felül az ELTE login saját kliensében is ott van (`createElteHttpClient()`), hogy a belépés akkor is menjen, ha az alkalmazás szintű regisztráció elbukott. Web alatt a `tls_certs_stub.dart` üres.

{% hint style="info" %}
A `SECURITY.md` csak a Sectigo köztes CA-t említi kivételként. A kód az ELTE miatt a HARICA gyökeret is app-szinten megbízhatónak veszi. Ha új CA-t veszel fel, a `SECURITY.md`-t is frissítsd.
{% endhint %}

### Intézmény-URL ellenőrzés

Ahova a jelszó megy, annak ellenőrzöttnek kell lennie. Két validátor van, és nem teljesen egyformák:

| Validátor | Hol | Mit követel meg |
| --- | --- | --- |
| `InstitutesRequest.isAcceptableInstituteUrl` | `lib/API/api_coms.dart` | `https`, nincs felhasználó:jelszó, nincs a 443-tól eltérő port, valódi DNS-név (legalább egy pont, nem IP-cím, nem csak számok), szabályos címkék. A letöltött intézménylistára és a `Fallbacks` tömbre fut |
| `PageDTO.isValidCustomNeptunUrl` | `lib/Pages/setup_page.dart` | `https`, nincs felhasználó:jelszó, van pont a hostban, van legalább egy útvonal-szegmens. A kézzel megadott URL-re fut |

{% hint style="warning" %}
A két ellenőrzés nem egyformán szigorú. A kézzel beírt címet a `PageDTO.isValidCustomNeptunUrl` (`lib/Pages/setup_page.dart`) nézi: `https`, nincs benne felhasználói adat, a gazdagépnévben van pont, és van útvonal. IP-címet (például `https://10.0.0.1/hallgato`) és egyedi portot így elfogad. A `SECURITY.md` mindkét útra a szigorúbb `isAcceptableInstituteUrl` szabályait írja le.
{% endhint %}

Szerverváltásnál (`InstituteFailover`) csak a tárolt URL hostját cseréli az app, és csak olyan hostra, amelyik JSON-nal válaszol a próbahívásra, HTML-lel nem (`_isAlive`).

### HTML válasz hibaként

Ha a Neptun-szerver JSON helyett HTML oldalt ad (`<!DOCTYPE html` vagy `<html`), a közös szállító hibát ad vissza, nem próbálja értelmezni. ELTE-nél ez az érvényét vesztett munkamenet jele (`looksLikeHtmlPage`, `isTopLevelAuthFailure`), mert a portál bejelentkező oldalra irányít át.

### Az ELTE login

Az `ElteOuterLogin` (`lib/API/elte_outer_login.dart`) csak az `isElteUrl()` szerinti hostokra dolgozik: `neptun.elte.hu` és a `*.neptun.elte.hu`. Az átirányításokat legfeljebb 10 ugrásig követi (`_maxRedirectHops`), és minden ugrásnál újra ellenőrzi, hogy a cél ELTE-host-e, és `https`-e a POST. A saját sütitároló (`ElteCookieJar`) kezeli a vesszővel összefűzött `Set-Cookie` fejléceket. A munkamenet-megújítás nem indít háttérből új ELTE belépést tárolt TOTP titok nélkül.

## Hitelesítő adatok tárolása

A titkos adatok a `flutter_secure_storage` v11-ben vannak, Androidon `RSA/ECB/OAEPWithSHA-256AndMGF1Padding` kulccsal csomagolt `AES/GCM/NoPadding` titkosítással az `AndroidKeyStore`-ban. A konstruktor opciói (`lib/storage.dart`):

```dart
static const _secureStorage = FlutterSecureStorage(
  aOptions: AndroidOptions(
    resetOnError: true,
    migrateOnAlgorithmChange: false,
    migrateWithBackup: false,
  ),
);
```

Az `android:allowBackup="false"` és `android:fullBackupContent="false"` kikapcsolja az Android felhős automatikus mentését, így a titkosított állományok nem kerülnek fel külső tárhelyre. A tár tartalmát és a kulcsneveket az `allapot-es-tarolas.md` írja le.

Amire módosításkor figyelj:

* **Ne tegyél titkot a `SharedPreferences`-be.** A `LocalBackupService` tiltólistája is tartalmazza a titkos kulcsneveket (`neptun_password`, `neptun_jwt_token`, `neptun_refresh_token`, `neptun_session_cookie`, `neptun_ics_url`, `neptun_totp_secret`), de ez csak védőháló.
* **A titkot ne olvasd a build metódusban.** Használd a `DataCache.hasTotpSecret()`-et, ha csak a létezése kell.
* **Kijelentkezéskor mindennek el kell tűnnie.** A `DataCache.fullCleanReset()` a `SharedPreferences`-t, a `FlutterSecureStorage`-t és a KeyStore aliasokat is törli (`hardResetSecureStorage`). Ha új titkot vezetsz be, a törlés listájára is vedd fel.
* **A sérült tár nem akaszthatja meg az appot.** A `MainActivity` indításkor ellenőrzi, hogy a v11 tár visszafejthető-e (`isV11StoreHealthy`), és ha nem, törli (lásd `allapot-es-tarolas.md`).
* **Kompatibilitás.** A régi v9 titkosítású bejegyzéseket a `readLegacyV9SecureStorage` menti át, a sima `Password`/`AccessToken` kulcsokat a `_loadSecure()` helyezi át.

A jelszavas belépés védelme külön is van: a `CredentialsRejected` jelző és a `LoginBackoffUntil` a Neptun-fiók védelmét szolgálja (egy elutasított jelszó ismételt próbálása a fiók felfüggesztéséhez vezethet), a belépési oldalon pedig `PageDTO.loginCooldownSeconds` kliens-oldali visszatartást ad három sikertelen próba után (15 másodperctől kezdve megduplázódik, legfeljebb 300 másodpercig). A háttérből sosem indul új belépés elutasított jelszóval.

## Biometrikus / PIN zár

A zár a `lib/biometric_lock.dart` fájlban van (`BiometricLock`, `BiometricLockGate`), a natív rész a `MainActivity.authenticateUser()`.

* A `Splitter` a bejelentkezett felhasználót a `BiometricLockGate`-en át engedi a főoldalra. Ha a `shouldRequireLock()` igaz (be vagy lépve, nem demó, a **Biometrikus / PIN zárolás** be van kapcsolva, ez alapból igen) és a munkamenet még nincs feloldva, a zárolt képernyő jelenik meg, és a `BiometricPrompt` indul.
* Android 11 felett (`R`) a `BiometricPrompt` `BIOMETRIC_STRONG`, `BIOMETRIC_WEAK` és `DEVICE_CREDENTIAL` jogosultságot is elfogad, így az ujjlenyomat, az arc és a képernyőzár (PIN, minta) is jó. Régebbi és gyártói rendszereken `KeyguardManager` alapú tartalék van (`launchConfirmDeviceCredential`).
* A zár **15 perc háttérben töltött idő után** újra zár (`_relockAfter`, a `paused` és `resumed` életciklus-állapotból számolva).
* Ha az eszközön nincs beállítva képernyőzár, az `authenticate()` `true`-t ad, hogy a felhasználó ne zárja ki magát.
* **Fail-closed.** Ha a natív plugin hiányzik (`MissingPluginException`) vagy hibázik (`PlatformException`), az `authenticate()` `false`-t ad, így az app zárva marad. Az `isDeviceSupported()` ugyanakkor hiányzó pluginnál "nem támogatott"-ot ad, ezért az `authenticate()` közvetlenül a csatornát kérdezi, nem ezt a függvényt, különben a zár pont akkor oldana fel, amikor nem tud futni.
* Fiókváltás után az új fiók nem kér újra azonosítást (`BiometricLock.markSessionUnlocked()`), kijelentkezéskor a munkamenet-feloldás törlődik (`resetSession()`).

{% hint style="info" %}
A zár a **felületet** védi, nem titkosít. A KeyStore kulcsok nincsenek felhasználói azonosításhoz kötve, mert a WorkManager feladatoknak és a widgeteknek zárolt képernyő mellett is olvasniuk kell a hitelesítő adatokat (ezt a `BiometricLock` osztály kommentje is rögzíti). Új funkciónál ne feltételezd, hogy a biometrikus zár a tár tartalmát védi.
{% endhint %}

## TOTP titkos kulcs és a hitelesítő oldal

Az opcionális 2FA titkos kulcs a `neptun_totp_secret` kulcson van a biztonságos tárban. Két felhasználása van:

1. **Automatikus belépés.** Ha van tárolt kulcs, a belépés és a munkamenet-megújítás maga válaszol a kétlépcsős kérdésre (`Totp.generate(secret)` az `InstitutesRequest._tryModernLogin`-ban és az ELTE folyamatban), így nem kér kódot minden újrabelépéskor.
2. **Beépített kódgenerátor.** Az **2FA kódgenerátor** oldal (`lib/Pages/authenticator_page.dart`) ugyanazt a kulcsot használja, és élő kódot mutat visszaszámlálóval.

A `Totp` osztály (`lib/API/totp.dart`) RFC 6238 szerint HMAC-SHA1-et használ, alapból 6 számjeggyel és 30 másodperces periódussal. A base32 dekódolás tűri a szóközt és a kötőjelet.

Amit tudnod kell:

* A kulcs elrejtése és kiolvasása a biztonságos tárra épül. A kulcs megjelenítése és a QR-export előtt az oldal biometrikus azonosítást kér, ha a zár be van kapcsolva (`_revealAndExportSecret`).
* A felhasználónak az oldal ki is írja: a kulcs elmentése a kétlépcsős védelmet ezen a készüléken gyakorlatilag egylépcsőssé teszi ("Figyelem: ha elmented a kulcsot ..."). Ne változtasd meg úgy a folyamatot, hogy ez a figyelmeztetés eltűnjön.
* A kulcs nem kerül a `.nhnk` mentésbe, és fiókváltáskor a `SavedAccount.totpSecret` mezőben a biztonságos tárban utazik.
* A bekérő popup a 16 karakternél rövidebb kulcsot nem fogadja el (`usableTotpSecret`), mert egy félig begépelt kulccsal elküldött kód egy belépési kísérletet égetne el.

## Naplózás, nyomkövetés és a fejlesztői oldal

A cél: egy hibajelentéshez elég adat legyen, de jelszó, token vagy személyes adat ne.

| Eszköz | Hol | Mit tárol | Védelem |
| --- | --- | --- | --- |
| `NetTrace` | `lib/startup_trace.dart` | az utolsó 200 hívás: módszer, host, útvonal, státusz, idő, méret | A `record()` az egész `Uri`-t kapja, de csak a hostot és az útvonalat őrzi meg. Lekérdezési string, felhasználói adat, fejléc és törzs nincs a `NetEntry` mezői között, tehát a felület sem tudja kirajzolni. Az önhitelesítő linkeknél (`redactUrl: true`) host és útvonal is `(redacted)`. Kijelentkezéskor ürül |
| `DevLog` | `lib/dev/dev_mode.dart` | az utolsó 400 jelentős sor (hibák, 400 feletti státuszok) | csak memória, a folyamattal együtt megszűnik, lemezre nem íródik |
| `KeyPolicy` | `lib/dev/dev_diagnostics.dart` | a `SharedPreferences` kulcsainak osztályozása | három szint: `hidden` (soha nem listázott, pl. `Password`, `AccessToken`, `Username`, `URL`, `neptun_*`, `devicecookie_*`), `opaque` (név, típus, méret, érték nélkül) és `open` (név és érték). Az `open` szint engedélylista (`SETTING_`, `CONFIG_` előtagok és néhány pontos kulcs), tehát egy új kulcs alapból `opaque`, nem szivárog |
| `DiagLog` | `lib/API/diag_log.dart` | lépésnapló az ELTE belépéshez | Csak ha a build `--dart-define=NHNK_DEBUG_LOG=true` értékkel készült (csak a `prerelease.yml` teszi). Egyébként a `enabled` fordítási idejű `false`. Naplóz formát, nem tartalmat, és a `sanitize()` eltávolítja a regisztrált titkokat, JWT-t, GUID-ot, e-mailt, hosszú tokent, Neptun-kódot és minden lekérdezési stringet |
| `MailAlertLedger` napló | `lib/mail_alert_ledger.dart` | döntések az üzenetértesítésről | csak 8 karakterre rövidített azonosítók és darabszámok, tárgy és feladó nincs benne |

A fejlesztői oldal (`DeveloperPage`) alapból rejtett: a **Névjegy** oldalon a verziószámra 7-et kell koppintani (`DevMode.registerTap()`). A mód kikapcsolásakor a `NetTrace` és a `DevLog` is törlődik, hogy ne maradjon böngészhető előzmény.

{% stepper %}
{% step %}
### Új hálózati hívás naplózása

Használd a `NetTrace.record(uri, ms, ...)` hívást a teljes `Uri`-val. Ne építs saját naplósort a hívási helyen.
{% endstep %}
{% step %}
### Önhitelesítő cím

Ha a cím maga is hitelesít (mint az `.ics` exportlink), add meg a `redactUrl: true` paramétert, és tartsd a biztonságos tárban.
{% endstep %}
{% step %}
### Új tárolt kulcs

Alapból `opaque`. Csak akkor vedd fel a `KeyPolicy` engedélylistájára, ha az érték biztosan nem személyes adat.
{% endstep %}
{% endstepper %}

## Mentés (`.nhnk`) mint nem megbízható bemenet

Egy `.nhnk` fájlt valaki más is a kezedbe adhat, ezért a visszaállítás (`LocalBackupService`, `lib/local_backup.dart`) nem "mindent, kivéve a hitelesítő adatot" elven megy, hanem **engedélylistából**:

* Csak a `_toggleKeys` és néhány felsorolt kulcs (`FontScale`, `DegreeCreditTarget`, `SETTING_BackgroundGradeCheckMinutes`, `SETTING_UserWeekOffset` stb.) állítható vissza, mindegyiknél típus- és tartományellenőrzéssel (`sanitizePreference`). A `URL`, `Username`, `HasLogin` és hasonló kulcsok nem nevük miatt, hanem azért tilosak, mert egy hamisított fájl átirányíthatná a jelszót.
* A mentés nem tartalmaz jelszót, tokent vagy 2FA kulcsot, és a `_forbiddenCredentialKeys` miatt nem is írhatók vissza.
* A letöltött témák: legfeljebb 50 db, egyenként legfeljebb 64 KB (`_maxThemes`, `_maxThemeBytes`), és használhatónak kell lenniük.
* A fájl legfeljebb 128 MB (`maxBackupBytes`), egy fénykép legfeljebb 8 MB (`maxPhotoBytes`).
* A ZH-fényképek a fájlnév `_safeBasename` tisztítása után a saját `exams` mappába kerülnek vissza, és egy ZH csak ott lévő fájlra mutathat (`_isInsideDir`). Így egy mentés nem irányíthat az app által olvasható más fájlra, amit a következő export bemásolna.

Fiókváltásnál az `AccountStore` is ezt a formátumot használja a fiók saját adatának tárolására, ezért a jelszavak ott a biztonságos tárban vannak, nem ebben a fájlban.

## Biztonságos linkkezelés az üzenetekben

A Neptun-üzenetek HTML-jét mások írják. A `HtmlMessageView` (`lib/Misc/html_message_view.dart`) nem rendereli a HTML-t, hanem néhány jelölést (`<br>`, `<b>`, `<i>`, `<u>`, `<a>`, sima linkek) szövegszálakká alakít, a többit levágja.

* `safeUri()` csak `http`, `https` és `mailto` sémát enged. Az `intent:`, `tel:`, `sms:`, `market:` és hasonlók `null`-t adnak, így nem nyílnak meg.
* `labelMismatch()` igazat ad, ha a látható szöveg egy másik oldalnak látszik, mint ahová a link visz (például a felirat `neptun.elte.hu`, a cél valami más). Ilyenkor megerősítő ablak jön (**Megnyitás** / **Mégse**), a link csak akkor nyílik meg.
* A linket mindig külső alkalmazásban nyitja (`LaunchMode.externalApplication`).

## Biztonságos frissítés

A `lib/Misc/auto_updater.dart` (`AppUpdater`) csak a `github` flavorban él (`isSupported`: Android és a `NHNK_DISTRIBUTION` nem `playstore`). A Google Play tiltja az önfrissítő APK-t, ezért a `playstore` build nem is kéri a `REQUEST_INSTALL_PACKAGES` jogosultságot (az csak az `android/app/src/github/AndroidManifest.xml` fájlban van).

A folyamat és az ellenőrzések:

1. Naponta legfeljebb egyszer kérdezi a GitHub API-t (`ObsoleteAppVerUpdateCacheTime`, 24 óra), hálózat nélkül nem. A kérés 15 másodperces időkorlátos.
2. A kiadás eszközei közül az eszköz ABI-jának megfelelő APK-t választja (`selectApkAsset`: `arm64-v8a`, `armeabi-v7a`, `x86_64`, vagy `universal`).
3. **Cím-ellenőrzés.** A letöltési cím a JSON-ból jön, ezért ellenőrzi (`isTrustedDownloadUrl`): `https`, a host pontosan `github.com`, nincs felhasználói rész, és az útvonal `/Bali0531-RC/NHNK/releases/download/` előtaggal kezdődik. A `repoOwner` és `repoName` konstansoknak ehhez a forkhoz kell tartozniuk, mert más kulccsal aláírt APK nem telepíthető fölé.
4. **Letöltés** időkorláttal (`dio`: 20 másodperc kapcsolódás, 60 másodperc fogadás).
5. **Ellenőrzőösszeg.** Ha a kiadásban van `SHA256SUMS.txt`, az app a letöltött APK SHA-256 értékét összeveti vele (`_verifyChecksum`). Eltérés, hiányzó bejegyzés vagy nem megbízható cím esetén törli a fájlt, és nem telepít. Ha a kiadásban nincs ilyen fájl (régebbi kiadások), telepít.
6. Az Android a végén eleve elutasítja a más kulccsal aláírt csomagot.

A verziók összevetése (`isNewerVersion`) számonként történik. A `Generic.getAppUpdateHelper()` és a `appMinimumAllowedVersion.json` kényszerfrissítésre készült, de jelenleg nincs hívója.

A Google Play buildben a Play saját rugalmas frissítése fut (`in_app_update`, a `main_page.dart` indításában), ha a telepítés forrása az áruház.

## Az Android csomag szintje

* **Jogosultságok.** A `main` manifest kivesz mindent, ami függőségekből beszivárogna és a Play szabályzatát sértené: `READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO`, `READ_MEDIA_AUDIO`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SHORT_SERVICE` (`tools:node="remove"`). A gyártói "védett appok" képernyők felismeréséhez csomagnevek vannak a `<queries>` blokkban, `QUERY_ALL_PACKAGES` nélkül.
* **Exportált komponensek.** A widget providerek és a receiverek `exported="false"`. Az `exported="true"` a `MainActivity` (indítóikon) és a `NextClassTileService`, ez utóbbi a `BIND_QUICK_SETTINGS_TILE` rendszerjogosultsághoz kötve. Az `android:enabled="false"` miatt a csempe alapból ki van kapcsolva, és a `LiveClassManager` kapcsolja be.
* **Aláírás.** A Gradle megtagadja a kiadási build készítését kiadási aláírókulcs nélkül (`GradleException`, kivéve a `NHNK_ALLOW_DEBUG_SIGNED_RELEASE` környezeti változóval), hogy ne készülhessen véletlenül debug-aláírású kiadás. A kulcs a `key.properties` fájlból vagy a `NHNK_KEYSTORE*` környezeti változókból jön.
* **CI.** A `.github/workflows/release.yml` aláírja és ellenőrzi az APK-kat (`apksigner verify --print-certs`), ellenőrzi, hogy a `github` build tartalmazza, a `playstore` build pedig ne tartalmazza a `REQUEST_INSTALL_PACKAGES` jogosultságot, és `SHA256SUMS.txt`-et készít a kiadáshoz. A SECURITY.md szerint a használt GitHub Actions lépések teljes commit SHA-ra vannak rögzítve (a `setup-flutter` lépésnél ez látszik is).
* **Tartalomvédelem.** A fiók-pillanatképek a natív oldalon is a fiókhoz kötöttek: a widget és az élő óra csak akkor mutat adatot, ha a pillanatkép `account` és `institution` mezője egyezik a bejelentkezett fiókkal.

## Ellenőrzőlista módosításhoz

* Új hálózati hívás: a közös szállítón menjen át (időkorlát, failover, megújítás, naplózás), és ne naplózz URL-t vagy törzset.
* Új titok: biztonságos tár, törlés a `fullCleanReset`-ben, tiltólista a mentésben, `hidden` a `KeyPolicy`-ban.
* Új beállítás, amit a mentés is vihet: engedélylista és tartományellenőrzés a `sanitizePreference`-ben.
* Új külső link vagy fájl: séma-szűrés, és hogy csak a repó saját mappájából tölthessen (lásd `whats_new.dart`: `isTrustedWhatsNewUrl`).
* Új natív komponens: `exported="false"`, kivéve ha a rendszernek kell elérnie.
