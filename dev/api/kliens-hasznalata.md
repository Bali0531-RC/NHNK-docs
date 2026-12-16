# A kliens használata a kódban

Ez a rész azt mutatja meg, hogyan hívd a Neptun-API-t az app kódjából, hogyan veszel fel új végpontot, és hogyan írsz hozzá tesztet. Minden példa a meglévő mintákat követi (`lib/API/`, `test/`).

## Belépési pontok

| Osztály | Fájl | Mire való |
| --- | --- | --- |
| `NeptunModernClient` | `lib/API/api_coms.dart` | **új modern végpontok** olvasása és egyszerű írása: `getData`, `postJson`, `postEmpty` |
| `ModernApi` | `lib/API/api_coms.dart` | olyan végpont, amelyet intézményenként megjegyzett képességgel hívsz (`fetchData`) |
| `CalendarRequest`, `MarkbookRequest`, `CashinRequest`, `PeriodsRequest`, `MailRequest`, `ProgressRequest`, `SubjectDetailsRequest`, `FinancingRequest` | `lib/API/api_coms.dart` | a régi és modern API-t egyaránt kezelő, funkciónkénti kérések |
| `LegacyNeptunClient` | `lib/API/legacy_client.dart` | a régi `MobileService.svc` hívásai |
| `NeptunExtrasApi` | `lib/API/neptun_extras_api.dart` | profil, gyűjtőszámla, kérvények, dokumentumok, kérdőívek |
| `TrainingSwitcher` | `lib/API/training_switcher.dart` | képzések lekérése és váltása |
| `NeptunFeed` | `lib/API/neptun_feed.dart` | irányítópult-feladatok és hírek |
| `ElteOuterLogin` | `lib/API/elte_outer_login.dart` | ELTE belépés |
| `InstitutesRequest` | `lib/API/api_coms.dart` | bejelentkezés, intézménylista |
| `InstituteFailover` | `lib/API/api_coms.dart` | tartalék csomópontra váltás |

Az `_APIRequest` osztály **privát** (`api_coms.dart` fájlra korlátozott). Más fájlból nem éred el, és nem is kell: a `NeptunModernClient` pontosan ennek a nyilvános homlokzata. Ha egy új funkciónak olyan hívásra van szüksége, amit a `NeptunModernClient` nem tud (például a `POST` válaszának olvasása), az új kódot az `api_coms.dart` fájlba kell tenni, az `_markPostsRead` mintájára.

## Olvasó hívás: `NeptunModernClient.getData`

```dart
import 'API/api_coms.dart' as api;

final data = await api.NeptunModernClient.getData(
  'Message/GetUnreadedMessagesCount',
);
if (data is Map && data['count'] is int) {
  // használd
}
```

A `getData(path)` a `data` mezőt adja vissza (ha a válasz nem objektum, a teljes dekódolt választ). Az útvonal az `/api/` utáni rész, lekérdezési paraméterekkel együtt. `null`-t ad, ha:

* a fiók a régi API-n van, vagy demó fiók,
* nincs intézmény URL, vagy nincs token és a megújítás sem hozott újat,
* a státusz 0 (hálózati hiba), 403, 404, 405 vagy 5xx,
* a válasz `isTopLevelAuthFailure`, vagy tartalmazza az `"ErrorMessage"` szöveget,
* a törzs nem értelmezhető JSON.

Ez azt jelenti, hogy **a `null` normális állapot**, nem hiba. A hívónak mindig kell tartalék: gyorsítótár, üres lista, vagy a funkció elrejtése.

A 401-et a `getRequestWithStatus` egyszer maga kezeli (munkamenet-megújítás és újrapróbálás), ezt nem kell a hívónak megírnia.

### Mikor `ModernApi.fetchData`

Ha a funkció olyan végpontot hív, amely nem minden intézményen létezik, és drága azt újra meg újra kipróbálni (például egy háttérfeladat percenként), használd a `ModernApi.fetchData`-t. Egyszer kipróbálja, és a `ModernSupport_<útvonal>` kulcs alatt megjegyzi, ha az intézmény `403`, `404` vagy `405`-tel válaszolt. Az útvonalat konstansként vedd fel a `ModernApi` osztályban, és vedd fel a `forgetCapabilities` listájába is, hogy a felhasználó (egy Neptun-frissítés után) újra tesztelhesse.

## Író hívás

```dart
// Üres törzs, csak a siker számít (2xx). Pl. képzésváltás.
final ok = await api.NeptunModernClient.postEmpty('MyTrainings/$id');

// JSON törzs, csak a siker számít. Pl. nyelv beállítása.
final done = await api.NeptunModernClient.postJson('SetLanguage', {'lcid': 1038});
```

Mindkettő `bool`-t ad: `true`, ha a válasz 2xx. Lejárt tokennél egyszer megújít és újrapróbál. A `POST` kimenete nem olvasható ki, ezért ha a válasz tartalma kell, új, saját függvényt írj az `api_coms.dart`-ba a `MailRequest._markPostsRead` mintájára (`postRequestRaw`, 401 esetén `_renewSession`, majd az `ErrorMessage` és a `data.isSuccessful` ellenőrzése).

{% hint style="warning" %}
Írási műveleteknél (jelentkezés, igénylés, felvétel, leadás) a kutatási szabály az, hogy ilyet **soha nem próbálunk ki egy élő fiókon** a végpont felderítése közben. Az app jelenleg csak három helyen ír: nyelvbeállítás, képzésváltás és az üzenet olvasottnak jelölése.
{% endhint %}

## Új végpont felvétele

A példában egy képzeletbeli `Dashboard/GetRemainingExamCount` hívás szerepel. **A válasz alakja kitalált**, a valódit a [vegpontok.md](vegpontok.md) szabályai szerint kell megállapítani, mielőtt bármi épül rá.

{% stepper %}
{% step %}
### Az alak megállapítása
Nézd meg a válasz mezőit és típusait **értékek nélkül**: a `tool/json_shape.py` ezt végzi.

```bash
curl -s '<url>' -H 'Authorization: Bearer <token>' | python3 tool/json_shape.py
```

Ez mezőutakat és típusokat ír (`$.data.count  int`), értékeket nem. Csak olvasó végpontot nézz meg, és ne rögzíts személyes adatot, tokent vagy lekérdezési karakterláncot. Utána jegyezd fel az alakot az `API-DOCS/schemas.md` fájlban, a nullázható és hiányzó mezőkkel együtt.
{% endstep %}
{% step %}
### Útvonal és olvasó függvény
Ha a funkciónak nincs saját osztálya, hozz létre egyet (a példák: `lib/offered_grades.dart`, `lib/exam_center.dart`). A mintát követő váz:

```dart
import 'dart:convert';

import 'package:shared_preferences/shared_preferences.dart';

import 'API/api_coms.dart' as api;
import 'storage.dart' as storage;

class RemainingExams {
  static const String path = 'Dashboard/GetRemainingExamCount';
  static const String _cacheKey = 'RemainingExams_cache';

  /// Tiszta értelmezés, külön tesztelhető. Hiányzó vagy hibás alaknál null.
  static int? parse(dynamic data) {
    if (data is! Map) return null;
    final value = data['count'];
    if (value is num) return value.toInt();
    if (value is String) return int.tryParse(value.trim());
    return null;
  }

  static Future<int?> _readCached() async {
    final prefs = await SharedPreferences.getInstance();
    return prefs.getInt(_cacheKey);
  }

  static Future<int?> fetch() async {
    // 1. Demó fiók: kitalált adat, hálózat nélkül.
    if (storage.DataCache.getIsDemoAccount() ?? false) return 3;
    // 2. Régi API: a végpont nincs, marad a gyorsítótár.
    if (!storage.DataCache.getIsModernApi()) return _readCached();

    // 3. Hívás. A null normális, nem hiba.
    final data = await api.NeptunModernClient.getData(path);
    final count = parse(data);
    if (count == null) return _readCached();

    // 4. Az utolsó jó érték eltárolása.
    final prefs = await SharedPreferences.getInstance();
    await prefs.setInt(_cacheKey, count);
    return count;
  }
}
```

A fő szabályok, amelyeket a meglévő osztályok mind követnek:

* a demó fiókot **mindig** a függvény elején kezeld, hálózati hívás nélkül,
* az ICS-importot használó fióknál (`getHasICSFile`) a legtöbb függvény üres listát ad,
* a régi API-nál a modern végpontot ne hívd, hanem adj tartalékot,
* a feldolgozó legyen tolerans: több lehetséges mezőnév, `null`-ok, szám vagy szöveg (lásd `OfferedGrades.parse`, `NeptunFeed`),
* a nyers választ ne naplózd, mert személyes adat.
{% endstep %}
{% step %}
### Lapozás, ha kell
A `sortAndPage.firstRow` és `sortAndPage.lastRow` paramétereket a lekérdezési karakterlánc része. Mivel a `lastRow` index és egy sor két oldalon is megjelenhet, deduplikálj és lépj az eddig kapott sorok számával (lásd `ExamCenterApi._paged`).

```dart
final rows = await api.NeptunModernClient.getData(
  'Exam/GetTerms?sortAndPage.firstRow=0&sortAndPage.lastRow=100',
);
```
{% endstep %}
{% step %}
### Végpont, amely nem minden intézményen létezik
Vedd fel a konstanst a `ModernApi`-ba, és hívd a `fetchData`-val:

```dart
class ModernApi {
  static const String unreadMessageCount = 'Message/GetUnreadedMessagesCount';
  static const String creditProgress = 'dashboard/creditprogress';
  // új:
  static const String remainingExams = 'Dashboard/GetRemainingExamCount';

  // ...
  static Future<void> forgetCapabilities() async {
    for (final path in [unreadMessageCount, creditProgress, remainingExams]) {
      _known.remove(path);
      await storage.saveInt(_prefKey(path), 0);
    }
  }
}
```

A `modern_api_test.dart` teszt a konstansok értékét rögzíti, ezért az új útvonal egy sorral bővíti.
{% endstep %}
{% step %}
### Felület és fordítások
A felirat a `lib/l10n/app_hu.arb` és az angol megfelelő fájl kulcsa legyen, ne beégetett szöveg. A hibaüzenetben soha ne jelenjen meg nyers szerverválasz.
{% endstep %}
{% step %}
### Dokumentáció
Add hozzá az útvonalat a [vegpontok.md](vegpontok.md) megfelelő területéhez (metódus, paraméterek, Dart függvény, rövidített minta), az alakot az `API-DOCS/schemas.md` fájlhoz, és ha új modellt vezettél be, a [semak.md](semak.md) fájlhoz.
{% endstep %}
{% endstepper %}

## Tesztelés

Valódi Neptun-szervert tesztből soha ne hívj. A meglévő tesztek három módszert használnak.

### 1. Tiszta értelmezők tesztelése

A legegyszerűbb és legtöbbet használt: a `parse` függvényt kézzel írt JSON-nal hívod, hálózat nélkül (`test/payments_timeline_test.dart`, `test/legacy_client_test.dart`, `test/subject_details_test.dart`).

```dart
test('a hiányzó vagy hibás alak null', () {
  expect(RemainingExams.parse({'count': 4}), 4);
  expect(RemainingExams.parse({'count': ' 4 '}), 4);
  expect(RemainingExams.parse({}), isNull);
  expect(RemainingExams.parse(null), isNull);
  expect(RemainingExams.parse('nem json'), isNull);
});
```

### 2. Kicserélhető adatlekérő

Több osztály lehetővé teszi, hogy a tesztben kicseréld a hálózati függvényt: az `ExamCenterApi.getData` statikus mező, a `SemesterPlannerRepository` és a `SubjectGraphRepository` `fetcher:` paramétert, a `TrainingSwitcher.fetchTrainings` `getDataOverride:`, a `switchTo` pedig `postEmptyOverride:` paramétert vesz. Új funkciónál érdemes ezt a mintát követni.

```dart
// test/exam_center_test.dart mintájára
tearDown(() => ExamCenterApi.getData = api.NeptunModernClient.getData);

test('az útvonal és a lapozás helyes', () async {
  final seen = <String>[];
  ExamCenterApi.getData = (path) async {
    seen.add(path);
    if (path == 'Exam/GetTerms') return [{'value': 't1', 'text': '2026/27/1'}];
    return [];
  };
  await ExamCenterApi.load();
  expect(seen.first, 'Exam/GetTerms');
});
```

### 3. Kamu HTTP-kliens

Ha a teljes láncot (fejlécek, útvonal, törzs, újrapróbálás) vizsgálni akarod, a `package:http/testing.dart` `MockClient` osztályát használd. Az `api_coms.dart` a `http.Client()` gyárat hívja, ezért a `http.runWithClient` a hívás idejére kicseréli a klienst. Ez a `test/mail_read_test.dart` mintája:

```dart
import 'dart:convert';

import 'package:flutter/services.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:http/http.dart' as http;
import 'package:http/testing.dart';
import 'package:nhnk/API/api_coms.dart' as api;
import 'package:nhnk/language.dart';
import 'package:nhnk/storage.dart' as storage;
import 'package:shared_preferences/shared_preferences.dart';

void main() {
  TestWidgetsFlutterBinding.ensureInitialized();
  const secure = MethodChannel('plugins.it_nomads.com/flutter_secure_storage');
  final requests = <http.Request>[];

  setUp(() async {
    SharedPreferences.setMockInitialValues({});
    // A biztonságos tároló csatornája, különben a DataCache nem indul.
    TestDefaultBinaryMessengerBinding.instance.defaultBinaryMessenger
        .setMockMethodCallHandler(
            secure, (call) async => call.method == 'readAll' ? <String, String>{} : null);
    AppStrings.initialize();
    await storage.DataCache.setIsModernApi(true);
    await storage.DataCache.setIsDemoAccount(0);
    await storage.DataCache.setInstituteUrl('https://example.invalid/hallgato');
    await storage.DataCache.setAccessToken('synthetic-token');
    requests.clear();
  });

  tearDown(() {
    TestDefaultBinaryMessengerBinding.instance.defaultBinaryMessenger
        .setMockMethodCallHandler(secure, null);
  });

  http.Client client() => MockClient((request) async {
        requests.add(request);
        return http.Response(
          jsonEncode({'data': {'count': 4}, 'notification': []}),
          200,
        );
      });

  test('a hívás a megfelelő útvonalra, tokennel megy', () async {
    final count =
        await http.runWithClient(() => RemainingExams.fetch(), client);
    expect(count, 4);
    expect(requests.single.url.path, '/hallgato/api/Dashboard/GetRemainingExamCount');
    expect(requests.single.headers['Authorization'], 'Bearer synthetic-token');
  });
}
```

Tudnivalók a kamu klienshez:

* A tesztben az intézmény URL `https://example.invalid/hallgato` (az `.invalid` TLD soha nem oldódik fel, így véletlenül sem érhet el valódi szervert), a token `synthetic-token`.
* A `MockClient` a `Content-Type`, `Authorization` és `Cookie` fejlécet is látja, tehát ellenőrizheted őket.
* Hibát a státuszkóddal szimulálsz (`http.Response('{"data":null}', 503)`), időtúllépést a kliens kivételével (`throw TimeoutException(...)`).
* Ha a `getRequestWithStatus` a hálózati hibánál a tartalék csomópontra váltaná a kérést, az `InstituteFailover.trySwitch()` a mentett hitelesítő adatok nélkül `false`-t ad, így a tesztben nem indul váltás.
* Az ELTE bejelentkezés tesztjei a `startLogin(client: ...)` és a `completeTwoFactor(client: ...)` paraméteren át kapják a `MockClient`-et, és kézzel írt HTML-oldalakkal dolgoznak (`test/elte_outer_login_test.dart`). Az ELTE oldalai UTF-8 karaktereket tartalmaznak, ezért a kamu válasznak `content-type: text/html; charset=utf-8` fejléc kell, különben a `http.Response` Latin-1-ként kódol, és a bejelentkezés hálózati hibát jelez.
* A kiesés-figyelő `probeOnce(client: ..., notify: ..., instituteUrlOverride: ...)` szintén átvehet klienst (`test/neptun_outage_watch_test.dart`).
* A képességgyorsítótárt a `setUp`-ban `SharedPreferences.setMockInitialValues({})` és `ModernApi.forgetCapabilities()` hívással nullázd (`test/modern_api_test.dart`).

### Futtatás

```bash
flutter test test/modern_api_test.dart
flutter test            # az összes
```

### Mit érdemes minden új végpontnál lefedni

| Eset | Teszt |
| --- | --- |
| Az értelmező a megfigyelt alakot olvassa | `parse` kézzel írt mintával |
| Hiányzó, `null` és váratlan típusú mezők | `parse` üres és hibás bemenettel |
| Régi API nem hívja a végpontot | `setIsModernApi(false)`, a kérések száma 0 |
| A hívás útvonala, paraméterei, fejlécei | `MockClient` |
| Hiba esetén a gyorsítótár jön | kamu 503 vagy `null` |
| Demó fiók hálózat nélkül ad adatot | `setIsDemoAccount(1)`, a kérések száma 0 |
