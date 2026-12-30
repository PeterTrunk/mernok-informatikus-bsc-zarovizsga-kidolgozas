# NETCOMP-2022-7 – Memóriakezelés: foglalás, lapozás, szegmentálás (lényegkivonat)

> Ismertesse a statikus és dinamikus memóriafoglalási stratégiákat röviden. Ismertesse a lapozásos virtuális memóriakezelési stratégiákat, eljárásokat, problémákat és megoldásokat. Ismertesse a szegmentálásos virtuális memóriakezelést. Hasonlítsa őket össze.

## 1. Statikus és dinamikus memóriafoglalás (röviden)

**Statikus foglalás – rögzített partíciók:** a memóriát előre, rögzítetten *n* partícióra osztják (IBM MFT). Partíciónként külön vagy közös várakozási sor. Hátrány: **belső töredezettség** (a partíció ki nem használt része elvész), a partíciók száma korlátozza a folyamatok számát.

**Dinamikus foglalás – változó partíciók:** a folyamat pontosan annyit kap, amennyit kér (IBM MVT). Nincs belső töredezettség, de **külső töredezettség** lép fel (sok kis lyuk); ellenszer a **tömörítés** (drága). Nyilvántartás: bittérkép vagy láncolt lista.

**Elhelyezési algoritmusok** (melyik lyukba kerüljön a folyamat):

| Algoritmus | Választás |
|---|---|
| **First fit** | az első elég nagy lyuk – gyors, a gyakorlatban jó |
| **Next fit** | az első elég nagy az előző foglalás helyétől |
| **Best fit** | a legkisebb elég nagy – apró, használhatatlan maradékok |
| **Worst fit** | a legnagyobb – a mérések szerint rossz |
| **Quick fit** | külön lista a gyakori méretekhez – gyors, nehéz összevonás |

Kernelbeli megoldások: **buddy rendszer** (kettőhatvány blokkok felezése és összevonása a társsal; kicsi külső, nagyobb belső töredezettség) és **slab** (objektumtípusonkénti gyorsítótár azonos méretű objektumokhoz).

## 2. Lapozásos virtuális memória

**Virtuális memória:** a folyamat saját címteret lát, amely nagyobb lehet a fizikai memóriánál; csak a szükséges részek vannak bent. A **lokalitás elve** miatt működik.

**Eljárás:** a virtuális címteret azonos méretű **lapokra**, a fizikai memóriát **lapkeretekre** osztjuk (2 hatványa, tipikusan 4 KiB). Az **MMU** minden címet fordít: a virtuális cím = lapszám (*p*) + eltolás (*d*); a **laptábla** *p*-hez megadja az *f* keretszámot; fizikai cím = *f* · lapméret + *d*.

Példa: 4 KiB-os lapok, a 2. lap a 6. keretben → a 8196-os cím (*p* = 2, *d* = 4) fizikai címe 6 · 4096 + 4 = **24 580**.

**Laptábla-bejegyzés:** keretszám, **jelenlétbit**, védelmi bitek, **módosított (M)** bit, **hivatkozott (R)** bit, cache tiltása.

Tulajdonságok: nincs külső töredezettség, belső töredezettség az utolsó lapon (átl. fél lap); a programozó nem látja.

## 3. A lapozás problémái és megoldásai

| Probléma | Megoldás |
|---|---|
| **Lassú leképezés** (minden hivatkozásnál kell) | **TLB:** kis asszociatív gyorsítótár a legutóbbi fordításokhoz. Találatkor azonnali keret; hiánykor laptábla-bejárás (hardver vagy szoftver). |
| **Nagy laptábla** (32 bit, 4 KiB → 2²⁰ bejegyzés, 4 MiB/folyamat) | **Többszintű laptábla** (csak a használt részekhez van alsó szintű tábla; pl. 10 + 10 + 12 bit), **invertált laptábla** (keretenként egy bejegyzés, hasítással keresve). |
| **A lap nincs bent** | **Laphiba → igény szerinti lapozás:** az OS ellenőrzi a címet, keretet keres (vagy áldozatot választ, módosítottat visszaír), beolvassa a lapot, frissíti a laptáblát, és **újraindítja** az utasítást. |
| **Melyik lapot dobjuk ki?** | **Lapcserélő algoritmusok** (lent). |
| **Vergődés** (thrashing): túl sok folyamat, túl kevés keret → folyamatos laphiba, a CPU-kihasználtság leesik | **Munkahalmaz-modell** (csak annyi folyamat aktív, amennyinek a munkahalmaza elfér), **PFF** (laphiba-gyakoriság szerint több/kevesebb keret), egyes folyamatok kicserélése. |

Effektív elérési idő TLB-vel (100 ns memória, *h* találati arány, *k* szint):

$$T_{\text{eff}} = h \cdot 100 + (1-h) \cdot (k+1) \cdot 100 \text{ ns}$$

Pl. *h* = 98%, *k* = 1 → 102 ns. Egy laphiba (≈ 8 ms) nagyságrendekkel drágább, ezért a laphiba-arányt nagyon alacsonyan kell tartani.

**Lapcserélő algoritmusok:**

| Algoritmus | Melyik lapot dobja ki? | Megjegyzés |
|---|---|---|
| **Optimális (OPT)** | amelyikre a legkésőbb lesz szükség | Nem valósítható meg, csak mérce. |
| **NRU** | R és M bit szerinti legalacsonyabb osztályból | Egyszerű. |
| **FIFO** | a legrégebben betöltöttet | Egyszerű; **Bélády-anomália** (több keret → több laphiba is lehet). |
| **Második esély / óra** | FIFO, de R = 1 esetén R-t nullázza és továbblép | Hatékony, elterjedt. |
| **LRU** | a legrégebben használtat | Jó közelítése az OPT-nak, pontosan drága. |
| **NFU, öregítés** | a legkisebb használati számlálójút | Az LRU szoftveres közelítése. |
| **Munkahalmaz, WSClock** | ami nincs a munkahalmazban | Hatékony, elterjedt. |

Példa (7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2, 1, 2, 0, 1, 7, 0, 1; 3 keret): OPT 9, LRU 12, óra 14, FIFO 15 laphiba.

További technikák: copy-on-write, megosztott lapok, lapok rögzítése (DMA), előtöltés, lokális/globális lapcsere, lapméret-választás.

## 4. Szegmentálásos virtuális memória

A program logikai részei (kód, adat, kupac, verem) **külön, változó méretű szegmensek**, mindegyik saját 0-tól induló címtérrel. A logikai cím kétdimenziós: **(s, d)** – szegmensszám és eltolás. A programozó / fordító látja.

**Címfordítás:** a **szegmenstábla** bejegyzése: **bázis**, **határ** (hossz), védelmi bitek, jelenlétbit. Ha *d* < határ és az elérés megengedett: fizikai cím = **bázis + d**, különben csapda.

Példa: 2. szegmens bázisa 4300, határa 400 → (2, 53) = **4353**; 0. szegmens határa 1000 → (0, 1222) **csapda**.

**Előny:** növekvő adatszerkezetek, logikai egységenkénti védelem, könnyű megosztás, egyszerűbb szerkesztés. **Probléma:** külső töredezettség, a szegmensnek egészben kell bent lennie. **Kombináció:** szegmentálás lapozással (MULTICS, x86: szegmens → lineáris cím → lapozás → fizikai cím).

## 5. Összehasonlítás

| Szempont | Lapozás | Szegmentálás |
|---|---|---|
| Egység | Rögzített méretű lap | Változó méretű logikai szegmens |
| Láthatóság | A programozó nem látja | A programozó látja |
| Címtér | Egy lineáris | Sok (kétdimenziós cím) |
| Címfordítás | Lapszám → keret, az eltolás mögé írva | Bázis + eltolás, határellenőrzéssel |
| Tábla | Nagy laptábla (többszintű) + TLB | Kicsi szegmenstábla |
| Töredezettség | Belső | Külső |
| Növekvő adatok | Nehezebb | Könnyű |
| Védelem, megosztás | Laponként | Logikai egységenként, természetes |
| Kidobás, lemez-I/O | Egyszerű (egyforma lapok) | Nehezebb (eltérő méretek) |

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [NETCOMP-2022-7 – Memóriakezelés: foglalási stratégiák, lapozás és szegmentálás](../../NETCOMP/NETCOMP-07/NETCOMP-2022-7_Memoriakezeles_lapozas_szegmentalas.md)

- A memóriakezelő feladatai, relokáció, védelem, címkötés, bázis- és határregiszter ábrával; módszerek osztályozási ábrája.
- Monoprogramozás; rögzített partíciók sorstratégiái; külső töredezettség számpéldája, csere; bittérkép vs. láncolt lista; elhelyezési algoritmusok számpéldája (10, 4, 20 … KB); buddy rendszer lépésenkénti táblázattal és ábrával; slab részletesen; töredezettség-összefoglaló.
- Címfordítás bináris táblázattal, laptábla-bejegyzés részletei, TLB-folyamatábra és effektív idő táblázata, többszintű tábla (0x00403004 felbontása, x86-64 4/5 szint), invertált tábla.
- Laphiba-kezelés szekvenciadiagramon, laphiba költségének számpéldája, COW, tisztító démon.
- LRU bitmátrix-példa, 20 lépéses FIFO/OPT/LRU/óra táblázat, óra-folyamatábra, Bélády-anomália táblázata, veremalgoritmusok.
- Munkahalmaz, vergődési görbe, PFF, lokális/globális csere, keretkiosztás, lapméret-képlet (p = √(2se)), tömbbejárás és laphibák (16 384 vs. 128).
- Szegmentálás folyamatábrája, x86 szegmentálás + lapozás ábrája, x86-64; teljes összehasonlító táblázat; gyakori tévedések; szóbeli próba.
