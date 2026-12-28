# SPECALK-2022-5 – Webszolgáltatások, SOA, REST és RPC

> Ismertesse a webszolgáltatások típusait, melyiknek mi a formátuma, lényege, eszköze.
> - Milyen publikus web szolgáltatásokat ismer?
> - Mutassa be a SOA és annak elveinek lényegét
> - Mi a különbség a REST és az RPC között?

**A felelet váza:**

1. a webszolgáltatás lényege, miért kell: üzleti réteg kiajánlása, nincs közvetlen adatbázis-hozzáférés;
2. típusok, formátumok és eszközök (JAX-WS és SOAP, JAX-RS és REST, XML-RPC, JSON-RPC, gRPC, GraphQL, aszinkron üzenetsor);
3. REST: megkötések, HTTP-metódusok, válaszkódok, érettségi szintek; RPC; a különbség;
4. SOAP-üzenet, WSDL, XSD, UDDI, kliensgenerálás, biztonság;
5. publikus szolgáltatások;
6. SOA: cél, kiáltvány, szereplők, elvek, ESB, SOA és mikroszolgáltatások.


## A hivatalos tétel kérdései

1. Ismertesd a webszolgáltatások típusait, lényegét, formátumát és eszközeit!
2. Milyen publikus webszolgáltatásokat ismersz?
3. Mi a SOA lényege, és milyen elvekre épül?
4. Mi a különbség a REST és az RPC között?

## 1. Mi a webszolgáltatás?

A **webszolgáltatás** olyan webes technológiákkal hálózaton elérhető szoftverfunkció, amelyet egy másik alkalmazás meghatározott szabályok szerint, programból tud igénybe venni. Például egy webshop a Magyar Nemzeti Bank szolgáltatásától kérhet árfolyamot. A webshopnak ismernie kell a kérés és a válasz formáját, az MNB belső adatbázisának szerkezetét viszont nem.

Az **API** (Application Programming Interface) az a programozási felület, amelyen keresztül egy szoftver képességei használhatók. Egy helyi könyvtárnak is van API-ja. A **webes API** hálózaton, webes technológiákkal érhető el. A **végpont** (endpoint) az a konkrét elérési hely, ahová a kliens a kérését küldi.

### Miben kell megállapodnia a két félnek?

| Kérdés | Fogalom | Példa |
|---|---|---|
| Milyen képességet kínál a szerver? | Szolgáltatás | Egy rendelés adatainak lekérdezése |
| Mit és milyen szabályok szerint kérhetek? | Interfész, szolgáltatási szerződés | Milyen azonosító kell, milyen mezőket vagy hibát kapok? |
| Hogyan fejezem ki a szándékomat? | Interakciós stílus | Erőforrást kérek le, vagy távoli eljárást hívok |
| Hogyan váltunk üzenetet? | Kommunikációs protokoll | HTTP, jellemzően TLS-sel védve (HTTPS) |
| Hogyan kódoljuk az adatot? | Adatformátum | JSON, XML vagy bináris Protocol Buffers |

**A legfontosabb különbségtétel.** A SOA a teljes rendszer szolgáltatásokra bontásáról szól. A REST architekturális stílus, az RPC távoli művelethívási modell. A SOAP az üzenetek szerkezetére és feldolgozására ad szabályokat. Ezért egy SOA-rendszerben többféle interfész működhet együtt, és SOAP-üzenetben RPC-hívás is továbbítható.

### Típusok, formátumok és eszközök

| Megközelítés | Lényege | Üzenet és továbbítás | Leírás, fejlesztői eszköz |
|---|---|---|---|
| REST-alapú webes API | Azonosított erőforrások egységes kezelése | HTTP, gyakran JSON, de XML, kép vagy más formátum is lehet | OpenAPI, Swagger UI, Spring Web, curl |
| SOAP | Szabványos XML-üzenetek feldolgozása | SOAP Envelope, gyakran HTTP felett | WSDL, XSD, SoapUI, Apache CXF |
| XML-RPC | Eljárásnév és paraméterek küldése | XML, HTTP POST | Például Python `xmlrpc.client` |
| JSON-RPC 2.0 | Nevesített művelet hívása, kérés és válasz összerendelése | JSON, például HTTP vagy WebSocket felett | JSON-RPC könyvtár, HTTP esetén curl |
| gRPC | Típusosan definiált távoli metódusok, akár üzenetfolyamokkal | Tipikusan bináris Protocol Buffers, HTTP/2 | `.proto` fájl, protoc, generált klienskód |

A **JSON** kulcs–érték párokat, tömböket és egyszerű értékeket ábrázol. Az **XML** egymásba ágyazott elemeket, attribútumokat és névtereket használ. A **szerializáció** az alkalmazás adatainak továbbítható alakra hozása, a **deszerializáció** a visszaalakítás. Ugyanaz a rendelés mindkét szöveges formában elküldhető.

```json
{"id": 42, "status": "PAID"}
```

```xml
<order id="42"><status>PAID</status></order>
```

A formátum önmagában kevés a működés megértéséhez. JSON-t REST és RPC is használhat, és egy tetszőleges XML-dokumentum még nem SOAP-üzenet.

**A Programozás 4 előadás szerint mire jó a webszolgáltatás?**

- **Programozott csatorna** két alkalmazás között: az egyik az **üzleti rétegét ajánlja ki** a másiknak.
- A kliens a szolgáltatási szerződést ismeri. Így a háttérben átalakítható az adatbázis, amíg a vállalt viselkedés és üzenetformátum megmarad.
- Különböző nyelveken készült kliensek is csatlakozhatnak, ha ugyanazt a protokollt, formátumot és mezőjelentést használják.
- Adatszolgáltatásra és adatbeküldésre is használható. Állami példák:
  - a **NAV Online Számla**,
  - a **KKSzB** (Kormányzati Központi Szolgáltatási Busz), amely a nyilvántartások közötti üzeneteket zárt borítékként, HTTPS felett továbbítja.

**Java-eszközök:**

| Technológia | Mire? | Megjegyzés |
|---|---|---|
| **JAX-WS** (Jakarta XML Web Services) | SOAP-szolgáltatás és -kliens | A WSDL-ből osztályok generálhatók, és fordítva (Apache CXF: `wsdl2java`, `java2ws`). Tesztelés SoapUI-jal. |
| **JAX-RS** (Jakarta RESTful Web Services) | REST-végpontok annotációkkal (`@Path`, `@GET`, `@Produces`) | A megvalósítások például a Jersey és a RESTEasy. A formátum nem rögzített, JSON és XML is lehet. |
| **Spring Web MVC** | `@RestController`, `@GetMapping`, `ResponseEntity` | Lásd Prog5 09. tétel. Kliens oldalon `RestClient`, `WebClient` vagy deklaratív HTTP-interfész. |
| **Spring Web Services** | szerződés-első (*contract-first*) SOAP | előbb az XSD és a WSDL, aztán a kód |
| **springdoc-openapi** | OpenAPI-leírás és Swagger UI generálása a controllerekből | |

**További eszközök az alkalmazások összekapcsolására**

| Típus | Lényege | Mikor? |
|---|---|---|
| **GraphQL** | Gyakran egy végpontot használ. A kliens egy **lekérdezésben** pontosan megadja, milyen mezőket kér. Ez csökkentheti a felesleges adatátvitelt. Erős típusrendszer (séma). | Sokféle kliens eltérő adatigénnyel, például mobil és web. Nyilvános példa a GitHub GraphQL API-ja. |
| **WebSocket** | Tartós, kétirányú kapcsolat egy HTTP-kézfogás után | chat, élő értesítés, játék |
| **Server-Sent Events** | A kliens HTTP-kérést nyit, a szerver ezen a válaszon belül küldhet újabb eseményeket. | élő állapotjelzés a böngészőben |
| **Webhook** | A szolgáltató eseménykor új HTTP-kérést küld a fogadó előre megadott URL-jére. | fizetési értesítés a webshop szerverének |
| **Aszinkron üzenetkezelés** | A közvetítő pufferelhet, így a küldő és a fogyasztó időben elválhat. A JMS egy API, a RabbitMQ üzenetközvetítő, a Kafka eseményfolyamok kezelésére szolgál. | Rendelések feldolgozása. Egy sor átmeneti csúcsot elnyelhet, de tartós túlterhelésnél nő az elmaradás. |

**Mire vár a kliens?** Szinkron lekérdezésnél a válasz maga az eredmény. Hosszú feldolgozásnál egy HTTP API azonnal visszaadhat `202 Accepted` választ és egy állapotlekérdező címet. A feladat átvétele még nem jelent sikeres teljesítést.

## 2. REST és RPC ugyanazon a feladaton

A webshopban a 42-es rendelés állapotára vagyunk kíváncsiak. A két alábbi, szemléltető API ugyanazt az üzleti kérdést válaszolja meg. Figyeld meg, **hol található a kérésben a végrehajtandó művelet**.

### REST – melyik erőforrást szeretném elérni?

A **REST** (Representational State Transfer) elosztott rendszerekre vonatkozó architekturális stílus. Az **erőforrás** az, amit azonosítunk, például egy konkrét rendelés. A **URI** az erőforrás azonosítója. A **reprezentáció** az az adat, amelyet az erőforrás állapotáról átadunk, például egy JSON-dokumentum.

```http
GET /orders/42 HTTP/1.1
Host: api.example.com
Accept: application/json
```

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 66

{"id":42,"status":"PAID","links":{"invoice":"/orders/42/invoice"}}
```

A `GET` jelenti a lekérést, az `/orders/42` azonosítja a rendelést. Az `Accept` jelzi, milyen formátumot fogad a kliens, a `Content-Type` a küldött tartalom formátumát adja meg. A válaszban található hivatkozással a kliens elérheti a számlát.

### A REST hat megkötése

1. **Kliens–szerver szétválasztás.** A kliens kezeli például a megjelenítést, a szerver az üzleti szabályokat és az adattárolást. Ugyanazt a felületet webes és mobilkliens is használhatja.
2. **Állapotmentes kommunikáció.** Minden kérés tartalmazza a megértéséhez szükséges információt, például az azonosítót és a szükséges hitelesítési adatot. A szerver tárolhat rendeléseket. A kérés értelmezése viszont nem függhet attól, hogy egy korábbi kérésben melyik rendelést választottam ki.
3. **Gyorsítótárazhatóság.** A válaszból megállapítható, hogy újra felhasználható-e. Egy nyilvános termékkép sokáig tárolható, egy személyes rendelésnél szigorúbb szabályok kellenek.
4. **Egységes interfész.** Az erőforrások azonosíthatók, reprezentációkon keresztül kezelhetők, az üzenetek önmagukban értelmezhetők, a következő lépésekhez pedig a szerver hivatkozásokat vagy vezérlőelemeket ad. Ez utóbbi a hipermédia elve (HATEOAS), például a számlára mutató link.
5. **Réteges rendszer.** A kliens és a kiszolgáló közé átjáró, terheléselosztó vagy gyorsítótár kerülhet anélkül, hogy a kliensnek ismernie kellene a teljes belső felépítést.
6. **Igény szerint letölthető programkód** (code on demand, opcionális). A szerver futtatható kóddal, például JavaScripttel bővítheti a kliens képességeit.

A Prog5 előadás (`09_spring_rest.pdf`, 3–4. o.) az első ötöt sorolja fel, az egységes interfész négy tervezési elvével (azonosítás, manipuláció reprezentáción át, önleíró üzenet, hipermédia).

### HTTP-műveletek és gyakori vizsgakérdések

| Kérés | Jelentés a példában | Idempotens? |
|---|---|---|
| `GET /orders/42` | A rendelés lekérése | Igen |
| `POST /orders` | A beküldött adatok feldolgozása, itt új rendelés létrehozása | Általában nincs rá garancia |
| `PUT /orders/42` | A megadott címen az állapot létrehozása vagy teljes lecserélése, ha az API engedi | Igen |
| `PATCH /orders/42` | Módosítások alkalmazása, például a cím javítása | A módosítástól függ |
| `DELETE /orders/42` | Az adott erőforrás elérhetőségének megszüntetése | Igen |

**Idempotens** az a művelet, amelynek többszöri azonos végrehajtása ugyanazt a szándékolt szerveroldali hatást eredményezi, mint az egyszeri végrehajtás. Az első törlésre kaphatok `204`-et, a másodikra `404`-et. A rendelés mindkét kérés után hiányzik. A darabszám beállítása 3-ra idempotens, a darabszám növelése 3-mal nem az.

A **biztonságos** (safe) HTTP-metódussal a kliens nem kér állapotváltozást. A GET ilyen, a DELETE idempotens, de nem biztonságos ebben az értelemben. A CRUD (létrehozás, olvasás, módosítás, törlés) és a HTTP között csak tipikus megfeleltetések vannak. A POST például feldolgozást is kezdeményezhet.

**Válaszkódok.** A `200 OK` sikeres feldolgozást, a `201 Created` létrehozást, a `204 No Content` választest nélküli sikert jelent. A `400` hibás kérés, a `401` hiányzó vagy érvénytelen hitelesítés, a `403` megtagadott hozzáférés, a `404` nem található erőforrás, az `500` belső szerverhiba.

A **Richardson-féle érettségi modell** azt szemlélteti, hogyan jelenhetnek meg egy HTTP API-ban az erőforrások, a HTTP saját műveletei, majd a továbblépést irányító hivatkozások.

```mermaid
flowchart BT
    L0["0. szint – RPC HTTP felett<br/>egy végpont, minden POST<br/>(POST /rpc {method: getOrder})"] --> L1["1. szint – erőforrások<br/>külön URI erőforrásonként<br/>(/orders/42), de még mindig POST"]
    L1 --> L2["2. szint – HTTP-igék és státuszkódok<br/>GET, POST, PUT, DELETE;<br/>200, 201, 404"]
    L2 --> L3["3. szint – hipermédia (HATEOAS)<br/>a válasz linkjei mutatják<br/>a lehetséges továbblépést"]
    classDef rpc fill:#fde2c8,stroke:#c0392b,color:#000
    classDef rest fill:#d4edda,stroke:#1e8449,color:#000
    class L0 rpc
    class L2,L3 rest
```

A 0. szintre példa az egyetlen végponton POST-tal elérhető RPC. A 3. szint az egységes interfész hipermédiafeltételét szemlélteti. A skála önmagában nem vizsgálja a REST összes követelményét, például az állapotmentességet.

**További jó gyakorlatok és fogalmak:**

- **Tartalomegyeztetés.** Az `Accept` a kliens által elfogadott válaszformátumokat jelzi. A szerver a rendelkezésére álló változatokból választ. Ha nincs megfelelő, adhat `406 Not Acceptable` választ. Ha magát a beküldött tartalmat nem támogatja, például XML-t kap, de csak JSON-t dolgoz fel, akkor `415 Unsupported Media Type` a megfelelő jelzés.
- **További gyakori kódok:**
  - `409 Conflict` (ütközés, például már létező azonosító),
  - `422 Unprocessable Content` (szintaktikailag jó, de érvénytelen adat),
  - `405 Method Not Allowed`,
  - `429 Too Many Requests` (hívási korlát),
  - `503 Service Unavailable`.
- **Gyorsítótárazás:** a `Cache-Control`, valamint az `ETag` és az `If-None-Match` (feltételes GET, `304 Not Modified`). Optimista ütközéskezelésre az `If-Match` (`412 Precondition Failed`).
- **Lapozás és szűrés:** `GET /orders?status=PAID&page=2&size=20`. Itt a szűrőt és a lapozást lekérdezési paraméterekkel adjuk meg. Részleges válaszhoz az előadás (`09_spring_rest.pdf`, 7. o.) a mezőválasztást (`GET /products/10?fields=productImage`) és a bájttartományt kérő `Range` fejlécet is említi.
- **Verziózás:** az útvonalban (`/v2/orders`), lekérdezési paraméterben (`/orders/42?version=2`), saját fejlécben vagy médiatípusban (`09_spring_rest.pdf`, 6. o.). Inkompatibilis változásnál az átállást segítheti a párhuzamos üzemeltetés. A Prog4 SOA-előadás (`09.pdf`, 14. o.) is külön diát szán a szolgáltatások verziózására.
- **Idempotenciakulcs.** Rendelés létrehozásakor a szerver elmentheti a klienshez és az adott művelethez tartozó egyedi kulcsot az eredménnyel együtt. Ha a válasz elveszett, a kliens ugyanazzal a kulccsal és tartalommal próbálkozik újra. A szerver a megőrzési időn belül felismeri az ismétlést. A párhuzamos próbálkozásokat is össze kell hangolnia, eltérő tartalomnál pedig jeleznie kell az ütközést. A fejléc önmagában semmit sem garantál.

### RPC – melyik eljárást akarom meghívni?

Az **RPC** (Remote Procedure Call) során a kliens egy másik folyamatban, gyakran másik gépen végrehajtandó műveletet nevez meg, paramétereket ad át, majd eredményt vagy hibát kap. JSON-RPC esetén egy lehetséges HTTP-kérés a következő.

```http
POST /rpc HTTP/1.1
Host: api.example.com
Content-Type: application/json
Content-Length: 68

{"jsonrpc":"2.0","method":"getOrder","params":{"orderId":42},"id":7}
```

A válasz törzse például ilyen lehet.

```json
{"jsonrpc":"2.0","result":{"id":42,"status":"PAID"},"id":7}
```

A `method` a távoli eljárás neve, a `params` a paramétereket tartalmazza. A **42** a rendelés azonosítója, a **7** a kérésé. A szerver azért küldi vissza a 7-et, hogy a kliens több párhuzamos hívásnál is tudja, melyik kéréshez tartozik a válasz. Sikertelenség esetén a `result` helyén `error` objektum érkezik.

**Mi történik, ha a kérésből elhagyom az `id` mezőt?** Az érvényes JSON-RPC 2.0 kérés ilyenkor értesítés (*notification*). A szerver erre hiba esetén sem küld JSON-RPC-választ. A `getOrder` eredményére váró kliensnek ezért szüksége van az `id` mezőre. Ez az azonosító csak a párosítást szolgálja, az ismételt végrehajtást nem akadályozza meg.

XML-RPC-nél hasonló információ kerül XML-be, például a `methodName` elembe kerül a művelet neve. gRPC-nél egy szerződésből generált kliensoldali helyettesítő objektum (**stub**) végzi a hálózati hívást. A kód helyi metódushívásra hasonlít, de a hálózat késhet vagy megszakadhat. Ha egy rendelés létrehozásakor elvész a válasz, a művelet már végbemehetett. Az ismétlés ilyenkor kettős rendeléshez vezethet.

### Mit mondjak, ha csak a különbséget kérdezik?

| Szempont | REST HTTP felett | RPC |
|---|---|---|
| Mit tervezek meg? | Erőforrásokat és kapcsolataikat | Meghívható műveleteket és paramétereiket |
| Hol jelenik meg a szándék? | Az egységes metódus és az erőforrás együtt jelöli | Az alkalmazás által definiált eljárás neve jelöli |
| Rendelés lekérdezése | `GET /orders/42` | `getOrder(42)` |
| Rendelés lemondása | Például `POST /orders/42/cancellations`, lemondási kérelem létrehozása | `cancelOrder(42)` |
| Mikor kézenfekvő? | Böngészhető katalógus, dokumentumok, rendelések | Összetett számítás, parancs, típusos belső szolgáltatáshívás |

A végpontok száma, a POST használata vagy a JSON formátum önmagában nem dönti el, melyik megközelítést látjuk. Az RPC sem szükségszerűen gyorsabb. A teljesítményt az üzenetméret, a kódolás, a hálózat és a hívások száma együtt befolyásolja.

## 3. SOAP – hogyan épül fel egy szabványos üzenet?

A **SOAP** XML-alapú üzenetküldési protokoll. Meghatározza az üzenet felépítését és feldolgozását. Gyakran HTTP viszi át a SOAP-üzenetet. Távoli művelethívás mellett teljes üzleti dokumentumot, például megrendelést is küldhetünk vele.

**Példa teljes SOAP 1.2 üzenetre** a fiktív webshopban. Az `env` névtér a SOAP-é, az `o` a webshop saját elemeit jelöli.

```xml
<env:Envelope xmlns:env="http://www.w3.org/2003/05/soap-envelope"
              xmlns:o="https://example.com/orders">
  <env:Header>
    <o:RequestId>7</o:RequestId>
  </env:Header>
  <env:Body>
    <o:GetOrder>
      <o:OrderId>42</o:OrderId>
    </o:GetOrder>
  </env:Body>
</env:Envelope>
```

- **Envelope** – a teljes SOAP-üzenetet körülvevő kötelező gyökérelem.
- **Header** – opcionális fejléc, például a kérés nyomon követéséhez szükséges azonosítóval. A SOAP-fejléc az XML része, különbözik a HTTP fejléceitől.
- **Body** – kötelező törzs, ebben van a tényleges tartalom, itt a rendelés lekérésére vonatkozó kérés.
- **Fault** – SOAP 1.2-ben hibaüzenetnél ez a `Body` egyetlen közvetlen gyermekeleme. A `Code` a géppel értelmezhető hibakód, a `Reason` az embernek szóló indoklás. A `Detail` opcionális alkalmazásspecifikus adatokat adhat.

Az előadás JAX-WS-példája (`08.pdf`, 4. o.) SOAP 1.1-es névteret (`http://schemas.xmlsoap.org/soap/envelope/`) használ. A két változat névtere és hibaszerkezete eltér, a boríték–törzs felépítés azonos.

### SOAP, WSDL, XSD, UDDI – melyik mire való?

| Fogalom | Milyen kérdésre válaszol? | Szerep |
|---|---|---|
| **XSD** (XML Schema Definition) | Milyen adat érvényes? | XML-elemek, típusok és korlátozások leírása. Például a rendelésazonosító pozitív egész. |
| **WSDL** (Web Services Description Language) | Mit, hogyan és hol hívhatok? | XML-alapú szolgáltatásleírás. Műveletek, üzenetek, protokollhoz kötés és konkrét végpontok. Klienskód generálható belőle. |
| **UDDI** (Universal Description, Discovery and Integration) | Hol találok megfelelő szolgáltatást? | A szolgáltatások közzétételére és keresésére szolgáló klasszikus nyilvántartási szabvány. |
| **SOAP** | Mit küldünk a tényleges híváskor? | A kérés, válasz és hiba üzenetszerkezetét szabályozza. |

Ha már ismerem az MNB szolgáltatásleírásának címét, közvetlenül letölthetem a WSDL-t. Nincs szükség külön UDDI-keresésre. A leírásból elkészített kliens állítja össze a tényleges SOAP-üzenetet.

HTTP-alapú API-knál az **OpenAPI** dokumentum leírhatja az útvonalakat, metódusokat, paramétereket, adatmodelleket és válaszokat JSON vagy YAML formában. A **Swagger UI** ebből interaktív dokumentációt jelenít meg. A dokumentáció formátuma és a hálózaton küldött üzleti adat formátuma eltérhet.

**Biztonság** (Programozás 4):

- **DMZ** (demilitarizált zóna): a kívülről elérhető szolgáltatás hálózatilag le van választva a belső alkalmazás- és adatbázis-szervertől, köztük tűzfalak állnak.
- **Azonosítás és hozzáférés.** A hitelesítés azt tisztázza, ki a hívó. A jogosultságellenőrzés azt dönti el, milyen műveletet végezhet az adott erőforráson.
  - A HTTP Basic felhasználónevet és jelszót továbbít, ezért védett csatorna kell hozzá.
  - Egy munkamenet-azonosító egy korábbi bejelentkezéshez kapcsolhatja a kérést. Szerveroldali munkamenettől függő párbeszédnél külön vizsgálni kell a REST állapotmentességét.
  - Kölcsönös TLS esetén a kliens is tanúsítvánnyal azonosíthatja magát.
  - Az OAuth 2.0 hozzáférés engedélyezésére szolgál. A ráépülő OpenID Connect a felhasználó hitelesítését is leírja. A JWT tokenformátum, egy OAuth-hozzáférési token más formátumú is lehet.
- **Technikai felhasználó vagy végfelhasználó:** a szolgáltatás egy rendszert azonosít („technical user”), vagy a hívó mögötti konkrét felhasználót („user service auth”).
- **SOAP esetén** a **WS-Security** az üzenetszinten tesz lehetővé aláírást és titkosítást. Így a védelem az üzenettel együtt utazik, közvetítőkön át is. A TLS csak két pont között véd.

## 4. Publikus webszolgáltatások – három valós példa

A **publikus API** külső fejlesztők számára is hozzáférhető, dokumentált felület. Lehet regisztrációhoz, API-kulcshoz, díjhoz vagy hívási korláthoz kötve. A nyilvános dokumentációból nem következik, hogy minden adat nyilvános.

| Szolgáltatás | Mit adok meg? | Mit kapok, mire használom? |
|---|---|---|
| [MNB árfolyam-szolgáltatás](https://www.mnb.hu/letoltes/soap-service-fogyasztasa-php.pdf) | A SOAP-klienssel meghívom a `GetCurrentExchangeRates` műveletet. | A `GetCurrentExchangeRatesResult` mezőben az aktuálisan közzétett árfolyamokat. Egy webshop ezekkel tájékoztató forintárat számolhat. |
| [GitHub REST API](https://docs.github.com/en/rest/repos/repos#get-a-repository) | `GET https://api.github.com/repos/octocat/Hello-World` | Egy tároló metaadatait JSON-ban, például a nevét és leírását. Egy portfólióoldal megjelenítheti ezeket. |
| [Open-Meteo](https://open-meteo.com/en/docs) | Földrajzi koordinátákat és a kért időjárási adatot. | Például óránkénti hőmérsékleteket és időpontokat JSON-ban. Egy alkalmazás grafikont rajzolhat belőlük. |

**Az előadás példái** (Programozás 4, `08.pdf` 6. o. és `09.pdf` 9., 12–13. o.):

- a **Facebook Graph API** (REST-szerű, JSON),
- a Google Picasa (megszűnt),
- **RSS-hírfolyam** (XML, egyszerű „speciális” szolgáltatás),
- egy SOAP-os online számológép és hőmérséklet-átváltó a WSDL-jével (gyakorló példák, nem éles üzleti szolgáltatások),
- a **NAV Online Számla** (strukturált számlaadatok továbbítása XML-ben),
- a **KKSzB** állami szolgáltatásbusz,
- a **bankkártyás fizetés** (fizetési átjáró, például Stripe, Barion, SimplePay).

**Kipróbálható példa** Pécs környékének óránkénti hőmérséklet-előrejelzésére.

```bash
curl "https://api.open-meteo.com/v1/forecast?latitude=46.07&longitude=18.23&hourly=temperature_2m"
```

A `latitude` és a `longitude` választja ki a helyet. A `hourly` paraméterben adjuk meg a kért adatsort. A válaszban az `hourly.time` és a `hourly.temperature_2m` tömb azonos sorszámú elemei tartoznak össze. A mértékegységet a válasz `hourly_units` mezőjéből olvashatjuk ki.

## 5. SOA – hogyan működnek együtt a szolgáltatások?

A **SOA** (Service-Oriented Architecture, szolgáltatásorientált architektúra) olyan rendszertervezési megközelítés, amelyben az üzleti képességeket jól meghatározott szerződéssel rendelkező, lazán csatolt szolgáltatások biztosítják. Az összetett üzleti folyamatokat ezek együttműködésével valósítjuk meg.

**Példa.** A webshop rendeléskezelője lefoglaltatja a terméket a készletszolgáltatással, fizetést kér a fizetési szolgáltatástól, majd siker esetén számlát állíttat ki. Ha a fizetés meghiúsul, a készletfoglalást fel kell oldani. Ezt a korábbi lépés üzleti hatását ellensúlyozó műveletet **kompenzációnak** nevezzük.

### A klasszikus modell szereplői és lépései

1. **Közzététel (publish).** A szolgáltató (provider) megvalósítja például a számlázást, majd közzéteszi a leírását egy szolgáltatásnyilvántartásban (registry, broker).
2. **Keresés (find).** Az igénybe vevő (consumer, requester) a nyilvántartásban megkeresi a megfelelő szolgáltatás leírását és címét.
3. **Kapcsolódás és hívás (bind, invoke).** Az igénybe vevő a szerződés alapján kapcsolódik a szolgáltatóhoz és kéri a számla kiállítását.

A nyilvántartás a megtalálást segíti. A tényleges üzleti kérésnek nem kell áthaladnia rajta. A három szerep jól szemlélteti a klasszikus modellt, de rögzített cím és ismert szerződés esetén is megvalósítható SOA.

```mermaid
flowchart LR
    P["Szolgáltató<br/>(provider)<br/>például számlázó"] -- "1. közzététel (publish)<br/>WSDL, végpont" --> R[("Nyilvántartás<br/>(registry, broker)<br/>UDDI")]
    C["Igénylő<br/>(consumer)<br/>például webshop"] -- "2. keresés (find)" --> R
    R -. "leírás, cím" .-> C
    C == "3. kapcsolódás és hívás (bind, invoke)<br/>SOAP / REST" ==> P
```

*A három szereplő a klasszikus SOA-háromszögben. Az előadás a nyilvántartást „névszolgáltatónak” nevezi. A tényleges hívás közvetlenül a szolgáltatóhoz megy, nem a nyilvántartáson át.*

**A SOA-kiáltvány** (*SOA Manifesto*, 2009) értékei, amelyeket az előadás „célként” sorol fel. Mindegyik pár elejét fontosabbnak tartjuk, de a második részt sem dobjuk el:

| Fontosabb | mint |
|---|---|
| az üzleti érték | a technikai stratégia |
| a stratégiai célok | a projekt-specifikus előnyök |
| a szolgáltatások eleve biztosított együttműködési képessége | az egyedi integráció |
| a megosztott szolgáltatások | a specifikus célú megvalósítások |
| a rugalmasság | az optimalizálás |
| az evolúciós finomítás | a kezdeti tökéletesség |

Az előadás (`09.pdf`, 4. o.) és a `SPECALK_5.pdf` 2. oldala „konfigurációs integrációt” említ. A [SOA-kiáltvány harmadik értékpárja](https://patterns.arcitura.com/wp-content/uploads/2019/03/Annotated_SOA_Manifesto.pdf#page=3) (*intrinsic interoperability over custom integration*) az eleve együttműködésre tervezett szolgáltatásokat részesíti előnyben. Ha például a webshop és a bolti rendszer is ugyanazt a számlázási felületet használhatja, nem kell mindkettőhöz külön adatátalakítót írni.

Az előadás SOA-elvlistája (`09.pdf`, 7. o.: szolgáltatásreferenciák autonómiája, szabványos formátum, helyfüggetlen láthatóság, tartósság, absztrakció, autonómia, állapotmentesség, szemcsézettség, normalizáció, megtalálhatóság, újrahasznosíthatóság, beburkolás) a szolgáltatások tervezését segíti. A következő táblázat példákkal magyarázza az elveket. A „beburkolás” az egységbezárást jelenti.

### Az elvek magyarázattal

| Elv | Jelentés és példa |
|---|---|
| **Egységes szolgáltatási szerződés** | A bemenet, a válasz, a hibák és a használati feltételek ismertek. A számlázó például rögzíti, milyen vevőadatok kötelezők. |
| **Laza csatolás** | Az igénylő csak a szükséges szerződéstől függ. A számlázó adatbázisa lecserélhető a webshop átírása nélkül. |
| **Absztrakció és egységbezárás** | A szolgáltatás elrejti a belső algoritmust és adatszerkezeteket. A kliens készletet foglal, a belső táblákat csak a készletszolgáltatás kezeli. |
| **Autonómia** | A szolgáltatás a saját működését és szabályait maga felügyeli. A készletszolgáltatás dönti el, hogy egy foglalás teljesíthető-e. |
| **Újrafelhasználhatóság** | Ugyanazt a számlázási képességet a webshop és a bolti rendszer is használhatja. |
| **Állapotmentességre törekvés** | Lehetőleg minden hívás önállóan feldolgozható. A foglalás feloldásához elküldjük a foglalás azonosítóját. Maga a foglalás tartósan tárolható. |
| **Felfedezhetőség és helyfüggetlenség** | Leírás és logikai név alapján megtalálható a szolgáltatás. A kliensnek nem kell egy konkrét szervergép címét a kódba írnia. |
| **Összeállíthatóság** | Több önálló szolgáltatásból komplex folyamat áll össze, például foglalás, fizetés és számlázás. |
| **Megfelelő szemcsézettség** | A szolgáltatás értelmes üzleti feladatot végez. Egy számla kiállításához ne kelljen minden mezőt külön hálózati hívással beállítani. |
| **Normalizáció** | Kerüljük az egymást átfedő felelősségeket. Egy adott üzleti szabályért legyen egyértelműen felelős szolgáltatás. |
| **Tartós, stabil elérhetőség** | A szolgáltatás logikai azonosítója és szerződése maradjon használható a megvalósítás cseréjekor is. Össze nem egyeztethető változásnál új verziót vezethetünk be. |

### Mi az ESB, és mi az ára ennek a felépítésnek?

Az **ESB** (Enterprise Service Bus, vállalati szolgáltatásbusz) köztes integrációs szoftver. Üzeneteket irányíthat a megfelelő szolgáltatáshoz, formátumokat alakíthat át és különböző protokollokat köthet össze. Például a webshop JSON-kéréséből előállíthatja a régi számlázó által várt SOAP-üzenetet.

**Nyilvántartás vagy busz?** A nyilvántartás megmondja, hol és hogyan érhető el a számlázó. A busz részt vehet a tényleges üzenettovábbításban. Az ESB választható eszköz. Ha minden rajta keresztül halad, torlódási vagy meghibásodási ponttá válhat.

A SOA előnye a meglévő rendszerek összekapcsolhatósága, a funkciók újrafelhasználása és a belső megvalósítások cserélhetősége. A hálózati késleltetés, a részleges hibák, a szerződések verziózása és a több szolgáltatáson átívelő hibakeresés többletmunkát jelent.

**ESB nélkül és ESB-vel.** Az előadás ábrája lényegében ezt mutatja:

```mermaid
flowchart TB
    subgraph ESB["ESB-vel: csillag (4 kapcsolat)"]
        direction TB
        B2["Webshop"] --- B(["Szolgáltatásbusz<br/>irányítás, átalakítás,<br/>protokollhíd, naplózás"])
        B3["Számlázó"] --- B
        B --- B4["Raktár"]
        B --- B5["CRM"]
    end
    subgraph P2P["ESB nélkül: pont–pont (6 kapcsolat)"]
        direction LR
        A1["Webshop"] --- A2["Számlázó"]
        A1 --- A3["Raktár"]
        A2 --- A4["CRM"]
        A3 --- A4
        A1 --- A4
        A2 --- A3
    end
```

*Négy rendszerből az első három másikkal kapcsolódhat, a másodiknak még két új kapcsolata van, a harmadiknak egy. Ez 3 + 2 + 1 = 6. Általánosan n rendszer minden párjához n(n−1)/2 kétirányú kapcsolat kell. A rajzon a buszhoz elég n csatlakozás, de az egyes üzenetek leképezése és az üzleti szabályok összehangolása megmarad.*

### SOA és mikroszolgáltatások

| Szempont | Klasszikus SOA | Mikroszolgáltatások |
|---|---|---|
| Cél | vállalati integráció, a meglévő rendszerek szolgáltatásként való újrahasznosítása | egy alkalmazás felbontása önállóan fejleszthető és telepíthető szolgáltatásokra |
| Kommunikáció | gyakran ESB, SOAP, WS-*-szabványok | Könnyű protokollok: REST, gRPC, üzenetsor. „Okos végpontok, buta csövek”. |
| Adat | meglévő adatforrások integrálása, néha közös tároló | a szolgáltatás a saját adataiért felel, külön fizikai adatbázis-szerver nélkül is |
| Méret, szemcsézettség | nagyobb, vállalati szolgáltatások | kicsi, egy üzleti képesség (DDD-környezet) |
| Csapat és telepítés | gyakori a központi koordináció | cél az önálló fejlesztés és telepítés. A konténer és a Kubernetes lehetséges eszközök. |

**Az előadás jellemzői** (`09.pdf`, 15. o.): saját adatbázis, DDD-kontextushoz illeszkedő felelősség, egy-két „pizzás” csapat, amely maga is üzemelteti, valamint a szinkron hívások és a körkörös szolgáltatásfüggések kerülése. A Conway-törvény szerint a rendszer szerkezete a fejlesztő szervezet kommunikációs szerkezetét követi, ezért a csapatokat az üzleti képességek mentén szervezik.

**A mikroszolgáltatások lehetséges előnyei**

- telepíthetőség és rövid élesítés,
- rendelkezésre állás,
- **egyedi skálázhatóság**,
- technológiai szabadság,
- független csapatok,
- a hibák elszigetelhetők, ha a hívó kezeli a függő szolgáltatás kiesését. Enélkül a hiba továbbterjedhet.

**Ára:**

- több szolgáltatáson átívelő folyamatnál szükség lehet kompenzációra (*saga*). Ha a fizetés meghiúsul, a korábban véglegesített foglalást külön művelet oldja fel,
- hálózati késés,
- elosztott naplózás és megfigyelés,
- verziózás,
- bonyolultabb üzemeltetés.

## 6. Szóbeli feleletvázlat és önellenőrzés

**Így építsd fel a feleletet.**

1. Definiáld a webszolgáltatást. Különítsd el az interfészt, az üzenetformátumot és az átvitelt.
2. Mutasd be a 42-es rendelést REST és RPC segítségével. Mondd el, hol szerepel a művelet, és miért használhat mindkettő JSON-t.
3. Rajzolj egy SOAP-borítékot fejléccel és törzzsel. Különítsd el a WSDL, az XSD és az UDDI feladatát.
4. Nevezz meg egy publikus SOAP- és egy REST-szolgáltatást. Mindkettőnél mondd meg, mit kérsz és mit kapsz.
5. A webshopból kiindulva magyarázd el a SOA célját, a három szereplőt és az elveket. Zárásként mondj egy előnyt és egy hibalehetőséget.

| Vizsgáztatói visszakérdezés | Rövid válasz |
|---|---|
| Ha a szerver adatbázist használ, megsérti a REST állapotmentességét? | Nem. A rendelés állapota tárolható. A kérés megértéséhez szükséges klienskontextust kell minden alkalommal átadni. |
| A SOAP mindig RPC? | Nem. A SOAP üzenetküldési szabályokat határoz meg, üzleti dokumentumot is szállíthat. |
| Honnan tudja a kliens, hogyan kell hívni a szolgáltatást? | A szerződésből. SOAP esetén gyakori a WSDL, HTTP API-knál az OpenAPI. |
| Melyik SOA-elv sérül, ha a webshop közvetlenül ír a számlázó tábláiba? | Megkerüli az egységbezárást, szorosan kötődik a belső sémához, és sérülhet a számlázó autonómiája. |
| Miért nem elég azt mondani, hogy a REST JSON, az RPC XML? | A különbség az erőforrások egységes kezelése és a nevesített műveletek hívása között van. A JSON-RPC rögtön ellenpélda. |
| Mi a Richardson-modell 0. és 3. szintje? | A 0. szinten a HTTP főleg üzenetet továbbít. A 3. szinten a válaszban kapott vezérlők irányítják a következő lépést. |
| Hogyan kerülhető el az ismételt POST miatti dupla rendelés? | A szerver felismeri az azonos művelethez korábban elmentett idempotenciakulcsot, és az előző eredményt használja fel. |
| Mi a különbség a TLS és a WS-Security között? | A TLS két pont közötti csatornát véd, a WS-Security az üzenet kiválasztott részeit védheti, közvetítőkön át is. |
| Mi jellemzi a mikroszolgáltatást? | Önállóan telepíthető, körülhatárolt üzleti képességet valósít meg, és felel a saját adataiért. A SOA általánosabban szolgáltatások köré szervezi a rendszerek együttműködését. |
| Mikor válasszunk aszinkron üzenetsort? | Ha a küldőnek nem kell megvárnia a feldolgozást, vagy a terhelést ki kell egyenlíteni. |

## Gyakori tévedések

Ezek az örökölt jegyzetben (`SPECALK_5.pdf`, 1–5. o.) és az előadásanyagban is előfordulnak.

- **„A CRUD-műveletek egy az egyben megfeleltethetők a POST, GET, PUT, DELETE igéknek.”** Csak **tipikus** megfeleltetés:
  - a POST feldolgozást is indíthat,
  - a PUT létrehozhat is (ha a kliens adja az URI-t),
  - a részleges módosítás a PATCH.
- **„A legnépszerűbb borítékformátum a HTTP.”** A HTTP **alkalmazási protokoll** saját metódus- és státuszszemantikával, nem csupán boríték. A REST éppen ezt a szemantikát használja ki. Az RPC-stílus „borítéknak” használja, és a valódi műveletet a törzsbe teszi.
- **„Majdnem minden SOAP-szolgáltatás RPC-stílusú.”** A SOAP-nak van **dokumentum stílusa** is (például *document/literal*), amely üzleti dokumentumot szállít.
- **„A SOAP függvényeket lát, a REST erőforrásokat.”** A REST-re igaz. A SOAP XML-alapú üzenetküldési protokoll, amely RPC-hez és dokumentumcseréhez is jó.
- **„JAX-RS = JSON, JAX-WS = XML.”** (`08.pdf`, 3. o.) A JAX-RS formátumfüggetlen: JSON, XML, szöveg vagy bináris is lehet. A JAX-WS tipikus felhasználása SOAP-alapú szolgáltatás készítése.
- **„A gRPC mindig gyorsabb.”** A bináris kódolás és a HTTP/2 multiplexelése előnyös lehet. Egy REST API is használhat HTTP/2-t és bináris reprezentációt. Az adott terhelést kell mérni.
- **„Az ESB-vel nem lesznek kereszthivatkozások és redundáns kódok.”** A pont–pont kapcsolatokat valóban csillagba rendezi. Ha viszont az üzleti logika a buszba költözik, a busz **szűk keresztmetszet** és egyetlen meghibásodási pont lesz. Ezért szól a mikroszolgáltatások jelszava „buta csövekről”.
- **„A mikroszolgáltatás 10–100 sor kód, két hét alatt újraírható.”** (Prog4, 9. előadás) Ez szemléletes túlzás. A mérce az **üzleti képesség** és az önálló telepíthetőség, nem a sorok száma.
- **„A REST nem szabvány.”** Igaz: architekturális **stílus** (Fielding, 2000). Viszont szabványokra épül: HTTP, URI, médiatípusok.

## Források

- [Hivatalos tételsor](../../README.md#specalk) – `spec-alk-2022-hu-221024020330.pdf`, SPECALK-2022-5. Összevetéshez `SPECALK_5.pdf`, 1–5. o.
- `08.pdf` – Prog4, 3–10., 13–18. o. (webes interfészek, ESB és üzenetkezelés).
- `09.pdf` – Prog4, 3–16. o. (SOA, állami példák, mikroszolgáltatások).
- `09_spring_rest.pdf` – Prog5, 2–7. o. (REST, verziózás és szűrés).
- [Fielding – REST](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm), [JSON-RPC 2.0](https://www.jsonrpc.org/specification), [W3C – SOAP 1.2](https://www.w3.org/TR/soap12-part1/), [RFC 9110 – HTTP](https://www.rfc-editor.org/rfc/rfc9110.html), [RFC 5789 – PATCH](https://www.rfc-editor.org/rfc/rfc5789.html), [IBM – SOA](https://www.ibm.com/think/topics/soa).
- [OpenAPI](https://spec.openapis.org/oas/latest.html), [gRPC](https://grpc.io/docs/what-is-grpc/introduction/), [Richardson-modell](https://martinfowler.com/articles/richardsonMaturityModel.html), [idempotenciakulcs egy konkrét API-ban](https://docs.stripe.com/api/idempotent_requests), [mikroszolgáltatások](https://martinfowler.com/articles/microservices.html).
- [OAuth 2.0](https://www.rfc-editor.org/rfc/rfc6749.html), [OpenID Connect](https://openid.net/specs/openid-connect-core-1_0.html), [JWT](https://www.rfc-editor.org/rfc/rfc7519.html). A három publikus példa dokumentációját a 4. fejezet táblázata tartalmazza.
