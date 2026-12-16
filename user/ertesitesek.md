# Értesítések

Az NHNK kétféle értesítést küld. Az egyik az **időzített**: az app előre beütemezi őket a telefon ébresztőszolgáltatásába (órák, vizsgák, befizetések, időszakok). A másik az **azonnali**: a háttérben futó ellenőrzés találja meg a változást, és ekkor szól (jegy, üzenet, megajánlott jegy, vizsgahely, Neptun-leállás vége). Külön áll az **Aktuális óra értesítés**, ami folyamatos, néma kijelzés, nem figyelmeztetés.

Minden értesítés a telefonodon készül el, az app nem használ saját szervert vagy felhőalapú push szolgáltatást. Ezért függ attól, hogy a telefon engedi-e az appot a háttérben futni. Ha valami nem érkezik meg, ugorj a [hibaelhárítási részre](#ha-nem-erkeznek-meg-az-ertesitesek).

{% hint style="info" %}
A kapcsolók helye: **Beállítások > Értesítések** szakasz. Az egyes kapcsolók leírása a [beállítások](beallitasok.md) oldalon van.
{% endhint %}

## Mit küld az app

| Értesítés | Kapcsoló | Alapból | Mikor jön |
| --- | --- | --- | --- |
| Új jegy | **Értesítés új jegyről** | be | A háttérellenőrzés vagy egy kézi frissítés új jegyet talál |
| Új üzenet | **Értesítés új üzenetről** | be | Olvasatlan üzenet érkezett a Neptunban |
| Megajánlott jegy | **Megajánlott jegyek értesítése** | be | Egy oktató megajánlott jegyet ad, amit el kell fogadnod |
| Vizsgahely, új vizsgaidőpont | **Vizsgahely-figyelés** | be | Felszabadul egy hely, vagy új időpont jelenik meg egy figyelt tárgyhoz |
| Neptun újra elérhető | a leállási sávon lévő gomb | nincs alapból | A Neptun újra válaszol, miután kérted a figyelést |
| Óra emlékeztető | **Órák előtti értesítések** | be | A beállított perccel az óra előtt |
| Vizsga emlékeztető | **Vizsga értesítők** | be | 7, 3, 1 nappal előtte, és a vizsga napján |
| Saját ZH emlékeztető | a ZH szerkesztőjében | be | Előző este 20:00, és 1 órával előtte |
| Befizetési határidő | **Befizetési határidő emlékeztető** | be | 3 nappal előtte és a határidő napján |
| Időszak | **Időszak értesítők** | be | A kezdés előtti napon és a kezdés napján |
| Aktuális óra (folyamatos) | **Aktuális óra értesítés** | ki | Az óra előtt 10 perccel kezdve az óra végéig |

Az értesítések három rendszercsatornán érkeznek: **NHNK Időzített**, **NHNK Azonnali** és **Aktuális óra**. Az Android beállításaiban (**Alkalmazások > NHNK > Értesítések**) csatornánként is lenémíthetsz vagy átállíthatsz hangot, ha például csak az óraemlékeztetőket akarod csendesre venni.

## Jegyek

Cím: **Új jegyed érkezett!**. Szöveg: a tárgy neve és a jegy, például `Analízis I.: 4`.

Az app akkor jelez, ha egy már ismert tárgy jegye nullánál nagyobb számra változik. Az első szinkron, vagy egy újonnan felvett tárgy miatt nem kapsz értesítésözönt. Ugyanerről a jegyről sosem jön kétszer értesítés, még akkor sem, ha a Neptun a jegyet átmenetileg nullára állítja és visszaállítja.

Az ellenőrzés két helyen fut: amikor az appban frissítesz, és a háttérben, a **Beállítások > Ellenőrzés a háttérben** csúszkán beállított gyakorisággal (alapból óránként). A kikapcsolt háttérellenőrzés mellett csak akkor kapsz jegyértesítést, ha megnyitod az appot.

## Üzenetek

Cím: **Új üzeneted érkezett!**. Egyetlen új üzenetnél a szöveg a feladó és a tárgy (`feladó: tárgy`), és az értesítésen megjelenik a **Megjelölés olvasottként** gomb. Ennek megnyomása a Neptunban is olvasottra állítja az üzenetet, az app megnyitása nélkül. Több új üzenetnél a szöveg: `N új olvasatlan üzeneted van.`, gomb nélkül.

Az app ugyanarról az üzenetről csak egyszer szól, akkor is, ha az app és a háttérellenőrzés egyszerre találja meg.

## Megajánlott jegyek

Cím: **Megajánlott jegy érkezett!**. Szövege: a megajánlott jegy értéke, a tárgy neve, és ha van, az elfogadás határideje. A megajánlott jegyet a Neptunban kell elfogadnod, az app csak jelez. Csak az újabb (modern) Neptun-kiszolgálóval működik, és csak a háttérellenőrzés küldi, ezért ehhez az **Ellenőrzés a háttérben** nem lehet **Kikapcsolva**. A **Közelgő** oldal tetején is kiemelve látod őket, a **Megnyitás a Neptunban** gombbal.

## Vizsgahely és új vizsgaidőpont

Ez a figyelés csak akkor dolgozik, ha a **Vizsgák** oldalon bekapcsoltál legalább egy figyelést:

* A betelt vizsgaidőpont melletti csengővel (**Értesíts, ha felszabadul hely**) egy konkrét időpont helyére figyelsz. Értesítés: **Felszabadult egy vizsgahely**, a tárgy, az időpont és a helyek számával.
* A tárgy fejlécében lévő csengővel (**Értesíts új vizsgaidőpontról**) arra, hogy a tárgyhoz új időpont jelenik meg. Értesítés: **Új vizsgaidőpont** (vagy **Új vizsgaidőpontok**, ha több jött egyszerre).

Az app a figyelt vizsgákat a háttérellenőrzéssel nézi, ezért a **Beállítások > Vizsgahely-figyelés** kapcsolónak be kell lennie, a háttérellenőrzésnek pedig nem szabad **Kikapcsolva** állapotban lennie. A múltbeli időpontokra szóló figyelés magától törlődik. A vizsgára jelentkezni továbbra is a Neptunban lehet, az app csak szól.

## Neptun-leállás vége

Ha a Neptun nem válaszol (a kapcsolatod megvan, de a szerver hibát ad vagy nem felel), az app felső sávjában ez jelenik meg: **NEPTUN NEM ELÉRHETŐ**, mellette az adatok kora (például `2 órája frissítve`). A sávon a **Értesíts, ha visszatér** gombbal kérheted a figyelést. Ekkor a gomb felirata **Figyelés aktív ✓** lesz, és ha újra koppintasz rá, leáll a figyelés.

Amíg az app nyitva van, percenként próbálkozik, a háttérben körülbelül 15 percenként. Amint a szerver ismét válaszol (már nem ad szerverhibát), megjön az **A Neptun újra elérhető!** értesítés, a szövege: `Az intézményed Neptun-szervere ismét válaszol.` A figyelés ezután magától leáll. Ha a telefonodon nincs internet, a sáv felirata **NINCS INTERNET**, de ugyanaz a gomb ekkor is felkínálja a figyelést.

Demó fióknál nem jelenik meg ez a gomb.

## Óra emlékeztetők

Cím: **Óra**. Szöveg a kijelölt időponttól függően:

* kezdéskor: `"Tárgy" órád van itt: "Terem"!`
* előtte: `"Tárgy" órád lesz itt: "Terem" 10 perc múlva!` (a perc a kijelölt érték)

A **Beállítások > Órák előtti értesítések** alatt több időpont is kijelölhető egyszerre (30, 15, 10, 5 perc és **Kezdéskor**). Az alapérték a 10 perc és a **Kezdéskor**. Az app az aktuális és a következő hét óráira ütemezi be, és a háttérben körülbelül 15 percenként frissíti az órarendet, hogy az áthelyezett vagy törölt óráknál is helyes legyen. Az elrejtett órákról nem jön emlékeztető, a vizsgákról és a feladatokról ezen a csatornán nem.

## Vizsga emlékeztetők

Cím: **Vizsga emlékeztető!**. Szöveg: `"Tárgy" tárgyból vizsgád lesz 7 nap múlva!`, `... 3 nap múlva!`, `... HOLNAP!`, `... MA!`. A 7, 3 és 1 napos emlékeztető reggel 9:00-kor, a vizsga napján reggel 6:00-kor jön. Az app a Neptun órarendedben szereplő vizsgákból készíti, az app indításakor ütemezi újra, ezért ha új vizsgaidőpontot kapsz, érdemes megnyitnod az appot.

## Saját ZH emlékeztető

A saját ZH-t a **Közelgő** oldal **Új ZH / vizsga** gombjával, vagy az Órarendben egy órát hosszan nyomva a **ZH / vizsga hozzáadása** menüponttal veheted fel. A ZH szerkesztőjében két kapcsoló van, mindkettő alapból be:

* **Emlékeztető előző este (20:00)**, cím: **ZH / Vizsga holnap**
* **Emlékeztető 1 órával előtte**, cím: **ZH / Vizsga 1 óra múlva**

Ezeket a **Beállítások > Vizsga értesítők** kapcsoló nem érinti. Ha nem kérsz belőlük, a ZH szerkesztőjében kapcsold ki.

## Befizetési határidő

Cím: **Befizetési határidő**. A határidővel rendelkező, még nem fizetett tételekről a határidő előtt 3 nappal és a határidő napján, mindkétszer reggel 8:00-kor jön emlékeztető, A szöveg a tétel nevét, az összeget forintban és a határidőt tartalmazza. A határidő nélküli tartozásról másnap 11:00-kor szól az app. Ezt az app minden megnyitáskor újra beállítja másnapra, amíg a tartozás fennáll. Ha a tételt kifizetted, a következő frissítésnél az emlékeztető törlődik.

## Időszakok

Cím: **Időszak**. A Neptun időszakairól (például a szorgalmi időszak vagy a jelentkezési időszakok) két értesítés jön: a kezdés előtti napon 11:00-kor (`"Név" időszak lesz HOLNAP!`) és a kezdés napján 6:00-kor (`"Név" időszak van MA!`).

## Aktuális óra értesítés

Néma, folyamatos értesítés, amit a **Beállítások > Aktuális óra értesítés** kapcsolóval kapcsolsz be (alapból ki). Az óra előtt 10 perccel jelenik meg, és az óra végéig marad. Címe az óra neve, a szövege a terem és `kezdés 10:15` vagy `11:45-ig`, mellette visszaszámlálással és folyamatjelzővel. Ha aznap van következő óra, alatta látod: `Következő: Tárgy 12:00, Terem`. Android 16-on az app élő frissítésként kéri a megjelenítést (állapotsori jelzés, az értesítési panel tetején), de hogy ezt a telefon engedi-e, az a rendszeren múlik. Régebbi Androidon sima, tartós értesítés.

Értesítési engedély nélkül nem jelenik meg. Bekapcsoláskor az app rákérdez erre, ha még nincs megadva.

## Hogyan kapcsold ki

| Szeretném kikapcsolni | Hol |
| --- | --- |
| Egyetlen típust | **Beállítások > Értesítések**, a megfelelő kapcsoló |
| Az összes háttérellenőrzést | **Ellenőrzés a háttérben** csúszka **Kikapcsolva** állásra |
| Csak a hangot vagy a megjelenést | Android: **Alkalmazások > NHNK > Értesítések**, csatornánként |
| Egy saját ZH emlékeztetőit | Az adott ZH szerkesztője |
| A leállásfigyelést | Koppints a **Figyelés aktív ✓** gombra |

Ha az **Ellenőrzés a háttérben** **Kikapcsolva**, a jegy- és üzenetértesítés csak akkor jön, ha az appot megnyitod és frissíted. A megajánlott jegy és a vizsgahely értesítése ilyenkor nem jön meg, mert ezeket csak a háttérellenőrzés küldi. Az óra, vizsga, befizetés és időszak emlékeztetők ettől függetlenül működnek, mert előre be vannak ütemezve.

## Ha nem érkeznek meg az értesítések

Menj végig a lépéseken sorban, az első a leggyakoribb ok.

{% stepper %}
{% step %}
### Értesítési engedély
Androidon (13-tól) kell az engedély. Nézd meg: **Android beállítások > Alkalmazások > NHNK > Értesítések**, és legyen bekapcsolva. A három csatorna (**NHNK Időzített**, **NHNK Azonnali**, **Aktuális óra**) külön is lenémítható.
{% endstep %}
{% step %}
### Pontos emlékeztetők
Ha az óra, vizsga, befizetés vagy időszak emlékeztetők késnek, nézd meg a **Beállítások > Értesítések > Pontos emlékeztetők** sort. Ha **Nincs engedélyezve; az emlékeztetők késhetnek.**, koppints rá, és engedélyezd a rendszerben.
{% endstep %}
{% step %}
### Akkumulátor-korlátozás
A **Beállítások** oldalon, az **Akkumulátor-korlátozás** soron kell **Nincs korlátozva** állapotot látnod. Ha nem, koppints a sorra, és vedd ki az NHNK-t az optimalizálásból.
{% endstep %}
{% step %}
### Gyártói háttérkorlátozás
Ha a telefonodon megjelenik a **Gyártói háttérkorlátozás** sor, koppints rá, és engedd az appot a háttérben (lásd lent gyártónként).
{% endstep %}
{% step %}
### Háttérellenőrzés
A **Ellenőrzés a háttérben** csúszka ne legyen **Kikapcsolva** állásban. Az Android a 15 percnél sűrűbb futtatást sem engedi, és energiatakarékos módban késleltetheti.
{% endstep %}
{% step %}
### Bejelentkezés állapota
Ha a Neptun elutasította a mentett jelszavad, az app nem próbálkozik tovább magától, így a háttérben sem fut ellenőrzés. Írd be az új jelszót a **Jelentkezz be újra** ablakban (lásd [fiókok és biztonság](fiokok-es-biztonsag.md)). A demó fiók sem futtat háttérellenőrzést.
{% endstep %}
{% endstepper %}

### Mit tud az app a gyártói korlátozásokról

Az **Akkumulátor-korlátozás** sor az Android saját akkumulátor-optimalizálási listáját nyitja meg, ahol az NHNK-t kivételként jelölheted meg. (Ha ez a lista nem nyílik meg, az NHNK alkalmazásinfó oldalára visz.) Az app nem kér közvetlen kivételt a rendszertől, a listát te kezeled.

A **Gyártói háttérkorlátozás** sor csak akkor látszik, ha az app talál a telefonon egy ismert gyártói képernyőt. A keresés ebben a sorrendben megy, és az első létező képernyőt nyitja meg:

| Gyártó | Mit nyit meg |
| --- | --- |
| Honor | A Honor rendszerkezelő indításkezelő listája |
| Huawei | A Huawei rendszerkezelő indításkezelő listája, vagy a védett alkalmazások listája |
| Xiaomi | Az automatikus indítás kezelése, vagy a háttérkorlátozások listája (az alkalmazásbiztonsági és akkumulátor-kezelő modulban) |
| Oppo | Az indítás-engedélyezési lista (a ColorOS biztonsági központjában) |
| Vivo és iQOO | A háttérben indítás kezelője, illetve az iQOO engedélylistája |
| OnePlus | A láncindítás (automatikus indítás) alkalmazáslistája |
| Samsung | Az akkumulátor oldal a Samsung eszközkezelőjében |
| Asus | Az automatikus indítás oldala |

A pontos menüneveket a gyártó firmware-verziója szabja meg, az app nem ír elő nevet, csak megnyitja a gyártó saját oldalát. Ott keresd meg az NHNK-t, és engedd meg a háttérben futást, az automatikus indítást, vagy vedd ki az energiatakarékos korlátozásból, attól függően, mit kínál az oldal.

Ha a telefonodon nem jelenik meg a **Gyártói háttérkorlátozás** sor, az nem hiba: a gyártód nincs a fenti listában, vagy a képernyő nem érhető el. Ilyenkor az Android akkumulátor-beállításait nézd át kézzel (alkalmazásonkénti háttérhasználat, alvó alkalmazások, automatikus optimalizálás), mert sok gyártó a saját energiakezelőjével is korlátozhatja a háttérfutást, és a nevek telefononként mások.

{% hint style="warning" %}
A gyártói lista és az Android akkumulátor-listája két külön dolog. Ha az **Akkumulátor-korlátozás** soron már **Nincs korlátozva** állapot látszik, a gyártói listát attól még külön be kell állítani.
{% endhint %}

### Újraindítás után

Az időzített értesítések, az óra-némítás és az élő óra-értesítés a telefon újraindítása vagy az idő átállítása után magukat újraütemezik. Ha ennek ellenére hiányoznak, nyisd meg egyszer az appot.
