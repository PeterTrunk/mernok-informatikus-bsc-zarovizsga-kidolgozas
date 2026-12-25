# SYSTEM-2022-6 – Szabályozási körök stabilitása

> **Hivatalos tétel**
> Rendszerek stabilitásvizsgálata: általános stabilitási definíciók és kritériumok. Szabályozási körök stabilitásvizsgálata Nyquist- és Bode-diagramokkal. Erősítési- és fázistartalék.

**Miért lenghet be egy fűtésszabályozás?** A szobában hideg van, ezért a szabályozó fűteni kezd. A radiátor, a szoba és a hőmérő is késve reagál. Mire a szabályozó visszaveszi a fűtést, a szoba már túl meleg. Ha a következő korrekció kisebb kilengést okoz, a hőmérséklet idővel beáll. Túl nagy erősítésnél a szabályozó minden fordulóban növelheti a hibát.

A [SYSTEM 5](../SYSTEM-05/SYSTEM-2022-5_Frekvenciafuggveny_Nyquist_es_Bode.md) tételben azt néztük, mennyit erősít egy tag és mennyit késik a kimenete. Itt ugyanezt mérjük a **felnyitott körön**, és ebből következtetünk a **visszacsatolt, zárt kör** viselkedésére.

**Első olvasásra** kövesd az 1–2. rész magyarázatát, majd a 4–6. részben a diagramok leolvasását. Másodszor vezesd le a 3. részben is, miért éppen 8 a kritikus erősítés.

## 1. Mit jelent a stabilitás?

Két külön kísérletet érdemes elképzelni. Az egyikben meglökjük a rendszert, majd magára hagyjuk. A másikban folyamatosan gerjesztjük, de a bemenet nagyságát korlátozzuk.

### Kezdeti kitérés után, további gerjesztés nélkül

Egy **egyensúlyi állapotból** a rendszer változatlan körülmények között magától nem mozdul el. A hőmérséklet példájában a kívánt állapottól vett eltérést vizsgáljuk, így az egyensúly a nulla eltérés.

- **Ljapunov-stabil** az egyensúly, ha bármilyen előírt közelséghez választható olyan kicsi kezdeti eltérés, hogy a rendszer később végig az előírt közelségen belül marad.
- **Aszimptotikusan stabil**, ha emellett az elég közelről indított állapot idővel vissza is tér az egyensúlyhoz. A szabályozásban rendszerint ezt várjuk el. A tananyag a **nulla bemeneti stabilitást** a kimeneten szemlélteti. Nulla bemenetnél az aszimptotikusan stabil LTI rendszer kimenete bármely kezdeti állapotból nullához tart. Ez önmagában még nem bizonyítja, hogy minden belső állapot lecseng, mert lehet a kimeneten nem látható módus is.
- **Határeset** a csillapítatlan, állandó amplitúdójú szabad rezgés. A kis kitérés kicsi marad, de nem hal el.
- **Instabil** az egyensúly, ha tetszőlegesen kis kezdeti eltérésből is ki lehet jutni egy rögzített környezetből.

### Korlátos gerjesztés mellett

**Gerjesztés–válasz stabilitás (BIBO).** Nyugalomból indulva minden korlátos bemenethez korlátos kimenet tartozik. Oksági, folytonos idejű, lineáris időinvariáns (LTI) rendszer közönséges $h(t)$ impulzusválaszánál ennek szükséges és elégséges feltétele

$$
\int_0^\infty |h(t)|\,dt < \infty.
$$

A konvolúcióban a korábbi bemeneti értékeket az impulzusválasz súlyozza. Ha a bemenet abszolút értéke legfeljebb $M$, a kimeneté legfeljebb $M$-szer a fenti integrál. Egy véges közvetlen átvezetés még egy korlátos tagot ad hozzá.

**Miért számít a különbség?** Az ideális integrátor magára hagyva megtartja kezdeti értékét. Egységugrásra azonban $y(t)=t$ adódik. A bemenet legfeljebb 1, a kimenet korlátlanul nő, tehát az integrátor nem BIBO-stabil.

**A két fogalom kapcsolata.** LTI rendszernél az aszimptotikus stabilitásból következik a BIBO-stabilitás. Fordítva ez nem mindig igaz: egy pólus–zérus kieséssel eltűnő instabil belső módus a bemenet és a kimenet kapcsolatában nem látszik (2. rész).

## 2. Melyik pólust kell nézni?

A továbbiakban véges dimenziós, folytonos idejű LTI rendszert vizsgálunk. Ha egy sajátérték $p=\sigma+j\omega$, a hozzá tartozó egyszerű szabad összetevő időfüggése

$$
e^{pt}=e^{\sigma t}\bigl(\cos\omega t+j\sin\omega t\bigr).
$$

A valós rész szabja meg a burkolót, a képzetes rész a rezgést. Ezért a stabilitáshoz elég lehet a gyökök helyét ismerni.

| Gyökhely | Mit látnánk az időben? |
|---|---|
| Minden gyök szigorúan a bal félsíkon | Minden szabad összetevő lecseng. A rendszer aszimptotikusan stabil. |
| Akár egy gyök a jobb félsíkon | Van növekvő összetevő. A rendszer instabil. |
| Egyszeres gyökök a képzetes tengelyen, a többi balra | Maradhat állandó eltérés vagy csillapítatlan rezgés. Nincs aszimptotikus stabilitás. |
| Többszörös pólus a képzetes tengelyen | Például $t\sin\omega t$ is megjelenhet, így a rezgés nőhet. |

**Belső vagy külső?** Az állapot minden módusához az állapotmátrix sajátértékeit vizsgáljuk. Ismételt tengelybeli sajátértéknél az is számít, van-e hozzá egynél nagyobb Jordan-blokk, amely növekvő tagot okoz. BIBO-stabilitáshoz a redukált, valódi vagy azonos fokú racionális átviteli függvény minden pólusának szigorúan balra kell esnie. Egy pólus–zérus kiesés eltakarhat egy instabil belső módust. A példákban nincs ilyen kiesés.

### Hogyan lesz a felnyitott körből zárt kör?

Egységnyi negatív visszacsatolásnál az alapjelből kivonjuk a kimenetet. A szabályozó $C(s)$, a szakasz $P(s)$, a hurokátvitel $G_0(s)=C(s)P(s)$. Más jegyzetekben a felnyitott kör jele $G_f$ vagy $G_v$. A Laplace-tartományban, nulla kezdeti feltételekkel

$$
E=R-Y,\qquad Y=G_0 E=G_0(R-Y).
$$

Az $Y$-os tagokat egy oldalra gyűjtve $(1+G_0)Y=G_0R$. Ha $G_0=B/A$, akkor

$$
T(s)=\frac{Y}{R}=\frac{G_0}{1+G_0}=\frac{B(s)}{A(s)+B(s)}.
$$

A zárt kör **karakterisztikus polinomja** így $D(s)=A(s)+B(s)$. A visszacsatolás megváltoztatja a gyököket. A stabil szakasz önmagában még nem garantál stabil szabályozást.

## 3. Algebrai vizsgálat – meddig növelhető az erősítés?

A fűtés három egymás után ható késését modellezzük három egytárolós taggal, egyenként egy másodperces időállandóval. Ez szemléltető modell. A szabályozó arányos, erősítése $K>0$.

$$
G_0(s)=\frac{K}{(s+1)^3},\qquad
T(s)=\frac{K}{(s+1)^3+K}.
$$

Felnyitva mindhárom pólus $-1$. Visszacsatolás után a gyököket már a következő polinom adja meg.

$$
D(s)=s^3+3s^2+3s+(1+K).
$$

### Hurwitz-kritérium

Valós együtthatók és pozitív főegyüttható mellett a szigorú bal félsíkhoz minden együttható pozitivitása szükséges. Harmadfoktól ez kevés. A Hurwitz-mátrix minden **bal felső főminorának** pozitivitása szükséges és elégséges. A főminor a bal felső négyzetes rész determinánsa.

Harmadfokon $D(s)=a_3s^3+a_2s^2+a_1s+a_0$. A mátrix első két sorába felváltva írjuk az együtthatókat, a hiányzó helyekre nulla kerül. A harmadik sor az első egy hellyel jobbra tolva.

$$
H=\begin{pmatrix}a_2&a_0&0\\a_3&a_1&0\\0&a_2&a_0\end{pmatrix},
\quad \Delta_1=a_2,\quad
\Delta_2=a_2a_1-a_3a_0,\quad \Delta_3=a_0\Delta_2.
$$

A példában $\Delta_1=3$, a döntő feltétel pedig $\Delta_2=3\cdot3-1\cdot(1+K)=8-K>0$. Mivel $1+K$ pozitív, $\Delta_3$ előjele ugyanilyen. **A vizsgált pozitív erősítések közül pontosan a 8 alattiak stabilizálják a kört.**

### Ugyanez Routh-táblával

A felső két sor a polinom együtthatóit veszi sorra kettesével. A harmadik sor első eleme a fenti különbség osztva az előző sor kezdőelemével.

| Hatvány | Első oszlop | Második oszlop |
|---|---|---|
| $s^3$ | $1$ | $3$ |
| $s^2$ | $3$ | $1+K$ |
| $s^1$ | $(8-K)/3$ | $0$ |
| $s^0$ | $1+K$ | $0$ |

Szabályos táblában az első oszlop előjelváltásainak száma a jobb félsíkbeli gyökök száma. Ha $K>8$, a sorrend $+,+,-,+$, tehát két gyök jobbra kerül. Nulla kezdőelem vagy csupa nulla sor külön kezelést igényel.

**Pontosan a határon** a harmadik sor eltűnik. Itt közvetlenül szorzattá alakíthatunk.

$$
K=8:\quad D(s)=(s+3)(s^2+3),\qquad p_1=-3,\quad p_{2,3}=\pm j\sqrt3.
$$

A lecsengő tag mellett megmaradhat egy $\sqrt3$ rad/s körfrekvenciájú rezgés. Ugyanezt a frekvenciát fogjuk megtalálni mindkét diagramon.

### Gyökhelygörbe – hogyan vándorolnak a gyökök?

Az algebrai és a frekvenciatartománybeli (4–5. rész) vizsgálat mellett a harmadik módszercsalád geometriai. A **gyökhelygörbe** a zárt kör pólusainak útja a komplex síkon, miközben egy paraméter, rendszerint az erősítés, nulláról a végtelenig nő. Annyi ága van, ahány pólusa a zárt körnek, és a valós tengelyre szimmetrikus.

A példában a karakterisztikus egyenlet $(s+1)^3+K=0$, ezért a gyökök pontosan kiszámíthatók.

$$
(s+1)^3=-K\quad\Rightarrow\quad s_k=-1+\sqrt[3]{K}\,e^{j(2k+1)\pi/3},\qquad k=0,1,2.
$$

Nulla erősítésnél mindhárom gyök a felnyitott kör $-1$ pólusában van. Zérus nincs, így mindhárom ág a végtelenbe tart, egyenes vonalon, $60^\circ$, $180^\circ$ és $300^\circ$ irányban. A valós gyök balra halad, a komplex pár jobbra felfelé, illetve lefelé. $K=8$-nál $\sqrt[3]{8}=2$, így a pár $-1+2(\cos60^\circ\pm j\sin60^\circ)=\pm j\sqrt3$. Itt metszi a képzetes tengelyt, nagyobb erősítésnél a jobb félsíkra kerül.

## 4. Nyquist – miért éppen a −1 pont számít?

A zárt kör nevezőjében $1+G_0(s)$ szerepel. Ha valamelyik frekvencián $G_0(j\omega)=-1$, akkor ez a kifejezés nulla. A körbejáró szinusz amplitúdója változatlan, a fázisa $-180^\circ$. Az összegző kivonása még egyszer előjelet vált, így a jel önmagát tartja fenn. Ez magyarázza a **kritikus pontot** a komplex síkon.

### Hogyan rajzold és olvasd?

A vízszintes tengely a valós rész, a függőleges a képzetes rész. Egy pont távolsága az origótól az amplitúdóviszony, szöge a pozitív valós tengelytől a fázis. A körfrekvencia a görbe mentén változik, irányát nyíllal jelöld.

1. Jelöld be az origót és tőle egy egységgel balra a $(-1,0)$ pontot.
2. Vedd fel a felnyitott kör $G_0(j\omega)$ értékeit nullától növekvő frekvenciákra. Valós együtthatóknál a negatív frekvenciák ága a valós tengelyre tükrözött görbe.
3. **Egyszerűsített Nyquist-kritérium.** Ha a felnyitott kör minden pólusa szigorúan balra van, a zárt kör akkor stabil, ha a teljes görbe elkerüli a kritikus pontot és a nettó körülfordulásszám nulla. A pont elkerülése önmagában kevés.

**Balkéz-szabály a szokásos egyszerű görbére.** Ha a pozitív frekvenciájú ág egyetlen alkalommal, alulról felfelé metszi a negatív valós tengelyt, a metszésnél a $-1$ pont maradjon a menetirány szerinti bal kezünk felől. Vagyis a görbe a $-1$ és a 0 között haladjon át. Ez a felnyitva stabil, további hurkok nélküli példára érvényes.

### A fűtés példája a komplex síkon

Az $1+j\omega$ tényező hossza $\sqrt{1+\omega^2}$, szöge $\arctan\omega$. Három ilyen tényező van a nevezőben, ezért a hosszakat összeszorozzuk és reciprokot veszünk, a szögeket összeadjuk és előjelet váltunk.

$$
|G_0(j\omega)|=\frac{K}{(1+\omega^2)^{3/2}},\qquad
\varphi(\omega)=-3\arctan\omega.
$$

A görbe a pozitív valós tengelyen $K$-ból indul. A negatív valós tengelyhez $-3\arctan\omega=-180^\circ$ kell, vagyis $\omega=\tan60^\circ=\sqrt3$. Ekkor a hossz $K/4^{3/2}=K/8$, a metszéspont **a negatív oldalon** van.

| Erősítés | A metszés helye | Következmény |
|---|---|---|
| $K=4$ | $-0{,}5$ | A kritikus ponttól jobbra, stabil. |
| $K=8$ | $-1$ | A görbe átmegy a kritikus ponton, határeset. |
| $K=12$ | $-1{,}5$ | A teljes görbe kétszer, óramutató szerint körülfordul a pont körül, instabil. |

Nagy frekvencián a hossz nullához, a folytonosan követett fázis $-270^\circ$-hoz tart, így az ág felülről közelíti az origót.

## 5. Bode – melyik görbén mit kell keresni?

A Bode-diagram két egymás alatti grafikonon mutatja ugyanazokat az adatokat. Közös vízszintes tengelyükön a pozitív $\omega$ körfrekvencia szerepel logaritmikus beosztással, rad/s-ban. Felül az amplitúdóviszony decibelben, alul a fázis fokban olvasható.

$$
A_{\mathrm{dB}}(\omega)=20\log_{10}|G_0(j\omega)|.
$$

Az egységnyi amplitúdóviszony $0$ dB, mert $\log_{10}1=0$. A Nyquist-diagram egységkörének tehát a felső grafikon 0 dB-es vonala, a negatív valós féltengelynek az alsó grafikon $-180^\circ$-os vonala felel meg a vizsgált fázistartományban.

### Fázistartalék – mennyi további fáziskésés fér bele?

1. **Felül** keresd meg a 0 dB-es metszést. Ez az amplitúdó-vágási körfrekvencia, $\omega_{gc}$.
2. Menj függőlegesen **le** a fázisgörbéhez. Olvasd le a fázist ugyanazon a frekvencián.
3. Számold ki az előjeles különbséget a $-180^\circ$-hoz képest.

$$
\Phi_M=180^\circ+\varphi(\omega_{gc}).
$$

Ha a fázis $-135^\circ$, még $45^\circ$ késés kellene a kritikus értékhez. Nyquist-ábrán ez az egységkörön mért szög a metszéspont és a negatív valós tengely között.

A magyar tananyagokban a fázistartalék jele gyakran $\varphi_t$. A tétel segédlete $\varphi_t > 30^\circ$ értéket javasol ($30^\circ=\pi/6$). Ez tervezési ajánlás. A stabilitás határa ebben a példában $0^\circ$. A 6. rész példájának $45^\circ$-a ezt teljesíti.

### Erősítési tartalék – hányszorosára növelhető az erősítés?

1. **Alul** keresd meg a $-180^\circ$-os metszést. Ez a fázisvágási körfrekvencia, $\omega_{pc}$.
2. Menj függőlegesen **fel** az amplitúdógörbéhez. A leolvasott dB-érték előjelét fordítsd meg. Ha közvetlenül az amplitúdóviszonyt olvasod, vedd a reciprokát.

$$
\kappa=|G_0(j\omega_{pc})|,\qquad
G_M=\frac1\kappa,\qquad
G_{M,\mathrm{dB}}=-20\log_{10}\kappa.
$$

Nyquist-ábrán $\kappa$ a negatív valós tengelyen lévő metszés távolsága az **origótól**. Például $-0{,}5$-nél a kétszeres erősítés vinné oda a görbét a $-1$ ponthoz. Ez körülbelül $6{,}02$ dB.

> **Emlékeztető.** Ahol az amplitúdó már kritikus, ott a fázist kérdezd. Ahol a fázis már kritikus, ott az amplitúdót. Mindig ugyanazon a függőlegesen válts grafikont.

## 6. Egy teljes leolvasás és ellenőrzése

Válasszuk a $K=2\sqrt2\approx2{,}83$ értéket. Ezzel az egyik metszést különösen könnyű fejben kiszámolni. A 4. rész képleteiből a felső görbe $20\log_{10}K-30\log_{10}(1+\omega^2)$, az alsó $-3\arctan\omega$.

| Körfrekvencia (rad/s) | Hossz | Szint | Fázis | Nyquist-pont |
|---|---|---|---|---|
| $\omega\to0^+$ | $2\sqrt2$ | $+9{,}03$ dB | $0^\circ$ | $(2\sqrt2,0)$ |
| $1$ | $1$ | $0$ dB | $-135^\circ$ | $(-0{,}707,-0{,}707)$ |
| $\sqrt3$ | $0{,}354$ | $-9{,}03$ dB | $-180^\circ$ | $(-0{,}354,0)$ |
| $\omega\to\infty$ | $\to0$ | $\to-\infty$ dB | $\to-270^\circ$ | Az origóhoz tart. |

**Fázistartalék.** Az $\omega=1$ helyen a nevező nagysága $(1+1)^{3/2}=2\sqrt2$, éppen annyi, mint a számláló. Az amplitúdóviszony 1. Mindhárom tag $45^\circ$-ot késik, összesen $135^\circ$-ot. Így $\Phi_M=180^\circ-135^\circ=45^\circ$.

**Erősítési tartalék.** A $\sqrt3$ rad/s helyen $\kappa=2\sqrt2/8$. Ezt kell 1-re felszorozni.

$$
G_M=\frac8{2\sqrt2}=2\sqrt2\approx2{,}83,\qquad
G_{M,\mathrm{dB}}\approx9{,}03\ \mathrm{dB}.
$$

**Visszaellenőrzés.** A mostani erősítést megszorozva a tartalékkal $K_{\mathrm{krit}}=K G_M=2\sqrt2\cdot2\sqrt2=8$. Ugyanezt kaptuk a karakterisztikus polinomból. A határon a két metszés egy frekvenciára kerül, és az erősítési tartalék 0 dB, a fázistartalék 0°. Az erősítési tartalék szorzóként ekkor 1.

**Mi változik, ha feljebb tekerjük a szabályozót?** Az erősítés kétszerezése az amplitúdógörbét végig kb. 6 dB-lel emeli, a fázisgörbét helyben hagyja. A 0 dB-es metszés jobbra tolódik. Ott a három tag már többet késik, ezért a fázistartalék is fogy. A Nyquist-görbe minden pontja kétszer olyan messzire kerül az origótól.

### Bode-vázlat a számoláshoz

Az egymás melletti frekvenciák aránya állandó, közel 1,732. A két grafikon ugyanazt a kilenc mintát mutatja. Keresd az ötödik és a hatodik pontot. A mintákat összekötő szakaszok közelítik a folytonos görbéket.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#1f6fb4"
---
xychart-beta
    title "Amplitúdóviszony"
    x-axis "Körfrekvencia (rad/s)" ["0,111", "0,192", "0,333", "0,577", "1", "1,732", "3", "5,196", "9"]
    y-axis "Szint (dB)" -50 --> 10
    line [8.87, 8.56, 7.66, 5.28, 0, -9.03, -20.97, -34.38, -48.38]
```

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#1f6fb4"
---
xychart-beta
    title "Fáziseltolás"
    x-axis "Körfrekvencia (rad/s)" ["0,111", "0,192", "0,333", "0,577", "1", "1,732", "3", "5,196", "9"]
    y-axis "Fázis (fok)" -270 --> 0
    line [-19.02, -32.68, -55.30, -90, -135, -180, -214.70, -237.32, -250.98]
```

## 7. Mikor kell az általános Nyquist-kritérium?

A példában stabil volt a felnyitott kör, és a két Bode-görbe monoton csökkent, egy-egy releváns metszéssel. Ilyenkor a pozitív fázistartalék és a pozitív **dB-ben mért** erősítési tartalék stabil zárt kört jelez. Ugyanez a frekvenciák sorrendjével is elmondható. Előbb csökken egységnyire az erősítés, csak később gyűlik össze a $180^\circ$ késés.

### Ha a huroknak már felnyitva is van instabil pólusa

A teljes Nyquist-kontúr a képzetes tengelyen $-j\infty$ felől $+j\infty$ felé halad, majd a jobb félsíkban nagy félkörrel zárul, az óramutató járása szerint. Ennek képét vizsgáljuk a $G_0$ síkján. Szigorúan valódi átvitelnél a nagy félkör képe az origóhoz zsugorodik.

- $P_+$ a felnyitott kör jobb félsíkbeli pólusainak száma.
- $Z_+$ az $1+G_0$ jobb félsíkbeli zérusainak száma, vagyis a zárt kör instabil pólusainak száma rejtett módus nélkül.
- $N$ a teljes képgörbe nettó körülfordulásszáma a $-1$ körül. Itt az óramutató járásával **ellentétes** irány pozitív.

Az argumentumelv az $1+G_0$ origó körüli fordulatait számolja. Az 1 hozzáadása jobbra tolja a görbét, ezért az eredeti görbén a $-1$ körül számolunk.

$$
N=P_+-Z_+,\qquad Z_+=P_+-N.
$$

Ha nincs tengelybeli zárt köri gyök, stabilitáshoz $Z_+=0$, tehát $N=P_+$ kell. Például $G_0(s)=3/(s-1)$ esetén egy instabil pólus van felnyitva. A teljes görbe egyszer pozitív irányban járja körül a $-1$ pontot. Ellenőrzésül $T(s)=3/(s+2)$, a zárt kör stabil.

### Három fontos kivétel

- **Tengelybeli nyílt köri pólus**, például integrátor esetén a kontúr kis félkörrel kerülje ki a pólust a jobb félsík felé. A kerülőív képét is hozzá kell venni. Ha maga a képgörbe a $-1$ ponton megy át, a fordulatszám ott nem értelmezhető. Vizsgáld külön a tengelybeli gyököket.
- **Több metszésnél** az összes releváns átlépést és a folytonosan követett fázist is nézd meg. Egy kedvező tartalékból nem következik stabilitás. A teljes Nyquist-vizsgálat dönt.
- **Hiányzó metszésnél** ne írj automatikusan nullát. A $G_0=2/(1+s)$ fázisa például sosem éri el a $-180^\circ$-ot. Pozitív erősítésnöveléssel nincs véges stabilitási határ, az erősítési tartalék végtelen. Ha nincs 0 dB-es metszés, az ott definiált fázistartalék nem olvasható le.

## 8. Szóbeli próba

**Így kezdeném a feleletet.** „Először megkülönböztetem a kezdeti kitérés lecsengését attól, hogy korlátos bemenetre korlátos-e a válasz. A zárt kör aszimptotikus stabilitását a karakterisztikus gyökök helye dönti el. Ezt ellenőrizhetem algebrai úton, vagy a felnyitott kör frekvenciaválaszából. Negatív visszacsatolásnál a kritikus érték −1, mert ekkor tűnik el az 1 plusz hurokátvitel. A Nyquist-ábrán a körülfordulásokat, a Bode-ábrán a két vágási frekvenciát vizsgálom.”

**Rajzpróba.** Rajzold fel a 6. rész két Bode-görbéjét közös frekvenciatengellyel. Jelöld az 1 és az 1,73 rad/s helyeket. Az elsőnél húzz függőleges szakaszt a fázisgörbétől a −180°-os vonalig, a másodiknál az amplitúdógörbétől a 0 dB-es vonalig. Ezután keresd meg ugyanezt a két pontot a komplex síkon.

| Visszakérdezés | Rövid válasz |
|---|---|
| Minden együttható pozitív. Stabil? | Harmadfoktól ez kevés. A példában 12-es erősítésnél két gyök jobbra kerül. |
| A görbe nem érinti a −1 pontot. Elég? | A körülfordulásokat is össze kell vetni a nyílt kör instabil pólusainak számával. |
| −180°-nál −6 dB-t olvasol. Mennyi a tartalék? | +6 dB, vagyis közel kétszeres erősítés. |
| 0 dB-nél −155° a fázis. Mennyi a tartalék? | 25° további fáziskésés. |
| A stabil rendszer pontos is? | Lehet maradó hibája. A stabilitás önmagában a túllendülést és a beállási időt sem írja elő. |

**Kiegészítés a kézirathoz.** A fázistartalék szög. Egy hozzáadott tiszta $\tau$ holtidő a hosszt nem változtatja, a fázist $\omega\tau$ radiánnal csökkenti. Egyetlen döntő vágásnál így $\tau_{\mathrm{krit}}=\Phi_M/\omega_{gc}$, ha a szöget radiánban adjuk meg. A példában $45^\circ=\pi/4$ radián és $\omega_{gc}=1$ rad/s, tehát körülbelül 0,785 s további késés vinné a kört a határra.

### Források és tájékozódási pontok

- [Hivatalos tételsor](../../README.md#system), `system-2022-hu-221024020746.pdf`, SYSTEM-2022-6. A lapszámok alább a PDF-néző szerinti oldalak.
- `REjegyzet_csak_saját_használatra.pdf`, 47–48. és 57–61. o., különösen a 22–24. ábra és a (22)–(24) képlet. A 150. o. harmadrendű szakaszán itt egyszerű arányos szabályozóval számoltunk.
- `Jelek_es_rendszerek.pdf`, 51., 54–55. és 174–175. o. Gerjesztés–válasz stabilitás, karakterisztikus gyökök és pólusok.
- `Relm_temakorok_2024_vizsga_tetelek.pdf`, 2. o., 7. témakör. `20260605_152913.jpg` és `20260605_152920.jpg`, a hurok rajza és a tartalékok. `Átírás_patrik_atirasa_az_en_rendszer_teteleim_alapjan.docx`, a szabályozási követelmények része. A fotó Bode-vázlatát a jegyzet alapján egészítettük ki.
- Örökölt segédletek, `6_2022.docx` (forrásmutatók), `6_SYSTEM-2022-6.pdf`, 1–5. o. és `ilide.info-szollosi-15-pr_c9eb30fb800722deb7d10629dd24b5bd.pdf`, 45–48. o. (a nulla bemeneti és a BIBO-stabilitás kapcsolata a 46., a gyökhelygörbe a 48. oldalon). A fázistartalék $\pi/6$ alsó határa a `6_SYSTEM-2022-6.pdf` 4. oldalán szerepel. A Hurwitz-próba és az egyszerűsített diagramleolvasás feltételeit fent külön jeleztük.
- [Illinois ECE 486 – Routh-tábla](https://courses.grainger.illinois.edu/ece486/sp2026/documentation/handbook/lec07.html), [University of Washington – Nyquist-kritérium és előjel](https://faculty.washington.edu/chx/teaching/fbintro/lec24-nyquist-criterion/), [MathWorks – több vágási frekvencia](https://www.mathworks.com/help/control/ref/dynamicsystem.margin.html).
