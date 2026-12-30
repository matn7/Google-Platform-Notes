# Google Cloud — 200 Questions and Answers

> General GCP revision notes for engineers. Open-ended questions with concise answers, grouped by domain.

## Scope and source notes

Based on the nine Markdown files in `my-notes.zip`. Questions are consolidated and rewritten from the recurring concepts, quizzes and practice tests rather than copied as multiple-choice items. Source filenames are listed per section. The archive also contains illustrative images; this text edition uses the Markdown notes, not an independent analysis of every image.

Terminology and selected practical clarifications are editorial updates from general cloud knowledge, not a live documentation audit. In particular: Stackdriver → Cloud Monitoring/Logging/Trace; Container Registry → Artifact Registry; Cloud Functions → Cloud Run functions terminology; Deployment Manager is treated as legacy. Modern clarifications include ADC, federation, Binary Authorization, Cloud Run revisions and current load-balancer categories. Verify current product availability, pricing, quotas and commands in [Google Cloud documentation](https://cloud.google.com/docs).

## Contents

- [1. Cloud fundamentals and resource management](#1-cloud-fundamentals-and-resource-management) — Q001–Q020
- [2. IAM, identity and access control](#2-iam-identity-and-access-control) — Q021–Q040
- [3. VPC networking and hybrid connectivity](#3-vpc-networking-and-hybrid-connectivity) — Q041–Q060
- [4. Load balancing, edge security and network troubleshooting](#4-load-balancing-edge-security-and-network-troubleshooting) — Q061–Q080
- [5. Compute Engine and virtual machine migration](#5-compute-engine-and-virtual-machine-migration) — Q081–Q100
- [6. Containers, Kubernetes and execution environments](#6-containers-kubernetes-and-execution-environments) — Q101–Q120
- [7. Storage and operational databases](#7-storage-and-operational-databases) — Q121–Q140
- [8. Messaging, data analytics and machine learning](#8-messaging-data-analytics-and-machine-learning) — Q141–Q160
- [9. Security, encryption and compliance](#9-security-encryption-and-compliance) — Q161–Q180
- [10. Application architecture, CI/CD and observability](#10-application-architecture-ci/cd-and-observability) — Q181–Q200

## 1. Cloud fundamentals and resource management

*Source notes: GoogleCloud.md; GCPComputeEngine.md; GCPKubernetes.md.*

### 001. What are the five essential characteristics of cloud computing?

**Answer:** On-demand self-service, broad network access, resource pooling, rapid elasticity and measured service. Resources can be provisioned through APIs and billed according to usage or purchased capacity.

### 002. What is the difference between IaaS, PaaS and serverless?

**Answer:** IaaS exposes infrastructure such as VMs; PaaS manages more of the application platform; serverless abstracts server provisioning and scaling. Compute Engine, App Engine and Cloud Run illustrate these different levels of operational responsibility.

### 003. What is a Google Cloud region and zone?

**Answer:** A region is a geographic area containing zones. A zone is a deployment and failure domain within a region. Deploy across zones for zonal resilience and across regions when regional failure tolerance is required.

### 004. What is the Google Cloud resource hierarchy?

**Answer:** Organization → folders → projects → service resources. Folders are optional grouping boundaries. IAM allow policies and organization policies can be inherited through the hierarchy.

### 005. What is a Google Cloud project?

**Answer:** A logical boundary for resources, APIs, IAM, quotas and billing attribution. Separate projects commonly isolate environments or teams. A project ID is distinct from its numeric project number and display name.

### 006. What is a billing account?

**Answer:** It defines who pays for linked projects. A billing account can fund multiple projects; billing permissions are distinct from permissions to administer project resources.

### 007. Do budgets automatically stop spending?

**Answer:** No. Budgets generate alerts based on actual or forecast spending. Automated responses require additional configuration and can disrupt workloads; use quotas and architecture controls as complementary safeguards.

### 008. What is the difference between labels and tags?

**Answer:** Labels are resource metadata useful for filtering and cost attribution. Resource Manager tags can also participate in supported policy conditions. Network tags are a separate Compute Engine mechanism used in firewall targeting.

### 009. What is a quota?

**Answer:** A service limit on resource consumption or request rate, often scoped by project and location. Quotas protect capacity and fairness; some can be increased. A quota is not a guaranteed spending cap.

### 010. How can you interact with Google Cloud?

**Answer:** Use Cloud Console, Google Cloud CLI (`gcloud`), REST APIs or client libraries. Cloud Shell provides a managed command-line environment with common tools installed.

***

## TOP 0401–0410 – Czasowniki wymagające Dativu

| Nr  | Niemiecki                                       | Angielski                                  | Polski                                      | Gramatyka                     |
|-----|-------------------------------------------------|--------------------------------------------|---------------------------------------------|-------------------------------|
| 401 | Ich danke Ihnen für Ihre Geduld.                | Thank you for your patience.               | Dziękuję Panu/Pani za cierpliwość.          | danken + Dativ                |
| 402 | Ich vertraue meinem besten Freund.              | I trust my best friend.                    | Ufam mojemu najlepszemu przyjacielowi.      | vertrauen + Dativ             |
| 403 | Diese Entscheidung gefällt mir überhaupt nicht. | I do not like this decision at all.        | Ta decyzja w ogóle mi się nie podoba.       | gefallen + Dativ              |
| 404 | Das Fahrrad gehört meinem Nachbarn.             | The bicycle belongs to my neighbour.       | Rower należy do mojego sąsiada.             | gehören + Dativ               |
| 405 | Ich stimme deiner Meinung vollkommen zu.        | I completely agree with your opinion.      | Całkowicie zgadzam się z twoją opinią.      | zustimmen + Dativ             |
| 406 | In diesem Punkt muss ich dir widersprechen.     | I have to disagree with you on this point. | W tej kwestii muszę się z tobą nie zgodzić. | widersprechen + Dativ         |
| 407 | Meine Familie fehlt mir sehr.                   | I miss my family very much.                | Bardzo tęsknię za moją rodziną.             | fehlen + Dativ                |
| 408 | Ich gratuliere dir zur bestandenen Prüfung.     | Congratulations on passing your exam.      | Gratuluję ci zdania egzaminu.               | gratulieren + Dativ           |
| 409 | Folgen Sie bitte den Anweisungen.               | Please follow the instructions.            | Proszę postępować zgodnie z instrukcjami.   | folgen + Dativ                |
| 410 | Ich kann ihm diesen Fehler verzeihen.           | I can forgive him for this mistake.        | Mogę mu wybaczyć ten błąd.                  | verzeihen + Dativ + Akkusativ |

***


### 011. What is Cloud Marketplace?

**Answer:** A catalog of deployable software and partner services. It simplifies discovery and provisioning, but customers must still evaluate licensing, configuration, security and operating costs.

### 012. What is the shared responsibility model?

**Answer:** Google secures the underlying cloud infrastructure; customers remain responsible for their data, identities, access and workload configuration. The exact division depends on the service abstraction.

### 013. What is elasticity versus scalability?

**Answer:** Scalability is the ability to handle increased demand; elasticity is dynamically adjusting capacity as demand changes. Autoscaling is a common elasticity mechanism.

### 014. What is high availability versus disaster recovery?

**Answer:** HA keeps a service operating through expected failures; DR restores service after larger disruptions. HA typically uses redundancy, while DR also requires backups, recovery procedures and testing.

### 015. What are RTO and RPO?

**Answer:** Recovery time objective is the maximum acceptable recovery duration; recovery point objective is the maximum acceptable data loss measured in time. They guide replication and backup design.

### 016. What is an SLA versus an SLO and SLI?

**Answer:** An SLI measures service behavior, an SLO defines a target for that measure, and an SLA is a contractual commitment that may include remedies. Availability and latency are common SLIs.

### 017. What is infrastructure as code?

**Answer:** Version-controlled declarative infrastructure definitions enable repeatable provisioning, review and drift detection. Terraform is a common choice; Deployment Manager appears in the older notes as a legacy approach.

### 018. What are the main cloud migration strategies?

**Answer:** Rehost (lift and shift), replatform or improve and move, refactor or rebuild, and retain on-premises. Choose based on dependencies, business risk, cost and modernization goals.

### 019. What are the main phases of a cloud migration?

**Answer:** Assess workloads and dependencies, plan the target foundation, migrate and validate, then optimize. Test rollback and cutover before moving production traffic.

### 020. How do you choose a managed service instead of self-managing infrastructure?

**Answer:** Compare required control, compatibility, availability, scaling, cost and operational effort. Prefer managed services when they meet requirements without imposing unacceptable constraints.

***

## TOP 0411–0420 – Czasowniki wymagające Akkusativu

| Nr  | Niemiecki                                    | Angielski                                   | Polski                                       | Gramatyka                   |
|-----|----------------------------------------------|---------------------------------------------|----------------------------------------------|-----------------------------|
| 411 | Ich benötige einen gültigen Personalausweis. | I need a valid identity card.               | Potrzebuję ważnego dowodu osobistego.        | benötigen + Akkusativ       |
| 412 | Wir erwarten eine schnelle Antwort.          | We expect a quick response.                 | Oczekujemy szybkiej odpowiedzi.              | erwarten + Akkusativ        |
| 413 | Ich vermisse meine alten Kollegen.           | I miss my former colleagues.                | Tęsknię za moimi dawnymi kolegami z pracy.   | vermissen + Akkusativ       |
| 414 | Sie vermeidet unnötige Konflikte.            | She avoids unnecessary conflicts.           | Unika niepotrzebnych konfliktów.             | vermeiden + Akkusativ       |
| 415 | Wir unterstützen dieses Projekt finanziell.  | We support this project financially.        | Wspieramy ten projekt finansowo.             | unterstützen + Akkusativ    |
| 416 | Ich bewundere seine Entschlossenheit.        | I admire his determination.                 | Podziwiam jego determinację.                 | bewundern + Akkusativ       |
| 417 | Der Kunde akzeptiert unseren Vorschlag.      | The customer accepts our proposal.          | Klient akceptuje naszą propozycję.           | akzeptieren + Akkusativ     |
| 418 | Ich habe den Fehler sofort erkannt.          | I recognised the mistake immediately.       | Natychmiast zauważyłem błąd.                 | erkennen + Akkusativ        |
| 419 | Wir berücksichtigen alle wichtigen Faktoren. | We take all important factors into account. | Uwzględniamy wszystkie ważne czynniki.       | berücksichtigen + Akkusativ |
| 420 | Diese Erfahrung hat mich stark beeinflusst.  | This experience influenced me greatly.      | To doświadczenie wywarło na mnie duży wpływ. | beeinflussen + Akkusativ    |

***


## 2. IAM, identity and access control

*Source notes: GCPSecurity.md; GoogleCloud.md; SecurityAndNetworkingPracticeTest.md.*

### 021. What is authentication versus authorization?

**Answer:** Authentication establishes identity; authorization determines permitted actions. IAM primarily controls authorization to Google Cloud resources.

### 022. What are principals, roles and permissions in IAM?

**Answer:** A principal is an identity, a permission authorizes an operation, and a role groups permissions. An IAM allow policy binds principals to roles on a resource.

### 023. What are basic, predefined and custom IAM roles?

**Answer:** Basic roles such as Owner, Editor and Viewer are broad. Predefined roles are service-specific and maintained by Google. Custom roles contain selected supported permissions and require maintenance.

### 024. How does IAM inheritance work?

**Answer:** Allow grants on ancestors apply to descendants. Removing a local binding does not remove inherited access. Evaluate effective policies, including applicable deny policies and conditions.

### 025. What is the principle of least privilege?

**Answer:** Grant only the permissions required for a task, at the narrowest appropriate resource scope. Prefer dedicated identities and predefined roles where suitable; review access periodically.

### 026. What is a service account?

**Answer:** A non-human identity used by workloads and automation. It can receive IAM roles and obtain credentials to access APIs. It is not itself a role or permission.

### 027. What is the difference between a user-managed service account and a service agent?

**Answer:** A user-managed service account represents a workload you configure. A service agent is a Google-managed identity used by a service to perform operations on your behalf.

### 028. Why should applications avoid service account JSON keys?

**Answer:** Long-lived private keys can be copied and abused to mint credentials. Prefer attached service accounts, impersonation or federation with short-lived tokens.

### 029. What is Application Default Credentials (ADC)?

**Answer:** A credential discovery mechanism used by Google client libraries. It checks configured credentials, local ADC and supported runtime metadata services. It is not a separate identity type.

### 030. How do IAM roles and Compute Engine access scopes interact?

**Answer:** IAM grants permissions; VM OAuth access scopes can further restrict API access using attached credentials. A common configuration is the cloud-platform scope with least-privilege IAM roles.

***

## TOP 0421–0430 – Czasowniki z Dativem i Akkusativem

| Nr  | Niemiecki                                          | Angielski                                       | Polski                                            | Gramatyka                           |
|-----|----------------------------------------------------|-------------------------------------------------|---------------------------------------------------|-------------------------------------|
| 421 | Ich schenke meiner Mutter einen Blumenstrauß.      | I am giving my mother a bouquet of flowers.     | Daję mojej mamie bukiet kwiatów.                  | schenken + Dativ + Akkusativ        |
| 422 | Kannst du mir deine Entscheidung erklären?         | Can you explain your decision to me?            | Czy możesz mi wyjaśnić swoją decyzję?             | erklären + Dativ + Akkusativ        |
| 423 | Der Verkäufer zeigt uns verschiedene Modelle.      | The salesperson shows us different models.      | Sprzedawca pokazuje nam różne modele.             | zeigen + Dativ + Akkusativ          |
| 424 | Ich empfehle dir dieses Buch.                      | I recommend this book to you.                   | Polecam ci tę książkę.                            | empfehlen + Dativ + Akkusativ       |
| 425 | Sie hat ihrem Sohn eine Geschichte erzählt.        | She told her son a story.                       | Opowiedziała swojemu synowi historię.             | erzählen + Dativ + Akkusativ        |
| 426 | Wir bieten unseren Kunden flexible Lösungen an.    | We offer our customers flexible solutions.      | Oferujemy naszym klientom elastyczne rozwiązania. | anbieten + Dativ + Akkusativ        |
| 427 | Ich verspreche dir meine volle Unterstützung.      | I promise you my full support.                  | Obiecuję ci moje pełne wsparcie.                  | versprechen + Dativ + Akkusativ     |
| 428 | Der Arzt verschreibt dem Patienten ein Medikament. | The doctor prescribes the patient a medication. | Lekarz przepisuje pacjentowi lek.                 | verschreiben + Dativ + Akkusativ    |
| 429 | Ich leihe meinem Bruder mein Auto.                 | I am lending my brother my car.                 | Pożyczam mojemu bratu samochód.                   | leihen + Dativ + Akkusativ          |
| 430 | Ich habe es ihm gestern geschickt.                 | I sent it to him yesterday.                     | Wysłałem mu to wczoraj.                           | Akkusativpronomen vor Dativpronomen |

***


### 031. What is service account impersonation?

**Answer:** An authorized principal obtains short-lived credentials for another service account. Grant appropriate token creation permissions narrowly; attaching a service account uses a different permission (`iam.serviceAccounts.actAs`).

### 032. What is identity federation?

**Answer:** Federation trusts an external identity provider so users or workloads can access cloud resources without separate long-lived Google credentials. SAML and OIDC are common federation protocols.

### 033. What is Cloud Identity?

**Answer:** A managed identity and directory service for organizational users and groups. It supports centralized account management, authentication policies and integration with external identity systems.

### 034. What is SAML-based single sign-on?

**Answer:** An identity provider authenticates users and issues assertions accepted by a service provider. SSO centralizes authentication; resource authorization remains a separate concern.

### 035. Why assign IAM roles to groups?

**Answer:** Groups simplify onboarding, offboarding and consistent access management. Review membership and avoid granting broad roles to large groups unnecessarily.

### 036. What is Organization Policy?

**Answer:** A mechanism for enforcing resource configuration constraints across the hierarchy, such as restricting external IPs or service account key creation. It complements IAM rather than granting permissions.

### 037. What is IAM Recommender?

**Answer:** It analyzes observed usage to suggest reducing excessive permissions. Review recommendations against infrequent but legitimate operations before applying them.

### 038. What is Policy Troubleshooter?

**Answer:** A diagnostic tool for determining whether a principal can perform a permission on a resource and explaining relevant policy evaluation. Useful when investigating permission denied errors.

### 039. What is Identity-Aware Proxy (IAP)?

**Answer:** IAP enforces identity-based access to supported applications and TCP resources. It can protect administrative or web access without exposing a VM directly to the internet.

### 040. What is OAuth 2.0 versus OpenID Connect?

**Answer:** OAuth 2.0 delegates authorization through access tokens. OpenID Connect adds an authentication layer and ID tokens. Validate token audience, issuer, signature and expiration as appropriate.

***

## TOP 0431–0440 – Rekcja czasowników: auf + Akkusativ

| Nr  | Niemiecki                                              | Angielski                                      | Polski                                              | Gramatyka                          |
|-----|--------------------------------------------------------|------------------------------------------------|-----------------------------------------------------|------------------------------------|
| 431 | Wir warten noch auf eine Bestätigung.                  | We are still waiting for confirmation.         | Nadal czekamy na potwierdzenie.                     | warten auf + Akkusativ             |
| 432 | Ich hoffe auf eine positive Entscheidung.              | I hope for a positive decision.                | Mam nadzieję na pozytywną decyzję.                  | hoffen auf + Akkusativ             |
| 433 | Du kannst dich jederzeit auf mich verlassen.           | You can rely on me at any time.                | Zawsze możesz na mnie polegać.                      | sich verlassen auf + Akkusativ     |
| 434 | Ich konzentriere mich auf meine wichtigsten Aufgaben.  | I focus on my most important tasks.            | Koncentruję się na moich najważniejszych zadaniach. | sich konzentrieren auf + Akkusativ |
| 435 | Wir müssen auf mögliche Risiken achten.                | We have to pay attention to potential risks.   | Musimy zwracać uwagę na możliwe zagrożenia.         | achten auf + Akkusativ             |
| 436 | Ich verzichte bewusst auf Alkohol.                     | I deliberately abstain from alcohol.           | Świadomie rezygnuję z alkoholu.                     | verzichten auf + Akkusativ         |
| 437 | Das Unternehmen reagiert schnell auf Veränderungen.    | The company responds quickly to changes.       | Przedsiębiorstwo szybko reaguje na zmiany.          | reagieren auf + Akkusativ          |
| 438 | Der Kunde besteht auf einer schriftlichen Bestätigung. | The customer insists on written confirmation.  | Klient nalega na pisemne potwierdzenie.             | bestehen auf + Dativ               |
| 439 | Ich beziehe mich auf unser letztes Gespräch.           | I am referring to our last conversation.       | Odnoszę się do naszej ostatniej rozmowy.            | sich beziehen auf + Akkusativ      |
| 440 | Wir freuen uns auf die weitere Zusammenarbeit.         | We look forward to continuing our cooperation. | Cieszymy się na dalszą współpracę.                  | sich freuen auf + Akkusativ        |

***


## 3. VPC networking and hybrid connectivity

*Source notes: GoogleCloudNetworking.md; GCPSecurity.md; SecurityAndNetworkingPracticeTest.md.*

### 041. What is a VPC network?

**Answer:** A logically isolated global virtual network containing regional subnets, routes and firewall configuration. Resources in different regions can communicate subject to routing and security rules.

### 042. What is a subnet?

**Answer:** A regional IP address range within a VPC. A subnet spans zones in its region; VMs in different zones can use the same subnet.

### 043. What is auto mode versus custom mode VPC?

**Answer:** Auto mode creates predefined subnets in regions automatically. Custom mode lets administrators choose regions and CIDR ranges, making it preferable for planned production and hybrid networks.

### 044. What does CIDR notation represent?

**Answer:** It specifies an IP network and prefix length, for example `10.0.0.0/24` contains 256 IPv4 addresses. Google Cloud reserves four addresses in a primary IPv4 subnet range.

### 045. What is an internal versus external IP address?

**Answer:** Internal addresses support private network communication; external addresses provide public reachability when routing and firewall rules permit. External IPs are not required for every VM.

### 046. What is an ephemeral versus static IP?

**Answer:** An ephemeral address is allocated dynamically and may change after lifecycle events. A reserved static address remains allocated until released, making it useful for stable endpoints.

### 047. What is a VPC route?

**Answer:** A route specifies a destination range and next hop. Routes determine where packets go; firewall rules independently determine whether traffic is permitted.

### 048. How do VPC firewall rules work?

**Answer:** They are stateful, distributed rules controlling ingress and egress by direction, priority, action, protocol, port and applicable sources or targets. Return traffic for allowed connections is tracked.

### 049. What are the implied VPC firewall rules?

**Answer:** An implied deny ingress rule and implied allow egress rule apply at low priority for IPv4, with corresponding IPv6 rules where applicable. Explicit higher-priority rules can change behavior.

### 050. How are firewall rule priorities evaluated?

**Answer:** Lower numeric values have higher priority. For conflicting applicable VPC rules at the same priority, deny takes precedence. Hierarchical and network firewall policies add further evaluation layers.

***

## TOP 0441–0450 – Rekcja czasowników: an, in

| Nr  | Niemiecki                                        | Angielski                                                   | Polski                                          | Gramatyka                     |
|-----|--------------------------------------------------|-------------------------------------------------------------|-------------------------------------------------|-------------------------------|
| 441 | Ich denke oft an meine Kindheit.                 | I often think about my childhood.                           | Często myślę o swoim dzieciństwie.              | denken an + Akkusativ         |
| 442 | Wir glauben an den Erfolg dieses Projekts.       | We believe in the success of this project.                  | Wierzymy w sukces tego projektu.                | glauben an + Akkusativ        |
| 443 | Ich erinnere mich gerne an unseren Urlaub.       | I fondly remember our holiday.                              | Chętnie wspominam nasze wakacje.                | sich erinnern an + Akkusativ  |
| 444 | Man gewöhnt sich langsam an die neue Umgebung.   | You gradually get used to the new surroundings.             | Stopniowo przyzwyczaja się do nowego otoczenia. | sich gewöhnen an + Akkusativ  |
| 445 | Mehrere Kollegen nehmen an der Schulung teil.    | Several colleagues are taking part in the training session. | Kilku kolegów uczestniczy w szkoleniu.          | teilnehmen an + Dativ         |
| 446 | Wir arbeiten an einer langfristigen Lösung.      | We are working on a long-term solution.                     | Pracujemy nad długoterminowym rozwiązaniem.     | arbeiten an + Dativ           |
| 447 | Ich zweifle an der Richtigkeit dieser Angaben.   | I doubt the accuracy of this information.                   | Wątpię w poprawność tych danych.                | zweifeln an + Dativ           |
| 448 | Sie leidet seit Jahren an einer Allergie.        | She has suffered from an allergy for years.                 | Od lat cierpi na alergię.                       | leiden an + Dativ             |
| 449 | Das Unternehmen investiert in neue Technologien. | The company invests in new technologies.                    | Przedsiębiorstwo inwestuje w nowe technologie.  | investieren in + Akkusativ    |
| 450 | Er hat sich in seine Kollegin verliebt.          | He fell in love with his colleague.                         | Zakochał się w swojej koleżance z pracy.        | sich verlieben in + Akkusativ |

***


### 051. What is Shared VPC?

**Answer:** A host project owns a network and shares subnets with service projects. It centralizes networking while allowing application teams to manage resources in their own projects.

### 052. What is VPC Network Peering?

**Answer:** Private connectivity between distinct VPC networks. It exchanges supported routes but does not merge IAM or firewall policies and is not transitive by default.

### 053. What is Cloud NAT?

**Answer:** Managed address translation enabling supported private resources to initiate outbound connections without individual external IPs. Public NAT does not accept unsolicited inbound connections.

### 054. What is Private Google Access?

**Answer:** It allows eligible resources without external IPs to reach supported Google APIs and services using configured routing and DNS. It is not general internet access.

### 055. What is Cloud Router?

**Answer:** A managed BGP control-plane service that exchanges dynamic routes for supported hybrid connections. It does not itself forward packets as a traditional router appliance.

### 056. What is Cloud VPN?

**Answer:** IPsec connectivity between a VPC and another network over an IP transport. HA VPN with redundant tunnels and appropriate peer configuration provides higher availability than single-tunnel designs.

### 057. What is Cloud Interconnect?

**Answer:** Dedicated or partner-provided private connectivity between external networks and Google Cloud. It supports higher predictable capacity; private connectivity does not automatically imply end-to-end encryption.

### 058. What is regional versus global dynamic routing?

**Answer:** Regional mode limits learned dynamic routes to the relevant region; global mode makes them available across regions of the VPC, subject to routing rules and priorities.

### 059. What is Cloud DNS?

**Answer:** Managed authoritative DNS with public and private zones. Public zones resolve internet names; private zones resolve names for authorized VPC networks.

### 060. What is the difference between Premium and Standard Network Service Tiers?

**Answer:** Premium generally carries traffic across Google's backbone closer to users; Standard uses public internet routing more extensively. Neither guarantees that every end-to-end packet avoids the public internet.

***

## TOP 0451–0460 – Rekcja czasowników: für, um, über

| Nr  | Niemiecki                                                 | Angielski                                            | Polski                                                 | Gramatyka                          |
|-----|-----------------------------------------------------------|------------------------------------------------------|--------------------------------------------------------|------------------------------------|
| 451 | Ich interessiere mich besonders für moderne Technologien. | I am particularly interested in modern technologies. | Szczególnie interesuję się nowoczesnymi technologiami. | sich interessieren für + Akkusativ |
| 452 | Wir haben uns für die günstigere Variante entschieden.    | We decided on the cheaper option.                    | Zdecydowaliśmy się na tańszy wariant.                  | sich entscheiden für + Akkusativ   |
| 453 | Sie setzt sich für die Rechte der Arbeitnehmer ein.       | She advocates for workers' rights.                   | Działa na rzecz praw pracowników.                      | sich einsetzen für + Akkusativ     |
| 454 | Ich möchte mich für die Verspätung entschuldigen.         | I would like to apologise for the delay.             | Chciałbym przeprosić za spóźnienie.                    | sich entschuldigen für + Akkusativ |
| 455 | Er bewirbt sich um eine neue Stelle.                      | He is applying for a new job.                        | Ubiega się o nowe stanowisko.                          | sich bewerben um + Akkusativ       |
| 456 | Ich kümmere mich um die notwendigen Unterlagen.           | I will take care of the necessary documents.         | Zajmę się niezbędnymi dokumentami.                     | sich kümmern um + Akkusativ        |
| 457 | Wir bitten Sie um etwas Geduld.                           | We ask you for a little patience.                    | Prosimy Pana/Panią o odrobinę cierpliwości.            | bitten um + Akkusativ              |
| 458 | Wir müssen über die möglichen Folgen nachdenken.          | We have to think about the possible consequences.    | Musimy zastanowić się nad możliwymi konsekwencjami.    | nachdenken über + Akkusativ        |
| 459 | Der Kunde beschwert sich über die schlechte Qualität.     | The customer complains about the poor quality.       | Klient skarży się na niską jakość.                     | sich beschweren über + Akkusativ   |
| 460 | Ich habe mich sehr über deine Nachricht gefreut.          | I was very happy to receive your message.            | Bardzo ucieszyłem się z twojej wiadomości.             | sich freuen über + Akkusativ       |

***


## 4. Load balancing, edge security and network troubleshooting

*Source notes: GoogleCloudNetworking.md; GCPSecurity.md; SecurityAndNetworkingPracticeTest.md.*

### 061. What is a load balancer?

**Answer:** It distributes traffic among healthy backends using a frontend, forwarding configuration and backend resources. It improves availability and capacity but does not repair application-level data consistency.

### 062. What is an Application Load Balancer?

**Answer:** A Layer 7 proxy load balancer for HTTP(S), supporting host and path routing and TLS termination. Choose an external or internal and regional or global variant as required.

### 063. What is a Network Load Balancer?

**Answer:** A Layer 4 load balancer for supported transport protocols. Google Cloud offers proxy and passthrough variants; select based on protocol, source IP preservation and scope.

### 064. What is proxy versus passthrough load balancing?

**Answer:** A proxy terminates the client connection and creates a backend connection. Passthrough forwards packets to backends without terminating the transport connection at the load balancer.

### 065. What is internal versus external load balancing?

**Answer:** Internal load balancers expose private frontends for authorized network clients. External load balancers expose public frontends. Both require appropriate backend and network security.

### 066. What is a backend service?

**Answer:** A load-balancing configuration describing backend groups, balancing behavior and health checks where supported. It is distinct from the frontend IP and forwarding rule.

### 067. What is a network endpoint group (NEG)?

**Answer:** A collection of endpoints used as load-balancing backends. Types include VM IP/port endpoints and serverless NEGs for supported serverless services.

### 068. Why are health checks important?

**Answer:** They determine whether supported backends should receive new traffic. Configure a meaningful endpoint and allow required probe traffic; health checks are not a substitute for end-to-end monitoring.

### 069. What is Cloud Armor?

**Answer:** A security policy service for supported load balancers, providing WAF rules, IP-based controls, rate limiting and DDoS protections. It complements rather than replaces application authorization.

### 070. What is Cloud CDN?

**Answer:** An edge cache for cacheable content delivered through supported external Application Load Balancers. It reduces origin load and latency; cache keys, TTLs and invalidation determine behavior.

***

## TOP 0461–0470 – Rekcja czasowników: mit, von, zu

| Nr  | Niemiecki                                                 | Angielski                                        | Polski                                                    | Gramatyka                     |
|-----|-----------------------------------------------------------|--------------------------------------------------|-----------------------------------------------------------|-------------------------------|
| 461 | Ich beschäftige mich beruflich mit Datenanalyse.          | I work with data analysis professionally.        | Zawodowo zajmuję się analizą danych.                      | sich beschäftigen mit + Dativ |
| 462 | Wir rechnen mit zusätzlichen Kosten.                      | We expect additional costs.                      | Liczymy się z dodatkowymi kosztami.                       | rechnen mit + Dativ           |
| 463 | Ich möchte mich mit diesem Thema genauer befassen.        | I would like to examine this topic more closely. | Chciałbym dokładniej zająć się tym tematem.               | sich befassen mit + Dativ     |
| 464 | Wir haben uns mit dem Lieferanten geeinigt.               | We reached an agreement with the supplier.       | Doszliśmy do porozumienia z dostawcą.                     | sich einigen mit + Dativ      |
| 465 | Der Erfolg hängt von mehreren Faktoren ab.                | Success depends on several factors.              | Sukces zależy od kilku czynników.                         | abhängen von + Dativ          |
| 466 | Alle Mitarbeiter profitieren von dieser Veränderung.      | All employees benefit from this change.          | Wszyscy pracownicy korzystają na tej zmianie.             | profitieren von + Dativ       |
| 467 | Ich träume von einem unabhängigen Leben.                  | I dream of an independent life.                  | Marzę o niezależnym życiu.                                | träumen von + Dativ           |
| 468 | Diese Maßnahme trägt zur Verbesserung der Qualität bei.   | This measure contributes to improving quality.   | To działanie przyczynia się do poprawy jakości.           | beitragen zu + Dativ          |
| 469 | Zu viel Stress kann zu gesundheitlichen Problemen führen. | Too much stress can lead to health problems.     | Zbyt dużo stresu może prowadzić do problemów zdrowotnych. | führen zu + Dativ             |
| 470 | Ich rate dir zu einer gründlichen Vorbereitung.           | I advise you to prepare thoroughly.              | Radzę ci dokładnie się przygotować.                       | raten zu + Dativ              |

***


### 071. What is TLS termination?

**Answer:** The proxy or load balancer decrypts the client TLS connection. Backend encryption is a separate configuration decision. Certificates establish server identity; SSL policies control supported TLS settings.

### 072. How do you protect a private VM's administrative access?

**Answer:** Avoid public IPs where possible, use IAP TCP forwarding and OS Login, restrict firewall sources and grant narrowly scoped IAM permissions.

### 073. What are VPC Flow Logs?

**Answer:** Sampled and aggregated records of network flows for supported resources. They help analyze communication patterns and investigate traffic, but are not full packet captures.

### 074. What is firewall rules logging?

**Answer:** Logging of connections matching enabled firewall rules, useful for investigating allowed or denied traffic. It differs from general flow telemetry.

### 075. What is Network Intelligence Center?

**Answer:** A collection of network visibility and troubleshooting tools, including Connectivity Tests and topology views. Use it to analyze paths, configuration and network behavior.

### 076. How do you troubleshoot a VM that cannot reach another VM?

**Answer:** Check IP and DNS, subnet and route selection, effective firewall policies, target tags or service accounts, guest OS firewall and listening application. Use Connectivity Tests and logs.

### 077. How do you troubleshoot a load balancer returning errors?

**Answer:** Check backend health, health-check firewall access, backend port and protocol, URL routing, TLS settings and application logs. Distinguish proxy-generated errors from backend responses.

### 078. Why avoid overlapping CIDR ranges in hybrid networks?

**Answer:** Overlaps create ambiguous routing and can prevent peering or route exchange. Plan non-overlapping address space before connecting VPCs and on-premises networks.

### 079. What determines network transfer cost?

**Answer:** Source and destination location, service, traffic direction and network tier can affect charges. Cross-region and internet egress often cost more than local traffic; verify current pricing.

### 080. How do you design a resilient hybrid connection?

**Answer:** Use redundant tunnels or interconnect attachments, independent failure domains and BGP failover. Test route convergence and capacity during failures rather than assuming redundancy works.

***

## TOP 0471–0480 – Rekcja czasowników: nach, bei, vor, unter

| Nr  | Niemiecki                                                     | Angielski                                         | Polski                                                    | Gramatyka                    |
|-----|---------------------------------------------------------------|---------------------------------------------------|-----------------------------------------------------------|------------------------------|
| 471 | Wir suchen nach einer geeigneten Lösung.                      | We are looking for a suitable solution.           | Szukamy odpowiedniego rozwiązania.                        | suchen nach + Dativ          |
| 472 | Ich möchte mich nach dem aktuellen Stand erkundigen.          | I would like to inquire about the current status. | Chciałbym dowiedzieć się, jaki jest aktualny stan sprawy. | sich erkundigen nach + Dativ |
| 473 | Sie sehnt sich nach Ruhe und Freiheit.                        | She longs for peace and freedom.                  | Tęskni za spokojem i wolnością.                           | sich sehnen nach + Dativ     |
| 474 | Ich habe mich bei einem internationalen Unternehmen beworben. | I applied to an international company.            | Złożyłem aplikację do międzynarodowego przedsiębiorstwa.  | sich bewerben bei + Dativ    |
| 475 | Wir bedanken uns bei Ihnen für die Unterstützung.             | We thank you for your support.                    | Dziękujemy Panu/Pani za wsparcie.                         | sich bedanken bei + Dativ    |
| 476 | Ich helfe dir gerne bei der Vorbereitung.                     | I am happy to help you with the preparation.      | Chętnie pomogę ci w przygotowaniach.                      | helfen bei + Dativ           |
| 477 | Die Experten warnen vor möglichen Gefahren.                   | The experts warn of potential dangers.            | Eksperci ostrzegają przed możliwymi zagrożeniami.         | warnen vor + Dativ           |
| 478 | Diese Kleidung schützt vor Kälte und Wind.                    | This clothing protects against cold and wind.     | Ta odzież chroni przed zimnem i wiatrem.                  | schützen vor + Dativ         |
| 479 | Viele Menschen leiden unter ständigem Zeitdruck.              | Many people suffer from constant time pressure.   | Wiele osób cierpi z powodu ciągłej presji czasu.          | leiden unter + Dativ         |
| 480 | Ich fürchte mich vor unvorhersehbaren Veränderungen.          | I am afraid of unpredictable changes.             | Obawiam się nieprzewidywalnych zmian.                     | sich fürchten vor + Dativ    |

***


## 5. Compute Engine and virtual machine migration

*Source notes: GCPComputeEngine.md; ComputeEnginePracticeTest.md; GoogleCloud.md.*

### 081. What is Compute Engine?

**Answer:** Google Cloud's infrastructure service for virtual machines. You choose machine resources, OS images, disks and networking and remain responsible for guest OS and application administration.

### 082. How do you choose a VM machine type?

**Answer:** Match CPU, memory, accelerator and storage requirements to workload measurements. General-purpose, compute-optimized and memory-optimized families serve different needs; availability varies by location.

### 083. What is a custom machine type?

**Answer:** A supported configuration with selected vCPU and memory values rather than a fixed predefined shape. It can reduce waste when workload requirements do not match standard types.

### 084. What is an instance template?

**Answer:** A reusable immutable VM configuration containing machine type, image, disks, networking and metadata. Create a new template to change a managed group's configuration.

### 085. What is a managed instance group (MIG)?

**Answer:** A group of VMs managed from templates, supporting desired size, autoscaling, autohealing and rolling updates. Regional MIGs distribute instances across zones.

### 086. What is an unmanaged instance group?

**Answer:** A logical collection of individually managed VMs, potentially with different configurations. It does not provide the same template-based autoscaling and autohealing as a MIG.

### 087. How does MIG autoscaling work?

**Answer:** It adjusts group size using configured signals such as CPU, load-balancing capacity or supported monitoring metrics. Configure min/max size and initialization behavior to avoid unstable scaling.

### 088. What is autohealing versus autoscaling?

**Answer:** Autohealing replaces unhealthy instances to maintain desired capacity; autoscaling changes desired capacity in response to demand. Use suitable health checks and initialization periods.

### 089. What is a VM startup script?

**Answer:** A script supplied through metadata that runs during VM startup using the guest environment. Make it idempotent and avoid embedding credentials in metadata.

### 090. What is a VM image versus a snapshot?

**Answer:** An image is a reusable disk template for provisioning; a snapshot captures disk contents for backup and restoration. Standard snapshots are incremental in storage usage after the initial snapshot.

***

## TOP 0481–0490 – Pronominaladverbien: darauf, darüber, damit, davon

| Nr  | Niemiecki                                                | Angielski                                      | Polski                                                   | Gramatyka                     |
|-----|----------------------------------------------------------|------------------------------------------------|----------------------------------------------------------|-------------------------------|
| 481 | Ich warte schon seit Tagen darauf.                       | I have been waiting for it for days.           | Czekam na to już od kilku dni.                           | darauf – warten auf           |
| 482 | Wir sollten noch einmal darüber nachdenken.              | We should think about it again.                | Powinniśmy jeszcze raz się nad tym zastanowić.           | darüber – nachdenken über     |
| 483 | Ich bin damit vollkommen zufrieden.                      | I am completely satisfied with it.             | Jestem z tego całkowicie zadowolony.                     | damit – zufrieden mit         |
| 484 | Der Erfolg hängt davon ab, wie gut wir vorbereitet sind. | Success depends on how well prepared we are.   | Sukces zależy od tego, jak dobrze jesteśmy przygotowani. | davon – abhängen von          |
| 485 | Ich kann mich nicht mehr daran erinnern.                 | I can no longer remember it.                   | Nie mogę już sobie tego przypomnieć.                     | daran – sich erinnern an      |
| 486 | Wir haben uns bewusst dafür entschieden.                 | We deliberately decided in favour of it.       | Świadomie się na to zdecydowaliśmy.                      | dafür – sich entscheiden für  |
| 487 | Ich kümmere mich morgen darum.                           | I will take care of it tomorrow.               | Zajmę się tym jutro.                                     | darum – sich kümmern um       |
| 488 | Damit habe ich überhaupt nicht gerechnet.                | I did not expect that at all.                  | W ogóle się tego nie spodziewałem.                       | damit – rechnen mit           |
| 489 | Ich möchte mich nicht länger damit beschäftigen.         | I do not want to deal with it any longer.      | Nie chcę się tym dłużej zajmować.                        | damit – sich beschäftigen mit |
| 490 | Wir müssen darauf achten, keine Fehler zu machen.        | We have to make sure not to make any mistakes. | Musimy uważać, aby nie popełniać błędów.                 | darauf + Infinitiv mit zu     |

***


### 091. What is Persistent Disk versus Local SSD?

**Answer:** Persistent Disk provides durable network-attached block storage. Local SSD offers high-performance locally attached temporary storage whose data can be lost during certain VM lifecycle events.

### 092. What is a regional persistent disk?

**Answer:** A disk synchronously replicated across two zones in a region. It supports zonal failure recovery when paired with appropriate VM failover; it does not automatically restart the application elsewhere.

### 093. What is a Spot VM?

**Answer:** A discounted VM that can be preempted by Google. Use it for fault-tolerant batch workloads, distributed processing or replaceable workers, not as the sole capacity for critical services.

### 094. What are committed use and sustained use discounts?

**Answer:** Commitments exchange a usage or spending commitment for discounts. Sustained use discounts apply automatically to eligible resources based on usage. Eligibility differs by machine family and pricing model.

### 095. What is Shielded VM?

**Answer:** A VM security configuration supporting Secure Boot, virtual TPM and integrity monitoring. These features help detect or prevent boot-chain tampering; they do not replace OS patching.

### 096. What is OS Login?

**Answer:** IAM-based management of SSH access to Linux VMs using centralized identities and POSIX account information. It avoids relying solely on manually distributed SSH keys.

### 097. What is VM Manager?

**Answer:** A suite for supported Compute Engine guest OS management, including inventory, patching and OS policies. It helps standardize fleet maintenance.

### 098. How do you migrate a legacy VM to Google Cloud?

**Answer:** Assess compatibility and dependencies, provision networking and IAM, replicate disks with supported migration tooling, test a target VM, perform cutover and validate. Keep a rollback plan.

### 099. What is configuration drift?

**Answer:** A divergence between intended and actual infrastructure configuration. Use versioned IaC, controlled changes and periodic reconciliation to detect and correct it.

### 100. How do you design a highly available VM application?

**Answer:** Use a regional MIG across zones, health-checked load balancing, stateless instances and resilient external data storage. Plan regional DR separately if required.

***

## TOP 0491–0500 – Fragewörter: worauf, worüber, womit, wovon

| Nr  | Niemiecki                              | Angielski                                | Polski                             | Gramatyka                      |
|-----|----------------------------------------|------------------------------------------|------------------------------------|--------------------------------|
| 491 | Worauf wartest du eigentlich?          | What exactly are you waiting for?        | Na co właściwie czekasz?           | worauf – warten auf            |
| 492 | Worüber habt ihr gestern gesprochen?   | What did you talk about yesterday?       | O czym wczoraj rozmawialiście?     | worüber – sprechen über        |
| 493 | Womit beschäftigst du dich zurzeit?    | What are you working on at the moment?   | Czym się obecnie zajmujesz?        | womit – sich beschäftigen mit  |
| 494 | Wovon hängt diese Entscheidung ab?     | What does this decision depend on?       | Od czego zależy ta decyzja?        | wovon – abhängen von           |
| 495 | Woran denkst du gerade?                | What are you thinking about right now?   | O czym teraz myślisz?              | woran – denken an              |
| 496 | Wofür interessierst du dich besonders? | What are you particularly interested in? | Czym szczególnie się interesujesz? | wofür – sich interessieren für |
| 497 | Worum geht es in diesem Gespräch?      | What is this conversation about?         | O co chodzi w tej rozmowie?        | worum – es geht um             |
| 498 | Wonach suchst du genau?                | What exactly are you looking for?        | Czego dokładnie szukasz?           | wonach – suchen nach           |
| 499 | Wovor hast du am meisten Angst?        | What are you most afraid of?             | Czego najbardziej się boisz?       | wovor – Angst haben vor        |
| 500 | Wozu dient diese Funktion?             | What is this function used for?          | Do czego służy ta funkcja?         | wozu – dienen zu               |

***


## 6. Containers, Kubernetes and execution environments

*Source notes: GCPKubernetes.md; GoogleCloud.md; ComputeEnginePracticeTest.md.*

### 101. What is a container versus a virtual machine?

**Answer:** A container isolates processes while sharing the host kernel; a VM runs a guest OS on virtualized hardware. Containers typically start faster and package application dependencies more compactly.

### 102. What is a container image?

**Answer:** An immutable packaged filesystem and runtime configuration, usually built from layers. A container is a running instance of an image; writable runtime state is separate from image layers.

### 103. What is Kubernetes?

**Answer:** A declarative container orchestration platform that schedules workloads, reconciles desired state, manages service discovery and supports scaling and rolling updates.

### 104. What is a Kubernetes Pod?

**Answer:** The smallest schedulable Kubernetes unit, containing one or more tightly coupled containers sharing networking and optionally volumes. Pods are replaceable rather than permanent servers.

### 105. What is a Kubernetes Deployment?

**Answer:** A controller managing stateless application replicas through ReplicaSets. It supports declarative updates and rollout history.

### 106. What is a ReplicaSet?

**Answer:** A controller maintaining a desired number of matching Pods. Deployments normally manage ReplicaSets for you.

### 107. What is a Kubernetes Service?

**Answer:** A stable network abstraction for a set of endpoints, often selected by Pod labels. It decouples clients from changing Pod IP addresses.

### 108. What are ClusterIP, NodePort and LoadBalancer Services?

**Answer:** ClusterIP exposes an internal cluster endpoint; NodePort exposes a port on nodes; LoadBalancer requests an external or internal cloud load balancer depending on configuration.

### 109. What are the Kubernetes control-plane components?

**Answer:** The API server exposes the API, etcd stores cluster state, the scheduler assigns Pods to nodes and controllers reconcile desired state. GKE manages the control plane.

### 110. What are kubelet and kubectl?

**Answer:** Kubelet is the node agent that ensures assigned Pods run. `kubectl` is a client for interacting with the Kubernetes API, such as `kubectl get pods` or `kubectl describe pod`.

***

## TOP 0501–0510 – Konjunktiv II: wäre, hätte

| Nr  | Niemiecki                                     | Angielski                                                   | Polski                                                   | Gramatyka                        |
|-----|-----------------------------------------------|-------------------------------------------------------------|----------------------------------------------------------|----------------------------------|
| 501 | Ich wäre jetzt lieber zu Hause.               | I would rather be at home now.                              | Wolałbym być teraz w domu.                               | Konjunktiv II – wäre             |
| 502 | Das wäre eine gute Gelegenheit.               | That would be a good opportunity.                           | To byłaby dobra okazja.                                  | Konjunktiv II – sein             |
| 503 | Ohne deine Hilfe wäre alles viel schwieriger. | Without your help, everything would be much more difficult. | Bez twojej pomocy wszystko byłoby znacznie trudniejsze.  | ohne + Akkusativ + Konjunktiv II |
| 504 | Ich hätte gerne mehr Freizeit.                | I would like to have more free time.                        | Chciałbym mieć więcej wolnego czasu.                     | Konjunktiv II – hätte            |
| 505 | Wir hätten dann genug Geld für die Reise.     | We would then have enough money for the trip.               | Mielibyśmy wtedy wystarczająco dużo pieniędzy na podróż. | Konjunktiv II – haben            |
| 506 | Wäre das für dich ein Problem?                | Would that be a problem for you?                            | Czy byłby to dla ciebie problem?                         | Ja-Nein-Frage mit wäre           |
| 507 | Das wäre mir persönlich zu riskant.           | That would be too risky for me personally.                  | Dla mnie osobiście byłoby to zbyt ryzykowne.             | wäre + Dativ                     |
| 508 | Ich wäre mit beiden Möglichkeiten zufrieden.  | I would be satisfied with either option.                    | Byłbym zadowolony z obu możliwości.                      | wäre + zufrieden mit             |
| 509 | Hättest du morgen etwas mehr Zeit?            | Would you have a little more time tomorrow?                 | Czy miałbyś jutro trochę więcej czasu?                   | Frage mit hätte                  |
| 510 | Es wäre besser, jetzt eine Pause zu machen.   | It would be better to take a break now.                     | Lepiej byłoby teraz zrobić sobie przerwę.                | wäre + Infinitiv mit zu          |

***


### 111. What is GKE Standard versus Autopilot?

**Answer:** Standard provides more control over node pools and infrastructure. Autopilot manages node provisioning and many operational settings, with workload configuration constraints and a different resource billing model.

### 112. What is a Kubernetes namespace?

**Answer:** A logical scope for names and many resources within a cluster. Combine namespaces with RBAC, quotas and network policies; a namespace alone is not a complete security boundary.

### 113. What are Kubernetes requests and limits?

**Answer:** Requests guide scheduling and resource allocation; limits constrain runtime consumption. CPU limits can cause throttling, while exceeding memory limits can trigger OOM termination.

### 114. What are liveness, readiness and startup probes?

**Answer:** Liveness detects when a container should restart, readiness determines whether it should receive Service traffic, and startup probes protect slow-starting applications from premature liveness failures.

### 115. What are Kubernetes volumes, PVs and PVCs?

**Answer:** Volumes expose storage to Pods. PersistentVolumes represent storage resources; PersistentVolumeClaims request storage. StorageClasses define dynamic provisioning behavior.

### 116. What is a StatefulSet versus a DaemonSet?

**Answer:** StatefulSets provide stable identities and storage association for stateful replicas. DaemonSets run a Pod on each eligible node, commonly for infrastructure agents.

### 117. What is Kubernetes RBAC versus network policy?

**Answer:** RBAC authorizes Kubernetes API operations. Network policies restrict supported Pod network flows when enforced by the networking implementation. Neither replaces the other.

### 118. What is Cloud Run?

**Answer:** A managed container execution platform for HTTP services and jobs. Services autoscale with demand and can scale to zero; jobs run tasks to completion. Use it when cluster-level control is unnecessary.

### 119. What is App Engine Standard versus Flexible?

**Answer:** Standard uses managed language runtimes with strong platform abstraction and scaling capabilities. Flexible uses container-based runtimes on managed VMs and offers more customization with different scaling and cost behavior.

### 120. When should you choose Compute Engine, GKE, Cloud Run or functions?

**Answer:** Choose VMs for OS control, GKE for Kubernetes orchestration, Cloud Run for managed container execution, and functions for focused HTTP or event handlers. Cloud Functions is also referred to as Cloud Run functions in newer terminology.

***

## TOP 0511–0520 – Konjunktiv II: würde + Infinitiv

| Nr   | Niemiecki                                           | Angielski                                             | Polski                                        | Gramatyka                        |
|------|-----------------------------------------------------|-------------------------------------------------------|-----------------------------------------------|----------------------------------|
| 511  | Ich würde gerne länger im Ausland leben.            | I would like to live abroad for longer.               | Chciałbym dłużej mieszkać za granicą.         | würde + Infinitiv                |
| 512  | An deiner Stelle würde ich das Angebot annehmen.    | If I were you, I would accept the offer.              | Na twoim miejscu przyjąłbym tę ofertę.        | An deiner Stelle + Konjunktiv II |
| 513  | Wir würden gerne mehr darüber erfahren.             | We would like to learn more about it.                 | Chcielibyśmy dowiedzieć się o tym więcej.     | würde + gerne                    |
| 514  | Ich würde diese Entscheidung nicht bereuen.         | I would not regret this decision.                     | Nie żałowałbym tej decyzji.                   | würde + Negation                 |
| 515  | Was würdest du in dieser Situation tun?             | What would you do in this situation?                  | Co zrobiłbyś w tej sytuacji?                  | W-Frage mit würde                |
| 516  | Ich würde mich zunächst gründlich informieren.      | I would first gather detailed information.            | Najpierw dokładnie bym się poinformował.      | würde + Reflexivverb             |
| 517  | Meine Eltern würden uns bestimmt unterstützen.      | My parents would certainly support us.                | Moi rodzice z pewnością by nas wsparli.       | würde + Vermutung                |
| 518  | Ich würde lieber eine andere Lösung ausprobieren.   | I would rather try a different solution.              | Wolałbym wypróbować inne rozwiązanie.         | würde + lieber                   |
| 519  | Ohne einen konkreten Plan würde ich nicht anfangen. | I would not start without a specific plan.            | Nie zaczynałbym bez konkretnego planu.        | würde + trennbares Verb          |
| 520  | Unter diesen Umständen würde ich anders reagieren.  | Under these circumstances, I would react differently. | W tych okolicznościach zareagowałbym inaczej. | würde + hypothetische Situation  |

***


## 7. Storage and operational databases

*Source notes: GoogleCloud.md; StorageOnTheCloud.md; SecurityAndCompliancePracticeTest.md.*

### 121. What is object, block and file storage?

**Answer:** Object storage exposes named objects through APIs (Cloud Storage); block storage exposes disks (Persistent Disk); file storage exposes shared filesystem semantics (Filestore, based on NFS).

### 122. What is a Cloud Storage bucket?

**Answer:** A globally uniquely named container for objects with location, access and lifecycle configuration. Bucket names cannot be renamed in place; migration requires a new bucket and object copying.

### 123. What are Cloud Storage storage classes?

**Answer:** Standard for frequent access, Nearline for infrequent access (30-day minimum), Coldline (90 days) and Archive (365 days). Colder classes generally reduce storage price but increase retrieval and early deletion costs.

### 124. What is storage class versus bucket location?

**Answer:** Class controls storage pricing and access economics; location controls geographic placement and affects availability and transfer costs. Archive is online storage, not offline tape retrieval.

### 125. What is Object Lifecycle Management?

**Answer:** Rules automatically delete objects or transition storage class based on supported conditions such as age. Use it for predictable retention and cost optimization.

### 126. What is object versioning?

**Answer:** It preserves noncurrent object generations when live objects are replaced or deleted, subject to configuration. Lifecycle rules can remove old versions to control costs.

### 127. What is a bucket retention policy?

**Answer:** It prevents deletion or replacement of protected objects before the retention period expires. Bucket Lock makes the retention policy irreversible in relevant respects; test compliance settings carefully.

### 128. What is a signed URL?

**Answer:** A time-limited bearer URL authorizing a specific Cloud Storage operation on an object. It enables direct downloads or uploads without granting the client general bucket IAM access.

### 129. What is uniform bucket-level access?

**Answer:** It disables object ACL-based access and uses IAM for authorization. It simplifies permission management and reduces accidental exposure through object-specific ACLs.

### 130. How do you handle transient Cloud Storage API errors?

**Answer:** Use bounded truncated exponential backoff with jitter and retry only safe or idempotent operations. Generation preconditions can protect writes from duplicate or conflicting updates.

***

## TOP 0521–0530 – Konjunktiv II: czasowniki modalne

| Nr  | Niemiecki                                          | Angielski                                            | Polski                                                | Gramatyka                   |
|-----|----------------------------------------------------|------------------------------------------------------|-------------------------------------------------------|-----------------------------|
| 521 | Wir könnten gemeinsam eine Lösung finden.          | We could find a solution together.                   | Moglibyśmy wspólnie znaleźć rozwiązanie.              | Konjunktiv II – könnte      |
| 522 | Ich könnte dir bei der Übersetzung helfen.         | I could help you with the translation.               | Mógłbym pomóc ci w tłumaczeniu.                       | könnte + Infinitiv          |
| 523 | Dafür müsste ich meine Pläne ändern.               | I would have to change my plans for that.            | W tym celu musiałbym zmienić swoje plany.             | Konjunktiv II – müsste      |
| 524 | Wir müssten die Kosten genauer berechnen.          | We would have to calculate the costs more precisely. | Musielibyśmy dokładniej obliczyć koszty.              | müsste + Infinitiv          |
| 525 | Das dürfte kein großes Problem sein.               | That should not be a major problem.                  | To raczej nie powinno stanowić dużego problemu.       | dürfte – Vermutung          |
| 526 | Die Reparatur dürfte ungefähr zwei Stunden dauern. | The repair will probably take about two hours.       | Naprawa prawdopodobnie potrwa około dwóch godzin.     | dürfte – Wahrscheinlichkeit |
| 527 | Du solltest deine Möglichkeiten besser nutzen.     | You should make better use of your opportunities.    | Powinieneś lepiej wykorzystywać swoje możliwości.     | Konjunktiv II – sollte      |
| 528 | Wir sollten uns nicht unter Druck setzen lassen.   | We should not let ourselves be put under pressure.   | Nie powinniśmy pozwalać, aby wywierano na nas presję. | sollte + lassen             |
| 529 | Könnte das mit dem Wetter zusammenhängen?          | Could that be related to the weather?                | Czy mogłoby to mieć związek z pogodą?                 | könnte – Möglichkeit        |
| 530 | Müsstest du dafür einen Kredit aufnehmen?          | Would you have to take out a loan for that?          | Czy musiałbyś w tym celu zaciągnąć kredyt?            | Frage mit müsste            |

***


### 131. What is Cloud SQL?

**Answer:** Managed relational databases for MySQL, PostgreSQL and SQL Server. Suitable for conventional transactional applications requiring SQL, relational constraints and familiar database tools.

### 132. What is Cloud SQL HA versus a read replica?

**Answer:** HA uses a standby in another zone for failover; read replicas serve read workloads and typically replicate asynchronously. Neither replaces backups or point-in-time recovery.

### 133. What is Cloud Spanner?

**Answer:** A distributed relational database with horizontal scaling and strong transactional consistency. Choose it for demanding distributed transactional workloads rather than simply because a database is large.

### 134. What is Bigtable?

**Answer:** A distributed wide-column NoSQL database optimized for high-throughput, low-latency key-based access, such as time series and IoT. It is not a relational database or a general analytics warehouse.

### 135. How should Bigtable row keys be designed?

**Answer:** Design keys around access patterns and avoid monotonically increasing leading keys that concentrate writes. Use suitable prefixes or hashing while preserving required range-scan behavior.

### 136. What is Firestore?

**Answer:** A managed document database supporting flexible document structures, indexed queries and transactions. Native mode supports real-time client features and offline-capable SDKs.

### 137. What is Firestore in Datastore mode?

**Answer:** A Firestore database mode compatible with the Datastore API and entity-oriented application model. It differs from Native mode in APIs and client capabilities; both are managed NoSQL options.

### 138. What is denormalization in a NoSQL database?

**Answer:** Duplicating or embedding data to serve access patterns without joins. It improves some reads at the cost of additional writes, storage and consistency management.

### 139. What is Memorystore?

**Answer:** Managed in-memory data services used for caching and low-latency access. Define TTLs, eviction behavior and cache invalidation; do not assume cached data is a durable system of record.

### 140. How do you select a storage or database service?

**Answer:** Choose Cloud Storage for objects, Filestore for shared files, Cloud SQL for conventional OLTP, Spanner for distributed relational transactions, Firestore for documents, Bigtable for high-throughput key access and BigQuery for analytics.

***

## TOP 0531–0540 – Hipotetyczne zdania warunkowe

| Nr  | Niemiecki                                                                 | Angielski                                                       | Polski                                                              | Gramatyka                           |
|-----|---------------------------------------------------------------------------|-----------------------------------------------------------------|---------------------------------------------------------------------|-------------------------------------|
| 531 | Wenn ich mehr Zeit hätte, würde ich öfter reisen.                         | If I had more time, I would travel more often.                  | Gdybym miał więcej czasu, częściej bym podróżował.                  | Irrealer Konditionalsatz            |
| 532 | Wenn ich besser Deutsch könnte, würde ich mich sicherer fühlen.           | If my German were better, I would feel more confident.          | Gdybym lepiej znał niemiecki, czułbym się pewniej.                  | wenn + könnte                       |
| 533 | Wenn das Wetter besser wäre, könnten wir draußen essen.                   | If the weather were better, we could eat outside.               | Gdyby pogoda była lepsza, moglibyśmy zjeść na zewnątrz.             | wenn + wäre + könnte                |
| 534 | Wenn wir näher am Zentrum wohnen würden, bräuchten wir kein Auto.         | If we lived closer to the city centre, we would not need a car. | Gdybyśmy mieszkali bliżej centrum, nie potrzebowalibyśmy samochodu. | würde + bräuchte                    |
| 535 | Wenn du mehr schlafen würdest, wärst du weniger müde.                     | If you slept more, you would be less tired.                     | Gdybyś więcej spał, byłbyś mniej zmęczony.                          | wenn + würde + wäre                 |
| 536 | Wenn ich an deiner Stelle wäre, würde ich noch etwas warten.              | If I were you, I would wait a little longer.                    | Gdybym był na twoim miejscu, jeszcze trochę bym poczekał.           | Hypothetischer Ratschlag            |
| 537 | Wenn die Preise niedriger wären, würden mehr Menschen das Produkt kaufen. | If prices were lower, more people would buy the product.        | Gdyby ceny były niższe, więcej osób kupowałoby ten produkt.         | wenn + Komparativ                   |
| 538 | Wenn wir früher anfangen könnten, wären wir schneller fertig.             | If we could start earlier, we would finish sooner.              | Gdybyśmy mogli zacząć wcześniej, skończylibyśmy szybciej.           | wenn + Modalverb im Konjunktiv II   |
| 539 | Wenn ich genug Geld hätte, würde ich ein eigenes Unternehmen gründen.     | If I had enough money, I would start my own company.            | Gdybym miał wystarczająco dużo pieniędzy, założyłbym własną firmę.  | wenn + hätte + würde                |
| 540 | Wenn jeder seinen Teil beitragen würde, könnten wir viel erreichen.       | If everyone did their part, we could achieve a lot.             | Gdyby każdy wniósł swój wkład, moglibyśmy wiele osiągnąć.           | Irrealer Konditionalsatz mit könnte |

***


## 8. Messaging, data analytics and machine learning

*Source notes: GoogleCloud.md; StorageOnTheCloud.md; SecurityAndCompliancePracticeTest.md.*

### 141. What is Pub/Sub?

**Answer:** A managed asynchronous messaging service. Publishers send messages to topics; subscribers consume them through subscriptions, decoupling producers from consumers in time and capacity.

### 142. What is a topic versus a subscription?

**Answer:** A topic receives publications; a subscription tracks delivery and acknowledgment independently. Multiple subscriptions provide fan-out, while consumers sharing one subscription divide work.

### 143. What is push versus pull delivery?

**Answer:** Push sends messages to an HTTPS endpoint; pull consumers request or stream messages and explicitly acknowledge them. Push fits HTTP serverless services; pull provides more consumer-side flow control.

### 144. What happens when a Pub/Sub acknowledgment deadline expires?

**Answer:** The message becomes eligible for redelivery. Acknowledge only after successful processing; extend the deadline for legitimate long-running work where supported.

### 145. What is at-least-once delivery?

**Answer:** A message may be delivered more than once. Consumers should be idempotent, using stable business identifiers and atomic deduplication where needed. Pub/Sub defaults to at-least-once delivery.

### 146. How does Pub/Sub support loose coupling and buffering?

**Answer:** Producers publish without waiting for consumers to finish. Subscriptions buffer unacknowledged messages within retention limits, absorbing temporary load spikes or consumer outages.

### 147. What is the fan-out pattern?

**Answer:** Multiple independent subscriptions receive messages from one topic, enabling separate consumers such as analytics, notifications and audit processing without producer-specific integrations.

### 148. What is a dead-letter topic?

**Answer:** A destination for messages that repeatedly fail delivery or processing under a configured policy. Delivery attempt limits are approximate; configure required IAM and monitor the dead-letter subscription.

### 149. What is Dataflow?

**Answer:** Managed batch and streaming processing based on Apache Beam. It executes transformations, windowing and aggregation without requiring you to manage a processing cluster.

### 150. What is Dataproc?

**Answer:** Managed Spark and Hadoop processing for existing ecosystem workloads. Use it for compatible jobs and libraries when cluster-based processing or supported serverless Spark execution is appropriate.

***

## TOP 0541–0550 – Życzenia i nierealne sytuacje

| Nr  | Niemiecki                                                        | Angielski                                                | Polski                                                          | Gramatyka                       |
|-----|------------------------------------------------------------------|----------------------------------------------------------|-----------------------------------------------------------------|---------------------------------|
| 541 | Wenn ich doch mehr Geduld hätte!                                 | If only I had more patience!                             | Gdybym tylko miał więcej cierpliwości!                          | Irrealer Wunschsatz mit doch    |
| 542 | Wäre ich doch jetzt am Meer!                                     | If only I were by the sea now!                           | Gdybym tylko był teraz nad morzem!                              | Wunschsatz ohne wenn            |
| 543 | Wenn es doch endlich aufhören würde zu regnen!                   | If only it would finally stop raining!                   | Gdyby tylko wreszcie przestało padać!                           | Wunschsatz mit würde            |
| 544 | Ich wünschte, ich könnte fließend Deutsch sprechen.              | I wish I could speak German fluently.                    | Chciałbym móc płynnie mówić po niemiecku.                       | ich wünschte + Konjunktiv II    |
| 545 | Ich wünschte, wir hätten mehr Zeit füreinander.                  | I wish we had more time for each other.                  | Chciałbym, żebyśmy mieli dla siebie więcej czasu.               | Wunsch mit hätte                |
| 546 | Es wäre schön, wenn du uns besuchen könntest.                    | It would be nice if you could visit us.                  | Byłoby miło, gdybyś mógł nas odwiedzić.                         | wäre schön + wenn               |
| 547 | Wenn doch alles so einfach wäre!                                 | If only everything were that simple!                     | Gdyby tylko wszystko było takie proste!                         | Irrealer Wunschsatz             |
| 548 | Ich wünschte, ich müsste morgen nicht arbeiten.                  | I wish I did not have to work tomorrow.                  | Chciałbym nie musieć jutro pracować.                            | Wunsch mit müsste               |
| 549 | Hätte ich doch weniger Verpflichtungen!                          | If only I had fewer obligations!                         | Gdybym tylko miał mniej zobowiązań!                             | Wunschsatz mit Verberststellung |
| 550 | Es wäre wunderbar, wenn wir alle unsere Ziele erreichen könnten. | It would be wonderful if we could achieve all our goals. | Byłoby wspaniale, gdybyśmy mogli osiągnąć wszystkie nasze cele. | Wunsch + könnte                 |

***


### 151. What is BigQuery?

**Answer:** A managed analytical data warehouse using SQL and columnar storage. It is optimized for large analytical scans and aggregations rather than high-frequency transactional point updates.

### 152. What are BigQuery datasets, tables and jobs?

**Answer:** Datasets organize tables and views and define location and access boundaries. Tables hold data; jobs execute operations such as queries, loads and exports.

### 153. How do you reduce BigQuery query costs?

**Answer:** Select required columns, filter partitioned tables, use clustering where appropriate and inspect dry-run byte estimates. On-demand query costs depend on processed bytes; capacity pricing uses compute capacity.

### 154. What is partitioning versus clustering in BigQuery?

**Answer:** Partitioning divides a table by a supported partition key such as date; clustering organizes data blocks by selected columns. Both can reduce scanned data when filters match the layout.

### 155. What is batch versus streaming ingestion?

**Answer:** Batch loads groups of records periodically, often from Cloud Storage. Streaming ingests records continuously for lower latency, with different cost and delivery considerations.

### 156. How do you export BigQuery data?

**Answer:** Use extract jobs or supported SQL export operations to Cloud Storage in supported formats such as CSV, JSON, Avro or Parquet. Format capabilities differ, especially for nested data.

### 157. What is an authorized view in BigQuery?

**Answer:** A view granted access to a source dataset so users can query the view without direct access to underlying tables. It exposes a controlled projection or filtered result.

### 158. How do Pub/Sub, Dataflow and BigQuery work together?

**Answer:** Pub/Sub buffers incoming events, Dataflow transforms or aggregates them, and BigQuery stores analytical results. Simpler ingestion can avoid transformation infrastructure when supported.

### 159. What are managed machine learning APIs?

**Answer:** Pretrained services for tasks such as vision, speech, translation and natural language processing. They reduce model training effort when their capabilities fit the problem.

### 160. When should you use a custom ML model instead of a pretrained API?

**Answer:** Use a custom model when domain-specific accuracy, inputs or outputs require training and evaluation. Account for data quality, privacy, deployment, monitoring and ongoing model maintenance.

***

## TOP 0551–0560 – Uprzejme prośby, propozycje i sugestie

| Nr  | Niemiecki                                                     | Angielski                                                     | Polski                                                          | Gramatyka                     |
|-----|---------------------------------------------------------------|---------------------------------------------------------------|-----------------------------------------------------------------|-------------------------------|
| 551 | Könnten Sie mir bitte die Unterlagen zusenden?                | Could you please send me the documents?                       | Czy mógłby Pan/Pani przesłać mi dokumenty?                      | Höfliche Bitte mit könnte     |
| 552 | Wären Sie so freundlich, mir das genauer zu erklären?         | Would you be so kind as to explain that to me in more detail? | Czy byłby Pan/Pani tak uprzejmy, aby dokładniej mi to wyjaśnić? | wäre + Infinitiv mit zu       |
| 553 | Dürfte ich Ihnen eine persönliche Frage stellen?              | May I ask you a personal question?                            | Czy mógłbym zadać Panu/Pani osobiste pytanie?                   | Höfliche Frage mit dürfte     |
| 554 | Würdest du mir einen kleinen Gefallen tun?                    | Would you do me a small favour?                               | Czy wyświadczyłbyś mi małą przysługę?                           | Höfliche Bitte mit würde      |
| 555 | Wie wäre es mit einem gemeinsamen Abendessen?                 | How about having dinner together?                             | Co powiesz na wspólną kolację?                                  | Vorschlag – Wie wäre es mit   |
| 556 | Wir könnten den Termin auf nächste Woche verschieben.         | We could postpone the appointment until next week.            | Moglibyśmy przełożyć termin na przyszły tydzień.                | Vorschlag mit könnte          |
| 557 | Hätten Sie etwas dagegen, wenn ich das Fenster öffne?         | Would you mind if I opened the window?                        | Czy miałby Pan/Pani coś przeciwko temu, żebym otworzył okno?    | etwas dagegen haben + wenn    |
| 558 | Ich würde vorschlagen, zunächst die Ergebnisse zu besprechen. | I would suggest discussing the results first.                 | Zaproponowałbym, aby najpierw omówić wyniki.                    | Höflicher Vorschlag mit würde |
| 559 | Wäre es möglich, den Vertrag noch einmal zu überprüfen?       | Would it be possible to review the contract again?            | Czy byłoby możliwe ponowne sprawdzenie umowy?                   | wäre es möglich + zu          |
| 560 | Könnten wir uns auf einen anderen Preis einigen?              | Could we agree on a different price?                          | Czy moglibyśmy uzgodnić inną cenę?                              | könnte + sich einigen auf     |

***


## 9. Security, encryption and compliance

*Source notes: GCPSecurity.md; SecurityAndCompliancePracticeTest.md; SecurityAndNetworkingPracticeTest.md.*

### 161. How does Google Cloud encrypt data at rest?

**Answer:** Google Cloud encrypts customer data at rest by default. Customers can choose supported customer-managed key options when they require additional control over key lifecycle and access.

### 162. What is encryption in transit?

**Answer:** Cryptographic protection of data moving between endpoints, typically using TLS or IPsec. Validate peer identity and configure encryption for all relevant network segments.

### 163. What is Cloud KMS?

**Answer:** A managed cryptographic key service for creating and managing keys and performing supported cryptographic operations. Key rings group keys; key versions represent cryptographic material over time.

### 164. What is CMEK versus CSEK?

**Answer:** CMEK uses customer-managed Cloud KMS keys integrated with supported services. CSEK requires the customer to supply key material to supported operations and manage it externally.

### 165. What is Cloud HSM?

**Answer:** A Cloud KMS protection option using hardware security modules for supported keys. Choose it when hardware-backed key protection is required by risk or compliance policy.

### 166. What is envelope encryption?

**Answer:** Data is encrypted with a data encryption key, which is itself protected by a key encryption key. This separates bulk encryption from centralized key management.

### 167. What happens when a CMEK key is disabled or destroyed?

**Answer:** Dependent resources may become inaccessible according to service behavior. Key destruction can make data unrecoverable; review dependencies and recovery requirements before changing key state.

### 168. What is Secret Manager?

**Answer:** A managed store for sensitive values with IAM, versions and audit capabilities. Applications retrieve secrets using authorized identities instead of embedding them in source or images.

### 169. What is secret rotation?

**Answer:** Replacing credentials and updating consumers before retiring old values. Secret Manager versions and rotation notifications support the process, but external credentials must actually be changed at their issuer.

***

## TOP 0561–0570 – Konjunktiv II Vergangenheit

| Nr  | Niemiecki                                                 | Angielski                                             | Polski                                          | Gramatyka                   |
|-----|-----------------------------------------------------------|-------------------------------------------------------|-------------------------------------------------|-----------------------------|
| 561 | Ich hätte das anders gemacht.                             | I would have done that differently.                   | Zrobiłbym to inaczej.                           | hätte + Partizip II         |
| 562 | Wir wären gerne länger geblieben.                         | We would have liked to stay longer.                   | Chętnie zostalibyśmy dłużej.                    | wäre + Partizip II          |
| 563 | Ich hätte dir gerne geholfen.                             | I would have liked to help you.                       | Chętnie bym ci pomógł.                          | Konjunktiv II Vergangenheit |
| 564 | Das hätte ich nicht erwartet.                             | I would not have expected that.                       | Nie spodziewałbym się tego.                     | hätte + Negation            |
| 565 | Er wäre bestimmt früher gekommen.                         | He would certainly have come earlier.                 | Z pewnością przyszedłby wcześniej.              | wäre + gekommen             |
| 566 | Ich hätte dich gestern anrufen können.                    | I could have called you yesterday.                    | Mogłem wczoraj do ciebie zadzwonić.             | hätte + Ersatzinfinitiv     |
| 567 | Wir hätten besser aufpassen müssen.                       | We should have paid more attention.                   | Powinniśmy byli bardziej uważać.                | hätte + müssen              |
| 568 | Du hättest mir die Wahrheit sagen sollen.                 | You should have told me the truth.                    | Powinieneś był powiedzieć mi prawdę.            | hätte + sollen              |
| 569 | Sie hätte das Angebot nicht ablehnen dürfen.              | She should not have turned down the offer.            | Nie powinna była odrzucać tej oferty.           | hätte + dürfen              |
| 570 | Ohne deine Unterstützung wäre ich nicht so weit gekommen. | Without your support, I would not have come this far. | Bez twojego wsparcia nie zaszedłbym tak daleko. | wäre + Partizip II + ohne   |

***


### 170. What is Security Command Center?

**Answer:** A centralized security posture and findings service for Google Cloud. It helps identify misconfigurations, vulnerabilities and threats; capabilities depend on configuration and service tier.

### 171. What is Access Transparency?

**Answer:** Logs of qualifying Google personnel access to customer content for supported services and configurations. It differs from Cloud Audit Logs recording customer-side and service activity.

### 172. What is Web Security Scanner?

**Answer:** A managed scanner for supported web applications that detects certain common vulnerabilities. It complements code review, dependency scanning and penetration testing rather than replacing them.

### 173. How do you mitigate DDoS attacks on Google Cloud?

**Answer:** Use supported load balancers and Cloud Armor protections, rate limits, caching and resilient capacity. Protect origins against direct bypass and monitor attack-related traffic.

### 174. How do you mitigate ransomware risk?

**Answer:** Use least privilege, patching, protected backups, retention controls, isolation and tested recovery procedures. Backups must be protected from the same compromised identities as production.

### 175. How do you protect sensitive data in BigQuery?

**Answer:** Use dataset/table IAM, authorized views and supported row-level and column-level access controls. Audit access and avoid exposing raw sensitive data unnecessarily.

### 176. How do you harden a GKE cluster?

**Answer:** Use least-privilege IAM and RBAC, private networking where appropriate, controlled upgrades, workload identity, network policies and restricted workload privileges. Monitor configuration and vulnerabilities.

### 177. What is Workload Identity Federation for GKE?

**Answer:** A mechanism allowing Kubernetes workloads to access Google Cloud APIs using federated identities instead of service account key files. Bind appropriate permissions to the workload identity or use supported impersonation.

### 178. How do you secure container images?

**Answer:** Use trusted minimal base images, patch dependencies, scan for vulnerabilities, restrict registry access and enforce trusted deployment policies. Run containers as non-root where possible.

### 179. What is the difference between data residency and data sovereignty?

**Answer:** Residency concerns where data is stored or processed; sovereignty concerns applicable legal and jurisdictional control. Verify service-specific location and compliance requirements rather than assuming region selection solves everything.

### 180. How do you implement defense in depth?

**Answer:** Combine identity controls, network segmentation, encryption, secure application design, monitoring and recovery. Each layer limits impact when another control fails.

***

## TOP 0571–0580 – Nierealne warunki w przeszłości

| Nr  | Niemiecki                                                                     | Angielski                                                      | Polski                                                         | Gramatyka                                  |
|-----|-------------------------------------------------------------------------------|----------------------------------------------------------------|----------------------------------------------------------------|--------------------------------------------|
| 571 | Wenn ich mehr gelernt hätte, hätte ich die Prüfung bestanden.                 | If I had studied more, I would have passed the exam.           | Gdybym więcej się uczył, zdałbym egzamin.                      | Irrealer Konditionalsatz der Vergangenheit |
| 572 | Wenn wir früher losgefahren wären, hätten wir den Zug erreicht.               | If we had left earlier, we would have caught the train.        | Gdybyśmy wcześniej wyjechali, zdążylibyśmy na pociąg.          | wenn + wäre + hätte                        |
| 573 | Wenn du mich informiert hättest, hätte ich dir helfen können.                 | If you had informed me, I could have helped you.               | Gdybyś mnie poinformował, mógłbym ci pomóc.                    | Konjunktiv II Vergangenheit + Modalverb    |
| 574 | Wenn das Wetter besser gewesen wäre, wären wir wandern gegangen.              | If the weather had been better, we would have gone hiking.     | Gdyby pogoda była lepsza, poszlibyśmy na wędrówkę.             | wenn + gewesen wäre                        |
| 575 | Wenn ich den Preis gekannt hätte, hätte ich das Produkt nicht gekauft.        | If I had known the price, I would not have bought the product. | Gdybym znał cenę, nie kupiłbym tego produktu.                  | Irreale Bedingung mit Negation             |
| 576 | Wenn wir rechtzeitig reagiert hätten, hätten wir den Fehler vermeiden können. | If we had reacted in time, we could have avoided the mistake.  | Gdybyśmy zareagowali na czas, moglibyśmy uniknąć błędu.        | hätte + Modalverb in der Vergangenheit     |
| 577 | Wenn sie das Angebot angenommen hätte, wäre sie nach Berlin gezogen.          | If she had accepted the offer, she would have moved to Berlin. | Gdyby przyjęła ofertę, przeprowadziłaby się do Berlina.        | wenn + hätte + wäre                        |
| 578 | Wenn du vorsichtiger gefahren wärst, wäre nichts passiert.                    | If you had driven more carefully, nothing would have happened. | Gdybyś jechał ostrożniej, nic by się nie stało.                | Irreale Bedingung mit sein                 |
| 579 | Wenn ich davon gewusst hätte, wäre ich nicht gekommen.                        | If I had known about it, I would not have come.                | Gdybym o tym wiedział, nie przyszedłbym.                       | wenn + davon gewusst hätte                 |
| 580 | Wenn wir besser vorbereitet gewesen wären, hätten wir mehr erreichen können.  | If we had been better prepared, we could have achieved more.   | Gdybyśmy byli lepiej przygotowani, moglibyśmy osiągnąć więcej. | Irrealer Konditionalsatz + Ersatzinfinitiv |

***


## 10. Application architecture, CI/CD and observability

*Source notes: GoogleCloud.md; GCPKubernetes.md; ComputeEnginePracticeTest.md; GCPSecurity.md.*

### 181. What is a monolith versus microservices?

**Answer:** A monolith is deployed as one application unit; microservices separate independently deployable capabilities. Microservices improve independent scaling and ownership but introduce network, consistency and operational complexity.

### 182. What is synchronous versus asynchronous service communication?

**Answer:** Synchronous calls wait for a response and couple availability and latency. Asynchronous messaging decouples processing but introduces eventual completion, duplicate delivery and failure-handling requirements.

### 183. What is an API gateway?

**Answer:** A managed entry point for APIs that can enforce authentication, quotas and routing. Cloud Endpoints supports API management using a proxy; Apigee provides broader enterprise API management capabilities.

### 184. What is the difference between CI, continuous delivery and continuous deployment?

**Answer:** CI integrates and tests changes frequently. Continuous delivery keeps validated artifacts ready for release, often with approval. Continuous deployment automatically releases qualifying changes to production.

### 185. What is Cloud Build?

**Answer:** A managed build automation service executing configured steps to compile, test, package and optionally deploy applications. Repository triggers can start builds automatically.

### 186. What is Artifact Registry?

**Answer:** Managed storage for container images and supported software packages. Use repository-level IAM and immutable image digests for reproducibility. It is the successor to legacy Container Registry.

### 187. What is the build once, deploy many principle?

**Answer:** Promote the same tested immutable artifact across environments instead of rebuilding it. Keep environment-specific configuration external to the artifact.

### 188. What is Binary Authorization?

**Answer:** A deployment policy enforcement service for supported targets that can require trusted image attestations. Vulnerability scanning detects issues; policy enforcement determines whether deployment is allowed.

### 189. What is rolling versus blue-green versus canary deployment?

**Answer:** Rolling replaces instances progressively; blue-green switches traffic between environments; canary gradually increases traffic to a new version after validation. Each requires a rollback and compatibility strategy.

### 190. How does Cloud Run traffic splitting support rollback?

**Answer:** Route percentages of requests between immutable revisions. Deploy a new revision without traffic, validate it, gradually promote it and redirect traffic to the previous revision if needed.

***

## TOP 0581–0590 – Żal, niewykorzystane możliwości i alternatywy

| Nr  | Niemiecki                                                   | Angielski                                               | Polski                                                | Gramatyka                             |
|-----|-------------------------------------------------------------|---------------------------------------------------------|-------------------------------------------------------|---------------------------------------|
| 581 | Hätte ich doch früher mit dem Deutschlernen angefangen!     | If only I had started learning German earlier!          | Gdybym tylko wcześniej zaczął uczyć się niemieckiego! | Irrealer Wunschsatz der Vergangenheit |
| 582 | Ich hätte diese Gelegenheit besser nutzen sollen.           | I should have made better use of this opportunity.      | Powinienem był lepiej wykorzystać tę okazję.          | hätte + sollen                        |
| 583 | Wir hätten uns viel Zeit sparen können.                     | We could have saved ourselves a lot of time.            | Mogliśmy zaoszczędzić sobie dużo czasu.               | hätte + können                        |
| 584 | Du hättest nicht so viel Geld ausgeben müssen.              | You would not have needed to spend so much money.       | Nie musiałeś wydawać aż tylu pieniędzy.               | hätte + nicht müssen                  |
| 585 | Es wäre besser gewesen, zuerst nachzufragen.                | It would have been better to ask first.                 | Lepiej byłoby najpierw dopytać.                       | wäre besser gewesen + zu              |
| 586 | Ich wünschte, ich hätte damals anders entschieden.          | I wish I had made a different decision back then.       | Chciałbym, żebym wtedy podjął inną decyzję.           | Vergangenheitswunsch mit hätte        |
| 587 | Wir hätten das Missverständnis leicht vermeiden können.     | We could easily have avoided the misunderstanding.      | Mogliśmy z łatwością uniknąć tego nieporozumienia.    | Verpasste Möglichkeit                 |
| 588 | An deiner Stelle hätte ich mich sofort entschuldigt.        | If I had been you, I would have apologised immediately. | Na twoim miejscu natychmiast bym przeprosił.          | Vergangener hypothetischer Ratschlag  |
| 589 | Ich hätte niemals gedacht, dass es so schwierig sein würde. | I would never have thought it would be so difficult.    | Nigdy bym nie pomyślał, że będzie to takie trudne.    | hätte gedacht + dass                  |
| 590 | Wären wir doch etwas länger dort geblieben!                 | If only we had stayed there a little longer!            | Gdybyśmy tylko zostali tam trochę dłużej!             | Vergangenheitswunsch mit wäre         |

***


### 191. What is Cloud Monitoring?

**Answer:** A service for collecting and analyzing metrics, dashboards, uptime checks and alerting policies. Monitor user-visible latency, errors, traffic and saturation rather than CPU alone.

### 192. What is Cloud Logging?

**Answer:** Centralized collection, querying, routing and retention of log entries. Structured logs enable filtering by fields; sinks route matching entries to supported destinations.

### 193. What are the main Cloud Audit Logs categories?

**Answer:** Admin Activity, Data Access, System Event and Policy Denied. Data Access logging often requires explicit enablement, with service-specific exceptions; access to sensitive logs should be restricted.

### 194. What is Cloud Trace?

**Answer:** Distributed tracing for measuring request latency across services and identifying slow spans. Propagate trace context across service boundaries to correlate requests.

### 195. What is Cloud Profiler?

**Answer:** A continuous profiling service for supported runtimes that helps identify CPU and memory allocation hotspots. It complements tracing, which measures individual request paths.

### 196. What is Error Reporting?

**Answer:** A service that groups supported application errors and stack traces to help identify recurring failures. It complements logs and alerting but does not replace business-level monitoring.

### 197. What is an uptime check versus an alerting policy?

**Answer:** An uptime check probes an endpoint for availability; an alerting policy evaluates configured conditions and notifies channels when they are met. Checks can be inputs to alerting policies.

### 198. How do you troubleshoot a slow distributed application?

**Answer:** Identify affected requests and time ranges, inspect latency and error metrics, correlate traces and logs, then profile or inspect downstream databases and queues. Validate changes against a baseline.

### 199. How do you design retries for distributed services?

**Answer:** Use bounded exponential backoff with jitter, deadlines and idempotency. Avoid retrying permanent failures or multiplying retries across layers; monitor retry volume and downstream saturation.

### 200. How do you reduce operational risk during a deployment?

**Answer:** Test contracts and dependencies, use backward-compatible schema changes, deploy progressively, monitor quality gates and retain a rollback path. Application rollback does not undo committed data changes.

***

## TOP 0591–0600 – Zaawansowane konstrukcje warunkowe

| Nr  | Niemiecki                                                                           | Angielski                                                                        | Polski                                                                          | Gramatyka                            |
|-----|-------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|---------------------------------------------------------------------------------|--------------------------------------|
| 591 | Hätte ich mehr Erfahrung, würde ich mich um diese Stelle bewerben.                  | If I had more experience, I would apply for this position.                       | Gdybym miał więcej doświadczenia, ubiegałbym się o to stanowisko.               | Konditionalsatz ohne wenn            |
| 592 | Wären die Bedingungen besser, könnten wir effizienter arbeiten.                     | If the conditions were better, we could work more efficiently.                   | Gdyby warunki były lepsze, moglibyśmy pracować wydajniej.                       | Konditionalsatz mit Verberststellung |
| 593 | Sollte sich etwas ändern, informieren Sie mich bitte sofort.                        | Should anything change, please inform me immediately.                            | Gdyby coś się zmieniło, proszę mnie natychmiast poinformować.                   | Konditionales sollte                 |
| 594 | Angenommen, du würdest deinen Job verlieren, was würdest du tun?                    | Suppose you lost your job, what would you do?                                    | Załóżmy, że straciłbyś pracę – co byś zrobił?                                   | Hypothese mit angenommen             |
| 595 | Selbst wenn ich mehr verdienen würde, würde ich meinen Lebensstil nicht ändern.     | Even if I earned more, I would not change my lifestyle.                          | Nawet gdybym więcej zarabiał, nie zmieniłbym swojego stylu życia.               | Konzessiver Konditionalsatz          |
| 596 | Ohne regelmäßige Übung wäre ein solcher Fortschritt kaum möglich.                   | Without regular practice, such progress would hardly be possible.                | Bez regularnych ćwiczeń taki postęp byłby mało prawdopodobny.                   | Implizite Bedingung mit ohne         |
| 597 | Er tut so, als ob er alles wüsste.                                                  | He acts as if he knew everything.                                                | Zachowuje się tak, jakby wszystko wiedział.                                     | Irrealer Vergleichssatz mit als ob   |
| 598 | Sie spricht, als wäre nichts passiert.                                              | She speaks as if nothing had happened.                                           | Mówi tak, jakby nic się nie wydarzyło.                                          | Irrealer Vergleichssatz mit als      |
| 599 | Wenn ich damals mehr gelernt hätte, könnte ich heute besser Deutsch sprechen.       | If I had studied more back then, I could speak German better today.              | Gdybym wtedy więcej się uczył, dzisiaj lepiej mówiłbym po niemiecku.            | Gemischter irrealer Konditionalsatz  |
| 600 | Hätten wir die Risiken früher erkannt, wären wir heute in einer besseren Situation. | If we had recognised the risks earlier, we would be in a better situation today. | Gdybyśmy wcześniej rozpoznali zagrożenia, bylibyśmy dzisiaj w lepszej sytuacji. | Gemischter Konditionalsatz ohne wenn |

***

