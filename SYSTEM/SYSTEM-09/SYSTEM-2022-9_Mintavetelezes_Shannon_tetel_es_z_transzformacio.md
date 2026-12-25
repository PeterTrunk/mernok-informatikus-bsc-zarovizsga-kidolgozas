# SYSTEM-2022-9 – Mintavételezés, Shannon-tétel és diszkrét idejű rendszerek

> **Hivatalos tétel**
>
> Diszkrét idejű rendszerek: a mintavételezés típusai, fizikai és matematikai mintavételezés fogalma, a Shannon-tétel értelmezése idő- és frekvenciatartományban. Az impulzusátviteli függvény fogalma, a z- és inverz z-transzformáció.

## 1. Mit tudunk meg egy jelből, ha csak időnként mérjük?

Egy rezgésérzékelő másodpercenként tíz értéket küld. A minták alapján a gép másodpercenként kétszer rezeg. **Lehet, hogy valójában nyolcszor?** Igen. Az 5. részben kiszámoljuk, hogyan lehet a két különböző rezgés minden mért értéke azonos.

A tétel első fele arról szól, hogyan őrizhető meg a folytonos jel információja. A másodikban már a rendelkezésre álló számsorozattal dolgozunk. Azt vizsgáljuk, hogyan számítja ki egy rendszer a bemeneti mintákból a kimeneti mintákat.

### Folytonos jelből sorozat

A **mintavételezés** során a folytonos idejű $x(t)$ jel értékét kiválasztott $t_n$ időpontokban vesszük. Eredménye az $x[n]=x(t_n)$ sorozat. Egyenletes mintavételnél a nulladik mintát az időorigóba helyezve

$$
t_n=nT_s,\qquad x[n]=x(nT_s),\qquad f_s=\frac{1}{T_s},\qquad
\omega_s=2\pi f_s.
$$

$n$ egész mintaindex, $T_s$ a két mintavétel közti idő másodpercben, $f_s$ a mintavételi frekvencia Hz-ben, $\omega_s$ a mintavételi körfrekvencia rad/s-ban. Ha $f_s=10$ Hz, akkor $T_s=0{,}1$ s, tehát $x[3]$ a 0,3 s-nál vett érték.

### A mintavételezés típusai

| Mi határozza meg az időpontot? | Példa |
|---|---|
| Rögzített, egyenletes ütem (a régi jegyzetben lineáris) | Az érzékelőt 100 ms-onként kiolvassuk. |
| Jelfüggő, eseményvezérelt (a régi jegyzetben nemlineáris) | Új mintát veszünk, ha a jel az utolsó mért értékhez képest adott mértékben megváltozik. |
| Véletlenszerű, statisztikai mintavétel | A következő mérésig eltelt időt véletlenszerűen választjuk. |

Az időpontok lehetnek előre rögzítettek, de egyenlőtlen távolságúak is. A másik osztályozási szempont a **mintavétel időtartama**. Fizikai mérésnél ez véges, az ideális matematikai modellben pillanatszerű. A továbbiakban egyenletes mintavételt feltételezünk.

> **A mintavétel az időt diszkretizálja.** A minta értéke még lehet tetszőleges valós szám. A kvantálás rendeli hozzá egy véges értékkészlet valamelyik elemét, a kódolás pedig ennek digitális kódját.

## 2. Fizikai és matematikai mintavételezés

**Két időtartamot kell megkülönböztetni.** Ha 100 ms-onként 2 ms-ra nyitunk egy kapcsolót, a mintavételi periódus $T_s=100$ ms, a nyitási idő $\tau=2$ ms. A mintavételi frekvencia így 10 Hz. A rövidebb nyitás önmagában nem jelent gyakoribb mérést.

### Fizikai mintavételezés

A legegyszerűbb modellben a kapu minden $nT_s$ időpontban kinyit. A $nT_s\leq t<nT_s+\tau$ intervallumban a kimenet követi a bemenő jelet, a kapu lezárása után nulla. Ezt **természetes mintavételezésnek** is nevezik.

Ha a kapu nyitva tartása alatt a változás elhanyagolható, az impulzus tetejét vízszintesnek közelíthetjük. A **mintavevő-tartó** áramkör ténylegesen rögzít egy értéket, majd az átalakításhoz szükséges ideig tartja. Az egész perióduson át tartott érték már lépcsős jelet ad.

### Matematikai mintavételezés

A pillanatszerű mérést egymástól $T_s$ távolságra lévő, egységnyi területű Dirac-impulzusokkal modellezzük. A mintavevő impulzussor és a mintavételezett jel

$$
p_s(t)=\sum_{n=-\infty}^{\infty}\delta(t-nT_s),\qquad
x_s(t)=x(t)p_s(t)=\sum_{n=-\infty}^{\infty}x(nT_s)\delta(t-nT_s).
$$

**Miért írható $x(t)$ helyére $x(nT_s)$?** Az $n$-edik impulzus csak az $nT_s$ időpontban veszi figyelembe a jelet. Az impulzust a minta értéke súlyozza. A rajzon a nyílhoz tartozó szám a súlyt, vagyis az előjeles területet jelenti. A mintavételezés így az egységimpulzus-sor **amplitúdómodulációjának** tekinthető: a vivő az impulzussor, a moduláló jel $x(t)$.

| Jelölés | Mit jelent? |
|---|---|
| $x(t)$ | Folytonos idejű eredeti jel |
| $x_s(t)$ | Folytonos időtengelyen elhelyezett súlyozott impulzusok |
| $x[n]$ | A súlyokból álló diszkrét idejű számsorozat |

Az egységterületű impulzust úgy képzelheted el, hogy egy $\tau$ széles téglalap magasságát $1/\tau$-ra választod. Ahogy a szélesség nullához tart, a terület 1 marad. Változatlan magasság mellett a terület eltűnne.

## 3. Shannon-tétel a frekvenciatartományban

Legyen a jel **alapsávi és sávkorlátozott**, azaz $X(f)=0$, ha $\lvert f\rvert>B$. A $B$ a legnagyobb figyelembe vett frekvencia Hz-ben. Az eredeti spektrum így a $[-B,B]$ sávban helyezkedik el.

> **Mintavételi tétel.** Az ilyen jel ideális, egyenletes mintáiból egyértelműen és pontosan visszaállítható, ha $f_s>2B$. Ugyanez körfrekvenciával $\omega_s>2\omega_{\max}$, ahol $\omega_{\max}=2\pi B$. A határesetet az 5. rész tárgyalja.

### Miért éppen a kétszerese?

A [SYSTEM 3](../SYSTEM-03/SYSTEM-2022-3_Fourier_sor_Fourier_integral_es_Laplace.md) tételből ismert Fourier-tulajdonság szerint az időbeli szorzás a frekvenciatartományban konvolúció. Most Hz-ben számolunk, a Fourier-integrálban $e^{-j2\pi ft}$ szerepel. A mintavevő impulzussor spektruma is impulzussor, a fogak távolsága $f_s$.

$$
P_s(f)=\frac{1}{T_s}\sum_{k=-\infty}^{\infty}\delta(f-kf_s),
\qquad
X_s(f)=\frac{1}{T_s}\sum_{k=-\infty}^{\infty}X(f-kf_s).
$$

Az impulzussal végzett konvolúció eltolja a spektrumot. Az eredeti alak másolatai a $0,\pm f_s,\pm2f_s,\ldots$ középpontok körül jelennek meg.

1. Az eredeti sáv jobb széle $B$. Az első pozitív másolat bal széle $f_s-B$.
2. Ha a két sáv között rést akarunk, akkor $B<f_s-B$, vagyis $2B<f_s$.
3. Ideális aluláteresztővel kiválasztjuk a középső másolatot. Az áteresztősávban $T_s$ erősítés ellensúlyozza az $1/T_s$ szorzót.

**Példa.** Legyen $B=4$ Hz. Ha $f_s=10$ Hz, az első pozitív másolat 6 Hz-nél kezdődik, így a 4 és 6 Hz közötti résben választható a szűrő határa. Ha $f_s=6$ Hz, a másolat már 2 Hz-nél indul. A 2–4 Hz-es tartományban az összetevők összekeveredhetnek.

**Jelölés a tankönyvben.** A `Jelek_es_rendszerek.pdf` az impulzusokat $\tau$-val is súlyozza. Ott a másolatok szorzója $\tau/T_s$, a visszaállító erősítés $T_s/\tau$. A másolatok távolsága és a mintavételi feltétel ettől változatlan.

## 4. Shannon-tétel az időtartományban

Ha a leggyorsabb összetevő frekvenciája $B>0$, periódusideje $T_{\min}=1/B$. A frekvenciás feltételt a pozitív mennyiségek reciprokával átírva

$$
f_s>2B\quad\Longleftrightarrow\quad T_s<\frac{1}{2B}
=\frac{T_{\min}}2.
$$

A leggyorsabb összetevő periódusára átlagosan kettőnél több minta jut. Ha $B=4$ Hz, a legrövidebb periódus 250 ms, tehát 125 ms-nál kisebb mintavételi időt választunk. A 100 ms megfelelő.

### Hogyan kapjuk vissza a minták közti értékeket?

Az ideális aluláteresztő szűrő időtartománybeli megfelelője sinc alakú. A normált sinc függvény és a pontos rekonstrukció képlete

$$
\mathrm{sinc}(u)=\frac{\sin(\pi u)}{\pi u}\quad(u\ne0),
\qquad \mathrm{sinc}(0)=1,
$$

$$
x(t)=\sum_{n=-\infty}^{\infty}x[n]\,
\mathrm{sinc}\left(\frac{t}{T_s}-n\right).
$$

- **Eltolás.** Minden mintához egy sinc görbe tartozik, amelynek középpontja az adott $nT_s$ időpont.
- **Súlyozás.** A görbét a hozzá tartozó $x[n]$ mintaértékkel szorozzuk.
- **Összegzés.** Az összes görbe adott időpontbeli hozzájárulását összeadjuk.

**Miért kapjuk vissza biztosan a mért mintákat?** Legyen $t=2T_s$. A sinc argumentuma $2-n$. Ha $n=2$, az argumentum nulla és a szorzó 1. Minden más egész $n$ esetén a számláló nulla, a nevező nem. Így csak $x[2]$ marad.

Két minta között viszont több tag is hozzájárul. Például $t=T_s/2$ esetén az első két minta súlya egyaránt $2/\pi$. A távolabbi minták súlya általában szintén nem nulla. Ezért a két szomszéd átlagolása csak közelítés.

> **Mit garantál a tétel?** A sávkorlátozás és a mintavételi feltétel teszi egyértelművé a teljes jel visszaállítását. Az ideális képlet végtelen sok pontos mintát használ. A lépcsős tartás, az egyenes szakaszokkal összekötés és a véges hosszúságú szűrő gyakorlati közelítések.

## 5. Aliasing – amikor ugyanazokat a mintákat látjuk

Az **aliasing** vagy spektrumátlapolódás miatt különböző frekvenciájú összetevők azonos diszkrét idejű rezgésként jelenhetnek meg. A minták alapján többé nem dönthető el egyértelműen, melyik analóg frekvenciát mértük.

### A 2 Hz-es és a 8 Hz-es rezgés

Mintavételezzünk két egységnyi amplitúdójú, nulla kezdőfázisú koszinuszt $f_s=10$ Hz-cel. Minden $n$ egész számnál

$$
x_8[n]=\cos\left(2\pi\frac{8}{10}n\right)
=\cos\left(2\pi n-2\pi\frac{2}{10}n\right)
=\cos\left(2\pi\frac{2}{10}n\right)=x_2[n].
$$

Az utolsó lépésben a koszinusz periodikusságát és párosságát használtuk. A két jel a minták között eltér, de az érzékelő ugyanazt a sorozatot küldi.

| Idő (s) | 0 | 0,1 | 0,2 | 0,3 | 0,4 | 0,5 |
|---|---|---|---|---|---|---|
| Mindkét jel mintái | 1 | 0,309 | −0,809 | −0,809 | 0,309 | 1 |

A **Nyquist-frekvencia** itt $f_s/2=5$ Hz. A 8 Hz-es összetevő a mintákban $10-8=2$ Hz-re hajlik vissza. A jelhez tartozó $2B$ mintavételi határ és az adott mintavevőhöz tartozó $f_s/2$ két külön mennyiség.

### Mi történik pontosan a határon?

A jegyzetekben gyakori az $f_s\geq2B$ alak. Az egyenlőség külön feltételekkel használható, például ha a sávszélen nincs spektrumvonal. Ha ott szinusz is lehet, a kezdőfázis számít. Az $x(t)=\sin(2\pi Bt)$ jelre $f_s=2B$ mellett

$$
x[n]=\sin(\pi n)=0.
$$

A nulla jel is pontosan ezt adná. Ezért a legfelső frekvencián is megengedett szinuszokhoz a szigorú $f_s>2B$ feltételt mondjuk.

> **Megelőzés.** A mintavétel elé analóg aluláteresztő szűrőt teszünk. A gyakorlatban hagyunk helyet a szűrő átmeneti sávjának is. Ha a hasznos jel és a zavar már azonos mintákat ad, egy utólagos digitális szűrő pusztán ezekből nem tudja szétválasztani őket.

## 6. A z-transzformáció – hogyan írjuk le a sorozatot?

Egy **diszkrét idejű rendszer** bemeneti sorozathoz kimeneti sorozatot rendel. Sok ilyen rendszer egy minta kiszámításához korábbi értékeket is használ. A z-transzformáció előnye, hogy a késleltetést egyszerű szorzássá alakítja. Így egy differenciaegyenletből algebrai egyenlet lesz.

### Kapcsolat a Laplace-transzformációval

Legyen a jel belépő, azaz $n<0$ esetén $x[n]=0$. A 2. rész impulzussorára alkalmazzuk az egyoldali Laplace-transzformációt $0^-$ alsó határral, így a nulladik impulzus is beleszámít. Az $nT_s$ időpontba eltolt egységimpulzus képe $e^{-snT_s}$. Ezért

$$
X_s(s)=\sum_{n=0}^{\infty}x[n]e^{-snT_s}.
$$

Vezessük be a $z=e^{sT_s}$ komplex változót. Mivel $e^{-snT_s}=z^{-n}$, megkapjuk az **egyoldali z-transzformációt**.

$$
X(z)=\mathcal Z\{x[n]\}=\sum_{n=0}^{\infty}x[n]z^{-n}
=x[0]+x[1]z^{-1}+x[2]z^{-2}+\dots
$$

Az $x[n]$ érték a $z^{-n}$ együtthatója. A kétoldali definícióban az összegzés $-\infty$-től indul. A belépő jelekre a két alak azonos. A definíció közvetlenül sorozatokra is használható, akkor is, ha nem mintavételezéssel keletkeztek.

### A legfontosabb transzformációs pár levezetése

Legyen $\varepsilon[n]$ a diszkrét egységugrás, vagyis $n\geq0$ esetén 1, előtte 0. Az $x[n]=a^n\varepsilon[n]$ sorozat transzformáltjában a szomszédos tagok aránya $az^{-1}$. A végtelen mértani sor összegképletével

$$
X(z)=1+az^{-1}+a^2z^{-2}+\dots
=\frac{1}{1-az^{-1}}=\frac{z}{z-a},
\qquad \lvert z\rvert>\lvert a\rvert.
$$

A **konvergenciatartomány** azoknak a $z$ értékeknek a halmaza, ahol a sor abszolút konvergens. Itt a hányados nagysága legyen 1-nél kisebb. Ha $a=0{,}5$, a sorozat $1,\ 0{,}5,\ 0{,}25,\ldots$, és a konvergenciatartomány a 0,5 sugarú kör külseje.

**Honnan jöhet ilyen sorozat?** Egy lecsengő $x(t)=e^{-\alpha t}$ jelet $t=0$-tól mintázva $x[n]=e^{-\alpha nT_s}=(e^{-\alpha T_s})^n$. Vagyis $a=e^{-\alpha T_s}$. Ha a jel minden mintaköz alatt a felére csökken, akkor pontosan a fenti $a=0{,}5$ példát kapjuk.

> **Együtemes késleltetés.** Ha $x[-1]=0$, akkor $x[n-1]$ képe $z^{-1}X(z)$. A sor elejére nulla kerül, minden más együttható egy hellyel jobbra csúszik. Ha $x[-1]\ne0$, az egyoldali alakhoz hozzáadódik $x[-1]$.

### A z-transzformáció tételei

A számolásokhoz ezeket a szabályokat használjuk. A sorozatok belépők, $k\geq0$ egész.

| Tétel | Időtartomány | z-tartomány |
|---|---|---|
| Linearitás | $a\,x[n]+b\,y[n]$ | $aX(z)+bY(z)$ |
| Késleltetés | $x[n-k]$ | $z^{-k}X(z)$, ha az előzmények nullák |
| Siettetés | $x[n+1]$ | $zX(z)-z\,x[0]$ |
| Csillapítás | $a^n x[n]$ | $X(z/a)$ |
| Konvolúció | $(x*h)[n]$ | $X(z)H(z)$ |
| Kezdeti érték | $x[0]$ | $\lim_{z\to\infty}X(z)$ |
| Végérték | $\lim_{n\to\infty}x[n]$ | $\lim_{z\to1}(z-1)X(z)$ |

A végértéktétel csak akkor használható, ha $(z-1)X(z)$ minden pólusa az egységkörön belül van. Ez a folytonos végértéktétel diszkrét párja, ahol $s\to0$ helyett $z\to1$ áll. A csillapítás tétele $a=e^{-\alpha T_s}$ mellett a mintavételezett $e^{-\alpha t}$ szorzónak felel meg.

## 7. Inverz z-transzformáció – hogyan kapjuk vissza a mintákat?

Az **inverz z-transzformáció** az $X(z)$ képfüggvényből az $x[n]$ sorozatot állítja vissza. A folytonos jel minták közötti értékeinek meghatározásához külön rekonstrukciós feltételek kellenek. Az 5. rész két koszinuszának a mintái és így a belépő mintasorozataik z-transzformáltjai is azonosak.

### 1. Táblázat és részlettörtek

| Belépő sorozat | Z-transzformált | Hogyan ismerem fel? |
|---|---|---|
| $\delta[n]$ | $1$ | Csak a nulladik minta 1 |
| $\delta[n-m]$, $m>0$ egész | $z^{-m}$ | Impulzus az $m$-edik mintánál |
| $\varepsilon[n]$ | $1/(1-z^{-1})$ | A 6. rész mértani sora $a=1$ mellett |
| $a^n\varepsilon[n]$ | $1/(1-az^{-1})$ | A minták egymáshoz viszonyított aránya $a$ |

Bonyolultabb törtet ismert tagok összegére bontunk, majd a linearitás miatt tagonként alakítunk vissza. Például $X(z)=2z/(z-1)-z/(z-0{,}5)$ esetén $x[n]=(2-0{,}5^n)\varepsilon[n]$. A teljes részlettörtes levezetést a 9. rész mutatja.

**Előnye**, hogy zárt alakot ad, így bármelyik minta közvetlenül kiszámítható. **Hátránya**, hogy a felbontás magasabb fokszámnál nehéz lehet.

### 2. Sorfejtés vagy polinomosztás

Ha csak az első néhány minta kell, fejtsük ki a törtet $z^{-1}$ hatványai szerint.

$$
\frac{z^{-1}}{1-0{,}5z^{-1}}
=z^{-1}+0{,}5z^{-2}+0{,}25z^{-3}+\dots
$$

A konstans tag hiányzik, ezért $x[0]=0$. A következő minták $1,\ 0{,}5,\ 0{,}25$. A számlálóban lévő $z^{-1}$ tehát egy ütemmel eltolta a 6. rész sorozatát.

**Előnye**, hogy racionális törtnél egyszerű polinomosztással megkapható. **Hátránya**, hogy a keresett indexig minden mintát ki kell számolni, és zárt alakot nem ad.

### 3. Az általános inverziós képlet

$$
x[n]=\frac{1}{2\pi j}\oint_{\Gamma} X(z)z^{n-1}\,dz.
$$

A $\Gamma$ az origót pozitív irányban egyszer körülvevő kör a konvergenciatartományban. Az integrál az $n$-edik együtthatót választja ki, mert a $z^{-n}$ tagból lesz szorzás után $z^{-1}$. Racionális alaknál reziduumokkal is számolhatunk.

> **Miért kell a konvergenciatartomány?** Kétoldali transzformációnál ugyanaz a tört többféle sorozatot is jelenthet. Például $z/(z-a)$ az $\lvert z\rvert>\lvert a\rvert$ tartományban jobbra végtelen, a belső tartományban balra végtelen sorozathoz tartozik, ha $a\ne0$.

## 8. Mit ír le az impulzusátviteli függvény?

Adjunk egy nyugalomban lévő, lineáris és időinvariáns (LTI) rendszer bemenetére egyetlen egységnyi mintát, utána végig nullát. A diszkrét egységimpulzus $\delta[0]=1$, egyébként $\delta[n]=0$. A rá kapott teljes kimeneti sorozat a **diszkrét impulzusválasz**, $h[n]$. A tárgyi jegyzetben erre $w[n]$ is szerepel.

### Miért elegendő egyetlen impulzusra ismerni a választ?

A bemenet eltolt, súlyozott egységimpulzusok összege. Az időinvariancia miatt egy később érkező impulzus ugyanazt a választ adja későbbre tolva. A linearitás miatt a válaszokat a megfelelő súlyokkal összeadhatjuk. Kauzális rendszerre és belépő bemenetre

$$
x[n]=\sum_{k=0}^{\infty}x[k]\delta[n-k],\qquad
y[n]=\sum_{k=0}^{n}x[k]h[n-k]=(x*h)[n].
$$

A konvolúció a z-tartományban szorzássá válik. Nulla kezdeti feltételek mellett az **impulzusátviteli függvény**

$$
Y(z)=H(z)X(z),\qquad H(z)=\mathcal Z\{h[n]\}=\frac{Y(z)}{X(z)}.
$$

Egységimpulzusra $X(z)=1$, így $Y(z)=H(z)$. Ez magyarázza, miért egyezik meg a kétféle definíció. Nem nulla kezdeti állapotból a rendszer a bemenet nélkül is adhat választ, ezért a teljes kimenetből képzett hányados ilyenkor félrevezető lehet.

### Három leírás ugyanarról a rendszerről

| Tartomány | Kapcsolat | Mit kapunk? |
|---|---|---|
| Diszkrét idő | $y=x*h$ | Válasz mintáról mintára |
| Komplex $z$-sík | $Y(z)=H(z)X(z)$ | Késleltetések, pólusok és zérusok |
| Frekvencia | $Y(e^{j\vartheta})=H(e^{j\vartheta})X(e^{j\vartheta})$ | Erősítés és fáziseltolás frekvenciánként |

A diszkrét idejű Fourier-transzformációt (DTFT) a z-transzformáció egységkörön való kiértékelésével kapjuk, ha az egységkör a konvergenciatartomány része. Az $s=j\omega$ helyettesítésből $z=e^{j\omega T_s}=e^{j\vartheta}$, ahol $\vartheta=\omega T_s$ radián/minta. A $2\pi$-vel eltérő szögek ugyanazt a pontot adják.

> **Hatókör.** Az impulzusátviteli függvény a bemeneti és kimeneti mintasorozat kapcsolatát írja le. A kimenet két mintavétel közötti alakulását önmagában nem adja meg. Folytonos szakasz esetén a diszkrét modell attól is függ, hogyan állítjuk elő a bemenőjelet két minta között. Ezt a [SYSTEM 10](../SYSTEM-10/SYSTEM-2022-10_Digitalis_szabalyozas_es_PID_algoritmusok.md) tétel tartószerve konkretizálja.

## 9. Végigszámolt példa – mit mutat a kijelző?

Egy kijelző minden ütemben az előző kijelzett érték és az előző mérés átlagát veszi. A bemenet $x[n]$, a kimenet $y[n]$. Kezdetben $x[-1]=y[-1]=0$.

$$
y[n]=0{,}5y[n-1]+0{,}5x[n-1].
$$

### 1. Az impulzusátviteli függvény meghatározása

Minden együtemes késleltetést $z^{-1}$-nel helyettesítünk. Az $Y$-os tagokat egy oldalra gyűjtjük, majd osztunk.

$$
Y=0{,}5z^{-1}Y+0{,}5z^{-1}X
\quad\Rightarrow\quad
H(z)=\frac{Y}{X}=\frac{0{,}5z^{-1}}{1-0{,}5z^{-1}}.
$$

A számláló késleltetést jelez, ezért a legelső kimenet nulla. A nevező mutatja, hogy az előző érték fele tovább él. A 7. részben kapott sor együtthatói most feleződnek, így az impulzusválasz $h[0]=0$, utána $0{,}5,\ 0{,}25,\ 0{,}125,\ldots$

### 2. Mi történik, ha a mérés tartósan 1-re ugrik?

Ekkor $X(z)=1/(1-z^{-1})$. A kimenethez szorozzunk $H(z)$-vel. A rövidség kedvéért legyen $q=z^{-1}$.

$$
Y=\frac{0{,}5q}{(1-q)(1-0{,}5q)}
=\frac{A}{1-q}+\frac{B}{1-0{,}5q}.
$$

Közös nevezőre hozva $0{,}5q=A(1-0{,}5q)+B(1-q)$. Az állandó tagból $A+B=0$, a $q$ együtthatójából $-0{,}5A-B=0{,}5$. Így $A=1$ és $B=-1$. A két ismert sorozat különbsége

$$
y[n]=(1-0{,}5^n)\varepsilon[n].
$$

### 3. Ellenőrzés közvetlenül az időtartományban

| Mintaindex | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| Impulzusválasz $h[n]$ | 0 | 0,5 | 0,25 | 0,125 | 0,0625 |
| Ugrásválasz $y[n]$ | 0 | 0,5 | 0,75 | 0,875 | 0,9375 |

Például $y[2]=(0{,}5+1)/2=0{,}75$. Az ugrásválasz az impulzusválasz addigi mintáinak összege. A kijelző egyre közelebb kerül az 1-hez, ami a $H(1)=1$ egyenáramú erősítéssel is egyezik. A végértéktétel ugyanezt adja: $Y(z)=0{,}5z/[(z-0{,}5)(z-1)]$, így $\lim_{z\to1}(z-1)Y(z)=0{,}5/0{,}5=1$. A kezdeti érték $\lim_{z\to\infty}Y(z)=0=y[0]$.

**Kapcsolat a [SYSTEM 6](../SYSTEM-06/SYSTEM-2022-6_Stabilitasvizsgalat_Nyquist_Bode_es_tartalekok.md) tétellel.** A kauzális, racionális diszkrét LTI rendszer bemenet–kimenet stabil, ha az egyszerűsített $H(z)$ minden pólusa az egységkörön belül van. Itt $H(z)=0{,}5/(z-0{,}5)$ egyetlen pólusa 0,5, ezért a kezdeti impulzus hatása lecseng.

## 10. Szóbeli felelet és önellenőrzés

### Hogyan fűzd össze a két tételrészt?

1. **A folytonos jelből mintákat veszek.** Elmondom, mi határozhatja meg a mérés időpontját, majd megkülönböztetem a véges nyitási időt a két mérés közt eltelt időtől. Felírom a súlyozott Dirac-impulzussort.
2. **Megvizsgálom, elveszett-e információ.** Felrajzolom az eredeti spektrumot és az első két másolatot. A $B<f_s-B$ feltételből kijön a kétszeres határ. Időben a mintaköz kisebb a legrövidebb periódus felénél. A pontos helyreállítást sinc-interpoláció adja.
3. **A mintasorozatot z-tartományba viszem.** A késleltetésből $z^{-1}$ szorzó lesz. Az impulzusválasz z-transzformáltja a rendszer impulzusátviteli függvénye. Nyugalmi kezdeti állapotnál $Y=HX$, majd az inverz transzformáció adja a kimenet mintáit.

### Takard le a jobb oszlopot

| Kérdés | Rövid válasz |
|---|---|
| 5 ms-onként mintázunk. Mennyi a Nyquist-frekvencia? | $f_s=200$ Hz, így $f_s/2=100$ Hz. |
| Miért nem garantált egy 100 Hz-es szinusz visszaállítása ekkor? | Minden minta eshet nullátmenetre. |
| Mit ad vissza az inverz z-transzformáció? | Az időindexekhez tartozó mintákat. A folytonos jelhez még rekonstrukció kell. |
| Mi a különbség $\delta(t)$ és $\delta[n]$ között? | A Dirac-impulzus egységnyi területű. A diszkrét egységimpulzus egyetlen 1-es minta, máshol nulla. |
| Mi a különbség $h[n]$ és $H(z)$ között? | Az első az impulzusra adott időbeli válasz, a második ennek z-transzformáltja. |
| Mit jelent a $z^{-2}$ a bemenet mellett? | Kétütemes késleltetést, nulla előzmények mellett. |

### Források és tájékozódási pontok

- [Hivatalos tételsor](../../README.md#system), `system-2022-hu-221024020746.pdf`, SYSTEM-2022-9. `Relm_temakorok_2024_vizsga_tetelek.pdf`, 1. o., 4–5. témakör.
- Kuczmann Miklós, `Jelek_es_rendszerek.pdf`, 259–269. és 277–285. PDF-oldal a z-transzformációhoz, 286–301. oldal a mintavételhez, különösen a (10.3), (10.8) és (10.20) képlet. `szg_folyamatir_jancskarne_2017.PDF`, 48–50. o., analóg bemenet és aliasing.
- `Rendszerelmélet vizsga.docx`, 4. témakör. `Átírás_patrik_atirasa_az_en_rendszer_teteleim_alapjan.docx`, 4–5. témakör. Kéziratok a mintavételezéshez és a transzformációkhoz, `20260605_150341.jpg`, `20260605_145925.jpg` és `20260605_145937.jpg`.
- `9_2022.docx`, `9_SYSTEM-2022-9.pdf`, 1–4. o. (amplitúdómoduláció az 1., az inverziós módszerek előnyei és a z-transzformáció tételei a 3–4. oldalon) és `ilide.info-szollosi-15-pr_c9eb30fb800722deb7d10629dd24b5bd.pdf`, 83–89. o. A számpéldák saját szemléltetések.
- [Julius O. Smith – mintavételi tétel](https://www.dsprelated.com/freebooks/mdft/Sampling_Theorem.html), [MIT OpenCourseWare – konvergenciatartomány és stabilitás, 5–6. oldal](https://ocw.mit.edu/courses/hst-582j-biomedical-signal-and-image-processing-spring-2007/5c07032b3046057b92a250712f5e7163_ch6_ztrans.pdf).
