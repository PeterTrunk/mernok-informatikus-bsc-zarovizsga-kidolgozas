# NETCOMP-2022-15 – Tranzisztorok, logikai kapuk, Boole-algebra és áramköri ekvivalencia

> A tranzisztorok mely tulajdonsága teszi őket alkalmassá arra, hogy a számítógépek elemi komponensei lehessenek? Mik az elemi kapuk, mi a Boole-algebra? Mi az áramköri ekvivalencia?

**A felelet váza:**

1. a tranzisztor mint vezérelt kapcsoló, és **miért** alkalmas (kétállapotú, gyors, erősít és jelet regenerál, kicsi, olcsó, integrálható);
2. logikai szintek, a CMOS-inverter és a CMOS NAND;
3. az elemi kapuk igazságtáblái, a funkcionális teljesség (NAND, NOR);
4. a Boole-algebra:
   - az azonosságok,
   - az igazságtáblából kanonikus alak, majd egyszerűsítés (algebrával, Karnaugh-táblával);
5. az áramköri ekvivalencia: definíció, bizonyítás igazságtáblával és algebrával, rajz.

## 1. Hogyan lesz a tranzisztorból logikai kapcsoló?

**A tranzisztor elektromosan vezérelhető kapcsolóként használható.** Egy vezérlőjel hatására az áramút vezető és lezárt állapot között válthat. A kapcsolás gyors, az eszköz kicsi, és sok ilyen elem integrálható egyetlen lapkára. A kapcsolók megfelelő összekötésével olyan áramkört építhetünk, amelynek kimenetén a bemenetektől függően alacsony vagy magas feszültség jelenik meg. Ehhez a két feszültségtartományhoz rendeljük a logikai 0-t és 1-et.

**Miért tartományokról beszélünk?** A feszültség fizikai mennyiség, folytonosan változik. Egy kapu meghatározott határok között alacsonynak vagy magasnak érzékeli a bemenetét. Ezért egy kisebb zavar még megőrizheti a logikai értéket. A konkrét határok a tápfeszültségtől és az alkalmazott logikai családtól függenek.

- **Szemléltető példa.** Ha egy képzeletbeli kapu 1 V-ig biztosan 0-t, 2 V-tól biztosan 1-et ismer fel, akkor a 0,7 V érvényes alacsony szint. Az 1,5 V a két határ közé esik, a logikai eredmény nem garantált. A `15_NETCOMP-2022-15.pdf` 1. oldala tipikus értékként 0–1 V-ot ad a 0-ra és 2–5 V-ot az 1-re. A példa ehhez igazodik, de a pontos határ eszközfüggő.
- A **zajtartalék** megmutatja, mennyit változhat a jel a következő kapu helyes értelmezésének veszélyeztetése nélkül. Ha a meghajtó legfeljebb 0,3 V-ot ad ki alacsony szintként, a fenti bemenetig 1 − 0,3 = 0,7 V tartalékunk van.

A kapcsolásnak terjedési késleltetése is van, vagyis a helyes kimenet a bemenet változása után kis idővel áll be.

**Két tranzisztortípus a felelethez.**

- A **bipoláris tranzisztor** (BJT) elektródái a bázis, a kollektor és az emitter. Kapcsolóüzemben a bázis vezérlésével lezárt vagy vezető állapotot hozunk létre.
- A **MOSFET** elektródái közül a digitális kapcsolás megértéséhez a gate, a source és a drain fontos: a gate és a source közötti feszültség vezérli a source és drain közötti csatornát.
- A **CMOS** logika egymást kiegészítő nMOS és pMOS tranzisztorokat használ.

### 1.1 Miért éppen a tranzisztor? (A tétel első kérdése)

A tranzisztor **vezérlőjellel kapcsolható vezető és lezárt állapot közé**. A megfelelően kialakított kapu a tápforrás energiáját felhasználva ismét jól megkülönböztethető feszültségszinteket állít elő. Ettől kapcsolhatunk sok kaput egymás után.

| Tulajdonság | Miért fontos a számítógépnek? |
|---|---|
| **Kapcsolóüzem** | A vezető és lezárt tranzisztorok együtt határozzák meg a kimeneti feszültséget. Például egy inverterben a vezető nMOS alacsony szintet állít elő. |
| **Erősítés:** a vezérléshez a kapcsolt áram, illetve energia töredéke elég | **Egy kapu kimenete több kapu bemenetét is meghajthatja** (*fan-out*), és a kapuk láncba köthetők. |
| **Jelregenerálás** | A megengedett tartományon belüli bemenetből a kapu ismét szabványos kimeneti szintet állít elő, ha a terhelés is megfelelő. |
| **Rövid kapcsolási idő** | A kapuk késleltetése és a leghosszabb jelút együtt korlátozza az elérhető órajelet. |
| **Kicsi, integrálható** | Nagy számú tranzisztor és rövid összeköttetések alakíthatók ki egy lapkán. |
| **Energiafelhasználás** | A statikus CMOS-kapu állandósult állapotban ideálisan nem vezet át a táptól a földig. A valóságban szivárgási áram is van. |
| **Komplementer MOS-tranzisztorok** | A pMOS felhúzó és az nMOS lehúzó hálózat egymást kiegészítve állítja elő a logikai szinteket. |

**Az elődhöz, az elektroncsőhöz képest** a `15_2022.docx` ezeket az előnyöket sorolja fel:

- sokkal kisebb méret, kisebb fogyasztás és üzemi feszültség;
- bekapcsolás után azonnal üzemkész, nem kell bemelegednie;
- hosszabb élettartam és nagyobb mechanikai stabilitás;
- gyártható komplementer párja (npn–pnp, nMOS–pMOS), ami egyszerűbb kapcsolásokat tesz lehetővé.

Ezek tették lehetővé, hogy egyetlen gépben milliószámra használjunk kapcsolókat.

### 1.2 Az előadás egyszerűsített bipoláris kapui

Az ellenállással felhúzott inverter a következő kapuk kiindulópontja.

- **Inverter:** egy tranzisztor a kimenet és a föld között. Ha a bázis (bemenet) magas, a tranzisztor vezet, és a kimenetet a földre húzza (0). Ha alacsony, a tranzisztor zár, és az ellenálláson át a kimenet Vcc-n van (1).
- **NAND:** **két sorba kötött** tranzisztor. A kimenet csak akkor 0, ha **mindkettő** vezet, vagyis A = B = 1.
- **NOR:** **két párhuzamosan kötött** tranzisztor. A kimenet 0, ha **bármelyik** vezet.
- **AND és OR.** A kétbemenetű NAND, illetve NOR kimenetére még egy invertert kapcsolunk. Az egyszerűsített modellben így összesen három tranzisztor szükséges.

**Lerajzolható példa – CMOS inverter.** Felül egy pMOS köti a kimenetet a pozitív tápfeszültséghez, alul egy nMOS köti a földhöz. A két gate közös bemenete A.

- Alacsony bemenetnél a pMOS vezet, így a kimenet magas.
- Magas bemenetnél az nMOS vezet, így a kimenet alacsony.

Ezzel megépítettük a **NEM** műveletet. A vezető tranzisztor önmagában tehát nem jelent automatikusan logikai 1-et: az számít, hová kapcsolja a kimenetet.

**CMOS NAND kapu:**

- A **felhúzó** (pMOS) hálózatban **két párhuzamos** pMOS van: ha **bármelyik** bemenet 0, a kimenet a tápfeszültségre kerül.
- A **lehúzó** (nMOS) hálózatban **két soros** nMOS van: a kimenet csak akkor kerül a földre, ha **mindkét** bemenet 1.
- A két ág egymás **duálisa**. A soros kapcsolás párhuzamosra vált. Stabil 0 és 1 bemeneteknél az ideális modellben pontosan az egyik hálózat vezet. Átkapcsoláskor rövid ideig mindkettő vezethet, és a kimeneti kapacitás töltése vagy kisütése is árammal jár.

```mermaid
flowchart TB
    VDD(["+VDD (logikai 1)"]) --- PA["pMOS (A)"]
    VDD --- PB["pMOS (B)"]
    PA --- Y(("Y kimenet"))
    PB --- Y
    Y --- NA["nMOS (A)"]
    NA --- NB["nMOS (B)"]
    NB --- GND(["föld (logikai 0)"])
    classDef p fill:#e3f2fd,stroke:#1565c0,color:#000
    classDef n fill:#fde2c8,stroke:#c0392b,color:#000
    class PA,PB p
    class NA,NB n
```

*CMOS NAND: két párhuzamos pMOS felhúz, ha A = 0 vagy B = 0. Két soros nMOS lehúz, ha A = 1 és B = 1. Így Y = ¬(A·B), összesen 4 tranzisztorral.*

## 2. Elemi logikai kapuk

**A logikai kapu** egy vagy több logikai bemenetből adott függvény szerint kimeneti értéket állít elő. Az alapműveletek a NEM, az ÉS és a megengedő VAGY. A kapu rajzjelén a kis kör (**inverziós gömb**) az adott csatlakozásnál negálást jelöl. A NEM egybemenetű kapu: 0-ból 1-et, 1-ből 0-t készít.

| A | B | AND (ÉS) | OR (VAGY) | NAND (NEM-ÉS) | NOR (NEM-VAGY) | XOR (kizáró VAGY) | XNOR (egyezés) |
|---|---|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

Az **ÉS** akkor ad 1-et, ha mindkét bemenet 1. A **VAGY** esetében legalább az egyik 1. Két bemenetnél az **XOR** pontosan akkor ad 1-et, ha a bemenetek különböznek. Például egybites összeadásnál 1 + 1 binárisan 10: az összegbit 0 (XOR), az átvitelbit 1 (AND). Ez a **félösszeadó**: S = A ⊕ B, C = A·B. Két félösszeadóból és egy VAGY kapuból teljes összeadó lesz, abból pedig többbites összeadó, vagyis az ALU alapja.

Két bemenethez négy bemeneti kombináció tartozik. Mindegyik sor kimenetét kétféleképpen választhatjuk meg, így **2⁴ = 16** különböző kétbemenetű Boole-függvény van. Általánosan $n$ bemenethez $2^n$ sor és $2^{2^n}$ függvény tartozik.

A kapukat lapkákba tokozva gyártják. Az integráltság fokai: SSI (néhány kapu), MSI, LSI, VLSI (milliónyi és milliárdnyi tranzisztor).

### Mit jelent a funkcionális teljesség?

Egy kapukészlet **funkcionálisan teljes**, ha a kapuiból tetszőleges Boole-függvény felépíthető. Ilyen készlet az {ÉS, VAGY, NEM}. A **NAND önmagában is teljes**, ahogy a **NOR önmagában is teljes**. Az AND önmagában például nem tud negálni: ha az egyetlen A bemenetet mindkét lábára kötjük, ismét A-t ad.

NAND-kapukkal ezt a vizsgán három lépésben meg is mutathatod:

1. **NEM:** NAND(A, A) = ¬A. Az összekötött bemenetek miatt A·A = A, majd a kimenet negálódik.
2. **ÉS:** legyen X = NAND(A, B). Ekkor NAND(X, X) = A·B, mert a második kapu visszafordítja az első negálását.
3. **VAGY:** NAND(NAND(A, A), NAND(B, B)) = ¬(¬A·¬B) = A+B. Az utolsó egyenlőség De Morgan törvénye.

```mermaid
flowchart LR
    subgraph OR3["VAGY három NAND-ból"]
        direction LR
        A3(["A"]) --> N1["NAND"]
        A3 --> N1
        B3(["B"]) --> N2["NAND"]
        B3 --> N2
        N1 -- "¬A" --> N3["NAND"]
        N2 -- "¬B" --> N3
        N3 --> Y3(["A + B"])
    end
    subgraph AND2["ÉS két NAND-ból"]
        direction LR
        A2(["A"]) --> M1["NAND"]
        B2(["B"]) --> M1
        M1 -- "¬(AB)" --> M2["NAND"]
        M1 -- "¬(AB)" --> M2
        M2 --> Y2(["A · B"])
    end
    subgraph NOT1["NEM egy NAND-ból"]
        direction LR
        A1(["A"]) --> K1["NAND"]
        A1 --> K1
        K1 --> Y1(["¬A"])
    end
```

NOR esetén ugyanígy NOR(A,A) = ¬A. A NOR kimenetét negálva VAGY-ot kapunk, a két bemenetet előre negálva pedig NOR(¬A,¬B) = A·B. **A teljesség logikai tulajdonság.** A tranzisztorszám a kapcsolástechnikától függ. Például hagyományos statikus komplementer CMOS-ban egy kétbemenetű NAND négy tranzisztorból, egy inverter kettőből áll. Az AND és az OR ott 6 tranzisztor, mert NAND, illetve NOR plusz egy inverter.

Egy további gyakorlópélda: **az XOR négy NAND-ból.** Legyen X = NAND(A, B). Ekkor

$$A \oplus B = \text{NAND}\big(\text{NAND}(A, X),\ \text{NAND}(B, X)\big).$$

**Ellenőrzés.** A 00, 01, 10, 11 bemenetekre X rendre 1, 1, 1, 0. Az utolsó NAND eredménye 0, 1, 1, 0, vagyis pontosan az XOR oszlopa.

## 3. Boole-algebra – hogyan írunk le egy áramkört?

A **Boole-algebra** George Boole (1854) logikai algebrája. Claude Shannon mutatta meg 1938-ban, hogy **kapcsolóhálózatok** (relék, később tranzisztorok) leírására alkalmas. Ez a **kapcsolási algebra**.

A digitális logikában a **kétértékű Boole-algebra** a {0, 1} halmazon értelmezett ÉS, VAGY és NEM műveletekkel, valamint azok azonosságaival írja le a logikai kapcsolatokat.

- Jelölésünkben AB vagy A·B jelentése ÉS, A+B jelentése VAGY, ¬A jelentése NEM. Ezért a Boole-kifejezésben 1+1 = 1.
- Az **igazságtábla** minden bemeneti kombinációhoz megadja a kimenetet. Ha n független bináris bemenet van, a táblának 2ⁿ sora van. Sok változónál ez kényelmetlen, ezért képlettel adjuk meg a függvényt.

| Azonosság | Példa | Mire jó? |
|---|---|---|
| Semleges és elnyelő elem | A·1 = A, A+0 = A, A·0 = 0, A+1 = 1 | Állandó bemenetű kapu egyszerűsítésére. |
| Idempotencia és komplementer | A+A = A, A·A = A, A+¬A = 1, A·¬A = 0 | Ismétlődő vagy egymást kizáró feltételek felismerésére. |
| Felcserélhetőség és csoportosíthatóság | AB = BA, (A+B)+C = A+(B+C) | A tagok átrendezésére. Mindkét tulajdonság az ÉS-re és a VAGY-ra is igaz. |
| Disztributivitás | AB+AC = A(B+C), illetve A+BC = (A+B)(A+C) | Közös feltétel kiemelésére vagy egy kifejezés felbontására. |
| Elnyelés | A+AB = A, illetve A(A+B) = A | A B-t vizsgáló ág elhagyható, mert csak akkor lehet 1, amikor A már 1. |
| Kettős negálás, De Morgan | ¬¬A = A, ¬(AB) = ¬A+¬B, ¬(A+B) = ¬A·¬B | Negálás átvitelére a kapu bemeneteire. Az ÉS és a VAGY eközben felcserélődik. |

**Dualitás:** minden azonosságnak van duálisa, amelyben az ÉS és a VAGY, illetve a 0 és az 1 helyet cserél. Például A+0 = A duálisa A·1 = A.

**De Morgan a rajzon:** a NAND rajzolható úgy is, mint egy **VAGY kapu negált bemenetekkel**, a NOR pedig mint egy **ÉS kapu negált bemenetekkel**. Ez a „buborék-áttolás”: a negálás áttolható a kapu túloldalára, ha közben az ÉS és a VAGY felcserélődik.

**Igazságtáblából kapuhálózat.** A `15_NETCOMP-2022-15.pdf` 2. oldalának példája egy háromváltozós többségi függvény: akkor 1 a kimenet, ha legalább két bemenet 1.

- Az 1-et adó sorok 011, 101, 110 és 111.
- Minden ilyen sorhoz írj egy ÉS-tagot: az 1-es bemenetet önmagában, a 0-st negálva használd.
- A négy tagot VAGY-gyal összekötve **M = ¬A·B·C + A·¬B·C + A·B·¬C + A·B·C**.
- Ugyanezt rövidebben **M = AB+AC+BC** adja: legalább egy bemenetpár mindkét tagja 1.

Ez megmutatja, hogyan lesz a szöveges feladatból igazságtábla, abból képlet, majd kapcsolási rajz. A PDF rajzolási lépései:

1. felírjuk az igazságtáblát;
2. inverterekkel előállítjuk a bemenetek komplemenseit;
3. minden M = 1 sorhoz felveszünk egy ÉS kaput;
4. az ÉS kapukat a megfelelő bemenetekkel vagy komplemensekkel kötjük össze;
5. az ÉS kapuk kimenetét egy VAGY kapuba vezetjük.

A kanonikus alakhoz így 8 kapu kell: 3 NEM, 4 hárombemenetű ÉS és 1 négybemenetű VAGY. Az egyszerűsített `AB + AC + BC` alakhoz 4 kapu elég: 3 kétbemenetű ÉS és 1 hárombemenetű VAGY. Ez már a 4. rész témája, az áramköri ekvivalencia.

- A **négy, egyenként három változót tartalmazó tag** VAGY-a a kanonikus diszjunktív normálforma. Minden 1-et adó sornak külön minterm felel meg. Az `AB + AC + BC` már egyszerűsített alak.
- A **kanonikus konjunktív normálformát** a 0-t adó sorokból képezzük. A 001 sorhoz például az `A + B + ¬C` tag tartozik, mert ez pontosan ezen a soron 0. A teljes alak `M = (A+B+C)(A+B+¬C)(A+¬B+C)(¬A+B+C)`.

**Egyszerűsítés Karnaugh-táblával.** A tábla úgy rendezi a sorokat, hogy a szomszédos cellák **egy** változóban különböznek (Gray-kód). Ezért a szomszédos 1-esek összevonhatók, és a változó, amelyben különböznek, kiesik.

| AB \ C | C = 0 | C = 1 |
|---|---|---|
| **00** | 0 | 0 |
| **01** | 0 | **1** |
| **11** | **1** | **1** |
| **10** | 0 | **1** |

A három átfedő kettes csoport:

- **AB:** a 11-es sor, mindkét oszlop,
- **BC:** a C = 1 oszlop, 01 és 11,
- **AC:** a C = 1 oszlop, 11 és 10.

Az eredmény M = AB + BC + AC, ugyanaz, mint fent. Algebrailag is levezethető, ha az A·B·C tagot többször felhasználjuk (A + A = A): ¬A·B·C + A·B·C = BC, és így tovább.

## 4. Áramköri ekvivalencia – bizonyítás egy példán

**Két kombinációs áramkör funkcionálisan ekvivalens**, ha azonos bemeneti értékek mellett minden lehetséges kombinációra azonosak a megfelelő, beállt kimeneteik. Ez teljes igazságtáblával vagy Boole-algebrai azonosságokkal bizonyítható. Néhány próbabemenet egyezése még kevés, egyetlen eltérő sor viszont már ellenpélda.

**Miért fontos?** A tervezők **kevesebb vagy egyszerűbb kapuval** szeretnék ugyanazt a függvényt megvalósítani. Ez kisebb lapkaterület, alacsonyabb ár, kisebb fogyasztás, gyakran kisebb késleltetés. Esetleg csak egyféle kapu használata (csupa NAND), ami a gyártásban előnyös. A Boole-algebra az eszköz, amellyel ilyen ekvivalens, de olcsóbb áramkört találnak.

Legyen A egy engedélyező jel, B és C pedig két külön kérés. A kimenet akkor legyen aktív, ha van engedély, és legalább az egyik kérés beérkezett.

- Az **első kapcsolás** külön-külön ellenőrzi a két engedélyezett kérést, majd egyesíti őket: F = AB+AC.
- A **második kapcsolás** először a kéréseket egyesíti, aztán ellenőrzi az engedélyt: G = A(B+C).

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

Mind a nyolc sor egyezik. Algebrailag ugyanezt a disztributivitás igazolja.

**Rajzold is le:**

- F-hez két kétbemenetű ÉS kapu kimenetét vezesd egy VAGY kapuba.
- G-hez B-t és C-t vezesd egy VAGY kapuba, annak kimenetét és A-t pedig egy ÉS kapuba.

Így három helyett két kapu elég ugyanahhoz a funkcióhoz. Az alkatrészszám csökkenése területet takaríthat meg. A tényleges késleltetés és fogyasztás a megvalósítástól is függ.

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

**Megjegyzések:**

- **A „beállt” szó fontos.** A két ekvivalens áramkör **átmenetileg** eltérhet, mert a jelek különböző utakon, különböző késleltetéssel érnek a kimenetre. Ilyenkor rövid **tüske** (*glitch*, hazárd) is keletkezhet. A funkcionális ekvivalencia csak a stabil kimenetekre vonatkozik.
- **Sorrendi** (memóriát tartalmazó) áramköröknél az ekvivalenciához az állapotokat is figyelembe kell venni. Az egyszerű igazságtábla-összevetés csak **kombinációs** hálózatokra elég.
- A lapkatervezés programjai az ekvivalenciát automatikusan, formális módszerekkel ellenőrzik, például minden optimalizálás után.

## 5. Gyakori tévedések

Ezek az örökölt jegyzetekben is előfordulnak.

- **„Mind a négy kapu önmagában teljes.”** A felsorolt AND, OR, NAND és NOR közül csak a NAND és a NOR használható önmagában tetszőleges függvényhez. Az ÉS és VAGY műveletekből tetszőlegesen építkezve a bemenet 0-ról 1-re növelése nem csökkentheti a kimenetet. A negálás éppen ezt tenné.
- **A tranzisztorszám a kapcsolástól függ.** Az előadás ellenállásos modelljében a kétbemenetű NAND és NOR 2, az inverterrel kiegészített AND és OR 3 tranzisztoros. A fenti statikus CMOS-megvalósításban egy inverterhez 2, a kétbemenetű NAND vagy NOR kapuhoz 4, az utánuk kapcsolt inverterrel együtt 6 tranzisztor kell.
- **„A kapuknak három kapcsolatuk van a külvilággal: kollektor, bázis, emitter.”** (`15_NETCOMP-2022-15.pdf`, 1. o.) Ez a **bipoláris tranzisztor** három kivezetése, nem a kapué. A kapunak bemenetei és kimenete van, plusz tápfeszültség és föld.
- **„A tranzisztor 3 rétegű félvezető, a bázisfeszültség hatására a p–n átmenet kinyit.”** Ez csak a **bipoláris** tranzisztorra igaz (npn vagy pnp). A mai processzorok **MOSFET**-jeiben a gate feszültsége **csatornát** nyit a source és a drain között. Nincs bázisáram, a vezérlés feszültséggel, szinte áram nélkül történik.
- **A logikai szintek nem univerzális feszültségértékek.** A határokat az eszköz adatlapja adja meg. A köztes sávban nem garantált a bemenet logikai értelmezése.
- **„Az ekvivalens áramkörök ugyanúgy viselkednek.”** Csak **funkcionálisan**, a beállt kimeneteikben. Időzítésben, fogyasztásban és hazárdokban eltérhetnek.
- **„Ha néhány bemenetre egyezik a két áramkör, akkor ekvivalens.”** Kombinációs áramkörnél **mind a 2ⁿ** bemeneti kombinációt ellenőrizni kell, vagy algebrailag bizonyítani. Egyetlen eltérő sor ellenpélda.

## Szóbeli feleletvázlat és önellenőrzés

1. **Tranzisztor:** mondd el, mit vezérel a bemenet. Az inverteren mutasd meg, melyik tranzisztor húzza magasra vagy alacsonyra a kimenetet.
2. **Kapuk:** írd fel az ÉS, VAGY és NEM műveletét. A kétbemenetű táblán mutasd meg a VAGY és az XOR közötti különbséget. **Ellenőrzés:** a 11 sornál térnek el.
3. **Boole-algebra:** magyarázd meg az igazságtábla szerepét. **Próba:** hogyan lesz a 101 sorból ÉS-tag? **Válasz:** A·¬B·C.
4. **Teljesség:** rajzolj invertert egyetlen NAND kapuból, majd VAGY kaput három NAND-ból. Nevezd meg az alkalmazott azonosságot.
5. **Ekvivalencia:** rajzold fel az AB+AC és az A(B+C) kapcsolásokat. Mondd meg, mit bizonyít a nyolc egyező sor, és melyik kapcsoláshoz kell kevesebb kétbemenetű kapu.
6. **Miért a tranzisztor?** Sorolj fel legalább négy tulajdonságot! Miért fontos az erősítés és a jelregenerálás?
7. **CMOS NAND:** rajzold fel a felhúzó és a lehúzó ágat! Miért nem fogyaszt nyugalomban?
8. **Kanonikus alak és egyszerűsítés:** írd fel a többségi függvényt mintermekkel, majd egyszerűsítsd Karnaugh-táblával!
9. **De Morgan:** mutasd meg, hogy a NAND egy negált bemenetű VAGY kapu!
10. **Félösszeadó:** mely kapukból áll, és mi az összeg- és az átvitelbit képlete?

## Források

- [Hivatalos tételsor](../../README.md#netcomp) – `netcomp-2022-hu-221024020330.pdf`, NETCOMP-2022-15. Összevetéshez `15_NETCOMP-2022-15.pdf`, 1–3. o., valamint `15_2022.docx`.
- `02_szam_arch_kapuk-boole-ekviv_sinek1.pdf` – 2–6. o. (kapuk és egyszerűsített kapcsolások), 7–14. o. (többségi függvény és ekvivalencia).
- [MIT Computation Structures – CMOS](https://computationstructures.org/notes/cmos/notes.html), [Kombinációs logika és NAND](https://computationstructures.org/notes/combinational_logic/notes.html).
