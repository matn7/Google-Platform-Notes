# Google Cloud Professional Cloud Developer — Practice Questions.

# Week 1 — Cloud-Native Architecture & Application Design

Focus: Compute platforms, scalability, reliability, event-driven architecture, and application design.

## Section 1: Compute Services & Architecture.

**1. What are the key differences between Cloud Run, Google Kubernetes Engine (GKE), Cloud Functions, and App Engine?
In which scenarios would you choose each service?**

Google Cloud provides several compute platforms that differ in their level of abstraction, operational control, and workload requirements.

**Cloud Run** is a fully managed platform for running containerized applications without managing servers or Kubernetes clusters.
It supports automatic scaling, including scale-to-zero for eligible workloads.
It is suitable for REST APIs, microservices, event-driven applications, and batch processing through Cloud Run Jobs.

**Google Kubernetes Engine (GKE)** is a managed Kubernetes service that provides greater control over container orchestration,
networking, scaling, and workload configuration.
It is particularly useful for complex microservice architectures and workloads requiring Kubernetes-specific capabilities.
GKE Autopilot reduces operational overhead compared with Standard mode.

**Cloud Functions (Cloud Run functions)** provides a function-oriented serverless model for executing code in response
to HTTP requests or events, such as Pub/Sub messages or Cloud Storage changes.
It is well suited for focused event handlers and integrations.

**App Engine** is a fully managed application platform that supports deployment using supported runtimes.
Its Standard environment offers a more constrained runtime with automatic scaling, while Flexible runs applications
in containers on managed Compute Engine VMs.

**In summary**, I would choose Cloud Run for containerized APIs and microservices with minimal operational overhead,
GKE when I need Kubernetes-specific control, Cloud Run functions for focused event handlers, and App Engine for
applications that fit its runtime and deployment model.

| Feature                   | Cloud Run           | GKE                       | Cloud Run functions  | App Engine                               |
|---------------------------|---------------------|---------------------------|----------------------|------------------------------------------|
| Primary model             | Containers          | Kubernetes                | Functions            | Application platform                     |
| Infrastructure management | Minimal             | Low-high                  | Minimal              | Minimal                                  |
| Autoscaling               | Yes                 | Yes, configured           | Yes                  | Yes                                      |
| Scale to zero             | Yes, for services   | Depends on workload setup | Yes                  | Depends on environment and configuration |
| Best fit                  | APIs. microservices | Complex orchestration     | Event handlers       | Runtime-based web apps                   |

**A company has 15 Java Spring Boot microservices deployed on GKE. The services expose REST APIs, communicate through Pub/Sub,
and do not require custom Kubernetes networking or operators. The team spends significant time maintaining Kubernetes infrastructure.
Would you recommend migrating these services to Cloud Run? What benefits, limitations, and migration risks would you consider?**

Yes, I would consider migrating these microservices from GKE to Cloud Run because they are containerized Java applications
that expose REST APIs and communicate through Pub/Sub, without requiring Kubernetes-specific features.

The main benefit would be reduced operational overhead. Cloud Run provides fully managed infrastructure, automatic scaling,
and built-in support for containerized workloads. It can also scale to zero, potentially reducing costs during periods of low traffic.

However, I would first verify that the services are suitable for Cloud Run. I would examine whether they are stateless,
how they handle background processing, their resource requirements, startup times, request timeouts, and database connection management.

I would also consider the differences in health checks, networking, and scaling behavior. For Java Spring Boot applications,
cold starts and memory consumption could affect latency and cost.

I would recommend migrating one representative service first, running load tests, comparing operational costs, and validating
Pub/Sub integration, observability, and failure recovery before migrating the remaining services.

## TOP 1–20

| Nr  | Niemiecki  | Angielski               | Polski               |
|-----|------------|-------------------------|----------------------|
| 1   | ich        | I                       | ja                   |
| 2   | du         | you                     | ty                   |
| 3   | sein       | to be                   | być                  |
| 4   | haben      | to have                 | mieć                 |
| 5   | ja         | yes                     | tak                  |
| 6   | nein       | no                      | nie                  |
| 7   | nicht      | not                     | nie                  |
| 8   | danke      | thank you               | dziękuję             |
| 9   | bitte      | please / you're welcome | proszę               |
| 10  | hallo      | hello                   | cześć                |
| 11  | und        | and                     | i                    |
| 12  | oder       | or                      | lub / albo           |
| 13  | aber       | but                     | ale                  |
| 14  | wir        | we                      | my                   |
| 15  | Sie        | you (formal)            | Pan / Pani / Państwo |
| 16  | er         | he                      | on                   |
| 17  | sie        | she / they              | ona / oni / one      |
| 18  | es         | it                      | ono / to             |
| 19  | ihr        | you (plural)            | wy                   |
| 20  | was        | what                    | co                   |

***


**2. You are designing a Java Spring Boot REST API that receives unpredictable traffic, ranging from zero to several thousand requests per second.
Which Google Cloud compute service would you choose, and why?**

For a stateless Spring Boot REST API with highly unpredictable traffic, I would initially choose Google Cloud Run.

It is a fully managed container platform that automatically scaled based on incoming traffic and can scale down to zero
when the application is idle, helping reduce costs.

I would package the Spring Boot application as a container and configure CPU, memory, concurrency, and minimum and maximum
instances based on load testing.

One consideration is JVM startup time. If low latency is critical, I might configure minimum instances to reduce cold starts.

I would also ensure the application is stateless and verify that downstream services, especially the database and connection
pool, can handle increased load.

App Engine would also be a reasonable option, but for a new containerized API, I would generally prefer Cloud Run.

I would consider GKE if we need Kubernetes-specific capabilities, custom orchestration, or greater control over the
runtime environment.

**Comparing the compute services.**

| Service             | When I would choose it                                                                            | Key trade-off                                                       |
|---------------------|---------------------------------------------------------------------------------------------------|---------------------------------------------------------------------|
| Cloud Run           | Stateless containerized APIs with variable traffic                                                | Cold starts, execution constraints, and less infrastructure control |
| App Engine Standard | Applications using supported runtimes and managed scaling                                         | More opinionated runtime environment                                |
| App Engine Flexible | Applications requiring a more customizable App Engine runtime                                     | At least one instance stays running                                 |
| GKE                 | Workloads needing Kubernetes orchestration, platform customization, or specific workloads control | More operational complexity                                         |
| Compute Engine      | Application requiring direct VM and OS control                                                    | You manage more infrastructure                                      |

**Memory phrase.**

> "Cloud Run first for stateless, bursty APIs. GKE when Kubernetes control is justified."

## TOP 21–40

| Nr  | Niemiecki  | Angielski           | Polski             |
|-----|------------|---------------------|--------------------|
| 21  | wer        | who                 | kto                |
| 22  | wo         | where               | gdzie              |
| 23  | wann       | when                | kiedy              |
| 24  | warum      | why                 | dlaczego           |
| 25  | wie        | how                 | jak                |
| 26  | welcher    | which               | który              |
| 27  | machen     | to do / to make     | robić              |
| 28  | gehen      | to go               | iść                |
| 29  | kommen     | to come             | przychodzić        |
| 30  | können     | can / to be able to | móc / potrafić     |
| 31  | müssen     | must / to have to   | musieć             |
| 32  | wollen     | to want             | chcieć             |
| 33  | wissen     | to know             | wiedzieć           |
| 34  | sagen      | to say              | mówić / powiedzieć |
| 35  | sprechen   | to speak            | mówić / rozmawiać  |
| 36  | verstehen  | to understand       | rozumieć           |
| 37  | sehen      | to see              | widzieć            |
| 38  | hören      | to hear / to listen | słyszeć / słuchać  |
| 39  | brauchen   | to need             | potrzebować        |
| 40  | geben      | to give             | dawać              |

***


**3. How does concurrency work in Cloud Run, and how does it affect application performance, resource utilization, and scaling?**

Cloud Run concurrency defines how many HTTP requests a single container instance can process simultaneously.

It's different from autoscaling, which increase or decreases number of instances base on demand.

Higher concurrency can improve resource utilization and reduce the number of instances needed, particularly for I/O-bound
applications. However, if too many requests compete for CPU, memory, threads, or database connections, latency can increase.

Lower concurrency can provide better request isolation, but it may cause Cloud Run to create more instances, increasing
costs and pressure on downstream services.

For a Spring Boot application, I would consider the request workload, JVM resources, thread pools, and HikariCP configuration.

I would tune concurrency through load testing, monitoring CPU utilization, p95 and p99 latency, instance counts, and
database connection usage.

The goal is to find a balance between throughput, latency, cost, and downstream capacity.

**Memory phrase.**

> "Concurrency = requests per instance. Scaling = number of instances."

> "Higher concurrency improves utilization until resource contention increases latency."

## TOP 41–60

| Nr  | Niemiecki  | Angielski            | Polski         |
|-----|------------|----------------------|----------------|
| 41  | nehmen     | to take              | brać           |
| 42  | finden     | to find              | znajdować      |
| 43  | denken     | to think             | myśleć         |
| 44  | fragen     | to ask               | pytać          |
| 45  | antworten  | to answer            | odpowiadać     |
| 46  | helfen     | to help              | pomagać        |
| 47  | lernen     | to learn             | uczyć się      |
| 48  | arbeiten   | to work              | pracować       |
| 49  | essen      | to eat               | jeść           |
| 50  | trinken    | to drink             | pić            |
| 51  | schlafen   | to sleep             | spać           |
| 52  | kaufen     | to buy               | kupować        |
| 53  | bezahlen   | to pay               | płacić         |
| 54  | fahren     | to drive / to travel | jechać         |
| 55  | wohnen     | to live / to reside  | mieszkać       |
| 56  | gut        | good / well          | dobry / dobrze |
| 57  | schlecht   | bad / badly          | zły / źle      |
| 58  | groß       | big / tall           | duży / wysoki  |
| 59  | klein      | small                | mały           |
| 60  | viel       | much / a lot         | dużo           |

***


**4. What are the differences between Cloud Run autoscaling and GKE Horizontal Pod Autoscaling (HPA)?
What are the advantages and limitations of each approach?**

Both Cloud Run autoscaling and GKE Horizontal Pod Autoscaling increase or decrease application capacity based on demand,
but they operate at different levels.

Cloud Run automatically scales container instances primarily base on incoming request concurrency and CPU utilization.
It supports scaling to zero and manages the underlying infrastructure, making it well suited for stateless APIs with
unpredictable traffic.

GKE HPA scales Kubernetes pod replicas based on configured metrics, such as CPU, memory, or custom metrics. It provides
greater control over scaling thresholds, policies, and stabilization behavior.

However, HPA only scales pods. The cluster must also have enough compute capacity, potentially requiring node autoscaling.

Cloud Run offers simplicity and lower operational overhead, while GKE HPA provides more flexibility for complex workloads.

For a typical stateless Spring Boot REST API, I would prefer Cloud Run. I would choose GKE when Kubernetes-specific capabilities
or more advanced workload control justify the added complexity.

**Cloud Run vs. GKE HPA.**

| Feature                 | Cloud Run                                   | GKE HPA                                                  |
|-------------------------|---------------------------------------------|----------------------------------------------------------|
| Scaling unit            | Container instances                         | Kubernetes pod replicas                                  |
| Primary scaling signals | Request concurrency and CPU                 | CPU, memory, custom/external metrics                     |
| Scale to zero           | Yes                                         | Not with standard CPU/memory-based HPA                   |
| Scaling configuration   | Relatively simple                           | Highly configurable                                      |
| Node provisioning       | Managed by Google                           | Requires sufficient cluster capacity or node autoscaling |
| Scaling policies        | Mostly managed                              | Configurable policies and stabilization                  |
| Operational overhead    | Low                                         | Higher                                                   |
| Best fit                | Stateless APIs and request-driven workloads | Kubernetes workloads requiring fine-grained control      |

**Memory phrase.**

> "Cloud Run scales instances and manages compute. HPA scales pods; GKE must provide capacity."

## TOP 61–80

| Nr  | Niemiecki  | Angielski         | Polski        |
|-----|------------|-------------------|---------------|
| 61  | wenig      | little / not much | mało          |
| 62  | mehr       | more              | więcej        |
| 63  | sehr       | very              | bardzo        |
| 64  | auch       | also / too        | również / też |
| 65  | nur        | only              | tylko         |
| 66  | schon      | already           | już           |
| 67  | noch       | still / yet       | jeszcze       |
| 68  | immer      | always            | zawsze        |
| 69  | nie        | never             | nigdy         |
| 70  | heute      | today             | dzisiaj       |
| 71  | morgen     | tomorrow          | jutro         |
| 72  | gestern    | yesterday         | wczoraj       |
| 73  | jetzt      | now               | teraz         |
| 74  | später     | later             | później       |
| 75  | hier       | here              | tutaj         |
| 76  | dort       | there             | tam           |
| 77  | mit        | with              | z             |
| 78  | ohne       | without           | bez           |
| 79  | für        | for               | dla / za      |
| 80  | in         | in / into         | w / do        |

***


**5. Your team needs to migrate a monolithic Java application to Google Cloud. What factors would you consider when deciding
between Cloud Run and GKE?**

When migrating a Java monolith to Google Cloud, I would first evaluate the application's runtime requirements rather than
choosing a platform based on its size or complexity.

I would check whether the application is stateless, how it handles sessions and background processing, its startup time,
memory consumption, and scaling requirements.

If it's primarily an HTTP-based application that can run in a container and does not require specialized infrastructure,
I would initially consider Cloud Run because it provides managed scaling and reduces operational overhead.

I would consider GKE if the application requires Kubernetes-specific capabilities, more control over workload orchestration,
or has operational requirements that don't fit Cloud Run well.

I would also consider the company's existing infrastructure, team expertise, deployment standards, and total cost of ownership.

Finally, I would validate the chosen approach with a proof of concept before committing to the migration.

**Cloud Run vs. GKE for a Java monolith.**

| Factor                            | Cloud Run                                                  | GKE                                                         |
|-----------------------------------|------------------------------------------------------------|-------------------------------------------------------------|
| Stateless HTTP application        | Excellent fit                                              | Also supported                                              |
| Stateful application              | Requires externalizing persistent state                    | More workload options, but state still needs careful design |
| Traffic spikes                    | Managed autoscaling                                        | HPA plus sufficient cluster capacity                        |
| JVM cold starts                   | Can be an issue when scaling from zero                     | Pods can also have startup delays                           |
| Long-running background processes | Requires choosing an appropriate Cloud Run execution model | Greater flexibility for workers and scheduled processes     |
| Custom orchestration              | Limited                                                    | Strong Kubernetes capabilities                              |
| Deployment control                | Simpler, opinionated                                       | Highly configurable                                         |
| Operational overhead              | Lower                                                      | Higher, especially with GKE Standard                        |

**Memory phrase.**

> "Workload requirements -> State management -> Scaling -> Operational control -> Cost -> Proof of concept."

> "Choose Cloud Run by default when the workload fits; choose GKE when specific requirements justify Kubernetes."

## TOP 81–100

| Nr  | Niemiecki          | Angielski           | Polski                    |
|-----|--------------------|---------------------|---------------------------|
| 81  | auf                | on / onto           | na                        |
| 82  | zu                 | to                  | do                        |
| 83  | von                | from / of           | od / z                    |
| 84  | weil               | because             | ponieważ                  |
| 85  | wenn               | if / when           | jeśli / kiedy             |
| 86  | das Wasser         | water               | woda                      |
| 87  | das Essen          | food / meal         | jedzenie / posiłek        |
| 88  | das Geld           | money               | pieniądze                 |
| 89  | die Zeit           | time                | czas                      |
| 90  | der Tag            | day                 | dzień                     |
| 91  | die Nacht          | night               | noc                       |
| 92  | das Haus           | house               | dom                       |
| 93  | die Arbeit         | work / job          | praca                     |
| 94  | die Familie        | family              | rodzina                   |
| 95  | der Freund         | friend / boyfriend  | przyjaciel / chłopak      |
| 96  | die Frage          | question            | pytanie                   |
| 97  | das Problem        | problem             | problem                   |
| 98  | die Hilfe          | help                | pomoc                     |
| 99  | der Mensch         | person / human      | człowiek                  |
| 100 | die Entschuldigung | apology / excuse me | przeprosiny / przepraszam |

***


## Section 2: Scalability, Reliability & Resilience.

**6. What is the difference between horizontal and vertical scaling? How are these scaling strategies implemented in Cloud Run and GKE?**

Horizontal scaling means increasing the number of application instances to distribute traffic, while vertical scaling
means increasing the CPU or memory available to each instance.

In Cloud Run, horizontal scaling is managed automatically based on traffic and CPU utilization. For vertical scaling, we
configure the CPU and memory allocated to each container instance.

In GKE, horizontal scaling is typically handled by the Horizontal Pod Autoscaler, which adjusts the number of pod replicas
based on CPU, memory, or custom metrics.

Vertical scaling in GKE can be achieved by adjusting pod resource requests and limits, potentially using Vertical Pod Autoscaler.

GKE may also need node autoscaling to provide enough compute capacity for additional pods.

Horizontal scaling is generally preferable for stateless applications because it improves capacity and can support high availability.
Vertical scaling is useful when individual instances need more resources.

In practice, I would choose based on the application's bottlenecks and validate the configuration through load testing.

**Comparison by platform.**

| Scaling type       | Cloud Run                                              | GKE                                                                             |
|--------------------|--------------------------------------------------------|---------------------------------------------------------------------------------|
| Horizontal         | Automatically adjust the number of container instances | HPA adjusts pod replica counts                                                  |
| Vertical           | Configure CPU and memory per instance                  | Configure pod CPU/memory requests and limits; VPA can recommend or adjusts them |
| Underlying compute | Managed by Google                                      | GKE manages or provisions nodes depending on cluster mode                       |
| Scale to zero      | Supported                                              | Standard HPA generally doesn't scale to zero                                    |
| Main limitation    | Per-instance limits and platform constraints           | Pod scheduling, node capacity, and cluster configuration                        |

**Memory phrase.**

> "Horizontal = More instances. Vertical = Bigger instances."

> "Cloud Run: managed instances + configured resources. GKE: HPA + VPA + node autoscaling."

## TOP 101–120

| Nr  | Niemiecki  | Angielski                     | Polski                 |
|-----|------------|-------------------------------|------------------------|
| 101 | werden     | to become                     | stawać się             |
| 102 | sollen     | should / to be supposed to    | mieć powinność         |
| 103 | dürfen     | may / to be allowed to        | móc / mieć pozwolenie  |
| 104 | mögen      | to like                       | lubić                  |
| 105 | bleiben    | to stay                       | zostawać               |
| 106 | lassen     | to let / to leave             | pozwalać / zostawiać   |
| 107 | bringen    | to bring                      | przynosić              |
| 108 | holen      | to fetch / to get             | przynosić / odbierać   |
| 109 | suchen     | to search / to look for       | szukać                 |
| 110 | zeigen     | to show                       | pokazywać              |
| 111 | kennen     | to know / to be familiar with | znać                   |
| 112 | glauben    | to believe                    | wierzyć / sądzić       |
| 113 | meinen     | to mean / to think            | mieć na myśli / uważać |
| 114 | heißen     | to be called                  | nazywać się            |
| 115 | leben      | to live                       | żyć                    |
| 116 | lieben     | to love                       | kochać                 |
| 117 | warten     | to wait                       | czekać                 |
| 118 | beginnen   | to begin                      | zaczynać               |
| 119 | aufhören   | to stop                       | przestawać             |
| 120 | lesen      | to read                       | czytać                 |

***

**7. A Spring Boot application deployed on Cloud Run occasionally experiences high latency during traffic spikes.
What could be causing this behavior, and how would you investigate and mitigate it?**

Traffic spikes can cause high latency in Cloud Run for several reasons.

First, Cloud Run may need to start additional container instances. For a Spring Boot application, JVM and application
initialization can introduce cold-start latence.

Second, high request concurrency may saturate CPU, application threads, or database connection pools.

Third, rapid horizontal scaling can overload downstream services such as PostgreSQL, because each new instance may create
its own connection pool.

I would investigate Cloud Run instance counts, startup latency, CPU and memory utilization, request concurrency, and p95
and p99 latency. I would also inspect database connection usage and query latency.

Depending on the findings, I might configure minimum instances, optimize application startup, tune concurrency and CPU allocation,
adjust database connection pooling, or limit maximum instances to protect downstream systems.

Finally, I would reproduce the issue through load testing and verify that the changes improve latency.

**Practical investigation: What would you check?**

| Symptoms                                | Possible cause                                           | Mitigation                                                           |
|-----------------------------------------|----------------------------------------------------------|----------------------------------------------------------------------|
| Latency spikes when new instances start | JVM/Spring Boot cold starts                              | Minimum instances, startup optimization                              |
| High CPU during traffic spikes          | CPU saturation                                           | Increase CPU, tune concurrency                                       |
| High latency but relatively low CPU     | Database waits, blocking I/O, connection pool exhaustion | Inspect traces, thread pools, HikariCP                               |
| PostgreSQL connection errors            | Too many Cloud Run instances opening connections         | Tune pool sizes, control instance count, consider connection pooling |
| Requests queue during spikes            | Insufficient available capacity                          | Review concurrency, scaling limits, startup time                     |
| Memory pressure or OOM                  | Too many concurrent requests or insufficient memory      | Increase memory, reduce concurrency, investigate allocations         |

**Memory phrase.**

> "Cold starts -> Concurrency -> CPU/Memory -> Database -> Scaling limits."

> "Measure the bottleneck before changing the scaling configuration."

## TOP 121–140

| Nr  | Niemiecki     | Angielski              | Polski                       |
|-----|---------------|------------------------|------------------------------|
| 121 | schreiben     | to write               | pisać                        |
| 122 | spielen       | to play                | grać / bawić się             |
| 123 | laufen        | to run / to walk       | biegać / chodzić             |
| 124 | stehen        | to stand               | stać                         |
| 125 | sitzen        | to sit                 | siedzieć                     |
| 126 | liegen        | to lie / to be located | leżeć / znajdować się        |
| 127 | öffnen        | to open                | otwierać                     |
| 128 | schließen     | to close               | zamykać                      |
| 129 | vergessen     | to forget              | zapominać                    |
| 130 | sich erinnern | to remember            | pamiętać / przypominać sobie |
| 131 | erklären      | to explain             | wyjaśniać                    |
| 132 | erzählen      | to tell / to narrate   | opowiadać                    |
| 133 | versuchen     | to try                 | próbować                     |
| 134 | benutzen      | to use                 | używać                       |
| 135 | bekommen      | to get / to receive    | dostawać / otrzymywać        |
| 136 | treffen       | to meet                | spotykać                     |
| 137 | besuchen      | to visit               | odwiedzać                    |
| 138 | anrufen       | to call                | dzwonić                      |
| 139 | schicken      | to send                | wysyłać                      |
| 140 | kosten        | to cost                | kosztować                    |

***

**8. What is a cold start in a serverless environment? How can you reduce its impact on a Java application running on Cloud Run?**

A cold start occurs when a serverless platform needs to start a new application instance, introducing additional latency
before it can handle requests.

For Java applications on Cloud Run, this includes container startup, JVM initialization, class loading, and Spring Boot
application context initialization.

Cold starts are especially noticeable when a service scales from zero or rapidly adds instances during a traffic spike.

To reduce their impact, I would first measure application startup time and identify expensive initialization steps.

I would optimize Spring Boot startup, remove unnecessary dependencies, and consider lazy initialization where appropriate.

I would also evaluate Cloud Run's startup CPU boost and configure minimum instances if predictable low latency justifies the
additional cost.

Finally, I would distinguish cold-start latency from cache warm-up and database bottlenecks, using monitoring and load
testing to verify the improvements.

**How to reduce cold starts in Java on Cloud Run.**

| Technique                           | Benefit                               | Trade-off                                                   |
|-------------------------------------|---------------------------------------|-------------------------------------------------------------|
| Minimum instances                   | Keeps some instances warm             | Additional cost                                             |
| Startup CPU boost                   | More CPU available during startup     | Additional startup-related cost                             |
| Optimize Spring Boot initialization | Reduces startup work                  | May require code/configuration changes                      |
| Lazy initialization                 | Defers some startup work              | Can shift latency to first use                              |
| Reduce unnecessary dependencies     | Less initialization overhead          | Requires dependency review                                  |
| JVM/CDS optimization                | Can improve JVM startup               | Requires benchmarking and compatible configuration          |
| Native image with GraalVM           | Can significantly reduce startup time | More complex build process and compatibility considerations |

**Memory phrase.**

> "Cold start = Start container -> Initialize JVM -> Initialize Spring -> Serve requests."

> "Cold cache = Application is running, but data hasn't been cached yet."

## TOP 141–160

| Nr  | Niemiecki   | Angielski          | Polski               |
|-----|-------------|--------------------|----------------------|
| 141 | bestellen   | to order           | zamawiać             |
| 142 | verkaufen   | to sell            | sprzedawać           |
| 143 | tragen      | to carry / to wear | nosić                |
| 144 | kochen      | to cook            | gotować              |
| 145 | waschen     | to wash            | myć / prać           |
| 146 | aufstehen   | to get up          | wstawać              |
| 147 | ankommen    | to arrive          | przybywać / docierać |
| 148 | reisen      | to travel          | podróżować           |
| 149 | passieren   | to happen          | wydarzać się         |
| 150 | sich fühlen | to feel            | czuć się             |
| 151 | richtig     | correct / right    | poprawny / właściwy  |
| 152 | falsch      | wrong / incorrect  | błędny / niepoprawny |
| 153 | wichtig     | important          | ważny                |
| 154 | einfach     | easy / simple      | łatwy / prosty       |
| 155 | schwierig   | difficult          | trudny               |
| 156 | schnell     | fast / quickly     | szybki / szybko      |
| 157 | langsam     | slow / slowly      | powolny / powoli     |
| 158 | neu         | new                | nowy                 |
| 159 | alt         | old                | stary                |
| 160 | jung        | young              | młody                |

***

**9. What is graceful shutdown, and why is it important for Java applications running in containers? How would you implement it in Spring Boot?**

Graceful shutdown is a mechanism that allows an application to finish in-flight requests and release resources before terminating.

It's particularly important for containerized Java applications because containers may be stopped during deployments,
autoscaling, or infrastructure maintenance.

Typically, the application receives a SIGTERM signal, which initiates the shutdown process.

In Spring Boot, I would enable graceful shutdown using `server.shutdown=graceful` and configure the shutdown timeout.

This allows the embedded server to stop accepting new requests and wait for active requests to complete.

I would also ensure that background tasks, database connections, and message consumers are shut down appropriately.

Finally, I would configure the platform's termination grace period so the application has enough time to finish, while ensuring
shutdown doesn't hand indefinitely.

The goal is to minimize field requests, interrupted operations, and data inconsistency during deployments or scaling events.

**Important: Spring Boot vs. container platform.**

| Platform         | Graceful shutdown behavior                                                       |
|------------------|----------------------------------------------------------------------------------|
| Spring Boot      | Stops accepting new requests and allows in-flight requests to complete           |
| GKE / Kubernetes | Sends termination signals and uses terminationGracePeriodSeconds                 |
| Cloud Run        | Sends SIGTERM and provides a limited shutdown window before forceful termination |

**Memory phrase.**

> "SIGTERM -> Stop new work -> Finish in-flight requests -> Release resources -> Exit."

> "Graceful shutdown reduces disruption, but idempotency protects correctness."

## TOP 161–180

| Nr  | Niemiecki  | Angielski             | Polski                  |
|-----|------------|-----------------------|-------------------------|
| 161 | schön      | beautiful / nice      | piękny / ładny          |
| 162 | teuer      | expensive             | drogi                   |
| 163 | billig     | cheap                 | tani                    |
| 164 | warm       | warm                  | ciepły                  |
| 165 | kalt       | cold                  | zimny                   |
| 166 | heiß       | hot                   | gorący                  |
| 167 | müde       | tired                 | zmęczony                |
| 168 | krank      | sick / ill            | chory                   |
| 169 | gesund     | healthy               | zdrowy                  |
| 170 | glücklich  | happy                 | szczęśliwy              |
| 171 | traurig    | sad                   | smutny                  |
| 172 | fertig     | ready / finished      | gotowy / skończony      |
| 173 | frei       | free / available      | wolny / dostępny        |
| 174 | möglich    | possible              | możliwy                 |
| 175 | zusammen   | together              | razem                   |
| 176 | vielleicht | maybe / perhaps       | może / być może         |
| 177 | natürlich  | naturally / of course | naturalnie / oczywiście |
| 178 | wirklich   | really                | naprawdę                |
| 179 | genau      | exactly               | dokładnie               |
| 180 | genug      | enough                | wystarczająco           |

***

**10. How would you design a Java application to handle transient failures when communicating with external services?
Explain retries, exponential backoff, jitter, and circuit breakers.**

When communicating with external services, I would first classify failures as transient or permanent.

For transient failures, such as network timeouts, connection errors, HTTP 503, or rate limiting, I would use bounded
retries with exponential backoff and jitter.

Exponential backoff increases the delay between attempts, while jitter adds randomness to prevent multiple clients from
retrying simultaneously.

I would avoid retrying permanent errors, such as malformed requests, and ensure that retried operations are idempotent.

I would also use a circuit breaker to stop sending requests to a dependency that is consistently failing. After a cooldown
period, the circuit breaker allows limited test requests to check whether the service has recovered.

Finally, I would configure appropriate timeouts, monitor failure rates and retry attempts, and use fallbacks where appropriate.

The goal is to recover from temporary failures without creating additional load or cascading failures.

**Memory phrase.**

> "Timeout -> Classify -> Retry with backoff and jitter -> Circuit break -> Monitor."

> "Retries recover from transient failures. Circuit breakers prevent cascading failures. Idempotency protects correctness."

## TOP 181–200

| Nr  | Niemiecki  | Angielski                   | Polski              |
|-----|------------|-----------------------------|---------------------|
| 181 | fast       | almost                      | prawie              |
| 182 | oft        | often                       | często              |
| 183 | manchmal   | sometimes                   | czasami             |
| 184 | selten     | rarely                      | rzadko              |
| 185 | wieder     | again                       | znowu / ponownie    |
| 186 | sofort     | immediately                 | natychmiast         |
| 187 | bald       | soon                        | wkrótce             |
| 188 | früh       | early                       | wcześnie            |
| 189 | spät       | late                        | późno               |
| 190 | zuerst     | first / at first            | najpierw            |
| 191 | dann       | then                        | potem / wtedy       |
| 192 | danach     | afterwards                  | później / następnie |
| 193 | deshalb    | therefore / that's why      | dlatego             |
| 194 | trotzdem   | nevertheless / despite that | mimo to             |
| 195 | also       | so / therefore              | więc / zatem        |
| 196 | vor        | before / in front of        | przed               |
| 197 | nach       | after / to                  | po / do             |
| 198 | über       | over / above / about        | nad / ponad / o     |
| 199 | unter      | under / below               | pod / poniżej       |
| 200 | zwischen   | between                     | między / pomiędzy   |

***


## Field 1.3 — Event-Driven Architecture.

**11. What are the main differences between synchronous and asynchronous communication in a microservices architecture?
When would you prefer one over the other?**

Synchronous communication means the caller waits for the downstream service to respond before continuing with dependent
processing. REST or gRPC are common examples.

I would prefer synchronous communication when the result is immediately required, such as validating authentication or
retrieving information needed to complete a request.

Asynchronous communication allows services to exchange messages or events without waiting for processing to finish.
Technologies such as Kafka or Pub/Sub are commonly used.

I would prefer asynchronous communication for background processing, event distribution, or workflows that can tolerate
eventual consistency.

It can improve resilience by decoupling service availability and buffering work during traffic spikes.

However, asynchronous systems introduce additional complexity, including retries, duplicate messages, ordering, monitoring,
and eventual consistency.

In practice, I would often combine both approaches: synchronous communication for immediate user-facing operations and
asynchronous messaging for independent downstream processing.

**Synchronous vs. asynchronous communication.**

| Aspect                 | Synchronous                         | Asynchronous                                              |
|------------------------|-------------------------------------|-----------------------------------------------------------|
| Caller behavior        | Waits for a response                | Can continue without waiting for completion               |
| Common technologies    | REST, gRPC                          | Kafka, Pub/Sub, message queues                            |
| Temporal coupling      | Usually higher                      | Lower with durable messaging                              |
| Latency                | Includes downstream response time   | Caller can respond before background work finishes        |
| Failure handling       | Timeouts, retries, circuit breakers | Retries, dead-letter queues, idempotency                  |
| Data consistency       | Can provide an immediate result     | Often involves eventual consistency                       |
| Operational complexity | Simpler request flow                | More complex distributed workflows                        |
| Best suited for        | Immediate queries and validations   | Background work, event propagation, independent consumers |

**Memory phrase.**

> "Synchronous = Wait for the result. Asynchronous = Decouple the work."

> "Choose based on immediacy, coupling, reliability, and consistency requirements."

## TOP 201–220

| Nr  | Niemiecki       | Angielski            | Polski              |
|-----|-----------------|----------------------|---------------------|
| 201 | die Stadt       | city / town          | miasto              |
| 202 | das Land        | country              | kraj                |
| 203 | die Straße      | street               | ulica               |
| 204 | der Weg         | way / path           | droga / ścieżka     |
| 205 | der Platz       | place / square       | miejsce / plac      |
| 206 | die Adresse     | address              | adres               |
| 207 | der Bahnhof     | train station        | dworzec kolejowy    |
| 208 | der Flughafen   | airport              | lotnisko            |
| 209 | die Haltestelle | stop                 | przystanek          |
| 210 | der Zug         | train                | pociąg              |
| 211 | der Bus         | bus                  | autobus             |
| 212 | das Auto        | car                  | samochód            |
| 213 | das Fahrrad     | bicycle              | rower               |
| 214 | das Flugzeug    | airplane             | samolot             |
| 215 | das Taxi        | taxi                 | taksówka            |
| 216 | die U-Bahn      | subway / underground | metro               |
| 217 | die Fahrkarte   | ticket               | bilet komunikacyjny |
| 218 | die Reise       | journey / trip       | podróż              |
| 219 | der Urlaub      | vacation / holiday   | urlop / wakacje     |
| 220 | das Hotel       | hotel                | hotel               |

***

**12. A Java application publishes events to Pub/Sub, and multiple consumers process those events.
How would you ensure reliable message processing and avoid losing messages?**

To ensure reliable event processing with Google Cloud Pub/Sub, I would use durable subscriptions and acknowledge messages
only after successful processing.

If a consumer crashes or fails to acknowledge a message within its acknowledgment deadline, Pub/Sub can redeliver it.

Because Pub/Sub generally provides at-least-once delivery, I would design consumers to be idempotent, for example by recording
processed event IDs in PostgreSQL.

I would configure retry behavior and dead-letter topics to handle messages that repeatedly fail.

For multiple consumers, I would distinguish between shared subscriptions, where instances distribute the workload, and
separate subscriptions, where independent services each receive the event.

On the publishing side, I would handle transient publish failures and consider the Transactional Outbox pattern to ensure
events aren't lost after database transactions commit.

Finally, I would monitor unacknowledged messages, oldest message age, processing failures, and dead-letter modules.

**Kafka vs. Pub/Sub.**

| Kafka                 | Google Cloud Pub/Sub                                       |
|-----------------------|------------------------------------------------------------|
| Topic                 | Topic                                                      |
| Consumer group        | Shared subscription, conceptually similar                  |
| Partition offset      | Acknowledgment state managed by Pub/Sub                    |
| Offset commit         | Message acknowledgment                                     |
| Reconsume from offset | Seek/reply using supported snapshots or timeouts           |
| Message retention     | Configurable retention                                     |
| Consumer group lag    | Subscription backlog and oldest unacknowledged message age |

**Memory phrase.**

> "Publish durably -> Consume -> Process transactional -> Acknowledge -> Retry failures -> Dead-letter poison messages."

> "Pub/Sub subscriptions distribute or fan out messages; acknowledgments track completion; idempotency handles duplicates."

## TOP 221–240

| Nr  | Niemiecki     | Angielski              | Polski              |
|-----|---------------|------------------------|---------------------|
| 221 | das Zimmer    | room                   | pokój               |
| 222 | der Schlüssel | key                    | klucz               |
| 223 | der Koffer    | suitcase               | walizka             |
| 224 | die Tasche    | bag                    | torba               |
| 225 | der Rucksack  | backpack               | plecak              |
| 226 | links         | left                   | w lewo / po lewej   |
| 227 | rechts        | right                  | w prawo / po prawej |
| 228 | geradeaus     | straight ahead         | prosto              |
| 229 | zurück        | back                   | z powrotem          |
| 230 | weit          | far                    | daleko              |
| 231 | nah           | near / close           | blisko              |
| 232 | oben          | above / upstairs       | na górze            |
| 233 | unten         | below / downstairs     | na dole             |
| 234 | draußen       | outside                | na zewnątrz         |
| 235 | drinnen       | inside                 | wewnątrz            |
| 236 | neben         | next to / beside       | obok                |
| 237 | gegenüber     | opposite / across from | naprzeciwko         |
| 238 | durch         | through                | przez               |
| 239 | bis           | until / up to          | do / aż do          |
| 240 | entlang       | along                  | wzdłuż              |

***

**13. What is idempotency, and why is it particularly important in event-driven systems?
How would you implement an idempotent Pub/Sub consumer using Java and a database?**

Idempotency means that executing an operation multiple times has the same intended effect as executing it once.

It's particularly important in event-driven systems because message brokers such as Google Cloud Pub/Sub can redeliver
messages when acknowledgments fail or consumers crash.

To implement an idempotent consumer in Java, I would assign each business event a stable unique ID and maintain a table
of processed event IDs in PostgreSQL.

When receiving a message, I would start a database transaction and attempt to insert the event ID into that table, protected
by a unique constraint.

If the event was already processed, I would skip the business operation. Otherwise, I would update the business data in
the same transaction.

I would acknowledge the Pub/Sub message only after the transaction commits successfully.

This ensures that duplicate deliveries don't cause duplicate database updates, even if multiple consumer instances process
the same event concurrently.

**Memory phrase.**

> "Outbox protects publishing. Inbox protects consumption."

> "receive -> Insert event ID -> Update business state -> Commit -> ACK."

> "Use a unique constraint, not just a read-before-write check."

## TOP 241–260

| Nr  | Niemiecki      | Angielski                | Polski             |
|-----|----------------|--------------------------|--------------------|
| 241 | abfahren       | to depart                | odjeżdżać          |
| 242 | einsteigen     | to get on / to get in    | wsiadać            |
| 243 | aussteigen     | to get off / to get out  | wysiadać           |
| 244 | umsteigen      | to change / to transfer  | przesiadać się     |
| 245 | abbiegen       | to turn                  | skręcać            |
| 246 | parken         | to park                  | parkować           |
| 247 | fliegen        | to fly                   | latać / lecieć     |
| 248 | buchen         | to book                  | rezerwować         |
| 249 | reservieren    | to reserve               | rezerwować         |
| 250 | abholen        | to pick up               | odbierać           |
| 251 | das Geschäft   | shop / store             | sklep              |
| 252 | der Supermarkt | supermarket              | supermarket        |
| 253 | der Markt      | market                   | rynek / targ       |
| 254 | der Preis      | price                    | cena               |
| 255 | die Rechnung   | bill / invoice           | rachunek / faktura |
| 256 | die Kasse      | checkout / cash register | kasa               |
| 257 | das Bargeld    | cash                     | gotówka            |
| 258 | die Karte      | card / map               | karta / mapa       |
| 259 | der Rabatt     | discount                 | rabat / zniżka     |
| 260 | das Angebot    | offer / special offer    | oferta / promocja  |

***

**14. How would you handle duplicate messages, out-of-order delivery, and poison messages in a Pub/Sub-based architecture?**

In a Pub/Sub-based architecture, I would handle duplicate messages, out-of-order delivery, and poison messages separately.

For duplicates, I would implement idempotent consumers using unique event IDs and a database table with a unique constraint.
I would record the event ID and update business state in the same transaction, then acknowledge the message after commit.

For out-of-order delivery, I would use Pub/Sub ordering keys when strict ordering is required for events belonging to the
same entity. I would also include version number or sequence numbers in events so consumers can detect stale updates.

For poison messages, I would configure retry policies and a dead-letter topic with a maximum delivery attempt threshold.
Messages that repeatedly fail would be moved to the dead-letter topic for investigation and possible replay.

Finally, I would monitor duplicate rates, processing failures, backlog age, and dead-letter volume to detect reliability
problems early.

**Memory phrase.**

> "Duplicates -> Idempotency + unique constraint."

> "Out of order -> Ordering key + entity version."

> "Poison messages -> Bounded retries + dead-letter topic."

## TOP 261–280

| Nr  | Niemiecki       | Angielski               | Polski               |
|-----|-----------------|-------------------------|----------------------|
| 261 | die Größe       | size                    | rozmiar / wielkość   |
| 262 | die Farbe       | color                   | kolor                |
| 263 | die Kleidung    | clothing                | odzież / ubrania     |
| 264 | die Hose        | trousers / pants        | spodnie              |
| 265 | das Hemd        | shirt                   | koszula              |
| 266 | das T-Shirt     | T-shirt                 | koszulka             |
| 267 | die Jacke       | jacket                  | kurtka               |
| 268 | der Schuh       | shoe                    | but                  |
| 269 | das Kleid       | dress                   | sukienka             |
| 270 | passen          | to fit / to suit        | pasować              |
| 271 | anprobieren     | to try on               | przymierzać          |
| 272 | wählen          | to choose               | wybierać             |
| 273 | wechseln        | to change / to exchange | zmieniać / wymieniać |
| 274 | sparen          | to save                 | oszczędzać           |
| 275 | einkaufen       | to shop                 | robić zakupy         |
| 276 | das Restaurant  | restaurant              | restauracja          |
| 277 | das Café        | café                    | kawiarnia            |
| 278 | die Speisekarte | menu                    | menu / karta dań     |
| 279 | das Frühstück   | breakfast               | śniadanie            |
| 280 | das Mittagessen | lunch                   | obiad                |

***

**15. When would you choose Pub/Sub instead of Cloud Tasks or Eventarc? Explain the architectural trade-offs.**

I would choose Google Cloud Pub/Sub when building an event-driven architecture where multiple independent services need
to consume the same events.

Pub/Sub supports asynchronous communication, durable subscriptions, independent consumers, and high-throughput message
distribution.

I would choose Cloud Tasks when I need to execute a specific background operation, especially when I need controlled dispatch
rates, scheduling, retries, or protection of a downstream HTTP service.

Eventarc is useful when I need to route events from Google Cloud services, such as Cloud Storage or audit logs, to event handlers
without implementing custom ingestion.

The main trade-off is that Pub/Sub provides flexible messaging and fan-out, Cloud Tasks provides fine-grained task execution
control, and Eventarc simplifies event routing and integration.

I would choose based on whether I'm distributing business events, executing commands, or reacting to infrastructure events.

| Feature                        | Pub/Sub                       | Cloud Task                  | Eventarc                             |
|--------------------------------|-------------------------------|-----------------------------|--------------------------------------|
| Primary purpose                | Message distribution          | Task execution              | Event routing                        |
| Multiple independent consumers | Yes, via subscriptions        | Not the primary model       | Yes, via multiple triggers           |
| Delayed/scheduled execution    | Not its main purpose          | Yes                         | Not its main purpose                 |
| Dispatch rate limiting         | Limited consumer-side control | Strong queue-level controls | Not its primary purpose              |
| Retries                        | Yes                           | Yes                         | Depends on transport and destination |
| Typical use case               | OrderCreated event            | Generate invoice            | React to Cloud Storage upload        |

**Memory phrase.**

> "Pub/Sub = Distribute events."

> "Cloud Tasks = Execute commands."

> "Eventarc = Route events."

> "Fan-out -> Pub/Sub. Controlled work -> Cloud Tasks. Cloud events -> Eventarc."

## TOP 281–300

| Nr  | Niemiecki      | Angielski  | Polski     |
|-----|----------------|------------|------------|
| 281 | das Abendessen | dinner     | kolacja    |
| 282 | das Brot       | bread      | chleb      |
| 283 | das Brötchen   | bread roll | bułka      |
| 284 | die Butter     | butter     | masło      |
| 285 | der Käse       | cheese     | ser        |
| 286 | das Fleisch    | meat       | mięso      |
| 287 | der Fisch      | fish       | ryba       |
| 288 | das Ei         | egg        | jajko      |
| 289 | das Gemüse     | vegetables | warzywa    |
| 290 | das Obst       | fruit      | owoce      |
| 291 | der Apfel      | apple      | jabłko     |
| 292 | die Kartoffel  | potato     | ziemniak   |
| 293 | der Reis       | rice       | ryż        |
| 294 | die Milch      | milk       | mleko      |
| 295 | der Kaffee     | coffee     | kawa       |
| 296 | der Tee        | tea        | herbata    |
| 297 | der Saft       | juice      | sok        |
| 298 | das Bier       | beer       | piwo       |
| 299 | der Hunger     | hunger     | głód       |
| 300 | der Durst      | thirst     | pragnienie |

***


## Field 1.4 — Application Design & Best Practices.

**16. What are the principles of a twelve-factor application? Which principles are particularly relevant when deploying
Spring Boot applications to Cloud Run?**

The twelve-factor methodology describes principles for building applications that are portable, scalable, and easy to
deploy in cloud environments.

Some of the most relevant principles for Spring Boot on Cloud Run are configuration, stateless process, disposability, and logs.

Configuration should be externalized through environment variables or a secret management service rather than embedded in
the application.

Processes should be stateless because Cloud Run can create or terminate instances dynamically. Sessions and persistent files
should be stored in external services such as Redis, Cloud Storage, or a database.

Disposability means the application should start quickly and shut down gracefully, which is particularly important for Java
applications because JVM and Spring Boot initialization can affect cold-start latency.

Logs should be written to standard output and standard error so Cloud Logging can collect them.

I would also follow the principle of separating build, release, and run stages and treating backing services as attached resources.

**All twelve factors.**

| #  | Principle           | Meaning                                                    |
|----|---------------------|------------------------------------------------------------|
| 1  | Codebase            | One codebase tracked in version control, with many deploys |
| 2  | Dependencies        | Explicitly declare and isolate dependencies                |
| 3  | Config              | Store configuration in the environment                     |
| 4  | Backing services    | Treat databases, caches, and queues as attached resources  |
| 5  | Build, release, run | Strictly separate these stages                             |
| 6  | Processes           | Execute the application as stateless process               |
| 7  | Port binding        | Export services through a bound port                       |
| 8  | Concurrency         | Scale out using processes                                  |
| 9  | Disposability       | Fast startup and graceful shutdown                         |
| 10 | Dev/prod parity     | Keep development, staging, and production similar          |
| 11 | Logs                | Treat logs as event streams                                |
| 12 | Admin processes     | Run administrative tasks as one-off processes              |

**Memory phrase.**

> "Config outside, state outside, logs outside, start fast, shutdown gracefully."

> "3 - Config, 6 - Processes, 7 - Port binding, 9 - Disposability, 11 - Logs."

## TOP 301–320

| Nr  | Niemiecki       | Angielski                  | Polski                    |
|-----|-----------------|----------------------------|---------------------------|
| 301 | die Mutter      | mother                     | matka                     |
| 302 | der Vater       | father                     | ojciec                    |
| 303 | die Eltern      | parents                    | rodzice                   |
| 304 | das Kind        | child                      | dziecko                   |
| 305 | der Sohn        | son                        | syn                       |
| 306 | die Tochter     | daughter                   | córka                     |
| 307 | der Bruder      | brother                    | brat                      |
| 308 | die Schwester   | sister                     | siostra                   |
| 309 | die Geschwister | siblings                   | rodzeństwo                |
| 310 | die Großmutter  | grandmother                | babcia                    |
| 311 | der Großvater   | grandfather                | dziadek                   |
| 312 | die Großeltern  | grandparents               | dziadkowie                |
| 313 | der Mann        | man / husband              | mężczyzna / mąż           |
| 314 | die Frau        | woman / wife               | kobieta / żona            |
| 315 | die Freundin    | female friend / girlfriend | przyjaciółka / dziewczyna |
| 316 | der Nachbar     | neighbor                   | sąsiad                    |
| 317 | der Gast        | guest                      | gość                      |
| 318 | das Baby        | baby                       | niemowlę                  |
| 319 | der Junge       | boy                        | chłopiec                  |
| 320 | das Mädchen     | girl                       | dziewczynka               |

***

**17. What does it mean for an application to be stateless? Why is statelessness important for horizontal scaling,
and how would you handle user sessions and shared state?**

A stateless application doesn't depend on session or business state stored in a specific application instance between requests.

Each request provides enough context, such as an authentication token or session identifier, for any healthy instance to
process it using shared services when necessary.

Statelessness is important for horizontal scaling because requests can be distributed across multiple instances without
requiring sticky sessions.

It also improves resilience because if one instance fails, another can handle subsequent requests without losing essential
application state.

For user sessions, I would wither use stateless authentication, such as signed JWTs, or store server-side sessions in a
shared system like Redis.

Persistent business data would live in a database, while files would be stored in object storage.

For Spring Boot on Cloud Run, this approach allows instances to scale dynamically without depending on local memory or
disk for correctness.

**Memory phrase.**

> "Stateless = Any instance cn process the request."

> "Keep application instances disposable; keep essential state in shared, durable services."

## TOP 321–340

| Nr  | Niemiecki        | Angielski                 | Polski                |
|-----|------------------|---------------------------|-----------------------|
| 321 | der Geburtstag   | birthday                  | urodziny              |
| 322 | das Geschenk     | gift / present            | prezent               |
| 323 | die Hochzeit     | wedding                   | ślub / wesele         |
| 324 | heiraten         | to marry / to get married | brać ślub             |
| 325 | feiern           | to celebrate              | świętować             |
| 326 | die Wohnung      | apartment / flat          | mieszkanie            |
| 327 | das Gebäude      | building                  | budynek               |
| 328 | die Küche        | kitchen                   | kuchnia               |
| 329 | das Badezimmer   | bathroom                  | łazienka              |
| 330 | das Schlafzimmer | bedroom                   | sypialnia             |
| 331 | das Wohnzimmer   | living room               | salon                 |
| 332 | der Flur         | hallway / corridor        | przedpokój / korytarz |
| 333 | der Balkon       | balcony                   | balkon                |
| 334 | der Garten       | garden                    | ogród                 |
| 335 | die Tür          | door                      | drzwi                 |
| 336 | das Fenster      | window                    | okno                  |
| 337 | die Wand         | wall                      | ściana                |
| 338 | der Boden        | floor / ground            | podłoga / ziemia      |
| 339 | die Decke        | ceiling / blanket         | sufit / koc           |
| 340 | das Dach         | roof                      | dach                  |

***

**18. Your Cloud Run service communicates with a database and experiences connection exhaustion during traffic spikes.
What is causing this problem, and how would you solve it?**

Database connection exhaustion can occur when Cloud Run scales horizontally during traffic spikes.

Each Spring Boot instance typically maintains its own HikariCP connection pool. If the number of instances increases significantly,
the combined connection demand can exceed the database's maximum connection limit.

I would first investigate Cloud Run instance counts, active database connections, HikariCP pool metrics, connection acquisition
timeouts, and slow queries.

To mitigate the issue, I would calculate a connection budget and configure smaller connection pools per instance. I would
also set an appropriate Cloud Run maximum instance count to protect the database.

Depending on the database technology, I might introduce a connection poller such as PgBouncer, optimize slow queries, or
reduce the time transactions hold connections.

Finally, I would load-test the application and monitor database utilization to verify that scaling remains stable.

The key principle is that application autoscaling must respect downstream database capacity.

**Memory phrase.**

> "Instances * Pool size <= Database connection budget."

> "Scale the application, but protect the database."

## TOP 341–360

| Nr  | Niemiecki         | Angielski               | Polski            |
|-----|-------------------|-------------------------|-------------------|
| 341 | die Treppe        | stairs / staircase      | schody            |
| 342 | der Tisch         | table                   | stół              |
| 343 | der Stuhl         | chair                   | krzesło           |
| 344 | das Bett          | bed                     | łóżko             |
| 345 | der Schrank       | cupboard / wardrobe     | szafa             |
| 346 | das Sofa          | sofa / couch            | sofa / kanapa     |
| 347 | die Lampe         | lamp                    | lampa             |
| 348 | der Kühlschrank   | refrigerator / fridge   | lodówka           |
| 349 | die Waschmaschine | washing machine         | pralka            |
| 350 | die Toilette      | toilet                  | toaleta           |
| 351 | der Beruf         | profession / occupation | zawód             |
| 352 | die Firma         | company / firm          | firma             |
| 353 | das Unternehmen   | company / enterprise    | przedsiębiorstwo  |
| 354 | das Büro          | office                  | biuro             |
| 355 | der Chef          | boss                    | szef              |
| 356 | der Kollege       | colleague / coworker    | kolega z pracy    |
| 357 | die Kollegin      | female colleague        | koleżanka z pracy |
| 358 | der Mitarbeiter   | employee / staff member | pracownik         |
| 359 | der Kunde         | customer / client       | klient            |
| 360 | das Team          | team                    | zespół            |

***

**19. How would you design a highly available Java application on Google Cloud that must continue operating during a regional outage?
What trade-offs would you consider?**

To design a highly available Spring Boot application that survives a regional outage, I would deploy the service across at
least two Google Cloud regions.

I would use a global external Application Load Balancer with regional backends and health checks to route traffic away
from an unavailable region.

Since application availability also depends on data availability, I would design a cross-region database recovery strategy
using replication and failover.

I would first define the required recovery time objective, or RTO, and recovery point objective, or RPO, because these
determine whether active-passive or active-active architecture is appropriate.

For application layer, I would use stateless Cloud Run services, externalize sessions and files, and avoid region-specific
dependencies where possible.

I would also consider trade-offs involving cost, cross-region latency, data consistency, replication lag, and operational
complexity.

Finally, I would regularly test regional failover to verify that the system can actually meet its availability targets.

**Memory phrase.**

> "Multi-region compute + Multi-region data + Traffic failover + Tested recovery."

> "RTO determines how hast we recover. RPO determines how much data we can lose."

## TOP 361–380

| Nr  | Niemiecki       | Angielski              | Polski                       |
|-----|-----------------|------------------------|------------------------------|
| 361 | der Termin      | appointment            | umówione spotkanie / termin  |
| 362 | die Besprechung | meeting / discussion   | spotkanie / narada           |
| 363 | die Aufgabe     | task / assignment      | zadanie                      |
| 364 | das Projekt     | project                | projekt                      |
| 365 | der Plan        | plan                   | plan                         |
| 366 | das Ziel        | goal / objective       | cel                          |
| 367 | der Erfolg      | success                | sukces                       |
| 368 | der Fehler      | mistake / error        | błąd                         |
| 369 | die Lösung      | solution               | rozwiązanie                  |
| 370 | die Erfahrung   | experience             | doświadczenie                |
| 371 | der Vertrag     | contract / agreement   | umowa                        |
| 372 | das Gehalt      | salary                 | wynagrodzenie / pensja       |
| 373 | die Pause       | break / pause          | przerwa                      |
| 374 | die Arbeitszeit | working hours          | czas pracy                   |
| 375 | der Feierabend  | end of the working day | koniec pracy / czas po pracy |
| 376 | aufräumen       | to tidy up             | sprzątać / porządkować       |
| 377 | putzen          | to clean               | czyścić / sprzątać           |
| 378 | duschen         | to shower              | brać prysznic                |
| 379 | baden           | to bathe               | kąpać się                    |
| 380 | sich anziehen   | to get dressed         | ubierać się                  |

***

**20. You are designing an order-processing system using Spring Boot, Cloud Run, and Pub/Sub. How would you ensure scalability,
fault tolerance, and data consistency across multiple services?**

I would design the order-processing system using stateless Spring Boot services deployed on Cloud Run, with Pub/Sub for
asynchronous communication.

For scalability, Cloud Run would automatically scale services instances based on demand. I would configure concurrency
and maximum instances to avoid overwhelming downstream databases or external APIs.

For fault tolerance, I would use Pub/Sub's durable subscriptions, retries, and dead-letter topics. Consumers would
acknowledge messages only after successful processing and implement idempotency to handle duplicate deliveries.

For reliable event publication, I would use the Transactional Outbox pattern so that database changes and outgoing events
are recorded atomically.

For consistency across services, I would use a Saga pattern with local database transactions and compensating actions instead
of attempting one distributed transaction.

For example, if payment succeeds but inventory reservation fails, the workflow should initiate a refund or cancellation.

Finally, I would use distributed tracing, metrics, and alerts to monitor the entire order lifecycle.

| Decision                | Benefit                                     | Trade-off                                                   |
|-------------------------|---------------------------------------------|-------------------------------------------------------------|
| Cloud Run autoscaling   | Handles variable traffic                    | Clod starts and downstream capacity limits                  |
| Pub/Sub                 | Decouples services and buffers work         | Duplicate delivery and eventual consistency                 |
| Transactional Outbox    | Reliable event publication                  | Additional storage and publisher infrastructure             |
| Saga                    | Coordinates distributed business operations | Compensating and workflow complexity                        |
| Multi-region deployment | Improves regional resilience                | Higher cost and harder data failover                        |
| Strong consistency      | Simplifies some correctness guarantees      | May increase latency or reduce availability during failures |

**Memory phrase.**

> "Scalability -> Stateless Cloud Run + backpressure."

> "Fault tolerance -> Durable messaging + retries + idempotency."

> "Consistency -> Local transactions + Outbox + Saga."

> "Quorum protects replicated data consistency. Saga protects distributed business workflow consistency."

## TOP 381–400

| Nr  | Niemiecki      | Angielski                     | Polski                  |
|-----|----------------|-------------------------------|-------------------------|
| 381 | sich ausziehen | to get undressed              | rozbierać się           |
| 382 | vorbereiten    | to prepare                    | przygotowywać           |
| 383 | planen         | to plan                       | planować                |
| 384 | organisieren   | to organize                   | organizować             |
| 385 | entscheiden    | to decide                     | decydować               |
| 386 | ändern         | to change / to modify         | zmieniać / modyfikować  |
| 387 | verbessern     | to improve                    | poprawiać / ulepszać    |
| 388 | prüfen         | to check / to examine         | sprawdzać / badać       |
| 389 | kontrollieren  | to check / to inspect         | kontrolować / sprawdzać |
| 390 | erledigen      | to complete / to take care of | załatwiać / wykonywać   |
| 391 | verdienen      | to earn / to deserve          | zarabiać / zasługiwać   |
| 392 | mieten         | to rent                       | wynajmować od kogoś     |
| 393 | vermieten      | to rent out                   | wynajmować komuś        |
| 394 | umziehen       | to move house                 | przeprowadzać się       |
| 395 | reparieren     | to repair / to fix            | naprawiać               |
| 396 | verlieren      | to lose                       | tracić / gubić          |
| 397 | gewinnen       | to win / to gain              | wygrywać / zyskiwać     |
| 398 | einladen       | to invite                     | zapraszać               |
| 399 | teilen         | to share / to divide          | dzielić się / dzielić   |
| 400 | sich ausruhen  | to rest                       | odpoczywać              |

***


## Field 1.5 — Follow-up Challenges.

**21. A company has 15 Java Spring Boot microservices deployed on GKE. The services expose REST APIs, communicate through Pub/Sub,
and do not require custom Kubernetes networking or operators. The team spends significant time maintaining Kubernetes infrastructure.
Would you recommend migrating these services to Cloud Run? What benefits, limitations, and migration risks would you consider?**

Yes, I would seriously consider migrating these services to Cloud Run because the team spends significant time managing
Kubernetes and the applications don't appear to require Kubernetes-specific capabilities.

Cloud Run could reduce operational overhead by managing infrastructure, autoscaling, and deployments. It would also allow
services with variable traffic to scale down when idle.

However, I wouldn't migrate all 15 services immediately.

First, I would assess whether the services are stateless, how they consumer Pub/Sub messages, whether they require background
processing, and their CPU, memory, concurrency, and latency requirements.

I would also evaluate Spring Boot cold starts, database connection limits, security, networking, and the cost difference
between Cloud Run and GKE.

Then I would select one low-risk service for a proof of concept, compare performance and operational costs, and validate
reliability under load.

If successful, I would migrate incrementally with monitoring and rollback plans.

My recommendation would be to move workloads that benefit from Cloud Run while retaining GKE for any services with genuine
Kubernetes-specific requirements.

**Cloud Run vs. GKE for this scenario.**

| Consideration                       | GKE                                                      | Cloud Run                                               |
|-------------------------------------|----------------------------------------------------------|---------------------------------------------------------|
| Infrastructure management           | More responsibility for cluster operations               | Much less infrastructure management                     |
| Autoscaling                         | HPA plus node capacity management, depending on GKE mode | Managed instance autoscaling                            |
| Scale to zero                       | Requires additional mechanisms for many workloads        | Supported for services                                  |
| Deployment                          | Kubernetes manifests, Helm, GitOps                       | Container deployment with revisions                     |
| Kubernetes customization            | Extensive                                                | Limited                                                 |
| Spring Boot REST APIs               | Good fit                                                 | Good fit                                                |
| Pub/Sub consumers                   | Flexible worker deployments                              | Good fit with appropriate push or pull execution model  |
| Always-running background processes | Natural fit                                              | Requires careful execution-model choice                 |
| Costs                               | Cluster and workload resources                           | Depends on requests, instance settings, and utilization |

**Memory phrase.**

> "No Kubernetes requirements -> Consider Cloud Run, but validate workload fit."

> "Assess -> Pilot -> Benchmark -> Migrate gradually -> Monitor -> Roll back if needed."

> "Choose the simplest platform that satisfies the workload's requirements - not the platform with most features."

## TOP 401–420

| Nr  | Niemiecki   | Angielski              | Polski               |
|-----|-------------|------------------------|----------------------|
| 401 | zufrieden   | satisfied / content    | zadowolony           |
| 402 | unzufrieden | dissatisfied           | niezadowolony        |
| 403 | freundlich  | friendly               | przyjazny / uprzejmy |
| 404 | nett        | nice / kind            | miły                 |
| 405 | höflich     | polite                 | uprzejmy / grzeczny  |
| 406 | ehrlich     | honest                 | uczciwy / szczery    |
| 407 | ruhig       | calm / quiet           | spokojny / cichy     |
| 408 | nervös      | nervous                | zdenerwowany         |
| 409 | wütend      | angry / furious        | wściekły / zły       |
| 410 | böse        | angry / evil           | zły / rozgniewany    |
| 411 | überrascht  | surprised              | zaskoczony           |
| 412 | enttäuscht  | disappointed           | rozczarowany         |
| 413 | stolz       | proud                  | dumny                |
| 414 | neugierig   | curious                | ciekawy / ciekawski  |
| 415 | mutig       | brave                  | odważny              |
| 416 | schüchtern  | shy                    | nieśmiały            |
| 417 | geduldig    | patient                | cierpliwy            |
| 418 | ungeduldig  | impatient              | niecierpliwy         |
| 419 | fleißig     | hardworking / diligent | pracowity / pilny    |
| 420 | faul        | lazy                   | leniwy               |

***

**22. A Java microservice uses a continuously running Pub/Sub pull subscriber on GKE. Your team wants to migrate it to Cloud Run.
What architectural changes might be necessary?**

I would first check how the existing Pub/Sub pull subscribed runs on GKE.

If it continuously polls Pub/Sub in a background thread, moving it unchanged to a Cloud Run service with request-based CPU
allocation could cause processing to stop when there are no HTTP requests. The service could also scale to zero.

My preferred approach for a typical event-driven microservice would be to change the Pub/Sub subscription to push delivery
and expose an authenticated HTTP endpoint in Spring Boot.

This allows Cloud Run to scale on incoming messages without maintaining a continuously running pooling thread.

I would ensure messages are processed idempotent, acknowledge them only after successful processing, and configure retries
and a dead-letter topic.

If the workload requires pull-specific flow control or continuous processing, I would evaluate Cloud Run worker pools or
instance-based billing with appropriate minimum instances.

Finally, I would load-test the new architecture and compare cost, latency, and reliability against the existing GKE deployments.

**Memory phrase.**

> "GKE worker = Always pooling. Cloud Run service = Request-driven."

> "Push for request-driven processing; continuous CPU or worker pools for long-running pull subscriptions."

## TOP 421–440

| Nr  | Niemiecki  | Angielski         | Polski            |
|-----|------------|-------------------|-------------------|
| 421 | klug       | clever / smart    | mądry / bystry    |
| 422 | dumm       | stupid / foolish  | głupi             |
| 423 | lustig     | funny / amusing   | zabawny / wesoły  |
| 424 | ernst      | serious           | poważny           |
| 425 | einsam     | lonely            | samotny           |
| 426 | stark      | strong            | silny             |
| 427 | schwach    | weak              | słaby             |
| 428 | schwer     | heavy / difficult | ciężki / trudny   |
| 429 | leicht     | light / easy      | lekki / łatwy     |
| 430 | lang       | long              | długi             |
| 431 | kurz       | short             | krótki            |
| 432 | hoch       | high / tall       | wysoki            |
| 433 | niedrig    | low               | niski             |
| 434 | breit      | wide              | szeroki           |
| 435 | schmal     | narrow            | wąski             |
| 436 | dick       | thick / fat       | gruby             |
| 437 | dünn       | thin              | cienki / szczupły |
| 438 | voll       | full              | pełny             |
| 439 | leer       | empty             | pusty             |
| 440 | sauber     | clean             | czysty            |

***

**23. A Cloud Run service has a concurrency setting of 80 but experiences high response latency under load.
How would you determine whether concurrency is configured appropriately?**

I wouldn't assume the concurrency of 80 is correct without measuring the workload.

I would start by examining p95 and p99 response latency, request throughput, error rates, CPU and memory utilization,
Cloud Run instance counts, and database connection pool metrics.

Then I would run load tests reproduce realistic traffic patterns, including normal load and sudden spikes.

I would compare concurrency settings such as 10, 20, 40, and 80 while keeping the workload and other configuration consistent.

If high concurrency causes CPU saturation, thread contention, or database connection waits, reducing it may improve latency
by spreading requests across more instances.

However, lower concurrency can increase instance count, cost, cold starts, and total database connections.

I would choose the highest concurrency that consistently meets our latency and reliability objectives without overloading
downstream dependencies.

| Metric                   | What it tells you                                  |
|--------------------------|----------------------------------------------------|
| p95/p99 latency          | Whether users experience slow responses under load |
| CPU utilization          | Whether too many requests compete for CPU          |
| Memory utilization / GC  | Whether JVM memory pressure affects response times |
| Instance count           | Whether Cloud Run scales as expected               |
| HikariCP pending threads | Whether requests wait for database connections     |
| Database query latency   | Whether the database is the actual bottleneck      |
| Error rate               | Whether timeouts or failures increase under load   |

**Memory phrase.**

> "Concurrency is not throughput. Measure latency, contention, scaling, and cost."

> "Higher concurrency -> Fewer instances, potentially more contention."

> "Lower concurrency -> More instances, potentially more downstream pressure."

## TOP 441–460

| Nr  | Niemiecki   | Angielski            | Polski                    |
|-----|-------------|----------------------|---------------------------|
| 441 | schmutzig   | dirty                | brudny                    |
| 442 | trocken     | dry                  | suchy                     |
| 443 | nass        | wet                  | mokry                     |
| 444 | weich       | soft                 | miękki                    |
| 445 | hart        | hard                 | twardy                    |
| 446 | hell        | bright / light       | jasny                     |
| 447 | dunkel      | dark                 | ciemny                    |
| 448 | laut        | loud                 | głośny                    |
| 449 | leise       | quiet / softly       | cichy / cicho             |
| 450 | bequem      | comfortable          | wygodny                   |
| 451 | interessant | interesting          | interesujący / ciekawy    |
| 452 | langweilig  | boring               | nudny                     |
| 453 | spannend    | exciting / thrilling | ekscytujący / pasjonujący |
| 454 | angenehm    | pleasant             | przyjemny                 |
| 455 | unangenehm  | unpleasant           | nieprzyjemny              |
| 456 | gefährlich  | dangerous            | niebezpieczny             |
| 457 | sicher      | safe / certain       | bezpieczny / pewny        |
| 458 | notwendig   | necessary            | konieczny / niezbędny     |
| 459 | nützlich    | useful               | użyteczny / przydatny     |
| 460 | praktisch   | practical            | praktyczny                |

***

**24. Your Spring Boot application takes 20 seconds to start. The business requires consistently low API latency.
How would you address this requirement without unnecessarily increasing infrastructure costs?**

First, I would profile the Spring Boot startup process to understand why it takes 20 seconds. I would investigate
dependency initialization, database connectivity, component scanning, and any expensive startup operations.

I would optimize startup by removing unnecessary initialization, considering lazy beans where appropriate, and evaluating
JVM optimizations such as Class Data Sharing.

However, lazy initialization has a trade-off because it can shift startup latency to the first request.

On Cloud Run, I would evaluate startup CPU boost and configure a small number of minimum instances to reduce cold starts
during normal traffic.

I wouldn't immediately keep dozens of instances warm because that could be expensive. Instead, I would load-test normal
traffic and sudden spikes, then tune minimum instances, concurrency, and CPU allocation.

Finally, I would monitor p95 and p99 latency, startup time, cold-start frequency, and cost to find the best balance.

**Memory phrase.**

> "Optimize startup first, keep minimal warm capacity, then tune scaling."

> "Lazy initialization reduces startup work, but may shift the delay to the first request."

## TOP 461–480

| Nr  | Niemiecki       | Angielski                 | Polski                   |
|-----|-----------------|---------------------------|--------------------------|
| 461 | normal          | normal                    | normalny                 |
| 462 | besonders       | special / especially      | szczególny / szczególnie |
| 463 | unterschiedlich | different / various       | różny / odmienny         |
| 464 | ähnlich         | similar                   | podobny                  |
| 465 | gleich          | same / equal / right away | taki sam / równy / zaraz |
| 466 | anders          | different / differently   | inny / inaczej           |
| 467 | bekannt         | known / familiar          | znany                    |
| 468 | unbekannt       | unknown                   | nieznany                 |
| 469 | beliebt         | popular / well-liked      | popularny / lubiany      |
| 470 | modern          | modern                    | nowoczesny               |
| 471 | perfekt         | perfect                   | doskonały / idealny      |
| 472 | kaputt          | broken                    | zepsuty                  |
| 473 | offen           | open                      | otwarty                  |
| 474 | geschlossen     | closed                    | zamknięty                |
| 475 | bereit          | ready / willing           | gotowy / chętny          |
| 476 | das Gefühl      | feeling                   | uczucie / odczucie       |
| 477 | die Liebe       | love                      | miłość                   |
| 478 | die Angst       | fear                      | strach / lęk             |
| 479 | die Freude      | joy                       | radość                   |
| 480 | das Glück       | happiness / luck          | szczęście                |

***

**25. Your team proposes migrating every Kubernetes workload to Cloud Run to simplify operations. What types of workloads
would you challenge, and why?**

I would challenge the idea of migrating every Kubernetes workloads to Cloud Run because the right platform depends on the
workload's requirement.

Cloud Run is a strong choice for stateless REST APIs and event-driven services, but I would examine stateful workloads,
continuously running background workers, and applications requiring Kubernetes-specific networking or scheduling.

For example, a service using persistent volumes, StatefulSets, or custom operators may be better suited to GKE.

I would also review workloads requiring specialized hardware, privileged containers, host-level access, or precise control
over pod placement.

For continuously running Pub/Sub consumers, I would evaluate Cloud Run worker pools or instance-based billing rather than
assuming a request-driven Cloud Run service is appropriate.

Finally, I would compare latency, scaling behavior, operational complexity, and cost. A high-utilization service running
continuously might be more economical on GKE.

I would recommend migration suitable workloads incrementally rather than enforcing a single compute platform for everything.

| Workload                         | Initial recommendation  | Reason                                            |
|----------------------------------|-------------------------|---------------------------------------------------|
| Stateless Spring Boot REST API   | Cloud Run               | Managed scaling and deployment                    |
| Pub/Sub push consumer            | Cloud Run               | Request-driven processing fits naturally          |
| Continuous Pub/Sub pull consumer | Evaluate both           | Worker pools or continuous CPU may fit            |
| Scheduled batch processing       | Cloud Run Jobs          | Designed for finite background tasks              |
| Kubernetes operator              | GKE                     | Requires Kubernetes API/control-plane integration |
| Custom networking daemon         | GKE                     | Requires low-level infrastructure access          |
| Always-busy Java service         | Benchmark both          | Cost depends on utilization and resources needs   |

**Memory phrase.**

> "State -> Execution model -> Infrastructure control -> Performance -> Cost."

> "Cloud Run by default for suitable managed workload; GKE when Kubernetes capabilities are justified."

## TOP 481–500

| Nr  | Niemiecki     | Angielski                   | Polski                             |
|-----|---------------|-----------------------------|------------------------------------|
| 481 | die Hoffnung  | hope                        | nadzieja                           |
| 482 | die Sorge     | worry / concern             | zmartwienie / troska               |
| 483 | die Wut       | anger / rage                | złość / wściekłość                 |
| 484 | die Trauer    | sadness / grief             | smutek / żałoba                    |
| 485 | der Spaß      | fun                         | zabawa / frajda                    |
| 486 | die Lust      | desire / inclination        | ochota / chęć                      |
| 487 | der Wunsch    | wish / desire               | życzenie / pragnienie              |
| 488 | der Traum     | dream                       | sen / marzenie                     |
| 489 | die Meinung   | opinion                     | opinia / zdanie                    |
| 490 | das Vertrauen | trust                       | zaufanie                           |
| 491 | hoffen        | to hope                     | mieć nadzieję                      |
| 492 | wünschen      | to wish                     | życzyć / pragnąć                   |
| 493 | lachen        | to laugh                    | śmiać się                          |
| 494 | lächeln       | to smile                    | uśmiechać się                      |
| 495 | weinen        | to cry                      | płakać                             |
| 496 | sich freuen   | to be happy / to rejoice    | cieszyć się                        |
| 497 | sich ärgern   | to get annoyed              | denerwować się / złościć się       |
| 498 | sich wundern  | to wonder / to be surprised | dziwić się                         |
| 499 | vermissen     | to miss                     | tęsknić za kimś / czymś            |
| 500 | genießen      | to enjoy                    | delektować się / cieszyć się czymś |

***


# Week 2 — Security, IAM & Application Authentication

Focus: Identity and Access Management, service accounts, secrets, authentication, authorization, and secure application architecture.

## Field 2.1 — IAM & Service Accounts.

**26. What is the difference between authentication and authorization in Google Cloud?**

Authentication verifies the identity of a user or service, while authorization determines what actions that identity is
permitted to perform.

In Google Cloud, authentication can be performed using service accounts, OAuth 2.0 access tokens, or OIDC ID tokens,
depending on the service and use case.

Authorization is typically enforced through IAM policies, roles, and permissions, following the principle of least privilege.

An authentication failure commonly results in HTTP 401 (Unauthorized) or the gRPC UNAUTHENTICATED status, whereas as
authorization results in HTTP 403 (Forbidden) or PERMISSION_DENIED.

For example, a Cloud Run application may successfully authenticate using its service account but still fail to publish
a Pub/Sub message if the service account lacks the `pubsub.topics.publish` permission.

> Authentication = who you are. Authorization = what you can do.

## TOP 501–520

| Nr  | Niemiecki    | Angielski       | Polski                   |
|-----|--------------|-----------------|--------------------------|
| 501 | der Körper   | body            | ciało                    |
| 502 | der Kopf     | head            | głowa                    |
| 503 | das Gesicht  | face            | twarz                    |
| 504 | das Auge     | eye             | oko                      |
| 505 | das Ohr      | ear             | ucho                     |
| 506 | die Nase     | nose            | nos                      |
| 507 | der Mund     | mouth           | usta                     |
| 508 | der Zahn     | tooth           | ząb                      |
| 509 | die Zunge    | tongue          | język                    |
| 510 | das Haar     | hair            | włos                     |
| 511 | der Hals     | neck / throat   | szyja / gardło           |
| 512 | die Schulter | shoulder        | bark / ramię             |
| 513 | der Arm      | arm             | ramię / ręka             |
| 514 | die Hand     | hand            | dłoń / ręka              |
| 515 | der Finger   | finger          | palec u ręki             |
| 516 | die Brust    | chest / breast  | klatka piersiowa / pierś |
| 517 | der Rücken   | back            | plecy                    |
| 518 | der Bauch    | belly / abdomen | brzuch                   |
| 519 | das Bein     | leg             | noga                     |
| 520 | das Knie     | knee            | kolano                   |

***

**27. Explain the principle of least privilege. How would you apply it to a Spring Boot application deployed on Cloud Run?**

The principle of least privilege means granting users and applications only the minimum permissions required to perform
their tasks. This reduces the attack surface and limits the blast radius if an identity is compromised.

Foa a Spring Boot application deployed on Cloud Run, I would create a dedicated service account and assign it to the Cloud
Run service.

I would grant only the necessary IAM roles, scoped to specific resources whenever possible. For example, it the application
needs to publish messages to a Pub/Sub topic, I would grant `roles/pubsub.publisher` on that topic rather than at the
project level.

I would use Application Default Credentials (ADC) to authenticate to Google Cloud services without managing service account keys.

Additionally, I would use Spring Security to enforce application-level authorization, such as restricting access to specific
REST endpoints based on user roles.

This approach applies least privilege at both the cloud infrastructure and application levels.

| Feature     | Google Cloud IAM                               | Spring Security                                         |
|-------------|------------------------------------------------|---------------------------------------------------------|
| Controls    | Access to Google Cloud resources               | Access to application endpoints and business operations |
| Identity    | Service accounts, users, groups                | Application users and authenticated clients             |
| Permissions | `pubsub.topics.publish`, `storage.objects.get` | `ROLE_ADMIN`, `ROLE_USER`, application authorities      |
| Enforcement | Google Clous services                          | Spring Security filters and method security             |
| Example     | Can this service publish to Pub/Sub?           | Can this user cancel an order?                          |

> Dedicated service account + minimum permissions + narrowest resource scope.

## TOP 521–540

| Nr  | Niemiecki      | Angielski         | Polski          |
|-----|----------------|-------------------|-----------------|
| 521 | der Fuß        | foot              | stopa           |
| 522 | die Haut       | skin              | skóra           |
| 523 | das Herz       | heart             | serce           |
| 524 | das Blut       | blood             | krew            |
| 525 | der Knochen    | bone              | kość            |
| 526 | die Gesundheit | health            | zdrowie         |
| 527 | die Krankheit  | illness / disease | choroba         |
| 528 | der Schmerz    | pain              | ból             |
| 529 | das Fieber     | fever             | gorączka        |
| 530 | der Husten     | cough             | kaszel          |
| 531 | der Schnupfen  | runny nose        | katar           |
| 532 | die Erkältung  | cold              | przeziębienie   |
| 533 | die Grippe     | flu               | grypa           |
| 534 | die Allergie   | allergy           | alergia         |
| 535 | die Verletzung | injury            | uraz / kontuzja |
| 536 | die Wunde      | wound             | rana            |
| 537 | der Unfall     | accident          | wypadek         |
| 538 | der Arzt       | doctor            | lekarz          |
| 539 | die Ärztin     | female doctor     | lekarka         |
| 540 | der Zahnarzt   | dentist           | dentysta        |

***

**28. What is a Google Cloud service account, and how does it differ from a user account?**

A Google Cloud service account is a non-human identity used by applications, services, and automated workloads to authenticate
to Google Cloud APIs and resources.

Unlike a user account, which represents a human identity, a service account represents a workload such as a Cloud Run
service, a GKE application, or an automated CI/CD pipeline.

A service account is not a permission itself. Permissions are granted to it through IAM roles and policies.

For example, a Spring Boot application running on Cloud Run can use a dedicated service account with the
`roles/pubsub.publisher` role to publish messages to a specific topic.

The application can authenticate using Application Default Credentials and short-lived credentials provided by the runtime,
without storing service account keys.

Using separate service accounts for different applications supports the principle of least privilege and reduces the blast
radius if one workload is compromised.

| Feature        | Service Account                                  | User Account                          |
|----------------|--------------------------------------------------|---------------------------------------|
| Represents     | Application or workload                          | Human user                            |
| Typical usage  | Cloud Run, GKE, automation                       | Developer, administrator              |
| Identity       | `orders-service@project.iam.gserviceaccount.com` | `developer@example.com`               |
| Authentication | Workload credentials, short-lived tokens         | Interactive sign-in, user credentials |
| Authorization  | IAM roles and permissions                        | IAM roles and permissions             |
| Lifecycle      | Managed for a workload                           | Managed for a person                  |

> User account identities as a human; service account identifies a workload.

## TOP 541–560

| Nr  | Niemiecki        | Angielski                  | Polski                                |
|-----|------------------|----------------------------|---------------------------------------|
| 541 | der Patient      | patient                    | pacjent                               |
| 542 | das Krankenhaus  | hospital                   | szpital                               |
| 543 | die Apotheke     | pharmacy                   | apteka                                |
| 544 | die Arztpraxis   | doctor's office            | gabinet lekarski                      |
| 545 | das Medikament   | medication                 | lek                                   |
| 546 | die Tablette     | tablet / pill              | tabletka                              |
| 547 | das Rezept       | prescription / recipe      | recepta / przepis                     |
| 548 | die Untersuchung | examination                | badanie                               |
| 549 | die Behandlung   | treatment                  | leczenie                              |
| 550 | die Operation    | surgery / operation        | operacja                              |
| 551 | wehtun           | to hurt                    | boleć                                 |
| 552 | husten           | to cough                   | kaszleć                               |
| 553 | niesen           | to sneeze                  | kichać                                |
| 554 | atmen            | to breathe                 | oddychać                              |
| 555 | bluten           | to bleed                   | krwawić                               |
| 556 | schwitzen        | to sweat                   | pocić się                             |
| 557 | frieren          | to feel cold / to freeze   | marznąć / zamarzać                    |
| 558 | sich verletzen   | to injure oneself          | zranić się / doznać urazu             |
| 559 | sich erkälten    | to catch a cold            | przeziębić się                        |
| 560 | sich erholen     | to recover / to recuperate | dochodzić do siebie / regenerować się |

***

**29. What are the differences between basic, predefined, and custom IAM roles? When would you create a custom role?**

Google Cloud IAM provides three categories of roles: basic, predefined, and custom.

Basic roles, such as Owner, Editor, and Viewer, provide broad permissions across Google Cloud services. They are generally
not recommended for application service accounts because they may violate the principle of least privilege.

Predefined roles are managed by Google and provide permissions for specific services or responsibilities. For example,
`roles/pubsub.publisher` allows publishing messages to Pub/Sub topics, while `roles/storage.objectViewer` provides read
access to Cloud Storage objects.

Custom roles are user-defined collections of supported IAM permissions. I would create a custom role when existing predefined
roles grant more permissions than required and a more granular permission set is necessary.

Whenever possible, I would prefer predefined roles scoped to specific resources because they are easier to maintain and
follow Google's recommended access patterns. Custom roles should be used when there is a clear security or business
requirement for additional granularity.

| Role type  | Examples                                               | Characteristics                                                         |
|------------|--------------------------------------------------------|-------------------------------------------------------------------------|
| Basic      | `roles/owner`, `roles/editor`, `roles/viewer`          | Broad permissions across many Google Cloud services                     |
| Predefined | `roles/pubsub.publisher`, `roles/storage.objectViewer` | Google-managed roles designed for specific services or responsibilities |
| Custom     | `projects/my-project/roles/customPublisher`            | User-defined collections of supported IAM permissions                   |

> Basic = broad, predefined = service-specific, custom = tailored permissions.

## TOP 561–580

| Nr  | Niemiecki       | Angielski                    | Polski                    |
|-----|-----------------|------------------------------|---------------------------|
| 561 | untersuchen     | to examine                   | badać                     |
| 562 | behandeln       | to treat                     | leczyć / traktować        |
| 563 | heilen          | to heal / to cure            | goić się / leczyć         |
| 564 | messen          | to measure                   | mierzyć                   |
| 565 | wiegen          | to weigh                     | ważyć                     |
| 566 | schlucken       | to swallow                   | połykać                   |
| 567 | einschlafen     | to fall asleep               | zasypiać                  |
| 568 | aufwachen       | to wake up                   | budzić się                |
| 569 | sich entspannen | to relax                     | relaksować się            |
| 570 | hungrig         | hungry                       | głodny                    |
| 571 | durstig         | thirsty                      | spragniony                |
| 572 | fit             | fit / in shape               | sprawny / w dobrej formie |
| 573 | verletzt        | injured                      | ranny / kontuzjowany      |
| 574 | erschöpft       | exhausted                    | wyczerpany                |
| 575 | schwindelig     | dizzy                        | mający zawroty głowy      |
| 576 | der Sport       | sport                        | sport                     |
| 577 | das Training    | training / workout           | trening                   |
| 578 | die Bewegung    | movement / physical activity | ruch / aktywność fizyczna |
| 579 | die Übung       | exercise                     | ćwiczenie                 |
| 580 | der Muskel      | muscle                       | mięsień                   |

***

**30. How does Application Default Credentials (ADC) work in a Java application running locally and on Cloud Run?**

Application Default Credentials (ADC) is a credential discovery mechanism used by Google Cloud client libraries to automatically
authenticate applications without explicitly configuring credentials in the application code.

ADC searches for credentials in a defined order: first the GOOGLE_APPLICATION_CREDENTIALS environment variable, then the
local ADC credentials file, and finally credentials provided by the Google Cloud metadata server.

During local development, developers typically run `gcloud auth application-default login` to generate local credentials associated
with their Google account. Alternatively, they can use service account impersonation.

On Cloud Run, ADC obtains short-lived credentials for the service account attached to the service through the metadata
server. This eliminates the need to store service account keys in the application.

The same Java application code can therefore run locally and in production without changing its authentication logic.
IAM roles assigned to the active identity determine which Google Cloud resources the application can access.

> Same application code, different credentials sources: local ADS or metadata server.

## TOP 581–600

| Nr  | Niemiecki         | Angielski                         | Polski                              |
|-----|-------------------|-----------------------------------|-------------------------------------|
| 581 | die Kraft         | strength / force                  | siła                                |
| 582 | die Ausdauer      | endurance / stamina               | wytrzymałość                        |
| 583 | das Gewicht       | weight                            | waga / ciężar                       |
| 584 | das Fitnessstudio | gym                               | siłownia / klub fitness             |
| 585 | das Schwimmbad    | swimming pool                     | basen                               |
| 586 | der Fußball       | football / soccer                 | piłka nożna                         |
| 587 | der Basketball    | basketball                        | koszykówka                          |
| 588 | das Tennis        | tennis                            | tenis                               |
| 589 | die Mannschaft    | team                              | drużyna                             |
| 590 | das Spiel         | game / match                      | gra / mecz                          |
| 591 | der Wettbewerb    | competition / contest             | zawody / konkurs                    |
| 592 | der Sieg          | victory                           | zwycięstwo                          |
| 593 | die Niederlage    | defeat                            | porażka                             |
| 594 | trainieren        | to train / to work out            | trenować                            |
| 595 | schwimmen         | to swim                           | pływać                              |
| 596 | springen          | to jump                           | skakać                              |
| 597 | tanzen            | to dance                          | tańczyć                             |
| 598 | wandern           | to hike                           | wędrować                            |
| 599 | joggen            | to jog                            | biegać rekreacyjnie                 |
| 600 | sich bewegen      | to move / to be physically active | ruszać się / być aktywnym fizycznie |

***


## Field 2.2 — Workload Identity & Service Authentication.

**31. How can a Spring Boot application deployed on Cloud Run authenticate to Pub/Sub without storing service account keys?**

A Spring Boot application running on Cloud Run can authenticate to Pub/Sub using Application Default Credentials (ADC) without
storing service account keys.

First, I would create a dedicated service account and attach it to the Cloud Run service. Then I would grant the service
account the `roles/pubsub.publisher` IAM role on the specific topic it needs to access, following the principle of least
privilege.

When the application uses the Google Cloud Pub/Sub Java library, ADC automatically obtains short-lived access tokens for
the attached service account through the Cloud Run metadata server.

The client library uses these credentials to authenticate API requests, while Google Cloud IAM verifies whether the service
account has permission to publish messages.

This approach avoids long-lived service account keys and provides secure, automatically managed authentication.

> Attached service account + ADC + Pub/Sub Publisher role.

## TOP 601–620

| Nr  | Niemiecki  | Angielski    | Polski            |
|-----|------------|--------------|-------------------|
| 601 | die Natur  | nature       | przyroda / natura |
| 602 | die Welt   | world        | świat             |
| 603 | die Erde   | earth / soil | ziemia            |
| 604 | der Himmel | sky / heaven | niebo             |
| 605 | die Sonne  | sun          | słońce            |
| 606 | der Mond   | moon         | księżyc           |
| 607 | der Stern  | star         | gwiazda           |
| 608 | der Berg   | mountain     | góra              |
| 609 | das Tal    | valley       | dolina            |
| 610 | der Wald   | forest       | las               |
| 611 | die Wiese  | meadow       | łąka              |
| 612 | das Feld   | field        | pole              |
| 613 | der Fluss  | river        | rzeka             |
| 614 | der See    | lake         | jezioro           |
| 615 | das Meer   | sea          | morze             |
| 616 | der Ozean  | ocean        | ocean             |
| 617 | der Strand | beach        | plaża             |
| 618 | die Insel  | island       | wyspa             |
| 619 | die Küste  | coast        | wybrzeże          |
| 620 | der Hügel  | hill         | wzgórze           |

***

**32. What is Workload Identity Federation, and what security problems does it solve?**

Workload Identity Federation is a Google Cloud authentication mechanism that allows external workloads to access Google
Cloud resources using identities from trusted external identity providers, without storing long-lived service account keys.

It supports scenarios such as GitHub Actions, AWS, Azure, and workloads running outside Google Cloud.

The external workload obtains credentials from its identity provider and exchanges them through Google Cloud Security Token
Service for short-lived federated credentials. The workload can then access supported Google Cloud resources directly or
impersonate a Google Cloud service account, depending on the configuration.

The main security benefit is eliminating long-lived service account keys, which reduces the risk of credentials leakage
and removed the need for manual key distribution and rotation.

Workload Identity Federation can also be combined with IAM roles adn attribute-based conditions to restrict access to
specific workloads, repositories, or environments.

For example, GitHub Actions can use OIDC-based Workload Identity Federation to deploy a Sping Boot application to Cloud Run
without storing a Google Cloud service account JSON key in GitHub secrets.

| Security Problem                  | How WIF helps                                              |
|-----------------------------------|------------------------------------------------------------|
| Long-lived service account keys   | Uses short-lived credentials instead                       |
| Credential leakage                | Avoids disrupting private Google Cloud keys                |
| Manual key rotation               | Removes the need to rotate downloaded service account keys |
| Identity management across clouds | Reuses trusted external identities                         |
| Excessive access                  | Supports IAM conditions and restricted identity mappings   |

> Exchange external identity for short-lived Google Cloud credentials instead of storing keys.

## TOP 621–640

| Nr  | Niemiecki      | Angielski       | Polski          |
|-----|----------------|-----------------|-----------------|
| 621 | der Stein      | stone           | kamień          |
| 622 | der Sand       | sand            | piasek          |
| 623 | die Luft       | air             | powietrze       |
| 624 | das Feuer      | fire            | ogień           |
| 625 | die Landschaft | landscape       | krajobraz       |
| 626 | das Wetter     | weather         | pogoda          |
| 627 | die Temperatur | temperature     | temperatura     |
| 628 | der Regen      | rain            | deszcz          |
| 629 | der Schnee     | snow            | śnieg           |
| 630 | der Wind       | wind            | wiatr           |
| 631 | die Wolke      | cloud           | chmura          |
| 632 | der Nebel      | fog             | mgła            |
| 633 | das Gewitter   | thunderstorm    | burza           |
| 634 | der Blitz      | lightning       | błyskawica      |
| 635 | der Donner     | thunder         | grzmot          |
| 636 | der Sturm      | storm           | wichura / burza |
| 637 | das Eis        | ice / ice cream | lód / lody      |
| 638 | der Frost      | frost           | mróz            |
| 639 | die Hitze      | heat            | upał / gorąco   |
| 640 | die Kälte      | cold            | zimno / chłód   |

***

**33. How would you securely authenticate communication between two private Cloud Run services?**

To Securely authenticate communication between two private Cloud Run services, I would use Google Cloud IAM and OIDC ID tokens.

First, I would assign a dedicated service account to the calling Cloud Run service and grant it the `roles/run.invoker`
role on the target service.

When making an HTTP request, the calling application obtains a Google-signed ID token through the Cloud Run metadata server,
setting the target service URL as the token audience.

The application sends the ID token in the `Authorization: Bearer` header over HTTPS. Cloud Run validates the token and checks
whether the calling service account has permission to invoke the target service.

This approach provides service-to-service authentication without storing service account keys or managing mTLS certificates
manually. I would also configure ingress restrictions where network-level access controls are required.

> OIDC ID token + target audience + Cloud Run Invoker role.

## TOP 641–660

| Nr  | Niemiecki      | Angielski     | Polski            |
|-----|----------------|---------------|-------------------|
| 641 | die Jahreszeit | season        | pora roku         |
| 642 | der Frühling   | spring        | wiosna            |
| 643 | der Sommer     | summer        | lato              |
| 644 | der Herbst     | autumn / fall | jesień            |
| 645 | der Winter     | winter        | zima              |
| 646 | sonnig         | sunny         | słoneczny         |
| 647 | bewölkt        | cloudy        | pochmurny         |
| 648 | windig         | windy         | wietrzny          |
| 649 | regnen         | to rain       | padać (o deszczu) |
| 650 | schneien       | to snow       | padać (o śniegu)  |
| 651 | das Tier       | animal        | zwierzę           |
| 652 | der Hund       | dog           | pies              |
| 653 | die Katze      | cat           | kot               |
| 654 | der Vogel      | bird          | ptak              |
| 655 | das Pferd      | horse         | koń               |
| 656 | die Kuh        | cow           | krowa             |
| 657 | das Schwein    | pig           | świnia            |
| 658 | das Schaf      | sheep         | owca              |
| 659 | die Ziege      | goat          | koza              |
| 660 | das Huhn       | chicken / hen | kura              |

***

**34. What is the difference between IAM-based authentication and application-level authorization?**

IAM-based authentication and authorization control access to Google Cloud resources, while application-level authorization
controls what an authenticated caller can do inside an application.

For example, when one private Cloud Run service calls another, the caller sends a Google-signed OIDC ID token. Cloud Run
authenticates the caller and uses IAM to verify that its service account has the `roles/run.invoker` role on the target Service.

However, this permission only allows the caller to invoke the service. It does not determine which business operations the
caller is allowed to perform.

Application-level authorization is typically implemented using Spring Security, JWT scopes, roles, or business-specific
access-control rules. For example, a user might be allowed to view payments but not issue refunds.

Both layers are important: IAM protects access to cloud resources and service boundaries, while application-level authorization
enforces fine-grained business permissions.

> IAM controls service access; Spring Security controls business operations.

## TOP 661–680

| Nr  | Niemiecki         | Angielski     | Polski        |
|-----|-------------------|---------------|---------------|
| 661 | die Ente          | duck          | kaczka        |
| 662 | das Kaninchen     | rabbit        | królik        |
| 663 | die Maus          | mouse         | mysz          |
| 664 | der Bär           | bear          | niedźwiedź    |
| 665 | der Wolf          | wolf          | wilk          |
| 666 | der Fuchs         | fox           | lis           |
| 667 | der Löwe          | lion          | lew           |
| 668 | der Elefant       | elephant      | słoń          |
| 669 | der Affe          | monkey / ape  | małpa         |
| 670 | die Schlange      | snake / queue | wąż / kolejka |
| 671 | der Frosch        | frog          | żaba          |
| 672 | die Biene         | bee           | pszczoła      |
| 673 | der Schmetterling | butterfly     | motyl         |
| 674 | die Spinne        | spider        | pająk         |
| 675 | das Insekt        | insect        | owad          |
| 676 | die Pflanze       | plant         | roślina       |
| 677 | der Baum          | tree          | drzewo        |
| 678 | die Blume         | flower        | kwiat         |
| 679 | das Gras          | grass         | trawa         |
| 680 | das Blatt         | leaf / sheet  | liść / kartka |

***

**35. A Java application running on GKE needs to access BigQuery. How would you configure workload identity
and permissions securely?**

I would use Workload Identity Federation for GKE to allow the Java application to authenticate to BigQuery without storing
service account keys.

First, I would enable Workload Identity Federation for GKE and create a dedicated Kubernetes ServiceAccount for the application.
I would configure the Pod to run using that ServiceAccount.

Next, I would grant the workload identity only the required BigQuery IAM permissions. For a read-only application that executes
queries, I would typically grant `roles/bigquery.dataViewer` on the specific dataset and `roles/bigquery.jobUser` on the
project where query jobs are created.

The Java application would use the BigQuery client library with Application Default Credentials. The GKE metadata server
would provide credentials for the workload identity automatically.

Where supported, I would use direct federated principal access. Alternatively, I could configure the Kubernetes ServiceAccount
to impersonate a dedicated Google Cloud IAM service account.

This approach avoids long-lived credentials, isolates permissions between workloads, and follows the principle of least privilege.

> Kubernetes service account + Workload Identity Federation for GKE + scoped BigQuery roles + ADC.

## TOP 681–700

| Nr  | Niemiecki    | Angielski                   | Polski           |
|-----|--------------|-----------------------------|------------------|
| 681 | der Ast      | branch                      | gałąź            |
| 682 | die Wurzel   | root                        | korzeń           |
| 683 | der Samen    | seed                        | nasiono          |
| 684 | der Pilz     | mushroom / fungus           | grzyb            |
| 685 | die Rose     | rose                        | róża             |
| 686 | die Umwelt   | environment                 | środowisko       |
| 687 | das Klima    | climate                     | klimat           |
| 688 | die Energie  | energy                      | energia          |
| 689 | der Strom    | electricity / current       | prąd             |
| 690 | der Müll     | garbage / rubbish           | śmieci           |
| 691 | der Abfall   | waste                       | odpad            |
| 692 | das Plastik  | plastic                     | plastik          |
| 693 | das Papier   | paper                       | papier           |
| 694 | das Glas     | glass                       | szkło / szklanka |
| 695 | das Holz     | wood                        | drewno           |
| 696 | wachsen      | to grow                     | rosnąć           |
| 697 | blühen       | to bloom                    | kwitnąć          |
| 698 | pflanzen     | to plant                    | sadzić           |
| 699 | schützen     | to protect                  | chronić          |
| 700 | verschmutzen | to pollute / to contaminate | zanieczyszczać   |

***


## Field 2.3 — Secrets & Sensitive Configuration

**36. What is Secret Manager, and why is it preferable to storing credentials in environment variables or source code?**

Google Cloud Secret Manager is a managed service for securely storing and accessing sensitive information such as database
passwords, API keys, and certificates.

It provides encryption, IAM-based access control, secret versioning, rotation support, and audit logging.

Secret Manager is preferable to storing credentials directly in source code or plaintext deployment configuration because
it reduces the risk of accidental exposure and allows access to be centrally controlled and audited.

For example, a Spring Boot application running on Cloud Run can use its dedicated service account and Application Default
Credentials to retrieve a secret. I would grant the `roles/secretmanager.secretAccessor` role only on the specific secret
the application needs.

Secret Manager also supports integration with Cloud Run through environment variables or mounted files, so applications do
not need to embed sensitive values in container images or source code.

> Centralized secrets, IAM, encryption, versioning and auditing.

## TOP 701–720

| Nr  | Niemiecki      | Angielski             | Polski                |
|-----|----------------|-----------------------|-----------------------|
| 701 | der Computer   | computer              | komputer              |
| 702 | der Laptop     | laptop                | laptop                |
| 703 | das Handy      | mobile phone          | telefon komórkowy     |
| 704 | das Smartphone | smartphone            | smartfon              |
| 705 | der Bildschirm | screen / monitor      | ekran / monitor       |
| 706 | die Tastatur   | keyboard              | klawiatura            |
| 707 | der Drucker    | printer               | drukarka              |
| 708 | das Gerät      | device                | urządzenie            |
| 709 | das Kabel      | cable                 | kabel                 |
| 710 | der Akku       | rechargeable battery  | akumulator / bateria  |
| 711 | die Batterie   | battery               | bateria               |
| 712 | die Steckdose  | power outlet / socket | gniazdko elektryczne  |
| 713 | das Ladegerät  | charger               | ładowarka             |
| 714 | die Kamera     | camera                | aparat / kamera       |
| 715 | das Foto       | photo                 | zdjęcie               |
| 716 | das Video      | video                 | film / nagranie wideo |
| 717 | die Datei      | file                  | plik                  |
| 718 | der Ordner     | folder / binder       | folder / segregator   |
| 719 | das Programm   | program               | program               |
| 720 | die Software   | software              | oprogramowanie        |

***

**37. How would you integrate Secret Manager with a Spring Boot application?**

I would integrate Google Secret Manager with Spring Boot using Spring Cloud GCP Secret Manager, the Secret Manager Java
client library, or Cloud Run's native secret injection.

For a typical Spring Boot application, I would use the Spring Cloud GCP Secret Manager starter and reference secrets in
`application.yml` using the `sm://` syntax. This allows secrets to be injected into Spring components without hardcoding
sensitive values.

The application would authenticate using Application Default Credentials. On Cloud Run, ADC uses the service account attached
to the service, so no service account JSON keys are required.

I would grant the service account the `roles/secretmanager.secretAccessor` role on only the secrets it needs.

Alternatively, Cloud Run can expose Secret Manager secrets as environment variables or mounted files.

I would also consider secret rotation: secrets resolved at application startup may require a restart or refresh, while
programmatic retrieval can support dynamic updates.

| Approach                        | How it works                                              | Best suited for                                      |
|---------------------------------|-----------------------------------------------------------|------------------------------------------------------|
| Spring Cloud GCP Secret Manager | Integrates secrets into Spring's configuration system     | Database passwords, API keys, application properties |
| Secret Manager Java client      | Retrieves secrets programmatically using Google's API     | Dynamic retrieval, custom caching, rotation handling |
| Cloud Run secret injection      | Exposes secrets as environment variables or mounted files | Simple configuration with minimal Java changes       |

> Spring Cloud GCP Secret Manager + `sm://` + ADC + Secret Accessor role.

## TOP 721–740

| Nr  | Niemiecki       | Angielski                | Polski                     |
|-----|-----------------|--------------------------|----------------------------|
| 721 | die Hardware    | hardware                 | sprzęt komputerowy         |
| 722 | die Anwendung   | application / use        | aplikacja / zastosowanie   |
| 723 | das System      | system                   | system                     |
| 724 | die Daten       | data                     | dane                       |
| 725 | die Technik     | technology / technique   | technika / technologia     |
| 726 | das Internet    | internet                 | internet                   |
| 727 | die Webseite    | web page                 | strona internetowa         |
| 728 | das Netzwerk    | network                  | sieć                       |
| 729 | die Verbindung  | connection               | połączenie                 |
| 730 | das WLAN        | Wi-Fi / wireless network | Wi-Fi / sieć bezprzewodowa |
| 731 | das Passwort    | password                 | hasło                      |
| 732 | der Benutzer    | user                     | użytkownik                 |
| 733 | das Konto       | account                  | konto                      |
| 734 | die Einstellung | setting / attitude       | ustawienie / nastawienie   |
| 735 | die Nachricht   | message / news           | wiadomość                  |
| 736 | die E-Mail      | email                    | e-mail                     |
| 737 | der Anhang      | attachment / appendix    | załącznik / aneks          |
| 738 | der Link        | link                     | odnośnik / link            |
| 739 | speichern       | to save / to store       | zapisywać / przechowywać   |
| 740 | löschen         | to delete / to erase     | usuwać / kasować           |

***

**38. What are the differences between accessing secrets through environment variables and mounted volumes in Cloud Run?**

In Cloud Run, Secret Manager secrets can be exposed either as environment variables or as mounted files.

When using environment variables, Cloud Run retrieves the secret when a container instance starts and makes its value
available through the process environment. This is convenient for Spring Boot configuration properties, but running instances
do not automatically receive updated secret values after rotation.

When using mounted volumes, Cloud Run exposes the secret as a file in the container filesystem. The application reads the file
when needed. If the volume references the `latest` secret version, subsequent file reads can retrieve an updated version
without restarting the instance.

Mounted volumes are particularly useful for certificates, private keys, and frequently rotated secrets, while environment
variables are simpler for relatively static configuration.

Both methods use Secret Manager and should be protected with least-privilege IAM permissions, typically
`roles/secretmanager.secretAccessor` on the specific secret.

| Feature                       | Environment variable                             | Mounted Volume                                    |
|-------------------------------|--------------------------------------------------|---------------------------------------------------|
| Access method                 | `System.getenv()`                                | Read a file                                       |
| Secret retrieval              | At instance startup                              | When the file is read                             |
| Secret rotation               | Existing instances retain their value            | Can retrieve updated versions on subsequent reads |
| Recommended version reference | Pin a specific version                           | `latest` can support rotation                     |
| Startup behavior              | Instance startup fails if secret retrieval fails | Instance may start, but file reads can fail       |
| Typical use case              | API keys, static configuration                   | Certificates, files, rotating secrets             |

> Environment variables resolve at startup; mounted secrets can refresh when reread.

## TOP 741–760

| Nr  | Niemiecki        | Angielski                  | Polski                                |
|-----|------------------|----------------------------|---------------------------------------|
| 741 | herunterladen    | to download                | pobierać                              |
| 742 | hochladen        | to upload                  | przesyłać na serwer                   |
| 743 | installieren     | to install                 | instalować                            |
| 744 | aktualisieren    | to update                  | aktualizować                          |
| 745 | kopieren         | to copy                    | kopiować                              |
| 746 | einfügen         | to insert / to paste       | wstawiać / wklejać                    |
| 747 | klicken          | to click                   | klikać                                |
| 748 | sich anmelden    | to log in / to register    | logować się / rejestrować się         |
| 749 | sich abmelden    | to log out / to deregister | wylogowywać się / wyrejestrowywać się |
| 750 | verbinden        | to connect                 | łączyć                                |
| 751 | die Schule       | school                     | szkoła                                |
| 752 | die Universität  | university                 | uniwersytet                           |
| 753 | der Kindergarten | kindergarten               | przedszkole                           |
| 754 | der Lehrer       | teacher                    | nauczyciel                            |
| 755 | die Lehrerin     | female teacher             | nauczycielka                          |
| 756 | der Schüler      | pupil / school student     | uczeń                                 |
| 757 | der Student      | university student         | student                               |
| 758 | der Unterricht   | lesson / instruction       | lekcja / zajęcia                      |
| 759 | die Klasse       | class                      | klasa                                 |
| 760 | der Kurs         | course                     | kurs                                  |

***

**39. How would you implement secret rotation without disrupting application availability?**

To rotate secrets without disturbing application availability, I would use a staged rotation strategy with overlapping credentials.

First, I would create a new credentials in the target system and store it as a new version in Google Cloud Secret Manager,
while keeping the old credentials valid.

Next, I would update the application to use the new secret. For a Spring Boot application on Cloud Run, I could either implement
dynamic secret refresh or deploy a new Cloud Run revision configured with the new secret version.

For a revision-based approach, I would verify the health of the new revision and gradually shifty traffic to it, monitoring
authentication failures, error rates, and latency.

Once all instances and dependent credentials are using the new credentials, I would revoke the old credentials.

The key is to avoid revoking the old credentials before the new one is fully deployed and validated. I would also ensure that
components, such as database connection pools or HTTP clients reload their credentials correctly.

> Create new credentials -> refresh consumers -> validate -> revoke old credentials.

## TOP 761–780

| Nr  | Niemiecki        | Angielski                       | Polski                   |
|-----|------------------|---------------------------------|--------------------------|
| 761 | das Fach         | subject / field                 | przedmiot / dziedzina    |
| 762 | die Prüfung      | exam / examination              | egzamin                  |
| 763 | die Note         | grade / mark                    | ocena                    |
| 764 | das Zeugnis      | school report / certificate     | świadectwo               |
| 765 | die Ausbildung   | vocational training / education | kształcenie zawodowe     |
| 766 | das Studium      | university studies              | studia                   |
| 767 | die Bildung      | education                       | edukacja / wykształcenie |
| 768 | das Wissen       | knowledge                       | wiedza                   |
| 769 | die Wissenschaft | science                         | nauka                    |
| 770 | die Forschung    | research                        | badania naukowe          |
| 771 | das Buch         | book                            | książka                  |
| 772 | das Heft         | notebook / exercise book        | zeszyt                   |
| 773 | der Stift        | pen / pencil                    | długopis / ołówek        |
| 774 | die Bibliothek   | library                         | biblioteka               |
| 775 | die Hausaufgabe  | homework assignment             | zadanie domowe           |
| 776 | die Sprache      | language                        | język                    |
| 777 | das Wort         | word                            | słowo                    |
| 778 | der Satz         | sentence                        | zdanie                   |
| 779 | der Text         | text                            | tekst                    |
| 780 | der Buchstabe    | letter                          | litera                   |

***

**40. Your application accidentally logs an authentication token. What immediate actions would you take, and how would
you prevent similar incidents?**

If an application accidentally logs an authentication token, I would immediately treat the token as compromised and revoke
or invalidate it where possible. Depending on the credential type, I might also need to rotate the underlying credential or
temporarily restrict the affected identity's permissions.

Next, I would fix the logging implementation to prevent further exposure and restrict access to the affected logs.

I would perform a security audit to determine who had access to the logs, whether the token was accessed or used, and
which resources might have been compromised.

I would also remediate the affected logs and any exported copies while preserving necessary incident evidence.

To prevent similar incidents, I would avoid logging sensitive information such as authentication tokens, passwords, and
authorization headers. Where request logging is necessary, I would use allowlist-based logging and centralized
sensitive-data masking.

Finally, I would implement automated security tests, least-privilege access to Cloud Logging, and monitoring for accidental
credential exposure.

> Revoke, contain, investigate, remediate and prevent recurrence.

## TOP 781–800

| Nr  | Niemiecki       | Angielski              | Polski                   |
|-----|-----------------|------------------------|--------------------------|
| 781 | die Zahl        | number                 | liczba                   |
| 782 | die Nummer      | number                 | numer                    |
| 783 | die Bedeutung   | meaning / significance | znaczenie                |
| 784 | die Übersetzung | translation            | tłumaczenie              |
| 785 | die Aussprache  | pronunciation          | wymowa                   |
| 786 | die Grammatik   | grammar                | gramatyka                |
| 787 | das Wörterbuch  | dictionary             | słownik                  |
| 788 | das Gespräch    | conversation           | rozmowa                  |
| 789 | die Information | information            | informacja               |
| 790 | die Antwort     | answer                 | odpowiedź                |
| 791 | das Beispiel    | example                | przykład                 |
| 792 | übersetzen      | to translate           | tłumaczyć                |
| 793 | wiederholen     | to repeat              | powtarzać                |
| 794 | üben            | to practice            | ćwiczyć                  |
| 795 | studieren       | to study at university | studiować                |
| 796 | unterrichten    | to teach               | nauczać                  |
| 797 | bestehen        | to pass / to exist     | zdawać egzamin / istnieć |
| 798 | buchstabieren   | to spell               | literować                |
| 799 | beschreiben     | to describe            | opisywać                 |
| 800 | diskutieren     | to discuss             | dyskutować               |

***

| Question                      | Key takeaways                                                  |
|-------------------------------|----------------------------------------------------------------|
| Q36 - Secret Manager          | Centralized, encrypted, IAM-controlled secret storage          |
| Q37 - Spring Boot integration | Spring Cloud GCP, ADC, native secret injection                 |
| Q38 - Secret injection        | Environment variables ar startup; mounted volumes at read time |
| Q39 - Secret rotation         | Overlapping credentials, dynamic refresh, revision rollout     |
| Q40 - Credential leakage      | Revoke first, contain, investigate, remediate, prevent         |

***


## Field 2.4 — Networking & API Security.

**41. What is the difference between public and private Cloud Run services?**

A public Cloud Run service allows unauthenticated requests, whereas a private Cloud Run service requires callers to be
authenticates and authorized through IAM.

Cloud Run provides two independent security mechanisms: ingress configuration and IAM-based access control.

Ingress configuration determines where requests can originate from, while IAM determines which identities are authorized to
invoke the service.

A private Cloud Run service can still be reachable from the public internet if its ingress is configured to allow all traffic.
However, callers must provide a valid identity token and have the necessary invocation permissions, typically through the
`roles/run.invoker` role.

For internal microservices, I would combine restricted ingress with IAM-based authentication and dedicated service accounts
to achieve defense in depth.

> Ingress controls network reachability; IAM controls invocation permissions.

## TOP 801–820

| Nr  | Niemiecki     | Angielski                   | Polski                          |
|-----|---------------|-----------------------------|---------------------------------|
| 801 | erreichen     | to reach / to achieve       | osiągać / docierać              |
| 802 | erwarten      | to expect                   | oczekiwać / spodziewać się      |
| 803 | erlauben      | to allow / to permit        | pozwalać / zezwalać             |
| 804 | verbieten     | to forbid / to prohibit     | zabraniać                       |
| 805 | empfehlen     | to recommend                | polecać / rekomendować          |
| 806 | anbieten      | to offer                    | oferować                        |
| 807 | ablehnen      | to reject / to decline      | odrzucać / odmawiać             |
| 808 | akzeptieren   | to accept                   | akceptować                      |
| 809 | zustimmen     | to agree                    | zgadzać się                     |
| 810 | widersprechen | to disagree / to contradict | nie zgadzać się / zaprzeczać    |
| 811 | versprechen   | to promise                  | obiecywać                       |
| 812 | vermeiden     | to avoid                    | unikać                          |
| 813 | verhindern    | to prevent                  | zapobiegać / uniemożliwiać      |
| 814 | unterstützen  | to support                  | wspierać                        |
| 815 | entwickeln    | to develop                  | rozwijać / opracowywać          |
| 816 | entstehen     | to arise / to emerge        | powstawać                       |
| 817 | entdecken     | to discover                 | odkrywać                        |
| 818 | erkennen      | to recognize / to realize   | rozpoznawać / uświadamiać sobie |
| 819 | vergleichen   | to compare                  | porównywać                      |
| 820 | unterscheiden | to distinguish              | rozróżniać                      |

***

**42. How would you restrict access to a Cloud Run API so that only authorized internal services can invoke it?**

I would restrict access to the Cloud Run API using a combination of internal ingress configuration and IAM-based authentication
and authorization.

First, I would configure the Cloud Run service with internal ingress and require authenticated invocation.

Next, I would assign dedicated service accounts to the calling service and grant the `roles/run.invoker` role only to
authorized service accounts at the target service level, following the principle of least privilege.

I would also configure appropriate VPC routing to ensure that requests from the calling services are recognized as internal traffic.

The calling services would obtain Google-signed OIDC ID tokens using their service account identities and include them in
the HTTP Authorization header.

This approach provides defense in depth by ensuring that only authenticated, authorized services originating from permitted
internal network sources can invoke the API.

| Requirement                      | Google Cloud mechanism  |
|----------------------------------|-------------------------|
| Restrict where request originate | Internal ingress        |
| Restrict who can invoke the API  | IAM                     |
| Identify the calling workload    | Service account         |
| Authorize invocation             | `roles/run.invoker`     |
| Authenticate HTTP requests       | OIDC ID token           |
| Enable internal communication    | Appropriate VPC routing |

> Internal ingress + correct VPC routing + Invoker role + OIDC ID token.

## TOP 821–840

| Nr  | Niemiecki          | Angielski                         | Polski                             |
|-----|--------------------|-----------------------------------|------------------------------------|
| 821 | beweisen           | to prove                          | udowadniać                         |
| 822 | bestätigen         | to confirm                        | potwierdzać                        |
| 823 | behaupten          | to claim / to assert              | twierdzić / utrzymywać             |
| 824 | vermuten           | to assume / to suspect            | przypuszczać / podejrzewać         |
| 825 | bezweifeln         | to doubt                          | wątpić w coś                       |
| 826 | sich entscheiden   | to make a decision                | decydować się                      |
| 827 | sich interessieren | to be interested                  | interesować się                    |
| 828 | sich beschäftigen  | to occupy oneself / to deal with  | zajmować się                       |
| 829 | sich kümmern       | to take care of                   | troszczyć się / zajmować się       |
| 830 | sich bemühen       | to make an effort                 | starać się                         |
| 831 | sich konzentrieren | to concentrate                    | koncentrować się                   |
| 832 | sich gewöhnen      | to get used to                    | przyzwyczajać się                  |
| 833 | sich vorstellen    | to imagine / to introduce oneself | wyobrażać sobie / przedstawiać się |
| 834 | sich entschuldigen | to apologize                      | przepraszać                        |
| 835 | sich beschweren    | to complain                       | skarżyć się                        |
| 836 | sich unterhalten   | to have a conversation            | rozmawiać                          |
| 837 | sich verhalten     | to behave                         | zachowywać się                     |
| 838 | sich beeilen       | to hurry                          | spieszyć się                       |
| 839 | sich verspäten     | to be late                        | spóźniać się                       |
| 840 | sich wundern über  | to be surprised at                | dziwić się czemuś                  |

***

**43. What is the difference between ingress controls, egress controls, and IAM authorization in Cloud Run?**

Ingress controls, egress controls, and IAM authorization address different aspects of Cloud Run security.

Ingress controls determine where incoming requests can originate from, such as the public internet, internal networks,
or an external Application Load Balancer.

Egress controls determine how outbound traffic from a Cloud Run service is routed. Using Direct VPC egress or Serverless
VPC Access, I can route traffic through a VPC and apply network security policies to restrict access to specific destinations.

IAM authorization determines which authenticated identities are permitted to perform specific operations. For example, the
`roles/run.invoker` role allows an authorized identity to invoke a Cloud Run service.

These mechanisms complement each other and can be combined to provide defense in depth.

| Mechanism         | Question it answers                         |
|-------------------|---------------------------------------------|
| Ingress           | Where can incoming requests originate from? |
| Egress            | How and where can outgoing traffic travel?  |
| Authentication    | Who is making the request?                  |
| IAM authorization | What is that identity allowed to do?        |

> Ingress = incoming traffic; egress = outgoing traffic; IAM = permissions.

## TOP 841–860

| Nr  | Niemiecki     | Angielski               | Polski                     |
|-----|---------------|-------------------------|----------------------------|
| 841 | teilnehmen    | to participate          | uczestniczyć               |
| 842 | stattfinden   | to take place           | odbywać się                |
| 843 | fortsetzen    | to continue             | kontynuować                |
| 844 | abschließen   | to complete / to lock   | kończyć / zamykać na klucz |
| 845 | fehlen        | to be missing / to lack | brakować                   |
| 846 | gehören       | to belong               | należeć                    |
| 847 | enthalten     | to contain              | zawierać                   |
| 848 | bedeuten      | to mean                 | oznaczać                   |
| 849 | funktionieren | to function / to work   | funkcjonować / działać     |
| 850 | abhängen      | to depend               | zależeć                    |
| 851 | obwohl        | although / even though  | chociaż / mimo że          |
| 852 | während       | while / during          | podczas gdy / podczas      |
| 853 | bevor         | before                  | zanim                      |
| 854 | nachdem       | after                   | po tym jak                 |
| 855 | sobald        | as soon as              | jak tylko                  |
| 856 | solange       | as long as              | dopóki / tak długo jak     |
| 857 | falls         | if / in case            | jeśli / w przypadku gdy    |
| 858 | damit         | so that / with it       | żeby / aby / tym           |
| 859 | dass          | that                    | że                         |
| 860 | ob            | whether / if            | czy                        |

***

**44. How would you securely connect a Cloud Run application to a private database through a VPC?**

To securely connect a Cloud Run application to a private Cloud SQL database, I would configure the database with a private
IP address and establish VPC connectivity using Direct VPC egress or Serverless VPC Access.

I would assign a dedicated service account to the Cloud Run application and grant it the `roles/cloudsql.client` role
when using Cloud SQL Auth Proxy or the Cloud SQL Java Connector.

For a Spring Boot application, I would prefer the Cloud SQL Java Connector because it provides encrypted connections
and IAM-based connection authorization without requiring a separate proxy process.

For database authentication, I would use credentials stored in Secret Manager or automatic IAM database authentication.

Finally, I would apply appropriate network security controls, least-privilege database permissions, and connection pooling.

This approach allows the application to communicate securely with the database without exposing it to the public internet.

| Feature                                        | VPC egress        | Cloud SQL Auth Proxy  | Java Connector  |
|------------------------------------------------|-------------------|-----------------------|-----------------|
| Provides private network connectivity          | Yes               | No                    | No              |
| Provides encrypted database connections        | No, not by itself | Yes                   | Yes             |
| IAM-based connection authorization             | No                | Yes                   | Yes             |
| Requires a separate process                    | No                | Typically yes         | No              |
| Supports automatic IAM database authentication | No                | Yes                   | Yes             |

> "IAM permissions do not establish network connectivity, and network connectivity does not grant IAM permissions.
Cloud SQL Auth Proxy is not a VPN or a VPC connector."

> Private IP + Direct VPC egress + database authentication; connector does not create network connectivity.

## TOP 861–880

| Nr  | Niemiecki        | Angielski                   | Polski                        |
|-----|------------------|-----------------------------|-------------------------------|
| 861 | sondern          | but rather                  | lecz / tylko                  |
| 862 | denn             | because / for               | ponieważ / bowiem             |
| 863 | außerdem         | furthermore / besides       | ponadto / poza tym            |
| 864 | jedoch           | however                     | jednak                        |
| 865 | allerdings       | however / admittedly        | jednak / wprawdzie            |
| 866 | deswegen         | therefore / for that reason | dlatego / z tego powodu       |
| 867 | dadurch          | thereby / as a result       | przez to / dzięki temu        |
| 868 | sonst            | otherwise / else            | w przeciwnym razie / poza tym |
| 869 | entweder         | either                      | albo                          |
| 870 | weder            | neither                     | ani                           |
| 871 | sowohl           | both                        | zarówno                       |
| 872 | ebenso           | likewise / equally          | tak samo / również            |
| 873 | immerhin         | at least / after all        | przynajmniej / mimo wszystko  |
| 874 | wahrscheinlich   | probably                    | prawdopodobnie                |
| 875 | tatsächlich      | actually / in fact          | rzeczywiście / faktycznie     |
| 876 | die Möglichkeit  | possibility / opportunity   | możliwość                     |
| 877 | die Entscheidung | decision                    | decyzja                       |
| 878 | der Grund        | reason / basis              | powód / podstawa              |
| 879 | die Ursache      | cause                       | przyczyna                     |
| 880 | die Folge        | consequence / sequence      | skutek / następstwo           |

***

**45. What are the roles of HTTPS, OAuth 2.0, OpenID Connect, and JWT in securing cloud-native applications?**

HTTPS, OAuth 2.0, OpenID Connect, and JWT address different aspects of cloud-native application security.

HTTPS provides secure communication through TLS, ensuring confidentiality, integrity, and server authentication.

OAuth 2.0 is a delegated authorization framework that allows clients to access protected resources using access
tokens without sharing the resource owner's credentials.

OpenID Connect is an authentication layer built on top of OAuth 2.0. It allows applications to verify the identity of an
authenticated subject using ID tokens.

JWT is a standardized token format used to represent claims such as identity, issuer, audience, expiration, and optionally
authorization information. Applications must validate the token's signature and relevant claims before trusting it.

In Google Cloud, I would typically use OAuth 2.0 access tokens to access Google Cloud APIs and Google-signed OIDC ID tokens
for authenticated service-to-service communication with Cloud Run.

| Feature               | Access token                           | ID token                                     |
|-----------------------|----------------------------------------|----------------------------------------------|
| Primary purpose       | Access protected resources             | Assert an authenticated identity             |
| Standard              | OAuth 2.0                              | OpenID Connect                               |
| Format                | JWT or opaque                          | JWT                                          |
| Google Cloud use case | Pub/Sub, BigQuery, Secret Manager APIs | Authenticated Cloud Run invocation           |
| Authorization         | Scopes and resource-specific policies  | Target service separately checks permissions |

> HTTPS = transport security, OAuth = authorization, OIDC = authentication, JWT = token format.

## TOP 881–900

| Nr  | Niemiecki           | Angielski               | Polski                      |
|-----|---------------------|-------------------------|-----------------------------|
| 881 | das Ergebnis        | result                  | wynik / rezultat            |
| 882 | der Unterschied     | difference              | różnica                     |
| 883 | der Vorteil         | advantage / benefit     | zaleta / korzyść            |
| 884 | der Nachteil        | disadvantage / drawback | wada / minus                |
| 885 | die Veränderung     | change                  | zmiana                      |
| 886 | die Entwicklung     | development             | rozwój                      |
| 887 | der Fortschritt     | progress                | postęp                      |
| 888 | die Zukunft         | future                  | przyszłość                  |
| 889 | die Vergangenheit   | past                    | przeszłość                  |
| 890 | die Gegenwart       | present                 | teraźniejszość              |
| 891 | die Verantwortung   | responsibility          | odpowiedzialność            |
| 892 | die Freiheit        | freedom                 | wolność                     |
| 893 | die Sicherheit      | safety / security       | bezpieczeństwo              |
| 894 | die Wahrheit        | truth                   | prawda                      |
| 895 | die Lüge            | lie                     | kłamstwo                    |
| 896 | die Beziehung       | relationship / relation | relacja / związek           |
| 897 | die Gesellschaft    | society / company       | społeczeństwo / towarzystwo |
| 898 | die Situation       | situation               | sytuacja                    |
| 899 | die Bedingung       | condition               | warunek                     |
| 900 | die Herausforderung | challenge               | wyzwanie                    |

***

| Question                            | Key takeaway                                                                          |
|-------------------------------------|---------------------------------------------------------------------------------------|
| Q41 -Public vs private Cloud Run    | Network accessibility and authenticated invocation are independent                    |
| Q42 - Internal API security         | Internal ingress + IAM + ID token                                                     |
| Q43 - Network controls              | Ingress, egress and IAM serve different purposes                                      | 
| Q44 - Private database connectivity | VPC connectivity + secure connector + database authentication                         |
| Q45 - Security protocols            | HTTPS protects transport, OAuth authorizes, OIDC authenticates, JWT represents claims |

***


## Field 2.5 — Follow-up Challenges.

**46. A Cloud Run service has the Editor role at the project level but only needs to publish Pub/Sub messages.
How would you improve its security configuration?**

The Editor role is a basic IAM role that grants excessively broad permissions and violates the principle of least privilege
in this scenario.

I would create a dedicated service account for the Cloud Run service and grant it the predefined `roles/pubsub.publisher`
role at the specific Pub/Sub topic level rather than at the project level.

I would configure Cloud Run to use this service account and rely on Application Default Credentials for authentication,
without using service account JSON keys.

After validating that the application can successfully publish messages, I would remove the unnecessary Editor role, taking
into account any other workloads that might depend on the original service account.

This approach reduces the attack surface and limits the potential blast radius if the application is compromised.

| Role                      | Scope of permissions                    | Suitable?  |
|---------------------------|-----------------------------------------|------------|
| `roles/editor`            | Broad resource modification permissions | No         |
| `roles/pubsub.admin`      | Full Pub/Sub administration             | No         |
| `roles/pubsub.editor`     | Broad Pub/Sub modification permissions  | No         |
| `roles/pubsub.subscriber` | Consume messages                        | No         |
| `roles/pubsub.publisher`  | Publish messages                        | Yes        |

| Dimension      | Question                                            |
|----------------|-----------------------------------------------------|
| Role selection | What operations can the identity perform?           |
| Resource scope | On which resources can it perform those operations? |

> Replace Editor with topic-scoped Pub/Sub Publisher on a dedicated service account.

## TOP 901–920

| Nr  | Niemiecki       | Angielski                           | Polski                       |
|-----|-----------------|-------------------------------------|------------------------------|
| 901 | benötigen       | to require / to need                | potrzebować / wymagać        |
| 902 | schaffen        | to manage / to create               | dawać radę / tworzyć         |
| 903 | versuchen       | to try / to attempt                 | próbować / usiłować          |
| 904 | anbieten        | to offer                            | oferować                     |
| 905 | auswählen       | to select / to choose               | wybierać / selekcjonować     |
| 906 | anwenden        | to apply / to use                   | stosować                     |
| 907 | durchführen     | to carry out / to conduct           | przeprowadzać / realizować   |
| 908 | umsetzen        | to implement / to put into practice | wdrażać / realizować         |
| 909 | ermöglichen     | to enable / to make possible        | umożliwiać                   |
| 910 | gewährleisten   | to ensure / to guarantee            | zapewniać / gwarantować      |
| 911 | berücksichtigen | to consider / to take into account  | uwzględniać / brać pod uwagę |
| 912 | beurteilen      | to assess / to judge                | oceniać / osądzać            |
| 913 | bewerten        | to evaluate / to rate               | oceniać / wartościować       |
| 914 | beeinflussen    | to influence                        | wpływać na                   |
| 915 | überzeugen      | to convince / to persuade           | przekonywać                  |
| 916 | lösen           | to solve / to loosen                | rozwiązywać / poluzowywać    |
| 917 | ersetzen        | to replace                          | zastępować                   |
| 918 | ergänzen        | to supplement / to complete         | uzupełniać                   |
| 919 | reduzieren      | to reduce                           | redukować / zmniejszać       |
| 920 | erhöhen         | to increase / to raise              | zwiększać / podwyższać       |

***

**47. A developer downloads a service account JSON key to connect a local Java application to BigQuery.
What risks does this introduce, and what alternatives would you recommend?**

Downloading a service account JSON key introduces security risks because it contains a long-lived private key that could
be accidentally exposed through source code repositories, logs, backups, or insecure local storage.

If the key is compromised, an attacker could authenticate as the service account and access resources according to its
IAM permissions.

For local Java development, I would recommend using Application Default Credentials with the developer's Google account
or service account impersonation.

Service account impersonation allows the developer to obtain short-lived access tokens without downloading or managing
private keys.

I would also apply the principle of least privilege by granting only the necessary BigQuery permissions at the appropriate
resource scope.

For production workloads, I would use attached service accounts or Workload Identity Federation.

Although Secret Manager can securely store credentials, I would prefer eliminating service account keys entirely rather than
managing them in a secret store.

> "Whenever a certification question proposes storing, distributing, or rotating service account JSON keys,
first consider whether you can eliminate those keys entirely."

> Avoid long-lived keys; use local ADC or service account impersonation.

## TOP 921–940

| Nr  | Niemiecki      | Angielski                   | Polski                         |
|-----|----------------|-----------------------------|--------------------------------|
| 921 | sinken         | to decrease / to sink       | spadać / tonąć                 |
| 922 | steigen        | to rise / to climb          | wzrastać / wspinać się         |
| 923 | sich ergeben   | to result / to arise        | wynikać / pojawiać się         |
| 924 | beitragen      | to contribute               | przyczyniać się / wnosić wkład |
| 925 | verfügen       | to have at one's disposal   | dysponować                     |
| 926 | zuverlässig    | reliable                    | niezawodny / godny zaufania    |
| 927 | verantwortlich | responsible                 | odpowiedzialny                 |
| 928 | selbstständig  | independent / self-employed | samodzielny / samozatrudniony  |
| 929 | unabhängig     | independent                 | niezależny                     |
| 930 | abhängig       | dependent                   | zależny                        |
| 931 | erfolgreich    | successful                  | odnoszący sukcesy              |
| 932 | erfahren       | experienced                 | doświadczony                   |
| 933 | geeignet       | suitable                    | odpowiedni / nadający się      |
| 934 | verfügbar      | available                   | dostępny                       |
| 935 | erforderlich   | required / necessary        | wymagany / niezbędny           |
| 936 | ausreichend    | sufficient                  | wystarczający                  |
| 937 | wesentlich     | essential / substantial     | istotny / zasadniczy           |
| 938 | entscheidend   | crucial / decisive          | kluczowy / decydujący          |
| 939 | sinnvoll       | meaningful / sensible       | sensowny / rozsądny            |
| 940 | deutlich       | clear / distinct            | wyraźny / jednoznaczny         |

***

**48. Two Cloud Run services communicate through HTTP. The receiving service must reject requests from unauthorized callers.
Design a secure service-to-service authentication mechanism.**

I would implement secure service-to-service authentication using dedicated service accounts, IAM authorization, Google-signed
OIDC ID tokens, and HTTPS.

First, I would configure the receiving Cloud Run service to require authenticated invocation.

Next, I would grant the calling service's dedicated service account the `roles/run.invoker` role on the receiving service,
following the principle of least privilege.

The calling application would obtain a short-lived OIDC ID token using its service account identity, with the receiving
service URL as the token audience.

It would include the token in the Authorization header of each HTTPS request.

Cloud Run would validate the token and verify the caller's IAM permissions before forwarding the request to the application.

This approach provides encrypted communication, keyless authentication, and identity-based authorization without requiring
custom mTLS infrastructure of long-lived service account keys.

> Service account -> Workload identity.

> OIDC ID token -> Authentication.

> `roles/run.invoker` -> Authorization.

> HTTPS -> Transport security.

> Internal ingress (optional) -> Network isolation.

> Remember: for standard Cloud Run service-to-service authentication, think OIDC + IAM + HTTPS first, not mTLS.

> HTTPS + Google-signed ID token + correct audience + Invoker role.

## TOP 941–960

| Nr  | Niemiecki       | Angielski                    | Polski                    |
|-----|-----------------|------------------------------|---------------------------|
| 941 | ausführlich     | detailed / comprehensive     | szczegółowy / obszerny    |
| 942 | vollständig     | complete                     | kompletny / pełny         |
| 943 | teilweise       | partly / partially           | częściowo                 |
| 944 | gemeinsam       | joint / together             | wspólny / wspólnie        |
| 945 | persönlich      | personal / personally        | osobisty / osobiście      |
| 946 | öffentlich      | public / publicly            | publiczny / publicznie    |
| 947 | privat          | private                      | prywatny                  |
| 948 | freiwillig      | voluntary / voluntarily      | dobrowolny / dobrowolnie  |
| 949 | flexibel        | flexible                     | elastyczny                |
| 950 | bewusst         | conscious / deliberate       | świadomy / świadomie      |
| 951 | eigentlich      | actually / really            | właściwie / tak naprawdę  |
| 952 | jedenfalls      | in any case                  | w każdym razie            |
| 953 | grundsätzlich   | in principle / fundamentally | zasadniczo / co do zasady |
| 954 | normalerweise   | normally / usually           | zazwyczaj / normalnie     |
| 955 | beispielsweise  | for example                  | na przykład               |
| 956 | beziehungsweise | respectively / or rather     | odpowiednio / względnie   |
| 957 | insbesondere    | especially / in particular   | w szczególności           |
| 958 | mindestens      | at least                     | co najmniej               |
| 959 | höchstens       | at most                      | najwyżej / maksymalnie    |
| 960 | ungefähr        | approximately / about        | około / mniej więcej      |

***

**49. Your application must access a third-party API using a rotating API key. How would you manage the key throughout
development, testing, and production?**

I would use Google Cloud Secret Manager to securely store and manage third-party API keys.

I would maintain separate API keys and secrets for development, testing, and production to ensure environment isolation.

Each application would use a dedicated identity and receive the `roles/secretmanager.secretAccessor` role only on the
required secret.

I would use Application Default Credentials to access Secret Manager without introducing additional service account keys.

To automate rotation, I would configure a Secret Manager rotation schedule and use Pub/Sub notifications to trigger a
dedicated rotation service.

The rotation service would generate a new API key at the third-party provider, store it as a new secret version, and allow
the application to refresh its credentials.

After validating the new key and ensuring that all application instances have switched to it, I would revoke the previous key.

Finally, I would enable audit logging and monitor authentication failures to detect potential security or rotation issues.

| Responsibility               | Solution                                   |
|------------------------------|--------------------------------------------|
| Secure storage               | Secret Manager                             |
| Authentication               | ADC                                        |
| Access control               | IAM                                        |
| Environment isolation        | Separate secrets and identities            |
| Credential history           | Secret versioning                          |
| Rotation trigger             | Rotation schedule + Pub/Sub                |
| Actual credential rotation   | Custom rotation service                    |
| Availability during rotation | Credential overlap and application refresh |
| Security monitoring          | Audit logs                                 |

> Secret storage is only one part of secret management. A complete solution must address the entire credential lifecycle:
creation, storage, access, rotation, validation, revocation, and auditing.

> Separate environments, identities and secrets; automate rotation and consumer refresh.

## TOP 961–980

| Nr  | Niemiecki         | Angielski                  | Polski                           |
|-----|-------------------|----------------------------|----------------------------------|
| 961 | insgesamt         | overall / in total         | ogółem / łącznie                 |
| 962 | hauptsächlich     | mainly / primarily         | głównie / przede wszystkim       |
| 963 | lediglich         | merely / only              | jedynie / wyłącznie              |
| 964 | unbedingt         | absolutely / without fail  | koniecznie / bezwzględnie        |
| 965 | offenbar          | apparently / evidently     | najwyraźniej / widocznie         |
| 966 | vermutlich        | presumably / probably      | przypuszczalnie                  |
| 967 | inzwischen        | meanwhile / by now         | w międzyczasie / tymczasem       |
| 968 | mittlerweile      | by now / meanwhile         | do tej pory / w międzyczasie     |
| 969 | bisher            | so far / until now         | dotychczas / do tej pory         |
| 970 | künftig           | in the future / henceforth | w przyszłości / odtąd            |
| 971 | kürzlich          | recently                   | niedawno                         |
| 972 | regelmäßig        | regularly                  | regularnie                       |
| 973 | gelegentlich      | occasionally               | sporadycznie / od czasu do czasu |
| 974 | plötzlich         | suddenly                   | nagle                            |
| 975 | schließlich       | finally / after all        | w końcu / ostatecznie / przecież |
| 976 | die Voraussetzung | prerequisite / requirement | warunek wstępny                  |
| 977 | die Anforderung   | requirement / demand       | wymaganie                        |
| 978 | die Fähigkeit     | ability / skill            | umiejętność / zdolność           |
| 979 | die Kenntnis      | knowledge / familiarity    | znajomość / wiedza               |
| 980 | die Maßnahme      | measure / action           | środek / działanie               |

***

**50. A Spring Boot application deployed on GKE receives 403 Permission Denied errors when accessing Cloud Storage.
Describe your troubleshooting process.**

A 403 Permission Denied error typically indicates an authorization failure or another security policy restrictions.

I would first inspect the application logs to identify the failed Cloud Storage operation, the required permission, and the
target resource.

Next, I would verify which Kubernetes ServiceAccount the application is using and ensure that Workload Identity Federation
for GKE is configured correctly.

I would check whether the application uses Application Default Credentials and whether the actual workload identity has the
required IAM permissions on the target Cloud Storage bucket.

For example, if the application only needs to read objects, I would grant the `roles/storage.objectViewer` role at the bucket
level.

I would use Cloud Audit Logs and IAM Policy Troubleshooter to identify the actual caller and the reason for the authorization
failure.

If the IAM configuration is correct, I would investigate additional restrictions such as IAM deny policies and VPC Service
Controls.

Finally, I would apply the minimum required configuration change and verify that the application can successfully access
Cloud Storage without introducing excessive permissions.

**Essential cheat sheet**

| Scenario                                     | Preferred solution                                              |
|----------------------------------------------|-----------------------------------------------------------------|
| Local Java authentication                    | ADC with user credentials                                       |
| Local testing as a service account           | Service account impersonation                                   |
| External CI/CD authentication                | Workload Identity Federation                                    |
| GKE accessing Google Cloud APIs              | Workload Identity Federation for GKE                            |
| Cloud Run accessing Google Cloud APIs        | Attached service account + ADC                                  |
| Cloud Run invoking another Cloud Run service | OIDC ID token + `roles/run.invoker`                             |
| Publishing Pub/Sub messages                  | `roles/pubsub.publisher`                                        |
| Reading Cloud Storage objects                | `roles/storage.objectViewer`                                    |
| Reading secrets                              | `roles/secretmanager.secretAccessor`                            |
| Private Cloud SQL connectivity               | Direct VPC egress + private IP + secure database authentication |
| Third-part API credentials                   | Secret Manager + automated rotation                             |
| Static outbound public IP                    | VPC egress + Cloud NAT                                          |
| IAM troubleshooting                          | Actual principal + permission + resource + audit logs           |

> Identify actual principal -> verify Workload Identity -> check IAM permissions -> inspect audit logs.

## TOP 981–1000

| Nr   | Niemiecki               | Angielski                   | Polski                        |
|------|-------------------------|-----------------------------|-------------------------------|
| 981  | der Zweck               | purpose                     | cel / przeznaczenie           |
| 982  | der Bedarf              | need / demand               | zapotrzebowanie / potrzeba    |
| 983  | der Aufwand             | effort / expenditure        | nakład pracy / nakład środków |
| 984  | der Nutzen              | benefit / utility           | korzyść / pożytek             |
| 985  | der Wert                | value                       | wartość                       |
| 986  | die Qualität            | quality                     | jakość                        |
| 987  | die Leistung            | performance / achievement   | wydajność / osiągnięcie       |
| 988  | die Verbesserung        | improvement                 | poprawa / ulepszenie          |
| 989  | die Unterstützung       | support / assistance        | wsparcie / pomoc              |
| 990  | die Zusammenarbeit      | cooperation / collaboration | współpraca                    |
| 991  | die Vereinbarung        | agreement / arrangement     | porozumienie / ustalenie      |
| 992  | die Zustimmung          | consent / approval          | zgoda / akceptacja            |
| 993  | der Vorschlag           | suggestion / proposal       | propozycja / sugestia         |
| 994  | die Empfehlung          | recommendation              | rekomendacja / zalecenie      |
| 995  | die Gelegenheit         | opportunity / occasion      | okazja / sposobność           |
| 996  | das Verhalten           | behavior                    | zachowanie                    |
| 997  | der Einfluss            | influence                   | wpływ                         |
| 998  | das Risiko              | risk                        | ryzyko                        |
| 999  | die Chance              | chance / opportunity        | szansa                        |
| 1000 | die Zukunftsperspektive | future prospects            | perspektywa na przyszłość     |

***


# Week 3 — Databases, Storage & Data Consistency.

Focus: Cloud SQL, Firestore, Spanner, Bigtable, Cloud Storage, transactions, and database connectivity.

## Field 3.1 — Database Selection.

**51. What are the main differences between Cloud SQL, Firestore, Spanner, Bigtable, and BigQuery?**

Cloud SQL is a fully managed relational database service supporting MySQL, PostrgreSQL, and SQL Server.
It is suitable for traditional transactional applications requiring SQL queries and ACID transactions.

Firestore is a serverless NoSQL document database that provides automatic scaling, strong consistency, and real-time
synchronization. It is commonly used for mobile and web applications.

Spanner is a horizontally scalable, distributed database that provides ACID transactions and external consistency across
distributed infrastructure. It is suitable for large-scale, mission-critical transactional systems.

Bigtable is a distributed NoSQL wide-column database optimized for high-throughput, low-latency access to massive datasets,
such as IoT telemetry and time-series data.

BugQuery is a serverless analytical data warehouse designed for large-scale SQL analytics, reporting, and business intelligence.

The database selection should depend on the application's data model, access patterns, scalability requirements, consistency
guarantees, and cost.

**Key exam cheat sheet.**

| Keyword in exam question                                      | Think of  |
|---------------------------------------------------------------|-----------|
| PostgreSQL, MySQL, transactional RDBMS                        | Cloud SQL |
| Documents, collections, real-time synchronization             | Firestore |
| Global transactions, horizontal scaling, external consistency | Spanner   |
| Row keys, column families, telemetry, high throughput         | Bigtable  |
| Data warehouse, analytics, petabytes, OLAP                    | BigQuery  |

> Key exam takeaway: Database selection is driven by access patterns and application requirements, not simply by the
distinction between SQL and NoSQL.

## TOP 1001–1020

| Nr   | Niemiecki  | Angielski  | Polski         |
|------|------------|------------|----------------|
| 1001 | null       | zero       | zero           |
| 1002 | eins       | one        | jeden          |
| 1003 | zwei       | two        | dwa            |
| 1004 | drei       | three      | trzy           |
| 1005 | vier       | four       | cztery         |
| 1006 | fünf       | five       | pięć           |
| 1007 | sechs      | six        | sześć          |
| 1008 | sieben     | seven      | siedem         |
| 1009 | acht       | eight      | osiem          |
| 1010 | neun       | nine       | dziewięć       |
| 1011 | zehn       | ten        | dziesięć       |
| 1012 | elf        | eleven     | jedenaście     |
| 1013 | zwölf      | twelve     | dwanaście      |
| 1014 | dreizehn   | thirteen   | trzynaście     |
| 1015 | vierzehn   | fourteen   | czternaście    |
| 1016 | fünfzehn   | fifteen    | piętnaście     |
| 1017 | sechzehn   | sixteen    | szesnaście     |
| 1018 | siebzehn   | seventeen  | siedemnaście   |
| 1019 | achtzehn   | eighteen   | osiemnaście    |
| 1020 | neunzehn   | nineteen   | dziewiętnaście |

***


**52. You are building a transactional order-management system in Java. Which Google Cloud database would you choose, and why?**

I would choose Cloud SQL, preferably PostrgreSQL, because it is a fully managed relational database service that supports
ACID transactions, relational constraints, and complex SQL queries.

These capabilities are important for an order-management system, where operations such as order creation and inventory
updates must be performed consistently and atomically.

Cloud SQL also integrates well with Java technologies such as JDBC, Spring Data JPA, and Hibernate.

Based on the given requirements, there is no indication that the application requires global transactional consistency or massive
horizontal write scalability. Therefore, Spanner could introduce unnecessary cost and architectural complexity.

If these requirements changed in future, I would reconsider Spanner as an alternative.

> Key exam takeaway: Do not choose Spanner simply because an application requires ACID transactions. Both Cloud SQL and
Spanner support ACID. The primary differentiators are distributed architecture, horizontal scalability, availability
requirements, compatibility and cost.

## TOP 1021–1040

| Nr   | Niemiecki      | Angielski  | Polski       |
|------|----------------|------------|--------------|
| 1021 | zwanzig        | twenty     | dwadzieścia  |
| 1022 | dreißig        | thirty     | trzydzieści  |
| 1023 | fünfzig        | fifty      | pięćdziesiąt |
| 1024 | hundert        | hundred    | sto          |
| 1025 | tausend        | thousand   | tysiąc       |
| 1026 | der Montag     | Monday     | poniedziałek |
| 1027 | der Dienstag   | Tuesday    | wtorek       |
| 1028 | der Mittwoch   | Wednesday  | środa        |
| 1029 | der Donnerstag | Thursday   | czwartek     |
| 1030 | der Freitag    | Friday     | piątek       |
| 1031 | der Samstag    | Saturday   | sobota       |
| 1032 | der Sonntag    | Sunday     | niedziela    |
| 1033 | der Januar     | January    | styczeń      |
| 1034 | der Februar    | February   | luty         |
| 1035 | der März       | March      | marzec       |
| 1036 | der April      | April      | kwiecień     |
| 1037 | der Mai        | May        | maj          |
| 1038 | der Juni       | June       | czerwiec     |
| 1039 | der Juli       | July       | lipiec       |
| 1040 | der August     | August     | sierpień     |

***


**53. When would you choose Firestore instead of Cloud SQL?**

I would choose Firestore instead of Cloud SQL, when the application requires a flexible, document-oriented data model rather
than a traditional relational schema.

Firestore is particularly suitable for mobile and web applications that require real-time synchronization, offline support,
and automatic horizontal scaling.

Typical use case include user profiles, messaging applications, and product catalogs with varying attributes.

Unlike Cloud SQL, Firestore does not require managing database instances or connection pools, but it does not provide
native relational joins or foreign key constraints.

Firestore also supports ACID transactions and strong consistency, so the decision should be based on the data model, access
pattern, scalability requirements, and application features rather than the absence of transactional requirements.

> Key exam takeaway: NoSQL does not mean no ACID, no transactions, or eventual consistency. Firestore is a strongly consistent,
transactional NoSQL document database.

## TOP 1041–1060

| Nr   | Niemiecki       | Angielski             | Polski           |
|------|-----------------|-----------------------|------------------|
| 1041 | der September   | September             | wrzesień         |
| 1042 | der Oktober     | October               | październik      |
| 1043 | der November    | November              | listopad         |
| 1044 | der Dezember    | December              | grudzień         |
| 1045 | die Woche       | week                  | tydzień          |
| 1046 | der Monat       | month                 | miesiąc          |
| 1047 | das Jahr        | year                  | rok              |
| 1048 | das Wochenende  | weekend               | weekend          |
| 1049 | der Feiertag    | public holiday        | dzień świąteczny |
| 1050 | der Kalender    | calendar              | kalendarz        |
| 1051 | die Sekunde     | second                | sekunda          |
| 1052 | die Minute      | minute                | minuta           |
| 1053 | die Stunde      | hour                  | godzina          |
| 1054 | die Uhr         | clock / watch         | zegar / zegarek  |
| 1055 | der Morgen      | morning               | poranek          |
| 1056 | der Vormittag   | morning / before noon | przedpołudnie    |
| 1057 | der Mittag      | noon / midday         | południe         |
| 1058 | der Nachmittag  | afternoon             | popołudnie       |
| 1059 | der Abend       | evening               | wieczór          |
| 1060 | die Mitternacht | midnight              | północ           |

***


**54. What architectural requirements would justify choosing Spanner over Cloud SQL?**

I would choose Spanner over Cloud SQL when the application requires massive horizontal read and write scalability, distributed
ACID transactions, and strong consistency across geographically distributed infrastructure.

Spanner provides automatic data partitioning, synchronous replication, and external consistency, making it suitable for
large-scale, mission-critical transactional systems.

It is particularly beneficial when a traditional primary-based relational database becomes a scalability bottleneck or
when multi-region high availability is required.

However, if the application has conventional transactional requirements and moderate traffic, I would prefer Cloud SQL
because of its lower complexity, database engine compatibility, and potentially lower cost.

| Exam keyword                           | Think of  |
|----------------------------------------|-----------|
| Traditional relational transactions    | Cloud SQL |
| Horizontal write scalability           | Spanner   |
| External consistency                   | Spanner   |
| TrueTime                               | Spanner   |
| Distributed ACID transactions          | Spanner   |
| Automatic data partitioning            | Spanner   |
| Existing PostgreSQL compatibility      | Cloud SQL |
| Read replicas for read-heavy workloads | Cloud SQL |

> Key exam takeaways: Global distribution is sufficient but not necessary to justify Spanner. Massive horizontal transactional
scalability can justify choosing Spanner even for a single-region application.

## TOP 1061–1080

| Nr   | Niemiecki    | Angielski                         | Polski                   |
|------|--------------|-----------------------------------|--------------------------|
| 1061 | das Datum    | date                              | data                     |
| 1062 | der Moment   | moment                            | chwila / moment          |
| 1063 | die Dauer    | duration                          | czas trwania             |
| 1064 | täglich      | daily                             | codziennie               |
| 1065 | wöchentlich  | weekly                            | co tydzień               |
| 1066 | monatlich    | monthly                           | co miesiąc               |
| 1067 | jährlich     | annually / yearly                 | corocznie / co roku      |
| 1068 | pünktlich    | punctual / on time                | punktualny / punktualnie |
| 1069 | rechtzeitig  | in time / timely                  | w porę / na czas         |
| 1070 | vorgestern   | the day before yesterday          | przedwczoraj             |
| 1071 | übermorgen   | the day after tomorrow            | pojutrze                 |
| 1072 | morgens      | in the morning                    | rano / rankami           |
| 1073 | abends       | in the evening                    | wieczorem / wieczorami   |
| 1074 | unterwegs    | on the way / on the move          | w drodze                 |
| 1075 | gleichzeitig | simultaneously / at the same time | jednocześnie             |
| 1076 | weiß         | white                             | biały                    |
| 1077 | schwarz      | black                             | czarny                   |
| 1078 | rot          | red                               | czerwony                 |
| 1079 | blau         | blue                              | niebieski                |
| 1080 | grün         | green                             | zielony                  |

***


**55. Why is BigQuery generally not a replacement for a transactional relational database?**

BigQuery is a serverless data warehouse optimized for OLAP workloads rather than OLTP workloads.

It uses columnar storage and distributed query execution, making it efficient for scanning, aggregation, and analyzing
massive datasets.

Traditional relational databases such as Cloud SQL are optimized for frequent, low-latency reads and writes, individual
record updates, and highly concurrent transactional operations.

Although BigQuery supports DML operations and ACID transactions, its architecture is not optimized for typical transactional
application access patterns.

Therefore, I would use Cloud SQL or Spanner for transactional workloads and BigQuery for analytics, reporting, and data
warehousing.

> Key exam takeaway: Supporting SQL and ACID transactions does not automatically make a database suitable for OLTP.
Database selection must consider storage architecture, access pattern, latency, throughput, consistency and cost.

## TOP 1081–1100

| Nr   | Niemiecki  | Angielski                | Polski                 |
|------|------------|--------------------------|------------------------|
| 1081 | gelb       | yellow                   | żółty                  |
| 1082 | braun      | brown                    | brązowy                |
| 1083 | grau       | gray / grey              | szary                  |
| 1084 | orange     | orange                   | pomarańczowy           |
| 1085 | rosa       | pink                     | różowy                 |
| 1086 | lila       | purple                   | fioletowy              |
| 1087 | bunt       | colorful / multicolored  | kolorowy / wielobarwny |
| 1088 | mein       | my                       | mój                    |
| 1089 | dein       | your (informal singular) | twój                   |
| 1090 | unser      | our                      | nasz                   |
| 1091 | euer       | your (informal plural)   | wasz                   |
| 1092 | jemand     | someone / somebody       | ktoś                   |
| 1093 | niemand    | nobody / no one          | nikt                   |
| 1094 | etwas      | something                | coś                    |
| 1095 | nichts     | nothing                  | nic                    |
| 1096 | alles      | everything               | wszystko               |
| 1097 | jeder      | everyone / each          | każdy                  |
| 1098 | beide      | both                     | obaj / obie / oba      |
| 1099 | selbst     | oneself / even           | sam / nawet            |
| 1100 | allein     | alone                    | sam / samotnie         |

***


**56. How would you securely connect a Spring Boot application running on Cloud Run to Cloud SQL?**

I would securely connect a Spring Boot application running on Cloud Run to Cloud SQL using Cloud SQL Java Connector or
Cloud SQL Auth Proxy.

I would assign a dedicated service account to the Cloud Run application and grant it the `roles/cloudsql.client` IAM role.
The application would authenticate using Application Default Credentials without storing service account keys.

If private network connectivity is required, I would configure Cloud SQL with a private IP address and use Direct VPC egress
or Serverless VPC Access to establish connectivity.

For database authentication, I would prefer automatic IAM database authentication where appropriate, or securely store
database credentials in Secret Manager.

Finally, I would configure HikariCP connection pooling and control Cloud Run scaling to prevent database connection exhaustion.

**Key exam cheat sheet.**

| Exam requirement                        | Think of                     |
|-----------------------------------------|------------------------------|
| Secure Java-to-Cloud SQL connection     | Cloud SQL Java Connector     |
| Language-independent secure connection  | Cloud SQL Auth Proxy         |
| Cloud Run accessing private IP          | Direct VPC egress            |
| Alternative serverless VPC connectivity | Serverless VPC Access        |
| Keyless Google Cloud authentication     | Service account + ADC        |
| Cloud SQL connection authorization      | `roles/cloudsql.client`      |
| Passwordless database login             | IAM database authentication  |
| Database password storage               | Secret Manager               |
| Connection reuse                        | HikariCP                     |
| Connection exhaustion prevention        | Pool sizing + scaling limits |

> Key exam takeaway: The Cloud SQL Auth Proxy and Java Connector provide secure connectivity but do not establish a missing
network path to a private IP address. IAM authorization and network reachability must both be configured correctly.

## TOP 1101–1120

| Nr   | Niemiecki     | Angielski                   | Polski                       |
|------|---------------|-----------------------------|------------------------------|
| 1101 | anfangen      | to start / to begin         | zaczynać                     |
| 1102 | aufmachen     | to open                     | otwierać                     |
| 1103 | zumachen      | to close                    | zamykać                      |
| 1104 | anmachen      | to turn on                  | włączać                      |
| 1105 | ausmachen     | to turn off / to arrange    | wyłączać / ustalać           |
| 1106 | einschalten   | to switch on                | włączać                      |
| 1107 | ausschalten   | to switch off               | wyłączać                     |
| 1108 | mitkommen     | to come along               | iść / jechać z kimś          |
| 1109 | mitbringen    | to bring along              | przynosić ze sobą            |
| 1110 | mitnehmen     | to take along               | zabierać ze sobą             |
| 1111 | mitmachen     | to join in / to participate | przyłączać się / brać udział |
| 1112 | zurückkommen  | to come back                | wracać                       |
| 1113 | zurückgehen   | to go back                  | wracać / cofać się           |
| 1114 | zurückfahren  | to drive back               | wracać pojazdem              |
| 1115 | zurückgeben   | to give back / to return    | oddawać / zwracać            |
| 1116 | zurückbringen | to bring back               | przynosić z powrotem         |
| 1117 | zurückrufen   | to call back                | oddzwaniać                   |
| 1118 | weggehen      | to go away / to leave       | odchodzić / wychodzić        |
| 1119 | wegfahren     | to drive away / to leave    | odjeżdżać / wyjeżdżać        |
| 1120 | wegwerfen     | to throw away               | wyrzucać                     |

***


**57. How does HikariCP connection pooling work, and what challenges can it introduce in serverless applications?**

HikariCP maintains a bounded pool of reusable physical database connections. Instead of establishing a new connection
for every request, the application borrows an existing connection and returns it to the pool after completing the
database operation.

In serverless applications such as Cloud Run, each application instance maintains its own connection pool. As the application
scales horizontally, the total number of database connections can increase significantly and exceed the database's connection
capacity.

Rapid autoscaling can also introduce connection storms, cold-start latency, and database resource exhaustion.

To mitigate these problems, I would configure appropriate connection pool sizes, limit the maximum number of application
instances, keep transactions short, and monitor connection utilization.

If necessary, I would introduce an external connection pooler to manage database connection more efficiently.

> Key exam takeaway: Serverless compute scalability does not automatically translate into database scalability. Connection
pooling, application autoscaling and database capacity must be designed together.

## TOP 1121–1140

| Nr   | Niemiecki    | Angielski                           | Polski                  |
|------|--------------|-------------------------------------|-------------------------|
| 1121 | weglaufen    | to run away                         | uciekać                 |
| 1122 | wegnehmen    | to take away                        | zabierać / odbierać     |
| 1123 | losgehen     | to set off / to start               | wyruszać / zaczynać się |
| 1124 | losfahren    | to set off by vehicle               | ruszać pojazdem         |
| 1125 | loslassen    | to let go / to release              | puszczać / uwalniać     |
| 1126 | aufpassen    | to pay attention / to watch out     | uważać / pilnować       |
| 1127 | aufschreiben | to write down                       | zapisywać               |
| 1128 | aufheben     | to pick up / to keep                | podnosić / zachowywać   |
| 1129 | aufbauen     | to build up / to assemble           | budować / montować      |
| 1130 | abbauen      | to dismantle / to reduce            | demontować / redukować  |
| 1131 | aufstellen   | to set up / to put up               | ustawiać / stawiać      |
| 1132 | aufteilen    | to divide up                        | dzielić / rozdzielać    |
| 1133 | aufladen     | to charge / to load                 | ładować / naładowywać   |
| 1134 | aufgeben     | to give up / to hand in             | poddawać się / nadawać  |
| 1135 | aufnehmen    | to record / to take in              | nagrywać / przyjmować   |
| 1136 | auffallen    | to stand out / to attract attention | rzucać się w oczy       |
| 1137 | auffüllen    | to refill / to top up               | uzupełniać / napełniać  |
| 1138 | ausfüllen    | to fill in / to fill out            | wypełniać               |
| 1139 | auspacken    | to unpack                           | rozpakowywać            |
| 1140 | einpacken    | to pack / to wrap                   | pakować / zawijać       |

***


**58. A Cloud Run service scales from 5 to 100 instances, causing database connection exhaustion. How would you resolve
the problem?**

I would first investigate whether the connection exhaustion is caused by excessive connection pools, connection leaks,
long-running transactions, or insufficient database capacity.

Since each Cloud Run, instance maintains its own HikariCP connection pool, horizontal application scaling can significantly
increase the total number of database connections.

I would calculate the available database connection budget reduce the maximum connection pool size per instance, and
configure appropriate Cloud Run scaling and concurrency limit.

I would also optimize database queries, keep transactions short, and monitor connection utilization.

If necessary, I would introduce an external connection poller such as PgBouncer to reduce the number of physical database
connections.

If these measures were insufficient because of actual database resource limitations, I would vertically scale Cloud SQL
or evaluate Spanner for long-term horizontal transactional scaling.

> Key exam takeaway: Optimize connection management before scaling the database. In Google Cloud certificate questions,
prefer the least complex solution that satisfies the requirements without introducing unnecessary cost or architectural
changes.

## TOP 1141–1160

| Nr   | Niemiecki    | Angielski                   | Polski                      |
|------|--------------|-----------------------------|-----------------------------|
| 1141 | ausgeben     | to spend / to issue         | wydawać                     |
| 1142 | ausleihen    | to borrow / to lend         | pożyczać / wypożyczać       |
| 1143 | ausdrucken   | to print out                | drukować                    |
| 1144 | ausschneiden | to cut out                  | wycinać                     |
| 1145 | aussehen     | to look / to appear         | wyglądać                    |
| 1146 | ausgehen     | to go out / to run out      | wychodzić / kończyć się     |
| 1147 | ausfallen    | to be canceled / to fail    | nie odbyć się / ulec awarii |
| 1148 | ausreichen   | to be sufficient            | wystarczać                  |
| 1149 | aussprechen  | to pronounce / to express   | wymawiać / wypowiadać       |
| 1150 | ausprobieren | to try out / to test        | wypróbowywać / testować     |
| 1151 | einziehen    | to move in                  | wprowadzać się              |
| 1152 | ausziehen    | to move out / to take off   | wyprowadzać się / zdejmować |
| 1153 | einrichten   | to furnish / to set up      | urządzać / konfigurować     |
| 1154 | einstellen   | to adjust / to hire         | ustawiać / zatrudniać       |
| 1155 | einschätzen  | to assess / to estimate     | oceniać / szacować          |
| 1156 | eintragen    | to enter / to register      | wpisywać / rejestrować      |
| 1157 | einreichen   | to submit                   | składać / przedkładać       |
| 1158 | einführen    | to introduce / to import    | wprowadzać / importować     |
| 1159 | einhalten    | to comply with / to observe | przestrzegać / dotrzymywać  |
| 1160 | einnehmen    | to take / to occupy         | przyjmować / zajmować       |

***


**59. What are the differences between high availability, read replicas, and backups in Cloud SQL?**

High availability, read replicas, and backups address different architectural requirements in Cloud SQL.

High availability provides atomic fail-over between a primary and a standby instances located in different zones within the
same region. It uses synchronous storage replication to minimize downtime and prevent data loss during supported infrastructure
failures.

Read replicas use asynchronous replication to offload read operations from the primary database. They improve read scalability
but may introduce replication lag and do not increase write throughput.

Backups provide historical copies of database data that can be restored in case of accidental deletion, corruption, or other
data-loss scenarios. Point-in-time recovery allows the database to be recovered to a specific point in time.

These mechanisms complement each other rather than replace each other. A production system may require all three to achieve
its availability, scalability, and disaster recovery objectives.

**Key exam cheat sheet.**

| Exam requirement             | Think of                   |
|------------------------------|----------------------------|
| Automatic failover           | High availability          |
| Zonal failure                | Regional HA                |
| Read-heavy workload          | Read replicas              |
| Replication lag              | Asynchronous read replicas |
| Read-after-write consistency | Read from primary          |
| Accidental data deletion     | Backups and PITR           |
| Regional disaster recovery   | Cross-region DB strategy   |
| Maximum acceptable data loss | RPO                        |
| Maximum acceptable downtime  | RTO                        |

> Key exam takeaway: High availability protects service availability, read replicas improve read scalability, and backups
protect data recoverability. These are three complementary mechanisms addressing three different problems.

## TOP 1161–1180

| Nr   | Niemiecki  | Angielski                    | Polski                                   |
|------|------------|------------------------------|------------------------------------------|
| 1161 | einfallen  | to occur to someone          | przychodzić komuś do głowy               |
| 1162 | eingeben   | to enter / to input          | wprowadzać dane / wpisywać               |
| 1163 | einbauen   | to install / to build in     | montować / wbudowywać                    |
| 1164 | einteilen  | to divide / to allocate      | dzielić / przydzielać                    |
| 1165 | einsehen   | to realize / to inspect      | zdawać sobie sprawę / przeglądać         |
| 1166 | abgeben    | to hand in / to hand over    | oddawać / przekazywać                    |
| 1167 | absagen    | to cancel                    | odwoływać                                |
| 1168 | zusagen    | to accept / to promise       | przyjmować zaproszenie / obiecywać       |
| 1169 | abschicken | to send off / to dispatch    | wysyłać                                  |
| 1170 | abnehmen   | to lose weight / to decrease | chudnąć / zmniejszać się                 |
| 1171 | zunehmen   | to gain weight / to increase | przybierać na wadze / wzrastać           |
| 1172 | abwaschen  | to wash up                   | zmywać naczynia                          |
| 1173 | ablaufen   | to expire / to proceed       | wygasać / przebiegać                     |
| 1174 | abwarten   | to wait and see              | wyczekiwać / poczekać na rozwój wydarzeń |
| 1175 | abstellen  | to put down / to switch off  | odstawiać / wyłączać                     |
| 1176 | ansehen    | to look at / to watch        | oglądać / przyglądać się                 |
| 1177 | anhören    | to listen to                 | słuchać / wysłuchiwać                    |
| 1178 | ansprechen | to address / to approach     | zagadywać / poruszać temat               |
| 1179 | annehmen   | to accept / to assume        | przyjmować / zakładać                    |
| 1180 | angeben    | to state / to show off       | podawać / przechwalać się                |

***


**60. How would you handle database schema migrations during a zero-downtime deployment?**

I would use the Expand and Contract pattern to ensure backward compatibility between database schema versions during a
zero-downtime deployment.

First, I would introduce non-blocking schema changes, such as adding new columns to tables, without removing existing
schema elements.

Next, I would deploy a transactional application version, synchronize and migrate existing data, and gradually shift traffic
to the new Cloud Run revision.

Once all application instances use the new schema, data consistency has been validated, and the rollback window has passed,
I would remove obsolete schema elements.

I would manage schema migrations using Flyway or Liquibase and execute them through a dedicated migration job or CI/CD
pipeline.

Additionally, I would minimize database locking, perform large data migrations in batches, and monitor application and
database performance throughout the deployment.

> Key exam takeaway: During a zero-downtime deployment, maintain backward-compatible schemas rather than duplicate databases.
Expand first, migrate appropriate traffic and data second, and contract last.

## TOP 1181–1200

| Nr   | Niemiecki        | Angielski                     | Polski                           |
|------|------------------|-------------------------------|----------------------------------|
| 1181 | anziehen         | to put on / to attract        | zakładać / przyciągać            |
| 1182 | anhalten         | to stop / to continue         | zatrzymywać się / utrzymywać się |
| 1183 | anpassen         | to adapt / to adjust          | dostosowywać / dopasowywać       |
| 1184 | anschließen      | to connect                    | podłączać / przyłączać           |
| 1185 | anschauen        | to look at / to watch         | oglądać / patrzeć na             |
| 1186 | nachfragen       | to inquire / to ask again     | dopytywać                        |
| 1187 | nachdenken       | to think about / to reflect   | zastanawiać się / rozmyślać      |
| 1188 | nachschlagen     | to look up                    | sprawdzać w słowniku lub źródle  |
| 1189 | nachholen        | to catch up / to make up for  | nadrabiać                        |
| 1190 | nachprüfen       | to verify / to double-check   | weryfikować / sprawdzać ponownie |
| 1191 | vorlesen         | to read aloud                 | czytać na głos                   |
| 1192 | vorzeigen        | to show / to present          | okazywać / przedstawiać          |
| 1193 | vorhaben         | to intend / to plan           | zamierzać / mieć w planach       |
| 1194 | vorschlagen      | to suggest / to propose       | proponować / sugerować           |
| 1195 | vorkommen        | to occur / to happen          | występować / zdarzać się         |
| 1196 | weitergehen      | to go on / to continue        | iść dalej / trwać dalej          |
| 1197 | weitermachen     | to carry on / to continue     | kontynuować / robić dalej        |
| 1198 | weitergeben      | to pass on / to forward       | przekazywać dalej                |
| 1199 | zusammenarbeiten | to cooperate / to collaborate | współpracować                    |
| 1200 | zusammenfassen   | to summarize                  | podsumowywać / streszczać        |

***


## Field 3.3 — Firestore, Spanner & Data Modeling.

**61. What is the difference between document-oriented and relational data modeling?**

Relational data modeling organizes data into tables with predefined schemas, primary keys, foreign keys, and relationships.
It typically uses normalization to minimize data duplication and SQL joins to retrieve related information.

Document-oriented data modeling organizes data into self-contained documents with flexible schemas. Documents can contain
nested objects and arrays, and different documents within the same collection may have different fields.

Document-oriented databases often use de-normalization to optimize common application access patterns and reduce the need
for joins. However, this can introduce data duplication and additional consistency-management challenges.

Google Cloud SQL and Spanner are examples of relational databases, while Firestore is an example of a document-oriented
database. Bigtable belongs to a different NoSQL category called wide-column databases.

> Key exam takeaway: Relational data modeling is primarily organized around entities and relationships, while document-oriented
data modeling is primarily organized around application access patterns. Choose the database based on how the application
reads, writes and maintains data - not simply whether its schema is flexible.

## TOP 1201–1220

| Nr   | Niemiecki                       | Angielski                  | Polski                            |
|------|---------------------------------|----------------------------|-----------------------------------|
| 1201 | sich bedanken bei (+ Dat.)      | to thank someone           | dziękować komuś                   |
| 1202 | sich bedanken für (+ Akk.)      | to be thankful for         | dziękować za coś                  |
| 1203 | sich verabschieden von (+ Dat.) | to say goodbye to          | żegnać się z kimś                 |
| 1204 | sich vorstellen bei (+ Dat.)    | to introduce oneself to    | przedstawiać się komuś            |
| 1205 | sich bewerben um (+ Akk.)       | to apply for               | ubiegać się o coś                 |
| 1206 | sich bewerben bei (+ Dat.)      | to apply to a company      | aplikować do firmy                |
| 1207 | sich erkundigen nach (+ Dat.)   | to inquire about           | dowiadywać się o coś              |
| 1208 | sich informieren über (+ Akk.)  | to get information about   | zasięgać informacji o czymś       |
| 1209 | sich einigen auf (+ Akk.)       | to agree on                | uzgadniać coś                     |
| 1210 | sich einigen mit (+ Dat.)       | to reach an agreement with | porozumiewać się z kimś           |
| 1211 | sich streiten mit (+ Dat.)      | to argue with              | kłócić się z kimś                 |
| 1212 | sich streiten um (+ Akk.)       | to argue over              | kłócić się o coś                  |
| 1213 | sich verlieben in (+ Akk.)      | to fall in love with       | zakochiwać się w kimś             |
| 1214 | sich trennen von (+ Dat.)       | to separate from           | rozstawać się z kimś              |
| 1215 | sich treffen mit (+ Dat.)       | to meet with               | spotykać się z kimś               |
| 1216 | sich verabreden mit (+ Dat.)    | to arrange to meet with    | umawiać się z kimś                |
| 1217 | sich unterhalten über (+ Akk.)  | to talk about              | rozmawiać o czymś                 |
| 1218 | sich austauschen mit (+ Dat.)   | to exchange ideas with     | wymieniać się informacjami z kimś |
| 1219 | sich entschließen zu (+ Dat.)   | to resolve to              | decydować się na coś              |
| 1220 | sich entschuldigen für (+ Akk.) | to apologize for           | przepraszać za coś                |

***


**62. How do Firestore transactions and batched writes work, and when would you use each?**

Firestore transactions and batched writes both provide atomicity across multiple document write operations.

Transactions support read-modify-write operations and are used when write operations depend on the current database state.
Firestore provides serializable transaction isolation and can automatically retry transactions when concurrency conflicts occur.

Batched writes group multiple create, update, and delete operations into a single atomic commit without requiring
transactional reads.

I would use transactions for inventory management, balance transfer, or operations requiring validation of existing data.

I would use batched writes when all required modifications are already known and must succeed or fail together.

For large-scale data imports where atomicity across all documents is unnecessary, I would consider BulkWrite.

**Key exam cheat sheet.**

| Exam keyword                         | Think of                       |
|--------------------------------------|--------------------------------|
| Read-modify-write                    | Transaction                    |
| Validate current database state      | Transaction                    |
| Serializable isolation               | Transaction                    |
| Automatic conflict retries           | Transaction                    |
| Multiple predetermined atomic writes | Batched write                  |
| All-or-nothing writes                | Both                           |
| Atomic counter increment             | `FieldValue.increment()`       |
| High-throughput data import          | BulkWrite                      |
| External side effects                | Idempotency and outbox pattern |

> Key exam takeaway: Do not distinguish Firestore transactions and batched writes by the number of documents. Distinguish
them by whether the write operations depend on the current database state. Both provide atomicity.

## TOP 1221–1240

| Nr   | Niemiecki                        | Angielski                    | Polski                         |
|------|----------------------------------|------------------------------|--------------------------------|
| 1221 | sich schämen für (+ Akk.)        | to be ashamed of             | wstydzić się czegoś            |
| 1222 | sich fürchten vor (+ Dat.)       | to be afraid of              | bać się czegoś                 |
| 1223 | sich sorgen um (+ Akk.)          | to worry about               | martwić się o kogoś / coś      |
| 1224 | sich sehnen nach (+ Dat.)        | to long for                  | tęsknić za czymś / kimś        |
| 1225 | sich verlassen auf (+ Akk.)      | to rely on                   | polegać na kimś / czymś        |
| 1226 | sich anpassen an (+ Akk.)        | to adapt to                  | dostosowywać się do czegoś     |
| 1227 | sich vorbereiten auf (+ Akk.)    | to prepare for               | przygotowywać się do czegoś    |
| 1228 | sich konzentrieren auf (+ Akk.)  | to focus on                  | koncentrować się na czymś      |
| 1229 | sich spezialisieren auf (+ Akk.) | to specialize in             | specjalizować się w czymś      |
| 1230 | sich gewöhnen an (+ Akk.)        | to get used to               | przyzwyczajać się do czegoś    |
| 1231 | sich bemühen um (+ Akk.)         | to make an effort to obtain  | starać się o coś               |
| 1232 | sich kümmern um (+ Akk.)         | to take care of              | zajmować się kimś / czymś      |
| 1233 | sich beschäftigen mit (+ Dat.)   | to deal with                 | zajmować się czymś             |
| 1234 | sich beteiligen an (+ Dat.)      | to take part in              | brać udział w czymś            |
| 1235 | sich engagieren für (+ Akk.)     | to be committed to           | angażować się na rzecz czegoś  |
| 1236 | sich einsetzen für (+ Akk.)      | to advocate for / to support | działać na rzecz czegoś        |
| 1237 | sich entscheiden für (+ Akk.)    | to decide in favor of        | decydować się na coś           |
| 1238 | sich entscheiden gegen (+ Akk.)  | to decide against            | decydować się przeciwko czemuś |
| 1239 | sich interessieren für (+ Akk.)  | to be interested in          | interesować się czymś          |
| 1240 | sich beziehen auf (+ Akk.)       | to refer to                  | odnosić się do czegoś          |

***


**63. How would you design a Firestore data model for an application with millions of users?**

I would design the Firestore data model around the application's access patterns rather than traditional relational normalization.

Each user would have independent document, with sub-collections for potentially unbounded related data such as orders,
messages, or notifications.

I would use de-normalization where appropriate to reduce unnecessary document reads, while considering data consistency
and write amplification.

To ensure scalability, I would use distributed document IDs, avoid frequently updates shared documents, and implement
distributed counters where necessary.

I would optimize indexes, minimize index fanout, use cursor-based pagination, and gradually increase traffic according to
the 500/50/5 rule.

Finally, I would use transactions and batched writes when atomicity is required, configure appropriate access controls,
and monitor latency, contention, and operational cost.

**Key exam cheat sheet.**

| Exam keyword                     | Think of                |
|----------------------------------|-------------------------|
| Growing document                 | 1 MiB limit             |
| Unbounded related data           | Sub-collections         |
| Frequently accessed related data | De-normalization        |
| Sequential document IDs          | Hotspot risk            |
| High-frequency shared counter    | Distributed counters    |
| Excessive index maintenance      | Index fanout            |
| Large result sets                | Cursor-based pagination |
| New collection traffic           | 500/50/5 rule           |
| Large-scale independent writes   | BulkWrite               |
| Atomic related writes            | Batched writes          |

> Key exam takeaway: Firestore automatically scales its infrastructure, but it cannot compensate for poor data modeling.
Scalability requires distributing reads and writes, minimizing contention, and designing documents and indexes around
application access patterns.

## TOP 1241–1260

| Nr   | Niemiecki                       | Angielski                      | Polski                                     |
|------|---------------------------------|--------------------------------|--------------------------------------------|
| 1241 | sich beschränken auf (+ Akk.)   | to limit oneself to            | ograniczać się do czegoś                   |
| 1242 | sich orientieren an (+ Dat.)    | to use as a guide              | kierować się czymś / wzorować się na czymś |
| 1243 | sich richten nach (+ Dat.)      | to follow / to be guided by    | stosować się do czegoś                     |
| 1244 | sich unterscheiden von (+ Dat.) | to differ from                 | różnić się od czegoś                       |
| 1245 | sich eignen für (+ Akk.)        | to be suitable for             | nadawać się do czegoś                      |
| 1246 | sich lohnen                     | to be worthwhile               | opłacać się / być wartym zachodu           |
| 1247 | sich verbessern                 | to improve                     | poprawiać się                              |
| 1248 | sich verschlechtern             | to deteriorate                 | pogarszać się                              |
| 1249 | sich entwickeln                 | to develop                     | rozwijać się                               |
| 1250 | sich verändern                  | to change                      | zmieniać się                               |
| 1251 | warten auf (+ Akk.)             | to wait for                    | czekać na kogoś / coś                      |
| 1252 | hoffen auf (+ Akk.)             | to hope for                    | mieć nadzieję na coś                       |
| 1253 | denken an (+ Akk.)              | to think of                    | myśleć o kimś / czymś                      |
| 1254 | nachdenken über (+ Akk.)        | to think about / to reflect on | zastanawiać się nad czymś                  |
| 1255 | glauben an (+ Akk.)             | to believe in                  | wierzyć w coś / kogoś                      |
| 1256 | träumen von (+ Dat.)            | to dream of / about            | marzyć o czymś / śnić o czymś              |
| 1257 | sprechen mit (+ Dat.)           | to speak with                  | rozmawiać z kimś                           |
| 1258 | sprechen über (+ Akk.)          | to speak about                 | rozmawiać o czymś                          |
| 1259 | erzählen von (+ Dat.)           | to tell about                  | opowiadać o czymś                          |
| 1260 | berichten über (+ Akk.)         | to report on                   | relacjonować coś                           |

***


**64. What consistency and transaction guarantees does Spanner provide?**

Spanner provides strong consistency and globally distributed ACID transactions with serializable isolation by default.

Its key feature is external consistency, which guarantees that transactions are ordered consistently with their real-world
execution order, even across geographically distributed regions.

Spanner achieves these guarantees using TrueTime, synchronous replication based on Paxos consensus, and distributed
transaction coordination.

It also supports strongly consistent reads and configurable stale reads, allowing applications to trade data freshness for
lower read latency when appropriate.

These capabilities make Spanner suitable for globally distributed transactional systems that require horizontal scalability
without sacrificing strong consistency.

**Key exam cheat sheet.**

| Exam keyword                                  | Think of              |
|-----------------------------------------------|-----------------------|
| Globally distributed relational database      | Spanner               |
| Distributed ACID transactions                 | Spanner               |
| Real-world transaction ordering               | External consistency  |
| Bounded clock uncertainty                     | TrueTime              |
| Distributed consensus                         | Paxos                 |
| Atomic transaction across partitions          | Two-phase commit      |
| Consistent historical snapshot                | Timestamp-bound reads |
| Lower read latency with older data            | Stale reads           |
| Horizontal scaling with relational guarantees | Spanner               |

> Key exam takeaway: Spanner = distributed ACID + external consistency + horizontal scalability. Remember that external
consistency is stronger than ordinary serializability because it also preserves real-world transaction ordering.

## TOP 1261–1280

| Nr   | Niemiecki               | Angielski                  | Polski                         |
|------|-------------------------|----------------------------|--------------------------------|
| 1261 | fragen nach (+ Dat.)    | to ask about / for         | pytać o coś                    |
| 1262 | bitten um (+ Akk.)      | to ask for / to request    | prosić o coś                   |
| 1263 | antworten auf (+ Akk.)  | to respond to              | odpowiadać na coś              |
| 1264 | reagieren auf (+ Akk.)  | to react to                | reagować na coś                |
| 1265 | achten auf (+ Akk.)     | to pay attention to        | zwracać uwagę na coś           |
| 1266 | aufpassen auf (+ Akk.)  | to look after / to watch   | uważać na coś / pilnować kogoś |
| 1267 | verzichten auf (+ Akk.) | to do without / to give up | rezygnować z czegoś            |
| 1268 | bestehen auf (+ Dat.)   | to insist on               | nalegać na coś                 |
| 1269 | bestehen aus (+ Dat.)   | to consist of              | składać się z czegoś           |
| 1270 | abhängen von (+ Dat.)   | to depend on               | zależeć od czegoś              |
| 1271 | gehören zu (+ Dat.)     | to belong to               | należeć do czegoś              |
| 1272 | passen zu (+ Dat.)      | to match / to suit         | pasować do czegoś              |
| 1273 | führen zu (+ Dat.)      | to lead to                 | prowadzić do czegoś            |
| 1274 | beitragen zu (+ Dat.)   | to contribute to           | przyczyniać się do czegoś      |
| 1275 | verfügen über (+ Akk.)  | to have at one's disposal  | dysponować czymś               |
| 1276 | teilnehmen an (+ Dat.)  | to participate in          | uczestniczyć w czymś           |
| 1277 | arbeiten an (+ Dat.)    | to work on                 | pracować nad czymś             |
| 1278 | arbeiten für (+ Akk.)   | to work for                | pracować dla kogoś             |
| 1279 | beginnen mit (+ Dat.)   | to begin with              | zaczynać od czegoś             |
| 1280 | aufhören mit (+ Dat.)   | to stop doing              | przestawać coś robić           |

***


**65. How would you identify and avoid hotspots in Firestore, Bigtable, or Spanner?**

I would use Key Visualizer and Cloud Monitoring to identify hotspots by analyzing access patterns, latency, throughput,
resource utilization, and transaction contention.

Hotspots occur when a disproportionate number of operations target a single document, row, or narrow key ranges.

In Firestore, I would use automatically generated document IDs, distributed counters, and optimized indexes to avoid
concentrated writes.

In Bigtable, I would design row keys using distributed prefixes and avoid timestamp-first keys that concentrate sequential
writes.

In Spanner, I would avoid monotonically increasing primary keys by using random UUIDs, bit-reversed sequences, or hash-based
prefixes. I would also consider secondary index design.

The objective is to distribute the workload evenly across database partitions while maintaining efficient application
access patterns.

> Key exam takeaway: Horizontal scalability requires evenly distributed workloads. Adding database capacity does not necessarily
> resolve hotspots caused by poor key design or contention on a single record.

## TOP 1281–1300

| Nr   | Niemiecki                   | Angielski                 | Polski                                   |
|------|-----------------------------|---------------------------|------------------------------------------|
| 1281 | rechnen mit (+ Dat.)        | to expect / to count on   | liczyć się z czymś / spodziewać się      |
| 1282 | kämpfen für (+ Akk.)        | to fight for              | walczyć o coś / w obronie czegoś         |
| 1283 | kämpfen gegen (+ Akk.)      | to fight against          | walczyć przeciwko czemuś                 |
| 1284 | kämpfen um (+ Akk.)         | to struggle for           | walczyć o zdobycie czegoś                |
| 1285 | leiden an (+ Dat.)          | to suffer from an illness | cierpieć na chorobę                      |
| 1286 | leiden unter (+ Dat.)       | to suffer from            | cierpieć z powodu czegoś                 |
| 1287 | warnen vor (+ Dat.)         | to warn against           | ostrzegać przed czymś                    |
| 1288 | schützen vor (+ Dat.)       | to protect against        | chronić przed czymś                      |
| 1289 | hindern an (+ Dat.)         | to prevent from           | przeszkadzać w czymś / uniemożliwiać coś |
| 1290 | überzeugen von (+ Dat.)     | to convince of            | przekonywać do czegoś                    |
| 1291 | zweifeln an (+ Dat.)        | to doubt                  | wątpić w coś                             |
| 1292 | vertrauen auf (+ Akk.)      | to trust / to rely on     | ufać / polegać na czymś                  |
| 1293 | protestieren gegen (+ Akk.) | to protest against        | protestować przeciwko czemuś             |
| 1294 | abstimmen über (+ Akk.)     | to vote on                | głosować nad czymś                       |
| 1295 | diskutieren über (+ Akk.)   | to discuss                | dyskutować o czymś                       |
| 1296 | verhandeln mit (+ Dat.)     | to negotiate with         | negocjować z kimś                        |
| 1297 | profitieren von (+ Dat.)    | to benefit from           | korzystać z czegoś                       |
| 1298 | investieren in (+ Akk.)     | to invest in              | inwestować w coś                         |
| 1299 | basieren auf (+ Dat.)       | to be based on            | opierać się na czymś                     |
| 1300 | sich handeln um (+ Akk.)    | to be about / to concern  | chodzić o coś (es handelt sich um)       |

***


## Field 3.4 — Cloud Storage & BigQuery.

**66. What are the main Google Cloud Storage classes, and how would you choose between them?**

Google Cloud Storage provides four main storage classes: Standard, Nearline, Coldline and Archive.

Standard Storage is designed for frequently accessed data. Nearline is suitable for data accessed approximately once a
month, Coldline for data accessed approximately once a quarter, and Archive for long-term data retention with very
infrequent access.

I would choose a storage class based on access frequency, storage costs, retrieval costs, availability requirements, and
minimum storage duration.

All four storage classes provide low-latency access to objects.

I would also consider Object Lifecycle Management to automatically transition objects between storage classes or Autoclass
when access patterns are unpredictable.

**Key exam cheat sheet.**

| Exam keyword                    | Think of                    |
|---------------------------------|-----------------------------|
| Frequently accessed objects     | Standard                    |
| Monthly access                  | Nearline                    |
| Quarterly access                | Coldline                    |
| Yearly access                   | Coldline                    |
| 30-day minimum                  | Nearline                    |
| 90-day minimum                  | Coldline                    |
| 365-day minimum                 | Archive                     |
| Automatic age-based transitions | Object Lifecycle Management |
| Unpredictable access frequency  | Autoclass                   |
| Premature object deletion       | Early deletion charges      |

> Key exam takeaway: Memorize the sequence Standard -> Nearline -> Coldline -> Archive and the corresponding minimum
storage durations: 0 -> 30 -> 90 -> 365 days. All four provide online, low-latency object access.

## TOP 1301–1320

| Nr   | Niemiecki       | Angielski                          | Polski                |
|------|-----------------|------------------------------------|-----------------------|
| 1301 | die Bank        | bank                               | bank                  |
| 1302 | das Bankkonto   | bank account                       | konto bankowe         |
| 1303 | das Girokonto   | current account / checking account | rachunek bieżący      |
| 1304 | das Sparkonto   | savings account                    | konto oszczędnościowe |
| 1305 | der Kontostand  | account balance                    | saldo konta           |
| 1306 | die Kontonummer | account number                     | numer konta           |
| 1307 | die Überweisung | bank transfer                      | przelew bankowy       |
| 1308 | die Einzahlung  | deposit                            | wpłata                |
| 1309 | die Auszahlung  | withdrawal / payout                | wypłata               |
| 1310 | der Geldautomat | ATM / cash machine                 | bankomat              |
| 1311 | die Kreditkarte | credit card                        | karta kredytowa       |
| 1312 | die Debitkarte  | debit card                         | karta debetowa        |
| 1313 | die Währung     | currency                           | waluta                |
| 1314 | der Wechselkurs | exchange rate                      | kurs wymiany walut    |
| 1315 | die Gebühr      | fee / charge                       | opłata / prowizja     |
| 1316 | der Kredit      | loan / credit                      | kredyt                |
| 1317 | das Darlehen    | loan                               | pożyczka              |
| 1318 | die Hypothek    | mortgage                           | hipoteka              |
| 1319 | der Zins        | interest                           | odsetki               |
| 1320 | der Zinssatz    | interest rate                      | stopa procentowa      |

***


**67. What are signed URLs in Cloud Storage, and how would you use them in a Java application?**

Signed URLs are cryptographically signed, time-limited URLs that grant temporary access to specific Cloud Storage objects
without requiring clients to possess Google Cloud credentials.

They can authorize specific operations, such as downloading an object using HTTP GET or uploading an object using HTTP PUT.

In a Java application, I would generate V4 signed URLs using the Google Cloud Storage client library and the `Storage.signUrl()`
method.

Before generating a signed URL, I would authenticate and authorize the requesting user. I would configure a short expiration
time and apply least-privilege permissions to the signing service account.

For applications running on Cloud Run, I would prefer keyless signing through the IAM Service Account Credentials API.

This approach allows clients to transfer files directly to and from Cloud Storage without routing the file contents through
the application backend.

| Requirement                                   | IAM role or permission                          |
|-----------------------------------------------|-------------------------------------------------|
| Sign download URLs                            | Signing identity needs `storage.objects.get`    |
| Sign URLs for new object uploads              | Signing identity needs `storage.objects.create` |
| Download objects                              | `roles/storage.objectViewer`                    |
| Create new objects                            | `roles/storage.objectCreator`                   |
| Manage object contents                        | `roles/storage.objectUser`                      |
| Sign using IAM Credentials API                | `iam.serviceAccount.signBlob`                   |
| Predefined role containing signing permission | `roles/iam.serviceAccountTokenCreator`          |

**Key exam cheat sheet.**

| Exam keyword                            | Think of                       |
|-----------------------------------------|--------------------------------|
| Temporary object access                 | Signed URL                     |
| External client without GCP credentials | Signed URL                     |
| Direct file download                    | Signed GET                     |
| Direct file upload                      | Signed PUT                     |
| Cryptographic signing                   | V4 signature                   |
| Maximum V4 validity                     | 7 days                         |
| Keyless signing                         | IAM Credentials API            |
| Signing permission                      | `iam.serviceAccounts.signBlob` |
| Reduce backend bandwidth                | Direct object transfer         |
| Private bucket                          | Signed URLs supported          |

> Key exam takeaway: Signed URLs delegate temporary, operation-specific access to Cloud Storage objects without distributing
Google Cloud credentials ot making the bucket public.

## TOP 1321–1340

| Nr   | Niemiecki       | Angielski              | Polski                        |
|------|-----------------|------------------------|-------------------------------|
| 1321 | die Rate        | installment            | rata                          |
| 1322 | die Schuld      | debt / guilt           | dług / wina                   |
| 1323 | der Schuldner   | debtor                 | dłużnik                       |
| 1324 | der Gläubiger   | creditor               | wierzyciel                    |
| 1325 | die Rückzahlung | repayment              | spłata / zwrot                |
| 1326 | das Einkommen   | income                 | dochód                        |
| 1327 | die Einnahme    | revenue / receipt      | wpływ / przychód              |
| 1328 | die Ausgabe     | expenditure / expense  | wydatek                       |
| 1329 | die Kosten      | costs                  | koszty                        |
| 1330 | das Budget      | budget                 | budżet                        |
| 1331 | das Vermögen    | wealth / assets        | majątek                       |
| 1332 | das Kapital     | capital                | kapitał                       |
| 1333 | die Ersparnisse | savings                | oszczędności                  |
| 1334 | der Gewinn      | profit                 | zysk                          |
| 1335 | der Verlust     | loss                   | strata                        |
| 1336 | der Umsatz      | turnover / revenue     | obrót / przychód ze sprzedaży |
| 1337 | der Ertrag      | return / yield         | dochód / uzysk                |
| 1338 | die Rendite     | rate of return / yield | stopa zwrotu / rentowność     |
| 1339 | die Marge       | margin                 | marża                         |
| 1340 | die Bilanz      | balance sheet          | bilans                        |

***


**68. How would you securely implement direct file uploads from a web client to Cloud Storage?**

I would implement direct file uploads using short-lived V4 signed URLs with the HTTP PUT method.

The Spring Boot backend would authenticate and authorize the user, generate a unique object name, and create a signed URL
using a service account with least-privilege permissions.

The web client would then upload the file directly to a private Cloud Storage bucket without transferring the file through
the backend or requiring Google Cloud credentials.

I would configure appropriate CORS rules, restrict the URL expiration time, and use keyless signing through the IAM
Credentials API.

After the upload, I would trigger an event-driven validation process to verify the file before making it available to
other users.

For large files, I would consider resumable uploads to improve reliability.

> Key exam takeaway: Signed PUT URLs solve temporary upload authorization, but they do not solve file validation. A secure
direct upload architecture combines signed URLs, least-privilege IAM, private buckets, CORS and event-driven.

## TOP 1341–1360

| Nr   | Niemiecki                | Angielski                            | Polski                                   |
|------|--------------------------|--------------------------------------|------------------------------------------|
| 1341 | die Buchhaltung          | accounting / bookkeeping             | księgowość                               |
| 1342 | die Liquidität           | liquidity                            | płynność finansowa                       |
| 1343 | die Finanzierung         | financing                            | finansowanie                             |
| 1344 | die Zahlung              | payment                              | płatność                                 |
| 1345 | die Anzahlung            | down payment / deposit               | zaliczka / wpłata początkowa             |
| 1346 | die Quittung             | receipt                              | pokwitowanie                             |
| 1347 | der Beleg                | receipt / supporting document        | dowód księgowy / dokument potwierdzający |
| 1348 | die Forderung            | receivable / claim                   | należność / roszczenie                   |
| 1349 | die Verbindlichkeit      | liability / obligation               | zobowiązanie                             |
| 1350 | die Insolvenz            | insolvency                           | niewypłacalność                          |
| 1351 | die Wirtschaft           | economy                              | gospodarka                               |
| 1352 | die Volkswirtschaft      | national economy                     | gospodarka narodowa                      |
| 1353 | die Konjunktur           | economic conditions / business cycle | koniunktura gospodarcza                  |
| 1354 | die Rezession            | recession                            | recesja                                  |
| 1355 | die Inflation            | inflation                            | inflacja                                 |
| 1356 | die Deflation            | deflation                            | deflacja                                 |
| 1357 | das Wirtschaftswachstum  | economic growth                      | wzrost gospodarczy                       |
| 1358 | das Bruttoinlandsprodukt | gross domestic product (GDP)         | produkt krajowy brutto (PKB)             |
| 1359 | die Nachfrage            | demand                               | popyt                                    |
| 1360 | die Kaufkraft            | purchasing power                     | siła nabywcza                            |

***


**69. How would you design a pipeline that ingests application events into BigQuery for analytics?**

I would design an asynchronous, event-driven pipeline using Pub/Sub and BigQuery.

The Java application would publish structured events to a Pub/Sub topic, allowing event producers and consumers to scale
independently.

If not complex transformations were required, I would use a direct BigQuery subscription to minimize operational overhead.
Otherwise, I would use Dataflow to validate, transform, enrich and aggregate events before writing them into BigQuery.

I would partition BigQuery tables by event timestamp and cluster them by frequently queried fields to optimize query
performance and costs.

To ensure reliability, I would implement event deduplication, idempotent processing, retry mechanisms and dead-letter handling.

For critical transactional business events, I would consider the Transactional Outbox Pattern to prevent event loss.

Finally, I would configure least-privilege IAM permissions and monitor the pipeline using Cloud Monitoring.

**Key exam cheat sheet.**

| Exam keyword                              | Think of                           |
|-------------------------------------------|------------------------------------|
| Asynchronous event ingestion              | Pub/Sub                            |
| Direct ingestion without transformations  | BigQuery subscription              |
| Complex stream processing                 | Dataflow                           |
| Apache Beam pipelines                     | Dataflow                           |
| High-throughput streaming writes          | BigQuery Storage Write API         |
| Periodic batch ingestion                  | Cloud Storage + BigQuery load jobs |
| Reduce analytical query costs             | Partitioning and clustering        |
| Duplicate messages                        | Idempotency and deduplication      |
| Database and messaging dual-write problem | Transactional Outbox               |
| Failed message processing                 | Dead-letter topic                  |
| Pipeline backlog and latency              | Cloud Monitoring                   |

> Key exam takeaway: Start with the simplest managed architecture that satisfies the requirements. Use Pub/Sub -> BigQuery
for straightforward ingestion, and Pub/Sub -> Dataflow -> BigQuery when stream processing is required.

## TOP 1361–1380

| Nr   | Niemiecki                | Angielski                        | Polski                  |
|------|--------------------------|----------------------------------|-------------------------|
| 1361 | der Konsum               | consumption                      | konsumpcja              |
| 1362 | die Produktion           | production                       | produkcja               |
| 1363 | der Handel               | trade / commerce                 | handel                  |
| 1364 | der Export               | export                           | eksport                 |
| 1365 | der Import               | import                           | import                  |
| 1366 | die Arbeitslosigkeit     | unemployment                     | bezrobocie              |
| 1367 | der Arbeitsmarkt         | labor market                     | rynek pracy             |
| 1368 | die Steuer               | tax                              | podatek                 |
| 1369 | die Einkommensteuer      | income tax                       | podatek dochodowy       |
| 1370 | die Mehrwertsteuer       | value-added tax (VAT)            | podatek VAT             |
| 1371 | die Steuererklärung      | tax return                       | deklaracja podatkowa    |
| 1372 | das Finanzamt            | tax office                       | urząd skarbowy          |
| 1373 | der Steuerzahler         | taxpayer                         | podatnik                |
| 1374 | die Versicherung         | insurance                        | ubezpieczenie           |
| 1375 | der Versicherungsbeitrag | insurance contribution / premium | składka ubezpieczeniowa |
| 1376 | die Investition          | investment                       | inwestycja              |
| 1377 | der Anleger              | investor                         | inwestor                |
| 1378 | die Aktie                | share / stock                    | akcja                   |
| 1379 | die Anleihe              | bond                             | obligacja               |
| 1380 | das Wertpapier           | security                         | papier wartościowy      |

***


**70. What is the difference between streaming data into BigQuery and batch-loading data?**

Streaming ingestion involves continuously ingesting an unbounded sequence of records into BigQuery, making data available
for near-real-time analytics.

It can be implemented using the BigQuery Storage Write API, Pub/Sub BigQuery subscriptions, or Dataflow pipelines.

Batch loading involves accumulating records into bounded datasets and loading them periodically or on demand, typically
from Cloud Storage using BigQuery load jobs.

Streaming is suitable for applications requiring low data integrity latency, such as real-time monitoring and live dashboards.

Batch loading is generally more cost-effective when immediate data availability is not required, such as daily reporting
or historical data imports.

I would choose between these approaches based on data freshness requirements, ingestion costs, reliability and operational
complexity.

> Key exam takeaway: Use streaming when the business requires fresh data within seconds. Use batch loading when delayed
availability is acceptable and cost optimization is important. Do not introduce Dataflow or continuous processing unless
the requirements justify it.

## TOP 1381–1400

| Nr   | Niemiecki                  | Angielski                        | Polski                             |
|------|----------------------------|----------------------------------|------------------------------------|
| 1381 | die Börse                  | stock exchange                   | giełda                             |
| 1382 | der Aktienkurs             | share price / stock price        | kurs akcji                         |
| 1383 | die Dividende              | dividend                         | dywidenda                          |
| 1384 | der Investmentfonds        | investment fund                  | fundusz inwestycyjny               |
| 1385 | der Indexfonds             | index fund                       | fundusz indeksowy                  |
| 1386 | der börsengehandelte Fonds | exchange-traded fund (ETF)       | fundusz notowany na giełdzie (ETF) |
| 1387 | das Portfolio              | portfolio                        | portfel inwestycyjny               |
| 1388 | das Wertpapierdepot        | securities account               | rachunek maklerski                 |
| 1389 | der Rohstoff               | commodity / raw material         | surowiec                           |
| 1390 | die Kryptowährung          | cryptocurrency                   | kryptowaluta                       |
| 1391 | die Volatilität            | volatility                       | zmienność                          |
| 1392 | die Diversifikation        | diversification                  | dywersyfikacja                     |
| 1393 | überweisen                 | to transfer money                | przelewać pieniądze                |
| 1394 | einzahlen                  | to deposit / to pay in           | wpłacać                            |
| 1395 | abheben                    | to withdraw money / to take off  | wypłacać pieniądze / startować     |
| 1396 | zurückzahlen               | to repay                         | spłacać / zwracać pieniądze        |
| 1397 | anlegen                    | to invest money                  | lokować pieniądze / inwestować     |
| 1398 | finanzieren                | to finance                       | finansować                         |
| 1399 | besteuern                  | to tax                           | opodatkowywać                      |
| 1400 | kalkulieren                | to calculate / to estimate costs | kalkulować / szacować koszty       |

***


## Field 3.5 — Follow-up Challenges.

**71. Your application must process payments and publish events to Pub/Sub. How would you prevent inconsistencies when
the database transaction succeeds but event publishing fails?**

I would use the Transactional Outbox Pattern to prevent inconsistencies between database transactions and Pub/Sub event
publishing.

Instead of publishing events directly within the business operation, I would persist the payment record and the corresponding
outbox event within the same database transaction.

A separate asynchronous publisher would retrieve pending events, publish them to Pub/Sub, and mark them as published after
receiving confirmation.

If publishing fails, the event remains in the outbox and can be retried.

Since duplicate publications are still possible, I would assign a unique identifier to each event and implement idempotent
consumers.

This approach ensures reliable event publication and eventual consistency without requiring distributed transactions between
Cloud SQL and Pub/Sub.

**Key exam cheat sheet.**

| Exam keyword                               | Think of                   |
|--------------------------------------------|----------------------------|
| Database succeeds but publication fails    | Transactional Outbox       |
| Atomic business data and event persistence | Local database transaction |
| Reliable asynchronous publication          | Outbox publisher           |
| Duplicate business events                  | Idempotent Consumer        |
| Event deduplication                        | Stable event ID            |
| Database transaction log                   | CDC                        |
| Distributed business transactions          | Saga                       |
| External payment retries                   | Idempotency keys           |
| Cross-system consistency                   | Eventual consistency       |

> Key exam takeaway: Transactional Outbox prevents event loss caused by the dual-write problem, while idempotent consumers
prevent duplicate business effects. Together, they enable reliable event-driven architectures without distributed ACID
transactions across independent services.

## TOP 1401–1420

| Nr   | Niemiecki             | Angielski                    | Polski                                 |
|------|-----------------------|------------------------------|----------------------------------------|
| 1401 | der Arbeitgeber       | employer                     | pracodawca                             |
| 1402 | der Arbeitnehmer      | employee                     | pracownik                              |
| 1403 | der Angestellte       | employee / salaried employee | pracownik etatowy                      |
| 1404 | die Führungskraft     | manager / executive          | kadra kierownicza / osoba zarządzająca |
| 1405 | der Geschäftsführer   | managing director            | dyrektor zarządzający                  |
| 1406 | der Vorgesetzte       | supervisor / superior        | przełożony                             |
| 1407 | der Unternehmer       | entrepreneur                 | przedsiębiorca                         |
| 1408 | der Geschäftspartner  | business partner             | partner biznesowy                      |
| 1409 | der Lieferant         | supplier                     | dostawca                               |
| 1410 | der Auftraggeber      | client / contracting party   | zleceniodawca                          |
| 1411 | der Auftragnehmer     | contractor                   | zleceniobiorca / wykonawca             |
| 1412 | die Abteilung         | department                   | dział                                  |
| 1413 | die Niederlassung     | branch office                | oddział / filia                        |
| 1414 | der Standort          | location / business site     | lokalizacja / siedziba                 |
| 1415 | die Belegschaft       | workforce / staff            | załoga / ogół pracowników              |
| 1416 | das Personal          | personnel / staff            | personel                               |
| 1417 | die Personalabteilung | human resources department   | dział kadr / dział HR                  |
| 1418 | die Geschäftsleitung  | executive management         | kierownictwo przedsiębiorstwa          |
| 1419 | der Vorstand          | executive board              | zarząd                                 |
| 1420 | der Aufsichtsrat      | supervisory board            | rada nadzorcza                         |

***


**72. A Java application performs frequent queries against a large Firestore collection and experiences increasing latency
and cost. How would you investigate and optimize it?**

I would first investigate query latency, document read counts, index usage and billing metrics using Cloud Monitoring
and Firestore Query Explain.

I would identify inefficient queries that scan excessive numbers of documents or index entries and optimize then using
selective filters, appropriate composite indexes and result limits.

For pagination, I would use document cursors instead of offsets to avoid unnecessary billable reads.

I would also evaluate caching, de-normalization and precomputed aggregations to reduce repetitive database operations.

If uneven workload distribution were suspected, I would use Key Visualizer to identify hotspots and redesign document keys
or access patterns where necessary.

Since Firestore is a fully managed database, I would focus on application-level optimization rather than manually managing
databases or replicas.

Finally, I would measure latency and billing metrics before and after the changes to verify their effectiveness.

**Key exam cheat sheet.**

| Exam keyword                 | Think of                 |
|------------------------------|--------------------------|
| Firestore query performance  | Query Explain            |
| Uneven key distribution      | Key Visualizer           |
| Excessive read costs         | Filters, limits, caching |
| Multiple query fields        | Composite indexes        |
| Expensive pagination         | `offset()`               |
| Effective pagination         | `startAfter()`           |
| Frequently calculated totals | Aggregation queries      |
| Repeated queries             | Memorystore              |
| Complex analytics            | BigQuery                 |
| Infrastructure management    | Fully managed by Google  |

> Key exam takeaway: In Firestore, optimize the amount of work performed by each query rather than trying to scale individual
database instances. Focus on document reads, index selectivity, pagination and access patterns.

## TOP 1421–1440

| Nr   | Niemiecki                | Angielski                                   | Polski                          |
|------|--------------------------|---------------------------------------------|---------------------------------|
| 1421 | die Hierarchie           | hierarchy                                   | hierarchia                      |
| 1422 | die Organisation         | organization                                | organizacja                     |
| 1423 | die Unternehmensstruktur | corporate structure                         | struktura przedsiębiorstwa      |
| 1424 | die Unternehmenskultur   | corporate culture                           | kultura organizacyjna           |
| 1425 | die Branche              | industry / business sector                  | branża / sektor gospodarki      |
| 1426 | die Karriere             | career                                      | kariera                         |
| 1427 | die Stelle               | position / job                              | stanowisko / posada             |
| 1428 | die Stellenanzeige       | job advertisement                           | ogłoszenie o pracę              |
| 1429 | die Bewerbung            | job application                             | aplikacja / podanie o pracę     |
| 1430 | der Bewerber             | applicant / candidate                       | kandydat                        |
| 1431 | der Lebenslauf           | CV / résumé                                 | życiorys zawodowy / CV          |
| 1432 | das Anschreiben          | cover letter                                | list motywacyjny                |
| 1433 | das Vorstellungsgespräch | job interview                               | rozmowa kwalifikacyjna          |
| 1434 | die Qualifikation        | qualification                               | kwalifikacja                    |
| 1435 | die Berufserfahrung      | professional experience                     | doświadczenie zawodowe          |
| 1436 | die Weiterbildung        | further training / professional development | dokształcanie / rozwój zawodowy |
| 1437 | die Fortbildung          | advanced professional training              | doskonalenie zawodowe           |
| 1438 | das Praktikum            | internship                                  | praktyka / staż                 |
| 1439 | die Probezeit            | probationary period                         | okres próbny                    |
| 1440 | der Arbeitsvertrag       | employment contract                         | umowa o pracę                   |

***


**73. A company needs a globally distributed transactional database with strong consistency. How would you evaluate
Spanner against alternative solutions?**

I would consider Spanner the preferred solution because it natively supports globally distributed ACID transactions,
strong consistency and horizontal read and write scalability.

Unlike Cloud SQL, which primarily relies on vertical scaling and read replicas, Spanner automatically distributed data
across multiple partitions while maintaining external consistency.

Cloud SQL could be more cost-effective alternative for regional workloads that do not require global transactions or
horizontal write scaling.

Firestore could also be considered if a document-oriented data model where acceptable.

Before making the final decision, I would evaluate transaction throughput, geographical distribution, latency requirements,
availability, migration complexity and total cost of ownership.

If globally distributed relational transactions and strong consistency were mandatory requirements, I would choose Spanner.

| Scenario                                                    | Recommended database  |
|-------------------------------------------------------------|-----------------------|
| Regional Spring Boot order management                       | Cloud SQL             |
| Globally distributed banking platform                       | Spanner               |
| Mobile application with real-time synchronization           | Firestore             |
| High-throughput IoT telemetry                               | Bigtable              |
| Historical financial analysis                               | BigQuery              |
| Relational database exceeding single-primary write capacity | Spanner               |

> Important exam distinction: High data volume alone does not justify Spanner. The combination of horizontal write scalability,
distributed transactions and strong consistency is much stronger justification.

**Key exam cheat sheet.**

| Exam keyword                             | Think of                          |
|------------------------------------------|-----------------------------------|
| Globally distributed relational database | Spanner                           |
| Horizontal write scalability             | Spanner                           |
| External consistency                     | Spanner                           |
| Bounded clock uncertainty                | TrueTime                          |
| Distributed consensus                    | Paxos                             |
| Regional relational workload             | Cloud SQL                         |
| Read-heavy relational workload           | Cloud SQL read replicas           |
| Cross-region write latency               | Synchronous replication trade-off |
| Lower-latency historical reads           | Spanner stale reads               |

> Key exam takeaway: Choose Spanner when you need relational database semantics, horizontal scalability and globally distributed
strong consistency simultaneously.

## TOP 1441–1460

| Nr   | Niemiecki               | Angielski                        | Polski                                    |
|------|-------------------------|----------------------------------|-------------------------------------------|
| 1441 | die Vollzeit            | full-time employment             | pełny etat                                |
| 1442 | die Teilzeit            | part-time employment             | niepełny etat                             |
| 1443 | die Überstunde          | overtime hour                    | nadgodzina                                |
| 1444 | die Beförderung         | promotion                        | awans                                     |
| 1445 | die Gehaltserhöhung     | salary increase / pay rise       | podwyżka wynagrodzenia                    |
| 1446 | die Kündigung           | termination / resignation notice | wypowiedzenie                             |
| 1447 | die Kündigungsfrist     | notice period                    | okres wypowiedzenia                       |
| 1448 | die Entlassung          | dismissal / layoff               | zwolnienie z pracy                        |
| 1449 | die Rente               | pension                          | emerytura / renta                         |
| 1450 | die Work-Life-Balance   | work-life balance                | równowaga między pracą a życiem prywatnym |
| 1451 | die Strategie           | strategy                         | strategia                                 |
| 1452 | das Geschäftsmodell     | business model                   | model biznesowy                           |
| 1453 | der Geschäftsplan       | business plan                    | biznesplan                                |
| 1454 | die Unternehmensführung | corporate management             | zarządzanie przedsiębiorstwem             |
| 1455 | das Management          | management                       | zarządzanie / kierownictwo                |
| 1456 | die Planung             | planning                         | planowanie                                |
| 1457 | die Umsetzung           | implementation                   | wdrożenie / realizacja                    |
| 1458 | die Priorität           | priority                         | priorytet                                 |
| 1459 | die Ressource           | resource                         | zasób                                     |
| 1460 | die Kapazität           | capacity                         | zdolność produkcyjna / pojemność          |

***


**74. Your Cloud Run application reads large files from Cloud Storage. How would you optimize memory usage, latency,
and network traffic?**

I would avoid loading entire files into memory and instead stream them from Cloud Storage using the Java ReadChannel API
or an InputStream with bounded buffers.

I would process the data incrementally using streaming parsers to minimize memory consumption and reduce garbage collection
overhead.

To optimize latency and network traffic, I would colocate Cloud Run and Cloud Storage geographically, use range requests
when only specific portions of files are required, and consider compression and caching.

I would also configure Cloud Run concurrency and memory limits according to the memory requirements of each request.

If the application only needed to provide files to clients without processing their contents, I would use signed URLs to
enable direct downloads from Cloud Storage.

For large asynchronous processing workloads, I would consider Cloud Run jobs or Dataflow.

**Key exam cheat sheet.**

| Exam keyword                  | Think of                      |
|-------------------------------|-------------------------------|
| Large file memory consumption | Streaming                     |
| Java incremental file reading | ReadChannel                   |
| Partial object download       | Range requests                |
| Memory exhaustion under load  | Cloud Run concurrency         |
| Large temporary files         | Memory-backed filesystem risk |
| Cross-region network latency  | Regional colocation           |
| Direct client downloads       | Signed GET URLs               |
| Long-running processing       | Cloud Run jobs                |
| Distributed data processing   | Dataflow                      |

> Key exam takeaway: Streaming optimizes memory usage, range requests optimize transferred data, regional colocation
optimizes network latency, and concurrency configuration protects Cloud Run instances from memory exhaustion.

## TOP 1461–1480

| Nr   | Niemiecki                | Angielski                | Polski                           |
|------|--------------------------|--------------------------|----------------------------------|
| 1461 | der Prozess              | process                  | proces                           |
| 1462 | der Arbeitsablauf        | workflow                 | przebieg pracy                   |
| 1463 | die Effizienz            | efficiency               | efektywność                      |
| 1464 | die Produktivität        | productivity             | produktywność                    |
| 1465 | die Kennzahl             | key figure / metric      | wskaźnik                         |
| 1466 | der Meilenstein          | milestone                | kamień milowy                    |
| 1467 | die Frist                | deadline / time limit    | termin / okres                   |
| 1468 | die Zielsetzung          | objective / goal setting | wyznaczanie celów / założony cel |
| 1469 | die Innovation           | innovation               | innowacja                        |
| 1470 | die Optimierung          | optimization             | optymalizacja                    |
| 1471 | die Digitalisierung      | digitalization           | cyfryzacja                       |
| 1472 | die Automatisierung      | automation               | automatyzacja                    |
| 1473 | die Nachhaltigkeit       | sustainability           | zrównoważony rozwój              |
| 1474 | die Wettbewerbsfähigkeit | competitiveness          | konkurencyjność                  |
| 1475 | die Wertschöpfung        | value creation           | tworzenie wartości               |
| 1476 | die Verhandlung          | negotiation              | negocjacje                       |
| 1477 | der Kompromiss           | compromise               | kompromis                        |
| 1478 | die Präsentation         | presentation             | prezentacja                      |
| 1479 | das Protokoll            | minutes / record         | protokół                         |
| 1480 | die Tagesordnung         | agenda                   | porządek obrad                   |

***


**75. An application writes operational data to Cloud SQL and analytical events to BigQuery. How would you design the
integration to avoid affecting transactional performance?**

I would decouple transactional operations from analytical processing using an asynchronous, event-driven architecture.

The application would persist operational data in Cloud SQL and publish business events to Pub/Sub. A BigQuery subscription
or a Dataflow pipeline would asynchronously ingest these events into BigQuery.

For critical business events, I would implement the Transactional Outbox Pattern to ensure consistency between database
transactions and event publication.

If the requirement were to replicate operational database records into BigQuery, I would consider Change Data Capture using
Datastream.

For observability data, I could use OpenTelemetry, Cloud Logging and a BigQuery log sink.

This architecture would allow transactional and analytical workloads to scale independently, minimize transactional latency
and isolate analytical processing failures from the operational application.

## TOP 1481–1500

| Nr   | Niemiecki               | Angielski                      | Polski                                |
|------|-------------------------|--------------------------------|---------------------------------------|
| 1481 | die Rückmeldung         | feedback / response            | informacja zwrotna / odpowiedź        |
| 1482 | die Anfrage             | inquiry / request              | zapytanie                             |
| 1483 | der Auftrag             | order / assignment             | zlecenie / zamówienie                 |
| 1484 | die Lieferung           | delivery                       | dostawa                               |
| 1485 | die Dienstleistung      | service                        | usługa                                |
| 1486 | das Produkt             | product                        | produkt                               |
| 1487 | die Zielgruppe          | target audience / target group | grupa docelowa                        |
| 1488 | die Kundenzufriedenheit | customer satisfaction          | zadowolenie klientów                  |
| 1489 | der Vertrieb            | sales / distribution           | sprzedaż / dystrybucja                |
| 1490 | die Werbung             | advertising                    | reklama                               |
| 1491 | das Marketing           | marketing                      | marketing                             |
| 1492 | die Marke               | brand                          | marka                                 |
| 1493 | der Marktanteil         | market share                   | udział w rynku                        |
| 1494 | die Konkurrenz          | competition / competitors      | konkurencja                           |
| 1495 | leiten                  | to lead / to manage            | kierować / zarządzać                  |
| 1496 | delegieren              | to delegate                    | delegować                             |
| 1497 | koordinieren            | to coordinate                  | koordynować                           |
| 1498 | beauftragen             | to commission / to assign      | zlecać / powierzać                    |
| 1499 | kündigen                | to resign / to terminate       | wypowiadać umowę / rezygnować z pracy |
| 1500 | gründen                 | to establish / to found        | zakładać / tworzyć                    |

***


# Week 4 — Event-Driven Systems & Distributed Processing.

Focus: Pub/Sub, Cloud Tasks, Eventarc, Workflows, delivery guarantees, retries, and distributed consistency.

## Field 4.1 — Pub/Sub Fundamentals.

**76. Explain the architecture of Pub/Sub, including topics, subscriptions, publishers, and subscribers.**

Google Cloud Pub/Sub is a fully managed asynchronous messaging service designed to decouple producers and consumers.

Publishers send messages to topics, while subscribers receive messages through subscriptions associated with those topics.

Multiple subscriptions can be associated with a single topic, allowing independent consumers to receive the same messages.
Multiple subscriber instances can also share a subscription to distribute processing workloads.

Subscribers acknowledge messages after successful processing. If a message is not acknowledged within the acknowledgement
deadline, it can be redelivered.

Pub/Sub provides at-least-once delivery by default and supports independent scaling, asynchronous communication, message
buffering and failure isolation.

Since duplicate deliveries are possible, consumers should implement idempotent message processing.

**Key exam cheat sheet.**

| Exam keyword                  | Think of                |
|-------------------------------|-------------------------|
| Asynchronous communication    | Pub/Sub                 |
| Producer-consumer decoupling  | Topic and subscriptions |
| One event, multiple services  | Fan-out                 |
| Horizontal consumer scaling   | Shared subscriptions    |
| Successful message processing | ACK                     |
| Failed message processing     | NACK/redelivery         |
| Duplicate messages            | Idempotency             |
| Default delivery guarantee    | At-least-once           |
| Cloud Run event consumption   | Push subscription       |
| Direct analytical ingestion   | BigQuery subscription   |

> Key exam takeaway: A topic defines where messages are published, a subscription defines an independent delivery stream,
and a subscriber processes and acknowledges messages.

## TOP 1501–1520

| Nr   | Niemiecki               | Angielski            | Polski                                 |
|------|-------------------------|----------------------|----------------------------------------|
| 1501 | die Informatik          | computer science     | informatyka                            |
| 1502 | die Programmierung      | programming          | programowanie                          |
| 1503 | der Programmierer       | programmer           | programista                            |
| 1504 | der Softwareentwickler  | software developer   | programista / deweloper oprogramowania |
| 1505 | die Softwareentwicklung | software development | rozwój oprogramowania                  |
| 1506 | die Programmiersprache  | programming language | język programowania                    |
| 1507 | der Quellcode           | source code          | kod źródłowy                           |
| 1508 | der Algorithmus         | algorithm            | algorytm                               |
| 1509 | die Variable            | variable             | zmienna                                |
| 1510 | die Konstante           | constant             | stała                                  |
| 1511 | die Funktion            | function             | funkcja                                |
| 1512 | die Methode             | method               | metoda                                 |
| 1513 | das Objekt              | object               | obiekt                                 |
| 1514 | die Schnittstelle       | interface            | interfejs                              |
| 1515 | der Parameter           | parameter            | parametr                               |
| 1516 | das Argument            | argument             | argument                               |
| 1517 | die Schleife            | loop                 | pętla                                  |
| 1518 | der Datentyp            | data type            | typ danych                             |
| 1519 | die Datenstruktur       | data structure       | struktura danych                       |
| 1520 | die Ausnahme            | exception            | wyjątek                                |

***


**77. What are the differences between push and pull subscriptions? When would you choose each?**

Push and pull subscriptions differ in how Pub/Sub delivers messages to subscribers.

In a pull subscription, the subscriber initiates communication with Pub/Sub and controls message consumption, concurrency,
flow control and acknowledgements.

In a push subscription, Pub/Sub indicates delivery by sending HTTPS requests to a configured endpoint. The subscriber
acknowledges messages by returning a successful HTTP response.

I would choose pull subscriptions for continuously running workers that require fine-grained flow control, long-running
processing or exactly-once delivery.

I would choose push subscriptions for event-driven serverless applications running on Cloud Run because incoming requests
automatically trigger scaling, including scaling from zero.

Both subscription types provide at-least-once delivery by default, so consumers should support idempotent processing.

**Key exam cheat sheet.**

| Exam keyword                  | Think of             |
|-------------------------------|----------------------|
| Subscriber initiates delivery | Pull                 |
| Pub/Sub initiates delivery    | Push                 |
| Persistent gRPC connection    | StreamingPull        |
| Explicit flow control         | Pull                 |
| HTTPS POST                    | Push                 |
| HTTP 200                      | Push acknowledgement |
| Exactly-once delivery         | Pull                 |
| Cloud Run scale to zero       | Push                 |
| Authenticated push            | OIDC ID token + IAM  |
| Duplicate business operations | Idempotency          |

> Key exam takeaway: Publishers are independent of subscription delivery mechanisms. Pull is subscriber-driven, whereas
push us Pub/Sub-driven. Choose push for serverless simplicity and pull for greater control over message processing.

## TOP 1521–1540

| Nr   | Niemiecki            | Angielski                  | Polski                    |
|------|----------------------|----------------------------|---------------------------|
| 1521 | die Fehlermeldung    | error message              | komunikat o błędzie       |
| 1522 | die Syntax           | syntax                     | składnia                  |
| 1523 | der Compiler         | compiler                   | kompilator                |
| 1524 | der Interpreter      | interpreter                | interpreter               |
| 1525 | die Laufzeitumgebung | runtime environment        | środowisko uruchomieniowe |
| 1526 | das Betriebssystem   | operating system           | system operacyjny         |
| 1527 | der Prozessor        | processor                  | procesor                  |
| 1528 | der Arbeitsspeicher  | random-access memory (RAM) | pamięć operacyjna (RAM)   |
| 1529 | die Festplatte       | hard drive                 | dysk twardy               |
| 1530 | der Speicherplatz    | storage space              | przestrzeń dyskowa        |
| 1531 | der Server           | server                     | serwer                    |
| 1532 | der Client           | client                     | klient                    |
| 1533 | die Datenbank        | database                   | baza danych               |
| 1534 | die Tabelle          | table                      | tabela                    |
| 1535 | die Spalte           | column                     | kolumna                   |
| 1536 | die Zeile            | row / line                 | wiersz / linia            |
| 1537 | der Datensatz        | record / data set          | rekord / zbiór danych     |
| 1538 | die Abfrage          | query                      | zapytanie                 |
| 1539 | der Primärschlüssel  | primary key                | klucz główny              |
| 1540 | der Fremdschlüssel   | foreign key                | klucz obcy                |

***


**78. What are the delivery guarantees of Pub/Sub, and how should they influence consumer design?**

Google Cloud Pub/Sub provides at-least-once delivery by default, which means that messages can be delivered multiple times.

Pub/Sub also supports exactly-once delivery for pull subscriptions, but not for push subscriptions. At-most-once delivery
is a general messaging semantic rather than a native Pub/Sub subscription mode.

Because duplicate deliveries are possible, I would design consumers to be idempotent and acknowledge messages only after
successful business processing.

For non-idempotent operations, such as payment processing or advertisement click counting, I would implement deduplication
using unique business IDs and database transactions.

Event when exactly-once delivery is enabled, I would maintain consumer-side idempotency because messaging guarantees do not
necessarily guarantee exactly-once business processing.

**Key exam cheat sheet.**

| Exam keyword                            | Think of                                  |
|-----------------------------------------|-------------------------------------------|
| Default Pub/Sub guarantee               | At-least-once                             |
| Exactly-once delivery                   | Pull subscriptions                        |
| At-most-once                            | Potential message loss                    |
| Duplicate delivery                      | Idempotency                               |
| Non-idempotent operation                | Deduplication                             |
| Successful database commit              | ACK afterward                             |
| Duplicate publications                  | Stable business event ID                  |
| Database succeeds but publication fails | Transactional Outbox                      |
| Exactly-once business outcome           | Atomic deduplication and business changes |

> Key exam takeaway: Design for at-least-once delivery and effectively-once business processing. Exactly-once delivery is
useful messaging feature, but it is not a replacement for application-level idempotency.

## TOP 1541–1560

| Nr   | Niemiecki             | Angielski              | Polski                          |
|------|-----------------------|------------------------|---------------------------------|
| 1541 | die Transaktion       | transaction            | transakcja                      |
| 1542 | die Datenverarbeitung | data processing        | przetwarzanie danych            |
| 1543 | die Datensicherung    | data backup            | tworzenie kopii zapasowych      |
| 1544 | die Wiederherstellung | recovery / restoration | odzyskiwanie / przywracanie     |
| 1545 | das Dateisystem       | file system            | system plików                   |
| 1546 | das Verzeichnis       | directory              | katalog                         |
| 1547 | der Dateipfad         | file path              | ścieżka do pliku                |
| 1548 | die Dateierweiterung  | file extension         | rozszerzenie pliku              |
| 1549 | die Befehlszeile      | command line           | wiersz poleceń                  |
| 1550 | der Befehl            | command                | polecenie                       |
| 1551 | die IP-Adresse        | IP address             | adres IP                        |
| 1552 | der Router            | router                 | router                          |
| 1553 | die Bandbreite        | bandwidth              | przepustowość / szerokość pasma |
| 1554 | die Latenz            | latency                | opóźnienie                      |
| 1555 | die Datenübertragung  | data transmission      | transmisja danych               |
| 1556 | das Netzwerkprotokoll | network protocol       | protokół sieciowy               |
| 1557 | die Domäne            | domain                 | domena                          |
| 1558 | der Browser           | browser                | przeglądarka internetowa        |
| 1559 | die Cloud             | cloud                  | chmura obliczeniowa             |
| 1560 | das Rechenzentrum     | data center            | centrum danych                  |

***


**79. How do acknowledgment deadlines and message redelivery work in Pub/Sub?**

The acknowledgement deadline defines how long Pub/Sub waits for a subscriber to acknowledge a delivered message.

If the subscriber successfully processes the message, it sends an acknowledgment. If the acknowledgment deadline expires
or the subscriber negatively acknowledges the message, Pub/Sub can redeliver it.

Since Pub/Sub cannot determine whether the business operation succeeded or the acknowledgment was lost, consumers should
implement idempotent processing.

For long-running operations, pull subscribers can extend acknowledgment deadlines using lease management. The high-level
Java client provides automatic deadline extensions.

I would acknowledge messages only after successful business processing and configure exponential backoff and a dead-letter
topic to handle repeated processing failures.

**Key exam cheat sheet.**

| Exam keyword                    | Think of             |
|---------------------------------|----------------------|
| Default ACK deadline            | 10 seconds           |
| Maximum configured ACK deadline | 600 seconds          |
| Long-running processing         | Leas management      |
| Deadline extension              | ModifyAckDeadline    |
| Negative acknowledgment         | NACK                 |
| Missing acknowledgment          | Redelivery           |
| Repeated transient failure      | Exponential backoff  |
| Poison messages                 | Dead-letter topic    |
| Concurrent duplicate processing | Atomic deduplication |
| Successful business transaction | ACK afterward        |

> Key exam takeaway: An acknowledgment deadline is a delivery lease, not a business transaction timeout. Extending the
lease reduces unnecessary redeliveries, but only idempotent consumer design protects against duplicate business operations.

## TOP 1561–1580

| Nr   | Niemiecki                | Angielski                    | Polski                     |
|------|--------------------------|------------------------------|----------------------------|
| 1561 | die Infrastruktur        | infrastructure               | infrastruktura             |
| 1562 | die Virtualisierung      | virtualization               | wirtualizacja              |
| 1563 | der Container            | container                    | kontener                   |
| 1564 | die Skalierbarkeit       | scalability                  | skalowalność               |
| 1565 | die Verfügbarkeit        | availability                 | dostępność                 |
| 1566 | die Ausfallsicherheit    | fault tolerance / resilience | odporność na awarie        |
| 1567 | die Cybersicherheit      | cybersecurity                | cyberbezpieczeństwo        |
| 1568 | die Verschlüsselung      | encryption                   | szyfrowanie                |
| 1569 | die Authentifizierung    | authentication               | uwierzytelnianie           |
| 1570 | die Autorisierung        | authorization                | autoryzacja                |
| 1571 | die Zugriffsberechtigung | access permission            | uprawnienie dostępu        |
| 1572 | die Firewall             | firewall                     | zapora sieciowa            |
| 1573 | die Schwachstelle        | vulnerability / weakness     | podatność / słaby punkt    |
| 1574 | die Schadsoftware        | malware                      | złośliwe oprogramowanie    |
| 1575 | der Datenschutz          | data protection              | ochrona danych             |
| 1576 | die Versionsverwaltung   | version control              | kontrola wersji            |
| 1577 | das Repository           | repository                   | repozytorium               |
| 1578 | der Zweig                | branch                       | gałąź                      |
| 1579 | die Entwicklungsumgebung | development environment      | środowisko programistyczne |
| 1580 | die Bereitstellung       | deployment / provisioning    | wdrożenie / udostępnianie  |

***


**80. What is the difference between message retention and subscription retention?**

Message retention determines how long Pub/Sub retains published messages. By default, a subscription retains unacknowledged
messages for seven days,with a configurable retention period of up to 31 days.

Pub/Sub also supports topic-level message retention and retention of acknowledged messages, allowing historical messages
to be replayed using the Seek API.

Subscription expiration, on the other hand, determines how long a subscription can remain inactive before Pub/Sub automatically
deletes the subscription resources. The default expiration period is 31 days.

For critical production workloads, I would configure message retention according to the expected outage recovery requirements
and consider disabling subscription expiration.

| Exam keyword                    | Think of               |
|---------------------------------|------------------------|
| Producer-consumer decoupling    | Pub/Sub                |
| Multiple idempotent consumers   | Separate subscriptions |
| Competing consumers             | Shared subscriptions   |
| Cloud Run event processing      | Push                   |
| Fine-grained flow control       | Pull                   |
| Default delivery guarantee      | At-least-once          |
| Exactly-once delivery           | Pull only              |
| Duplicate business operations   | Idempotency            |
| Default ACK deadline            | 10 seconds             |
| Long-running processing         | Lease management       |
| Default message retention       | 7 days                 |
| Maximum message retention       | 31 days                |
| Default subscription expiration | 31 days of inactivity  |
| Historical event replay         | Seek                   |
| Poison messages                 | Dead-letter topic      |

## TOP 1581–1600

| Nr   | Niemiecki                  | Angielski                    | Polski                     |
|------|----------------------------|------------------------------|----------------------------|
| 1581 | die Wartung                | maintenance                  | utrzymanie / konserwacja   |
| 1582 | die Fehlerbehebung         | troubleshooting / bug fixing | usuwanie błędów            |
| 1583 | der Komponententest        | component test               | test komponentu            |
| 1584 | der Integrationstest       | integration test             | test integracyjny          |
| 1585 | die Dokumentation          | documentation                | dokumentacja               |
| 1586 | die künstliche Intelligenz | artificial intelligence (AI) | sztuczna inteligencja (AI) |
| 1587 | das maschinelle Lernen     | machine learning (ML)        | uczenie maszynowe (ML)     |
| 1588 | das neuronale Netz         | neural network               | sieć neuronowa             |
| 1589 | das Sprachmodell           | language model               | model językowy             |
| 1590 | die Trainingsdaten         | training data                | dane treningowe            |
| 1591 | die Vorhersage             | prediction / forecast        | predykcja / przewidywanie  |
| 1592 | die Mustererkennung        | pattern recognition          | rozpoznawanie wzorców      |
| 1593 | die Datenanalyse           | data analysis                | analiza danych             |
| 1594 | programmieren              | to program / to code         | programować                |
| 1595 | kompilieren                | to compile                   | kompilować                 |
| 1596 | ausführen                  | to execute / to run          | wykonywać / uruchamiać     |
| 1597 | implementieren             | to implement                 | implementować / wdrażać    |
| 1598 | konfigurieren              | to configure                 | konfigurować               |
| 1599 | verschlüsseln              | to encrypt                   | szyfrować                  |
| 1600 | automatisieren             | to automate                  | automatyzować              |

***


## Field 4.2 — Reliability & Failure Handling.

**81. How would you implement retries with exponential backoff for a Pub/Sub consumer?**

I would configure the Pub/Sub subscription with an exponential backoff retry policy and appropriate minimum and maximum
retry delays.

For application-level retries, I would introduce jitter to prevent synchronized retry attempts.

I would acknowledge messages only after successful processing, ensure consumer idempotency, and configure a dead-letter
topic to handle repeatedly failing messages.

> Key exam takeaway: Prefer Pub/Sub's managed retry policy over custom retry implementations when it satisfies your
requirements.

| Exam keyword                 | Think of                     |
|------------------------------|------------------------------|
| Transient failure            | Retry                        |
| Increasing retry intervals   | Exponential backoff          |
| Synchronized retries         | Jitter                       |
| Thundering herd problem      | Exponential backoff + jitter |
| Pub/Sub managed retries      | Subscription retry policy    |
| Permanent processing failure | Dead-letter topic            |
| Duplicate processing         | Idempotency                  |
| Excessive retry attempts     | Retry amplification          |

## TOP 1601–1620

| Nr   | Niemiecki         | Angielski               | Polski                   |
|------|-------------------|-------------------------|--------------------------|
| 1601 | das Recht         | law / right             | prawo / uprawnienie      |
| 1602 | das Gesetz        | law / statute           | ustawa / prawo           |
| 1603 | die Verfassung    | constitution            | konstytucja              |
| 1604 | die Vorschrift    | regulation / rule       | przepis                  |
| 1605 | die Verordnung    | ordinance / regulation  | rozporządzenie           |
| 1606 | die Regel         | rule                    | reguła / zasada          |
| 1607 | die Pflicht       | duty / obligation       | obowiązek                |
| 1608 | die Gerechtigkeit | justice / fairness      | sprawiedliwość           |
| 1609 | das Gericht       | court                   | sąd                      |
| 1610 | der Richter       | judge                   | sędzia                   |
| 1611 | der Rechtsanwalt  | lawyer / attorney       | adwokat / prawnik        |
| 1612 | der Staatsanwalt  | public prosecutor       | prokurator               |
| 1613 | der Zeuge         | witness                 | świadek                  |
| 1614 | der Angeklagte    | defendant / accused     | oskarżony                |
| 1615 | das Urteil        | judgment / verdict      | wyrok                    |
| 1616 | die Klage         | lawsuit / legal action  | pozew / skarga           |
| 1617 | der Beweis        | evidence / proof        | dowód                    |
| 1618 | das Verfahren     | procedure / proceedings | procedura / postępowanie |
| 1619 | die Straftat      | criminal offense        | przestępstwo             |
| 1620 | die Strafe        | punishment / penalty    | kara                     |

***


**82. What is a dead-letter topic, and when should it be used?**

A dead-letter topic is a Pub/Sub topic used to isolate messages that repeatedly fail processing after a configured number
of delivery attempts.

It prevents continuous retries of problematic messages and enables troubleshooting, auditing and subsequent reprocessing
after the underlying issue has been resolved.

| Exam keyword                         | Think of                     |
|--------------------------------------|------------------------------|
| Repeated processing failures         | Dead-letter topic            |
| Poison message                       | Permanent processing failure |
| Maximum delivery attempts            | 5-100, approximate           |
| Temporary failure                    | Exponential backoff          |
| Failed message investigation         | Dead-letter subscription     |
| Recovery after bug fix               | Republishing                 |
| Dead-letter forwarding               | Pub/Sub service agent IAM    |
| Duplicate processing during recovery | Idempotency                  |

## TOP 1621–1640

| Nr   | Niemiecki            | Angielski                    | Polski                          |
|------|----------------------|------------------------------|---------------------------------|
| 1621 | das Verbrechen       | crime                        | zbrodnia / poważne przestępstwo |
| 1622 | der Diebstahl        | theft                        | kradzież                        |
| 1623 | der Betrug           | fraud                        | oszustwo                        |
| 1624 | die Haftung          | liability                    | odpowiedzialność prawna         |
| 1625 | das Eigentum         | property / ownership         | własność                        |
| 1626 | die Verwaltung       | administration               | administracja                   |
| 1627 | die Behörde          | public authority             | urząd / organ administracji     |
| 1628 | das Amt              | office / public office       | urząd / stanowisko urzędowe     |
| 1629 | der Beamte           | civil servant                | urzędnik państwowy              |
| 1630 | das Rathaus          | town hall / city hall        | ratusz                          |
| 1631 | die Gemeinde         | municipality / community     | gmina / wspólnota               |
| 1632 | das Bürgeramt        | citizens' services office    | urząd obsługi obywateli         |
| 1633 | das Standesamt       | registry office              | urząd stanu cywilnego           |
| 1634 | die Ausländerbehörde | immigration office           | urząd do spraw cudzoziemców     |
| 1635 | der Antrag           | application / formal request | wniosek                         |
| 1636 | das Formular         | form                         | formularz                       |
| 1637 | die Unterschrift     | signature                    | podpis                          |
| 1638 | der Stempel          | stamp                        | pieczęć / stempel               |
| 1639 | die Bescheinigung    | certificate / confirmation   | zaświadczenie                   |
| 1640 | die Genehmigung      | approval / permit            | zezwolenie / pozwolenie         |

***


**83. How would you implement an idempotent Pub/Sub consumer using Spring Boot and Cloud SQL?**

I would implement an idempotent consumer using a unique business event ID and a Cloud SQL table storing processed events.

Using Spring's `@Transactional`, I would atomically register the event ID and execute the business operation within the
same transaction.

Duplicate events would be skipped, and messages would be acknowledged only after a successful transaction commit.

| Exam keyword                    | Think of                                   |
|---------------------------------|--------------------------------------------|
| Duplicate messages              | Idempotent Consumer Pattern                |
| Idempotency key                 | Stable business event ID                   |
| Persistent deduplication        | Inbox Pattern                              |
| Concurrent duplicate processing | Unique database constraint                 |
| Atomic processing               | `@Transactional`                           |
| Race condition                  | Atomic insert instead of check-then-insert |
| Successful database commit      | ACK afterward                              |
| Reliable event publishing       | Transactional Outbox Pattern               |
| Exactly-once business effect    | Atomic deduplication + business operation  |

> Key exam takeaway: An idempotency key identifies duplicates; an atomic database transition prevents their effects.

## TOP 1641–1660

| Nr   | Niemiecki               | Angielski                           | Polski                                  |
|------|-------------------------|-------------------------------------|-----------------------------------------|
| 1641 | die Erlaubnis           | permission                          | pozwolenie                              |
| 1642 | der Nachweis            | proof / supporting evidence         | potwierdzenie / dokument poświadczający |
| 1643 | die Urkunde             | official certificate / deed         | akt / dokument urzędowy                 |
| 1644 | der Personalausweis     | identity card                       | dowód osobisty                          |
| 1645 | der Reisepass           | passport                            | paszport                                |
| 1646 | der Führerschein        | driving license                     | prawo jazdy                             |
| 1647 | die Staatsangehörigkeit | nationality / citizenship           | obywatelstwo                            |
| 1648 | der Wohnsitz            | place of residence                  | miejsce zamieszkania                    |
| 1649 | die Meldebescheinigung  | residence registration certificate  | zaświadczenie o zameldowaniu            |
| 1650 | der Aufenthaltstitel    | residence permit / residence status | tytuł pobytowy / zezwolenie na pobyt    |
| 1651 | der Staat               | state                               | państwo                                 |
| 1652 | die Regierung           | government                          | rząd                                    |
| 1653 | das Parlament           | parliament                          | parlament                               |
| 1654 | der Bundestag           | German federal parliament           | niemiecki parlament federalny           |
| 1655 | der Bundesrat           | Federal Council                     | Rada Federalna Niemiec                  |
| 1656 | das Bundesland          | federal state                       | kraj związkowy / land                   |
| 1657 | das Ministerium         | ministry                            | ministerstwo                            |
| 1658 | der Minister            | minister                            | minister                                |
| 1659 | der Bundeskanzler       | federal chancellor                  | kanclerz federalny                      |
| 1660 | der Präsident           | president                           | prezydent / przewodniczący              |

***


**84. What happens when a Pub/Sub subscriber processes a message successfully but crashes before acknowledging it?**

If a subscriber crashes after successful processing but before acknowledging the message, Pub/Sub can redeliver it after
the acknowledgment deadline expires.

To prevent duplicate business operations, I would implement an idempotent consumer using a stable event ID and a processed
event table.

The event registration and business operation should be committed atomically. Upon redelivery, the consumer detects the
duplicate, skips processing and acknowledges the message.

| Exam keyword               | Think of                    |
|----------------------------|-----------------------------|
| Crash before ACK           | Message redelivery          |
| Missing acknowledgment     | ACK deadline expiration     |
| Redelivery responsibility  | Pub/Sub, not publisher      |
| Duplicate payment          | Idempotency                 |
| Processed events table     | Inbox Pattern               |
| Atomic deduplication       | `@Transactional`            |
| Previously processed event | Skip processing and ACK     |
| External payment API       | Provider idempotency key    |
| Exactly-once delivery      | Not exactly-once processing |

## TOP 1661–1680

| Nr   | Niemiecki              | Angielski               | Polski                                |
|------|------------------------|-------------------------|---------------------------------------|
| 1661 | der Bürgermeister      | mayor                   | burmistrz / prezydent miasta          |
| 1662 | der Abgeordnete        | member of parliament    | poseł / deputowany                    |
| 1663 | die Partei             | political party         | partia polityczna                     |
| 1664 | die Opposition         | opposition              | opozycja                              |
| 1665 | die Koalition          | coalition               | koalicja                              |
| 1666 | die Demokratie         | democracy               | demokracja                            |
| 1667 | die Politik            | politics / policy       | polityka                              |
| 1668 | die Wahl               | election / choice       | wybory / wybór                        |
| 1669 | die Stimme             | vote / voice            | głos                                  |
| 1670 | die Mehrheit           | majority                | większość                             |
| 1671 | die Minderheit         | minority                | mniejszość                            |
| 1672 | die Abstimmung         | vote / voting           | głosowanie                            |
| 1673 | die Reform             | reform                  | reforma                               |
| 1674 | die Menschenrechte     | human rights            | prawa człowieka                       |
| 1675 | die Gleichberechtigung | equal rights            | równouprawnienie                      |
| 1676 | die Bevölkerung        | population              | ludność / populacja                   |
| 1677 | der Bürger             | citizen                 | obywatel                              |
| 1678 | der Einwohner          | resident / inhabitant   | mieszkaniec                           |
| 1679 | die Gemeinschaft       | community               | wspólnota / społeczność               |
| 1680 | die Öffentlichkeit     | public / general public | opinia publiczna / ogół społeczeństwa |

***


**85. How would you detect and handle poison messages without blocking normal processing?**

I would detect poison messages through schema validation, exception handling and monitoring repeated processing failures.

I would configure a Pub/Sub dead-letter topic to isolate messages after a limited number of delivery attempts, allowing
normal messages to continue processing.

Failed messages could then be investigated and reprocessed after the underlying issue is resolved.

| Exam keyword               | Think of                      |
|----------------------------|-------------------------------|
| Poison message             | Persistent processing failure |
| Invalid payload            | Schema validation             |
| Transient failure          | Exponential backoff           |
| Permanent failure          | Dead-letter topic             |
| Repeated delivery failures | Maximum delivery attempts     |
| Blocked consumer threads   | Bounded retries               |
| Failed message monitoring  | Cloud Monitoring              |
| Recovery after bug fix     | Republishing                  |
| Safe reprocessing          | Idempotency                   |

## TOP 1681–1700

| Nr   | Niemiecki                | Angielski                           | Polski                          |
|------|--------------------------|-------------------------------------|---------------------------------|
| 1681 | die Integration          | integration                         | integracja                      |
| 1682 | die Migration            | migration                           | migracja                        |
| 1683 | die Einwanderung         | immigration                         | imigracja                       |
| 1684 | die Auswanderung         | emigration                          | emigracja                       |
| 1685 | der Flüchtling           | refugee                             | uchodźca                        |
| 1686 | die Armut                | poverty                             | ubóstwo / bieda                 |
| 1687 | die Ungleichheit         | inequality                          | nierówność                      |
| 1688 | die Diskriminierung      | discrimination                      | dyskryminacja                   |
| 1689 | die Toleranz             | tolerance                           | tolerancja                      |
| 1690 | die Solidarität          | solidarity                          | solidarność                     |
| 1691 | das Ehrenamt             | voluntary position / volunteer work | funkcja społeczna / wolontariat |
| 1692 | die Spende               | donation                            | darowizna / datek               |
| 1693 | die Polizei              | police                              | policja                         |
| 1694 | die Feuerwehr            | fire brigade / fire department      | straż pożarna                   |
| 1695 | genehmigen               | to approve / to authorize           | zatwierdzać / zezwalać          |
| 1696 | unterschreiben           | to sign                             | podpisywać                      |
| 1697 | beglaubigen              | to certify / to authenticate        | uwierzytelniać / poświadczać    |
| 1698 | verurteilen              | to convict / to condemn             | skazywać / potępiać             |
| 1699 | verstoßen gegen (+ Akk.) | to violate / to infringe            | naruszać / łamać przepisy       |
| 1700 | gewährleisten            | to ensure / to guarantee            | zapewniać / gwarantować         |

***


## Field 4.3 — Ordering, Throughput & Scaling.

**86. How does message ordering work in Pub/Sub, and what limitations does it introduce?**

Pub/Sub supports message ordering through ordering keys. Messages published with the same ordering key in the same region
are delivered in the order Pub/Sub receives them when message is enabled on the subscription.

Ordering is not guaranteed across different keys. It introduces throughput limitations, potential head-of-line blocking
and reduced parallelism. Therefore, I would enable ordering only when required by business logic.

| Exam keyword                              | Think of                       |
|-------------------------------------------|--------------------------------|
| Pub/Sub default ordering                  | Not guaranteed                 |
| Sequential event processing               | Ordering key                   |
| Ordering across different keys            | Not guaranteed                 |
| Kafka ordering                            | Partition + offset             |
| Pub/Sub ordering                          | Ordering key                   |
| Publishing throughput per key             | 1 MB/s                         |
| Slow message blocking subsequent messages | Head-of-line blocking          |
| Overloaded ordering key                   | Hot key                        |
| Ordering and scalability                  | High-cardinality ordering keys |
| Ordered message redelivery                | Idempotent consumer            |

> Key exam takeaway: Enable ordering at the business entity level, not globally, to preserve parallelism and scalability.

## TOP 1701–1720

| Nr   | Niemiecki            | Angielski                  | Polski                |
|------|----------------------|----------------------------|-----------------------|
| 1701 | die Kultur           | culture                    | kultura               |
| 1702 | die Kunst            | art                        | sztuka                |
| 1703 | der Künstler         | artist                     | artysta               |
| 1704 | das Kunstwerk        | work of art                | dzieło sztuki         |
| 1705 | das Museum           | museum                     | muzeum                |
| 1706 | die Galerie          | gallery                    | galeria               |
| 1707 | die Ausstellung      | exhibition                 | wystawa               |
| 1708 | das Gemälde          | painting                   | obraz / malowidło     |
| 1709 | die Zeichnung        | drawing                    | rysunek               |
| 1710 | die Skulptur         | sculpture                  | rzeźba                |
| 1711 | die Architektur      | architecture               | architektura          |
| 1712 | das Denkmal          | monument / memorial        | pomnik / zabytek      |
| 1713 | die Sehenswürdigkeit | tourist attraction / sight | atrakcja turystyczna  |
| 1714 | die Geschichte       | history / story            | historia / opowieść   |
| 1715 | die Tradition        | tradition                  | tradycja              |
| 1716 | der Brauch           | custom                     | zwyczaj / obyczaj     |
| 1717 | das Kulturerbe       | cultural heritage          | dziedzictwo kulturowe |
| 1718 | die Epoche           | era / epoch                | epoka                 |
| 1719 | der Stil             | style                      | styl                  |
| 1720 | die Kreativität      | creativity                 | kreatywność           |

***


**87. How would you scale a Java Pub/Sub consumer to process millions of messages per day?**

I would horizontally scale multiple Java consumer instances sharing the same Pub/Sub subscription.

For pull subscriptions, I would use StreamingPull and configure flow control and processing concurrency.

I would monitor subscription backlog and message age to drive autoscaling while ensuring that downstream systems have
sufficient capacity. Consumers should also support idempotent processing.

| Kafka                                             | Pub/Sub                                   |
|---------------------------------------------------|-------------------------------------------|
| Consumer group                                    | Shared subscription                       |
| Explicit partitions                               | Managed infrastructure                    |
| Partition-based parallelism                       | Concurrent message delivery               |
| Offset management                                 | Message acknowledgment                    |
| Partition count limits active consumers per group | No equivalent partition-count restriction |

| Exam keyword                      | Think of            |
|-----------------------------------|---------------------|
| Horizontal consumer scaling       | Shared subscription |
| High-throughput pull consumer     | StreamingPull       |
| Growing message backlog           | Autoscaling         |
| Oldest unacknowledged message age | Processing delay    |
| Consumer overload                 | Flow control        |
| Processing parallelism            | Thread pool         |
| Downstream bottleneck             | Backpressure        |
| Serverless autoscaling            | Cloud Run + push    |
| Duplicate processing              | Idempotency         |
| Partition and offset management   | Kafka, not Pub/Sub  |

## TOP 1721–1740

| Nr   | Niemiecki       | Angielski             | Polski                    |
|------|-----------------|-----------------------|---------------------------|
| 1721 | die Fantasie    | imagination / fantasy | wyobraźnia / fantazja     |
| 1722 | die Inspiration | inspiration           | inspiracja                |
| 1723 | malen           | to paint              | malować                   |
| 1724 | zeichnen        | to draw               | rysować                   |
| 1725 | gestalten       | to design / to shape  | projektować / kształtować |
| 1726 | die Musik       | music                 | muzyka                    |
| 1727 | das Lied        | song                  | piosenka / pieśń          |
| 1728 | die Melodie     | melody                | melodia                   |
| 1729 | der Rhythmus    | rhythm                | rytm                      |
| 1730 | der Ton         | tone / sound          | ton / dźwięk              |
| 1731 | der Klang       | sound / resonance     | brzmienie                 |
| 1732 | das Instrument  | instrument            | instrument                |
| 1733 | die Gitarre     | guitar                | gitara                    |
| 1734 | das Klavier     | piano                 | fortepian / pianino       |
| 1735 | die Geige       | violin                | skrzypce                  |
| 1736 | das Schlagzeug  | drum kit / drums      | perkusja                  |
| 1737 | der Sänger      | singer                | piosenkarz / wokalista    |
| 1738 | der Musiker     | musician              | muzyk                     |
| 1739 | der Komponist   | composer              | kompozytor                |
| 1740 | das Orchester   | orchestra             | orkiestra                 |

***


**88. What is backpressure, and how can it be managed in an event-driven application?**

Backpressure is a mechanism that regulates message consumption when incoming traffic exceeds consumer processing capacity.

In Pub/Sub, I would implement backpressure using subscriber flow control, bounded processing concurrency and backlog-based
autoscaling.

Unprocessed messages remain buffered in Pub/Sub within the retention period. I would also use circuit breakers and
exponential backoff to protect unhealthy downstream dependency.

| Exam keyword                     | Think of                          |
|----------------------------------|-----------------------------------|
| Producer faster than consumer    | Backpressure                      |
| Outstanding message limit        | Flow control                      |
| Memory exhaustion                | Outstanding bytes limit           |
| Unhealthy downstream service     | Circuit breaker                   |
| Temporary dependency failure     | Exponential backoff               |
| Growing backlog                  | Capacity mismatch                 |
| Processing delay                 | Oldest unacknowledged message age |
| Insufficient processing capacity | Horizontal scaling                |
| Buffering duration               | Message retention                 |

> Key exam takeaway: Backpressure protects consumers from overload, but it does not solve a sustained throughput mismatch.

## TOP 1741–1760

| Nr   | Niemiecki          | Angielski                | Polski             |
|------|--------------------|--------------------------|--------------------|
| 1741 | der Chor           | choir                    | chór               |
| 1742 | die Band           | band                     | zespół muzyczny    |
| 1743 | das Konzert        | concert                  | koncert            |
| 1744 | das Festival       | festival                 | festiwal           |
| 1745 | die Bühne          | stage                    | scena              |
| 1746 | das Publikum       | audience                 | publiczność        |
| 1747 | der Auftritt       | performance / appearance | występ             |
| 1748 | der Applaus        | applause                 | oklaski            |
| 1749 | singen             | to sing                  | śpiewać            |
| 1750 | komponieren        | to compose               | komponować         |
| 1751 | das Kino           | cinema / movie theater   | kino               |
| 1752 | der Film           | film / movie             | film               |
| 1753 | die Serie          | series                   | serial / seria     |
| 1754 | die Folgeepisode   | subsequent episode       | kolejny odcinek    |
| 1755 | die Staffel        | season                   | sezon serialu      |
| 1756 | der Schauspieler   | actor                    | aktor              |
| 1757 | die Schauspielerin | actress                  | aktorka            |
| 1758 | der Regisseur      | director                 | reżyser            |
| 1759 | das Drehbuch       | screenplay / script      | scenariusz filmowy |
| 1760 | die Handlung       | plot / action            | fabuła / akcja     |

***


**89. How would you monitor subscription backlog and processing latency?**

I would use Cloud Monitoring to track subscription backlog size, the oldest unacknowledged message age, acknowledgment
throughput and expired acknowledgment deadlines.

I would configure alerts based on processing latency requirements and use backlog metrics to drive consumer autoscaling.

Additionally, I would instrument the Java application to measure actual message processing latency and downstream performance.

**Key concept**

| Pub/Sub metric                | What it measures                             |
|-------------------------------|----------------------------------------------|
| `num_undelivered_messages`    | Number of unacknowledged messages            |
| `oldest_unacked_message_age`  | Age of the oldest unacknowledged message     |
| `ack_message_count`           | Acknowledged message count                   |
| `expired_ack_deadlines_count` | Expired acknowledged deadlines               |
| `push_request_count`          | Push delivery requests and response outcomes |

**How to interpret metrics**

| Observation                      | Potential cause                                 |
|----------------------------------|-------------------------------------------------|
| Backlog continuously increasing  | Insufficient processing capacity                |
| Oldest message age increasing    | Processing delays or stuck messages             |
| Frequent ACK deadline expiration | Slow processing or insufficient lease extension |
| Low CPU but growing backlog      | Downstream bottleneck                           |
| High push error rate             | Unhealthy subscriber endpoint                   |

**Key exam cheat sheet**

| Exam keyword                   | Think of                     |
|--------------------------------|------------------------------|
| Subscription backlog           | `num_undelivered_messages`   |
| Delayed messages               | `oldest_unacked_message_age` |
| Processing throughput          | ACK rate                     |
| Frequent redelivery            | Expired ACK deadlines        |
| Backlog-based autoscaling      | Cloud Monitoring metrics     |
| Application processing latency | Micrometer / OpenTelemetry   |
| Tail latency                   | p95 / p99                    |
| Growing backlog with low CPU   | Downstream bottleneck        |
| Proactive failure detection    | Alerting policy              |

> Key exam takeaway: Monitor both backlog size and message age. Backlog size indicates workload accumulation, while message
age indicates how long messages have remained unprocessed.

## TOP 1761–1780

| Nr   | Niemiecki            | Angielski                 | Polski                    |
|------|----------------------|---------------------------|---------------------------|
| 1761 | die Szene            | scene                     | scena                     |
| 1762 | die Rolle            | role                      | rola                      |
| 1763 | die Hauptfigur       | main character            | główna postać             |
| 1764 | die Komödie          | comedy                    | komedia                   |
| 1765 | das Drama            | drama                     | dramat                    |
| 1766 | der Krimi            | crime story / crime film  | kryminał                  |
| 1767 | der Dokumentarfilm   | documentary film          | film dokumentalny         |
| 1768 | der Zeichentrickfilm | animated cartoon          | film rysunkowy            |
| 1769 | der Untertitel       | subtitle                  | napis / napis dialogowy   |
| 1770 | die Synchronisation  | dubbing / synchronization | dubbing / synchronizacja  |
| 1771 | die Premiere         | premiere                  | premiera                  |
| 1772 | die Vorstellung      | performance / screening   | przedstawienie / seans    |
| 1773 | das Theater          | theater                   | teatr                     |
| 1774 | die Eintrittskarte   | admission ticket          | bilet wstępu              |
| 1775 | auftreten            | to perform / to appear    | występować / pojawiać się |
| 1776 | die Literatur        | literature                | literatura                |
| 1777 | der Schriftsteller   | writer / author           | pisarz                    |
| 1778 | der Autor            | author                    | autor                     |
| 1779 | der Roman            | novel                     | powieść                   |
| 1780 | das Gedicht          | poem                      | wiersz                    |

***


**90. What is the difference between at-least-once delivery and exactly-once delivery, and what are the practical limitations
of exactly-once processing?**

Pub/Sub provides at-least-once delivery by default, meaning messages may be delivered multiple times.

Exactly-once delivery is available for pull subscriptions and prevents redelivery after successful acknowledgment within
a region.

However, exactly-once delivery does not guarantee exactly-once business processing. I would implement consumer idempotency,
persistent deduplication and atomic database transactions to prevent duplicate business operations.

**Key exam cheat sheet**

| Exam keyword                  | Think of                              |
|-------------------------------|---------------------------------------|
| Default Pub/Sub guarantee     | At-least-once                         |
| Exactly-once delivery         | Pull subscriptions only               |
| Exactly-once guarantee scope  | Same region                           |
| Crash before ACK              | Possible redelivery                   |
| Duplicate publications        | Stable business event ID              |
| Persistent deduplication      | Inbox Pattern                         |
| Atomic business processing    | `@Transactional`                      |
| External side effects         | Provider idempotency key              |
| Exactly-once overhead         | Higher latency and quota requirements |
| Exactly-once business outcome | Application responsibility            |

> Key exam takeaway: Exactly-once delivery != exactly-once processing.

## TOP 1781–1800

| Nr   | Niemiecki            | Angielski                    | Polski                  |
|------|----------------------|------------------------------|-------------------------|
| 1781 | das Märchen          | fairy tale                   | baśń / bajka            |
| 1782 | das Kapitel          | chapter                      | rozdział                |
| 1783 | der Verlag           | publishing house             | wydawnictwo             |
| 1784 | die Veröffentlichung | publication / release        | publikacja / wydanie    |
| 1785 | die Zeitung          | newspaper                    | gazeta                  |
| 1786 | die Zeitschrift      | magazine / journal           | czasopismo              |
| 1787 | der Artikel          | article                      | artykuł                 |
| 1788 | die Überschrift      | headline / heading           | nagłówek                |
| 1789 | der Journalist       | journalist                   | dziennikarz             |
| 1790 | der Bericht          | report                       | raport / relacja        |
| 1791 | das Interview        | interview                    | wywiad                  |
| 1792 | die Presse           | press                        | prasa                   |
| 1793 | die Medien           | media                        | media                   |
| 1794 | das Fernsehen        | television                   | telewizja               |
| 1795 | das Radio            | radio                        | radio                   |
| 1796 | die Sendung          | broadcast / show             | audycja / program       |
| 1797 | die Unterhaltung     | entertainment / conversation | rozrywka / rozmowa      |
| 1798 | die Freizeit         | leisure / free time          | czas wolny              |
| 1799 | das Hobby            | hobby                        | hobby / zainteresowanie |
| 1800 | veröffentlichen      | to publish / to release      | publikować / wydawać    |

***


**91. When would you choose Cloud Tasks instead of Pub/Sub?**

I would choose Cloud Tasks when I need asynchronous execution of a specific task with explicit control over scheduling,
dispatch rate, concurrency and retries.

I would choose Pub/Sub for event-driven architectures where publishers and subscribers should remain decoupled and
multiple independent services may consume the same event.

Both services are fully managed and require idempotent processing.

**Key exam cheat sheet**

| Exam keyword                     | Think of    |
|----------------------------------|-------------|
| Scheduled task execution         | Cloud Tasks |
| Explicit endpoint invocation     | Cloud Tasks |
| Dispatch rate limiting           | Cloud Tasks |
| Maximum concurrent dispatches    | Cloud Tasks |
| Dispatch rate limiting           | Cloud Tasks |
| Maximum concurrent dispatches    | Cloud Tasks |
| Background HTTP task             | Cloud Tasks |
| Event distribution               | Pub/Sub     |
| Multiple independent subscribers | Pub/Sub     |
| Fan-out architecture             | Pub/Sub     |
| Publisher-consumer decoupling    | Pub/Sub     |
| Duplicate execution              | Idempotency |

> Key exam takeaway: Cloud Tasks is for executing commands; Pub/Sub is for distributing events. Choose based on communication
semantics, not infrastructure complexity.

## TOP 1801–1820

| Nr   | Niemiecki              | Angielski                         | Polski                                      |
|------|------------------------|-----------------------------------|---------------------------------------------|
| 1801 | berücksichtigen lassen | to allow to be taken into account | pozwalać na uwzględnienie                   |
| 1802 | begründen              | to justify / to give reasons      | uzasadniać                                  |
| 1803 | erläutern              | to explain / to elaborate         | objaśniać / wyjaśniać szczegółowo           |
| 1804 | verdeutlichen          | to clarify / to illustrate        | unaoczniać / wyjaśniać                      |
| 1805 | betonen                | to emphasize                      | podkreślać                                  |
| 1806 | hervorheben            | to highlight / to emphasize       | uwydatniać / wyróżniać                      |
| 1807 | erwähnen               | to mention                        | wspominać                                   |
| 1808 | hinweisen              | to point out / to indicate        | wskazywać / zwracać uwagę                   |
| 1809 | feststellen            | to establish / to determine       | stwierdzać / ustalać                        |
| 1810 | feststellen lassen     | to have something determined      | zlecać ustalenie czegoś                     |
| 1811 | nachweisen             | to demonstrate / to prove         | wykazywać / udowadniać                      |
| 1812 | widerlegen             | to refute / to disprove           | obalać / podważać                           |
| 1813 | hinterfragen           | to question critically            | kwestionować / poddawać krytycznej analizie |
| 1814 | bezwecken              | to aim at / to intend             | mieć na celu                                |
| 1815 | befürworten            | to support / to advocate          | popierać / opowiadać się za                 |
| 1816 | einwenden              | to object / to raise an objection | zgłaszać zastrzeżenie                       |
| 1817 | einräumen              | to concede / to admit             | przyznawać / dopuszczać                     |
| 1818 | zugeben                | to admit / to acknowledge         | przyznawać się / przyznawać                 |
| 1819 | bestreiten             | to deny / to dispute              | zaprzeczać / kwestionować                   |
| 1820 | voraussetzen           | to presuppose / to require        | zakładać / wymagać                          |

***


**92. What is Eventarc, and how does it simplify event routing?**

Eventarc is a fully managed event routing service that connects event producers to destinations such as Cloud Run and
Workflows.

It simplifies event-driven architectures by providing managed event delivery, filtering, authentication and standardized
CloudEvents without requiring custom integration infrastructure.

**Key exam cheat sheet**

| Exam keyword                           | Think of         |
|----------------------------------------|------------------|
| Automatic reaction to cloud events     | Eventarc         |
| Cloud Storage file uploaded            | Eventarc trigger |
| Event type filtering                   | Eventarc         |
| Standardized event format              | CloudEvents      |
| Audit log-based triggers               | Eventarc         |
| Underlying Eventarc Standard transport | Pub/Sub          |
| Duplicate event delivery               | Idempotency      |
| Multi-step orchestration               | Workflows        |
| Scheduled HTTP execution               | Cloud Tasks      |

> Key exam takeaway: Pub/Sub distributes messages; Eventarc connects event sources to destinations through managed triggers
and routing.

## TOP 1821–1840

| Nr   | Niemiecki     | Angielski                    | Polski                                 |
|------|---------------|------------------------------|----------------------------------------|
| 1821 | folgern       | to infer / to conclude       | wnioskować                             |
| 1822 | ableiten      | to derive / to deduce        | wyprowadzać / wnioskować               |
| 1823 | einschließen  | to include / to enclose      | obejmować / zawierać                   |
| 1824 | ausschließen  | to exclude / to rule out     | wykluczać                              |
| 1825 | rechtfertigen | to justify                   | usprawiedliwiać / uzasadniać           |
| 1826 | bewältigen    | to cope with / to overcome   | radzić sobie z / przezwyciężać         |
| 1827 | überwinden    | to overcome                  | pokonywać / przezwyciężać              |
| 1828 | meistern      | to master / to cope with     | opanowywać / radzić sobie              |
| 1829 | anstreben     | to strive for / to pursue    | dążyć do czegoś                        |
| 1830 | erzielen      | to achieve / to obtain       | osiągać / uzyskiwać                    |
| 1831 | fördern       | to promote / to foster       | wspierać / wspomagać rozwój            |
| 1832 | fordern       | to demand / to challenge     | żądać / stawiać wymagania              |
| 1833 | auffordern    | to request / to urge         | wzywać / nakłaniać                     |
| 1834 | vermitteln    | to convey / to mediate       | przekazywać / pośredniczyć             |
| 1835 | erwerben      | to acquire / to obtain       | nabywać / zdobywać                     |
| 1836 | aneignen      | to acquire / to appropriate  | przyswajać sobie / przywłaszczać sobie |
| 1837 | erweitern     | to expand / to extend        | rozszerzać / poszerzać                 |
| 1838 | vertiefen     | to deepen                    | pogłębiać                              |
| 1839 | verstärken    | to strengthen / to intensify | wzmacniać / nasilać                    |
| 1840 | verringern    | to decrease / to reduce      | zmniejszać                             |

***


**93. What is the purpose of Google Cloud Workflows, and how does it differ from application-level orchestration?**

Google Cloud Workflows is a fully managed serverless orchestration service that coordinates multiple services and APIs.

Unlike application-level orchestration, Workflows manages execution state, retries, branching and error handling without
requiring a dedicated orchestration application.

Business logic remains within individual services, while Workflows coordinates their execution.

| Exam keyword                         | Think of     |
|--------------------------------------|--------------|
| Multi-step service orchestration     | Workflows    |
| Sequential or parallel API calls     | Workflows    |
| Managed execution state              | Workflows    |
| Distributed transaction compensation | Saga Pattern |
| Event-based triggering               | Eventarc     |
| Scheduled HTTP task                  | Cloud Tasks  |
| Continuous integration               | Cloud Build  |
| Continuous delivery                  | Cloud Deploy |

> Key exam takeaway: Workflows coordinates services, Pub/Sub distributes events, and Eventarc routes events.

## TOP 1841–1860

| Nr   | Niemiecki            | Angielski                           | Polski                                |
|------|----------------------|-------------------------------------|---------------------------------------|
| 1841 | beschleunigen        | to accelerate                       | przyspieszać                          |
| 1842 | verzögern            | to delay                            | opóźniać                              |
| 1843 | beeinträchtigen      | to impair / to adversely affect     | pogarszać / negatywnie wpływać        |
| 1844 | gefährden            | to endanger / to jeopardize         | zagrażać / narażać                    |
| 1845 | gewährleisten lassen | to have something ensured           | zlecać zapewnienie czegoś             |
| 1846 | sicherstellen        | to ensure / to make sure            | zapewniać / upewniać się              |
| 1847 | bewahren             | to preserve / to retain             | zachowywać / chronić                  |
| 1848 | beseitigen           | to eliminate / to remove            | usuwać / eliminować                   |
| 1849 | verzichten müssen    | to have to do without               | musieć z czegoś zrezygnować           |
| 1850 | veranlassen          | to arrange / to cause / to initiate | zarządzać / powodować / inicjować     |
| 1851 | anspruchsvoll        | demanding / sophisticated           | wymagający / ambitny                  |
| 1852 | herausfordernd       | challenging                         | stanowiący wyzwanie                   |
| 1853 | umfangreich          | extensive / comprehensive           | obszerny / rozległy                   |
| 1854 | vielfältig           | diverse / varied                    | różnorodny                            |
| 1855 | vielseitig           | versatile / multifaceted            | wszechstronny / wielostronny          |
| 1856 | komplex              | complex                             | złożony / skomplikowany               |
| 1857 | kompliziert          | complicated                         | skomplikowany                         |
| 1858 | eindeutig            | unambiguous / clear                 | jednoznaczny                          |
| 1859 | mehrdeutig           | ambiguous                           | wieloznaczny / niejednoznaczny        |
| 1860 | nachvollziehbar      | comprehensible / understandable     | zrozumiały / możliwy do prześledzenia |

***


**94. How would you implement delayed processing or scheduled retries using Cloud Tasks?**

I would use Cloud Tasks and configure the task's scheduleTime for delayed execution.

For automatic retries, I would configure the queue's retry policy, including maximum attempts and exponential backoff
parameters.

The target Cloud Run endpoint should implement idempotent processing because Cloud Tasks provides at-lest-once delivery.

**Key exam cheat sheet**

| Exam keyword               | Think of                     |
|----------------------------|------------------------------|
| Execute task in 1- minutes | scheduleTime                 |
| Automatic retry            | Queue retry policy           |
| Exponential backoff        | minBackoff, maxBackoff       |
| Bounded retries            | maxAttempts                  |
| Successful execution       | HTTP 2xx                     |
| Duplicate execution        | Idempotency                  |
| Private Cloud Run endpoint | OIDC token + IAM             |
| Rate limiting              | Queue dispatch configuration |

> Key exam takeaway: Scheduling is configured per task, whereas retry behavior is configured per queue.

## TOP 1861–1880

| Nr   | Niemiecki         | Angielski                       | Polski                            |
|------|-------------------|---------------------------------|-----------------------------------|
| 1861 | überzeugend       | convincing / persuasive         | przekonujący                      |
| 1862 | glaubwürdig       | credible / trustworthy          | wiarygodny                        |
| 1863 | fragwürdig        | questionable / dubious          | wątpliwy / budzący zastrzeżenia   |
| 1864 | widersprüchlich   | contradictory / inconsistent    | sprzeczny / niespójny             |
| 1865 | zutreffend        | accurate / applicable           | trafny / zgodny z prawdą          |
| 1866 | angemessen        | appropriate / adequate          | odpowiedni / stosowny             |
| 1867 | unangemessen      | inappropriate / inadequate      | nieodpowiedni / niestosowny       |
| 1868 | erforderlich sein | to be required                  | być wymaganym                     |
| 1869 | unvermeidlich     | inevitable / unavoidable        | nieunikniony                      |
| 1870 | außergewöhnlich   | exceptional / extraordinary     | wyjątkowy / niezwykły             |
| 1871 | bemerkenswert     | remarkable / noteworthy         | godny uwagi                       |
| 1872 | erheblich         | considerable / substantial      | znaczny / istotny                 |
| 1873 | geringfügig       | minor / negligible              | nieznaczny / niewielki            |
| 1874 | ausschlaggebend   | decisive / determining          | rozstrzygający / decydujący       |
| 1875 | maßgeblich        | authoritative / crucial         | miarodajny / kluczowy             |
| 1876 | dementsprechend   | accordingly                     | odpowiednio / stosownie do tego   |
| 1877 | demzufolge        | consequently / therefore        | w konsekwencji / w związku z tym  |
| 1878 | folglich          | consequently / hence            | w konsekwencji / zatem            |
| 1879 | somit             | thus / therefore                | tym samym / zatem                 |
| 1880 | infolgedessen     | as a consequence / consequently | wskutek tego / w następstwie tego |

***


**95. What are the differences between orchestration and choreography in distributed systems?**

Orchestration uses a central coordinator to manage the execution sequence, service invocation and failure handling.

Choreography is a decentralized approach where independent services communicate through events and react according to
their own business logic.

In Google Cloud, I would use Workflows for orchestration and Pub/Sub or Eventarc for choreography.

**Key exam cheat sheet**

| Exam keyword                      | Think of                 |
|-----------------------------------|--------------------------|
| Central coordinator               | Orchestration            |
| Decentralized coordination        | Choreography             |
| Explicit execution sequence       | Workflows                |
| Independent event consumers       | Pub/Sub                  |
| Event routing                     | Eventarc                 |
| Distributed business transaction  | Saga Pattern             |
| Undo completed business operation | Compensating transaction |

## TOP 1881–1900

| Nr   | Niemiecki      | Angielski                       | Polski                                    |
|------|----------------|---------------------------------|-------------------------------------------|
| 1881 | demnach        | accordingly / therefore         | zatem / według tego                       |
| 1882 | hingegen       | by contrast / whereas           | natomiast / w przeciwieństwie do tego     |
| 1883 | dennoch        | nevertheless / nonetheless      | niemniej jednak / mimo to                 |
| 1884 | vielmehr       | rather / instead                | raczej / wręcz przeciwnie                 |
| 1885 | andernfalls    | otherwise                       | w przeciwnym razie                        |
| 1886 | andernorts     | elsewhere                       | gdzie indziej                             |
| 1887 | diesbezüglich  | in this regard                  | w tym zakresie / w tej kwestii            |
| 1888 | insofern       | insofar / to that extent        | o tyle / w tym zakresie                   |
| 1889 | inwiefern      | to what extent / in what way    | w jakim stopniu / pod jakim względem      |
| 1890 | gegebenenfalls | if necessary / where applicable | w razie potrzeby / ewentualnie            |
| 1891 | gegebenenorts  | at the given location           | w danym miejscu                           |
| 1892 | keineswegs     | by no means                     | bynajmniej / w żadnym wypadku             |
| 1893 | durchaus       | quite / certainly / indeed      | jak najbardziej / całkiem                 |
| 1894 | zweifellos     | undoubtedly                     | niewątpliwie / bez wątpienia              |
| 1895 | offensichtlich | obviously / evidently           | oczywiście / ewidentnie                   |
| 1896 | ausdrücklich   | explicitly / expressly          | wyraźnie / jednoznacznie                  |
| 1897 | ausschließlich | exclusively / solely            | wyłącznie                                 |
| 1898 | überwiegend    | predominantly / mostly          | przeważnie / w większości                 |
| 1899 | zunehmend      | increasingly                    | coraz bardziej / w coraz większym stopniu |
| 1900 | langfristig    | long-term / in the long run     | długoterminowy / długofalowo              |

***


## Field 4.5 — Follow-up Challenges.

**96. An order-processing system receives duplicate Pub/Sub messages. How would you prevent duplicate payments?**

I would  implement an idempotent consumer using the Inbox Pattern, stable business events identifiers and database-level
unique constraints.

For local operations, recording the processed event and updating business data should happen within the same atomic
transaction. The Pub/Sub message should be acknowledged only after successful processing.

For external payment operations, I would additionally use payment provider idempotency keys and persistent payment states
to prevent duplicate charges during retries and application failures.

**Key exam cheat sheet**

| Exam keyword                     | Think of                             |
|----------------------------------|--------------------------------------|
| Duplicate Pub/Sub messages       | Idempotent consumer                  |
| Duplicate business event         | Stable business event ID             |
| Persistent deduplication         | Inbox Pattern                        |
| Concurrent duplicate processing  | Unique constraint                    |
| Check-then-insert race condition | Atomic insert                        |
| Database consistency             | `@Transactional`                     |
| Successful database commit       | ACK message                          |
| External payment operation       | Provider idempotency key             |
| Unknown payment outcome          | Reconciliation                       |
| Exactly-once delivery            | Not exactly-once business processing |

> Key exam takeaway: Database-level deduplication protects local transactional operations. External side effects require
additional idempotency guarantees ar the external system level.

## TOP 1901–1920

| Nr   | Niemiecki           | Angielski                     | Polski                          |
|------|---------------------|-------------------------------|---------------------------------|
| 1901 | auf jeden Fall      | definitely / in any case      | w każdym razie / zdecydowanie   |
| 1902 | auf keinen Fall     | under no circumstances        | w żadnym wypadku                |
| 1903 | im Grunde genommen  | basically / fundamentally     | w gruncie rzeczy                |
| 1904 | im Allgemeinen      | generally / in general        | ogólnie rzecz biorąc            |
| 1905 | in der Regel        | as a rule / usually           | z reguły                        |
| 1906 | in der Tat          | indeed / in fact              | rzeczywiście / istotnie         |
| 1907 | im Prinzip          | in principle                  | w zasadzie                      |
| 1908 | im Voraus           | in advance                    | z wyprzedzeniem / z góry        |
| 1909 | im Nachhinein       | in hindsight / afterwards     | po fakcie / z perspektywy czasu |
| 1910 | im Laufe der Zeit   | over time                     | z biegiem czasu                 |
| 1911 | von Zeit zu Zeit    | from time to time             | od czasu do czasu               |
| 1912 | ab und zu           | now and then                  | od czasu do czasu               |
| 1913 | nach wie vor        | still / as before             | nadal / w dalszym ciągu         |
| 1914 | hin und wieder      | every now and then            | co jakiś czas                   |
| 1915 | früher oder später  | sooner or later               | prędzej czy później             |
| 1916 | früher als erwartet | earlier than expected         | wcześniej niż oczekiwano        |
| 1917 | nach und nach       | gradually / little by little  | stopniowo / krok po kroku       |
| 1918 | Schritt für Schritt | step by step                  | krok po kroku                   |
| 1919 | Tag für Tag         | day after day                 | dzień po dniu                   |
| 1920 | auf Dauer           | in the long run / permanently | na dłuższą metę / na stałe      |

***


**97. A subscriber receives messages out of order, causing inconsistent customer account balances.
How would you redesign the processing logic?**

I would enable Pub/Sub message ordering and use the customer account ID as the ordering key to preserve per-account
ordering while allowing parallel processing across accounts.

Additionally, I would introduce event sequence numbers, persistent deduplication and atomic database updates to detect
duplicates, missing events and out-of-order processing.

I would acknowledge messages only after successful processing or durable storage for deferred processing.

**Key exam cheat sheet**

| Exam keyword                     | Think of                       |
|----------------------------------|--------------------------------|
| Out-of-order Pub/Sub messages    | Ordering keys                  |
| Per-customer ordering            | Customer account ID            |
| Incorrect business event order   | Event sequence numbers         |
| Missing preceding event          | Event sequence numbers         |
| Concurrent balance updates       | Optimistic/pessimistic locking |
| Atomic balance modification      | Database transaction           |
| Duplicate events                 | Inbox Pattern                  |
| Global ordering bottleneck       | Reduced parallelism            |
| Distributed business transaction | Saga Pattern                   |
| Distributed atomic commit        | Two-Phase Commit               |

> Key exam takeaway: Message ordering, transactional consistency and distributed transaction management are three different
problems requiring different mechanisms.

## TOP 1921–1940

| Nr   | Niemiecki            | Angielski                              | Polski                                  |
|------|----------------------|----------------------------------------|-----------------------------------------|
| 1921 | vor allem            | above all / especially                 | przede wszystkim                        |
| 1922 | unter anderem        | among other things                     | między innymi                           |
| 1923 | unter Umständen      | possibly / under certain circumstances | w pewnych okolicznościach               |
| 1924 | je nach              | depending on                           | w zależności od                         |
| 1925 | so gut wie           | practically / almost                   | praktycznie / niemal                    |
| 1926 | keine Ahnung haben   | to have no idea                        | nie mieć pojęcia                        |
| 1927 | Bescheid wissen      | to be informed / to know               | wiedzieć / być poinformowanym           |
| 1928 | Bescheid geben       | to let someone know                    | dawać znać                              |
| 1929 | recht haben          | to be right                            | mieć rację                              |
| 1930 | unrecht haben        | to be wrong                            | nie mieć racji                          |
| 1931 | Glück haben          | to be lucky                            | mieć szczęście                          |
| 1932 | Pech haben           | to be unlucky                          | mieć pecha                              |
| 1933 | Lust auf etwas haben | to feel like something                 | mieć na coś ochotę                      |
| 1934 | es eilig haben       | to be in a hurry                       | spieszyć się                            |
| 1935 | es satt haben        | to be fed up                           | mieć czegoś dość                        |
| 1936 | sich Zeit nehmen     | to take one's time                     | poświęcić sobie czas / nie spieszyć się |
| 1937 | sich Mühe geben      | to make an effort                      | starać się / przykładać się             |
| 1938 | sich Sorgen machen   | to worry                               | martwić się                             |
| 1939 | sich Gedanken machen | to think something over                | zastanawiać się / rozmyślać             |
| 1940 | sich etwas merken    | to remember something                  | zapamiętywać coś                        |

*** 


**98. A Pub/Sub subscription accumulates millions of unacknowledged messages after a downstream database outage.
How would you recover safely?**

I would first verify that the downstream database has recovered and determine its sustainable processing capacity.

I would implement controlled backlog recovery using Pub/Sub subscriber flow control, bounded concurrency, connection
pool limits and gradual consumer scaling.

Additionally, I would ensure idempotent processing, configure exponential backoff and dead-letter handling, and verify
message retention limits.

I would monitor both subscription backlog and database health to adjust processing throughput without causing another outage.

**Key exam cheat sheet**

| Exam keyword                    | Think of                        |
|---------------------------------|---------------------------------|
| Recover after downstream outage | Gradular processing             |
| Consumer overload               | Flow control                    |
| Database overload               | Bounded concurrency             |
| Connection exhaustion           | HikariCP pool limits            |
| Repeated downstream failure     | Circuit breaker                 |
| Retry storm                     | Exponential backoff with jitter |
| Backlog recovery time           | Backlog / net throughput        |
| Risk of message expiration      | Message retention               |
| Duplicate processing            | Idempotency                     |
| Repeatedly failing messages     | Dead-letter topic               |
| Secondary system failure        | Cascading failure               |
| Recovery monitoring             | Cloud Monitoring                |

> Key exam takeaway: The objective is not to process the backlog as quickly as possible, but as quickly as the downstream
infrastructure can safely sustain.

## TOP 1941–1960

| Nr   | Niemiecki                     | Angielski                         | Polski                              |
|------|-------------------------------|-----------------------------------|-------------------------------------|
| 1941 | sich etwas vornehmen          | to intend to do something         | postanawiać coś zrobić              |
| 1942 | sich etwas überlegen          | to think something over           | przemyśleć coś                      |
| 1943 | in Ordnung sein               | to be all right                   | być w porządku                      |
| 1944 | außer Betrieb sein            | to be out of order                | być nieczynnym / niesprawnym        |
| 1945 | zur Verfügung stehen          | to be available                   | być do dyspozycji                   |
| 1946 | zur Verfügung stellen         | to make available                 | udostępniać / oddawać do dyspozycji |
| 1947 | in der Lage sein              | to be able to                     | być w stanie                        |
| 1948 | infrage kommen                | to be an option                   | wchodzić w grę                      |
| 1949 | eine Rolle spielen            | to play a role / to matter        | odgrywać rolę / mieć znaczenie      |
| 1950 | Wert auf etwas legen          | to attach importance to something | przywiązywać do czegoś wagę         |
| 1951 | die Nase voll haben           | to be fed up                      | mieć czegoś po dziurki w nosie      |
| 1952 | die Daumen drücken            | to keep one's fingers crossed     | trzymać kciuki                      |
| 1953 | den Kopf verlieren            | to lose one's head                | stracić głowę / panowanie nad sobą  |
| 1954 | einen kühlen Kopf bewahren    | to keep a cool head               | zachować zimną krew                 |
| 1955 | etwas im Kopf haben           | to have something in mind         | mieć coś w głowie                   |
| 1956 | auf dem Schlauch stehen       | to be unable to understand        | nie móc czegoś pojąć                |
| 1957 | nur Bahnhof verstehen         | to understand nothing at all      | kompletnie nic nie rozumieć         |
| 1958 | Tomaten auf den Augen haben   | to fail to see the obvious        | nie dostrzegać oczywistych rzeczy   |
| 1959 | um den heißen Brei herumreden | to beat around the bush           | owijać w bawełnę                    |
| 1960 | ins Schwarze treffen          | to hit the nail on the head       | trafić w sedno                      |

***


**99. You need to coordinate payment, inventory reservation, and shipment creation across three microservices.
Would you use a saga, Workflows, or another approach? Explain your decision.**

I would implement the Saga Pattern using Google Cloud Workflows as the central orchestrator.

Each microservice would execute its own local transaction. Workflows would coordinate service invocation, retries, error
handling and compensating operations if a subsequent step permanently fails.

I would also ensure idempotent operations and use the Transactional Outbox Pattern whenever reliable publication of business
events is required.

This approach provides eventual consistency without requiring distributed database transactions.

**Key exam cheat sheet**

| Exam keyword                               | Think of                 |
|--------------------------------------------|--------------------------|
| Distributed business transaction           | Saga Pattern             |
| Central saga coordinator                   | Workflows                |
| Event-driven sage                          | Pub/Sub choreography     |
| Undo completed business operation          | Compensating transaction |
| Atomic database update and event recording | Transactional Outbox     |
| Reliable event publication                 | Outbox relay             |
| Duplicate service invocation               | Idempotency              |
| Failed compensation                        | Retry and reconciliation |
| Consistency across microservices           | Eventual consistency     | 

> Key exam takeaway: Saga is an architectural pattern, Workflows is an orchestration service, and Transactional Outbox
is a reliability pattern. They are complementary solutions, not mutually exclusive alternatives.

## TOP 1961–1980

| Nr   | Niemiecki                              | Angielski                            | Polski                                          |
|------|----------------------------------------|--------------------------------------|-------------------------------------------------|
| 1961 | den Nagel auf den Kopf treffen         | to hit the nail on the head          | trafić w sedno                                  |
| 1962 | aus einer Mücke einen Elefanten machen | to make a mountain out of a molehill | robić z igły widły                              |
| 1963 | zwei Fliegen mit einer Klappe schlagen | to kill two birds with one stone     | upiec dwie pieczenie na jednym ogniu            |
| 1964 | die Katze aus dem Sack lassen          | to let the cat out of the bag        | wyjawić tajemnicę                               |
| 1965 | die Katze im Sack kaufen               | to buy a pig in a poke               | kupować kota w worku                            |
| 1966 | den Faden verlieren                    | to lose one's train of thought       | zgubić wątek                                    |
| 1967 | auf dem Holzweg sein                   | to be on the wrong track             | być w błędzie / iść złym tropem                 |
| 1968 | über den eigenen Schatten springen     | to overcome one's inhibitions        | przełamać własne opory                          |
| 1969 | ins kalte Wasser springen              | to jump in at the deep end           | rzucić się na głęboką wodę                      |
| 1970 | am Ball bleiben                        | to keep at it / to stay on the ball  | nie odpuszczać / wytrwale działać               |
| 1971 | die Ärmel hochkrempeln                 | to roll up one's sleeves             | zakasać rękawy                                  |
| 1972 | alles unter einen Hut bringen          | to juggle everything                 | pogodzić wszystko ze sobą                       |
| 1973 | jemandem unter die Arme greifen        | to lend someone a helping hand       | wyciągnąć do kogoś pomocną dłoń                 |
| 1974 | auf eigenen Beinen stehen              | to stand on one's own two feet       | stać na własnych nogach                         |
| 1975 | den Wald vor lauter Bäumen nicht sehen | to miss the forest for the trees     | nie dostrzegać całości przez nadmiar szczegółów |
| 1976 | meiner Meinung nach                    | in my opinion                        | moim zdaniem                                    |
| 1977 | meines Erachtens                       | in my view                           | według mnie / moim zdaniem                      |
| 1978 | aus meiner Sicht                       | from my perspective                  | z mojego punktu widzenia                        |
| 1979 | soweit ich weiß                        | as far as I know                     | o ile wiem                                      |
| 1980 | soweit ich mich erinnere               | as far as I remember                 | o ile pamiętam                                  |

***


**100. A Cloud Run service processes Pub/Sub push requests but frequently exceeds its request timeout.
How would you redesign the workload?**

I would first investigate the processing bottleneck using Cloud Monitoring and Cloud Trace.

If processing fits within the Pub/Sub acknowledgement deadline, I would optimize the application and adjust its timeout
configuration.

For genuinely long-running workloads, I would decouple message reception from execution using Cloud Run Jobs or another
asynchronous processing service.

I would acknowledge messages after reliable handoff, implement idempotent processing, and configure bounded retries,
dead-letter handling and execution monitoring.

**Choose the appropriate processing service**

| Workload                         | Recommended approach         |
|----------------------------------|------------------------------|
| Slightly exceeds current timeout | Optimize and adjust timeouts |
| Long-running finite computation  | Cloud Run Jobs               |
| Continuous message processing    | GKE with StreamingPull       |
| Large-scale data processing      | Dataflow                     |
| Controlled HTTP task execution   | Cloud Task                   |

**Key exam cheat sheet**

| Exam keyword                         | Think of                       |
|--------------------------------------|--------------------------------|
| Cloud Run request timeout            | Maximum 60 minutes             |
| Pub/Sub push acknowledgment deadline | Minimum 600 seconds            |
| Long-running finite workload         | Cloud Run Jobs                 |
| Continuous background processing     | StreamingPull on GKE           |
| Early acknowledgment                 | Reliable asynchronous handoff  |
| Duplicate execution                  | Idempotency                    |
| Repeated processing failures         | Dead-letter topic              |
| Performance bottleneck               | Cloud Monitoring / Cloud Trace |

> Key exam takeaway: Increasing timeouts is a configuration adjustment. Decoupling message reception from long-running
execution ius an architectural solution.

**Week 4 - Essential exam revision cheat sheet**

| Exam scenario                            | Think of                  |
|------------------------------------------|---------------------------|
| Asynchronous event distribution          | Pub/Sub                   |
| Multiple independent consumer            | Separate subscriptions    |
| Load balancing between consumers         | Shared subscription       |
| High-throughput pull consumption         | StreamingPull             |
| Serverless HTTP event consumer           | Pub/Sub push + Cloud Run  |
| Per-customer message ordering            | Ordering key              |
| Consumer overload                        | Flow control              |
| Growing subscription backlog             | Backlog-based autoscaling |
| Delayed task execution                   | Cloud Tasks               |
| Third-part API rate limiting             | Cloud Tasks               |
| React to Cloud Storage events            | Eventarc                  |
| Standardized event format                | CloudEvents               |
| Multi-step service coordination          | Workflows                 |
| Distributed business transaction         | Saga Pattern              |
| Undo completed operation                 | Compensation              |
| Reliable detabase-to-message publication | Transactional Outbox      |
| Persistent consumer deduplication        | Inbox Pattern             |
| Poison messages                          | Dead-letter topic         |
| Long-running asynchronous computation    | Cloud Run Jobs            |

## TOP 1981–2000

| Nr   | Niemiecki                    | Angielski                            | Polski                                 |
|------|------------------------------|--------------------------------------|----------------------------------------|
| 1981 | ehrlich gesagt               | frankly speaking / honestly          | szczerze mówiąc                        |
| 1982 | genau genommen               | strictly speaking                    | ściśle rzecz biorąc                    |
| 1983 | anders ausgedrückt           | in other words                       | inaczej mówiąc                         |
| 1984 | kurz gesagt                  | in short                             | krótko mówiąc                          |
| 1985 | mit anderen Worten           | in other words                       | innymi słowy                           |
| 1986 | was mich betrifft            | as far as I am concerned             | jeśli o mnie chodzi                    |
| 1987 | was das angeht               | as far as that is concerned          | jeśli o to chodzi                      |
| 1988 | es kommt darauf an           | it depends                           | to zależy                              |
| 1989 | es geht darum, dass ...      | the point is that ...                | chodzi o to, że ...                    |
| 1990 | davon ausgehen, dass ...     | to assume that ...                   | zakładać, że ...                       |
| 1991 | den Eindruck haben, dass ... | to have the impression that ...      | mieć wrażenie, że ...                  |
| 1992 | der Ansicht sein, dass ...   | to be of the opinion that ...        | być zdania, że ...                     |
| 1993 | etwas in Betracht ziehen     | to take something into consideration | brać coś pod uwagę                     |
| 1994 | etwas in Kauf nehmen         | to accept an undesirable consequence | godzić się na niepożądane konsekwencje |
| 1995 | etwas zur Kenntnis nehmen    | to take note of something            | przyjmować coś do wiadomości           |
| 1996 | etwas in Anspruch nehmen     | to make use of something             | korzystać z czegoś                     |
| 1997 | etwas zum Ausdruck bringen   | to express something                 | wyrażać coś                            |
| 1998 | etwas in die Tat umsetzen    | to put something into practice       | wcielać coś w życie                    |
| 1999 | den Überblick behalten       | to keep track of things              | zachowywać orientację w sytuacji       |
| 2000 | Übung macht den Meister      | practice makes perfect               | praktyka czyni mistrza                 |

***


# Week 5 — CI/CD, Containers & Deployment Strategies

Focus: Cloud Build, Artifact Registry, container optimization, automated testing, deployment, and rollback.

## Field 5.1 — Containerization & Java Runtime

**101. What are the best practices for containerizing a Spring Boot application for Cloud Run?**

I would containerize a Spring Boot application using a multi-stage Docker build, a lightweight runtime image and a non-root
user.

The application should be stateless, support graceful shutdown, use externalized configuration and listen on the port
provided by Cloud Run.

I would optimize startup time and JVM memory consumption, store secrets in Secret Manager, and publish versioned container
images to Artifact Registry.

**Key exam cheat sheet**

| Exam keyword                | Think of                          |
|-----------------------------|-----------------------------------|
| Large container image       | Multi-stage Docker build          |
| Container build caching     | Layered images                    |
| Container security          | Non-root user                     |
| Cold-start latency          | AOT / startup CPU boost           |
| Fast Java startup           | GraalVM native image              |
| Lazy bean initialization    | Deferred initialization cost      |
| Container memory exhaustion | JVM heap and native memory limits |
| Cloud Run port              | $PORT                             |
| Horizontal scaling          | Stateless application             |
| Sensitive configuration     | Secret Manager                    |
| Container image repository  | Artifact Registry                 |
| Instance termination        | Graceful shutdown                 |

> Memory phrase: Buld small, run stateless, start fast, limit memory, run non-root and externalize configuration.

> Key exam takeaway: Containerizing an application for Cloud Run requires optimizing both the container image and the
application runtime.

## TOP 2001–2020

| Nr   | Niemiecki        | Angielski                         | Polski                    |
|------|------------------|-----------------------------------|---------------------------|
| 2001 | der Haushalt     | household                         | gospodarstwo domowe       |
| 2002 | die Einrichtung  | furnishings / interior furnishing | wyposażenie / umeblowanie |
| 2003 | die Möbel        | furniture                         | meble                     |
| 2004 | der Sessel       | armchair                          | fotel                     |
| 2005 | das Regal        | shelf / shelving unit             | półka / regał             |
| 2006 | die Kommode      | chest of drawers                  | komoda                    |
| 2007 | die Schublade    | drawer                            | szuflada                  |
| 2008 | der Schreibtisch | desk                              | biurko                    |
| 2009 | der Nachttisch   | bedside table                     | stolik nocny              |
| 2010 | der Spiegel      | mirror                            | lustro                    |
| 2011 | der Teppich      | carpet / rug                      | dywan                     |
| 2012 | der Vorhang      | curtain                           | zasłona                   |
| 2013 | das Rollo        | roller blind                      | roleta                    |
| 2014 | das Kissen       | pillow / cushion                  | poduszka                  |
| 2015 | die Bettwäsche   | bed linen                         | pościel                   |
| 2016 | das Bettlaken    | bed sheet                         | prześcieradło             |
| 2017 | die Bettdecke    | duvet / blanket                   | kołdra                    |
| 2018 | die Matratze     | mattress                          | materac                   |
| 2019 | der Kleiderbügel | clothes hanger                    | wieszak na ubrania        |
| 2020 | die Garderobe    | coat rack / cloakroom             | wieszak / garderoba       |

***


**102. What is a multi-stage Docker build, and why is it useful for Java applications?**

A multi-stage Docker build uses multiple build stages within a single Dockerfile to separate compilation from application
execution.

For Java applications, the build stage contains the JDK, Maven and source code, while the final runtime stage contains
only the required Java runtime and complied application.

This reduces container image size, improves security and eliminates unnecessary build-time dependencies from production.

**Key exam takeaways**

| Exam keyword                       | Think of                          |
|------------------------------------|-----------------------------------|
| Multiple Docker build stages       | Multiple `FROM` instructions      |
| Separate compilation and execution | Multi-stage build                 |
| Transfer artifacts between stages  | `COPY --from=build`               |
| Java compilation                   | JDK                               |
| Java application execution         | JRE                               |
| Fast subsequent builds             | Docker layer caching              |
| Maven dependency caching           | Copy `pom.xml` before source code |
| Smaller attack surface             | Minimal runtime image             |
| Runtime memory optimization        | JVM configuration                 |

> Memory phrase: Build with everything, run with only what you need.

> Key exam takeaway: Multi-stage builds optimize the final image; layer caching optimizes the build process.

## TOP 2021–2040

| Nr   | Niemiecki          | Angielski                | Polski                           |
|------|--------------------|--------------------------|----------------------------------|
| 2021 | die Heizung        | heating / heating system | ogrzewanie                       |
| 2022 | der Heizkörper     | radiator                 | grzejnik                         |
| 2023 | die Klimaanlage    | air conditioning         | klimatyzacja                     |
| 2024 | der Ventilator     | fan                      | wentylator                       |
| 2025 | die Beleuchtung    | lighting                 | oświetlenie                      |
| 2026 | das Haushaltsgerät | household appliance      | urządzenie gospodarstwa domowego |
| 2027 | der Geschirrspüler | dishwasher               | zmywarka                         |
| 2028 | der Herd           | stove / cooker           | kuchenka                         |
| 2029 | der Backofen       | oven                     | piekarnik                        |
| 2030 | die Mikrowelle     | microwave                | mikrofalówka                     |
| 2031 | der Wasserkocher   | electric kettle          | czajnik elektryczny              |
| 2032 | die Kaffeemaschine | coffee machine           | ekspres do kawy                  |
| 2033 | der Toaster        | toaster                  | toster                           |
| 2034 | das Gefrierfach    | freezer compartment      | komora zamrażarki                |
| 2035 | die Gefriertruhe   | chest freezer            | zamrażarka skrzyniowa            |
| 2036 | der Staubsauger    | vacuum cleaner           | odkurzacz                        |
| 2037 | das Bügeleisen     | iron                     | żelazko                          |
| 2038 | das Bügelbrett     | ironing board            | deska do prasowania              |
| 2039 | der Wäschetrockner | tumble dryer             | suszarka bębnowa                 |
| 2040 | der Wäscheständer  | drying rack              | suszarka na pranie               |

***


**103. How would you optimize the size, startup time, and security of a Java container image?**

I would optimize container image size using multi-stage builds, minimal runtime images and by excluding unnecessary
dependencies.

To improve startup performance, I would consider Spring Boot lazy initialization, AOT compilation, GraalVM native images
and Cloud Run startup CPU boost.

For security, I would run the container as a non-root user, regularly update dependencies, scan images using Artifact
Analysis and enforce deployment policies using Binary Authorization.

Additionally, I would use dedicated service accounts with least-privilege IAM permissions and externalize sensitive
configuration using Secret Manager.

**Key exam cheat sheet**

| Exam keyword                     | Think of                  |
|----------------------------------|---------------------------|
| Large production image           | Multi-stage build         | 
| Minimal attack surface           | Distroless image          |
| Customized Java runtime          | jlink                     |
| Faster subsequent builds         | Layer caching             |
| Slow Spring Boot startup         | AOY / lazy initialization |
| Fast startup and low memory      | GraalVM native image      |
| JVM class-loading overhead       | CDS                       |
| Temporary startup CPU allocation | Startup CPU boost         |
| Avoid frequent cold starts       | Minimum instances         |
| Container process privileges     | Non-root user             |
| Google Cloud resource privileges | Least-privilege IAM       |
| Container vulnerabilities        | Artifact Analysis         |
| Trusted deployment enforcement   | Binary Authorization      |
| Embedded credentials             | Secret Manager            |

> Memory phrase: Build small, start fast, run non-root, scan vulnerabilities and deploy trusted images.

> Key exam takeaway: Image size, build speed, runtime memory, startup latency and security are separate optimization areas.
Improving one does not necessarily improve the others.

## TOP 2041–2060

| Nr   | Niemiecki            | Angielski            | Polski                   |
|------|----------------------|----------------------|--------------------------|
| 2041 | der Föhn             | hair dryer           | suszarka do włosów       |
| 2042 | die Badewanne        | bathtub              | wanna                    |
| 2043 | die Dusche           | shower               | prysznic                 |
| 2044 | das Waschbecken      | washbasin / sink     | umywalka                 |
| 2045 | der Wasserhahn       | tap / faucet         | kran                     |
| 2046 | der Abfluss          | drain                | odpływ                   |
| 2047 | das Handtuch         | towel                | ręcznik                  |
| 2048 | die Seife            | soap                 | mydło                    |
| 2049 | die Zahnbürste       | toothbrush           | szczoteczka do zębów     |
| 2050 | die Zahnpasta        | toothpaste           | pasta do zębów           |
| 2051 | die Hausarbeit       | housework            | prace domowe             |
| 2052 | die Reinigung        | cleaning             | czyszczenie / sprzątanie |
| 2053 | das Reinigungsmittel | cleaning product     | środek czyszczący        |
| 2054 | das Waschmittel      | laundry detergent    | środek do prania         |
| 2055 | das Spülmittel       | dishwashing liquid   | płyn do mycia naczyń     |
| 2056 | der Weichspüler      | fabric softener      | płyn do płukania tkanin  |
| 2057 | der Schwamm          | sponge               | gąbka                    |
| 2058 | der Lappen           | cleaning cloth / rag | ścierka / szmatka        |
| 2059 | der Besen            | broom                | miotła                   |
| 2060 | der Wischmopp        | mop                  | mop                      |

***


**104. What is the difference between building container images with Docker and Google Cloud Buildpacks?**

Dockerfile-based builds require developers to explicitly define container construction, including dependencies, base images
and runtime configuration.

Google Cloud Buildpacks automatically detect the application language and build requirements and produce a runnable OCI
container image without requiring a Dockerfile.

Google Cloud Buildpacks automatically detect the application language and build requirements and produce a runnable OCI
container image without requiring a Dockerfile.

I would choose Buildpacks for standardized applications to reduce maintenance effort and Dockerfiles when custom build
requirements or fine-grained container optimization are necessary.

**Key exam cheat sheet**

| Exam keyword                         | Think of                       |
|--------------------------------------|--------------------------------|
| Containerization without Docker      | Buildpacks                     |
| Automatic language detection         | Buildpacks                     |
| Source-to-container deployment       | `gcloud run deploy --source .` |
| Standardized container builds        | Buildpacks                     |
| Custom operating system dependencies | Dockerfile                     |
| Fine-grained image optimization      | Dockerfile                     |
| Managed build execution              | Cloud Build                    |
| Container image storage              | Artifact Registry              |
| Container vulnerability scanning     | Artifact Analysis              |
| Standard container image format      | OCI                            |

> Memory phrase: Dockerfile defines how to build; Buildpacks detect how to build.

> Key exam takeaway: Buildpacks simplify and standardize container construction, while Dockerfiles provide greater flexibility
and control. Both produce container images that can be deployed to Cloud Run.

## TOP 2061–2080

| Nr   | Niemiecki           | Angielski               | Polski                |
|------|---------------------|-------------------------|-----------------------|
| 2061 | der Eimer           | bucket                  | wiadro                |
| 2062 | die Kehrschaufel    | dustpan                 | szufelka              |
| 2063 | der Mülleimer       | rubbish bin / trash can | kosz na śmieci        |
| 2064 | der Müllbeutel      | rubbish bag / trash bag | worek na śmieci       |
| 2065 | der Staub           | dust                    | kurz                  |
| 2066 | der Schmutz         | dirt                    | brud                  |
| 2067 | der Fleck           | stain / spot            | plama                 |
| 2068 | die Wäsche          | laundry                 | pranie / bielizna     |
| 2069 | das Geschirr        | dishes / crockery       | naczynia              |
| 2070 | staubsaugen         | to vacuum               | odkurzać              |
| 2071 | fegen               | to sweep                | zamiatać              |
| 2072 | wischen             | to wipe / to mop        | wycierać / myć mopem  |
| 2073 | bügeln              | to iron                 | prasować              |
| 2074 | trocknen            | to dry                  | suszyć / schnąć       |
| 2075 | lüften              | to ventilate / to air   | wietrzyć              |
| 2076 | das Werkzeug        | tool                    | narzędzie             |
| 2077 | der Hammer          | hammer                  | młotek                |
| 2078 | der Schraubendreher | screwdriver             | śrubokręt             |
| 2079 | die Zange           | pliers                  | szczypce / kombinerki |
| 2080 | die Bohrmaschine    | drill                   | wiertarka             |

***


**105. How would you configure JVM memory limits and garbage collection for a Java application running in a
memory-constrained container?**

I would configure JVM heap limits using `-Xms` and `-Xmx` or container-aware percentage-based options such as `MaxRAMPercentage`.

I would reserve sufficient memory for non-heap components, including metaspace, thread stacks and native memory.

I would select an appropriate garbage collector based on memory constraints, CPU availability, throughput and latency
requirements.

Finally, I would validate the configuration through load testing, GC analysis and Cloud Monitoring metrics.

**Key exam cheat sheet**

| Exam keyword                    | Think of                         |
|---------------------------------|----------------------------------|
| Initial heap size               | `-Xms`                           |
| Maximum heap size               | `-Xmx`                           |
| Container-aware JVM             | UseContainerSupport              |
| Dynamic heap sizing             | MaxRAMPercentage                 |
| Non-heap memory                 | Metaspace, stacks, native memory |
| Small heap and limited CPU      | Serial GC                        |
| Balanced throughput and latency | G1 GC                            |
| Low GC pause latency            | ZGC                              |
| Container memory limit exceeded | OOM kill                         |
| Garbage collection diagnostics  | GC logs / JFR                    |
| Memory configuration validation | Load testing                     |
| High request concurrency        | Increased memory consumption     |

> Memory phrase: Limit the heap, reserve native memory, select the GC and benchmark under load.

> Key exam takeaway: JVM heap size is not total container memory consumption.

| Optimization objective        | Primary mechanism                     |
|-------------------------------|---------------------------------------|
| Smaller container image       | Multi-stage build, minimal base image |
| Faster container build        | Layer caching                         |
| Faster application startup    | AOT, CDS, GraalVM                     |
| Fewer cold starts             | Minimum instances                     |
| Lower runtime memory          | JVM configuration                     |
| Standardized container builds | Buildpacks                            |
| Container security            | Non-root user, vulnerability scanning |
| Trusted deployment            | Binary Authorization                  |

## TOP 2081–2100

| Nr   | Niemiecki         | Angielski                | Polski                  |
|------|-------------------|--------------------------|-------------------------|
| 2081 | der Akkuschrauber | cordless screwdriver     | wkrętarka akumulatorowa |
| 2082 | die Säge          | saw                      | piła                    |
| 2083 | die Schraube      | screw                    | śruba / wkręt           |
| 2084 | der Nagel         | nail                     | gwóźdź                  |
| 2085 | der Dübel         | wall plug / anchor       | kołek rozporowy         |
| 2086 | das Maßband       | measuring tape           | taśma miernicza         |
| 2087 | die Wasserwaage   | spirit level             | poziomica               |
| 2088 | die Leiter        | ladder                   | drabina                 |
| 2089 | der Klebstoff     | adhesive / glue          | klej                    |
| 2090 | das Klebeband     | adhesive tape            | taśma klejąca           |
| 2091 | der Pinsel        | paintbrush               | pędzel                  |
| 2092 | die Farbrolle     | paint roller             | wałek malarski          |
| 2093 | die Tapete        | wallpaper                | tapeta                  |
| 2094 | die Fliese        | tile                     | płytka / kafelek        |
| 2095 | die Renovierung   | renovation               | remont / renowacja      |
| 2096 | renovieren        | to renovate              | remontować / odnawiać   |
| 2097 | bohren            | to drill                 | wiercić                 |
| 2098 | schrauben         | to screw                 | przykręcać / wkręcać    |
| 2099 | kleben            | to glue / to stick       | kleić / przyklejać      |
| 2100 | montieren         | to assemble / to install | montować                |

***


**106. What is Cloud Build, and how does it fit into a CI/CD pipeline?**

Cloud Build is a fully managed build automation and continuous integration service that executes configurable build steps
defined in YAML or JSON.

It can automatically compile applications, execute tests, build container images and publish artifacts to Artifact Registry.

Cloud Build integrates with source code repositories through build triggers and can deploy applications directly or
integrate with Cloud Deploy for managed continuous delivery.

**Key exam cheat sheet**

| Exam keyword                       | Think of                  |
|------------------------------------|---------------------------|
| Managed build automation           | Cloud Build               |
| Build pipeline definition          | `cloudbuild.yaml`         |
| Automatic build after Git commit   | Build trigger             |
| Java compilation and testing       | Maven / Gradle build step |
| Container image creation           | Docker / Buildpacks       |
| Build environment isolation        | Container build steps     |
| Artifact storage                   | Artifact Registry         |
| Image vulnerability detection      | Artifact Analysis         |
| Build execution permissions        | Build service account     |
| Private network build requirements | Cloud Build private pools |
| Environment promotion              | Cloud Deploy              |
| Production deployment approval     | Cloud Deploy              |
| Trusted container deployment       | Binary Authorization      |

> Memory phrase: Cloud Build builds and tests, Artifact Registry stores, Cloud Deploy delivers, Cloud Run executes.

> Key exam takeaways: Cloud Build is a general-purpose CI/CD automation service, not just a Docker image builder.

## TOP 2101–2120

| Nr   | Niemiecki        | Angielski                | Polski               |
|------|------------------|--------------------------|----------------------|
| 2101 | das Lebensmittel | food product / foodstuff | artykuł spożywczy    |
| 2102 | die Zutat        | ingredient               | składnik             |
| 2103 | die Ernährung    | nutrition / diet         | odżywianie           |
| 2104 | das Mehl         | flour                    | mąka                 |
| 2105 | der Zucker       | sugar                    | cukier               |
| 2106 | das Salz         | salt                     | sól                  |
| 2107 | das Öl           | oil                      | olej                 |
| 2108 | das Olivenöl     | olive oil                | oliwa z oliwek       |
| 2109 | der Essig        | vinegar                  | ocet                 |
| 2110 | der Honig        | honey                    | miód                 |
| 2111 | die Sahne        | cream                    | śmietana / śmietanka |
| 2112 | der Joghurt      | yogurt                   | jogurt               |
| 2113 | der Quark        | quark / curd cheese      | twaróg               |
| 2114 | die Hefe         | yeast                    | drożdże              |
| 2115 | das Backpulver   | baking powder            | proszek do pieczenia |
| 2116 | die Haferflocken | rolled oats              | płatki owsiane       |
| 2117 | die Nudeln       | pasta / noodles          | makaron              |
| 2118 | die Marmelade    | jam / marmalade          | dżem / marmolada     |
| 2119 | die Wurst        | sausage                  | kiełbasa / wędlina   |
| 2120 | der Schinken     | ham                      | szynka               |

***


**107. How would you design a Cloud Build pipeline for a Spring Boot application deployed to Cloud Run?**

I would configure a Cloud Build trigger to compile and unit-test the Spring Boot application, build a container image and
publish it to Artifact Registry.

After security validation, I would deploy the image to a temporary Cloud Run test environment and execute integration and
end-to-end tests.

I would ensure cleanup regardless of the test result. If all quality gates pass, I would promote the same immutable container
image to production using Cloud Deploy, with appropriate approval and rollback mechanisms.

**Key exam cheat sheet**

| Exam keyword                      | Think of                    |
|-----------------------------------|-----------------------------|
| Automatic pipeline execution      | Cloud Build trigger         |
| Pipeline definition               | `cloudbuild.yaml`           |
| Compilation and unit testing      | Maven / Gradle              |
| Container creation                | Docker / Buildpacks         |
| Container image storage           | Artifact Registry           |
| Immutable artifact identification | Image digest                |
| Vulnerability detection           | Artifact Analysis           |
| Real environment testing          | Ephemeral Cloud Run service |
| Cleanup after failure             | `EXIT trap`                 |
| Orphaned test resources           | Scheduled cleanup           |
| Consistent environment promotion  | Build once, deploy many     |
| Production approval               | Cloud Deploy                |
| Deployment failure                | Rollback                    |

> Memory phrase: Trigger, build, test, package, scan, deploy, verify, clean up and promote.

> Key exam takeaway: Build once, test the actual artifact and promote the same immutable image across environments.
Never build an already validated artifact for production.

## TOP 2121–2140

| Nr   | Niemiecki       | Angielski            | Polski          |
|------|-----------------|----------------------|-----------------|
| 2121 | die Tomate      | tomato               | pomidor         |
| 2122 | die Gurke       | cucumber             | ogórek          |
| 2123 | die Karotte     | carrot               | marchew         |
| 2124 | die Zwiebel     | onion                | cebula          |
| 2125 | der Knoblauch   | garlic               | czosnek         |
| 2126 | die Paprika     | bell pepper          | papryka         |
| 2127 | der Kohl        | cabbage              | kapusta         |
| 2128 | der Blumenkohl  | cauliflower          | kalafior        |
| 2129 | der Brokkoli    | broccoli             | brokuł          |
| 2130 | der Spinat      | spinach              | szpinak         |
| 2131 | die Zucchini    | zucchini / courgette | cukinia         |
| 2132 | die Aubergine   | eggplant / aubergine | bakłażan        |
| 2133 | die Erbse       | pea                  | groch / groszek |
| 2134 | die Bohne       | bean                 | fasola          |
| 2135 | die Linse       | lentil               | soczewica       |
| 2136 | die Kichererbse | chickpea             | ciecierzyca     |
| 2137 | der Mais        | corn / maize         | kukurydza       |
| 2138 | der Kürbis      | pumpkin / squash     | dynia           |
| 2139 | der Sellerie    | celery / celeriac    | seler           |
| 2140 | die Rote Bete   | beetroot             | burak ćwikłowy  |

***


**108. What is Artifact Registry, and how would you securely manage container images?**

Artifact Registry is a fully managed Google Cloud service for storing and distributing container images and software packages.

I would secure repositories using dedicated service accounts and repository-level least-privilege IAM roles.

I would enable vulnerability scanning, enforce trusted deployment policies using Binary Authorization and reference
production images by immutable digests.

Additionally, I would configure cleanup policies to remove obsolete artifacts while retaining images required for rollback.

**Key exam cheat sheet**

| Exam keyword                    | Think of                    |
|---------------------------------|-----------------------------|
| Managed container image storage | Artifact Registry           |
| Private Maven repository        | Artifact Registry           |
| Repository-level access         | IAM                         |
| Pull container images           | Artifact Registry reader    |
| Push container images           | Artifact Registry Writer    |
| Identical container layers      | Content-addressable storage |
| Reproducible deployment         | SHA-256 image digest        |
| Prevent tag reassignment        | Immutable tags              |
| Known software vulnerabilities  | Artifact Analysis           |
| Prevent untrusted deployments   | Binary Authorization        |
| Remove obsolete images          | Cleanup policies            |
| Customer-controlled encryption  | CMEK                        |
| Audit repository access         | Cloud Audit Logs            |

> Memory phrase: Store privately, restrict access, scan vulnerabilities, deploy by digest and clean up obsolete images.

> Key exam takeaway: Artifact Registry stores artifacts, Artifact Analysis detects vulnerabilities, and Binary Authorization
enforces deployment trust.

## TOP 2141–2160

| Nr   | Niemiecki        | Angielski            | Polski             |
|------|------------------|----------------------|--------------------|
| 2141 | die Birne        | pear                 | gruszka            |
| 2142 | die Banane       | banana               | banan              |
| 2143 | die Orange       | orange               | pomarańcza         |
| 2144 | die Zitrone      | lemon                | cytryna            |
| 2145 | die Limette      | lime                 | limonka            |
| 2146 | die Erdbeere     | strawberry           | truskawka          |
| 2147 | die Himbeere     | raspberry            | malina             |
| 2148 | die Heidelbeere  | blueberry / bilberry | borówka / jagoda   |
| 2149 | die Brombeere    | blackberry           | jeżyna             |
| 2150 | die Kirsche      | cherry               | wiśnia / czereśnia |
| 2151 | die Pflaume      | plum                 | śliwka             |
| 2152 | der Pfirsich     | peach                | brzoskwinia        |
| 2153 | die Aprikose     | apricot              | morela             |
| 2154 | die Weintraube   | grape                | winogrono          |
| 2155 | die Wassermelone | watermelon           | arbuz              |
| 2156 | die Ananas       | pineapple            | ananas             |
| 2157 | die Mango        | mango                | mango              |
| 2158 | die Avocado      | avocado              | awokado            |
| 2159 | die Walnuss      | walnut               | orzech włoski      |
| 2160 | die Mandel       | almond               | migdał             |

***


**109. How would you implement dependency caching and build optimization in Cloud Build?***

I would  optimize Cloud Build by caching Dokcer layers using Artifact Registry and persisting Maven dependencies in Cloud
Storage between builds.

I would structure Dockerfiles to separate dependency installation from frequently changing application source code.

Additionally, I would parallelize independent build steps, minimize the build context and select appropriate build machine
resources.

I would promote previously validated container images across environments without rebuilding them.

**Key exam cheat sheet**

| Exam keyword                         | Think of                            |
|--------------------------------------|-------------------------------------|
| Repeated dependency downloads        | Maven dependency caching            |
| Cache persistence across builds      | Cloud Storage                       | 
| Reuse Docker layers                  | `--cache-from`                      |
| BuildKit persistence cache           | Registry-based cache                |
| Cache upstream packages              | Artifact Registry remote repository |
| Share files between build steps      | `/workspace` `/volumes`             |
| Parallel build steps                 | `waitFor`                           |
| Slow CPU-intensive compilation       | High-CPU machine type               |
| Excessive source upload              | `.gcloudignore`                     |
| Large Docker build context           | `.dockerignore`                     |
| Avoid rebuilding validated artifacts | Build once, deploy many             |

> Memory phrase: Cache dependencies, reuse layers, parallelize steps and build only what has changed.

> Key exam takeaway: Cloud Build is ephemeral. Caching across separate builds requires an explicitly configured persistent
cache.

## TOP 2161–2180

| Nr   | Niemiecki        | Angielski         | Polski                        |
|------|------------------|-------------------|-------------------------------|
| 2161 | das Gewürz       | spice / seasoning | przyprawa                     |
| 2162 | das Kraut        | herb              | zioło                         |
| 2163 | der Pfeffer      | pepper            | pieprz                        |
| 2164 | der Zimt         | cinnamon          | cynamon                       |
| 2165 | der Ingwer       | ginger            | imbir                         |
| 2166 | die Kurkuma      | turmeric          | kurkuma                       |
| 2167 | der Kreuzkümmel  | cumin             | kmin rzymski                  |
| 2168 | der Kümmel       | caraway           | kminek                        |
| 2169 | das Basilikum    | basil             | bazylia                       |
| 2170 | die Petersilie   | parsley           | pietruszka / natka pietruszki |
| 2171 | der Dill         | dill              | koperek                       |
| 2172 | der Rosmarin     | rosemary          | rozmaryn                      |
| 2173 | der Thymian      | thyme             | tymianek                      |
| 2174 | der Oregano      | oregano           | oregano                       |
| 2175 | die Minze        | mint              | mięta                         |
| 2176 | die Vanille      | vanilla           | wanilia                       |
| 2177 | die Muskatnuss   | nutmeg            | gałka muszkatołowa            |
| 2178 | das Lorbeerblatt | bay leaf          | liść laurowy                  |
| 2179 | der Senf         | mustard           | musztarda                     |
| 2180 | die Soße         | sauce / gravy     | sos                           |

***


**110. How would you prevent vulnerable or unapproved container images from being deployed to production?**

I would implement a secure CI/CD pipeline using Cloud Build, Artifact Registry and Artifact Analysis.

The pipeline would scan container images, execute automated tests and create trusted attestations only after all required
quality gates passed.

I would configure Binary Authorization to prevent deployments of images without the required attestations.

Finally, I would use Cloud Deploy to promote the same immutable image digest through staging and production environments,
with mandatory production approval.

**Key exam cheat sheet**

| Exam keyword                         | Think of                            |
|--------------------------------------|-------------------------------------|
| Container vulnerability scanning     | Artifact Analysis                   |
| Block unauthorized image deployment  | Binary Authorization                |
| Signed evidence of validation        | Attestation                         |
| Trusted validation authority         | Attestor                            |
| Secure container storage             | Artifact Registry                   |
| Automated security checks            | Cloud Build                         |
| Production deployment approval       | Cloud Deploy                        |
| Immutable container identification   | Image digest                        |
| Newly discovered vulnerabilities     | Continuous vulnerability monitoring |
| Prevent security policy modification | Least-privilege IAM                 |

> Memory phrase: Scan, test, attest, approve and enforce.

> Key exam takeaway: Artifact Analysis detects, Cloud Deploy approves, Binary Authorization enforces.

**Field 5.2 master cheat sheet**

| Exam requirement                | Google Cloud solution       |
|---------------------------------|-----------------------------|
| Build and test application      | Cloud Build                 |
| Automatically trigger builds    | Cloud Build triggers        |
| Store container images          | Artifact Registry           |
| Cache Maven dependencies        | Cloud Storage               |
| Cache container layers          | Registry-backed build cache |
| Detect vulnerabilities          | Artifact Analysis           |
| Prove successful validation     | Attestations                |
| Block unapproved deployments    | Binary Authorization        |
| Manage environment promotion    | Cloud Deploy                |
| Ensure artifact reproducibility | Immutable image digest      |

> Master memory phrase: Cloud Build builds, Artifact Registry stores, Artifact Analysis scans, Binary Authorization protects,
Cloud Deploy delivers.

## TOP 2181–2200

| Nr   | Niemiecki         | Angielski                  | Polski             |
|------|-------------------|----------------------------|--------------------|
| 2181 | der Topf          | pot / saucepan             | garnek             |
| 2182 | die Pfanne        | frying pan                 | patelnia           |
| 2183 | das Schneidebrett | cutting board              | deska do krojenia  |
| 2184 | das Messer        | knife                      | nóż                |
| 2185 | die Gabel         | fork                       | widelec            |
| 2186 | der Löffel        | spoon                      | łyżka              |
| 2187 | das Sieb          | sieve / strainer           | sitko / cedzak     |
| 2188 | die Schüssel      | bowl                       | miska              |
| 2189 | der Schneebesen   | whisk                      | trzepaczka         |
| 2190 | die Reibe         | grater                     | tarka              |
| 2191 | schneiden         | to cut / to slice          | kroić / ciąć       |
| 2192 | schälen           | to peel                    | obierać            |
| 2193 | hacken            | to chop                    | siekać             |
| 2194 | rühren            | to stir                    | mieszać            |
| 2195 | kneten            | to knead                   | zagniatać          |
| 2196 | würzen            | to season                  | przyprawiać        |
| 2197 | braten            | to fry / to roast          | smażyć / piec      |
| 2198 | backen            | to bake                    | piec               |
| 2199 | dünsten           | to cook gently / to braise | dusić              |
| 2200 | servieren         | to serve                   | podawać / serwować |

***


**111. What is the difference between rolling, blue-green, and canary deployments?**

Rolling deployments gradually replace existing application instances with new ones while maintaining availability.

Blue-green deployments maintain two environments and switch production traffic to the new environment after validation,
enabling fast rollback.

Canary deployments initially expose a small percentage of production traffic to the new version and progressively increase
it based on monitoring and validation results.

**Key exam cheat sheet**

| Exam keyword                         | Think of                              |
|--------------------------------------|---------------------------------------|
| Gradual instance replacement         | Rolling deployment                    |
| Two separate environments            | Blue-green                            |
| Immediate traffic switch             | Blue-green                            |
| Limited production exposure          | Canary                                |
| Progressive traffic increase         | Canary                                |
| Cloud Run traffic splitting          | Revisions                             |
| Kubernetes instance replacement      | RollingUpdate                         |
| Automated progressive delivery       | Cloud Deploy                          |
| Deployment quality verification      | Error rate, latency, business metrics |
| Backward-compatible database changes | Expand and Contract                   |

> Memory phrase: Rolling replaces instances, blue-green switches environments, canary gradually increases traffic.

> Key exam takeaway: Rolling controls instance replacement, blue-green controls environment switching, and canary controls
risk through progressive user exposure.

## TOP 2201–2220

| Nr   | Niemiecki              | Angielski                | Polski                  |
|------|------------------------|--------------------------|-------------------------|
| 2201 | das Fahrzeug           | vehicle                  | pojazd                  |
| 2202 | der Personenkraftwagen | passenger car            | samochód osobowy        |
| 2203 | der Lastkraftwagen     | truck / lorry            | samochód ciężarowy      |
| 2204 | das Motorrad           | motorcycle               | motocykl                |
| 2205 | der Lieferwagen        | delivery van             | samochód dostawczy      |
| 2206 | der Anhänger           | trailer                  | przyczepa               |
| 2207 | der Wohnwagen          | caravan / travel trailer | przyczepa kempingowa    |
| 2208 | das Wohnmobil          | motorhome                | kamper                  |
| 2209 | der Motor              | engine / motor           | silnik                  |
| 2210 | das Getriebe           | gearbox / transmission   | skrzynia biegów         |
| 2211 | die Kupplung           | clutch                   | sprzęgło                |
| 2212 | die Bremse             | brake                    | hamulec                 |
| 2213 | das Gaspedal           | accelerator pedal        | pedał gazu              |
| 2214 | das Lenkrad            | steering wheel           | kierownica              |
| 2215 | der Reifen             | tire / tyre              | opona                   |
| 2216 | die Felge              | wheel rim                | felga                   |
| 2217 | die Motorhaube         | hood / bonnet            | maska samochodu         |
| 2218 | der Kofferraum         | trunk / boot             | bagażnik                |
| 2219 | die Windschutzscheibe  | windshield / windscreen  | przednia szyba          |
| 2220 | der Scheibenwischer    | windshield wiper         | wycieraczka samochodowa |

***


**112. How does traffic splitting work in Cloud Run?**

Cloud Run supports percentage-based traffic splitting between immutable application revisions.

For example, I can route 95% of incoming requests to the existing revision and 5% to a newly deployed revision.

Each revision scales independently. I can gradually increase traffic to the new revision based on monitoring results or
redirect all traffic to the previous revision if problems occur.

This mechanism enables canary deployments, blue-green deployments and fast rollbacks without rebuilding container images.

**Key exam cheat sheet**

| Exam keyword                      | Think of                          |
|-----------------------------------|-----------------------------------|
| Immutable application version     | Cloud Run revision                |
| Percentage-based routing          | Traffic splitting                 |
| Deploy without production traffic | `--no-traffic`                    |
| Direct access to a revision       | Revision trg                      |
| Change traffic allocation         | update-traffic                    |
| Progressive production exposure   | Canary deployment                 |
| Immediate traffic switch          | Blue-green deployment             |
| Fast rollback                     | 100% traffic to previous revision |
| Revision-specific performance     | Cloud Monitoring                  |
| Automated progressive delivery    | Cloud Deploy                      |

> Memory phrase: Deploy a revision, split traffic, monitor results, promote or roll back.

> Key exam takeaway: Cloud Run splits traffic between revisions, not instances. Traffic allocation and instance autoscaling
are separate mechanisms.

## TOP 2221–2240

| Nr   | Niemiecki               | Angielski                    | Polski                              |
|------|-------------------------|------------------------------|-------------------------------------|
| 2221 | der Scheinwerfer        | headlight                    | reflektor                           |
| 2222 | der Blinker             | turn signal / indicator      | kierunkowskaz                       |
| 2223 | der Rückspiegel         | rearview mirror              | lusterko wsteczne                   |
| 2224 | der Seitenspiegel       | side mirror                  | lusterko boczne                     |
| 2225 | der Sicherheitsgurt     | seat belt                    | pas bezpieczeństwa                  |
| 2226 | die Handbremse          | handbrake / parking brake    | hamulec ręczny                      |
| 2227 | der Auspuff             | exhaust pipe                 | rura wydechowa                      |
| 2228 | der Kraftstoff          | fuel                         | paliwo                              |
| 2229 | das Benzin              | petrol / gasoline            | benzyna                             |
| 2230 | der Diesel              | diesel fuel                  | olej napędowy                       |
| 2231 | der Tank                | fuel tank                    | zbiornik paliwa                     |
| 2232 | die Tankstelle          | petrol station / gas station | stacja paliw                        |
| 2233 | die Reichweite          | range                        | zasięg                              |
| 2234 | der Kraftstoffverbrauch | fuel consumption             | zużycie paliwa / spalanie           |
| 2235 | der Kilometerstand      | mileage / odometer reading   | przebieg pojazdu                    |
| 2236 | das Ersatzteil          | spare part                   | część zamienna                      |
| 2237 | die Werkstatt           | repair shop / workshop       | warsztat                            |
| 2238 | die Panne               | breakdown                    | awaria pojazdu                      |
| 2239 | die Hauptuntersuchung   | periodic vehicle inspection  | okresowe badanie techniczne pojazdu |
| 2240 | das Kennzeichen         | license plate / number plate | tablica rejestracyjna               |

***


**113. How would you implement a canary deployment for a Java REST API?**

I would implement a canary deployment using Cloud Deploy and Cloud Run revision-based traffic splitting.

Initially, I would route a small percentage of production traffic to the new revision and monitor error rates, response
latency, resource utilization and business metrics.

If predefined quality gates pass, I would progressively increase traffic until the new revision receives 100%.
If validation fails, I would stop the rollout and redirect traffic to the previous stable revision.

**Key exam cheat sheet**

| Exam keyword                      | Think of                      |
|-----------------------------------|-------------------------------|
| Limited production exposure       | Canary deployment             |
| Progressive traffic allocation    | Cloud Run traffic splitting   |
| Automated deployment stages       | Cloud Deploy                  |
| Deployment quality gates          | Verification jobs             |
| Application performance           | Micrometer / Cloud Monitoring |
| Acceptance service performance    | SLO                           |
| Hidden performance degradation    | P95 / P99 latency             |
| Failed canary validation          | Stop promoting and roll back  |
| Previous stable version           | Immutable revision            |
| Simultaneous application versions | Backward compatibility        |
| Database schema compatibility     | Expand and Contract           |

> Memory phrase: Start small, measure, validate, increase traffic or roll back.

> Key exam takeaway: Canary deployment is not simply a gradual deployment. It is a metrics-driven, progressive delivery
strategy designed to minimize the blast radius of application defects.

## TOP 2241–2260

| Nr   | Niemiecki                      | Angielski                     | Polski                       |
|------|--------------------------------|-------------------------------|------------------------------|
| 2241 | der Verkehr                    | traffic                       | ruch drogowy                 |
| 2242 | der Straßenverkehr             | road traffic                  | ruch uliczny / drogowy       |
| 2243 | die Autobahn                   | motorway / highway            | autostrada                   |
| 2244 | die Landstraße                 | country road                  | droga pozamiejska            |
| 2245 | die Fahrbahn                   | carriageway / roadway         | jezdnia                      |
| 2246 | der Fahrstreifen               | traffic lane                  | pas ruchu                    |
| 2247 | die Kreuzung                   | intersection / crossroads     | skrzyżowanie                 |
| 2248 | der Kreisverkehr               | roundabout                    | rondo                        |
| 2249 | die Ampel                      | traffic light                 | sygnalizacja świetlna        |
| 2250 | das Verkehrsschild             | traffic sign                  | znak drogowy                 |
| 2251 | der Zebrastreifen              | zebra crossing                | przejście dla pieszych       |
| 2252 | der Gehweg                     | sidewalk / pavement           | chodnik                      |
| 2253 | der Radweg                     | cycle path / bike lane        | droga rowerowa               |
| 2254 | die Vorfahrt                   | right of way                  | pierwszeństwo przejazdu      |
| 2255 | die Geschwindigkeitsbegrenzung | speed limit                   | ograniczenie prędkości       |
| 2256 | der Stau                       | traffic jam                   | korek drogowy                |
| 2257 | die Umleitung                  | detour / diversion            | objazd                       |
| 2258 | die Baustelle                  | construction site / roadworks | plac budowy / roboty drogowe |
| 2259 | die Ausfahrt                   | exit                          | zjazd / wyjazd               |
| 2260 | die Maut                       | road toll                     | opłata drogowa               |

***


**114. What is the difference between rolling back application code and rolling back a database schema?**

Application rollback restores a previous application version, for example by redirecting Cloud Run traffic to an earlier
revision.

Database schema rollback is more complex because it affects persistent data and may require reversing migrations or
restoring backups, potentially causing data loss.

I would use backward-compatible migrations and the Expand and Contract pattern to ensure both application versions can
operate against the same database schema. Where possible, I would prefer corrective forward migrations over destructive
rollbacks.

**Key exam cheat sheet**

| Exam keyword                         | Think of                    |
|--------------------------------------|-----------------------------|
| Restore previous application version | Cloud Run revision rollback |
| Persistent state modification        | Database migration          |
| Versioned database migrations        | Flyway / Liquibase          |
| Zero-downtime schema evolution       | Expand and Contract         |
| Old and new revisions coexist        | Backward compatibility      |
| Populate new database columns        | Backfill                    |
| Destructive schema changes           | Potential data loss         |
| Database disaster recovery           | Backup / PITR               |
| Correct a committed migration        | Forward migration           |
| Safe removal of obsolete columns     | Rollback window             |

> Memory phrase: Roll back code, preserver data, expand first and contract last.

> Key exam takeaway: Application rollback is a deployment operation, whereas database rollback is a state recovery operation.
Design database migrations so that rolling back application code does not require rolling back the database.

## TOP 2261–2280

| Nr   | Niemiecki          | Angielski                       | Polski                 |
|------|--------------------|---------------------------------|------------------------|
| 2261 | das Verkehrsmittel | means of transport              | środek transportu      |
| 2262 | der Nahverkehr     | local transport                 | transport lokalny      |
| 2263 | der Fernverkehr    | long-distance transport         | transport dalekobieżny |
| 2264 | die Straßenbahn    | tram / streetcar                | tramwaj                |
| 2265 | die Fähre          | ferry                           | prom                   |
| 2266 | das Schiff         | ship                            | statek                 |
| 2267 | der Hafen          | port / harbor                   | port                   |
| 2268 | der Bahnsteig      | railway platform                | peron                  |
| 2269 | das Gleis          | railway track                   | tor kolejowy           |
| 2270 | der Fahrplan       | timetable / schedule            | rozkład jazdy          |
| 2271 | die Verspätung     | delay                           | opóźnienie             |
| 2272 | die Abfahrt        | departure                       | odjazd                 |
| 2273 | die Ankunft        | arrival                         | przyjazd / przybycie   |
| 2274 | der Abflug         | flight departure                | odlot                  |
| 2275 | die Landung        | landing                         | lądowanie              |
| 2276 | das Handgepäck     | hand luggage / carry-on luggage | bagaż podręczny        |
| 2277 | das Aufgabegepäck  | checked baggage                 | bagaż rejestrowany     |
| 2278 | die Bordkarte      | boarding pass                   | karta pokładowa        |
| 2279 | die Gepäckausgabe  | baggage claim                   | odbiór bagażu          |
| 2280 | der Zoll           | customs / customs duty          | urząd celny / cło      |

***


**115. How would you design a deployment process that minimizes downtime and protects against breaking changes?**

I would implement a progressive deployment pipeline using Cloud Build, Cloud Deploy and Cloud Run traffic splitting.

Before deployment, I would execute automated integration, contract and security tests and ensure backward compatibility of
database schemas, REST APIs and event schemas.

I would gradually increase production traffic to the new revision based on predefined quality gates, while monitoring
application and business metrics.

If validation fails, I would roll back to the previous stable revision. Additionally, I would use feature flags to decouple
functionality releases from application deployments.

**Key exam cheat sheet**

| Exam keyword                      | Think of                    |
|-----------------------------------|-----------------------------|
| Minimize deployment downtime      | Canary / blue-green         |
| Detect incompatible REST APIs     | Contract testing            |
| Database backward compatibility   | Expand and Contract         |
| Event schema compatibility        | Schema evolution            |
| Separate deployment from release  | Feature flags               |
| Verify application initialization | Startup probes              |
| Validate critical functionality   | Smoke tests                 |
| Prevent interrupted requests      | Graceful shutdown           |
| Metrics-driven promotion          | Quality gates               |
| Automated progressive delivery    | Cloud Deploy                |
| Fast application rollback         | Cloud Run traffic splitting |

> Memory phrase: Test contracts, preserve compatibility, deploy gradually, monitor continuously and roll back safely.

> Key exam takeaway: Canary deployment limits the impact of breaking changes. Backward compatibility and automated testing
help prevent them.

## TOP 2281–2300

| Nr   | Niemiecki              | Angielski                    | Polski                    |
|------|------------------------|------------------------------|---------------------------|
| 2281 | die Logistik           | logistics                    | logistyka                 |
| 2282 | der Transport          | transport / transportation   | transport                 |
| 2283 | die Fracht             | freight / cargo              | ładunek / fracht          |
| 2284 | die Spedition          | freight forwarding company   | firma spedycyjna          |
| 2285 | das Lager              | warehouse / storage facility | magazyn                   |
| 2286 | der Lagerbestand       | inventory / stock            | stan magazynowy           |
| 2287 | die Lieferkette        | supply chain                 | łańcuch dostaw            |
| 2288 | der Versand            | shipping / dispatch          | wysyłka                   |
| 2289 | die Zustellung         | delivery                     | doręczenie                |
| 2290 | die Sendungsverfolgung | shipment tracking            | śledzenie przesyłki       |
| 2291 | der Lieferschein       | delivery note                | dokument dostawy          |
| 2292 | die Lieferfrist        | delivery deadline            | termin dostawy            |
| 2293 | tanken                 | to refuel                    | tankować                  |
| 2294 | bremsen                | to brake                     | hamować                   |
| 2295 | überholen              | to overtake / to pass        | wyprzedzać                |
| 2296 | ausweichen             | to avoid / to swerve         | omijać / wykonywać unik   |
| 2297 | abschleppen            | to tow                       | holować                   |
| 2298 | befördern              | to transport / to convey     | przewozić / transportować |
| 2299 | verladen               | to load cargo                | załadowywać ładunek       |
| 2300 | zustellen              | to deliver                   | doręczać                  |

***


**116. What types of automated tests would you include in a CI/CD pipeline for a Spring Boot microservice?**

I would implement a layered testing strategy including unit, integration, contract, acceptance, end-to-end and smoke tests.

Additionally, I would include performance and resilience testing, static code analysis, dependency vulnerability scanning
and container image scanning.

I would execute fast tests early in Cloud Build and more expensive tests against deployed test environments.

Finally, I would use Cloud Deploy verification jobs and Cloud Monitoring metrics as production deployment quality gates.

**Key exam cheat sheet**

| Exam keyword                   | Think of           |
|--------------------------------|--------------------|
| Isolated business logic        | Unit tests         |
| Real database interactions     | Testcontainers     |
| Microservice API compatibility | Contract tests     |
| Business requirements          | Acceptance tests   |
| Complete business workflow     | End-to-end tests   |
| Post-deployment validation     | Smoke tests        |
| Latency and throughput         | Performance tests  |
| Dependency failures            | Resilience tests   |
| Source code security           | SAST               |
| Dependency vulnerabilities     | SCA                |
| Running application security   | DAST               |
| Container vulnerabilities      | Artifact Analysis  |
| Automated test execution       | Cloud Build        |
| Deployment verification        | Cloud Deploy       |
| Early defect detection         | Shift-left testing |

> Memory phrase: Test logic, integration, contracts, workflows, performance and security before promoting to production.

> Key exam takeaway: A mature CI/CD pipeline balances fast developer feedback with comprehensive production validation.
Detect defects early, but verify the actual deployed application before releasing it to users.

***

## TOP 2301–2320

| Nr   | Niemiecki              | Angielski     | Polski              |
|------|------------------------|---------------|---------------------|
| 2301 | die Anatomie           | anatomy       | anatomia            |
| 2302 | das Organ              | organ         | narząd              |
| 2303 | das Gehirn             | brain         | mózg                |
| 2304 | die Lunge              | lung          | płuco               |
| 2305 | die Leber              | liver         | wątroba             |
| 2306 | die Niere              | kidney        | nerka               |
| 2307 | der Magen              | stomach       | żołądek             |
| 2308 | der Darm               | intestine     | jelito              |
| 2309 | die Bauchspeicheldrüse | pancreas      | trzustka            |
| 2310 | die Schilddrüse        | thyroid gland | tarczyca            |
| 2311 | die Milz               | spleen        | śledziona           |
| 2312 | die Blase              | bladder       | pęcherz moczowy     |
| 2313 | die Wirbelsäule        | spine         | kręgosłup           |
| 2314 | das Gelenk             | joint         | staw                |
| 2315 | die Sehne              | tendon        | ścięgno             |
| 2316 | der Nerv               | nerve         | nerw                |
| 2317 | das Gewebe             | tissue        | tkanka              |
| 2318 | die Zelle              | cell          | komórka             |
| 2319 | das Blutgefäß          | blood vessel  | naczynie krwionośne |
| 2320 | das Immunsystem        | immune system | układ odpornościowy |

***


**117. How would you test integration with Pub/Sub, Cloud SQL, and Cloud Storage?**

I would use Testcontainers with PostgreSQL or MySQL for Cloud SQL integration testing, the official Pub/Sub emulator for
messaging and Fake GCS Server for Cloud Storage operations.

These tests would run automatically in Cloud Build.

Additionally, I would deploy the application to an isolated Google Cloud test environment to validate real service integration,
IAM permissions, authentication and networking.

I would use dedicated test resources and ensure reliable cleanup after test execution.

**Key exam cheat sheet**

| Exam keyword                   | Think of                       |
|--------------------------------|--------------------------------|
| Isolated integration testing   | Testcontainers                 |
| Local Pub/Sub testing          | Pub/Sub emulator               |
| Local PostgreSQL testing       | PostgreSQL Testcontainers      |
| Local Cloud Storage simulation | Fake GCS Server                |
| Emulator authentication        | `NoCredentialsProvider`        |
| Real IAM permission validation | Dedicated GCP test environment |
| Database migration testing     | Flyway / Liquibase             |
| Duplicate message processing   | Idempotency tests              |
| Automated integration testing  | Cloud Build                    |
| Real managed-service behavior  | Cloud integration tests        |
| Test environment isolation     | Separate GCP project           |
| Temporary test resources       | Automated cleanup              |

> Memory phrase: Emulate locally, integrate in the cloud, validate permissions and clean up resources.

> Key exam takeaway: Emulators validate application behavior, while real cloud integration tests validate infrastructure,
security and managed-service behavior. Both are complementary.

***

## TOP 2321–2340

| Nr   | Niemiecki             | Angielski                        | Polski                           |
|------|-----------------------|----------------------------------|----------------------------------|
| 2321 | das Symptom           | symptom                          | objaw                            |
| 2322 | die Beschwerde        | complaint / ailment              | dolegliwość                      |
| 2323 | die Entzündung        | inflammation                     | stan zapalny                     |
| 2324 | die Infektion         | infection                        | infekcja / zakażenie             |
| 2325 | der Krankheitserreger | pathogen                         | patogen / czynnik chorobotwórczy |
| 2326 | das Bakterium         | bacterium                        | bakteria                         |
| 2327 | das Virus             | virus                            | wirus                            |
| 2328 | die Übelkeit          | nausea                           | nudności                         |
| 2329 | das Erbrechen         | vomiting                         | wymioty                          |
| 2330 | der Durchfall         | diarrhea                         | biegunka                         |
| 2331 | die Verstopfung       | constipation                     | zaparcie                         |
| 2332 | der Schwindel         | dizziness / vertigo              | zawroty głowy                    |
| 2333 | die Atemnot           | shortness of breath              | duszność                         |
| 2334 | die Schwellung        | swelling                         | obrzęk                           |
| 2335 | der Hautausschlag     | skin rash                        | wysypka skórna                   |
| 2336 | die Prellung          | bruise / contusion               | stłuczenie                       |
| 2337 | die Verstauchung      | sprain                           | skręcenie stawu                  |
| 2338 | der Knochenbruch      | bone fracture                    | złamanie kości                   |
| 2339 | die Blutung           | bleeding / hemorrhage            | krwawienie / krwotok             |
| 2340 | die Ohnmacht          | fainting / loss of consciousness | omdlenie / utrata przytomności   |

***


**118. How would you manage configuration differences between development, staging, and production?**

I would use Spring Profiles to manage application-specific configuration differences and externalize environment-dependent
values using Cloud Run environment variables.

Sensitive configuration would be stored in Secret Manager and accessed through dedicated service accounts with least-privilege
permissions.

I would isolate development, staging and production using separate Google Cloud projects and manage infrastructure consistency
using Terraform.

Finally, I would promote the same immutable container image across all environments without rebuilding it.

**Key exam cheat sheet**

| Exam keyword                           | Think of                         |
|----------------------------------------|----------------------------------|
| Spring environment selection           | Spring Profiles                  |
| Activate Spring profile                | `SPRING_PROFILES_ACTIVE`         |
| Environment-specific configuration     | Environment variables            |
| Sensitive configuration                | Secret Manager                   |
| Configuration outside application code | Externalized configuration       |
| Environment isolation                  | Separate GCP projects            |
| Environment-specific permissions       | Dedicated service accounts       |
| Consistent infrastructure              | Terraform                        |
| Environment promotion                  | Cloud Deploy                     |
| Identical artifact across environments | Immutable image digest           |
| Separate deployment from release       | Feature flags                    |
| Twelve-factor application              | Configuration in the environment |

> Memory phrase: Build once, configure externally, isolate environments and protect secrets.

> Key exam takeaway: Application code should remain identical across environments.

***

## TOP 2341–2360

| Nr   | Niemiecki                    | Angielski                            | Polski                             |
|------|------------------------------|--------------------------------------|------------------------------------|
| 2341 | die Diagnose                 | diagnosis                            | diagnoza                           |
| 2342 | die Diagnostik               | diagnostic procedures                | diagnostyka                        |
| 2343 | der Befund                   | medical finding / examination result | wynik badania / ustalenie medyczne |
| 2344 | die Anamnese                 | medical history                      | wywiad medyczny                    |
| 2345 | die Vorsorgeuntersuchung     | preventive medical examination       | badanie profilaktyczne             |
| 2346 | die Blutuntersuchung         | blood test                           | badanie krwi                       |
| 2347 | die Blutprobe                | blood sample                         | próbka krwi                        |
| 2348 | der Blutdruck                | blood pressure                       | ciśnienie krwi                     |
| 2349 | der Puls                     | pulse                                | tętno                              |
| 2350 | der Blutzucker               | blood sugar                          | poziom cukru we krwi               |
| 2351 | der Cholesterinspiegel       | cholesterol level                    | poziom cholesterolu                |
| 2352 | der Ultraschall              | ultrasound                           | ultrasonografia / USG              |
| 2353 | die Röntgenaufnahme          | X-ray image                          | zdjęcie rentgenowskie              |
| 2354 | die Computertomografie       | computed tomography                  | tomografia komputerowa             |
| 2355 | die Magnetresonanztomografie | magnetic resonance imaging           | rezonans magnetyczny               |
| 2356 | das Elektrokardiogramm       | electrocardiogram                    | elektrokardiogram / EKG            |
| 2357 | die Überweisung zum Facharzt | referral to a specialist             | skierowanie do lekarza specjalisty |
| 2358 | der Facharzt                 | medical specialist                   | lekarz specjalista                 |
| 2359 | die Notaufnahme              | emergency department                 | szpitalny oddział ratunkowy        |
| 2360 | der Rettungsdienst           | emergency medical service            | ratownictwo medyczne               |

***


**119. What is the role of infrastructure as code, and how would you use Terraform to provision Google Cloud resources?**

Infrastructure as Code enables declarative, reproducible and version controlled infrastructure management.

I would use Terraform with the Google Cloud provider to provision resources such as Cloud Run services, Pub/Sub topics,
Cloud SQL databases and IAM permissions.

I would use reusable modules and environment-specific variables, store Terraform state securely in Cloud Storage and
integrate validation, planning and approved infrastructure changes into a Cloud Build pipeline.

**Terraform workflow**

| Command            | Responsibility                       |
|--------------------|--------------------------------------|
| terraform init     | Initialize providers and backend     |
| terraform fmt      | Standardize configuration formatting |
| terraform validate | Validate configuration               | 
| terraform plan     | Preview infrastructure changes       |
| terraform apply    | Execute infrastructure changes       |
| terraform destroy  | Remove managed infrastructure        |

**Key exam cheat sheet**

| Exam keyword                           | Think of               |
|----------------------------------------|------------------------|
| Version-controlled infrastructure      | Infrastructure as Code |
| Declarative resource provisioning      | Terraform              |
| Terraform configuration language       | HCL                    |
| Google Cloud resource management       | Google provider        |
| Preview infrastructure changes         | terraform plan         |
| Execute infrastructure changes         | terraform apply        |
| Resource mapping                       | Terraform state        |
| Shared remote state                    | GCS backend            |
| Prevent concurrent state modifications | State locking          |
| State recovery                         | Bucket versioning      |
| Reusable infrastructure definitions    | Terraform modules      |
| Environment-specific configuration     | Input variables        |
| Manual infrastructure modifications    | Configuration drift    |
| Automated infrastructure provisioning  | Cloud Build            |
| Keyless Terraform authentication       | ADC                    |

> Memory phrase: Declare, version, validate, plan, approve, apply and protect state.

> Key exam takeaway: Terraform is not simply a deployment tool. It manages infrastructure lifecycle by reconciling
declared configuration, Terraform state and actual cloud resources.

***

## TOP 2361–2380

| Nr   | Niemiecki          | Angielski                       | Polski                         |
|------|--------------------|---------------------------------|--------------------------------|
| 2361 | die Therapie       | therapy / treatment             | terapia / leczenie             |
| 2362 | der Eingriff       | medical / surgical intervention | zabieg medyczny / chirurgiczny |
| 2363 | die Narkose        | general anesthesia              | znieczulenie ogólne / narkoza  |
| 2364 | die Betäubung      | anesthesia / numbing            | znieczulenie                   |
| 2365 | die Impfung        | vaccination                     | szczepienie                    |
| 2366 | der Impfstoff      | vaccine                         | szczepionka                    |
| 2367 | das Antibiotikum   | antibiotic                      | antybiotyk                     |
| 2368 | das Schmerzmittel  | painkiller                      | środek przeciwbólowy           |
| 2369 | die Salbe          | ointment                        | maść                           |
| 2370 | der Verband        | bandage / dressing              | bandaż / opatrunek             |
| 2371 | das Pflaster       | adhesive bandage / plaster      | plaster opatrunkowy            |
| 2372 | die Dosierung      | dosage                          | dawkowanie                     |
| 2373 | die Nebenwirkung   | side effect                     | działanie niepożądane          |
| 2374 | der Wirkstoff      | active ingredient               | substancja czynna              |
| 2375 | die Genesung       | recovery                        | powrót do zdrowia              |
| 2376 | die Rehabilitation | rehabilitation                  | rehabilitacja                  |
| 2377 | die Physiotherapie | physiotherapy                   | fizjoterapia                   |
| 2378 | verschreiben       | to prescribe                    | przepisywać lek                |
| 2379 | impfen             | to vaccinate                    | szczepić                       |
| 2380 | sich anstecken     | to become infected              | zarazić się                    |

***


**120. How would you implement deployment approvals and prevent unauthorized production releases?**

I would configure Cloud Deploy with mandatory production target approvals and implement separation of duties using IAM.

Only authorized approvers would be permitted to approve production rollouts, while dedicated deployment service accounts
would execute deployments.

I would restrict direct production deployment permissions and enforce trusted container image policies using Binary
Authorization.

Additionally, I could integrate ServiceNow for enterprise change management and use Cloud Audit Logs to maintain an audit trail.

**Key exam cheat sheet**

| Exam keyword                       | Think of                  |
|------------------------------------|---------------------------|
| Mandatory production approval      | Cloud Deploy              |
| Enable target approval             | `requireApproval: true`   |
| Authorized deployment approver     | Cloud Deploy Approver     |
| Create application releases        | Cloud Deploy Releaser     |
| Separate approval and execution    | Separation of duties      |
| Enterprise change management       | ServiceNow                |
| Prevent pipeline bypass            | Least-privilege IAM       |
| Prevent untrusted image deployment | Binary Authorization      |
| Deployment execution identity      | Dedicated service account |
| Compliance evidence                | Cloud Audit Logs          |
| Previously validated artifact      | Immutable image digest    |

> Memory phrase: Build, validate, approve, enforce, deploy and audit.

> Key exam takeaway: Approvals gets control who authorizes, IAM controls who can deploy, and Binary Authorization controls
which images can be deployed.

| General engineering concept   | GCP-specific solution        |
|-------------------------------|------------------------------|
| Automated integration testing | Cloud Build and emulators    |
| Environment isolation         | Separate GCP projects        |
| Sensitive configuration       | Secret Manager               |
| Remote Terraform state        | Cloud Storage backend        |
| Production approval           | Cloud Deploy                 |
| Deployment security           | IAM and Binary Authorization |
| Compliance auditing           | Cloud Audit Logs             |

***

## TOP 2381–2400

| Nr   | Niemiecki                 | Angielski                                | Polski                                |
|------|---------------------------|------------------------------------------|---------------------------------------|
| 2381 | die Psychologie           | psychology                               | psychologia                           |
| 2382 | die Psychiatrie           | psychiatry                               | psychiatria                           |
| 2383 | die Psyche                | psyche                                   | psychika                              |
| 2384 | die psychische Gesundheit | mental health                            | zdrowie psychiczne                    |
| 2385 | die Depression            | depression                               | depresja                              |
| 2386 | die Angststörung          | anxiety disorder                         | zaburzenie lękowe                     |
| 2387 | die Panikattacke          | panic attack                             | atak paniki                           |
| 2388 | die Schlafstörung         | sleep disorder                           | zaburzenie snu                        |
| 2389 | die Sucht                 | addiction                                | uzależnienie                          |
| 2390 | der Stress                | stress                                   | stres                                 |
| 2391 | die Überforderung         | excessive demands / feeling overwhelmed  | przeciążenie / poczucie przytłoczenia |
| 2392 | die Erschöpfung           | exhaustion                               | wyczerpanie                           |
| 2393 | die Belastbarkeit         | resilience / ability to cope with stress | odporność na obciążenia               |
| 2394 | das Selbstbewusstsein     | self-confidence                          | pewność siebie                        |
| 2395 | das Selbstwertgefühl      | self-esteem                              | poczucie własnej wartości             |
| 2396 | die Wahrnehmung           | perception                               | postrzeganie / percepcja              |
| 2397 | das Gedächtnis            | memory                                   | pamięć                                |
| 2398 | das Bewusstsein           | consciousness / awareness                | świadomość                            |
| 2399 | die Achtsamkeit           | mindfulness                              | uważność                              |
| 2400 | die Psychotherapie        | psychotherapy                            | psychoterapia                         |

***


## Field 5.5 — Follow-up Challenges.

**121. Your Cloud Build pipeline takes 25 minutes to build and deploy a Java application. How would you investigate and optimize it?**

I would investigate Cloud Build step execution times and logs to identify bottlenecks.

I would optimize dependency downloads using persistent Maven caching, reuse Docker layers through Artifact Registry and
parallelize independent build steps using `waitFor`.

For CPU-intensive compilation, I would benchmark higher-CPU build machines.

Additionally, I would separate expensive performance and resilience tests into dedicated pipelines while retaining
mandatory production quality gates.

Finally, I would measure build duration and cost before and after each optimization.

**Key exam cheat sheet**

| Exam keyword                        | Think of                    |
|-------------------------------------|-----------------------------|
| Identify slow build steps           | Build history and logs      |
| Longest dependent execution path    | Critical path               |
| Repeated Maven downloads            | Persistent dependency cache |
| Cache across separate builds        | Cloud Storage               |
| Repeated Docker layer creation      | Registry-backed cache       |
| Independent build steps             | `waitFor`                   |
| CPU-intensive compilation           | High-CPU machine type       |
| Expensive performance tests         | Dedicated testing pipeline  |
| Faster developer feedback           | Shift-left testing          |
| Repeated artifact creation          | Build once, deploy many     |
| Validate optimization effectiveness | Benchmarking                |

> Memory phrase: Measure fit, cache dependencies, reuse layers, parallelize execution and separate expensive tests.

> Key exam takeaway: Optimize the pipeline's critical path without sacrificing deployment quality. Moving tests is often
beneficial; eliminating necessary validation is not.

***

## TOP 2401–2420

| Nr   | Niemiecki              | Angielski   | Polski             |
|------|------------------------|-------------|--------------------|
| 2401 | die Mathematik         | mathematics | matematyka         |
| 2402 | die Physik             | physics     | fizyka             |
| 2403 | die Chemie             | chemistry   | chemia             |
| 2404 | die Biologie           | biology     | biologia           |
| 2405 | die Geometrie          | geometry    | geometria          |
| 2406 | die Algebra            | algebra     | algebra            |
| 2407 | die Statistik          | statistics  | statystyka         |
| 2408 | die Wahrscheinlichkeit | probability | prawdopodobieństwo |
| 2409 | die Gleichung          | equation    | równanie           |
| 2410 | die Ungleichung        | inequality  | nierówność         |
| 2411 | die Formel             | formula     | wzór               |
| 2412 | die Berechnung         | calculation | obliczenie         |
| 2413 | die Summe              | sum         | suma               |
| 2414 | die Differenz          | difference  | różnica            |
| 2415 | der Quotient           | quotient    | iloraz             |
| 2416 | der Bruch              | fraction    | ułamek             |
| 2417 | die Potenz             | power       | potęga             |
| 2418 | der Durchschnitt       | average     | średnia            |
| 2419 | die Abweichung         | deviation   | odchylenie         |
| 2420 | der Mittelwert         | mean value  | wartość średnia    |

***


**122. A new Cloud Run revision starts successfully but returns HTTP 500 errors for 20% of requests. How would you detect
the problem and roll back safely?**

I would detect the increased HTTP 500 error rate using Cloud Monitoring alerts and compare metrics between Cloud Run revisions.

I would immediately stop the rollout and redirect production traffic to the previous stable revision, assuming database
compatibility is preserved.

I would verify service recovery and investigate the root cause using Cloud Logging, Cloud Trace and application metrics.

After implementing and testing a fix, I would deploy a new revision using a controlled canary strategy.

**Key exam cheat sheet**

| Exam keyword                         | Think of                        |
|--------------------------------------|---------------------------------|
| Detect increased HTTP errors         | Cloud Monitoring                |
| Automatic failure notification       | Alerting policy                 |
| Revision-specific failures           | Revision-level metrics          |
| Java exception investigation         | Cloud Logging                   |
| Distributed request investigation    | Cloud Trace                     |
| Successful startup                   | Startup probe                   |
| Application functionality validation | Smoke tests                     |
| Immediate production recovery        | Traffic rollback                |
| Stop unsuccessful rollout            | Cloud Deploy                    |
| Safe application rollback            | Database backward compatibility |
| Controlled redeployment              | Canary strategy                 |
| Investigate underlying defect        | Root cause analysis             |

> Memory phrase: Detect, isolate, roll back, verify recovery, investigate and redeploy.

> Key exam takeaway: Monitor revisions individually. Aggregated service metrics can hide serious defects in a canary
revision receiving only a small percentage of production traffic.

***

## TOP 2421–2440

| Nr   | Niemiecki           | Angielski         | Polski                      |
|------|---------------------|-------------------|-----------------------------|
| 2421 | die Materie         | matter            | materia                     |
| 2422 | das Atom            | atom              | atom                        |
| 2423 | das Molekül         | molecule          | cząsteczka                  |
| 2424 | das Elektron        | electron          | elektron                    |
| 2425 | das Proton          | proton            | proton                      |
| 2426 | das Neutron         | neutron           | neutron                     |
| 2427 | die Masse           | mass              | masa                        |
| 2428 | das Volumen         | volume            | objętość                    |
| 2429 | die Dichte          | density           | gęstość                     |
| 2430 | der Druck           | pressure          | ciśnienie / nacisk          |
| 2431 | die Geschwindigkeit | speed / velocity  | prędkość                    |
| 2432 | die Beschleunigung  | acceleration      | przyspieszenie              |
| 2433 | die Schwerkraft     | gravity           | siła ciężkości / grawitacja |
| 2434 | die Reibung         | friction          | tarcie                      |
| 2435 | der Widerstand      | resistance        | opór                        |
| 2436 | die Spannung        | voltage / tension | napięcie                    |
| 2437 | die Stromstärke     | electric current  | natężenie prądu             |
| 2438 | die Frequenz        | frequency         | częstotliwość               |
| 2439 | die Wellenlänge     | wavelength        | długość fali                |
| 2440 | die Strahlung       | radiation         | promieniowanie              |

***


**123. Your application requires a database schema change that is incompatible with the previous version.
How would you plan a zero-downtime deployment?**

I would implement the Expand and Contract pattern using Liquibase to manage version-controlled database migration.

First, I would introduce backward-compatible schema changes, synchronize writes and migrate existing data. Then, I would
gradually deploy the new application version using Cloud Run traffic splitting.

After verifying application stability and data consistency, I would retire the previous revision and remove obsolete schema
elements once rollback is no longer required.

**Key exam cheat sheet**

| Exam keyword                         | Think of                        |
|--------------------------------------|---------------------------------|
| Version-controlled schema migrations | Liquibase / Flayway             |
| Incompatible schema change           | Expand and Contract             |
| Backward-compatible migration        | Additive schema changes         |
| Migrate historical records           | Batch backfill                  |
| Synchronize old and new columns      | Dual writes / database triggers |
| Gradual application deployment       | Cloud Run traffic splitting     |
| Independent migration execution      | Cloud Run Jobs / Cloud Build    |
| Safe application rollback            | Backward-compatible schema      |
| Destructive schema changes           | Contract phase                  |
| Database disaster recovery           | Backups and PITR                |

> Memory phrase: Expand, synchronize, backfill, deploy, verify and contract.

> Key exam takeaway: Liquibase is the migration tool. Expand and Contract is the zero-downtime deployment strategy.
You need both a migration mechanism and a compatibility strategy.

***

## TOP 2441–2460

| Nr   | Niemiecki              | Angielski            | Polski                  |
|------|------------------------|----------------------|-------------------------|
| 2441 | der Stoff              | substance / material | substancja / materiał   |
| 2442 | das Element            | element              | pierwiastek / element   |
| 2443 | die Substanz           | substance            | substancja              |
| 2444 | das Gemisch            | mixture              | mieszanina              |
| 2445 | die Flüssigkeit        | liquid               | ciecz                   |
| 2446 | das Gas                | gas                  | gaz                     |
| 2447 | der Feststoff          | solid substance      | ciało stałe             |
| 2448 | der Aggregatzustand    | state of matter      | stan skupienia          |
| 2449 | die Säure              | acid                 | kwas                    |
| 2450 | die Base               | base                 | zasada chemiczna        |
| 2451 | der Sauerstoff         | oxygen               | tlen                    |
| 2452 | der Wasserstoff        | hydrogen             | wodór                   |
| 2453 | der Stickstoff         | nitrogen             | azot                    |
| 2454 | der Kohlenstoff        | carbon               | węgiel                  |
| 2455 | das Kohlendioxid       | carbon dioxide       | dwutlenek węgla         |
| 2456 | die chemische Reaktion | chemical reaction    | reakcja chemiczna       |
| 2457 | die Konzentration      | concentration        | stężenie / koncentracja |
| 2458 | die Oxidation          | oxidation            | utlenianie              |
| 2459 | der Schmelzpunkt       | melting point        | temperatura topnienia   |
| 2460 | der Siedepunkt         | boiling point        | temperatura wrzenia     |

***


**124. A production container image contains a critical security vulnerability. How would you identify affected
deployments and remediate the issue?**

I would use Artifact Analysis to identify the critical vulnerability and determine the affected container image digest.

I would identify production workloads running that image, access the security risk and apply immediate mitigation where
necessary.

Then, I would update vulnerable dependencies, rebuild and scan the image using Cloud Build, generate the required attestations
and deploy the patched version through Cloud Deploy.

I would enforce Binary Authorization policies to prevent unauthorized or unapproved images from being deployed.

**Key exam cheat sheet**

| Exam keyword                          | Think of                           |
|---------------------------------------|------------------------------------|
| Container vulnerability scanning      | Artifact Analysis                  |
| Vulnerability identifier              | CVE                                |
| Identify exact container version      | SHA-256 digest                     |
| Discover affected cloud resources     | Cloud Asset Inventory              |
| Trusted security verification         | Attestation                        |
| Deployment policy enforcement         | Binary Authorization               |
| Patch vulnerable dependencies         | Rebuild container image            |
| Automated security validation         | Cloud Build                        |
| Controlled remediation rollout        | Cloud Deploy                       |
| Newly discovered vulnerabilities      | Continuous vulnerability analysis  |
| Prevent vulnerable image redeployment | Revoke attestation / update policy |

> Memory phrase: Scan, identify, assess, patch, rebuild, attest, deploy and enforce.

> Key exam takeaway: Artifact Analysis detects. Binary Authorization enforces. Cloud Build rebuilds. Cloud Deploy delivers.

***

## TOP 2461–2480

| Nr   | Niemiecki                   | Angielski              | Polski                                 |
|------|-----------------------------|------------------------|----------------------------------------|
| 2461 | die Ingenieurwissenschaften | engineering sciences   | nauki inżynieryjne                     |
| 2462 | der Ingenieur               | engineer               | inżynier                               |
| 2463 | der Maschinenbau            | mechanical engineering | budowa maszyn / inżynieria mechaniczna |
| 2464 | die Elektrotechnik          | electrical engineering | elektrotechnika                        |
| 2465 | die Elektronik              | electronics            | elektronika                            |
| 2466 | die Mechanik                | mechanics              | mechanika                              |
| 2467 | die Mechatronik             | mechatronics           | mechatronika                           |
| 2468 | die Robotik                 | robotics               | robotyka                               |
| 2469 | die Konstruktion            | design / construction  | konstrukcja / projektowanie            |
| 2470 | das Bauteil                 | component              | element konstrukcyjny / podzespół      |
| 2471 | die Baugruppe               | assembly / subassembly | zespół konstrukcyjny / podzespół       |
| 2472 | der Werkstoff               | engineering material   | materiał konstrukcyjny                 |
| 2473 | die Legierung               | alloy                  | stop metali                            |
| 2474 | der Prototyp                | prototype              | prototyp                               |
| 2475 | der Sensor                  | sensor                 | czujnik                                |
| 2476 | der Schaltkreis             | electrical circuit     | obwód elektryczny                      |
| 2477 | der Halbleiter              | semiconductor          | półprzewodnik                          |
| 2478 | die Leiterplatte            | printed circuit board  | płytka drukowana                       |
| 2479 | die Steuerung               | control system         | sterowanie / układ sterowania          |
| 2480 | die Fertigung               | manufacturing          | wytwarzanie / produkcja                |

***


**125. Your team manages 30 microservices with independent release schedules. How would you design a scalable CI/CD
strategy that supports consistent standards without tightly coupling deployments?**

I would implement independent Cloud Build triggers and Cloud Deploy delivery pipelines for each microservice while
maintaining reusable, version-controlled CI/CD templates.

Each service would build, test and publish immutable container images to Artifact Registry independently.

I would enforce consistent security and quality standards using Artifact Analysis, Binary Authorization and production
approval gates.

Backward-compatible APIs, event schemas and consumer-driven contract testing would allow services to evolve independently.
Shared dependency updates would be rolled out gradually to affected services.

**Key exam cheat sheet**

| Exam keyword                     | Think of                        |
|----------------------------------|---------------------------------|
| Independent release schedules    | Per-service pipelines           |
| Consistent CI/CD standards       | Reusable pipeline templates     |
| Source code changes              | Cloud Build triggers            |
| Monorepo selective builds        | File path filtering             |
| Immutable artifacts              | Artifact Registry image digests |
| Independent deployment lifecycle | Cloud Deploy                    |
| Consistent infrastructure        | Terraform modules               |
| Prevent breaking API changes     | Contract testing                |
| Independent service evolution    | Backward compatibility          |
| Centralized security enforcement | Binary Authorization            |

> Memory phrase: Standardize pipelines, isolate releases, automate triggers and prevent contracts.

**Week 5 - Essential revision topics**

| Topic                | What to remember                    |
|----------------------|-------------------------------------|
| Cloud Build          | Build, test and automate            |
| Artifact Registry    | Store and version artifacts         |
| Artifact Analysis    | Detect vulnerabilities              |
| Binary Authorization | Enforce image policies              |
| Cloud Deploy         | Promote, approve and roll back      |
| Terraform            | Provision and manage infrastructure |
| Liquibase            | Execute database migrations         |
| Expand and Contract  | Preserve schema compatibility       |
| Cloud Monitoring     | Detect deployment failures          |
| Contract testing     | Preserve service independence       |

> Week 5 master memory phrase: Build once, test automatically, scan continuously, approve explicitly, deploy gradually
and roll back safely.

***

## TOP 2481–2500

| Nr   | Niemiecki              | Angielski                    | Polski                        |
|------|------------------------|------------------------------|-------------------------------|
| 2481 | die Hypothese          | hypothesis                   | hipoteza                      |
| 2482 | die Theorie            | theory                       | teoria                        |
| 2483 | das Experiment         | experiment                   | eksperyment                   |
| 2484 | das Labor              | laboratory                   | laboratorium                  |
| 2485 | die Beobachtung        | observation                  | obserwacja                    |
| 2486 | die Messung            | measurement                  | pomiar                        |
| 2487 | die Stichprobe         | sample                       | próba statystyczna            |
| 2488 | die Erhebung           | survey / data collection     | badanie / zbieranie danych    |
| 2489 | die Auswertung         | evaluation / analysis        | analiza wyników               |
| 2490 | die Erkenntnis         | insight / finding            | ustalenie / wniosek poznawczy |
| 2491 | die Korrelation        | correlation                  | korelacja                     |
| 2492 | die Kausalität         | causality                    | przyczynowość                 |
| 2493 | die Genauigkeit        | accuracy                     | dokładność                    |
| 2494 | die Präzision          | precision                    | precyzja                      |
| 2495 | die Reproduzierbarkeit | reproducibility              | odtwarzalność                 |
| 2496 | erforschen             | to research / to investigate | badać naukowo                 |
| 2497 | analysieren            | to analyze                   | analizować                    |
| 2498 | berechnen              | to calculate                 | obliczać                      |
| 2499 | simulieren             | to simulate                  | symulować                     |
| 2500 | kalibrieren            | to calibrate                 | kalibrować                    |

***


# Week 6 — Observability, Performance & Reliability.

Focus: Cloud Logging, Cloud Monitoring, Cloud Trace, OpenTelemetry, SLOs, troubleshooting, and cost optimization.

## Field 6.1 — Logging & Monitoring.

**126. What is the difference between logs, metrics, and traces?**

Logs represent individual timestamped events containing detailed information about application execution.

Metrics are numerical measurements collected over time and used for monitoring, alerting and performance analysis.

Traces represent the execution path of individual requests across distributed components, using spans to identify
latency and dependencies.

In Google Cloud, I would use Cloud Logging, Cloud Monitoring and Cloud Trace, combined with OpenTelemetry instrumentation
to correlate telemetry across microservices.

**Key exam cheat sheet**

| Exam keyword                      | Think of          |
|-----------------------------------|-------------------|
| Individual application event      | Logs              |
| Numerical time-series measurement | Metrics           |
| Distributed request execution     | Traces            |
| Structured JSON events            | Cloud Logging     |
| Dashboards and alerting           | Cloud Monitoring  |
| Distributed latency analysis      | Cloud Trace       |
| Individual traced operation       | Span              |
| Request correlation               | Trace ID          |
| Java application metrics          | Micrometer        |
| Vendor-neutral instrumentation    | OpenTelemetry     |
| Latency percentiles               | p50, p95, p99     |
| Cross-service context propagation | W3C Trace Context |

> Memory phrase: Metrics detect, traces locate, logs explain.

> Key exam takeaway: These mechanisms complement rather than replace each other. Effective observability requires correlating
all three to understand system behavior and investigate production failures.

***

## TOP 2501–2520

| Nr   | Niemiecki             | Angielski             | Polski                       |
|------|-----------------------|-----------------------|------------------------------|
| 2501 | die Ökologie          | ecology               | ekologia                     |
| 2502 | das Ökosystem         | ecosystem             | ekosystem                    |
| 2503 | die Artenvielfalt     | species diversity     | różnorodność gatunkowa       |
| 2504 | die Biodiversität     | biodiversity          | różnorodność biologiczna     |
| 2505 | der Lebensraum        | habitat               | siedlisko / środowisko życia |
| 2506 | die Tierart           | animal species        | gatunek zwierzęcia           |
| 2507 | die Pflanzenart       | plant species         | gatunek rośliny              |
| 2508 | die Population        | population            | populacja                    |
| 2509 | die Nahrungskette     | food chain            | łańcuch pokarmowy            |
| 2510 | das Gleichgewicht     | balance / equilibrium | równowaga                    |
| 2511 | die Evolution         | evolution             | ewolucja                     |
| 2512 | die Anpassung         | adaptation            | przystosowanie / adaptacja   |
| 2513 | die Fortpflanzung     | reproduction          | rozmnażanie                  |
| 2514 | die Bestäubung        | pollination           | zapylanie                    |
| 2515 | das Artensterben      | species extinction    | wymieranie gatunków          |
| 2516 | das Naturschutzgebiet | nature reserve        | rezerwat przyrody            |
| 2517 | der Nationalpark      | national park         | park narodowy                |
| 2518 | der Regenwald         | rainforest            | las deszczowy                |
| 2519 | das Feuchtgebiet      | wetland               | obszar podmokły              |
| 2520 | das Korallenriff      | coral reef            | rafa koralowa                |

***


**127. How would you implement structured JSON logging in a Spring Boot application running on Cloud Run?**

I would use SLF4J with Logback and configure structured JSON logging in Spring Boot.

I would include contextual fields such as severity, operation name, business identifiers and trace information.

The application would write JSON logs to standard output, allowing Cloud Run to automatically collect and forward them
to Cloud Logging.

This enables structured filtering, log-based metrics, alerting and distributed trace correlation without installing
additional logging agents.

**Key exam cheat sheet**

| Exam keyword                          | Think of                   |
|---------------------------------------|----------------------------|
| Java logging abstraction              | SLF4J                      |
| Logging implementation                | Logback / Log4j2           |
| Machine-readable logging              | Structured JSON            |
| Native Spring Boot structured logging | Spring Boot 3.4+           |
| Additional contextual fields          | MDC / key-value pairs      |
| Automatic Cloud Run logging           | stdout / stderr            |
| Structured log data                   | jsonPayload                |
| Unstructured log data                 | textPayload                |
| Log severity                          | severity field             |
| Search application logs               | Logs Explorer              |
| Distributed log correlation           | Trace ID                   |
| Generate metrics from logs            | Log-based metrics          |
| Protect sensitive information         | Log masking / allowlisting |

> Memory phrase: SLF4J abstracts, Logback formats, Cloud Run collects, Cloud Logging analyses.

> Key exam takeaway: On Cloud Run, write structured JSON logs to standard output and let Google Cloud handle collection,
storage and querying.

***

## TOP 2521–2540

| Nr   | Niemiecki                | Angielski             | Polski                        |
|------|--------------------------|-----------------------|-------------------------------|
| 2521 | der Klimawandel          | climate change        | zmiana klimatu                |
| 2522 | die Erderwärmung         | global warming        | globalne ocieplenie           |
| 2523 | der Treibhauseffekt      | greenhouse effect     | efekt cieplarniany            |
| 2524 | das Treibhausgas         | greenhouse gas        | gaz cieplarniany              |
| 2525 | die Atmosphäre           | atmosphere            | atmosfera                     |
| 2526 | die Ozonschicht          | ozone layer           | warstwa ozonowa               |
| 2527 | die Emission             | emission              | emisja                        |
| 2528 | der CO₂-Ausstoß          | CO₂ emissions         | emisja dwutlenku węgla        |
| 2529 | der CO₂-Fußabdruck       | carbon footprint      | ślad węglowy                  |
| 2530 | die Klimaneutralität     | climate neutrality    | neutralność klimatyczna       |
| 2531 | die Dürre                | drought               | susza                         |
| 2532 | die Hitzewelle           | heatwave              | fala upałów                   |
| 2533 | die Überschwemmung       | flood                 | powódź / zalanie              |
| 2534 | das Hochwasser           | high water / flooding | wezbranie wód / powódź        |
| 2535 | der Meeresspiegel        | sea level             | poziom morza                  |
| 2536 | der Gletscher            | glacier               | lodowiec                      |
| 2537 | der Niederschlag         | precipitation         | opad atmosferyczny            |
| 2538 | die Bodenerosion         | soil erosion          | erozja gleby                  |
| 2539 | die Naturkatastrophe     | natural disaster      | klęska żywiołowa              |
| 2540 | das Extremwetterereignis | extreme weather event | ekstremalne zjawisko pogodowe |

***


**128. How would you correlate logs across multiple microservices processing the same request?**

I would use OpenTelemetry or Micrometer tracing to propagate a common Trace ID across microservices suing the W3C Trace
Context standard.

Each service would include the Trace ID and its operation-specific Span ID in structured JSON logs.

I would configure Cloud Logging-compatible trace fields to correlate log entries across services and associate them with
distributed traces in Cloud Trace.

**Key exam cheat sheet**

| Exam keyword                        | Think of                       |
|-------------------------------------|--------------------------------|
| Distributed request identification  | Trace ID                       |
| Individual operation identification | Span ID                        |
| Cross-service trace propagation     | W3C Trace Context              |
| HTTP trace propagation              | traceparent header             |
| Asynchronous trace propagation      | Pub/Sub message attributes     |
| Automatic instrumentation           | OpenTelemetry                  |
| Spring Boot tracing                 | Micrometer Tracing             |
| Logging context                     | SLF4J MDS                      |
| Cloud Logging trace correlation     | `logging.googleapis.com/trace` |
| Distributed execution visualization | Cloud Trace                    |
| Search correlated logs              | Logs Explorer                  |

> Memory phrase: One request, one trace, multiple spans, correlated logs.

> Key exam takeaway: Generating a Trace ID is only the first step. Propagating it consistently across synchronous and
asynchronous communication boundaries enables distributed observability.

***

## TOP 2541–2560

| Nr   | Niemiecki               | Angielski             | Polski                     |
|------|-------------------------|-----------------------|----------------------------|
| 2541 | die erneuerbare Energie | renewable energy      | energia odnawialna         |
| 2542 | die Solarenergie        | solar energy          | energia słoneczna          |
| 2543 | die Windenergie         | wind energy           | energia wiatrowa           |
| 2544 | die Wasserkraft         | hydropower            | energia wodna              |
| 2545 | die Geothermie          | geothermal energy     | energia geotermalna        |
| 2546 | die Biomasse            | biomass               | biomasa                    |
| 2547 | das Biogas              | biogas                | biogaz                     |
| 2548 | die Kernenergie         | nuclear energy        | energia jądrowa            |
| 2549 | der fossile Brennstoff  | fossil fuel           | paliwo kopalne             |
| 2550 | das Erdöl               | crude oil / petroleum | ropa naftowa               |
| 2551 | das Erdgas              | natural gas           | gaz ziemny                 |
| 2552 | die Kohle               | coal                  | węgiel                     |
| 2553 | das Kraftwerk           | power plant           | elektrownia                |
| 2554 | die Windkraftanlage     | wind turbine          | turbina wiatrowa           |
| 2555 | die Photovoltaikanlage  | photovoltaic system   | instalacja fotowoltaiczna  |
| 2556 | die Wärmepumpe          | heat pump             | pompa ciepła               |
| 2557 | der Energiespeicher     | energy storage system | magazyn energii            |
| 2558 | die Energieeffizienz    | energy efficiency     | efektywność energetyczna   |
| 2559 | die Energieversorgung   | energy supply         | zaopatrzenie w energię     |
| 2560 | die Energiewende        | energy transition     | transformacja energetyczna |

***


**129. What are log-based metrics, and when would you use them?**

Log-based metrics are numerical measurements generated from logs entries matching predefined filters.

I would use counter metrics to count application errors or business events and distribution metrics to analyze numerical
values extracted from structured logs.

These metrics can be integrated with Cloud Monitoring to create dashboards and alerting policies. They are particularly
useful when the required information is already available in logs but no corresponding native metric exists.

**Key exam cheat sheet**

| Exam keyword                         | Think of                 |
|--------------------------------------|--------------------------|
| Generate metrics from logs           | Log-based metrics        |
| Count matching events                | Counter metric           |
| Extract numerical measurements       | Distributed metric       |
| Select relevant log entries          | Logging filter           |
| Extract structured values            | jsonPayload              |
| Visualize metric trends              | Cloud Monitoring         |
| Automatic incident notification      | Alerting policy          |
| Direct Java instrumentation          | Micrometer               |
| Too many unique label values         | High cardinality         |
| Historical log analysis              | Log Analytics / BigQuery |
| Existing infrastructure measurements | Native metrics           |

> Memory phrase: Filter logs, count events, extract values, monitor and alert.

> Key exam takeaway: Use native metrics when available, log-based metrics when information already exists in logs, and
custom instrumentation when neither provides the required measurements.

***

## TOP 2561–2580

| Nr   | Niemiecki                 | Angielski                        | Polski                                  |
|------|---------------------------|----------------------------------|-----------------------------------------|
| 2561 | der Umweltschutz          | environmental protection         | ochrona środowiska                      |
| 2562 | die Umweltverschmutzung   | environmental pollution          | zanieczyszczenie środowiska             |
| 2563 | die Luftverschmutzung     | air pollution                    | zanieczyszczenie powietrza              |
| 2564 | die Wasserverschmutzung   | water pollution                  | zanieczyszczenie wody                   |
| 2565 | die Lärmbelastung         | noise pollution / noise exposure | uciążliwość hałasu / narażenie na hałas |
| 2566 | der Feinstaub             | particulate matter               | pył zawieszony                          |
| 2567 | der Schadstoff            | pollutant / harmful substance    | substancja szkodliwa / zanieczyszczenie |
| 2568 | das Abwasser              | wastewater / sewage              | ścieki                                  |
| 2569 | die Kläranlage            | wastewater treatment plant       | oczyszczalnia ścieków                   |
| 2570 | das Grundwasser           | groundwater                      | wody gruntowe                           |
| 2571 | das Trinkwasser           | drinking water                   | woda pitna                              |
| 2572 | die Abholzung             | deforestation                    | wylesianie / wycinka lasów              |
| 2573 | die Aufforstung           | afforestation / reforestation    | zalesianie                              |
| 2574 | der Naturschutz           | nature conservation              | ochrona przyrody                        |
| 2575 | der Artenschutz           | species conservation             | ochrona gatunkowa                       |
| 2576 | der Klimaschutz           | climate protection               | ochrona klimatu                         |
| 2577 | die Renaturierung         | ecological restoration           | renaturyzacja                           |
| 2578 | die Bodenversiegelung     | soil sealing                     | uszczelnianie powierzchni gleby         |
| 2579 | die Ressourcenknappheit   | resource scarcity                | niedobór zasobów                        |
| 2580 | die Umweltverträglichkeit | environmental compatibility      | przyjazność dla środowiska              |

***


**130. How would you design dashboards to monitor the health of a production Java application?**

I would design Cloud Monitoring dashboards around the four golden signals: latency, traffic, errors and saturation.

Using Spring Boot Actuator and Micrometer, I would collect JVM metrics, garbage collection statistics, HTTP request
metrics and database connection pool measurements.

I would also monitor Cloud Run infrastructure and downstream dependencies, configure SLO-based alerting and use Grafana
as an optional visualization platform.

**Key exam cheat sheet**

| Exam keyword                       | Think of                             |
|------------------------------------|--------------------------------------|
| Production health dashboard        | Cloud Monitoring                     |
| Four Golden Signals                | Latency, traffic, errors, saturation |
| Java application instrumentation   | Micrometer                           |
| Spring Boot operational endpoints  | Actuator                             |
| JVM memory pressure                | Heap utilization and GC pauses       |
| Database connection saturation     | HikariCP metrics                     |
| Prometheus-compatible monitoring   | Managed Service for Prometheus       |
| Alternative visualization platform | Grafana                              |
| User experience measurements       | SLIs                                 |
| Reliability targets                | SLOs                                 |
| Excessive reliability degradation  | Error-budget burn rate               |
| Automatic incident notification    | Alerting policies                    |

> Memory phrase: Monitor the user first, the application second, the JVM third and dependencies throughout.

> Key exam takeaway: JVM metrics explain application behavior, but the Four Golden Signals determine whether the service
is healthy from an operational perspective.

> Field 6.1 master memory phrase: Metrics detect, traces locate, logs explain, dashboards visualize and alerts notify.

***

## TOP 2581–2600

| Nr   | Niemiecki               | Angielski                    | Polski                           |
|------|-------------------------|------------------------------|----------------------------------|
| 2581 | die Abfallwirtschaft    | waste management             | gospodarka odpadami              |
| 2582 | die Mülltrennung        | waste separation             | segregacja śmieci                |
| 2583 | die Müllabfuhr          | garbage collection           | wywóz śmieci                     |
| 2584 | die Mülldeponie         | landfill                     | składowisko odpadów              |
| 2585 | die Müllverbrennung     | waste incineration           | spalanie odpadów                 |
| 2586 | das Recycling           | recycling                    | recykling                        |
| 2587 | die Wiederverwendung    | reuse                        | ponowne wykorzystanie            |
| 2588 | die Kreislaufwirtschaft | circular economy             | gospodarka o obiegu zamkniętym   |
| 2589 | der Restmüll            | residual waste               | odpady zmieszane                 |
| 2590 | der Biomüll             | organic waste                | bioodpady                        |
| 2591 | der Sondermüll          | hazardous / special waste    | odpady niebezpieczne / specjalne |
| 2592 | der Elektroschrott      | electronic waste             | elektrośmieci                    |
| 2593 | das Mikroplastik        | microplastics                | mikroplastik                     |
| 2594 | die Verpackung          | packaging                    | opakowanie                       |
| 2595 | das Pfand               | deposit / refundable deposit | kaucja                           |
| 2596 | entsorgen               | to dispose of                | usuwać / pozbywać się odpadów    |
| 2597 | recyceln                | to recycle                   | poddawać recyklingowi            |
| 2598 | kompostieren            | to compost                   | kompostować                      |
| 2599 | wiederverwenden         | to reuse                     | wykorzystywać ponownie           |
| 2600 | umweltfreundlich        | environmentally friendly     | przyjazny dla środowiska         |

***


## Field 6.2 — Distributed Tracing & OpenTelemetry.

**131. What is distributed tracing, and why is it important in a microservices architecture?**

Distributed tracing is an observability mechanism that tracks individual requests across multiple services in a distributed
system.

Each trace has a common Trace ID and consists of multiple spans representing individual operations, each with a unique
Span ID.

Distributed tracing helps identify performance bottlenecks, dependency failures and request execution paths.

In Google Cloud, I would use OpenTelemetry instrumentation, W3C Trace Context propagation and Cloud Trace for
visualization and performance analysis.

**Key exam cheat sheet**

| Exam keyword                      | Think of            |
|-----------------------------------|---------------------|
| End-to-end request tracking       | Distributed tracing |
| Common request identifier         | Trace ID            |
| Individual operation              | Span                |
| Unique operation identifier       | Span ID             |
| Nested operations                 | Parent-child spans  |
| Cross-service propagation         | W3C Trace Context   |
| Vendor-neutral instrumentation    | OpenTelemetry       |
| Distributed latency visualization | Cloud Trace         |
| Spring Boot tracing               | Micrometer tracing  |
| Reduce telemetry overhead         | Trace sampling      |
| Prioritize slow or failed traces  | Tail-based sampling |
| Correlate traces with logs        | Trace ID            |

> Memory phrase: One trace, many spans, shared context, visible bottlenecks.

> Key exam takeaway: A span represents an operation, not necessarily an entire microservice. A single service can generate
multiple spans for HTTP calls, database queries and internal processing.

***

## TOP 2601–2620

| Nr   | Niemiecki            | Angielski                  | Polski                  |
|------|----------------------|----------------------------|-------------------------|
| 2601 | die Begeisterung     | enthusiasm                 | entuzjazm / zachwyt     |
| 2602 | die Zufriedenheit    | satisfaction / contentment | zadowolenie             |
| 2603 | die Dankbarkeit      | gratitude                  | wdzięczność             |
| 2604 | die Erleichterung    | relief                     | ulga                    |
| 2605 | die Zuneigung        | affection                  | sympatia / przywiązanie |
| 2606 | die Geborgenheit     | sense of security          | poczucie bezpieczeństwa |
| 2607 | die Sehnsucht        | longing / yearning         | tęsknota                |
| 2608 | die Enttäuschung     | disappointment             | rozczarowanie           |
| 2609 | die Verzweiflung     | despair                    | rozpacz                 |
| 2610 | die Frustration      | frustration                | frustracja              |
| 2611 | die Eifersucht       | jealousy                   | zazdrość                |
| 2612 | der Neid             | envy                       | zawiść / zazdrość       |
| 2613 | die Scham            | shame                      | wstyd                   |
| 2614 | das Schuldgefühl     | feeling of guilt           | poczucie winy           |
| 2615 | die Reue             | remorse / regret           | skrucha / żal           |
| 2616 | die Einsamkeit       | loneliness                 | samotność               |
| 2617 | die Unsicherheit     | uncertainty / insecurity   | niepewność              |
| 2618 | das Misstrauen       | distrust / mistrust        | nieufność               |
| 2619 | die Gelassenheit     | composure / serenity       | spokój / opanowanie     |
| 2620 | die Gleichgültigkeit | indifference               | obojętność              |

***


**132. How would you integrate OpenTelemetry with a Spring Boot application?**

I would integrate OpenTelemetry with Spring Boot using Actuator, Micrometer Tracing and the OpenTelemetry bridge.

I would configure automatic instrumentation, W3C Trace Context propagation, sampling and OTLP export to an
OpenTelemetry Collector.

The Collector would process and export telemetry to Google Cloud observability services, including Cloud Trace and
Cloud Monitoring.

Alternatively, I could use the OpenTelemetry Java Agent to instrument existing application with minimal code changes.

**Key exam cheat sheet**

| Exam keyword                          | Think of                         |
|---------------------------------------|----------------------------------|
| Vendor-neutral observability          | OpenTelemetry                    |
| Spring Boot metrics abstraction       | Micrometer                       |
| Spring Boot tracing abstraction       | Micrometer Tracing               |
| Connect Micrometer with OpenTelemetry | `micrometer-tracing-bridge-otel` |
| Instrument without code changes       | OpenTelemetry Java Agent         |
| Telemetry transport protocol          | OTLP                             |
| Centralized telemetry processing      | OpenTelemetry Collector          |
| Reduce telemetry volume               | Sampling                         |
| Cross-service context propagation     | W3C Trace Context                |
| Distributed tracing backend           | Cloud Trace                      |
| Keyless Google Cloud authentication   | ADC                              |
| Batch telemetry export                | Collector batch processor        |

> Memory phrase: Instrument, propagate, sample, collect, export and visualize.

> Key exam takeaway: Micrometer provides the Spring Boot observability abstraction, OpenTelemetry provides standardized
instrumentation and telemetry transport, and Google Cloud provides the observability backends.

***

## TOP 2621–2640

| Nr   | Niemiecki              | Angielski                | Polski                      |
|------|------------------------|--------------------------|-----------------------------|
| 2621 | die Persönlichkeit     | personality              | osobowość                   |
| 2622 | der Charakter          | character                | charakter                   |
| 2623 | die Eigenschaft        | trait / characteristic   | cecha / właściwość          |
| 2624 | die Empathie           | empathy                  | empatia                     |
| 2625 | das Mitgefühl          | compassion               | współczucie                 |
| 2626 | die Aufrichtigkeit     | sincerity                | szczerość                   |
| 2627 | die Bescheidenheit     | modesty                  | skromność                   |
| 2628 | die Großzügigkeit      | generosity               | hojność / wielkoduszność    |
| 2629 | die Hilfsbereitschaft  | helpfulness              | gotowość do pomocy          |
| 2630 | die Rücksichtnahme     | consideration for others | wzgląd na innych            |
| 2631 | die Entschlossenheit   | determination            | zdecydowanie / determinacja |
| 2632 | die Willenskraft       | willpower                | siła woli                   |
| 2633 | die Selbstdisziplin    | self-discipline          | samodyscyplina              |
| 2634 | die Beharrlichkeit     | persistence              | wytrwałość / nieustępliwość |
| 2635 | der Ehrgeiz            | ambition                 | ambicja                     |
| 2636 | die Geduld             | patience                 | cierpliwość                 |
| 2637 | die Sturheit           | stubbornness             | upór                        |
| 2638 | die Arroganz           | arrogance                | arogancja                   |
| 2639 | die Eitelkeit          | vanity                   | próżność                    |
| 2640 | die Selbstbeherrschung | self-control             | samokontrola / opanowanie   |

***


**133. What are trace IDs and span IDs, and how are they propagated between services?**

A Trace ID is a globally unique identifier representing an entire distributed trace, while a Span ID identifies an
individual operation within that trace.

Parent Span IDs establish relationships between operations.

I would use OpenTelemetry and W3C Trace Context to propagate trace identifiers through HTTP headers, gRPC metadata or
Pub/Sub message attributes.

Each receiving service would preserve the Trace ID and generate new Span IDs for its operations, enabling end-to-snd
visualization in Cloud Trace.

**Key exam cheat sheet**

| Exam keyword                     | Think of                  |
|----------------------------------|---------------------------|
| Entire distributed trace         | Trace ID                  |
| Individual operation             | Span ID                   |
| Relationship between operations  | Parent Span ID            |
| Trace ID length                  | 128 bits                  |
| Span ID length                   | 64 bits                   |
| Standard context propagation     | W3C Trace Context         |
| HTTP propagation                 | traceparent               |
| Messaging propagation            | Message attributes        |
| Context injection adn extraction | OpenTelemetry propagators |
| Asynchronous context loss        | Context-aware executors   |
| Trace visualization              | Cloud Trace               |
| Log correlation                  | Trace ID and MDC          |

> Memory phrase: Preserve the trace, create a span, link the parent, propagate the context.

> Key exam takeaway: Trace IDs identify distributed execution, Span IDs, identify individual operations, and context
propagation connects those operations into a coherent distributed trace.

***

## TOP 2641–2660

| Nr   | Niemiecki       | Angielski                  | Polski                                 |
|------|-----------------|----------------------------|----------------------------------------|
| 2641 | einfühlsam      | empathetic / sensitive     | empatyczny / wrażliwy                  |
| 2642 | verständnisvoll | understanding              | wyrozumiały                            |
| 2643 | rücksichtsvoll  | considerate                | taktowny / liczący się z innymi        |
| 2644 | rücksichtslos   | inconsiderate / ruthless   | bezwzględny / nieliczący się z innymi  |
| 2645 | aufgeschlossen  | open-minded                | otwarty na innych i nowe doświadczenia |
| 2646 | zurückhaltend   | reserved / restrained      | powściągliwy                           |
| 2647 | selbstbewusst   | self-confident             | pewny siebie                           |
| 2648 | selbstlos       | selfless                   | bezinteresowny                         |
| 2649 | egoistisch      | selfish                    | egoistyczny                            |
| 2650 | ehrgeizig       | ambitious                  | ambitny                                |
| 2651 | zielstrebig     | goal-oriented / determined | dążący do celu                         |
| 2652 | gewissenhaft    | conscientious              | sumienny                               |
| 2653 | pflichtbewusst  | dutiful / conscientious    | obowiązkowy                            |
| 2654 | nachlässig      | careless / negligent       | niedbały                               |
| 2655 | impulsiv        | impulsive                  | impulsywny                             |
| 2656 | nachtragend     | resentful / unforgiving    | pamiętliwy                             |
| 2657 | nachgiebig      | yielding / accommodating   | ustępliwy                              |
| 2658 | dickköpfig      | stubborn / pigheaded       | uparty                                 |
| 2659 | voreingenommen  | biased / prejudiced        | uprzedzony / stronniczy                |
| 2660 | ausgeglichen    | even-tempered / balanced   | zrównoważony emocjonalnie              |

***


**134. How would you trace a request that travels through Cloud Run, Pub/Sub, and a GKE-based worker?**

I would instrument both the Cloud Run application and the GKE worker using OpenTelemetry.

The Cloud Run publisher would inject trace context into Pub/Sub message attributes. The GKE subscriber would extract this
context and create related processing spans.

I would export telemetry to Cloud Trace to analyze the distributed execution path and use Cloud Logging for correlated
diagnostic information.

Additionally, I would use Cloud Monitoring to investigate Pub/Sub backlog and processing latency.

**Key exam cheat sheet**

| Exam keyword                        | Think of                 |
|-------------------------------------|--------------------------|
| End-to-end distributed tracing      | Cloud Trace              |
| Asynchronous communication boundary | Pub/Sub                  |
| Propagate trace context             | Message attributes       |
| Publisher-side propagation          | Context injection        |
| Subscriber-side propagation         | Context extraction       |
| Standard trace header               | traceparent              |
| Asynchronous span relationships     | Span links               |
| Automatic instrumentation           | OpenTelemetry            |
| Centralized telemetry export        | OpenTelemetry Collector  |
| Trace writing permissions           | `roles/cloudtrace.agent` |
| Messaging backlog and throughput    | Cloud Monitoring         |
| Correlated diagnostic information   | Cloud Logging            |

> Memory phrase: Instrument, inject, publish, extract, process and trace.

> Key exam takeaway: HTTP propagates trace context through headers; Pub/Sub propagates it through message attributes.
Cloud Trace visualizes the execution, while Cloud Monitoring measures system health.

***

## TOP 2661–2680

| Nr   | Niemiecki              | Angielski                  | Polski                 |
|------|------------------------|----------------------------|------------------------|
| 2661 | die Freundschaft       | friendship                 | przyjaźń               |
| 2662 | die Bekanntschaft      | acquaintance               | znajomość              |
| 2663 | die Partnerschaft      | partnership / relationship | partnerstwo / związek  |
| 2664 | die Verwandtschaft     | kinship / relatives        | pokrewieństwo / krewni |
| 2665 | die Bindung            | bond / attachment          | więź / przywiązanie    |
| 2666 | die Verbundenheit      | sense of connection        | poczucie więzi         |
| 2667 | die Zugehörigkeit      | belonging / affiliation    | przynależność          |
| 2668 | der Zusammenhalt       | cohesion / solidarity      | spójność / solidarność |
| 2669 | die Wertschätzung      | appreciation / esteem      | docenianie / uznanie   |
| 2670 | die Anerkennung        | recognition / appreciation | uznanie                |
| 2671 | der Respekt            | respect                    | szacunek               |
| 2672 | die Loyalität          | loyalty                    | lojalność              |
| 2673 | die Treue              | fidelity / faithfulness    | wierność               |
| 2674 | die Gegenseitigkeit    | reciprocity                | wzajemność             |
| 2675 | das Missverständnis    | misunderstanding           | nieporozumienie        |
| 2676 | der Konflikt           | conflict                   | konflikt               |
| 2677 | die Auseinandersetzung | dispute / confrontation    | spór / konfrontacja    |
| 2678 | der Vorwurf            | reproach / accusation      | zarzut / wyrzut        |
| 2679 | die Versöhnung         | reconciliation             | pojednanie             |
| 2680 | die Zurückweisung      | rejection                  | odrzucenie             |

***


**135. How would you investigate a request that has low application processing time but high end-to-end latency?**

I would use Cloud Trace to analyze the distributed request execution path and indentify operations contributing most to
end-to-end latency.

I would investigate network, calls, database queries, connection pool waiting, cold starts and request queueing.

I would correlate traces with Cloud Monitoring metrics and Cloud Logging entries. If significant latency remains
unexplained, I would add OpenTelemetry instrumentation around previously uninstrumented operations.

Finally, I would optimize the identified bottleneck and verify improvements using p95 and p99 latency measurements.

**Key exam cheat sheet**

| Exam keyword                      | Think of                   |
|-----------------------------------|----------------------------|
| Distributed latency investigation | Cloud Trace                |
| Slowest request operation         | Span duration              |
| Unexpected trace duration         | Missing instrumentation    |
| Low CPU but high latency          | I/O waiting or contention  |
| Database connection waiting       | HikariCP saturation        |
| Slow SQL queries                  | Query Insights             |
| Serverless startup overhead       | Clod starts                |
| Asynchronous processing delay     | Pub/Sub backlog            |
| JVM performance investigation     | Java Flight Recorder       |
| Additional operation visibility   | OpenTelemetry custom spans |
| Rare slow requests                | p95 / p99 latency          |
| Correlate system measurements     | Cloud Monitoring           |

> Memory phrase: Trace the request, separate execution from waiting, identify the bottleneck and measure the improvement.

> Key exam takeaway: Optimize the component responsible for latency, not necessarily the component executing application code.

> Field 6.2 master memory phase: Instrument operations, propagate context, collect spans, export telemetry and locate
bottlenecks.

***

## TOP 2681–2700

| Nr   | Niemiecki                        | Angielski                         | Polski                                        |
|------|----------------------------------|-----------------------------------|-----------------------------------------------|
| 2681 | jemanden bewundern               | to admire someone                 | podziwiać kogoś                               |
| 2682 | jemanden schätzen                | to appreciate / value someone     | cenić kogoś                                   |
| 2683 | jemanden beneiden                | to envy someone                   | zazdrościć komuś                              |
| 2684 | jemanden trösten                 | to comfort someone                | pocieszać kogoś                               |
| 2685 | jemanden ermutigen               | to encourage someone              | dodawać komuś odwagi                          |
| 2686 | jemanden beruhigen               | to calm someone down              | uspokajać kogoś                               |
| 2687 | jemandem verzeihen               | to forgive someone                | wybaczać komuś                                |
| 2688 | jemandem vergeben                | to forgive someone                | przebaczać komuś                              |
| 2689 | jemanden beleidigen              | to insult someone                 | obrażać kogoś                                 |
| 2690 | jemanden demütigen               | to humiliate someone              | upokarzać kogoś                               |
| 2691 | jemanden kränken                 | to offend / hurt someone          | urażać kogoś / ranić czyjeś uczucia           |
| 2692 | jemanden hintergehen             | to deceive / betray someone       | oszukiwać / zdradzać kogoś                    |
| 2693 | jemanden beschuldigen            | to accuse someone                 | oskarżać kogoś                                |
| 2694 | jemanden beschwichtigen          | to appease / pacify someone       | łagodzić czyjś gniew / uspokajać kogoś        |
| 2695 | jemanden ausgrenzen              | to exclude / marginalize someone  | wykluczać kogoś                               |
| 2696 | sich versöhnen                   | to reconcile / make peace         | godzić się / pojednać się                     |
| 2697 | sich durchsetzen                 | to assert oneself / prevail       | postawić na swoim / przeforsować swoje zdanie |
| 2698 | sich zurückziehen                | to withdraw                       | wycofywać się                                 |
| 2699 | sich jemandem anvertrauen        | to confide in someone             | zwierzać się komuś                            |
| 2700 | sich in jemanden hineinversetzen | to put oneself in someone's shoes | wczuwać się w czyjąś sytuację                 |

***


## Field 6.3 — SLI, SLO & Reliability Engineering.

**136. What is the difference between an SLI, an SLO, and an SLA?**

An SLI is a quantitative measurement of service reliability, such as availability or request latency.

An SLO defines the target value of an SLI over a specified measurement period.

An SLI is a formal agreement defining service commitments and the consequences of failing to meet them.

I would use Cloud Monitoring to track SLIs, evaluate SLO complaince and monitor error-budget consumption.

**Key exam cheat sheet**

| Exam keyword                      | Think of              |
|-----------------------------------|-----------------------|
| Actual reliability measurement    | SLI                   |
| Internal reliability target       | SLO                   |
| Contractual service commitment    | SLA                   |
| Financial consequences            | SLA violation         |
| Three nines                       | 99.9%                 |
| Permitted unreliability           | Error budget          |
| Speed of error-budget consumption | Brun rate             |
| Reliability safety margin         | SLO stricter than SLA |
| Reliability tracking              | Cloud Monitoring      |
| User-centric reliability          | Google SRE            |

> Memory phrase: SLI measures, SLO targets, SLA promises, error budget permits failure.

> Key exam takeaway: Measure actual reliability with SLIs, manage engineering decisions with SLOs and define contractual
obligations with SLAs.

***

## TOP 2701–2720

| Nr   | Niemiecki        | Angielski                   | Polski                                 |
|------|------------------|-----------------------------|----------------------------------------|
| 2701 | erfassen         | to capture / comprehend     | ujmować / rejestrować / pojmować       |
| 2702 | ermitteln        | to determine / investigate  | ustalać / dochodzić                    |
| 2703 | erschließen      | to deduce / make accessible | wywnioskować / udostępniać             |
| 2704 | einordnen        | to classify / contextualize | klasyfikować / umieszczać w kontekście |
| 2705 | zuordnen         | to assign / associate       | przyporządkowywać                      |
| 2706 | abwägen          | to weigh up / consider      | rozważać / ważyć argumenty             |
| 2707 | abschätzen       | to estimate                 | szacować                               |
| 2708 | hinterlegen      | to deposit / store          | deponować / zapisywać                  |
| 2709 | auswerten        | to evaluate / analyze       | analizować / opracowywać wyniki        |
| 2710 | auslegen         | to interpret                | interpretować                          |
| 2711 | deuten           | to interpret                | interpretować / odczytywać znaczenie   |
| 2712 | veranschaulichen | to illustrate               | obrazować / unaoczniać                 |
| 2713 | verallgemeinern  | to generalize               | uogólniać                              |
| 2714 | präzisieren      | to specify / clarify        | precyzować                             |
| 2715 | konkretisieren   | to make more specific       | konkretyzować                          |
| 2716 | verknüpfen       | to link / interconnect      | łączyć / powiązywać                    |
| 2717 | gegenüberstellen | to contrast / juxtapose     | zestawiać / przeciwstawiać             |
| 2718 | verifizieren     | to verify                   | weryfikować                            |
| 2719 | hinterleuchten   | to backlight                | podświetlać od tyłu                    |
| 2720 | schlussfolgern   | to infer / conclude         | wnioskować / wyciągać wnioski          |

***


**137. How would you define meaningful SLIs and SLOs for a customer-facing REST API?**

I would define user-centric SLIs based on request availability, latency and response correctness.

For each SLI, I would establish a measurable SLO over a defined measurement window, such as 99.99% successful requests
and 99% of request completing within 300 milliseconds over 30 days.

I would maintain an internal SLO stricter than the contractual SLA, provided the additional reliability is economically
justified.

Finally, I would use Cloud Monitoring to track SLO compliance and configure error-budget burn-rate alerts.

**Key exam cheat sheet**

| Exam keyword                     | Think of                   |
|----------------------------------|----------------------------|
| Actual service measurement       | SLI                        |
| Internal reliability target      | SLO                        |
| Contractual commitment           | SLA                        |
| Customer-facing reliability      | User-centric SLIs          |
| Successful request ration        | Availability SLI           |
| Requests below latency threshold | Latency SLI                |
| Correct business responses       | Correctness SLI            |
| Defined evaluation period        | Rolling measurement window |
| Acceptable failure rate          | Error budget               |
| Reliability safety margin        | SLO structer than SLA      |
| Reliability versus cost          | SRE trade-off              |
| SLO compliance tracking          | Cloud Monitoring           |
| Rapid error-budget consumption   | Burn-rate alerting         |

> Memory phrase: Measure what customer experience, set realistic targets, preserve a safety margin and monitor the error
budget.

> Key exam takeaway: Meaningful SLOs measure customer experience rather than infrastructure utilization. Higher availability
targets are not automatically better - they must be justified by business requirements.

***

## TOP 2721–2740

| Nr   | Niemiecki                | Angielski                       | Polski                                  |
|------|--------------------------|---------------------------------|-----------------------------------------|
| 2721 | veranlagten              | to assess for taxation          | wymierzać podatek                       |
| 2722 | veranlassen              | to initiate / arrange           | powodować / zlecać                      |
| 2723 | veranlagungsbezogen      | assessment-related              | związany z wymiarem podatku             |
| 2724 | veranlagungsfrei         | exempt from assessment          | zwolniony z wymiaru podatku             |
| 2725 | veranlagungsfähig        | eligible for assessment         | podlegający wymiarowi podatku           |
| 2726 | veranlagungspflichtig    | subject to assessment           | podlegający obowiązkowi wymiaru podatku |
| 2727 | veranlagungsrelevant     | relevant to assessment          | istotny dla wymiaru podatku             |
| 2728 | veranlagungsbedingt      | assessment-related              | wynikający z wymiaru podatku            |
| 2729 | veranlagungstechnisch    | in terms of tax assessment      | pod względem wymiaru podatku            |
| 2730 | veranlagungsrechtlich    | relating to assessment law      | dotyczący przepisów wymiaru podatku     |
| 2731 | veranlagungsunabhängig   | independent of assessment       | niezależny od wymiaru podatku           |
| 2732 | veranlagungsabhängig     | dependent on assessment         | zależny od wymiaru podatku              |
| 2733 | veranlagungsorientiert   | assessment-oriented             | ukierunkowany na wymiar podatku         |
| 2734 | veranlagungsspezifisch   | assessment-specific             | specyficzny dla wymiaru podatku         |
| 2735 | veranlagungsbezogen      | assessment-related              | związany z wymiarem podatku             |
| 2736 | veranlagungsübergreifend | across assessments              | obejmujący różne okresy rozliczeniowe   |
| 2737 | veranlagungswirksam      | effective for assessment        | mający wpływ na wymiar podatku          |
| 2738 | veranlagungsneutral      | assessment-neutral              | neutralny dla wymiaru podatku           |
| 2739 | veranlagungsgerecht      | appropriate for assessment      | odpowiedni dla wymiaru podatku          |
| 2740 | veranlagungskonform      | compliant with assessment rules | zgodny z zasadami wymiaru podatku       |

***


**138. What is an error budget, and how can it influence deployment decisions?**

An error budget represents the amount of unreliability permitted by an SLO over a defined measurement window.

It helps balance feature development with operational reliability.

When sufficient error budget remains, teams can continue deploying new features. When the budget is nearly exhausted
or consumed rapidly, teams should restrict risky deployments and prioritize reliability improvements.

I would use Cloud Monitoring to track error-budget consumption and configure burn-rate alerts, supported by a predefined
error-budget policy.

**Key exam cheat sheet**

| Exam keyword                    | Think of               |
|---------------------------------|------------------------|
| Permitted unreliability         | Error budget           |
| Error-budget calculation        | 100% - SLO             |
| Actual failures                 | Consumed error budget  |
| Speed of budget consumption     | Burn rate              |
| Sustainable consumption rate    | 1 * burn rate          |
| Deployment restrictions         | Error-budget policy    |
| Exhausted error budget          | Prioritize reliability |
| Rapid reliability deterioration | Burn-rate alerts       |
| SLO tracking                    | Cloud Monitoring       |
| Innovation versus reliability   | Google SRE             |

> Memory phrase: Set the objective, calculate the budget, monitor the burn, control the releases.

> Key exam takeaway: Error budgets transform reliability measurements into objective engineering and deployment decisions.

***

## TOP 2741–2760

| Nr   | Niemiecki                           | Angielski                       | Polski                            |
|------|-------------------------------------|---------------------------------|-----------------------------------|
| 2741 | anknüpfen an (+ Akk.)               | to build on / link to           | nawiązywać do                     |
| 2742 | anspielen auf (+ Akk.)              | to allude to                    | robić aluzję do                   |
| 2743 | eingehen auf (+ Akk.)               | to address / respond to         | odnosić się do                    |
| 2744 | zurückgreifen auf (+ Akk.)          | to resort to / draw on          | sięgać po / korzystać z           |
| 2745 | zurückführen auf (+ Akk.)           | to attribute to / trace back to | przypisywać czemuś / wywodzić z   |
| 2746 | beruhen auf (+ Dat.)                | to be based on                  | opierać się na                    |
| 2747 | resultieren aus (+ Dat.)            | to result from                  | wynikać z                         |
| 2748 | hervorgehen aus (+ Dat.)            | to emerge from                  | wyłaniać się z / wynikać z        |
| 2749 | sich ableiten lassen aus (+ Dat.)   | to be derivable from            | dać się wyprowadzić z             |
| 2750 | sich stützen auf (+ Akk.)           | to rely on / be based on        | opierać się na                    |
| 2751 | sich berufen auf (+ Akk.)           | to invoke / refer to            | powoływać się na                  |
| 2752 | sich auseinandersetzen mit (+ Dat.) | to engage with / deal with      | zajmować się / konfrontować się z |
| 2753 | sich befassen mit (+ Dat.)          | to deal with / examine          | zajmować się czymś                |
| 2754 | sich abfinden mit (+ Dat.)          | to come to terms with           | pogodzić się z                    |
| 2755 | sich distanzieren von (+ Dat.)      | to distance oneself from        | dystansować się od                |
| 2756 | sich abgrenzen von (+ Dat.)         | to distinguish oneself from     | odgraniczać się od                |
| 2757 | sich widmen (+ Dat.)                | to devote oneself to            | poświęcać się czemuś              |
| 2758 | sich hüten vor (+ Dat.)             | to beware of                    | wystrzegać się                    |
| 2759 | sich sträuben gegen (+ Akk.)        | to resist                       | wzbraniać się przed               |
| 2760 | sich wehren gegen (+ Akk.)          | to defend oneself against       | bronić się przed                  |

***


**139. How would you design alerts that detect real user-impacting problems while minimizing alert fatigue?**

I would design alerts around user-centric SLIs, such as availability, request latency and successful business operations.

I would implement SLO-based multi-window burn-rate alerting to detect significant reliability degradation while avoiding
notifications caused by temporary fluctuations.

I would classify alerts by severity, route critical incidents to on-call engineers and create tickets for non-urgent problems.

Additionally, I would configure appropriate observation windows, notification deduplication where supported, maintenance
snoozes and actionable troubleshooting runbooks.

**Key exam cheat sheet**

| Exam keyword                     | Think of               |
|----------------------------------|------------------------|
| Excessive notifications          | Alert fatigue          |
| Customer-facing problems         | Symptom-based alerting |
| Temporary metric fluctuations    | Retest window          |
| Reliability degradation          | SLO-based alerting     |
| Rapid error-budget consumption   | Burn-rate alerts       |
| Balance sensitivity and noise    | Multi-window alerting  |
| Critical incident                | On-call paging         |
| Non-urgent degradation           | Engineering ticket     |
| Planned maintenance              | Snooze                 |
| Repeated notifications           | Deduplication          |
| Incident resolution instructions | Runbook                |
| Google Cloud alerting            | Cloud Monitoring       |

> Memory phrase: Alert on symptoms, filter noise, monitor burn rate and page only when action is required.

> Key exam takeaway: Every paging alert should be actionable, urgent and associated with actual or imminent reliability
degradation.

***

## TOP 2761–2780

| Nr   | Niemiecki                           | Angielski                               | Polski                              |
|------|-------------------------------------|-----------------------------------------|-------------------------------------|
| 2761 | jemanden aufklären über (+ Akk.)    | to inform someone about                 | uświadamiać kogoś w zakresie czegoś |
| 2762 | jemanden unterrichten über (+ Akk.) | to inform someone about                 | informować kogoś o czymś            |
| 2763 | jemanden hinweisen auf (+ Akk.)     | to draw someone's attention to          | zwracać komuś uwagę na              |
| 2764 | jemanden verpflichten zu (+ Dat.)   | to oblige someone to                    | zobowiązywać kogoś do               |
| 2765 | jemanden befähigen zu (+ Dat.)      | to enable someone to                    | uzdalniać kogoś do                  |
| 2766 | jemanden verleiten zu (+ Dat.)      | to tempt someone into                   | skłaniać kogoś do                   |
| 2767 | jemanden abhalten von (+ Dat.)      | to deter someone from                   | powstrzymywać kogoś od              |
| 2768 | jemanden befreien von (+ Dat.)      | to free someone from                    | uwalniać kogoś od                   |
| 2769 | jemanden entlasten                  | to relieve someone                      | odciążać kogoś                      |
| 2770 | jemandem etwas zumuten              | to expect someone to endure something   | wymagać od kogoś znoszenia czegoś   |
| 2771 | jemandem etwas zutrauen             | to believe someone capable of something | wierzyć w czyjeś możliwości         |
| 2772 | jemandem etwas unterstellen         | to impute something to someone          | przypisywać komuś coś bezpodstawnie |
| 2773 | jemandem etwas vorenthalten         | to withhold something from someone      | pozbawiać kogoś czegoś / zatajać    |
| 2774 | jemandem etwas einräumen            | to grant someone something              | przyznawać komuś coś                |
| 2775 | jemandem etwas zugestehen           | to concede / grant someone something    | przyznawać komuś coś                |
| 2776 | jemandem entgegenkommen             | to accommodate someone                  | wychodzić komuś naprzeciw           |
| 2777 | jemandem beistehen                  | to stand by / support someone           | wspierać kogoś                      |
| 2778 | jemandem beipflichten               | to agree with someone                   | przyznawać komuś rację              |
| 2779 | jemandem nachgeben                  | to give in to someone                   | ustępować komuś                     |
| 2780 | jemandem misstrauen                 | to distrust someone                     | nie ufać komuś                      |

***


**140. What is the difference between availability, reliability, and resilience?**

Availability describes whether a system is accessible and operational when required.

Reliability describes its ability to perform intended functions correctly and consistently over time.

Resilience describes its ability to withstand disruptions, maintain acceptable functionality and recover from failures.

I would improve availability through redundancy, reliability through transactional consistency and idempotency, and
resilience through fault-tolerant architecture, retries and graceful degradation.

**Key exam cheat sheet**

| Exam keyword                         | Think of             |
|--------------------------------------|----------------------|
| System accessible                    | Availability         |
| Consistent and correct execution     | Reliability          |
| Withstand and recover from failures  | Resilience           |
| Redundant infrastructure             | High availability    |
| Duplicate processing prevention      | Idempotency          |
| Temporary dependency failure         | Circuit breaker      |
| Partial functionality during failure | Graceful degradation |
| Asynchronous failure isolation       | Pub/Sub              |
| Recovery time objective              | RTO                  |
| Acceptable data loss                 | RPO                  |
| Testing failure scenarios            | Chaos engineering    |

> Memory phrase: Availability means accessible, reliability means correct, resilience means withstand and recover.

> Field 6.3 master memory phrase: Measure customer experience, define reliability objectives, manage error budgets, alert
on symptoms and design for failure.

***

## TOP 2781–2800

| Nr   | Niemiecki                | Angielski                          | Polski                             |
|------|--------------------------|------------------------------------|------------------------------------|
| 2781 | veranlassen              | to cause / arrange                 | powodować / zlecać                 |
| 2782 | unterbinden              | to prevent / suppress              | powstrzymywać / udaremniać         |
| 2783 | eindämmen                | to contain / curb                  | ograniczać / hamować               |
| 2784 | unterdrücken             | to suppress                        | tłumić                             |
| 2785 | untergraben              | to undermine                       | podważać / osłabiać                |
| 2786 | beeinträchtigen          | to impair / adversely affect       | negatywnie wpływać / upośledzać    |
| 2787 | beeinträchtigungsfrei    | unimpaired                         | wolny od zakłóceń                  |
| 2788 | beeinträchtigungsarm     | minimally disruptive               | powodujący niewielkie zakłócenia   |
| 2789 | beeinträchtigungsbedingt | caused by impairment               | wynikający z ograniczenia          |
| 2790 | beeinträchtigungsbezogen | impairment-related                 | związany z ograniczeniem           |
| 2791 | aufrechterhalten         | to maintain / sustain              | utrzymywać / podtrzymywać          |
| 2792 | auflösen                 | to dissolve / disband              | rozpuszczać / rozwiązywać          |
| 2793 | aufschieben              | to postpone                        | odkładać na później                |
| 2794 | nachlassen               | to decrease / subside              | słabnąć / ustępować                |
| 2795 | nachweisen               | to demonstrate / prove             | wykazywać / udowadniać             |
| 2796 | nachbessern              | to rectify / improve               | poprawiać / usuwać niedociągnięcia |
| 2797 | nachkommen (+ Dat.)      | to comply with / fulfill           | wywiązywać się z                   |
| 2798 | standhalten (+ Dat.)     | to withstand                       | wytrzymywać / stawiać opór         |
| 2799 | voranschreiten           | to progress / advance              | postępować / posuwać się naprzód   |
| 2800 | sich bewähren            | to prove effective / prove oneself | sprawdzać się / zdawać egzamin     |

***


## Field 6.4 — Performance & Cost Optimization.

**141. How would you investigate high CPU utilization in a Java application running on Cloud Run?**

I would start by analysing Cloud Monitoring metrics and correlating CPU utilization with request throughput, latency,
concurrency and garbage collection activity.

I would then use Java Flight Recorder or a CPU profiler to identify computationally expensive methods and CPU-intensive
threads.

Based on the findings, I would optimize application code, JVM configuration or Cloud Run resource allocation and concurrency
settings.

Finally, I would perform load testing to verify performance improvements and resource efficiency. 

**Key exam cheat sheet**

| Exam keyword                         | Think of              |
|--------------------------------------|-----------------------|
| Infrastructure CPU utilization       | Cloud Monitoring      |
| CPU-intensive methods                | CPU profiler          |
| Continuous Java diagnostics          | Java Flight Recorder  |
| Busy threads                         | `top -H`              |
| Thread stack traces                  | `jstack`              |
| Heap memory investigation            | `jmap`                |
| JVM diagnostic commands              | `jcmd`                |
| Excessive object allocation          | Allocation profiling  |
| Garbage collection overhead          | GC metrics and JFR    |
| Single-threaded CPU bottleneck       | vCPU hotspots         |
| Serverless scaling configuration     | Cloud Run concurrency |
| Performance improvement verification | Load Testing          |

> Memory phrase: Monitor the CPU, profile the methods, indentify the bottleneck, optimize and benchmark.

> Key exam takeaway: Cloud Monitoring identifies resource saturation, Cloud Trace identifies slow operations, and CPU
profiling identifies expensive code.

***

## TOP 2801–2820

| Nr   | Niemiecki               | Angielski                           | Polski                              |
|------|-------------------------|-------------------------------------|-------------------------------------|
| 2801 | der Zusammenhang        | connection / context                | związek / zależność / kontekst      |
| 2802 | der Sachverhalt         | facts of a matter                   | stan faktyczny                      |
| 2803 | der Umstand             | circumstance                        | okoliczność                         |
| 2804 | die Gegebenheit         | existing circumstance               | zastana okoliczność / uwarunkowanie |
| 2805 | die Hinsicht            | respect / aspect                    | wzgląd / aspekt                     |
| 2806 | der Aspekt              | aspect                              | aspekt                              |
| 2807 | der Gesichtspunkt       | point of view                       | punkt widzenia                      |
| 2808 | der Standpunkt          | standpoint                          | stanowisko / punkt widzenia         |
| 2809 | die Auffassung          | view / conception                   | pogląd / sposób rozumienia          |
| 2810 | die Annahme             | assumption                          | założenie / przypuszczenie          |
| 2811 | die Vermutung           | supposition                         | przypuszczenie                      |
| 2812 | die Schlussfolgerung    | conclusion / inference              | wniosek                             |
| 2813 | die Begründung          | justification / reasoning           | uzasadnienie                        |
| 2814 | die Behauptung          | claim / assertion                   | twierdzenie                         |
| 2815 | der Einwand             | objection                           | zastrzeżenie / kontrargument        |
| 2816 | der Widerspruch         | contradiction / objection           | sprzeczność / sprzeciw              |
| 2817 | die Übereinstimmung     | agreement / correspondence          | zgodność                            |
| 2818 | die Erkenntnisgrundlage | basis of knowledge                  | podstawa poznawcza                  |
| 2819 | die Tragweite           | significance / implications         | doniosłość / zakres konsekwencji    |
| 2820 | die Aussagekraft        | explanatory power / informativeness | wartość informacyjna / wymowa       |

***


**142. How would you diagnose memory leaks and excessive garbage collection in a containerized JVM?**

I would monitor JVM heap utilization, allocation rates, garbage collection pauses and container memory consumption
using Cloud Monitoring and Micrometer.

I would collect heap dumps using `jcmd` or `jmap` and analyze retained objects using Eclipse MAT. Additionally, I would
use Java Flight Recorder to identify excessive allocation and garbage collection overhead.

I would distinguish Java heap exhaustion from container-level memory exhaustion and ensure sufficient memory headroom
from native JVM components.

**Key exam cheat sheet**

| Exam keyword                 | Think of                     |
|------------------------------|------------------------------|
| Heap memory snapshot         | `jmap` / `jcmd`              |
| Heap dump analysis           | Eclipse MAT                  |
| Retained objects             | Dominator tree               |
| Object retention references  | Paths to GC roots            |
| Allocation hotspots          | JFR                          |
| Increasing post-GC baseline  | Potential memory leak        |
| Frequent GC, stable baseline | Allocation pressure          |
| Automatic OOM heap dump      | `HeapDumpOnOutOfMemoryError` |
| Garbage collection logging   | `-Xlog:gc*`                  |
| Native memory investigation  | Native Memory Tracking       |
| Container memory exhaustion  | OOM termination              | 
| JVM memory headroom          | MaxRAMPercentage             |
| JVM application metrics      | Micrometer                   |
| Infrastructure metrics       | Cloud Monitoring             |

> Memory phrase: Monitor the heap, inspect retained objects, profile allocations and reserve native memory headroom.

> Key exam takeaway: Container memory consumption is not equivalent to JVM heap consumption. Increasing the maximum heap
size can actually make container-level memory exhaustion worse.

***

## TOP 2821–2840

| Nr   | Niemiecki               | Angielski                     | Polski                           |
|------|-------------------------|-------------------------------|----------------------------------|
| 2821 | das Ausmaß              | extent / magnitude            | rozmiar / skala                  |
| 2822 | der Umfang              | scope / extent                | zakres / rozmiar                 |
| 2823 | der Bestandteil         | component / constituent       | składnik / część składowa        |
| 2824 | das Merkmal             | feature / characteristic      | cecha charakterystyczna          |
| 2825 | die Ausprägung          | manifestation / degree        | przejaw / stopień nasilenia      |
| 2826 | die Beschaffenheit      | nature / condition            | właściwości / charakterystyka    |
| 2827 | der Mangel              | deficiency / defect           | niedobór / wada                  |
| 2828 | das Hindernis           | obstacle                      | przeszkoda                       |
| 2829 | die Einschränkung       | restriction / limitation      | ograniczenie                     |
| 2830 | die Auswirkung          | impact / effect               | skutek / oddziaływanie           |
| 2831 | die Wechselwirkung      | interaction                   | wzajemne oddziaływanie           |
| 2832 | die Ausnahmeregelung    | exemption / special provision | przepis wyjątkowy / odstępstwo   |
| 2833 | der Spielraum           | leeway / room for maneuver    | pole manewru / swoboda działania |
| 2834 | die Vorgehensweise      | approach / procedure          | sposób postępowania              |
| 2835 | die Herangehensweise    | approach                      | sposób podejścia                 |
| 2836 | die Machbarkeit         | feasibility                   | wykonalność                      |
| 2837 | die Wirksamkeit         | effectiveness                 | skuteczność                      |
| 2838 | die Beständigkeit       | stability / durability        | trwałość / stałość               |
| 2839 | die Verhältnismäßigkeit | proportionality               | proporcjonalność                 |
| 2840 | die Zweckmäßigkeit      | expediency / suitability      | celowość / zasadność             |

***


**143. How do Cloud Run concurrency, CPU allocation, minimum instances, and maximum instances affect performance and cost?**

Cloud Run concurrency controls how many simultaneous requests an instance can process. Higher concurrency can improve
resource utilization and reduce costs, particularly for I/O-bound workloads.

CPU allocation affects computational capacity, while the billing mode determines CPU availability outside request processing.

Minimum instances reduce cold-start latency but introduce idle costs. Maximum instances limit horizontal scaling and help
protect downstream dependencies.

I would use load testing and Cloud Monitoring to optimize these parameters based on latency, throughput, resource utilization
and cost.

**Key exam cheat sheet**

| Exam keyword                       | Think of                      |
|------------------------------------|-------------------------------|
| Simultaneous requests per instance | Concurrency                   |
| I/O-bound workload                 | Higher concurrency            |
| CPU-bound workload                 | Lower concurrency or more CPU |
| Single-threaded bottleneck         | vCPU hotspots                 |
| Background processing              | Instance-based billing        |
| Reduce cold starts                 | Minimum instances             |
| Scale to zero                      | Minimum instances = 0         |
| Protect downstream dependencies    | Maximum instances             |
| Database connection exhaustion     | Instances * pool size         |
| resource right-sizing              | Load testing                  |
| Performance and cost analysis      | Cloud Monitoring              |

> Memory phrase: Concurrency shares, CPU computes, minimum instances stay warm, maximum instances limit scaling.

> Key exam takeaway: Optimize Cloud Run configuration for the entire distributed system, not just the application container.
Higher concurrency and more instances do not automatically improve performance.

***

## TOP 2841–2860

| Nr   | Niemiecki        | Angielski                           | Polski                            |
|------|------------------|-------------------------------------|-----------------------------------|
| 2841 | unergründlich    | unfathomable                        | niezgłębiony                      |
| 2842 | erschöpfend      | exhaustive / comprehensive          | wyczerpujący                      |
| 2843 | ausschweifend    | rambling / extravagant              | rozwlekły / rozrzutny             |
| 2844 | lückenlos        | complete / without gaps             | kompletny / bez luk               |
| 2845 | widerspruchsfrei | consistent / free of contradictions | niesprzeczny                      |
| 2846 | aussagekräftig   | informative / meaningful            | miarodajny / wymowny              |
| 2847 | aussichtslos     | hopeless                            | beznadziejny / bez perspektyw     |
| 2848 | aussichtsreich   | promising                           | obiecujący / rokujący             |
| 2849 | aufschlussreich  | insightful / revealing              | pouczający / dostarczający wiedzy |
| 2850 | stichhaltig      | sound / well-founded                | zasadny / przekonujący            |
| 2851 | schlüssig        | coherent / conclusive               | logiczny / spójny                 |
| 2852 | plausibel        | plausible                           | wiarygodny / prawdopodobny        |
| 2853 | fundiert         | well-founded                        | dobrze uzasadniony / ugruntowany  |
| 2854 | sachlich         | objective / factual                 | rzeczowy / obiektywny             |
| 2855 | sachgerecht      | appropriate / technically correct   | właściwy / merytorycznie poprawny |
| 2856 | zweckmäßig       | expedient / appropriate             | celowy / odpowiedni               |
| 2857 | hinreichend      | sufficient                          | wystarczający                     |
| 2858 | unzureichend     | insufficient                        | niewystarczający                  |
| 2859 | unerheblich      | insignificant / irrelevant          | nieistotny                        |
| 2860 | hinfällig        | obsolete / no longer applicable     | nieaktualny / bezprzedmiotowy     |

***


**144. How would you optimize the cost of a high-throughput Pub/Sub processing system?**

I would optimize Pub/Sub costs by batching messages, minimizing payload sizes, configuring appropriate retention periods
and removing unnecessary subscriptions.

I would dynamically scale consumer instances based on backlog, processing throughput and latency requirements.

Additionally, I would configure subscriber flow control, implement idempotent processing and minimize unnecessary
cross-region data transfers.

I would use Cloud Monitoring and Cloud Billing reports to evaluate processing efficiency and identify costs drivers.

**Key exam cheat sheet**

| Exam keyword                   | Think of                   |
|--------------------------------|----------------------------|
| Kafka partitions               | Not exposed in Pub/Sub     |
| Parallel message processing    | Shared subscription        |
| Reduce publishing overhead     | Message batching           |
| Small-message billing overhead | 1,000-byte request minimum |
| Reduce idle infrastructure     | Customer autoscaling       |
| Prevent consumer overload      | Flow control               |
| Unnecessary message storage    | Retention configuration    |
| Unnecessary message processing | Subscription filtering     |
| Duplicate processing costs     | Idempotency                |
| Network transfer costs         | Regional colocation        |
| Consumer scaling indicators    | Backlog and message age    |
| Cost analysis                  | Cloud Billing reports      |

> Memory phrase: Batch messages, minimize payloads, scale customers, control retention and avoid unnecessary processing.

> Key exam takeaway: Pub/Sub manages message distribution internally. Unlike Kafka, consumer scaling is not constrained 
by a developer-configured partition count. Optimize based on workload, throughput, latency and downstream capacity.

***

## TOP 2861–2880

| Nr   | Niemiecki         | Angielski                    | Polski                               |
|------|-------------------|------------------------------|--------------------------------------|
| 2861 | ausschlaggebend   | decisive                     | rozstrzygający                       |
| 2862 | unabdingbar       | indispensable                | nieodzowny                           |
| 2863 | unbedenklich      | harmless / unobjectionable   | nieszkodliwy / niebudzący zastrzeżeń |
| 2864 | unzulässig        | inadmissible / impermissible | niedopuszczalny                      |
| 2865 | unumgänglich      | unavoidable / essential      | nieunikniony / nieodzowny            |
| 2866 | beständig         | stable / enduring            | trwały / stały                       |
| 2867 | anfällig          | susceptible / prone          | podatny / narażony                   |
| 2868 | umstritten        | controversial / disputed     | kontrowersyjny / sporny              |
| 2869 | unumstritten      | undisputed                   | bezsporny                            |
| 2870 | umständlich       | cumbersome / complicated     | uciążliwy / skomplikowany            |
| 2871 | aufwendig         | elaborate / labor-intensive  | pracochłonny / wymagający nakładów   |
| 2872 | mühsam            | arduous / laborious          | mozolny / żmudny                     |
| 2873 | mühelos           | effortless                   | niewymagający wysiłku                |
| 2874 | unerwartet        | unexpected                   | nieoczekiwany                        |
| 2875 | beträchtlich      | considerable                 | znaczny                              |
| 2876 | unverhältnismäßig | disproportionate             | nieproporcjonalny                    |
| 2877 | vorläufig         | provisional / preliminary    | tymczasowy / wstępny                 |
| 2878 | endgültig         | final / definitive           | ostateczny                           |
| 2879 | nachträglich      | subsequent / retrospective   | późniejszy / dokonany po fakcie      |
| 2880 | verbindlich       | binding / obligatory         | wiążący / obowiązujący               |

***


**145. How would you compare the operational and infrastructure costs of running a Java workload on Cloud Run versus GKE?**

Cloud Run generally provides lower operational costs because Google manages infrastructure provisioning, scaling and
maintenance.

GKE introduces additional operational complexity but provides greater infrastructure control and can offer lower
infrastructure costs for sustained, predictable workloads through efficient resource utilization.

I would also consider GKE Autopilot as an intermediate option.

I would compare total cost of ownership, including compute, networking, idle resources, engineering effort and reliability 
requirements, before selecting a platform.

**Key exam cheat sheet**

| Exam keyword                                  | Think of                |
|-----------------------------------------------|-------------------------|
| Minimal operational overhead                  | Cloud Run               |
| Maximum infrastructure control                | GKE Standard            |
| Managed Kubernetes infrastructure             | GKE Autopilot           |
| Intermittent workloads                        | Cloud Run               |
| Sustained predictable workloads               | Potential GKE advantage |
| Eliminate idle compute                        | Scale to zero           |
| Efficient node utilization                    | Pod bin packing         |
| Predictable long-term usage                   | Committed use discounts |
| Interruption-tolerant workloads               | Spot VMs                |
| Engineering and maintenance effort            | Operational costs       |
| Combined infrastructure and operational costs | TCO                     |
| Actual spending analysis                      | Cloud billing reports   |

> Memory phrase: Cloud Run minimizes operations, GKE maximizes control, workload determines cost.

> Key exam takeaway: Cloud Run is generally operationally simpler, but the cheapest infrastructure depends on workload
characteristics.

> Field 6.4 master memory phrase: Measure before optimizing, profile before scaling, right-size resources and evaluate
total cost.

***

## TOP 2881–2900

| Nr   | Niemiecki        | Angielski                    | Polski                             |
|------|------------------|------------------------------|------------------------------------|
| 2881 | bislang          | so far / until now           | dotychczas                         |
| 2882 | einst            | once / formerly              | niegdyś                            |
| 2883 | seinerzeit       | at that time                 | swego czasu / wówczas              |
| 2884 | zeitweise        | temporarily / at times       | okresowo / chwilami                |
| 2885 | zwischenzeitlich | in the meantime              | w międzyczasie                     |
| 2886 | fortan           | henceforth                   | odtąd                              |
| 2887 | neuerdings       | recently / lately            | od niedawna                        |
| 2888 | allmählich       | gradually                    | stopniowo                          |
| 2889 | überaus          | exceedingly / extremely      | nadzwyczaj / niezwykle             |
| 2890 | zusehends        | visibly / increasingly       | widocznie / w zauważalnym tempie   |
| 2891 | weitgehend       | largely / extensively        | w znacznym stopniu                 |
| 2892 | gänzlich         | entirely / completely        | całkowicie / zupełnie              |
| 2893 | nahezu           | almost / nearly              | niemal                             |
| 2894 | annähernd        | approximately / nearly       | w przybliżeniu / niemal            |
| 2895 | zwangsläufig     | inevitably                   | nieuchronnie / siłą rzeczy         |
| 2896 | unweigerlich     | inevitably / inescapably     | nieuchronnie                       |
| 2897 | vorsorglich      | as a precaution              | zapobiegawczo / na wszelki wypadek |
| 2898 | versehentlich    | accidentally / inadvertently | przypadkowo / przez pomyłkę        |
| 2899 | absichtlich      | intentionally / deliberately | celowo / umyślnie                  |
| 2900 | vergeblich       | in vain / unsuccessfully     | na próżno / bezskutecznie          |

***


## Field 6.5 — Follow-up Challenges.

**146. A Cloud Run API has a p95 latency of 200 ms under normal traffic, but latency increases to 4 seconds during 
traffic spikes. How would you investigate the issue?**

I would correlate traffic spikes with request latency, instance count, startup latency, concurrency and resource utilization
using Cloud Monitoring.

I would use Cloud Trace to identify slow operations and investigate downstream dependencies, particularly database connection 
pools and external APIs.

Based on the identified bottleneck, I would adjust Cloud Run scaling parameters, optimize database access or introduce
caching.

Finally, I would reproduce the traffic spike through load testing and verify that p95 latency remains within the defined SLO. 

**Key exam cheat sheet**

| Exam keyword                     | Think of              |
|----------------------------------|-----------------------|
| Latency during traffic spikes    | Resource saturation   |
| Distributed bottleneck           | Cloud Trace           |
| Correlate infrastructure metrics | Cloud Monitoring      |
| Slow autoscaling                 | Startup latency       |
| Reduce cold starts               | Minimum instances     |
| Instance overload                | Concurrency           |
| Database connection exhaustion   | Instances * pool size |
| Slow database queries            | Query insights        |
| Low CPU, high latency            | I/O waiting           |
| Reproduce production traffic     | Load testing          |
| Verify reliability improvement   | Latency SLO           |

> Memory phrase: Correlate traffic, trace latency, identify saturation, protect dependencies and validate under load.

> Key exam takeaway: Scaling the application does not automatically scale its dependencies. Identify the actual bottleneck
before increasing infrastructure capacity.

***

## TOP 2901–2920

| Nr   | Niemiecki                     | Angielski                          | Polski                                      |
|------|-------------------------------|------------------------------------|---------------------------------------------|
| 2901 | eine Entscheidung treffen     | to make a decision                 | podejmować decyzję                          |
| 2902 | Maßnahmen ergreifen           | to take measures                   | podejmować działania                        |
| 2903 | Verantwortung übernehmen      | to take responsibility             | brać odpowiedzialność                       |
| 2904 | einen Antrag stellen          | to submit an application           | składać wniosek                             |
| 2905 | Anforderungen erfüllen        | to meet requirements               | spełniać wymagania                          |
| 2906 | Stellung nehmen zu (+ Dat.)   | to comment on / take a position on | zajmować stanowisko wobec                   |
| 2907 | Bezug nehmen auf (+ Akk.)     | to refer to                        | odnosić się do                              |
| 2908 | Einfluss nehmen auf (+ Akk.)  | to exert influence on              | wywierać wpływ na                           |
| 2909 | Rücksicht nehmen auf (+ Akk.) | to take into consideration         | mieć wzgląd na / liczyć się z               |
| 2910 | Abschied nehmen von (+ Dat.)  | to bid farewell to                 | żegnać się z                                |
| 2911 | Abstand nehmen von (+ Dat.)   | to refrain from / abandon          | odstępować od / rezygnować z                |
| 2912 | Einsicht nehmen in (+ Akk.)   | to inspect / consult documents     | uzyskiwać wgląd w                           |
| 2913 | Stellung beziehen             | to take a stand                    | zajmować stanowisko                         |
| 2914 | zur Sprache bringen           | to bring up / raise a topic        | poruszać temat                              |
| 2915 | zur Diskussion stellen        | to put up for discussion           | poddawać pod dyskusję                       |
| 2916 | zur Anwendung kommen          | to be applied                      | znajdować zastosowanie                      |
| 2917 | zum Einsatz kommen            | to be used / deployed              | być wykorzystywanym                         |
| 2918 | zum Vorschein kommen          | to come to light                   | wychodzić na jaw / ukazywać się             |
| 2919 | zum Tragen kommen             | to come into effect                | znajdować zastosowanie / ujawniać działanie |
| 2920 | zum Erliegen kommen           | to come to a standstill            | zamierać / ulegać zatrzymaniu               |

***


**147. Your monitoring dashboard shows normal CPU and memory usage, but customers report frequent timeouts.
What other signals would you examine?**

I would investigate end-to-end latency, request error rates, thread pool saturation, connection pool utilization and
request queue sizes.

I would use Clou Trace to identify slow downstream dependencies and Cloud Logging to examine timeout exceptions.

Additionally, I would analyze thread dumps and Java Flight Recorder data to identify blocked threads, synchronization 
issues and I/O waiting.

Normal CPU and memory utilization may indicate that the application is waiting for resources rather than performing
computationally intensive operations.

**Key exam cheat sheet**

| Exam keyword                     | Think of                                                  |
|----------------------------------|-----------------------------------------------------------|
| Normal CPU but frequent timeouts | Resource waiting                                          |
| User-facing health indicator     | Four Golder Signal (Latency, Traffic, Errors, Saturation) |
| Database connection waiting      | HikariCP metrics                                          |
| Thread pool exhaustion           | Executor saturation                                       |
| Blocked threads                  | `jstack`                                                  |
| Thread contention                | JFR                                                       |
| Slow downstream dependencies     | Cloud Trace                                               |
| Timeout exceptions               | Cloud Logging                                             |
| Slow database operations         | Query Insights                                            |
| Request queueing                 | Concurrency and saturation                                |
| Rare slow requests               | p95/p99 latency                                           |

> Memory phrase: Low CPU does not mean healthy - inspect waiting, connection, queues and dependencies.

> Key exam takeaway: Resource saturation can occur anywhere in the processing chain, even when CPU and memory utilization
remain low.

***

## TOP 2921–2940

| Nr   | Niemiecki                  | Angielski                      | Polski                                          |
|------|----------------------------|--------------------------------|-------------------------------------------------|
| 2921 | in Kraft treten            | to enter into force            | wchodzić w życie                                |
| 2922 | außer Kraft setzen         | to repeal / invalidate         | uchylać / unieważniać                           |
| 2923 | in Betrieb nehmen          | to put into operation          | oddawać do użytku / uruchamiać                  |
| 2924 | in Gang setzen             | to set in motion               | wprawiać w ruch / inicjować                     |
| 2925 | in die Wege leiten         | to initiate / set in motion    | inicjować / podejmować odpowiednie kroki        |
| 2926 | in Erfahrung bringen       | to find out / ascertain        | dowiadywać się / ustalać                        |
| 2927 | in Erwägung ziehen         | to consider                    | rozważać / brać pod uwagę                       |
| 2928 | in Zweifel ziehen          | to call into question          | podawać w wątpliwość                            |
| 2929 | in Frage stellen           | to question / challenge        | kwestionować                                    |
| 2930 | in Kauf genommen werden    | to be accepted as a downside   | być akceptowanym jako niekorzystna konsekwencja |
| 2931 | in Erscheinung treten      | to emerge / make an appearance | ujawniać się / pojawiać się                     |
| 2932 | in Vergessenheit geraten   | to fall into oblivion          | popadać w zapomnienie                           |
| 2933 | in Schwierigkeiten geraten | to get into trouble            | popadać w kłopoty                               |
| 2934 | unter Druck geraten        | to come under pressure         | znajdować się pod presją                        |
| 2935 | unter Beweis stellen       | to demonstrate / prove         | dowodzić / wykazywać                            |
| 2936 | unter Kontrolle bringen    | to bring under control         | opanowywać / przejmować kontrolę                |
| 2937 | außer Acht lassen          | to disregard / overlook        | pomijać / nie uwzględniać                       |
| 2938 | Rechnung tragen (+ Dat.)   | to take account of             | uwzględniać / brać pod uwagę                    |
| 2939 | Abhilfe schaffen           | to remedy a situation          | zaradzać problemowi                             |
| 2940 | Abkommen schließen         | to conclude agreements         | zawierać porozumienia                           |

***


**148. A Pub/Sub consumer occasionally processes the same message multiple times, but application logs do not clearly show why.
How would you improve observability?**

I would implement structured logging containing the Pub/Sub message ID, business event ID, trace ID, processing duration
and acknowledgment status.

I would monitor expired acknowledgment deadlines, subscription backlog and processing failures using Cloud Monitoring. 

Additionally, I would use OpenTelemetry and Cloud Trace to investigate processing delays and downstream dependencies.

I would distinguish message redelivery from duplicate publication and implement idempotent processing to prevent duplicate
business operations.

**Key exam cheat sheet**

| Exam keyword                        | Think of                      |
|-------------------------------------|-------------------------------|
| Default Pub/Sub delivery guarantee  | At-least-once                 |
| Processing exceeds delivery lease   | ACK deadline expiration       |
| Extended acknowledgment deadline    | Lease management              |
| Identify broker-level redelivery    | Message ID                    |
| Identify duplicate business events  | Business event ID             |
| Correlate processing operations     | Trace ID                      |
| Searchable diagnostic information   | Structured JSON logging       |
| Expired acknowledgments             | `expired_ack_deadlines_count` |
| Custom duplicate processing metrics | Micrometer                    |
| Excessive metric label cardinality  | Avoid unique IDa as labels    |
| Prevent duplicate business effects  | Idempotency                   |
| Atomic duplicate detection          | Transactional Inbox Pattern   |

> Memory phrase: Log the identity, trace the processing, monitor the acknowledgment, detect the duplicate.

> Key exam takeaway: Observability explains why duplicates occur; idempotency ensures that duplicates do not compromise
business correctness.

***

## TOP 2941–2960

| Nr   | Niemiecki                         | Angielski                               | Polski                                |
|------|-----------------------------------|-----------------------------------------|---------------------------------------|
| 2941 | den Bogen überspannen             | to go too far                           | przesadzać / przekraczać granice      |
| 2942 | den Gürtel enger schnallen        | to tighten one's belt                   | zaciskać pasa                         |
| 2943 | den Spieß umdrehen                | to turn the tables                      | odwracać sytuację na swoją korzyść    |
| 2944 | den Kürzeren ziehen               | to come off worse                       | przegrać / wyjść na czymś gorzej      |
| 2945 | den Teufel an die Wand malen      | to expect the worst                     | przewidywać najgorsze / krakać        |
| 2946 | den Wind aus den Segeln nehmen    | to take the wind out of someone's sails | pozbawiać kogoś argumentów lub impetu |
| 2947 | den Stein ins Rollen bringen      | to get the ball rolling                 | zapoczątkowywać bieg wydarzeń         |
| 2948 | den richtigen Ton treffen         | to strike the right tone                | dobierać odpowiedni ton wypowiedzi    |
| 2949 | den Tatsachen ins Auge sehen      | to face the facts                       | stawiać czoła faktom                  |
| 2950 | den Mund zu voll nehmen           | to boast / promise too much             | przechwalać się / obiecywać za dużo   |
| 2951 | die Flinte ins Korn werfen        | to throw in the towel                   | poddawać się                          |
| 2952 | die Zähne zusammenbeißen          | to grit one's teeth                     | zaciskać zęby                         |
| 2953 | die Kirche im Dorf lassen         | to keep things in perspective           | zachowywać umiar / nie przesadzać     |
| 2954 | die Spreu vom Weizen trennen      | to separate the wheat from the chaff    | oddzielać ziarno od plew              |
| 2955 | die Dinge beim Namen nennen       | to call things by their proper names    | nazywać rzeczy po imieniu             |
| 2956 | die Rechnung ohne den Wirt machen | to reckon without one's host            | nie uwzględniać istotnego czynnika    |
| 2957 | die Karten auf den Tisch legen    | to put one's cards on the table         | wykładać karty na stół                |
| 2958 | die Gunst der Stunde nutzen       | to seize the opportunity                | wykorzystywać sprzyjającą okazję      |
| 2959 | die Oberhand gewinnen             | to gain the upper hand                  | zdobywać przewagę                     |
| 2960 | die Weichen stellen               | to set the course                       | wyznaczać kierunek przyszłych działań |

***


**149. A production deployment causes a gradual increase in JVM heap usage until instances are terminated.
How would you diagnose and resolve the problem?**

I would correlate increasing heap utilization with the new deployment using Cloud Monitoring and JVM metrics.

To stabilize production, I would roll back to the previous stable revision.

I would collect heap dumps and analyze retained objects, dominator trees and GC roots using Eclipse MAT. I would also use
JFR to investigate excessive allocation.

After identifying the memory leak, I would perform endurance testing and gradually redeploy the corrected version while
monitoring post-GC heap utilization.

**Key exam cheat sheet**

| Exam keyword                    | Think of                        |
|---------------------------------|---------------------------------|
| Memory growth after deployment  | Revision-level metrics          |
| Production stabilization        | Revision rollback               |
| Increasing post-GC heap         | Potential memory leak           |
| Heap dumps collection           | `jcmd` / `jmap`                 |
| Retained object analysis        | Eclipse MAT                     |
| Object retention hierarchy      | Dominator tree                  |
| Why objects cannot be collected | Paths to GC roots               |
| Unbounded cache                 | Caffeine with eviction policies |
| Unclosed resources              | Try-with-resources              |
| Allocation profiling            | JFR                             |
| Container memory exhaustion     | OOM termination                 |
| Detect gradual memory growth    | Endurance / soak testing        |
| Safe publication redeployment   | Canary deployment               |

> Memory phrase: Stabilize production, capture the heap, find retained objects, fix references and verify over time. 

> Key exam takeaway: Increasing heap size may postpone memory exhaustion, but it does not resolve a memory leak.

***

## TOP 2961–2980

| Nr   | Niemiecki                                       | Angielski                         | Polski                                           |
|------|-------------------------------------------------|-----------------------------------|--------------------------------------------------|
| 2961 | auf dem Spiel stehen                            | to be at stake                    | być zagrożonym / być stawką                      |
| 2962 | auf Nummer sicher gehen                         | to play it safe                   | nie ryzykować / działać ostrożnie                |
| 2963 | auf eigene Faust                                | on one's own initiative           | na własną rękę                                   |
| 2964 | auf Anhieb                                      | at the first attempt              | za pierwszym razem / od razu                     |
| 2965 | auf Biegen und Brechen                          | at all costs                      | za wszelką cenę                                  |
| 2966 | auf Herz und Nieren prüfen                      | to examine thoroughly             | gruntownie sprawdzać                             |
| 2967 | auf dem Laufenden bleiben                       | to stay up to date                | być na bieżąco                                   |
| 2968 | auf etwas gefasst sein                          | to be prepared for something      | być przygotowanym na coś                         |
| 2969 | auf Granit beißen                               | to meet firm resistance           | napotykać zdecydowany opór                       |
| 2970 | auf taube Ohren stoßen                          | to fall on deaf ears              | trafiać na głuche uszy                           |
| 2971 | über die Stränge schlagen                       | to go overboard                   | przesadzać / przekraczać miarę                   |
| 2972 | über den Tellerrand hinausschauen               | to think outside the box          | patrzeć szerzej / wykraczać poza schematy        |
| 2973 | über die Runden kommen                          | to make ends meet                 | wiązać koniec z końcem                           |
| 2974 | etwas auf die lange Bank schieben               | to put something off indefinitely | odkładać coś na później                          |
| 2975 | etwas aus dem Ärmel schütteln                   | to produce something effortlessly | robić coś bez wysiłku / sypać czymś jak z rękawa |
| 2976 | etwas an die große Glocke hängen                | to broadcast something publicly   | rozgłaszać coś wszem i wobec                     |
| 2977 | etwas auf die leichte Schulter nehmen           | to take something lightly         | lekceważyć coś                                   |
| 2978 | etwas auf die Beine stellen                     | to organize / establish something | organizować / tworzyć coś                        |
| 2979 | jemandem einen Strich durch die Rechnung machen | to thwart someone's plans         | krzyżować komuś plany                            |
| 2980 | jemandem reinen Wein einschenken                | to tell someone the plain truth   | mówić komuś całą prawdę                          |

***


**150. Your team has an availability SLO of 99.9%, but recent incidents have consumed most of the error budget.
How would you adjust release and operational practices?**

I would restrict nonessential feature releases and prioritize reliability, performance and critical security improvements.

I would conduct blameless incident postmortems to identify root causes and implement corrective actions.

Additionally, I would introduce stricter deployment verification, canary releases and error-budget burn-rate alerts using
Cloud Monitoring.

Normal release practices would resume once the service satisfies the recovery criteria defined in our error-budget policy.

**Key exam cheat sheet**

| Exam keyword | Think of |
|---|---|
| Nearly exhausted error budget | Restrict risky releases |
| Exhausted error budget | Prioritize reliability |
| Critical security vulnerability | Controlled exception |
| Incident root cause | Blameless postmortem | 
| Rapid reliability deterioration | Burn-rate alert |
| Safe publication changes | Canary deployment |
| Deployment approval gates | Cloud Deploy |
| Reliability compliance | Cloud Monitoring |
| Resume normal releases | Error-budget policy |

> Memory phrase: When the budget runs low, slow feature releases, fix reliability and resume when recovery criteria are met.

**Week 6 master cheat sheet**

| Exam keyword                   | Think of                     |
|--------------------------------|------------------------------|
| What happened?                 | Cloud Logging                |
| How often does it happen?      | Cloud Monitoring             |
| Where is the latency?          | Cloud Trace                  |
| Which code consumes CPU?       | CPU profiling                |
| Which objects retain memory?   | Eclipse MAT                  |
| Vendor-neutral instrumentation | OpenTelemetry                |
| Java application metrics       | Micrometer                   |
| Actual reliability             | SLI                          |
| Target reliability             | SLO                          |
| Contractual commitment         | SLA                          |
| Permitted failures             | Error budget                 |
| Urgent reliability degradation | Burn rate                    |
| Performance without high CPU   | I/O waiting and contention   |
| Reduce infrastructure costs    | Right-sizing and autoscaling |

> Week 6 master memory phrase: Metrics detect, traces locate, logs explain, profilers identify, SLOs guide and error
budgets control releases.

***

## TOP 2981–3000

| Nr   | Niemiecki                         | Angielski                       | Polski                              |
|------|-----------------------------------|---------------------------------|-------------------------------------|
| 2981 | angesichts (+ Gen.)               | in view of / considering        | w obliczu / zważywszy na            |
| 2982 | hinsichtlich (+ Gen.)             | with regard to                  | odnośnie do / pod względem          |
| 2983 | bezüglich (+ Gen.)                | regarding / concerning          | w odniesieniu do                    |
| 2984 | seitens (+ Gen.)                  | on the part of                  | ze strony                           |
| 2985 | zwecks (+ Gen.)                   | for the purpose of              | w celu                              |
| 2986 | mangels (+ Gen.)                  | for lack of                     | z braku                             |
| 2987 | ungeachtet (+ Gen.)               | regardless of / notwithstanding | bez względu na / pomimo             |
| 2988 | zugunsten (+ Gen.)                | in favor of                     | na rzecz / na korzyść               |
| 2989 | zulasten (+ Gen.)                 | at the expense of               | kosztem / na niekorzyść             |
| 2990 | im Hinblick auf (+ Akk.)          | with regard to / with a view to | w odniesieniu do / z myślą o        |
| 2991 | in Anbetracht (+ Gen.)            | in consideration of             | zważywszy na / w obliczu            |
| 2992 | im Gegensatz zu (+ Dat.)          | in contrast to                  | w przeciwieństwie do                |
| 2993 | im Einklang mit (+ Dat.)          | in accordance with              | w zgodzie z                         |
| 2994 | im Widerspruch zu (+ Dat.)        | in contradiction to             | w sprzeczności z                    |
| 2995 | unter Berücksichtigung (+ Gen.)   | taking into account             | z uwzględnieniem                    |
| 2996 | unter der Voraussetzung, dass ... | provided that ...               | pod warunkiem, że ...               |
| 2997 | mit Ausnahme (+ Gen.)             | with the exception of           | z wyjątkiem                         |
| 2998 | nicht zuletzt                     | not least                       | nie bez znaczenia / między innymi   |
| 2999 | es sei denn, dass ...             | unless ...                      | chyba że ...                        |
| 3000 | alles in allem                    | all in all                      | ogólnie rzecz biorąc / podsumowując |

***


# Week 7 — Generative AI, Developer Productivity & Advanced Architecture

Focus: Gemini, Vertex AI, AI-assisted development, secure AI integration, and advanced architecture decisions.

## Field 7.1 — Gemini & Vertex AI Fundamentals.

**151. What is Vertex AI, and how can a Java application integrate with generative AI models through Google Cloud?**

Vertex AI is Google Cloud's managed platform for developing, deploying and integrating machine learning and generative
AI models.

A Java application can access Gemini models through the Google GenAI SDK or REST API.

I would enable the Vertex AI API, configure a dedicated service account with appropriate IAM permissions and authenticate 
using Application Default Credentials.

The application would send prompts to the managed model endpoint and process the generated responses.

For production, I would implement input validation, response validation, bounded retries, rate limiting, observability
and token-based cost monitoring.

**Key exam cheat sheet**

| Exam keyword                        | Think of                        |
|-------------------------------------|---------------------------------|
| Managed AI platform                 | Vertex AI                       |
| Generative AI doundation model      | Gemini                          |
| Discover available models           | Model Garden                    |
| Java integration                    | Google Gen AI SDK               |
| Maven artifact                      | `com.google.genai:google-genai` |
| Generate model response             | `generateContent()`             |
| Model execution                     | Inference                       |
| Model input                         | Prompt                          |
| Unit of model processing            | Token                           |
| Numerical representation of content | Embedding                       |
| Text, images, audit and video       | Multimodal AI                   |
| Keyless authentication              | ADC                             |
| Runtime identity                    | Service account                 |
| Vertex AI access                    | `roles/aiplatform.user`         |
| Plausible but incorrect response    | Hallucination                   |
| Reference trusted information       | Grounding                       |
| Predictable response structure      | Response schema                 |
| Reduce perceived response latency   | Streaming                       |
| AI consumption costs                | Input and output tokens         |
| Managed foundation model            | No custom deployment required   |

> Memory phrase: Vertex AI provides the platform, Gemini provides the intelligence, the SDK provides integration, and 
ADC provides authentication.

> Key exam takeaway: From a Java developer's perspective, integrating generative AI is primarily an authenticated API
integration problem. The additional challenges are managing nondeterministic responses, processing sensitive data,
controlling costs and validating generated content.

**151A. Your company wants to implement an AI-powered customer support assistant using Spring Boot and Cloud Run.
The assistant must summarize customer complaints and generate suggested responses.
Would you need to provision GPU instances, train a custom model or deploy Gemini yourself? 
How would your Cloud Run application authenticate to Vertex AI without storing credentials?**

I would use an existing Gemini foundation model through the managed Vertex AI API without provisioning GPUs, training
a custom model or deploying model-serving infrastructure.

I would integrate my Spring Boot application using the Google Gen AI SDK and attach a dedicated runtime service account
to Cloud Run with appropriate Vertex AI IAM permissions.

Application Default Credentials would automatically obtain and refresh short-lived access tokens, eliminating the need to
store service account keys or manually manage credentials.

> Memory phrase: Google manages the model, Cloud Run runs the application, ADC authenticates, and IAM authorizes.

> Key exam takeaway: Integrating Gemini into a Java application follows essentially the same authentication pattern as
integrating Pub/Sub, BugQuery or Cloud Storage. The AI-specific complexity lies primarily in prompt design, response validation,
model selection and cost management - not authentication.

***

## TOP 0001–0010 – Przedstawianie się

| Nr  | Niemiecki                           | Angielski                               | Polski                               | Gramatyka               |
|-----|-------------------------------------|-----------------------------------------|--------------------------------------|-------------------------|
| 1   | Ich heiße Anna.                     | My name is Anna.                        | Mam na imię Anna.                    | Präsens – heißen        |
| 2   | Ich komme aus Polen.                | I come from Poland.                     | Pochodzę z Polski.                   | aus + Dativ             |
| 3   | Ich wohne in Krakau.                | I live in Krakow.                       | Mieszkam w Krakowie.                 | in + Dativ              |
| 4   | Ich bin dreißig Jahre alt.          | I am thirty years old.                  | Mam trzydzieści lat.                 | Präsens – sein          |
| 5   | Ich spreche Polnisch und Englisch.  | I speak Polish and English.             | Mówię po polsku i angielsku.         | Präsens – sprechen      |
| 6   | Ich lerne seit einem Jahr Deutsch.  | I have been learning German for a year. | Uczę się niemieckiego od roku.       | seit + Dativ            |
| 7   | Ich arbeite als Programmierer.      | I work as a programmer.                 | Pracuję jako programista.            | als + Berufsbezeichnung |
| 8   | Meine Muttersprache ist Polnisch.   | My native language is Polish.           | Moim językiem ojczystym jest polski. | Possessivartikel        |
| 9   | Ich habe viele Interessen.          | I have many interests.                  | Mam wiele zainteresowań.             | haben + Akkusativ       |
| 10  | Es freut mich, dich kennenzulernen. | Nice to meet you.                       | Miło mi cię poznać.                  | Infinitiv mit zu        |

***


**152. What is the difference between using Gemini through Vertex AI and hosting a custom machine learning model?**

Gemini through Vertex AI provides access to pretrained, fully managed generative AI models without requiring custom
training or model-serving infrastructure.

Hosting a custom machine learning model provides greater control over the model architecture, training data, deployment
configuration and optimization. However, it introduces additional responsibilities related to training, evaluation, monitoring,
scaling and model maintenance.

I would use Gemini for general-purpose generative AI tasks such as summarization and content generation, while considering
custom models for specialized predication tasks or requirements that existing foundation models cannot adequately satisfy.

Both approaches can leverage managed Vertex AI infrastructure.

**Key exam cheat sheet**

| Exam keyword                                  | Think of                 |
|-----------------------------------------------|--------------------------|
| Pretrained generative AI model                | Gemini                   |
| Managed ML platform                           | Vertex AI                |
| Specialized prediction                        | Custom ML model          |
| Discover pretrained models                    | Model Garden             |
| Custom model hosting                          | Vertex AI Endpoint       |
| Model version management                      | Vertex AI Model Registry |
| Managed model training                        | Vertex AI Training       |
| Machine learning lifecycle                    | MLOps                    |
| Model execution                               | Inference                |
| Classification or numerical predictions       | Traditional ML           |
| Generate new content                          | Generative AI            |
| Changing model behavior through training      | Fine-tuning              |
| Customize instructions without training       | Prompt engineering       |
| Company-specific knowledge without retraining | RAG                      |
| Changing input data distribution              | Data drift               |
| Model quality degradation                     | Model monitoring         |
| Minimize operational overhead                 | Managed foundation model |
| Maximum model control                         | Custom model             |

> Memory phrase: Use Gemini for general intelligence, RAG for external knowledge, fine-tuning for specialized behavior,
and custom models for specialized predications or requirements.

> Key exam takeaway: Start with the simplest managed solution that satisfies your business requirements. Introduce custom
model training and hosting only when existing models cannot meet your accuracy, latency, cost or customization requirements.

**152A: Your company wants to build an AI assistant that answers questions based on 50,000 internal technical documents. 
The documents are updated daily, and answers must reflect the latest information. Would you choose: 
a) Training a custom LLM from scratch.
b) Fine-tuning Gemini every day.
c) Gemini with Retrieval-Augmented Generation (RAG).
Which approach would you recommend and why?**

I would choose Gemini with Retrieval-Augmented Generation because the organization's technical documentation changes
frequently.

RAG allows the application to retrieve relevant, up-to-date document fragments from an external knowledge base and include
them in the model's prompt during inference.

When document change, I would update their  embeddings and search index rather than retraining the model.

This approach reduces training costs, simplifies knowledge updates, improves grounding and enables source citations.

I would also implement document-level access controls, incremental indexing and monitoring to ensure that retrieved
information remains current and authorized.

> Memory phrase: Retrieve the knowledge, augment the prompt, generate the answer - update the index, not the model.

> Key exam takeaway: RAG separates knowledge management from model training. Think of Gemini as the processing engine and
the external knowledge base as an independently maintained data sources. 

***

## TOP 0011–0020 – Codzienna rutyna

| Nr  | Niemiecki                                 | Angielski                               | Polski                          | Gramatyka                 |
|-----|-------------------------------------------|-----------------------------------------|---------------------------------|---------------------------|
| 11  | Ich stehe jeden Morgen um sieben Uhr auf. | I get up at seven every morning.        | Wstaję każdego ranka o siódmej. | Trennbare Verben          |
| 12  | Zuerst gehe ich ins Badezimmer.           | First, I go to the bathroom.            | Najpierw idę do łazienki.       | Verbzweitstellung         |
| 13  | Ich putze mir die Zähne.                  | I brush my teeth.                       | Myję zęby.                      | Reflexivpronomen im Dativ |
| 14  | Danach ziehe ich mich an.                 | After that, I get dressed.              | Następnie się ubieram.          | Reflexive Verben          |
| 15  | Zum Frühstück esse ich Brot mit Käse.     | I eat bread with cheese for breakfast.  | Na śniadanie jem chleb z serem. | mit + Dativ               |
| 16  | Morgens trinke ich eine Tasse Kaffee.     | I drink a cup of coffee in the morning. | Rano piję filiżankę kawy.       | Akkusativ                 |
| 17  | Um acht Uhr verlasse ich das Haus.        | I leave the house at eight.             | O ósmej wychodzę z domu.        | Zeitangabe mit um         |
| 18  | Ich fahre mit dem Bus zur Arbeit.         | I go to work by bus.                    | Jeżdżę do pracy autobusem.      | mit / zu + Dativ          |
| 19  | Abends komme ich nach Hause.              | I come home in the evening.             | Wieczorem wracam do domu.       | nach Hause                |
| 20  | Gegen elf Uhr gehe ich ins Bett.          | I go to bed at around eleven.           | Około jedenastej idę spać.      | gegen + Zeitangabe        |

***


**153. How would you securely invoke a Gemini model from a Spring Boot application running on Cloud Run?**

I would integrate the Spring Boot application with Vertex AI using the Google Gen AI SDK.

I would attach a dedicated runtime service account to Cloud Run and grant it the minimum required Vertex AI IAM permissions,
typically through the Vertex AI User role.

The SDK would use Application Default Credentials to automatically obtain and refresh short-lived OAuth 2.0 access tokens
from the metadata server.

This eliminates the need to store API keys or service account credentials.

Additionally, I would implement sensitive data protection, prompt and resource validation, rate limiting, appropriate
logging and application-level authorization.

**Key exam cheat sheet**

| Exam keyword                                | Think of                        |
|---------------------------------------------|---------------------------------|
| Secure Gemini invocation                    | Vertex AI API                   |
| Java integration                            | Google Gen AI SDK               |
| Application identity                        | Runtime service account         |
| Automatic credential discovery              | ADC                             |
| Runtime credential provider                 | Metadata server                 |
| Google Cloud API authentication             | OAuth 2.0 access token          |
| Private Cloud Run invocation                | OIDC ID token                   |
| Vertex AI permissions                       | `roles/aiplatform.user`         |
| Minimize granted permissions                | Least privilege                 |
| Permanent credentials                       | Avoid service account keys      |
| Automatic credential refresh                | Google authentication libraries |
| Sensitive information detection             | Sensitive Data Protection       |
| Malicious model instructions                | Prompt injection                |
| Data exfiltration protection                | VPC Service Controls            |
| Predictable output structure                | Response schema                 |
| Harmful generated content                   | Safety filters                  |
| HTTP 401                                    | Authentication problem          |
| HTTP 403                                    | Authorization or policy problem |
| HTTP 429                                    | Quota or capacity limits        |
| Developer identity vs. application identity | Deployment SA vs. runtime SA    |

> Memory phrase: Service account identifies, ADC authenticates, IAM authorizes, TLS protects, and application logic validates. 

> Key exam takeaway: Gemini authentication follows standard Google Cloud security patterns. However, AI introduces an
additional security boundary: the model's inputs, generated outputs and potential access to business data must be
controlled independently of IAM.

**153A: Your Spring Boot application successfully invokes Gemini when running locally using:
`gcloud auth application-default login`
However, after deploying the application to Cloud Run, every Gemini request returns HTTP 403.
The developer who deployed the application has the `roles/aiplatform.user` role.
Why might the deployed application still receive HTTP 403? 
How would you diagnose and resolve this problem without introducing permanent credentials?**

The local application uses the developer's credentials through Application Default Credentials, whereas the deployed 
Cloud Run application uses its attached runtime service account. 

The developer's Vertex AI permissions are not automatically inherited by the runtime service account.

I would identify the service account attached to the affected Cloud Run revision, verify its effective IAM permissions
using IAM Policy Troubleshooter and grant the required Vertex AI permissions in the target project. 

I would continue using ADC and short-lived access tokens without introducing permanent credentials.

If the issue persisted, I would investigate IAM Deny policies, VPC Service Controls, API configuration and credential overrides.

> Memory phrase: Check who runs the application, not who deployed it.

> Key exam takeaway: Whenever a Google Cloud application works locally but receives HTTP 403 in production, your first
investigation should be the difference between the local identity and the runtime service account. This troubleshooting 
pattern applies equally to Vertex AI, Pub/Sub, BigQuery, Secret Manager and Cloud Storage.

***

## TOP 0021–0030 – Rodzina i przyjaciele

| Nr  | Niemiecki                                  | Angielski                            | Polski                                       | Gramatyka                         |
|-----|--------------------------------------------|--------------------------------------|----------------------------------------------|-----------------------------------|
| 21  | Meine Familie lebt in Polen.               | My family lives in Poland.           | Moja rodzina mieszka w Polsce.               | Possessivartikel                  |
| 22  | Ich habe einen Bruder und eine Schwester.  | I have a brother and a sister.       | Mam brata i siostrę.                         | Unbestimmter Artikel im Akkusativ |
| 23  | Mein Vater arbeitet in einer großen Firma. | My father works for a large company. | Mój ojciec pracuje w dużej firmie.           | Adjektivdeklination im Dativ      |
| 24  | Meine Mutter kocht sehr gut.               | My mother cooks very well.           | Moja mama bardzo dobrze gotuje.              | Adverb                            |
| 25  | Meine Schwester ist jünger als ich.        | My sister is younger than me.        | Moja siostra jest młodsza ode mnie.          | Komparativ mit als                |
| 26  | Wir besuchen unsere Großeltern am Sonntag. | We visit our grandparents on Sunday. | W niedzielę odwiedzamy naszych dziadków.     | Possessivartikel im Akkusativ     |
| 27  | Ich treffe mich oft mit meinen Freunden.   | I often meet up with my friends.     | Często spotykam się z przyjaciółmi.          | sich treffen mit + Dativ          |
| 28  | Mein bester Freund wohnt in Berlin.        | My best friend lives in Berlin.      | Mój najlepszy przyjaciel mieszka w Berlinie. | Superlativ                        |
| 29  | Wir verbringen viel Zeit zusammen.         | We spend a lot of time together.     | Spędzamy razem dużo czasu.                   | Präsens – verbringen              |
| 30  | Heute hat meine Schwester Geburtstag.      | Today is my sister's birthday.       | Dzisiaj moja siostra ma urodziny.            | Verbzweitstellung                 |

***


**154. What factors would you consider when selecting a generative AI model for a production application?**

When selecting a generative AI model for production, I would evaluate its accuracy, reasoning capabilities, latency, 
throughput, context window, supported modalities and input and output token costs.

I would also consider security, data privacy, data residency, model availability and integration capabilities such as
structured output, grounding and function calling.

I would benchmark candidate models using representative business scenarios and select the most cost-effective model that
satisfies the application's quality, performance and security requirements.

For workloads with different complexity levels, I would consider model routing to optimize costs and performance.

Finally, I would continuously monitor model quality, latency, reliability and token consumption in production.

**Key exam cheat sheet**

| Exam keyword                                  | Think of                            |
|-----------------------------------------------|-------------------------------------|
| Select a foundation model                     | Quality, latency, cost and security |
| Simple high-volume tasks                      | Gemini Flash-Lite                   |
| Balanced general-purpose workloads            | Gemini Flash                        |
| Complex reasoning                             | Gemini Pro                          |
| Maximum processable context                   | Context window                      |
| Model consumption unit                        | Token                               |
| Control generation costs                      | Maximum output tokens               |
| Repeated input context                        | Context caching                     |
| Different models for different tasks          | Model routing                       |
| Escalate difficult requests                   | Model cascade                       |
| Compare candidate models                      | Model evaluation                    |
| Representative test examples                  | Evaluation dataset                  |
| Frequently changing knowledge                 | RAG                                 |
| Machine-readable responses                    | Structured output                   |
| External business operations                  | Function calling                    |
| Multiple input types                          | Multimodality                       |
| Reduce factual inaccuracies                   | Grounding                           |
| Sensitive information                         | Sensitive Data Protection           |
| Regional processing                           | Data residency                      |
| Production capacity                           | Quotas and provisioned throughput   |
| Model upgrade validation                      | Regression evaluation               |
| Successful HTTP response but incorrect answer | AI quality monitoring               |
| Best production model                         | Meets requirements at optimal cost  |

> Memory phrase: Evaluate quality, measure latency, calculate cost, protect data and select the simplest model that satisfies
the requirements.

> Key exam takeaway: Generative AI model selection is a multi-dimensional architectural decision. Optimize for business
outcomes rather than maximum model intelligence, and validate your decision through measurable production requirements.

**154A: Your company processes one million customer emails every month.
The AI application performs three operations:
Operation	Traffic distribution	Complexity
Classify emails into five categories	80%	Low
Summarize customer complaints	15%	Medium
Analyze complex technical problems	5%	High
Currently, all requests are processed using the most expensive Gemini Pro model.
How would you redesign this architecture to reduce costs and latency while maintaining response quality? 
How would you verify that switching to cheaper models does not negatively affect business outcomes?**

I would implement model routing to select different Gemini models according to task complexity.

I would evaluate Gemini Flash-Lite for email classification, Gemini Flash for complaint summarization and Gemini Pro for
complex technical analysis.

To maintain response quality, I would create a representative evaluation dataset and compare candidate models against 
existing Pro model using task-specific quality metrics, latency and cost.

I would introduce cheaper models through shadow testing and canary deployments while monitoring business outcomes.

If a cheaper model could not satisfy the required quality criteria, I would route the affected workload to a more capable 
model.

> Memory phrase: Route by complexity, evaluate by quality, deploy gradually and measure business outcomes.

> Key exam takeaway: AI cost optimization is not simply about choosing a cheaper model. It is about selecting the 
appropriate model for each operation and demonstrating that the resulting architecture continues to satisfy business 
requirements.

***

## TOP 0031–0040 – Dom i mieszkanie

| Nr  | Niemiecki                              | Angielski                             | Polski                           | Gramatyka                        |
|-----|----------------------------------------|---------------------------------------|----------------------------------|----------------------------------|
| 31  | Ich wohne in einer kleinen Wohnung.    | I live in a small apartment.          | Mieszkam w małym mieszkaniu.     | Adjektivdeklination im Dativ     |
| 32  | Unsere Wohnung hat drei Zimmer.        | Our apartment has three rooms.        | Nasze mieszkanie ma trzy pokoje. | haben + Akkusativ                |
| 33  | Der Tisch steht neben dem Fenster.     | The table is next to the window.      | Stół stoi obok okna.             | Wechselpräposition + Dativ       |
| 34  | Das Buch liegt auf dem Schreibtisch.   | The book is lying on the desk.        | Książka leży na biurku.          | auf + Dativ                      |
| 35  | Ich lege das Handy auf den Tisch.      | I put the phone on the table.         | Kładę telefon na stole.          | auf + Akkusativ                  |
| 36  | Im Schlafzimmer steht ein großes Bett. | There is a large bed in the bedroom.  | W sypialni stoi duże łóżko.      | Adjektivdeklination im Nominativ |
| 37  | Ich öffne das Fenster jeden Morgen.    | I open the window every morning.      | Otwieram okno każdego ranka.     | Bestimmter Artikel im Akkusativ  |
| 38  | Wir räumen am Samstag die Wohnung auf. | We tidy up the apartment on Saturday. | W sobotę sprzątamy mieszkanie.   | Trennbare Verben                 |
| 39  | Die Küche ist sauber und hell.         | The kitchen is clean and bright.      | Kuchnia jest czysta i jasna.     | Prädikative Adjektive            |
| 40  | Ich fühle mich hier sehr wohl.         | I feel very comfortable here.         | Czuję się tutaj bardzo dobrze.   | Reflexive Verben                 |

***


**155. How would you manage model configuration, API quotas, latency, and costs in an AI-enabled microservice?**

I would externalize model configuration, including model identifiers, generation parameters, output token limits,
timeouts and retry policies, using Spring Boot configuration and Cloud Run environment variables.

To manage API quotas and serving capacity, I would implement rate limiting, bounded concurrency, exponential backoff with
jitter and circuit breakers. For predictable production capacity, I would consider Provisioned Throughput.

I would optimize latency through appropriate model selection, prompt optimization, streaming, caching and asynchronous
processing.

To control costs, I would monitor input and output token consumption, implement model routing, restrict unnecessary
generation and configure billing alerts.

Finally, I would use Cloud Monitoring, Cloud Logging, Cloud Trace and custom application metrics to continuously evaluate
performance, reliability, response quality and cost per business operation.

**Key exam cheat sheet**

| Exam keyword                          | Think of                        |
|---------------------------------------|---------------------------------|
| Externalized model configuration      | Spring Boot configuration       |
| Environment-specific settings         | Cloud Run environment variables |
| Model randomness                      | Temperature                     |
| Token probablity distribution         | Top-P                           |
| Restrict generated response length    | Max output tokens               |
| HTTP 429                              | Quota or capacity exhaustion    |
| Dynamically shared inference capacity | Dynamic Shared Quota            |
| Predictable purchased model capacity  | Provisioned Throughput          |
| Temporary API failure                 | Exponential backoff with jitter |
| Prevent synchronized retries          | Random jitter                   |
| Restrict request frequency            | RateLimiter                     |
| Restrict simultaneous requests        | Bulkhead                        |
| Unhealthy downstream dependency       | CircuitBreaker                  |
| Bound execution duration              | Timeout                         |
| Java resilience library               | Resilience4j                    |
| Global rate control                   | Shared rate limiter             |
| Controlled asynchronous execution     | Cloud Tasks                     |
| Autoscaling overwhelms dependency     | Backpressure                    |
| Time to first generated token         | TIFT                            |
| Time per output token                 | TPOT                            |
| Improve perceived responsiveness      | Streaming                       |
| Nonurgent AI processing               | Batch inference                 |
| Repeated prompt context               | Context caching                 |
| Repeated identical business request   | Response caching                |
| Different task complexity             | Model routing                   |
| AI consumption measurement            | Token usage metadata            |
| AI cost efficiency                    | Cost per successful operation   |
| Unexpected expenditure                | Cloud Billing budgets           |
| Strict consumption limits             | Application-level enforcement   |
| AI operational metrics                | Micrometer and Cloud Monitoring |
| Distributed latency analysis          | Cloud Trace                     |
| AI response correctness               | Model evaluation                |

> Memory phrase: Externalize configuration, limit consumption, protect capacity, optimize latency and measure every token.

> Key exam takeaway: Treat Gemini as an expensive, capacity-constrained external dependency. Cloud Run autoscaling alone
cannot guarantee AI service reliability. Combine distributed resilience patterns with token-aware cost management and
continuous quality evaluation.

> Field 7.1 master memory phrase: Gemini generates, Vertex AI manages, ADC authenticates, RAG retrieves, model routing
optimizes, and observability controls production behavior.

***

## TOP 0041–0050 – Praca i nauka

| Nr  | Niemiecki                                    | Angielski                                 | Polski                                    | Gramatyka                        |
|-----|----------------------------------------------|-------------------------------------------|-------------------------------------------|----------------------------------|
| 41  | Ich arbeite von Montag bis Freitag.          | I work from Monday to Friday.             | Pracuję od poniedziałku do piątku.        | von ... bis                      |
| 42  | Mein Arbeitstag beginnt um neun Uhr.         | My working day starts at nine.            | Mój dzień pracy zaczyna się o dziewiątej. | Präsens – beginnen               |
| 43  | Ich schreibe jeden Tag viele E-Mails.        | I write many emails every day.            | Codziennie piszę wiele e-maili.           | Akkusativ Plural                 |
| 44  | Mein Kollege hilft mir bei der Arbeit.       | My colleague helps me with my work.       | Mój kolega pomaga mi w pracy.             | helfen + Dativ                   |
| 45  | Heute haben wir eine wichtige Besprechung.   | We have an important meeting today.       | Dzisiaj mamy ważne spotkanie.             | Adjektivdeklination im Akkusativ |
| 46  | Ich mache um zwölf Uhr eine Pause.           | I take a break at twelve.                 | O dwunastej robię sobie przerwę.          | Zeitangabe                       |
| 47  | Nach der Arbeit lerne ich Deutsch.           | I study German after work.                | Po pracy uczę się niemieckiego.           | nach + Dativ                     |
| 48  | Ich schreibe neue Wörter in mein Heft.       | I write new words in my notebook.         | Zapisuję nowe słowa w zeszycie.           | in + Akkusativ                   |
| 49  | Diese Aufgabe ist nicht besonders schwierig. | This task is not particularly difficult.  | To zadanie nie jest szczególnie trudne.   | Negation mit nicht               |
| 50  | Ich verstehe den Text schon ganz gut.        | I already understand the text quite well. | Już całkiem dobrze rozumiem ten tekst.    | Akkusativ                        |

***


## Field 7.2 — AI Application Architecture.

**156. What is retrieval-augmented generation (RAG) (generowanie wspomagane wyszukiwaniem), and when would you use it 
instead of relying only on a model's built-in knowledge?**

Retrieval-Augmented Generation is an architectural pattern that enhances generative AI models by retrieving relevant
information from external knowledge sources and including it in the model's input context.

I would use RAG when an application requires private, domain-specific or frequently updated information that is not
reliably available in the model's built-in knowledge, such as internal company documentation.

A typical implementation uses embeddings and semantic search to retrieve relevant document fragments before invoking 
Gemini.

RAG improves grounding and enables source references without retraining model. I would also implement document-level
authorization, incremental indexing and response validation to ensure security, freshness and accuracy.

**Key exam cheat sheet**

| Exam keyword                              | Think of                                 |
|-------------------------------------------|------------------------------------------|
| External knowledge augmentation           | RAG                                      |
| Internal company documentation            | RAG                                      |
| Frequently changing information           | Dynamic retrieval                        |
| Model parameters unchanged                | RAG                                      |
| Adapt model behavior                      | Fine-tuning                              |
| Convert text into numerical vectors       | Embeddings                               |
| Search by meaning                         | Semantic search                          |
| Search by exact terms                     | Keyword search                           |
| Combine semantic and keyword search       | Hybrid search                            |
| Store and search embeddings               | Vertex AI Vector Search                  |
| Managed RAG infrastructure                | Vertex AI RAG Engine                     |
| Split large documents                     | Chunking                                 |
| Extract text from complex PDFs            | Document AI                              |
| Automatically process document updates    | Eventarc                                 |
| Select relevant document fragments        | Retrieval                                |
| Improve retrieved result ordering         | Reranking                                |
| Combine question with retrieved knowledge | Prompt augmentation                      |
| Base answers on authoritative information | Grounding                                |
| Reference original documents              | Citations                                |
| Restrict confidential information         | Retrieval-time authorization             |
| Malicious instructions inside documents   | Indirect prompt injection                |
| Keep indexed knowledge current            | Incremental reindexing                   |
| Missing authoritative information         | Abstain (wstrzymać się) from answering   |
| Evaluate RAG effectiveness                | Retrieval quality and answer correctness |

> Memory phrase: Retrieve the knowledge, augment the prompt, generate the answer - update the index, not the model.

> Key exam takeaway: RAG separates model intelligence from business knowledge. Gemini provides language understanding and
reasoning, while the retrieval system provides relevant, current and authorized information.

***

## TOP 0051–0060 – Jedzenie i picie

| Nr  | Niemiecki                            | Angielski                                   | Polski                                | Gramatyka                        |
|-----|--------------------------------------|---------------------------------------------|---------------------------------------|----------------------------------|
| 51  | Ich habe großen Hunger.              | I am very hungry.                           | Jestem bardzo głodny.                 | haben + Akkusativ                |
| 52  | Ich trinke lieber Tee als Kaffee.    | I prefer drinking tea to coffee.            | Wolę pić herbatę niż kawę.            | lieber ... als                   |
| 53  | Zum Mittagessen gibt es heute Suppe. | There is soup for lunch today.              | Dzisiaj na obiad jest zupa.           | es gibt + Akkusativ              |
| 54  | Das Essen schmeckt sehr gut.         | The food tastes very good.                  | Jedzenie jest bardzo smaczne.         | Präsens – schmecken              |
| 55  | Ich esse kein Fleisch.               | I do not eat meat.                          | Nie jem mięsa.                        | Negation mit kein                |
| 56  | Wir kaufen frisches Obst und Gemüse. | We buy fresh fruit and vegetables.          | Kupujemy świeże owoce i warzywa.      | Adjektivdeklination ohne Artikel |
| 57  | Meine Freundin bestellt einen Salat. | My friend orders a salad.                   | Moja przyjaciółka zamawia sałatkę.    | Akkusativ Maskulinum             |
| 58  | Ich nehme ein Glas Wasser.           | I will have a glass of water.               | Poproszę szklankę wody.               | Präsens – nehmen                 |
| 59  | Die Suppe ist noch zu heiß.          | The soup is still too hot.                  | Zupa jest jeszcze zbyt gorąca.        | zu + Adjektiv                    |
| 60  | Wir essen heute Abend im Restaurant. | We are eating at a restaurant this evening. | Dzisiaj wieczorem jemy w restauracji. | im = in dem                      |

***


**157. How would you design a Java REST API that retrieves documents and uses a generative AI model to answer user questions?**

I would design a Spring Boot REST API running on Cloud Run using a Retrieval-Augmented Generation architecture.

I would implement an asynchronous document ingestion pipeline that extracts text, splits documents into chunks, generates
embeddings using Vertex AI and stores them in a vector search index.

When a user submits a question, the application would generate a query embedding, retrieve relevant authorized document
fragments and augment the prompt with the retrieved context.

The application would invoke Gemini through the Google Gen AI SDK using Application Default credentials and a dedicated 
runtime service account.

Finally, I would validate the generated response and return it together with source references.

For production reliability, I would implement rate limiting, timeouts, bounded retries, token limits, document-level
authorization and observability. I would also evaluate retrieval quality and answer correctness independently.

**Key exam cheat sheet**

| Exam keyword                             | Think of                                     |
|------------------------------------------|----------------------------------------------|
| Java AI Rest API                         | Spring Boot on Cloud Run                     |
| External knowledge retrieval             | RAG                                          |
| Managed RAG implementation               | Vertex AI RAG Engine                         |
| Original document storage                | Cloud Storage                                |
| PDF text extraction                      | Document AI                                  |
| Document fragmentation                   | Chunking                                     |
| Numerical text representation            | Embeddings                                   |
| Semantic document retrieval              | Vertex AI Vector Search                      |
| Number of retrieved fragments            | Tok-K                                        |
| Exclude irrelevant results               | Similarity threshold                         |
| Improve result ordering                  | Reranking                                    |
| Department or tenant restriction         | Metadata filtering                           |
| Document-level security                  | Retrieval-time authorization                 |
| Enrich model input                       | PromptBuilder                                |
| Java model invocation                    | Google Gen AI SDK                            |
| Keyless authentication                   | ADC                                          |
| Machine-readable model response          | Structured output                            |
| Reference authoritative documents        | Citations                                    |
| Missing relevant knowledge               | Insufficient-context response                |
| Process documents before queries         | Asynchronous ingestion                       |
| Document update events                   | Eventarc / Pub/Sub                           |
| Duplicate ingestion                      | Idempotency                                  |
| Relevant document successfully retrieved | Recall@K                                     |
| Retrieved documents that are relevant    | Precision@K                                  |
| Claims supported by context              | Groundedness                                 |
| Malicious document instructions          | Indirect prompt injection                    |
| AI API returns HTTP 200                  | Does not guarantee answer correctness        |
| RAG troubleshooting                      | Evaluate retrieval and generation separately |

> Memory phrase: Ingest, chunk, embed, index, retrieve, augment, generate and validate.

> Key exam takeaway: A production RAG application is not simply a REST controller calling Gemini. It is a distributed
system combining asynchronous data ingestion, semantic retrieval, secure model invocation, response validation and 
continuous quality evaluation. Many of its architectural challenges can be solved using the Java microservice and
Google Cloud patterns you already know.

***

## TOP 0061–0070 – Zakupy i pieniądze

| Nr  | Niemiecki                                   | Angielski                                               | Polski                                            | Gramatyka                        |
|-----|---------------------------------------------|---------------------------------------------------------|---------------------------------------------------|----------------------------------|
| 61  | Ich brauche eine neue Jacke.                | I need a new jacket.                                    | Potrzebuję nowej kurtki.                          | brauchen + Akkusativ             |
| 62  | Diese Schuhe sind zu teuer.                 | These shoes are too expensive.                          | Te buty są zbyt drogie.                           | Demonstrativartikel              |
| 63  | Das Hemd kostet dreißig Euro.               | The shirt costs thirty euros.                           | Koszula kosztuje trzydzieści euro.                | Präsens – kosten                 |
| 64  | Die blaue Hose gefällt mir.                 | I like the blue trousers.                               | Podobają mi się niebieskie spodnie.               | gefallen + Dativ                 |
| 65  | Die Jacke passt mir sehr gut.               | The jacket fits me very well.                           | Kurtka bardzo dobrze na mnie pasuje.              | passen + Dativ                   |
| 66  | Ich probiere diese Schuhe an.               | I am trying on these shoes.                             | Przymierzam te buty.                              | Trennbare Verben                 |
| 67  | Ich bezahle mit meiner Kreditkarte.         | I pay by credit card.                                   | Płacę kartą kredytową.                            | mit + Dativ                      |
| 68  | Das ist ein sehr günstiges Angebot.         | That is a very good deal.                               | To bardzo korzystna oferta.                       | Adjektivdeklination im Nominativ |
| 69  | Ich habe nicht genug Bargeld dabei.         | I do not have enough cash with me.                      | Nie mam przy sobie wystarczającej ilości gotówki. | nicht genug                      |
| 70  | Im Supermarkt gibt es heute viele Angebote. | There are many special offers at the supermarket today. | Dzisiaj w supermarkecie jest wiele promocji.      | es gibt + Akkusativ              |

***


**158. How would you handle model timeouts, rate limits, and transient failures in an AI integration?**

I would apply standard distributed systems resilience patterns when integrating generative AI models.

I would use Resilience4j to implement circuit breakers, bulkheads, rate limiting and bounded retries with exponential
backoff and jitter.

I would distinguish transient failures, such as HTTP 429 and 503, from permanent configuration or authorization errors.

Timeouts would be based on measured inference latency and end-to-end service-level objectives, with an overall deadline 
covering all retry attempts.

To prevent Cloud Run autoscaling from overwhelming Vertex AI capacity, I would implement distributed rate limiting and
consider Provisioned Throughput for predictable workloads.

Additionally, I would implement graceful degradation, compatible fallback models and monitoring of token consumption,
retry amplification, latency and inference costs.

**Key exam cheat sheet**

| Exam keyword                       | Think of                             |
|------------------------------------|--------------------------------------|
| Temporary downstream failure       | Bounded retry                        |
| HTTP 429                           | Quota or capacity exhaustion         |
| HTTP 503                           | Temporary unavailability             |
| HTTP 403                           | Authorization or policy problem      |
| Increasing retry delay             | Exponential backoff                  |
| Prevent synchronized retries       | Jitter                               |
| Unhealthy dependency               | Circuit breaker                      |
| Concurrent inference limit         | Bulkhead                             |
| Request frequency limit            | Rate limiter                         |
| Individual instance protection     | Locat rate limiter                   |
| Application-wide protection        | Distributed rate limiter             |
| Java resilience library            | Resilience4j                         |
| Total operation time limit         | Overall deadline                     |
| Timeout based on measurements      | p95/p99 latency and SLO              |
| Multiple retry layers              | Retry amplification                  |
| SDK and application retries        | Multiplicative attempts              |
| Sharded on-demand model capacity   | Dynamic Shared Quota                 |
| Predictable purchased capacity     | Provisioned Throughput               |
| Controlled asynchronous processing | Cloud Tasks                          |
| Alternative model                  | Model fallback                       |
| Partial streamed response          | Stream failure handling              |
| Duplicate business side effects    | Idempotency                          |
| Expensive repeated inference       | Token-aware retry management         |
| Dependency failure isolation       | Graceful degradation                 |
| Successful HTTP response           | Does not guarantee correct AI output |

> Memory phrase: Retry selectively, back off randomly, limit globally, isolate failures and respect the deadline.

> Key exam takeaway: Your existing microservice resilience knowledge is directly applicable to AI architecture. The main
additional considerations are variable inference capacity, token-based costs, nondeterministic responses and the risk that
aggressive retries combined with Cloud Run autoscaling will amplify both failures and expenditure.

***

## TOP 0071–0080 – Transport i podróżowanie

| Nr  | Niemiecki                                   | Angielski                               | Polski                                 | Gramatyka                     |
|-----|---------------------------------------------|-----------------------------------------|----------------------------------------|-------------------------------|
| 71  | Der Bahnhof ist nicht weit von hier.        | The train station is not far from here. | Dworzec kolejowy nie jest daleko stąd. | von + Dativ                   |
| 72  | Ich fahre morgen nach Berlin.               | I am going to Berlin tomorrow.          | Jutro jadę do Berlina.                 | Präsens mit Zukunftsbedeutung |
| 73  | Der Zug fährt um zehn Uhr ab.               | The train leaves at ten.                | Pociąg odjeżdża o dziesiątej.          | Trennbare Verben              |
| 74  | Wir warten an der Haltestelle.              | We are waiting at the bus stop.         | Czekamy na przystanku.                 | an + Dativ                    |
| 75  | Ich steige an der nächsten Haltestelle aus. | I get off at the next stop.             | Wysiadam na następnym przystanku.      | Trennbare Verben              |
| 76  | Das Hotel liegt in der Nähe des Bahnhofs.   | The hotel is near the train station.    | Hotel znajduje się w pobliżu dworca.   | Genitiv                       |
| 77  | Ich bleibe drei Tage in München.            | I am staying in Munich for three days.  | Zostaję w Monachium przez trzy dni.    | Akkusativ der Zeitdauer       |
| 78  | Mein Koffer ist ziemlich schwer.            | My suitcase is quite heavy.             | Moja walizka jest dość ciężka.         | Gradadverb                    |
| 79  | Wir gehen zu Fuß ins Stadtzentrum.          | We walk to the city center.             | Idziemy pieszo do centrum miasta.      | ins = in das                  |
| 80  | Der Bus kommt in fünf Minuten.              | The bus will arrive in five minutes.    | Autobus przyjedzie za pięć minut.      | in + Zeitangabe               |

***


**159. What is prompt injection, and what controls would you implement to reduce its impact?**

Prompt injection is a security attack in which malicious instructions attempt to manipulate a generative AI model into
ignoring its intended behavior, disclosing sensitive information or performing unauthorized operations.

It can occur directly through user input or indirectly through external documents retrieved by a RAG application.

To reduce its impact, I would implement defense-in-depth controls, including input screening, trusted system instructions,
document-level authorization, least privilege IAM and output validation.

I would use Google Cloud model Armour and Sensitive Data Protection where appropriate.

Additionally, I would independently authorize all model-generated function calls and require human approval for high-risk
business operations. The model itself should never be responsible for enforcing security boundaries.

**Key exam cheat sheet**

| Exam keyword                           | Think of                     |
|----------------------------------------|------------------------------|
| Malicious inference-time instructions  | Prompt injection             |
| Malicious user input                   | Direct prompt injection      |
| Malicious retrieved documents          | Indirect prompt injection    |
| Manipulated training data              | Data poisoning               |
| Bypass model safety restrictions       | Jailbreaking                 |
| Prompt injection detection             | Model Armour                 |
| Sensitive information redaction        | Sensitive Data Protection    |
| Confidential RAG documents             | Retrieval-time authorization |
| Excessive model capabilities           | Least privilege              |
| Model-generated function calls         | Independent authorization    |
| Machine-readable responses             | Structured output            |
| Financial or destructive operations    | Human approval               |
| Duplicate business operations          | Idempotency                  |
| Multiple independent security controls | Defense in depth             |
| Untrusted model responses              | Output validation            |

> Memory phrase: Treat prompt as untrusted input, documents as untrusted data, and model-generated actions as untrusted
requests.

> Key exam takeaway: Do not design your application around the assumption that prompt injection will always be prevented.
Design it so that even a successful prompt injection cannot cause unauthorized data disclosure or business operations.

***

## TOP 0081–0090 – Pogoda i czas wolny

| Nr  | Niemiecki                                     | Angielski                               | Polski                                    | Gramatyka                          |
|-----|-----------------------------------------------|-----------------------------------------|-------------------------------------------|------------------------------------|
| 81  | Heute ist das Wetter sehr schön.              | The weather is very nice today.         | Dzisiaj pogoda jest bardzo ładna.         | Verbzweitstellung                  |
| 82  | Im Winter ist es hier oft kalt.               | It is often cold here in winter.        | Zimą często jest tutaj zimno.             | Unpersönliches es                  |
| 83  | Draußen regnet es schon wieder.               | It is raining outside again.            | Na zewnątrz znowu pada deszcz.            | Unpersönliche Verben               |
| 84  | Am Wochenende gehe ich gerne spazieren.       | I like going for walks at weekends.     | W weekendy chętnie chodzę na spacery.     | gehen + Infinitiv                  |
| 85  | In meiner Freizeit lese ich Bücher.           | I read books in my free time.           | W wolnym czasie czytam książki.           | Possessivartikel im Dativ          |
| 86  | Mein Bruder spielt zweimal pro Woche Fußball. | My brother plays football twice a week. | Mój brat gra w piłkę dwa razy w tygodniu. | Häufigkeitsangabe                  |
| 87  | Wir hören gerne klassische Musik.             | We like listening to classical music.   | Chętnie słuchamy muzyki klasycznej.       | Adjektivdeklination                |
| 88  | Ich interessiere mich für Geschichte.         | I am interested in history.             | Interesuję się historią.                  | sich interessieren für + Akkusativ |
| 89  | Im Sommer schwimmen wir oft im See.           | We often swim in the lake in summer.    | Latem często pływamy w jeziorze.          | in + Dativ                         |
| 90  | Heute Abend sehen wir uns einen Film an.      | We are watching a film this evening.    | Dzisiaj wieczorem oglądamy film.          | Reflexivpronomen im Dativ          |

***


**160. How would you protect sensitive customer information when sending application data to a generative AI service?**

I would protect sensitive customer information by applying data minimization, masking, redaction and pseudonymization
before sending application data to a generative AI model.

I would use Google Cloud Sensitive Data Protection to detect and de-identify personally identifiable information. 

The application would authenticate through ADC using a dedicated service account with least privilege IAM permissions.

Additionally, I would enforce encrypted communication, appropriate data residency and retention policies, secure logging
and output validation.

Sensitive information should only be provided to the model when it is necessary, authorized and complaint with applicable
data protection requirements.

**Key exam cheat sheet**

| Exam keyword                              | Think of                  |
|-------------------------------------------|---------------------------|
| Personally identifiable information (PII) | Sensitive customer data   |
| Send only necessary information           | Data minimization         |
| Detect sensitive information              | Sensitive Data Protection |
| Remove confidential values                | Redaction                 |
| Partially hide values                     | Masking                   |
| Replace customer identifiers              | Pseudonymization          |
| Prevent reasonable reidentification       | Anonymization             |
| Restrict resource permissions             | Least privilege IAM       |
| Keyless model invocation                  | ADC                       |
| Protect data in transit                   | TLS                       |
| Geographic processing restrictions        | Data residency            |
| Reduce data exfiltration                  | VPC Service Controls      |
| Sensitive information in model output     | Output validation         |
| Sensitive information in logs             | Secure structured logging |
| Limit stored customer information         | Data retention policies   |
| Multiple complementary security controls  | Defense in depth          |

> Memory phrase: Minimize before collecting, sanitize before sending, authorize before accessing and validate before
returning.

> Key exam takeaway: Protecting sensitive information is an end-to-end data governance responsibility. Masking prompts 
alone is insufficient if sensitive information remains accessible through logs, databases, caches or generated responses.

***

## TOP 0091–0100 – Potrzeby, emocje i podstawowe wypowiedzi

| Nr  | Niemiecki                           | Angielski                            | Polski                             | Gramatyka                     |
|-----|-------------------------------------|--------------------------------------|------------------------------------|-------------------------------|
| 91  | Ich bin heute ein bisschen müde.    | I am a little tired today.           | Jestem dzisiaj trochę zmęczony.    | ein bisschen + Adjektiv       |
| 92  | Mir geht es heute sehr gut.         | I am doing very well today.          | Czuję się dzisiaj bardzo dobrze.   | Personalpronomen im Dativ     |
| 93  | Ich habe leider keine Zeit.         | Unfortunately, I have no time.       | Niestety nie mam czasu.            | Negation mit kein             |
| 94  | Ich brauche deine Hilfe.            | I need your help.                    | Potrzebuję twojej pomocy.          | Possessivartikel im Akkusativ |
| 95  | Das macht mir viel Spaß.            | I really enjoy that.                 | To sprawia mi dużo przyjemności.   | Dativ + Akkusativ             |
| 96  | Ich freue mich auf das Wochenende.  | I am looking forward to the weekend. | Cieszę się na nadchodzący weekend. | sich freuen auf + Akkusativ   |
| 97  | Ich habe Angst vor großen Hunden.   | I am afraid of large dogs.           | Boję się dużych psów.              | Angst haben vor + Dativ       |
| 98  | Ich bin mit dem Ergebnis zufrieden. | I am satisfied with the result.      | Jestem zadowolony z wyniku.        | zufrieden mit + Dativ         |
| 99  | Das ist für mich sehr wichtig.      | That is very important to me.        | To jest dla mnie bardzo ważne.     | für + Akkusativ               |
| 100 | Ich lerne jeden Tag etwas Neues.    | I learn something new every day.     | Codziennie uczę się czegoś nowego. | Substantiviertes Adjektiv     |

***


## 7.3 — AI-Assisted Development & Testing.

**161. How can Gemini Code Assist support Java development, debugging, and code review?**

Gemini Code Assist supports Java development by providing context-aware code completion, code generation, refactoring,
debugging and documentation assistance.

It can help analyze exceptions, identify potential security vulnerabilities, detect resource management problems and 
generate unit and integration tests.

It also supports code review by suggesting improvements related to performance, maintainability, concurrency and reliability. 

However, AI-generated code must be independently reviewed, tested and validated using established development tools and
CI/CD quality gates before being deployed to production.

**Key exam cheat sheet**

| Exam keyword                       | Think of                       |
|------------------------------------|--------------------------------|
| AI-assisted Java development       | Gemini Code Assist             |
| Context-aware suggestions          | Code completion                |
| Generate boilerplate               | Code generation                |
| Improve existing implementation    | Refactoring                    |
| Understand legacy code             | Code explanation               |
| Analyze exceptions                 | AI-assisted debugging          |
| Generate test scenarios            | JUnit / Mockito                |
| Identify potential code defects    | AI-assisted code review        |
| Verify actual JVM memory leaks     | Heap dumps / Eclipse MAT       |
| Runtime performance analysis       | Java Flight Recorder           |
| AI-generated incorrect information | Hallucination                  |
| Verify generated implementation    | Human review                   |
| Enforce software quality           | CI/CD quality gates            |
| Application runtime AI integration | Gemini on Vertex AI            |
| High code coverage                 | Does not guarantee correctness |

> Memory phrase: AI generates, developers verify, tests validate and CI/CD enforces.

> Key exam takeaway: Gemini Code Assist is a developer productivity tool, not a replacement for software engineering
expertise. Developers remain responsible for the correctness, security and reliability of AI-generated code.

***

## TOP 0101–0110 – Pytania szczegółowe (W-Fragen)

| Nr  | Niemiecki                                  | Angielski                            | Polski                                  | Gramatyka                        |
|-----|--------------------------------------------|--------------------------------------|-----------------------------------------|----------------------------------|
| 101 | Wie heißt du?                              | What is your name?                   | Jak masz na imię?                       | Fragewort – wie                  |
| 102 | Woher kommen Sie?                          | Where are you from?                  | Skąd Pan/Pani pochodzi?                 | Fragewort – woher                |
| 103 | Wohin gehst du nach der Arbeit?            | Where are you going after work?      | Dokąd idziesz po pracy?                 | Fragewort – wohin                |
| 104 | Wann beginnt der Unterricht?               | When does the lesson start?          | Kiedy zaczynają się zajęcia?            | Fragewort – wann                 |
| 105 | Warum lernst du Deutsch?                   | Why are you learning German?         | Dlaczego uczysz się niemieckiego?       | Fragewort – warum                |
| 106 | Was machst du am Wochenende?               | What are you doing at the weekend?   | Co robisz w weekend?                    | Fragewort – was                  |
| 107 | Wer ist für dieses Projekt verantwortlich? | Who is responsible for this project? | Kto jest odpowiedzialny za ten projekt? | Fragewort – wer                  |
| 108 | Wem gehört dieses Fahrrad?                 | Who does this bicycle belong to?     | Do kogo należy ten rower?               | Fragepronomen im Dativ – wem     |
| 109 | Wen besuchst du morgen?                    | Who are you visiting tomorrow?       | Kogo jutro odwiedzasz?                  | Fragepronomen im Akkusativ – wen |
| 110 | Welche Sprachen sprichst du?               | Which languages do you speak?        | Jakimi językami mówisz?                 | Frageartikel – welche            |

***


**162. What are the limitations and risks of using AI-generated code in production systems?**

AI-generated code can contain functional errors, security vulnerabilities, outdated dependencies, hallucinated APIs and
architectural inconsistencies.

It may also introduce concurrency problems, performance issues and incorrect assumptions about business requirements.

I would mitigate these risks through mandatory code reviews, automated unit and integration testing, static code analysis,
dependency scanning and security testing.

I would also verify generated code against official documentation and organizational architecture standards.

AI-generated code should pass the same CI/CD quality gates as manually written code, and developers must remain responsible
for its correctness, security and maintainability.

**Key exam cheat sheet**

| Exam keyword                          | Think of                       |
|---------------------------------------|--------------------------------|
| Nonexistent SDK methods               | AI hallucinations              |
| Deprecated APIs                       | Outdated model knowledge       |
| Incorrect business behavior           | Functional validation          |
| Potential security vulnerabilities    | Static security analysis       |
| Vulnerable dependencies               | Software composition analysis  |
| Concurrent execution problems         | Concurrency testing            |
| Duplicate event processing            | Idempotency                    |
| Incorrect distributed behavior        | Integration testing            |
| High code coverage                    | Does not guarantee correctness |
| AI-generated implementation and tests | Shared incorrect assumptions   |
| Container vulnerability scanning      | Artifact Analysis              |
| Deployment policy enforcement         | Binary Authorization           |
| Confidential source code              | Data governance                |
| Generated code ownership              | Developer responsibility       |
| Automated quality enforcement         | CI/CD quality gates            |

> Memory phrase: AI generated possibilities, not guarantees - review, test, scan and verify.

> Key exam takeaway: AI-generated code is not inherently production-ready. Automated tools can detect many technical
defects, but developers must independently verify business correctness, distributed systems behavior and architectural 
decisions.

*** 

## TOP 0111–0120 – Pytania zamknięte i pytania o szczegóły

| Nr  | Niemiecki                                  | Angielski                                 | Polski                                      | Gramatyka              |
|-----|--------------------------------------------|-------------------------------------------|---------------------------------------------|------------------------|
| 111 | Hast du heute Abend Zeit?                  | Do you have time this evening?            | Masz dzisiaj wieczorem czas?                | Ja-Nein-Frage          |
| 112 | Arbeitest du morgen von zu Hause aus?      | Are you working from home tomorrow?       | Czy jutro pracujesz z domu?                 | Verberststellung       |
| 113 | Ist dieser Platz noch frei?                | Is this seat still available?             | Czy to miejsce jest jeszcze wolne?          | Ja-Nein-Frage mit sein |
| 114 | Gibt es hier einen Geldautomaten?          | Is there an ATM here?                     | Czy jest tutaj bankomat?                    | es gibt + Akkusativ    |
| 115 | Fährt dieser Bus zum Flughafen?            | Does this bus go to the airport?          | Czy ten autobus jedzie na lotnisko?         | zu + Dativ             |
| 116 | Wie lange dauert die Fahrt?                | How long does the journey take?           | Jak długo trwa podróż?                      | Fragewort – wie lange  |
| 117 | Wie oft gehst du ins Fitnessstudio?        | How often do you go to the gym?           | Jak często chodzisz na siłownię?            | Fragewort – wie oft    |
| 118 | Wie viel kostet eine Fahrkarte?            | How much does a ticket cost?              | Ile kosztuje bilet?                         | Fragewort – wie viel   |
| 119 | Wie viele Mitarbeiter hat das Unternehmen? | How many employees does the company have? | Ilu pracowników zatrudnia przedsiębiorstwo? | Fragewort – wie viele  |
| 120 | Seit wann wohnst du in Deutschland?        | How long have you been living in Germany? | Od kiedy mieszkasz w Niemczech?             | Fragewort – seit wann  |

***


**163. How would you validate AI-generated unit tests and integration tests?**

I would validate AI-generated unit and integration tests through code review and independently defined test data and
expected results based on business requirements.

I would verify that the tests cover successful execution, boundary conditions, invalid inputs, exception handling and
concurrency scenarios.

I would use code coverage and mutation testing to evaluate test effectiveness, while ensuring that mocks do not hide
integration problems.

For integration tests, I would use Testcontainers, Google Cloud emulators and dedicated test environments where appropriate.

Finally, I would include the validated tests in automated CI/CD quality gates.

**Key exam cheat sheet**

| Exam keyword                           | Think of              |
|----------------------------------------|-----------------------|
| Independently defined expected results | Test oracle           |
| Tests based on expected behavior       | Business requirements |
| Minimum and maximum values             | Boundary testing      |
| Invalid input and failures             | Negative testing      |
| Executed source code                   | Code coverage         |
| Ability to detect introduced defects   | Mutation testing      |
| Java mutation testing                  | PIT                   |
| Real database integration              | Testcontainers        |
| Simulated external HTTP services       | WireMock              |
| Local Google Cloud testing             | Emulators             |
| Excessive mocking                      | False confidence      |
| Nondeterministic AI responses          | Semantic evaluation   |
| Unstable test results                  | Flaky tests           |
| Automated test execution               | Cloud Build           |
| AI-generated test verification         | Human review          |

> Memory phrase: Define expectations independently, test boundaries, challenge assumptions and verify that tests can 
actually fail.

> Key exam takeaway: Code coverage tells you what your tests execute. Mutation testing helps determine whether your
tests can detect defects. Neither replaces independently defined business requirements.

***

## TOP 0121–0130 – Umiejętności i możliwości (können)

| Nr  | Niemiecki                                             | Angielski                                          | Polski                                               | Gramatyka                    |
|-----|-------------------------------------------------------|----------------------------------------------------|------------------------------------------------------|------------------------------|
| 121 | Ich kann schon einfache Gespräche auf Deutsch führen. | I can already have simple conversations in German. | Potrafię już prowadzić proste rozmowy po niemiecku.  | Modalverb – können           |
| 122 | Kannst du gut schwimmen?                              | Can you swim well?                                 | Czy potrafisz dobrze pływać?                         | Modalverb in einer Frage     |
| 123 | Meine Schwester kann sehr gut Klavier spielen.        | My sister can play the piano very well.            | Moja siostra potrafi bardzo dobrze grać na pianinie. | können + Infinitiv           |
| 124 | Ich kann heute leider nicht kommen.                   | Unfortunately, I cannot come today.                | Niestety nie mogę dzisiaj przyjść.                   | Negation mit nicht           |
| 125 | Wir können das Problem gemeinsam lösen.               | We can solve the problem together.                 | Możemy wspólnie rozwiązać ten problem.               | Satzklammer                  |
| 126 | Hier kann man kostenlos parken.                       | You can park here for free.                        | Tutaj można parkować bezpłatnie.                     | Indefinitpronomen – man      |
| 127 | Du kannst die Datei per E-Mail schicken.              | You can send the file by email.                    | Możesz wysłać plik e-mailem.                         | können + Infinitiv           |
| 128 | Ich kann mich nicht an seinen Namen erinnern.         | I cannot remember his name.                        | Nie mogę sobie przypomnieć jego imienia.             | sich erinnern an + Akkusativ |
| 129 | Können wir morgen darüber sprechen?                   | Can we talk about it tomorrow?                     | Czy możemy jutro o tym porozmawiać?                  | Pronominaladverb – darüber   |
| 130 | Ohne Internet kann ich nicht arbeiten.                | I cannot work without internet access.             | Bez internetu nie mogę pracować.                     | ohne + Akkusativ             |

***


**164. How would you use AI-assisted tools to investigate an application performance issue while verifying the accuracy 
of their recommendations?**

I would use Gemini Code Assist to analyze application code, sanitized logs, stack traces and performance metrics to
identify potential bottlenecks and generate optimization recommendations.

I would independently verify these recommendations using Cloud Monitoring, Cloud Trace, Java Flight Recorder, heap dumps
and Cloud SQL Query Insights.

Before implementing changes, I would evaluate their impact on downstream dependencies, infrastructure capacity and application 
correctness.

Finally, I would perform controlled load testing, compare performance metrics against a baseline and use canary
deployments to validate improvements in production.

AI-assisted recommendations should be treated as diagnostic hypotheses rather than confirmed root causes.

**Key exam cheat sheet**

| Exam keyword                        | Think of                      |
|-------------------------------------|-------------------------------|
| AI-assisted troubleshooting         | Gemini Code Assist            |
| AI-generated root cause             | Diagnostic hypothesis         |
| Production performance metrics      | Cloud Monitoring              |
| Distributed latency                 | Cloud Trace                   |
| JVM runtime profiling               | Java Flight Recorder          |
| Memory leak investigation           | Heap dump / Eclipse MAT       |
| Thread contention                   | Thread dumps                  |
| Slow database queries               | Cloud SQL Query Insights      |
| SQL execution analysis              | EXPLAIN ANALYZE               |
| Database pool saturation            | HikariCP metrics              |
| Java microbenchmarking              | JMH                           |
| Downstream resource constraints     | Capacity planning             |
| Verify optimization effectiveness   | Before-and-after measurements |
| Controlled performance validation   | Load testing                  |
| Production validation               | Canary deployment             |
| Confidential diagnostic information | Data sanitization             |

> Memory phrase: AI suggests, metrics confirm, profilers identify, tests validate and monitoring verifies.

> Key exam takeaway: AI can accelerate performance investigation, but optimizations must be based on measurable evidence 
rather than plausible recommendations. Always distinguish between testing a symptom and eliminating its root cause.

***

## TOP 0131–0140 – Konieczność i obowiązki (müssen)

| Nr  | Niemiecki                                   | Angielski                              | Polski                                 | Gramatyka                         |
|-----|---------------------------------------------|----------------------------------------|----------------------------------------|-----------------------------------|
| 131 | Ich muss morgen früh aufstehen.             | I have to get up early tomorrow.       | Muszę jutro wcześnie wstać.            | Modalverb – müssen                |
| 132 | Du musst mehr Wasser trinken.               | You have to drink more water.          | Musisz pić więcej wody.                | müssen + Infinitiv                |
| 133 | Wir müssen noch einige Aufgaben erledigen.  | We still have to complete a few tasks. | Musimy jeszcze wykonać kilka zadań.    | Indefinitartikel – einige         |
| 134 | Er muss jeden Tag zur Arbeit fahren.        | He has to travel to work every day.    | On musi codziennie jeździć do pracy.   | Modalverb in der 3. Person        |
| 135 | Muss ich dieses Formular unterschreiben?    | Do I have to sign this form?           | Czy muszę podpisać ten formularz?      | Modalverb in einer Frage          |
| 136 | Ihr müsst hier noch ein bisschen warten.    | You have to wait here a little longer. | Musicie tutaj jeszcze trochę poczekać. | Modalverb in der 2. Person Plural |
| 137 | Man muss sich vorher anmelden.              | You have to register in advance.       | Trzeba się wcześniej zarejestrować.    | man + Reflexivverb                |
| 138 | Ich muss mich auf die Prüfung vorbereiten.  | I have to prepare for the exam.        | Muszę przygotować się do egzaminu.     | sich vorbereiten auf + Akkusativ  |
| 139 | Du musst nicht auf mich warten.             | You do not have to wait for me.        | Nie musisz na mnie czekać.             | nicht müssen                      |
| 140 | Heute müssen wir eine Entscheidung treffen. | We have to make a decision today.      | Dzisiaj musimy podjąć decyzję.         | Verbzweitstellung mit Modalverb   |

***


**165. What engineering practices would you introduce to ensure that AI-assisted development does not compromise code 
quality or security?**

I would establish mandatory CI/CD quality gates for both AI-generated and manually written code.

The pipeline would include unit, integration, acceptance, contract and performance tests, as well as static code analysis,
dependency scanning and vulnerability detection.

I would require human code reviews to verify business logic, architectural decisions and security requirements.

On Google Cloud, I would use Cloud Build, Artifact Analysis, Binary Authorization and Cloud Deploy to automate verification
and enforce controlled deployments.

Additionally, I would establish organizational policies governing approved AI tools, confidential information protection
and dependency licensing.

**Key exam cheat sheet**

| Exam keyword                         | Think of             |
|--------------------------------------|----------------------|
| Automated quality gates              | Cloud Build          |
| Source code security analysis        | SAST                 |
| Running application security testing | DAST                 |
| Dependency vulnerabilities           | SCA                  |
| Exposed credentials                  | Secret scanning      |
| Insecure Terraform configuration     | IaC scanning         |
| Container vulnerabilities            | Artifact Analysis    |
| Trusted deployment evidence          | Attestations         |
| Deployment policy enforcement        | Binary Authorization |
| Controlled production rollout        | Cloud Deploy         |
| Architectural correctness            | Human code review    |
| Confidential source code             | AI governance        |
| Excessive IAM permissions            | Least privilege      |

> Memory phrase: AI generates, engineers review, pipelines verify, policies enforce.

> Master memory phrase for Field 7.3: AI accelerates development, engineers ensure correctness, automated tests verify 
behavior, security scans detect vulnerabilities and CI/CD enforces quality.

***

## TOP 0141–0150 – Pozwolenia i zakazy (dürfen)

| Nr  | Niemiecki                                | Angielski                                   | Polski                                              | Gramatyka                     |
|-----|------------------------------------------|---------------------------------------------|-----------------------------------------------------|-------------------------------|
| 141 | Darf ich hereinkommen?                   | May I come in?                              | Czy mogę wejść?                                     | Modalverb – dürfen            |
| 142 | Darf ich hier sitzen?                    | May I sit here?                             | Czy mogę tutaj usiąść?                              | Erlaubnisfrage                |
| 143 | Darf ich Ihnen eine Frage stellen?       | May I ask you a question?                   | Czy mogę zadać Panu/Pani pytanie?                   | Höflichkeitsform im Dativ     |
| 144 | Hier darf man nicht rauchen.             | Smoking is not allowed here.                | Tutaj nie wolno palić.                              | nicht dürfen                  |
| 145 | Kinder dürfen hier kostenlos spielen.    | Children are allowed to play here for free. | Dzieci mogą tutaj bawić się bezpłatnie.             | dürfen + Infinitiv            |
| 146 | Du darfst mein Fahrrad benutzen.         | You may use my bicycle.                     | Możesz korzystać z mojego roweru.                   | Possessivartikel im Akkusativ |
| 147 | Darf man in diesem Museum fotografieren? | Is photography allowed in this museum?      | Czy w tym muzeum wolno robić zdjęcia?               | man + dürfen                  |
| 148 | Ihr dürft das Gebäude nicht betreten.    | You are not allowed to enter the building.  | Nie wolno wam wchodzić do budynku.                  | Verbot mit dürfen             |
| 149 | Darf ich kurz Ihr Telefon benutzen?      | May I briefly use your phone?               | Czy mogę na chwilę skorzystać z Pana/Pani telefonu? | Höflicher Possessivartikel    |
| 150 | Das darfst du niemandem erzählen.        | You must not tell anyone about that.        | Nie wolno ci nikomu o tym mówić.                    | Indefinitpronomen im Dativ    |

***


## Field 7.4 — Advanced Cloud Architecture

**166. How would you decide between synchronous API calls, Pub/Sub events, and Workflows for coordinating multiple services?**

I would choose synchronous API calls when an immediate response is required and the operation has predictable latency.

I would use Pub/Sub for asynchronous, loosely coupled communication, event distribution and independent background
processing.

I would choose Google Cloud Workflows when multiple services must execute in a coordinated sequence with explicit
dependencies, conditional logic, retries and compensation mechanisms.

The final decision would depend on latency requirements, service coupling, consistency requirements, failure handling
and business process complexity.

**Key exam cheat sheet**

| Exam keyword                         | Think of                  |
|--------------------------------------|---------------------------|
| Immediate response                   | Synchronous REST/gRCP     |
| Temporal coupling                    | Synchronous communication |
| Independent event consumers          | Pub/Sub                   |
| Event distribution                   | Fan-out                   |
| Traffic spike absorption             | Pub/Sub                   |
| Decentralized coordination           | Choreography              |
| Centralized coordination             | Workflows                 |
| Explicit execution dependencies      | Workflows                 |
| Conditional execution                | Workflows                 |
| Long-running process coordination    | Workflows                 |
| Distributed transaction compensation | Saga pattern              |
| Duplicate event delivery             | Idempotency               |
| Cascading failures                   | Circuit breaker           |
| Asynchronous processing              | Eventual consistency      |

> Memory phrase: APIs request, Pub/Sub broadcasts, Workflows coordinates.

> Key exam takeaway: Choose synchronous APIs for immediate results, Pub/Sub for independent event-driven processing and
Workflows for coordinated multistep business processes.

***

## TOP 0151–0160 – Zamiary, życzenia i preferencje (wollen, möchten, mögen)

| Nr  | Niemiecki                                             | Angielski                                       | Polski                                        | Gramatyka                     |
|-----|-------------------------------------------------------|-------------------------------------------------|-----------------------------------------------|-------------------------------|
| 151 | Ich will mein Deutsch verbessern.                     | I want to improve my German.                    | Chcę poprawić swój niemiecki.                 | Modalverb – wollen            |
| 152 | Wir wollen nächstes Jahr nach Österreich reisen.      | We want to travel to Austria next year.         | Chcemy w przyszłym roku pojechać do Austrii.  | wollen + Infinitiv            |
| 153 | Was willst du heute Abend machen?                     | What do you want to do this evening?            | Co chcesz robić dzisiaj wieczorem?            | W-Frage mit Modalverb         |
| 154 | Ich möchte einen Tisch für zwei Personen reservieren. | I would like to reserve a table for two people. | Chciałbym zarezerwować stolik dla dwóch osób. | möchten + Infinitiv           |
| 155 | Möchtest du etwas trinken?                            | Would you like something to drink?              | Czy chciałbyś się czegoś napić?               | Höfliche Frage mit möchten    |
| 156 | Ich möchte gerne einen Termin vereinbaren.            | I would like to make an appointment.            | Chciałbym umówić się na wizytę.               | Höflicher Wunsch              |
| 157 | Meine Tochter mag keine Tomaten.                      | My daughter does not like tomatoes.             | Moja córka nie lubi pomidorów.                | mögen + Akkusativ             |
| 158 | Ich mag ruhige Abende zu Hause.                       | I like quiet evenings at home.                  | Lubię spokojne wieczory w domu.               | Adjektivdeklination im Plural |
| 159 | Wir möchten lieber mit dem Zug fahren.                | We would prefer to travel by train.             | Wolelibyśmy pojechać pociągiem.               | Präferenz mit lieber          |
| 160 | Am liebsten würde ich am Meer wohnen.                 | Most of all, I would like to live by the sea.   | Najchętniej mieszkałbym nad morzem.           | Konjunktiv II – würde         |

***


**167. How would you design a multi-tenant Spring Boot application on Cloud Run while maintaining tenant isolation?**

I would design a multi-tenant Spring Boot application by selecting an appropriate isolation model based on security,
compliance and cost requirements.

For a shared Cloud Run service, I would identify tenants through authenticates user identifiers and enforce tenant-level
authorization on every request.

I would isolate customer data using tenant identifiers, row-level security or separate databases with dynamic data source
routing.

For stronger isolation, I would deploy dedicated Cloud Run services with separate service accounts, databases, secrets
and environment configurations.

Additionally, I would implement tenant-aware caching, logging, rate limiting and automated cross-tenant security tests.

**Key exam cheat sheet**

| Exam keyword                        | Think of                                |
|-------------------------------------|-----------------------------------------|
| Shared application                  | Multi-tenancy                           |
| Request-level tenant identification | Tenant context                          |
| Authenticated tenant identity       | Validated JWT and membership            |
| Cross-tenant data access            | Authorization vulnerability             |
| Shared database isolation           | Tenant ID + Row-Level Security          |
| Dynamic database selection          | AbstractRoutingDataSource               |
| Deployment-level configuration      | Spring profiles / environment variables |
| Strong infrastructure isolation     | Dedicated Cloud Run services            |
| Tenant-specific credentials         | Secret Manager                          |
| Resource contention between tenants | Noisy neighbor problem                  |
| Per-tenant resource protection      | Rate limiting                           |
| Tenant-specific connection pools    | Connection exhaustion risk              |

> Memory phrase: Identify the tenant, authorize the request, isolate the data and limit resource consumption.

> Key exam takeaway: Configuration separation is not the same as tenant isolation. Tenant isolation must be enforced across
authentication, authorization, data access and resource consumption.

***

## TOP 0161–0170 – Rady, zalecenia i powinności (sollen)

| Nr  | Niemiecki                                         | Angielski                                           | Polski                                       | Gramatyka                      |
|-----|---------------------------------------------------|-----------------------------------------------------|----------------------------------------------|--------------------------------|
| 161 | Der Arzt sagt, ich soll mich ausruhen.            | The doctor says I should rest.                      | Lekarz mówi, że powinienem odpocząć.         | Modalverb – sollen             |
| 162 | Du sollst deine Medikamente regelmäßig einnehmen. | You are supposed to take your medication regularly. | Powinieneś regularnie przyjmować swoje leki. | sollen + Infinitiv             |
| 163 | Was soll ich jetzt machen?                        | What should I do now?                               | Co mam teraz zrobić?                         | W-Frage mit sollen             |
| 164 | Soll ich das Fenster öffnen?                      | Shall I open the window?                            | Czy mam otworzyć okno?                       | Angebot mit sollen             |
| 165 | Wir sollen den Bericht bis Freitag fertigstellen. | We are supposed to finish the report by Friday.     | Mamy ukończyć raport do piątku.              | bis + Zeitangabe               |
| 166 | Du solltest früher ins Bett gehen.                | You should go to bed earlier.                       | Powinieneś wcześniej chodzić spać.           | Konjunktiv II – sollten        |
| 167 | Ihr solltet mehr miteinander sprechen.            | You should talk to each other more.                 | Powinniście więcej ze sobą rozmawiać.        | Reziprokpronomen – miteinander |
| 168 | Man sollte nicht zu viel Zucker essen.            | One should not eat too much sugar.                  | Nie powinno się jeść zbyt dużo cukru.        | man + sollten                  |
| 169 | Du solltest dir mehr Zeit nehmen.                 | You should take more time.                          | Powinieneś dać sobie więcej czasu.           | Reflexivpronomen im Dativ      |
| 170 | Soll ich dich vom Bahnhof abholen?                | Shall I pick you up from the train station?         | Czy mam odebrać cię z dworca?                | Modalverb + trennbares Verb    |

***


**168. What are the trade-offs between deploying a service in one region and multiple regions?**

Single-region deployments are generally cheaper, easier to maintain and simpler in terms of data consistency. However,
they remain vulnerable to regional outages.

Multi-region deployments improve availability, disaster recovery capabilities and potentially geographical latency, but
introduce additional infrastructure costs, replication complexity and operational overhead.

I would select an architecture based on business availability requirements, RTO, RPO, data consistency, data residency 
and infrastructure costs.

For a multi-region Cloud Run application, I would also ensure that traffic routing and critical downstream dependencies
support regional failover.

**Key exam cheat sheet**

| Exam keyword                         | Think of                   |
|--------------------------------------|----------------------------|
| Zonal failure protection             | Regional high availability |
| Regional failure protection          | Multi-region architecture  |
| Multiple regions serving traffic     | Active-active              |
| Standby recovery region              | Active-passive             |
| Global traffic distribution          | Global Load Balancer       |
| Maximum acceptable recovery time     | RTO                        |
| Maximum acceptable data loss         | RPO                        |
| Cloud SQL regional disaster recovery | Cross-region replica       |
| Strong multi-region consistency      | Spanner                    |
| Asynchronous replication             | Replication lag            |
| Geographical restrictions            | Data residency             |
| Shared critical dependency           | Single point of failure    |

> Memory phrase: Single-region simplifies, multi-region protects, replication preserves and failover restores.

> Key exam takeaway: Design multi-region resilience for the entire system, not just the application layer. The availability 
of your application depends on the availability of its critical dependencies.  

***

## TOP 0171–0180 – Uprzejme prośby i pytania

| Nr  | Niemiecki                                       | Angielski                                       | Polski                                           | Gramatyka                  |
|-----|-------------------------------------------------|-------------------------------------------------|--------------------------------------------------|----------------------------|
| 171 | Können Sie mir bitte helfen?                    | Could you please help me?                       | Czy może mi Pan/Pani pomóc?                      | Höfliche Bitte mit können  |
| 172 | Kannst du das bitte wiederholen?                | Can you please repeat that?                     | Czy możesz to powtórzyć?                         | Bitte in einer Frage       |
| 173 | Könnten Sie bitte etwas langsamer sprechen?     | Could you please speak a little more slowly?    | Czy mógłby Pan/Pani mówić trochę wolniej?        | Konjunktiv II – könnten    |
| 174 | Würdest du mir bitte die Tür öffnen?            | Would you please open the door for me?          | Czy mógłbyś otworzyć mi drzwi?                   | Konjunktiv II – würden     |
| 175 | Könnten Sie mir den Weg zum Bahnhof zeigen?     | Could you show me the way to the train station? | Czy mógłby Pan/Pani wskazać mi drogę na dworzec? | Dativ- und Akkusativobjekt |
| 176 | Hätten Sie kurz Zeit für mich?                  | Would you have a moment for me?                 | Czy miałby Pan/Pani dla mnie chwilę?             | Konjunktiv II – hätten     |
| 177 | Ich hätte gerne die Speisekarte.                | I would like the menu.                          | Poproszę kartę dań.                              | Höflicher Wunsch mit hätte |
| 178 | Könntest du mir dein Ladegerät leihen?          | Could you lend me your charger?                 | Czy mógłbyś pożyczyć mi swoją ładowarkę?         | leihen + Dativ + Akkusativ |
| 179 | Würden Sie mir bitte eine Bestätigung schicken? | Would you please send me a confirmation?        | Czy mógłby Pan/Pani przesłać mi potwierdzenie?   | Höfliche Bitte mit würden  |
| 180 | Entschuldigung, könnten Sie mir das erklären?   | Excuse me, could you explain that to me?        | Przepraszam, czy mógłby mi Pan/Pani to wyjaśnić? | Höflichkeitsform           |

***


**169. How would you design an API that integrates Cloud SQL, Pub/Sub, BigQuery, and an external AI service while 
preserving reliability?**

I would use Cloud SQL as the transactional source of truth and Pub/Sub for asynchronous communication between independent
services.

I would implement the Transactional Outbox pattern to ensure reliable event publication and idempotent consumers to handle
duplicate deliveries.

BigQuery ingestion and external AI processing would execute asynchronously to avoid introducing unnecessary dependencies
into the critical API request path.

I would protect external integrations using timeouts, bounded retries, exponential backoff, circuit breakers and bulkheads.

For distributed business transactions, I would use the Saga pattern with explicit compensation mechanisms.

Finally, I would implement monitoring, dead-letter topics, high availability and disaster recovery strategies based on
business reliability requirements.

**Key exam cheat sheet**

| Exam keyword                       | Think of             |
|------------------------------------|----------------------|
| Transactional source of truth      | Cloud SQL            |
| Database and event consistency     | Transactional Outbox |
| Asynchronous communication         | Pub/Sub              |
| Analytical processing              | BigQuery             |
| Duplicate event delivery           | Idempotency          |
| Independent background processing  | Eventual consistency |
| Distributed business transactions  | Saga                 |
| Undo completed business operations | Compensation         |
| Unavailable external service       | Circuit breaker      |
| Resource isolation                 | Bulkhead             |
| Temporary traffic accumulation     | Pub/Sub backlog      |
| Controlled backlog processing      | Backpressure         |
| Permanent processing failures      | Dead-letter topic    |
| Business recovery requirements     | RTO / RPO            |

> Memory phrase: SQL persists, Outbox guarantees durable event intent, Pub/Sub distributes, BigQuery analyzes, AI enriches
and resilience patterns isolate failures.

> Key exam takeaway: Reliability is not only about redundancy. It is also about designing service dependencies so that the
failure of a noncritical component does not interrupt critical business operations.

***

## TOP 0181–0190 – Polecenia i instrukcje (Imperativ)

| Nr  | Niemiecki                                | Angielski                             | Polski                                         | Gramatyka                     |
|-----|------------------------------------------|---------------------------------------|------------------------------------------------|-------------------------------|
| 181 | Komm bitte etwas früher!                 | Please come a little earlier!         | Przyjdź proszę trochę wcześniej!               | Imperativ – du                |
| 182 | Ruf mich heute Abend an!                 | Call me this evening!                 | Zadzwoń do mnie dzisiaj wieczorem!             | Imperativ mit trennbarem Verb |
| 183 | Vergiss deinen Schlüssel nicht!          | Do not forget your key!               | Nie zapomnij swojego klucza!                   | Imperativ mit Vokalwechsel    |
| 184 | Sei bitte vorsichtig!                    | Please be careful!                    | Bądź proszę ostrożny!                          | Imperativ – sein              |
| 185 | Nimm dir etwas Zeit!                     | Take some time for yourself!          | Daj sobie trochę czasu!                        | Imperativ – nehmen            |
| 186 | Setzt euch bitte hierhin!                | Please sit down here!                 | Usiądźcie proszę tutaj!                        | Imperativ – ihr               |
| 187 | Hört gut zu!                             | Listen carefully!                     | Słuchajcie uważnie!                            | Imperativ Plural              |
| 188 | Füllen Sie bitte dieses Formular aus!    | Please fill out this form!            | Proszę wypełnić ten formularz!                 | Imperativ – Sie               |
| 189 | Gehen Sie geradeaus und dann nach links! | Go straight ahead and then turn left! | Proszę iść prosto, a następnie skręcić w lewo! | Höflicher Imperativ           |
| 190 | Lassen Sie mich bitte ausreden!          | Please let me finish speaking!        | Proszę pozwolić mi dokończyć wypowiedź!        | lassen + Infinitiv            |

***


**170. How would you evaluate whether an application should remain on GKE, migrate to Cloud Run, or adopt a hybrid architecture?**

I would evaluate GKE, Cloud Run and hybrid architecture based on workload characteristics, Kubernetes-specific requirements,
scalability, security and total cost of ownership.

I would prefer Cloud Run for stateless, containerized applications that benefit from managed infrastructure and
automatic scaling.

I would retain GKE for workloads requiring advanced Kubernetes capabilities, persistent storage, specialized scheduling
or greater infrastructure control.

A hybrid architecture would be appropriate when different workloads have different platform requirements or when 
performing an incremental migration.

The final decision should be validated through performance testing, cost analysis and operational assessments.

**Key exam cheat sheet**

| Exam keyword                         | Think of              |
|--------------------------------------|-----------------------|
| Stateless containers                 | Cloud Run             |
| Kubernetes-specific requirements     | GKE                   |
| Managed Kubernetes infrastructure    | GKE Autopilot         |
| Persistent volumes                   | GKE                   |
| Custom operators                     | GKE                   |
| Unpredictable traffic                | Cloud Run             |
| Scheduled batch processing           | Cloud Run Jobs        |
| Sustained resource utilization       | Cost benchmarking     |
| Infrastructure and engineering costs | TCO                   |
| Mixed workload requirements          | Hybrid architecture   |
| Gradual platform migration           | Strangler Fig pattern |

> Memory phrase: Cloud Run simplifies, GKE provides control, hybrid combines and measurements decide.

> Master memory phrase for Field 7.4: Choose communication by dependency, isolation by security, regions by reliability
and compute platforms by workloads.

***

## TOP 0191–0200 – Odpowiedzi, reakcje i komunikacja codzienna

| Nr  | Niemiecki                                | Angielski                             | Polski                             | Gramatyka                        |
|-----|------------------------------------------|---------------------------------------|------------------------------------|----------------------------------|
| 191 | Ja, das klingt nach einer guten Idee.    | Yes, that sounds like a good idea.    | Tak, to brzmi jak dobry pomysł.    | klingen nach + Dativ             |
| 192 | Nein, damit bin ich nicht einverstanden. | No, I do not agree with that.         | Nie, nie zgadzam się z tym.        | Pronominaladverb – damit         |
| 193 | Doch, ich habe heute Zeit.               | Actually, I do have time today.       | Ależ tak, mam dzisiaj czas.        | Antwortpartikel – doch           |
| 194 | Das weiß ich leider nicht.               | Unfortunately, I do not know that.    | Niestety tego nie wiem.            | Objekt auf Position 1            |
| 195 | Ich bin mir noch nicht ganz sicher.      | I am not quite sure yet.              | Nie jestem jeszcze całkiem pewien. | Reflexivpronomen im Dativ        |
| 196 | Das kommt für mich nicht infrage.        | That is not an option for me.         | To dla mnie nie wchodzi w grę.     | Feste Wendung                    |
| 197 | Natürlich kann ich dir dabei helfen.     | Of course I can help you with that.   | Oczywiście mogę ci w tym pomóc.    | Pronominaladverb – dabei         |
| 198 | Du brauchst dir keine Sorgen zu machen.  | You do not need to worry.             | Nie musisz się martwić.            | nicht/kein brauchen + zu         |
| 199 | Lass uns morgen darüber reden.           | Let us talk about it tomorrow.        | Porozmawiajmy o tym jutro.         | Aufforderung mit lass uns        |
| 200 | Vielen Dank für deine Unterstützung.     | Thank you very much for your support. | Bardzo dziękuję za twoje wsparcie. | Dankesformel mit für + Akkusativ |

***


## Field 7.5 — Follow-up Challenges.

**171. A Java application calls Gemini for every incoming request. Traffic increases significantly, causing higher latency,
quota errors, and rapidly increasing costs. How would you redesign the system?**

I would reduce unnecessary Gemini invocations by implementing exact and semantic response caching and using deterministic
business logic where possible.

For noninteractive workloads, I would introduce asynchronous processing through Pub/Sub or Vertex AI batch inference.

I would implement model routing, optimize input and output token consumption, and protect the integration using
distributed rate limiting, bounded retries, circuit breakers and bulkheads.

Additionally, I would monitor cache hit ration, token consumption, inference latency, HTTP 429 errors and cost per
successful requests.

For sustained workloads requiring predictable inference capacity, I would evaluate Vertex AI Provisioned Throughput.

**Key exam cheat sheet**

| Exam keyword                    | Think of                  |
|---------------------------------|---------------------------|
| Identical requests              | Exact response caching    |
| Semantically similar requests   | Semantic caching          |
| Repeated large prompt context   | Context caching           |
| Distributed response cache      | Memorystore               |
| Noninteractive AI processing    | Batch inference           |
| Traffic spike absorption        | Pub/Sub                   |
| Select model by task complexity | Model routing             |
| HTTP 429                        | Rate limiting and backoff |
| Aggregate application traffic   | Distributed rate limiter  |
| Predictable inference capacity  | Provisioned Throughput    |
| Reduce inference costs          | Token optimization        |
| Cross-tenant cache leakage      | Tenant-aware cache keys   |

> Memory phrase: Cache repetitions, batch background work, route by complexity, limit globally and measure every token.

> Key exam takeaway: Scaling an AI-enabled application required controlling model consumption, not simply scaling 
application instances.

***

## TOP 0201–0210 – Perfekt z haben: czasowniki regularne

| Nr  | Niemiecki                                   | Angielski                          | Polski                               | Gramatyka                   |
|-----|---------------------------------------------|------------------------------------|--------------------------------------|-----------------------------|
| 201 | Ich habe gestern den ganzen Tag gearbeitet. | I worked all day yesterday.        | Wczoraj pracowałem przez cały dzień. | Perfekt – gearbeitet        |
| 202 | Wir haben zusammen Deutsch gelernt.         | We studied German together.        | Uczyliśmy się razem niemieckiego.    | Perfekt – gelernt           |
| 203 | Meine Mutter hat eine Suppe gekocht.        | My mother cooked some soup.        | Moja mama ugotowała zupę.            | Perfekt – gekocht           |
| 204 | Ich habe meine Hausaufgaben gemacht.        | I did my homework.                 | Odrobiłem pracę domową.              | Perfekt – gemacht           |
| 205 | Er hat gestern seine Eltern besucht.        | He visited his parents yesterday.  | Wczoraj odwiedził swoich rodziców.   | Perfekt – besucht, ohne ge- |
| 206 | Wir haben lange auf den Bus gewartet.       | We waited a long time for the bus. | Długo czekaliśmy na autobus.         | Perfekt – gewartet          |
| 207 | Hast du die Rechnung bezahlt?               | Have you paid the bill?            | Czy zapłaciłeś rachunek?             | Perfekt – bezahlt, ohne ge- |
| 208 | Ich habe das Auto selbst repariert.         | I repaired the car myself.         | Sam naprawiłem samochód.             | Perfekt – Verben auf -ieren |
| 209 | Sie hat mir die Aufgabe erklärt.            | She explained the task to me.      | Wyjaśniła mi zadanie.                | Perfekt – erklärt, ohne ge- |
| 210 | Die Kinder haben im Garten gespielt.        | The children played in the garden. | Dzieci bawiły się w ogrodzie.        | Perfekt – gespielt          |

***


**172. Your team wants to add an AI-powered document search feature to an existing Spring Boot application. 
What architecture would you propose?**

I would introduce a dedicated document search microservice running on Cloud Run.

Documents would be stored in Cloud Storage and processed asynchronously using Eventarc or Pub/Sub. The ingestion service
would extract document content, divide it into chunks, generate embeddings using Vertex AI and store them in Vertex AI
Vector search.

For incoming search requests, the microservice would generate query embeddings and retrieve relevant, authorized document
chunks.

If natural-language answers were required, I would implement RAG using Gemini to generate responses grounded in the 
retrieved documents.

I would also enforce document-level authorization, secure authentication, independent scaling and monitoring.

**Key exam cheat sheet**

| Exam keyword                              | Think of                             |
|-------------------------------------------|--------------------------------------|
| Independent AI functionality              | Dedicated microservice               |
| Original document storage                 | Cloud Storage                        |
| Document upload trigger                   | Eventarc                             |
| Asynchronous document processing          | Pub/Sub                              |
| Extract text from scanned documents       | Document AI                          |
| Divide large documents                    | Chunking                             |
| Numerical representation of meaning       | Embeddings                           |
| Semantic similarity                       | Vertex AI Vector Search              |
| Combine keyword and semantic search       | Hybrid search                        |
| Generate answers from retrieved documents | RAG                                  |
| Managed retrieval infrastructure          | Vertex AI RAG Engine                 |
| Updated documents                         | Incremental reindexing               |
| Unauthorized document retrieval           | Metadata filtering and authorization |
| Avoid unnecessary inference               | Semantic search without Gemini       |

> Memory phrase: Store, extract, chink, embed, index, retrieve and optionally generate.

> Key exam takeaway: A microservice defines where the functionality runs. Embeddings, vector search and RAG defines how
the AI-powered functionality actually works.

***

## TOP 0211–0220 – Perfekt z haben: czasowniki nieregularne

| Nr  | Niemiecki                                   | Angielski                           | Polski                              | Gramatyka             |
|-----|---------------------------------------------|-------------------------------------|-------------------------------------|-----------------------|
| 211 | Ich habe heute Morgen einen Apfel gegessen. | I ate an apple this morning.        | Dzisiaj rano zjadłem jabłko.        | Perfekt – gegessen    |
| 212 | Wir haben gestern zu viel Kaffee getrunken. | We drank too much coffee yesterday. | Wczoraj wypiliśmy za dużo kawy.     | Perfekt – getrunken   |
| 213 | Hast du meine Nachricht gelesen?            | Have you read my message?           | Czy przeczytałeś moją wiadomość?    | Perfekt – gelesen     |
| 214 | Ich habe einen langen Bericht geschrieben.  | I wrote a long report.              | Napisałem długi raport.             | Perfekt – geschrieben |
| 215 | Er hat seinen Schlüssel verloren.           | He lost his key.                    | Zgubił swój klucz.                  | Perfekt – verloren    |
| 216 | Wir haben endlich eine Lösung gefunden.     | We finally found a solution.        | W końcu znaleźliśmy rozwiązanie.    | Perfekt – gefunden    |
| 217 | Sie hat gestern mit ihrem Chef gesprochen.  | She spoke to her boss yesterday.    | Wczoraj rozmawiała ze swoim szefem. | Perfekt – gesprochen  |
| 218 | Ich habe diesen Film schon gesehen.         | I have already seen this film.      | Widziałem już ten film.             | Perfekt – gesehen     |
| 219 | Mein Bruder hat mir ein Buch gegeben.       | My brother gave me a book.          | Mój brat dał mi książkę.            | Perfekt – gegeben     |
| 220 | Ich habe letzte Nacht schlecht geschlafen.  | I slept badly last night.           | Źle spałem ostatniej nocy.          | Perfekt – geschlafen  |

***


**173. An AI-generated code change passes unit tests but introduces a security vulnerability. How would you improve your 
development and review process?**

I would introduce mandatory security quality gates into the CI/CD pipeline, including static code analysis, dependency 
scanning, secret detection and infrastructure configuration validation.

I would also require human code reviews supported by a standardized security checklist covering authentication, authorization,
least privilege and sensitive data protection.

For every discovered vulnerability, I would introduce security regression tests and investigate why the existing verification 
process failed.

AI-generated code should meet the same security standards as manually written code, and production developments should
requre successful completion of all mandatory security checks.

**Key exam cheat sheet**

| Exam keyword                        | Think of                   |
|-------------------------------------|----------------------------|
| Source code security                | SAST                       |
| Runtime security testing            | DAST                       |
| Vulnerable dependencies             | SCA                        |
| Insecure infrastructure             | IaC scanning               |
| Excessive IAM permissions           | IaC scanning               |
| Unauthorized object access          | BOLA / IDOR                |
| Cross-customer data leakage         | Object-level authorization |
| Previously discovered vulnerability | Security regression test   |
| Mandatory automated verification    | CI/CD quality gates        |
| Deployment policy enforcement       | Binary Authorization       |
| Business security requirements      | Human code review          |
| Prevent recurring defects           | Root cause analysis        |

> Memory phrase: Scan the code, review the permissions, test the attacks and enforce the gates.

> Key exam takeaway: Passing functional tests does not prove security correctness. Automated security scanning and human
architectural review must complement each other.

***

## TOP 0221–0230 – Perfekt z sein: ruch i zmiana stanu

| Nr  | Niemiecki                                         | Angielski                           | Polski                                     | Gramatyka                        |
|-----|---------------------------------------------------|-------------------------------------|--------------------------------------------|----------------------------------|
| 221 | Ich bin gestern zu Fuß nach Hause gegangen.       | I walked home yesterday.            | Wczoraj wróciłem do domu pieszo.           | Perfekt mit sein – gegangen      |
| 222 | Wir sind am Wochenende nach Berlin gefahren.      | We went to Berlin at the weekend.   | W weekend pojechaliśmy do Berlina.         | Perfekt mit sein – gefahren      |
| 223 | Wann bist du nach Hause gekommen?                 | When did you come home?             | Kiedy wróciłeś do domu?                    | Perfekt mit sein – gekommen      |
| 224 | Meine Eltern sind nach Spanien geflogen.          | My parents flew to Spain.           | Moi rodzice polecieli do Hiszpanii.        | Perfekt mit sein – geflogen      |
| 225 | Ich bin heute sehr früh aufgewacht.               | I woke up very early today.         | Dzisiaj obudziłem się bardzo wcześnie.     | Perfekt mit sein – aufgewacht    |
| 226 | Das Kind ist sofort eingeschlafen.                | The child fell asleep immediately.  | Dziecko natychmiast zasnęło.               | Perfekt mit sein – eingeschlafen |
| 227 | Wir sind den ganzen Abend zu Hause geblieben.     | We stayed at home all evening.      | Zostaliśmy w domu przez cały wieczór.      | Perfekt mit sein – geblieben     |
| 228 | Mein Großvater ist neunzig Jahre alt geworden.    | My grandfather turned ninety.       | Mój dziadek skończył dziewięćdziesiąt lat. | Perfekt mit sein – geworden      |
| 229 | Was ist gestern passiert?                         | What happened yesterday?            | Co się wczoraj wydarzyło?                  | Perfekt mit sein – passiert      |
| 230 | Die Preise sind in den letzten Monaten gestiegen. | Prices have risen in recent months. | Ceny wzrosły w ostatnich miesiącach.       | Perfekt mit sein – gestiegen     |

***


**174. A generative AI integration sometimes produces incorrect structured JSON responses. How would you validate outputs 
and handle failures?**

I would configure Gemini to generate structured JSON using a response MIME type and response schema.

At runtime, I would validate every response using JSON parsing, schema validation and application-specific business rules.

In a Spring Boot application, I would use Jackson and Jakarta Bean Validation to deserialize and validate generated responses.

If validation fails, I would perform a limited number of regeneration attempts or return a controlled fallback response.

Additionally, I would implement automated tests covering malformed JSON, missing fields, invalid values and failure
handling, while monitoring validation failure rates, latency and retry costs.

**Key exam cheat sheet**

| Exam keyword                      | Think of                   |
|-----------------------------------|----------------------------|
| Controlled JSON generation        | Structured output          |
| Expected response structure       | Response schema            |
| JSON deserialization              | Jackson                    |
| Java object validation            | Jakarta Bean Validation    |
| Malformed JSON                    | Syntactic validation       |
| Missing fields or incorrect types | Structural validation      |
| Incorrect business values         | Semantic validation        |
| Incomplete generated response     | Finish reason/ token limit |
| Invalid model response            | Bounded regeneration       |
| Repeated validation failures      | Fallback                   |
| Verify response handling          | CI/CD tests                |
| Verify every generated response   | Runtime validation         |

> Memory phrase: Constrain generation, parse the response, validate the structure, verify the business rules and handle
failures safely.

> Key exam takeaway: CI/CD validates your application's ability to handle AI responses. Runtime validation determines 
whether each individual response is safe to use. You need both.

***

## TOP 0231–0240 – Perfekt: czasowniki rozdzielnie złożone

| Nr  | Niemiecki                                             | Angielski                                      | Polski                                     | Gramatyka                |
|-----|-------------------------------------------------------|------------------------------------------------|--------------------------------------------|--------------------------|
| 231 | Ich bin heute um sechs Uhr aufgestanden.              | I got up at six today.                         | Dzisiaj wstałem o szóstej.                 | Perfekt – aufgestanden   |
| 232 | Wir haben gestern im Supermarkt eingekauft.           | We went shopping at the supermarket yesterday. | Wczoraj zrobiliśmy zakupy w supermarkecie. | Perfekt – eingekauft     |
| 233 | Hast du deinen Kollegen angerufen?                    | Have you called your colleague?                | Czy zadzwoniłeś do swojego kolegi?         | Perfekt – angerufen      |
| 234 | Ich habe mein Zimmer aufgeräumt.                      | I tidied up my room.                           | Posprzątałem swój pokój.                   | Perfekt – aufgeräumt     |
| 235 | Der Zug ist pünktlich abgefahren.                     | The train departed on time.                    | Pociąg odjechał punktualnie.               | Perfekt – abgefahren     |
| 236 | Wir sind an der falschen Haltestelle ausgestiegen.    | We got off at the wrong stop.                  | Wysiedliśmy na niewłaściwym przystanku.    | Perfekt – ausgestiegen   |
| 237 | Sie hat das Formular vollständig ausgefüllt.          | She filled out the entire form.                | Wypełniła cały formularz.                  | Perfekt – ausgefüllt     |
| 238 | Ich habe alle wichtigen Informationen aufgeschrieben. | I wrote down all the important information.    | Zapisałem wszystkie ważne informacje.      | Perfekt – aufgeschrieben |
| 239 | Mein Freund hat mich vom Flughafen abgeholt.          | My friend picked me up from the airport.       | Mój przyjaciel odebrał mnie z lotniska.    | Perfekt – abgeholt       |
| 240 | Wir haben gestern mit dem neuen Projekt angefangen.   | We started the new project yesterday.          | Wczoraj rozpoczęliśmy nowy projekt.        | Perfekt – angefangen     |

***


**175. Your company wants to use generative AI to process sensitive financial documents. What security, compliance, reliability,
and operational considerations would influence your design?**

I would design the system using data minimization, sensitive data masking, anonymization and least privilege IAM permissions.

I would use Sensitive Data Protection to indentify and de-identify confidential information before invoking Gemini 
through Vertex AI.

I would enforce encryption, appropriate data residency, retention policies and auditability according to applicable
financial regulations.

For reliability, I would implement asynchronous processing, idempotency, bounded retries, output validation and disaster
recovery mechanisms.

Critical financial decisions would require deterministic business validation and human approval. Finally, I would continuously
monitor model accuracy, security, processing latency and operational costs.

**Key exam cheat sheet**

| Exam keyword                       | Think of                  |
|------------------------------------|---------------------------|
| Sensitive financial information    | Sensitive Data Protection |
| Geographic processing restrictions | Data residency            |
| Customer-controlled encryption     | CMEK / Cloud KMS          |
| Data exfiltration protection       | VPC Service Controls      |
| Regulatory traceability            | Cloud Audit Logs          |
| Incorrect AI-generated facts       | Hallucination             |
| Financial calculation correctness  | Deterministic validation  |
| Critical financial decisions       | Human-in-the-loop         |
| Duplicate document processing      | Idempotency               |
| Regulatory responsibility          | Shared responsibility     |
| Model accuracy monitoring          | AI evaluation             |

> Memory phrase: Minimize tha data, protect the boundaries, validate the numbers, audit the decisions and require human
approval.

**Master memory phrases for Week 7**

> 7.1 - AI fundamentals: Gemini generates, Vertex AI manages, ADC authenticates.

> 7.2 - AI architecture: Retrieve, augment, generate and validate.

> 7.3 - AI development: AI generates, engineers review, pipelines verify.

> 7.4 - Advanced architecture: APIs request, Pub/Sub broadcasts, Workflows coordinates. 

> 7.5 - Challenges: Cache repetitions, isolate failures, protect data and verify outputs.

***

## TOP 0241–0250 – Perfekt: doświadczenia i wydarzenia

| Nr  | Niemiecki                                        | Angielski                                  | Polski                                        | Gramatyka                  |
|-----|--------------------------------------------------|--------------------------------------------|-----------------------------------------------|----------------------------|
| 241 | Ich habe mich für einen Deutschkurs angemeldet.  | I signed up for a German course.           | Zapisałem się na kurs niemieckiego.           | Perfekt – Reflexivverb     |
| 242 | Wir haben uns gestern sehr gut unterhalten.      | We had a very good conversation yesterday. | Wczoraj bardzo dobrze nam się rozmawiało.     | Perfekt – sich unterhalten |
| 243 | Hast du schon einmal in Deutschland gearbeitet?  | Have you ever worked in Germany?           | Czy kiedykolwiek pracowałeś w Niemczech?      | Perfekt – schon einmal     |
| 244 | Ich habe noch nie Sushi gegessen.                | I have never eaten sushi.                  | Nigdy nie jadłem sushi.                       | Perfekt – noch nie         |
| 245 | Sie hat sich auf die Prüfung vorbereitet.        | She prepared for the exam.                 | Przygotowała się do egzaminu.                 | Perfekt – sich vorbereiten |
| 246 | Wir haben uns für ein anderes Hotel entschieden. | We decided on a different hotel.           | Zdecydowaliśmy się na inny hotel.             | Perfekt – sich entscheiden |
| 247 | Ich habe leider vergessen, dich anzurufen.       | Unfortunately, I forgot to call you.       | Niestety zapomniałem do ciebie zadzwonić.     | Perfekt + Infinitiv mit zu |
| 248 | Mein Kollege hat die Prüfung bestanden.          | My colleague passed the exam.              | Mój kolega zdał egzamin.                      | Perfekt – bestanden        |
| 249 | Ich habe in diesem Jahr viel Neues gelernt.      | I have learned many new things this year.  | W tym roku nauczyłem się wielu nowych rzeczy. | Perfekt – Zeitangabe       |
| 250 | Wir haben uns seit Monaten nicht gesehen.        | We have not seen each other for months.    | Nie widzieliśmy się od miesięcy.              | Perfekt – reziprokes sich  |

***


# Week 8 — Mock Examination & Architecture Review.

Focus: Integrated scenarios, service selection, incident response, troubleshooting, and architectural trade-offs.

## Field 8.1 — Compute & Scaling Scenarios.

**176. A Spring Boot REST API experiences highly variable traffic and must minimize operational overhead. It also requires
predictable latency for critical requests. Which Google Cloud platform and configuration would you recommend?**

I would recommend Cloud Run because it provides automatic scaling, managed infrastructure and low operational overhead.

To achieve predictable latency, I would configure minimum instances, enable startup CPU boost and optimize Spring Boot
initialization.

I would tune concurrency, CPU, memory and maximum instances through load testing while protecting downstream dependencies.

If critical and noncritical endpoints have different latency requirements, I would consider deploying them as 
separate Cloud Run services.

**Key exam cheat sheet**

| Exam keyword                 | Think of               |
|------------------------------|------------------------|
| Variable traffic             | Cloud Run autoscaling  |
| Minimal operational overhead | Serverless             |
| No incoming traffic          | Scale to zero          |
| Predictable latency          | Minimum instances      |
| Slow JVM initialization      | Startup CPU boost      |
| Downstream protection        | Maximum instances      |
| Parallel request processing  | Concurrency            |
| Tail latency                 | p95 / p99              |
| Warm capacity exceeded       | Additional cold starts |

> Memory phrase: Scale automatically, keep critical capacity warm, tune concurrency and protect dependencies.

***


**177. A company operates a Java application with persistent background workers, long-running tasks, and custom networking requirements.
Would you choose Cloud Run, Cloud Run worker pools, or GKE? Explain your decision.**

I would recommend GKE if the application requires advanced networking capabilities that Cloud Run cannot provide.

GKE supports continuously running background workers, flexible resource management, persistent volumes and advanced
networking configurations.

However, if the workers are stateless and do not require Kubernetes-specific capabilities, I would consider Cloud Run
worker pools to minimize operational overhead.

For finite, long-running batch workloads, I would evaluate Cloud Run Jobs.

**Key exam cheat sheet**

| Exam keyword                   | Think of              |
|--------------------------------|-----------------------|
| Request-driven application     | Cloud Run service     |
| Continuous non-HTTP worker     | Cloud Run worker pool |
| Finite batch processing        | Cloud Run Jobs        |
| Advanced networking            | GKE                   |
| Kubernetes persistent storage  | Persistent Volumes    |
| Private VPC connectivity       | Direct VPC egress     |
| Minimize Kubernetes management | GKE autopilot         |

> Memory phrase: Service handle requests, worker pools process continuously, jobs run to completion, and GKE provides
infrastructure control.

***


**178. A Cloud Run service experiences frequent cold starts despite receiving traffic throughout the day. 
What factors would you investigate?**

I would investigate traffic patterns, minimum instance configuration, concurrency, CPU utilization, memory-related
terminations and recent revision deployments.

Using Cloud Monitoring and Cloud Logging, I would correlate instance creation events with request latency and resource
utilization.

Depending on the root cause, I would configure minimum instances, optimize concurrency, enable startup CPU boost and
reduce Spring Boot initialization time.

**Key exam cheat sheet**

| Exam keyword                    | Think of                    |
|---------------------------------|-----------------------------|
| Idle service                    | Scale to zero               |
| Warm capacity                   | Minimum instances           |
| Excessive instance creation     | Concurrency and autoscaling |
| Slow container initialization   | Startup latency             |
| Slow Java startup               | Startup CPU boost           |
| Unexpected instance termination | OOM / container logs        |
| New deployment                  | New revision instances      |

> Memory phrase: Minimum instances keep capacity warm, concurrency controls demand, and startup optimization reduces
cold start duration.

***


**179. A GKE application experiences uneven CPU utilization and poor scaling behavior. How would you investigate
HPA configuration, resource requests, and application bottlenecks?**

I would inspect HPA targets, replica limits, scaling events and container CPU requests and limits.

I would investigate CPU throttling, uneven traffic distribution, node capacity and application bottlenecks using Cloud
Monitoring and Kubernetes metrics.

Depending on the workload, I would consider custom scaling metrics instead of CPU utilization alone.

Finally, I would validate the adjusted configuration through load testing, stress testing and benchmarking.

**Key exam cheat sheet**

| Exam keyword                  | Think of                |
|-------------------------------|-------------------------|
| Horizontal pod scaling        | HPA                     |
| CPU utilization denominator   | CPU requests            |
| CPU throttling                | CPU limits              |
| Insufficient node capacity    | Cluster Autoscaler      |
| Uneven pod utilization        | Load distribution       |
| Frequent scaling fluctuations | Stabilization window    |
| I/O-bound workload            | Custom scaling metrics  |
| Configuration verification    | Load and stress testing |

> Memory phrase: Requests determine utilization, limits can cause throttling, HPA scales pods, and Cluster Autoscaler
scales nodes.

***


**180. A Java application must support thousands of concurrent requests while maintaining predictable database performance.
How would you configure scaling, concurrency, and connection pooling?**

I would determine the database's sustainable capacity through load testing and establish a connection budget.

I would configure maximum application instances and HikariCP connection pool sizes to prevent database connection exhaustion.

Additionally, I would tune request concurrency, implement bounded waiting times and backpressure, optimize database queries
and introduce caching where appropriate.

I would continuously monitor database saturation, connection pool utilization and request latency.

**Key exam cheat sheet**

| Exam keyword                    | Think of                |
|---------------------------------|-------------------------|
| Database connection exhaustion  | Instances * pool size   |
| Protect downstream dependencies | Maximum instances       |
| Connection management           | HikariCP                |
| Excessive connection waiting    | Connection timeout      |
| Database saturation             | Backpressure            |
| Slow SQL queries                | Query insights          |
| Read-heavy workloads            | Caching / read replicas |

> Memory phrase: Scale the application within the database's capacity, not beyond it.

***


**181. A Cloud Run service must access Cloud SQL, Pub/Sub, and Cloud Storage. Design a secure identity and authorization
model following least-privilege principles.**

I would create a dedicated runtime service account for the Cloud Run service and use Application Default Credentials for
keyless authentication.

I would grant predefined IAM roles at the narrowest supported resource scope, including Cloud SQL Client, Pub/Sub Publisher
and Storage Object Viewer.

For Cloud SQL, I would additionally configure secure network connectivity and least-privilege database permissions.

I would avoid broad project-level roles and long-lived service account keys, and monitor resource access using 
Cloud Audit Logs.

**Key exam cheat sheet**

| Exam keyword                  | Think of                  |
|-------------------------------|---------------------------|
| Application runtime identity  | Dedicated service account |
| Keyless authentication        | ADC                       |
| Temporary credentials         | Metadata server           |
| Publish events                | Pub/Sub Publisher         |
| Consumer events               | Pub/Sub Subscriber        |
| Read bucket objects           | Storage Object Viewer     |
| Establish database connection | Cloud SQL Client          |
| IAM database authentication   | Cloud SQL Instance User   |
| SQL operation permissions     | Database grants           |
| Least privilege               | Resource-level IAM        |

> Memory phrase: One dedicated identity, short-lived credentials, narrowly scoped IAM roles and separate database
permissions.

***


**182. A Spring Boot application deployed to GKE needs to access a third-party API using sensitive credentials.
How would you manage authentication, secret rotation, and auditability?**

I would store third-party API credentials in Secret Manager and configure Workload Identity Federation for GKE to enable
keyless authentication through ADC.

I would grant the application secret access permissions at the individual secret level.

For credential rotation, I would implement an automated workflow that creates new credentials, updates Secret Manager,
refreshes the application and revokes obsolete credentials after successful verification.

I would enable Cloud Audit Logs to monitor secret access and configuration changes.

**Key exam cheat sheet**

| Exam keyword               | Think of                                 |
|----------------------------|------------------------------------------|
| Third-party credentials    | Secret Manager                           |
| Keyless GKE authentication | Workload Identity Federation             |
| Credentials discovery      | ADC                                      |
| Retrieve secret values     | Secret Manager Secret Accessor           |
| Credential lifecycle       | Secret versions                          |
| Scheduled rotation         | Pub/Sub notification and custom workflow |
| Zero-downtime rotation     | Overlapping credentials                  |
| Secret access auditability | Data Access audit logs                   |

> Memory phrase: WIF establishes identity, ADC obtains credentials, Secret Manager stores secrets, rotation workflows
renew them, and Audit Logs track access.

***


**183. A globally distributed application requires strongly consistent transactions and high availability.
Which Google Cloud database would you recommend, and why?**

I would recommend Spanner with a multi-region configuration because it provides externally consistent ACID transactions,
horizontal scalability and high availability.

Spanner uses TrueTime for global transaction ordering and Paxos for synchronous replication and fault tolerance.

Compared with Cloud SQL, Spanner provides native distributed write scalability and stronger cross-region consistency
guarantees.

However, I would evaluate replication latency, infrastructure costs and data access patterns before selecting the 
appropriate configuration.

**Key exam cheat sheet**

| Exam keyword                             | Think of                             |
|------------------------------------------|--------------------------------------|
| Globally distributed relational database | Spanner                              |
| Strong global consistency                | External consistency                 |
| Global transaction ordering              | TrueTime                             |
| Replica consensus                        | Paxos                                |
| Cross-partition transactions             | Two-phase commit                     |
| Horizontal write scalability             | Distributed partitioning             |
| Regional outage tolerance                | Multi-region configuration           |
| Increased write latency                  | Geographic replication and consensus |

> Memory phrase: TrueTime orders, Paxos replicates, two-phase commit coordinates, and Spanner scales globally.

***


**184. An application must allow users to upload large files directly to Cloud Storage without exposing credentials.
Design a secure upload workflow.**

I would authenticate the user through the Spring Boot application and generate a short-lived V4 Signed URL authorizing
an upload to a specific Cloud Storage object.

The client would upload the file directly to Cloud Storage without receiving Google Cloud credentials.

For large files, I would use resumable uploads to improve reliability.

I would enforce least-privilege IAM, private bucket access and post-upload validation triggered by Eventarc.

**Key exam cheat sheet**

| Exam keyword                | Think of                  |
|-----------------------------|---------------------------|
| Azure SAS equivalent        | Signed URL                |
| Temporary upload permission | V4 Signed URL             |
| Direct client upload        | Signed HTTP PUT           |
| Keyless signing             | IAM signBlob              |
| Interrupted large upload    | Resumable upload          |
| Browser cross-origin upload | CORS                      |
| Post-upload processing      | Eventarc                  |
| Untrusted uploaded content  | Quarantine and validation |

> Memory phrase: Authenticate the user, sign the upload, transfer directly, resume interruptions and validate the content.

***


**185. A Java service publishes an event after updating a database, but occasionally the event is never delivered.
How would you redesign the workflow to ensure reliable event publication?**

I would implement the Transactional Outbox Pattern by storing the business update and corresponding event within the
same database transaction.

A separate publisher would reliably publish pending outbox events to Pub/Sub and retry temporary failure. 

Since duplicate publication remains possible, consumers would implement idempotency using unique event identifiers and
database constraints.

**Key exam cheat sheet**

| Exam keyword                             | Think of                   |
|------------------------------------------|----------------------------|
| Database and messaging inconsistency     | Dual-write problem         |
| Missing event publication                | Transactional Outbox       |
| Atomic business update and event storage | Local database transaction |
| Duplicate event processing               | Idempotent consumer        |
| Previously processed event               | Transactional Inbox        |
| Duplicate detection                      | Unique event ID            |

> memory phrase: Outbox prevents lost events, inbox prevents duplicate effects.

***


## Field 8.3 — Event-Driven Processing Scenarios.

**186. A Pub/Sub-based system experiences duplicate messages, processing failures, and a growing backlog. 
How would you investigate and improve its reliability?**

I would investigate Pub/Sub backlog, acknowledgment deadlines, processing errors and consumer throughput using Cloud 
Monitoring and Cloud Logging.

I would implement idempotent consumers using unique event identifiers and atomic database transactions, acknowledging
messages only after successful processing.

I would configure retry policies, dead-letter topics and flow control.

Finally, I would scale consumers according to backlog growth and downstream capacity while investigating application
bottlenecks.

**Key exam cheat sheet**

| Exam keyword             | Think of            |
|--------------------------|---------------------|
| Duplicate delivery       | Idempotency         |
| Atomic deduplication     | Transactional Inbox |
| Premature acknowledgment | Ack after commit    |
| Long processing duration | Lease extension     |
| Temporary failures       | Exponential backoff |
| Poison messages          | Dead-letter topic   |
| Growing backlog          | Consumer throughput |
| Consumer overload        | Flow control        |
| Database saturation      | Bounded concurrency |

> Memory phrase: Deduplicate, commit, acknowledge, retry safely, isolate poison messages and scale within capacity.

***


**187. An order-processing system requires payment, inventory, and shipping services to coordinate without using distributed
database transactions. What architecture would you propose?**

I would implement an orchestrated Sage using Google Cloud Workflows to coordinate payment, inventory and shipping
microservices.

Each service would execute its own local transaction. If an operation failed permanently, the orchestrator would execute
compensating operations, such as refunding payment and releasing inventory.

I would additionally implement the Transactional Outbox Pattern for reliable event publication and idempotent operations 
to support safe retries.

**Key exam cheat sheet**

| Exam keyword                     | Think of             |
|----------------------------------|----------------------|
| Distributed business transaction | Saga                 |
| Central coordination             | Workflows            |
| Decentralized coordination       | Pub/Sub              |
| Reverse business operation       | Compensation         |
| Reliable event publication       | Transactional Outbox |
| Safe operation retries           | Idempotency          |
| Distributed business consistency | Eventual consistency |

> Memory phrase: Saga coordinates, compensation reverses, Outbox publishes reliably, and idempotency prevents duplicate
effects.

***


**188. A Java application processes events from Pub/Sub and writes results to BigQuery. How would you design it for
high throughput, retry safety, and cost efficiency?**

I would implement scalable Pub/Sub consumers with bounded concurrency, flow control and batches writes through the 
BigQuery Storage Write API.

I would ensure retry safety using stable event identifiers, deduplication and acknowledgment after successful writes.

To optimize costs, I would configure scaling limits, efficient batching, table partitioning and clustering, while 
monitoring ingestion throughput, backlog and billing metrics.

If no custom transformation were required, I would consider a direct Pub/Sub BigQuery subscription.

**Key exam cheat sheet**

| Exam keyword                  | Think of                      |
|-------------------------------|-------------------------------|
| High-throughput ingestion     | Storage Write API             |
| Efficient message consumption | StreamingPull                 |
| Reduce API overhead           | Batching                      |
| Consumer overload             | Flow control                  |
| Exactly-once writes           | Commited streams with offsets |
| Duplicate BigQuery records    | Event ID and deduplication    |
| No custom transformation      | BigQuery subscription         |
| Reduce query costs            | Partitioning and clustering   |
| Spending notifications        | Budget alerts                 |

> Memory phrase: Consume concurrently, write in batches, acknowledge after success, deduplicate explicitly and optimize
storage access.

***


**189. A Cloud Run service receives Pub/Sub push messages, but downstream processing sometimes takes longer than the
request timeout. How would you redesign the processing flow?**

I would first measure processing duration and determine whether increasing the timeout is sufficient.

For workloads exceeding Pub/Sub push acknowledgment deadlines, I would decouple message retention from long-running
processing using a durable task handoff.

I would execute processing using Cloud Run Jobs or dedicated background workers, implementing idempotency, bounded
retries and persistent processing status.

**Key exam cheat sheet**

| Exam keyword                     | Think of                           |
|----------------------------------|------------------------------------|
| Pub/Sub push timeout             | Maximum 600 seconds                |
| Cloud Run request timeout        | Maximum 60 minutes                 |
| Long-running processing          | Asynchronous architecture          |
| Safe early acknowledgment        | Durable handoff                    |
| Finite background execution      | Cloud Run Jobs                     |
| Continuous background execution  | Worker pools                       |
| Extended acknowledgment deadline | Pull subscription lease management |
| Repeated processing              | Idempotency                        |

> Memory phrase: Receive quickly, persist reliably, acknowledge safely and process independently.

***


**190. A company needs to execute a task exactly once from a business perspective, even though the messaging system may
redeliver messages. How would you implement this guarantee?**

I would implement an idempotent consumer using stable business event identifiers and the Transactional Inbox Pattern.

I would store the event identifier using a unique database constraint and execute the business operation within the same
transaction.

The message would be acknowledged only after successful commit.

For external operations, I would use provider-supported idempotency keys to prevent duplicate side effects.

**Key exam cheat sheet**

| Exam keyword                    | Think of                 |
|---------------------------------|--------------------------|
| Exactly-once business effects   | Idempotency              |
| Stable operation identifier     | Idempotency key          |
| Atomic deduplication            | Transational Inbox       |
| Concurrent duplicate processing | Unique constraint        |
| Safe acknowledgment             | Ack after commit         |
| External payment retries        | Provider idempotency key |
| Reliable event publication      | Transactional Outbox     |

> Memory phrase: Deduplicate and execute atomically, commit first, acknowledge second.

***


## Field 8.4 — Deployment & Observability Scenarios.

**191. A production deployment introduces increased latency without increasing error rates. How would you detect, diagnose,
and mitigate the regression?**

I would detect the regression using Cloud Monitoring by comparing latency percentiles and SLO compliance across application
revisions.

I would use Cloud Trace to identify slow operations and correlate them with database, JVM and downstream dependency metrics.

If the regression significantly affected users, I would redirect traffic to the previous healthy revision.

After resolving the root cause, I would validate performance through load testing and gradually redeploy the corrected version.

**Key exam cheat sheet**

| Exam keyword                    | Think of                    |
|---------------------------------|-----------------------------|
| Detect latency regression       | Cloud Monitoring            |
| Locate slow operations          | Cloud Trace                 |
| Explain application behavior    | Cloud logging               |
| Slow database queries           | Query Insights              |
| Tail latency                    | p95 / p99                   |
| Immediate mitigation            | Revision rollback           |
| Controlled deployment           | Canary                      |
| Prevent performance regressions | Automated performance tests |

> Memory phrase: Monitoring detects, tracing locates, profiling explains, rollback protects, and performance tests 
prevent recurrence.

***


**192. A Cloud Build pipeline deploys a new Cloud Run revision that fails health checks. How would you design the deployment
process to prevent customer impact?**

I would deploy the new Cloud Run revision without production traffic and execute automated health checks, smoke tests and
integration tests.

After successful verification, I would gradually migrate traffic using a canary deployment strategy while monitoring
latency, error rates and SLO compliance.

If verification failed, I would stop the rollout and retain or restore traffic to the previous healthy revision.

**Key exam cheat sheet**

| Exam keyword                        | Think of          |
|-------------------------------------|-------------------|
| Deploy without customer exposure    | `--no-traffic`    |
| Test a specific revision            | Revision tag      |
| Gradual traffic migration           | Canary deployment |
| Container initialization            | Startup probe     |
| Unhealthy running container         | Liveness probe    |
| Business functionality verification | Smoke tests       |
| Deployment orchestration            | Cloud Deploy      |
| Failed rollout                      | Traffic rollback  |

> memory phrase: Deploy without traffic, verify functionality, promote gradually and roll back safely.

***


**193. A Java application occasionally experiences out-of-memory failures under high traffic. How would you investigate
JVM memory usage, container limits, and scaling behavior?**

I would investigate JVM heap usage, garbage collection behavior and container memory consumption using Cloud Monitoring,
heap dumps and Java Flight Recorder.

I would distinguish between memory leaks, excessive allocations and container-level memory exhaustion.

Using production-like load tests, I would determine appropriate JVM heap settings, container memory limits, request
concurrency and scaling configuration.

**Key exam cheat sheet**

| Exam keyword                  | Think of                 |
|-------------------------------|--------------------------|
| Memory leak                   | Heap dump + MAT          |
| Allocation rate               | JFR                      |
| Garbage collection            | GC logs                  |
| Container OOM                 | Total memory consumption |
| JVM heap sizing               | MaxRAMPercentage / Xmx   |
| Traffic-related memory spikes | Request concurrency      |
| Resource configuration        | Load testing             |
| Scaling behavior              | Cloud Monitoring         |

> Memory phrase: Heap is not total memory; measure allocations, preserve headroom and control concurrency.

***


**194. A company wants to standardize observability across 20 Java microservices running on Cloud Run and GKE. What tools,
instrumentation, and conventions would you recommend?**

I would standardize observability using Cloud Monitoring, Cloud Logging and Cloud Trace, with OpenTelemetry and Micrometer
providing consistent Java instrumentation.

I would introduce a shared Spring Boot observability starter, structured logging, standardized resource attributes and 
distributed trace context propagation.

I would establish common dashboards, latency and availability SLOs, alerting policies and trace sampling strategies 
across Cloud Run and GKE services.

Grafana could provide additional visualization capabilities.

**Key exam cheat sheet**

| Exam keyword                     | Think of                   |
|----------------------------------|----------------------------|
| Vendor-neutral instrumentation   | OpenTelemetry              |
| Spring Boot metrics              | Micrometer                 |
| Centralized telemetry processing | OTel Collector             |
| Structured logs                  | Cloud Logging              |
| Distributed tracing              | Cloud Trace                | 
| Context propagation              | W3C traceparent            |
| Consistency instrumentation      | Shared Spring Boot starter |
| Monitoring costs                 | Cardinality and sampling   |
| User-centric alerting            | SLO burn rate              |

> Memory phrase: Instrument consistently, propagate context, correlate signals, standardize dashboards and alert on 
user impact.

***


**195. Your team must achieve 99.95% availability for a business-critical API. How would you design the application,
monitoring, deployment process, and incident response strategy?**

I would design a highly available, stateless application with redundant infrastructure, database failover and resilient 
downstream integrations.

I would define a 99.95% availability SLO and monitor error budget consumption using Cloud Monitoring and burn-rate alerts.

I would implement canary deployments with automated verification and rollback capabilities.

Finally, I would establish incident response procedures, on-call responsibilities, disaster recovery testing and
blameless postmortems.

**Key exam cheat sheet**

| Exam keyword                  | Think of             |
|-------------------------------|----------------------|
| Availability target           | SLO                  |
| Permitted failures            | Error budget         |
| Rapid reliability degradation | Burn-rate alerts     |
| Zonal database failure        | Cloud SQL HA         |
| Dependency failure            | Circuit breaker      |
| Safe deployment               | Canary and rollback  |
| Incident monitoring           | Runbooks             |
| Prevent recurrence            | Blameless postmortem |

> Memory phrase: Design for failure, measure user impact, deploy gradually, recover quickly and learn continuously.

***


## Field 8.5 — Final Architecture Challenges.

**196. Design a highly scalable e-commerce backend using Spring Boot, Cloud Run, Pub/Sub, Cloud SQL, and BigQuery.
Explain the responsibilities of each component and the key reliability considerations.**

I would deploy stateless Spring Boot microservices on Cloud Run, using Cloud SQL as the transactional system of record.

Pub/Sub would decouple asynchronous business operations, while BigQuery would provide analytical processing.

I would ensure reliability through database high availability, controlled autoscaling, transactional outbox, idempotent
consumers, bounded retries and Saga-based compensation.

I would also implement centralized observability, least-privilege IAm and gradual deployments.

**Key exam cheat sheet**

| Exam keyword                      | Think of               |
|-----------------------------------|------------------------|
| Stateless application             | SpringBoot + Cloud Run |
| Transactional storage             | Cloud SQL              |
| Asynchronous decoupling           | Pub/Sub                |
| Analytical processing             | BigQuery               |
| Reliable event publication        | Outbox                 |
| Duplicate event protection        | Inbox                  |
| Distributed business transactions | Saga                   |
| Database overload                 | Connection budget      |

> Memory phrase: Scale compute independently, protect transactional storage, decouple through events and isolate analytics
from business operations.

***


**197. A company wants to migrate a monolithic Java application from on-premises infrastructure to Google Cloud.
Describe your migration strategy, service selection, risks, and validation process.**

I would begin by assessing application dependencies, infrastructure requirements and migration risks.

For a legacy monolith requiring minimal modifications, I would initially use a lift-and-shift migration to Compute Engine
and migrate compatible databases to Cloud SQL.

After validating functionality, performance and sata consistency, I would gradually modernize the application using the
Strangler Fig Pattern, extracting independent services to Cloud Run and introducing asynchronous communication
through Pub/Sub.

**Key exam cheat sheet**

| Exam keyword              | Think of                             |
|---------------------------|--------------------------------------|
| Rehost                    | Compute Engine                       |
| Replatform                | Managed service with limited changes |
| Refactor                  | Cloud-native architecture            |
| Incremental modernization | Strangler Fig Pattern                |
| VM migration              | Migrate to Virtual Machines          |
| Database migration        | Database Migration Service           |
| Migration validation      | Testing and data reconciliation      |
| Minimize migration risk   | Phased cutover and rollback          |

> Memory phrase: Assess first, migrate safely, validate thoroughly and modernize incrementally.

***


**198. Design a secure, multi-region event-processing platform that receives millions of messages per day and must
tolerate regional failures.**

I would deploy stateless ingestion service and event-processing workers across multiple regions using a global load
balancer and Pub/Sub for asynchronous communication.

I would implement multi-region persistent storage, idempotent consumers, bounded retries, dead-letter topics and 
backlog-based scaling.

I would design regional message redundancy according to RTO and RPO requirements, enforce least-privilege IAM and regularly
test regional failover.

**Key exam cheat sheet**

| Exam keyword                | Think of                     |
|-----------------------------|------------------------------|
| Regional traffic failover   | Global load balancer         |
| Independent compute scaling | Stateless services           |
| Traffic buffering           | Pub/Sub                      |
| Multi-region transactions   | Spanner                      |
| Duplicate processing        | Transactional Inbox          |
| Disaster recovery           | RTO and RPO                  |
| Secure service identity     | ADC and least-privilege IAM  |
| Regional message durability | Explicit redundancy strategy |

> Memory phrase: Replicate compute, protect data, decouple processing, secure identities and test regional failure recovery.

***


**199. Your organization has 30 Java microservices distributed across GKE and Cloud Run. How would you improve developer
productivity, deployment reliability, security, and cost efficiency without requiring a complete platform migration?**

I would introduce reusable CI/CD pipelines using Cloud Build, Artifact Registry and Cloud Deploy across both GKE and 
Cloud Run.

I would standardize Spring Boot libraries, infrastructure provisioning, observability and automated security controls.

I would improve cost efficiency through workload-specific resource optimization, autoscaling and centralized billing 
analysis while preserving independent microservice deployments.

**Key exam cheat sheet**

| Exam keyword                   | Think of                       |
|--------------------------------|--------------------------------|
| Developer productivity         | Shared libraries and templates |
| Continuous integration         | Cloud build                    |
| Continuous delivery            | Cloud Deploy                   |
| Deployment security            | Binary Authorization           |
| Vulnerability scanning         | Artifact Analysis              |
| Infrastructure standardization | Terraform                      |
| Cost analysis                  | Billing export to BigQuery     |
| Business orchestration         | Workflows                      |

> Memory phrase: Standardize engineering processes, automate delivery, enforce security and optimize each platform 
independently.

***


**200. You are responsible for the technical design of a new cloud-native system. Explain how you would evaluate
functional requirements, non-functional requirements, service selection, security, scalability, observability,
and operational costs before implementation.**

I would begin by gathering functional and non-functional requirements, including business processes, consistency 
requirements, availability targets and expected traffic patterns.

I would evaluate GCP services according to scalability, security, reliability, operational complexity and total cost
of ownership.

I would define observability standards, automated deployment processes and disaster recovery strategies.

Finally, I would document architectural trade-offs and validate critical assumptions through prototypes, load testing
and cost analysis before implementation.

**Key exam cheat sheet**

| Exam keyword             | Think of                    |
|--------------------------|-----------------------------|
| Business requirements    | Functional requirements     |
| Quality attributes       | Non-functional requirements |
| Architectural trade-offs | ADR                         |
| Security evaluation      | Threat modeling             |
| Disaster recovery        | RTO and RPO                 |
| Operational costs        | TCO                         |
| Validate assumptions     | Proof of concept            |
| Reduce complexity        | Managed services            |

> Memory phrase: Requirements drive architecture, constraints guide service selection, measurements validate decisions,
and simplicity reduces operational risk.
