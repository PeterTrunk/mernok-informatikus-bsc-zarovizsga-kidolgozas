# SYSTEM-2022-5 – Rendszervizsgálat frekvenciatartományban (lényegkivonat)

> Rendszervizsgálat frekvenciatartományban. Frekvenciafüggvény (átviteli karakterisztika) származtatása és ábrázolási módjai. A Nyquist- és Bode-diagram sajátosságai. Tipikus dinamikus tagok (Nullad-, első- és másodrendű tag, tiszta integráló és egytárolós integráló tag, tiszta deriváló és közelítő deriváló tag) frekvenciafüggvényei.

## 1. Rendszervizsgálat frekvenciatartományban

Stabil LTI rendszer szinuszos gerjesztésre az állandósult állapotban **azonos frekvenciájú** szinusszal válaszol, csak az amplitúdó és a fázis változik:

$$
u(t)=U\cos(\omega t+\alpha),\qquad y_{\text{áll}}(t)=Y\cos(\omega t+\beta)
$$

Különböző frekvenciákon mérve az amplitúdóviszonyt és a fáziseltolást kapjuk meg.

## 2. A frekvenciafüggvény származtatása

**Frekvenciafüggvény (átviteli karakterisztika):** az állandósult kimenet és a bemenet komplex csúcsértékének hányadosa:

$$
G(j\omega)=\frac{\hat Y}{\hat U}=\frac YU e^{j(\beta-\alpha)}=A(\omega)e^{j\varphi(\omega)}
$$

$A$ az **amplitúdóviszony**, $\varphi$ a **fáziseltolás**.

**Származtatás:** komplex szinuszt helyettesítve a differenciálegyenletbe minden deriválás $j\omega$-val szoroz → az átviteli függvényből **$s = j\omega$ helyettesítéssel**: $G(j\omega)=B(j\omega)/D(j\omega)$. Pl. $T\dot y+y=Ku$ → $G(j\omega)=K/(1+j\omega T)$. Stabil rendszernél a súlyfüggvény Fourier-transzformáltja:

$$
G(j\omega)=\int_0^\infty g(t)e^{-j\omega t}\,dt
$$

## 3. Ábrázolási módok: Nyquist és Bode

**Nyquist-diagram (helygörbe):** a komplex síkon $\mathrm{Re}\,G$ – $\mathrm{Im}\,G$; az $\omega$ **paraméter**, a növekedés irányát nyíllal jelöljük. Egy ábrán látszik az amplitúdó (origótól mért távolság) és a fázis (szög). A negatív frekvenciák ága a valós tengelyre tükrözött.

**Bode-diagram:** két görbe **logaritmikus** frekvenciatengelyen (dekádok):

$$
L(\omega)=20\log_{10}A(\omega)\ \text{[dB]},\qquad \varphi(\omega)\ \text{[fok]}
$$

Sajátosságai: soros kapcsolásnál a dB-értékek és a fázisok **összeadódnak**; **töréspontos (aszimptotikus) közelítés** egyenes szakaszokkal; kétszeres amplitúdó ≈ +6 dB, tizedrész = −20 dB. Megfeleltetés: egységkör ↔ 0 dB, negatív valós féltengely ↔ −180°.

## 4. A tipikus tagok frekvenciafüggvényei

Jelölés: $x = \omega T$, törésponti körfrekvencia $1/T$.

| Tag | $G(j\omega)$ | $A(\omega)$ | $\varphi(\omega)$ |
|---|---|---|---|
| **P** | $K$ | $K$ | 0° |
| **PT1** | $\frac{K}{1+jx}$ | $\frac{K}{\sqrt{1+x^2}}$ | $-\arctan x$ |
| **PT2** | $\frac{K}{1-x^2+j2\zeta x}$ | $\frac{K}{\sqrt{(1-x^2)^2+(2\zeta x)^2}}$ | $-\mathrm{atan2}(2\zeta x,\,1-x^2)$ |
| **I** | $\frac{1}{j\omega T_i}$ | $\frac{1}{\omega T_i}$ | −90° |
| **IT1** | $\frac{1}{j\omega T_i(1+jx)}$ | $\frac{1}{\omega T_i\sqrt{1+x^2}}$ | $-90^\circ-\arctan x$ |
| **D** | $j\omega T_d$ | $\omega T_d$ | +90° |
| **DT1** | $\frac{j\omega T_d}{1+jx}$ | $\frac{\omega T_d}{\sqrt{1+x^2}}$ | $90^\circ-\arctan x$ |

| Tag | Bode-meredekség (dB/dekád) | Fázis | Nyquist (pozitív ág) |
|---|---|---|---|
| P | 0 | 0° | egy pont $(K, 0)$ |
| PT1 | 0 → −20; töréspontban −3 dB, −45° | 0° → −90° | alsó félkör $(K,0)$-ból az origóba |
| PT2 | 0 → −40; $\zeta < 1/\sqrt2$ esetén rezonanciacsúcs $\omega_r=\omega_n\sqrt{1-2\zeta^2}$ | 0° → −180° ($\omega_n$-nél −90°) | alulról, a negatív képzetes tengelyt metszve |
| I | −20 (0 dB-t $1/T_i$-nél metszi) | −90° | negatív képzetes tengely, az origó felé |
| IT1 | −20 → −40 | −90° → −180° | bal alsó síknegyed, $-T/T_i$ aszimptotával |
| D | +20 | +90° | pozitív képzetes tengely, felfelé |
| DT1 | +20 → 0 (véges $T_d/T$ erősítés) | +90° → 0° | felső félkör az origóból $(T_d/T, 0)$-ba |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#1f6fb4, #9e9e9e"
---
xychart-beta
    title "PT1, K = 1: amplitúdó (kék: pontos, szürke: törtvonalas)"
    x-axis "x = ωT, dekádos beosztás" ["0,01", "0,02", "0,05", "0,1", "0,2", "0,5", "1", "2", "5", "10", "20", "50", "100"]
    y-axis "L [dB]" -40 --> 5
    line [0.0, 0.0, 0.0, 0.0, -0.2, -1.0, -3.0, -7.0, -14.1, -20.0, -26.0, -34.0, -40.0]
    line [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, -6.0, -14.0, -20.0, -26.0, -34.0, -40.0]
```

Példa: PT1, $K = 1$, $T = 2$ s, bemenet $4\cos(0{,}5t)$ → $x = 1$, $G = 0{,}5 - j0{,}5$, $A = 1/\sqrt2$ (−3 dB), $\varphi = -45°$ → kimenet $2\sqrt2\cos(0{,}5t - \pi/4)$.

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [SYSTEM-2022-5 – Rendszervizsgálat frekvenciatartományban](../../SYSTEM/SYSTEM-05/SYSTEM-2022-5_Frekvenciafuggveny_Nyquist_es_Bode.md)

- Hőmérő-példa végig a tételen; komplex csúcsértékek, visszaszámolás amplitúdóra és fázisra.
- A $j\omega$-helyettesítés levezetése lépésenként, stabilitási feltétel és integrátor-megjegyzés, mérési eljárás (időkésés → fázis).
- Nyquist és Bode sajátosságai részletesen (atan2, logaritmikus tengely, miért 20 dB, megfeleltetési táblázat).
- PT1: Nyquist-koordináták, félkör-egyenlet, −3 dB, rajzolási szabályok, a hőmérős számpélda négy lépésben, pontos Bode-görbék (amplitúdó és fázis).
- PT2: jellegzetes pontok, rezonanciacsúcs levezetése és példája, három csillapítású Bode-görbe, határeset.
- I és IT1, D és DT1 levezetései, Nyquist-koordinátái, DT1 számpélda (12,04 dB), összevetés.
- Összefoglaló táblázat, feleletépítés, önellenőrző feladatok, eltérő jelölések.
