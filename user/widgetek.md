# Főképernyő widgetek

Az NHNK három widgetet kínál Androidra. Mindhárom csak olvas: nem tudsz rajtuk beállítani semmit, a tartalmukat az app tölti. Bármelyikre koppintva megnyílik az app.

| Widget | Mit mutat | Alapméret (rács) | Legkisebb méret |
| --- | --- | --- | --- |
| Órarend (a widgetválasztóban az app neve, NHNK alatt; fejléce: **Mai órák**) | A mai hátralévő órák | 4 x 3 | 250 x 160 dp |
| **Átlag és kreditek** | A félév súlyozott átlaga, kreditindex, kreditek | 2 x 2 | 110 x 40 dp |
| **Közelgő** | A következő vizsgák, határidők és saját ZH-k visszaszámlálóval | 4 x 2 | 250 x 110 dp (kicsinyíthető 180 x 80 dp-ig) |

Mindhárom vízszintesen és függőlegesen is átméretezhető. A méretet a widget tartalma követi: kisebbre húzva kevesebb sor fér el, ilyenkor a többit a **+N további** felirat jelzi.

## Hogyan teheted ki

<figure><img src="../.gitbook/assets/widgetek-hozzaadas.gif" alt="Widget hozzáadása a kezdőképernyőhöz" width="300"><figcaption><p>Widget hozzáadása a kezdőképernyőhöz</p></figcaption></figure>

{% stepper %}
{% step %}
### Widgetlista megnyitása
Nyomd hosszan a főképernyő egy üres részét, és válaszd a **Widgetek** menüpontot (a pontos név a telefon gyártójától függ).
{% endstep %}
{% step %}
### NHNK keresése
Görgess az **NHNK** alkalmazáshoz. Alatta látod a három widgetet.
{% endstep %}
{% step %}
### Elhelyezés
Húzd a kiválasztott widgetet a főképernyőre, majd húzással méretezd át, ha kell.
{% endstep %}
{% endstepper %}

A widget az első elhelyezéskor azonnal kér egy frissítést a háttérben. Ha addig nem jelentkeztél be az appba, a widget ezt írja: **Jelentkezz be az appban.**

## Órarend widget (Mai órák)

<figure><img src="../.gitbook/assets/widget-mai-orak.png" alt="A Mai órák widget" width="300"><figcaption><p>A Mai órák widget</p></figcaption></figure>

Fejléce **Mai órák**, mellette frissítés gomb (kisegítő felirata: **Órarend frissítése**).

* A lista csak a hátralévő mai órákat mutatja: ami véget ért, az eltűnik. Minden sor `10:15  Tárgy · Terem` formájú.
* A legfelső sor a lényeg: ha éppen óra van, `Most: Tárgy` és `Hátralévő: ...` visszaszámláló; ha nincs, `Következő: Tárgy` és `Kezdésig: ...` visszaszámláló. A visszaszámláló magától pereg, nem kell hozzá az appnak futnia.
* Ha nem férnek ki a sorok, a végén a **+N további** felirat áll.
* Az alsó sorban az utolsó frissítés ideje látszik (óra:perc). Ha az adat több mint 24 órás, helyette `N napos adat` áll, és üres nap esetén: **Nincs friss adat. Koppints a frissítésre.**
* Üres állapotok: **Ma nincs órád.**, **Mára vége az óráknak.**
* Az elrejtett órák nem látszanak rajta, kivéve ha az **Elrejtett órák** oldalon bekapcsolod a **Megjelenítés a widgeten** kapcsolót.

### Frissítés

* **Magától:** amíg be vagy jelentkezve, és van elhelyezett widget (vagy bekapcsolt óraértesítés), az app 15 percenként, a háttérben lekéri az aktuális és a következő hét órarendjét. Ehhez internet kell. A widget ezen felül az órák kezdetekor, végén és éjfélkor újrarajzolja magát, hogy a lista és a visszaszámláló pontos legyen, és a telefon újraindítása, valamint idő- vagy időzónaváltás után is frissül.
* **Kézzel:** a fejléc frissítés gombja egy azonnali háttérfrissítést kér, rövid, egyszeri kérésként. Gyors egymás utáni koppintások egyetlen frissítésnek számítanak.
* **Az app megnyitásakor** a friss adat szintén a widgetre kerül.

## Átlag és kreditek widget

<figure><img src="../.gitbook/assets/widget-atlag-kreditek.png" alt="Az Átlag és kreditek widget" width="300"><figcaption><p>Az Átlag és kreditek widget</p></figcaption></figure>

Nagyban a **súlyozott átlagot** mutatja, alatta **Kreditindex:** és (ha elfér) a kreditek száma:

* **Összes kredit:** az összes eddigi félévből, ha az app ezt már ismeri (ezt a **Statisztika** oldal megnyitása tölti be).
* Ha az összes kredit még nincs meg: **Kredit:** a jelenlegi félév kreditjei.

A kreditsor csak akkor látszik, ha a widget legalább kb. 90 dp magas. Állapotok: **Nyisd meg az appot az adatokért.** (még nincs betöltött adat), **Még nincs jegy.**, **Jelentkezz be az appban.**

A widget az app gyorsítótárából számol, nem tölt le semmit magától. Frissül, amikor az app a háttérben vagy előtérben új adatot kap (például új jegy érkezik), illetve a rendszeres háttérfrissítések után.

## Közelgő widget

<figure><img src="../.gitbook/assets/widgetek-kezdokepernyo.png" alt="A Közelgő és az Átlag és kreditek widget a kezdőképernyőn" width="300"><figcaption><p>A Közelgő és az Átlag és kreditek widget a kezdőképernyőn</p></figcaption></figure>

Legfeljebb öt sort mutat időrendben: közelgő vizsgák, határidők (például kérdőívek) és a saját ZH-id. Minden sor mellett visszaszámláló áll: `most`, `N perc`, `N óra`, `holnap`, `N nap`. Ha több van, a végén **+N további** olvasható. Üres állapot: **Semmi sem vár rád: nincs közelgő vizsga vagy határidő.**

Frissül, ha az app a háttérben friss órarendet kap, ha elmentesz vagy törölsz egy saját ZH-t, és ha megnyitod a **Közelgő** oldalt. A visszaszámláló szövegét a widget az app megnyitása nélkül is újraszámolja, amikor újrarajzolja magát.

## Mit érdemes tudni

{% hint style="warning" %}
A widgetek frissítése a háttérben futáson múlik. Ha a telefon korlátozza az appot, a widget elavult adatot mutathat. Nézd át az **Akkumulátor-korlátozás** és a **Gyártói háttérkorlátozás** sorokat a **Beállítások > Értesítések** részben (lásd [értesítések](ertesitesek.md)).
{% endhint %}

* A widget a fiókhoz kötött. Kijelentkezéskor kiürül, és a **Jelentkezz be az appban.** feliratot mutatja. Fiókváltásnál az új fiók adatai az első frissítéskor kerülnek rá, a régi fiók adatait nem mutatja.
* Ha az app a Neptun másik kiszolgálójára vált át (kiesés esetén), a widgetek újrarajzolódnak az új cím alatt, hogy ne tűnjenek másik fiók adatának.
* Nincs külön kapcsoló a widgetekhez a beállításokban. Ha nem kell a widget, egyszerűen vedd le a főképernyőről. Ha nincs elhelyezett widget, az app nem is frissíti őket.
* A widgetek szövege az app nyelvét követi (magyar vagy angol).

## Kapcsolódó: Következő óra csempe

Ez nem widget, hanem a gyorsbeállítások (lehúzható panel) csempéje. A **Beállítások > Következő óra csempe** kapcsolóval engedélyezed, a panel szerkesztésénél kell a helyére húznod. A csempe a következő (vagy éppen futó) órát mutatja, címkéjében a tárgy, alatta az időpont és terem. Ha nincs több óra, azt írja: **Nincs következő óra**. Koppintásra, ha az **Automatikus némítás órák alatt** be van kapcsolva, ki-be kapcsolja a némítást, különben megnyitja az appot. Lásd [naptár és export](naptar-es-export.md).
