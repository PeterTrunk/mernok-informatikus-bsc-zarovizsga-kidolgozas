# NETCOMP-2022-11 – Teljesítménynövelés, párhuzamosítás, elágazásjövendölés (lényegkivonat)

> Ismertesse a teljesítménynövelés lehetőségeit, az egyes lehetőségek korlátait, a mai tervezési elvekben megjelenő teljesítménynövelési módszereket (ciklusszám növelés, ciklushossz csökkentés, párhuzamosítás). Ismertesse az utasításszintű és processzorszintű párhuzamosítás jellemzőit. Ismertesse az elágazás jövendölés jelentőségét, a lehetséges stratégiákat.

## 1. A teljesítménynövelés lehetőségei

$$T_{\text{CPU}} = \text{IC} \times \text{CPI} \times t_{\text{ciklus}}, \qquad t_{\text{ciklus}} = 1/f$$

Gyorsítás: **kevesebb utasítás** (IC – optimalizáló fordító, összetettebb vagy SIMD-utasítások), **kevesebb ciklus utasításonként** (CPI – RISC, csővezeték, jóslás, gyorsítótár), **rövidebb ciklus** (nagyobb órajel). Nem strukturális módszerek: órajel, fordító; strukturálisak: RISC, párhuzamosítás.

**A tétel három módszere:**

- **Ciklusszám növelés:** másodpercenkénti ciklusok (órajel-frekvencia) növelése.
- **Ciklushossz csökkentés:** ugyanez időben (rövidebb kritikus út, mélyebb csővezeték); mellette a CPI csökkentése.
- **Párhuzamosítás:** több művelet átfedésben (utasítás- és processzorszinten).

## 2. A lehetőségek korlátai

| Irány | Korlát |
|---|---|
| **Órajel növelése** | **Teljesítményfal:** $P \approx C V^2 f$, a hő nem vezethető el (Dennard-skálázás vége ~2005); jelterjedési idő; **memóriafal** (a DRAM lassú, egy cache-hiány több száz ciklus). |
| **CPI csökkentése** | Egyszerűbb utasítások → hosszabb program; 1 alá csak párhuzamosítással. |
| **Utasításszintű párhuzamosság** | **ILP-fal:** függőségek, ugrások; ritkán ad 5–10-szeresnél többet, a hardver gyorsan bonyolódik. |
| **Processzorszintű párhuzamosság** | **Amdahl-törvény** (soros rész), kommunikáció, szinkronizáció, koherencia. |

**Mai tervezési elvek:** órajel helyett **több mag**; magonként szuperskaláris, sorrenden kívüli végrehajtás jó elágazásjóslással; SIMD-egységek (SSE, AVX, NEON); többszintű gyorsítótár; energiahatékonyság (DVFS, nagy és kis magok); célhardver (GPU, NPU). **RISC:** kevés, egyszerű, rögzített hosszú utasítás, csak LOAD/STORE ér memóriát, huzalozott vezérlés, könnyű csővezeték; a mai x86 is RISC-szerű µop-okra bont.

## 3. Utasításszintű párhuzamosság (ILP)

Egy processzoron belül az utasítások lépéseit átlapoljuk vagy több utasítást hajtunk végre egyszerre; a programozó nem látja.

**Csővezeték:** az utasítás fázisokra bomlik (beolvasás, dekódolás, operandusbeolvasás, végrehajtás, visszaírás), mindegyiket külön egység végzi, egyszerre más-más utasításon. Késleltetés: $n \cdot T$; áteresztés: ciklusonként egy kész utasítás.

$$S = \frac{n\,k}{n + k - 1} \xrightarrow{k \to \infty} n$$

**Veszélyek:** szerkezeti (közös egység → megkettőzés), adat (függő eredmény → továbbítás, buborék, átnevezés), vezérlési (ugrás → elágazásjóslás).

**Több csővezeték / szuperskaláris processzor:** egy ciklusban több utasítás kiadása több funkcionális egységre (ALU, LOAD, STORE, FP), ha az utasítások függetlenek. További eszközök: **sorrenden kívüli végrehajtás** (ROB a programsorrendű véglegesítéshez), **regiszterátnevezés**, **spekulatív végrehajtás**, VLIW (a fordító csomagol), SMT (Hyper-Threading).

## 4. Processzorszintű párhuzamosság

Több processzor dolgozik ugyanazon a feladaton (nagyobb gyorsulás, de a programozónak kell vele foglalkoznia). **Flynn-osztályok:** SISD, **SIMD**, MISD (gyakorlatilag nincs), **MIMD**.

| Típus | Jellemző |
|---|---|
| **Tömbprocesszor** (SIMD) | Sok egyforma feldolgozó egység, közös vezérlő, ugyanazt az utasítást hajtják végre a saját adatukon. |
| **Vektorprocesszor** (SIMD) | Vektorregiszterek + egy csővezetékes műveleti egység elemenként. Ma: SSE/AVX, GPU. |
| **Multiprocesszor** (MIMD) | **Közös memória**, szorosan csatolt, közös változókon kommunikál; cache-koherencia (MESI); UMA/SMP, NUMA. |
| **Multiszámítógép** (MIMD) | **Saját memória**, lazán csatolt, **üzenetküldés** (MPI); rács, fa, tórusz összeköttetés; klaszterek, szuperszámítógépek. |

**Amdahl törvénye:**

$$S(N) = \frac{1}{(1-p) + \dfrac{p}{N}} \;\xrightarrow{N\to\infty}\; \frac{1}{1-p}$$

90%-os párhuzamosíthatóságnál 16 processzor 6,4-szeres gyorsulást ad, végtelen sokkal sem több 10-nél.

| | Utasításszintű | Processzorszintű |
|---|---|---|
| Hol? | egy processzoron belül | több processzor között |
| Ki keresi? | hardver (vagy fordító) | programozó, fordító |
| Láthatóság | átlátszó | foglalkozni kell vele |
| Gyorsulás | jellemzően ≤ 5–10× | elvben a processzorszámmal arányos |
| Akadály | függőségek, ugrások | soros rész, kommunikáció |

## 5. Elágazásjövendölés

**Jelentősége:** kb. minden ötödik utasítás elágazás; a beolvasó egységnek már azelőtt kell tudnia, honnan olvasson, hogy a feltétel eldőlne. Téves irány esetén a csővezetéket ki kell üríteni (**büntetés**), ami mély csővezetéknél és széles kiadásnál nagyon drága. Pl. 20% elágazás, 20 ciklusos büntetés: jóslás nélkül CPI ≈ 5, 95%-os pontossággal 1,2.

**Lehetőségek:** várakozás, késleltetett ugrás, **jóslás + spekulatív végrehajtás** (a jósolt ágon dolgozik, téves jóslásnál eldobja az eredményeket – helyességi hiba nincs, csak időveszteség), predikáció.

**Statikus stratégiák** (fordítási időben):

- **BTFN:** visszafelé ugrás → „ugrik” (ciklus), előre → „nem ugrik”;
- jósló bit az utasításban (fordítói jelzés);
- **profilozás** (PGO).

**Dinamikus stratégiák** (hardveres előzménytábla, az utasítás címével indexelve):

- **1 bites:** a legutóbbi kimenetelt jósolja; ciklusnál kétszer téved;
- **2 bites telítődő számláló:** két ellenkező kimenetel kell az irányváltáshoz; ciklusnál egyszer téved;
- **célcímtár (BTB):** a legutóbbi célcímet is tárolja → már beolvasáskor tudja, hova ugorjon;
- **előzményregiszter (kétszintű, korrelált):** az utolsó *k* elágazás kimenetele a kulcs → mintákat is megtanul;
- mai jóslók: versengő, TAGE, perceptron.

```mermaid
flowchart LR
    S3(["11: erősen ugrik"]) -- "nem ugrott" --> S2(["10: gyengén ugrik"])
    S2 -- "ugrott" --> S3
    S2 -- "nem ugrott" --> S1(["01: gyengén nem ugrik"])
    S1 -- "ugrott" --> S2
    S1 -- "nem ugrott" --> S0(["00: erősen nem ugrik"])
    S0 -- "ugrott" --> S1
```

| Minta | Statikus „ugrik” | 1 bit | 2 bit | Előzményregiszterrel |
|---|---|---|---|---|
| 10 iterációs ciklus | 90% | 80% | 90% | ≈ 100% |
| Váltakozó | 50% | 0% | 50% | ≈ 100% |

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [NETCOMP-2022-11 – Teljesítménynövelés, párhuzamosítás és elágazásjövendölés](../../NETCOMP/NETCOMP-11/NETCOMP-2022-11_Teljesitmenynoveles_parhuzamositas_elagazasjovendoles.md)

- Futásidő-számpélda, a módszerek ábrája; nem strukturális és strukturális módszerek; a korlátok részletes indoklása (Pentium 4, 20 cm/ns), két lassabb mag fogyasztási számpéldája; RISC–CISC táblázat.
- Előolvasás, a csővezeték öt fázisa táblázatban és Gantt-diagramon, késleltetés/áteresztés számpélda, mélyebb csővezeték korlátai.
- Két csővezeték (Pentium U/V) feltételei, szuperskaláris ábra, CDC 6600, VLIW/EPIC, SMT.
- Flynn-táblázat és osztályozási ábra; tömb- és vektorprocesszor részletesen (ILLIAC IV, Cray-1); multiprocesszor és multiszámítógép táblázat; Amdahl-görbe, Gustafson.
- Elágazási büntetés CPI-táblázata; spekuláció részletei, Spectre; statikus és dinamikus jóslók részletesen, RAS, gshare; jóslási számpélda kezdőállapot-magyarázattal; gyakori tévedések; szóbeli próba.
