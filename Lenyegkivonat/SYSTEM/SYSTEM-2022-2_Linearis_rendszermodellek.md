# SYSTEM-2022-2 – Lineáris rendszermodellek (lényegkivonat)

> Lineáris rendszermodellek: bemenet/kimenet modellek és tulajdonságaik. Vizsgáló jelek és tulajdonságaik. Nevezetes válaszfüggvények. Az átviteli függvény. Rendszervizsgálat idő- és operátortartományban.

## 1. Bemenet–kimenet modellek és tulajdonságaik

A modell a **gerjesztés** u(t) és a **válasz** y(t) kapcsolatát írja le, a belső változók nélkül.

- **Linearitás:** zérus kezdeti állapotból érvényes a szuperpozíció.
- **Időinvariancia:** később indítva ugyanaz az eltolt válasz (LTI).
- **Kauzalitás**, **folytonos idő**, SISO.

Folytonos idejű LTI rendszer leírása állandó együtthatós lineáris differenciálegyenlettel:

$$
a_n y^{(n)} + \cdots + a_1 \dot y + a_0 y = b_m u^{(m)} + \cdots + b_1 \dot u + b_0 u
$$

(rend: *n*, fizikailag megvalósítható esetben $m \le n$). A teljes válasz = **szabad válasz** (kezdeti állapotból, u = 0) + **gerjesztett válasz** (zérus kezdeti állapotból).

## 2. Vizsgálójelek és tulajdonságaik

| Jel | Alak | Laplace-kép | Mire jó? |
|---|---|---|---|
| **Egységimpulzus** δ(t) | t = 0-ra koncentrált, egységnyi területű; kiválasztó tulajdonság | 1 | rövid lökés hatása |
| **Négyszögimpulzus** | szélesség Δ, magasság 1/Δ | – | véges idejű terhelés, impulzus közelítése |
| **Egységugrás** ε(t) | t < 0: 0, t ≥ 0: 1 | 1/s | hirtelen változás, beállás, túllendülés |
| **Egységsebesség-ugrás** (rámpa) | $t\,\varepsilon(t)$ | $1/s^2$ | egyenletesen változó előírás követése |
| **Egységgyorsulás-ugrás** | $\frac{t^2}{2}\varepsilon(t)$ | $1/s^3$ | gyorsuló előírás követése |
| **Szinuszos jel** | $A\sin(\omega t + \varphi)$ | – | frekvenciaválasz (amplitúdó, fázis) |

Integrálással egymásba alakulnak: impulzus → ugrás → rámpa → parabola.

## 3. Nevezetes válaszfüggvények

Zérus kezdeti állapotból:

- **Súlyfüggvény** w(t): az egységimpulzusra adott válasz.
- **Átmeneti függvény** v(t): az egységugrásra adott válasz.

$$
v(t)=\int_{0^-}^{t} w(\tau)\,d\tau, \qquad w(t)=\frac{dv(t)}{dt}
$$

## 4. Az átviteli függvény

A kimenet és a bemenet Laplace-transzformáltjának hányadosa **zérus kezdeti feltételek** mellett:

$$
G(s)=\frac{Y(s)}{U(s)}=\frac{b_m s^m+\cdots+b_1s+b_0}{a_n s^n+\cdots+a_1s+a_0}
$$

- G(s) a súlyfüggvény Laplace-transzformáltja; az átmeneti függvényé G(s)/s.
- A nevező gyökei a **pólusok**, a számlálóé a **zérusok**; BIBO-stabil, ha minden pólus a bal félsíkban van.
- Stabil rendszernél G(0) a **statikus erősítés**.

## 5. Rendszervizsgálat idő- és operátortartományban

- **Időtartomány:** a differenciálegyenlet megoldása, vagy nyugalomból a **konvolúció**:

$$
y(t)=\int_0^t w(t-\tau)\,u(\tau)\,d\tau
$$

- **Operátortartomány:** $Y(s) = G(s)\,U(s)$, majd inverz Laplace-transzformáció. A konvolúcióból **szorzás** lesz.

**Példa:** $2\dot y + y = 3u$, egységugrás bemenet, y(0) = 0.

- Időtartomány: végérték 3, $y(t) = 3\left(1 - e^{-t/2}\right)$.
- Operátortartomány: $G(s) = \frac{3}{2s+1}$, $Y(s) = \frac{3}{s(2s+1)} = \frac{3}{s} - \frac{3}{s + 1/2}$ → ugyanaz.
- Súlyfüggvény: $w(t) = 1{,}5\, e^{-t/2}$; időállandó 2, statikus erősítés 3.

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [SYSTEM-2022-2 – Lineáris rendszermodellek, vizsgálójelek és átviteli függvény](../../SYSTEM/SYSTEM-02/SYSTEM-2022-2_Linearis_rendszermodellek.md)

- A modell tulajdonságainak táblázata, munkaponti eltérések, a szabad és a gerjesztett válasz fizikai példája.
- A vizsgálójelek részletes tulajdonságai (kiválasztó tulajdonság képlete, négyszögimpulzus mint közelítés).
- Jelölések összevetése a SYSTEM 4-gyel; miért az átmeneti függvény a súlyfüggvény integrálja.
- Pólusok és időtartományi viselkedés kapcsolata.
- A konvolúció értelmezése (τ és t − τ); a kidolgozott példa négy lépésben, fizikai értelmezéssel (63,2%) és rajzolási útmutatóval.
- Feleletvázlat és önellenőrző kérdések.
