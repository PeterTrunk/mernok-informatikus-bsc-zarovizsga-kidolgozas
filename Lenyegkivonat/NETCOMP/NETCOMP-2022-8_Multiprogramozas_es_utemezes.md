# NETCOMP-2022-8 – Multiprogramozás, processzusok, szálak, ütemezés (lényegkivonat)

> Ismertesse a multi-programozás lényegét, processzusok állapotait és modelljeit, illetve hasonlítsa össze a processzusokat és szálakat. Ismertesse az operációs rendszer által használható ütemezési módszereket. Tekintse át és hasonlítsa össze őket.

## 1. A multiprogramozás lényege

Több program van egyszerre a memóriában, és végrehajtásuk ugyanabban az időszakban halad. Ha a futó program I/O-ra vár, a CPU **másik futásra kész** programot kap → jobb CPU- és I/O-kihasználtság. Egy magon **látszatpárhuzamosság**, több magon valódi párhuzamosság. **Időosztás:** időszeletekre bontott CPU-idő a gyors interaktív válaszért.

Ha egy processzus *p* valószínűséggel vár I/O-ra, *n* processzusnál:

$$U = 1 - p^n$$

(*p* = 0,8: *n* = 1 → 20%, *n* = 4 → 59%, *n* = 10 → 89%.)

## 2. Processzusok, állapotok és modellek

A **processzus** egy futó program példánya: kód, adat, verem, regiszterek, saját virtuális címtér. Az OS a **PCB**-ben (Process Control Block) tartja nyilván: azonosító, állapot, regiszterek, ütemezési adatok, memória, erőforrások. **Kontextusváltáskor** az OS elmenti a futó processzus állapotát és betölti a következőét (költséges).

| Modell | Állapotok |
|---|---|
| Kétállapotú | futó, nem futó |
| Háromállapotú | **futó, futásra kész, blokkolt** |
| Ötállapotú | + új, befejezett |
| Hétállapotú | + kész-felfüggesztett, blokkolt-felfüggesztett (lemezre kicserélt) |

```mermaid
flowchart LR
    Uj(["Új"]) -- befogadás --> Kesz(["Futásra kész"])
    Kesz -- "ütemező kiválasztja" --> Futo(["Futó"])
    Futo -- "időszelet lejárt, preempció" --> Kesz
    Futo -- "I/O-ra, eseményre vár" --> Blokk(["Blokkolt"])
    Blokk -- "az esemény bekövetkezett" --> Kesz
    Futo -- kilépés --> Bef(["Befejezett"])
```

Blokkolt → futó átmenet nincs: az esemény után a processzus csak futásra kész lesz.

## 3. Processzus és szál

| Tulajdonság | Processzus | Szál |
|---|---|---|
| Szerep | Erőforrás-foglalás egysége | Ütemezés (végrehajtás) egysége |
| Memória | Saját címtér | Közös kód, adat, heap a processzus szálaival |
| Saját állapot | Azonosító, címtér, nyitott fájlok | Utasításszámláló, regiszterek, **verem**, állapot |
| Kommunikáció | IPC (cső, üzenet, megosztott memória) | Közös változók (szinkronizáció kell) |
| Létrehozás, váltás | Drágább | Olcsóbb |
| Védelem | Erős izoláció | Egy szál hibája az egész processzust érintheti |

**Szálmodellek:** felhasználói szintű (N:1 – gyors váltás, de egy blokkoló hívás az egész processzust blokkolja, egy magot használ), kernelszintű (1:1 – több mag, lassabb váltás), hibrid (M:N).

## 4. Ütemezési módszerek

Az **ütemező** választja ki, ki kapja a CPU-t. Szintek: hosszú távú (bebocsátás), középtávú (csere), rövid távú (CPU). **Preemptív:** az OS elveheti a CPU-t (időzítő); **nem preemptív:** a processzus kilépésig vagy blokkolódásig fut.

**Mérőszámok:** átfutási idő, válaszidő, várakozási idő, áteresztőképesség, CPU-kihasználtság. Célok: kötegelt – áteresztés, átfutás; interaktív – válaszidő, arányosság; valós idejű – határidők, kiszámíthatóság.

| Algoritmus | Választás | Jellemző |
|---|---|---|
| **FCFS** | Érkezési sorrend, nem preemptív | Egyszerű; konvojhatás |
| **SJF** | Legrövidebb CPU-igény, nem preemptív | Egyidejű érkezésnél minimális átlagos várakozás; éheztethet, becslés kell |
| **SRTF** | Legkisebb hátralévő idő, preemptív | Minimális átlagos várakozás; becslés, éheztetés |
| **Round Robin** | Körbe, időszeletenként | Jó válaszidő; kis szelet → sok váltás, nagy → FCFS |
| **Prioritásos** | Legmagasabb prioritás | Éheztetés → öregítés |
| **Többszintű (visszacsatolt) sorok** | Több sor; a CPU-igényes lejjebb kerül, nagyobb szeletet kap | Interaktív gyors; időszakos prioritásemelés |
| **Garantált, sorsjáték, fair-share** | Arányos CPU-részesedés | Linux CFS / EEVDF |
| **RM, EDF, LLF** (valós idejű) | RM: rövidebb periódus = magasabb rögzített prioritás; EDF: legközelebbi határidő; LLF: legkisebb lazaság | Határidők teljesítése |

Valós idejű ütemezhetőség (periodikus feladatok, egy CPU):

$$U = \sum_{i=1}^{m} \frac{C_i}{P_i} \le 1$$

EDF-nél ez szükséges és elégséges; RM-nél elégséges feltétel $U \le m(2^{1/m}-1)$.

## 5. Összehasonlítás példán

A, B, C a 0. időpontban érkezik, CPU-igényük 6, 2, 2:

| Eljárás | Sorrend | Átl. átfutás | Átl. várakozás | Átl. válaszidő |
|---|---|---:|---:|---:|
| FCFS | A 0–6, B 6–8, C 8–10 | 8 | 14/3 | 14/3 |
| SJF | B 0–2, C 2–4, A 4–10 | 16/3 | 2 | 2 |
| RR (q = 2) | A 0–2, B 2–4, C 4–6, A 6–10 | 20/3 | 10/3 | 2 |

| Algoritmus | Preemptív? | Futásidő kell? | Éheztetés? | Terület |
|---|---|---|---|---|
| FCFS | nem | nem | nem | kötegelt |
| SJF / SRTF | nem / igen | igen | igen | kötegelt |
| RR | igen | nem | nem | interaktív |
| Prioritásos | mindkettő | nem | igen (öregítés) | általános, valós idejű |
| MLFQ | igen | nem | prioritásemeléssel nem | általános célú OS |
| RM / EDF | igen | periódus, határidő | – | valós idejű |

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [NETCOMP-2022-8 – Multiprogramozás, processzusok, szálak és ütemezés](../../NETCOMP/NETCOMP-08/NETCOMP-2022-8_Multiprogramozas_es_utemezes.md)

- Időzítő által kiváltott váltás lépései, CPU- és I/O-igényes programok, a kihasználtsági képlet levezetése és táblázata.
- PCB tartalma táblázatban, TCB, kontextusváltás szekvenciadiagramon; hétállapotú modell ábrája, átmenetek okai, miért kevés a kétállapotú modell.
- Processzus létrehozása és befejezése (`fork`, `execve`, `waitpid`, `CreateProcess`); szálmodellek részletes táblázata.
- Mikor kell ütemezni; mérőszámok és célok rendszertípusonként; SJF optimalitásának bizonyítása, löket-becslés exponenciális átlagolással; RR időszelet-választás számpéldája.
- Prioritásos és többszintű sorok, MLFQ ábrával; sorsjáték, stride, Linux CFS és EEVDF, Windows ütemező.
- Valós idejű ütemezés: szigorú és lágy, RM/EDF/LLF táblázat, számpélda válaszidő-elemzéssel; többprocesszoros ütemezés (affinitás, gang scheduling, heterogén magok).
- Hat algoritmus Gantt-diagramon eltérő érkezési időkkel, az előadás példája; teljes összehasonlító táblázat; gyakori tévedések; szóbeli próba.
