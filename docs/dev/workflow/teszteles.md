# Tesztelés

A tesztek a `test/` mappában vannak, egy szinten, `<téma>_test.dart` névvel. Külön tesztkeretrendszer nincs, a Flutter saját `flutter_test` csomagját használjuk (a `pubspec.yaml` `dev_dependencies` részében), a HTTP-hez pedig a `package:http/testing.dart` `MockClient` osztályát.

## Futtatás

```bash
flutter pub get
flutter analyze
flutter test
```

Egyetlen fájl vagy egyetlen teszt:

```bash
flutter test test/institute_search_test.dart
flutter test test/whats_new_test.dart --plain-name "isTrustedWhatsNewUrl"
```

A CI a következőképp hívja (a `--no-pub` kihagyja a függőségek újbóli feloldását, a `--no-fatal-infos` pedig azt jelenti, hogy az `info` szintű megjegyzések nem buktatják a buildet):

```bash
flutter analyze --no-pub --no-fatal-infos
flutter test --no-pub
```

Helyben érdemes ugyanezt futtatni, mielőtt pull requestet nyitsz. A hibákat és figyelmeztetéseket javítsd, az `info` szintűeket is lehetőleg.

{% hint style="info" %}
Melyik workflow mit futtat, azt a [CI és kiadás](ci-es-kiadas.md) oldal írja le. Röviden: a `prerelease.yml` elemez és tesztel, a `release.yml` csak elemez, a `betabuild.yml` egyiket sem futtatja. A PR-ellenőrzés tehát nem helyettesíti a helyi `flutter test` futtatást.
{% endhint %}

## Elemző és lintek

Az `analysis_options.yaml` a `package:flutter_lints/flutter.yaml` szabálykészletét tölti be (a `flutter_lints` verziója `^6.0.0`), egyetlen saját szabály nélkül. Kizárt mappák: `build/`, `android/`, `ios/`, `web/`, `linux/`. A `lib/l10n/strings.g.dart` generált fájl, az elejére `// ignore_for_file: non_constant_identifier_names` kerül.

Egy szabályt ne az egész projektben kapcsolj ki. Ha muszáj, a konkrét sorra vagy fájlra tedd (`// ignore: szabály_neve`, `// ignore_for_file: szabály_neve`), és írd mellé, miért.

A `devtools_options.yaml` a Dart és Flutter DevTools bővítményeinek állapotát tárolja, jelenleg üres `extensions:` listával. Nem kell hozzányúlnod.

## A tesztek felépítése

Összesen 65 tesztfájl van. Témák szerint csoportosítva:

### Bejelentkezés, munkamenet, fiókok

| Fájl | Mit fed le |
| --- | --- |
| `accounts_test.dart` | A mentett fiók (`SavedAccount`) JSON-oda-vissza alakítása, az üres opcionális értékek elhagyása, a hiányos bejegyzések elutasítása. |
| `bugfixes_test.dart` | Vegyes regressziók: mikor számít kijelentkezésnek egy 401 vagy bejelentkező oldal, a 5xx hibák nem munkamenet-lejáratok, a `setHasICSFile`, a bukott / megfelelt tárgyak, az `onSecondary` szín. |
| `elte_outer_login_test.dart` | Az ELTE Q-tér belépés: ELTE-domain felismerés, süti-kezelés, HTML-elemző, interaktív és csendes 2FA, hibás jelszó. A fixture-ök UTF-8-ban mennek. |
| `legacy_client_test.dart` | A régi `MobileService.svc` kliens: `/Date(ms)/` dátumok, jegyek, befizetések, időszakok, hibás válasz mint üres lista. |
| `login_message_test.dart` | A Neptun bejelentkezési üzenetének kiolvasása, hogy a képernyő a valódi okot mutassa. |
| `login_refusal_test.dart` | Az elutasított jelszó felismerése (`looksLikeRefusal`), ami leállítja az automatikus bejelentkezést. |
| `modern_api_test.dart` | A modern végpontok állandói, régi fiók sosem éri el őket, a képességek elfelejtése, a hiányzó végpont csendes. |
| `renewal_prompt_gate_test.dart` | A munkamenet-megújító 2FA ablak kapuja: egyetlen megnyitás, zárolt újrabejelentkezés közben. |
| `two_factor_prompt_test.dart` | A 2FA ablak segédfüggvényei: használható TOTP kulcs felismerése, még gépelés közbeni kulcs elutasítása. |
| `authenticator_test.dart` | A TOTP: RFC 6238 tesztvektorok, visszaszámláló, formázás, URI oda-vissza. |
| `training_switcher_test.dart` | Több képzés: a `MyTrainings` feldolgozása, gyorsítótár-törlés a hitelesítő adatok megtartásával, a váltó lap, a demó BSc és MSc adatai. |
| `popups_test.dart` | A különálló ablakok: szellemjegy-választó, 2FA ablak (rossz kódnál nyitva marad), mégse. |
| `biometric_lock_test.dart` | A biometrikus zár: alapból be van kapcsolva, demó fióknál nincs, zárva marad, ha a plugin nem elérhető. |

### Tárolás és biztonság

| Fájl | Mit fed le |
| --- | --- |
| `prefs_test.dart` | A típusos beállítások (`Pref`): hibás típus alapértékre esik, 0/1 logikai tárolás, törlés utáni megtartott értékek. |
| `key_policy_test.dart` | A fejlesztői fül kulcs-szabályai: jelszó és token kulcsok sosem listázódnak, gyorsítótár-adat listázódik de nem látszik. |
| `redact_key_test.dart` | A diagnosztikai kulcsnevekből kikerülnek a Neptun-kód és az óra-azonosítók hash-ei. |
| `net_trace_redaction_test.dart` | A hálózati nyomkövetés sosem tartalmaz lekérdezési szöveget. |
| `local_backup_test.dart` | A `.nhnk` mentés: kimentés és visszaállítás hitelesítő adatok nélkül, hibás vagy ellenséges fájlok elutasítása, csak engedélyezett kulcsok visszaírása. |
| `tls_certs_test.dart` | A becsomagolt Sectigo OV R36 köztes CA betöltése a `SecurityContext`-be. |
| `updater_security_test.dart` | A frissítő: csak ennek a repónak a kiadási fájljai megbízhatók, `sha256sum` kimenet értelmezése, letöltés kiválasztása. |
| `html_links_test.dart` | A levelek linkjei: csak `http(s)` és `mailto`, veszélyes sémák elutasítása. |

### Órarend, naptár, értesítések

| Fájl | Mit fed le |
| --- | --- |
| `week_builder_test.dart` | A heti nézet felépítése: órák sorszámozása naponta, szünetjelzők, elrejtett órák kihagyása, a vizsgák sosem. |
| `study_week_test.dart` | A "hanyadik oktatási hét" számítása az időszakokból. |
| `upcoming_cache_test.dart` | A Közelgő lista gyorsítótárának oda-vissza alakítása. |
| `upcoming_group_test.dart` | A közelgő elemek csoportosítása: ez a hét, jövő hét, ez a hónap, később. |
| `timetable_sync_test.dart` | A háttérszinkron: teljes hét a widget frissítése előtt, hibás hét nem írja felül a gyorsítótárat, emlékeztetők ütemezése. |
| `calendar_sync_window_test.dart` | A naptár-szinkron ablaka egész hetekre terjed ki. |
| `native_calendar_sync_test.dart` | A natív naptár-szinkron: ismételt futás után is azonos, termet javít, törli a lemondott órákat. |
| `ics_export_test.dart` | Az `.ics` export. |
| `timetable_share_test.dart` | Az órarend PNG-export és a közös szabad idősávok QR-kóddal. |
| `class_silence_test.dart` | A csendes mód ablakai: összevonás, a feladatok és elrejtett órák kihagyása, egyedi végidők. |
| `live_class_test.dart` | Az élő óra értesítés idősávjai: elmúlt, elrejtett és duplikált órák kihagyása, 10 perccel kezdés előtt kezdődik. |
| `class_text_test.dart` | A termek és oktatók szövegének tisztítása (helykitöltők, dupla kódok). |
| `notifications_test.dart` | A helyi értesítések ütemezése, azonosító újrahasznosítás, megtagadott pontos ébresztés (a csatornák le vannak cserélve). |
| `mail_alerts_test.dart` | Az új levél értesítés: egy köteg nem szól minden letöltésnél, párhuzamos lekérések egyszer jeleznek. |
| `mail_read_test.dart` | Levél megnyitása: csak az olvasatlan bejegyzéseket jelöli, elutasított írásnál is megmarad a tartalom, hiányzó azonosítót nem találgat. |
| `grade_alerts_test.dart` | A jegyértesítések: új jegy külön értesítés, ismételt nem szól, első szinkron nem szól. |
| `neptun_outage_watch_test.dart` | A Neptun-leállás figyelő: a próba címe, 503 mellett aktív marad, helyreálláskor egy értesítés. |
| `haptics_test.dart` | A rezgésminták amplitúdóinak száma egyezik a minta hosszával. |
| `home_widgets_test.dart` | A kezdőképernyő-widgetek adatai: átlag formázása, visszaszámlálás szövege. |

### Jegyek, tárgyak, statisztika

| Fájl | Mit fed le |
| --- | --- |
| `average_calculator_test.dart` | Átlagszámítás, a 0 kredites szellemjegy csak a számtani átlagot érinti. |
| `subject_details_test.dart` | A tárgy azonosítói és követelménytípusa átmegy a gyorsítótáron. |
| `subject_graph_test.dart` | A tárgygráf: előfeltétel-elemző, mi lenne ha szimuláció, tranzitív függőségek, lap, tanterv lekérése. |
| `semester_planner_test.dart` | A félévtervező: kurzusok feldolgozása, jogosultság, ütközésmentes órarend-építés. |
| `exam_center_test.dart` | A Vizsgák oldal: feldolgozás, helyek és létszám, ütközés-elemzés. |
| `offered_grades_test.dart` | A megajánlott jegyek feldolgozása és értesítése. |
| `teachers_test.dart` | Az oktatói névjegyzék: egyedi oktatók az órákból, mentett e-mail és telefon, kijelentkezéskor törlődik. |
| `milestone_2b_test.dart` | Kézi ZH-k, óravégi felülírások, bátorító szövegek, bejelentkezési várakozás, HTML levél megjelenítése. |
| `bme_compat_test.dart` | A félévnevek rendezése (BME stílusú formátumok), érvénytelen befizetési státusz mint törölt. |

### Listák, kereső, kezdőlap

| Fájl | Mit fed le |
| --- | --- |
| `home_lists_test.dart` | A kezdőlap fülei tiszta függvényekből: köszöntés, befizetések, időszakok csoportjai, jegyek rendezése. |
| `institute_search_test.dart` | Az intézménykereső ékezet- és kisbetű-függetlensége. |
| `text_search_test.dart` | A levél és az egyetemi kereső ékezet-függetlensége. |
| `payments_timeline_test.dart` | A pénzügyi idővonal: ösztöndíjak, fizetendő tételek, `cashin` előjelek. |
| `neptun_feed_test.dart` | A Neptun hírek és feladatok (`GetTasks`) feldolgozása, összefésülés, rendezés. |
| `neptun_extras_test.dart` | Profil, kérelmek, dokumentumok, kérdőívek: JSON oda-vissza, demó adatok, oldalak megjelenése. |
| `periods_terms_test.dart` | A modern időszaksorok: duplikátumok és hibás dátumok kihagyása. |

### Nyelv, témák, külső megjelenés

| Fájl | Mit fed le |
| --- | --- |
| `language_packs_test.dart` | A generált szövegfájl egyezik az ARB-fájlokkal, magyar és angol teljes, letöltött csomagok kezelése. |
| `locale_default_test.dart` | Ismeretlen eszköznyelvnél az angol csomag lép életbe. |
| `material_locale_test.dart` | Az app nyelve a Flutter saját nyelvére (`Locale`) képződik le. |
| `oled_theme_test.dart` | Az OLED téma választása megmarad, csak a rendszertémák követik a rendszer világosságát. |
| `material_you_test.dart` | A háttérképből számolt Material You paletta olvasható marad, csak dinamikus színnel kínálja fel. |
| `glass_surface_test.dart` | A kísérleti Liquid Glass felület: alapból nincs `BackdropFilter`, nagy kontraszt kikapcsolja. |
| `whats_new_test.dart` | A Mi újdonság modell: megbízható URL-ek, verzióformátum, verzió-összehasonlítás, JSON feldolgozás. |
| `whats_new_page_test.dart` | A Mi újdonság lap: lapozás, kihagyás, ismétlés, kis képernyőn nem csúszik ki. |
| `whats_new_themes_test.dart` | A Mi újdonság lap követi az összes téma színeit, betűtípusát és kontrasztját. |

{% hint style="info" %}
A lista a fájlok neve és a bennük lévő `test(...)` címek alapján készült. Új fájl hozzáadásakor ide is vegyél fel egy sort.
{% endhint %}

## Hogyan mockoljuk a hálózatot és a tárolást

A tesztek nem érnek el valódi Neptun szervert, és nem írnak az eszköz tárolójába. A bevett technikák:

### HTTP: `MockClient` és `http.runWithClient`

A hálózati kód vagy kapja a klienst (`http.Client? client` paraméter, például az `elte_outer_login.dart` és a `neptun_outage_watch.dart` függvényei), vagy a `http.runWithClient` zónában fut le. Az utóbbira jó példa a `test/mail_read_test.dart`:

```dart
http.Client client() => MockClient((request) async {
  requests.add(request);
  return http.Response(jsonEncode({'data': {'posts': posts}, 'notification': []}), 200);
});

final result = await http.runWithClient(
  () => api.MailRequest.openMail('message-1', 'Preview'),
  client,
);
```

A kérések listájából utólag ellenőrizhető, hogy tényleg csak az engedélyezett írás ment ki (üzenet olvasottnak jelölése), és hogy hibás válasznál nem keletkezik írás.

A Mi újdonság szolgáltatásnál a kliensgyár cserélhető: `WhatsNewService.clientFactory`.

Az ELTE fixture-öket UTF-8-ban kell küldeni, mert az `http.Response(String, ...)` charset nélkül Latin-1-be kódol, és a "ő" betűnél eldobna (ezt a `test/elte_outer_login_test.dart` kommentje is jelzi).

### Beállítások: `SharedPreferences`

Minden teszt, ami a `storage.DataCache` osztályhoz nyúl, a `setUp`-ban nullázza a tárolót:

```dart
SharedPreferences.setMockInitialValues({});
```

### Titkos tároló és platformcsatornák

A `flutter_secure_storage` hívásait a teszt a csatornán keresztül válaszolja meg:

```dart
const secure = MethodChannel('plugins.it_nomads.com/flutter_secure_storage');
TestDefaultBinaryMessengerBinding.instance.defaultBinaryMessenger
    .setMockMethodCallHandler(secure, (call) async =>
        call.method == 'readAll' ? <String, String>{} : null);
```

Ugyanígy cserélik a csatornákat más tesztek is: `home_widget` (kezdőképernyő-widgetek), `dexterous.com/flutter/local_notifications` (értesítések), `flutter_timezone`. A `tearDown`-ban a kezelőt vissza kell `null`-ra állítani.

### Háttérfeladatok és platform

A `timetable_sync_test.dart` a `WorkmanagerPlatform.instance` helyére egy `RecordingWorkmanager` példányt tesz, és a `debugDefaultTargetPlatformOverride = TargetPlatform.android` beállítással Androidnak mutatja magát.

### Egyéb segédek

* `AppStrings.initialize()` szinte minden olyan tesztben kell a `setUp`-ban, amely szöveget jelenít meg.
* Az állapotot tartó osztályoknak van tesztelési visszaállítója (például `NeptunOutageWatch.resetForTest()`, `NetTrace.clear`, `DiagLog.debugForceEnabled`). A `@visibleForTesting` jelölésű tagok kifejezetten a teszteknek vannak (`lib/exam_center.dart`, `lib/neptun_outage_watch.dart`, `lib/material_you.dart`).
* Ahol lehet, tiszta függvényt tesztelünk (`home_lists_test.dart`, `week_builder_test.dart`). A `lib/whats_new.dart` szándékosan Flutter- és hálózatmentes, hogy egy tiszta Dart teszt lefedje.

## Konvenciók új tesztekhez

1. A fájl a `test/` mappába kerül, neve `<téma>_test.dart`.
2. Valós Neptun-válaszból indulj ki, de a mintát anonimizáld. A fixture-ökben szintetikus értékek legyenek (`ABC123`, `TEST`, `synthetic-token`, `https://example.invalid/hallgato`). Valódi Neptun-kód, jelszó, token, `.ics` URL, név vagy jegy nem kerülhet a tesztbe, ahogy a `CONTRIBUTING.md` is előírja.
3. Írj tesztet a hibás és az ismeretlen alakra is: a végpontok nem minden egyetemen vannak meg, ezért a hiányt csendesen kell kezelni (lásd `modern_api_test.dart`, `neptun_feed_test.dart`).
4. Ha dátumot vagy hetet számolsz, rögzíts konkrét napot (például `DateTime(2026, 12, 14)`), ne a `DateTime.now()`-t használd.
5. Az óraváltás (március és október) és az évváltás mindig érdekes határeset. A `tool/week_window_check.dart` ilyen mintákat sorol fel.
6. Hibajavításnál először az a teszt készüljön el, amely a hibát reprodukálja, utána a javítás. A `bugfixes_test.dart` ilyen regressziós gyűjtemény.
7. Új szöveg után futtasd a `dart run tool/gen_strings.dart` parancsot, különben a `language_packs_test.dart` elhasal.
8. Ha színt vagy témát módosítasz, futtasd a kontrasztellenőrzőt is (`python3 tool/contrast_check.py`, lásd az [Eszközök](eszkozok.md) oldalt).

{% hint style="warning" %}
A `CONTRIBUTING.md` egy `test/contrast_test.dart` fájlt említ a kontraszthoz. Ilyen fájl nincs a repóban. A palettákat a `tool/contrast_check.py` méri, a Material You és a Mi újdonság oldal kontrasztját pedig a `material_you_test.dart` és a `whats_new_themes_test.dart` ellenőrzi.
{% endhint %}

## Kézi ellenőrzés kiadás előtt

Az automata tesztek nem fedik le a valódi telefont: a háttérfeladatokat, az értesítéseket, a widgeteket és a valódi Neptun szervereket. Kiadás előtt ezért fizikai eszközön is végigmegyünk a fő útvonalakon.

Az ellenőrzőlista, amin legalább végig érdemes menni:

* Frissítés helyben: a 2.1.1-ről az új verzióra telepítés után a bejelentkezés megmarad.
* Minden beépített téma (például Warm Paper, Midnight Serif, Terminal Mono, Rose Quartz) tisztán néz ki az órarendben, a jegyek között és a beállításokban.
* A "hanyadik oktatási hét" helyes, vasárnap is.
* Neptun-leállás: a sáv megjelenik, a figyelő kapcsolója működik. Teszteld hibás kiszolgálóra (503) és tartalék szerverre váltással, hogy az app visszatér az elsődleges szerverre.
* Tárgygráf: a tanterv félévekre bontva jelenik meg, a kreditek helyesek, az előfeltételek a Neptunból jönnek, a lezárt, folyamatban lévő, felvehető és zárolt státuszok egyeznek a webes Neptunnal.
* Oktatói névjegyzék: keresés ékezet nélkül, a telefonszám csak a fő számot tárcsázza.
* Kézi ZH időválasztó: olvasható az összes témában.
* Offline sáv: a "frissítve" idő helyes friss adatnál.
* Értesítés, widget, csendes mód: újraindítás után is megvan-e.

A jegyzet nyitott hibákat is felsorol, ezek példák arra, mit érdemes külön megnézni: offline kényszerített szinkron, órák utáni csendes mód visszaállítása újraindítás után, naptár-szinkron képzésváltás után.

Az eredmény rögzítéséhez használd ugyanezt a szerkezetet: javított hibák, ellenőrzött területek, nyitott megállapítások (javítandó kiadás előtt, később).
