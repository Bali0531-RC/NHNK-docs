# CI és kiadás

A GitHub Actions workflow-k a `.github/workflows/` mappában vannak. Négy van, mindegyiknek más a dolga:

| Fájl | Neve a GitHubon | Mikor fut | Mit csinál |
| --- | --- | --- | --- |
| `betabuild.yml` | Beta Build | `main` ágra push, `main`-re nyitott pull request | Debug APK-t épít, nem ír alá, nem publikál. |
| `prerelease.yml` | Signed Pre-release | kézzel indítva | Aláírt `github` flavoros APK-kat épít, és GitHub előkiadásként publikálja. |
| `release.yml` | Release | `v*` címke push | Aláírt APK-kat és `.aab`-t épít, GitHub kiadást készít, feltölti a Google Playre. |
| `ios-assign.yml` | Assign iOS issues and PRs | issue és PR nyitás, szerkesztés, címkézés | Az iOS-t érintő issue-kra és PR-ekre ráteszi az iOS karbantartót. |

A GitLabon van egy tükör is (`nhnk/NHNK`). A `.gitlab-ci.yml` csak a GitLab biztonsági vizsgálatait kapcsolja be (titokkereső, függőség-vizsgáló, SAST). Build és kiadás ott nincs, a GitHub marad az elsődleges forrás. A Flutter / Dart kódot a GitLab SAST nem fedi le, így arra csak a titokkereső vonatkozik.

## Közös szabályok

* Minden workflow `FLUTTER_VERSION: 3.47.7` értéket használ. Flutter-frissítésnél mindhárom build workflow-ban át kell írni.
* A harmadik féltől származó Action-ök teljes commit SHA-ra vannak rögzítve (a verzió megjegyzésben van mellette), ez az ellátási lánc védelme.
* A build szándékosan két helyre oszlik: a fordítás a saját üzemeltetésű, eldobható virtuális gépen (`self-hosted`, címke: `nhnk-vm`) fut, az aláírás viszont csak GitHub által üzemeltetett futtatón (`ubuntu-latest`). Az igazi kulcs így sosem kerül a saját gépre.
* A saját futtató képe előre telepített toolchaint tartalmaz. A workflow összeveti a kép `NHNK_CI_IMAGE_FLUTTER` változóját a `FLUTTER_VERSION` értékével, és ha nem egyeznek, figyelmeztet, majd arra a jobra letölti a kért Fluttert. A kép a workflow szerint Flutter-emelés után nagyjából fél órán belül újraépül.

## `betabuild.yml`: Beta Build

Triggerek:

* `push` a `main` ágra,
* `pull_request` a `main` ágra.

Mindkettőnél van `paths-ignore`: a `**.md`, a `LICENSE`, az `API-DOCS/**`, az `nhnk-web`, az `ios-app/**`, a `.github/ISSUE_TEMPLATE/**`, a `.github/release-notes/**` és a `.github/FUNDING.yml` módosítása nem indítja. A push ágon ezen felül kimarad a `universityNameUrlPairs.json` is.

Jogosultság: csak olvasás (`contents: read`). Egyidejűség: ugyanarra az ágra érkező újabb futás megszakítja a régit (`cancel-in-progress`).

Egy job van, `build_android`, 60 perces időkorláttal:

* Futtató: push esetén a saját `nhnk-vm`, pull requestnél a GitHub `ubuntu-latest`. Idegen PR kódja így nem fut a saját gépen. A workflow megjegyzése szerint ez kényelem, nem a biztonsági határ: egy fork PR átírhatja a fájlt, a határt a külső közreműködők jóváhagyási kötelezettsége és az eldobható VM adja.
* Lépések: kód letöltése, (GitHub-os futtatón) Java 21 Temurin és Flutter telepítése, `flutter doctor`, `flutter pub get`, majd:

```bash
flutter build apk --debug --no-shrink --flavor github --dart-define=NHNK_DISTRIBUTION=github
```

* Kimenet: a `beta-build` nevű artifact a `build/app/outputs/flutter-apk/` mappából.

{% hint style="warning" %}
A Beta Build nem futtatja az `flutter analyze` és a `flutter test` parancsot. Ezeket a PR-nál neked kell helyben lefuttatnod.
{% endhint %}

## `prerelease.yml`: Signed Pre-release

Olyan tesztbuild kell, amit valakinek oda lehet adni, de nem hivatalos kiadás? Erre való. Nem érinti a Google Playt.

Trigger: csak `workflow_dispatch` (Actions, Signed Pre-release, Run workflow, ágválasztás). Egy bemenete van: `note`, ez a kiadás leírásába kerül "Mit tesztelj" címmel. Egyidejűség: ágonként egy futás, a futó nem szakad meg.

### Job `build` (saját VM, titkok nélkül)

1. `flutter pub get`
2. `flutter analyze --no-pub --no-fatal-infos`
3. `flutter test --no-pub`
4. Két release build `NHNK_ALLOW_DEBUG_SIGNED_RELEASE=1` mellett (az aláírás csak a következő jobban lesz igazi): egy ABI-nként bontott (`--split-per-abi`) és egy univerzális, mindkettő `--flavor github`, `--dart-define=NHNK_DISTRIBUTION=github` és `--dart-define=NHNK_DEBUG_LOG=true` kapcsolóval.
5. Az eredmény az `unsigned/` mappába kerül `BUILD-SHA256SUMS.txt` fájllal, és feltöltődik `unsigned-prerelease` néven, 1 napos megőrzéssel.

Az `NHNK_DEBUG_LOG` csak itt van bekapcsolva. Így a tesztelő a bejelentkező képernyőn le tudja másolni vagy el tudja menteni a megtisztított naplót.

### Job `sign_and_publish` (GitHub futtató, `release` environment)

1. Letölti az artifactot.
2. A keystore-t a `ANDROID_KEYSTORE_BASE64` titokból dekódolja egy ideiglenes fájlba. Ha a titok hiányzik, a job hibával leáll.
3. Minden APK-t aláír az `apksigner`rel (`ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`), a 16 KB-os `.so` igazítást megtartva (`--alignment-preserved`), és a `zipalign -c -P 16 4` ellenőrzi. A keystore fájl a lépés végén törlődik.
4. Ellenőrzi, hogy egyik APK sem debug aláírású (`CN=Android Debug`).
5. Elnevezi a fájlokat: `NHNK-<címke>-<abi>.apk` (`armeabi-v7a`, `arm64-v8a`, `x86_64`) és `NHNK-<címke>-universal.apk`, majd `SHA256SUMS.txt`-t készít.
6. `gh release create --prerelease` hívással publikál.

A címke formája `beta-ÉÉÉÉHHNN-ÓÓPP-<rövid sha>` (UTC idő). A `beta-` kezdet miatt nem illeszkedik a `release.yml` `v*` triggerére, és mivel a GitHub `/releases/latest` végpontja előkiadást nem ad vissza, az appba épített frissítő sosem ajánl fel tesztbuildet.

Az előkiadás ugyanazzal a kulccsal van aláírva, mint a hivatalos kiadások, ezért egy meglévő NHNK fölé telepíthető. Visszalépni nem lehet (`versionCode`).

## `release.yml`: Release

Trigger: `v*` mintájú címke push. Van `workflow_dispatch` is, de a `build` job csak akkor fut, ha a ref címke (`startsWith(github.ref, 'refs/tags/')`), így kézi indítással nem készül kiadás.

### Job `build` (saját VM, titkok nélkül)

1. `flutter pub get`
2. `flutter analyze --no-pub --no-fatal-infos`
3. Három build, `NHNK_ALLOW_DEBUG_SIGNED_RELEASE=1` mellett:

```bash
flutter build apk --release --split-per-abi --flavor github --dart-define=NHNK_DISTRIBUTION=github
flutter build apk --release --flavor github --dart-define=NHNK_DISTRIBUTION=github
flutter build appbundle --release --flavor playstore --dart-define=NHNK_DISTRIBUTION=playstore
```

4. Gyűjtés az `unsigned/` mappába (`BUILD-SHA256SUMS.txt`-vel), feltöltés `unsigned-release` néven, 1 napos megőrzéssel.

{% hint style="warning" %}
A `release.yml` build jobja csak elemez, tesztet nem futtat. A kiadás előtt a `flutter test` legyen zöld helyben vagy a `prerelease.yml` futásán.
{% endhint %}

### Job `sign_and_publish` (GitHub futtató, `release` environment, `contents: write`)

1. **Kód és artifact.** Teljes előzménnyel tölti le a repót (`fetch-depth: 0`), hogy a kiadási jegyzet az előző címkéből levezethető legyen.
2. **Aláírás.** Ugyanaz, mint az előkiadásnál az APK-knál. Az `.aab`-t a `jarsigner` írja alá: előbb kiveszi a debug aláírás fájljait (`META-INF/*.SF`, `*.RSA`, `*.EC`, `*.DSA`, `MANIFEST.MF`), utána aláír a kulccsal.
3. **Debug aláírás kizárása.** Minden APK-n `apksigner verify --print-certs`, az `.aab`-n `jarsigner -verify` és `keytool -printcert`. Ha bárhol `CN=Android Debug` szerepel, a job leáll.
4. **Engedély-ellenőrzés.** A `github` APK-nak tartalmaznia kell a `REQUEST_INSTALL_PACKAGES` engedélyt (különben a beépített frissítő csendben nem működne), a `playstore` `.aab` manifestjében pedig nem szerepelhet (különben a Play visszautasítja).
5. **Elnevezés.** `NHNK-<verzió>-<abi>.apk`, `NHNK-<verzió>-universal.apk` és `NHNK-<verzió>-playstore.aab`, ahol a verzió a címke `v` nélkül. A `SHA256SUMS.txt` az összes `.apk` és `.aab` ellenőrzőösszegét tartalmazza.
6. **GitHub kiadás.** Ha a kiadás még nincs meg, `gh release create`, egyébként `gh release upload --clobber` és `gh release edit`. A cím `NHNK <címke>`.
7. **Google Play.** Lásd lejjebb.

A kiadás szövege: ha van `.github/release-notes/<címke>.md`, az kerül bele változtatás nélkül. Ha nincs, a "Mi változott" fejléc alá az előző címke óta készült commitok tárgysorai kerülnek (`git log --no-merges`). Mindkét esetben a végére fűződik a `.github/release-body.md` tartalma (melyik fájl kell, telepítési útmutató).

### Az aláírás: hol és hogyan

Az aláírás kizárólag a GitHub által üzemeltetett futtatón történik, a `release` environment védelme alatt. A saját VM csak egy eldobható debug kulccsal írja alá a buildet, ezt az `apksigner` a következő jobban lecseréli.

A titkok neve (az értékeik sosem szerepelnek a repóban):

| Titok | Mire való |
| --- | --- |
| `ANDROID_KEYSTORE_BASE64` | A keystore base64 kódolva. |
| `ANDROID_KEYSTORE_PASSWORD` | A keystore jelszava. |
| `ANDROID_KEY_ALIAS` | A kulcs aliasa. |
| `ANDROID_KEY_PASSWORD` | A kulcs jelszava. |
| `PLAY_STORE_SERVICE_ACCOUNT_JSON` | A Play Console szolgáltatásfiók JSON-ja a feltöltéshez. |

A keystore ideiglenes fájlba (`$RUNNER_TEMP/release.jks`) dekódolódik, és az aláírás után törlődik. Ha az `ANDROID_KEYSTORE_BASE64` hiányzik, a job hibával áll le, mert debug aláírású kiadás nem telepíthető frissítésként.

A Gradle oldalán is van védelem: kulcs nélkül `release` buildet nem készít, csak az `NHNK_ALLOW_DEBUG_SIGNED_RELEASE` kapcsolóval (lásd [Fejlesztői környezet](kornyezet.md)).

## Verziókezelés

A verziót a `pubspec.yaml` `version:` sora adja:

```yaml
version: 2.1.2-dev+51
```

* A `+` előtti rész a verziónév (`versionName`). A `-dev` utótag a fejlesztés alatt álló, még ki nem adott verziót jelzi.
* A `+` utáni szám a build szám, ebből lesz a `versionCode`. Frissítésként csak nagyobb `versionCode` telepíthető, ezért minden kiadásnál nőnie kell.
* A `--split-per-abi` buildeknél a Flutter ABI-nként eltolja a `versionCode` értékét. A 2.1.2 QA jegyzet szerint az 50-es build számú arm64 APK `versionCode`-ja 2050 volt.

A `lib/whats_new.dart` a `releaseVersionOf` függvénnyel a `2.1.2-dev+51` és a `2.1.2+51` értéket is `2.1.2`-nek tekinti. Ezért a `-dev` build már a készülő kiadás újdonságait mutatja.

Egy kiadás menete, ahogy a git történet mutatja (például a `chore: release 2.1.1 (#17)` commit):

{% stepper %}
{% step %}
### A verzió átírása
A `pubspec.yaml`-ban a `-dev` utótagot kiveszed, és a build szám nő (például `2.1.2+51`).
{% endstep %}

{% step %}
### Tartalom előkészítése
Elkészül a `whats-new/<verzió>.json` és bekerül az `index.json`-ba (lásd lejjebb), valamint a `.github/release-notes/v<verzió>.md` (lásd lejjebb).
{% endstep %}

{% step %}
### Merge a `main` ágra
Az újdonság-tartalmat az app közvetlenül a `main` ágról olvassa, ezért ennek a kiadás előtt fent kell lennie.
{% endstep %}

{% step %}
### Címke és push
`v<verzió>` címke (például `v2.1.2`) a `main` megfelelő commitjára. A push elindítja a `release.yml` workflow-t.
{% endstep %}

{% step %}
### Ellenőrzés
A GitHub kiadáson ott van a négy APK, az `.aab` és a `SHA256SUMS.txt`, a Play Console-ban megjelent a produkciós kiadás.
{% endstep %}
{% endstepper %}

A 2.1.1 így ment: a `chore: release 2.1.1 (#17)` commit levette a `-dev` utótagot (`2.1.1-dev+50` → `2.1.1+50`) és hozzáadta a `.github/release-notes/v2.1.1.md` fájlt, a `v2.1.1` címke pedig erre a commitra került. A build szám a kiadáskor nem nőtt, csak utána, a következő `-dev` verzióval.

Kiadás után a `pubspec.yaml` a következő `-dev` verzióra vált. A git történetben a `2.1.1+50` után `2.1.2-dev+51` jött.

## Beépített frissítő (GitHub build)

A `lib/Misc/auto_updater.dart` az `AppUpdater` osztályban kezeli. Csak akkor aktív, ha a platform Android és a `NHNK_DISTRIBUTION` értéke nem `playstore` (`AppUpdater.isSupported`). A `main_page.dart` és az első indítás (`onboarding_steps.dart`) hívja meg.

Menete:

1. Ha nincs internet, nem csinál semmit.
2. Naponta legfeljebb egyszer nézi meg (24 órás gyorsítótár, a `ObsoleteAppVerUpdateCacheTime` kulcs alatt).
3. Lekéri a GitHubról a `https://api.github.com/repos/Bali0531-RC/NHNK/releases/latest` címet (15 másodperces időkorláttal). A `latest` nem ad vissza előkiadást és piszkozatot.
4. A `tag_name` értékből kiszűri a számokat és pontokat (`v2.1.2` lesz `2.1.2`), és számonként összeveti az app verziójával (`isNewerVersion`).
5. Ha újabb van, egy ablak kérdezi meg: **Frissítés elérhető!**, gombjai **Igen** és **Később**.
6. **Igen** esetén kiválasztja az eszköz ABI-jához illő APK-t (`selectApkAsset`): az `arm64-v8a`, `armeabi-v7a`, `x86_64` nevű fájlt, vagy ha egyik sem illik, a `universal` nevűt. A régi Gradle-nevezéktant (`ARM8`, `ARM7`) is felismeri.
7. Letölti a `Neptun_Update.apk` fájlba az ideiglenes mappába, folyamatjelzővel (kapcsolódási időkorlát 20, fogadási 60 másodperc).
8. Ellenőrzi, majd megnyitja a telepítőt (`OpenFilex`).

{% hint style="info" %}
A `-dev` utótagos build (például `2.1.2-dev`) a harmadik számot 0-nak olvassa (`int.tryParse('2-dev')` üres), így a kiadott 2.1.2-t újabbnak látja, és felajánlja a frissítést. Ez fejlesztéskor várt viselkedés.
{% endhint %}

### Hogyan ellenőrzi a frissítést

A letöltési cím egy JSON válaszból jön, ezért nem bízik meg benne vakon:

* **Megbízható cím.** A letöltés csak `https`, `github.com` hoszt, felhasználónév nélküli cím lehet, és az útvonalnak a `/Bali0531-RC/NHNK/releases/download/` előtaggal kell kezdődnie (`isTrustedDownloadUrl`). Más címről a frissítés kimarad.
* **Ellenőrzőösszeg.** Ha a kiadáson van `SHA256SUMS.txt`, az app azt is letölti (ugyanezzel a címszűrővel, 20 másodperces időkorláttal), és összeveti a letöltött APK SHA-256 értékével. Ha az összeg nem egyezik, vagy az APK-hoz nincs sor, vagy a fájl nem tölthető le, a frissítés megáll, a letöltött fájl törlődik, és egy üzenet jelzi: az ellenőrzőösszeg nem egyezik, ezért nem telepítette.
* **Régi kiadások.** Ha a kiadáson nincs `SHA256SUMS.txt` (a korábbi kiadásoknál nem volt), a frissítés ellenőrzőösszeg nélkül is települ.
* **Aláírás.** Az Android a telepítésnél amúgy is elutasítja a más kulccsal aláírt APK-t. Ezért kell a CI-nak mindig ugyanazzal a kulccsal aláírnia.

A `test/updater_security_test.dart` a címszűrőt és a `sha256sum` formátum feldolgozását fedi le. A tulajdonos és a repó neve (`repoOwner`, `repoName`) a kódban rögzített: a frissítő kizárólag ebből a repóból telepít, mert más repó kiadásai más kulccsal vannak aláírva.

## Minimális engedélyezett verzió (`appMinimumAllowedVersion.json`)

A gyökérben lévő fájl három mezőt tartalmaz:

```json
{
  "latestMinimumAllowedVerBuildNum": 40,
  "disableAppMinimumVersion": 39,
  "updatePageJumper": "https://github.com/Bali0531-RC/NHNK/releases/latest"
}
```

A `lib/API/api_coms.dart` `getAppUpdateHelper()` függvénye a `main` ágról a `raw.githubusercontent.com` címen olvassa, és egy `AppUpdateHelper` objektumot ad vissza (`minAppVer`, `minDisableVer`, `updateUrl`). A mezők jelentése a névből és az osztályból: a legkisebb engedélyezett build szám, a build szám, amely alatt az app letiltható, és a frissítési oldal címe.

{% hint style="warning" %}
A kódban jelenleg semmi sem hívja a `getAppUpdateHelper()` függvényt, így ez a fájl ma nem befolyásolja az app működését. A mezők értékeit egyszerű build szám összehasonlításra szánták, de a bekötés nincs meg. Ha a fájlra építesz, előbb ellenőrizd a kódban.
{% endhint %}


## Google Play

A `playstore` flavor `.aab` formátumban készül, mert a Play az új appoknál csak ezt fogadja el. A buildben nincs beépített frissítő és nincs `REQUEST_INSTALL_PACKAGES`.

A feltöltés a `release.yml` végén történik, az `r0adkll/upload-google-play` Action-nel:

* Csomagnév: `hu.bali0531.nhnk.app`.
* Fájl: `dist/NHNK-*-playstore.aab`.
* Sáv és állapot: `production`, `completed`.
* Ha a `PLAY_STORE_SERVICE_ACCOUNT_JSON` titok nincs beállítva, a lépés kimarad, és a workflow csak egy értesítést ír ("skipping automatic Google Play upload").

A Play-es "Mi újdonság" szöveg a `.github/release-notes/<címke>.md` fájlból jön. A fájlban két blokkot keres:

```text
<hu-HU>
Új funkciók és hibajavítások (2.1.1)
• Első pont.
</hu-HU>

<en-US>
New features and fixes (2.1.1)
• First point.
</en-US>
```

Egy blokk legfeljebb 495 karakter lehet (a workflow levágja). Ha a fájl vagy egy blokk hiányzik, ez a tartalék szöveg kerül be: `NHNK <címke> hibajavítások és fejlesztések.` magyarul, `NHNK <címke> bug fixes and improvements.` angolul.

{% hint style="info" %}
Mivel a jegyzetfájl változtatás nélkül a GitHub kiadás szövegébe is bekerül, a `<hu-HU>` és `<en-US>` jelölések ott is megjelennek.
{% endhint %}

Az app Play-ről telepítve a Google beépített frissítőjét használja (`in_app_update` csomag, rugalmas frissítés), naponta legfeljebb egyszer ellenőrizve (`UpdateCacheTime` kulcs), a `lib/Pages/main_page.dart`-ban. A telepítés forrását az app az első indításkor állapítja meg (`installerStore == 'com.android.vending'`), a Play-es értékelés-kérés pedig 14 nap használat után, legfeljebb egyszer jelenik meg, és nem kérdez óra közben vagy közvetlenül előtte.

## Mi újdonság: az újdonság-oldal szerkesztése

Egy frissítés után az app egyszer megmutatja az újdonságokat, és a **Beállítások** → **Névjegy** alatti **Mi újdonság?** oldalon vissza is lehet nézni őket. Egyelőre csak Androidon van. A formátum sima JSON, hogy az iOS-app is felhasználhassa. A részletes leírás a `whats-new/README.md` fájlban van.

Az app a fájlokat közvetlenül a `main` ágról olvassa (`raw.githubusercontent.com/Bali0531-RC/NHNK/main/whats-new/`), ezért egy kiadott verzió szövege utólag, új build nélkül javítható.

### Új kiadás hozzáadása

1. Hozd létre a `whats-new/<verzió>.json` fájlt. A `<verzió>` pontosan a `pubspec.yaml` `version:` értéke a build szám és az utótag nélkül (például `2.2.0`).
2. Vedd fel a verziót az `index.json`-ba:

```json
{
  "versions": ["2.1.2", "2.1.1"]
}
```

3. A képeket és GIF-eket a `whats-new/media/` mappába tedd.
4. Merge a `main` ágra, még a kiadás előtt.

Ha egy verzióhoz nincs fájl, az app csendben marad, és arra a verzióra soha többé nem kérdez rá. Új telepítésnél az app egyébként sem mutat újdonságokat.

Az index bejegyzését a kiadás előtt is felveheted: az app elrejti a saját verzióját meghaladó bejegyzéseket, így a régebbi verziót használók nem látják. Egy `-dev` build már a végleges verzió számát kapja, ezért látja az újdonságokat. Az a `whats-new/<verzió>.json`, amely újabb verzióra vonatkozik, mint a `pubspec.yaml`, piszkozat, és nem szerepelhet az indexben (ezt teszt ellenőrzi).

### A fájl felépítése

```json
{
  "version": "2.2.0",
  "date": "2026-12-20",
  "headline": { "hu": "Egy mondat az egészről.", "en": "One sentence about the whole thing." },
  "slides": [
    {
      "title": { "hu": "Cím", "en": "Title" },
      "body": { "hu": "Leírás.", "en": "Description." },
      "icon": "calendar",
      "media": {
        "url": "https://raw.githubusercontent.com/Bali0531-RC/NHNK/main/whats-new/media/timetable.gif",
        "type": "gif",
        "aspect": 1.78
      }
    }
  ]
}
```

Szabályok:

* Diánként csak a `title` kötelező, minden más elhagyható. A szövegek nyelvtérképek (`hu`, `en`), az `en` a tartalék.
* A `media.url` a repó `whats-new/` mappájára mutathat, minden más figyelmen kívül marad. Az `aspect` a szélesség osztva a magassággal, ez foglal helyet, amíg a kép betöltődik.
* Média nélküli diánál az `icon` látszik. Lehetséges értékek: `sparkle`, `calendar`, `grades`, `bell`, `share`, `lock`, `mail`, `palette`, `speed`, `fix`, `widget`, `money`.
* Legfeljebb 12 dia lehet. Egy kép legyen 8 MB alatt, lehetőleg 2 MB alatt.
* Érvénytelen diát az app kihagy. Ha egy bejegyzésben nincs érvényes dia, nem jelenik meg.

A verzió csak pontokkal tagolt számokból állhat (`isValidVersion`), mert abból épül az URL. A tesztek: `whats_new_test.dart`, `whats_new_page_test.dart`, `whats_new_themes_test.dart`.

{% hint style="warning" %}
A 2.1.2-es QA jegyzet egy ide tartozó kockázatot említ. Egy sérült (200-as, de nem értelmezhető) `<verzió>.json` "nem található"-ként számít (`loadEntry`), és ettől az adott verziónál a felugró ablak végleg elmarad, mert az app 404 esetén eltárolja, hogy a verziót már látta. Mindig ellenőrizd a JSON-t feltöltés előtt.
{% endhint %}

## `ios-assign.yml`

Mivel az issue-sablonok mindent a fő karbantartóra osztanak, ez a workflow akkor teszi hozzá az iOS karbantartót (`mp_bmx`), ha az issue vagy PR szövegében be van pipálva az iOS (vagy a "Mindkettő / Both" lehetőség), vagy van `ios` címke. Az `issues` (opened, edited, labeled) és `pull_request` (opened, edited, labeled) eseményekre fut.

Fork PR-nál a token csak olvasási jogú, ilyenkor a hozzárendelés csak figyelmeztetést ad, és a címkét kézzel kell ráírni. (A workflow kifejezetten a sima `pull_request` eseményt használja a korlátozott `pull_request_target` helyett.)
