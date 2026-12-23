# SYSTEM-2022-3 – Fourier-sor, Fourier-integrál és Laplace-transzformáció

> **Hivatalos tétel**
> Fourier-sor, Fourier-integrál, a spektrum fogalma. A Fourier- és Laplace-transzformáció alkalmazhatósága, azonosságai. Inverz-transzformációk.

## Melyik módszer mire ad választ?

Képzelj el egy fűtőtestet, amelyet egy vezérlő kapcsolgat. Ha percenként ugyanazt a ki-be kapcsolási mintát ismétli, a teljesítményjel **periodikus**. A Fourier-sor megmutatja, mely harmonikusokból áll. Ha egyszer kapcsoljuk be tíz másodpercre, majd kikapcsoljuk, egy **véges impulzust** kapunk. A Fourier-integrál segítségével leírhatjuk, hogyan oszlanak el az összetevői a frekvenciák között. Ha bekapcsoljuk és bekapcsolva hagyjuk, **ugrásjelet** kapunk. A Laplace-transzformációval kiszámíthatjuk, hogyan melegszik fel a szoba az első pillanattól az új egyensúlyig.

| Módszer | Mit számítunk ki? | Hogyan állítjuk vissza a jelet? |
|---|---|---|
| Fourier-sor | A periodikus jel harmonikusainak együtthatóit. | Összeadjuk a megfelelően súlyozott harmonikusokat. |
| Fourier-transzformáció | A jel komplex spektrumát a körfrekvencia függvényében. | Az inverz Fourier-integrállal összegezzük a frekvencia-összetevőket. |
| Laplace-transzformáció | Az itt vizsgált, bekapcsolástól követett jel operátortartománybeli alakját. | Gyakran egyszerű törtekre bontunk, majd ismert transzformációpárokat használunk. |

### Mit kell kiolvasni egy képletből?

Kezdd egy olyan jellel, amelyen már számolás nélkül is látod a választ.

$$
x(t)=2+3\cos(2\pi t)-\sin(4\pi t).
$$

| Mit kérdeznek? | Hogyan olvasd le? |
|---|---|
| Mekkora a jel induló értéke? | $t=0$ esetén a koszinusz 1, a szinusz 0, így $x(0)=5$. |
| Mennyi az átlaga? | A két rezgés egy teljes másodperc alatt kiátlagolódik. Marad a 2. |
| Milyen gyorsan rezegnek a tagok? | A $2\pi t$ egy, a $4\pi t$ két teljes fordulatot jelent másodpercenként. Tehát 1 Hz és 2 Hz. |
| Mit jelent a mínuszjel? | A második rezgés lefelé indul. Az amplitúdója 1, az előjele a fázisában jelenik meg. |

Az **időtartományban** egy időponthoz tartozó jelértéket keresel. A **frekvenciatartományban** egy rezgéshez tartozó nagyságot és fázist. A felbontást **analízisnek**, az összetevőkből való visszaállítást **szintézisnek** hívjuk. Ha csak egy görbét vagy mérési eredményt kapsz, az együtthatókat már nem tudod így leolvasni. Erre valók a következő integrálok.

> **Első olvasáskor** ezt a három lépést kövesd. Bontsd fel a fenti jelet, rajzold le a spektrumát, majd állítsd vissza belőle a jelet. Ezután nézd meg, mi változik egyetlen impulzus és egy tartós bekapcsolás esetén. A kiegészítések a kapcsolódó tárgyi kérdésekhez adnak példát.

**Jelölések.** Az idő $t$, a jel $x(t)$, a frekvencia $f$ hertzben, a körfrekvencia $\omega=2\pi f$ radián/másodpercben értendő. Egy teljes kör $2\pi$ radián. A $j$ képzetes egység, $j^2=-1$. Az Euler-formula szerint

$$
e^{j\theta}=\cos\theta+j\sin\theta.
$$

A komplex exponenciális tehát egyszerre tartalmazza a koszinuszos és szinuszos összetevőt. Ha egy képletben $e^{j\omega t}$ szerepel, gondolj egy $\omega$ körfrekvenciával forgó egységvektorra. A valós tengelyre vett vetülete koszinusz, a képzetes tengelyre vett vetülete szinusz.

## 1. Fourier-sor – periodikus jel felbontása

Egy jel periodikus, ha van olyan $T>0$, amelyre $x(t+T)=x(t)$ minden $t$ esetén. A legkisebb pozitív periódusidőből az alapfrekvencia $f_0=1/T$, az alapkörfrekvencia $\omega_0=2\pi/T$. A **harmonikusok** a $k\omega_0$ körfrekvenciájú összetevők. Ezek egy periódus alatt egész számú rezgést végeznek, ezért az összegük is megismétlődik $T$ elteltével.

### A valós alak és az együtthatók

**Fourier-tétel.** Egy szakaszonként sima periodikus jel a folytonossági pontjaiban előállítható harmonikus rezgések és egy állandó tag összegeként. A középértéket külön írjuk ki.

$$
x(t)=\bar x+\sum_{k=1}^{\infty}
\left[a_k\cos(k\omega_0t)+b_k\sin(k\omega_0t)\right].
$$

- $\bar x$ a jel egy periódusra vett átlaga, vagyis az egyenösszetevő. Más jegyzetekben ugyanez $a_0/2$ alakban szerepel.
- $k$ a harmonikus sorszáma. Az $a_k$ és $b_k$ azt mutatja, mekkora súlyt kap az adott frekvenciájú koszinusz és szinusz.
- A végtelen összeg első néhány tagjával közelítést kapunk. A gyors változások leírásához általában több magasabb harmonikus szükséges.

Az együtthatók kiszámításához elegendő egy teljes periódust vizsgálni.

$$
\bar x=\frac1T\int_0^T x(t)\,dt
$$

$$
a_k=\frac2T\int_0^T x(t)\cos(k\omega_0t)\,dt,\qquad
b_k=\frac2T\int_0^T x(t)\sin(k\omega_0t)\,dt.
$$

**Miért szorzunk és integrálunk?** Egy kiválasztott harmonikust keresünk a jelben. Különböző sorszámú harmonikusok szorzatának integrálja teljes perióduson nulla. A szinusz és a koszinusz keresztben szintén kiesik. Ezt nevezzük **ortogonalitásnak**. A keresett koszinusz önmagával szorozva viszont négyzetet ad, amelynek átlaga 1/2. Ezért a teljes periódusra vett integrálban $a_kT/2$ marad. A $2/T$ szorzóval pontosan $a_k$-t kapjuk vissza. A középértékhez egyszerű átlagolás kell.

**Példa.** Legyen $x(t)=2+3\cos(2\pi t)-\sin(4\pi t)$. Az alapfrekvencia 1 Hz, az időtartam egy periódusra 1 s. A középérték 2. Az első koszinuszos együttható számításakor

$$
a_1=2\int_0^1[2+3\cos(2\pi t)-\sin(4\pi t)]\cos(2\pi t)\,dt
=2\left(0+3\cdot\frac12-0\right)=3.
$$

A második szinuszos együttható $b_2=-1$. A többi harmonikus együtthatója nulla. Páros jelnél a szinuszos, páratlan jelnél a koszinuszos tagok és a középérték esnek ki. Ez szimmetrikus integrálási határokkal közvetlenül látszik.

**Mikor áll elő az eredeti jel?** A gyakorlatban elegendő például, ha a periodikus jel szakaszonként sima, és periódusonként véges sok ugrása van. Folytonossági pontban a sor a jel értékéhez tart. Ugrásnál a bal és jobb oldali határérték átlagához tart, így egy 0-ról 1-re ugró jel esetén 1/2-höz. Véges számú harmonikussal a szakadás körül túllendülés jelenhet meg, ez a Gibbs-jelenség.

### Komplex alak és vonalas spektrum

$$
x(t)=\sum_{k=-\infty}^{\infty}c_k e^{jk\omega_0t},
\qquad
c_k=\frac1T\int_0^T x(t)e^{-jk\omega_0t}\,dt.
$$

A negatív előjelű exponenciális a kiválasztott összetevő forgását ellensúlyozza. A keresett tagban $e^{jk\omega_0t}e^{-jk\omega_0t}=1$, így átlagolás után megmarad az együtthatója. A többi tag teljes fordulatokat tesz, átlaguk nulla. A pozitív előjelű exponenciálissal az összetevőket újra felépítjük.

Valós jelre $c_0=\bar x$, pozitív $k$ esetén $c_k=(a_k-jb_k)/2$, továbbá $c_{-k}=c_k^*$, ahol a csillag komplex konjugálást jelent. Egy valós koszinuszt két ellentétes irányban forgó összetevő együtt ad. Emiatt az előző példa 3 amplitúdójú koszinusza a **kétoldali** spektrumban két 1,5 magasságú vonalat ad.

### Hogyan lesz a szinuszból két vonal?

A kézirat első rajzát egységnyi amplitúdójú szinusszal lehet reprodukálni. Itt $a_1=0$ és $b_1=1$, ezért

$$
c_1=\frac{0-j\cdot1}{2}=-\frac j2,\qquad
c_{-1}=c_1^*=\frac j2.
$$

A két szám a komplex síkon az origótól fél egységre van. A $+j/2$ felfelé mutat, a szöge $+\pi/2$. A $-j/2$ lefelé mutat, a szöge $-\pi/2$. **A negatív frekvencia az ellenkező forgásirányt jelöli.** A két forgó összetevő összege valós szinusz.

~~~text
 Amplitúdó |cₖ|                  Fázis arg(cₖ) [rad]
  1/2     ●       ●                 π/2     ●
          │       │                         │
    0 ────┴───┼───┴────→ ω            0 ────┴───┼───┬────→ ω
         −ω₀  0  +ω₀                                │
                                   −π/2             ●
                                           −ω₀  0  +ω₀
~~~

Ahol az amplitúdó nulla, ott a fázis nincs értelmezve. A vízszintes tengely itt körfrekvencia, rad/s egységben.

**Hogyan olvassuk visszafelé?** A valós jelhez tartozó vonalpárból egyetlen koszinuszt kapunk. A pozitív oldali vonal nagyságát megkétszerezzük, a fázisát megtartjuk. A nulla frekvencián álló középértéket csak egyszer vesszük.

$$
c_k e^{jk\omega_0t}+c_{-k}e^{-jk\omega_0t}
=2|c_k|\cos(k\omega_0t+\arg c_k),\qquad k>0,\quad c_k\ne0.
$$

A rajzon ez $2\cdot\tfrac12\cos(\omega_0t-\pi/2)=\sin(\omega_0t)$. A kézirat $A_k,B_k,C_k$ jelölése itt $a_k,b_k,c_k$. A középérték külön áll, így a valós összeg $k=1$-nél indul.

## 2. A spektrum és az átmenet a Fourier-integrálhoz

**A spektrum** a jel frekvencia szerinti leírása. A komplex együttható abszolút értéke adja az amplitúdót, argumentuma a fázist. A fázis mutatja, hogyan helyezkednek el időben egymáshoz képest az összetevők. Azonos amplitúdóspektrum mellett eltérő időfüggvények is lehetségesek.

**Vizsgán lerajzolható példa.** Az előző jel kétoldali amplitúdóspektrumában a vízszintes tengely most $f$ Hz-ben. Az alábbi öt pontban húzz függőleges vonalat.

| Frekvencia | −2 Hz | −1 Hz | 0 Hz | 1 Hz | 2 Hz |
|---|---:|---:|---:|---:|---:|
| Komplex együttható | −j/2 | 1,5 | 2 | 1,5 | j/2 |
| Amplitúdó | 0,5 | 1,5 | 2 | 1,5 | 0,5 |
| Fázis | −π/2 | 0 | 0 | 0 | π/2 |

**Ellenőrzés visszafelé.** A 0 Hz-es vonal 2-t ad. Az 1 Hz-es párból $2\cdot1{,}5\cos(2\pi t)$ lesz. A 2 Hz-es párnál $b_2=-1$, így $c_2=+j/2$. Ezért itt a pozitív frekvenciához **pozitív** fázis tartozik, éppen fordítva, mint az előző, pozitív szinusznál.

$$
x(t)=2+3\cos(2\pi t)+\cos(4\pi t+\pi/2)
=2+3\cos(2\pi t)-\sin(4\pi t).
$$

### Mi lesz a vonalakkal, ha a jel csak egyszer fordul elő?

A periodikus jel spektruma **vonalas**, mert az összetevők csak az alapkörfrekvencia egész számú többszörösein fordulhatnak elő. Most képzelj el egyetlen véges impulzust, amelyet először $T$ időnként ismétlünk. Növeljük az ismétlések közötti időt, az impulzus alakját pedig tartsuk meg.

1. A szomszédos spektrumvonalak távolsága $\Delta\omega=2\pi/T$, tehát a vonalak egyre sűrűbbek.
2. Az együtthatókban $1/T=\Delta\omega/(2\pi)$ szerepel. Ez adja az egyre keskenyebb frekvenciaköz súlyát.
3. Amikor $T$ végtelenhez tart, az egyszeri impulzust kapjuk. Az összeg integrálba megy át. A folytonos spektrum egy frekvenciaközre jutó hozzájárulást ír le, ezért itt **amplitúdósűrűségről** beszélünk.

## 3. Fourier-transzformáció és inverze

Az időfüggvényből az alábbi integrál számítja a komplex spektrumot. A könyv körfrekvenciás konvencióját használjuk.

$$
X(j\omega)=\int_{-\infty}^{\infty}x(t)e^{-j\omega t}\,dt.
$$

Egy választott $\omega$ mellett végigmegyünk az egész időtengelyen. Az eredmény egy komplex szám az adott frekvenciához. Ezt minden körfrekvenciára elvégezve megkapjuk a spektrumot. A Fourier-sorhoz képest itt már tetszőleges körfrekvenciát vizsgálhatunk.

**Az inverz Fourier-transzformáció**, vagyis a visszaállító Fourier-integrál:

$$
x(t)=\frac{1}{2\pi}\int_{-\infty}^{\infty}X(j\omega)e^{j\omega t}\,d\omega.
$$

Most egy időpontot választunk, és az összes frekvencia hozzájárulását összegezzük. Ezért az integrál végén $d\omega$ áll. Az $1/(2\pi)$ tényező a körfrekvenciás felírásból következik, hiszen $d\omega=2\pi\,df$. A függvény visszaállítására a szokásos regularitási feltételek mellett a folytonossági pontokban számíthatunk, ugrásnál ismét a két határérték átlaga adódik.

**Alkalmazhatóság.** A Fourier-integrál abszolút konvergenciájához elegendő, ha $\int_{-\infty}^{\infty}|x(t)|\,dt$ véges. Ilyen például egy véges időtartamú korlátos impulzus. A tartós egységugrásra ez a feltétel nem teljesül. Periodikus jeleknél a Fourier-sor kézenfekvő, és általánosított Fourier-transzformációval a spektrumvonalak Dirac-impulzusokként is leírhatók.

### Kidolgozott példa – egyetlen négyszögimpulzus

Legyen a jel értéke 1 a $-D/2$ és $D/2$ közötti időben, máshol 0. A teljes időtengelyből csak ez a $D$ szélességű szakasz ad hozzájárulást. Ha $\omega\ne0$, akkor

$$
X(j\omega)=\int_{-D/2}^{D/2} e^{-j\omega t}\,dt
=\frac{e^{j\omega D/2}-e^{-j\omega D/2}}{j\omega}
=\frac{2\sin(\omega D/2)}{\omega}.
$$

Az utolsó lépésben az Euler-formulából következő $e^{jz}-e^{-jz}=2j\sin z$ azonosságot használtuk. **Mi történik nullánál?** Az eredeti integrálban $\omega=0$ esetén az exponenciális 1. Így $X(0)=D$, vagyis a jel területe. Az első pozitív zérushely $\omega=2\pi/D$. Ha felezzük az impulzus időtartamát, az első zérushely kétszer messzebb kerül. A rövidebb impulzushoz szélesebb főlebeny tartozik.

**Rajz:** balra rajzolj egy középre helyezett téglalapot. Jobbra az amplitúdóspektrumot rajzold fel $D$ csúcsmagassággal, az első nullákkal $\pm2\pi/D$ helyen, majd kisebb oldallebenyekkel. Az abszolút érték miatt a rajz a vízszintes tengely fölött marad.

### Ugyanaz az impulzus egyszer és ismételve

Legyen $D=1$ s. Az egyszeri impulzus területe 1, így $X(0)=1$. Ismételjük meg az impulzust $T>D$ időnként. Egy perióduson belül ugyanazt az egy téglalapot integráljuk, csak a harmonikusok helyén és $T$-vel osztva. Ezért

$$
c_k=\frac{1}{T}X(jk\omega_0),\qquad \omega_0=\frac{2\pi}{T}.
$$

| Ismétlési idő | Szomszédos harmonikusok távolsága | Középérték |
|---|---|---|
| 2 s | 0,5 Hz | 1/2 |
| 4 s | 0,25 Hz | 1/4 |
| 10 s | 0,1 Hz | 1/10 |

A ritkább bekapcsolás kisebb átlagteljesítményt ad. A vonalak sűrűsödnek, de az egyes vonalak súlya is csökken. **A folytonos görbét a $T c_k$ értékek mintázzák.** Így fér össze az, hogy a középérték nullához tart, miközben az egyszeri impulzus területe végig 1.

**Inverz Fourier-példa.** Legyen a spektrum 1 a $-\Omega$ és $+\Omega$ közti sávban, azon kívül 0. Most a frekvenciatengelyen van a téglalap. Csak ezen a sávon integrálunk. Ha $t\ne0$, akkor

$$
x(t)=\frac{1}{2\pi}\int_{-\Omega}^{\Omega}e^{j\omega t}\,d\omega
=\frac{e^{j\Omega t}-e^{-j\Omega t}}{2\pi jt}
=\frac{\sin(\Omega t)}{\pi t}.
$$

A $t=0$ pontban az eredeti integrálból $x(0)=2\Omega/(2\pi)=\Omega/\pi$. Ezt a spektrum területéből kaptuk. Az előző példában fordítva, az időjel területe adta $X(0)$-t.

### Kiegészítés a tárgyi vizsgához – mit változtat meg a rendszer?

**Periodikus gerjesztés.** Egy stabil, lineáris, időinvariáns (LI vagy LTI) rendszer állandósult válaszában minden harmonikus megtartja a frekvenciáját. A rendszer az amplitúdót megszorozza a frekvenciafüggvény nagyságával, a fázishoz hozzáadja annak szögét. Ha a bemeneti együttható $c_k$, a kimeneti $y_k$, akkor

$$
y_k=G(jk\omega_0)c_k.
$$

A kéziratban ugyanez $Y_k=W_k S_k$. Például ha az 1 Hz-es összetevőre az erősítés 0,5 és a fázistolás $-\pi/2$, akkor a $3\cos(2\pi t)$ bemeneti tagból $1{,}5\cos(2\pi t-\pi/2)$ lesz. A 2 Hz-es taghoz külön kell kiolvasni a rendszer értékét 2 Hz-en.

**Sávszélesség és alakhűség.** Egy szigorúan sávkorlátozott jel spektruma $|\omega|>\Omega$ esetén nulla. Gyakorlati sávszélességnél a választott sávon kívüli összetevőket elhanyagoljuk. Az időbeli téglalap első spektrális nullája után még vannak oldallebenyek, ezért a jel nem szigorúan sávkorlátozott.

Alakhű átvitelkor $y(t)=Kx(t-d)$. A jel összetevőire ugyanaz az erősítés és ugyanaz az időkésés hat. Ehhez a jel sávjában $G(j\omega)=Ke^{-j\omega d}$ szükséges. Pozitív $K$ mellett az amplitúdókarakterisztika állandó, a folytonosan követett fázis $-\omega d$. Például negyed másodperc késés 1 Hz-en $-\pi/2$, 2 Hz-en már $-\pi$ fázistolás.

## 4. Laplace-transzformáció – miért kerül bele még egy változó?

Az egységugrás végig 1 marad a bekapcsolás után. Ha megszorozzuk egy csökkenő exponenciálissal, a távoli időpontok egyre kisebb súlyt kapnak. A megfelelő csillapítás mellett az integrál véges lesz. A Laplace-transzformáció ezt az ötletet egyesíti a Fourier-felbontással.

$$
s=\sigma+j\omega,\qquad e^{-st}=e^{-\sigma t}e^{-j\omega t}.
$$

A $\sigma$ valós rész a súlyozást, az $\omega$ a rezgést írja le. A SYSTEM 2-ben használt **egyoldali Laplace-transzformáció** definíciója

$$
X(s)=\int_{0^-}^{\infty}x(t)e^{-st}\,dt.
$$

A $0^-$ jelölés biztosítja, hogy a nulla időpillanatban ható impulzust is figyelembe vegyük. Azok az $s$ értékek, amelyekre az integrál konvergál, alkotják a **konvergenciatartományt**. Elegendő feltétel, hogy a jel szakaszonként folytonos és exponenciális rendű legyen, azaz nagy időknél az abszolút értékét korlátozza valamilyen $Me^{at}$. Ekkor $\sigma > a$ mellett biztosított a konvergencia.

**Példa – miért éppen 1/s az egységugrás képe?** A bekapcsolás után $\varepsilon(t)=1$, így

$$
\mathcal L\{\varepsilon(t)\}=\int_0^\infty e^{-st}\,dt
=\left[-\frac{e^{-st}}s\right]_0^\infty=\frac1s,
\qquad \sigma > 0.
$$

A felső határon a pozitív valós rész miatt eltűnik az exponenciális, az alsó határon pedig 1 az értéke. Ez adja a végeredményt.

### Miért látni kétféle alsó határt a jegyzetekben?

A kézirat **kétoldali** alakja az egész időtengelyre vonatkozik.

$$
X_{\mathrm{két}}(s)=\int_{-\infty}^{\infty}x(t)e^{-st}\,dt.
$$

Az **egyoldali** alak a bekapcsolástól követi a folyamatot. **Belépő jelnek** nevezzük azt a jelet, amely $t<0$ esetén nulla. Ilyenkor a két integrál ugyanazt adja. Ha viszont a szoba már a mérés előtt meleg volt, az addigi történések hatását a kezdőállapotban kell figyelembe venni az egyoldali számításnál.

### Mikor helyettesíthetem be az $s=j\omega$ értéket?

A képzetes tengelyen $\sigma=0$, vagyis megszűnik az exponenciális súlyozás. Nézd meg, hogy enélkül is konvergál-e az integrál. A három jel bekapcsolás előtt nulla.

| Jel a bekapcsolás után | Laplace-kép | Hol konvergál? | Közönséges Fourier-kép |
|---|---|---|---|
| $e^{-2t}$ | $1/(s+2)$ | $\sigma>-2$ | $1/(2+j\omega)$ |
| $1$ | $1/s$ | $\sigma>0$ | A tengely a határon van. |
| $e^{2t}$ | $1/(s-2)$ | $\sigma>2$ | A tengely kívül esik. |

**Miért más a három határ?** A növekvő jelnél $e^{2t}e^{-\sigma t}=e^{(2-\sigma)t}$. Az integrálhoz lecsengés kell, így $2-\sigma<0$. A lecsengő jel már súlyozás nélkül is integrálható. Az utolsó két sorban a közönséges Fourier-integrál nem konvergál.

**Visszafelé is működik a felismerés.** Ha $X(j\omega)=1/(2+j\omega)$, az első sor alapján az időjel $e^{-2t}\varepsilon(t)$ a folytonossági pontokban. Az ugrásnál a szimmetrikus Fourier-inverzió $1/2$-et ad.

## 5. Azonosságok – mit nyerünk az átalakítással?

Legyen $x$ és $y$ transzformáltja $X$ és $Y$ az adott oszlop változójával. A késleltetés $d>0$, az egyoldali Laplace-oszlopban a késleltetett jel a bekapcsolásáig nulla. A képletek a megfelelő létezési és konvergenciafeltételek mellett érvényesek.

| Időtartománybeli művelet | Fourier-kép | Egyoldali Laplace-kép |
|---|---|---|
| Lineáris kombináció $ax+by$ | $aX+bY$ | $aX+bY$ |
| Késleltetés $d$ idővel | $e^{-j\omega d}X(j\omega)$ | $e^{-sd}X(s)$ |
| Első derivált | $j\omega X(j\omega)$ | $sX(s)-x(0^-)$ |
| Szorzás idővel, $t x(t)$ | $j\,dX(j\omega)/d\omega$ | $-dX(s)/ds$ |
| Konvolúció $x*y$ belépő jelekre | $X(j\omega)Y(j\omega)$ | $X(s)Y(s)$ |
| Szorzás $e^{j\omega_1t}$-vel | $X(j(\omega-\omega_1))$ | $X(s-j\omega_1)$ |

**Három összefüggés, amelyet érdemes szóban is megindokolni.**

- **Eltolás.** A Fourier-képben a késleltetés szorzójának abszolút értéke 1, a fázisa $-\omega d$. Ha az impulzust később indítjuk, az amplitúdóspektrum változatlan, a fázis megváltozik.
- **Deriválás és integrálás.** A deriválás a transzformáltban szorzássá válik. Az egyoldali Laplace-képben a kezdeti érték a parciális integrálás alsó határából származik. Zérus kezdőérték mellett a deriválás $s$-sel szorzás, a nullától induló integrálás $s$-sel osztás. Innen adódik az impulzus, ugrás és rámpa képe rendre $1$, $1/s$, $1/s^2$.
- **Konvolúció.** A SYSTEM 2-ben a nyugalomból induló LTI rendszer válasza a súlyfüggvény és a bemenet konvolúciója. A transzformáció után $Y(s)=G(s)U(s)$. Ezzel egy integrálszámítást szorzásra cseréltünk. Ha a Fourier-képek is léteznek, ugyanez $Y(j\omega)=G(j\omega)U(j\omega)$ alakban írható fel.

**Mi történik, ha kétszer deriválunk?** Fourier esetén az első deriválás $j\omega$, a második $(j\omega)^2=-\omega^2$ szorzót ad. Az egyoldali Laplace-szabályt kétszer alkalmazva

$$
\mathcal L\{\ddot x\}=s[sX(s)-x(0^-)]-\dot x(0^-)
=s^2 X(s)-s x(0^-)-\dot x(0^-).
$$

A rövid $s^2X(s)$ alakhoz mindkét kezdőértéknek nullának kell lennie. Így lesz a differenciálegyenletből algebrai egyenlet anélkül, hogy elveszne az induló állapot.

**Két további gyakori tétel.** Az időskálázásnál $x(at)$ Fourier-képe $X(j\omega/a)/|a|$ ($a\ne0$), így az időbeli összenyomás széthúzza a spektrumot. A Laplace-képben az $e^{-at}x(t)$ szorzathoz $X(s+a)$ tartozik, mert az integrálban a két exponenciális kitevője összeadódik.

## 6. Inverz Laplace-transzformáció és vizsgán végigszámolható példa

Az inverz transzformáció az ismert $X(s)$ függvényből visszaadja az időfüggvényt. Az inverziós integrálban a komplex síkon egy függőleges egyenes mentén haladunk. A $\gamma$ értékét úgy választjuk, hogy ez az egyenes a konvergenciatartományban, a tárgyalt racionális, kauzális esetben minden pólustól jobbra legyen.

$$
x(t)=\frac{1}{2\pi j}\int_{\gamma-j\infty}^{\gamma+j\infty}X(s)e^{st}\,ds.
$$

**Honnan jön a nevezőben a $j$?** A függőleges egyenesen $s=\gamma+j\omega$, tehát $ds=j\,d\omega$. Ha $\omega$ szerint integrálsz, a szorzó $1/(2\pi)$. Ha $s$ szerint, akkor $1/(2\pi j)$. A visszaalakításra szükségünk van, a komplex integrál közvetlen kiszámítását viszont gyakran elkerülhetjük.

**Gyakorlati számoláskor** a törtet ismert függvények összegére bontjuk. Az alábbi időfüggvények $t\ge0$ esetén értendők, előtte nullák.

| Időfüggvény | Laplace-kép | Felismerés |
|---|---|---|
| $1$ | $1/s$ | Állandó érték a bekapcsolástól |
| $t$ | $1/s^2$ | Rámpa |
| $e^{-at}$ | $1/(s+a)$ | Pozitív $a$ esetén lecsengés |
| $t e^{-at}$ | $1/(s+a)^2$ | Kétszeres pólus |
| $\sin(\omega_0 t)$ | $\omega_0/(s^2+\omega_0^2)$ | A számlálóban a körfrekvencia áll |
| $\cos(\omega_0 t)$ | $s/(s^2+\omega_0^2)$ | A számlálóban $s$ áll |

**Két gyors felismerés.** Az $e^{-3s}/(s+2)$ törtben az exponenciális tényező 3 időegység késést jelent. A visszaalakított jel $\varepsilon(t-3)e^{-2(t-3)}$. A $2/(s+2)^3$ esetén a magasabb hatvány ismételt pólust jelez. A visszaalakított jel $t^2e^{-2t}\varepsilon(t)$, mert $n=0,1,2,\ldots$ és $\sigma > -a$ esetén

$$
\mathcal L\{t^n e^{-at}\varepsilon(t)\}=\frac{n!}{(s+a)^{n+1}}.
$$

A számlálóban a faktoriális az idővel való ismételt szorzásból származik. Az $1/(s+a)$ függvényt kétszer deriválva $2/(s+a)^3$ adódik.

### A SYSTEM 2 fűtési példája lépésről lépésre

A szoba hőmérsékletének változása $y$, a fűtőteljesítmény változása $u$. Az időt percben mérjük. A modell $2\dot y+y=3u$. Az induló eltérés nulla, a teljesítményt tartósan 1 kW-tal növeljük. Azt keressük, hány fokkal emelkedik a hőmérséklet $t$ perc alatt.

**1. A deriváltat alakítsuk át.** Mivel $y(0^-)=0$, a derivált képe $sY(s)$. A bemenet egységugrás, ezért $U(s)=1/s$.

$$
2sY(s)+Y(s)=3U(s),\qquad
Y(s)=\underbrace{\frac{3}{2s+1}}_{\text{rendszer}}\,
\underbrace{\frac1s}_{\text{bemenet}}.
$$

**2. Bontsuk egyszerű törtekre.** A két nevezőtényező az $s$ és a $2s+1$. Azért választjuk szét őket, hogy mindegyik tagot vissza tudjuk keresni a táblázatban.

$$
\frac{3}{s(2s+1)}=\frac{A}{s}+\frac{B}{2s+1}
\quad\Longrightarrow\quad
3=A(2s+1)+Bs.
$$

A közös nevezővel szorzás után $s=0$ választással a B-s tag eltűnik, így $A=3$. Az $s=-1/2$ választással az A-s tag tűnik el, ezért $3=-B/2$, vagyis $B=-6$.

**3. Igazítsuk a táblázathoz és transzformáljuk vissza.** A második nevezőből kiemeljük a kettőt. A linearitás miatt tagonként dolgozhatunk.

$$
Y(s)=\frac3s-\frac6{2s+1}
=\frac3s-\frac3{s+1/2}
\quad\Longrightarrow\quad
y(t)=3-3e^{-t/2},\qquad t\ge0.
$$

**4. Ellenőrizzük a fizikai eredményt.** Kezdetben $3-3=0$. Hosszú idő után az exponenciális tag eltűnik, a hőmérséklet 3 °C-kal emelkedik. Két perc múlva $3(1-e^{-1})\approx1{,}90$ °C az emelkedés. A megoldásban az állandó tag az új egyensúlyt, a lecsengő tag a fokozatos átmenetet írja le.

**Mi változik, ha már induláskor 1 °C-kal melegebb van?** Ekkor $y(0^-)=1$. A fűtés ugyanúgy kapcsol be, de a derivált képe $sY(s)-1$. Ezért

$$
2(sY-1)+Y=\frac3s,\qquad
Y=\frac{3}{s(2s+1)}+\frac{2}{2s+1}.
$$

Az első tört a már kiszámolt válasz. A másodikból $e^{-t/2}$ lesz, így együtt $y(t)=3-2e^{-t/2}$. Most 1-ről indulunk, és ugyanúgy 3-hoz tartunk. Ezt az egy fok különbséget veszítenénk el, ha minden esetben csak a bemenetet szoroznánk az átviteli függvénnyel.

**Kezdő- és végértéktétel.** Szabályos, kezdeti impulzust nem tartalmazó válasznál a kezdőérték $\lim_{s\to+\infty}sY(s)$. A végérték $\lim_{s\to0}sY(s)$, ha a racionális $sY(s)$ minden pólusa a nyílt bal félsíkban van. Az eredeti, nulla kezdőértékű példában $sY(s)=3/(2s+1)$, egyetlen pólusa $-1/2$. A két határérték 0 és 3, ami egyezik az időfüggvénnyel.

## 7. Szóbeli felidézés

**Feleletindítás.** „A Fourier-sor a periodikus jelet az alapfrekvencia egész számú többszörösein rezgő összetevőkre bontja. Az összetevők erősségét és fázisát a spektrum mutatja. Ha egy véges impulzus ismétlési idejét növelem, a frekvenciavonalak sűrűsödnek, és határátmenettel eljutok a Fourier-integrálhoz. A Laplace-transzformációnál exponenciális súlyozást is alkalmazok, így például egy tartós bekapcsolásra adott rendszerválaszt is ki tudok számítani.”

| Kérdés | Amit emlékezetből tudj hozzátenni |
|---|---|
| Miért $2/T$ a koszinuszos együttható szorzója? | A koszinusznégyzet integrálja egy perióduson $T/2$. |
| Hová kerül a középérték a spektrumban? | A nulla frekvenciára. |
| Mit rajzolnál egy ismételt, majd egyetlen négyszögimpulzushoz? | Vonalas spektrumot, majd folytonos spektrumot. A vonalak távolsága $2\pi/T$. |
| Miért kell a fázis is? | Egy időeltolás módosíthatja a jelet az amplitúdóspektrum változása nélkül. |
| Mi változik az inverz Fourier-képletben? | Pozitív előjel a kitevőben, integrálás körfrekvencia szerint, $1/(2\pi)$ szorzó. |
| Mikor kapható meg a Fourier-kép az egyoldali Laplace-képből? | Belépő jelnél, amikor a képzetes tengely a konvergenciatartomány része. |
| Miért kell $Y(s)$-t és $G(s)$-t külön kezelni? | $G$ a rendszert írja le. A kimenethez a bemenetet is figyelembe kell venni, és nem nulla kezdőállapot esetén annak hatását is hozzá kell adni. |

**Zárófeladat.** Próbáld meg a fűtési példát kétszer akkora teljesítménylépcsővel. A linearitásból már számolás előtt következik, hogy minden időpontban kétszeres lesz a hőmérséklet-változás. Ellenőrzésként $y(t)=6(1-e^{-t/2})$ a bekapcsolás után. Az időállandó továbbra is 2 perc.

### Ha elakadsz a képleteknél

- **Sort írok vagy integrált?** A harmonikusokat egész $k$ sorszámmal felsorolhatom, így összeadom őket. Folytonos spektrumnál a frekvenciák egy teljes intervallumot kitöltenek, így integrálok.
- **Mi változik, és mi marad rögzítve?** Felbontáskor egy frekvenciát választok és az idő szerint integrálok. Visszaállításkor egy időpontot választok és a frekvenciák szerint összegzek.
- **Honnan tudom, hogy jó a válasz?** A Fourier-példában a vonalakból újra az eredeti jelet kell kapnom. A fűtési példában a kezdeti és a végső hőmérsékletet ellenőrzöm.

## Források és oldalszámok

- [Hivatalos SYSTEM tételsor](../../README.md#system), `system-2022-hu-221024020746.pdf`, SYSTEM-2022-3. A tárgyi háttérhez `Relm_temakorok_2024_vizsga_tetelek.pdf`, 3. témakör és a 4. témakör Laplace-része.
- Kuczmann Miklós, `Jelek_es_rendszerek.pdf`, 104–110. és 120–123. oldal (sor, periodikus válasz, Fourier-pár), 127–136. és 140–145. oldal (tételek, impulzus, alakhűség, sávszélesség), 148–155. oldal (Laplace, deriválás), 156–160. oldal (integrálás, konvolúció, csillapítási tétel, kezdeti- és végértéktétel, $t^n$ képe), 167–169. oldal (inverzió).
- `Átírás_patrik_atirasa_az_en_rendszer_teteleim_alapjan.docx`, „Fourier-sor és spektrum” és „Mintavételezés és rekonstrukció” fejezetek. A képletek jelölése a tankönyv szerinti körfrekvenciás konvenciót követi.
- A 3. témakör kéziratai közül `20260605_150722.jpg` (együtthatók, spektrumrajz), `20260605_150733.jpg` (periodikus válasz, műveleti szabályok), `20260605_150742.jpg` (alakhűség és inverzió). A 4. témakörből `20260605_150354.jpg` (kétoldali Laplace-alak és operátoros megoldás).
- Korábbi kidolgozások – `3_2022.docx`, „Spektrum fogalma”, `3_SYSTEM-2022-3.pdf`, 4. oldal, valamint `ilide.info-szollosi-15-pr_c9eb30fb800722deb7d10629dd24b5bd.pdf`, 10–18. oldal, régi 4. tétel.
- [Saját SYSTEM 2](../SYSTEM-02/SYSTEM-2022-2_Linearis_rendszermodellek.md), a fűtési modell és a kezdeti állapot szerepe.
