# SYSTEM-2022-4 – Tipikus dinamikus tagok (lényegkivonat)

> Tipikus dinamikus tagok leírása idő- és operátortartományban (Nullad-, első- és másodrendű tag, tiszta integráló és egytárolós integráló tag, tiszta deriváló és közelítő deriváló tag). Jellemzésük, jellemző paramétereik hatásának bemutatása az átmeneti, illetve a súlyfüggvény segítségével.

Nyugalmi kezdőállapot, $G(s)=Y(s)/U(s)$. **Átmeneti függvény** $h(t)$: egységugrásra adott válasz, képe $G(s)/s$. **Súlyfüggvény** $g(t)$: egységimpulzusra adott válasz, képe $G(s)$. Kapcsolatuk:

$$
g(t)=h'(t),\qquad h(t)=\int_{0^-}^{t}g(\tau)\,d\tau
$$

(az ugrásválasz $A$ nagyságú ugrása a súlyfüggvényben $A\delta(t)$-t ad). $H(t)$ az egységugrás.

## 1. Nulladrendű, arányos tag (P)

$$
y=Ku,\qquad G(s)=K,\qquad h(t)=KH(t),\qquad g(t)=K\delta(t)
$$

A kimenet azonnal követi a bemenetet. **K** (erősítés) a válaszok nagyságát skálázza.

## 2. Elsőrendű, egytárolós arányos tag (PT1)

$$
T\dot y+y=Ku,\qquad G(s)=\frac{K}{Ts+1}
$$

$$
h(t)=K\left(1-e^{-t/T}\right)H(t),\qquad g(t)=\frac KT e^{-t/T}H(t)
$$

- **K:** végérték (statikus erősítés).
- **T** (időállandó): $t = T$-nél $h$ a végérték 63,2%-a, $g$ a kezdőérték 36,8%-a; kezdeti meredekség $K/T$; nagyobb T → lassabb.

## 3. Másodrendű tag (PT2)

$$
T^2\ddot y+2\zeta T\dot y+y=Ku,\qquad G(s)=\frac{K}{T^2s^2+2\zeta Ts+1},\qquad p_{1,2}=\frac{-\zeta\pm\sqrt{\zeta^2-1}}{T}
$$

| Csillapítás ζ | Pólusok, ugrásválasz |
|---|---|
| $\zeta > 1$ | két negatív valós pólus, lengésmentes |
| $\zeta = 1$ | kétszeres pólus, aperiodikus határeset |
| $0 < \zeta < 1$ | komplex póluspár, túllendülés, csillapodó lengés |
| $\zeta = 0$ | képzetes pólusok, tartós lengés |
| $\zeta < 0$ | instabil |

Lengő esetben ($\alpha=\zeta/T$, $\omega_d=\sqrt{1-\zeta^2}/T$):

$$
h(t)=K\left[1-e^{-\alpha t}\left(\cos(\omega_dt)+\frac{\alpha}{\omega_d}\sin(\omega_dt)\right)\right],\qquad
g(t)=\frac{K}{T^2\omega_d}e^{-\alpha t}\sin(\omega_dt)
$$

- $h$ vízszintes érintővel indul ($g(0^+)=0$); a túllövés csúcsán $g$ előjelet vált.
- **ζ** a túllendülést és a lengést, **T** az időskálát, **K** a végértéket határozza meg. Pl. $\zeta = 0{,}5$ → 16,3% túllövés.

## 4. Tiszta integráló tag (I)

$$
T_i\dot y=u,\qquad G(s)=\frac1{T_is},\qquad h(t)=\frac{t}{T_i}H(t),\qquad g(t)=\frac1{T_i}H(t)
$$

Állandó bemenetre állandó meredekséggel nő (nincs véges végérték), az impulzus hatása megmarad. **$T_i$** (integrálási idő): nagyobb → laposabb rámpa. Pólus az origóban.

## 5. Egytárolós integráló tag (IT1)

$$
T_iT\ddot y+T_i\dot y=u,\qquad G(s)=\frac1{T_is(Ts+1)}
$$

$$
h(t)=\frac{t-T\left(1-e^{-t/T}\right)}{T_i}H(t),\qquad g(t)=\frac{1-e^{-t/T}}{T_i}H(t)
$$

I és PT1 soros kapcsolata: $h$ vízszintes érintővel indul, majd $1/T_i$ meredekségű rámpához közelít (aszimptotája $t = T$-nél metszi a tengelyt). **T** a felfutás lassúsága, **$T_i$** a végső meredekség.

## 6. Tiszta deriváló tag (D)

$$
y=T_d\dot u,\qquad G(s)=T_ds,\qquad h(t)=T_d\delta(t),\qquad g(t)=T_d\delta'(t)
$$

Csak a bemenet változására reagál; **$T_d$** (deriválási idő) a reakció erőssége. Nagy frekvencián korlátlanul erősít (zaj!), ezért nem valósítható meg ideálisan.

## 7. Közelítő deriváló tag (DT1)

$$
T\dot y+y=T_d\dot u,\qquad G(s)=\frac{T_ds}{Ts+1}
$$

$$
h(t)=\frac{T_d}{T}e^{-t/T}H(t),\qquad g(t)=\frac{T_d}{T}\delta(t)-\frac{T_d}{T^2}e^{-t/T}H(t)
$$

Ugrásra azonnal $T_d/T$-re ugrik, majd nullára cseng le. **$T_d$** skáláz, nagyobb **T** kisebb csúcsot és lassabb lecsengést ad.

## Összefoglalás

| Tag | $G(s)$ | Átmeneti függvény | Súlyfüggvény |
|---|---|---|---|
| P | $K$ | azonnal $K$ | $K\delta(t)$ |
| PT1 | $K/(Ts+1)$ | exponenciálisan $K$-hoz | $K/T$-ről lecseng |
| PT2 | $K/(T^2s^2+2\zeta Ts+1)$ | vízszintes érintővel indul, lenghet | nulláról indul, lengő esetben előjelet vált |
| I | $1/(T_i s)$ | rámpa | állandó $1/T_i$ |
| IT1 | $1/[T_i s(Ts+1)]$ | laposan indul, majd rámpa | 0-ból $1/T_i$-hez tart |
| D | $T_d s$ | $T_d\delta(t)$ | $T_d\delta'(t)$ |
| DT1 | $T_d s/(Ts+1)$ | ugrik, majd lecseng | impulzus + negatív lecsengés |

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [SYSTEM-2022-4 – A hét dinamikus tag](../../SYSTEM/SYSTEM-04/SYSTEM-2022-4_Tipikus_dinamikus_tagok.md)

- A tartály-példa a két vizsgálójelre; jelölések összevetése a SYSTEM 2-vel; miért impulzus az ugrás deriváltja (táblázattal).
- P tag rajzolása; a PT1 levezetése egyenlettől a válaszokig, paraméter-leolvasás és számpélda; a rendszám fogalma.
- PT2: fizikai kép (rugó–tömeg), paraméterek a kézirat jelölésével, rajzolás számolás nélkül, a válaszok levezetése két különböző pólusra, lengő esetre (csúcsidő, 16,3% levezetése) és kritikus csillapításra.
- I tag fizikai értelmezése; IT1 ellenőrző számpéldája és fizikai képe (szivattyú + tartály), összevetés a holtidővel.
- D tag mérhető közelítése, $\delta'$ rajzolása nyílpárral, zajerősítés.
- DT1 levezetése, számpélda, összevetés a P taggal, ellenőrzés részlettörtekkel.
- Felismerési feladatok megoldásokkal; eltérések a kapott jegyzettől.
