# NETCOMP-2022-10 – Processzusok kommunikációja, kölcsönös kizárás (lényegkivonat)

> Ismertesse a processzusok kommunikációjára használható módszereket. Ismertesse a problémákat, pl. kölcsönös kizárás és megoldásokat.

## 1. A kommunikáció módszerei

Az IPC (Inter-Process Communication) három feladata: **információcsere**, **erőforrás-megosztás** (ütközés elkerülése), **szinkronizáció** (sorrend).

| | Osztott memória | Üzenetküldés |
|---|---|---|
| Működés | Közös terület mindkét címtérben, memóriaműveletekkel érhető el. | `send` / `receive` egy csatornán (kernel). |
| Költség | Gyors, nincs adatonként rendszerhívás. | Másolás, rendszerhívás. |
| Szinkronizáció | A programnak kell (zár, szemafor). | A blokkoló fogadás megvárja az adatot. |
| Hatókör | Egy gép | Helyben és gépek között is |

Üzenetküldés tervezési kérdései: **címzés** (direkt: `send(B, m)`; indirekt: postaládán át), **blokkolás** (blokkoló/nem blokkoló küldés és fogadás; mindkettő blokkoló = randevú), **pufferelés**, hálózaton **megbízhatóság** (nyugta, újraküldés).

**Konkrét eszközök:** névtelen cső (`pipe`, `ls | sort`), nevesített cső (FIFO), jelzés (signal), üzenetsor, osztott memória (`shm`, `mmap`), socket, RPC, fájl, szemafor/mutex (szinkronizációhoz).

## 2. A problémák

**Versenyhelyzet:** a program helyessége a párhuzamos események sorrendjétől függ. Példa: a `count++` (betölt–növel–visszaír) két szálon → egy növelés elveszhet (5 → 6 a várt 7 helyett). Nyomtatási sor: két processzus ugyanazt az `in` rekeszt olvassa, az egyik fájlneve felülíródik.

**Kritikus szakasz:** a közös erőforrást érintő, védendő műveletsor. **Kölcsönös kizárás:** egyszerre legfeljebb egy processzus lehet benne.

**A jó megoldás négy feltétele:**

1. két processzus nem lehet egyszerre a kritikus szakaszban;
2. nincs feltevés a sebességekről és a CPU-k számáról;
3. a kritikus szakaszon kívüli processzus nem blokkolhat másikat (haladás);
4. senki ne várjon örökké (éhezésmentesség).

További problémák: **tevékeny várakozás** (CPU-pazarlás), **prioritásinverzió**, **elveszett ébresztés**, **holtpont**, éheztetés.

## 3. Megoldások

### Tevékeny várakozással

| Megoldás | Lényeg | Értékelés |
|---|---|---|
| **Megszakítások tiltása** | Belépéskor tilt, kilépéskor engedélyez. | Csak a kernelben, egy CPU-n, rövid szakaszra. |
| **Zárolásváltozó** | `while (lock) ; lock = 1;` | **Hibás:** a vizsgálat és a beállítás nem atomi. |
| **Szigorú váltogatás** | `turn` változó szerint felváltva. | Kizár, de sérti a haladást. |
| **Peterson-algoritmus** | `interested[]` + `turn`: jelzem a szándékot, majd átengedem a másikat. | Helyes két processzusra. |
| **TSL / CAS** | Hardveres atomi „olvas és beállít” utasítás → spinlock. | Helyes, több magon is; rövid szakaszokra. |

```c
void enter_region(int process) {          /* Peterson */
    int other = 1 - process;
    interested[process] = TRUE;
    turn = process;
    while (turn == process && interested[other] == TRUE) ;
}
void leave_region(int process) { interested[process] = FALSE; }
```

**Prioritásinverzió:** az alacsony prioritású L a kritikus szakaszban van, a magas prioritású H tevékenyen vár → L nem kap CPU-t, H örökké pörög. Blokkoló zárnál egy közepes M is okozhatja. Megoldás: **prioritásöröklés**, prioritásplafon.

### Blokkoló megoldások

- **Alvás–ébresztés** (`sleep` / `wakeup`): hibás lehet, mert az ébresztés **elveszhet**, ha a vizsgálat és az elalvás közé kerül.
- **Szemafor** (Dijkstra): egész érték, az elmentett ébresztések száma. **down (P):** ha > 0, csökkenti, különben elalszik; **up (V):** felébreszt egy várót, vagy növeli az értéket. Atomi műveletek. Használat: kölcsönös kizárás (kezdőérték 1), sorrend (0), erőforrás-számlálás (*n*).
- **Mutex:** kétállapotú zár (`lock`/`unlock`), tulajdonosa van. Rokonai: spinlock, olvasó–író zár, **feltételváltozó** (`wait` elengedi a zárat és vár, `signal` ébreszt), gát (barrier).
- **Monitor** (Hoare): nyelvi szintű modul, amelyben egyszerre csak egy processzus lehet aktív; várakozás feltételváltozókkal. Java: `synchronized`, `wait`/`notifyAll`.
- **Üzenetküldés:** közös memória nélkül, elosztott rendszerekben is (MPI, socketek).

**Gyártó–fogyasztó szemaforokkal:**

```c
semaphore mutex = 1, empty = N, full = 0;

void producer(void) {                   void consumer(void) {
    while (TRUE) {                          while (TRUE) {
        item = produce_item();                  down(&full);
        down(&empty);                           down(&mutex);
        down(&mutex);                           item = remove_item();
        insert_item(item);                      up(&mutex);
        up(&mutex);                             up(&empty);
        up(&full);                              consume_item(item);
    }                                       }
}                                       }
```

Az `empty` és a `full` szinkronizál, a `mutex` kölcsönösen kizár. A két `down` sorrendjének felcserélése holtpontot okozhat.

**Klasszikus problémák:** étkező filozófusok (holtpont és livelock veszélye; megoldás: állapottömb + szemaforok, sorszámozás vagy max. négy filozófus), olvasók–írók (több olvasó vagy egy író; éheztetés veszélye), alvó borbély (sorban állás).

| Eszköz | Várakozás | Előny | Hátrány |
|---|---|---|---|
| Megszakítás-tiltás | – | egyszerű | csak kernel, egy CPU |
| Peterson, TSL spinlock | tevékeny | gyors rövid szakaszra | CPU-pazarlás, prioritásinverzió |
| Szemafor | blokkoló | kizárás, sorrend, számlálás | könnyű elrontani a sorrendet |
| Mutex + feltételváltozó | blokkoló | tulajdonos, feltételre várás | a feltételt újra kell ellenőrizni |
| Monitor | blokkoló | nyelvi szinten biztonságos | nyelvi támogatás kell |
| Üzenetküldés | mindkettő | elosztott rendszerben is | másolás, sorrend, hibák |

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [NETCOMP-2022-10 – Processzusok kommunikációja, kölcsönös kizárás és szinkronizáció](../../NETCOMP/NETCOMP-10/NETCOMP-2022-10_Processzusok_kommunikacioja_kolcsonos_kizaras.md)

- Az IPC feladatai a nyomtatási sor példáján; a két modell ábrája; blokkolási kombinációk táblázata, pufferelés, megbízhatóság; IPC-eszközök részletes táblázata és választási példa.
- Versenyhelyzet szekvenciadiagramon, `errno` megjegyzés, a nyomtatási sor példája, kritikus szakasz ábrája.
- Megszakítások tiltásának korlátai; zárolásváltozó hibájának levezetése; szigorú váltogatás kóddal; Peterson helyességének indoklása, felcserélt sorrend ellenpéldája; TSL assembly, XCHG, CAS, memóriasorrend.
- Elveszett ébresztés szekvenciadiagramon; szemafor folyamatábrája; mutex, futex, olvasó–író zár, gát; monitor pszeudokóddal, Hoare és Mesa szemantika.
- Gyártó–fogyasztó üzenetekkel; prioritásinverzió Gantt-diagramon és megoldásai.
- Étkező filozófusok próbálkozásai és teljes megoldása kóddal; olvasók–írók kóddal; alvó borbély kóddal; összehasonlító táblázat; gyakori tévedések; szóbeli próba.
