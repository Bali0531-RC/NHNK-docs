# Hibaelhárítás és gyakori kérdések

## Nem tudok belépni

| Üzenet | Mit jelent | Mit tegyél |
| --- | --- | --- |
| **Hibás felhasználónév vagy jelszó!** | A Neptun elutasította az adatokat | Próbáld meg ugyanezzel a Neptun weben. Ha ott sem megy, a jelszó rossz |
| **Érvényes adatokat adj meg!** | A mezők üresek vagy hibásak | Töltsd ki mindkettőt |
| **Több sikertelen próbálkozás. A Neptun zárolhatja a fiókodat, ellenőrizd a jelszavad a Neptun weben.** | Három hiba után az app óvatosságra int | Ne próbálkozz tovább vaktában, lépj be a Neptun weben |
| **Várj N mp-et a következő próbálkozás előtt.** | Az app lassítja a kísérleteket (15 mp, aztán duplázódik, legfeljebb 5 perc) | Várd ki az időt |
| **Nem sikerült elérni a Neptunt. Ez nem a jelszavadon múlik.** | A kiszolgáló nem válaszol | Próbáld később |
| **Neptun szervereivel lehet problémák vannak...** | A Neptun gyanúsan lassú vagy hibás | Próbáld később |
| **Az ELTE belépés nem sikerült.** | Az ELTE külön külső belépése hibázott | Ellenőrizd az adataidat az ELTE oldalán |
| **Nem találod az iskolád a listában?** | Az intézmény nincs a listában | Koppints a **Belépés URL-el** gombra, és add meg az **Egyetem neptun URL-je** mezőben a Neptun címét |

Az URL-t a **Hol találom meg az URL-t?** súgó mutatja. Érvénytelen cím esetén: **Írj be egy érvényes neptun URL-t!** Ha az app a **HIBA! Lépj egyet vissza!** üzenetet adja, lépj vissza az előző lépésre, és próbáld újra.

Ha nem tudsz belépni, mert az app tárolója sérült (például újratelepítés után a titkosított adatok nem olvashatók), az app **Adatok helyreállítása szükséges** üzenetet ad. Ilyenkor a **Belépési hiba? Összes adat törlése és tiszta újrakezdés** link, majd az **Adatok alaphelyzetbe állítása** ablak **Összes adat törlése és újrakezdés** gombja töröl mindent a telefonról, és újra be kell lépned. Ez a végső megoldás, előtte érdemes `.nhnk` mentést készíteni, ha tudsz.

## A Neptun elutasította a jelszavamat, miután megváltoztattam

Ez a **Jelentkezz be újra** ablak. Írd be az új jelszót az **Új jelszó** mezőbe, koppints a **Bejelentkezés** gombra. Részletek: [fiókok és biztonság](fiokok-es-biztonsag.md). Ha a **Később** gombot választod, az app a következő indításig nem kérdez újra, és addig nem frissít.

Ha a Neptun captchát kér, az ablak ezt mondja: **A Neptun túl sok próbálkozást érzékelt (captchát kér). Várj fél órát, vagy lépj be egyszer a Neptun weboldalán, aztán próbáld újra.** Más üzenetek: **Nem érhető el a Neptun. Próbáld újra később.**, **A Neptun ezt a jelszót sem fogadta el.**, **A Neptun most nem tudott beléptetni. Próbáld újra később.**

## Nincs internet, vagy a Neptun nem elérhető

Az oldal tetején sáv jelzi a helyzetet:

* **NINCS INTERNET**: a telefonod nincs hálózaton.
* **NEPTUN NEM ELÉRHETŐ**: van internet, de a Neptun nem válaszol vagy hibát ad.

A sáv megmutatja az adatok korát (**mentett adatok**, **az imént frissítve**, `N perce`, `N órája`, `N napja frissítve`), mert az app a legutóbb letöltött adatot mutatja. A **Értesíts, ha visszatér** gombbal kérhetsz értesítést, ha a Neptun újra válaszol (**Figyelés aktív ✓**). Értesítés: **A Neptun újra elérhető!**

## Üres az órarend

* Húzd le az oldalt a frissítéshez. Ha a Neptun nem érhető el, a mentett adat látszik.
* Ellenőrizd, hogy az aktuális félév van-e kiválasztva a Neptunban, és hogy van-e rá felvett tárgyad.
* Nézd meg az **Elrejtett órák** oldalt. Ha elrejtettél egy tárgyat, az órái nem látszanak.
* A hét tetején a **Üres ez a heted!** vagy **Szabadnap!** valódi üres hetet jelent.
* Több képzés esetén a menü tetején ellenőrizd, hogy a megfelelő képzés az aktív.

## Nem érkeznek meg az értesítések

Lásd az [értesítések](ertesitesek.md) oldal hibaelhárító részét: engedély, pontos emlékeztetők, akkumulátor-korlátozás, gyártói háttérkorlátozás, háttérellenőrzés, bejelentkezés állapota.

## A widget nem frissül

* Nyomd meg a **Mai órák** widget frissítés gombját.
* Ellenőrizd, hogy be vagy-e jelentkezve (különben: **Jelentkezz be az appban.**).
* Ellenőrizd az akkumulátor- és gyártói korlátozásokat ([értesítések](ertesitesek.md)).
* A widgetnek az app gyorsítótárából kell adatot kapnia. Nyisd meg egyszer az appot. Az **Átlag és kreditek** widget a **Statisztika** oldal megnyitása után mutatja az összes kreditet.
* Ha **Nincs friss adat. Koppints a frissítésre.**: a widget több mint egy napja nem kapott adatot.

Részletek: [widgetek](widgetek.md).

## Hogyan frissíthetem az appot

* **GitHubról telepített** (APK) változat: az app naponta legfeljebb egyszer, ha van internet, megnézi, van-e újabb kiadás. Ha igen, a **Frissítés elérhető!** ablak jelenik meg a **Később** és **Igen** gombbal. Az **Igen** letölti a telefonodhoz illő APK-t (**Frissítés letöltése folyamatban...**, **Kérlek, ne zárd be az alkalmazást.**), majd a rendszer felajánlja a telepítést. Ha van ellenőrzőösszeg és nem egyezik, az app nem telepít (**A letöltött frissítés ellenőrzőösszege nem egyezik, ezért nem telepítettem.**). Letöltési hiba: **A frissítés letöltése sikertelen.** A letöltés csak a projekt hivatalos GitHub kiadási címéről fogadott el.
* **Google Play** változat: nincs beépített frissítő, a Play Áruház frissít.

Frissítés után az app megmutatja az újdonságokat (lásd [kevésbé ismert funkciók](kevesbe-ismert-funkciok.md)).

## Valami más nem megy

* **Üzenet nem tölt be**: **Nem sikerült betölteni az üzenetet. Lehet, hogy a Neptun épp nem válaszol.** Próbáld később.
* **Az olvasott jelölés nem mentődik**: **Az olvasottságot nem sikerült menteni a Neptunban. Az üzenet olvasatlan maradt.**
* **Nem lehet váltani a képzést**: **Nem sikerült váltani a képzést. Próbáld újra.**
* **A fiókváltás nem sikerült**: jelentkezz be újra.
* **A tematika nem tölthető le**: **A tematika most nem tölthető le.**
* **Naptár szinkron nem megy**: **Naptár jogosultság nélkül nem szinkronizálható.** Engedélyezd a naptár hozzáférést a rendszerben.
* **Nincs .nhnk fájl kiválasztva**: **Érvénytelen vagy nem kiválasztott .nhnk fájl.**
* **Letöltött téma vagy nyelv**: **Nem lehet letölteni, nincs internet.**
* **Lassú vagy akadozik az app**: kapcsold ki a **Liquid Glass (kísérleti)** funkciót.
* **Nem kapok zárolási kérdést / nem tudom kikapcsolni**: a kikapcsoláshoz azonosítani kell magad.

## Hibabejelentés

Az oldalsó menü **Hibabejelentés** pontja a GitHub hibabejelentő oldalát nyitja meg. Egy jó bejelentésben legyen benne:

* az app verziója (**Névjegy**) és hogy honnan telepítetted (GitHub vagy Play)
* a telefon típusa és az Android verziója
* mit csináltál, mit vártál, mi történt helyette
* a pontos üzenet, ami megjelent
* hogy mindig megtörténik-e, vagy csak néha

{% hint style="danger" %}
Soha ne írd be a jelszavadat, a 2FA kulcsodat, és ne tegyél fel olyan képernyőképet, amin a Neptun-kódod, a neved vagy a jegyeid láthatók. Mutasd ki vagy takard el az ilyen részeket.
{% endhint %}

### Diagnosztikai jelentés

Ha a fejlesztők kérik, a fejlesztői oldalon (**Névjegy**, verzió jelvényre 7 koppintás) készíthetsz jelentést az **Export** résznél (**Copy** vagy **Save as file**, `nhnk-diagnostics-<időbélyeg>.txt`). A jelentés tartalma: az app verziója és telepítési módja, a kapcsolat állapota, a telefon gyártója, típusa és Android verziója, memória, időmérések, az utolsó 40 kérés útvonala és állapota, a gyorsítótárak kora, az engedélyezett tárolt kulcsok és az utolsó naplósorok. Nem kerül bele jelszó, token, felhasználónév, URL vagy kérés tartalma, a jegyekről és üzenetekről csak méret szerepel. Így is érdemes átfutni a fájlt, mielőtt elküldöd.

A tesztváltozatokban külön **Napló másolása** és **Mentés fájlba** gomb is lehet.

## Teljes újrakezdés

Ha semmi nem segít: **Kijelentkezés**, majd újra belépés. Ha a tároló sérült, a belépő képernyő **Összes adat törlése és újrakezdés** lehetősége mindent töröl a telefonról. A Neptun-fiókodhoz ez nem nyúl.
