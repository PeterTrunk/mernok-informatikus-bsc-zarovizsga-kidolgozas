# SYSTEM-2022-2 – Lineáris rendszermodellek, vizsgálójelek és átviteli függvény

> **Hivatalos tétel.** Lineáris rendszermodellek: bemenet/kimenet modellek és tulajdonságaik. Vizsgáló jelek és tulajdonságaik. Nevezetes válaszfüggvények. Az átviteli függvény. Rendszervizsgálat idő- és operátortartományban.

**A tétel alapkérdése:** ha ismerjük a rendszer viselkedését egy egyszerű próbajelre, hogyan számolhatjuk ki a válaszát más bemenetre? Lineáris, időinvariáns rendszerben az egységimpulzusra adott válaszból bármely alkalmas bemenőjelhez felépíthető a nyugalomból induló válasz. Időtartományban ezt a műveletet **konvolúciónak** nevezzük. Laplace-transzformáció után ugyanezt egy szorzással végezzük el.

## 1\. Bemenet–kimenet modell

A bemenet–kimenet modell a rendszerre ható **gerjesztés**, u(t), és a megfigyelhető **válasz**, y(t), kapcsolatát írja le. Egy fűtött szobában például a fűtőteljesítmény változása lehet a bemenet, a hőmérséklet változása a kimenet. A modell megadásához nem szükséges a falak és a bútorok hőmérsékletét külön belső változóként szerepeltetni. Gyakran egy munkaponttól mért eltérésekkel dolgozunk. A nulla kezdeti hőmérséklet-eltérés ekkor azt jelenti, hogy a szoba kezdetben a munkaponti hőmérsékleten van.

|Tulajdonság|Mit jelent, és hogyan ismerjük fel?|
|-|-|
|Egy bemenet, egy kimenet (SISO)|Egy gerjesztés és egy válasz közötti kapcsolatot vizsgálunk. A többi külső hatást a kísérlet során rögzíthetjük.|
|Linearitás|Zérus kezdeti állapotból, ha u₁ válasza y₁ és u₂ válasza y₂, akkor a·u₁ + b·u₂ válasza a·y₁ + b·y₂. Ez a szuperpozíció, az összeadhatóság és a skálázhatóság együtt.|
|Időinvariancia|Ugyanolyan kiindulási feltételekkel a gerjesztést később indítva ugyanazt a válaszalakot kapjuk, ugyanannyival később. A lineáris, időinvariáns rendszer rövidítése LTI.|
|Folytonos idő|A modell az időt folytonos változóként kezeli. A jelnek ettől még lehet ugrása.|
|Kauzalitás|Az adott pillanat válaszát a kezdeti állapot, valamint a jelenlegi és korábbi bemenetek határozhatják meg. Egy későbbi bekapcsolás nem befolyásolja a mostani hőmérsékletet.|

Véges rendű, koncentrált paraméterű, folytonos idejű LTI rendszer gyakori leírása az **állandó együtthatós lineáris differenciálegyenlet**:

$$
a_n y^{(n)} + \cdots + a_1 \dot y + a_0 y
= b_m u^{(m)} + \cdots + b_1 \dot u + b_0 u.
$$

A pont az idő szerinti első deriváltat jelöli, a felső zárójeles index a deriválás rendjét. A legmagasabb szereplő kimeneti derivált rendje **n**. Az egyenlet megoldásához a gerjesztés mellett a kezdeti feltételeket is meg kell adni. A tanult, fizikailag megvalósítható racionális átviteli modelleknél általában m ≤ n. A linearitást a változók és deriváltjaik lineáris kombinációja, az időinvarianciát itt az együtthatók állandósága fejezi ki. A stabilitást külön kell vizsgálni.

**Miért emeljük ki a kezdeti állapotot?** A teljes válasz két összetevője a kezdeti állapotból nulla bemenet mellett létrejövő **szabad válasz**, illetve a bemenet által zérus kezdeti állapotból létrehozott **gerjesztett válasz**. Az átviteli függvénnyel önmagában az utóbbit számítjuk. Egy korábban felfűtött szoba kikapcsolt fűtés mellett is hűlhet.

## 2\. Vizsgálójelek és tulajdonságaik

A vizsgálójel előre ismert bemenet. A mért válasz alakjából következtethetünk a megfelelő modell típusára, becsülhetjük a paramétereit, vagy ellenőrizhetjük a már felállított modellt. A táblázatban ε(t) az egységugrás. A bekapcsolás időpontja t = 0, a felsorolt belépő jelek előtte nullák.

|Vizsgálójel|Alak és jellemző tulajdonság|Mit vizsgálunk vele?|
|-|-|-|
|**Egységimpulzus**, δ(t)|Ideális, a nulla időpontra koncentrált, egységnyi **területű** impulzus. Matematikailag általánosított függvény. **Kiválasztó tulajdonság:** ha x folytonos t₀-ban, akkor x(t)·δ(t − t₀) = x(t₀)·δ(t − t₀). A szorzat integrálja a teljes időtengelyen x(t₀). A nulla időpontbeli δ(t) Laplace-képe 1.|Egy rövid lökés hatásának időbeli lefolyását.|
|**Négyszögimpulzus**|Egyszer kapcsol be és egyszer ki. Ha szélessége Δ, magassága 1/Δ, területe 1. Δ csökkentésével az egységimpulzust közelíti.|Véges idejű terhelést modellez. Az impulzusközelítéshez rövid idő és megfelelően nagy amplitúdó szükséges.|
|**Egységugrás**, ε(t)|Bekapcsolás előtt 0, utána tartósan 1. Laplace-képe 1/s.|Hirtelen alapjel- vagy terhelésváltozást. A válaszon látható a beállás gyorsasága és az esetleges túllendülés.|
|**Egységsebesség-ugrás**, rámpa|r(t) = t·ε(t). Bekapcsolástól egységnyi meredekséggel nő. Laplace-képe 1/s².|Állandó sebességgel változó előírás követését, például egyenletes pozícióváltozást.|
|**Egységgyorsulás-ugrás**|q(t) = (t²/2)·ε(t). Meredeksége idővel nő, második deriváltja t > 0 esetén 1. Laplace-képe 1/s³.|Egyenletesen gyorsuló mozgás követését.|
|**Szinuszos jel**|A·sin(ωt + φ), ahol A az amplitúdó, ω a körfrekvencia, φ a kezdőfázis.|Stabil LTI rendszer állandósult szinuszos válaszának amplitúdója és fázisa mérhető különböző frekvenciákon.|

**Emlékezeti kapcsolat.** A belépő jeleket időben egymás után integrálva ezt kapjuk: **impulzus → ugrás → rámpa → parabola**. A parabola képletében az 1/2 onnan jön, hogy t integrálja t²/2. A rövid négyszögimpulzus és az ismétlődő négyszögjel eltérő kísérletet jelent.

## 3\. Nevezetes válaszfüggvények

A válaszfüggvény a **kimenet időfüggvénye** egy meghatározott bemenetre, zérus kezdeti állapot mellett. Két elnevezést kell biztosan tudni.

|Bemenet|Kimenet neve és jelölése ebben a jegyzetben|Mit mond el?|
|-|-|-|
|Egységimpulzus δ(t)|**Súlyfüggvény**, impulzusválasz, w(t)|Milyen erősen érvényesül egy korábbi, pillanatszerű gerjesztés hatása az egyes későbbi időpontokban?|
|Egységugrás ε(t)|**Átmeneti függvény**, egységugrás-válasz, v(t)|Hogyan reagál a rendszer egy tartósan bekapcsolt egységnyi bemenetre?|

A jelölés a tankönyvé és a kapott jegyzeté. A [SYSTEM 4](../SYSTEM-04/SYSTEM-2022-4_Tipikus_dinamikus_tagok.md) más betűket használ. Az átmeneti függvény itt v(t), ott h(t). A súlyfüggvény itt w(t), ott g(t).

Kauzális LTI rendszerben **v az impulzusválasz idő szerinti integrálja**, és **w az átmeneti függvény deriváltja**. A nulla időpontbeli esetleges ugrást is figyelembe véve:

$$
v(t)=\int_{0^-}^{t} w(\tau)\,d\tau, \qquad w(t)=\frac{dv(t)}{dt}.
$$

Ez azért működik, mert az egységugrás egymás után érkező impulzusok összegeként építhető fel, és a rendszer az eltolt impulzusokra eltolt válaszokat ad. Ha a bemenet egy kétszer akkora ugrás, a kimenet 2v(t). A rámpára adott válasz v(t) integrálásával, az egységgyorsulás-ugrásra adott válasz újabb integrálással kapható meg.

## 4\. Átviteli függvény

Az átviteli függvény a **kimenet és a bemenet Laplace-transzformáltjának hányadosa zérus kezdeti feltételek mellett**, LTI rendszerben. Jelölje U(s) a bemenet, Y(s) a kimenet transzformáltját. Ekkor

$$
G(s)=\frac{Y(s)}{U(s)},\qquad Y(s)=G(s)U(s).
$$

Az átviteli függvény a rendszert jellemzi, a konkrét kísérletet az U(s) tényező választja ki. Egységimpulzusnál U(s) = 1, így **G(s) a súlyfüggvény Laplace-transzformáltja**. Egységugrásnál U(s) = 1/s, ezért az **átmeneti függvény transzformáltja G(s)/s**.

Zérus kezdeti feltételekkel a differenciálegyenletben a k-adik deriválásnak az operátortartományban sᵏ-val szorzás felel meg. Az első fejezet egyenletéből tehát:

$$
G(s)=\frac{b_m s^m+\cdots+b_1s+b_0}{a_n s^n+\cdots+a_1s+a_0}.
$$

Az egyszerűsített tört **nevezőjének gyökei a pólusok**, számlálójának gyökei a **zérusok**. Egy p pólushoz az időtartományban exponenciális viselkedés kapcsolódik. Negatív valós rész lecsengést, komplex póluspár lengő összetevőt eredményezhet. Kauzális, proper racionális átviteli függvénynél a bemenet–kimenet rendszer BIBO-stabil, ha minden pólusa a nyílt bal félsíkban van. Egy csillapodó lengés tehát összeegyeztethető a stabilitással. Stabil rendszerben G(0) a statikus erősítés: megadja az állandósult kimeneti változás és a bemeneti ugrás arányát.

## 5\. Ugyanaz a feladat idő- és operátortartományban

**Időtartományban** megoldhatjuk a differenciálegyenletet a kezdeti feltételekkel. Ha a rendszer nyugalomból indul és ismert a súlyfüggvény, a belépő u(t) bemenethez a konvolúció is megadja a választ:

$$
y(t)=\int_0^t w(t-\tau)u(\tau)\,d\tau.
$$

Az integrálban τ egy **korábbi gerjesztési időpont**, t a **megfigyelés időpontja**. A korábbi u(τ) bemeneti érték súlyát az szabja meg, hogy azóta mennyi idő telt el. Ez az eltelt idő t − τ, ezért szerepel a képletben w(t − τ). Az összes korábbi hozzájárulást összegezzük.

**Operátortartományban** felírjuk G(s)-t és a kiválasztott bemenet U(s) transzformáltját, kiszámítjuk a szorzatukat, majd inverz Laplace-transzformációval visszatérünk az időfüggvényhez. A konvolúció itt közönséges szorzássá alakul.

### Kidolgozott példa – a fűtés teljesítményének megemelése

A SYSTEM 1 szobamodelljét használjuk állandó külső hőmérséklettel. Legyen u a fűtőteljesítmény változása kW-ban, y a hőmérséklet változása °C-ban, az időt percben mérjük. A példa modellje **2·dy/dt + y = 3u**. Az időállandó 2 perc, a statikus erősítés 3 °C/kW. Kezdetben y = 0. A fűtőteljesítményt t = 0-ban tartósan 1 kW-tal megemeljük.

1. **Időtartomány.** Bekapcsolás után u = 1, így 2·dy/dt + y = 3. Állandósult állapotban a derivált nulla, tehát a végérték 3 °C. Az állandó megoldáshoz a homogén egyenlet megoldását adva y(t) = 3 + c·exp(−t/2). A kezdeti y(0) = 0 alapján c = −3. Így **y(t) = 3·\[1 − exp(−t/2)]** a bekapcsolástól.
2. **Operátortartomány.** Az egyenlet transzformáltja (2s + 1)Y(s) = 3U(s), tehát G(s) = 3/(2s + 1). Az ugrásra Y(s) = 3/\[s(2s + 1)]. Egyszerű törtekre bontva **Y(s) = 3/s − 3/(s + 1/2)**. A két tag inverze 3 és −3·exp(−t/2), vagyis visszakaptuk ugyanazt az időfüggvényt.
3. **Ellenőrzés a súlyfüggvénnyel.** Az átmeneti függvény deriváltja **w(t) = 1,5·exp(−t/2)** a bekapcsolás után, előtte nulla. Egységugrásnál a konvolúció ennek 0-tól t-ig vett integrálját adja, vagyis ismét 3·\[1 − exp(−t/2)] az eredmény.
4. **Fizikai értelmezés.** Két perc elteltével y ≈ 1,90 °C, a végső emelkedés 63,2%-a. A szoba fokozatosan melegszik. A súlyfüggvény lecseng, az átmeneti függvény viszont 3-hoz tart: a rövid hőlökés hatása elmúlik, a tartós többletfűtés új egyensúlyt hoz létre.

**Mit rajzolj a vizsgán?** Két külön tengelypárt. Az elsőn w(t) a bekapcsoláskor 1,5-ről exponenciálisan csökken nullához. A másodikon v(t) nulláról indul, kezdeti meredeksége 1,5, és fokozatosan közelít a 3-as vízszinteshez. Jelöld be a 2 perchez tartozó 1,90-es értéket. Ezen a rajzon a két függvény közötti deriváltkapcsolat is elmagyarázható.

## Feleletvázlat és önellenőrzés

**Feleletmenet:** indulj a differenciálegyenlettől és az LTI feltételektől. Mutasd be az impulzus–ugrás–rámpa–parabola sort és a szinuszos vizsgálat célját. Nevezd meg az impulzus és az ugrás válaszát. Írd fel G(s)-t a kezdeti feltétellel együtt. Végül az elsőrendű példán mutasd meg, hogyan lesz az időtartományi konvolúcióból operátortartományi szorzás.

|Kérdés|Rövid válasz|
|-|-|
|Egy négyszögimpulzus szélességét felezed. Mi kell az egységnyi terület megtartásához?|Kétszerezni kell a magasságát.|
|Miért nem maga G(s) az ugrásválasz transzformáltja?|Az ugrás transzformáltja 1/s, ezért a kimeneté G(s)/s.|
|Mi változik, ha a kezdeti hőmérséklet-eltérés 1 °C?|A példában a gerjesztett válaszhoz hozzáadódik az exp(−t/2) szabad válasz.|
|Hogyan becsülnéd meg az elsőrendű tag paramétereit egy mérésből?|A végső kimeneti változást oszd a bemeneti ugrás nagyságával. Az időállandó a végső változás 63,2%-áig eltelt idő ennél a holtidő nélküli modellnél.|
|Melyik két művelet felel meg egymásnak?|Időtartományban a bemenet és a súlyfüggvény konvolúciója, operátortartományban U(s) és G(s) szorzása.|

## Helyi források

* [Hivatalos SYSTEM tételsor](../../README.md#system), `system-2022-hu-221024020746.pdf`, 1. oldal, SYSTEM-2022-2.
* Kapott SYSTEM 2 PDF, `2_SYSTEM-2022-2.pdf`: 1–2. oldal a modellhez, 2–4. oldal a vizsgálójelekhez és válaszokhoz (súlyfüggvény w(t), átmeneti függvény v(t)), 4–7. oldal az átviteli függvényhez és a konvolúcióhoz.
* Kuczmann Miklós: Jelek és rendszerek, `Jelek_es_rendszerek.pdf`. 15–18. oldal az ugrás és az impulzus kapcsolatához (a Dirac-impulzus kiválasztó tulajdonsága a 18. oldalon), 37–46. oldal az ugrásválaszhoz, impulzusválaszhoz és a súlyfüggvénytételhez.
* Jancskárné Anweiler Ildikó: Szabályozástechnika, `REjegyzet_csak_saját_használatra.pdf`, 35–36. PDF-oldal (nyomtatott 31–32. oldal). Az egytárolós tag sorában egymás mellett szerepel a differenciálegyenlet, az átmeneti függvény, a súlyfüggvény és az átviteli függvény.
* Kapott Word-kidolgozás, `2_2022.docx`. Az átviteli függvény egyik képletében (H(s) = U(s)/Y(s)) felcserélődik a bemenet és a kimenet. A helyes sorrendet az Y = G·U kapcsolatból lehet visszaidézni.

