# Órarend

Az **Órarend** az app kezdőlapja, az alsó sáv első füle. A heti órarendedet mutatja, a vizsgáiddal és a határidőiddel együtt.

<figure><img src="../.gitbook/assets/orarend.png" alt="Az Órarend fül a demó fiókkal" width="300"><figcaption><p>Az Órarend fül</p></figcaption></figure>

## Amit a képernyőn látsz

Felül a címsor és a napszaknak megfelelő köszöntés áll, jobbra a megosztás ikon (lásd [Órarend megosztása](orarend-megosztas.md)). Ez az ikon a **Beállítások** > **Órarend megosztás gomb** kapcsolóval elrejthető.

* **Napsáv**: a hét napjai (H, K, Sze, Cs, P, Szo, V) a dátumszámokkal. A mai nap ki van emelve, a hétvége halványabb. Egy napra koppintva odaugrasz.
* **Hétsáv**: két nyíl között az aktuális hét, például **16. oktatási hét**. Alatta az **Óráid ezen a héten** sor mutatja, mely napok közt vannak óráid.
* **Kártyák**: minden óra számozott kártya. Látszik rajta a tárgy neve és típusa (például előadás), a terem, az oktató, és színnel kiemelve a kezdés és a vége.
* **Szünetek**: két óra között a kártyák közt a szünet hossza áll, például **2 óra 30 perc szünet**.
* **Határidők és vizsgák**: a beadandó sárgás-narancs kártya, a vizsga figyelmeztető ikonos, piros vagy borostyán színű kártya.
* **Szabadnap!**: ezt látod, ha az adott napon nincs semmi.

Az **N. oktatási hét** számot az app a Neptun időszakaiból számolja. Ha nálatok máshogy kezdődik a számozás, a **Tanulmányi hét eltolás** beállítással igazíthatod, lásd [Beállítások](../user/beallitasok.md).

## Hetek lapozása

{% stepper %}
{% step %}
### Nyilak
A hétsáv jobb és bal nyilával egy hetet lépsz előre vagy hátra. Közben a hét száma és a dátumok megváltoznak, betöltés alatt egy kis kör forog.
{% endstep %}
{% step %}
### Húzás
Az órarend területén oldalra húzva is lapozhatsz.
{% endstep %}
{% step %}
### Napsáv
A napsávon egy napra koppintva az adott naphoz ugrasz.
{% endstep %}
{% endstepper %}

<figure><img src="../.gitbook/assets/orarend-het-lapozas.gif" alt="Hetek lapozása az órarendben" width="300"><figcaption><p>Hetek lapozása az órarendben</p></figcaption></figure>

## Óra részletei

Egy kártyára koppintva megnyílik az **Óra Infó** ablak: tárgy neve, oktató, tárgykód, terem és az óra ideje. Az **Ok** gombbal zárod. Vizsgánál ugyanez **Vizsga Infó** néven jelenik meg.

<figure><img src="../.gitbook/assets/orarend-oraadatok-popup.png" alt="Az Óra Infó ablak" width="300"><figcaption><p>Az Óra Infó ablak</p></figcaption></figure>

## Hosszan nyomás: elrejtés és saját ZH

Ha egy órát hosszan nyomsz, alulról egy lap csúszik fel két ponttal:

* **"Tárgy" órák elrejtése** (a tárgy nevével, idézőjelben): a tárgy összes órája eltűnik az órarendből, az emlékeztetőkből és alapból a widgetről is.
* **ZH / vizsga hozzáadása**: saját zárthelyit vehetsz fel ehhez a tárgyhoz, lásd [Közelgő](kozelgo.md).

A lap alcíme megmondja, hol állíthatod vissza az elrejtést.

<figure><img src="../.gitbook/assets/orarend-hosszu-nyomas-menu.png" alt="A hosszan nyomás menüje egy órán" width="300"><figcaption><p>A hosszan nyomás menüje</p></figcaption></figure>

### Elrejtett órák visszaállítása

Az elrejtett tárgyakat a **Beállítások** > **Elrejtett órák** oldalon találod. Itt:

* a **Megjelenítés a widgeten** kapcsolóval az elrejtett órák a widgeten láthatók maradnak,
* a **Teljesített tárgyak** résznél egy koppintással elrejtheted az összes már teljesített tárgy óráit,
* az **Elrejtve** listában a **Visszaállítás** linkkel hozod vissza őket.

A vizsgák elrejtés után is látszanak. A részletek a [Naptár és export](../user/naptar-es-export.md) oldalon vannak.

<figure><img src="../.gitbook/assets/rejtett-orak.gif" alt="Óra elrejtése és visszaállítása" width="300"><figcaption><p>Óra elrejtése és visszaállítása</p></figcaption></figure>

<figure><img src="../.gitbook/assets/rejtett-orak-oldal.png" alt="Az Elrejtett órák oldal" width="300"><figcaption><p>Az Elrejtett órák oldal</p></figcaption></figure>

## Saját ZH felvétele

A hosszan nyomás menüjében a **ZH / vizsga hozzáadása** pontot választva megnyílik az **Új ZH / vizsga** űrlap. A kitöltésről a [Közelgő](kozelgo.md) oldal szól. A felvett ZH a **Közelgő** oldalon jelenik meg, nem az órarend kártyái között.

## Kapcsolódó oldalak

* [Naptár és export](../user/naptar-es-export.md): .ics export, Android naptár szinkron, órák alatti némítás, egyéni óravég.
* [Értesítések](../user/ertesitesek.md): óra előtti emlékeztetők és az aktuális óra értesítés.
* [Widgetek](../user/widgetek.md): a **Mai órák** widget.
