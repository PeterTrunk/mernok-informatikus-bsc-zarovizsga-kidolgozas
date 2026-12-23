# SYSTEM-2022-1 – Rendszerek, jelek, vezérlés és szabályozás

**Hivatalos tételszöveg**

> Rendszerek jellemzése, leírási módjaik. Jelek osztályozása. Vezérlés és szabályozás. A szabályozási kör felépítése. A szabályozással szemben támasztott követelmények.

A tételt egy fűtött helyiségen is végig lehet mondani. A szoba hőmérséklete **jel**. A szoba mint **rendszer** a bevitt hőteljesítményre melegedéssel válaszol. Ha a fűtés időprogram szerint működik, az a szobahőmérséklet szempontjából **vezérlés**. Ha a mért szobahőmérséklet alapján módosul a fűtés, **szabályozási kör** jön létre. A kör minőségét például azon látjuk, mennyire pontosan, milyen gyorsan és mekkora túllendüléssel áll be a kívánt hőmérséklet.

## 1. Rendszerek jellemzése és leírási módjai

### Bemenet, állapot, kimenet

**A rendszer** a vizsgálathoz körülhatárolt, egymással kölcsönhatásban álló elemek együttese. Rendszerelméleti szempontból azt vizsgáljuk, milyen választ rendel a rendszer egy adott gerjesztéshez. **A modell** a rendszer célhoz választott egyszerűsített leírása. Ugyanarról a szobáról elég lehet egyetlen átlaghőmérsékletet számolni a fűtés tervezéséhez, míg a hideg sarkok kereséséhez térbeli modell kell.

| Fogalom | Mit jelent? | Példa a szobára |
|---|---|---|
| Bemenet, gerjesztés | A rendszerhatáron kívülről érkező hatás. A befolyásolható bemenet és a külső zavarás szerepe eltér. | A fűtőteljesítményt változtathatjuk. A külső hőmérséklet is hat a szobára. |
| Kimenet, válasz | A vizsgálathoz kiválasztott megfigyelhető mennyiség. | A szobahőmérséklet időbeli alakulása. |
| Állapot | A múlt hatását összefoglaló információ. Determinisztikus modellben az aktuális állapot és az attól az időponttól ismert bemenet együtt meghatározza a további viselkedést. | Az egyszerű modellben a pillanatnyi szobahőmérséklet. Részletesebb modellben a falak hőmérséklete is állapot lehet. |
| Paraméter | A modellt jellemző mennyiség, amely a bemenet, az állapot és a kimenet közötti kapcsolatot befolyásolja. | A hőkapacitás vagy a falakon át történő hőveszteséget jellemző tényező. |

**Miért kell kezdőállapotot megadni?** Két azonos szobát ugyanazzal a teljesítménnyel kezdünk fűteni. Ha az egyik 15 °C-os, a másik 20 °C-os, az első percekben eltérő hőmérsékletet mérünk. A bemenet mindkét esetben ismert, a válasz kiszámításához a kezdeti hőmérséklet is kell.

### A rendszerek osztályozása

Mindegyik sor más tulajdonságot vizsgál. Egy rendszer egyszerre lehet például dinamikus, kauzális, lineáris és időinvariáns.

| Szempont | Fogalom és felismerés | Egyszerű példa |
|---|---|---|
| Bemenetek és kimenetek száma | **SISO** egy bemenet és egy kimenet, **SIMO** egy és több, **MISO** több és egy, **MIMO** több és több. A kiválasztott rendszerhatár számít. | Állandó külső hőmérséklet mellett a fűtőteljesítmény → szobahőmérséklet modell SISO. Ha a külső hőmérsékletet is külön bemenetként változtatjuk, MISO. |
| Idő | **Folytonos idejű** modellben bármely időpillanatban értelmezettek a változók. **Diszkrét idejű** modellben időlépésekben követjük őket. | A szoba fizikája folytonos idejű modellel írható le. A percenként számoló szabályozó diszkrét idejű. |
| Memória | **Statikus** rendszerben a pillanatnyi kimenethez elég a pillanatnyi bemenet. **Dinamikus** rendszernek memóriája van. | Ideális ellenállásnál az adott áram azonnal meghatározza a feszültséget. A szoba fűtés utáni hőmérsékletéhez a korábbi állapota is kell. |
| Okság | **Kauzális** rendszer kimenetét az induló állapot, a jelenlegi és a múltbeli bemenet határozhatja meg. **Akauzális** eljárás jövőbeli mintát is felhasznál. | A tegnapi, mai és holnapi mérés átlaga a mai naphoz rendelve csak utólag számítható ki. |
| Linearitás | **Lineáris** rendszerre érvényes a szuperpozíció, vagyis az additivitás és a homogenitás. Dinamikus rendszer bemenet–kimenet vizsgálatakor ezt zérus kezdőállapotra mondjuk ki. | Ha két bemenetre külön-külön a válasz y₁ és y₂, akkor az a·u₁ + b·u₂ bemenetre a·y₁ + b·y₂ a válasz. A teljesítménykorlátba ütköző fűtőegység telítése nemlineáris. |
| Időeltolás | **Időinvariáns** rendszernél azonos kiindulási feltételek mellett a kísérlet későbbi indítása ugyanúgy eltolt választ ad. **Idővariáns** modellben maga a működési törvény változik az idővel. | Az y(t) = 2u(t) időinvariáns. Az y(t) = t·u(t) idővariáns, pedig mindkét rendszer statikus és lineáris. |
| Meghatározottság | **Determinisztikus** modell egy adott kezdőállapothoz és bemenethez egyértelmű választ rendel. **Sztochasztikus** modell véletlen hatást is tartalmaz, a lehetséges kimeneteket valószínűségekkel jellemzi. | A hőmérleg determinisztikus lehet, a véletlen mérési zajt tartalmazó érzékelőmodell sztochasztikus. |
| Térbeli eloszlás | **Koncentrált paraméterű** modellben véges számú állapot írja le a rendszert. **Elosztott paraméterű** modellben egy mennyiség hely és idő függvénye. | Egyetlen szobahőmérséklet, illetve a fal belsejében helyről helyre változó hőmérséklet. |
| Invertálhatóság | **Invertálható** a bemenet–kimenet kapcsolat, ha a kimenetből az adott feltételek mellett egyértelműen visszakapható a bemenet. | Az y = 2u kapcsolat invertálható. Az y = u² esetén pozitív és negatív bemenet is adhat azonos kimenetet. |
| Stabilitás | **Gerjesztés–válasz (BIBO) stabil** a rendszer, ha bármely korlátos gerjesztésre korlátos választ ad. Ha akár egyetlen korlátos gerjesztésre korlátlan a válasz, a rendszer labilis. Követelményként az 5. fejezet tárgyalja. | Zárt lefolyójú tartályba állandó térfogatáram folyik. A korlátos bemenetre a vízszint korlátlanul nő, ezért az ideális integráló nem BIBO-stabil. |

**Két gyakori szóhasználat.** Az **LTI** a lineáris és időinvariáns rendszer rövidítése. Az ilyen rendszer kimenete időben változhat. A véletlen jeleknél használt **gyenge stacionaritás** más tulajdonságot vizsgál. Ilyenkor a várható érték állandó, az autokovariancia csak a két időpont különbségétől függ.

### Hogyan írhatjuk le ugyanazt a rendszert?

A **fizikai modell** a jelenséget egy másik fizikai elrendezéssel szemlélteti, például egy épület hőáramlását kísérleti modellen vizsgáljuk. A **matematikai modell** változók közötti összefüggéseket ad meg. A **hatásvázlat** blokkokkal és nyilakkal mutatja a részrendszereket és a jel útját. A matematikai leírás megválasztása attól függ, mit akarunk kiszámítani.

| Leírás | Mire ad választ? |
|---|---|
| Statikus jelleggörbe | Adott állandó bemenethez mekkora állandósult kimenet tartozik? Például adott fűtőteljesítmény mellett végül hány fok lesz a szoba? |
| Bemenet–kimenet egyenlet | Hogyan függ a kimenet a gerjesztéstől és annak előzményeitől? Folytonos időben gyakran differenciálegyenlet, diszkrét időben differenciaegyenlet adja meg a kapcsolatot. |
| Állapottérmodell | Milyen belső mennyiségek tárolják a múlt hatását? Az állapotegyenlet az állapot változását, a kimeneti egyenlet a megfigyelhető kimenetet adja meg. |
| Válaszfüggvény | Mi történik egy előírt próbabemenetre? Az egységugrásra kapott válasz az **átmeneti függvény**, az egységimpulzusra adott válasz a **súlyfüggvény**, zérus kezdőállapotból. Az ugrásválaszon leolvasható például a beállás gyorsasága. |
| Átviteli függvény, frekvenciaválasz | Folytonos idejű LTI rendszerben zérus kezdeti feltételekkel G(s) = Y(s)/U(s), ahol U és Y a bemenet és a kimenet Laplace-transzformáltja. Stabil rendszernél G(jω) megadja egy ω körfrekvenciájú szinusz állandósult erősítését és fáziseltolását. |

**A fűtött szoba modellje.** A szoba átlaghőmérséklete T, a külső hőmérséklet Tₖ, a bevitt fűtőteljesítmény P. A szoba hőkapacitása C [J/K], hőveszteségi tényezője H [W/K]. Ha C és H állandó, a hőmérleg:

```text
C · dT/dt = P − H · (T − Tₖ)
```

A jobb oldal a bevitt és a távozó hőteljesítmény különbsége. Ha pozitív, a szoba melegszik. Egyensúlyban a hőmérséklet állandó, így a két teljesítmény azonos. Például H = 100 W/K, Tₖ = 10 °C és P = 1200 W mellett az egyensúlyi szobahőmérséklet 22 °C. A számítás csak az egyensúlyi értéket adja. A felmelegedés idejét a hőtárolás is befolyásolja.

*Bemenet–kimenet nézőpontból* állandó külső hőmérséklet mellett a teljesítmény változása a bemenet, a szobahőmérséklet változása a kimenet. A munkaponttól mért eltérésekre és zérus kezdeti eltérésre az átviteli függvény G(s) = ΔT(s)/ΔP(s) = 1/(Cs + H). *Állapottérben* választhatjuk az x = T állapotot. Ekkor az állapotegyenlet dx/dt = [P − H(x − Tₖ)]/C, a kimeneti egyenlet y = x. Ha a fal hőtárolását külön modellezzük, annak hőmérséklete második állapot lehet, miközben továbbra is csak a levegő hőmérsékletét mérjük.

## 2. Jelek osztályozása

**A jel** információt hordozó mennyiség vagy annak változása. Matematikailag függvényként adjuk meg. Az x(t) egy folytonos időben értelmezett jel, az x[k] egy sorozat k-adik eleme. Az első kérdés az, **mikor értelmezett a jel**, a második az, **milyen értékeket vehet fel**.

| Idő | Értékkészlet | Példa |
|---|---|---|
| Folytonos | Folytonos | A szoba fizikai hőmérséklete ideális analóg jelként. |
| Diszkrét | Folytonos | A hőmérséklet percenként vett ideális mintái, kerekítés előtt. |
| Folytonos | Diszkrét | A fűtés be- vagy kikapcsolt állapota minden időpillanatban, két értékkel modellezve. |
| Diszkrét | Diszkrét | A percenként rögzített, tized fokra kerekített mérési sorozat. A számértékek digitálisan kódolhatók. |

**Mintavételezéskor** időpontokat választunk, egyenletes mintavételnél x[k] = x(k·Tₘ), ahol Tₘ a mintavételi idő. **Kvantáláskor** az értéket az előre megadott szintek egyikére képezzük, például 21,37 °C helyett 21,4 °C-ot rögzítünk. **Kódoláskor** a kiválasztott szintet kódszóval ábrázoljuk. Ez a három külön művelet magyarázza, hogyan kerül egy analóg hőmérőjel a számítógép memóriájába.

| További szempont | Definíció és példa |
|---|---|
| Determinisztikus vagy sztochasztikus | Az előbbi adott szabállyal egyértelműen megadható, például egy ismert szinuszjel. Az utóbbinál az egyes lehetséges időbeli lefutásokat valószínűségi modell jellemzi, például az érzékelő zaját. |
| Periodikus vagy aperiodikus | Periodikus, ha van olyan T > 0, amelyre minden t esetén x(t + T) = x(t). Sorozatnál az eltolás pozitív egész számú minta. Egy szinusz periodikus, egy egyszeri felfűtés hőmérsékletgörbéje aperiodikus. |
| Páros vagy páratlan | Páros, ha x(−t) = x(t), például a koszinusz. Páratlan, ha x(−t) = −x(t), például a szinusz. Egy jel egyik szimmetriával sem feltétlenül rendelkezik. |
| Korlátos vagy korlátlan | Korlátos, ha az abszolút értékét a teljes vizsgált időtartományon felülről korlátozza egy véges szám. A szinusz korlátos, az x(t) = t rámpa a teljes pozitív időtengelyen korlátlan. |
| Belépő jel | A választott kezdőidőpont előtt az értéke végig nulla. A t = 0-ban bekapcsolt fűtőteljesítmény idealizált ugrásjele belépő jel. |
| Abszolút vagy négyzetesen integrálható | **Abszolút integrálható**, ha a jel abszolút értékének integrálja a teljes időtengelyen véges. **Négyzetesen integrálható** (véges energiájú), ha a jel abszolút értékének négyzete integrálható. Sorozatnál az integrál helyett összeget veszünk. Egy tíz másodpercig tartó fűtési impulzus mindkét feltételt teljesíti. A tartósan bekapcsolt fűtés ugrásjele korlátos, de egyiket sem teljesíti. Az abszolút integrálhatóság a Fourier-integrál létezésének elégséges feltétele, lásd a [SYSTEM 3](../SYSTEM-03/SYSTEM-2022-3_Fourier_sor_Fourier_integral_es_Laplace.md) 3. fejezetét. |

## 3. Vezérlés és szabályozás

**Az irányítás** egy folyamat cél szerinti befolyásolása. A két alapforma között a döntő különbség a hatásláncban van. Kövesd végig, hogy az irányított mennyiség tényleges értéke visszajut-e a beavatkozásról döntő elemhez.

| | Vezérlés | Szabályozás |
|---|---|---|
| Hatáslánc | **Nyílt.** A beavatkozást program, parancs vagy mért külső körülmény határozza meg. Az irányított kimenet felől nincs visszacsatolás. | **Zárt.** A mért kimenetet visszavezetjük, összehasonlítjuk a kívánt értékkel, és az eltérés alapján avatkozunk be. |
| Fűtési példa | Az időkapcsoló minden reggel húsz percig működteti a fűtést. | A szobatermosztát a beállított és a mért hőmérséklet alapján kapcsolja a fűtést. |
| Mi történik ablaknyitáskor? | Az időprogram ugyanúgy lefut. A ténylegesen elért hőmérséklet alacsonyabb lehet. | A hőmérséklet esésével eltérés keletkezik. A szabályozó növelheti a fűtést, amíg a rendelkezésre álló teljesítmény engedi. |

**Érzékelő vezérlésben is lehet.** A csak kültéri hőmérő alapján számított fűtőteljesítmény a szobahőmérsékletre nézve vezérlés. A külső hőmérséklet mérésével a várható hőveszteség előre kompenzálható. Ha a berendezés a mért beltéri hőmérsékletet is visszavezeti, a vezérlési ág mellett zárt szabályozási kör is működik.

**Értéktartó szabályozásnál** a cél közel állandó, a fő feladat a zavarások kivédése, például a szoba 22 °C-on tartása hidegfront idején. **Követő szabályozásnál** a cél időben változik, például egy kemencének előírt felfűtési és lehűtési hőmérsékletgörbét kell követnie. Mindkét esetben a mért kimenet zárja a hurkot.

## 4. A szabályozási kör felépítése

Az ábrán a szabályozó és a fizikai beavatkozás külön blokk. Az **e = r − yₘ** képletben r az alapjel, yₘ az érzékelő ellenőrző jele. Az összehasonlításhoz mindkettőt azonos skálán kell kifejezni.

```text
                                                                            d (zavarás)
                                                                            ↓
r → [összehasonlítás] → e → [szabályozó] → [végrehajtó és beavatkozó] → [szakasz] → y
          ↑ (−)                                                                     │
          └── yₘ ─── [érzékelő] ←───────────────────────────────────────────────────┘
```

| Elem vagy jel | Általános feladat | Elektromos szobafűtés |
|---|---|---|
| Alapérték, alapjelképző, alapjel | A kívánt fizikai értéket az alapjelképző összehasonlításra alkalmas r jellé alakítja. | A felhasználó 22 °C-ot állít be, a készülék ezt belső számértékként kezeli. |
| Érzékelő, ellenőrző jel | Az érzékelő megméri a szabályozott jellemzőt, kimenete az yₘ ellenőrző jel. | A hőérzékelő és a mérőelektronika 20,5 °C-nak megfelelő értéket ad. |
| Különbségképző, rendelkező jel | Kivonja az ellenőrző jelet az alapjelből. A különbség a rendelkező jel, más néven hibajel. | Fokban kifejezve e = 22 − 20,5 = +1,5 °C. A szoba hidegebb a kívántnál. |
| Szabályozó, végrehajtó jel | A hibajelből a szabályozási törvény alapján működtetési parancsot állít elő. | Az elektronika nagyobb fűtési teljesítményt kér. |
| Végrehajtó szerv, beavatkozó jel | A parancsot a beavatkozó működtetésére alkalmas fizikai jellé alakítja. | A teljesítményelektronika szabályozza a fűtőszál áramát. |
| Beavatkozó szerv, módosított jellemző | A beavatkozó közvetlenül módosítja a folyamatra ható fizikai mennyiséget. | A fűtőszál az áram hatására hőt ad le. A módosított jellemző a fűtőteljesítmény. |
| Szabályozott szakasz, szabályozott jellemző | A szakasz az irányított folyamat. A szabályozott jellemző az a kimenete, amelyet az előírás szerint szeretnénk alakítani. | A szakasz a fűtött helyiség, az y kimenet a tényleges szobahőmérséklet. |
| Zavaró jellemző, mérési zaj | A zavarás a folyamatot befolyásolja. A mérési zaj az érzékelés útján kerül a visszacsatolt jelbe. | Az ablaknyitás ténylegesen hűti a szobát. Egy elektromos zavar a hőmérő kijelzett értékét is megváltoztathatja. |

**Miért negatív a visszacsatolás?** Ha melegszik a szoba, nő a visszavezetett hőmérséklet. Változatlan alapjelnél emiatt csökken a hibajel, így a szabályozó mérsékelheti a fűtést. A beavatkozás az eltérést csökkentő irányú. A stabil működéshez az erősítést és a folyamat késését is figyelembe kell venni. Ha a fűtőtest sok hőt tárol, a szoba a teljesítmény csökkentése után is tovább melegedhet.

## 5. A szabályozással szemben támasztott követelmények

### Stabilitás

**Aszimptotikus stabilitásnál** egy egyensúlyi állapotból kissé kitérített, majd magára hagyott rendszer az egyensúly közelében marad, és idővel visszatér oda. Egy fűtési kísérletben az alapértéket és a körülményeket rögzítjük, rövid zavarást adunk, majd megszüntetjük. A lecsengő átmeneti eltérés megfelel ennek a viselkedésnek. Egyetlen szépen lecsengő mérés önmagában még nem bizonyítja a rendszer stabilitását minden megengedett feltételre.

**BIBO-stabilitásnál** a bemenet és kimenet kapcsolatát vizsgáljuk, zérus kezdeti állapotból. Bármely **korlátos bemenetre korlátos kimenetet** kell kapni. Az aszimptotikus stabilitás a belső állapot visszatéréséről szól, a BIBO-stabilitás a külső jelek korlátosságáról. Egy kimeneten nem látható belső állapot miatt a két vizsgálat eredménye eltérhet.

### Statikus pontosság, alapjelkövetés és zavarelhárítás

**A maradó szabályozási eltérés** az átmeneti folyamat lecsengése után megmaradó különbség. Pontos, egységnyi visszacsatolás és állandó alapjel esetén e∞ = r − y∞. Ha a cél 22 °C, a szoba pedig 21,8 °C-on állandósul, a maradó eltérés +0,2 °C. A követelmény megadhat nulla hibát vagy megengedett tűrést.

Két külön kísérletet érdemes elképzelni. **Alapjelkövetéskor** változatlan külső körülmények között átállítjuk a kívánt hőmérsékletet, és vizsgáljuk a követést. **Zavarelhárításkor** a kívánt érték marad 22 °C, viszont lehűl a kinti levegő. Ekkor azt figyeljük, helyreáll-e a szoba hőmérséklete, mekkora eltéréssel és mennyi idő alatt.

### Dinamikus viselkedés

Ugrásszerű alapjelváltozás után az **ugrásválasz** görbéjén a vízszintes tengely az idő, a függőleges a kimenet. Jelöljük be a kezdeti értéket, a végértéket, a legmagasabb pontot és a végérték körüli tűréssávot.

| Jellemző | Hogyan olvasd le pozitív ugrásnál? |
|---|---|
| Felfutási idő | Gyakori meghatározás a teljes kimeneti változás 10%-ától 90%-áig eltelt idő. A kapott rövid jegyzet a gerjesztés kezdetétől a 90%-os szint első eléréséig mér. Mindig mondd meg, melyik meghatározást használod. |
| Csúcsidő | A gerjesztés kezdetétől az első túllendülési csúcsig eltelt idő. Monoton beállásnál ilyen csúcs nincs. |
| Maximális túllendülés | A csúcs és az állandósult érték különbsége. Százalékosan ezt a teljes kimeneti változás nagyságához viszonyítjuk. |
| Beállási idő vagy szabályozási idő | A gerjesztés kezdetétől addig az időpontig tart, amelytől kezdve a válasz **végig** a megadott tűréssávban marad. A sávot is közölni kell, például ±0,1 °C vagy a teljes változás ±2%-a. |
| Lengések, csillapítás | A lecsengő lengések amplitúdója egyre kisebb. A hosszan tartó lengés növelheti a beállási időt, a túl nagy csúcsérték pedig a technológia megengedett határát sértheti. |

**Példa egy mérés kiértékelésére.** A célhőmérséklet 20 °C-ról 22 °C-ra ugrik. A szoba kezdetben 20 °C-os, végül eléri a 22 °C-ot. A mérés során 20,2 °C-ot a 2. percben, 21,8 °C-ot a 10. percben ér el először. A csúcs 22,4 °C a 14. percben. A 22 ± 0,1 °C-os sávban a 23. perctől marad végig.

- A 10–90%-os felfutási idő **10 − 2 = 8 perc**. A kezdettől a 90%-os szintig **10 perc** telt el.
- A maximális túllendülés **0,4 °C**, a 2 °C-os teljes változáshoz viszonyítva **20%**. A csúcsidő **14 perc**.
- A beállási idő a megadott sávval **23 perc**, a maradó hiba **0 °C**. A rendszer tehát pontosan állt be, miközben az átmenet során jelentősen túlfűtött.

### Robusztusság és fizikai korlátok

**Robusztus** a szabályozás, ha a rendszerparaméterek megadott tartományú változása és a modell bizonytalansága mellett is stabil marad, és teljesíti az előírt minőségi követelményeket. A szoba hőveszteségi tényezőjét becsléssel kapjuk. Ha a valós érték 15%-kal nagyobb, ugyanazzal a szabályozóval is ellenőrizni kell a pontosságot és a beállást.

A **zavarelhárítás** a folyamatot érő külső hatás kezelését vizsgálja, a **robusztusság** azt is, mi történik, ha maga a szakasz eltér a tervezéskor feltételezettől. A beavatkozó teljesítménye mindkettőt korlátozza. A korábbi példában 22 °C fenntartásához 10 °C-os külső hőmérsékletnél 1200 W kellett. Ha a fűtőtest legfeljebb 1000 W-ot ad le, az egyensúly legfeljebb 20 °C. Itt a kívánt alapérték eléréséhez nagyobb rendelkezésre álló teljesítmény vagy kisebb hőveszteség szükséges.

## Rövid szóbeli feleletvázlat

1. **Rendszer és modell.** Határold meg a rendszerhatárt, a bemenetet, az állapotot és a kimenetet. A szobán indokold meg, miért dinamikus és kauzális. Mondd ki a linearitás és az időinvariancia próbáját.
2. **Leírási módok.** A hőmérlegből mutasd meg, mit ad az egyensúlyi összefüggés, a differenciálegyenlet és az állapottérmodell. Említsd az ugrásválaszt és az átviteli függvény feltételeit.
3. **Jel.** Rajzolj két tengelyt a csoportosításhoz fejben vagy papíron: idő és értékkészlet. Adj mind a négy esetre példát. Magyarázd meg a mintavételezést és a kvantálást.
4. **Irányítás.** Hasonlítsd össze az időkapcsolót és a szobatermosztátot. Mondd meg, melyik mennyiség visszavezetése zárja a hurkot.
5. **Szabályozási kör.** Rajzold fel emlékezetből az előremenő ágat és a mérési ágat. Írd fel az e = r − yₘ képletet, és mutasd meg az ábrán, hol hat az ablaknyitás.
6. **Követelmények.** Magyarázd meg a stabilitást, a statikus pontosságot, a dinamikus viselkedést és a robusztusságot. Az ugrásválaszon mutasd meg a túllendülést és a végleges sávba kerülést.

## Szóbeli ellenőrző kérdések

| Kérdés | Mit tartalmazzon a válaszod? |
|---|---|
| Mit tudsz meg a szoba statikus jelleggörbéjéből, és mihez kell dinamikus modell? | Az egyensúlyi hőmérsékletet a jelleggörbéből, a felmelegedés időbeli menetét a dinamikus modellből kapod. |
| Lehet-e időinvariáns rendszer dinamikus? | Igen. Az állandó paraméterű szobamodell tárol hőt, de azonos feltételekkel később indítva ugyanazt az eltolt választ adja. |
| Mi a különbség egy állapot és egy paraméter között? | A hőmérséklet a múlt hatását hordozó állapot, a hőkapacitás a változás ütemét meghatározó paraméter. |
| Miért nem elegendő egy jelről azt mondani, hogy „diszkrét”? | Meg kell nevezni, hogy az időpontok, az értékszintek vagy mindkettő diszkrét. |
| Visszacsatolás-e, ha a szoba hőmérsékletét csak eltároljuk? | A naplózás önmagában megfigyelés. Szabályozáshoz a mért értéknek befolyásolnia kell a beavatkozást. |
| Miben különbözik a hibajel az ellenőrző jeltől? | Az ellenőrző jel a mért kimenetet képviseli. A hibajel az alapjel és az ellenőrző jel különbsége. |
| Mi történik, ha a hőmérő tartósan 1 °C-kal többet mutat? | Ha a kör a mért értéket pontosan 22 °C-ra állítja, a tényleges hőmérséklet 21 °C. Nulla mért hibajel mellett is lehet fizikai eltérés. |
| Az első sávba lépés már a beállási idő végét jelenti? | Csak ha a jel utána végig a sávban marad. Túllendülés után ismét kiléphet belőle. |
| Egy szabályozás stabil és pontos. Mit kérdeznél még a minőségéről? | Mennyi a felfutási és beállási idő, mekkora a túllendülés, hogyan hárítja el a zavarást, és teljesíti-e mindezt paraméterváltozás mellett is? |

## Források és célzott visszaolvasás

A fenti kidolgozás a hivatalos tétel mind az öt részét tartalmazza. Első tanuláshoz önállóan használható. A helyi anyagok közül az alábbi részekkel érdemes összevetni a saját rajzodat és a definíciókat.

| Mit keresel? | Helyi forrás |
|---|---|
| A vizsga pontos követelménye | `system-2022-hu-221024020746.pdf`, 1. PDF-oldal, SYSTEM-2022-1. [Hivatalos tételsor](../../README.md#system) |
| A szabályozási kör egyetemi ábrája és magyar szakkifejezései | Jancskárné Anweiler Ildikó: *Szabályozástechnika*. A 24. PDF-oldalon az 5. ábra, a 25–27. PDF-oldalon a jelek részletes magyarázata. A 35–36. PDF-oldalon az egyes rendszerleírások és az egytárolós tag szerepelnek. A nyomtatott oldalszám ezeknél néggyel kisebb. `REjegyzet_csak_saját_használatra.pdf` |
| Jel és rendszer osztályozása | Kuczmann Miklós: *Jelek és rendszerek*, `Jelek_es_rendszerek.pdf`. 10–12. oldal az idő és értékkészlet szerinti négy esetre, 27–29. oldal a további jeltulajdonságokra (az abszolút és a négyzetes integrálhatóság a 29. oldalon), 30–34. oldal a rendszerekre (a BIBO-stabilitás a 34. oldalon). |
| Gyors ismétlés | A kapott ötoldalas változat, `1_SYSTEM-2022-1.pdf`: az 1–3. oldal az osztályozást, a 4. oldal a szabályozási kört, a 4–5. oldal a minőségi követelményeket mutatja. Az 5. oldalon találod a tárgyban használt 90%-os felfutásiidő-meghatározást. |
| Korábbi kidolgozások összevetéshez | A Szöllősi-gyűjtemény (`ilide.info-szollosi-15-pr_c9eb30fb800722deb7d10629dd24b5bd.pdf`) 3–5. oldala kapcsolódik ehhez a tételhez, a 6. oldalon kezdődnek a modelltípusok. A kapott Word-kidolgozás (`1_2022.docx`) rendszerleírási felsorolásából a fenti jegyzet a tételhez szükséges modelleket bontja ki. A Word szerint a különbségképző az ellenőrző jelet állítja elő. Helyesen az alapjel és az ellenőrző jel különbségét, a rendelkező jelet képzi, ahogy a 4. fejezet táblázata írja. |
