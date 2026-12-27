# SYSTEM-2022-8 – P, PI, PD és PID időben és frekvenciában. A szabályozó hangolása

> **Hivatalos tétel**
>
> P-, PI-, PD- és PID-szabályozók jellemzése idő- és frekvenciatartományban (differenciálegyenlet, átmeneti függvény, átviteli karakterisztika). A PID-szabályozó jellemző paraméterei, hatásuk a szabályozás minőségi jellemzőire, a paraméterbeállítás módszerei.

## 1. Mit vizsgálunk, és mit adunk a bemenetre?

A szoba még 2 °C-kal hidegebb a kívántnál. Ha öt perce ugyanekkora a hiba, érdemes több hőt bevinni. Ha viszont a hiba két másodperc alatt esett 5 °C-ról 2 °C-ra, már célszerű lehet visszavenni a fűtést. Azonos pillanatnyi hibára más parancsot indokol a múltbeli eltérés és a változás sebessége.

**A [SYSTEM 7](../SYSTEM-07/SYSTEM-2022-7_Egyhurkos_szabalyozas_tipusszam_es_PID.md) tételben a teljes kört vizsgáltuk.** Itt először magát a szabályozót jellemezzük. Bemenete az $e(t)$ hibajel, kimenete az $u(t)$ végrehajtójel. A szakasz $P(s)$, a szabályozó $C(s)$. Nulla kezdeti feltételekkel, egységnyi negatív visszacsatolásnál

$$
C(s)=\frac{U(s)}{E(s)},\qquad G_0(s)=C(s)P(s),\qquad
G_R(s)=\frac{Y(s)}{R(s)}=\frac{G_0(s)}{1+G_0(s)}.
$$

| Kérdés | Vizsgálat | Mit figyelünk? |
|---|---|---|
| Hogyan avatkozik be? | Időegyenlet | Mit számol a hibából? |
| Mit tesz, ha hirtelen egységnyi lesz a hiba és úgy marad? | Átmeneti függvény | A szabályozó kimenetét egységugrásra |
| Mi történik lassú vagy gyors ingadozásnál? | Frekvenciakarakterisztika | A szinuszos összetevő erősítését és fáziseltolását |
| Milyen gyorsan áll be a szoba hőmérséklete? | Zárt kör vizsgálata | A szakasz és a szabályozó együttes válaszát |

### Két jelölés ugyanarra az ideális PID-re

$$
C(s)=K_P+\frac{K_I}{s}+K_Ds
=K_P\left(1+\frac{1}{T_I s}+T_Ds\right).
$$

A párhuzamos alakban az ágak erősítéseit adjuk meg. A kiemelt erősítésű, standard alakban $K_P$ az arányos erősítés, $T_I$ az integrálási idő, $T_D$ a deriválási idő. A két időállandót másodpercben mérjük. A tagokat összevetve $K_I=K_P/T_I$ és $K_D=K_PT_D$.

> **Végig használt példa.** Legyen $K_P=2$, $T_I=10$ s és $T_D=0{,}1$ s. Ekkor $K_I=0{,}2$ és $K_D=0{,}2$. Az I-ág kikapcsolása $K_I=0$, azaz $T_I\to\infty$. A D-ágat $T_D=0$ kapcsolja ki.

## 2. Időtartomány – a négy szabályozó egyetlen képletből

A P-ág a hiba pillanatnyi értékét veszi, az I-ág az előjeles területét gyűjti, a D-ág a meredekségét méri. A három párhuzamos ág kimenete összeadódik. Nulla kezdeti integrátorállapottal

$$
u(t)=K_Pe(t)+K_I\int_0^t e(\xi)\,d\xi+K_D\dot e(t).
$$

A pont idő szerinti deriválást jelöl. Az integrált tartalmazó egyenlet mindkét oldalát deriválva az integrál helyén maga a hibajel marad. Így jutunk a differenciálegyenlethez. Az eredeti integrátorállapotot a megoldáskor figyelembe kell venni.

| Típus | Bemenet és kimenet kapcsolata | Átviteli függvény $C(s)$ |
|---|---|---|
| P | $u=K_Pe$ (algebrai kapcsolat) | $K_P$ |
| PI | $\dot u=K_P\dot e+K_Ie$ | $K_P+K_I/s$ |
| PD | $u=K_Pe+K_D\dot e$ | $K_P+K_Ds$ |
| PID | $\dot u=K_P\dot e+K_Ie+K_D\ddot e$ | $K_P+K_I/s+K_Ds$ |

### Hogyan kapom az átmeneti függvényt?

Az **átmeneti függvény** $v(t)$ a kezdetben nyugalomban lévő tag válasza egységugrásra. Most a hibajel ugrik egységnyit, $e(t)=\varepsilon(t)$, így $E(s)=1/s$. Szorozd meg az átviteli függvényt $1/s$-sel, majd transzformáld vissza.

$$
V_{PID}(s)=\frac{C(s)}s=\frac{K_P}s+\frac{K_I}{s^2}+K_D.
$$

| Típus | Átmeneti függvény $v(t)$ | Mit rajzolj? |
|---|---|---|
| P | $K_P\varepsilon(t)$ | Ugrás $K_P$ magasságig, utána vízszintes |
| PI | $(K_P+K_It)\varepsilon(t)$ | Ugrás, majd $K_I$ meredekségű egyenes |
| PD | $K_P\varepsilon(t)+K_D\delta(t)$ | Ugrás és az origóban impulzus |
| PID | $(K_P+K_It)\varepsilon(t)+K_D\delta(t)$ | Ugrás, rámpa és induló impulzus |

A Dirac-impulzus az egységugrás deriváltja. A nyíl mellé írt $K_D$ az impulzus **területe**. A példában $t=5$ s-nál a P és PD kimenete 2, a PI és PID kimenete $2+0{,}2\cdot5=3$. Az induló impulzus ekkor már nem járul hozzá a jelhez.

> **Miért nő a PI kimenete, ha a szabályozás célja a beállás?** Itt mesterségesen fenntartjuk az egységnyi hibát. Zárt körben a kimenet visszahat a hibára, így az integrálás lelassulhat és megállhat.

## 3. Frekvenciatartomány – mit olvasunk le a Bode-diagramról?

A frekvenciafüggvényt az $s=j\omega$ behelyettesítéssel kapjuk, ahol $j^2=-1$ és $\omega=2\pi f$ a körfrekvencia rad/s-ban. Ha $C(j\omega)=a+jb$, akkor a szinuszos összetevő amplitúdóját a komplex szám hossza szorozza, fázisát a szöge tolja el.

$$
M=\sqrt{a^2+b^2},\qquad A_{\mathrm{dB}}=20\log_{10} M,\qquad
\varphi=\arctan(b/a)\quad (a>0).
$$

A következő ideális szabályozókra $K_P>0$, $\omega>0$. A Bode-ábra vízszintes tengelye logaritmikus. Egy dekád tízszeres frekvenciát jelent. Ha közben az amplitúdó tízszeres lesz, a változás $20\log_{10}10=20$ dB.

### P – ugyanakkora erősítés minden frekvencián

$C_P(j\omega)=K_P$ pozitív valós szám. Az amplitúdóábra vízszintes, a fázis $0^\circ$. A példában $20\log_{10}2\approx6{,}02$ dB. A P-tag önmagában nem tolja el a fázist, de a teljes hurok vágási frekvenciáját megváltoztathatja.

### PI – a lassú eltéréseket erősen kiemeli

Mivel $1/j=-j$, az I-ág negatív képzetes részt ad. Ezért a PI fázisa negatív.

$$
C_{PI}(j\omega)=K_P\left(1-\frac{j}{\omega T_I}\right),
\quad M=K_P\sqrt{1+\frac{1}{(\omega T_I)^2}},
\quad \varphi=-\arctan\frac{1}{\omega T_I}.
$$

- Ha $\omega T_I\ll1$, az integrátor dominál. Az amplitúdó közel $K_P/(\omega T_I)$, a meredekség −20 dB/dekád, a fázis közel $-90^\circ$.
- Ha $\omega T_I\gg1$, a P-ág dominál. Az amplitúdó $K_P$-hez, a fázis nullához tart.
- Azonos vágási frekvencián a PI fáziskésése a P-taghoz képest csökkenti a fázistartalékot ([SYSTEM 6](../SYSTEM-06/SYSTEM-2022-6_Stabilitasvizsgalat_Nyquist_Bode_es_tartalekok.md)). A vágási frekvencia is eltolódhat, ezért a teljes hurok új 0 dB-es metszésénél kell leolvasni a fázist. Az I-ág tehát megszünteti az állandó alapjel maradó hibáját, de a fáziskésése miatt csökkentheti a stabilitási tartalékot.

### PD – a gyors változásokat emeli ki

$$
C_{PD}(j\omega)=K_P(1+j\omega T_D),
\quad M=K_P\sqrt{1+(\omega T_D)^2},
\quad \varphi=\arctan(\omega T_D).
$$

- Ha $\omega T_D\ll1$, a P-ág dominál. Az amplitúdó közel $K_P$, a fázis közel nulla.
- Ha $\omega T_D\gg1$, a D-ág dominál. Az amplitúdó közel $K_P\omega T_D$, a meredekség +20 dB/dekád, a fázis $+90^\circ$-hoz tart.
- A pozitív fázis, a **fázissietés**, a hurokban növelheti a fázistartalékot. Ezért javíthatja a D-ág a csillapítást.

> **Két biztos pont a rajzhoz.** A PI töréspontja $1/T_I$, a PD-é $1/T_D$. Ott a két ág azonos nagyságú és egymásra merőleges a komplex síkon. Az eredő mindkét esetben $K_P\sqrt2$, vagyis 3,01 dB-lel a P-szint felett van. A fázis rendre $-45^\circ$ és $+45^\circ$.

**A Nyquist-diagramon** a négy ideális szabályozót $\omega>0$ mellett ábrázoljuk. Mindegyik valós része $K_P$, csak a képzetes rész változik a frekvenciával.

| Típus | Görbe a komplex síkon |
|---|---|
| P | Egyetlen pont a $K_P$ helyen |
| PI | A $\mathrm{Re}=K_P$ függőleges félegyenes alsó fele. $\omega\to0$ esetén $-j\infty$ felől indul, és felfelé haladva a $K_P$ ponthoz tart. |
| PD | Ugyanez a félegyenes a $K_P$ ponttól felfelé |
| PID | A teljes $\mathrm{Re}=K_P$ egyenes alulról felfelé. A valós tengelyt $\omega_0=1/\sqrt{T_IT_D}$-nél metszi. |

## 4. PID – hol oltja ki egymást az I és a D?

A P-ág a valós tengelyen marad, az I-ág lefelé, a D-ág felfelé mutat a képzetes tengelyen. Az ágak **komplex értékeit** adjuk össze. A dB-értékek összeadása soros tagokra érvényes.

$$
C_{PID}(j\omega)=K_P(1+jq),\qquad
q=\omega T_D-\frac{1}{\omega T_I}.
$$

$$
M=K_P\sqrt{1+q^2},\qquad \varphi=\arctan q.
$$

### Hogyan rajzold fel?

Ha a két időállandó jól elkülönül, $T_I\gg T_D$, akkor három jellegzetes tartományt látsz.

| Körfrekvencia | Domináns ág | Amplitúdó meredeksége | Fázis közelítőleg |
|---|---|---|---|
| $\omega\ll1/T_I$ | I | −20 dB/dekád | $-90^\circ$ |
| $1/T_I\ll\omega\ll1/T_D$ | P | 0 dB/dekád | $0^\circ$ |
| $\omega\gg1/T_D$ | D | +20 dB/dekád | $+90^\circ$ |

Az $1/T_I$ és $1/T_D$ itt az ágak összehasonlításából kapott tájékozódási pontok. A PID pontos görbéjét a fenti $q$ adja. Az amplitúdó ott a legkisebb, ahol $q^2=0$.

$$
\omega T_D=\frac{1}{\omega T_I}
\quad\Rightarrow\quad
\omega_0=\frac{1}{\sqrt{T_IT_D}}.
$$

A példában $1/T_I=0{,}1$ és $1/T_D=10$ rad/s. A kettő mértani közepe 1 rad/s. Itt a képzetes részek kiesnek, csak a 2-es erősítés marad.

| $\omega$ (rad/s) | $q$ | Amplitúdó (dB) | Fázis |
|---|---|---|---|
| 0,1 | −0,99 | 8,99 | −44,7° |
| 1 | 0 | 6,02 | 0° |
| 10 | 0,99 | 8,99 | +44,7° |

Az ideális PID nagy frekvencián egyre jobban erősít. A szűrt változat görbéje ehelyett véges szinten állandósul, a fázisa pedig visszatér nullához. Az eltérést az 5. rész vezeti le.

## 5. Miért szűrjük a D-ágat?

Tegyük fel, hogy a mért hibán $0{,}01\sin(\omega t)$ zaj ül. Deriválás után a zaj hozzájárulása $0{,}01K_D\omega\cos(\omega t)$. A zaj kicsi maradt a bemeneten, a végrehajtójelben mégis egyre nagyobb ingadozást okoz, ahogy nő a frekvencia.

### A szűrt deriváló

Az ideális deriválót egy elsőrendű aluláteresztő taggal kötjük sorba. A szűrő időállandója $T_f>0$. A jegyzet itt $T_1$-et is használ, ezt a betűt a hangolásnál a szakasz időállandójának tartjuk fenn.

$$
C_{D,f}(s)=\frac{K_Ds}{1+T_fs},\qquad
C_{PID,f}(s)=K_P\left(1+\frac{1}{T_Is}+\frac{T_Ds}{1+T_fs}\right).
$$

- **Kis frekvencián** $\omega T_f\ll1$, a nevező közel 1, így a D-ág alig változik.
- **Nagy frekvencián** a számlálóban és a nevezőben is $s$ dominál. A D-ág erősítése $K_D/T_f$-hez tart. Az egész szűrt PID-é $K_P+K_D/T_f$, mert az I-ág hozzájárulása eltűnik.
- **Következmény.** A szűrés korlátozza az erősítést, de csökkenti a nagyfrekvenciás fázissietést is. A szűrővel együtt kell ellenőrizni a stabilitási tartalékokat.

**Ábra a példára.** $K_P=2$, $T_I=10$ s, $T_D=0{,}1$ s, a szűrt változatnál $T_f=0{,}01$ s. A szomszédos frekvenciák aránya $\sqrt{10}\approx3{,}16$, vagyis két pont jut egy dekádra. Kék az ideális, szürke a szűrt PID.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#1f6fb4, #9e9e9e"
---
xychart-beta
    title "PID amplitúdóviszony"
    x-axis "Körfrekvencia (rad/s)" ["0,01", "0,032", "0,1", "0,32", "1", "3,2", "10", "32", "100", "320", "1000"]
    y-axis "Szint (dB)" 0 --> 50
    line [26.1, 16.4, 9.0, 6.4, 6.0, 6.4, 9.0, 16.4, 26.1, 36.0, 46.0]
    line [26.1, 16.4, 9.0, 6.4, 6.0, 6.4, 9.4, 16.8, 23.9, 26.4, 26.8]
```

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#1f6fb4, #9e9e9e"
---
xychart-beta
    title "PID fázis"
    x-axis "Körfrekvencia (rad/s)" ["0,01", "0,032", "0,1", "0,32", "1", "3,2", "10", "32", "100", "320", "1000"]
    y-axis "Fázis (fok)" -90 --> 90
    line [-84.3, -72.4, -44.7, -15.9, 0.0, 15.9, 44.7, 72.4, 84.3, 88.2, 89.4]
    line [-84.3, -72.4, -44.7, -15.9, 0.0, 15.7, 41.7, 56.4, 39.8, 15.9, 5.2]
```

Az ideális amplitúdógörbe az 1 rad/s-os minimum körül szimmetrikus. A szűrt görbe $1/T_f=100$ rad/s fölött a $20\log_{10}22\approx26{,}8$ dB-es szint felé tart. Fázisa kb. 30 rad/s körül éri el a legnagyobb sietést, utána visszatér nullához.

### Mi lesz az impulzusból?

Egységugrásra a szűrt D-ág kimenetének transzformáltja $K_D/(1+T_fs)$. Visszatranszformálva, majd a P- és az I-ágat hozzáadva, $t\geq0$ esetén

$$
v_{PID,f}(t)=K_P+K_It+\frac{K_D}{T_f}e^{-t/T_f}.
$$

A szűrt PD ugyanezt adja a $K_It$ tag nélkül. A tűszerű impulzust véges, lecsengő jel váltja fel. A kezdőérték a példában $T_f=0{,}01$ s mellett $2+0{,}2/0{,}01=22$. Egy időállandó múlva a D-rész a kezdeti 20-ról $20/e\approx7{,}36$-ra csökken.

> **Gyakorlati kiegészítés.** Ha a D-ág a mért kimenet negatív deriváltját kapja, az alapjel ugrása nem okoz közvetlen deriválási lökést. A mérési zaj ettől még jelen van. Ez az elrendezés az alapjel változásakor eltér a teljes hibát deriváló modelltől.

## 6. Mit jelent a jó beállítás?

A **hangolás** során a szabályozó paramétereit úgy választjuk meg, hogy a teljes zárt kör megfeleljen az előírásoknak. Először a stabilitást vizsgáljuk. Utána külön megnézzük az alapjel követését, a zavarok elnyomását és a szükséges beavatkozást.

### Mivel mérhető a minőség?

- **Maradó hiba.** Mennyi eltérés marad hosszú idő után? Egységnyi, zajmentes visszacsatolásnál $e_\infty=\lim_{t\to\infty}(r(t)-y(t))$.
- **Felfutási idő.** Például mennyi idő alatt jut el a válasz a teljes változás 10%-ától a 90%-áig?
- **Túllendülés.** Mennyivel megy a kimenet a végérték fölé? Nulláról induló, pozitív végértékű válasznál $100(y_{\max}-y_\infty)/y_\infty$ százalék.
- **Beállási vagy szabályozási idő.** Mikortól marad végig az előírt sávon, például a végérték ±2%-án belül? Az első belépés önmagában kevés.

### Mit változtat egy paraméter növelése?

A táblázat a standard alakra vonatkozik. A soronként megnevezett paramétert növeljük, a másik kettő változatlan. Az eredmény a szakasztól is függ.

| Változtatás | Közvetlen hatás | Gyakori következmény |
|---|---|---|
| $K_P$ nő | Mindegyik aktív ág erősödik | Gyorsabb felfutás, 0-s típusnál kisebb ugráshiba. Nőhet a túllendülés, csökkenhet a stabilitási tartalék. |
| $T_I$ nő | $K_I=K_P/T_I$ csökken | Lassabb hibakorrekció, gyakran kisebb túllendülés, hosszabb beállás. |
| $T_D$ nő | $K_D=K_PT_D$ nő | Megfelelő tartományban jobb csillapítás, kisebb túllendülés, de nagyobb zajérzékenység és beavatkozási csúcs. |

**Miért nem mindegy, mit nevezünk integrálási paraméternek?** Ha $K_P=2$ mellett $T_I$ értékét 10-ről 5 s-ra csökkentjük, $K_I$ megduplázódik. A tartós hiba kétszer olyan gyorsan változtatja az I-ág kimenetét. A gyorsabb korrekció miatt a rendszer túl is lendülhet.

Stabil körben az integrátor megfelelő feltételek mellett megszünteti az állandó alapjel maradó hibáját. A D-ág állandó hibára nullát ad. Telítésnél az I-ág túlzott felhalmozódását például feltételes integrálással korlátozzuk.

> **Ellenőrzés hangolás után.** A gyorsabb felfutás hosszabb beállással is járhat, ha a kimenet többször kileng. Nézd meg a beavatkozójel csúcsát is. A modellben kért 120%-os szelepnyitás a valóságban nem teljesül.

## 7. Zárt köri Ziegler–Nichols-módszer

A hangoláshoz itt a **stabilitás határát** használjuk. Azt keressük, milyen arányos erősítésnél alakul ki éppen állandó amplitúdójú lengés, és mennyi annak periódusideje. A módszer a mért körből indul ki, részletes szakaszmodell nélkül is alkalmazható. A régi kidolgozások ezt **Ziegler–Nichols 2. módszerének** nevezik. A kritikus erősítés modellből, például gyökhelygörbéből is meghatározható.

### Mit mérünk?

1. A visszacsatolás zárva marad. Csak a P-ág működik, $T_I\to\infty$ és $T_D=0$.
2. Kis erősítésről indulva a vizsgált modellben megkeressük a csillapodó és növekvő lengés határát. Az ehhez tartozó erősítés $K_{\mathrm{krit}}$.
3. Két egymást követő azonos irányú csúcs távolsága a kritikus periódusidő, $T_{\mathrm{krit}}$. Ha a kritikus körfrekvenciát ismerjük, $T_{\mathrm{krit}}=2\pi/\omega_{\mathrm{krit}}$.
4. A klasszikus táblázatból kiolvassuk a választott szabályozó kezdőértékeit, majd ellenőrizzük a zárt kör válaszát.

| Típus | $K_P$ | $T_I$ | $T_D$ |
|---|---|---|---|
| P | $0{,}5K_{\mathrm{krit}}$ | I kikapcsolva | 0 |
| PI | $0{,}45K_{\mathrm{krit}}$ | $0{,}83T_{\mathrm{krit}}$ | 0 |
| PID | $0{,}6K_{\mathrm{krit}}$ | $0{,}5T_{\mathrm{krit}}$ | $0{,}125T_{\mathrm{krit}}$ |

### A kézirat szakaszával kiszámolva

Legyen $P(s)=0{,}8/(1+s)^3$. A [SYSTEM 6](../SYSTEM-06/SYSTEM-2022-6_Stabilitasvizsgalat_Nyquist_Bode_es_tartalekok.md) tételből ismert kritikus pontnál a felnyitott kör értéke $K_{\mathrm{krit}}P(j\omega_{\mathrm{krit}})=-1$. A három egyforma tényező egyenként $-60^\circ$ fázist ad, így összesen $-180^\circ$-ot kapunk.

$$
\arctan\omega_{\mathrm{krit}}=60^\circ,\quad
\omega_{\mathrm{krit}}=\sqrt3,\quad
\lvert P(j\sqrt3)\rvert=\frac{0{,}8}{(\sqrt{1+3})^3}=0{,}1.
$$

Az egységnyi amplitúdóhoz tízszeres erősítés kell. Így $K_{\mathrm{krit}}=10$ és $T_{\mathrm{krit}}=2\pi/\sqrt3\approx3{,}63$ s. A PID-sor eredménye

$$
K_P=6,\qquad T_I\approx1{,}81\ \mathrm{s},\qquad T_D\approx0{,}45\ \mathrm{s}.
$$

> **Korlát.** Egyes szakaszoknál nincs véges kritikus erősítés. Másutt a próba veszélyes lenne vagy a telítés okozna látszólag állandó lengést. Ilyenkor modellből vagy más hangolási módszerrel indulunk. A klasszikus beállítás jelentős túllendülést adhat.

## 8. Nyílt köri Ziegler–Nichols-módszer

A szakasz bemenetén hozunk létre ugrást, és a kimenetét figyeljük. A mérés alatt a visszacsatolást felnyitjuk. A klasszikus módszer stabil, új egyensúlyi értékre beálló, aperiodikus, közel S alakú válasz esetén használható. A régi kidolgozásokban ez a **Ziegler–Nichols 1. módszere**.

### Hogyan lesz a mért görbéből három szám?

Az eredeti szakaszt egytárolós, holtidős modellel közelítjük. Ennek gyakori rövidítése PT1H, PT1Th vagy FOPDT.

$$
P(s)\approx\frac{k}{1+T_1s}e^{-\tau s}.
$$

1. **Szakaszerősítés.** A kimenet teljes változását elosztjuk a bemeneti ugrással, $k=\Delta y/\Delta u$. Csak egységugrásnál azonos a kimenet változásával.
2. **Látszólagos holtidő.** Az S alakú görbe legmeredekebb pontjában érintőt húzunk. Az érintő és a kezdeti szint metszésének időpontja az ugrástól mérve $\tau$.
3. **Időállandó.** Ugyanezen érintő kezdeti és végső szinttel alkotott metszéspontjai között eltelt idő $T_1$.

Az illesztett elsőrendű modell a holtidő után egy időállandóval jár a teljes változás $1-e^{-1}\approx63{,}2\%$-ánál. A mért S-görbe ezen pontja eltérhet a modellétől.

### A klasszikus nyílt köri táblázat

Legyen $a=T_1/(k\tau)$. Most a szakasz adataiból számítjuk az erősítést. Az előző rész kritikus periódusidejére itt nincs szükség.

| Típus | $K_P$ | $T_I$ | $T_D$ |
|---|---|---|---|
| P | $a$ | I kikapcsolva | 0 |
| PI | $0{,}9a$ | $3{,}33\tau$ | 0 |
| PID | $1{,}2a$ | $2\tau$ | $0{,}5\tau$ |

**Példa.** A bemenet 2 egységgel nő, a kimenet 4-gyel. Az érintő az ugrás után 2 s-nál metszi a kezdeti, 12 s-nál a végső szintet. Így $k=2$, $\tau=2$ s, $T_1=12-2=10$ s és $a=10/(2\cdot2)=2{,}5$. A PID-sor alapján

$$
K_P=3,\qquad T_I=4\ \mathrm{s},\qquad T_D=1\ \mathrm{s}.
$$

**Gyors ellenőrzés.** Ha $\tau$ közel nulla, a képlet túl nagy erősítést kérhet. Nulla holtidővel az osztás értelmetlen. Ha a szakasz nyílt körben nem áll be, a fenti mérésből a szükséges végértéket sem kapjuk meg.

## 9. Lambda-hangolás – induljunk ki a kívánt válaszból

Válasszuk meg, milyen gyorsan kövesse a kimenet az alapjelet. A kívánt zárt kör legyen egységnyi erősítésű, elsőrendű, a szakasz elkerülhetetlen holtidejével.

$$
P(s)=\frac{k}{1+T_1s}e^{-\tau s},\qquad
G_R(s)=\frac{e^{-\tau s}}{1+\lambda s}.
$$

A $\lambda>0$ a **kívánt zárt köri időállandó**. A célmodell a holtidő letelte után $\lambda$ idő alatt teszi meg a változás 63,2%-át. Kisebb $\lambda$ gyorsabb követést és jellemzően nagyobb beavatkozást igényel. Nagyobb $\lambda$ lassabb, a modellhibákat gyakran jobban tűrő beállítást ad.

**Honnan indulj a választással?** Az egyetemi jegyzet gyakori kiindulásként $T_1$ és $3T_1$ közötti $\lambda$-t említ. Jelentős holtidőnél ennél lassabb célmodell is indokolt lehet. Ez hangolási ajánlás, a zárt kör stabilitását külön ellenőrizni kell.

### 1. Fejezzük ki a szabályozót a SYSTEM 7 képletéből

$$
G_R=\frac{CP}{1+CP}
\quad\Rightarrow\quad G_R+G_RCP=CP
\quad\Rightarrow\quad G_R=CP(1-G_R).
$$

$$
C=\frac{G_R}{P(1-G_R)}
=\frac{1+T_1s}{k(1+\lambda s-e^{-\tau s})}.
$$

A számlálóban és a szakaszban közös késleltetés kiesett, de az $1-G_R$ tényezőben még szerepel. Ezért a pontos eredmény holtidővel általában nem egyszerű PI.

### 2. Holtidő nélkül pontos PI-t kapunk

Ha $\tau=0$, akkor $e^{-\tau s}=1$. A nevezőben csak $k\lambda s$ marad. Emeljük ki a közös erősítést, hogy felismerjük a standard PI-alakot.

$$
C(s)=\frac{1+T_1s}{k\lambda s}
=\frac{T_1}{k\lambda}\left(1+\frac{1}{T_1s}\right)
\quad\Rightarrow\quad K_P=\frac{T_1}{k\lambda},\quad T_I=T_1.
$$

**Visszaellenőrzés.** A szakasz és a szabályozó szorzata $CP=1/(\lambda s)$. Visszacsatolva $G_R=1/(1+\lambda s)$, pontosan a kívánt modell.

### 3. Mit változtat a holtidő?

**Kiegészítés.** Kis frekvencián $e^{-\tau s}\approx1-\tau s$. Ezzel a nevező $k(\lambda+\tau)s$ lesz. Az így kapott PI-közelítés $K_P=T_1/[k(\lambda+\tau)]$, $T_I=T_1$. Ez a holtidőt figyelembe vevő IMC-változat. Az egyetemi jegyzet egyszerű PI-sora a 2. lépés képletét adja.

A 8. rész $k=2$, $T_1=10$ s, $\tau=2$ s szakaszára $\lambda=10$ s mellett az egyszerű PI erősítése $0{,}5$, a holtidőt figyelembe vevő közelítésé $10/24\approx0{,}417$. Mindkét esetben $T_I=10$ s. A célmodell az alapjelkövetést írja elő, a zavarelnyomást külön kell ellenőrizni.

## 10. Szóbeli felelet és önellenőrzés

### Melyik módszert mikor választanád?

| Kiinduló információ | Módszer | Mit kell megadni? |
|---|---|---|
| Mérhető a stabilitási határ | Zárt köri Ziegler–Nichols | Kritikus erősítés és periódusidő |
| Ismert a szakasz S alakú ugrásválasza | Nyílt köri Ziegler–Nichols | $k$, $T_1$, $\tau$ |
| Van modell és előírt követési sebesség | Lambda-hangolás | Szakaszparaméterek és kívánt $\lambda$ |
| Van működő kezdőbeállítás | Kézi finomhangolás | Egy paraméter változtatása után azonos feltételek mellett újramért válasz |

További lehetőség a frekvenciatartománybeli tervezés, amikor például a [SYSTEM 6](../SYSTEM-06/SYSTEM-2022-6_Stabilitasvizsgalat_Nyquist_Bode_es_tartalekok.md) tételben megismert fázistartalékot írjuk elő. Optimalizáláskor egy kiválasztott hibamértéket csökkentünk. Az $\int_0^\infty e^2(t)\,dt$ például a nagy eltéréseket erősen bünteti, ha az integrál véges.

### Feleletvázlat emlékezetből

1. Felírom a PID időegyenletét. A hiányzó ágakat elhagyva megkapom a P, PI és PD változatot. A differenciálegyenlethez az integrált tartalmazó alakot deriválom.
2. A szabályozó ugrásválaszához $C(s)/s$-t transzformálom vissza. A frekvenciafüggvényhez $s=j\omega$-t helyettesítek be. Felrajzolom az I, P és D tartományt, majd megmutatom a szűrő hatását.
3. Elmagyarázom a paraméterek hatását, összehasonlítom a két Ziegler–Nichols-kísérletet, végül levezetem a lambda-hangolás PI-alakját.

**Három visszakérdezés.** Melyik jel ugrik a szabályozó átmeneti függvényénél? Miért gyengül az I-hatás, ha $T_I$ nő? Melyik időállandót választhatom meg a lambda-módszernél?

**Ellenőrzés.** A hibajel ugrik. Rögzített $K_P$ mellett $K_I=K_P/T_I$ csökken. A kívánt zárt köri időállandót választom meg, a szakasz $T_1$ értékét a modellből kapom.

### Források és tájékozódási pontok

- [Hivatalos tételsor](../../README.md#system), `system-2022-hu-221024020746.pdf`, SYSTEM-2022-8. `Relm_temakorok_2024_vizsga_tetelek.pdf`, 2. o., 8–9. témakör.
- `REjegyzet_csak_saját_használatra.pdf`, a PDF-néző szerinti 71–75., 105–110., 114–122. és 130–142. o. Kiemelten a 76–78. ábra, a 133. és 136. oldal két hangolási táblázata, valamint a 89. ábra és a 140. oldal PI-sora.
- `Rendszerelmélet vizsga.docx`, 8. tétel. `Átírás_patrik_atirasa_az_en_rendszer_teteleim_alapjan.docx`, PID a frekvenciatartományban. Kéziratok a görbékhez és a hangoláshoz, `20260605_151035.jpg`, `20260605_151045.jpg`, `20260605_151057.jpg`, `20260605_151104.jpg`.
- `8_2022.docx`, `8_SYSTEM-2022-8.pdf`, 1–5. o. (a PI tartalékcsökkentő hatása a 2., a két Ziegler–Nichols-módszer számozása a 4–5. oldalon) és `ilide.info-szollosi-15-pr_c9eb30fb800722deb7d10629dd24b5bd.pdf`, 60–72. o. A PID ugrásválaszában az I-ág rámpája is szerepel.
- [MathWorks – standard PID és szűrés](https://www.mathworks.com/help/control/ref/pidstd.html), [APMonitor – a holtidős PI-közelítés](https://apmonitor.com/pdc/index.php/Main/ProportionalIntegralControl).
