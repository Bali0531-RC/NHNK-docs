---
description: Honnan töltsd le az NHNK-t, és melyik változat kell neked.
icon: download
---

# Telepítés

Androidra két helyről, iPhone-ra egy helyről szerezheted be az appot. Ha nem tudod, melyik kell, válaszd a Google Playt.

{% tabs %}
{% tab title="Google Play (ajánlott)" %}
1. Nyisd meg az [NHNK oldalát a Google Playen](https://play.google.com/store/apps/details?id=hu.bali0531.nhnk.app).
2. Koppints a **Telepítés** gombra.
3. A frissítéseket a Play Áruház intézi, neked nincs vele dolgod.

Android 7.0 vagy újabb kell hozzá.
{% endtab %}

{% tab title="GitHub (APK)" %}
Ha nincs Google Played, vagy előbb akarod megkapni az újdonságokat, töltsd le az APK-t közvetlenül.

1. Nyisd meg a [legújabb kiadást a GitHubon](https://github.com/Bali0531-RC/NHNK/releases/latest).
2. Az **Assets** alatt válaszd ki a telefonodnak megfelelő fájlt. Szinte minden mai telefonhoz az `arm64-v8a` kell. Régebbi, 32 bites telefonhoz az `armeabi-v7a`, emulátorhoz az `x86_64`.
3. Nyisd meg a letöltött fájlt. Az Android megkérdezi, engedélyezed-e a telepítést ebből a forrásból (böngésző vagy fájlkezelő). Engedélyezd, majd telepítsd.

Ebben a változatban beépített frissítő van: ha új verzió jön ki, az app szól, és egy koppintással letölti. Letöltés után ellenőrzi a fájl ellenőrzőösszegét, és csak akkor telepíti, ha egyezik. Ha inkább [Obtainium](https://github.com/ImranR98/Obtainium)-ot használsz, azzal is követheted a kiadásokat.
{% endtab %}

{% tab title="iPhone" %}
Az iPhone-os NHNK egy külön, natív app, amit Béres Marcell (`mp_bmx`) fejleszt. Ugyanazt a Neptun-kapcsolatot és biztonsági modellt használja, de a felülete és a funkciói nem mindenben egyeznek az androidossal.

[NHNK az App Store-ban](https://apps.apple.com/us/app/nhnk-uni-schedule-grades/id6835257595)

Ez a dokumentáció az androidos appot írja le. Az iPhone-os leírás az **iOS** fülön lesz, ha elkészül.
{% endtab %}

{% tab title="Böngésző (demó)" %}
Telepítés nélkül is kipróbálhatod a [nhnk.hu](https://nhnk.hu) oldalon. Ez csak demó: kitalált adatokat mutat, és nem tud belépni a Neptunba.
{% endtab %}
{% endtabs %}

## Frissítés

Frissítéskor az új verzió a régire települ, a belépésed és a beállításaid megmaradnak. Nem kell előtte törölnöd az appot.

{% hint style="warning" %}
A Google Playes és a GitHubos változat nem feltétlenül frissíthető egymásra. Ha az Android azt írja, hogy a csomag ütközik egy meglévővel, akkor csak úgy válthatsz, ha előbb törlöd a régit. Ilyenkor újra be kell lépned, és a helyi beállításaid is elvesznek, hacsak nem mentetted ki őket (**Beállítások > Helyi adatok mentése és visszaállítása**).
{% endhint %}

## Ha a telepítés után sem indul

* Nézd meg, hogy legalább Android 7.0 van-e a telefonodon.
* GitHubos APK-nál ellenőrizd, hogy a megfelelő változatot töltötted-e le (`arm64-v8a` a legtöbb telefonra).
* Ha egy régebbi verzió után hibásan indul, a belépő képernyőn ott a **Belépési hiba? Összes adat törlése és tiszta újrakezdés** lehetőség.

Minden más gondra a [Hibaelhárítás](../user/hibaelharitas.md) oldal ad választ.
