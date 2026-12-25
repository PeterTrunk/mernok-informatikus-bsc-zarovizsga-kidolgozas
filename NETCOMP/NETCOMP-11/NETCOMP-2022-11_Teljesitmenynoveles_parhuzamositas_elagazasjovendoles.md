# NETCOMP-2022-11 – Teljesítménynövelés, párhuzamosítás és elágazásjövendölés

> Ismertesse a teljesítménynövelés lehetőségeit, az egyes lehetőségek korlátait, a mai tervezési elvekben megjelenő teljesítménynövelési módszereket (ciklusszám növelés, ciklushossz csökkentés, párhuzamosítás). Ismertesse az utasításszintű és processzorszintű párhuzamosítás jellemzőit. Ismertesse az elágazás jövendölés jelentőségét, a lehetséges stratégiákat.

**A felelet váza:**

1. a teljesítmény egyenlete: utasításszám × CPI × ciklusidő;
2. a három irány, és mindegyik korlátja:
   - órajel (ciklusidő) – hő- és energiafal,
   - ciklusszám (CPI, úthossz) – RISC, egyszerűbb utasítások,
   - párhuzamosítás;
3. **utasításszintű párhuzamosság:** csővezeték és veszélyei, szuperskaláris, sorrenden kívüli végrehajtás;
4. **processzorszintű párhuzamosság:** Flynn-osztályok, tömb- és vektorprocesszor, multiprocesszor, multiszámítógép, Amdahl-törvény;
5. **elágazásjövendölés:**
   - miért kell,
   - statikus és dinamikus stratégiák (1 és 2 bit, célcímtár, előzményregiszter),
   - spekulatív végrehajtás.

## 1. Mitől gyors egy processzor? A teljesítmény egyenlete

Egy program futásideje:

$$T_{\text{CPU}} = \underbrace{\text{IC}}_{\text{utasításszám}} \times \underbrace{\text{CPI}}_{\text{ciklus / utasítás}} \times \underbrace{t_{\text{ciklus}}}_{= 1/f}$$

Gyorsítani tehát háromféleképpen lehet: **kevesebb utasítás**, **utasításonként kevesebb ciklus**, vagy **rövidebb ciklus** (nagyobb órajel). A párhuzamosítás a CPI-t viszi 1 alá: több utasítás fut egy ciklus alatt (IPC = 1/CPI > 1), vagy több processzor dolgozik egyszerre.

**Számpélda:** 10⁹ utasítás, CPI = 2, f = 2 GHz → T = 1 s.

| Változtatás | Új futásidő |
|---|---|
| órajel 3 GHz-re (rövidebb ciklus) | 0,67 s |
| CPI 1,2-re (például jobb csővezeték, kevesebb leállás) | 0,6 s |
| 20%-kal kevesebb utasítás (jobb fordító) | 0,8 s |

```mermaid
flowchart LR
    T["Futásidő = IC × CPI × t_ciklus"] --> IC["IC: utasításszám"]
    T --> CPI["CPI: ciklus / utasítás"]
    T --> TC["t_ciklus = 1/f"]
    IC --> IC1["optimalizáló fordító<br/>összetettebb utasítások (CISC)<br/>SIMD: egy utasítás, sok adat"]
    CPI --> C1["rövidebb úthossz (RISC)<br/>csővezeték, szuperskaláris<br/>elágazásjövendölés, gyorsítótár"]
    TC --> T1["gyorsabb tranzisztorok (csíkszélesség)<br/>rövidebb kritikus út, mélyebb csővezeték"]
    C1 -.-> PAR["Párhuzamosítás:<br/>utasítás- és processzorszinten"]
```

**A tételben szereplő három módszer értelmezése** (Tanenbaum, 4.4: Tervezés a teljesítmény érdekében):

- **„Ciklusszám növelés”** alatt itt a másodpercenkénti ciklusok számának, azaz az órajel-frekvenciának (*f*) a növelését értjük. Azonos IC és CPI mellett a nagyobb frekvencia rövidebb futást jelent.
- **„Ciklushossz csökkentés”** időben mérve ugyanez, hiszen $T_{ciklus}=1/f$. A kritikus jelút rövidítése gyorsabb órajelet enged. **Külön lehetőség a CPI csökkentése**, például a várakozási ciklusok megszüntetésével. A fenti program 4 GHz-en 2-es CPI-vel és 2 GHz-en 1-es CPI-vel is 0,5 s alatt végez. Az első esetben rövidebb egy ciklus, a másodikban kevesebb ciklus kell.
- **„Párhuzamosítás”** esetén több művelet átfedésben halad. Egy magon csökkenhet az átlagos CPI, több magon pedig a feladat megosztható. Ugyanazt a nyereséget csak egyszer számoljuk el.

### 1.1 Nem strukturális és strukturális módszerek

- **Nem strukturális** (az architektúra változatlan):
  - **órajel-frekvencia növelése** a gyártástechnológia javításával,
  - az **utasítások számának csökkentése**, például optimalizáló fordítóval.
- **Strukturális** (a felépítés változik):
  - a **ciklusszám csökkentése** RISC-elvekkel,
  - **párhuzamosítás** utasításszinten (több utasítás kiadása ciklusonként) vagy processzorszinten (több processzor).
- A **megvalósítás javítása** a régi programokat is gyorsítja. Az **architektúra bővítése** (új utasítások, például SIMD) csak újrafordított vagy átírt programoknál hoz nyereséget.

### 1.2 A korlátok

| Irány | Korlát | Miért? |
|---|---|---|
| **Órajel növelése** | **teljesítményfal** (*power wall*), hőelvezetés | A dinamikus fogyasztás P ≈ C·V²·f. A nagyobb frekvenciához gyakran nagyobb feszültség is kell. 20%-kal több órajel 10%-kal több feszültséggel ≈ 45%-kal több hő. A Dennard-skálázás (kisebb tranzisztor = kisebb feszültség) 2005 körül megállt. A Pentium 4 3,8 GHz-nél megrekedt, a 4 GHz-es változatot törölték. |
| | jelterjedés | A jel rézben és üvegszálban kb. 20 cm/ns-mal terjed. Néhány GHz-nél egy ciklus alatt csak centiméterek tehetők meg a lapkán. |
| | memóriafal | A CPU sokkal gyorsabban nőtt, mint a DRAM. Egy gyorsítótár-hiány több száz ciklusba kerül, ilyenkor a magasabb órajel semmit sem ér. |
| **Ciklusszám (CPI) csökkentése** | összetettség, függőségek | A gyors, egyszerű utasítások hosszabb programot adnak (RISC: több utasítás). A CPI-t 1 alá csak párhuzamosítással lehet vinni. |
| **Utasításszintű párhuzamosság** | **ILP-fal** | A programokban kevés a független utasítás: függőségek, ugrások. 4–8 utasítás kiadása felett alig van nyereség, a hardver viszont négyzetesen bonyolódik. Tanenbaum szerint a csővezeték és a szuperskaláris működés együtt **ritkán ad 5–10-szeresnél** nagyobb gyorsulást. |
| **Processzorszintű párhuzamosság** | **Amdahl-törvény**, kommunikáció | A soros rész korlátozza a gyorsulást (lásd 3.4). A szinkronizáció, a gyorsítótár-koherencia és a memória-sávszélesség is fogy. Sok szoftver nehezen párhuzamosítható. |

**Mai tervezési elvek:**

- az órajel helyett **több mag** (2005 körül fordulat: „a szabad ebéd vége”),
- magonként **szuperskaláris, sorrenden kívüli** végrehajtás nagyon jó elágazásjóslással,
- **SIMD-egységek** (SSE, AVX, NEON),
- **többszintű gyorsítótár**,
- **energiahatékonyság:** dinamikus feszültség- és frekvenciaszabályozás, nagy és kis magok (big.LITTLE, P- és E-magok),
- **célhardverek:** GPU, NPU, kódolók.

**Számpélda, miért jobb két lassabb mag?** Egy mag 20%-kal gyorsabb órajellel (és 10%-kal nagyobb feszültséggel) 1,2-szeres teljesítményt ad 1,45-szörös fogyasztással. Két mag 85%-os órajellel és feszültséggel elvben 1,7-szeres teljesítményt ad, csak 1,23-szoros fogyasztással. Ehhez persze párhuzamosítható feladat kell.

### 1.3 RISC és CISC röviden

| | **CISC** | **RISC** |
|---|---|---|
| Utasításkészlet | sok (200–300), összetett utasítás, sokféle címzési mód | kevés, egyszerű utasítás, kevés címzési mód |
| Utasításhossz | változó | **rögzített** (gyors, egyszerű dekódolás) |
| Memóriaelérés | szinte bármely utasítás | **csak LOAD és STORE** |
| Vezérlés | hagyományosan **mikroprogramozott** (értelmező) | **huzalozott**, cél az 1 utasítás / ciklus |
| Regiszterek | kevés | sok általános célú |
| Program | rövidebb | hosszabb, de gyorsabb |
| Csővezeték | nehezebb (változó hossz) | könnyű (egyforma utasítások) |
| Példa | Intel 386/486, Pentium, x86 | MIPS, SPARC, ARM, RISC-V |

**A RISC alapötlete:** a statisztikák szerint az **egyszerű utasítások a gyakoriak**, ezért azokra kell optimalizálni a processzort. A ritka, összetett feladatot több egyszerű utasítás oldja meg.

**Ma a kettő összefonódik.** A modern x86 (CISC) a bonyolult utasításokat a dekódolóban egyszerű, RISC-szerű **mikroműveletekre** (µop) bontja, és azokat egy szuperskaláris, sorrenden kívül végrehajtó RISC-magon futtatja. A ritka, bonyolult utasítások mikroprogramból jönnek.

## 2. Utasításszintű párhuzamosság (ILP)

Az egyes utasítások végrehajtási lépéseit **átlapoljuk**, vagy több utasítást **egyszerre** hajtunk végre egyetlen processzoron belül. A programozó számára ez (többnyire) láthatatlan.

### 2.1 Előolvasás és csővezeték

- A végrehajtás egyik szűk keresztmetszete az **utasítások beolvasása** a memóriából. Az **előolvasási puffer** (*prefetch buffer*) előre beolvassa a következő utasításokat. Így a végrehajtás két részre esik: beolvasás és tényleges végrehajtás.
- A **csővezeték** (*pipeline*) ezt viszi tovább: az utasítást **több fázisra** bontja. Minden fázist külön hardveregység végez, és ezek **egyszerre dolgoznak**, minden fázis egy másik utasításon.

Az öt fázis:

| | Fázis | Feladat |
|---|---|---|
| S1 | **Utasításbeolvasás** (IF) | az utasítás beolvasása a memóriából egy pufferbe |
| S2 | **Dekódolás** (ID) | az utasítás típusának és operandusainak meghatározása |
| S3 | **Operandusbeolvasás** | az operandusok előkeresése regiszterből vagy memóriából |
| S4 | **Végrehajtás** (EX) | a művelet elvégzése (ALU) |
| S5 | **Visszaírás** (WB) | az eredmény beírása a célregiszterbe |

```mermaid
---
config:
  gantt:
    displayMode: compact
---
gantt
    title 5 fázisú csővezeték: 5 utasítás 9 órajel alatt (soros végrehajtással 25 kellene)
    dateFormat ss
    axisFormat %S
    section 1. utasítás
    S1 :a1, 00, 01
    S2 :a2, 01, 02
    S3 :a3, 02, 03
    S4 :a4, 03, 04
    S5 :a5, 04, 05
    section 2. utasítás
    S1 :b1, 01, 02
    S2 :b2, 02, 03
    S3 :b3, 03, 04
    S4 :b4, 04, 05
    S5 :b5, 05, 06
    section 3. utasítás
    S1 :c1, 02, 03
    S2 :c2, 03, 04
    S3 :c3, 04, 05
    S4 :c4, 05, 06
    S5 :c5, 06, 07
    section 4. utasítás
    S1 :d1, 03, 04
    S2 :d2, 04, 05
    S3 :d3, 05, 06
    S4 :d4, 06, 07
    S5 :d5, 07, 08
    section 5. utasítás
    S1 :e1, 04, 05
    S2 :e2, 05, 06
    S3 :e3, 06, 07
    S4 :e4, 07, 08
    S5 :e5, 08, 09
```

**Késleltetés kontra áteresztőképesség** (*latency* és *throughput*):

- Ha az órajel periódusideje *T* ns, és a csővezeték *n* fázisú, akkor egy utasítás **késleltetése** n·T, mert mind az *n* fázison végigmegy.
- Ideális, egyes kiadású, megakadásmentes csővezetékben a feltöltés után, **minden ciklusban kilép egy kész utasítás**, így az áteresztőképesség 1/T utasítás/ns.
- Példa: T = 2 ns, n = 5 esetén a késleltetés 10 ns, az áteresztés 500 MIPS.
- *k* utasítás ideje *n* fázison: (n + k − 1)·T, a soros n·k·T helyett. A gyorsulás:

$$S = \frac{n\,k}{n + k - 1} \xrightarrow{k \to \infty} n.$$

  n = 5 esetén 5 utasításnál 2,78, 100-nál 4,81, 1000-nél 4,98. A gyorsulás tehát **legfeljebb a fázisok száma**.

**Mélyebb csővezeték:** több, rövidebb fázis, így rövidebb ciklus és magasabb órajel. A Pentium 4 kb. 20–31 fázisú volt. **Korlátja:**

- a fázisregiszterek többletideje,
- és a **veszélyeknél** (különösen az elágazásoknál) egyre több munka vész el.

### 2.2 A csővezeték veszélyei (*hazards*)

| Veszély | Oka | Megoldás |
|---|---|---|
| **Szerkezeti** | Két fázisnak egyszerre ugyanaz az egység kellene (például egy memóriaport). | erőforrás megkettőzése (külön utasítás- és adatgyorsítótár), várakozás |
| **Adat** | Egy utasításnak egy még el nem készült eredmény kell (RAW: olvasás írás után). Sorrenden kívüli végrehajtásnál WAR és WAW is. | **eredménytovábbítás** (*forwarding*), **várakozás** (buborék), utasítás-átrendezés a fordítóban, **regiszterátnevezés** |
| **Vezérlési** | Ugrásnál nem tudni, honnan kell a következő utasítást beolvasni. | **elágazásjövendölés**, spekulatív végrehajtás, késleltetett ugrás, predikáció (lásd 4. fejezet) |

### 2.3 Több csővezeték és szuperskaláris processzor

**Két csővezeték** (Intel Pentium: U és V csővezeték):

- egy közös beolvasó egység két utasítást olvas be egyszerre, és két, saját ALU-val rendelkező csővezetékbe teszi őket;
- **feltétel:**
  - a két utasítás **nem használhatja ugyanazt az erőforrást** (például regisztert),
  - és **egyik sem használhatja a másik eredményét**;
- ezt vagy a **fordító** garantálja, vagy **kiegészítő hardver** ellenőrzi futás közben;
- ha a pár nem kompatibilis, csak az egyik indul.

Négy csővezeték még elképzelhető, de túl sok hardvert kell megkettőzni.

**Szuperskaláris processzor:**

- a beolvasás és dekódolás több végrehajtóegységet is kiszolgálhat, egy magon belül több csővezeték működhet,
- a processzor **egy ciklusban több utasítást** ad ki (*issue*),
- ősének a CDC 6600 tekinthető (1964): 100 ns-onként adott ki egy utasítást 10 funkcionális egység valamelyikének.
- **Feltétel** a megfelelő kiadási szélesség, elegendő független, kész utasítás és szabad végrehajtóegység. Például két független összeadás két ALU-n azonos ciklusban indulhat. Ha a második az első eredményét használja, várnia kell. A kiadás szélessége különbözik egy művelet késleltetésétől.

```mermaid
flowchart LR
    S1["S1<br/>utasítás-<br/>beolvasás"] --> S2["S2<br/>dekódolás"] --> S3["S3<br/>operandusok,<br/>kiadás (issue)"]
    S3 --> A1["ALU"]
    S3 --> A2["ALU"]
    S3 --> LD["LOAD"]
    S3 --> ST["STORE"]
    S3 --> FP["Lebegőpontos<br/>egység"]
    A1 --> S5["S5<br/>visszaírás"]
    A2 --> S5
    LD --> S5
    ST --> S5
    FP --> S5
    subgraph S4["S4: több funkcionális egység"]
        A1
        A2
        LD
        ST
        FP
    end
```

**Mai szuperskaláris magok további eszközei:**

- **Sorrenden kívüli végrehajtás** (*out-of-order*): az utasítás akkor fut, amikor az operandusai készen állnak, nem a programsorrendben. Egy átrendező puffer (ROB) gondoskodik róla, hogy az eredmények **programsorrendben** véglegesüljenek, és a megszakítások pontosak maradjanak.
- **Regiszterátnevezés:** a WAR és WAW „ál-függőségeket” sok fizikai regiszterrel szünteti meg.
- **Spekulatív végrehajtás:** a jósolt ágon előre dolgozik (lásd 4. fejezet).
- **Szuperskalár szélesség.** Egy négyes kiadású mag legfeljebb négy műveletet indít ciklusonként. Függőségek vagy erőforráshiány miatt az átlag ennél kisebb lehet.
- **Összevetés másik megoldással – VLIW/EPIC** (Itanium): a párhuzamosságot nem a hardver keresi, hanem a **fordító** csomagolja hosszú utasításszavakba. A hardver egyszerűbb, de a fordító nem lát a futási időbe (például a gyorsítótár-hiányokba).
- **Többszálú végrehajtás egy magon** (SMT, Hyper-Threading): ha az egyik szál vár (például memóriára), a másik szál utasításai töltik ki a funkcionális egységeket. Ez átmenet az utasítás- és a processzorszintű párhuzamosság között.

## 3. Processzorszintű párhuzamosság

Az utasításszintű párhuzamosság kb. 5–10-szeres gyorsulást ad. **Ennél nagyobb (50–100-szoros vagy több) gyorsuláshoz több processzor kell**, amelyek egyszerre dolgoznak ugyanazon a feladaton.

### 3.1 Flynn-féle osztályozás

| | Egy adatfolyam (SD) | Több adatfolyam (MD) |
|---|---|---|
| **Egy utasításfolyam** (SI) | **SISD:** hagyományos egyprocesszoros gép | **SIMD:** tömbprocesszor, vektorprocesszor, SSE/AVX, GPU |
| **Több utasításfolyam** (MI) | **MISD:** gyakorlatilag nincs (esetleg hibatűrő, redundáns rendszerek) | **MIMD:** multiprocesszor, többmagos CPU, multiszámítógép, klaszter |

```mermaid
flowchart TB
    P["Processzorszintű<br/>párhuzamosság"] --> SIMD["SIMD: ugyanaz az utasítás<br/>sok adaton"]
    P --> MIMD["MIMD: független processzorok"]
    SIMD --> ARR["Tömbprocesszor<br/>sok egyforma feldolgozó egység,<br/>közös vezérlő"]
    SIMD --> VEC["Vektorprocesszor<br/>vektorregiszterek +<br/>csővezetékes műveleti egység"]
    MIMD --> MP["Multiprocesszor<br/>KÖZÖS memória,<br/>szorosan csatolt"]
    MIMD --> MC["Multiszámítógép<br/>SAJÁT memória, üzenetküldés,<br/>lazán csatolt"]
    MP --> UMA["UMA / SMP<br/>(egyforma elérés)"]
    MP --> NUMA["NUMA<br/>(közeli memória gyorsabb)"]
    MC --> CL["Klaszter, szuperszámítógép<br/>(rács-, fa-, gyűrű-összeköttetés)"]
```

### 3.2 Adatszintű párhuzamosság: tömb- és vektorprocesszor

- **Tömbprocesszor** (*array processor*, SIMD; például ILLIAC IV):
  - **nagyszámú egyforma** feldolgozó egységből áll, mindegyiknek saját kis memóriája van,
  - egy **közös vezérlőegység** olvassa be az utasítást, és **mindegyik egységnek ugyanazt** küldi, a saját adatán végrehajtva,
  - a feldolgozó egységek **nem függetlenek**,
  - ott hatékony, ahol ugyanazt a műveletet kell egy tömb minden elemén elvégezni: kép- és jelfeldolgozás, mátrixműveletek.
- **Vektorprocesszor** (például Cray-1):
  - a programozó szemszögéből hasonló, de **nem** vektorhossznyi összeadót tartalmaz,
  - **vektorregiszterek** vannak: egy vektorregiszter több hagyományos regiszterből áll, és ezeket egy betöltés sorosan, gyorsan tölti fel,
  - a műveletet **egyetlen, csővezetékes** műveleti egység végzi elemenként, csővezeték-sebességgel,
  - az eredmény újabb vektorregiszterbe kerül, vagy közvetlenül a következő vektorművelet bemenete lesz.
- **Mai utódaik:**
  - a CPU-k **SIMD-utasításai** (SSE, AVX-512, ARM NEON/SVE): egy utasítás például 8 vagy 16 számot ad össze egyszerre,
  - a **GPU**-k több ezer egyszerű magja (SIMT-modell: grafika, gépi tanulás).

### 3.3 Multiprocesszor és multiszámítógép

| | **Multiprocesszor** | **Multiszámítógép** |
|---|---|---|
| Memória | **közös** (osztott) memória, minden CPU minden címet elér | minden gépnek **saját** memóriája, közös nincs |
| Kommunikáció | közös változókon (load/store), szinkronizációval | **üzenetküldéssel** (send/receive, MPI) |
| Csatolás | **szorosan csatolt** | **lazán csatolt** |
| Összeköttetés | egy közös sín, ami gyorsan szűk keresztmetszet lesz; ezért **saját gyorsítótár vagy lokális memória** processzoronként, illetve kapcsolóhálózat | rács (2D/3D), fa, gyűrű, tórusz, hiperkocka. **Mindenkit mindenkivel** összekötni nem érdemes. |
| Méret | a koherencia és a memória-sávszélesség korlátozza a skálázást | akár több tízezer csomópont |
| Programozás | könnyebb (szálak, közös adat) | nehezebb (adatelosztás, üzenetek) |
| Példa | többmagos PC, szerver (SMP, NUMA) | klaszterek, szuperszámítógépek, felhő |

**Gyorsítótár-koherencia:** ha minden CPU-nak saját gyorsítótára van, egy közös változó több példányban létezhet. Egy protokollnak (például MESI) kell gondoskodnia arról, hogy az írás a többi példányt érvénytelenítse.

### 3.4 Amdahl törvénye: a párhuzamosítás korlátja

Ha a program *p* hányada párhuzamosítható, *N* processzoron a gyorsulás:

$$S(N) = \frac{1}{(1-p) + \dfrac{p}{N}} \;\xrightarrow{N\to\infty}\; \frac{1}{1-p}.$$

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2b6cb0"
---
xychart-beta
    title "Amdahl: gyorsulás 90%-ban párhuzamosítható programnál (felső korlát: 10)"
    x-axis "processzorok száma (N)" [1, 2, 4, 8, 16, 32, 64]
    y-axis "gyorsulás" 0 --> 10
    line [1.0, 1.82, 3.08, 4.71, 6.4, 7.8, 8.77]
```

- 90%-os párhuzamosíthatóságnál 16 processzor csak 6,4-szeres gyorsulást ad, és **végtelen sok processzorral sem több 10-nél**. A soros 10% szab határt.
- **Gustafson megfigyelése:** a gyakorlatban nagyobb géppel **nagyobb feladatot** oldunk meg, és ott a párhuzamos rész aránya nő. Ezért skálázódnak jól a szuperszámítógépek.

### 3.5 Utasítás- és processzorszintű párhuzamosság összevetése

| | **Utasításszintű** | **Processzorszintű** |
|---|---|---|
| Hol? | egy processzoron belül | több processzor (mag, gép) között |
| Egység | egyetlen programfolyam utasításai | több szál, processzus vagy adatrész |
| Ki keresi a párhuzamosságot? | a hardver (szuperskaláris, OoO) vagy a fordító (VLIW) | a programozó vagy a fordító (szálak, MPI, OpenMP), illetve az adatszerkezet (SIMD) |
| Láthatóság | a programozó számára **átlátszó** | a programozónak **foglalkoznia kell vele** |
| Gyorsulás | jellemzően 5–10-szeres felett nem nő | elvben a processzorszámmal arányos, gyakorlatban Amdahl korlátozza |
| Fő akadály | függőségek, elágazások, memóriakésleltetés | soros rész, kommunikáció, szinkronizáció, koherencia |

## 4. Elágazásjövendölés

### 4.1 Miért kell?

- A modern gépek **erősen csővezetékesek**, és **lineáris kóddal** dolgoznak a legjobban. A programokban azonban kb. **minden ötödik utasítás elágazás**.
- A beolvasó egységnek **már akkor** el kell döntenie, honnan olvassa a következő utasítást, amikor még **nem is tudja**, hogy az előző ugrás volt-e. Az ugrást legkorábban a dekódoló veszi észre, a feltétel értéke pedig csak a végrehajtó fázisban derül ki.
- Addigra a csővezetékbe már **rossz utasítások** kerülhettek. Ezeket **ki kell üríteni**, és az elvesztett ciklusok a **büntetés** (*branch penalty*).
- **Minél mélyebb a csővezeték, annál nagyobb a büntetés:** 5 fázisnál néhány ciklus, a Pentium 4-nél kb. 20 ciklus.

**Számpélda:** 20% elágazás, CPI ideálisan 1.

| Jóslási pontosság | 3 ciklusos büntetés: CPI | 20 ciklusos büntetés: CPI |
|---|---|---|
| nincs jóslás (minden ugrás büntet) | 1,6 | 5,0 |
| 90% | 1,06 | 1,4 |
| 95% | 1,03 | 1,2 |
| 99% | 1,006 | 1,04 |

Mély csővezetéknél és széles szuperskaláris kiadásnál tehát a jóslás pontossága **döntő**. Egy 4 utasítást kiadó magnál egy 20 ciklusos hiba 80 utasításhelyet veszít.

### 4.2 Mit tegyen a gép az elágazásnál?

| Módszer | Lényege |
|---|---|
| **Várakozás** (*stall*) | Megáll, amíg az elágazás eldől. Egyszerű, de minden ugrás büntet. |
| **Késleltetett ugrás** (*delay slot*, klasszikus MIPS, normál késleltetett ág) | Az ugrás utáni utasítás **mindig lefut**. A fordító hasznos utasítást tesz oda. Mély csővezetéknél kevés. |
| **Jóslás + spekulatív végrehajtás** | A gép **megjósolja** az irányt, és a jósolt ágon dolgozik tovább. Ha téves volt, eldobja az eredményeket. |
| **Predikáció** (feltételes végrehajtás) | Rövid elágazás helyett mindkét ág utasításai lefutnak, és csak az érvényes feltételűé véglegesül (ARM feltételes utasításai, x86 `CMOV`). Nincs mit tévesen jósolni. |

**Spekulatív végrehajtás:** a jósolt ágon a gép tovább futhat, de úgy, hogy a hibás jóslás visszacsinálható legyen.

- Vagy **nem ír** végleges regiszterbe, amíg el nem dől az ág,
- vagy csak **„firkáló” (árnyék-) regiszterekbe** ír, illetve ma az átrendező pufferbe (ROB).
- Ha a jóslás **bejött**, az eredmények véglegesülnek, és nem veszett idő.
- Ha **nem**, a spekulatív eredmények **eldobódnak**, a csővezeték kiürül, és a helyes ágon folytatódik. Ez **időbe kerül** (a büntetés), de **helyességi hiba nem lesz**.
- A spekulatív utasítás nem okozhat látható kivételt (például laphibát). Ezt csak akkor jelzik, ha az utasítás véglegesül.
- **Biztonsági mellékhatás:** a visszavont spekuláció nyomot hagyhat a gyorsítótárban. Ezt használja ki a **Spectre** támadás (2018).

### 4.3 Statikus jövendölés (fordítási időben)

A jóslat nem változik futás közben, és nem kell hozzá előzménytábla.

- **Triviális szabály** (BTFN, *backward taken, forward not taken*):
  - a **visszafelé** mutató ugrást **végrehajtottnak** jósolja, mert ilyen van a ciklusok végén, és többnyire visszaugrik;
  - az **előre** mutatót **nem**, mert előre gyakran hibaágra ugrunk.
- **Fordítói jelzés:**
  - egyes utasításkészletekben egy **jósló bit** van az ugróutasításban (például UltraSPARC III). A fordító állítja be, a beolvasó egység ennek megfelelően cselekszik;
  - C-ben a `likely`/`unlikely` makrók ugyanezt teszik.
- **Profilozás:** a programot próbafuttatják, figyelik az elágazások viselkedését, és ezt az információt **visszatáplálják a fordítónak**. Ez a profilvezérelt optimalizálás (PGO).

### 4.4 Dinamikus jövendölés (futás közben, hardverrel)

A CPU egy **elágazási előzménytáblát** (BHT, *branch history table*) tart fenn.

- Szerkezete a gyorsítótárhoz hasonló: az ugróutasítás **címe** alapján indexelünk bele, és lehet több utas is.
- Minden bejegyzés a feltételes elágazás **eddigi viselkedését** tárolja.

1. **Egybites jóslás:** „a legutóbb végrehajtódott-e?”. Mindig a legutóbbi eredményt jósolja.
   - **Gyenge pontja:** egy ciklus végén kétszer téved. A kilépéskor („most nem ugrik”) téved, és a következő ciklus első ugrásánál ismét.
2. **Kétbites jóslás** (telítődő számláló):
   - a négy állapot száma 0–3. Ugráskor növeljük, elmaradó ugráskor csökkentjük a számlálót, a határokon megállunk. A 0 és 1 állapotban a jóslat „nem ugrik”, 2 és 3 esetén „ugrik”.
   - **Erős állapotból** két ellenkező kimenetel kell az irányváltáshoz (3 → 2 → 1). **Gyenge állapotból** egy is elég (2 → 1). A felső bit a jósolt irány, az alsó bit önmagában nem a legutóbbi kimenetel.
3. **Célcímtár** (BTB, *branch target buffer*):
   - a táblában a **legutóbbi ugrási célcím** is ott van,
   - így a beolvasó egység már a beolvasás ciklusában tudja, **hova** ugorjon, ha ugrást jósol,
   - közvetett ugrásoknál (például függvénymutató, `switch`) is ez segít. A függvényvisszatérésekhez külön **visszatérésicím-verem** (RAS) van.
4. **Előzményregiszter** (kétszintű, korrelált jóslás):
   - egy **k bites léptetőregiszter** az **utolsó k elágazás** kimenetelét tárolja, akármelyik utasításé volt,
   - ezt (vagy ennek és az utasításcímnek a keverékét, *gshare*) használja kulcsként egy táblában,
   - így a jóslás **mintákat** is megtanul: „ha az előző két feltétel igaz volt, ez hamis lesz”.
5. **Mai jóslók:**
   - **versengő** (*tournament*) jóslók, amelyek több jósló közül a jobbat választják,
   - TAGE- és perceptronalapú jóslók, sok előzményhosszal,
   - a pontosság a programtól, az előzmény hosszától és a táblákban fellépő ütközésektől függ.

```mermaid
flowchart LR
    S3(["11: erősen<br/>ugrik"]) -- "nem ugrott" --> S2(["10: gyengén<br/>ugrik"])
    S2 -- "ugrott" --> S3
    S2 -- "nem ugrott" --> S1(["01: gyengén<br/>nem ugrik"])
    S1 -- "ugrott" --> S2
    S1 -- "nem ugrott" --> S0(["00: erősen<br/>nem ugrik"])
    S0 -- "ugrott" --> S1
    S3 -- "ugrott" --> S3
    S0 -- "nem ugrott" --> S0
    classDef t fill:#d4edda,stroke:#1e8449,color:#000
    classDef n fill:#f8d7da,stroke:#c0392b,color:#000
    class S3,S2 t
    class S1,S0 n
```

*Kétbites telítődő számláló. A zöld állapotokban „ugrik”, a pirosakban „nem ugrik” a jóslat. Egyetlen kivétel az erős állapotból csak a gyengébe visz, a jóslat nem fordul meg.*

**Számpélda.** Az egybites jósló kezdő értéke „nem ugrik”, a kétbites számlálóé 3. Minden jóslást a tényleges eredménnyel frissítünk. Az első három jóslási módszer egyetlen elágazást vizsgál, a váltakozó mintát ugrással kezdjük. Az utolsó oszlop a betanult, ütközésmentes előzménytábla viselkedését mutatja.

| Elágazásminta | Statikus „ugrik” | 1 bit | 2 bit | Kétszintű előzményregiszterrel |
|---|---|---|---|---|
| 10 iterációs ciklus, 100-szor (9 ugrás, 1 kilépés) | 90% | **80%** (kétszer téved) | **90%** (egyszer téved) | 90% például egybites előzménnyel és betanult, kétbites számlálókkal, **≈ 100%** legalább 9 bites előzménnyel |
| Váltakozó: ugrik, nem, ugrik, nem… | 50% | **0%** (mindig téved) | 50% | **≈ 100%** (már az előző kimenetel is elég) |

**Miért számít a kezdőállapot?** A váltakozó mintán az 1-ről induló számláló az 1 → 2 → 1 utat ismétli, és mindig téved. A 3-ról induló a 3 → 3 → 2 → 3 állapotokon át végig ugrást jósol, ezért minden második tippje helyes.

## 5. Gyakori tévedések

Ezek az örökölt jegyzetekben is előfordulnak.

- **„Ha a jóslat bejött, minden rendben; ha nem, akkor sincs baj.”** Helyességi baj valóban nincs, mert a spekulatív eredmények eldobódnak. **Teljesítménybaj viszont van:** a rossz ághoz tartozó fiatalabb utasításokat el kell vetni. A büntetés gépfüggő, a fenti CPI-példában 3 és 20 ciklussal számoltunk.
- **„Nagy rendszerekben célszerű minden számítógépet minden másikkal összekötni.”** (kapott PDF) Fordítva: *n* gépnél ez n(n−1)/2 kapcsolat lenne, **nem** célszerű. Ezért használnak rácsot, fát, gyűrűt és tóruszt.
- **„A multiszámítógép üzenetei néhány milliszekundum alatt érnek célba.”** Hálózaton keresztül lehet, de a szuperszámítógépek összeköttetésein (InfiniBand és társai) **mikroszekundumos** a késleltetés. A lényeg: nagyságrendekkel lassabb, mint egy közös memóriabeli írás, ezért kell lazán csatolt programozás.
- **„A CISC mikroprogramozott, a RISC huzalozott.”** Történetileg igaz, de a mai x86 a gyakori utasításokat **huzalozott dekódolóval** µop-okra bontja, és csak a ritka, bonyolult utasításokhoz használ mikrokódot.
- **„A csővezeték gyorsítja az egyes utasításokat.”** Az egyes utasítás **késleltetése nem csökken**, sőt a fázisregiszterek miatt kicsit nő. Az **áteresztőképesség** nő: ciklusonként egy kész utasítás.
- **„Több csővezeték vagy több mag mindig arányos gyorsulást ad.”** A függőségek (ILP-fal) és a soros programrész (Amdahl) korlátoz. 90%-os párhuzamosíthatóságnál a gyorsulás végtelen sok processzorral sem több 10-nél.
- **„Az órajelet tetszőlegesen lehet növelni, csak hűteni kell.”** A fogyasztás a feszültség négyzetével és a frekvenciával nő, a hő pedig nem vezethető el korlátlanul. A jelterjedési idő és a memóriafal is korlátoz. Ezért fordult a tervezés a többmagos irányba.
- **„Az előzményregiszteres jóslás az utolsó k elágazást az adott utasításnál figyeli.”** A **globális** előzményregiszter éppen azért hatékony, mert **bármely** utasítás utolsó k elágazását rögzíti („függetlenül attól, melyik utasítás volt”). Így a különböző elágazások közötti összefüggést is megtanulja.

## Szóbeli próba

1. Írd fel a CPU-futásidő egyenletét! Melyik tényezőt melyik módszer csökkenti?
2. Miért nem lehet az órajelet korlátlanul növelni? Mi a teljesítményfal és a memóriafal?
3. Mi a RISC alapötlete? Miben különbözik a CISC-től, és hogyan fonódik össze a kettő ma?
4. Mi az előolvasás és a csővezeték? Mi a különbség a késleltetés és az áteresztőképesség között? Számold ki egy 5 fázisú, 2 ns-os csővezetékre.
5. Milyen veszélyek lépnek fel egy csővezetékben, és hogyan kezeljük őket?
6. Mi a különbség a két csővezetékes és a szuperskaláris processzor között? Mi a feltétele, hogy két utasítás párhuzamosan fusson?
7. Mi a sorrenden kívüli végrehajtás, és mire jó a regiszterátnevezés?
8. Ismertesd a Flynn-osztályokat. Miben különbözik a tömbprocesszor és a vektorprocesszor?
9. Hasonlítsd össze a multiprocesszort és a multiszámítógépet!
10. Mit mond ki Amdahl törvénye? Mekkora a gyorsulás 16 processzoron 90%-os párhuzamosíthatóságnál?
11. Miért kell elágazásjövendölés? Számold ki a CPI-t 20% elágazás, 90%-os pontosság és 20 ciklusos büntetés mellett.
12. Mi a spekulatív végrehajtás, és hogyan csinálja vissza a gép a téves jóslást?
13. Milyen statikus jövendölési stratégiák vannak?
14. Hasonlítsd össze az egy- és a kétbites jóslást egy ciklus példáján! Mire jó a célcímtár és az előzményregiszter?

## Források

- [Hivatalos tételsor](../../README.md#netcomp), `netcomp-2022-hu-221024020330.pdf`, NETCOMP-2022-11. Összevetéshez `11_2022.docx` és `11_NETCOMP-2022-11.pdf`, 1–6. o.
- `varadygeza-szamitogeparchitechturak1.pdf`, 34–38. o. (RISC, CISC, párhuzamosság). `07_Szam_Arch_Mikroarchitektúra3.pdf`, 29–39. o. (ciklusidő, csővezeték, elágazás).
- `HÁLÓ_TÉTEL_KIDOLGOZÁS.pdf`, 115–119. o. (9/B). [Cornell ECE 4750 – kétbites számláló, 3. ábra](https://www.csl.cornell.edu/courses/ece4750/handouts/ece4750-T10-ap-branchpred-problems.pdf#page=6).
