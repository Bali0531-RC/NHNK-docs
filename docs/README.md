---
description: Nem Hivatalos Neptun Kliens. Órarend, jegyek, vizsgák és üzenetek a telefonodon, köztes szerver nélkül.
icon: house
---

# NHNK

Az NHNK egy ingyenes, nyílt forráskódú mobilapp a Neptunhoz. Azért készült, mert a hivatalos app évek óta használhatatlan, a webes Neptun pedig telefonon kínszenvedés. Itt minden egy helyen van, amit naponta nézel: az órarended, a jegyeid, a vizsgáid, az üzeneteid és a befizetéseid.

<figure><img src=".gitbook/assets/orarend.png" alt="Az NHNK órarend nézete" width="300"><figcaption><p>Az órarend a demó fiókkal</p></figcaption></figure>

{% hint style="warning" %}
Az NHNK nem hivatalos app. Nincs kapcsolatban a Campus Codeworks Zrt.-vel (korábban SDA Informatika Zrt., a Neptun fejlesztője), sem egyetemekkel. Ha az app és a webes Neptun mást mond, a webes felület a mérvadó.
{% endhint %}

## Mit tud?

* **Órarend** hetekre lapozva, szünetekkel, teremmel, oktatóval, és szólni tud óra előtt.
* **Jegyek és átlagok**: számtani, súlyozott és ösztöndíjátlag, átlagszámító, és szellemjegy, hogy lásd, mi lenne, ha.
* **Vizsgák**: a jelentkezéseid, a meghirdetett időpontok, és helyfigyelés, ha betelt egy vizsga.
* **Üzenetek**, **befizetések**, **időszakok**, **kérvények**, **dokumentumok** és **kérdőívek**.
* **Értesítések** új jegyről, új üzenetről, határidőkről, akkor is, ha az app nincs megnyitva.
* **Kezdőképernyő-widgetek**, órák alatti automatikus némítás, naptár-szinkron.
* **Tárgygráf** az előfeltételekkel és **félév tervező** a következő félév órarendjéhez.
* 12 téma, köztük valódi fekete OLED és a telefonod színeit követő Material You.

## Hogyan kezdj neki?

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Telepítés</strong></td><td>Google Play, GitHub APK vagy iPhone.</td><td><a href="kezdes/telepites.md">telepites.md</a></td></tr><tr><td><strong>Első lépések</strong></td><td>Belépés, intézmény kiválasztása, kétlépcsős azonosítás.</td><td><a href="kezdes/elso-lepesek.md">elso-lepesek.md</a></td></tr><tr><td><strong>Funkciók</strong></td><td>Minden képernyő lépésről lépésre, animációkkal.</td><td><a href="funkciok/README.md">README.md</a></td></tr><tr><td><strong>Fejlesztőknek</strong></td><td>Architektúra, Neptun API, build és közreműködés.</td><td><a href="dev/README.md">README.md</a></td></tr></tbody></table>

## Biztonság röviden

A belépési adataid közvetlenül az egyetemed Neptun-szerverére mennek. Nincs NHNK szerver, nincs fiók nálunk, és nem gyűjtünk rólad semmit. A jelszavad a telefon hardveres kulcstárolójában titkosítva van. A részleteket a [Biztonság és adatvédelem](biztonsag-es-adatvedelem.md) oldalon találod.

## Kipróbálnád előbb?

Belépés nélkül is megnézheted, hogy néz ki: a belépő képernyőn írd be a `DEMO` felhasználónevet és a `DEMO` jelszót, bármelyik egyetemmel. Kitalált adatokat kapsz, a Neptunhoz nem kapcsolódik. Böngészőben is fut egy demó a [nhnk.hu](https://nhnk.hu) oldalon.
