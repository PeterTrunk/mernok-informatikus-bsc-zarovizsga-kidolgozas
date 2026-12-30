# SYSTEM-2022-8 – P, PI, PD, PID; a szabályozó hangolása (lényegkivonat)

> P-, PI-, PD- és PID-szabályozók jellemzése idő- és frekvenciatartományban (differenciálegyenlet, átmeneti függvény, átviteli karakterisztika). A PID-szabályozó jellemző paraméterei, hatásuk a szabályozás minőségi jellemzőire, a paraméterbeállítás módszerei.

A szabályozó bemenete az $e(t)$ hibajel, kimenete az $u(t)$ végrehajtójel; $C(s) = U(s)/E(s)$.

$$
C(s)=K_P+\frac{K_I}{s}+K_Ds=K_P\left(1+\frac{1}{T_I s}+T_Ds\right),\qquad K_I=\frac{K_P}{T_I},\quad K_D=K_PT_D
$$

## 1. Jellemzés időtartományban

$$
u(t)=K_Pe(t)+K_I\int_0^t e(\xi)\,d\xi+K_D\dot e(t)
$$

| Típus | Differenciálegyenlet | $C(s)$ | Átmeneti függvény $v(t)$ (egységugrás hibára) |
|---|---|---|---|
| **P** | $u=K_Pe$ | $K_P$ | $K_P\varepsilon(t)$ – ugrás |
| **PI** | $\dot u=K_P\dot e+K_Ie$ | $K_P+K_I/s$ | $(K_P+K_It)\varepsilon(t)$ – ugrás + rámpa |
| **PD** | $u=K_Pe+K_D\dot e$ | $K_P+K_Ds$ | $K_P\varepsilon(t)+K_D\delta(t)$ – impulzus + ugrás |
| **PID** | $\dot u=K_P\dot e+K_Ie+K_D\ddot e$ | $K_P+K_I/s+K_Ds$ | $(K_P+K_It)\varepsilon(t)+K_D\delta(t)$ |

## 2. Jellemzés frekvenciatartományban (átviteli karakterisztika)

| Típus | $C(j\omega)$ | Amplitúdó | Fázis | Bode |
|---|---|---|---|---|
| **P** | $K_P$ | $K_P$ | 0° | vízszintes |
| **PI** | $K_P\left(1-\frac{j}{\omega T_I}\right)$ | $K_P\sqrt{1+\frac{1}{(\omega T_I)^2}}$ | $-\arctan\frac{1}{\omega T_I}$ | $1/T_I$ alatt −20 dB/dekád, −90°; felette $K_P$, 0° |
| **PD** | $K_P(1+j\omega T_D)$ | $K_P\sqrt{1+(\omega T_D)^2}$ | $\arctan(\omega T_D)$ | $1/T_D$ alatt $K_P$; felette +20 dB/dekád, +90° (fázissietés) |
| **PID** | $K_P(1+jq)$, $q=\omega T_D-\frac{1}{\omega T_I}$ | $K_P\sqrt{1+q^2}$ | $\arctan q$ | −20 → 0 → +20 dB/dekád; minimum $\omega_0=1/\sqrt{T_IT_D}$-nél |

Nyquist: mindegyik valós része $K_P$; PI az alsó, PD a felső félegyenes, PID a teljes $\mathrm{Re} = K_P$ egyenes.

**Szűrt D-ág** (a zaj miatt): $\dfrac{K_Ds}{1+T_fs}$ → nagyfrekvenciás erősítés véges ($K_P + K_D/T_f$), az ugrásválaszban az impulzus helyett lecsengő jel: $v(t)=K_P+K_It+\frac{K_D}{T_f}e^{-t/T_f}$.

## 3. A PID jellemző paraméterei és hatásuk

Paraméterek: **$K_P$** (arányos erősítés), **$T_I$** (integrálási idő), **$T_D$** (deriválási idő), szűrő: $T_f$.

Minőségi jellemzők: maradó hiba, felfutási idő, túllendülés, beállási (szabályozási) idő, stabilitási tartalék.

| Növelés | Hatás |
|---|---|
| **$K_P$ nő** | gyorsabb felfutás, (0-s típusnál) kisebb maradó hiba; nagyobb túllendülés, kisebb stabilitási tartalék |
| **$T_I$ nő** (gyengébb I) | lassabb hibakorrekció, kisebb túllendülés, hosszabb beállás; (az I-ág maga megszünteti a maradó hibát, de fáziskésése csökkenti a tartalékot) |
| **$T_D$ nő** (erősebb D) | jobb csillapítás, kisebb túllendülés (fázissietés); nagyobb zajérzékenység és beavatkozási csúcs |

## 4. A paraméterbeállítás módszerei

**Zárt köri Ziegler–Nichols** (stabilitáshatár): csak P-ággal növeljük az erősítést, amíg állandó amplitúdójú lengés lesz → $K_{krit}$, $T_{krit}$.

| Típus | $K_P$ | $T_I$ | $T_D$ |
|---|---|---|---|
| P | $0{,}5K_{krit}$ | – | – |
| PI | $0{,}45K_{krit}$ | $0{,}83T_{krit}$ | – |
| PID | $0{,}6K_{krit}$ | $0{,}5T_{krit}$ | $0{,}125T_{krit}$ |

Pl. $P(s)=0{,}8/(1+s)^3$: $\omega_{krit}=\sqrt3$, $K_{krit}=10$, $T_{krit}\approx3{,}63$ s → PID: $K_P = 6$, $T_I \approx 1{,}81$ s, $T_D \approx 0{,}45$ s.

**Nyílt köri Ziegler–Nichols** (ugrásválasz): az S alakú válaszra inflexiós érintő → PT1 + holtidő modell, $P(s)\approx\frac{k}{1+T_1s}e^{-\tau s}$; $a = T_1/(k\tau)$.

| Típus | $K_P$ | $T_I$ | $T_D$ |
|---|---|---|---|
| P | $a$ | – | – |
| PI | $0{,}9a$ | $3{,}33\tau$ | – |
| PID | $1{,}2a$ | $2\tau$ | $0{,}5\tau$ |

**Lambda-hangolás:** előírt zárt kör $G_R=\frac{e^{-\tau s}}{1+\lambda s}$; holtidő nélkül pontosan PI adódik: $K_P=\frac{T_1}{k\lambda}$, $T_I=T_1$ (holtidővel közelítőleg $K_P=T_1/[k(\lambda+\tau)]$).

További módszerek: frekvenciatartománybeli tervezés (előírt fázistartalék), integrálkritériumok optimalizálása (pl. $\int e^2\,dt$), kézi finomhangolás.

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [SYSTEM-2022-8 – P, PI, PD és PID időben és frekvenciában. A szabályozó hangolása](../../SYSTEM/SYSTEM-08/SYSTEM-2022-8_P_PI_PD_PID_es_a_szabalyozo_hangolasa.md)

- Bevezető fűtési kérdés, a vizsgálati szempontok táblázata, végig használt számpélda ($K_P = 2$, $T_I = 10$ s, $T_D = 0{,}1$ s).
- A differenciálegyenletek levezetése, az átmeneti függvények rajzolása; miért nő a PI kimenete.
- A frekvenciafüggvények magyarázata, töréspontok (+3 dB, ±45°), Nyquist-táblázat; a PID három tartománya, $\omega_0$ levezetése, számtáblázat.
- A D-szűrés indoklása (zajerősítés), ideális és szűrt PID Bode-diagramja, szűrt ugrásválasz számpéldával; derivált a mért jelből.
- Minőségi jellemzők definíciói, a paraméterhatások indoklása, ellenőrzés hangolás után.
- Ziegler–Nichols mindkét módszere lépésenként, korlátai, nyílt köri számpélda; a lambda-hangolás levezetése, visszaellenőrzése és holtidős közelítése számpéldával.
- Módszerválasztási táblázat, feleletvázlat, visszakérdezések.
