# SYSTEM-2022-9 – Mintavételezés, Shannon-tétel, z-transzformáció (lényegkivonat)

> Diszkrét idejű rendszerek: a mintavételezés típusai, fizikai és matematikai mintavételezés fogalma, a Shannon-tétel értelmezése idő- és frekvenciatartományban. Az impulzusátviteli függvény fogalma, a z- és inverz z-transzformáció.

A **diszkrét idejű rendszer** bemeneti mintasorozathoz kimeneti mintasorozatot rendel. A **mintavételezés** a folytonos jel értékeinek kiválasztott időpontokban vett sorozata; egyenletes esetben:

$$
x[n]=x(nT_s),\qquad f_s=\frac{1}{T_s},\qquad \omega_s=2\pi f_s
$$

## 1. A mintavételezés típusai

| Szempont | Típusok |
|---|---|
| Időpontok | **egyenletes** (rögzített ütem, „lineáris”), **eseményvezérelt / jelfüggő** („nemlineáris”), **véletlenszerű (statisztikus)** |
| Mintavétel időtartama | véges (fizikai) / pillanatszerű (matematikai, ideális) |

A mintavétel csak az időt diszkretizálja; az értéket a kvantálás, a digitális kódot a kódolás adja.

## 2. Fizikai és matematikai mintavételezés

- **Fizikai mintavételezés:** egy kapu $T_s$ időnként véges $\tau$ ideig nyit, ezalatt a kimenet követi a jelet (természetes mintavétel), vagy a **mintavevő-tartó** rögzíti és tartja az értéket. $T_s$ (mintaköz) és $\tau$ (nyitási idő) két külön idő.
- **Matematikai mintavételezés:** a pillanatszerű mérést **Dirac-impulzussorral** modellezzük (az impulzussor amplitúdómodulációja):

$$
x_s(t)=x(t)\sum_{n=-\infty}^{\infty}\delta(t-nT_s)=\sum_{n=-\infty}^{\infty}x(nT_s)\,\delta(t-nT_s)
$$

## 3. A Shannon-tétel

**Tétel:** egy **sávkorlátozott** ($X(f) = 0$, ha $|f| > B$) jel ideális, egyenletes mintáiból pontosan visszaállítható, ha

$$
f_s > 2B \qquad (\omega_s > 2\omega_{\max})
$$

**Értelmezés frekvenciatartományban:** a mintavételezés a spektrumot $f_s$ távolságonként periodikusan megismétli:

$$
X_s(f)=\frac{1}{T_s}\sum_{k=-\infty}^{\infty}X(f-kf_s)
$$

A másolatok nem lapolódnak át, ha $B < f_s - B$, azaz $f_s > 2B$; ekkor ideális aluláteresztő szűrővel az eredeti spektrum kiválasztható. Ha nem, **aliasing** (spektrumátlapolódás) lép fel: pl. $f_s = 10$ Hz mellett egy 8 Hz-es koszinusz mintái azonosak a 2 Hz-esével. **Nyquist-frekvencia:** $f_s/2$. Megelőzés: analóg aluláteresztő (antialiasing) szűrő a mintavétel előtt.

**Értelmezés időtartományban:** $T_s < \frac{1}{2B} = \frac{T_{\min}}{2}$ – a leggyorsabb összetevő periódusára kettőnél több minta jusson. A visszaállítás **sinc-interpolációval**:

$$
x(t)=\sum_{n=-\infty}^{\infty}x[n]\,\mathrm{sinc}\left(\frac{t}{T_s}-n\right),\qquad \mathrm{sinc}(u)=\frac{\sin(\pi u)}{\pi u}
$$

## 4. A z-transzformáció

A mintavételezett jel Laplace-transzformáltjából $z = e^{sT_s}$ helyettesítéssel, illetve közvetlenül sorozatokra:

$$
X(z)=\mathcal Z\{x[n]\}=\sum_{n=0}^{\infty}x[n]z^{-n}
$$

Alappár: $a^n\varepsilon[n] \to \dfrac{z}{z-a}$, $|z| > |a|$ (konvergenciatartomány).

| Tétel | Időtartomány | z-tartomány |
|---|---|---|
| Linearitás | $ax[n]+by[n]$ | $aX(z)+bY(z)$ |
| Késleltetés | $x[n-k]$ | $z^{-k}X(z)$ (nulla előzmények) |
| Siettetés | $x[n+1]$ | $zX(z)-zx[0]$ |
| Konvolúció | $(x*h)[n]$ | $X(z)H(z)$ |
| Kezdeti érték | $x[0]$ | $\lim_{z\to\infty}X(z)$ |
| Végérték | $\lim x[n]$ | $\lim_{z\to1}(z-1)X(z)$ |

## 5. Az inverz z-transzformáció

- **Táblázat + részlettörtek:** $\delta[n] \to 1$, $\delta[n-m] \to z^{-m}$, $\varepsilon[n] \to 1/(1-z^{-1})$, $a^n\varepsilon[n] \to 1/(1-az^{-1})$; zárt alakot ad.
- **Sorfejtés / polinomosztás** $z^{-1}$ hatványai szerint: az első mintákat adja, zárt alakot nem.
- **Inverziós (komplex) integrál**, reziduumtétellel:

$$
x[n]=\frac{1}{2\pi j}\oint_{\Gamma} X(z)z^{n-1}\,dz
$$

## 6. Az impulzusátviteli függvény

A **diszkrét impulzusválasz** $h[n]$ a nyugalmi LTI rendszer válasza az egységimpulzusra ($\delta[0] = 1$). A kimenet konvolúció, amely z-tartományban szorzás:

$$
y[n]=\sum_{k=0}^{n}x[k]h[n-k],\qquad H(z)=\frac{Y(z)}{X(z)}=\mathcal Z\{h[n]\}
$$

Nulla kezdeti feltételek mellett; stabil, ha minden pólus az egységkörön belül van. Az egységkörön ($z = e^{j\omega T_s}$) a frekvenciafüggvényt adja.

**Példa:** $y[n]=0{,}5y[n-1]+0{,}5x[n-1]$ → $H(z)=\dfrac{0{,}5z^{-1}}{1-0{,}5z^{-1}}$; egységugrásra $y[n]=(1-0{,}5^n)\varepsilon[n]$ (0; 0,5; 0,75; 0,875 …).

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [SYSTEM-2022-9 – Mintavételezés, Shannon-tétel és diszkrét idejű rendszerek](../../SYSTEM/SYSTEM-09/SYSTEM-2022-9_Mintavetelezes_Shannon_tetel_es_z_transzformacio.md)

- Bevezető aliasing-kérdés (2 vagy 8 Hz?); a jelölések számpéldája; mintavételezési típusok táblázata példákkal.
- Fizikai mintavétel: $T_s$ és $\tau$ különbsége, természetes mintavétel, mintavevő-tartó; matematikai mintavétel jelölései, egységterületű impulzus.
- A Shannon-tétel frekvenciatartományi levezetése (impulzussor spektruma, résfeltétel), számpélda ($B$ = 4 Hz), tankönyvi jelölés.
- Időtartományi értelmezés számpéldával, sinc-rekonstrukció lépései és ellenőrzése, gyakorlati közelítések.
- Aliasing levezetése táblázattal, a határeset ($f_s = 2B$, szinusz nullátmenete), antialiasing-szűrő.
- A z-transzformáció Laplace-ból származtatása, a mértani sor levezetése, mintavételezett exponenciális, késleltetés nem nulla előzménnyel.
- Az inverz módszerek előnyei, hátrányai, a konvergenciatartomány szerepe.
- Impulzusátviteli függvény indoklása, három leírás táblázata, DTFT, hatókör; a kijelző-példa teljes levezetése és ellenőrzése; szóbeli felelet, önellenőrzés.
