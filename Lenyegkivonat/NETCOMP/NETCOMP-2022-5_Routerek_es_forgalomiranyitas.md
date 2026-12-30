# NETCOMP-2022-5 – Routerek és forgalomirányítás (lényegkivonat)

> Ismertesse a routerek felépítését és feladatát, részletezze a különböző forgalomirányítási megoldásokat.

## 1. A router feladata

A **router** a hálózati rétegben működik, különböző IP-hálózatokat köt össze. A csomag **cél-IP-címe** és a táblája alapján választja ki a kimenő interfészt és a következő ugrást.

- **Útvonalválasztás (routing)** – vezérlési sík: megismeri az elérhető hálózatokat, kiválasztja a legjobb utat, építi az útválasztási táblát (**RIB**).
- **Csomagtovábbítás (forwarding)** – adatsík: a kész táblából (**FIB**) csomagonként kiválasztja a kimenetet, csökkenti a TTL-t, újraszámolja a fejléc ellenőrző összegét, új keretbe teszi a csomagot.
- További feladatok: szórási tartományok elválasztása, ACL (csomagszűrés), NAT, DHCP / DHCP relay, QoS, VPN.

## 2. A router felépítése

Speciális számítógép: CPU, memória, operációs rendszer (pl. Cisco IOS), interfészek.

| Egység | Feladat |
|---|---|
| Bemeneti interfész | Keret fogadása, IP-csomag kinyerése, gyakran itt a továbbítási döntés. |
| Kapcsolómező | A csomag átvitele a bemenetről a kimenetre (közös memória, busz, kapcsolóhálózat). |
| Kimeneti interfész | Sorba állítás, ütemezés, új keret; tele puffernél csomagvesztés. |
| Vezérlőprocesszor | Útválasztó protokollok, konfiguráció, táblák frissítése. |

| Memória (Cisco) | Tartalom |
|---|---|
| **RAM** (felejtő) | Futó IOS, **running-config**, útválasztási és ARP-tábla, pufferek |
| **ROM** | Bootstrap, POST, ROMmon |
| **Flash** | IOS-képfájl |
| **NVRAM** | **startup-config** |

```mermaid
flowchart LR
  subgraph VS["Vezérlési sík"]
    RP["Útválasztó protokollok,<br/>statikus utak"] --> RIB["RIB"]
  end
  subgraph AS["Adatsík"]
    IN["Bemenet"] --> LK["Keresés a FIB-ben"] --> SF["Kapcsolómező"] --> OUT["Kimeneti sor, kimenet"]
  end
  RIB --> FIB["FIB"]
  FIB -.-> LK
```

## 3. Forgalomirányítási megoldások

### Hogyan kerül útvonal a táblába?

| Megoldás | Működés | Mikor? |
|---|---|---|
| **Közvetlenül csatlakozó** | A beállított interfész hálózata automatikusan bekerül. | Helyi hálózatok |
| **Statikus** | Kézzel megadott prefix + következő ugrás; kiszámítható, nincs protokollforgalom, de nem követi a változást. | Egy kijáratú telephely, tartalék út (lebegő statikus) |
| **Dinamikus** | A routerek protokollal osztják meg az információt, változáskor újraszámolnak. | Nagyobb, változó hálózat |

**Alapértelmezett útvonal:** 0.0.0.0/0, akkor nyer, ha nincs konkrétabb találat.

### Az algoritmusok osztályozása

- **Nem adaptív:** statikus táblák, **elárasztás** (minden kimenetre küld; robusztus, de nagy forgalom), véletlen továbbítás.
- **Adaptív:** a változásra reagál – **központosított** (egy vezérlő számol), **elszigetelt** (csak helyi információ: forró krumpli, fordított tanulás), **elosztott** (a szomszédok információt cserélnek – ez a mai gyakorlat).

### Dinamikus protokollok

Az **autonóm rendszeren (AS)** belül **IGP** (RIP, OSPF, EIGRP, IS-IS), AS-ek között **EGP** (BGP).

**Távolságvektor – RIP:** a szomszédoktól a távolságokat kapja, Bellman–Ford-elv szerint számol: *d(cél) = min (c(szomszéd) + d_szomszéd(cél))*. Metrika: **ugrásszám**, max. 15 (16 = elérhetetlen); 30 mp-es időszakos frissítés. RIPv1 osztályos, RIPv2 osztály nélküli. Gond: **végtelenig számolás**; ellenszer: split horizon, poison reverse, kiváltott frissítés, hold-down.

**Kapcsolatállapot – OSPF:** Hello-val felderíti a szomszédokat, **LSA**-kat áraszt a saját kapcsolatairól, minden router azonos topológiai adatbázist (LSDB) épít, és **Dijkstra**-algoritmussal legrövidebbút-fát számol. Metrika: **költség** (sávszélesség alapján). Területekre bontható (0 = gerinc). Gyors konvergencia, nyílt szabvány.

**EIGRP:** Cisco, fejlett távolságvektor, DUAL-algoritmus, tartalék út (feasible successor), metrika: sávszélesség + késleltetés.

**Útvonalvektor – BGP:** AS-ek között, a prefixhez az érintett AS-ek sorát (AS_PATH) is hirdeti (hurokmegelőzés); a döntésben az üzleti szabályok is számítanak; TCP 179-en fut.

| | RIP | OSPF | EIGRP | BGP |
|---|---|---|---|---|
| Típus | IGP, távolságvektor | IGP, kapcsolatállapot | IGP, fejlett távolságvektor | EGP, útvonalvektor |
| Algoritmus | Bellman–Ford | Dijkstra | DUAL | szabályalapú |
| Metrika | ugrásszám | költség | sávszélesség + késleltetés | útvonaljellemzők |
| AD (Cisco) | 120 | 110 | 90 | 20 / 200 |

### Melyik útvonal nyer?

1. **Metrika** – egy protokollon belül a legjobb út.
2. **Adminisztratív távolság** – ugyanarra a prefixre több forrás esetén a megbízhatóbb (kisebb): közvetlen 0, statikus 1, EIGRP 90, OSPF 110, RIP 120.
3. **Leghosszabb egyező prefix** – továbbításkor a legpontosabb illeszkedő bejegyzés. Pl. 10.20.30.42 → a 10.20.30.0/24 nyer a /16, /8 és 0.0.0.0/0 előtt.

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [NETCOMP-2022-5 – Routerek és forgalomirányítás](../../NETCOMP/NETCOMP-05/NETCOMP-2022-5_Routerek_es_forgalomiranyitas.md)

- Routertípusok, interfészek; Cisco IOS indulási folyamatábra; running- és startup-config.
- Kidolgozott példa két Ethernet-hálózat között (ARP, TTL, keretcsere), miért nem kell protokoll.
- `show ip route` kimenet értelmezése; lebegő statikus útvonal és szabályalapú útválasztás (PBR).
- Útválasztó algoritmusok elvárt tulajdonságai, osztályozási ábra és táblázat.
- RIP időzítői, a végtelenig számolás lépésenkénti táblázata; OSPF működése folyamatábrán, Hello/Dead, LSA, költségszámítás, wildcard maszk, DR/BDR, IS-IS; OSPF vs. RIP döntési példa ábrával.
- EIGRP és BGP részletesen (eBGP/iBGP), konvergencia; teljes összehasonlító táblázat; AD-táblázat, ECMP; leghosszabb prefix példatáblázat.
- Gyakori tévedések, szóbeli próba.
