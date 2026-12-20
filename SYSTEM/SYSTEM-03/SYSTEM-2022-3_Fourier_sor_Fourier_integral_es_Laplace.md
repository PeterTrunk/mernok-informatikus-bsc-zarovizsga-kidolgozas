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

**Jelölések.** Az idő $t$, a jel $x(t)$, a frekvencia $f$ hertzben, a körfrekvencia $\omega=2\pi f$ radián/másodpercben értendő. Egy teljes kör $2\pi$ radián. A $j$ képzetes egység, $j^2=-1$. Az Euler-formula szerint

$$
e^{j\theta}=\cos\theta+j\sin\theta.
$$

A komplex exponenciális tehát egyszerre tartalmazza a koszinuszos és szinuszos összetevőt. Ha egy képletben $e^{j\omega t}$ szerepel, gondolj egy $\omega$ körfrekvenciával forgó egységvektorra. A valós tengelyre vett vetülete koszinusz, a képzetes tengelyre vett vetülete szinusz.

## 1. Fourier-sor – periodikus jel felbontása

Egy jel periodikus, ha van olyan $T>0$, amelyre $x(t+T)=x(t)$ minden $t$ esetén. A legkisebb pozitív periódusidőből az alapfrekvencia $f_0=1/T$, az alapkörfrekvencia $\omega_0=2\pi/T$. A **harmonikusok** a $k\omega_0$ körfrekvenciájú összetevők. Ezek egy periódus alatt egész számú rezgést végeznek, ezért az összegük is megismétlődik $T$ elteltével.

### A valós alak és az együtthatók

A Fourier-sor a jelet középérték és harmonikus rezgések összegeként írja fel. A könyv középértékes jelölését követve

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

## 2. A spektrum és az átmenet a Fourier-integrálhoz

**A spektrum** a jel frekvencia szerinti leírása. A komplex együttható abszolút értéke adja az amplitúdót, argumentuma a fázist. A fázis mutatja, hogyan helyezkednek el időben egymáshoz képest az összetevők. Azonos amplitúdóspektrum mellett eltérő időfüggvények is lehetségesek.

**Vizsgán lerajzolható példa.** Az előző jel kétoldali amplitúdóspektrumában a vízszintes tengely most $f$ Hz-ben. Az alábbi öt pontban húzz függőleges vonalat.

| Frekvencia | −2 Hz | −1 Hz | 0 Hz | 1 Hz | 2 Hz |
|---|---:|---:|---:|---:|---:|
| Komplex együttható | −j/2 | 1,5 | 2 | 1,5 | j/2 |
| Amplitúdó | 0,5 | 1,5 | 2 | 1,5 | 0,5 |
| Fázis | −π/2 | 0 | 0 | 0 | π/2 |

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

## 4. Laplace-transzformáció – miért kerül bele még egy változó?

Az egységugrás végig 1 marad a bekapcsolás után. Ha megszorozzuk egy csökkenő exponenciálissal, a távoli időpontok egyre kisebb súlyt kapnak. A megfelelő csillapítás mellett az integrál véges lesz. A Laplace-transzformáció ezt az ötletet egyesíti a Fourier-felbontással.

$$
s=\sigma+j\omega,\qquad e^{-st}=e^{-\sigma t}e^{-j\omega t}.
$$

A $\sigma$ valós rész a súlyozást, az $\omega$ a rezgést írja le. Az R2-ben használt **egyoldali Laplace-transzformáció** definíciója

$$
X(s)=\int_{0^-}^{\infty}x(t)e^{-st}\,dt.
$$

A $0^-$ jelölés biztosítja, hogy a nulla időpillanatban ható impulzust is figyelembe vegyük. Azok az $s$ értékek, amelyekre az integrál konvergál, alkotják a **konvergenciatartományt**. Elegendő feltétel, hogy a jel szakaszonként folytonos és exponenciális rendű legyen, azaz nagy időknél az abszolút értékét korlátozza valamilyen $Me^{at}$. Ekkor $\operatorname{Re}s>a$ mellett biztosított a konvergencia.

**Példa – miért éppen 1/s az egységugrás képe?** A bekapcsolás után $\varepsilon(t)=1$, így

$$
\mathcal L\{\varepsilon(t)\}=\int_0^\infty e^{-st}\,dt
=\left[-\frac{e^{-st}}s\right]_0^\infty=\frac1s,
\qquad \operatorname{Re}s>0.
$$

A felső határon a pozitív valós rész miatt eltűnik az exponenciális, az alsó határon pedig 1 az értéke. Ez adja a végeredményt. **A Fourier-kapcsolat:** belépő jelnél, ha a képzetes tengely a konvergenciatartományban van, $\sigma=0$ választással megkapjuk a Fourier-transzformáltat. Egységugrásnál a képzetes tengely a határon van, ezért itt az egyszerű behelyettesítés nem ad közönséges Fourier-integrált.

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
- **Konvolúció.** Az R2-ben a nyugalomból induló LTI rendszer válasza a súlyfüggvény és a bemenet konvolúciója. A transzformáció után $Y(s)=G(s)U(s)$. Ezzel egy integrálszámítást szorzásra cseréltünk. Ha a Fourier-képek is léteznek, ugyanez $Y(j\omega)=G(j\omega)U(j\omega)$ alakban írható fel.

**Két további gyakori tétel.** Az időskálázásnál $x(at)$ Fourier-képe $X(j\omega/a)/|a|$ ($a\ne0$), így az időbeli összenyomás széthúzza a spektrumot. A Laplace-képben az $e^{-at}x(t)$ szorzathoz $X(s+a)$ tartozik, mert az integrálban a két exponenciális kitevője összeadódik.

## 6. Inverz Laplace-transzformáció és vizsgán végigszámolható példa

Az inverz transzformáció az ismert $X(s)$ függvényből visszaadja az időfüggvényt. Az inverziós integrálban a komplex síkon egy függőleges egyenes mentén haladunk. A $\gamma$ értékét úgy választjuk, hogy ez az egyenes a konvergenciatartományban, a tárgyalt racionális, kauzális esetben minden pólustól jobbra legyen.

$$
x(t)=\frac{1}{2\pi j}\int_{\gamma-j\infty}^{\gamma+j\infty}X(s)e^{st}\,ds.
$$

**Gyakorlati számoláskor** a törtet ismert függvények összegére bontjuk. Az alábbi időfüggvények $t\ge0$ esetén értendők, előtte nullák.

| Időfüggvény | Laplace-kép | Felismerés |
|---|---|---|
| $1$ | $1/s$ | Állandó érték a bekapcsolástól |
| $t$ | $1/s^2$ | Rámpa |
| $e^{-at}$ | $1/(s+a)$ | Pozitív $a$ esetén lecsengés |
| $t e^{-at}$ | $1/(s+a)^2$ | Kétszeres pólus |
| $\sin(\omega_0 t)$ | $\omega_0/(s^2+\omega_0^2)$ | A számlálóban a körfrekvencia áll |
| $\cos(\omega_0 t)$ | $s/(s^2+\omega_0^2)$ | A számlálóban $s$ áll |

### Az R2 fűtési példája lépésről lépésre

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

**Kezdő- és végértéktétel.** Szabályos, kezdeti impulzust nem tartalmazó válasznál a kezdőérték $\lim_{s\to+\infty}sY(s)$. A végérték $\lim_{s\to0}sY(s)$, ha a racionális $sY(s)$ minden pólusa a nyílt bal félsíkban van. Itt $sY(s)=3/(2s+1)$, egyetlen pólusa $-1/2$. A két határérték 0 és 3, ami egyezik az időfüggvénnyel.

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

## Források és oldalszámok

- [Hivatalos SYSTEM tételsor](../../README.md#system), SYSTEM-2022-3.
- Kuczmann Miklós – Jelek és rendszerek (helyi forrás). A 104–105. oldalon a valós Fourier-sor és együtthatói, a 122–123. oldalon a sorból az integrálhoz vezető átmenet és az (5.56)–(5.57) transzformációpár található. A Fourier-tételek a 127., a Laplace-transzformáció a 148., az inverzió a 167–168. oldalon kezdődik.
- Szöllősi-gyűjtemény (helyi forrás), 10–18. oldal, a régi számozás szerinti 4. tétel. A 13–16. oldal a műveleti szabályok és a spektrum átismétléséhez használható.
- Kapott SYSTEM 3 PDF (helyi forrás), 4. oldal, elemi Laplace-transzformáltak. A Fourier-párhoz a fenti könyv jelöléseit kövesd.
- [Saját SYSTEM 2](../SYSTEM-02/SYSTEM-2022-2_Linearis_rendszermodellek.md), 4–5. fejezet. Az átviteli függvény, a konvolúció és a fűtési példa előzménye.
