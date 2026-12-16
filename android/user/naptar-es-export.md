# Naptár és export

Az **Órarend** az app kezdőlapja. Felül a napszaknak megfelelő köszöntés látszik (például **Jó reggelt!** vagy **Kellemes délutánt!**), alatta a heti összefoglaló: **Óráid ezen a héten**, az első és az utolsó órád napjával, egynapos hétnél **Órád ezen a héten**, üres hétnél **Üres ez a heted!**. A hét száma **N. oktatási hét** formában jelenik meg, a szabad napokat a **Szabadnap!** felirat jelzi. A hetek számozását a **Tanulmányi hét eltolás** állítja, lásd [beállítások](beallitasok.md).

Egy órára koppintva az **Óra Infó** ablak nyílik (a vizsgáknál **Vizsga Infó**). A hosszan nyomás egy menüt nyit, erről lentebb írunk.

Ez az oldal az órarend további, kevésbé nyilvánvaló funkcióit gyűjti össze: az exportot, a telefon naptárával való szinkront, a megosztást, az órák elrejtését és az órák alatti némítást.

## Órarend exportálása .ics fájlba

A **Beállítások > Működés és Egyéb > Órarend exportálása** sorra koppintva az app lekéri a Neptun személyes iCal exportját (az egész félév órarendjét), egy `NHNK-orarend.ics` nevű fájlba írja, és megnyitja a telefon naptárával. Ott a telefon felajánlja, melyik naptár alkalmazással nyitod meg. Sikernél: **Export kész, megnyitás a naptáraddal...**, hibánál: **Nem sikerült exportálni az órarendet.**

Az export egyszeri pillanatkép: ha később változik az órarend, újra kell exportálnod. A fájl tartalma óránként: kezdés, vége, tárgynév, terem, és ha ismert, az oktató neve. Mivel a Neptun saját exportját használja, az elrejtett órák és az egyéni óravégek itt nem érvényesülnek.

Ha nem szeretnél minden változásnál újra exportálni, használd inkább az automatikus naptár szinkront.

## Automatikus Android naptár szinkron

A **Automatikus Android naptár szinkron** kapcsoló (alapból ki) egy külön, **NHNK Órarend** nevű naptárat hoz létre a telefonon, és abban tartja az óráidat. A telefon naptár appjában (és a naptár widgetjeiben) így az órák a többi eseményed mellett látszanak.

{% stepper %}
{% step %}
### Kapcsoló bekapcsolása
**Beállítások > Működés és Egyéb > Automatikus Android naptár szinkron**. Az app naptárengedélyt kér (olvasás és írás). Ha megtagadod: **Naptár jogosultság nélkül nem szinkronizálható.**
{% endstep %}
{% step %}
### Első szinkron
Az app azonnal felépíti a naptárat. A végén egy üzenet mutatja a változásokat, például `Szinkronizálva (+12, ~0, -0)`: a plusz az újonnan felvett, a hullámvonal a módosított, a mínusz a törölt események száma.
{% endstep %}
{% step %}
### Utána magától megy
Amikor az app frissíti az órarendet (előtérben vagy a háttérben), a naptár is frissül. A **Szinkronizálás most** sorral kézzel is elindíthatod, alatta az **Utolsó szinkron** időpontja látszik.
{% endstep %}
{% endstepper %}

Hogyan dolgozik:

* Minden esemény kap egy azonosítót, ezért egy óra áthelyezésekor vagy törlésekor a meglévő esemény módosul vagy tűnik el, nem keletkezik duplikátum.
* Az esemény címe a tárgy neve, a helye a terem, a leírásában az oktató és a tárgykód áll.
* Az elrejtett órák nem kerülnek be, az egyéni óravégeket (lásd lent) az app figyelembe veszi.
* A szinkron az aktuális és a következő hétre terjed ki. A régebbi hetek eseményeihez nem nyúl.
* Kikapcsoláskor az app a létrehozott NHNK naptárat törli a telefonról. Kijelentkezéskor és fiókváltáskor is törlődik.

## Elrejtett órák

Ha egy tárgy óráit nem akarod látni (például már teljesítetted, vagy nem jársz oda), elrejtheted. Az elrejtés tárgyra szól, vagyis a tárgy összes óráját érinti.

Három módon rejthetsz el órát:

* Az Órarendben **hosszan nyomsz** egy órát, és a menüből választod az `"Tárgy" órák elrejtése` pontot.
* A tárgy részletező oldalán (**Tárgy**) a **Órák elrejtése az órarendből** kapcsolóval. Az alcíme szerint a widgetről és az emlékeztetőkből is kimaradnak.
* A **Beállítások > Elrejtett órák** oldalon az **Óráik elrejtése (N)** gombbal az összes már teljesített tárgyad óráit egyszerre.

Az elrejtett órák kimaradnak az órarendből, az óra előtti emlékeztetőkből, a widgetről (hacsak be nem kapcsolod a **Megjelenítés a widgeten** kapcsolót), az órák alatti némításból, az aktuális óra értesítésből, a naptár szinkronból és a közös lyukasóra kódból. A vizsgák mindig látszanak. A **Visszaállítás** gombbal az **Elrejtett órák** oldalon hozhatod vissza őket.

A hosszan nyomás menüjében a másik pont a **ZH / vizsga hozzáadása**: ezzel saját ZH-t vehetsz fel az adott tárgyhoz (lásd [kevésbé ismert funkciók](kevesbe-ismert-funkciok.md)). Vizsgára és feladatra a hosszan nyomás nem nyit menüt.

## Egyéni óravég

Egyes intézményeknél a 60 perces blokkokban 45 perces vagy 50 perces órák vannak. Ha az órarendben ez zavar, a tárgy részletező oldalán (**Tárgy**) az **Óra vége (perc)** résznél beállíthatod, hányadik percben ér véget az óra. Először válaszd ki a típust (**Mind**, **Előadás**, **Gyakorlat**, **Labor**), majd a percet: **Alap**, `:30`, `:40`, `:45`, `:50` vagy `:55`.

Például ha a Neptun szerint egy óra 10:00-kor ér véget, és `:45`-öt választasz, az app 9:45-ig tartónak mutatja. Ez az órarendben, az órák alatti némításban, az aktuális óra értesítésben, a naptár szinkronban és a lyukasóra kódban is érvényesül. A típusok az óra nevéből derülnek ki (például a „gyakorlat" szót tartalmazó órák a **Gyakorlat** csoportba esnek). A **Alap** gombbal visszaállíthatod a Neptun szerinti időt. Ez is része a [helyi mentésnek](fiokok-es-biztonsag.md).

## Automatikus némítás órák alatt

A **Beállítások > Működés és Egyéb > Automatikus némítás órák alatt** kapcsoló (alapból ki, csak Androidon) az órák idejére halkabbra veszi a telefont, utána visszaállítja az előző állapotot. Két mód van:

| Mód | Mit csinál |
| --- | --- |
| **Rezgés** (alapérték) | A csengőt rezgésre állítja |
| **Ne zavarjanak (DND)** | A Ne zavarjanak módot kapcsolja be, csak a prioritásos értesítések szólhatnak |

A DND módhoz külön rendszerengedély kell (értesítési házirend hozzáférés). Enélkül a beállítás piros figyelmeztetést mutat: **Ne zavarjanak jogosultság szükséges**. Rákoppintva a rendszer megfelelő beállítására jutsz. Amíg az engedély hiányzik, az app rezgésre vált.

Néhány dolog, amit érdemes tudni:

* A némítás az óra kezdetekor lép életbe, és az óra végén (az egyéni óravéget is figyelembe véve) áll vissza az előző csengőállapotra.
* Az egymást követő vagy egy percen belül érkező órákat az app egy blokknak tekinti, így az óraközi szünetben nem szólal meg a telefon.
* Ha az óra közben te magad visszakapcsolod a hangot, az app ezt tiszteletben tartja, és ugyanabban az órában nem némít újra.
* Az elrejtett órákat és a feladatokat nem veszi figyelembe, a vizsgák viszont számítanak.
* Újraindítás vagy idő átállítása után az app újraütemezi a némításokat, és a már lezajlott óra alatt elakadt némítást is visszaállítja.
* A kapcsoló kikapcsolásakor, valamint kijelentkezéskor az app visszaállítja a hangot, ha éppen némításban volt.
* Az app előre, legfeljebb két hétre ütemezi a némításokat, ezért érdemes időnként megnyitni az appot.
* A pontos időzítéshez az Android **Pontos emlékeztetők** engedélye kell, lásd [beállítások](beallitasok.md).

A **Következő óra csempe** (gyorsbeállítások) koppintásra ugyanezt a némítást kapcsolja ki-be, ha a funkció be van kapcsolva.

## Aktuális óra értesítés és csempe

Lásd az [értesítések](ertesitesek.md) és a [widgetek](widgetek.md) oldalt. Az **Aktuális óra értesítés** az óra előtt 10 perccel jelenik meg, és a végéig visszaszámol.

## Órarend megosztása és közös lyukasóra

Az **Órarend megosztása** oldalt a **Beállítások > Órarend megosztása / Közös lyukasóra** sorból, vagy az Órarend fejlécében lévő megosztás ikonról nyithatod meg. Az ikon az **Órarend megosztás gomb** kapcsolóval (alapból be) tüntethető el. Az ikonról megnyitva az éppen nézett hét órarendjét kapod, a beállításokból a mostani hétét.

Két fül van:

### PNG Kép

Személyes adatok és Neptun-kód nélkül tiszta heti képet készít a hétről. Választhatsz **Sötét kártya** és **Világos kártya** között, majd a **PNG mentése** gombbal elmented a képet. Visszajelzés: **Órarend PNG elmentve!** (vagy letöltve), hiba esetén **Nem sikerült a PNG mentése.**

### Közös lyukasóra

Itt barátokkal vethetitek össze, mikor van mindenkinek szabad ideje. A működés szervermentes:

* A felső kártyán egy QR-kód és az alatta lévő kód látszik. Ez csak a foglalt idősávjaidat tartalmazza, tárgynevek és termek nélkül. A kód `NHNK1:` előtaggal kezdődik.
* A **Kód másolása** gombbal másolhatod, a barátod pedig beillesztheti az **Ismerős kódjának hozzáadása** mezőbe a **Beillesztés** gombbal, majd a **Hozzáad** gombbal hozzáadja. Az app nem olvas be QR-kódot kamerával, a kódot szövegként kell elküldeni.
* Hibák: **Ez a saját kódod.**, **Már hozzáadva.**, **Érvénytelen NHNK1 kód. Illessz be egy érvényes QR-szöveget.**
* Alatta a **Saját szabad idősávok** és a **Közös szabad idősávok** listája látszik. A lista 8:00 és 20:00 között keres, és legalább 30 perces közös szabad időt jelez. Ha nincs ilyen: **Nincs legalább 30 perces közös szabad sáv 08:00 és 20:00 között.**
* Demó módban kipróbálhatod egy mintabarát hozzáadásával (**Minta ismerős hozzáadása (demó)**).

A kód a hét foglalt negyedóráit tartalmazza napokra bontva, nem a konkrét dátumokat, ezért a hetekre ismétlődő órarendeket hasonlítja össze.
