# NETCOMP-2022-15 – Tranzisztorok, logikai kapuk, Boole-algebra, áramköri ekvivalencia (lényegkivonat)

> A tranzisztorok mely tulajdonsága teszi őket alkalmassá arra, hogy a számítógépek elemi komponensei lehessenek? Mik az elemi kapuk, mi a Boole-algebra? Mi az áramköri ekvivalencia?

## 1. Miért alkalmas a tranzisztor?

A tranzisztor **elektromosan vezérelhető kapcsoló**: egy vezérlőjel hatására vezető és lezárt állapot között vált. A kapcsolók összekötésével a kimeneten a bemenetektől függően alacsony vagy magas feszültség jelenik meg; ezekhez a **feszültségtartományokhoz** rendeljük a logikai 0-t és 1-et (pl. 0–1 V → 0, 2–5 V → 1; a köztes sáv nem garantált, zajtartalék).

| Tulajdonság | Jelentősége |
|---|---|
| **Kapcsolóüzem, két jól elkülönülő állapot** | Kétértékű (bináris) logika megvalósítása. |
| **Erősítés** | Egy kapu kimenete több kaput is meghajthat (fan-out), a kapuk láncba köthetők. |
| **Jelregenerálás** | A kissé torzult bemenetből ismét szabványos kimeneti szint lesz. |
| **Gyors kapcsolás** | Rövid késleltetés → magas órajel. |
| **Kicsi, olcsó, integrálható** | Milliárdnyi tranzisztor egy lapkán. |
| **Kis fogyasztás** | A CMOS-kapu nyugalomban ideálisan nem vezet. |
| **Komplementer pár** | nMOS–pMOS (CMOS): egyszerű kapuk. |

Típusok: bipoláris (BJT: bázis, kollektor, emitter) és **MOSFET** (gate, source, drain; a gate feszültsége nyit csatornát). **CMOS inverter:** felül pMOS a táphoz, alul nMOS a földhöz; alacsony bemenetnél a pMOS vezet (kimenet 1), magasnál az nMOS (kimenet 0).

```mermaid
flowchart TB
    VDD(["+VDD"]) --- PA["pMOS (A)"]
    VDD --- PB["pMOS (B)"]
    PA --- Y(("Y"))
    PB --- Y
    Y --- NA["nMOS (A)"]
    NA --- NB["nMOS (B)"]
    NB --- GND(["föld"])
```

*CMOS NAND: két párhuzamos pMOS felhúz, két soros nMOS lehúz → Y = ¬(A·B), 4 tranzisztor.*

## 2. Az elemi kapuk

A **logikai kapu** a bemeneti logikai értékekből adott függvény szerint kimenetet állít elő. Alapműveletek: NEM, ÉS, VAGY.

| A | B | AND | OR | NAND | NOR | XOR | XNOR |
|---|---|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

NEM: 0 → 1, 1 → 0. Félösszeadó: S = A ⊕ B, C = A·B.

**Funkcionális teljesség:** a kapukészletből tetszőleges függvény felépíthető. Ilyen az {ÉS, VAGY, NEM}, és önmagában a **NAND** és a **NOR** is: NEM = NAND(A, A); ÉS = NAND(NAND(A, B), NAND(A, B)); VAGY = NAND(¬A, ¬B).

## 3. A Boole-algebra

George Boole (1854) logikai algebrája; Shannon (1938) mutatta meg, hogy kapcsolóhálózatok leírására alkalmas. A kétértékű Boole-algebra a {0, 1} halmazon értelmezett **ÉS (·), VAGY (+), NEM (¬)** műveletek és azonosságaik rendszere. Egy *n* bemenetű függvényt **igazságtábla** (2ⁿ sor) vagy **képlet** ad meg.

| Azonosság | Példa |
|---|---|
| Semleges, elnyelő elem | A·1 = A, A+0 = A, A·0 = 0, A+1 = 1 |
| Idempotencia, komplementer | A+A = A, A·A = A, A+¬A = 1, A·¬A = 0 |
| Kommutativitás, asszociativitás | AB = BA, (A+B)+C = A+(B+C) |
| Disztributivitás | A(B+C) = AB+AC, A+BC = (A+B)(A+C) |
| Elnyelés | A+AB = A, A(A+B) = A |
| De Morgan | ¬(AB) = ¬A+¬B, ¬(A+B) = ¬A·¬B |

**Dualitás:** ÉS ↔ VAGY, 0 ↔ 1 cserével minden azonosság duálisa is igaz.

**Igazságtáblából áramkör:** az 1-et adó sorokhoz ÉS-tagokat (mintermeket) írunk, ezeket VAGY-oljuk (kanonikus diszjunktív normálforma), majd egyszerűsítünk (algebrával vagy Karnaugh-táblával). Példa – többségi függvény: M = ¬ABC + A¬BC + AB¬C + ABC = **AB + AC + BC**.

## 4. Áramköri ekvivalencia

**Két kombinációs áramkör ekvivalens**, ha **minden** lehetséges bemeneti kombinációra azonos (beállt) kimenetet adnak. Bizonyítás: teljes igazságtáblával vagy Boole-algebrai azonosságokkal; egyetlen eltérő sor ellenpélda.

**Jelentősége:** ugyanaz a függvény kevesebb vagy egyszerűbb kapuval → kisebb terület, ár, fogyasztás, gyakran késleltetés; vagy egyféle kapuval (csupa NAND).

**Példa:** F = AB + AC (3 kapu) és G = A(B + C) (2 kapu).

| A | B | C | AB+AC | A(B+C) |
|---|---|---|---:|---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 0 |
| 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 | 1 |
| 1 | 1 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 1 |

Mind a nyolc sor egyezik; algebrailag a disztributivitás bizonyítja.

```mermaid
flowchart LR
    subgraph G2["G = A(B + C): 2 kapu"]
        direction LR
        gB(["B"]) --> gO["VAGY"]
        gC(["C"]) --> gO
        gA(["A"]) --> gN["ÉS"]
        gO --> gN
        gN --> gY(["G"])
    end
    subgraph F3["F = AB + AC: 3 kapu"]
        direction LR
        fA(["A"]) --> fN1["ÉS"]
        fB(["B"]) --> fN1
        fA --> fN2["ÉS"]
        fC(["C"]) --> fN2
        fN1 --> fO["VAGY"]
        fN2 --> fO
        fO --> fY(["F"])
    end
```

Az ekvivalencia csak a beállt kimenetekre vonatkozik (átmenetileg hazárd lehet), sorrendi áramköröknél az állapotokat is figyelembe kell venni.

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [NETCOMP-2022-15 – Tranzisztorok, logikai kapuk, Boole-algebra és áramköri ekvivalencia](../../NETCOMP/NETCOMP-15/NETCOMP-2022-15_Tranzisztorok_logikai_kapuk_Boole_algebra.md)

- Logikai szintek és zajtartalék számpéldával, terjedési késleltetés; BJT és MOSFET; tulajdonságtábla részletesen; az elektroncsőhöz képesti előnyök.
- Az előadás egyszerűsített bipoláris kapui (inverter, soros NAND, párhuzamos NOR); CMOS inverter és NAND magyarázata, dualitás a felhúzó és lehúzó hálózatban.
- Inverziós gömb, a 16 kétbemenetű függvény, integráltsági fokok; NAND-teljesség levezetése ábrával, NOR-teljesség, tranzisztorszámok, XOR négy NAND-ból.
- Azonosságok alkalmazási célja, De Morgan a rajzon (buborék-áttolás); a többségi függvény rajzolási lépései és kapuszámai, kanonikus konjunktív normálforma; Karnaugh-tábla csoportosítással.
- Ekvivalencia gyakorlati példája (engedély + kérések), hazárd, sorrendi áramkörök, formális ellenőrzés; gyakori tévedések; szóbeli feleletvázlat.
