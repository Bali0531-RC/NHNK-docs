# Stílus a NHNK dokumentációhoz

- Nyelv: magyar, tegező forma ("koppints", "válaszd ki"), ahogy az app és a README is.
- Természetes, emberi hang. Rövid mondatok. Semmi marketingszöveg, semmi "átfogó", "zökkenőmentes", "robosztus", "kulcsfontosságú", "fontos megjegyezni", "összességében".
- TILOS a gondolatjel (— és –) mondatközi írásjelként. Helyette pont, vessző, kettőspont vagy zárójel. Számtartományban kötőjel (2–3 helyett 2-3) se kell, írd "2-3" alakban.
- Ne kezdj minden bekezdést felsorolással, és ne legyen minden szakasz végén összefoglaló.
- Az UI-feliratokat pontosan úgy írd, ahogy az appban (lib/l10n/app_hu.arb), félkövérrel: **Beállítások**, **Téma**.
- Kódnevek, fájlok, osztályok `inline code`-ban. Fájlra hivatkozásnál a repóbeli útvonal: `lib/API/api_coms.dart`.
- GitBook-kompatibilis Markdown. Megengedett blokkok:
  - `{% hint style="info" %} ... {% endhint %}` (info, warning, danger, success)
  - `{% tabs %}{% tab title="..." %} ... {% endtab %}{% endtabs %}`
  - `{% stepper %}{% step %} ### Cím ... {% endstep %}{% endstepper %}`
  - táblázatok, kódblokkok nyelvvel (```dart, ```bash, ```json, ```http)
- Ne találj ki semmit. Ha valami nem derül ki a kódból, hagyd ki vagy jelöld `<!-- TODO: ellenőrizni -->` megjegyzéssel.
- Felhasználói adat, jelszó, token, valós név, valós Neptun-kód soha ne kerüljön bele. Példákban `ABC123`, `minta.hallgato`.
