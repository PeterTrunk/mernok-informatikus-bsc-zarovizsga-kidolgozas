# SYSTEM-2022-5 – Rendszervizsgálat frekvenciatartományban

> **Hivatalos tétel**
> Rendszervizsgálat frekvenciatartományban. Frekvenciafüggvény (átviteli karakterisztika) származtatása és ábrázolási módjai. A Nyquist- és Bode-diagram sajátosságai. Tipikus dinamikus tagok (Nullad-, első- és másodrendű tag, tiszta integráló és egytárolós integráló tag, tiszta deriváló és közelítő deriváló tag) frekvenciafüggvényei.

> **Mit kérdezünk a rendszertől?** Ha egyre gyorsabban változtatjuk a bemenetet, mekkora lesz a kimenet kilengése, és mennyivel jár előrébb vagy hátrébb a bemenethez képest?

Képzelj el egy hőmérőt, amelyet felváltva melegítünk és hűtünk. Ha a környezet hőmérséklete lassan, szinuszosan változik, a kijelzett érték szinte követi. Gyors ingadozásnál a kijelző kisebb kilengést mutat, és a maximumot később éri el. Ezt a két hatást írja le az **amplitúdóviszony** és a **fáziseltolás**.

**Első olvasásra** kövesd végig a hőmérő példáját az 1–4. részben, majd nézd meg a 8. rész táblázatát. Második körben vezesd le a hét tag viselkedését, és rajzold fel a görbéket fejből.

## 1. Mit jelent a frekvenciafüggvény?

Folytonos idejű, lineáris, időinvariáns, egybemenetű és egykimenetű rendszert vizsgálunk. Stabil rendszerben a bekapcsoláskor keletkező átmeneti összetevő lecseng. Szinuszos gerjesztésre az állandósult válasz is szinuszos, ugyanazzal a körfrekvenciával, ha az adott frekvencián az átvitel nem nulla.

$$
u(t)=U\cos(\omega t+\alpha),\qquad
y_{\text{áll}}(t)=Y\cos(\omega t+\beta).
$$

- $U>0$ és $Y$ a bemeneti és kimeneti amplitúdó. A hőmérőnél a középértéktől mért kilengést nézzük.
- $f$ a másodpercenkénti periódusok száma Hz-ben, $\omega=2\pi f$ a körfrekvencia rad/s-ban. Az $\alpha$ és $\beta$ a két kezdőfázis.
- A komplex csúcsérték egyetlen számban tárolja az amplitúdót és a kezdőfázist. A bemeneté $\hat U=Ue^{j\alpha}$, a kimeneté $\hat Y=Ye^{j\beta}$, ahol $j^2=-1$.

A **frekvenciafüggvény** vagy **átviteli karakterisztika** az állandósult kimenet és a bemenet komplex csúcsértékének hányadosa a körfrekvencia függvényében. A tankönyv $W$, itt a [SYSTEM 4](../SYSTEM-04/SYSTEM-2022-4_Tipikus_dinamikus_tagok.md) jelöléséhez igazodva $G$ betűvel jelöli.

$$
G(j\omega)=\frac{\hat Y}{\hat U}
=\frac YU e^{j(\beta-\alpha)}
=A(\omega)e^{j\varphi(\omega)}.
$$

Osztáskor a hosszakat osztjuk, a szögeket kivonjuk. Így $A=|G|=Y/U$ az amplitúdóviszony, $\varphi=\arg G=\beta-\alpha$ a fáziseltolás, teljes fordulat erejéig. Ha $G=0$, a kimeneti szinusz eltűnik és a fázisa nem értelmezhető.

**Visszafelé is működik.** A kimenet amplitúdója $UA$, kezdőfázisa $\alpha+\varphi$. Például $A=0{,}5$ és $\varphi=-90^\circ$ esetén feleakkora a kilengés, a csúcs pedig negyed periódussal később érkezik.

## 2. Miért helyettesíthetünk az s helyére jω-t?

A [SYSTEM 2](../SYSTEM-02/SYSTEM-2022-2_Linearis_rendszermodellek.md) és a [SYSTEM 4](../SYSTEM-04/SYSTEM-2022-4_Tipikus_dinamikus_tagok.md) az átviteli függvényt zérus kezdeti feltételek mellett a kimenet és bemenet Laplace-transzformáltjának hányadosaként írta fel. Most azt keressük, hogyan hat a rendszer egyetlen harmonikus összetevőre.

### A levezetés egy elsőrendű tagon

A hőmérő egyszerű modellje $T\dot y+y=Ku$. A $T>0$ időállandó másodpercben mérhető, $K$ a statikus erősítés. Írjuk fel a szinuszokat komplex alakban. A fizikai jel a komplex kifejezés valós része.

$$
u_c(t)=\hat Ue^{j\omega t},\qquad
y_c(t)=\hat Ye^{j\omega t},\qquad
\dot y_c(t)=j\omega\hat Ye^{j\omega t}.
$$

1. **Deriválunk.** Az exponenciális függvény megmarad, és a kitevő deriváltja, $j\omega$ lesz a szorzó. Minden további deriválás újabb ilyen szorzót ad.
2. **Behelyettesítünk.** A közös időfüggő tényező mindkét oldalon megjelenik, ezért oszthatunk vele.

$$
(1+j\omega T)\hat Ye^{j\omega t}=K\hat Ue^{j\omega t}
\quad\Rightarrow\quad
G(j\omega)=\frac{\hat Y}{\hat U}=\frac K{1+j\omega T}.
$$

3. **Összevetjük a SYSTEM 4-gyel.** Ott $G(s)=K/(1+Ts)$ szerepelt. Ugyanezt kaptuk az $s=j\omega$ helyettesítéssel. A komplex frekvencia $s=\sigma+j\omega$ valós része most nulla, mert a vizsgáló szinusz amplitúdója időben állandó.

Általánosan, ha $G(s)=B(s)/D(s)$, akkor a rendszeregyenlet deriváltjai helyére a megfelelő hatványok kerülnek. Például a második derivált szorzója $(j\omega)^2=-\omega^2$. Ezért $G(j\omega)=B(j\omega)/D(j\omega)$, ahol a nevező nem nulla.

### Mikor mérhető így az eredmény?

Stabil, kauzális rendszer abszolút integrálható $g(t)$ súlyfüggvényénél a frekvenciafüggvény a súlyfüggvény Fourier-transzformáltja is. A [SYSTEM 3](../SYSTEM-03/SYSTEM-2022-3_Fourier_sor_Fourier_integral_es_Laplace.md) Laplace-integráljából a csillapító tényező ekkor elhagyható.

$$
G(j\omega)=\int_0^\infty g(t)e^{-j\omega t}\,dt.
$$

> Az algebrai helyettesítés önmagában nem igazolja a stabilitást. Az integrátornál például egy kezdeti szint megmaradhat. Ilyenkor a képlet a szinuszos válaszösszetevőt adja, és az origóbeli pólus miatt $\omega=0$ külön kezelendő.

**Méréskor** adj azonos amplitúdójú szinuszokat a bemenetre egymás után. Minden frekvencián várd meg a tranziens lecsengését, mérd meg a két amplitúdót és az összetartozó csúcsok időeltérését. Ha a kimenet $\Delta t$-vel késik, a fázisa a bemenethez képest $-\omega\Delta t$ radián, egész periódusnyi bizonytalansággal.

## 3. Nyquist és Bode – ugyanannak a pontnak két ábrázolása

Egy adott körfrekvencián az eredmény komplex szám. Ha $G(j\omega)=a+jb$, akkor az origótól mért távolság $A=\sqrt{a^2+b^2}$, a pozitív valós tengelytől mért irányszög $\varphi$. A szöghöz a számológépen az $\mathrm{atan2}(b,a)$ függvény használható, mert mindkét koordináta előjelét figyelembe veszi.

### Nyquist-diagram – hol van a komplex szám?

- Vízszintesen a valós rész, függőlegesen a képzetes rész szerepel. Az adott $\omega$ egy pontot ad. A frekvencia itt **paraméter**, ezért jelöld a növekedés irányát nyíllal és írd oda a jellegzetes frekvenciákat.
- Folytonosan változtatva a frekvenciát a vektor végpontja helygörbét jár be. A pozitív ág rajzolásához keresd meg a kis- és nagyfrekvenciás határértéket és a tengelymetszeteket.
- Valós együtthatóknál $G(-j\omega)=\overline{G(j\omega)}$. A negatív frekvenciák ága a valós tengelyre tükrözött görbe. A további ábrák a pozitív ágat mutatják.

### Bode-diagram – melyik frekvencián mi történik?

Két egymás alatti grafikon közös vízszintes tengelyén a pozitív $\omega$ **logaritmikus** beosztású. A 0,1 és 1, illetve az 1 és 10 közötti távolság ugyanakkora. Minden tízszeres változás egy **dekád**. A nulla nincs a logaritmikus tengelyen.

A felső görbe az amplitúdóviszonyt adja decibelben, az alsó a fázist fokban vagy radiánban. Azonos egységű jeleknél, illetve megfelelően normált amplitúdóviszonyra

$$
L(\omega)=20\log_{10}A(\omega),\qquad A=10^{L/20}.
$$

**Miért 20?** A teljesítményarányra $10\log_{10}$ használatos. Azonos impedancián a teljesítmény az amplitúdó négyzetével arányos, ezért $10\log_{10}(A^2)=20\log_{10}A$. A kétszeres amplitúdó kb. $+6$ dB, a fele kb. $-6$ dB, a tizede $-20$ dB.

| Nyquist-ábra | Bode-ábra ugyanott |
|---|---|
| A pont az egységkörön van | $A=1$, vagyis $L=0$ dB. |
| A pont az egységkör belsejében van, de nem az origóban | Az amplitúdószint negatív. |
| A pont a negatív valós féltengelyen van | A fázis $-180^\circ$ teljes fordulat erejéig. |

**Soros kapcsoláskor** az átviteli függvények szorzódnak. A logaritmus miatt a dB-értékek összeadódnak, ahogy a fázisok is. Ezért lehet az összetett Bode-görbét egyszerű tagokból felépíteni. A stabilitási kritériumok részletes tárgyalása a SYSTEM 6-hoz tartozik.

## 4. Nullad- és elsőrendű tag – rajzoljuk fel együtt

A hét alapalaknál $K,T,T_i,T_d>0$ és $\omega>0$. Legyen $x=\omega T$. Ez dimenzió nélküli szám, amely megmutatja, hol járunk az $\omega_b=1/T$ törésponti körfrekvenciához képest.

### Nulladrendű arányos tag (P)

$$
G(s)=K,\qquad G(j\omega)=K,\qquad A=K,\quad\varphi=0^\circ.
$$

Minden szinuszt ugyanannyiszorosára erősít. Nyquist-ábrája egyetlen pont, $(K,0)$. A Bode-ábrán két vízszintes egyenes látszik $20\log_{10}K$ dB és $0^\circ$ szinten. Negatív erősítésnél az amplitúdó $|K|$, a fázis $180^\circ$-kal változik.

### Elsőrendű arányos tag (PT1)

A 2. rész képletét a nevező komplex konjugáltjával bővítjük. Ettől a nevező valós lesz, és rögtön leolvasható a két Nyquist-koordináta.

$$
G(j\omega)=\frac K{1+jx}=\frac K{1+x^2}-j\frac{Kx}{1+x^2},
\qquad A=\frac K{\sqrt{1+x^2}},\quad\varphi=-\arctan x.
$$

A nevező hossza $\sqrt{1+x^2}$, szöge $\arctan x$. Osztáskor a nevező szögét kivonjuk, ezért késik a kimenet.

| Hely | Amplitúdó és fázis | Nyquist-pont |
|---|---|---|
| $x\to0$ | $K$ és $0^\circ$ | $(K,0)$ |
| $x=1$ | $K/\sqrt2$ és $-45^\circ$ | $(K/2,-K/2)$ |
| $x\to\infty$ | $A\approx K/x$, a fázis $-90^\circ$-hoz tart | Az origóhoz közelít alulról. |

A valós és képzetes részre $(a-K/2)^2+b^2=(K/2)^2$ teljesül. Ez **alsó félkör** jobbról balra, mert $b$ negatív. A Bode-közelítés először vízszintes, majd $-20$ dB/dekád meredekségű. A töréspontban a pontos érték $20\log_{10}(1/\sqrt2)\approx-3{,}01$ dB-lel tér el a kisfrekvenciás szinttől.

**Nagyobb időállandó** kisebb törésponti körfrekvenciát jelent. A lassabb hőmérő már kisebb frekvencián is észrevehetően csillapít.

**Fejben ellenőrizhető szabály.** Ha a frekvencia a töréspont felett már elég nagy, a nevezőben az 1 elhanyagolható. Tízszeres $\omega$ ilyenkor körülbelül tizedakkora amplitúdót jelent. Innen jön a $-20$ dB/dekád. A töréspontban még nem hanyagolhatod el az 1-et, mert ott a két tag hossza éppen egyenlő.

### Számolási példa – mit mutat a hőmérő?

A hőmérő statikus erősítése $K=1$, időállandója $T=2$ s. A környezet hőmérséklete a 20 °C-os középérték körül $4\cos(0{,}5t)$ °C szerint ingadozik. Az időt másodpercben mérjük. Mekkora a kijelzett ingadozás, és mikor látjuk a csúcsát?

**1. Azonosítsd a frekvenciát.** A koszinuszban $t$ szorzója $\omega=0{,}5$ rad/s. Ez éppen $1/T$, így $x=1$.

**2. Számold ki a komplex számot.** A Nyquist-görbén a félkör legalsó pontját kapjuk.

$$
G(j0{,}5)=\frac{1}{1+j}=\frac{1-j}{2}=0{,}5-j0{,}5.
$$

**3. Olvasd le a Bode-értékeket.** A vektor hossza $\sqrt{0{,}5^2+0{,}5^2}=1/\sqrt2$. A két koordináta abszolút értéke azonos, a pont a negyedik síknegyedben van. Így $L=-3{,}01$ dB és $\varphi=-45^\circ=-\pi/4$.

**4. Térj vissza az időtartományba.** A középérték marad 20 °C, az ingadozás amplitúdója $4/\sqrt2\approx2{,}83$ °C. A kijelzett hőmérséklet állandósult értéke °C-ban

$$
y(t)=20+2\sqrt2\cos(0{,}5t-\pi/4).
$$

A csúcs késése $\Delta t=-\varphi/\omega=(\pi/4)/0{,}5\approx1{,}57$ s. A képletbe radiánt helyettesítünk. Ez az adott szinuszra érvényes késés. Más frekvencián a PT1 más időeltolást ad.

> **Rajzoláskor** a vízszintes és a lejtő közelítő egyenest a töréspontnál kösd össze. A pontos amplitúdógörbét ott 3 dB-lel lejjebb vezesd. A fázis átmenetét közelítőleg $0{,}1/T$ és $10/T$ közé rajzolhatod.

**Így néz ki a PT1 Bode-diagramja.** A vízszintes tengely az $x=\omega T$ értékeit 1–2–5 osztással mutatja, ez közelítőleg logaritmikus beosztás. A pontok a pontos képletből számolt értékek, köztük egyenes szakaszok.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#1f6fb4, #9e9e9e"
---
xychart-beta
    title "PT1, K = 1: amplitúdó (kék: pontos, szürke: törtvonalas)"
    x-axis "x = ωT, dekádos beosztás" ["0,01", "0,02", "0,05", "0,1", "0,2", "0,5", "1", "2", "5", "10", "20", "50", "100"]
    y-axis "L [dB]" -40 --> 5
    line [0.0, 0.0, 0.0, 0.0, -0.2, -1.0, -3.0, -7.0, -14.1, -20.0, -26.0, -34.0, -40.0]
    line [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, -6.0, -14.0, -20.0, -26.0, -34.0, -40.0]
```

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#c0392b"
---
xychart-beta
    title "PT1: fázis"
    x-axis "x = ωT, dekádos beosztás" ["0,01", "0,02", "0,05", "0,1", "0,2", "0,5", "1", "2", "5", "10", "20", "50", "100"]
    y-axis "φ [fok]" -90 --> 0
    line [-0.6, -1.1, -2.9, -5.7, -11.3, -26.6, -45.0, -63.4, -78.7, -84.3, -87.1, -88.9, -89.4]
```

*A töréspontban ($x=1$) a pontos görbe 3 dB-lel a törtvonal alatt van, a fázis éppen $-45^\circ$. Egy dekáddal feljebb a két amplitúdógörbe már szinte egybeesik.*

## 5. Másodrendű arányos tag (PT2)

A zérus nélküli alapalakban $\omega_n=1/T$ a csillapítatlan sajátkörfrekvencia, $\zeta>0$ a csillapítási tényező. Más jelöléssel ez $\xi$. Most $x=\omega/\omega_n=\omega T$.

$$
G(s)=\frac K{T^2s^2+2\zeta Ts+1}
\quad\Rightarrow\quad
G(j\omega)=\frac K{1-x^2+j2\zeta x}.
$$

A mínuszjelet $j^2=-1$ adja. A nevező valós része $x=1$ fölött negatívvá válik, ezért a fázishoz különösen fontos a helyes síknegyed.

$$
A=\frac K{\sqrt{(1-x^2)^2+(2\zeta x)^2}},\qquad
\varphi=-\mathrm{atan2}(2\zeta x,1-x^2).
$$

- **Kis frekvencián** a nevező közel 1. A Nyquist-görbe $(K,0)$-ból indul, a Bode-szint közel $20\log_{10}K$ dB, a fázis közel nulla.
- **A sajátkörfrekvencián** a valós rész kiesik. $G=-jK/(2\zeta)$, így a görbe a negatív képzetes tengelyt metszi, a fázis $-90^\circ$.
- **Nagy frekvencián** az $x^2$ dominál. Az amplitúdó közel $K/x^2$, ezért dekádonként századrészére csökken, azaz a meredekség $-40$ dB/dekád. A fázis $-180^\circ$-hoz tart. A helygörbe az alsó félsíkon, balról közelít az origóhoz.

### Mikor van rezonanciacsúcs?

Kis csillapításnál a rendszer bizonyos ütemű gerjesztésre különösen nagy kilengéssel válaszol. A legnagyobb amplitúdó ott van, ahol a nevező abszolút értékének négyzete a legkisebb. A $q=x^2$ jelöléssel ez $q^2+(4\zeta^2-2)q+1$. A parabola minimuma $q=1-2\zeta^2$-nél van. Pozitív frekvenciájú csúcs tehát akkor létezik, ha

$$
0<\zeta<1/\sqrt2,\qquad \omega_r=\omega_n\sqrt{1-2\zeta^2}.
$$

Például $K=1$, $T=1$ s, $\zeta=0{,}5$ mellett a csúcs $0{,}707$ rad/s-nál van, $A\approx1{,}155$. Az $\omega_n=1$ rad/s pontban már csak $A=1$. A SYSTEM 4 szerinti lengő ugrásválaszhoz elég $\zeta<1$ pozitív csillapítás mellett. Ezért $\zeta=0{,}8$ esetén lehet túllövés rezonanciacsúcs nélkül.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#c0392b, #1f6fb4, #1e8449"
---
xychart-beta
    title "PT2, K = 1: amplitúdó (piros ζ = 0,1, kék ζ = 0,5, zöld ζ = 1)"
    x-axis "x = ω/ωn, dekádos beosztás" ["0,01", "0,02", "0,05", "0,1", "0,2", "0,5", "1", "2", "5", "10", "20", "50", "100"]
    y-axis "L [dB]" -80 --> 20
    line [0.0, 0.0, 0.0, 0.1, 0.3, 2.4, 14.0, -9.6, -27.6, -39.9, -52.0, -68.0, -80.0]
    line [0.0, 0.0, 0.0, 0.0, 0.2, 0.9, 0.0, -11.1, -27.8, -40.0, -52.0, -68.0, -80.0]
    line [0.0, 0.0, 0.0, -0.1, -0.3, -1.9, -6.0, -14.0, -28.3, -40.1, -52.1, -68.0, -80.0]
```

*A csillapítás hatása az amplitúdógörbén, ugyanazokon az 1–2–5 osztású pontokon. A $\zeta=0{,}1$ csúcsa közel $x=1$-nél kb. 14 dB. A $\zeta=0{,}5$ valódi csúcsa ($x\approx0{,}71$, kb. 1,2 dB) két mintapont közé esik. A $\zeta=1$ görbe a töréspontban $-6$ dB-en halad, és nincs csúcsa. Nagy frekvencián mindhárom $-40$ dB/dekád meredekséggel esik.*

**Határeset.** Ha $\zeta=0$ és $\omega=\omega_n$, akkor a nevező mindkét része nulla. Ilyenkor a rezonáns gerjesztésre a kilengés idővel nő, véges állandósult amplitúdót nem rendelhetünk hozzá.

## 6. Tiszta integráló és egytárolós integráló tag

### Tiszta integráló tag (I)

Az integráló tag a bemenetet időben összegzi. Egy lassú szinusz sokáig azonos előjelű, így több terület gyűlik össze a következő előjelváltásig. Gyors szinusznál kisebb lesz a kimenet kilengése.

$$
G(s)=\frac1{T_i s},\qquad
G(j\omega)=\frac1{j\omega T_i}=-\frac j{\omega T_i},
\qquad A=\frac1{\omega T_i},\quad\varphi=-90^\circ.
$$

A $T_i$ integrálási idő. Ha kétszeresére nő, az amplitúdó feleződik. A $1/j=-j$ azonosság miatt a Nyquist-pont a negatív képzetes féltengelyen van. Növekvő frekvenciával a negatív képzetes végtelenből az origó felé halad.

A Bode-szint $-20\log_{10}(\omega T_i)$, tehát végig $-20$ dB/dekád a meredekség. A görbe $\omega=1/T_i$ helyen metszi a 0 dB-es vonalat. Ez **egységerősítés**, itt nincs törés.

### Egytárolós integráló tag (IT1)

Vegyünk egy integrátort és kapcsoljunk vele sorba egy egységnyi statikus erősítésű PT1 tagot. A tároló időállandója $T$, az integrátoré $T_i$. A két szerep eltér.

$$
G(s)=\frac1{T_i s(1+Ts)},\qquad
G(j\omega)=\frac1{j\omega T_i}\cdot\frac1{1+jx}.
$$

$$
A=\frac1{\omega T_i\sqrt{1+x^2}},\qquad
\varphi=-90^\circ-\arctan x.
$$

- Kis frekvencián a tároló hatása elhanyagolható. A meredekség $-20$ dB/dekád, a fázis közel $-90^\circ$.
- $\omega=1/T$ esetén a tároló további $-45^\circ$-ot ad. A teljes fázis $-135^\circ$, az amplitúdó $T/(\sqrt2 T_i)$.
- Nagy frekvencián a két $-20$ dB/dekád összeadódik. Az eredő $-40$ dB/dekád, a fázis $-180^\circ$-hoz tart.

**Miért tolódik balra a Nyquist-görbe?** A konjugálttal bővítve

$$
G(j\omega)=-\frac{T}{T_i(1+x^2)}-j\frac1{\omega T_i(1+x^2)}.
$$

Mindkét koordináta negatív. Kis frekvencián a valós rész $-T/T_i$-hez tart, a képzetes rész negatív irányban korlátlan. A görbe innen a harmadik síknegyedben halad az origó felé. A két integráló tag állandó, nem nulla bemenetre tartósan növekvő vagy csökkenő kimenetet adhat.

## 7. Tiszta deriváló és közelítő deriváló tag

### Tiszta deriváló tag (D)

A deriváló tag a változás sebességére reagál. Azonos amplitúdó mellett a gyorsabb szinusz meredekebb. A koszinusz deriváltja $-\omega\sin(\omega t)=\omega\cos(\omega t+\pi/2)$, vagyis egy negyed periódussal előrébb jár.

$$
G(s)=T_d s,\qquad G(j\omega)=j\omega T_d,\qquad
A=\omega T_d,\quad\varphi=+90^\circ.
$$

A $T_d$ deriválási idő az amplitúdót arányosan skálázza. A Nyquist-pont az origótól felfelé halad a pozitív képzetes féltengelyen. A Bode-szint $20\log_{10}(\omega T_d)$, meredeksége $+20$ dB/dekád. Az egységerősítés helye $1/T_d$.

**Gyakorlati gond.** A gyors mérési zajt az ideális deriváló korlátlanul erősíthetné a frekvencia növelésével. Ezért a nagyfrekvenciás erősítést korlátozzuk.

### Közelítő deriváló tag (DT1)

Az ideális deriválót egy $T$ időállandójú, egységnyi statikus erősítésű tárolóval kapcsoljuk sorba.

$$
G(s)=\frac{T_ds}{1+Ts},\qquad
G(j\omega)=\frac{j\omega T_d}{1+jx},
\qquad A=\frac{\omega T_d}{\sqrt{1+x^2}},\quad
\varphi=90^\circ-\arctan x.
$$

- Ha $x\ll1$, a nevező közel 1. A meredekség $+20$ dB/dekád, a fázis közel $+90^\circ$.
- Ha $x=1$, a fázis $+45^\circ$ és $A=T_d/(\sqrt2 T)$.
- Ha $x\gg1$, a számláló és a nevező is arányos $\omega$-val. A hányados $T_d/T$-hez tart. Az amplitúdógörbe **emelkedik, majd vízszintessé válik**, a fázis nullához tart.

A Nyquist-görbéhez legyen $C=T_d/T$. A konjugálttal bővítés után

$$
G(j\omega)=C\frac{x^2}{1+x^2}+jC\frac{x}{1+x^2}.
$$

Ez az origóból $(C,0)$ felé futó **felső félkör**, legmagasabb pontja $(C/2,C/2)$. A PT1 alsó félkörétől az előjel és a bejárás is megkülönbözteti.

**Példa.** $T_d=2$ s és $T=0{,}5$ s esetén a töréspont $2$ rad/s. A nagyfrekvenciás erősítés 4-hez, azaz kb. $12{,}04$ dB-hez tart. A zaj erősítése véges, de továbbra is jelentős lehet.

**Gyors ellenőrzés.** A tárolós tagok aránya az ideális párjukhoz képest mindkét esetben $1/(1+jx)$. Ezért az IT1 és a DT1 egyaránt $45^\circ$-kal marad el a saját ideális párjától a töréspontban. A két eredmény mégis eltér, mert az egyik $-90^\circ$-ról, a másik $+90^\circ$-ról indul.

## 8. A hét tag egyben – amit fejből is érdemes tudni

A táblázatban $x=\omega T$. A nyilak a kis frekvenciától a nagy felé mutatnak. A meredekség dB/dekád egységű, és a közelítő egyenesekre vonatkozik. A fázisok a határértékeket mutatják.

| Tag | $G(j\omega)$ | Meredekség | Fázis | Nyquist, pozitív ág |
|---|---|---|---|---|
| P | $K$ | 0 | 0° | Egy pont |
| PT1 | $K/(1+jx)$ | 0 → −20 | 0° → −90° | Alsó félkör |
| PT2 | $K/(1-x^2+j2\zeta x)$ | 0 → −40 | 0° → −180° | Alul át a képzetes tengelyen |
| I | $1/(j\omega T_i)$ | −20 | −90° | Alulról az origóig |
| IT1 | $1/[j\omega T_i(1+jx)]$ | −20 → −40 | −90° → −180° | Bal alsó síknegyed |
| D | $j\omega T_d$ | +20 | +90° | Origóból felfelé |
| DT1 | $j\omega T_d/(1+jx)$ | +20 → 0 | +90° → 0° | Felső félkör |

A PT2 sor a két szélső meredekséget mutatja. Két különböző valós pólusnál a nevezőt két elsőrendű tényezőre bonthatod. Ha a két töréspont távol esik egymástól, középen egy $-20$ dB/dekád meredekségű szakaszt is látsz.

### Hogyan építsd fel a feleletet?

1. Indíts a szinuszos vizsgálattal. Mi állandó és mi változhat? Mondd ki a komplex csúcsértékek hányadosát.
2. Vezesd le az elsőrendű egyenletből a $j\omega$ helyettesítést. Azonosítsd a nevező hosszát és szögét.
3. Rajzolj egy félkört és két Bode-görbét. Jelöld be mindegyiken az $\omega=1/T$ pontot, és mondd el, mit mérnél ott.
4. A P és PT1 után magyarázd el a PT2 csillapítását. Az I és D az ellentétes meredekségről és fázisról ismerhető fel. Tegyél mindkettő mögé egy tárolót, és add össze a hatásokat.

### Csukd be a jegyzetet, és próbáld meg!

- Ha a Nyquist-pont $-j2$, mit mutat a két Bode-görbe?
- Egy PT1 erősítése 2. A töréspontban hány dB a pontos szint?
- Melyik tag fázisa $-135^\circ$ a saját tárolójának töréspontjában? Honnan jön a két szög?
- Melyik két tag Nyquist-görbéje fut a képzetes tengelyen, és milyen irányban?

**Ellenőrzés.** Az elsőnél kb. $+6{,}02$ dB és $-90^\circ$. A másodiknál $6{,}02-3{,}01=+3{,}01$ dB. A harmadik az IT1, mert $-90^\circ-45^\circ=-135^\circ$. Az utolsónál az I és D ágát keresd, és jelöld a növekvő frekvencia irányát is.

## 9. Források és eltérő jelölések

- **Hivatalos követelmény** – `system-2022-hu-221024020746.pdf`, SYSTEM-2022-5. A hét tag körét ez a lista határozza meg.
- **Tankönyv** – Kuczmann Miklós, `Jelek_es_rendszerek.pdf`, 88–94. oldal a komplex csúcsértékekről és a rendszeregyenletről, 95–102. oldal a Nyquist- és Bode-ábrázolásról, 103–104. oldal a másodrendű tényezőről.
- **Tárgyi tematika** – `Relm_temakorok_2024_vizsga_tetelek.pdf`, 1. oldal, 2. és 6. témakör. A tárgy és a záróvizsga számozása eltér.
- **Kéziratok** – `20260605_151748.jpg` és `20260605_151755.jpg` a komplex hányadosról és a rendszeregyenletről. A `20260605_152539.jpg` a P tagot, a `20260605_152555.jpg` a PT1 félkörét és az integrátort, a `20260605_152602.jpg` a PT2 csillapítását és a soros kapcsolást szemlélteti.
- **Szöveges átirat** – `Átírás_patrik_atirasa_az_en_rendszer_teteleim_alapjan.docx`, „Átviteli karakterisztika” és „Fontosabb jelátviteli tagok”. Az átirat $S$ bemeneti komplex csúcsértékét itt $\hat U$ jelöli.
- **Korábbi kidolgozások** – `5_2022.docx`, SYSTEM 5, hivatkozás a 34. oldalra. A `ilide.info-szollosi-15-pr_c9eb30fb800722deb7d10629dd24b5bd.pdf` 34–44. oldalán a korábbi 6. tétel tárgyalja ezt a témát. A `5_SYSTEM-2022-5.pdf` 1–2. és 5–7. oldalán szereplő magyarázatokat és ábrákat a fenti alapalakokkal érdemes összevetni.

> **A DT1 ábrájának olvasása.** A `5_SYSTEM-2022-5.pdf` 7. oldalán a felső görbe az amplitúdószintet mutatja. Ez emelkedik, majd közel vízszintes lesz. Az alsó görbén a fázissietés csökken 90°-ról 0° felé. A két görbe függőleges tengelyén más a mértékegység.

**Kapcsolat a korábbi tételekkel.** A [SYSTEM 3](../SYSTEM-03/SYSTEM-2022-3_Fourier_sor_Fourier_integral_es_Laplace.md) tételből a Fourier- és Laplace-transzformáció kapcsolata, a [SYSTEM 4](../SYSTEM-04/SYSTEM-2022-4_Tipikus_dinamikus_tagok.md) tételből a hét $G(s)$ alapalak szükséges. A hőmérős számpélda és a visszakérdezések ezek gyakorlására szolgálnak.
