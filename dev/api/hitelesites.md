# Hitelesítés

A bejelentkezés kódja a `lib/API/api_coms.dart` `InstitutesRequest` osztályában van, az ELTE-é a `lib/API/elte_outer_login.dart` fájlban. Az érintett Neptun-adatokat (token, süti, jelszó, TOTP-titok) a `DataCache` a biztonságos tárolóban őrzi (`flutter_secure_storage`).

## Belépési pont

Mindent a `InstitutesRequest.validateLoginCredentialsUrl(url, felhasználónév, jelszó)` vezérel. Egész számot ad vissza:

| Érték | Jelentés |
| --- | --- |
| `1` | sikeres bejelentkezés, a token elmentve |
| `2` | a fiók kétlépcsős kódot kér, és nincs tárolt TOTP-titok, ami válaszolhatna |
| `0` | hiba, a `lastLoginRejected`, `lastLoginThrottled`, `lastLoginWasNetworkFailure` és `lastLoginMessage` mondja meg, miért |

A döntési sorrend:

{% stepper %}
{% step %}
### Demó fiók
Ha a felhasználónév és a jelszó is `DEMO`, a függvény `setIsDemoAccount(1)` hívással azonnal `1`-et ad. Nem megy kérés a hálózatra, a további hívások a beépített mintaadatot használják (lásd [Áttekintés](README.md)).
{% endstep %}
{% step %}
### URL normalizálás
A záró `/`, a `/login` vagy `/login.aspx` végződés és a `/MobileService.svc` végződés levágódik.
{% endstep %}
{% step %}
### ELTE
Ha az URL nem `.aspx`, és `ElteOuterLogin.isElteUrl` igaz (gazdagép pontosan `neptun.elte.hu` vagy `.neptun.elte.hu`-ra végződik): `_tryElteLogin`.
{% endstep %}
{% step %}
### Régi API
Ha az URL `.aspx`-et tartalmaz: `LegacyNeptunClient.tryLogin`, ami `1` vagy `0`-t ad (2FA nincs).
{% endstep %}
{% step %}
### Modern API
Minden más: `_tryModernLogin`.
{% endstep %}
{% endstepper %}

A `validateLoginCredentials(Institute, ...)` előbb elmenti az intézmény tartalék URL-jeit (`URL_Fallbacks`), majd hívja a fenti függvényt. A jelszó csak akkor kerül tárolásra, ha a Neptun elfogadta (`1`) vagy kódot kért (`2`): `retryWithNewPassword`.

## Modern API: jelszavas bejelentkezés

{% stepper %}
{% step %}
### Kérés
```http
POST /hallgato/api/Account/Authenticate HTTP/1.1
Host: neptun.example.hu
Content-Type: application/json
Cookie: devicecookie-QUJDMTIz=<eszköz süti, ha van>

{
  "userName": "ABC123",
  "password": "<jelszó>",
  "captcha": "",
  "captchaIdentifier": "",
  "token": "",
  "LCID": 1038
}
```

A `Cookie` fejléc csak akkor megy, ha a felhasználóhoz már van mentett eszköz süti. A név a **nagybetűs** Neptun-kód Base64 kódolása (`ABC123` esetén `QUJDMTIz`).
{% endstep %}
{% step %}
### Válasz: siker
```http
HTTP/1.1 200 OK
Set-Cookie: devicecookie-QUJDMTIz=<érték>; ...
Set-Cookie: <GUID>=eyJ<JWT>; HttpOnly; ...
Content-Type: application/json

{
  "data": {
    "userName": "ABC123",
    "accessToken": "eyJ<JWT>",
    "isCaptchaRequired": false,
    "isTwoFactorRequired": false,
    "sessionTimeoutInMinutes": 0
  },
  "notification": []
}
```

Az app a `data.accessToken` értékét menti (`setAccessToken`), beállítja `setIsModernApi(true)`, az intézmény URL-t, törli a `credentialsRejected` jelzőt, érvényteleníti a képzésazonosítót, és a háttérben visszaállítja a korábban választott képzést (`TrainingSwitcher.restorePreferredTrainingIfNeeded`).
{% endstep %}
{% step %}
### Sütik mentése
`_extractAndSaveCookiesAndTokens` a `Set-Cookie` fejlécből két dolgot olvas ki reguláris kifejezéssel:

| Süti | Minta | Hova kerül |
| --- | --- | --- |
| eszköz süti | `devicecookie-<BASE64>=<érték>` | `setDeviceCookie(felhasználónév, érték)`, felhasználónként |
| munkamenet süti | `<név>=eyJ...` (JWT értékű) | `setRefreshToken` (csak az érték) és `setSessionCookie` (a teljes `név=érték` pár) |

A teljes párra azért van szükség, mert a `GetNewTokens` a süti nevét is várja.
{% endstep %}
{% endstepper %}

A `package:http` több `Set-Cookie` fejlécet egyetlen, vesszővel összefűzött szövegként ad át, ezért az app nem darabolja szét a fejlécet, hanem reguláris kifejezéssel keresi a két sütit.

## Kétlépcsős azonosítás (2FA)

Ha a fiókon be van kapcsolva a TOTP, a jelszavas hívás **nem ad tokent**. A kutatási jegyzetek szerint ilyenkor `202` érkezik, de az app nem a státuszkódra figyel, hanem a törzsre:

```json
{ "data": { "isTwoFactorRequired": true }, "notification": [] }
```

Az app a `data.isTwoFactorRequired` vagy a `data.requiresTwoFactor` mezőt nézi, és csak akkor kezeli kódkérésnek, ha a státusz kisebb 400-nál. Egy elutasított kérés soha nem nyithat kódbekérőt: a hibás hitelesítő adatokkal végzett kódbeküldés pont az, ami elégeti a próbálkozásokat, és elég sok után a Neptun-fiókot felfüggesztik.

A második lépés ugyanaz a végpont, kitöltött `token` mezővel:

```http
POST /hallgato/api/Account/Authenticate HTTP/1.1
Content-Type: application/json
Cookie: devicecookie-QUJDMTIz=<eszköz süti, ha van>

{
  "userName": "ABC123",
  "password": "<jelszó>",
  "captcha": "",
  "captchaIdentifier": "",
  "token": "123456",
  "LCID": 1038
}
```

Ezt a `InstitutesRequest.submitTwoFactorCode(felhasználónév, jelszó, kód)` küldi. Sikeres, ha a válasz `data.accessToken` mezője kitöltött. Itt az app a `lastLoginMessage` értéket nem frissíti, és a hibát nem bontja refusal/throttle ágra.

### Automatikus kód tárolt titokkal

Ha a felhasználó eltárolta a TOTP-titkot (`DataCache.getTotpSecret`, a biztonságos tárolóban), a `_tryModernLogin` maga generálja a kódot és beküldi, így a munkamenet-megújítás nem kér újabb kódot:

| Paraméter | Érték (`lib/API/totp.dart`) |
| --- | --- |
| Algoritmus | HMAC-SHA1 |
| Jegyek | 6 |
| Periódus | 30 másodperc |
| Titok | base32 (`ABCDEFGHIJKLMNOPQRSTUVWXYZ234567`), vagy egy teljes `otpauth://` URI, amiből `extractSecret` kiszedi |

Ha az automatikus kódot a szerver elutasítja, a függvény `2`-t ad, és a felhasználónak kell begépelnie a kódot. A tárolt token ilyenkor érintetlen marad: egy korábbi változat egy nem létező `twoFactorLoginToken` mezőt írt, és ezzel egy még használható munkamenetet semmisített meg.

## Token és munkamenet megújítása

A hozzáférési token (JWT) rövid életű. Három szint védi a folytonosságot.

### 1. Kérés közbeni 401

A `getRequestWithStatus` és a `getBytes` minden hívása, ha `isTopLevelAuthFailure` igaz és még nem volt újrapróbálás (`isRetry`), meghívja a `_renewSession()` függvényt, majd az új tokennel **egyszer** megismétli a kérést. A `NeptunModernClient._postRaw` ugyanezt teszi a `POST`-okra.

### 2. `Account/GetNewTokens`

A `_renewSession` modern API-nál először a `tryTokenRefresh()` függvényt hívja:

```http
POST /hallgato/api/Account/GetNewTokens HTTP/1.1
Authorization: Bearer eyJ<lejárt vagy lejáró access token>
Content-Type: application/json
Cookie: <GUID>=eyJ<munkamenet JWT>; devicecookie-QUJDMTIz=<eszköz süti>

{}
```

```json
{ "accessToken": "eyJ<új JWT>" }
```

A kérés mindkettőt kell, az access tokent és a munkamenet-sütit, külön-külön elutasítják. Kód nincs, 2FA nem érintett. Az új token a gyökérben (`accessToken`) vagy a `data.accessToken` helyen érkezhet, az app mindkettőt elfogadja. Siker esetén a képzésazonosító gyorsítótára törlődik, és az újonnan kapott sütik is mentésre kerülnek.

### 3. Teljes újra bejelentkezés

A `_renewSession` két védelmet minden más előtt alkalmaz. Ha fiókváltás vagy kilépés folyik (`_sessionsPaused`), kihagyja a megújítást. Ha az előző megújítás 5 másodpercnél frissebben ért véget, szintén kihagyja: egy csoportnyi egyszerre elbukó kérés így csak egy megújítást indít, a többi legfeljebb 15 másodpercig várja meg az eredményét.

Ha a `GetNewTokens` nem sikerül (vagy régi API-nál), a `_renewSession` a mentett felhasználónévvel, jelszóval és URL-lel újra meghívja a `validateLoginCredentialsUrl`-t, de csak ha a következő feltételek rendben vannak:

| Feltétel | Mi történik |
| --- | --- |
| nincs mentett felhasználónév, jelszó vagy URL | `onCorruptedSessionDetected` (sérült munkamenet, pl. visszaállított kulcstár után) |
| nyitva van egy kódbekérő (`renewalPromptGate.blocksRelogin`) | nem indít új bejelentkezést, mert az új portál-munkamenet érvénytelenítené a gépelt kódot |
| háttér izolátum, ELTE, nincs tárolt TOTP-titok | nem indít, mert háttérben nincs kinek kódot kérni |
| `loginBackoffActive()` | kihagyja, amíg a korlátozás tart |
| `credentialsRejected` | `onCredentialsRejected`, nem próbálja újra a jelszót |

Ha a bejelentkezés `2`-t ad, az app megnyitja a kódbekérőt (`onTwoFactorNeededForRenewal`), vagy ha még nincs főképernyő (hidegindítás lejárt munkamenettel), beállítja a `twoFactorPromptPending` jelzőt, amit a főképernyő nyitáskor felvesz.

## Elutasítás és korlátozás megkülönböztetése

Egy hibás jelszó és egy Neptun-oldali korlátozás (captcha, "túl sok próbálkozás") ugyanúgy `0`-t ad, de a következményük ellentétes. Hibás jelszavaknál az app megáll és új jelszót kér. Korlátozásnál várakozik, mert egy helyes jelszó ugyanezt a választ kapná, és az ismételt próba csak hosszabbítja a zárat.

```dart
// lib/API/api_coms.dart
static bool looksLikeThrottle(String? message, {bool captchaRequired = false}) {
  if (captchaRequired) return true;
  final m = (message ?? '').toLowerCase();
  return const ['captcha', 'túl sok', 'too many'].any(m.contains);
}
```

A `looksLikeRefusal(status, message, {captchaRequired, answeredWithoutToken})` igaz, ha:

* a státusz 200, 400, 401 vagy 403 (más kód, pl. 429 vagy 503, nem jelszóítélet),
* nem korlátozás (`looksLikeThrottle` hamis),
* az üzenet nem tartalmazza a `karbantart` vagy `maintenance` szót,
* és van üzenet, **vagy** a válasz `data` blokkot adott token és kódkérés nélkül (`answeredWithoutToken`).

A tesztek (`test/login_refusal_test.dart`) rögzítik, hogy egy üres `notification` melletti `data` blokk is elutasításnak számít, míg a `200` üzenet nélkül nem.

| Jelző (`InstitutesRequest`) | Mikor igaz | Következmény |
| --- | --- | --- |
| `lastLoginRejected` | a Neptun elérhető volt, és nemet mondott | `DataCache.setCredentialsRejected(true)`: az app nem próbál automatikusan újra, a főképernyő "jelentkezz be újra" értesítést mutat |
| `lastLoginThrottled` | captcha vagy "túl sok" üzenet | `DataCache.startLoginBackoff(45 perc)`: az automatikus bejelentkezések szünetelnek |
| `lastLoginWasNetworkFailure` | nem jött válasz, vagy értelmezhetetlen volt | nem ítélet a jelszóról, a hibát nem jelzi elutasításként |
| `lastLoginMessage` | a `notification` szövegei összefűzve | a login képernyő ezt mutatja a "rossz jelszó" helyett |

A felület külön is lassít: a beállító képernyő a harmadik sikertelen kísérlettől visszaszámlálót mutat (`PageDTO.loginCooldownSeconds`). A várakozás 15 másodperccel indul, kísérletenként megduplázódik (30, 60, 120, 240), és 300 másodpercnél megáll. Hálózati hibánál nincs várakozás.

## Régi API: bejelentkezés

A régi API-nak nincs külön bejelentkezése, a hitelesítő adatok minden kérés törzsében mennek. A `LegacyNeptunClient.tryLogin` egyszerűen kipróbál egy olvasó hívást:

```http
POST /semtehw/MobileService.svc/api/GetTrainings HTTP/1.1
Host: host.sdakft.hu
Content-Type: application/json

{ "UserLogin": "ABC123", "Password": "<jelszó>" }
```

Ha a válasz JSON objektum, és az `ErrorMessage` mező `null` vagy hiányzik, a bejelentkezés sikeres: `setIsModernApi(false)` és `setInstituteUrl('<alap>/MobileService.svc')`. Tokent és sütit a régi API nem használ, a kétlépcsős azonosítás nem támogatott.

## ELTE: külső bejelentkezés

Az ELTE nem a szokásos `Account/Authenticate` végpontot használja. A hallgató egy külön ASP.NET Core portálon (`https://neptun.elte.hu`, "Pótlap" vagy Q-tér) jelentkezik be Neptun-kóddal, jelszóval és TOTP-kóddal. A portál ezután egyszer használatos `guid`-del átadja a böngészőt az Angular hallgatói webnek (`hallgatoN.neptun.elte.hu`), amely a `guid`-et `Account/OuterLogin` hívással cseréli normál JWT-re. A kód: `ElteOuterLogin` (`lib/API/elte_outer_login.dart`), a tesztek: `test/elte_outer_login_test.dart`.

A bejelentkezés után minden hívás a rendes modern API-n megy, csak a belépés különbözik.

### Mikor használja az app

`ElteOuterLogin.isElteUrl(url)` igaz, ha a gazdagép pontosan `neptun.elte.hu`, vagy `.neptun.elte.hu`-ra végződik, és az URL nem `.aspx`.

### A folyamat

```mermaid
sequenceDiagram
    autonumber
    participant A as NHNK (ElteOuterLogin)
    participant P as neptun.elte.hu (portál)
    participant W as hallgatoN.neptun.elte.hu

    A->>P: GET /Account/Login
    P-->>A: 200, bejelentkező űrlap + .Potlap.Antiforgery süti
    A->>P: POST /Account/Login (LoginName, Password, ReturnUrl, __RequestVerificationToken)
    alt hibás adatok
        P-->>A: 200, ugyanaz az űrlap + hibaüzenet
        Note over A: failed, credentialsRefused
    else helyes adatok
        P-->>A: 302 /Account/Login2FA?NeptunCode=...&Key=...
        A->>P: GET /Account/Login2FA
        P-->>A: 200, TOTP űrlap
        A->>P: POST /Account/Login2FA (rejtett mezők + TOTPCode)
        alt hibás vagy lejárt kód
            P-->>A: 200, TOTP űrlap újra hibával
            Note over A: failed, új függő munkamenet
        else jó kód
            P-->>A: 302 /
            A->>P: GET /
            P-->>A: 200, főoldal (Hallgatói web hivatkozás)
            A->>P: GET /ToNeptunWeb/ToNeptunHWeb
            P-->>A: 200, átadó űrlap
            A->>P: POST /ToNeptunWeb/ToNeptunHWeb (NeptunWebType=HWeb, NeptunWebIndex, token)
            P-->>A: 302 https://hallgatoN.neptun.elte.hu/outerlogin?GUID=...
            Note over A: itt megáll, az oldalt nem tölti be
            A->>W: POST /api/Account/OuterLogin {guid, lcid}
            W-->>A: 200 {data:{accessToken}} + refresh süti
        end
    end
```

### Lépésről lépésre

{% stepper %}
{% step %}
### Bejelentkező oldal
`GET https://neptun.elte.hu/Account/Login`. Az oldalon három űrlap van, a bejelentkezőt a nevei alapján találja meg az app (van `LoginName` és `Password` nevű mező), nem a sorrendje alapján. A `/Home/SetLanguage` és a `/Home/SetTheme` űrlap nem kell. Az antiforgery sütit (`.Potlap.Antiforgery`) és a `__RequestVerificationToken` rejtett mezőt vissza kell küldeni.
{% endstep %}
{% step %}
### Hitelesítő adatok
```http
POST /Account/Login HTTP/1.1
Host: neptun.elte.hu
Content-Type: application/x-www-form-urlencoded
Cookie: .Potlap.Antiforgery=<érték>; .Potlap.Session=<érték>
User-Agent: NHNK/2.1

LoginName=ABC123&Password=<jelszó>&ReturnUrl=&__RequestVerificationToken=<token>
```

Az app az űrlap **összes** rejtett mezőjét elküldi a két hitelesítő mező mellett. Eredmény:

| Válasz | Jelentés |
| --- | --- |
| `200`, ugyanaz a bejelentkező űrlap | elutasított adatok. A `validation-summary-errors` szövegét a `extractValidationError` olvassa ki. |
| `302`, `Location: /Account/Login2FA?NeptunCode=...&Key=...` | helyes adatok, jön a TOTP lépés. A `Key` kísérletenkénti titok, soha nem kerül naplóba. |
{% endstep %}
{% step %}
### TOTP űrlap
A `findTwoFactorForm` a látható szöveges mezővel rendelkező űrlapot keresi (típus `text`, `number`, `tel` vagy `password`), és a kódmezőt a `totp|code|token|otp|pin` név alapján azonosítja. A valós űrlap (HAR alapján):

| Mező | Típus | Érték |
| --- | --- | --- |
| `Phase` | rejtett | `RequestTOTP` |
| `Rendered` | rejtett | átlátszatlan szerverérték, változatlanul vissza |
| `NeptunCode` | rejtett | a felhasználó Neptun-kódja |
| `Key` | rejtett | kísérletenkénti kulcs |
| `ReturnUrl`, `CodePrefix` | rejtett | üres |
| `HasTOTP`, `HasEmail` | rejtett | `True` |
| `TOTPCode` | szöveg | 6 számjegy |
| `__RequestVerificationToken` | rejtett | minden megjelenítésnél változik |

Az oldalon két névvel ellátott gomb is van (`GetTOTPPairing`, `GetEmail`), ezeket **nem** szabad elküldeni, mert újraparosítást vagy e-mail kódot indítanának. Mivel `<button>` elemek, a feldolgozó természetes módon kihagyja őket.

```http
POST /Account/Login2FA HTTP/1.1
Host: neptun.elte.hu
Content-Type: application/x-www-form-urlencoded

Phase=RequestTOTP&Rendered=<...>&NeptunCode=ABC123&Key=<...>&ReturnUrl=&HasTOTP=True&HasEmail=True&CodePrefix=&TOTPCode=123456&__RequestVerificationToken=<token>
```

Ha van tárolt TOTP-titok, az app maga generálja a kódot, és azonnal beküldi. Ha elutasítják, a függő munkamenet megmarad, és `twoFactorRequired` állapotban a felhasználót kérdezi.
{% endstep %}
{% step %}
### Átadás a hallgatói webnek
Sikeres kód után `302 /`. A főoldal navigációjában a `Hallgatói web` hivatkozás a `/ToNeptunWeb/ToNeptunHWeb` címre mutat. Egy sima `GET` ide csak az átadó űrlapot adja, a `guid` a **`POST`** átirányításából jön:

```http
POST /ToNeptunWeb/ToNeptunHWeb HTTP/1.1
Host: neptun.elte.hu
Content-Type: application/x-www-form-urlencoded

NeptunWebType=HWeb&NeptunWebIndex=&__RequestVerificationToken=<token>
```

```http
HTTP/1.1 302 Found
Location: https://hallgato1.neptun.elte.hu/outerlogin?GUID=<36 karakteres guid>&languageid=<id>
```

{% hint style="info" %}
Nem ellenőrzött: a `GET /ToNeptunWeb/ToNeptunHWeb` válaszának pontos felépítése egyik rögzítésben sem szerepel. Az átadó űrlapot a rákövetkező POST-ból következtettük ki.
{% endhint %}

A `ToNeptunHWeb` terheléselosztó: egy `hallgatoN` gazdagépre irányít (a lista `hallgato1`..`hallgato5`). A lekérdezési kulcs `GUID` (nagybetűs), az app kisbetűsen (`guid`) is elfogadja. Az `extractOuterLoginTarget` csak olyan címet fogad el, amelynek gazdagépe ELTE Neptun-gazdagép. Ha a `guid` már egy korábbi átirányításban megjelent, az app nem küld külön átadó kérést.

Ha az átirányítás nincs meg, a feldolgozó sorrendben próbál: átirányítás `Location` fejléce, `<meta http-equiv=refresh>`, `window.location`, `<a href>` guid-del, a `NeptunWebType` mezős űrlap elküldése, és végül a **pontosan** `Hallgatói web` vagy `Student web` szövegű hivatkozás megnyitása. Nem szabad részleges szövegegyezést használni, mert a súgómenüben `Neptun hallgatói web dokumentáció` is szerepel (Atlassian hivatkozás).

**Az átirányítás követésénél az app megáll**: a `guid`-et tartalmazó oldalt nem tölti be, mert a böngésző JavaScriptje ezt a `guid`-et elhasználná.
{% endstep %}
{% step %}
### guid cseréje tokenre
```http
POST /api/Account/OuterLogin HTTP/1.1
Host: hallgato1.neptun.elte.hu
Content-Type: application/json

{ "guid": "<guid>", "lcid": 1038 }
```

```http
HTTP/1.1 200 OK
Set-Cookie: <GUID>=eyJ<JWT>; ...

{
  "data": {
    "userName": "ABC123",
    "accessToken": "eyJ<JWT>",
    "isCaptchaRequired": false,
    "isTwoFactorRequired": false,
    "sessionTimeoutInMinutes": 0
  },
  "notification": []
}
```

Nincs `Authorization` fejléc. Az app a `data.accessToken` vagy a gyökérbeli `accessToken` mezőt fogadja el. Egy `guid` érvénytelen vagy lejárt voltát a szerver `302`-vel, `{"data":"https://neptun.elte.hu/Account/LogoutFromNeptun","notification":[]}` törzzsel jelzi (a böngésző `401`-et vár). Az app minden `data.accessToken` nélküli választ hibának tekint, az átirányítást nem követi, és ilyenkor az egész folyamatot elölről kell kezdeni.
{% endstep %}
{% step %}
### Mentés
`_persistElteSuccess` elmenti a tokent, `setIsModernApi(true)`, törli a `credentialsRejected` jelzőt, és az intézmény URL-t **a feloldott `hallgatoN` címre** cseréli (a terheléselosztás miatt ez bejelentkezésenként más lehet). Az `OuterLogin` válasz sütijét ugyanaz az `_extractAndSaveCookiesAndTokens` menti, mint a szokásos belépésnél.
{% endstep %}
{% endstepper %}

### Eredmények és hibák

A `ElteOuterLogin.startLogin` és a `completeTwoFactor` egy `ElteAuthOutcome` objektumot ad, az állapot `ElteAuthStatus`:

| Állapot | Jelentés | `validateLoginCredentialsUrl` eredménye |
| --- | --- | --- |
| `ok` | megvan a token | `1` |
| `twoFactorRequired` | a függő munkamenet (`EltePendingSession`: sütik, TOTP űrlap, oldal URL) memóriában marad | `2` |
| `failed` | a portál elutasította, vagy nincs guid. A `message` a portál magyar szövege. | `0`, és ha `credentialsRefused`, `lastLoginRejected` |
| `networkError` | hálózati kivétel, 5xx a portálon, TLS hiba | `0`, `lastLoginWasNetworkFailure` |

Az ELTE ágon a `lastLoginRejected` csak akkor igaz, ha a portál űrlapja nem üres hibaüzenettel jelent meg újra, és az üzenet nem korlátozás, nem karbantartás. Egy üzenet nélkül újrarajzolt űrlap lehet lejárt antiforgery token vagy elveszett süti is, ezért az nem számít elutasításnak.

A függő munkamenetet csak memóriában tartja az app (`_pendingElteSession`), süti vagy token nem kerül lemezre. Ha az alkalmazás újraindul a kódbekérés közben, a `_submitElteTwoFactorCode` elölről indítja a folyamatot (`startLogin`).

### Biztonsági szabályok

* Csak `https` és `isElteUrl` gazdagépek. Bármely átirányítás, amely elhagyja az ELTE Neptun-gazdagépeket vagy `http`-re vált, `StateError`-t dob, ami `networkError`.
* A portálsütik (`ElteCookieJar`, memóriában) nem mehetnek nem ELTE gazdagépre, és az átirányításokat nem a HTTP-kliens követi automatikusan (`followRedirects = false`), hanem az app maga, legfeljebb 10 lépésig.
* Egy lejárt süti (`expires` 1970-ben, `Max-Age` legfeljebb 0, üres érték) törli a bejegyzést. A `package:http` az összes `Set-Cookie` fejlécet vesszővel fűzi össze, ezért a feldolgozó csak ott darabol, ahol a vessző után `név=` következik, mert az `expires` dátum (`Thu, 01 Jan 1970`) is tartalmaz vesszőt.
* Jelszót, TOTP-kódot, antiforgery tokent, sütit, `guid`-et és JWT-t a napló nem tartalmaz (`DiagLog`, lásd lent).
* Időkorlát: 20 másodperc kérésenként.

### TLS: HARICA gyökér

Az ELTE láncában a gyökér a HARICA TLS RSA Root CA 2021. A régebbi Android-eszközök gyökértárában ez nem szerepel, ezért `HandshakeException: CERTIFICATE_VERIFY_FAILED` jön, és az app "nem érhető el a Neptun" üzenetet mutat. A javítás két helyen él: a bejelentkezési kliens (`createElteHttpClient`) saját `SecurityContext`-et használ a gyökérrel, és az app indulásakor az alapértelmezett környezetbe is bekerül (`installBundledIntermediateCerts`), mert a bejelentkezés utáni minden hívás (`GetNewTokens`, órarend) az alapértelmezett tárat használja. A gazdagépnév-, lejárat- és aláírás-ellenőrzés bekapcsolva marad. Ugyanilyen hibát okoz egy hibás eszközóra is: az ELTE tanúsítványa 2026 augusztusától érvényes, korábbi dátumú telefonon `certificate is not yet valid` jön.

### Munkamenet-megújítás ELTE-nél

`_persistElteSuccess` az `OuterLogin` válasz sütijét is menti, így a `GetNewTokens` próbálkozás ELTE-nél is lefut, mint bármely modern fióknál. Ha nem sikerül, a `_renewSession` a teljes ELTE folyamatot futtatja újra (nem az `Authenticate`-et), ami tárolt jelszóval és TOTP-titokkal csendes. A háttér izolátum tárolt titok nélkül nem indít ilyet.

{% hint style="info" %}
Nem ellenőrzött: még nincs igazolva, hogy az `OuterLogin` valóban ad `sess-guid` sütit, és hogy a `GetNewTokens` működik-e ELTE-s munkamenettel. A kód ezért előbb a `GetNewTokens`-t próbálja, és ha az nem sikerül, újra lefuttatja a teljes ELTE-s belépést.
{% endhint %}

### Hibakeresés eszközön

Az előzetes (pre-release) kiadások `NHNK_DEBUG_LOG=true` jelzővel készülnek, és a bejelentkező képernyőn a napló másolható és fájlba menthető (`lib/API/diag_log.dart`). A napló csak lépéseket tartalmaz: metódus, gazdagép, útvonal lekérdezés nélkül, státuszkód, átirányítás célja, süti- és mezőnevek, értékhossz, JSON-kulcsok, kivételtípus. A regisztrált titkok (felhasználónév, jelszó, TOTP-kód, `guid`, token) és minden token-, JWT-, guid-, e-mail-, Neptun-kód- vagy lekérdezés-szerű minta íráskor és exportáláskor is törlődik. A kiadási és Play-buildek ezt sosem kapcsolják be.
