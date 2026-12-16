# Hozzájárulás

Hibabejelentést, új intézményt, fordítást, témát vagy kódjavítást egyaránt szívesen fogadunk. Ez az oldal a `CONTRIBUTING.md`, a pull request sablon és a git történet alapján írja le, hogyan érdemes ezt csinálni.

A közreműködéssel két dolgot elfogadsz: a projekt Magatartási Kódexét (lásd lejjebb), és azt, hogy a beküldött munkád az MIT licenc (lásd lejjebb) alatt kerül terjesztésre.

## Az első szabály: személyes adat sehova

A Neptun érzékeny tanulmányi és pénzügyi adatot kezel. Soha ne küldd be, se commitban, se issue-ban, se PR-ban, se képernyőképen:

* valódi Neptun-kódot, jelszót, 2FA / TOTP kulcsot vagy `Bearer` JWT tokent,
* `devicecookie-*` vagy munkamenet-sütit (`sessionCookie`),
* személyes `.ics` naptár-URL-t (ez önmagában belépési kulcs),
* nyers JSON választ (`response.body`), amelyben valódi jegyek, üzenetek, oktatói nevek vagy pénzügyi tételek vannak.

Az `API-DOCS/` mappában csak anonimizált útvonalak és üres vagy szintetikus sémák lehetnek. A példákban használj `ABC123` Neptun-kódot és `minta.hallgato` nevet. Ha egy végpont alakját akarod megmutatni, a [`tool/json_shape.py`](eszkozok.md) kiírja a szerkezetet értékek nélkül.

## Hibát találtál

Nyiss issue-t: **https://github.com/Bali0531-RC/NHNK/issues/new/choose**. Két sablon van (`.github/ISSUE_TEMPLATE/`): **Hibabejelentés / Bug Report** és **Javaslat az apphoz / Feature Request**.

A hibabejelentéshez írd meg:

* a platformot (Android Google Play-ről vagy GitHub APK, iOS, webes demó),
* a készülék típusát és az operációs rendszer verzióját,
* az alkalmazás verzióját (előtte nézd meg, hogy a legfrissebbet használod-e),
* opcionálisan az intézményedet,
* mi a probléma, és milyen lépésekkel idézhető elő.

Képernyőképet csak úgy csatolj, hogy rajta ne látszódjon Neptun-kód, jelszó vagy személyes adat. A sablonok automatikusan a fő karbantartóra osztják az issue-t. Ha iOS-t jelölsz meg (vagy `ios` címkét teszel rá), a `ios-assign.yml` workflow az iOS karbantartót (`mp_bmx`) is hozzárendeli.

Ha a hiba bejelentkezésnél van, kérj a karbantartótól tesztbuildet: az előkiadásokban (`beta-...` címkék) van **Napló másolása** és **Mentés fájlba** gomb a bejelentkező képernyőn. A napló megtisztított, nem tartalmaz jelszót, tokent vagy személyes adatot. Részletek a [CI és kiadás](ci-es-kiadas.md) oldalon.

## Biztonsági hiba bejelentése

Ha biztonsági hibát találsz az appban vagy a weboldalon, **ne nyiss nyilvános issue-t** a részletekkel. A `SECURITY.md` szerint:

* Jelentsd privátban a [GitHub Security Advisories](https://github.com/Bali0531-RC/NHNK/security/advisories/new) felületén, vagy írj az `admin@nhnk.hu` (vagy `contact@nhnk.hu`) címre.
* Írd meg az érintett verziót, a reprodukálás lépéseit és ha van, a javítási ötletet.
* Soha ne küldj valódi Neptun belépési adatot vagy személyes tanulmányi adatot.
* A bejelentésekre 72 órán belül válaszolnak, és kérésre a javítás kiadása után a nevedet feltüntetik a kiadási jegyzetben.

Biztonsági frissítést csak a legfrissebb ágak kapnak: az Android `2.1.0` vagy újabb, az iOS `1.0.0` vagy újabb. A `2.1.0` előtti Android verziók elavultak.

## Kód: a menet

A `CONTRIBUTING.md` nem ír elő ágnevezési szabályt. A git történet alapján így szokás dolgozni:

{% stepper %}
{% step %}
### Ág készítése
Új ágat nyiss a `main`-ből. A történetben `feat/...`, `fix/...`, `ci/...`, `docs/...` jellegű nevek vannak.
{% endstep %}

{% step %}
### Fejlesztés és ellenőrzés
Írd meg a változtatást és a hozzá tartozó tesztet, majd futtasd helyben a `flutter analyze` és a `flutter test` parancsot. Részletek: [Tesztelés](teszteles.md).
{% endstep %}

{% step %}
### Pull request
Nyiss PR-t a `main` ágra. A sablon (`.github/pull_request_template.md`) kérdez az összefoglalóról, az érintett platformról, a kapcsolódó issue-ról (például `Fixes #123`), a változtatás típusáról, és egy ellenőrzőlistát tartalmaz.
{% endstep %}

{% step %}
### Átnézés és merge
A beküldött PR-ok `main`-be kerülnek, a tárgysor végén a PR számával (például `(#18)`).
{% endstep %}
{% endstepper %}

A PR sablon ellenőrzőlistája:

* Nincs személyes adat a commitokban, tesztekben és képernyőképeken.
* Az új vagy módosított feliratok magyarul és angolul is szerepelnek.
* Az új felületi elemek támogatják a világos, sötét és OLED témát.
* A meglévő intézménynév (`Name`) nincs átnevezve vagy törölve a `universityNameUrlPairs.json` fájlban.
* A helyi ellenőrzés (`flutter test`, `flutter analyze`) hiba nélkül lefutott.

A beküldött PR-nál a `betabuild.yml` fut: debug APK-t épít, de nem elemez és nem tesztel. Ezért a helyi ellenőrzés a te dolgod. A PR-oknál a külső közreműködőknek jóváhagyás kell a futáshoz (a `betabuild.yml` megjegyzése szerint a "require approval for outside contributors" beállítás védi a saját futtatót).

### Ha csak egy részét vesszük át

Előfordul, hogy egy PR-ból csak egy részt építünk be. Ilyenkor az átvevő commit `Co-authored-by:` sorral nevezi meg a szerzőt. Ha a szerzőnek nincs nyilvános e-mail-címe, a GitHub noreply címe kerül oda: `<id>+<login>@users.noreply.github.com`. Az azonosítót a `gh api users/<login> -q .id` adja meg. (Ezt a `CONTRIBUTORS.md` írja le.)

## Commit üzenetek

A történetben a Conventional Commits stílus látszik: `típus(hatókör): rövid leírás`, angolul, kisbetűvel kezdve, pont nélkül.

```text
feat(timetable): live class notification and next-class Quick Settings tile
fix(l10n): no half-English labels in the Hungarian UI, natural English week and greeting
refactor(storage): typed preference entries instead of five hand-written places per value
docs(whats-new): 2.1.2 notes for the new features
ci: build on self-hosted ephemeral VM, sign only on GitHub-hosted
test(elte): send real-markup fixtures as UTF-8 so the mock does not throw
security: harden backup restore, institute/update/mail URLs, biometric fail-closed
chore: release 2.1.1 (#17)
```

A `git log --oneline -40` alapján használt típusok: `feat`, `fix`, `refactor`, `docs`, `ci`, `chore`, `security`, `test`, `build`. A hatókör nem kötelező, de gyakori (`timetable`, `l10n`, `elte`, `themes`, `exams`, `payments`, `2fa`, `storage`). A tárgysor a változás lényegét mondja, nem a fájlokat sorolja. Több dolog esetén az üzenet testében magyarázd meg, miért kellett a változtatás.

Az iOS-t érintő változtatások az `ios-app/` mappában vannak, azt külön karbantartó (`mp_bmx`) gondozza. Ha az Android és a webes klienshez írsz, abba ne nyúlj bele.

## Kódolási elvek

A `CONTRIBUTING.md` négy szabálya:

1. **Csak olvasás.** Az NHNK szándékosan nem hajt végre tanulmányi vagy pénzügyi kockázatú írást: nincs tárgyfelvétel, vizsgajelentkezés vagy tárgyleadás. Az egyetlen engedélyezett állapotmódosító hívás az üzenetek olvasottnak jelölése (`POST Messages/{id}/Posts/Processed`). Ezt a `test/mail_read_test.dart` is védi.
2. **Témák és akadálymentesség (WCAG AA).** Minden új felületi elem a világos, sötét és valódi fekete (`#000000` OLED) témát az `AppColors.getTheme()` palettán keresztül támogassa. Színek módosítása után futtasd a [`tool/contrast_check.py`](eszkozok.md) szkriptet.
3. **Kétnyelvűség.** Minden felhasználói szöveg magyarul és angolul is létezzen. A közös, beépített szövegek az ARB-fájlokban vannak (lásd lejjebb), az oldalakon pedig gyakori az `_t('magyar', 'angol')` segédfüggvény. A felirat pontosan úgy szerepeljen, ahogy az appban.
4. **Tesztek.** Új üzleti logika, dátum- vagy hétszámítás, gyorsítótár-módosítás vagy API-átalakítás mellé a `test/` mappába is írj tesztet.

Lintek: az `analysis_options.yaml` a `flutter_lints` szabálykészletét használja. Az elemzőnek hibát és figyelmeztetést ne jelezzen.

{% hint style="warning" %}
A `CONTRIBUTING.md` a színekhez egy `flutter test test/contrast_test.dart` parancsot említ. Ilyen teszt nincs a repóban. A kontrasztot a `tool/contrast_check.py` méri.
{% endhint %}

## Új fordítás

Az app szövegei a `lib/l10n/` mappában vannak:

| Fájl | Szerep |
| --- | --- |
| `app_hu.arb` | magyar szöveg |
| `app_en.arb` | angol szöveg, a kulcsok forrása |
| `strings.g.dart` | a generált, térképet használó osztály (ne szerkeszd kézzel) |

Szöveg hozzáadása vagy módosítása:

{% stepper %}
{% step %}
### ARB szerkesztése
Vedd fel ugyanazt a kulcsot az `app_en.arb` és az `app_hu.arb` fájlba. A generátor az angol fájlból veszi a kulcsok listáját, és leáll, ha a magyarból hiányzik valamelyik.
{% endstep %}

{% step %}
### Generálás
```bash
dart run tool/gen_strings.dart
```
A kimenet a `lib/l10n/strings.g.dart`, a parancs a kulcsok számát írja ki. A generált fájlt commitold is.
{% endstep %}

{% step %}
### Ellenőrzés
```bash
flutter test test/language_packs_test.dart
```
A teszt elbukik, ha a generált fájl nem egyezik az ARB-fájlokkal, vagy ha a magyar és az angol kulcskészlet eltér.
{% endstep %}
{% endstepper %}

Ha egy kulcs letöltött nyelvcsomagból elmaradhat, az angol ARB-ban az `@kulcs` metaadatnál állítsd be az `"x-optional": true` értéket. Ilyenkor a hiányzó kulcs angolra esik vissza. Például:

```json
"topmenu_buttons_About": "About",
"@topmenu_buttons_About": {
  "description": "Optional in downloaded packs: falls back to English when missing.",
  "x-optional": true
}
```

### Új nyelv

A beépített nyelv jelenleg kettő: magyar és angol (az `AppStrings` osztály `_supportedLanguages = ['hu', 'en']` listája a `lib/language.dart`-ban). Új beépített nyelvhez új ARB-fájl és a generátor, valamint a `language.dart` bővítése kellene, ezt érdemes előbb megbeszélni egy issue-ban.

A letölthető nyelvcsomagok rendszere még megvan a kódban: egy csomag JSON, amelyben ugyanazok a kulcsok szerepelnek, mint az ARB-ban (a `language_flag` is). A `LanguagePacks.fromJson` csak akkor fogadja el, ha minden kötelező kulcs megvan. A csomagot a `Languages/supportedLanguages.json` `languagesMap` listája hirdeti (mezők: `langName`, `langId`, `langURL`, `langFlag`). A `Languages/applanguage_english.json` egy angol csomag régebbi kulcskészlettel: a 173 kulcsából 131 szerepel a mostani `app_en.arb`-ban, a mostani 154 kulcsból 23 hiányzik belőle, ezért mintának ne használd, inkább az ARB-ból indulj ki.

{% hint style="warning" %}
A letöltött nyelvcsomagokat kivezették: a legtöbb csak részben volt lefordítva, így az app két nyelv keverékében maradt. A `lib/language.dart` induláskor törli a korábban letöltött csomagokat, a `Languages/supportedLanguages.json` `languagesMap` listája pedig üres. Fordítást ezért jelenleg nem csomagként érdemes beküldeni, hanem issue-ban egyeztess a karbantartóval.
{% endhint %}


## Új téma

Háromféle témát találsz a kódban.

| Fajta | Hol van | Megjegyzés |
| --- | --- | --- |
| Beépített | `lib/colors.dart`, `_appColors.add(AppPalette('Név', ...))` | Light, Dark, OLED, Midnight Serif, Terminal Mono, Warm Paper, Rose Quartz. |
| Material You | `lib/material_you.dart` | A háttérkép színeiből számolt, csak dinamikus színt támogató eszközön látszik. |
| Letölthető | `Themes/` | A **Beállítások** téma-választójából töltődik le, amikor kiválasztod. |

### Letölthető téma

A `Themes/ThemeExtentions/` mappában egy JSON-fájl a téma, a `Themes/supportedThemes.json` pedig a listát tartja. A lista bejegyzése (a `themeAccent` a téma kiemelő színe, `themepackAccent`):

```json
{
  "themeName": "Blu",
  "themeURL": "https://raw.githubusercontent.com/Bali0531-RC/NHNK/refs/heads/main/Themes/ThemeExtentions/Blu.json",
  "themeAccent": 4282358951
}
```

A téma JSON mezői (lásd `AppPalette.fromJson` a `lib/colors.dart`-ban):

| Mező | Jelentés |
| --- | --- |
| `paletteName` | A téma neve, a listában is ezzel egyezzen. |
| `primary`, `onPrimary`, `onPrimaryContainer` | Elsődleges színek. |
| `secondary`, `onSecondary`, `onSecondaryContainer` | Másodlagos színek. Az `onSecondary` elhagyható, akkor a `secondary` lesz. |
| `grade1` ... `grade5` | A jegyek színei. |
| `navbarNavibarColor`, `navbarStatusBarColor` | A rendszersávok színei. |
| `rootBackground`, `textColor` | Háttér és szöveg. |
| `buttonEnabled`, `buttonDisabled` | Gombok. |
| `errorRed`, `currentClassGreen` | Hiba és a folyamatban lévő óra színe. |
| `basedOnDark` | `true`, ha sötét témáról van szó. |
| `fontFamily` | Opcionális betűcsalád. |

A színek 32 bites `0xAARRGGBB` egész számok tizedes alakban. Átváltás Pythonnal:

```bash
python3 -c "print(int('FF6C8F96', 16))"
```

A téma kiválasztásakor az app letölti a JSON-t. Ha az érvénytelen (hiányzó mező, rossz típus), az app a jelenlegi témánál marad.

Merge-elés után a téma azonnal elérhető mindenkinek, mert az app a `main` ágról tölti le.

### Kontrasztellenőrzés

A `tool/contrast_check.py` a `lib/colors.dart` beépített palettáit méri (szöveg és háttér legalább 4,5:1, WCAG AA), és az OLED témánál azt is, hogy a háttér és a rendszersávok tényleg `#000000` színűek. A letölthető JSON-témákat nem olvassa, azok kontrasztját számold ki kézzel vagy tedd be ideiglenesen egy beépített palettába. Beépített téma hozzáadásánál futtasd:

```bash
python3 tool/contrast_check.py
```

## Új egyetem

Az intézmények listája a gyökérkönyvtár `universityNameUrlPairs.json` fájlja, az app futásidőben tölti le a `main` ágról (`raw.githubusercontent.com`). A merge után tehát új build nélkül elérhető. A lista névsorban áll, jelenleg 54 intézmény van benne.

```json
{
  "Name": "Példa Egyetem",
  "Url": "https://neptun.pelda.hu/hallgato",
  "Fallbacks": [
    "https://neptun2.pelda.hu/hallgato"
  ]
}
```

Szabályok:

1. **Soha ne törölj és ne nevezz át meglévő `Name` értéket.** A már bejelentkezett felhasználók gyorsítótára erre hivatkozik. Csak bővíteni szabad.
2. Az elsődleges cím az `Url`, a tartalék szerverek a `Fallbacks` tömbbe kerülnek (például több szerveres egyetemeknél). A `Fallbacks` elhagyható, a régebbi appverziók egyszerűen figyelmen kívül hagyják.
3. Minden címnek át kell mennie az `isAcceptableInstituteUrl` ellenőrzésen (`lib/API/api_coms.dart`): `https`, valódi DNS-hosztnév (nem IP-cím, nem pont nélküli név), nincs benne felhasználónév vagy jelszó, és a port csak a 443 lehet. Az, amelyik nem felel meg, szó nélkül kimarad a listából.
4. Az app a `/login`, a `/login.aspx` és a `/MobileService.svc` végződést levágja a megadott címről, ezért elég a `/hallgato` gyökér.
5. A beküldés előtt futtasd:

```bash
flutter test test/institute_search_test.dart
```

A `betabuild.yml` a `universityNameUrlPairs.json` változtatására push esetén nem indul el (a `paths-ignore` tartalmazza).

A felhasználó az első indításkor kézzel is megadhat Neptun-címet (**Neptun URL**), ha az intézménye nem szerepel a listán. A lista bővítése ettől függetlenül hasznos, mert így mindenki számára kereshetővé válik.

## Magatartási kódex

A `CODE_OF_CONDUCT.md` a Contributor Covenant 2.1 magyar és angol változata. Röviden: légy empatikus és tiszteletteljes, adj építő visszajelzést, vállalj felelősséget a hibáidért. Elfogadhatatlan a zaklatás, és kifejezetten az is, ha valaki más személyes vagy tanulmányi adatát (Neptun-kód, jelszó, e-mail, órarend, jegyek, tokenek) engedély nélkül közzéteszi. Visszaélést a `contact@nhnk.hu` (vagy `admin@nhnk.hu`) címen lehet jelenteni, a panaszokat bizalmasan vizsgálják ki.

## Közreműködők és köszönet

A projekt szerzői a `LICENSE` fájlban és az appban a **Névjegy** oldal **Készítők** (Credits) szakaszában szerepelnek. A `CONTRIBUTORS.md` mindenkit felsorol, akinek a kódja bekerült. Jelenleg:

| Közreműködő | Mi került be |
| --- | --- |
| [`lurkenygr`](https://github.com/lurkenygr) | A #19 PR: az első API-alapú Tárgygráf, az oktatói névjegyzék, a beépített témák, és javítások a bejelentkezésben, az órában és adatvesztési hibákban. Egy része a #20 PR-ba került át. |

Ha a PR-od egésze vagy része bekerül, a neved a `CONTRIBUTORS.md` fájlba és az appba is felkerül.

## Licenc és származás

* **Turi Balázs (`Bali0531`)** a vezető fejlesztő, az Android és webes kliens készítője, a Google Play és a GitHub kiadó.
* **Béres Marcell (`mp_bmx`)** az iOS kliens (`ios-app/`) fejlesztője és az Apple App Store kiadója.
* A projekt a [Neptun 2](https://github.com/domedav/Neptun-2) (Dömötör Dávid, `domedav`) forkja, a [Neptun Mobile](https://github.com/zoligamer/Neptun-Mobile-fork) (Kurucz Zoltán, `zoligamer`) forkon keresztül.
* A licenc **MIT**. A `LICENSE` fájlban három szerzői jogi sor áll: Dömötör Dávid (2023), Kurucz Zoltán (2026) és Bali0531 (2026).

{% hint style="info" %}
Az NHNK független, nem hivatalos kliens: nincs kapcsolatban a Campus Codeworks Zrt.-vel (korábban SDA Informatika Zrt., a Neptun fejlesztője) és egyetemekkel sem. Ezt a szöveget ne változtasd meg a README-ben és a dokumentációban.
{% endhint %}
