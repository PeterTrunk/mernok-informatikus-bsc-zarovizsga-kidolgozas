# NETCOMP-2022-12 – Fordítás és értelmezés, a gép szintjei, mikroarchitektúra (lényegkivonat)

> Ismertesse a fordítás és értelmezés menetét, különbségeit, a nyelvi szintek jelentőségét. Hogy jelenik meg az értelmezés a CPU-ban? Ismertesse a számítógép architektúra absztrakt szintjeit, a szintek feladatát. Ismertesse a mikroarchitektúra szint feladatait. Mi az adatút, mi irányítja a működését? Mik a mikroutasítások? Mely regisztereken keresztül kommunikál a memóriával az adatút?

## 1. Fordítás és értelmezés menete

A hardver csak a saját egyszerű gépi nyelvét (L0) érti; a programot kényelmesebb nyelven (L1) írjuk. L1 futtatása kétféle lehet:

- **Fordítás:** az L1 program **minden utasítását** egyenértékű L0-sorozattal helyettesítjük → **új, teljes L0 program** jön létre (tárgykód, futtatható), ezt töltjük be, és **ez vezérli** a gépet. (C: előfeldolgozó → fordító → assembler → szerkesztő → betöltő.)
- **Értelmezés:** egy L0 nyelvű **értelmező** az L1 programot **adatként** kezeli: beolvassa a következő utasítást, elemzi, és az egyenértékű L0-sorozatot **azonnal végrehajtja**. Nem keletkezik lefordított program; a gépet végig az értelmező vezérli.

| Szempont | Fordítás | Értelmezés |
|---|---|---|
| Mikor alakul át? | Egyszer, futás előtt | Futás közben, minden végrehajtáskor |
| Mi fut? | A lefordított L0 program | Az értelmező |
| Sebesség | Gyors, előre optimalizált | Lassabb futás, gyors indulás |
| Hibák | Sok hiba fordításkor kiderül | Futás közben derül ki |
| Hordozhatóság | Platformhoz kötött natív kód | Ahol van értelmező |
| Példa | C, C++, Rust | shell, régi BASIC, Python |

**Vegyes megoldás:** köztes kódra fordítás + értelmezés (Java bájtkód, JVM), **JIT**-fordítás (a gyakran futó részeket futás közben gépi kódra fordítja).

**A nyelvi szintek jelentősége:** absztrakció (csak az alatta lévő virtuális gépet kell ismerni), munkamegosztás (rendszer- és alkalmazásfejlesztők), hordozhatóság és kompatibilitás (ugyanaz az ISA több mikroarchitektúrán), hardver–szoftver ekvivalencia.

## 2. A számítógép absztrakt szintjei (Tanenbaum)

| Szint | Neve | Feladata | Megvalósítás |
|---|---|---|---|
| **5** | Problémaorientált nyelv | Magas szintű nyelvek (C, Java, SQL) | fordítás |
| **4** | Assembly | Az alsóbb szintek szimbolikus nyelve (mnemonikok, címkék) | fordítás (assembler) |
| **3** | Operációs rendszer gépi szintje | ISA + új szolgáltatások: virtuális memória, fájlok, processzusok (rendszerhívások) | részben értelmezés (OS) |
| **2** | Utasításrendszer-architektúra (ISA) | Amit a gépi kódú programozó / fordító lát: utasítások, regiszterek, memóriamodell, címzési módok; a kompatibilitás határa | értelmezés (mikroprogram) vagy közvetlen hardver |
| **1** | Mikroarchitektúra | A CPU belső felépítése: regiszterek, ALU, adatút, vezérlés; az ISA megvalósítása | hardver (mikroprogramozott vagy huzalozott) |
| **0** | Digitális logikai szint | Kapuk, flip-flopok, regiszterek | áramkörök |
| −1 | Eszközszint | Tranzisztorok | fizika |

## 3. Az értelmezés a CPU-ban

A CPU a gépi (ISA) utasításokat **értelmezi** a **betöltés–dekódolás–végrehajtás** ciklussal: utasítás beolvasása a PC címéről → PC növelése → dekódolás → az operandusok helyének meghatározása és beolvasása → végrehajtás → vissza. Ezt egy **mikroprogram** végezheti (mikroprogramozás, Wilkes 1951): a mikroarchitektúra szintjén egyszerű hardveren futó program, amely az ISA utasításait mikroutasítás-sorozatokkal hajtja végre (CISC). A RISC a gyakori utasításokat huzalozottan hajtja végre; a mai x86 µop-okra bont, a ritka utasításokat mikrokód értelmezi. A Mic-1 főciklusa: `Main1: PC = PC + 1; fetch; goto (MBR)` – a műveleti kód a mikroprogram kezdőcíme (= dekódolás).

## 4. A mikroarchitektúra szint feladatai

Az **ISA szint megvalósítása**: az utasítások beolvasása, értelmezése, végrehajtása, a memória vezérlése, aritmetikai-logikai műveletek. Részei: regiszterek, **adatút**, ALU és léptető, **vezérlőegység**. A CPU adatfeldolgozó részre (adatút) és vezérlő részre bontható. (Példa: Tanenbaum Mic-1, amely az IJVM-et valósítja meg.)

## 5. Az adatút és ami irányítja

Az **adatút** a CPU-nak az ALU-t a bemeneteivel és kimeneteivel együtt tartalmazó része: kiválaszt egy-két regisztert, az ALU-val műveletet végeztet, az eredményt regiszterbe írja.

```mermaid
flowchart LR
    MEM[("Memória")]
    MR["MAR · MDR · PC · MBR"]
    OR["SP · LV · CPP · TOS · OPC"]
    H["H"]
    ALU["ALU (N, Z)"]
    SH["Léptető"]
    MEM <-. "rd / wr / fetch" .-> MR
    MR -- "B-sín" --> ALU
    OR -- "B-sín" --> ALU
    H -- "A bemenet" --> ALU
    ALU --> SH
    SH -- "C-sín" --> MR
    SH -- "C-sín" --> OR
    SH -- "C-sín" --> H
```

- **B-sín:** egy ciklusban egy regiszter az ALU B bemenetére; **H** az A bemenet.
- **ALU:** 6 vezérlőjel (F0, F1, ENA, ENB, INVA, INC), N és Z állapotbit; **léptető** (SLL8, SRA1).
- **C-sín:** az eredmény egyszerre több regiszterbe is íródhat.
- **Időzítés:** egy ciklus = vezérlőjelek beállása + B-sín + ALU/léptető + C-sín (kritikus út → órajel).

**Mi irányítja?** A **vezérlőegység**. Mikroprogramozott vezérlésnél (Mic-1): a **vezérlőtár** (512 × 36 bit, ROM) tárolja a mikroprogramot; az **MPC** a következő mikroutasítás címe; a **MIR** a betöltött mikroutasítás, amelynek **bitjei közvetlenül meghajtják** az adatút vezérlőjeleit. A következőcím-logika az Addr, JAM, N, Z és MBR alapján számolja az új MPC-t (feltételes elágazás, `goto (MBR)` dekódolás). Alternatíva a **huzalozott vezérlés** (kombinációs logika, gyorsabb, merev).

## 6. Mikroutasítások

A **mikroutasítás** egy adatútciklus összes vezérlőjelét tartalmazó bitminta: melyik regiszter menjen a B-sínre, mit csináljon az ALU és a léptető, mely regiszterekbe írjunk, milyen memóriaművelet induljon, és melyik a következő mikroutasítás.

| Mező | Bit | Jelentés |
|---|---|---|
| Addr | 9 | következő mikroutasítás címe |
| JAM | 3 | elágazásvezérlés (JMPC, JAMN, JAMZ) |
| ALU | 8 | ALU- és léptetővezérlés |
| C | 9 | célregiszterek |
| Mem | 3 | WRITE, READ, FETCH |
| B | 4 | forrásregiszter (kódolva) |

Összesen **36 bit**. Példa (IADD): `MAR = SP = SP − 1; rd` → `H = TOS` → `MDR = TOS = MDR + H; wr; goto Main1`.

## 7. A memóriakapcsolat regiszterei

| Port | Regiszterek | Egység | Mire? |
|---|---|---|---|
| 32 bites adatport | **MAR** (cím), **MDR** (adat) | szó | adatok olvasása/írása (`rd`, `wr`) |
| 8 bites utasításport | **PC** (cím), **MBR** (adat) | bájt | utasításbájtok olvasása (`fetch`) |

A MAR szóban, a PC bájtban címez; az eredmény a következő ciklus végére jelenik meg az MDR-ben / MBR-ben. Általános CPU-modellben a MAR és az MDR (MBR) a memóriakapcsolat két regisztere.

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [NETCOMP-2022-12 – Fordítás és értelmezés, a gép szintjei és a mikroarchitektúra](../../NETCOMP/NETCOMP-12/NETCOMP-2022-12_Forditas_ertelmezes_mikroarchitektura.md)

- Nyelvek és virtuális gépek hierarchiája; fordítás és értelmezés folyamatábrája, részletes összehasonlítás; Java, CPython, .NET.
- A szintek ábrája és részletes táblázata, numerikus és szöveges nyelvek, rendszer- és alkalmazásfejlesztők szintjei.
- A fetch–decode–execute ciklus lépései, mikroprogramozás előnyei, a Mic-1 főciklus ábrája.
- Adatút-regiszterek magyarázata, ALU-vezérlőjelek táblázata (B − A ellenőrzéssel), az időzítés ábrája.
- Memóriaportok részletei (MAR ×4, MBR/MBRU); mikroutasítás 29 → 24 + 12 bitjének levezetése, MAL-példák és hibás sorok.
- Vezérlőegység ábrája, egy ciklus menete, JAMN/JAMZ (0x034/0x134), JMPC; huzalozott vezérlés.
- IADD, DUP, POP, BIPUSH mikroprogramja; IJVM memóriaterületei és utasításai; Java-részlet IJVM-re fordítva és lefuttatva; gyakori tévedések; szóbeli próba.
