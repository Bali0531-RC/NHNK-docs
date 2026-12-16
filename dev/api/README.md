# Neptun API: áttekintés

Ez a rész azt írja le, hogyan beszél az NHNK a Neptunnal. Nincs hivatalos, nyilvános dokumentáció, ezért minden itt leírt dolog a kódból (`lib/API/`) és a tesztekből derül ki, vagy a kutatási jegyzetekből (`API-DOCS/`), amelyek böngészőben megfigyelt forgalomra épülnek.

{% hint style="warning" %}
Minden mintaválasz egy intézményből, egy Neptun-verzióról és egy hallgatói fiókról származik. A mezők egy része más egyetemen hiányozhat vagy `null` lehet. Semmit ne tekints általánosan igaznak, és minden új hívásnál tarts meg egy tartalék utat.
{% endhint %}

## Fejezetek

| Fájl | Tartalom |
| --- | --- |
| [Hitelesítés](hitelesites.md) | Bejelentkezés, tokenek, 2FA, ELTE külön belépési útja |
| [Végpontok](vegpontok.md) | Az app által hívott összes végpont |
| [Adatsémák](semak.md) | JSON alakok és a hozzájuk tartozó Dart modellek |
| [Az API használata a kódban](kliens-hasznalata.md) | Új végpont felvétele, tesztek írása |

## A két API-generáció

Az app két Neptun-API-t ismer. Hogy az adott fiók melyiken van, azt a bejelentkezés dönti el, és a `DataCache.getIsModernApi()` őrzi (`lib/storage.dart`).

| | Régi (legacy) | Modern |
| --- | --- | --- |
| Kódbeli név | "old API", `LegacyNeptunClient` | "modern API", `ModernApi`, `NeptunModernClient` |
| Szolgáltatás | `MobileService.svc` | REST, `/api/` alatt |
| Útvonalak | lapos, pl. `/api/GetMarkbookData` | csoportosított, pl. `/api/TakenSubjects/Terms` |
| Metódus | mindig `POST` | `GET`, ritkán `POST` |
| Azonosítás | felhasználónév és jelszó **minden kérés törzsében** | `Authorization: Bearer <JWT>` |
| Dátumformátum | `/Date(1700000000000)/` | ISO 8601 szöveg |
| Kliens | `lib/API/legacy_client.dart` | `lib/API/api_coms.dart`, `lib/API/neptun_extras_api.dart` |
| Mire elég | órarend, jegyek, üzenetek, fizetések, időszakok | az app összes funkciója |

A "2.0" szó nem egy API-verzió neve. A kutatási jegyzetekben az "added in 2.0.0" az **app** 2.0.0-s kiadására utal.

A régi API egyre ritkább. A jelenlegi intézménylistában egyetlen bejegyzés URL-je végződik `.aspx`-re (Sapientia EMTE), és az app ebből ismeri fel a régi API-t. Amit a régi API nem tud (vizsgák, kurzusfelvétel, profil, kérvények, dokumentumok, képzésváltás, megajánlott jegyek), arra a modern API-t hívó kód régi fióknál `null`-t vagy üres listát ad, vagy a gyorsítótárból olvas.

## Alap URL

Az alap URL **az intézmény listabeli URL-je**, és nincs benne beégetett `/hallgato` rész. A lista tényleges értékei eltérnek:

| Intézmény (példa) | Url a listában |
| --- | --- |
| Budapesti Műszaki és Gazdaságtudományi Egyetem | `https://neptun.bme.hu/hallgatoi` |
| Debreceni Egyetem | `https://www-h-ng.neptun.unideb.hu/hallgato_ng` |
| Budapesti Corvinus Egyetem | `https://neptun3r.web.uni-corvinus.hu/Hallgatoi` |
| Apor Vilmos Katolikus Főiskola | `https://neptun.avkf.hu/hallgatoiangular` |
| Eötvös Loránd Tudományegyetem | `https://hallgato1.neptun.elte.hu` (nincs útvonal) |
| Sapientia Erdélyi Magyar Tudományegyetem (régi API) | `https://host.sdakft.hu/semtehw/login.aspx` |

A modern API-hívások URL-je mindig `<alap URL>/api/<útvonal>`. Ebben a dokumentációban az útvonalak az `/api/` utáni részt jelölik, az alap URL helyén `https://neptun.example.hu/hallgato` áll.

A régi API-nál a bejelentkezés a `login.aspx` (vagy `/login`) végződést levágja, hozzáfűzi a `/MobileService.svc` részt, és a kapott URL-t menti el intézmény URL-ként. A kérések ezután `<mentett URL>/api/GetMarkbookData` alakúak.

ELTE-nél a bejelentkezés után az intézmény URL a terheléselosztó által kijelölt `hallgatoN` gazdagépre cserélődik (lásd [Hitelesítés](hitelesites.md)).

## Hogyan választ az app intézményt és API-t

{% stepper %}
{% step %}
### Intézménylista letöltése
`InstitutesRequest.getRawJsonWithNameUrlPairs()` a GitHubról tölti le a `universityNameUrlPairs.json` fájlt (`raw.githubusercontent.com`, 8 másodperces időkorlát). A fájl alakja:

```json
{
  "Institutes": [
    { "Name": "Budapesti Gazdasági Egyetem",
      "Url": "https://neptun18.uni-bge.hu/hallgato",
      "Fallbacks": ["https://neptun11.uni-bge.hu/hallgato", "https://neptun12.uni-bge.hu/hallgato"] }
  ]
}
```

A `Fallbacks` elhagyható. Jelenleg 54 intézmény van a listában, hétnek van tartalék csomópontja.
{% endstep %}
{% step %}
### Szűrés
`getDataFromInstitutesJSON` eldobja a `DEMO` nevű bejegyzést, a nem szöveges `Name` vagy `Url` mezőjű elemeket, és mindent, ami nem fogadható el cím. Elfogadható cím (`isAcceptableInstituteUrl`): `https`, nincs benne felhasználónév vagy jelszó, nincs a 443-tól eltérő port, a gazdagép DNS-név (legalább egy pont, nem IP-cím). A `Fallbacks` elemekre ugyanez a szűrő vonatkozik.
{% endstep %}
{% step %}
### Egyedi URL
Ha az intézmény nincs a listán, a felhasználó saját címet adhat meg. `PageDTO.isValidCustomNeptunUrl` csak `https` címet fogad el, felhasználói adat nélkül, legalább egy útvonalszegmenssel. `normalizeCustomNeptunUrl` levágja a záró `/`-t és a `/login` végződést, a `/hallgato/login.aspx` végződést pedig `/hallgato/MobileService.svc`-re cseréli.
{% endstep %}
{% step %}
### API-generáció kiválasztása
`InstitutesRequest.validateLoginCredentialsUrl` dönt:

* az URL `.aspx`-et tartalmaz: **régi API** (`LegacyNeptunClient.tryLogin`),
* az URL gazdagépe `neptun.elte.hu` vagy `*.neptun.elte.hu`: **ELTE belépés**, ami modern API-t ad (`ElteOuterLogin`),
* minden más: **modern API** (`POST /api/Account/Authenticate`).

Nincs automatikus visszaesés: ha a modern bejelentkezés elbukik, az app nem próbálja a régi API-val.
{% endstep %}
{% endstepper %}

A `API-DOCS/discovery.md` nem az intézmények felderítéséről szól, hanem arról, hogyan készült a végpontlista (böngészőben, saját munkamenetben, személyes adatok rögzítése nélkül). Új végpont felderítésekor ugyanazokat a szabályokat kövesd, lásd [Az API használata a kódban](kliens-hasznalata.md).

## Közös fejlécek

Az app nem állít be `User-Agent` fejlécet a Neptun felé (az ELTE-portál kivétel). Ami ténylegesen megy:

| Fejléc | Mikor | Érték |
| --- | --- | --- |
| `Content-Type` | minden `POST`, és a `getRequestWithStatus` `GET`-jei is | `application/json` |
| `Authorization` | minden bejelentkezés utáni hívás | `Bearer <accessToken>` |
| `Cookie` | `Account/Authenticate` és `Account/GetNewTokens` | `devicecookie-<BASE64(NEPTUNKÓD)>=<érték>`, és a `GetNewTokens`-nél a munkamenet-süti (`<név>=<JWT>`) |
| `User-Agent` | csak az ELTE portál hívásainál | `NHNK/2.1` |
| `Accept` | csak az ELTE portál hívásainál | HTML típusok |

Az `Accept-Language` nincs beállítva. A Neptun nyelvét a `SetLanguage` hívás állítja át (`lcid` 1038 magyar, 1033 angol, 1031 német), és a bejelentkezés `LCID` mezője mindig 1038.

## Időkorlátok

| Mi | Érték | Hol |
| --- | --- | --- |
| Válaszfejlécig | 45 mp | `neptunRequestTimeout`, `lib/API/api_coms.dart` |
| Törzs letöltése, ha a fejléc megjött | 3 perc | `neptunBodyTimeout` |
| TCP kapcsolat felépítése | 20 mp | `NeptunCerts.createHttpClient` (`HttpOverrides`) |
| Tartalék csomópont élet-ellenőrzése | 6 mp | `InstituteFailover._isAlive` |
| Intézménylista letöltése | 8 mp | `getRawJsonWithNameUrlPairs` |
| Nyelvi, téma és verziójegyzék (GitHub) | nincs külön korlát, hiba esetén `null` | `_tryGet` |
| ELTE portál kérései | 20 mp, legfeljebb 10 átirányítás | `ElteOuterLogin._timeout`, `_maxRedirectHops` |
| Kiesés-figyelő próba | 8 mp | `NeptunOutageWatch.probeOnce` |

A két külön korlát oka: egy csomópont, amely elfogadja a kapcsolatot, de nem válaszol, korábban sosem számított hibának, így a tartalék csomópontra váltás el sem indult. A 45 másodperc elég hosszú ahhoz, hogy egy lassú, de működő szerver (tárgyfelvételi hét) ne essen ki. A 3 perces törzskorlát lassú mobilhálózaton is elég a nagy válaszokhoz.

A kapcsolat tanúsítványellenőrzése az alapértelmezett marad. Két helyen kerül be extra bizalmi horgony: a `neptunweb.semmelweis.hu` hiányos láncot küld (a `assets/certs/sectigo_ov_r36.pem` köztes tanúsítvány pótolja), az ELTE pedig a HARICA 2021 gyökérre épül (`lib/API/elte_http_client_io.dart`, `lib/tls_certs_io.dart`). A hostnév-, lejárat- és aláírás-ellenőrzés mindkét esetben bekapcsolva marad.

## Válaszborítékok

A modern API minden válasza egy burkolóba van csomagolva:

```json
{ "data": <hasznos adat>, "notification": [] }
```

A `data` objektum vagy tömb, útvonaltól függően. A `notification` tömbben Neptun szöveges üzenetei vannak (szöveg vagy `{ "message": ... }` objektum), a `InstitutesRequest.serverMessageFrom` ezeket fűzi össze. Néhány régi útvonal hibát `{ "ErrorMessage": "..." }` alakban jelez, a `GetNewTokens` pedig a tokent a gyökérben is küldheti (`accessToken`).

A régi API válaszai nem burkoltak, hanem útvonalanként saját kulcsot használnak (`MarkBookList`, `CashinDataRows`, `PeriodList`, `MessagesList`, `calendarData`, `PeriodTermsList`). Hiba esetén `ErrorMessage` mező van bennük.

## Hibakezelés

Az `_APIRequest` osztály (`lib/API/api_coms.dart`) nem dob kivételt a hálózati hibákra, hanem szöveget vagy állapotkódot ad vissza.

| Helyzet | Mi történik |
| --- | --- |
| Hálózati hiba vagy időtúllépés | `getRequestWithStatus` `statusCode: 0` és `{"ErrorMessage": "..."}` törzs. A `postRequest` `{"ErrorMessage": "Hálózati hiba: ..."}` szöveget ad. Előtte egy tartalék csomópontra váltás is próbálkozik. |
| A szerver weboldalt küld JSON helyett | a `postRequest` a `<!DOCTYPE html` vagy `<html` kezdetből ismeri fel, és `ErrorMessage`-et ad ("Hibás URL vagy a Neptun szervere weboldalt küldött válaszként"). |
| `401`, vagy lejárt munkamenet | `isTopLevelAuthFailure`: lásd lent. Egyszer megújítja a munkamenetet, és megismétli a kérést. |
| `502`, `503`, `504` | a csomópont ki van esve (`isHostDown`), tartalék csomópontra váltás. Az 500 külön nem számít ilyennek. |
| `5xx` | `NeptunOutageWatch.reportOutage()`, nincs bejelentkezés-újrapróbálás. |
| `403`, `404`, `405` | az útvonalat az adott intézmény nem ismeri, lásd "Képesség, nem elérhetőség". |

Az `isTopLevelAuthFailure(statusCode, body)` igaz, ha a státusz 401, vagy (ha a státusz nem 5xx és a törzs nem üres) a törzs HTML oldal, vagy JSON `statusCode` mezője 401 vagy 410 (szám vagy szöveg), vagy a `Message` mező `Authorization has been denied` szöveggel kezdődik. A HTML-ellenőrzés az ELTE miatt kell: lejárt munkamenetnél a portál bejelentkező oldalra irányít át, amit a HTTP-kliens követ, így `200` érkezik HTML törzzsel `401` helyett. Az 5xx kizárása tudatos: egy összeomlott IIS HTML hibaoldala kiesés, nem lejárt munkamenet, és az újra bejelentkezés csak a fiók zárolását kockáztatná.

## Képesség, nem elérhetőség

Az intézmények eltérő Neptun-verziót futtatnak. Egy végpont, amely az egyik egyetemen működik, a másikon `404`-et adhat. Két segédosztály kezeli ezt, mindkettő `null`-t ad vissza, ha az adat nem használható:

| Osztály | Viselkedés |
| --- | --- |
| `ModernApi.fetchData(path)` | egyszer kipróbálja, és a `ModernSupport_<útvonal>` kulcs alatt megjegyzi a választ intézményenként. `403`, `404`, `405` esetén véglegesen kihagyja, átmeneti hibánál (401, 410, 5xx, hálózat) **nem** jegyzi meg. Csak a `ModernApi.unreadMessageCount` és `ModernApi.creditProgress` használja. |
| `NeptunModernClient.getData(path)` | ugyanúgy `null`-t ad hibánál, de nem tárol képességet, és ha nincs token, megújítja a munkamenetet. Az újabb funkciók (profil, vizsgák, tervező, dokumentumok) ezt használják. |

Mindkettő `null`-t ad régi API-nál és demó fióknál is. Ez a szabály: a hívó mindig megtartja a saját tartalék útját (gyorsítótár, üres lista, rejtett felület).

## Tartalék csomópontok és kiesés

Egyes intézmények több egyenértékű Neptun-csomópontot futtatnak (a Pannon `neptun-ws01` és `neptun-ws03`, az ELTE `hallgato1` és `hallgato5` között). Egy halott csomópont általában lefagy, nem utasít el.

A `InstituteFailover.trySwitch()` akkor indul, ha egy kérés kivételt dob, vagy `502`, `503`, `504` érkezik. Nem indul, ha:

* már fut egy váltás (`_switching`), vagy fiókváltás miatt szüneteltetett a munkamenet (`withSessionsPaused`),
* nincs mentett felhasználónév vagy jelszó, vagy demó fiók,
* a jelszót korábban elutasították (`credentialsRejected`), vagy bejelentkezési korlátozás (`loginBackoffActive`) él.

Ha indulhat, a mentett tartalék lista (`URL_Fallbacks`) vagy a letöltött intézménylista `Fallbacks` mezője alapján végigmegy a csomópontokon. Egy jelöltet akkor választ, ha az `_isAlive` igazat ad: `GET <jelölt>/api/Account/Authenticate` 6 másodpercen belül válaszol, nem 5xx, és a törzs nem HTML (egy élő csomópont JSON hibával utasítja vissza a `GET`-et). Ezután **újra bejelentkezik** a mentett adatokkal az új csomóponton, mert a tokenek és sütik csomópontonként érvényesek. Ha nem sikerül, az előző URL, access token, refresh token és süti visszaáll. Ha a jelszót a Neptun elutasította, a többi csomópontot nem próbálja, mert a csomópontok egy fiókadatbázison osztoznak.

Siker esetén a kérés az új gazdagépre építve (`rebuild`) még egyszer lefut. A `swapOrigin` megtartja az útvonalat, csak a gazdagépet cseréli.

A `NeptunOutageWatch` (`lib/neptun_outage_watch.dart`) a felhasználónak jelzi a kiesést:

| Esemény | Hatás |
| --- | --- |
| `reportOutage()` | `outageNotifier` igaz. Csak akkor, ha van hálózat, nem demó fiók, és nincs ICS fájl. |
| `reportSuccess()` | törli a jelzést, és leállítja a figyelést. |
| `startWatch()` | 60 másodpercenként `probeOnce()`, plusz háttérfeladat. |
| `probeOnce()` | `GET` az `buildProbeUri` címre, 8 mp. Ha a státusz kisebb 500-nál, értesítést küld ("A Neptun újra elérhető!"), és leáll. |

A próbacím: ha az URL `/hallgato`-ra végződik (a `/MobileService.svc` levágása után), akkor `<alap>/api/Account/Authenticate`, különben `<alap>/`. Egy élő csomópont a `GET`-et JSON hibával utasítja vissza, ami az 500 alatt van, ezért "él"-nek számít.

## Speciális módok

| Mód | Hatás a hívásokra |
| --- | --- |
| Demó fiók (`DEMO` / `DEMO`) | egyetlen kérés sem megy a hálózatra, a függvények beépített mintaadatot adnak, ami követi az app nyelvét. |
| ICS fájl (`getHasICSFile`) | a felhasználó importált naptárat használ, bejelentkezés nincs. Az órarend, jegyek, üzenetek és fizetések üres listát adnak. |
| Offline (`!getHasNetwork`) | az érintett függvények (profil, kérvények, dokumentumok, kérdőívek, vizsgák, fizetések) a gyorsítótárat adják. Néhány `force` paraméterrel a hálózatot is megpróbálja. |
