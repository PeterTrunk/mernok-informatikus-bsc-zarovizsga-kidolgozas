# NETCOMP-2022-15 – Tranzisztorok, logikai kapuk, Boole-algebra és áramköri ekvivalencia

> A tranzisztorok mely tulajdonsága teszi őket alkalmassá arra, hogy a számítógépek elemi komponensei lehessenek? Mik az elemi kapuk, mi a Boole-algebra? Mi az áramköri ekvivalencia?

## 1. Hogyan lesz a tranzisztorból logikai kapcsoló?

**A tranzisztor elektromosan vezérelhető kapcsolóként használható.** Egy vezérlőjel hatására az áramút vezető és lezárt állapot között válthat. A kapcsolás gyors, az eszköz kicsi, és sok ilyen elem integrálható egyetlen lapkára. A kapcsolók megfelelő összekötésével olyan áramkört építhetünk, amelynek kimenetén a bemenetektől függően alacsony vagy magas feszültség jelenik meg. Ehhez a két feszültségtartományhoz rendeljük a logikai 0-t és 1-et.

**Miért tartományokról beszélünk?** A feszültség fizikai mennyiség, folytonosan változik. Egy kapu meghatározott határok között alacsonynak vagy magasnak érzékeli a bemenetét. Ezért egy kisebb zavar még megőrizheti a logikai értéket. A konkrét határok a tápfeszültségtől és az alkalmazott logikai családtól függenek. A kapcsolásnak terjedési késleltetése is van, vagyis a helyes kimenet a bemenet változása után kis idővel áll be.

**Két tranzisztortípus a felelethez.** A bipoláris tranzisztor (BJT) elektródái a bázis, a kollektor és az emitter. Kapcsolóüzemben a bázis vezérlésével lezárt vagy vezető állapotot hozunk létre. A MOSFET elektródái közül a digitális kapcsolás megértéséhez a gate, source és drain fontos: a gate és a source közötti feszültség vezérli a source és drain közötti csatornát. A CMOS logika egymást kiegészítő nMOS és pMOS tranzisztorokat használ.

**Lerajzolható példa – CMOS inverter.** Felül egy pMOS köti a kimenetet a pozitív tápfeszültséghez, alul egy nMOS köti a földhöz. A két gate közös bemenete A. Alacsony bemenetnél a pMOS vezet, így a kimenet magas. Magas bemenetnél az nMOS vezet, így a kimenet alacsony. Ezzel megépítettük a **NEM** műveletet. A vezető tranzisztor önmagában tehát nem jelent automatikusan logikai 1-et: az számít, hová kapcsolja a kimenetet.

## 2. Elemi logikai kapuk

**A logikai kapu** egy vagy több logikai bemenetből adott függvény szerint kimeneti értéket állít elő. Az alapműveletek a NEM, az ÉS és a megengedő VAGY. A kapu rajzjelén a kis kör az adott csatlakozásnál negálást jelöl. A NEM egybemenetű kapu: 0-ból 1-et, 1-ből 0-t készít.

| A | B | AND (ÉS) | OR (VAGY) | NAND (NEM-ÉS) | NOR (NEM-VAGY) | XOR (kizáró VAGY) | XNOR (egyezés) |
|---|---|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

Az **ÉS** akkor ad 1-et, ha mindkét bemenet 1. A **VAGY** esetében legalább az egyik 1. Két bemenetnél az **XOR** pontosan akkor ad 1-et, ha a bemenetek különböznek. Például egybites összeadásnál 1 + 1 binárisan 10: az összegbit 0 (XOR), az átvitelbit 1 (AND).

### Mit jelent a funkcionális teljesség?

Egy kapukészlet **funkcionálisan teljes**, ha a kapuiból tetszőleges Boole-függvény felépíthető. Ilyen készlet az {ÉS, VAGY, NEM}. A **NAND önmagában is teljes**, ahogy a **NOR önmagában is teljes**. Az AND önmagában például nem tud negálni: ha az egyetlen A bemenetet mindkét lábára kötjük, ismét A-t ad.

NAND-kapukkal ezt a vizsgán három lépésben meg is mutathatod:

1. **NEM:** NAND(A, A) = ¬A. Az összekötött bemenetek miatt A·A = A, majd a kimenet negálódik.
2. **ÉS:** legyen X = NAND(A, B). Ekkor NAND(X, X) = A·B, mert a második kapu visszafordítja az első negálását.
3. **VAGY:** NAND(NAND(A, A), NAND(B, B)) = ¬(¬A·¬B) = A+B. Az utolsó egyenlőség De Morgan törvénye.

NOR esetén ugyanígy NOR(A,A) = ¬A. A NOR kimenetét negálva VAGY-ot kapunk, a két bemenetet előre negálva pedig NOR(¬A,¬B) = A·B. **A teljesség logikai tulajdonság.** A tranzisztorszám a kapcsolástechnikától függ. Például hagyományos statikus komplementer CMOS-ban egy kétbemenetű NAND négy tranzisztorból, egy inverter kettőből áll.

## 3. Boole-algebra – hogyan írunk le egy áramkört?

A digitális logikában a **kétértékű Boole-algebra** a {0, 1} halmazon értelmezett ÉS, VAGY és NEM műveletekkel, valamint azok azonosságaival írja le a logikai kapcsolatokat. Jelölésünkben AB vagy A·B jelentése ÉS, A+B jelentése VAGY, ¬A jelentése NEM. Ezért a Boole-kifejezésben 1+1 = 1. Az **igazságtábla** minden bemeneti kombinációhoz megadja a kimenetet. Ha n független bináris bemenet van, a táblának 2ⁿ sora van.

| Azonosság | Példa | Mire jó? |
|---|---|---|
| Semleges és elnyelő elem | A·1 = A, A+0 = A, A·0 = 0, A+1 = 1 | Állandó bemenetű kapu egyszerűsítésére. |
| Idempotencia és komplementer | A+A = A, A·A = A, A+¬A = 1, A·¬A = 0 | Ismétlődő vagy egymást kizáró feltételek felismerésére. |
| Felcserélhetőség és csoportosíthatóság | AB = BA, (A+B)+C = A+(B+C) | A tagok átrendezésére. Mindkét tulajdonság az ÉS-re és a VAGY-ra is igaz. |
| Disztributivitás | AB+AC = A(B+C), illetve A+BC = (A+B)(A+C) | Közös feltétel kiemelésére vagy egy kifejezés felbontására. |
| Elnyelés | A+AB = A | A B-t vizsgáló ág elhagyható, mert csak akkor lehet 1, amikor A már 1. |
| Kettős negálás, De Morgan | ¬¬A = A, ¬(AB) = ¬A+¬B, ¬(A+B) = ¬A·¬B | Negálás átvitelére a kapu bemeneteire. Az ÉS és a VAGY eközben felcserélődik. |

**Igazságtáblából kapuhálózat.** A kapott PDF 2. oldalának példája egy háromváltozós többségi függvény: akkor 1 a kimenet, ha legalább két bemenet 1. Az 1-et adó sorok 011, 101, 110 és 111. Minden ilyen sorhoz írj egy ÉS-tagot: az 1-es bemenetet önmagában, a 0-st negálva használd. A négy tagot VAGY-gyal összekötve **M = ¬A·B·C + A·¬B·C + A·B·¬C + A·B·C**. Ugyanezt rövidebben **M = AB+AC+BC** adja: legalább egy bemenetpár mindkét tagja 1. Ez megmutatja, hogyan lesz a szöveges feladatból igazságtábla, abból képlet, majd kapcsolási rajz.

## 4. Áramköri ekvivalencia – bizonyítás egy példán

**Két kombinációs áramkör funkcionálisan ekvivalens**, ha azonos bemeneti értékek mellett minden lehetséges kombinációra azonosak a megfelelő, beállt kimeneteik. Ez teljes igazságtáblával vagy Boole-algebrai azonosságokkal bizonyítható. Néhány próbabemenet egyezése még kevés, egyetlen eltérő sor viszont már ellenpélda.

Legyen A egy engedélyező jel, B és C pedig két külön kérés. A kimenet akkor legyen aktív, ha van engedély, és legalább az egyik kérés beérkezett. Az **első kapcsolás** külön-külön ellenőrzi a két engedélyezett kérést, majd egyesíti őket: F = AB+AC. A **második kapcsolás** először a kéréseket egyesíti, aztán ellenőrzi az engedélyt: G = A(B+C).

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

Mind a nyolc sor egyezik. Algebrailag ugyanezt a disztributivitás igazolja. **Rajzold is le:** F-hez két kétbemenetű ÉS kapu kimenetét vezesd egy VAGY kapuba. G-hez B-t és C-t vezesd egy VAGY kapuba, annak kimenetét és A-t pedig egy ÉS kapuba. Így három helyett két kapu elég ugyanahhoz a funkcióhoz. Az alkatrészszám csökkenése területet takaríthat meg. A tényleges késleltetés és fogyasztás a megvalósítástól is függ.

## Szóbeli feleletvázlat és önellenőrzés

1. **Tranzisztor:** mondd el, mit vezérel a bemenet. Az inverteren mutasd meg, melyik tranzisztor húzza magasra vagy alacsonyra a kimenetet.
2. **Kapuk:** írd fel az ÉS, VAGY és NEM műveletét. A kétbemenetű táblán mutasd meg a VAGY és az XOR közötti különbséget. **Ellenőrzés:** a 11 sornál térnek el.
3. **Boole-algebra:** magyarázd meg az igazságtábla szerepét. **Próba:** hogyan lesz a 101 sorból ÉS-tag? **Válasz:** A·¬B·C.
4. **Teljesség:** rajzolj invertert egyetlen NAND kapuból, majd VAGY kaput három NAND-ból. Nevezd meg az alkalmazott azonosságot.
5. **Ekvivalencia:** rajzold fel az AB+AC és az A(B+C) kapcsolásokat. Mondd meg, mit bizonyít a nyolc egyező sor, és melyik kapcsoláshoz kell kevesebb kétbemenetű kapu.

## Helyi források

- [Hivatalos NETCOMP-tételsor](../../README.md#netcomp), NETCOMP-2022-15.
- Kapott PDF (helyi forrás). A 2. oldal a többségi függvényt és a NAND/NOR megvalósításokat, a 3. oldal az ekvivalens kapcsolásokat mutatja.
- Kapott Word-kidolgozás (helyi forrás). A kapujelek és az igazságtáblák együtt gyakorolhatók, az utolsó ábrán az ekvivalencia két megvalósítása látszik. A teljességhez és a tranzisztorszámhoz a fenti pontosított definíciókat használd.
