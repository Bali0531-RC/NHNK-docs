---
description: Minden, ami ahhoz kell, hogy belenyúlj az NHNK kódjába.
icon: code
---

# Fejlesztőknek

Ez a rész az androidos és webes Flutter-kliensről szól (`lib/`, `android/`, `web/`, `test/`). Az iPhone-os app (`ios-app/`) külön projekt, Expo / React Native alapon, és másik közreműködő tartja karban, ezért itt nem foglalkozunk vele.

A forráskód a GitHubon van: [Bali0531-RC/NHNK](https://github.com/Bali0531-RC/NHNK). MIT licenc alatt használhatod.

## Merre indulj?

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Fejlesztői környezet</strong></td><td>SDK-k, klónozás, futtatás, flavorök, a DEMO fiók.</td><td><a href="workflow/kornyezet.md">kornyezet.md</a></td></tr><tr><td><strong>Architektúra</strong></td><td>Hogyan áll össze az app, a belépéstől a widgetig.</td><td><a href="architecture/README.md">README.md</a></td></tr><tr><td><strong>Neptun API</strong></td><td>Belépés, végpontok, sémák, és hogyan hívd őket.</td><td><a href="api/README.md">README.md</a></td></tr><tr><td><strong>Közreműködés</strong></td><td>PR-ek, commitok, fordítás, új egyetem, új téma.</td><td><a href="workflow/hozzajarulas.md">hozzajarulas.md</a></td></tr></tbody></table>

## Öt perc alatt futó app

```bash
git clone https://github.com/Bali0531-RC/NHNK.git
cd NHNK
flutter pub get
flutter run --flavor github --dart-define=NHNK_DISTRIBUTION=github
```

A belépésnél használd a `DEMO` / `DEMO` párost, így Neptun-fiók nélkül is kapsz adatot. A flavorök és a többi kapcsoló a [Fejlesztői környezet](workflow/kornyezet.md) oldalon van.

## Pár alapelv

* **Nincs szerver.** Az app közvetlenül a Neptunnal beszél. Új funkció se vezessen be köztes szervert vagy analitikát.
* **Szinte csak olvasás.** Az app nem vesz fel tárgyat és nem jelentkezik vizsgára. Ami ír a Neptunba, az kivétel, és meg kell indokolni.
* **Minden opcionális funkció kikapcsolható.** A kísérleti dolgok (Liquid Glass, élő óra értesítés) alapból ki vannak kapcsolva.
* **Frissítés helyben.** Egy új verzió soha ne kényszerítsen újra belépésre vagy adattörlésre.
* **Teszt a hibához.** Hibajavításnál előbb a reprodukáló teszt, utána a javítás.

## Tartalom

* **Architektúra:** [Áttekintés](architecture/README.md), [Repó felépítése](architecture/repo-felepites.md), [Állapot és tárolás](architecture/allapot-es-tarolas.md), [Háttérfolyamatok](architecture/hatterfolyamatok.md), [UI és témák](architecture/ui-es-temak.md), [Biztonsági modell](architecture/biztonsag.md)
* **Neptun API:** [Áttekintés](api/README.md), [Hitelesítés](api/hitelesites.md), [Végpontok](api/vegpontok.md), [Adatsémák](api/semak.md), [Az API használata a kódban](api/kliens-hasznalata.md)
* **Munkafolyamat:** [Fejlesztői környezet](workflow/kornyezet.md), [Tesztelés](workflow/teszteles.md), [CI és kiadás](workflow/ci-es-kiadas.md), [Közreműködés](workflow/hozzajarulas.md), [Eszközök](workflow/eszkozok.md)
