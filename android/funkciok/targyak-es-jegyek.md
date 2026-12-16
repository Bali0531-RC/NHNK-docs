# Tárgyak és jegyek

A **Tárgyak** fül az alsó sáv második füle. Itt vannak a jegyeid, az átlagaid és a tárgyaid részletei. Külön **Jegyek** fül nincs, ez a fül a leckekönyved.

<figure><img src="../.gitbook/assets/jegyek.png" alt="A Tárgyak fül átlagokkal és tárgykártyákkal" width="300"><figcaption><p>A Tárgyak fül</p></figcaption></figure>

## Felépítés

A címsor alatt az áll, hány kredited van ebben a félévben. Alatta három átlagkártya, majd az **Átlagszámító** gomb, végül a tárgyak listája.

A tárgykártyán bal oldalt a jegy van, mellette a tárgy neve és a számonkérés típusa: **Vizsga**, **Gyakorlati jegy**, **Évközi jegy** vagy **Aláírás**. Ha még nincs jegyed, jobb oldalt egy csillogó ikon látszik (ez a szellemjegy gombja). Az **Elvégezve** elválasztó alatt a teljesített tárgyak vannak: áthúzott névvel és jobbra a jeggyel, aláírásnál pipával.

<figure><img src="../.gitbook/assets/jegyek.gif" alt="A Tárgyak fül használat közben" width="300"><figcaption><p>A Tárgyak fül használat közben</p></figcaption></figure>

## A három átlag

| Kártya | Mit jelent |
| --- | --- |
| **Számtani** | A jegyeid egyszerű átlaga, a kreditekre való tekintet nélkül. |
| **Súlyozott** | A jegyeket a tárgy kreditjével szorozza, és az összeget a jegyes kreditek számával osztja. A nagyobb kreditű tárgy jobban számít. |
| **Ösztöndíj** | A kredittel súlyozott jegyek összege osztva 30-cal. Ez a kreditindex, az ösztöndíj számításához használt szám. |

A **Súlyozott** és az **Ösztöndíj** mellett egy hangulatjel is látszik, ami az értéktől függően változik. Ha valamelyik átlagot még nem lehet kiszámolni, kötőjel áll a helyén. A nulla kredites tárgy (például egy aláírásos testnevelés) egyik átlagot sem mozdítja.

{% hint style="info" %}
Az app saját számítása. Hivatalos ösztöndíj- vagy kreditindexet a Neptun, illetve az egyetemed szabályzata ad meg, ott a számítás részletei eltérhetnek.
{% endhint %}

## Átlagszámító

Az **Átlagszámító** gomb ablakot nyit. Az ablak elején az áll, hány kreditből mennyi most az átlagod. Két mezőt töltesz ki:

* **Célátlag**: ennyi átlagot szeretnél elérni.
* **Hátralévő kredit**: ennyi kredited van még hátra.

Az ablak kiszámolja, mekkora átlag kell a hátralévő krediteken, például: "A hátralévő kreditekre 3.77 átlag kell." A **Bezár** gombbal zárod.

## Szellemjegy

A szellemjegy egy kitalált jegy, amivel kipróbálhatod, mi lenne az átlagoddal.

{% stepper %}
{% step %}
### Gomb
Koppints a csillogó ikonra egy olyan tárgynál, amelyiknek még nincs jegye.
{% endstep %}
{% step %}
### Jegy kiválasztása
A **Szellemjegy** ablakban válassz 1 és 5 között, majd koppints az **Ok** gombra.
{% endstep %}
{% step %}
### Átlagok
A tárgyon szürkén megjelenik a szellemjegy, és a három átlag azonnal újraszámolódik.
{% endstep %}
{% endstepper %}

Ha a szürke jegyre koppintasz, ugyanez az ablak nyílik meg, kiegészítve a **Szellemjegy törlése** linkkel. A szellemjegy csak a te előnézeted: sehová nem kerül el, és a jegyek újratöltésekor eltűnik.

## Tárgy oldala

Egy tárgyra koppintva megnyílik a **Tárgy** oldal.

<figure><img src="../.gitbook/assets/tantargy-reszletek.png" alt="A Tárgy oldal teteje" width="300"><figcaption><p>A Tárgy oldal teteje</p></figcaption></figure>

Felül a tárgy neve és kódja, alatta három kártya: **Kredit**, **Jegy** és **Állapot** (például **Folyamatban**). Ezután a számonkérés típusa, majd a **Részletek**:

* **Oktató**
* **Tanszék**
* **Heti óraszám**
* **Féléves óraszám**
* **Eredmény típusa**
* **Előkövetelmény**

Ezt egy leírás követi, ha a Neptun ad hozzá. Ha van tematika, a **Tárgytematika letöltése** gombbal PDF-ként megnyithatod.

<figure><img src="../.gitbook/assets/tantargy-reszletek-2.png" alt="A Tárgy oldal alsó része a kapcsolókkal" width="300"><figcaption><p>A Tárgy oldal alsó része</p></figcaption></figure>

Lejjebb tárgyanként állítható dolgok vannak:

* **Órák elrejtése az órarendből**: kapcsoló. Bekapcsolva a tárgy órái kimaradnak az órarendből, az emlékeztetőkből és a widgetről is.
* **Óra vége (perc)**: ha az óráid nem 60 percesek, itt adhatod meg, hányadik percben érnek véget. Először a típust választod (**Mind**, **Előadás**, **Gyakorlat**, **Labor**), aztán a percet (**Alap**, `:30`, `:40`, `:45`, `:50`, `:55`). A részleteket a [Naptár és export](../user/naptar-es-export.md) oldalon találod.

Az oldal alján a tárgy **Közelgő** tételei és az **Órák ezen a héten** lista áll.

## Kapcsolódó oldalak

* [Statisztika](statisztika.md): félévenkénti átlagok és a diplomáig hátralévő kreditek.
* [Értesítések](../user/ertesitesek.md): értesítés új jegyről és megajánlott jegyről.
* [Kevésbé ismert funkciók](../user/kevesbe-ismert-funkciok.md)
