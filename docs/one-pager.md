# EventFlow — Platformă Cloud-Native pentru Gestiunea Evenimentelor, Voluntarilor și Contractelor

## 1. Problema și Obiectivul

Organizarea evenimentelor (festivaluri, conferințe, concerte) implică un flux complex de ofertare între organizatori și echipele de management, recrutare și repartizare echilibrată a voluntarilor, gestionarea listelor de așteptare, colectarea contractelor semnate și operarea în timp real pe ture (check-in/check-out, pauze, mese, evidența orelor). Procesele manuale bazate pe foi de calcul duc la erori de alocare, supra-distribuire de resurse, lipsă de trasabilitate a absențelor și expunere necontrolată a datelor personale.

**EventFlow** este o platformă cloud-native în **.NET 10** și **Microsoft Azure** care automatizează cap-coadă ciclul de viață al unui eveniment — de la validarea financiară și verificarea anti-fraudă a ofertei, până la repartizarea stratificată a voluntarilor, generarea asincronă de contracte PDF, auditul pe tură și creditarea orelor de voluntariat.

## 2. Roluri și Controlul Accesului

Platforma separă autentificarea globală (**3 roluri**) de responsabilitățile operaționale atribuite dinamic per eveniment (**2 roluri contextuale**):

* **Organizator (global):** propune evenimente cu posturi, necesar de personal (supervizori și voluntari/post), date de firmă, telefon de contact, dovezi PDF/imagini și buget oferit. Vede lista finală completă și rapoartele de prezență/meniuri (read-only) strict după trimiterea finală a evenimentului.

* **Event Manager (global):** evaluează ofertele eligibile (minim 5 zile până la start), le verifică anti-fraudă și le publică manual; selectează supervizorii per post; poate confirma posturi și trimite o singură dată lista finală completă către organizator; verifică anti-falsificare contractele PDF încărcate la începutul turei (putând infirma tura cu status `NoShow`); gestionează pauze și mese pentru tot personalul (inclusiv pentru sine).

* **Voluntar (global):** se înscrie cu date personale, data nașterii (calcul automat de vârstă la prima zi a evenimentului), opțiune vegetarian și zile disponibile; nu are acces la listele operaționale; are dashboard propriu cu status în timp real, cod QR de check-in/check-out, descărcare/încărcare contracte PDF și istoric complet de ore și evenimente.

* **Supervizor (contextual — 1 singur post):** ales manual de Event Manager dintre candidații disponibili pe toate zilele evenimentului; administrează exclusiv postul său (creare ture pe ore, cele 3 liste, confirmări voluntari, aprobare/modificare Whitelist/Blacklist, pauze și mese pentru sine, coordonatori și voluntarii postului).

* **Coordonator (contextual — 1 singur post):** selectat automat (1 coordonator la maxim 15 voluntari pe post, calculat după ziua cu cel mai mare necesar) dintre voluntarii acceptați pe post disponibili toate zilele; vede strict postul său; confirmă voluntari, operează check-in/check-out QR, modifică pauze (`+1 = 15 min`) și mese doar pentru voluntarii simpli și trimite propuneri de Whitelist/Blacklist către Supervizor.

## 3. Reguli de Business și Algoritmi Cheie

1. **Validare financiară și prioritizare oferte:** Pentru $Z$ zile calendaristice, numărul de Event Manageri este calculat după orele pe zi ale evenimentului (1 EM la 12h/zi), fiecare având 14h/zi plătite (2h pre-eveniment + 12h pe tură, 35–40 lei/h), fiecare Supervizor are 8h/zi plătite (25–30 lei/h), iar logistica fixă este 31 lei/tură (15 lei mâncare + 16 lei apă — 2L în sticle de 500ml). Oferta este acceptată doar dacă bugetul oferit atinge pragul minim obligatoriu. Ofertele sunt sortate descrescător pentru Event Manageri după factorul orar ponderat $k$:

$$
k = \frac{\text{OfferedBudget} - C_{\text{log}}}{(H_{\text{EM}} \times 35) + (H_{\text{sup}} \times 25)} \ge 1
$$

2. **Numărul de coordonatori per post:** Calculat automat în funcție de ziua cu cel mai mare necesar de voluntari de pe acel post:

$$
C_{\text{post}} = \max\left(1,\ \left\lceil \frac{\max_{\text{zi}} N_{\text{post, zi}}}{15} \right\rceil\right)
$$

3. **Verificare anti-fraudă și ferestre operaționale:** Ofertele nepreluate cu mai puțin de 5 zile înainte de start expiră automat. Evenimentele preluate trec prin starea `UnderVerification` și sunt publicate manual doar după validarea dovezilor. Înscrierile se închid cu 3–4 zile înainte; supervizorii și coordonatorii confirmă până la `48h`, iar voluntarii în fereastra `48h–24h`.

4. **Cele 3 liste, repartizare proporțională și înlocuire automată:** Voluntarii pe **Blacklist** sunt blocați direct la înscriere. La deadline, lista eligibilă este ordonată determinist (`Ore DESC` -> `Whitelist DESC` -> `Dată înscriere ASC`). Voluntarii acceptați sunt distribuiți pe combinații `(Post, Zi)` printr-o **repartizare aleatorie stratificată** (ponderi egale de experiență pe fiecare post), iar restul intră în **Waiting List**. Orice refuz al unui voluntar înlocuiește automat locul din Waiting List (tranzacție atomică SQL); orice refuz al unui coordonator promovează automat următorul voluntar eligibil cu cea mai mare experiență de pe post.

5. **Submit unic și flux de contracte PDF:** Odată ce toate posturile sunt confirmate (de Supervizor sau Event Manager), Event Managerul trimite lista finală completă într-o singură operație către Organizator. Sistemul generează asincron contractul de voluntariat (și acordul parental strict pentru minori sub 18 ani). Voluntarii încarcă PDF-urile semnate în secțiuni separate; check-in-ul prin cod QR este blocat în lipsa acestora.

6. **Politică `NoShow`, auto-blacklist și optimizare stocare:** Anularea după confirmare (inclusiv pentru Supervizori/Coordonatori, cu excepția înlocuitorilor chemați cu mai puțin de `24h` înainte), documentele neconforme sau lipsa check-in/check-out (evaluată automat la `30–60 min` post-tură) aplică `NoShow` (`0 ore`). La **5 evenimente distincte** cu `NoShow`, voluntarul trece automat în `Blacklisted`. Orele se păstrează pre-agregat în `VolunteerProfiles`, evenimentele încheiate se arhivează în Blob Storage (`Hot` -> `Cool` -> `Archive`), iar profilurile inactive non-blacklist (peste 24 de luni) se mută în Azure Table Storage.

## 4. Arhitectura Cloud (Microsoft Azure)

| Componentă / Pilon | Servicii Azure & Decizii Tehnice |
| :--- | :--- |
| **Compute** | **Azure Container Apps** (API `.NET 10`, multi-stage `Dockerfile`, multiple revision mode, rollback prin traffic weights, probe separate `/api/health` liveness fără SQL și `/api/ready` readiness) + **Azure Functions Flex Consumption** (`.NET 10` isolated worker: `GenerateContractFunction` + `ShiftLifecycleTimerFunction`) |
| **Storage** | **2 Storage Accounts** (Standard LRS): cont de distribuție (`allowSharedKeyAccess = false`, Soft Delete 7 zile blob/container, Versioning, Lifecycle `Hot -> Cool -> Archive`) cu `contracts` (Block Blobs + **User Delegation SAS** 15 min), `inventory` (stocuri mese vegetariene/normale cu concurență optimistă **`ETag` / `If-Match` `412`**) și `audit` (**Append Blob** pentru loguri concurente); cont privat cu acces public dezactivat + **Private Endpoint** pentru dovezi organizatori și arhive; **Azure Table Storage** pentru profiluri inactive |
| **Bază de date** | **Azure SQL Database** (General Purpose Serverless — **Free Tier** cu `AutoPause`), interogări 100% parametrizate, constrângeri `PK`/`FK`/`UNIQUE`/`CHECK`, tranzacții cu `SET XACT_ABORT ON` și `UPDLOCK/READPAST`, indexuri compuse optimizate (`SET STATISTICS IO ON`), autentificare prin Entra Managed Identity cu privilegii granulare |
| **Integrare Asincronă** | **Azure Service Bus Standard** (`--disable-local-auth true`, `contract-jobs`, Peek-Lock `30s`, `maxDeliveryCount = 3`, Duplicate Detection `10 min` pe `MessageId = operationId`), răspuns API `202 Accepted` + endpoint de status din SQL, validare contract versionat (`schemaVersion: 1`) cu **DLQ** explicit, idempotență atomică SQL și resubmit din DLQ cu `MessageId` nou |
| **Security & Identity** | Zero chei statice în cod sau configurare; `DefaultAzureCredential` (`AZURE_TOKEN_CREDENTIALS=prod`), Managed Identities separate (API, Function, Release), RBAC strict pe *data plane* la scope minim și **Azure Key Vault** (RBAC mode, soft-delete 7 zile) pentru cheia HMAC `QrSigningSecret` |
| **Networking** | **VNet** (`10.20.0.0/16`) segmentat în 3 subneturi (`snet-aca /23`, `snet-func /24`, `snet-private /24`), **NSG-uri** restrictive și **Private Endpoints + Private DNS Zones** pentru Azure SQL și Storage-ul privat |
| **IaC & CI/CD** | **Terraform** (remote state în Blob separat, `prevent_destroy` pe resursele de date) + **GitHub Actions**: `ci.yml` (fără acces Azure — teste unitare, Docker build, smoke test de contract) și `release.yml` (autentificare **OIDC** fără parole, deploy în ACR și Container Apps prin digest `sha256` imutabil, verificare revizie candidată + rollback automat) |
| **Observabilitate** | Logare structurată corelată prin `operationId` către **Log Analytics Workspace + Application Insights**, interogări **KQL**, dashboard de latență/erori și alertă email pe mesaje în DLQ sau rate HTTP `5xx` |