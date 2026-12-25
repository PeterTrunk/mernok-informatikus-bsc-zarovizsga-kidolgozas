# SYSTEM-2022-10 – Digitális szabályozás és PID-algoritmusok

> **Hivatalos tétel**
>
> Digitális szabályozások: a digitális PID-algoritmus származtatása. A folytonos és diszkrét idejű PID-algoritmus összehasonlítása. A pozíció- és sebességalgoritmus jellemzői. A diszkrét idejű szabályozót tartalmazó szabályozási kör hatásvázlata, a tartószerv fogalma, működésének értelmezése.

## 1. Mi történik két számítás között?

A fűtés szabályozója másodpercenként egyszer olvassa ki a hőmérőt. Most 46%-os szelepnyitást számolt ki. A következő mérésig a szelep vezérlése ezt a parancsot kapja, miközben a helyiség hőmérséklete tovább változik. A számítógép ütemenként számol, a fizikai folyamat közben folyamatosan zajlik.

**Közvetlen digitális szabályozásnál** (DDC) a számítógép a mért jel és az alapjel alapján kiszámítja, majd kiadja a beavatkozáshoz szükséges parancsot. A visszacsatolás miatt a következő mérésben már az előző beavatkozás hatása is megjelenhet.

### A szabályozási kör hatásvázlata

```text
r[k] ─► (+) ─► e[k] ─► [PID] ─► u[k] ─► [D/A + tartó]
         −                                    │
         ▲                                    ▼ u_h(t)
         │                              [beavatkozó]
         │                                    │
         │                                    ▼
         │                               [szakasz]
         │                                    │
         └── y_m[k] ◄── [A/D] ◄── [mérés] ◄── y(t)
```

1. **Mérés.** Az érzékelő a szabályozott jellemzőt méri. Az analóg szűrés után az A/D átalakító mintát vesz, kvantál és kódol. A számítógép a mért $y_m[k]$ értéket kapja.
2. **Összehasonlítás.** A negatív visszacsatolás miatt $e[k]=r[k]-y_m[k]$. A példában az alapjel már digitális. Analóg alapjelhez is kell átalakítás.
3. **Számítás.** A PID a hibából és a tárolt előzményekből meghatározza az $u[k]$ parancsot. Az ütemezést az órajel adja, a mintaköz $T_s$.
4. **Beavatkozás.** A D/A átalakító és a tartószerv időben folytonosan rendelkezésre álló jelet ad. A beavatkozó a szakaszra hat, a kimenetet újra megmérjük.

> **Rajzoláskor** a szögletes zárójeles jelek mintasorozatok. A kerek zárójeles jelek folytonos idejűek. A tartó kimenete lépcsős lehet, ettől még két frissítés között is van értéke.

## 2. A tartószerv szerepe és működése

A **tartószerv** a mintákból a következő frissítésig érvényes jelet állít elő. A **nulladrendű tartó** (Zero-Order Hold, ZOH) az utolsó kiadott minta értékét változatlanul tartja. Az elnevezés oka, hogy minden intervallumban nulladfokú polinomot, vagyis állandót használ.

Az egyszerű modellben elhanyagoljuk a számítás és az átalakítás idejét. Ha $t_k=kT_s$, akkor

$$
u_h(t)=u[k],\qquad kT_s\leq t<(k+1)T_s.
$$

Ha a parancsok 1 s-onként 46%, 45%, majd 43%, akkor $t=1{,}7$ s-nál a tartó még 45%-ot ad. Pontosan $t=2$ s-nál már 43%-ra vált. A tartott jel a szelepnek szóló parancs. A tényleges szelepállás a saját dinamikája miatt később érheti el ezt az értéket.

### Hogyan lesz ebből átviteli függvény?

A [SYSTEM 9](../SYSTEM-09/SYSTEM-2022-9_Mintavetelezes_Shannon_tetel_es_z_transzformacio.md) tétel egységnyi területű impulzusokkal dolgozó modelljét használjuk. Ha egyetlen egységnyi minta érkezik, és az utána következő minták nullák, a tartó egy $T_s$ széles, egységnyi magasságú téglalapot ad.

1. Az $\varepsilon(t)$ egységugrás a nulladik pillanatban bekapcsolja a jelet.
2. A $T_s$-sel eltolt egységugrás kivonása a következő mintavételkor kikapcsolja.
3. Az időeltolás a Laplace-tartományban $e^{-sT_s}$ szorzót ad.

$$
h_0(t)=\varepsilon(t)-\varepsilon(t-T_s),\qquad
G_{\mathrm{ZOH}}(s)=\frac{1-e^{-sT_s}}{s}.
$$

Minden minta egy ilyen téglalapot indít, a saját értékével megszorozva. Ezek egymás mellé kerülnek. Ha minden minta 1, az eredmény végig 1 marad.

**Kapcsolat a [SYSTEM 9](../SYSTEM-09/SYSTEM-2022-9_Mintavetelezes_Shannon_tetel_es_z_transzformacio.md) tétellel.** A tankönyv $\tau$ területű mintavevő impulzusaihoz a tartó képletében még $1/\tau$ szorzó tartozik. A két skálázás kiegyenlíti egymást. A ZOH az utolsó parancsot tartja, a sinc-interpoláció célja az eredeti sávkorlátozott jel pontos helyreállítása.

## 3. A folytonos PID átalakítása mintánkénti számítássá

A [SYSTEM 8](../SYSTEM-08/SYSTEM-2022-8_P_PI_PD_PID_es_a_szabalyozo_hangolasa.md) tételből ismert ideális PID-et használjuk. Legyen $u_b$ az állandó alapbeállítás, például a munkaponthoz tartozó 40%-os szelepnyitás. Ha a jeleket a munkaponttól vett eltérésként adjuk meg, akkor $u_b=0$.

$$
u(t)=u_b+K_P\left(e(t)+\frac{1}{T_I}\int_0^t e(\xi)\,d\xi
+T_D\frac{de(t)}{dt}\right).
$$

$K_P$ az arányos erősítés, $T_I$ az integrálási idő, $T_D$ a deriválási idő. A $T_s$ mintavételi idővel együtt az időket azonos egységben mérjük. A hibaminta $e[k]=e(kT_s)$.

### P – a pillanatnyi érték

Az arányos részhez elég a friss minta. A mintavételi időpontban $P[k]=K_Pe[k]$. A számításhoz nincs szükség korábbi hibára.

### I – terület téglalapokból

Az integrál a hibagörbe alatti előjeles terület. A $k$-adik méréshez érve az utolsó befejezett intervallum a $(k-1)T_s$ és $kT_s$ közötti szakasz. A **bal oldali téglalapszabálynál** a magassága az intervallum elején mért $e[k-1]$, szélessége $T_s$.

$$
\int_0^{kT_s}e(\xi)\,d\xi\approx T_s\sum_{i=0}^{k-1}e[i],
\qquad I[k]=I[k-1]+K_P\frac{T_s}{T_I}e[k-1].
$$

Az $I[k]$ már a beavatkozójelhez hozzáadandó, erősítéssel súlyozott mennyiség. A korábbi téglalapok összegét eltároljuk, ezért minden lépésben csak egy új területet kell hozzáadni.

### D – meredekség két mérésből

A deriváltat a jelenlegi és az előző minta különbségével, a mintaközre vetítve közelítjük. A hátrafelé vett differencia azért használható azonnal, mert mindkét adat rendelkezésre áll.

$$
D[k]=K_P\frac{T_D}{T_s}\bigl(e[k]-e[k-1]\bigr).
$$

> **Miért szorzunk az egyiknél, és osztunk a másiknál?** A terület magasság szorozva idővel. A meredekség változás osztva az eltelt idővel. Ugyanaz az 1 °C-os változás fél másodperc alatt kétszer akkora meredekséget jelent, mint egy másodperc alatt.

## 4. Pozícióalgoritmus – mekkora legyen az új parancs?

A **pozíció- vagy helyzetalgoritmus** a beavatkozójel teljes kívánt értékét adja meg. Ha a szelep eddig 40%-on állt, és az eredmény 46%, akkor a kiadott parancs 46%. A név a szelep helyzetéből ered, de a kimenet lehet például egy fűtőtest előírt teljesítménye is.

### Az egyenlet felírása

Vezessük be a két dimenzió nélküli arányt, hogy átláthatóbb legyen a levezetés.

$$
a=\frac{T_s}{T_I},\qquad b=\frac{T_D}{T_s}.
$$

A 3. rész három hozzájárulását összeadva, nulla kezdeti hibaintegrállal

$$
u[k]=u_b+K_P\left(e[k]+a\sum_{i=0}^{k-1}e[i]
+b\bigl(e[k]-e[k-1]\bigr)\right).
$$

A $k=0$ időpontig még nem telt el teljes mintaköz, ezért ekkor az összeg üres, értéke nulla. Az első D-taghoz az előző hibát külön meg kell adni. Ha a hiba ténylegesen nulláról ugrik, választható $e[-1]=0$. Ha egy már működő kört indítunk újra, ettől eltérő inicializálás lehet indokolt.

### Mit tárol a program?

Állandó paramétereknél elegendő az eddig felhalmozott I-rész és az előző hibaminta. A következő egyszerű változatban a tárolt I-rész a ciklus elején már $I[k]$. A friss hibát a következő kimenethez számítjuk be.

```text
Indulás: I = 0, elozo_hiba = 0

Minden mintavételkor:
    hiba = alapjel - mert_ertek
    P = Kp * hiba
    D = Kp * b * (hiba - elozo_hiba)
    parancs = alapbeallitas + P + I + D
    kiad(parancs)
    I = I + Kp * a * hiba
    elozo_hiba = hiba
```

**Miért számít a sorrend?** Ha az I-rész frissítését a parancs kiszámítása elé tesszük, a mostani hibát már a mostani kimenetben figyelembe vesszük. Ez másik integrálközelítés. A 7. részben összehasonlítjuk a két változatot.

> A példa a képlet végrehajtási sorrendjét mutatja. A fizikai korlátokat, az integrátor védelmét és a mérési zajt a 8. rész tárgyalja.

## 5. Sebességalgoritmus – mennyivel változzon a parancs?

A **sebesség- vagy növekményes algoritmus** az előző értékhez képest szükséges előjeles változást adja. A 40%-ról 46%-ra állításhoz a növekmény +6 százalékpont. A szakirodalmi elnevezés ellenére $\Delta u[k]$ egy ütem változása. Az időegységre jutó átlagos változás $\Delta u[k]/T_s$ lenne.

### Vond ki az előző pozícióegyenletet a mostaniból

Legyen $\Delta u[k]=u[k]-u[k-1]$. A $k$ és $k-1$ időpontokra azonos erősítéseket és állandó $u_b$ alapbeállítást használunk. Az alapbeállítás kiesik.

| Ág | Mi marad a zárójelben a kivonás után? |
|---|---|
| P | $e[k]-e[k-1]$ |
| I | A két összeg közös tagjai kiesnek, csak $a\,e[k-1]$ marad. |
| D | $b\bigl((e[k]-e[k-1])-(e[k-1]-e[k-2])\bigr)$ |

A D-részben az előző hiba kétszer szerepel negatív előjellel. Ezért jelenik meg a **második különbség**. Az ágak összegéből

$$
\Delta u[k]=K_P\bigl(e[k]-e[k-1]+a\,e[k-1]
+b(e[k]-2e[k-1]+e[k-2])\bigr).
$$

Egyforma indexű hibákat összegyűjtve három állandó szorzót kapunk. Ezeket a programnak elég a paraméterek változásakor újraszámolnia.

$$
\Delta u[k]=q_0e[k]+q_1e[k-1]+q_2e[k-2],
$$

$$
q_0=K_P(1+b),\qquad q_1=K_P(-1+a-2b),\qquad q_2=K_Pb.
$$

### Ki adja össze a növekményeket?

- **Növekményt fogadó eszköznél** a vezérlő $\Delta u[k]$-t küld. A beavatkozó vagy a meghajtó végzi az összegzést, például az előírt számú lépést végrehajtó hajtás.
- **Abszolút parancsot fogadó eszköznél** a program számolja ki az $u[k]=u[k-1]+\Delta u[k]$ értéket, és ezt küldi ki. Így rekurzív számítással is megvalósítható a pozícióalgoritmus.

### A két algoritmus jellemzői

A táblázat a tankönyv két tipikus beavatkozóját hasonlítja össze. Kieséskor a hajtás kialakítása dönti el, mi történik a szeleppel. A PID képletéből ez nem következik.

| Szempont | Pozícióalgoritmus | Sebességalgoritmus |
|---|---|---|
| Kimenet | A beavatkozó teljes kívánt állása, $u[k]$ | Előjeles változás, $\Delta u[k]$ |
| Ki összegez? | A program, az I-rész állapotként tárolódik | A beavatkozó szerv, például egy léptetőmotoros hajtás |
| Végállás | A parancs kiadás előtt programmal korlátozható, így elkerülhető a felütközés | Visszamérés nélkül a program nem ismeri a tényleges állást, a beavatkozó a végállásnál felütközhet. Ezért az állást gyakran külön távadó méri vissza. |
| Ha a számítógép kiesik | Ha megszűnik a parancs, a beavatkozó végállásba kerülhet | Az inkremens beavatkozó megtartja az utoljára beállított állást |

> **Ellenőrzés állandó hibával.** Ha három egymást követő hibaminta azonos, a P- és a D-rész változása nulla. A parancs ettől még ütemenként $K_Pa\,e$ értékkel nő vagy csökken az integrátor miatt. A képletben is $q_0+q_1+q_2=K_Pa$.

## 6. Végigszámolt példa – két algoritmus, ugyanaz a szelep

A szelep kezdeti parancsa $u[-1]=u_b=40\%$. A hibát °C-ban, a parancs változását százalékpontban mérjük. A hibasorozatot előre megadjuk, hogy a két algoritmus azonos bemenetet kapjon. Az előzmények $e[-2]=e[-1]=0$, az integrátor kezdetben nulla.

$$
K_P=2,\qquad T_s=1\ \mathrm{s},\qquad T_I=4\ \mathrm{s},\qquad T_D=0{,}5\ \mathrm{s}.
$$

Ebből $a=1/4$, $b=1/2$. A növekményes képlet szorzói $q_0=3$, $q_1=-3{,}5$, $q_2=1$.

### Az első két ütem

**Az első méréskor** $e[0]=2$. A P-rész 4, az I-rész még 0, a D-rész $2\cdot0{,}5\cdot(2-0)=2$. A pozícióalgoritmus $40+4+0+2=46$%-ot kér. A növekményes algoritmus $\Delta u[0]=3\cdot2=6$ százalékpontot kér. A két eredmény egyezik.

**Egy másodperccel később** $e[1]=2$. A P-rész továbbra is 4. Az I-rész $2\cdot0{,}25\cdot2=1$-gyel nőtt. A D-rész nulla, mert a hiba nem változott. Így $u[1]=40+4+1=45$%. A másik képlettel $\Delta u[1]=3\cdot2-3{,}5\cdot2=-1$, tehát $46-1=45$%.

### Táblázat az ellenőrzéshez

| $k$ | $e[k]$ | P | I | D | $u[k]$ (%) | $\Delta u[k]$ (százalékpont) |
|---|---|---|---|---|---|---|
| 0 | 2 | 4 | 0 | 2 | 46 | +6 |
| 1 | 2 | 4 | 1 | 0 | 45 | −1 |
| 2 | 1 | 2 | 2 | −1 | 43 | −2 |
| 3 | 0 | 0 | 2,5 | −1 | 41,5 | −1,5 |
| 4 | 0 | 0 | 2,5 | 0 | 42,5 | +1 |
| 5 | −1 | −2 | 2,5 | −1 | 39,5 | −3 |

**Miért nő a parancs a 4. ütemben, ha a hiba végig nulla volt az utolsó két méréskor?** A 3. ütemben a hiba még csökkent az előző mintához képest. A D-ág ezért 1 százalékponttal visszafogta a beavatkozást. A 4. ütemben ez a fékező hatás megszűnik. Az integrátor továbbra is 2,5 százalékpontot tart.

## 7. A digitális PID impulzusátviteli függvénye

A SYSTEM 9 szerint a $z^{-1}$ szorzó egy mintányi késleltetést jelent. Most a munkaponttól vett eltéréseket vizsgáljuk nulla kezdeti állapottal. A növekményes képlet bal oldalán $u[k]-u[k-1]$ áll, aminek a képe $(1-z^{-1})U(z)$.

$$
(1-z^{-1})U(z)=(q_0+q_1z^{-1}+q_2z^{-2})E(z).
$$

Az abszolút kimenethez tartozó impulzusátviteli függvény az $U(z)$ és az $E(z)$ hányadosa. Ha csak a növekményt kérjük kimenetként, a számláló önmagában adja a hibáról a növekményre vezető átvitelt.

$$
C(z)=\frac{U(z)}{E(z)}
=\frac{q_0+q_1z^{-1}+q_2z^{-2}}{1-z^{-1}}.
$$

### Miért szerepel néha más számláló az integrátornál?

A levezetésben az utolsó befejezett intervallum elején mért hibával számoltunk. Ekkor $I[k]-I[k-1]=K_Pa\,e[k-1]$. A z-transzformáció után $(1-z^{-1})I(z)=K_Pa z^{-1}E(z)$. A teljes szabályozó így is felírható.

$$
C(z)=K_P\left(1+a\frac{z^{-1}}{1-z^{-1}}+b(1-z^{-1})\right).
$$

A közös nevezőre hozás visszaadja az 5. rész három együtthatóját. Ha az intervallum **végén** mért hibát használjuk, az integrátor frissítéséből eltűnik az együtemes késleltetés.

| Integrálközelítés | $I[k]-I[k-1]$ | $I(z)/E(z)$ |
|---|---|---|
| Bal végpont, előre Euler | $K_Pa\,e[k-1]$ | $K_Pa/(z-1)$ |
| Jobb végpont, hátra Euler | $K_Pa\,e[k]$ | $K_Pa z/(z-1)$ |

**Mit változtat ez a számolásban?** Jobb végponttal a növekmény I-része $K_Pa\,e[k]$. Ekkor $q_0=K_P(1+a+b)$, $q_1=K_P(-1-2b)$, $q_2=K_Pb$. A példában ezek rendre 3,5, −4 és 1. Az első parancs ekkor már 47%, mert az I-ág az 2 °C-os hibát azonnal beszámítja a kimenetbe.

> **Vizsgán** először mondd ki, melyik hibamintával közelíted a területet. Utána ugyanazt az indexet használd a pozícióképletben, a növekményben és az impulzusátviteli függvényben. Az egyetemi jegyzet mindkét változatot bemutatja.

## 8. Folytonos és digitális PID összehasonlítása

| Szempont | Folytonos idejű PID | Digitális PID |
|---|---|---|
| Idő | Minden $t$ időpontban értelmezett. | A számítás a $kT_s$ időpontokhoz kötött. |
| Arányos hatás | $K_Pe(t)$ | $K_Pe[k]$ |
| Integráló hatás | A hiba időintegráljával arányos. | Súlyozott összeg, a program állapotot tárol. |
| Deriváló hatás | A hiba pillanatnyi deriváltjával arányos. | Két hibaminta különbségét osztjuk $T_s$-sel. |
| Kimenet | A szabályozó folyamatosan képezi. | Új számérték ütemenként. A kimeneti tartó biztosít jelet két frissítés között. |
| Modell | Differenciál- és integrálegyenlet, $C(s)$ | Differenciaegyenlet, $C(z)$ |
| Gyakorlati korlátok | Zaj, telítés, az analóg elemek pontatlansága. | Zaj és telítés mellett kvantálás, véges számábrázolás, számítási és időzítési késés. |

### Miért számít a mintavételi idő?

**Túl ritka mintavételnél** a rendszer a két mérés között sokat változhat. Az új parancs későn érkezik, a tartás és a számítás késése csökkentheti a fázistartalékot. A SYSTEM 9 mintavételi tétele a jel visszaállíthatóságáról szól. A zárt kör stabilitását ettől még külön vizsgálni kell.

**Rövidebb mintaköznél** a folytonos közelítés finomabb lehet, de adott idő alatt több számítást kell elvégezni. Ha $T_s$ feleződik, az $a=T_s/T_I$ szorzó feleződik, a $b=T_D/T_s$ duplázódik. Állandó hiba esetén kétszer annyi feleakkora téglalapot adunk össze. Egy azonos méretű mérési ugrás viszont kétszer akkora D-jelet okoz.

**Hangolás.** A folytonos szabályozókra kidolgozott beállítási módszerek, például a Ziegler–Nichols-táblázatok, akkor használhatók a digitális PID-re is, ha a mintaköz a szakasz jellemző időállandóihoz képest kicsi. Gyors számítógép egy mintaközben több szabályozási kört is kiszolgálhat.

### Három gyakorlati kérdés

- **Zaj és alapjelugrás.** A differenciálás felerősítheti a zajt. A D-ágat szűrhetjük. A mért jel negatív változását használva elkerülhető az alapjelugrás közvetlen deriválási lökése.
- **Telítés.** A szelepet nem nyithatjuk 100% fölé. Ha a hiba tovább hajtaná a korlátba, az integrálást feltételesen leállíthatjuk. A növekményes alak önmagában nem biztosít védelmet.
- **Elveszett parancs.** Egy kihagyott növekmény után a tényleges állás eltérhet a számítottól. Helyzet-visszajelzéssel ez ellenőrizhető. Abszolút parancsnál a következő érvényes érték újra megadja a teljes célhelyzetet.

## 9. Szóbeli felelet és önellenőrzés

### Hogyan építsd fel a feleletet?

1. **Lerajzolom a kört.** A mért jelet mintavételezzük, a számítógép kiszámolja a hibát és a parancsot. A D/A átalakító és a nulladrendű tartó a következő frissítésig érvényes jelet ad a folytonos szakasz felé.
2. **Felírom a folytonos PID-et.** A mintavételi időpontban a P-rész közvetlenül számolható. Az integrált téglalapok összegével, a deriváltat két minta különbségi hányadosával közelítem.
3. **Megkülönböztetem a két kimenetet.** A pozícióalgoritmus a teljes $u[k]$ értéket adja. Két egymást követő pozícióegyenlet kivonásából kapom a $\Delta u[k]$ növekményt. Elmondom, ki végzi az összegzést.
4. **Értelmezem a megvalósítást.** Megmutatom, mit változtat a mintaköz, és hogyan hat a késés, a mérési zaj, valamint a beavatkozó korlátja.

### Takard le a jobb oszlopot

| Kérdés | Rövid válasz |
|---|---|
| Miért nem kell a teljes hibasorozatot tárolni? | Az I-rész eddigi összegéhez elég egy új téglalapot adni. |
| Miért kell a növekményhez három hibaminta? | Az előző és az aktuális első különbség kivonásából második különbség lesz. |
| Ha $\Delta u[k]=0$, zár a szelep? | Változatlan marad az előírt állás. A nulla növekmény bármelyik helyzetben előfordulhat. |
| Ha a kimenet 40%-ról 46%-ra nő, mit küldünk? | Abszolút parancsként 46%-ot, növekményként +6 százalékpontot. |
| Mi a tartó és az integrátor közötti különbség? | A tartó az utolsó parancsot őrzi. Az integrátor a hibából számított területeket halmozza. |
| Honnan lehet felismerni a bal végpontot? | Az I-ág frissítésében $e[k-1]$, az átvitelében $K_Pa/(z-1)$ szerepel. |

### Források és tájékozódási pontok

- [Hivatalos tételsor](../../README.md#system), `system-2022-hu-221024020746.pdf`, SYSTEM-2022-10. Az alábbi lapszámok a PDF-néző szerinti oldalak.
- Jancskárné Anweiler Ildikó, `szg_folyamatir_jancskarne_2017.PDF`, 135–136. o., 88–89. ábra (a két algoritmus jellemzői a 136. oldalon), 140–145. o., különösen a kétféle téglalap-közelítés a 141. oldalon, a folytonos hangolási módszerek alkalmazhatósága a 145. oldalon.
- Kuczmann Miklós, `Jelek_es_rendszerek.pdf`, 260–263. és 296–298. o., (10.13)–(10.16). `REjegyzet_csak_saját_használatra.pdf`, 73–74. és 109–110. o., PID és telítés.
- `Rendszerelmélet vizsga.docx`, 8. témakör, valamint `Átírás_patrik_atirasa_az_en_rendszer_teteleim_alapjan.docx`, a folytonos PID tagjai. `10_2022.docx`, `10_SYSTEM-2022-10.pdf`, 1–5. o. és `ilide.info-szollosi-15-pr_c9eb30fb800722deb7d10629dd24b5bd.pdf`, 94–99. o.
- MathWorks, [diszkrét integrálási formulák](https://www.mathworks.com/help/control/ref/pid.html) és [nulladrendű tartás](https://www.mathworks.com/help/control/ug/continuous-discrete-conversion-methods.html). A szelepes számpélda saját szemléltetés.
