# SYSTEM-2022-7 – Egyhurkos szabályozás, típusszám és a PID tagjai

> **Hivatalos tétel**
>
> Folytonos idejű rendszerek szabályozása: az egyhurkos szabályozási kör elemei, eredő átviteli függvényeinek meghatározása. Szabályozások típusszám szerinti csoportosítása. Az arányos, integráló és deriváló tag szerepe a szabályozóban.

## 1. Mitől maradhat hidegebb a szoba a beállított értéknél?

A termosztáton 22 °C-ot állítunk be, a hőmérő 20 °C-ot mutat. A szabályozó a 2 °C eltérés miatt fűteni kezd. Ahogy melegszik a szoba, csökken az eltérés. **Ha pontosan 22 °C van, miből tudja a szabályozó, hogy továbbra is fűteni kell a hőveszteség miatt?** A válaszhoz először nézzük meg, milyen jeleket használ.

A **szabályozás** zárt hatásláncú irányítás. A mért értéket összehasonlítjuk az előírttal, és az eltérés alapján avatkozunk be. Egyhurkos esetben egy visszacsatolási út zárja a kört. Folytonos időben a modell jelei minden időpillanatban értelmezettek.

```text
r ──► (+) ── e ──► [ C ] ── u ──► [ P ] ──► (+) ──► y ──┐
       −                                     ▲          │
       ▲                                     d          │
       └────────────── y_m ◄────────────── (+) ◄────────┘
                                            ▲
                                            n
```

| Elem vagy jel | Szerepe | A fűtés példájában |
|---|---|---|
| Alapjel $r$ | Előírt érték | A beállított 22 °C |
| Összehasonlító | Képezi a hibát, $e=r-y_m$ | Most $22-20=2$ °C |
| Szabályozó $C$ | A hibából végrehajtójelet képez | A termosztát teljesítményigénye $u$ |
| Végrehajtó és beavatkozó szerv | A parancsot fizikai hatássá alakítja | A szelepmozgató nyitja a szelepet, nő a vízáram |
| Szabályozott szakasz | Bemenetére a szabályozott jellemző változásával válaszol | Radiátor és szoba, a kimenet $y$ a hőmérséklet |
| Érzékelő, visszacsatolás | Visszavezeti az ellenőrzőjelet | A hőmérő jele $y_m=y+n$ |

Az ábrán $P$ a beavatkozás és a szakasz együttes modellje. A **zavar** $d$ a tényleges kimenetet módosítja, a **mérési zaj** $n$ a mért értékhez adódik. A hideg levegő és egy pontatlan mérés ezért különböző úton hat.

**Első olvasáskor** rajzold le a kört, majd kövesd végig a 2. rész levezetését. A 4. rész táblázatát és az 5. rész három tagját a 7. rész számpéldájával együtt érdemes megtanulni.

## 2. Hogyan lesz a rajzból három átviteli függvény?

Lineáris, időinvariáns modellt vizsgálunk nulla kezdeti feltételekkel. A jelek Laplace-transzformáltjait nagybetűvel jelöljük, az $s$ argumentumot a levezetésben elhagyjuk. A mérés egységnyi erősítésű. A zajt itt $N_m(s)$ jelöli, hogy később $N$ maradhasson a típusszám.

### 1. Írd fel az összeadókat és a blokkokat

$$
Y_m=Y+N_m,\qquad E=R-Y_m,\qquad U=CE,\qquad Y=PU+D.
$$

Az **átviteli függvény** a kimenet és a bemenet Laplace-transzformáltjának hányadosa nulla kezdeti feltételek mellett. Soros tagoknál az átvitelek összeszorzódnak, mert $PU=P(CE)$. A felnyitott kör **hurokátviteli függvénye** így $G_0=CP$. A visszacsatolás mínuszjelét az összehasonlítónál vesszük figyelembe.

### 2. Helyettesíts be, majd gyűjtsd egy oldalra a kimenetet

$$
Y=PC(R-Y-N_m)+D=G_0R-G_0Y-G_0N_m+D.
$$

$$
(1+G_0)Y=G_0R+D-G_0N_m.
$$

A nevezőben azért lesz **plusz**, mert a jobb oldali $-G_0Y$ tagot átvisszük balra. Osztás után minden bemenet előtt megkapjuk a hozzá tartozó átvitelt.

$$
Y=\frac{G_0}{1+G_0}R+\frac{1}{1+G_0}D-\frac{G_0}{1+G_0}N_m.
$$

### 3. Egyszerre egy bemenetet hagyj meg

| Vizsgálat | A másik két bemenet nulla | Jelentés |
|---|---|---|
| Alapjelkövetés | $G_R=Y/R=G_0/(1+G_0)=T$ | Mennyit követ a kimenet az előírásból? |
| Kimeneti zavar | $G_D=Y/D=1/(1+G_0)=S$ | Mennyit enged át a kör a zavarból? |
| Mérési zaj | $G_N=Y/N_m=-G_0/(1+G_0)=-T$ | Felfelé téved a mérő, ezért a kör lefelé korrigál. |

$S$ az **érzékenységi függvény**, $T$ a **komplementer érzékenységi függvény**. Összegük $S+T=1$.

**Miért érzékenység?** Ha a szakasz modellje kicsit megváltozik, például elöregszik a szelep, a zárt kör relatív változása $S$-szerese a szakasz relatív változásának.

$$
\frac{dT/T}{dP/P}=\frac{dT}{dP}\cdot\frac{P}{T}=\frac{1}{1+CP}=S.
$$

Ahol a hurokerősítés nagy, ott $S$ kicsi, így a visszacsatolás mérsékli a kimeneti zavar és a szakasz kis paraméterváltozásainak hatását. A szelep ettől még öregszik, de ugyanaz az öregedés kisebb eltérést okoz a szabályozott értékben. Ez a nyílt hatásláncú vezérléssel szemben a szabályozás fő előnye. Az ára, hogy a késleltetések miatt a kör instabillá válhat.

Mivel $S+T=1$, tiszta alapjelkövetésnél

$$
\frac ER=\frac{R-Y}{R}=1-T=S,\qquad \frac UR=CS.
$$

> **Ellenőrzés.** Ha $G_0=0$, a kimenet nem követi az alapjelet, a kimenetre adott zavar teljesen átjut. Ha egy adott frekvencián a hurokerősítés abszolút értéke nagy, ott $T$ közel 1 és $S$ kicsi. Ekkor a mérési zaj is erősen megjelenhet a valódi kimeneten.

## 3. Mitől függ a szabályozás típusszáma?

A **maradó hiba** az előírt és a tényleges érték különbségének határértéke, ha létezik. Egységnyi, zajmentes visszacsatoláskor ez éppen a hibajel végértéke. A [SYSTEM 6](../SYSTEM-06/SYSTEM-2022-6_Stabilitasvizsgalat_Nyquist_Bode_es_tartalekok.md) tételben azt vizsgáltuk, lecsengenek-e a saját mozgások. Most feltesszük, hogy a zárt kör stabil, és azt kérdezzük, mennyire pontosan követi az alapjelet.

### A felnyitott kört vizsgáld

A szabályozás **típusszáma** az egyszerűsített $G_0(s)$ hurokátvitel origóbeli pólusainak száma, többszörösséggel számolva. Másképpen, hány hatásos integrátor marad a teljes hurokban. A jegyzet jelöléseivel a szokásos alak

$$
G_0(s)=\frac{k_0}{s^N}L(s),\qquad L(0)=1,\qquad
k_0=\lim_{s\to0}s^N G_0(s).
$$

- $N$ a típusszám. Minden megmaradó $1/s$ tényező egy integrálást jelent.
- $k_0$ a kiemelt integrátorok utáni véges, nem nulla együttható. Csak $N=0$ esetén azonos a véges $G_0(0)$ értékkel.
- $L(s)$ a többi, egységre normált tényező. A későbbi határértékben $L(0)=1$ miatt egyszerűsödik a számolás.

Más kidolgozásokban a típusszám jele $i$, a $k_0$ neve **körerősítés** vagy hurokerősítés, $L(s)$ pedig a tranziens viselkedést befolyásoló tényező, amely a következő táblázat véges maradó hibáiból az $L(0)=1$ normálás miatt kiesik.

| Hurokátvitel | Mit emelünk ki? | Típus és együttható |
|---|---|---|
| $6/[(s+2)(s+3)]$ | Nincs origóbeli pólus | $N=0$, $k_0=6/(2\cdot3)=1$ |
| $6/[s(s+2)]$ | Egy integrátor | $N=1$, $k_0=6/2=3$ |
| $(5s+4)/[s^2(s+1)]$ | Két integrátor | $N=2$, $k_0=4$ |

Az első két nevező másodfokú, mégis eltér a típusszám. Ugyanígy egy P-szabályozó integráló szakasszal adhat 1-es típust. Egy PID-szabályozó önmagában egy integrátort tartalmaz, ha az I-ág aktív. A D-ág nem ad hozzá még egyet.

**Tipikus párosítások.** Ha a szakaszban nincs elég integrátor a kívánt pontossághoz, a hiányzót a szabályozóba kell beépíteni.

| Szakasz | Szabályozó | Típusszám |
|---|---|---|
| Arányos, tárolós (PTn) | P vagy PD | 0 |
| Arányos, tárolós (PTn) | I, PI vagy PID | 1 |
| Integráló, tárolós (ITn) | P vagy PD | 1 |
| Integráló, tárolós (ITn) | PI vagy PID | 2 |

### Miért éppen az origó számít?

A végértéktétel a hosszú idő után megmaradó hibát az $s\to0$ viselkedéssel kapcsolja össze. Tiszta alapjelkövetésre $E=SR$, így

$$
e_\infty=\lim_{t\to\infty}e(t)=\lim_{s\to0}sE(s)
=\lim_{s\to0}\frac{sR(s)}{1+G_0(s)}.
$$

A véges végértékhez a racionális esetben ellenőrizd, hogy $sE(s)$ minden pólusa a nyílt bal félsíkon van-e. Stabil körben is nőhet korlátlanul a hiba, ha az alapjel túl gyorsan nő. Egyszerűsítéskor a rejtett instabil belső mozgást is külön ki kell zárni.

## 4. A maradó hibák táblázata emlékezetből

Képzelj el egy pozíciószabályozást. Az előírt helyzet először egy pont, majd egy állandó sebességgel távolodó célpont, végül egy egyenletesen gyorsuló célpont. Mindhárom esetben a **helyzetet** kell követni. A sebességugrás ezért a helyzet grafikonján egyenes, a gyorsulásugrás parabola.

| Egységnyi alapjel | $r(t)$ ha $t\geq0$ | $R(s)$ |
|---|---|---|
| Ugrás | $1$ | $1/s$ |
| Sebességugrás, rámpa | $t$ | $1/s^2$ |
| Gyorsulásugrás | $t^2/2$ | $1/s^3$ |

### Vezessük le egyetlen sorát

Legyen $N=1$. Ekkor $G_0=k_0L(s)/s$, vagyis $S=s/(s+k_0L(s))$. Az összetett törtet úgy egyszerűsítettük, hogy számlálóját és nevezőjét megszoroztuk $s$-sel.

1. **Ugrás.** $sE=s\cdot S\cdot(1/s)=S$. A számláló nullához, a nevező $k_0$-hoz tart, így a hiba eltűnik.
2. **Rámpa.** $sE=S/s=1/(s+k_0L(s))$. Most a plusz $1/s$ elfogyasztotta a számláló $s$ tényezőjét. A maradó hiba $1/k_0$. A kimenet idővel ugyanolyan meredeken nő, de állandó távolsággal lemarad.
3. **Parabola.** $sE=S/s^2=1/[s(s+k_0L(s))]$. Marad egy origóbeli pólus az $sE$-ben, így a véges végérték tétele itt nem alkalmazható. Az $E$ vezető tagja $1/(k_0s^2)$, vagyis a hiba idővel közel lineárisan nő.

### Eredmény stabil, egységnyi negatív visszacsatolásra

Csak az alapjel hat, a modell lineáris, $k_0$ pozitív. A $\infty$ jel korlátlanul növekvő hibanagyságot jelöl.

| Típusszám | Ugrás | Rámpa | Parabola |
|---|---|---|---|
| $N=0$ | $1/(1+k_0)$ | $\infty$ | $\infty$ |
| $N=1$ | $0$ | $1/k_0$ | $\infty$ |
| $N=2$ | $0$ | $0$ | $1/k_0$ |
| $N\geq3$ | $0$ | $0$ | $0$ |

**Miért más a bal felső mező?** Ugrásnál $sR=1$, és 0-s típusnál $G_0(0)=k_0$ véges. Emiatt az $1+G_0$ nevezőben az 1 is megmarad.

> **Felidézéshez.** Az alapjel fokszáma rendre 0, 1, 2. Ha a típusszám ennél nagyobb, a hiba eltűnik. Egyenlőségkor véges eltérés marad, kisebb típusszámnál a hiba korlátlanul nő.

## 5. Mit tesz hozzá a P, az I és a D?

Ugyanazt a hibát három párhuzamos ág dolgozza fel, majd a kimeneteiket összeadjuk. Nulla kezdeti integrátorállapottal az ideális PID-szabályozó időegyenlete

$$
u(t)=K_P e(t)+K_I\int_0^t e(\tau)\,d\tau+K_D\frac{de(t)}{dt}.
$$

### P – mekkora az eltérés most?

Az arányos tag azonnal reagál. Kétszer akkora hibára kétszer akkora jelet ad. Ha a hiba nulla, a P-ág hozzájárulása is nulla.

**A kézirat drónpéldája.** Tegyük fel, hogy a magasság tartásához 100 egységnyi parancs kell, és nincs külön alapbeállítás. Az $u=K_Pe$ összefüggésből $e=100/K_P$. Ha $K_P$ rendre 2, 5 és 50, akkor 50, 20 és 2 egységnyi hiba kell ugyanahhoz a parancshoz. Ez az arányosságot szemlélteti. A tényleges repülés stabilitását ebből még nem ismerjük.

### I – mennyi eltérés gyűlt össze eddig?

Az integráló tag a hibagörbe előjeles területével arányos. Állandó pozitív hiba mellett a kimenete egyenletesen nő, negatívnál csökken. **Ha a hiba nullára csökken, az integrátor kimenete az addig elért értéken marad.** Ez adhatja a szoba hőveszteségének pótlásához szükséges fűtést pontosan 22 °C-on is.

### D – milyen gyorsan változik a hiba?

A deriváló tag a meredekségre reagál. Ha a szoba még hideg, de gyorsan melegszik, a hiba pozitív és csökken. Pozitív $K_D$ mellett a D-tag negatív, tehát már a cél elérése előtt mérsékli a fűtést. Ez csökkentheti a túllendülést. Állandó hibára a D-tag kimenete nulla.

### Ugyanez a Laplace-tartományban

Nulla kezdeti feltételekkel az integrálás $1/s$-sel, a deriválás $s$-sel való szorzás. A három ág átviteli függvényének összege adja a szabályozó átviteli függvényét.

$$
C(s)=\frac{U(s)}{E(s)}=K_P+\frac{K_I}{s}+K_Ds,\qquad
U(s)=C(s)E(s).
$$

A hányados azt írja le, hogyan dolgozza fel a szabályozó a hibát. Ha még megszorzod $E(s)$-sel, már a konkrét végrehajtójelet kapod. A szakasz $P(s)$ jelét se keverd össze az arányos ág $K_P$ erősítésével.

**Gyors próba.** Ha két másodpercig $e=3$ állandó, $K_P=2$ és $K_I=1$, akkor közvetlenül a két másodperc letelte előtt a P-ág 6-ot, az I-ág $1\cdot3\cdot2=6$-ot, a D-ág 0-t ad. Az összeg 12. A belépés pillanatát külön kell kezelni, mert ott a hiba ugrik.

## 6. Melyik tagra van szükség?

A gyakorlatban gyakran kiemelik a közös arányos erősítést. Azonos hatványok együtthatóit összehasonlítva az ideális alakok között így válthatunk át.

$$
C(s)=K_P\left(1+\frac{1}{T_I s}+T_D s\right),\qquad
K_I=\frac{K_P}{T_I},\quad K_D=K_PT_D.
$$

Rögzített $K_P$ mellett kisebb $T_I$ erősebb integrálást ad. Állandó hibánál $T_I$ idő alatt az I-ág éppen annyival változik, amennyi a P-ág jele. Nagyobb $T_D$ ugyanakkora meredekségre nagyobb D-jelet eredményez.

| Szabályozó | Ideális $C(s)$ | Mikor hasznos, mire figyelj? |
|---|---|---|
| P | $K_P$ | Egyszerű, azonnali korrekció. Nagyobb erősítés csökkentheti a hibát, de ronthatja a stabilitási tartalékot. |
| PI | $K_P+K_I/s$ | Állandó célérték pontos tartásához. Az I-ág növelheti a túllendülést. |
| PD | $K_P+K_Ds$ | Gyors változások csillapítására. A típusszámot nem emeli, a mérési zajra érzékeny. |
| PID | $K_P+K_I/s+K_Ds$ | Ha a tartós pontosság mellett a tranziens alakját is javítani kell. A hangolást a szakaszhoz kell igazítani. |

### Mi történik, ha a szelep már teljesen nyitva van?

A szabályozó 120%-ot kér, a szelep legfeljebb 100%-ig nyitható. Ez a **telítés**. Ha még mindig hideg van, az integrátor tovább gyűjti a pozitív hibát. Mire elérjük a célértéket, a felgyűlt jel még mindig túl nagy lehet. A szelep csak akkor kezd zárni, amikor a negatív hiba eléggé lecsökkentette az integrátor jelét. Ezt a felhalmozódást nevezik **windupnak**.

Egy lehetséges védelem a feltételes integrálás. Amíg a beavatkozó telítésben van, és a hiba tovább hajtaná a telítésbe, megállítjuk az integrálást. A korlát felől visszavezető irányban engedjük működni.

### Miért szűrik a D-tagot?

Az ideális deriváló erősítése $K_D\omega$, tehát a gyors mérési ingadozásokat is felerősíti. Gyakorlati közelítésként használható a $K_Ds/(1+T_f s)$ tag, ahol $T_f>0$. Nagy frekvencián az erősítés $K_D/T_f$ értékhez tart. Az alapjel ugrása ideális deriváláskor impulzust okozna. Ezt az alapjelből származó lökést elkerülhetjük, ha a D-ágban csak a mért jel változását vesszük figyelembe, negatív előjellel.

> A részletes idő- és frekvenciamenetek, valamint a hangolási módszerek a [SYSTEM 8](../SYSTEM-08/SYSTEM-2022-8_P_PI_PD_PID_es_a_szabalyozo_hangolasa.md) tételhez tartoznak. Itt tudd indokolni, melyik tag miért változtatja meg a viselkedést.

## 7. Végigszámolt példa – ugyanaz a szakasz P és PI mellett

Legyen $P(s)=1/(s+1)$, a visszacsatolás egységnyi. Egységugrást adunk a bemenetre. A kimenet kezdetben nulla, zavar és zaj nincs. A két szabályozó arányos erősítése azonos.

### P-szabályozó, $C(s)=3$

A hurokátvitel $G_0=3/(s+1)$, így $N=0$ és $k_0=3$. Behelyettesítve az alapjelátvitel és a hibaátvitel képletébe, majd a törtet $s+1$-gyel bővítve

$$
T=\frac{3}{s+4},\qquad S=\frac{s+1}{s+4}.
$$

A zárt kör pólusa $-4$, tehát stabil. Ugrásra $e_\infty=S(0)=1/4$, így $y_\infty=1-1/4=0{,}75$. A maradó hibából a P-ág éppen $3\cdot0{,}25=0{,}75$ jelet állít elő. Ha eltűnne a hiba, megszűnne ez a beavatkozás is.

### PI-szabályozó, $C(s)=3+4/s$

Közös nevezőre hozva $G_0=(3s+4)/[s(s+1)]$. Egy integrátor marad, ezért $N=1$ és $k_0=\lim_{s\to0}sG_0(s)=4$. A zárt kör nevezőjét az $s(s+1)+(3s+4)=s^2+4s+4=(s+2)^2$ összeg adja.

$$
T=\frac{3s+4}{(s+2)^2},\qquad S=\frac{s(s+1)}{(s+2)^2}.
$$

Mindkét pólus $-2$, a kör stabil. Ugrásra $e_\infty=S(0)=0$, tehát $y_\infty=1$. Rámpára viszont $e_\infty=\lim_{s\to0}S(s)/s=1/4$. Ugyanaz a szabályozó állandó célértéket pontosan tart, egyenletesen mozgó célpontot állandó lemaradással követ.

### Mit látnánk az időgrafikonon?

Ugrásra $Y=T/s$. A két időfüggvény $y_P(t)=0{,}75(1-e^{-4t})$ és $y_{PI}(t)=1+(t-1)e^{-2t}$. A PI-válasz 1 másodpercnél eléri a célt, kissé túllendül, majd visszatér. A P-válasz végig alatta marad.

| Idő másodpercben | 0 | 0,5 | 1 | 1,5 | 3 | Végérték |
|---|---|---|---|---|---|---|
| P | 0 | 0,648 | 0,736 | 0,748 | 0,750 | 0,750 |
| PI | 0 | 0,816 | 1,000 | 1,025 | 1,005 | 1,000 |

## 8. Mit változtat a zavar vagy a mérés helye?

**Kiegészítés a hatásvázlat értelmezéséhez.** Az eredő átvitelt mindig a kiválasztott két pont között határozzuk meg. Sorosan kapcsolt tagoknál szorzunk, azonos bemenetű párhuzamos ágaknál az összeadó előjelei szerint összeadunk vagy kivonunk. Visszacsatolásnál előbb írjuk fel a kör egyenletét.

### Ugyanaz a zavar más ponton belépve

Az első ábrán a $D$ zavar közvetlenül a kimenethez adódott. Ha a terhelés a szakasz **bemenetén** hat, akkor $Y=P(U+D_i)$, tehát maga a zavar is átmegy a szakaszon. Legyen $R=N_m=0$. Ekkor $U=-CY$, így

$$
Y=-PCY+PD_i,\qquad
\frac{Y}{D_i}=\frac{P}{1+CP}=PS.
$$

A kimeneti zavarra kapott $S$ mellé tehát megjelenik $P$. Ezért egy nyitott ablak hatásánál is előbb meg kell adni, hogy a modellt a hőáramnál vagy a hőmérsékletnél éri a zavar.

**Ellenpélda.** Legyen $P=1/s$ és $C=2$. A zárt kör pólusa $-2$, a típusa 1-es. Az egységugrás alapjelet pontosan követi, és az állandó kimeneti zavart is elnyomja, mert $S=s/(s+2)$. A bemeneti zavar átvitele viszont $PS=1/(s+2)$, ezért egységnyi állandó bemeneti zavartól a kimenet végértéke $1/2$ lesz nulla alapjel mellett.

### Ha a visszacsatoló ágban is van átviteli tag

Legyen a mérőtag $H(s)$, így zaj nélkül $E=R-HY$. Az előremenő út $CP$, a hurokátvitel $G_0=CPH$. A kimenet és a mérőjel alapjelátvitele különbözik.

$$
Y=CP(R-HY),\qquad
\frac{Y}{R}=\frac{CP}{1+CPH},\qquad
\frac{Y_m}{R}=\frac{CPH}{1+CPH}.
$$

Ha a mérő kétszeres értéket jelez, $H=2$, akkor a nulla hibajel azt jelenti, hogy $r=2y$. Az előírt jel és a valódi kimenet összehasonlításához közös skála kell. Ezért szerepel a 4. rész feltételei között az egységnyi visszacsatolás.

### Ha a hurokátvitelt polinomok hányadosaként adják meg

Egységnyi negatív visszacsatolásnál $G_0=B/A$ esetén $T=B/(A+B)$ és $S=A/(A+B)$. Innen látszik, miért az $A+B=0$ karakterisztikus egyenlet gyökeit vizsgáltuk a [SYSTEM 6](../SYSTEM-06/SYSTEM-2022-6_Stabilitasvizsgalat_Nyquist_Bode_es_tartalekok.md) tételben. A 7. rész PI-példájában $A=s(s+1)$ és $B=3s+4$, így a két gyök egyaránt $-2$.

> **Vizsgán rajzolás előtt** jelöld meg, melyik a tényleges kimenet, mit vonunk ki az alapjelből, és hol lép be a zavar. Ebből a számláló és az előjel is levezethető.

## 9. Szóbeli felelet és önellenőrzés

### Rövid feleletvázlat

1. **Lerajzolom a kört.** Az előírt és a mért érték eltérése hajtja a szabályozót. A végrehajtó és a beavatkozó szerv hat a szakaszra, az érzékelő visszavezeti a mért értéket.
2. **Felírom a jelek egyenleteit.** Egységnyi negatív visszacsatolásnál $G_0=CP$. A kimenetet tartalmazó tagokat összegyűjtve az alapjel, a kimeneti zavar és a mérési zaj átvitele rendre $T$, $S$ és $-T$. Megmutatom, hogy $S+T=1$.
3. **Megszámolom az integrátorokat.** A típusszámot a teljes hurok origóbeli pólusai adják. Stabil körben az $E=SR$ képletből az alapjel alakja és a típusszám alapján következtetek a maradó hibára.
4. **Megindoklom a tagválasztást.** A P a pillanatnyi hibára, az I annak időbeli összegére, a D a változás sebességére reagál. A fűtés példájában az integrátor nulla hiba mellett is fenn tudja tartani a szükséges teljesítményt.

### Takard le a jobb oszlopot

| Kérdés | Rövid válasz |
|---|---|
| Miért negatív a zajátvitel? | A mért jelhez hozzáadott zajt az összehasonlító kivonja. |
| Lehet P-szabályozóval nulla az ugráshiba? | Igen, például integráló szakasszal, ha a zárt kör stabil. |
| $G_0=6/[s(s+2)]$ esetén mennyi a rámpahiba? | A zárt kör nevezője $s^2+2s+6$ stabil. $N=1$, $k_0=3$, a hiba $1/3$. |
| Miért lehet gond a túl erős I-ággal? | Nőhet a túllendülés, telítésben felhalmozódhat a hibaintegrál. |
| Mit ad a D-ág állandó eltérésre? | Nullát, mert az eltérés meredeksége nulla. |

### Források és tájékozódási pontok

- [Hivatalos tételsor](../../README.md#system), `system-2022-hu-221024020746.pdf`, SYSTEM-2022-7. A lapszámok a PDF-néző szerinti oldalak.
- `REjegyzet_csak_saját_használatra.pdf`, 53–55. o., 21. ábra és (15)–(20) egyenlet, 89–97. o., különösen a 9.8. fejezet, továbbá 109., 118–122. és 131. o. A 7–8. rész számpéldái saját szemléltetések.
- `Relm_temakorok_2024_vizsga_tetelek.pdf`, 2. o., 7–8. témakör. Kéziratok a hurokhoz és a PID-hez, `20260605_152913.jpg`, `20260605_152920.jpg`, `20260605_151458.jpg`, `20260605_151505.jpg`, `20260605_151515.jpg`, `20260605_151522.jpg`.
- `Rendszerelmélet vizsga.docx`, 7–8. tétel, és `Átírás_patrik_atirasa_az_en_rendszer_teteleim_alapjan.docx`, PID és típusszám. A hibatáblázatot az egyetemi jegyzet 96. oldala alapján pontosítottuk.
- `7_2022.docx`, `7_SYSTEM-2022-7.pdf`, 1–5. o. (a visszacsatolás előnye és hátránya a 2., a tipikus szakasz–szabályozó párosítások és a jelölések a 3–4. oldalon) és `ilide.info-szollosi-15-pr_c9eb30fb800722deb7d10629dd24b5bd.pdf`, 50–59. o. Kiegészítés a típusszámhoz és a telítéshez az [Illinois ECE 486 előadása](https://courses.grainger.illinois.edu/ece486/sp2025/documentation/handbook/lec09.html).
