# SYSTEM-2022-3 – Fourier-sor, Fourier-integrál, Laplace-transzformáció (lényegkivonat)

> Fourier-sor, Fourier-integrál, a spektrum fogalma. A Fourier- és Laplace-transzformáció alkalmazhatósága, azonosságai. Inverz-transzformációk.

Jelölések: $\omega = 2\pi f$, $j^2 = -1$, $e^{j\theta}=\cos\theta+j\sin\theta$.

## 1. Fourier-sor

Egy **periodikus** jel ($x(t+T)=x(t)$, alapkörfrekvencia $\omega_0 = 2\pi/T$) – szakaszonként sima esetben – előáll egy állandó tag és a **harmonikusok** ($k\omega_0$) összegeként:

$$
x(t)=\bar x+\sum_{k=1}^{\infty}\left[a_k\cos(k\omega_0t)+b_k\sin(k\omega_0t)\right]
$$

$$
\bar x=\frac1T\int_0^T x(t)\,dt,\qquad
a_k=\frac2T\int_0^T x(t)\cos(k\omega_0t)\,dt,\qquad
b_k=\frac2T\int_0^T x(t)\sin(k\omega_0t)\,dt
$$

Az együtthatókat az **ortogonalitás** miatt kapjuk így. Ugrási helyen a sor a két oldali határérték átlagához tart (Gibbs-jelenség). Páros jelnél a szinuszos, páratlannál a koszinuszos tagok esnek ki.

**Komplex alak:**

$$
x(t)=\sum_{k=-\infty}^{\infty}c_k e^{jk\omega_0t},\qquad
c_k=\frac1T\int_0^T x(t)e^{-jk\omega_0t}\,dt
$$

Valós jelre $c_0=\bar x$, $c_k=(a_k-jb_k)/2$, $c_{-k}=c_k^*$.

## 2. A spektrum fogalma

A **spektrum** a jel frekvencia szerinti leírása: $|c_k|$ az **amplitúdó**-, $\arg c_k$ a **fázisspektrum**. Periodikus jel spektruma **vonalas** (csak $k\omega_0$-on). Ha egy impulzus ismétlési idejét ($T$) növeljük, a vonalak sűrűsödnek ($\Delta\omega = 2\pi/T$), és $T\to\infty$ határesetben **folytonos spektrum** (amplitúdósűrűség) és a Fourier-integrál adódik.

Példa: $x(t)=2+3\cos(2\pi t)-\sin(4\pi t)$ → vonalak 0 Hz-en (2), ±1 Hz-en (1,5), ±2 Hz-en (0,5).

## 3. Fourier-integrál (Fourier-transzformáció) és inverze

$$
X(j\omega)=\int_{-\infty}^{\infty}x(t)e^{-j\omega t}\,dt,\qquad
x(t)=\frac{1}{2\pi}\int_{-\infty}^{\infty}X(j\omega)e^{j\omega t}\,d\omega
$$

**Alkalmazhatóság:** elegendő feltétel, hogy $\int_{-\infty}^{\infty}|x(t)|\,dt$ véges (abszolút integrálható, pl. véges impulzus); az egységugrásra nem teljesül. Periodikus jelekre a Fourier-sor (vagy általánosított transzformáció).

Példa: $D$ szélességű egységnyi négyszögimpulzus → $X(j\omega)=\frac{2\sin(\omega D/2)}{\omega}$, $X(0)=D$, első zérushely $2\pi/D$ (rövidebb impulzus → szélesebb spektrum).

## 4. Laplace-transzformáció

Exponenciális súlyozással a Fourier-integrál nem konvergáló jelekre is kiterjeszthető ($s = \sigma + j\omega$). **Egyoldali** Laplace-transzformáció:

$$
X(s)=\int_{0^-}^{\infty}x(t)e^{-st}\,dt
$$

**Alkalmazhatóság:** belépő, szakaszonként folytonos, **exponenciális rendű** jelekre ($|x(t)| \le Me^{at}$), a konvergenciatartományban ($\sigma > a$). Pl. $\mathcal L\{\varepsilon(t)\} = 1/s$ ($\sigma > 0$). Ha a képzetes tengely a konvergenciatartományba esik, $s = j\omega$ helyettesítéssel a Fourier-kép adódik.

**Rendszertechnikai előny:** a differenciálegyenletből algebrai egyenlet lesz, a kezdeti feltételekkel együtt.

## 5. Azonosságok

| Időtartomány | Fourier-kép | Egyoldali Laplace-kép |
|---|---|---|
| Linearitás $ax+by$ | $aX+bY$ | $aX+bY$ |
| Késleltetés $d$-vel | $e^{-j\omega d}X(j\omega)$ | $e^{-sd}X(s)$ |
| Deriválás | $j\omega X(j\omega)$ | $sX(s)-x(0^-)$ |
| Integrálás 0-tól | – | $X(s)/s$ |
| Konvolúció $x*y$ | $X(j\omega)Y(j\omega)$ | $X(s)Y(s)$ |
| Csillapítás $e^{-at}x(t)$ | – | $X(s+a)$ |
| Időskálázás $x(at)$ | $X(j\omega/a)/\lvert a\rvert$ | – |

Második derivált: $\mathcal L\{\ddot x\}=s^2X(s)-sx(0^-)-\dot x(0^-)$.
**Kezdő- és végértéktétel:** $x(0^+)=\lim_{s\to\infty}sX(s)$, $x(\infty)=\lim_{s\to0}sX(s)$ (ha $sX(s)$ pólusai a bal félsíkban vannak).

## 6. Inverz transzformációk

- **Inverz Fourier:** a fenti integrál ($1/(2\pi)$, pozitív kitevő, integrálás $\omega$ szerint).
- **Inverz Laplace:**

$$
x(t)=\frac{1}{2\pi j}\int_{\gamma-j\infty}^{\gamma+j\infty}X(s)e^{st}\,ds
$$

- **Gyakorlatban:** **részlettörtekre bontás** és táblázat:

| $x(t)$, $t \ge 0$ | $X(s)$ |
|---|---|
| $\delta(t)$ | $1$ |
| $1$ | $1/s$ |
| $t$ | $1/s^2$ |
| $e^{-at}$ | $1/(s+a)$ |
| $t^n e^{-at}$ | $n!/(s+a)^{n+1}$ |
| $\sin(\omega_0 t)$ | $\omega_0/(s^2+\omega_0^2)$ |
| $\cos(\omega_0 t)$ | $s/(s^2+\omega_0^2)$ |

**Példa:** $2\dot y+y=3u$, egységugrás, $y(0^-)=0$:

$$
Y(s)=\frac{3}{s(2s+1)}=\frac3s-\frac{3}{s+1/2}\quad\Longrightarrow\quad y(t)=3-3e^{-t/2}
$$

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [SYSTEM-2022-3 – Fourier-sor, Fourier-integrál és Laplace-transzformáció](../../SYSTEM/SYSTEM-03/SYSTEM-2022-3_Fourier_sor_Fourier_integral_es_Laplace.md)

- Bevezető a fűtőtest-példával (periodikus, impulzus, ugrás); képletolvasási gyakorlat; analízis és szintézis.
- Az együtthatóképletek indoklása, $a_1$ kiszámítása a példán, konvergencia és Gibbs-jelenség.
- Kétoldali spektrum szinuszra rajzzal, visszaolvasás egyetlen koszinusszá, a példa spektrumtáblázata és ellenőrzése.
- Négyszögimpulzus spektrumának levezetése és rajza, ismételt impulzus ($c_k = X(jk\omega_0)/T$) táblázattal, inverz Fourier-példa ($\sin(\Omega t)/(\pi t)$).
- Kiegészítés: periodikus gerjesztés átvitele rendszeren, sávszélesség, alakhű átvitel.
- Kétoldali Laplace, belépő jel, konvergenciatartomány táblázata ($e^{-2t}$, 1, $e^{2t}$).
- Az azonosságok szóbeli indoklása; inverz integrál $j$-je; késleltetett és ismételt pólusú példák; a fűtési példa lépésenként, nem nulla kezdőértékkel ($3-2e^{-t/2}$); kezdő- és végértéktétel ellenőrzése; szóbeli felidézés és zárófeladat.
