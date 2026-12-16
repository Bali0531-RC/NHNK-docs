# Tárgygráf és Félév tervező

A **Tárgygráf** a tantervedet mutatja gráfként: melyik tárgy melyik másikra épül. A **Félév tervező** erre épülve segít kiválasztani a következő félév tárgyait, és ütközésmentes órarendet keres hozzájuk. Mindkettő csak tervezésre való: a tárgyfelvételt a webes Neptunban kell elvégezned.

## Tárgygráf

Nyisd meg: **Menü** > **Tárgygráf**.

A tetején a jelmagyarázat áll: **Teljesített** (zöld), **Folyamatban** (kék), **Felvehető** és **Zárolt**. A tárgyak félévek szerinti oszlopokban vannak (**1. félév**, **2. félév** és így tovább), kártyákon a kóddal, a kreditszámmal és a névvel. A kártyákat vonalak kötik össze az előfeltételek szerint. A gráfot ujjal mozgathatod és nagyíthatod.

<figure><img src="../.gitbook/assets/targygraf.gif" alt="A Tárgygráf használat közben" width="300"><figcaption><p>A Tárgygráf használat közben</p></figcaption></figure>

A jobb felső ikonok:

* Naptár ceruzával: a **Félév tervező** megnyitása. Csak akkor látszik, ha a **Beállítások** > **Félév tervező** kapcsoló be van kapcsolva.
* Kijelölés törlése: akkor jelenik meg, ha van kijelölt tárgy.
* Frissítés: szinkronizálás a Neptunból.
* Keret ikon: a nézet alaphelyzetbe állítása, vagyis a teljes gráf a képernyőre igazítva.

<figure><img src="../.gitbook/assets/targygraf.png" alt="A Tárgygráf oszlopai" width="300"><figcaption><p>A Tárgygráf oszlopai</p></figcaption></figure>

### Egy tárgy részletei

Egy kártyára koppintva alulról egy lap nyílik meg. Ezen látod a tárgy nevét, a kódját, a kreditjét és az ajánlott félévét, az állapotát, az **Előfeltételek** listáját és hogy hány tárgy épül rá. Az előfeltétel lehet erős vagy gyenge, és a "VAGY" kapcsolat alternatívát jelent.

### Szimuláció

Szeretnéd tudni, mit nyitna meg, ha teljesítenél egy tárgyat? Kapcsold be a lapon a **Mi lenne, ha teljesíteném? (Szimuláció)** kapcsolót. Felül egy sáv jelenik meg, például hány tárgyat jelöltél ki és hány új tárgy nyílt meg. Az újonnan elérhető tárgyak kiemelve világítanak. A **Visszaállít** gombbal törlöd a szimulációt.

<figure><img src="../.gitbook/assets/targygraf-szimulacio.png" alt="Szimuláció bekapcsolva a Tárgygráfon" width="300"><figcaption><p>Szimuláció bekapcsolva</p></figcaption></figure>

## Félév tervező

A **Félév tervező** a **Tárgygráf** oldalról nyílik. Jobb felül egy legördülő listával választod ki a félévet. Két lépése van, a lapfülek: **1. Tárgyak** és **2. Órarendek**.

<figure><img src="../.gitbook/assets/felev-tervezo.gif" alt="A Félév tervező használat közben" width="300"><figcaption><p>A Félév tervező használat közben</p></figcaption></figure>

### 1. Tárgyak

A fül a következő félév tárgyait listázza jelölőnégyzettel, névvel, kóddal, kreditszámmal és jelzésekkel:

* **Felvehető**: teljesítettek az előfeltételei.
* **Zárolt** vagy **Hiányzik: ...**: valami még hiányzik hozzá.
* **ha teljesíted a folyamatban lévőket**: akkor lesz felvehető, ha a most folyó tárgyaidat elvégzed. A tervező a folyamatban lévő tárgyaidat teljesítettnek veszi.

Jelöld be, mit vennél fel. Alul a kiválasztott kreditek és tárgyak száma látszik, mellette az **Órarendek** gomb.

<figure><img src="../.gitbook/assets/felev-tervezo.png" alt="A Félév tervező első lapja" width="300"><figcaption><p>A Félév tervező első lapja</p></figcaption></figure>

### 2. Órarendek

Az **Órarendek** gombra az app megkeresi a kiválasztott tárgyak kurzusaiból az ütközésmentes órarendeket. A változatok chipként jelennek meg, például **1. · 2 nap · 2 ó lyuk**: ennyi napon vannak óráid, ennyi az üres lyukasóra. Egy változatot kiválasztva alatta a heti rács és a kurzusok listája látszik. Ha nincs megoldás, ezt írja: **Nincs ütközésmentes órarend.**

* **Telt kurzusok is**: bekapcsolva a betelt kurzusokat is bevonja a keresésbe.
* **Kódok másolása**: a kiválasztott kurzusok kódját a vágólapra másolja, hogy a Neptunban könnyebben megtaláld őket.
* **Neptun**: megnyitja a Neptunt, ahol a tényleges felvétel történik.

#### Rögzítés és kizárás

Egy kurzusra koppintva egy lap nyílik meg, amelyen a kurzus mellett két ikon van:

* **Rögzítés** (tű): a kurzus minden változatban benne lesz.
* **Kizárás** (tiltó ikon): a kurzus egyik változatban sem szerepel.

A **Rögzítések törlése** gomb a rögzítéseket oldja fel.

<figure><img src="../.gitbook/assets/felev-tervezo-orarendek.png" alt="A Félév tervező második lapja, az órarendváltozatok" width="300"><figcaption><p>Az órarendváltozatok</p></figcaption></figure>

Összefoglaló a [Kevésbé ismert funkciók](../user/kevesbe-ismert-funkciok.md) oldalon is van. A Félév tervező gombot a [Beállítások](../user/beallitasok.md) oldalon kapcsolhatod ki és be.
