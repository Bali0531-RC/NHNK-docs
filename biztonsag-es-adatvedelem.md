---
description: Hová kerül a jelszavad, mit tárol az app, és mit nem.
icon: shield-halved
---

# Biztonság és adatvédelem

Rövid válasz: a jelszavad csak a telefonodon és az egyetemed Neptun-szerverén van. Nincs NHNK szerver, ami között állna.

## Merre mennek az adataid?

Az app közvetlenül az egyetemed Neptunjához kapcsolódik HTTPS-en, ugyanúgy, ahogy a böngésződ a webes Neptunhoz. Nem üzemeltetünk proxyt, analitikát vagy saját fiókrendszert. Nincs reklám és nincs követés.

A Neptunon kívül csak a projekt nyilvános GitHub-tárolójából tölt le fájlokat:

* az **intézménylistát**, hogy tudja, melyik egyetemnek mi a Neptun-címe;
* a letölthető **témák** listáját és a **Mi újdonság?** bemutató tartalmát;
* a GitHubos változat a **frissítéseket**.

Ezek a kérések nem visznek magukkal semmit rólad.

## Mit tárol a telefonod?

| Adat | Hol | Védelem |
| --- | --- | --- |
| Neptun kód, jelszó, munkamenet-tokenek | az app titkos tárolója | a telefon hardveres kulcstárolójával titkosítva (Android KeyStore) |
| 2FA titkos kulcs (ha elmented) | ugyanott | ugyanúgy |
| Órarend, jegyek, üzenetek gyorsítótára | az app saját tárhelye | más app nem fér hozzá |
| Beállítások, saját ZH-k, oktatói elérhetőségek | az app saját tárhelye | más app nem fér hozzá |

Az Android felhős biztonsági mentése ki van kapcsolva az appnál, így ezek az adatok nem kerülnek fel a Google Drive-ra. Ha telefont váltasz, a **Beállítások > Helyi adatok mentése és visszaállítása** menüvel viheted át a beállításaidat. Ebben a mentésben nincs jelszó, token vagy 2FA kulcs.

**Kijelentkezéskor** az app mindent töröl: a jelszót, a tokeneket, a kulcsokat, a gyorsítótárat és a mentett fiókokat is.

## Az app zárolása

Az **Biometrikus / PIN zárolás** alapból be van kapcsolva. Megnyitáskor az app ujjlenyomatot, arcot vagy a telefon képernyőzárát kéri. Ha a zár állapotát valamiért nem tudja ellenőrizni, zárva marad, nem enged be ellenőrzés nélkül.

## Linkek az üzenetekben

A Neptun-üzeneteket mások írják. Az app ezekből csak `http`, `https` és `mailto` linket nyit meg. Ha egy link szövege mást mutat, mint ahová valójában visz, az app megkérdez, mielőtt megnyitná.

## Frissítések ellenőrzése

A GitHubos változat csak a hivatalos `Bali0531-RC/NHNK` kiadásokból frissít. Letöltés után összeveti a fájl SHA-256 ellenőrzőösszegét a kiadásban közzétettel, és ha eltér, nem telepíti. Az Android ráadásul eleve elutasítja a más kulccsal aláírt frissítést.

## Mit tud látni a Neptun?

A Neptun-szerver ugyanazt látja, mint amikor a webes felületen vagy: a fiókod belépéseit és a lekért oldalakat. Az app főleg olvas. A Neptunban csak három dolgot változtat: olvasottnak jelöli a megnyitott üzenetet, beállítja a felület nyelvét, és ha több képzésed van, átvált a kiválasztottra. Tárgyat, vizsgát nem vesz fel és nem ad le.

## Biztonsági hibát találtál?

Kérlek, **ne nyiss róla nyilvános GitHub issue-t**. Jelentsd privátban:

* a [GitHub Security Advisories](https://github.com/Bali0531-RC/NHNK/security/advisories/new) felületen, vagy
* e-mailben: `admin@nhnk.hu`.

Írd meg az érintett verziót és a reprodukálás lépéseit. Valódi Neptun belépési adatot vagy személyes tanulmányi adatot soha ne küldj. 72 órán belül válaszolunk.

A teljes műszaki leírás a fejlesztői részben van: [Biztonsági modell](dev/architecture/biztonsag.md).
