# SPECALK-2022-5 – Webszolgáltatások, SOA, REST és RPC (lényegkivonat)

> Ismertesse a webszolgáltatások típusait, melyiknek mi a formátuma, lényege, eszköze.
> - Milyen publikus web szolgáltatásokat ismer?
> - Mutassa be a SOA és annak elveinek lényegét
> - Mi a különbség a REST és az RPC között?

## 1. A webszolgáltatás és típusai

**Webszolgáltatás:** hálózaton, webes technológiákkal (HTTP) elérhető szoftverfunkció, amelyet egy másik alkalmazás programból, rögzített szerződés szerint vesz igénybe. A szolgáltató az **üzleti rétegét ajánlja ki**, a kliens a belső megvalósítást (pl. adatbázist) nem ismeri. Platform- és nyelvfüggetlen.

| Típus | Lényeg | Formátum, átvitel | Leírás és eszköz |
|---|---|---|---|
| **SOAP** | Szabványos XML-üzenetek (Envelope → Header, Body, Fault); RPC- és dokumentumstílus | XML, jellemzően HTTP felett | **WSDL** (szolgáltatásleírás), **XSD** (adattípusok), **UDDI** (nyilvántartás); Java: **JAX-WS**, Apache CXF, SoapUI |
| **REST** | Erőforrások azonosítása URI-val, kezelésük egységes HTTP-metódusokkal | HTTP, többnyire JSON (XML is lehet) | **OpenAPI** / Swagger; Java: **JAX-RS** (Jersey), Spring `@RestController`; curl, Postman |
| **XML-RPC** | Eljárásnév + paraméterek | XML, HTTP POST | pl. Python `xmlrpc` |
| **JSON-RPC** | Nevesített metódus hívása, `id` a kérés–válasz párosításához | JSON, HTTP vagy WebSocket | JSON-RPC könyvtárak |
| **gRPC** | Típusos távoli metódusok, generált kliens (stub), streamelés | bináris Protocol Buffers, HTTP/2 | `.proto` fájl, `protoc` |
| **GraphQL** (kiegészítés) | Egy végpont, a kliens lekérdezésben adja meg a kért mezőket | JSON, HTTP | séma, pl. GitHub GraphQL API |

SOAP-üzenet váza:

```xml
<env:Envelope xmlns:env="http://www.w3.org/2003/05/soap-envelope" xmlns:o="https://example.com/orders">
  <env:Header>…</env:Header>
  <env:Body>
    <o:GetOrder><o:OrderId>42</o:OrderId></o:GetOrder>
  </env:Body>
</env:Envelope>
```

## 2. Publikus webszolgáltatások

| Szolgáltatás | Típus | Mire jó? |
|---|---|---|
| MNB árfolyam-szolgáltatás | SOAP (`GetCurrentExchangeRates`) | Aktuális devizaárfolyamok, pl. webshop forintárához. |
| NAV Online Számla | XML-alapú | Számlaadatok kötelező beküldése. |
| GitHub REST API | REST, JSON | Tárolók, felhasználók adatai (`GET /repos/{owner}/{repo}`). |
| Open-Meteo | REST, JSON | Időjárás-előrejelzés koordináták alapján. |
| Facebook Graph API | REST-szerű, JSON | Közösségi adatok. |
| RSS-hírfolyam | XML | Hírek, frissítések egyszerű közzététele. |
| Fizetési átjárók (Stripe, Barion, SimplePay) | REST, JSON | Bankkártyás fizetés. |

## 3. A SOA és elvei

**SOA (szolgáltatásorientált architektúra):** a rendszert az üzleti képességeket nyújtó, jól definiált szerződésű, **lazán csatolt szolgáltatásokból** építjük fel, és az üzleti folyamatokat ezek együttműködéséből (összeállításából) valósítjuk meg. Cél: meglévő rendszerek integrálása, újrafelhasználás, rugalmasság.

**Szereplők:** szolgáltató (provider) → **közzéteszi** a leírását a nyilvántartásban (registry, pl. UDDI); igénylő (consumer) → **megkeresi**, majd a szerződés alapján **kapcsolódik és hív**.

```mermaid
flowchart LR
    P["Szolgáltató"] -- "1. közzététel" --> R[("Nyilvántartás")]
    C["Igénylő"] -- "2. keresés" --> R
    C == "3. kapcsolódás, hívás" ==> P
```

**Elvek:**

| Elv | Lényeg |
|---|---|
| Szabványos szolgáltatási szerződés | A bemenet, kimenet, hibák egységesen leírva (WSDL, OpenAPI). |
| Laza csatolás | Az igénylő csak a szerződéstől függ, a megvalósítás cserélhető. |
| Absztrakció, egységbezárás | A belső logika és adat rejtett. |
| Újrafelhasználhatóság | Egy szolgáltatást több folyamat, rendszer is használ. |
| Autonómia | A szolgáltatás maga felügyeli a működését és erőforrásait. |
| Állapotmentesség | A hívások lehetőleg önállóan feldolgozhatók. |
| Felfedezhetőség, helyfüggetlenség | Leírás és logikai név alapján megtalálható. |
| Összeállíthatóság | Szolgáltatásokból összetett folyamat építhető. |
| Megfelelő szemcsézettség | Értelmes üzleti egységnyi feladat egy hívásban. |

Gyakori integrációs eszköz az **ESB** (vállalati szolgáltatásbusz): üzenetirányítás, formátum-átalakítás, protokollhíd; a pont–pont kapcsolatokat csillagba rendezi.

## 4. REST és RPC különbsége

- **REST** (Representational State Transfer): architekturális stílus. Az **erőforrásokat** tervezzük meg (URI), a műveletet az **egységes HTTP-metódus** adja (GET, POST, PUT, PATCH, DELETE), az eredményt a státuszkód jelzi (200, 201, 404 …). Megkötések: kliens–szerver, **állapotmentesség**, gyorsítótárazhatóság, egységes interfész (HATEOAS), réteges rendszer, (opcionálisan code on demand).
- **RPC** (Remote Procedure Call): a kliens egy **távoli eljárást nevez meg** és paramétereket ad át, mintha helyi függvényt hívna. A művelet neve az üzenetben van, a HTTP csak szállít (gyakran minden POST egy végpontra).

| Szempont | REST | RPC |
|---|---|---|
| Mit tervezünk? | Erőforrásokat | Műveleteket (eljárásokat) |
| Hol a szándék? | HTTP-metódus + URI | Eljárásnév az üzenetben |
| Lekérdezés | `GET /orders/42` | `getOrder(42)` → `POST /rpc {"method":"getOrder",…}` |
| Lemondás | `POST /orders/42/cancellations` | `cancelOrder(42)` |
| HTTP szemantika | Kihasználja (idempotencia, cache, státuszkódok) | Jellemzően csak szállítóként használja |
| Mikor jó? | Nyilvános, böngészhető CRUD-jellegű API | Parancsok, összetett számítás, belső típusos hívás (gRPC) |

```http
GET /orders/42 HTTP/1.1
Accept: application/json
```

```json
{"jsonrpc":"2.0","method":"getOrder","params":{"orderId":42},"id":7}
```

A formátum nem dönt: JSON-t mindkettő használhat.

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [SPECALK-2022-5 – Webszolgáltatások, SOA, REST és RPC](../../SPECALK/SPECALK-05/SPECALK-2022-5_Webszolgaltatasok_SOA_REST_es_RPC.md)

- API, végpont, szolgáltatási szerződés, interakciós stílus, protokoll és formátum elkülönítése; szerializáció.
- A Prog4 szempontjai (programozott csatorna, KKSzB); Java-eszközök táblázata (Spring Web Services, springdoc-openapi, RestClient/WebClient).
- WebSocket, Server-Sent Events, webhook, aszinkron üzenetkezelés (JMS, RabbitMQ, Kafka), `202 Accepted`.
- A REST hat megkötése példákkal; HTTP-metódusok idempotenciája, biztonságos metódus; válaszkódok; Richardson-érettségi modell ábrával; tartalomegyeztetés, ETag, lapozás, verziózás, idempotenciakulcs.
- JSON-RPC részletek (értesítés `id` nélkül), XML-RPC, gRPC stub és az ismételt hívás veszélye.
- Teljes SOAP 1.2 üzenet, Fault, SOAP 1.1 vs 1.2; XSD/WSDL/UDDI/SOAP szerepe; webszolgáltatás-biztonság (DMZ, Basic, mTLS, OAuth 2.0, OIDC, JWT, WS-Security).
- Publikus API-k részletesen, kipróbálható Open-Meteo curl-példa, az előadás példái.
- SOA: kompenzáció, a SOA-kiáltvány értékpárjai, az előadás elvlistája, normalizáció és tartós elérhetőség; ESB ára és pont–pont vs. busz ábra; SOA és mikroszolgáltatások összevetése, Conway-törvény, saga.
- Szóbeli feleletvázlat, visszakérdezések, gyakori tévedések.
