# Közös szabályok a záróvizsga-tételekhez

Codex és Claude Code ugyanazt a szakmai mércét alkalmazza. A cél pontos, önállóan elmondható felelet a mérnökinformatikus BSc záróvizsgán. A munkát az érintett tételekre korlátozd.

## Indulás és Git

- Csak a felhasználó által kijelölt tételen és a kért hatókörben dolgozz. A nyilvántartásban szereplő teendő vagy egy új push önmagában nem indít review-t.
- Olvasd el a [protokoll](TETEL-REVIEW.md) feladathoz tartozó részét és az adott tétel sorát, utolsó átadását a [nyilvántartásban](REVIEW-STATUS.md).
- A közös ág a `main`. Ellenőrizd a `git status -sb`, a helyi HEAD és a távoli main állapotát. Új push jelzésekor kézzel frissítsd a távoli ágra vonatkozó információt. Offline munka esetén közöld, melyik helyi verzióból indultál.
- Tiszta, csak lemaradt main esetén használható a `git merge --ff-only origin/main`. Eltérő történetnél, helyi módosításnál vagy párhuzamos szerkesztésnél előbb hasonlítsd össze az érintett fájlokat. Ütközéskor őrizd meg mindkét fél munkáját, egyeztess a kérdéses részről. Ne végezz kényszerített felülírást.
- Egy tételen lehetőleg egyszerre egy fél dolgozzon. Átadás előtt ellenőrizd újra a távoli állapotot és a saját diffet.
- A kidolgozás és a független review külön commitba való. A megfelelő nyilvántartási sor az adott változással együtt mehet. Commit és push csak a felhasználó kifejezett utasítására történhet.
- Kizárólag ebben a repóban, ha Codex érdemben közreműködött a commitolt változtatásban, a Codex által készített commitüzenet végére egy üres sor után egyszer kerüljön a `Co-authored-by: Codex <codex@openai.com>` sor. A puszta átnézést a review-nyilvántartásban rögzítsd. A társszerzőség önmagában nem igazol szakmai ellenőrzést.

## Szerkesztési alap és források

1. A [README](README.md) tételsorából azonosítsd a fő- és alkérdéseket. Eltérés esetén a hivatalos tételsor szövege dönt a lefedettségről.
2. A közös repó aktuális tétel-MD-jéből indulj ki. Az örökölt Word- és PDF-kidolgozásokból keress érthetőbb magyarázatot, hiányzó részt és példát. Használd a Drive-on elérhető egyetemi tananyagokat, előadásokat és órai jegyzeteket is, ahol szükségesek vagy segítik a megértést. Az örökölt kidolgozásokból átvett szakmai állításokat ellenőrizd a tárgy tananyagai alapján. Ha elakadnál a hozzáféréssel, kérhetsz segítséget a felhasználótól.
3. Ellenőrizd az állításokat az adott tárgy hiteles egyetemi előadásaiban, jegyzeteiben, tankönyveiben. Ellentmondáskor ezek az elsődlegesek. Technológiai részlethez használj megfelelő verziójú hivatalos dokumentációt. Indokold, ha az oktatott állítás elavult vagy hibás.
4. A privát forrásokat saját, engedélyezett hozzáféréssel, kizárólag olvasásra használd. A mappák szerkezete eltérhet. Azonosító a **pontos fájlnév**, mellette oldal, dia vagy fejezet. Azonos fájlnévnél add meg a tárgyat, kiadást vagy tételkódot is. A repóba ne kerüljön Drive-link, Drive-azonosító, helyi útvonal, hozzáférési adat vagy forrásfájl. A megosztást ne módosítsd.
5. Csak ténylegesen ellenőrzött forrást idézz. A hiányzó vagy olvashatatlan részt jelöld az átadásban. A kézírás elsődleges feldolgozója Codex (Astra). A biztosan olvasható magyarázatokat, ábrákat, példákat és képleteket ellenőrzés után építse be. A bizonytalan olvasatot ne találja ki.

## A jegyzet formája

- Tartsd meg a kategóriákat, a kétjegyű mappaszámot és a meglévő fájlneveket. Új tétel mintája `SYSTEM/SYSTEM-05/SYSTEM-2022-5_Rovid_cim.md`. A kész jegyzetre mutasson a fő README megfelelő sora, frissítsd a darabszámot és váltsd ki az üres tétel helyőrzőjét.
- A közös gyűjteménybe Markdown kerül. Használj relatív belső linkeket, GitHubon olvasható képleteket és indokolt esetben Markdownba ágyazott ábrát. Őrizd meg a jól működő fejezeteket és az oktatási terminológiát.
- **Képletek a GitHubon.** Kerüld a GitHub által elutasított LaTeX-makrókat, például az `\operatorname` parancsot. Használj azonos jelentésű, előre definiált jelölést. Ha `s = σ + jω`, akkor a valós részre vonatkozó feltételt így írhatod: `$\sigma > 0$`. Commit előtt ellenőrizd a teljes érintett tételt. Push után nézd meg a módosított képleteket a GitHub Markdown-előnézetében is. Ha csak helyben tudtad ellenőrizni a megjelenést, jelezd az átadáskor.
- Adj pontos definíciókat, a nehéz működést magyarázd el lépésekben, majd mutass alkalmazást. A kiegészítő anyagot külön jelöld. Kerüld a pusztán stilisztikai újraírást.
- **NETCOMP** esetén vezesd végig a folyamatot vagy algoritmust, és azonos szempontok szerint hasonlítsd össze a megoldásokat.
- **SPECALK** esetén kösd össze az általános elvet, a gyakorlati megvalósítást és a példa korlátait.
- **SYSTEM** esetén magyarázd meg a képletek célját, jelöléseit, feltételeit és eredményét. Ellenőrizd a levezetést, a paraméterek hatását, az ábra tengelyeit és a határeseteket.
