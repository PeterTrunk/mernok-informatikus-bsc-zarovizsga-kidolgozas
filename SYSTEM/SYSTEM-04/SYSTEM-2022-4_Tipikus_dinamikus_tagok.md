# SYSTEM-2022-4 – A hét dinamikus tag

## Mi a feladat?

Mind a hét taghoz mondd el a bemenet és kimenet időbeli kapcsolatát, az átviteli függvényt, az egységugrásra és az egységimpulzusra adott választ. Mutasd meg, melyik paraméter hogyan változtatja meg a görbét.

## 1. Közös módszer a SYSTEM 3 alapján

A bemenet $u(t)$, a kimenet $y(t)$, az átviteli függvény nyugalmi kezdeti állapotból $G(s)=Y(s)/U(s)$. Ekkor az idő szerinti deriválás a Laplace-tartományban $s$-sel szorzás. Az inverz Laplace-transzformáció után visszakapjuk az időfüggvényt.

| Válasz | Bemenet | A válasz Laplace-képe |
|---|---|---|
| Átmeneti függvény $h(t)$ | Egységugrás $H(t)$, amely 0-ról 1-re vált | $G(s)/s$ |
| Súlyfüggvény $g(t)$ | Egységnyi területű Dirac-impulzus $\delta(t)$ | $G(s)$ |

A Dirac-impulzus idealizált, pillanatszerű gerjesztés. Mivel az egységugrás deriváltja $\delta(t)$, a súlyfüggvény az átmeneti függvény deriváltja, vagyis $g=h'$. **Ha az átmeneti görbe a nullában ugrik, annak deriváltjában Dirac-impulzus van.** Az alábbi képletek kauzális válaszok. Ahol csak a $t>0$-ra érvényes szokásos függvényt írjuk, a válasz $t<0$ esetén nulla. $K$ az átviteli tényező, az időparaméterek pozitívak.

## 2. Nulladrendű, arányos tag (P)

$$
y=Ku,\qquad G(s)=K,\qquad h(t)=KH(t),\qquad g(t)=K\delta(t).
$$

Ugrásra azonnal $K$ magasságba ugrik. Az impulzusválasz területe $K$. $K$ a nagyságot, negatív előjelnél az irányt változtatja. Nincs időállandó vagy felépülő tranziens. Példa egy ideális mechanikai áttétel.

## 3. Elsőrendű, egytárolós tag (PT1)

$$
T\dot y+y=Ku,\qquad
G(s)=\frac{K}{Ts+1}.
$$

$$
h(t)=K(1-e^{-t/T})H(t),\qquad
g(t)=\frac{K}{T}e^{-t/T}H(t).
$$

Az átmeneti képlet úgy adódik, hogy $G(s)/s=K(1/s-1/(s+1/T))$. Az első tag állandót, a második lecsengő exponenciálist ad. Ugrásra a kezdeti meredekség $K/T$, a végérték $K$. $t=T$ időpontban a jel a végérték körülbelül 63,2%-ánál jár. Nagyobb $T$ lassabb emelkedést, alacsonyabb induló impulzusválaszt és lassabb lecsengést ad. A pólus $-1/T$. Példa egy RC-aluláteresztő.

**Számolás.** $K=2$, $T=4\,\mathrm{s}$ esetén $G(s)=2/(4s+1)$, $h(4)=2(1-e^{-1})\approx1{,}26$, a súlyfüggvény induló értéke $g(0^+)=0{,}5$. Az ugrásválasz 0-ról folytonosan indul, így itt az impulzusválaszban nincs Dirac-tag.

## 4. Másodrendű tag (PT2)

A szokásos, zérus nélküli alapalakban $T=1/\omega_n$ és $\zeta$ (más jegyzetben $\xi$) a csillapítási tényező.

$$
T^2\ddot y+2\zeta T\dot y+y=Ku,\qquad
G(s)=\frac{K}{T^2s^2+2\zeta Ts+1}.
$$

$$
p_{1,2}=\frac{-\zeta\pm\sqrt{\zeta^2-1}}{T}.
$$

A pólusok valós része a csillapodásról, képzetes része a lengés körfrekvenciájáról ad információt. Pozitív $K$ mellett az ugrásválasz alakja:

| Csillapítás | Pólusok és válasz |
|---|---|
| $\zeta>1$ | Két különböző negatív valós pólus. Lengés nélkül áll be. |
| $\zeta=1$ | Kétszeres negatív pólus. Aperiodikus határeset. |
| $0<\zeta<1$ | Negatív valós részű komplex póluspár. Túllövés és csillapodó lengés. |
| $\zeta=0$ | Képzetes póluspár. Tartós lengés, nincs beálló végérték. |
| $\zeta<0$ | Pozitív valós részű pólusok. A tag instabil. |

Különböző pólusoknál, $t\ge0$ esetén:

$$
g(t)=\frac{K}{T^2(p_1-p_2)}(e^{p_1t}-e^{p_2t}),
$$

$$
h(t)=\frac{K}{T^2(p_1-p_2)}
\left(\frac{e^{p_1t}-1}{p_1}-\frac{e^{p_2t}-1}{p_2}\right).
$$

A súlyfüggvényt $G(s)$ két egyszerű törtre bontásából kapjuk. Az átmeneti függvény ennek 0-tól $t$-ig vett integrálja. Komplex konjugált pólusoknál a különbség szinuszos alakra egyszerűsíthető. Ha $0\le\zeta<1$, akkor $\omega_d=\sqrt{1-\zeta^2}/T$, és

$$
g(t)=\frac{K}{T^2\omega_d}e^{-\zeta t/T}\sin(\omega_dt).
$$

Így közvetlenül látszik, miért marad állandó a lengés burkolója $\zeta=0$ esetén. Ekkor $h(t)=K(1-\cos(t/T))$. Kétszeres pólusnál külön inverz kell, mert $G(s)=K/[T^2(s+1/T)^2]$:

$$
g(t)=K\frac{t}{T^2}e^{-t/T},\qquad
h(t)=K\left[1-(1+t/T)e^{-t/T}\right],\quad t\ge0.
$$

Az átviteli tényező $K$ skálázza a válaszokat, csillapított esetben az ugrás végértéke is $K$. Rögzített $\zeta$ mellett nagyobb $T$ időben széthúzza a görbéket. Az ugrásválasz értékeit ugyanabban az arányban csak később érjük el, az impulzusválasz amplitúdója pedig $1/T$ szerint skálázódik. Példa egy tömeg–rugó–csillapító rendszer elmozdulása külső erőre.

## 5. Tiszta integráló tag (I)

$$
T_i\dot y=u,\qquad G(s)=\frac1{T_is},\qquad
h(t)=\frac{t}{T_i}H(t),\qquad g(t)=\frac1{T_i}H(t).
$$

Az állandó bemenet állandó meredekséget okoz. Egységugrás után $t=T_i$ időpontban lesz a kimenet 1. Nagyobb $T_i$ laposabb rámpát és kisebb impulzusválasz-szintet ad. Az impulzus integrálja ugrás, így a kimenet az impulzus után az új szinten marad. A pólus az origóban van, az egységugrásra nincs véges végérték. Példa a tartályszint többletbeáramlás mellett.

## 6. Egytárolós integráló tag (IT1)

Az előző integráló tag és egy egységnyi átviteli tényezőjű PT1 soros kapcsolata.

$$
T_iT\ddot y+T_i\dot y=u,\qquad
G(s)=\frac1{T_is(Ts+1)}.
$$

$$
g(t)=\frac{1-e^{-t/T}}{T_i}H(t),\qquad
h(t)=\frac{t-T(1-e^{-t/T})}{T_i}H(t).
$$

A súlyfüggvény a PT1 ugrásválaszához hasonló. Ennek integrálásával kapjuk az átmeneti függvényt. A görbe vízszintes érintővel indul, majd a meredeksége $1/T_i$-hez tart. Az origóbeli pólus miatt a kimenet egységugrásra tartósan nő, a $-1/T$ pólus a kezdeti felépülést adja. Nagyobb $T$ lassítja a rámpa meredekségének felépülését. Nagyobb $T_i$ csökkenti a késői meredekséget és a súlyfüggvény végértékét.

**Ellenőrzés.** $T_i=2$, $T=1$ mellett a végső meredekség $1/2$. Az ugrás után 1 időegységgel $h(1)=e^{-1}/2\approx0{,}184$. Az azonos integrálási idejű tiszta integráló ekkor már $0{,}5$-nél jár.

## 7. Tiszta deriváló tag (D)

$$
y=T_d\dot u,\qquad G(s)=T_ds,\qquad
h(t)=T_d\delta(t),\qquad g(t)=T_d\delta'(t).
$$

Az ugrás deriváltja impulzus, az impulzusé az **impulzus deriváltja**. Ez utóbbi általánosított függvény. Két ellentétes jelű közeli impulzussal szemléltethető, ha a távolság csökkentésekor a súlyukat fordított arányban növeljük. Állandó bemenetre a kimenet nulla, egységnyi meredekségű rámpára a kimenet $T_d$ a rámpa alatt. Nagyobb $T_d$ erősebb reakciót ad. Az ideális tag nagy frekvencián korlátlanul erősít, így gyakorlati közelítésre szorul.

## 8. Közelítő deriváló tag (DT1)

$$
T\dot y+y=T_d\dot u,\qquad G(s)=\frac{T_ds}{Ts+1}.
$$

$$
h(t)=\frac{T_d}{T}e^{-t/T}H(t),\qquad
g(t)=\frac{T_d}{T}\delta(t)-\frac{T_d}{T^2}e^{-t/T}H(t).
$$

Ugrásra a válasz azonnal $T_d/T$ magasra ugrik, majd exponenciálisan eltűnik. Ennek idő szerinti deriváltjában az ugrás adja az impulzust, a lecsengés a negatív exponenciálist. A kettő összterülete nulla. Adott $T_d$ mellett nagyobb $T$ lejjebb viszi a csúcsot és lassítja a lecsengést. Adott $T$ mellett $T_d$ arányosan skálázza a választ. Kis frekvencián $Ts$ kicsi, ezért $G(s)\approx T_ds$. Nagy frekvencián az átviteli tényező nagysága a véges $T_d/T$ értékhez tart.

**Számolás.** $T_d=2$ és $T=0{,}5$ mellett a kezdő magasság 4. Fél időegység múlva $4/e\approx1{,}47$. A súlyfüggvény pozitív impulzusának területe 4, a negatív exponenciálisé $-4$.

## 9. Rajzold fel az egységugrásra adott válaszokat

| Tag | Kezdet és folytatás |
|---|---|
| P | Azonnali ugrás, majd állandó szint. |
| PT1 | Nullából exponenciálisan a végérték felé. |
| PT2 | Nullából vízszintes érintővel indul. A csillapítás határozza meg, lesz-e túllövés vagy lengés. |
| I | Nullából egyenes rámpa. |
| IT1 | Nullából laposan indul és fokozatosan közelít a rámpához. |
| D | Egy Dirac-impulzus, utána nulla. |
| DT1 | Véges magasságú ugrás, utána exponenciális lecsengés nullára. |

**Szóbeli sorrend.** Írd fel először a $G(s)/s$ és $G(s)$ szabályt. Ezután minden tagnál rajzold le az ugrásválaszt, és abból következtesd ki a súlyfüggvényt. Ha kevés az idő, ellenőrizd a PT2 csillapítási eseteit, valamint hogy a D és DT1 válaszainál melyik impulzus melyik bemenethez tartozik.

## Források

- [Hivatalos SYSTEM-tételsor](../../README.md#system)
- [University of Michigan – Control Tutorials for MATLAB and Simulink, első- és másodrendű válaszok](https://ctms.engin.umich.edu/CTMS/index.php?example=Introduction&section=SystemAnalysis)
