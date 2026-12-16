# Fiókok és biztonság

Ez az oldal arról szól, hogyan tarthatsz több Neptun-fiókot egy telefonon, hogyan védheted az appot zárolással, mire jó a beépített 2FA kódgenerátor, hogyan mentheted el a helyi adataidat, és mi történik, ha a Neptun elutasítja a jelszavadat.

Az app nem használ saját szervert. A felhasználóneved és a jelszavad közvetlenül az intézményed Neptun-kiszolgálójára megy, a jelszót pedig a telefon titkosított tárolója őrzi. A mentésekben sosem szerepel jelszó, token vagy 2FA kulcs.

## Több fiók

Egy telefonon több Neptun-fiókot is tarthatsz, például ha két intézményben tanulsz, vagy két Neptun-kódod van. Egyszerre mindig egy fiók aktív, a többi a háttérben, elmentve vár.

### Fiók hozzáadása

{% stepper %}
{% step %}
### Fiókváltó megnyitása
Nyisd meg az oldalsó menüt, és koppints a **Fiókváltás** sorra (a menü alján, a **Kijelentkezés** fölött).
{% endstep %}
{% step %}
### Fiók hozzáadása
A lap alján koppints a **Fiók hozzáadása** gombra. Egy megerősítő ablak (**Új fiók hozzáadása**) elmondja, hogy a jelenlegi fiókodat elmenti a telefon, és bármikor visszaválthatsz rá. A **Tovább** gombbal folytathatod.
{% endstep %}
{% step %}
### Belépés az új fiókkal
Az app a belépő képernyőre visz, ahol kiválasztod az intézményt, és megadod az új Neptun-kódot és jelszót. Ha közben meggondolod magad, a belépő képernyőn **Mentett fiókok** címmel megtalálod az elmentett fiókodat, és egy koppintással visszalépsz oda.
{% endstep %}
{% endstepper %}

A **Fiók hozzáadása** gomb szürke, ha nincs aktív fiók, például demó módban.

### Váltás és eltávolítás

A **Fiókváltás** lapon felül az aktív fiók látszik (`aktív` jelöléssel), alatta a többi mentett fiók a Neptun-kóddal és az intézmény címével. Egy fiókra koppintva az app átvált rá, és újraindítja a felületet, a bejelentkezés közben egy töltőkör látszik. Ha a váltás nem sikerül, ezt kapod: **A fiókváltás nem sikerült. Jelentkezz be újra, ha kell.**

Egy mentett fiók mellett van egy eltávolítás ikon (**Fiók eltávolítása erről a telefonról**). A megerősítő ablak (**Fiók eltávolítása?**) szerint a fiók jelszava és adatai törlődnek erről a telefonról, a **Eltávolítás** gombbal erősíted meg. A Neptun-fiókod ettől nem változik, csak az NHNK felejti el.

Két fiókot az app akkor tekint ugyanannak, ha a Neptun-kód (kis- és nagybetűt nem különböztetve) és az intézmény is egyezik. Ha az intézményed Neptunja másik kiszolgálóra költözik, az nem hoz létre második fiókot.

### Mi marad fiókonként, és mi közös

| Fiókonként külön tárolt | Mindegyik fiókra közös |
| --- | --- |
| Jelszó, munkamenet és a megbízható eszköz süti (nem kell újra 2FA kódot adnod, ha visszaváltasz) | Téma, nyelv, betűméret |
| A mentett 2FA kulcs | Az értesítések és a funkciók kapcsolói |
| Saját ZH-k (a jegyzettel és az emlékeztető beállításokkal) | A háttérellenőrzés gyakorisága |
| Egyéni óravégek | A zárolás beállítása |
| Elrejtett órák és a widgetes kapcsoló | Letöltött témák |
| A diplomához megadott kreditcél | |

A fotók a ZH-khoz fiókváltáskor a telefonon maradnak, ahol voltak. A gyorsítótárak (órarend, jegyek, üzenetek) nem fiókadat, az újabb belépés után újra letöltődnek. Az oktatók névjegyzéke sem fióradat: ha kézzel adtál meg benne e-mail címet vagy telefonszámot, az váltáskor és kijelentkezéskor törlődik, az oktatók neve viszont az órarendből újra összeáll.

A váltás során az előző fiók ütemezett értesítései, háttérfeladatai, órai némítása és az NHNK naptár eseményei leállnak, hogy semmi ne fusson tovább a régi fiókhoz. Az új fiókra átváltva újraindulnak.

### Képzésváltás

Ha a Neptun szerint több képzésed (szakod) van, az oldalsó menü tetején megjelenik egy sor az aktív képzés nevével és az alatta lévő **Képzés váltása** felirattal. Erre koppintva a lapon kiválaszthatod, melyik képzés adatait lásd. Az aktív képzés mellett pipa áll. Ha nem sikerül: **Nem sikerült váltani a képzést. Próbáld újra.** Ez nem fiókváltás: ugyanabba a fiókba maradsz bejelentkezve. A sor csak akkor jelenik meg, ha egynél több képzésed van.

## Kijelentkezés

Az oldalsó menü alján a piros **Kijelentkezés** sor.

* Ha **nincs** más mentett fiókod: teljes kijelentkezés. Az app leállítja az ütemezett értesítéseket, a háttérfeladatokat, az órai némítást és az NHNK naptár szinkronját, törli a jelszót, a munkamenetet és a mentett 2FA kulcsot, a fiók adatait és a mentett fiókok fájljait. Megjelenik: **Sikeresen kijelentkeztél!** A beállításaid (téma, nyelv, kapcsolók) megmaradnak.
* Ha **van** más mentett fiókod: csak az aktív fiók távozik (a jelszavával és az adataival együtt), a többi fiók és a beállítások megmaradnak. A belépő képernyőn a **Mentett fiókok** között visszaválthatsz.

A kijelentkezés a főképernyő widgetjeit is kiüríti.

## Biometrikus / PIN zárolás

<figure><img src="../.gitbook/assets/beallitasok-biometrikus-zar.gif" alt="A zárolás be- és kikapcsolása" width="300"><figcaption><p>A zárolás be- és kikapcsolása</p></figcaption></figure>

A **Beállítások > Biztonság > Biometrikus / PIN zárolás** kapcsoló alapból **be** van kapcsolva. Az első indításkor, a köszöntő képernyőn is felkínálja az app ugyanezt a kapcsolót, ott is állíthatod. Bekapcsolva az app megnyitásakor a telefon biometrikus azonosítását (ujjlenyomat, arcfelismerés) vagy a képernyőzárat kéri.

* A zárolt képernyő felirata: **Az NHNK zárolva van**. Alatta a **Feloldás** gombbal kérheted újra az azonosítást. Az azonosító ablak címe **NHNK feloldása**.
* Ha az app több mint 15 percet töltött a háttérben, a visszatéréskor újra zárol. Rövidebb szüneteknél nem kér újra azonosítást.
* A kapcsoló kikapcsolásához előbb azonosítanod kell magad, nehogy valaki, aki a kezedbe kapja a feloldott telefont, egyszerűen kikapcsolja.
* Ha a telefonodon nincs beállítva képernyőzár vagy biometrikus azonosítás, az app nem zár ki: ilyenkor feloldottnak tekinti magát.
* A demó fiókon nincs zárolás.
* Fiókváltáskor nem kér újabb azonosítást, mert a váltót már feloldott állapotban értél el.

{% hint style="warning" %}
A zárolás csak az app megnyitását védi. A widgetek (órarend, átlag, közelgő) és az **Aktuális óra értesítés** a zárolás alatt is látszhatnak, mert a háttérben futó frissítéseknek el kell érniük az adataidat. Ha ez zavar, vedd le a widgeteket, és kapcsold ki az élő óra-értesítést.
{% endhint %}

## 2FA kódgenerátor

<figure><img src="../.gitbook/assets/beallitasok-biztonsag.png" alt="A Beállítások Biztonság szakasza" width="300"><figcaption><p>A Beállítások Biztonság szakasza</p></figcaption></figure>

Az NHNK-ban van egy beépített hitelesítő (authenticator), ami a webes Neptun kétlépcsős belépéséhez használható 6 jegyű, 30 másodpercenként újuló kódokat állít elő, és ugyanezzel a kulccsal az app magától be tud lépni, ha lejár a munkameneted.

Az oldalsó menüben **2FA kódgenerátor** néven, a **Beállítások > Biztonság** részben pedig a **2FA kódgenerátor** és a **2FA titkos kulcs** soron éred el.

### A kulcs beállítása

{% stepper %}
{% step %}
### Kulcs kérése a Neptunban
A webes Neptunban a Saját adatok, Beállítások, Kétfaktoros hitelesítés menüben kapsz egy titkos kulcsot (vagy `otpauth://` linket) a hitelesítő alkalmazás beállításához. Ezt a kulcsot kell az NHNK-ba bemásolni: az app nem olvas be QR-kódot.
{% endstep %}
{% step %}
### Beillesztés
Az NHNK-ban nyisd meg a **2FA kódgenerátor** oldalt (**Neptun 2FA kódgenerátor beállítása**), illeszd be a kulcsot vagy a teljes linket, és koppints a **Mentés** gombra. A beillesztett kulcs alatt megjelenik a **Jelenlegi kód**, vagy ha a kulcs hibás, az **Érvénytelen kulcs** felirat.
{% endstep %}
{% step %}
### Használat
Mentés után az oldalon látod az élő kódot, a hátralévő másodperceket, a következő kódot (**Következő:**), és a **Másolás** gombbal vágólapra teheted. A kód a webes Neptun belépéshez használható.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
Az app maga is figyelmeztet: ha elmented a kulcsot, a kétlépcsős védelem ezen a készüléken gyakorlatilag egylépcsőssé válik. Aki hozzáfér a feloldott appodhoz, be tud lépni a Neptunba. Ezért érdemes a zárolást bekapcsolva hagyni.
{% endhint %}

A kulcs a titkosított tárolóba kerül, és nem szerepel a mentésekben. ### Kulcs kezelése

A beállított kulcsnál a **Kulcs kezelése** blokkban három művelet van:

* **Kulcs cseréje**: új kulcs vagy link mentése (**2FA kulcs cseréje** ablak).
* **Kulcs megjelenítése / QR export**: megjeleníti a kulcsot és egy QR-kódot, hogy átvidd egy másik hitelesítő appba vagy elmentsd (**Kulcs másolása**). Ha a zárolás be van kapcsolva, előbb azonosítanod kell magad (**2FA kulcs megjelenítése**).
* **Kulcs törlése**: a megerősítő ablak (**2FA kulcs törlése**) szerint utána az NHNK nem tud 2FA kódot generálni és automatikusan visszalépni.

A **Beállítások > 2FA titkos kulcs** sorról is elérheted ugyanezt rövidebb formában: ott a kulcsot beillesztheted (**Mentés**) vagy törölheted (**Törlés**).

### Belépés 2FA-val

Ha a Neptun belépéskor kódot kér, az app a **Kétlépcsős azonosítás** ablakot mutatja (**A jelszó jó, még egy kód kell.**), két fülön: **Kód** és **Titkos kulcs**.

* **Kód**: írd be a 6 jegyű kódot a hitelesítő appodból. Az utolsó számjegy után magától elküldi.
* **Titkos kulcs**: illeszd be a kulcsot (**Beillesztés**). A kulcsnak legalább 16 karakteresnek kell lennie (A-Z és 2-7), rövidebbnél ezt látod: **Még nem teljes kulcs**, mert egy félbehagyott kulccsal elküldött kód felesleges belépési próbálkozás lenne. A **Kulcs mentése ezen a telefonon** jelölőnégyzet alapból be van pipálva, ilyenkor az app a jövőben magától lép be (**Ezután magától lép be. A két lépcsőből egy lesz ezen a telefonon.**). Ha ezt nem akarod, vedd ki a pipát (**Csak ehhez a belépéshez.**). A **Belépés ezzel a kóddal** gomb küldi el.

Rossz vagy lejárt kódnál: **Hibás vagy lejárt kód, próbáld újra**. A kulcsot az app csak akkor menti el, ha a Neptun el is fogadta a kódot. Ha a már mentett kulcs kódját a Neptun elutasítja, erre az ablak figyelmeztet, és az új kulcs lecseréli a régit.

Lejárt munkamenetnél a 2FA kulcs nélkül az app kéri a kódot, kulccsal viszont csendben megújítja a belépést.

## Helyi adatok mentése és visszaállítása

A **Beállítások > Helyi adatok mentése és visszaállítása** sor egy lapot nyit **Helyi adatok mentése (.nhnk)** címmel. A mentés egy `.nhnk` fájl (valójában szöveges JSON), amit magad tárolsz. Hasznos, ha telefont cserélsz, vagy újratelepíted az appot.

**Mi van benne:**

* a saját ZH-id (a jegyzetekkel, emlékeztető beállításokkal és a fotókkal, fotónként legfeljebb 8 MB)
* az egyéni óravégek
* az elrejtett órák és a widgetes kapcsoló
* a letöltött témák
* a legtöbb beállítás: téma, betűméret, a diplomához megadott kreditcél, szókimondó betöltőszövegek, a vizsga, óra, jegy, üzenet, megajánlott jegy, befizetés és időszak értesítések kapcsolói, a háttérellenőrzés gyakorisága, az óra előtti emlékeztetők percei, a fizetések fül kapcsolója, a zárolás, a rezgő visszajelzés, a tanulmányi hét eltolás, a megosztás gomb, a félév tervező, az órai némítás és módja, az aktuális óra értesítés és a következő óra csempe

**Mi nincs benne:** jelszó, token, munkamenet és 2FA kulcs soha, továbbá a nyelv, a Liquid Glass kapcsoló, az Android naptár szinkron kapcsolója, a vizsgahely-figyelés kapcsolója és a beállított figyelések, a Neptun hírek kapcsolója.

### Mentés

Koppints az **Exportálás** gombra, válaszd ki, hová mented a `NHNK-backup-ÉÉÉÉ-HH-NN.nhnk` nevű fájlt. Siker esetén: **Biztonsági mentés elkészült!**, ha mégsem mented el: **Exportálás megszakítva.**

### Visszaállítás

Az **Importálás** gombbal válaszd ki a `.nhnk` fájlt. Az app összefoglalja, mit fog visszaállítani (**Mentés visszaállítása?**: ZH-k és fotók, óravégek, elrejtett órák és beállítások darabszáma). A **Visszaállítás** gombra megtörténik. Siker: **Helyi adatok visszaállítva!** Érvénytelen fájlnál: **Érvénytelen vagy nem kiválasztott .nhnk fájl.**

{% hint style="warning" %}
A visszaállítás felülírja, nem egyesíti az adatokat: a mostani saját ZH-id, óravégeid és elrejtett óráid helyére a mentésben lévők kerülnek. Ha nem vagy biztos benne, előbb készíts egy friss mentést.
{% endhint %}

A visszaállítás csak az ismert beállításokat engedi át, és a fotókat az app saját mappájába teszi, így egy idegentől kapott fájl sem tud átírni például bejelentkezési címet. A fájl legfeljebb 128 MB lehet.

## Amikor a Neptun elutasítja a jelszavad

Ha megváltoztattad a jelszavad a Neptun webes felületén, az NHNK mentett jelszava elavul. Ilyenkor a Neptun elutasítja a belépést, és az app a **Jelentkezz be újra** ablakot mutatja:

> A Neptun nem fogadta el a mentett jelszavadat (talán megváltoztattad). Az app nem próbálkozik tovább magától, nehogy a Neptun zárolja a fiókodat. Add meg az új jelszót; az adataid megmaradnak.

Írd be az **Új jelszó** mezőbe a jelenlegi jelszavad, majd koppints a **Bejelentkezés** gombra. Az adataid közben megmaradnak, törlés nincs. Ha a Neptun kódot kér, utána megjelenik a 2FA ablak. Sikeres belépés után az órarend és a jegyek újratöltődnek.

A **Később** gombbal elhalaszthatod. Ilyenkor a mentett adataid olvashatók maradnak, de nem frissülnek, és a háttérellenőrzések sem futnak, amíg nem adod meg az új jelszót. Az ablak a következő indításkor újra feljön.

Az ablak egy sikertelen próbálkozás után 15 másodpercig nem enged újabb próbát, mert a sorozatos elutasított belépés zárolhatja a fiókodat. Ha a Neptun captchát kér, vagy túl sok próbálkozást jelez, az ablak ezt mondja: **A Neptun túl sok próbálkozást érzékelt (captchát kér). Várj fél órát, vagy lépj be egyszer a Neptun weboldalán, aztán próbáld újra.** Ilyenkor fél órán át nem enged újabb kísérletet.

## Belépés korlátozása (throttling)

A Neptun a gyanús belépéseket lassítja vagy zárolja, ezért az NHNK több szinten is óvatos:

* **A belépő képernyőn:** három egymás utáni sikertelen kísérlet után a **Belépés** gomb vár. A várakozás 15 másodperccel kezdődik, minden további hibás próbálkozásnál megduplázódik, és legfeljebb 5 perc. Közben ezt látod: **Várj N mp-et a következő próbálkozás előtt.** Ha a Neptun nem ad külön üzenetet, három hibás próbálkozás után az app figyelmeztet, hogy a Neptun zárolhatja a fiókodat, és javasolja, ellenőrizd a jelszavad a Neptun weben.
* **Ha a Neptun szerint a hiba nem a jelszó** (például nem érhető el), az app a Neptun saját üzenetét mutatja, vagy ezt: **Nem sikerült elérni a Neptunt. Ez nem a jelszavadon múlik.** Ilyenkor a várakozás nem indul.
* **A háttérben:** ha a munkamenet lejár, az app újra bejelentkezik a mentett jelszóval. Ha a Neptun captchát vagy "túl sok próbálkozás" jelzést ad, az app 45 percre felfüggeszti az automatikus belépéseket, nehogy meghosszabbítsa a tiltást. Ha a Neptun a jelszót utasítja el, az automatikus belépés teljesen leáll, amíg nem adsz meg új jelszót (lásd fent).

## Demó mód

A köszöntő képernyőn az **Előbb körülnéznék** gombbal demó módba léphetsz. Itt kitalált mintaadatokat látsz, nincs kapcsolat a Neptunnal, és egy sáv jelzi, hogy demó módban vagy. A demó módban nincs zárolás és nincs háttérellenőrzés. Hasznos, ha ki akarod próbálni az appot bejelentkezés nélkül.
