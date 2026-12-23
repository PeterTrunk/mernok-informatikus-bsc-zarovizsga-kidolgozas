# SYSTEM-2022-4 – A hét dinamikus tag

> **Hivatalos tétel**
> Tipikus dinamikus tagok leírása idő- és operátortartományban (Nullad-, első- és másodrendű tag, tiszta integráló és egytárolós integráló tag, tiszta deriváló és közelítő deriváló tag). Jellemzésük, jellemző paramétereik hatásának bemutatása az átmeneti, illetve a súlyfüggvény segítségével.

## 1. Két kísérlet ugyanazzal a rendszerrel

A **tag** a rendszer egy olyan része, amelynek a bemenete és a kimenete közötti kapcsolatot vizsgáljuk. Gondolj egy üres, zárt lefolyójú tartályra. A bemenet a befolyó víz térfogatárama, a kimenet a vízszint változása.

- **Egységugrás.** Kinyitod a csapot, majd nyitva hagyod. Egyenletesen érkezik a víz, ezért a szint folyamatosan nő. Ez az integráló tag **átmeneti függvénye**.
- **Egységimpulzus.** Nagyon rövid idő alatt egy egységnyi vizet öntesz be. A szint megemelkedik, majd ott marad. Ez az ideális impulzusra adott válasz, a **súlyfüggvény** szemléletes közelítése.

Ugyanaz a tartály az egyik próbában egyenest, a másikban lépcsőt ad. **Először mindig nevezd meg a bemenetet.**

### Hogyan lesz a modellből két válasz?

Folytonos idejű, lineáris, időinvariáns tagokat vizsgálunk, nyugalmi kezdőállapotból. A bemenet $u(t)$, a kimenet $y(t)$, a Laplace-képük $U(s)$ és $Y(s)$. Az **átviteli függvény** $G(s)=Y(s)/U(s)$. Innen $Y(s)=G(s)U(s)$.

| Mit kapcsolunk rá? | A bemenet képe | A kimenet képe | Visszaalakítás után |
|---|---|---|---|
| Egységugrás $H(t)$ | $1/s$ | $G(s)/s$ | Átmeneti függvény $h(t)$ |
| Egységnyi területű impulzus $\delta(t)$ | $1$ | $G(s)$ | Súlyfüggvény $g(t)$ |

A SYSTEM 2-ben az itt használt $h(t)$ átmeneti függvény neve $v(t)$, a $g(t)$ súlyfüggvényé $w(t)$. A könyvben a $H,h,g,G$ megfelelői rendre $\varepsilon,v,w,W$. A válaszok a bekapcsolás előtt nullák. Az időállandók pozitívak, a rajzokon $K>0$. A $0^+$ az indulás utáni jobb oldali határértéket jelenti.

**A két görbe kapcsolata** abból következik, hogy az egységugrás deriváltja a Dirac-impulzus.

$$
g(t)=h'(t),\qquad h(t)=\int_{0^-}^{t}g(\tau)\,d\tau.
$$

A sima részeken a súlyfüggvény az ugrásválasz meredeksége. Ha az ugrásválasz hirtelen $A$-val változik, a súlyfüggvényben $A\delta(t)$ jelenik meg. A $0^-$ alsó határ miatt ez az impulzus is beleszámít az integrálba.

## 2. Nulladrendű, arányos tag (P)

**A kimenet azonnal követi a bemenetet.** Egy ideális áttétel például kétszeresére növelheti az elmozdulást. Ha megáll a bemenet, a kimenet is azonnal megáll.

$$
a_0y=b_0u\quad\Rightarrow\quad y=Ku,\qquad K=\frac{b_0}{a_0},\qquad G(s)=K.
$$

Nincs derivált, így nincs olyan belső folyamat, amelyet ki kellene várni. Az egységugrás és az impulzus alakja is megmarad, csak a szorzó változik.

$$
h(t)=K H(t),\qquad g(t)=K\delta(t).
$$

**Hogyan rajzold?** Balra a kimenet 0-ról $K$-ra ugrik, majd vízszintes. Jobbra a nulla időponthoz egy nyilat rajzolj, és írd mellé a súlyát. A nyíl a Dirac-impulzust jelöli, a $K$ az **előjeles területét** adja meg. Negatív $K$ megfordítja mindkét válasz irányát.

### Miért impulzus a derivált, ha utána végig nulla a meredekség?

Képzeld el, hogy a kimenet 0-ról 2-re emelkedik egy nagyon rövid idő alatt. A meredekség az emelkedés alatt állandó, azon kívül nulla.

| Emelkedési idő | Meredekség | Meredekség × idő |
|---|---|---|
| 0,1 s | 20 egység/s | 2 |
| 0,01 s | 200 egység/s | 2 |
| 0,001 s | 2000 egység/s | 2 |

Az időtartam nullához tart, a terület 2 marad. A határesetet $2\delta(t)$ írja le. Ugyanezt a gondolatot használjuk majd a közelítő deriváló tagnál.

**Mit jelent a rendszám?** Az itt szereplő egyszerűsített modellekben a kimenet legmagasabb deriváltjának rendjét nézd. Ez megegyezik az egyszerűsített átviteli függvény nevezőjének fokszámával. A P tagnál mindkettő nulla. A bemenet deriváltja a számlálóban fog megjelenni.

## 3. Elsőrendű, egytárolós arányos tag (PT1)

**A kimenet fokozatosan éri el az új szintet.** Ha növeled a fűtőteljesítményt, a szoba először gyorsan melegszik. Ahogy nő a hőveszteség, az emelkedés lassul. A végén a bevitt és a leadott teljesítmény kiegyenlíti egymást.

### Az egyenlettől az átviteli függvényig

A kéziratban szereplő modellt osszuk el $a_0$-lal. A pont az idő szerinti deriválást jelenti.

$$
a_1\dot y+a_0y=b_0u
\quad\Rightarrow\quad T\dot y+y=Ku,\qquad T=\frac{a_1}{a_0},\quad K=\frac{b_0}{a_0}.
$$

Nulla kezdőértékkel a derivált képe $sY(s)$. Emeljük ki a kimenetet, majd osszunk a bemenettel.

$$
(Ts+1)Y(s)=KU(s)\quad\Rightarrow\quad G(s)=\frac{K}{Ts+1}.
$$

**Impulzusra** $G(s)$-t alakítjuk vissza. A nevezőből kiemelt $T$ miatt kerül a számlálóba $K/T$. **Ugrásra** még $s$-sel is osztunk, majd egyszerű törtekre bontunk.

$$
G(s)=\frac{K/T}{s+1/T}\quad\Rightarrow\quad g(t)=\frac KT e^{-t/T}H(t).
$$

$$
\frac{G(s)}s=K\left(\frac1s-\frac1{s+1/T}\right)
\quad\Rightarrow\quad h(t)=K(1-e^{-t/T})H(t).
$$

### Mit olvasol le a görbékről?

- **$K$ az erősítés.** A végérték $K$. Ha megduplázod, mindkét görbe minden értéke kétszeres lesz.
- **$T$ az időállandó.** Egy $T$ alatt az ugrásválasz a végérték 63,2%-áig jut, a súlyfüggvény a kezdőérték 36,8%-ára csökken. Mindkét szám az $e^{-1}$ tényezőből jön.
- **A kezdeti meredekség** $K/T=g(0^+)$. Az induló érintő $t=T$-nél metszi a végérték egyenesét. Maga a görbe ekkor még alatta van. A pólus $-1/T$, így nagyobb $T$ lassabb lecsengést és kisebb induló meredekséget ad.

**Példa.** Legyen $K=2$ és $T=4$ s. Ekkor $h(4)=2(1-e^{-1})\approx1{,}26$, míg $g(0^+)=2/4=0{,}5$. Ha a mért görbéről a 2-es végértéket és az 1,26-os szint elérésének idejét olvasod le, ebből visszakapod a modell mindkét paraméterét.

## 4. Másodrendű tag (PT2)

**Miért tud túllendülni?** Egy rugón függő tömegre hirtelen állandó erőt kapcsolunk. A tömeg az új egyensúlyi helyen még mozoghat, így túljuthat rajta. A csillapítás dönti el, mekkora lesz ez a túllendülés. A bemenet az erő, a kimenet az elmozdulás.

A szokásos, zérus nélküli alapalakban $T=1/\omega_n$ és $\zeta$ (más jegyzetben $\xi$) a csillapítási tényező.

$$
T^2\ddot y+2\zeta T\dot y+y=Ku,\qquad
G(s)=\frac{K}{T^2s^2+2\zeta Ts+1}.
$$

A kézirat jelölése $a_2\ddot y+a_1\dot y+a_0y=b_0u$. Az $a_0$-lal osztott modellben $T=\sqrt{a_2/a_0}$, $2\zeta T=a_1/a_0$ és $K=b_0/a_0$. A $T$ időt mér, a $\zeta$ dimenzió nélküli. A nevező gyökei a **pólusok**.

$$
p_{1,2}=\frac{-\zeta\pm\sqrt{\zeta^2-1}}{T}.
$$

A pólusok valós része a csillapodásról, képzetes része a lengés körfrekvenciájáról ad információt. Pozitív $K$ mellett az ugrásválasz alakja:

| Csillapítás | Pólusok és válasz |
|---|---|
| $\zeta>1$ | Két különböző negatív valós pólus. Lengés nélkül áll be. |
| $\zeta=1$ | Kétszeres negatív pólus. Aperiodikus határeset. |
| $0 < \zeta < 1$ | Negatív valós részű komplex póluspár. Túllövés és csillapodó lengés. |
| $\zeta=0$ | Képzetes póluspár. Tartós lengés, nincs beálló végérték. |
| $\zeta < 0$ | Pozitív valós részű pólusok. A tag instabil. |

### Hogyan rajzold le számolás nélkül?

1. Az ugrásválasz nulláról **vízszintes érintővel** indul. A tömeg helyzete és sebessége nem ugrik meg véges erőlépcsőtől. Ezért $h(0^+)=g(0^+)=0$. A PT1 kezdeti meredeksége ezzel szemben $K/T$.
2. Ha $h$ nő, akkor $g$ pozitív. Ha $h$ csökken, akkor $g$ negatív. A túllövés csúcsán $g$ áthalad a nullán. A súlyfüggvény előjelváltása így megmutatja, mikor fordul vissza a kimenet.
3. Rögzített $\zeta$ mellett kétszeres $T$ kétszeresére nyújtja az időtengelyt, és felére csökkenti a súlyfüggvény magasságát. A relatív túllövés ugyanakkora marad. $K$ mindkét görbét függőlegesen skálázza.

### PT2 – hogyan számoljuk ki a két választ?

**1. Két különböző pólus.** A nevező $T^2(s-p_1)(s-p_2)$. Egyszerű törtekre bontva a két tag visszaalakításából exponenciálisokat kapunk. A képletek $t\ge0$ esetén érvényesek.

$$
g(t)=\frac{K}{T^2(p_1-p_2)}(e^{p_1t}-e^{p_2t}),
$$

$$
h(t)=\frac{K}{T^2(p_1-p_2)}
\left(\frac{e^{p_1t}-1}{p_1}-\frac{e^{p_2t}-1}{p_2}\right).
$$

A második képlet az első integrálja. A számlálókban a $-1$ az alsó határból jön, mert $e^0=1$. Két negatív valós pólusnál a válasz két lecsengésből épül fel. Ilyen például két különböző időállandójú PT1 soros kapcsolata.

**2. Lengő eset.** Ha $0\le\zeta < 1$, a komplex póluspárból valós szinuszos alakot kapunk. Legyen $\alpha=\zeta/T$ a lecsengés üteme és $\omega_d=\sqrt{1-\zeta^2}/T$ a lengés körfrekvenciája.

$$
g(t)=\frac{K}{T^2\omega_d}e^{-\alpha t}\sin(\omega_dt),
$$

$$
h(t)=K\left[1-e^{-\alpha t}\left(\cos(\omega_dt)+\frac{\alpha}{\omega_d}\sin(\omega_dt)\right)\right].
$$

Ha $\zeta=0$, a csillapító szorzó végig 1. Ekkor $h(t)=K(1-\cos(t/T))$, így a kimenet 0 és $2K$ között leng. A $K$ ilyenkor a lengés közepe, nincs beálló végérték.

**Számolás.** Legyen $K=1$, $T=1$ s, $\zeta=0{,}5$. Ekkor $\omega_d\approx0{,}866$ rad/s. Az első csúcs ott van, ahol a meredekség először vált pozitívról negatívra. A szinusz első pozitív zérushelyéből $t_p=\pi/\omega_d\approx3{,}63$ s. Ekkor a koszinusz $-1$, ezért $h(t_p)=1+e^{-0{,}5t_p}\approx1{,}163$. A túllövés **16,3%**.

**3. Kritikus csillapítás.** Ha $\zeta=1$, a két pólus egybeesik. A fenti $p_1-p_2$ nevező nulla lenne, ezért a SYSTEM 3 kétszeres pólushoz tartozó párját alkalmazzuk.

$$
G(s)=\frac{K/T^2}{(s+1/T)^2},\qquad
g(t)=K\frac{t}{T^2}e^{-t/T},\qquad h(t)=K\left[1-(1+t/T)e^{-t/T}\right].
$$

**Gyors ellenőrzés.** $T=1$ és $K=1$ esetén a kritikus PT2 két azonos PT1 egymás után. Egy másodpercnél $h(1)=1-2/e\approx0{,}264$. Egyetlen ilyen PT1 ekkor már 0,632-nél jár.

## 5. Tiszta integráló tag (I)

$$
T_i\dot y=u,\qquad G(s)=\frac1{T_is},\qquad
h(t)=\frac{t}{T_i}H(t),\qquad g(t)=\frac1{T_i}H(t).
$$

Az állandó bemenet állandó meredekséget okoz. Egységugrás után $t=T_i$ időpontban lesz a kimenet 1. Nagyobb $T_i$ laposabb rámpát és kisebb impulzusválasz-szintet ad. Az impulzus integrálja ugrás, így a kimenet az impulzus után az új szinten marad. A pólus az origóban van, az egységugrásra nincs véges végérték. Példa a tartályszint többletbeáramlás mellett.

**Miért marad meg az impulzus hatása?** Az integráló a bemenet eddigi területét tárolja. Ha a vízszint induláskor nulla, akkor

$$
y(t)=\frac{1}{T_i}\int_{0^-}^{t}u(\tau)\,d\tau.
$$

Az ugrás alatti terület $t$, az impulzusé 1. Ez adja a két választ. A kéziratban az integrál előtt álló erősítés itt $1/T_i$. A rámpa meredeksége pontosan annyi, mint a súlyfüggvény magassága.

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

**Fizikai kép.** A szivattyú fokozatosan éri el a beállított térfogatáramot. Ez a PT1 rész. A tartály a közben érkező vizet gyűjti, ez az I rész. Az IT1 már közvetlenül az indítás után változik. Egy valódi holtidő alatt a kimenet egy teljes időszakaszon változatlan maradna.

**Mi olvasható le később?** Ha $t$ már sokkal nagyobb $T$-nél, akkor $h(t)\approx(t-T)/T_i$. Ez az egyenes a tiszta integráló rámpájával párhuzamos, visszafelé meghosszabbítva $t=T$-nél metszi az időtengelyt.

## 7. Tiszta deriváló tag (D)

$$
y=T_d\dot u,\qquad G(s)=T_ds,\qquad
h(t)=T_d\delta(t),\qquad g(t)=T_d\delta'(t).
$$

Az ugrás deriváltja impulzus, az impulzusé az **impulzus deriváltja**. Ez utóbbi általánosított függvény. Két ellentétes jelű közeli impulzussal szemléltethető, ha a távolság csökkentésekor a súlyukat fordított arányban növeljük. Állandó bemenetre a kimenet nulla, egységnyi meredekségű rámpára a kimenet $T_d$ a rámpa alatt. Nagyobb $T_d$ erősebb reakciót ad. Az ideális tag nagy frekvencián korlátlanul erősít, így gyakorlati közelítésre szorul.

**Egy mérhető közelítés.** A bemenet 0-ról 1-re nő 0,1 s alatt egyenletesen, majd állandó marad. Ha $T_d=2$ s, a kimenet az emelkedés alatt $2/0{,}1=20$, utána 0. Feleannyi idő alatt kétszeres a csúcs, a terület marad 2. A határeset adja az ugrásválasz impulzusát.

### Mit rajzoljak az impulzus deriváltjához?

Az ideális impulzusnak nincs véges csúcsmagassága. Az ugrásválasz rajzán egyetlen felfelé mutató nyílhoz írd oda a $T_d$ súlyt. A súlyfüggvényhez először helyettesítsd az egységimpulzust egy $\Delta$ széles, $1/\Delta$ magasságú téglalappal. Ennek a területe pontosan 1.

1. A téglalap elején a bemenet felfelé ugrik. Ebből pozitív impulzus lesz.
2. A végén ugyanannyit esik. Ebből negatív impulzus lesz.
3. Ahogy $\Delta$ csökken, a két nyíl közelebb kerül egymáshoz, és mindkettő súlyának nagysága nő.

$$
g_{\Delta}(t)=\frac{T_d}{\Delta}
\left[\delta(t)-\delta(t-\Delta)\right]
\quad\longrightarrow\quad T_d\delta'(t).
$$

**Példa.** $T_d=2$ s és $\Delta=0{,}5$ s esetén a két súly $+4$ és $-4$. Ha a szélesség 0,25 s, a súlyok $+8$ és $-8$. A nyílpár a közelítést mutatja. Az ideális határesetet a $\delta'$ jelöli.

**Mit jelent ez méréskor?** A gyorsan ingadozó mérési zajnak kicsi lehet az amplitúdója, miközben nagy a meredeksége. Ezért a deriválás a zajt is felerősítheti. A következő tag ezt az erősítést korlátozza.

## 8. Közelítő deriváló tag (DT1)

$$
T\dot y+y=T_d\dot u,\qquad G(s)=\frac{T_ds}{Ts+1}.
$$

$$
h(t)=\frac{T_d}{T}e^{-t/T}H(t),\qquad
g(t)=\frac{T_d}{T}\delta(t)-\frac{T_d}{T^2}e^{-t/T}H(t).
$$

**Honnan jön a két tag a súlyfüggvényben?** Először az ugrásválaszt számold ki. A $G(s)/s$ törtben az $s$ kiesik, így ugyanazt az exponenciálist kapod, mint a PT1 impulzusválaszánál, $K$ helyén $T_d$-vel. Ez a görbe az induláskor ugrik, utána csökken.

Ugrásra a válasz azonnal $T_d/T$ magasra ugrik, majd exponenciálisan eltűnik. Ennek idő szerinti deriváltjában az ugrás adja az impulzust, a lecsengés a negatív exponenciálist. A kettő összterülete nulla. Adott $T_d$ mellett nagyobb $T$ lejjebb viszi a csúcsot és lassítja a lecsengést. Adott $T$ mellett $T_d$ arányosan skálázza a választ. Kis frekvencián $Ts$ kicsi, ezért $G(s)\approx T_ds$. Nagy frekvencián az átviteli tényező nagysága a véges $T_d/T$ értékhez tart.

**Számolás.** $T_d=2$ és $T=0{,}5$ mellett a kezdő magasság 4. Fél időegység múlva $4/e\approx1{,}47$. A súlyfüggvény pozitív impulzusának területe 4, a negatív exponenciálisé $-4$.

**A rendszám ellenőrzése.** A nevező $Ts+1$, a legmagasabb kimeneti derivált $\dot y$. A DT1 tehát elsőrendű. A számlálóban álló $s$ a bemenet deriválását jelzi.

**A P és a DT1 egyaránt ugrik.** A P megtartja az új szintet. A DT1 visszatér nullára, mert a változás után a bemenet már állandó. Emiatt csak a DT1 súlyfüggvényében kell az impulzus mellé negatív lecsengést rajzolni.

### Ellenőrzés második módszerrel

Az átviteli függvényt bontsd fel állandó és elsőrendű részre. A közös nevezőre hozáskor a számlálóban $(Ts+1)-1=Ts$ marad.

$$
G(s)=\frac{T_d}{T}\left(1-\frac{1}{Ts+1}\right).
$$

Az első rész arányos tag, ezért a súlyfüggvényben impulzust ad. A második rész kivon egy PT1-választ. Ugrásra a két rész végül pontosan kiegyenlíti egymást. Ezzel az ugrásválasz és a súlyfüggvény előjelét is ellenőrizheted.

## 9. Felismerés és szóbeli próba

**Feleletindítás.** „A tagot két vizsgálójellel jellemzem. Egységugrásra az átmeneti függvényt, egységimpulzusra a súlyfüggvényt kapom. Nyugalmi kezdeti állapotból az előbbi Laplace-képe $G(s)/s$, az utóbbié $G(s)$. Az ugrásválasz meredekségéből a súlyfüggvényt is fel tudom rajzolni, ha az ugrásokat külön figyelembe veszem.”

| Tag | Átviteli függvény | Ugrásválasz | Impulzusválasz |
|---|---|---|---|
| P | $K$ | Azonnal $K$ | $K$ súlyú impulzus |
| PT1 | $K/(Ts+1)$ | Rögtön emelkedik, $K$-hoz tart | $K/T$-ről lecseng |
| PT2 | $K/(T^2s^2+2\zeta Ts+1)$ | Vízszintes érintővel indul, lenghet | Nulláról indul, lengő esetben előjelet vált |
| I | $1/(T_i s)$ | Egyenes rámpa | Állandó $1/T_i$ szint |
| IT1 | $1/[T_i s(Ts+1)]$ | Laposan indul, majd rámpához közelít | Nullából $1/T_i$-hez tart |
| D | $T_d s$ | $T_d\delta(t)$ | $T_d\delta'(t)$ |
| DT1 | $T_d s/(Ts+1)$ | Ugrik, majd nullára csökken | Impulzus és negatív lecsengés |

### Takard le a táblázatot, és próbáld meg eldönteni

1. A kimenet ugrásra azonnal 4-re ugrik, majd 0,5 s múlva 1,47. Melyik tag ez, és mekkorák a paraméterei?
2. Az ugrásválasz nulláról vízszintes érintővel indul. Milyen megfigyelés választja szét a stabil PT2 és az IT1 esetét?
3. Egy elsőrendű arányos tag egységugrásra 6-hoz tart. Az induló meredekség 2 egység/s. Mekkora az időállandó?
4. Miért nem elég azt mondani a D és a DT1 súlyfüggvényéről, hogy mindkettőben van impulzus?

**Megoldások**

1. DT1. A kezdőérték $T_d/T=4$, egy időállandó múlva ennek $1/e$ része marad. Így $T=0{,}5$ s és $T_d=2$ s.
2. A stabil PT2 véges szinthez tart, az IT1 később közel egyenletesen nő. A súlyfüggvényük végértéke rendre 0 és $1/T_i$.
3. $K=6$, így $K/T=2$ alapján $T=3$ s.
4. A D súlyfüggvénye az impulzus **deriváltja**. A DT1-é egy impulzus és egy ellentétes előjelű exponenciális összege. Az ideális D-nél a sima impulzus az **ugrásválasz**.

## Források és jelölések

**Követelmény.** A [hivatalos SYSTEM-tételsor](../../README.md#system) forrása a `system-2022-hu-221024020746.pdf`, SYSTEM-2022-4. A `Relm_temakorok_2024_vizsga_tetelek.pdf` 6. témaköre segít a tárgyi jegyzetek azonosításában. A frekvenciamenetek rajzolása a SYSTEM 5-höz kapcsolódik.

**Rendszerelmélet, 6. témakör**

- `Átírás_patrik_atirasa_az_en_rendszer_teteleim_alapjan.docx`, „Fontosabb jelátviteli tagok” és a következő témakör dinamikus kritériumai. A rövid jellemzésekhez a tételben külön levezetés és példa tartozik.
- `20260605_152539.jpg` – arányos tag, az elsőrendű egyenlet normálalakja, a 63%-os pont és az érintő.
- `20260605_152555.jpg` – integrálási idő, rámpa és a holtidővel való összevetés.
- `20260605_152602.jpg` – másodrendű modell, pólusok, csillapítás szerinti görbék és a vízszintes induló érintő.

**Ellenőrzés és további magyarázat**

- Kuczmann Miklós, `Jelek_es_rendszerek.pdf`, 37., 42. és 47. oldal, különösen a (4.15)–(4.16) összefüggés. A Laplace-tartománybeli számításhoz a 167–174. oldal és a [SYSTEM 3](../SYSTEM-03/SYSTEM-2022-3_Fourier_sor_Fourier_integral_es_Laplace.md) 5–6. fejezete ad segítséget.
- K. Iqbal, *Introduction to Control Systems*, [4.2. Transient Response Improvement](https://eng.libretexts.org/Bookshelves/Industrial_and_Systems_Engineering/Introduction_to_Control_Systems_%28Iqbal%29/04%3A_Control_System_Design_Objectives/4.02%3A_Transient_Response_Improvement), a másodrendű rendszer pólusai, csúcsideje és túllövése.
- `4_2022.docx` és az ott hivatkozott `ilide.info-szollosi-15-pr_c9eb30fb800722deb7d10629dd24b5bd.pdf`, 19–28. oldal, régi 5. tétel. Az integráló modelleket különösen a 24–25. és 28. oldal tárgyalja.

**Három eltérés a kapott jegyzettől.** A `4_SYSTEM-2022-4.pdf` 3. oldalán a két stabil PT1 soros eredőjéhez hibásan negatív csillapítás tartozik. Pozitív időállandóknál a két nevező szorzatának minden együtthatója pozitív, és a két pólus negatív. Az 5. oldalon a DT1 mellett szereplő másodrendű besorolás ellentmond az ott megadott elsőrendű egyenletnek. Ugyanott a DT1 „Átmeneti függvény” felirata alatt a tiszta D tag ugrásválasza, $T_d\delta(t)$ áll. A DT1 ugrásválasza a fölötte levezetett $\frac{T_d}{T}e^{-t/T}$. A 4. és 8. fejezetben az egyenletből levezetett alak szerepel.
