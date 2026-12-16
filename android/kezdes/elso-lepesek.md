---
description: Az első indítás, a belépés és a kétlépcsős azonosítás.
icon: rocket
---

# Első lépések

Az első indításkor az app végigvezet néhány képernyőn. Az egész egy-két perc.

<figure><img src="../.gitbook/assets/bejelentkezes-onboarding.gif" alt="Az első indítás és a belépés" width="300"><figcaption><p>Első indítás és belépés a demó fiókkal</p></figcaption></figure>

{% stepper %}
{% step %}
### Mielőtt belépsz

Négy rövid pontot látsz: ez nem a hivatalos Neptun app, a belépési adataid a telefonodon maradnak, nem gyűjtünk rólad adatot, és az app garancia nélkül jár. Itt olvashatod el a **Felhasználási feltételek**et is. Ha rendben van, koppints a **Megértettem, folytatom** gombra.
{% endstep %}

{% step %}
### Üdv az NHNK-ban

Itt döntheted el, kérjen-e az app ujjlenyomatot, arcot vagy képernyőzárat minden megnyitáskor (**Biometrikus / PIN védelem**). Alapból be van kapcsolva, és később a **Beállítások**ban is átállíthatod. Utána koppints a **Kezdjük** gombra.
{% endstep %}

{% step %}
### Keresd meg az intézményedet

Írd be az egyetemed nevét a **Keresés** mezőbe, koppints rá a listában, majd a **Tovább** gombra. A lista az összes ismert magyar Neptunos intézményt tartalmazza.

Ha a tiéd nincs benne, koppints a **Nem találod az iskolád a listában?** linkre, és másold be a webes Neptunod címét a böngészőből (például `https://neptun.pelda.hu/hallgato/login.aspx`).
{% endstep %}

{% step %}
### Jelentkezz be

Add meg a **Neptun kód**odat és a **Jelszó**t, ugyanazt, amivel a webes Neptunba lépsz. A szem ikonnal megnézheted, mit gépeltél. Koppints a **Belépés** gombra.

A jelszavad közvetlenül az egyetemed szerverére megy, titkosított kapcsolaton.

<figure><img src="../.gitbook/assets/bejelentkezes.png" alt="A belépő képernyő" width="300"><figcaption><p>A belépő képernyő</p></figcaption></figure>
{% endstep %}

{% step %}
### Értesítések engedélyezése

Az Android megkérdezi, küldhet-e értesítést az app. Ha szeretnél szólást új jegyről, üzenetről vagy óráról, engedélyezd. Később is bekapcsolhatod a telefon beállításaiban.
{% endstep %}

{% step %}
### Mi újdonság?

Végül egy rövid bemutató jön az aktuális verzió újdonságairól. Lapozd végig a **Tovább** gombbal, vagy ugord át a **Kihagyom** gombbal. Később is visszanézheted a **Névjegy** oldalon.
{% endstep %}
{% endstepper %}

## Kétlépcsős azonosítás (2FA)

Ha a Neptunodban be van kapcsolva a kétlépcsős azonosítás, a jelszó után az app egy **Kétlépcsős azonosítás** ablakot nyit: "A jelszó jó, még egy kód kell." Két lehetőséged van.

{% tabs %}
{% tab title="Kód" %}
Írd be a 6 jegyű kódot a hitelesítő alkalmazásodból (Google Authenticator, Microsoft Authenticator, Aegis és hasonlók). Az utolsó számjegy után az app magától elküldi.

Ezzel a módszerrel minden alkalommal kódot kell megadnod, amikor a Neptun új belépést kér.
{% endtab %}

{% tab title="Titkos kulcs" %}
Ha megvan a titkos kulcs, amit a Neptun a 2FA beállításakor adott (vagy a teljes `otpauth://` link), beillesztheted ide. Az app ebből maga állítja elő a kódot, és megmutatja, mit fog elküldeni.

A **Kulcs mentése ezen a telefonon** kapcsolóval a kulcs a telefonon marad. Ezután az app magától tud újra belépni, amikor a munkamenet lejár. A kulcsot csak akkor menti el, ha a Neptun elfogadta a vele készült kódot.
{% endtab %}
{% endtabs %}

{% hint style="warning" %}
Ha elmented a kulcsot, a két lépcsőből egy lesz ezen a telefonon: aki hozzáfér a feloldott appodhoz, be tud lépni. Ezért a mentett kulccsal együtt érdemes bekapcsolva hagyni a **Biometrikus / PIN zárolás**t. A részletek a [Fiókok és biztonság](../user/fiokok-es-biztonsag.md) oldalon vannak.
{% endhint %}

## Demó fiók

Ha csak körül akarsz nézni, lépj be a `DEMO` Neptun kóddal és `DEMO` jelszóval, bármelyik egyetemet választva. Kitalált adatokat látsz, és a képernyő tetején a **DEMÓ MÓD** sáv jelzi, hogy nincs Neptun-kapcsolat. A dokumentáció képei is ezzel a fiókkal készültek.

## Ha nem sikerül belépni

* **Hibás jelszó:** nézd meg, hogy a webes Neptunba be tudsz-e lépni ugyanezzel.
* **Túl sok próbálkozás:** a Neptun egy időre letilthatja a belépést. Ilyenkor az app is vár, mielőtt újra próbálkozna. Várj fél órát.
* **Az egyetem szervere nem elérhető:** ez a Neptun hibája, nem az appé. Próbáld később.

Ha ezek egyike sem segít, a belépő képernyőn ott a **Belépési hiba? Összes adat törlése és tiszta újrakezdés** lehetőség. Minden más eset a [Hibaelhárítás](../user/hibaelharitas.md) oldalon van.
