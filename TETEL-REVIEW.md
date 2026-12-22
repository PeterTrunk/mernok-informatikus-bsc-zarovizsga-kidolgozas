# Kidolgozás, független ellenőrzés és átadás

A [közös szabályok](AGENTS.md) mellett ezt a folyamatot használd. A [nyilvántartás](REVIEW-STATUS.md) egy sora egy hivatalos tételhez tartozik.

## 1. Feladat kijelölése

A tételkód alapján keresd ki a README kérdését, az aktuális közös fájlt és a korábbi bejegyzéseket. A három 2022-es tételsor forrása a `netcomp-2022-hu-221024020330.pdf`, a `spec-alk-2022-hu-221024020330.pdf` és a `system-2022-hu-221024020746.pdf`. Az adott tétel kódja a pontos helyazonosító.

- **Új kidolgozás vagy átdolgozás.** A szerző végigveszi az alkérdéseket, kitölti a hiányokat, ellenőrzi a forrásokat és saját példáit. Az önellenőrzés után a másik agentnek adja át a verziót.
- **Első független review.** Az ellenőrző a hivatalos kérdésekből önállóan készít rövid ellenőrzőlistát. Végigvizsgálja az egész közös jegyzetet és az állításokhoz tartozó releváns forrásrészeket. A szerző összefoglalója segít a tájékozódásban, a megállapításokat külön igazolni kell.
- **Visszaellenőrzés.** A szerző a dokumentált saját kiinduló változatához képest vizsgálja meg a független review javításait. Ha a másik fél csak részleges ellenőrzést végzett, a lefedetlen részek továbbra is nyitottak.
- **Későbbi módosítás.** A saját legutóbbi igazolt verziót és annak hatókörét használd. Ismeretlen előzménynél először teljes vizsgálat szükséges a teljes státuszhoz. A felhasználó kérhet célzott vizsgálatot is, ezt részlegesként rögzítsd.

## 2. Szakmai ellenőrzés

| Szempont | Mit vizsgálj? |
|---|---|
| Lefedettség | Melyik fejezet válaszol az egyes fő- és alkérdésekre? Hiányzik-e kért összehasonlítás, indoklás vagy példa? |
| Helyesség | Ellenőrizd a fogalmakat, feltételeket, képleteket és ábrákat. Számold újra a lényeges példákat. Kódnál külön jelezd, ha csak olvastad. |
| Forrásalátámasztás | Vesd össze a lényeges állításokat az adott tárgy anyagával. A jegyzetben vagy az átadásban legyen azonosítható a forráshely. A két modell egyetértése önmagában kevés. |
| Tanulhatóság | A felelet felépíthető a címsorokból? A definíció és a példa együtt megmagyarázza a működést? A képletek szóban is értelmezhetők? |

Javítsd az igazolt hibát és pótold a valódi hiányt. Vitánál írd le az eltérő állításokat, a forráshelyeket és a döntendő kérdést. A jelentést érintő rajz-, jelölés- vagy képletmódosítás szakmai változás. A tisztán tipográfiai eltéréshez elegendő a megjelenés és jelentésazonosság ellenőrzése.

## 3. Verzió és diff

A tételfájl Git-blobja a tartalom azonosítója. A táblázatban a teljes blobazonosítót rögzítsd, vagy egyértelműen feloldható commitot az adott fájl útvonalával. A Gitben még el nem tárolt blobhoz a hash önmagában kevés a későbbi diffhez. Az átadást a felhasználó commitja és pushja után a fogadó fél ellenőrzi.

Az alábbi példa a SPECALK 3 munkapéldányát, majd a HEAD-ben szereplő fájlt azonosítja. A parancsokat a repo gyökeréből futtasd.

```sh
git hash-object -- SPECALK/SPECALK-03/SPECALK-2022-3_Verziokezeles_Git_Flow_es_teszteles.md
git rev-parse HEAD:SPECALK/SPECALK-03/SPECALK-2022-3_Verziokezeles_Git_Flow_es_teszteles.md
```

- Két tárolt fájlverziónál használd a `git diff <régi-blob> <új-blob>` parancsot. Commitoknál `git diff <régi-commit> <új-commit> -- <tételfájl>`. A még helyi változásokhoz `git diff HEAD -- <tételfájl>`. A követetlen fájlokat külön nézd meg.
- Változatlan tartalom és követelmény esetén a korábbi hatókör érvényes. Új forrásból ismertté vált hibánál vizsgáld meg az érintett állítást.
- A diff mellett nézd meg a változtatás következményeit is, például a módosított képletet használó példát. A teljes anyag újbóli vizsgálatát indokold, például teljes jelölésváltással vagy a régi verzió hiányával.
- A puszta formai átvezetést jelöld FORMÁZÁS-ként, őrizd meg az előző szakmai alapot. Az ellenőrzési státusz csak a rögzített tartalomra vonatkozik. Eltérő blobnál a változást előbb minősíteni kell.

## 4. Állapot és átadás

Az aktuális fájlverzióhoz a mentett kimenet blobazonosítóját vagy a már létrejött commit azonosítóját írd. A fogadó fél hasonlítsa össze a ténylegesen átvett fájlt a rögzített kimenettel. Eltérés esetén a közben bekerült módosításokat is vegye figyelembe. Ha a két fél külön tételeken dolgozott, a nyilvántartásban mindkét fél sorait és átadásait őrizd meg.

Korábban lezárt tétel új szakmai változtatásakor az állapot ismét REVIEW-RA VÁR. A korábbi teljes vizsgálat és az azóta lezárt ellenőrzések alapján a másik agent inkrementális review-val is lezárhatja az új verziót, ha a teljes változást és következményeit ellenőrizte. Részleges ellenőrzésnél külön őrizd meg az utolsó teljesen lefedett verziót is, hogy a következő diff minden nyitott részt tartalmazzon.

A sorban a szerző és módosító mellett külön szerepel a két agent utolsó ellenőrzése. Formátuma `típus · vizsgált verzió · hatókör`. A szerkesztés előtti verziót írd a review mezőbe, az elkészült változatot az átadás kimenetéhez. Saját javítást ne jelölj függetlenül ellenőrzöttnek. Az előző igazolt alapot az átadási előzményben őrizd meg.

| Állapot | Mikor használd? |
|---|---|
| HIÁNYZIK | Csak helyőrző van. |
| KÉSZÜL | Folyamatban lévő, egyeztetett munka. Jelöld a felelőst. |
| NEM IGAZOLT | Van korábbi munka, a független vizsgálat hatóköre bizonytalan. |
| REVIEW-RA VÁR | A szerző átadta a verziót a másik agentnek. |
| RÉSZLEGES | Csak egyes részeket ellenőriztek vagy szükséges forrás hiányzik. Sorold fel, mi maradt ki. |
| VISSZAELLENŐRZÉS | A független vizsgálat érdemi javítást hozott, a szerző ellenőrzi a változásokat. |
| VITÁS | Emberi döntés szükséges. A második kör után fennmaradó szakmai ellentmondásokat itt zárd le döntésig. |
| ELLENŐRZÖTT | Teljes független vizsgálat történt, az érdemi javítások visszaellenőrzése is megvan, és nincs nyitott szakmai kérdés. |

Az első kör a független review, a második a visszaellenőrzés. Ha az első körben minden rendben volt, közvetlenül lezárható. Újabb érdemi eltérésnél a második kör után add át az érintett pontokat a felhasználóknak. Döntés után dokumentáld az eredményt és az alkalmazott verziót.

A táblázatot mindig frissítsd. Érdemi változás, korlátozott vizsgálat vagy vita esetén a nyilvántartás végére kerüljön rövid bejegyzés. Egy bejegyzés egy átadás. A korábbiakat hagyd visszakereshetően. Ha nincs módosítás és nincs nyitott kérdés, elég a kitöltött sor.

```md
### <tételkód> · <dátum> · <agent> → <következő fél>

- Szerző / módosító és ellenőrző – <nevek és szerepek>
- Vizsgálat – <teljes vagy inkrementális>, <hatókör, kimaradt részek>
- Verzió – <előző alap> → <vizsgált bemenet> → <elkészült kimenet>
- Megállapítás – <kategória>, <fejezet>, <mi változott és miért>
- Forrás – <pontos fájlnév>, <oldal, dia vagy fejezet>
- Nyitott kérdés és következő lépés – <konkrét teendő vagy nincs>
```

A használható kategóriák a HIBA, HIÁNY, PONTOSÍTÁS, TANULHATÓSÁG, FORMÁZÁS, VITÁS. A változás és az azt igazoló forrás legyen összepárosítható. A felhasználó ellenőrzi és publikálja a változtatásokat, majd jelzi a másik félnek, melyik tétel vehető át.
