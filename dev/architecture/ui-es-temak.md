# UI és témák

Az app felülete Material 3 alapú, de a színeket, a sarokrádiuszokat és a dialógusok kinézetét saját paletta-réteg adja. Ez az oldal a navigációt, az oldalakat, a témákat, a fordításokat és a kisebb UI-modulokat írja le.

## Indulás és navigáció

Az `MaterialApp` a `lib/main.dart` fájlban él, `navigatorKey` globális kulccsal és a `Splitter` (`lib/Pages/startup_page.dart`) kezdőoldallal. Az appban nincs névvel ellátott útvonaltábla: minden oldal `Navigator.push(MaterialPageRoute(...))` hívással nyílik.

```mermaid
flowchart TD
    S[Splitter] --> W{Web?}
    W -- igen --> H[HomePage, DEMO fiók]
    W -- nem --> L{HasLogin?}
    L -- igen --> B[BiometricLockGate] --> H
    L -- nem --> T{Elfogadott feltételek?}
    T -- nem --> O1[OnboardingTermsPage]
    T -- igen --> O2[OnboardingWelcomePage]
    O2 --> U[SetupPageURLInput] --> LG[SetupPageLogin] --> H
```

### Főoldal: öt tab

A `HomePage` (`lib/Pages/main_page.dart`) egyetlen oldal, amely a `currentView` értéke szerint cseréli a tartalmát. Nincs `PageView`, a váltás a `switchView(int)` metódussal történik, és a `stepView(int)` lépked a láthatók között.

| Index | Tab felirata | Widget | Megjegyzés |
| --- | --- | --- | --- |
| 0 | **Órarend** | `CalendarPageWidget` (`lib/Pages/home/calendar_tab.dart`) | heti nézet |
| 1 | **Tárgyak** | `MarkbookPageWidget` (`markbook_tab.dart`) | jegyek, átlagok |
| 2 | **Befizetendők** | `PaymentsPageWidget` (`payments_tab.dart`) | állami ösztöndíjasnak elrejtve, ha nincs tartozás (`paymentsTabVisible`) |
| 3 | **Időszakok** | `PeriodsPageWidget` (`periods_tab.dart`) | |
| 4 | **Üzenetek** | `MailsPageWidget` (`mails_tab.dart`) | lapozható lista |

A feliratok a nyelvi csomagból jönnek (`view_header_*` kulcsok).

A navigáció két sávból áll:

* `lib/Navigator/bottomnavigator.dart` (`BottomNavigatorWidget`): az ikonos tabsáv alul. Vízszintes húzással is lapoz (50 képpont fölött vált, és `AppHaptics.lightImpact()` rezeg).
* `lib/Navigator/topnavigator.dart` (`TopNavigatorWidget`): a fejléc a címmel, a bejelentkezett fiókkal és egy akciógombbal. Ugyanúgy húzással lapoz.

A két sáv görgetése közös (`LinkedScrollControllerGroup` a `linked_scroll_controller` csomagból), a tabokat a `HomePage` állapota (`HomePageState`) kapja paraméterként. Ha a **Befizetendők** tab elrejtődik, a `_ensureValidView()` visszaugrik az **Órarend**-re.

### Oldalsó menü

A `lib/Misc/app_drawer.dart` menüpontjai (a feliratok ahogy az appban):

**Adatlap**, **Közelgő**, **Vizsgák**, **Oktatók**, **Tárgygráf**, **Statisztika**, **Kérvények**, **Dokumentumok**, **Kérdőívek**, **2FA kódgenerátor**, **Beállítások**, **Fejlesztés támogatása**, **Hibabejelentés**, **Névjegy**, **Fiókváltás**, **Kijelentkezés**. A képzésváltó (**Képzés váltása**) is itt jelenik meg, ha több képzésed van.

## Oldalak

| Oldal | Fájl | Egy mondatban |
| --- | --- | --- |
| Főoldal | `lib/Pages/main_page.dart` | az öt tab, a gyorsítótár és a frissítés (`HomePageState`) |
| Indítás | `lib/Pages/startup_page.dart` | `Splitter`: betöltés, majd az első megfelelő oldalra küld |
| Onboarding | `lib/Pages/onboarding/*.dart` | feltételek, üdvözlés, intézménykeresés ékezetfüggetlenül |
| Belépés | `lib/Pages/setup_page.dart` | `SetupPageURLInput` (egyedi URL) és `SetupPageLogin` (Neptun-kód, jelszó, 2FA) |
| Adatlap | `lib/Pages/profile_page.dart` | profil, bankszámla, gyűjtőszámla |
| Közelgő | `lib/Pages/upcoming_page.dart` | a következő hetek vizsgái, számonkérései, időszakai és kézi ZH-i egy listában |
| Vizsgák | `lib/Pages/exam_center_page.dart` | jelentkezett és kiírt vizsgák, ütközés-jelzés, helyfigyelő |
| Oktatók | `lib/Pages/teachers_page.dart` | az órarendből gyűjtött oktatói névjegyzék |
| Tárgygráf | `lib/Pages/subject_graph_page.dart` | előkövetelmények gráfja, "mi lenne, ha" szimuláció |
| Félévtervező | `lib/Pages/semester_planner_page.dart` | a tárgygráf oldaláról nyílik, ütközésmentes órarendeket keres |
| Statisztika | `lib/Pages/statistics_page.dart` | féléves és halmozott átlag, jegyeloszlás, kredithaladás (a diagramok kézzel rajzoltak) |
| Tárgyoldal | `lib/Pages/subject_detail_page.dart` | egy tárgy minden adata, tematika PDF |
| Kérvények | `lib/Pages/requests_page.dart` | |
| Dokumentumok | `lib/Pages/documents_page.dart` | |
| Kérdőívek | `lib/Pages/questionnaires_page.dart` | |
| Befizetés | `lib/Pages/top_up_page.dart` | az Adatlapról és a Befizetendők tabról nyílik |
| 2FA kódgenerátor | `lib/Pages/authenticator_page.dart` | élő TOTP kód visszaszámlálóval, QR-export |
| Kézi ZH | `lib/Pages/manual_exam_page.dart` | saját zárthelyi felvétele fényképpel, emlékeztetővel |
| Elrejtett órák | `lib/Pages/hidden_classes_page.dart` | az elrejtett órák listája, visszahozható |
| Órarend-megosztás | `lib/Pages/timetable_share_page.dart` | PNG poszter és szabad idősáv QR |
| Beállítások | `lib/Pages/settings_page.dart` | szakaszai: **Megjelenés és Nyelv**, **Értesítések**, **Működés és Egyéb**, **Biztonság** |
| Névjegy | `lib/Pages/about_page.dart` | verzió, jogi szöveg, **Mi újdonság?**, a fejlesztői mód ajtaja |
| Mi újdonság? | `lib/Pages/whats_new_page.dart` | `WhatsNewPage` (diák) és `WhatsNewHistoryPage` (lista) |
| Fejlesztői oldal | `lib/Pages/developer_page.dart` | tárolt kulcsok, gyorsítótár-korok, hálózati napló, build adatok |

A **Névjegy** oldalon a verziószámra hétszer koppintva (`DevMode.tapsToUnlock`) nyílik meg a fejlesztői oldal.

Az oldalak szerkezete általában ugyanaz: `StatefulWidget`, a `build` az `AppColors.getTheme()` paletta színeit olvassa, a szöveg `AppStrings.getLanguagePack()` vagy `_t('magyar', 'English')` hívásból jön.

## Popupok

A számozott, globális popup-rendszert (`case0`, `case2` ...) leváltotta a `showAppPopup` (`lib/Popups/app_popup.dart`). Ez középre rajzol egy körvonalas kártyát elmosott háttér fölé, és visszaadja, amivel a kártya bezárul.

```dart
final ok = await showAppPopup<bool>(
  context,
  builder: (ctx) => Column(children: [
    PopupHeader('Cím'),
    PopupPrimaryButton(label: 'OK', onPressed: () => Navigator.pop(ctx, true)),
  ]),
);
```

Minden popup önálló widget, a megjelenítendőt paraméterként kapja, és a saját route-ján zárja be magát. Az `isAppPopupOpen` jelzi, hogy van-e nyitott popup, így a munkamenet-megújítás 2FA kérdése nem rakódik rá egy másikra. A `lib/Popups/popups.dart` tartalmazza a szellemjegy, az értékelés, a tárgy- és vizsgaadatlap és az üzenet popupot. A `password_retry_dialog.dart` az új jelszót kéri be, ha a Neptun elutasította a mentettet, a `lib/Misc/two_factor_prompt.dart` pedig a 2FA kódot (a 16 karakternél rövidebb, még gépelés alatt álló kulcsot nem fogadja el, mert azzal válaszolva egy belépési kísérlet elégne, `usableTotpSecret`).

A szöveges figyelmeztetések (demó, offline, jogi szöveg, onboarding feltételek) szándékosan a kódban vannak, nem nyelvi csomagban, hogy egy letöltött csomag ne írhassa át őket.

## Témák: `lib/colors.dart`

### Szerkezet

* `AppPalette`: egy téma minden színe. Mezők: `primary`, `onPrimary`, `onPrimaryContainer`, `secondary`, `onSecondary`, `onSecondaryContainer`, a `grade1` ... `grade5` jegyszínek, `navbarNavibarColor`, `navbarStatusBarColor`, `rootBackground`, `textColor`, `buttonEnabled`, `buttonDisabled`, `errorRed`, `currentClassGreen`, `basedOnDark`, valamint opcionális `fontFamily` és `fontFamilyFallback`.
* `AppColors`: a palettalista és a kiválasztás. `getTheme()` a jelenlegit adja, `getAllThemes()` az összeset (beépített + letöltött), `setUserThemeByName(név, context)` vált, `isDarktheme()` jelzi a sötét alapot, `mutedText(alpha)` halványított szöveget ad úgy, hogy a kontraszt megmaradjon (sötét témán 0,5, világoson 0,6 alatt nem engedi).
* `AppRadius`: egyetlen sarokrádiusz-skála (`medium`, `large`, `xlarge` stb.), hogy a kártyák egyformák legyenek.
* `ThemeNotifier` (`lib/main.dart`): egy `ChangeNotifier`, amelyet a `Provider` ad át. A `createNewThemeData()` a palettából újraépíti a `ThemeData`-t (`ColorScheme`, dialógus-, chip-, kapcsoló- és időválasztó-téma), és értesíti a `MaterialApp`-ot.

### Beépített témák

Az `AppColors.initialize()` sorrendben ezeket veszi fel: **Light**, **Dark**, **OLED**, **Midnight Serif**, **Terminal Mono**, **Warm Paper**, **Rose Quartz**. A **Light**, **Dark** és **OLED** indexe soha nem változik. Utánuk jön, ha az eszköz tudja, a **Material You**.

| Téma | Megjegyzés |
| --- | --- |
| **Light**, **Dark** | a rendszer világos/sötét beállítását követik (`followsSystemBrightness`) |
| **OLED** | valódi `#000000` háttér (`rootBackground`) |
| **Midnight Serif**, **Terminal Mono**, **Warm Paper**, **Rose Quartz** | kiválogatott színek saját betűtípussal |
| **Material You** | a **Dinamikus (Material You)** a Beállításokban, lásd lent |

A rendszer világos/sötét váltását a `NhnkApp.didChangePlatformBrightness` kezeli. Csak a **Light** és a **Dark** követi a rendszert: ha tudatosan mást választottál, egy éjszakai váltás nem írja át.

### Material You: `lib/material_you.dart`

Android 12+ eszközön a `dynamic_color` csomag a háttérkép színeit adja (`DynamicColorPlugin.getCorePalette()`). A `MaterialYou.load()` ebből egy világos és egy sötét `ColorScheme`-et épít, az `AppColors.syncMaterialYou()` pedig a rendszer fényerejének megfelelőt teszi a lista végére. Ha az eszköz nem támogatja (web, Android 11 vagy régebbi), a téma egyszerűen nem jelenik meg, és egy visszaállított mentésből érkező `Material You` beállítás **Light**-ra vagy **Dark**-ra esik vissza (`fallbackForUnavailable`). Az Android nem szól, ha a háttérkép változik, ezért a színeket az app minden előtérbe lépéskor újraolvassa (`didChangeAppLifecycleState`).

### Letölthető témák

A `Themes/supportedThemes.json` listája és a `Themes/ThemeExtentions/*.json` fájlok a GitHubról töltődnek le (`Coloring.getAllThemes()`, `Coloring.getThemePackById()`). Az `AppPalette.fromJson()` szín-egészekként (`toARGB32()` értékek) olvassa a mezőket. A letöltött témákat az app JSON-ként a `THEME_ThemesJsonBatch` kulcson tárolja, és induláskor tölti vissza (`loadDownloadedPaletteData`).

Új letölthető téma hozzáadása:

1. Készíts egy `Themes/ThemeExtentions/<Név>.json` fájlt a `Gum.json` mintájára: `paletteName`, az összes színmező szám formában, `basedOnDark`, opcionálisan `fontFamily`.
2. Vedd fel a `themeName`, `themeURL` (a `raw.githubusercontent.com` cím) és `themeAccent` hármast a `Themes/supportedThemes.json` listájába.
3. Futtasd a `python3 tool/contrast_check.py` szkriptet. A beépített témák kontrasztját (törzsszöveg legalább 4,5:1) a `lib/colors.dart` fájlból olvassa ki. A `CONTRIBUTING.md` egy `test/contrast_test.dart` fájlt említ, de ilyen fájl jelenleg nincs a `test/` mappában.

### Liquid Glass

A **Liquid Glass (kísérleti)** kapcsoló a **Megjelenés és Nyelv** szakaszban van, alapból ki. A `lib/Widgets/glass_surface.dart`:

* `LiquidGlass.enabled`: `ValueNotifier<bool>`, az induláskor a `DataCache.getLiquidGlass()` tölti, a kapcsoló és a `THEME_LiquidGlass` kulcs menti.
* `LiquidGlassScope`: `InheritedNotifier`, a `MaterialApp.builder` teszi a fa tetejére, így a kapcsoló átbillentése újrarajzolja a felületeket.
* `LiquidGlass.of(context)`: igaz, ha a hatás aktív. Nagy kontrasztú módban mindig hamis, mert az átlátszóság éppen az, amit az a beállítás el akar kerülni.
* `GlassSurface`: kikapcsolt állapotban egyszerű színes doboz, `BackdropFilter` nélkül. Bekapcsolva elmosott, áttetsző, fényes szélű lebegő felület.

Csak néhány keretelemhez (sávok, drawer, lapok, popupok) használd, listaelemhez soha: minden elmosás egy külön rajzolási menet.

### Betűméret

A `FontScale` (`DataCache.getFontScale()` / `setFontScale()`) a **Megjelenés és Nyelv** szakaszban, az **App betűméret** soron állítható. A `loadThemeOnly()` ezt is korán betölti.

## Fordítások

Az app két beépített nyelvet tud: magyart és angolt.

```text
lib/l10n/app_hu.arb ─┐
                     ├─ dart run tool/gen_strings.dart ─> lib/l10n/strings.g.dart
lib/l10n/app_en.arb ─┘
```

Az ARB fájlok a forrás. A `tool/gen_strings.dart` mindkettőt beolvassa, és egyetlen, térképalapú osztályt generál:

```dart
const Map<String, String> builtInHu = { 'language_flag': '🇭🇺', ... };
const Map<String, String> builtInEn = { ... };
class LanguagePack {
  final Map<String, String> values;
  const LanguagePack(this.values);
  String get loginPage_setupPage_Password => values['loginPage_setupPage_Password'] ?? builtInEn['loginPage_setupPage_Password']!;
}
```

Minden kulcshoz van getter, ezért a hívó oldalon `AppStrings.getLanguagePack().kulcs` írható. Ha egy kulcs hiányzik a magyarból, a generátor hibával leáll (`app_hu.arb lacks: ...`). A `strings.g.dart` generált fájl, kézzel nem szerkesztjük.

{% hint style="warning" %}
A `strings.g.dart` fájlt az ARB módosítása után újra kell generálni, különben a `test/language_packs_test.dart` elbukik ("run: dart run tool/gen_strings.dart"). A teszt összeveti a generált térképet az ARB tartalmával.
{% endhint %}

Egy ARB kulcs `@kulcs` bejegyzése lehet `"x-optional": true`. Az ilyen kulcsot a letölthető nyelvi csomag kihagyhatja, és angolra esik vissza. A többi hiányzó kulcs érvénytelenné teszi a csomagot (`LanguagePacks.fromJson`).

### Hogyan kerül egy szöveg a képernyőre

Két módszer él egymás mellett:

1. **ARB kulcs**: `AppStrings.getLanguagePack().view_header_Calendar`. Ez a régebbi, nagyjából 150 kulcs (jellemzően belépés, tabfejlécek, értesítések, popupok).
2. **Beágyazott kétnyelvű szöveg**: `_t('Elrejtett órák', 'Hidden classes')`, ahol a `_t` a `AppStrings.getCurrentLangCode() == 'hu'` alapján választ. Az újabb oldalak (Beállítások, vizsgaközpont, tárgygráf stb.) ezt használják, kb. 590 helyen. Ez gyorsabb, de a szöveg nincs az ARB-ben.

A `CONTRIBUTING.md` kérése szerint minden felhasználói szövegnek magyarul és angolul is működnie kell.

### Nyelv kiválasztása

A `DataCache.getUserSelectedLanguage()` egy index (`-1` az "automatikus", vagyis az eszköz nyelve). Az `AppStrings` a beépített `hu`, `en` után a letöltött nyelveket sorolja. A `MaterialApp` `locale` mezője a `AppStrings.materialLocale` értéke, így a Flutter saját widgetjei (dátumválasztó, **OK**/**Mégse**) is a választott nyelven szólnak. Ha a Flutter nem ismeri a nyelvet (`kMaterialSupportedLanguages`), angolra esik vissza. Ismeretlen eszköznyelvnél az `AppStrings` az angol csomagot adja.

### Nyelvi csomagok (letöltés)

A `Languages/supportedLanguages.json` a letölthető nyelvek listája, a csomagok ugyanazokat a kulcsokat tartalmazzák, mint az ARB. A `Language.getAllLanguages()` és `Language.getLanguagePackById()` tölti le őket (`api_coms.dart`). A lista most üres (`"languagesMap": []`), és az `AppStrings.loadDownloadedLanguageData()` kommentje szerint a letölthető csomagok kivezetés alatt vannak: a legtöbb csak részben volt lefordítva, ezért a korábban tárolt csomagokat az app induláskor eldobja, és az arra beállított felhasználót az eszköz nyelvére állítja vissza. Új nyelv felvétele tehát ma egy új ARB fájlt jelent, nem egy letölthető csomagot.

## Betűtípusok és emoji

Az app saját emoji fontot csomagol (`Noto Color Emoji`, a `pubspec.yaml` `fonts` szakaszában), hogy az emoji minden eszközön ugyanúgy nézzen ki. A teljes font 22,9 MB lenne, és az app mindössze 29 emojit rajzol, ezért a `assets/noto_color_emoji.ttf` egy szűkített másolat.

```bash
pip install fonttools
tool/subset_emoji_font.sh
```

A szkript a `tool/noto_color_emoji_full.ttf` fájlból `pyftsubset`-tel a felsorolt kódpontokra szűkít (`U+2705`, `U+274C` ... és a zászlók `U+1F1E6-1F1FF`), és eldobja az SVG táblát, mert a Skia a COLR másolatot rajzolja, és az SVG önmagában 6,1 MB volt. Ha új emojit használsz az appban, előbb futtasd a `tool/list_emoji.py` szkriptet, hogy a kódpont-listát bővítsd.

A szövegben az emojit az `EmojiRichText` (`lib/Misc/emojirich_text.dart`) különíti el a betűtől, és külön stílust ad neki (`fontFamily: "Noto Color Emoji"`). A web demóból a build szkript kiveszi a fontot (`tool/build_web_demo.sh`), mert a böngésző a sajátját használja. A font licence (OFL) az `assets/OFL-NotoColorEmoji.txt`, amit a `main()` a `LicenseRegistry`-ben regisztrál.

## Haptika

Az `AppHaptics` (`lib/haptics.dart`) a `vibration` csomagot használja. A kapcsoló az `SETTING_NeedHaptics` kulcsban van (alapból be), az `AppHaptics.initialise()` a `Splitter`-ből indul. A hívások szinkronak látszanak (`AppHaptics.lightImpact()`, `attentionImpact()`), mert egy memóriabeli értéket (`_vibrationStateCached`) olvasnak. Weben és ha nincs rezgőmotor, nem csinálnak semmit. A `buildAmplitudes()` kiegészíti az amplitúdó-listát nullákkal a várakozási szakaszoknál, mert az Android `createWaveform` minden mintához kér amplitúdót (a korábbi hibás hívás miatt egyetlen rezgés sem szólalt meg).

## Mi újdonság? megjelenítő

Az app a `whats-new/` mappa tartalmát olvassa a `main` ágról (`https://raw.githubusercontent.com/Bali0531-RC/NHNK/main/whats-new/`), így egy kiadás utólag is javítható új build nélkül.

### Fájlok

* `whats-new/index.json`: `{"versions": ["2.1.2", "2.1.1"]}`, a megjelenthető verziók.
* `whats-new/<verzió>.json`: egy kiadás jegyzete. A `<verzió>` megegyezik a `pubspec.yaml` `version:` értékével a build szám nélkül.
* `whats-new/media/`: képek és GIF-ek.

Egy fájl szerkezete:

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
      "media": { "url": "https://raw.githubusercontent.com/Bali0531-RC/NHNK/main/whats-new/media/timetable.gif", "type": "gif", "aspect": 1.78 }
    }
  ]
}
```

Szabályok (`whats-new/README.md` és `lib/whats_new.dart`):

* Minden dián csak a `title` kötelező. A szövegek nyelvtérképek, az `en` az alapértelmezett tartalék (`LocalizedText`).
* A `media.url` csak a repó `whats-new/` mappájára mutathat (`isTrustedWhatsNewUrl`), más cím figyelmen kívül marad. Az `aspect` a szélesség osztva a magassággal, ennyi helyet foglal le betöltés közben.
* Média nélkül az `icon` jelenik meg: `sparkle`, `calendar`, `grades`, `bell`, `share`, `lock`, `mail`, `palette`, `speed`, `fix`, `widget`, `money`. Ismeretlen ikon a `sparkle`.
* Legfeljebb 12 dia (`rawSlides.take(12)`), egy kép 8 MB alatt (`_maxMediaBytes`), a JSON legfeljebb 64 KB. Az érvénytelen diát kihagyja, ha nincs érvényes dia, a bejegyzést nem mutatja.
* A kiadás előtt kell elkészíteni a fájlt. Ha egy verzióhoz nincs fájl, az app csendben marad, és arra a verzióra többé nem kérdez.

### Mikor jelenik meg

A `WhatsNewService.maybeShowAfterUpdate()` a főoldalról hívódik, az indítás után 4 másodperccel, a frissítő után, hogy a két ablak ne torlódjon. A `decideWhatsNew()` tiszta függvény dönt:

| Helyzet | Döntés |
| --- | --- |
| még sosem mentett verzió, és volt korábbi adat (régi build frissítése) | `show` |
| még sosem mentett verzió, tiszta telepítés | `recordSilently` (az onboarding alatt nincs mit "újnak" mutatni) |
| az aktuális verzió újabb, mint a legutóbb látott | `show` |
| ugyanaz vagy régebbi (visszalépés) | `skip` |

A `-dev` utótagú verzió a hozzá tartozó kiadás jegyzetét mutatja (`releaseVersionOf('2.1.2-dev+51')` az `2.1.2`), és az `index.json` azokat a bejegyzéseket, amelyek újabbak az appnál, elrejti (`versionsVisibleTo`). Így a jegyzetet a kiadás előtt fel lehet venni az indexbe.

A korábbi jegyzetek a **Névjegy** oldalon, a **Mi újdonság?** soron (`WhatsNewHistoryPage`) olvashatók újra, offline is, mert a bejegyzések és a képek gyorsítótárba kerülnek (`WhatsNewEntryCache_<verzió>`, `WhatsNewIndexCache`, a képek a `whats_new_media` mappába, legfeljebb 40 MB).

{% hint style="info" %}
A What's New ma csak Androidon fut. A JSON formátumot úgy tartjuk egyszerűnek, hogy az iOS app is újra tudja használni.
{% endhint %}
