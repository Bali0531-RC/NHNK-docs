# Hitelesítő (2FA kódgenerátor)

Az NHNK-ban beépített hitelesítő van, ami a webes Neptun kétlépcsős belépéséhez használható 6 jegyű kódot állít elő. Ugyanezzel a kulccsal az app magától is meg tudja újítani a munkamenetedet, ha az lejár.

Az oldal itt nyílik: **Menü** > **2FA kódgenerátor**, vagy **Beállítások** > **Biztonság** > **2FA kódgenerátor**.

<figure><img src="../.gitbook/assets/hitelesito.gif" alt="A 2FA kódgenerátor oldal" width="300"><figcaption><p>A 2FA kódgenerátor oldal</p></figcaption></figure>

## Az oldal

Ha van mentett kulcs, az oldalon látod:

* az élő 6 jegyű kódot,
* egy körös visszaszámlálót, mert a kód 30 másodpercenként újul,
* a **Következő:** kódot,
* a **Másolás** gombot: a kód a vágólapra kerül, így beillesztheted a webes Neptun belépésnél.

Alatta a kulcsot kezelheted: cserélheted, megjeleníthetsz belőle QR-kódot egy másik hitelesítő appba, vagy törölheted.

A demó fiókban a kód csak minta, kulcsot nem érdemes menteni.

<figure><img src="../.gitbook/assets/hitelesito.png" alt="A 2FA kódgenerátor a demó fiókban" width="300"><figcaption><p>A 2FA kódgenerátor a demó fiókban</p></figcaption></figure>

## A 2FA titkos kulcs ablak

A kulcs beállítását a **Beállítások** > **Biztonság** > **2FA titkos kulcs** sor is elérhetővé teszi. Alcíme mutatja, van-e mentett kulcs. Ha nincs, ezt írja: **Nincs mentve - újra belépéskor kézzel kell kódot megadni**.

Koppintásra megnyílik a **2FA titkos kulcs** ablak. Ide illesztheted be azt a kulcsot, amit a Neptuntól kaptál a hitelesítő alkalmazás beállításakor. Magát a kulcsot vagy a teljes `otpauth://` linket is beillesztheted. A **Mentés** gombbal mented, a **Mégse** gombbal kilépsz.

{% hint style="danger" %}
Ha elmented a kulcsot, a kétlépcsős védelem ezen a készüléken gyakorlatilag egylépcsőssé válik. Az ablak maga is erre figyelmeztet. Aki hozzáfér a feloldott appodhoz, be tud lépni a Neptunodba. Hagyd bekapcsolva a **Biometrikus / PIN zárolás** kapcsolót.
{% endhint %}

A kulcs beszerzéséről, a belépés közbeni 2FA ablakról és a kulcs kezeléséről a [Fiókok és biztonság](../user/fiokok-es-biztonsag.md) oldalon olvashatsz, a kapcsolódó beállításokról a [Beállítások](../user/beallitasok.md) oldalon.
