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

***

## TOP 001–025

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
| 21  | wer        | who                     | kto                  |
| 22  | wo         | where                   | gdzie                |
| 23  | wann       | when                    | kiedy                |
| 24  | warum      | why                     | dlaczego             |
| 25  | wie        | how                     | jak                  |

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

***

## TOP 026–050

| Nr  | Niemiecki  | Angielski           | Polski             |
|-----|------------|---------------------|--------------------|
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
| 41  | nehmen     | to take             | brać               |
| 42  | finden     | to find             | znajdować          |
| 43  | denken     | to think            | myśleć             |
| 44  | fragen     | to ask              | pytać              |
| 45  | antworten  | to answer           | odpowiadać         |
| 46  | helfen     | to help             | pomagać            |
| 47  | lernen     | to learn            | uczyć się          |
| 48  | arbeiten   | to work             | pracować           |
| 49  | essen      | to eat              | jeść               |
| 50  | trinken    | to drink            | pić                |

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

***

## TOP 051–075

| Nr  | Niemiecki  | Angielski            | Polski         |
|-----|------------|----------------------|----------------|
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
| 61  | wenig      | little / not much    | mało           |
| 62  | mehr       | more                 | więcej         |
| 63  | sehr       | very                 | bardzo         |
| 64  | auch       | also / too           | również / też  |
| 65  | nur        | only                 | tylko          |
| 66  | schon      | already              | już            |
| 67  | noch       | still / yet          | jeszcze        |
| 68  | immer      | always               | zawsze         |
| 69  | nie        | never                | nigdy          |
| 70  | heute      | today                | dzisiaj        |
| 71  | morgen     | tomorrow             | jutro          |
| 72  | gestern    | yesterday            | wczoraj        |
| 73  | jetzt      | now                  | teraz          |
| 74  | später     | later                | później        |
| 75  | hier       | here                 | tutaj          |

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

***

## TOP 076–100

| Nr  | Niemiecki          | Angielski           | Polski                    |
|-----|--------------------|---------------------|---------------------------|
| 76  | dort               | there               | tam                       |
| 77  | mit                | with                | z                         |
| 78  | ohne               | without             | bez                       |
| 79  | für                | for                 | dla / za                  |
| 80  | in                 | in / into           | w / do                    |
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

***

## TOP 101–125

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
| 121 | schreiben  | to write                      | pisać                  |
| 122 | spielen    | to play                       | grać / bawić się       |
| 123 | laufen     | to run / to walk              | biegać / chodzić       |
| 124 | stehen     | to stand                      | stać                   |
| 125 | sitzen     | to sit                        | siedzieć               |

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

***

## TOP 126–150

| Nr  | Niemiecki     | Angielski              | Polski                       |
|-----|---------------|------------------------|------------------------------|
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
| 141 | bestellen     | to order               | zamawiać                     |
| 142 | verkaufen     | to sell                | sprzedawać                   |
| 143 | tragen        | to carry / to wear     | nosić                        |
| 144 | kochen        | to cook                | gotować                      |
| 145 | waschen       | to wash                | myć / prać                   |
| 146 | aufstehen     | to get up              | wstawać                      |
| 147 | ankommen      | to arrive              | przybywać / docierać         |
| 148 | reisen        | to travel              | podróżować                   |
| 149 | passieren     | to happen              | wydarzać się                 |
| 150 | sich fühlen   | to feel                | czuć się                     |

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

> "Publish durably -> Consume -> Process transactionally -> Acknowledge -> Retry failures -> Dead-letter poison messages."

> "Pub/Sub subscriptions distribute or fan out messages; acknowledgments track completion; idempotency handles duplicates."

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

***

## TOP 151–175

| Nr  | Niemiecki  | Angielski         | Polski               |
|-----|------------|-------------------|----------------------|
| 151 | richtig    | correct / right   | poprawny / właściwy  |
| 152 | falsch     | wrong / incorrect | błędny / niepoprawny |
| 153 | wichtig    | important         | ważny                |
| 154 | einfach    | easy / simple     | łatwy / prosty       |
| 155 | schwierig  | difficult         | trudny               |
| 156 | schnell    | fast / quickly    | szybki / szybko      |
| 157 | langsam    | slow / slowly     | powolny / powoli     |
| 158 | neu        | new               | nowy                 |
| 159 | alt        | old               | stary                |
| 160 | jung       | young             | młody                |
| 161 | schön      | beautiful / nice  | piękny / ładny       |
| 162 | teuer      | expensive         | drogi                |
| 163 | billig     | cheap             | tani                 |
| 164 | warm       | warm              | ciepły               |
| 165 | kalt       | cold              | zimny                |
| 166 | heiß       | hot               | gorący               |
| 167 | müde       | tired             | zmęczony             |
| 168 | krank      | sick / ill        | chory                |
| 169 | gesund     | healthy           | zdrowy               |
| 170 | glücklich  | happy             | szczęśliwy           |
| 171 | traurig    | sad               | smutny               |
| 172 | fertig     | ready / finished  | gotowy / skończony   |
| 173 | frei       | free / available  | wolny / dostępny     |
| 174 | möglich    | possible          | możliwy              |
| 175 | zusammen   | together          | razem                |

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

Depending on the database technology, I might introduce a connection pooler such as PgBouncer, optimize slow queries, or
reduce the time transactions hold connections.

Finally, I would load-test the application and monitor database utilization to verify that scaling remains stable.

The key principle is that application autoscaling must respect downstream database capacity.

**Memory phrase.**

> "Instances * Pool size <= Database connection budget."

> "Scale the application, but protect the database."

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

***

## TOP 176–200

| Nr  | Niemiecki  | Angielski                   | Polski                  |
|-----|------------|-----------------------------|-------------------------|
| 176 | vielleicht | maybe / perhaps             | może / być może         |
| 177 | natürlich  | naturally / of course       | naturalnie / oczywiście |
| 178 | wirklich   | really                      | naprawdę                |
| 179 | genau      | exactly                     | dokładnie               |
| 180 | genug      | enough                      | wystarczająco           |
| 181 | fast       | almost                      | prawie                  |
| 182 | oft        | often                       | często                  |
| 183 | manchmal   | sometimes                   | czasami                 |
| 184 | selten     | rarely                      | rzadko                  |
| 185 | wieder     | again                       | znowu / ponownie        |
| 186 | sofort     | immediately                 | natychmiast             |
| 187 | bald       | soon                        | wkrótce                 |
| 188 | früh       | early                       | wcześnie                |
| 189 | spät       | late                        | późno                   |
| 190 | zuerst     | first / at first            | najpierw                |
| 191 | dann       | then                        | potem / wtedy           |
| 192 | danach     | afterwards                  | później / następnie     |
| 193 | deshalb    | therefore / that's why      | dlatego                 |
| 194 | trotzdem   | nevertheless / despite that | mimo to                 |
| 195 | also       | so / therefore              | więc / zatem            |
| 196 | vor        | before / in front of        | przed                   |
| 197 | nach       | after / to                  | po / do                 |
| 198 | über       | over / above / about        | nad / ponad / o         |
| 199 | unter      | under / below               | pod / poniżej           |
| 200 | zwischen   | between                     | między / pomiędzy       |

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

***

**22. A Java microservice uses a continuously running Pub/Sub pull subscriber on GKE. Your team wants to migrate it to Cloud Run.
What architectural changes might be necessary?**

I would first check how the existing Pub/Sub pull subscribed runs on GKE.

If it continuously polls Pub/Sub in a background thread, moving it unchanged to a Cloud Run service with request-based CPU
allocation could cause processing to stop when there are no HTTP requests. The service could also scale to zero.

My preferred approach for a typical event-driven microservice would be to change the Pub/Sub subscription to push delivery
and expose an authenticated HTTP endpoint in Spring Boot.

This allows Cloud Run to scale on incoming messages without maintaining a continuously running pooling thread. 

I would ensure messages are processed idempotently, acknowledge them only after successful processing, and configure retries
and a dead-letter topic.

If the workload requires pull-specific flow control or continuous processing, I would evaluate Cloud Run worker pools or
instance-based billing with appropriate minimum instances.

Finally, I would load-test the new architecture and compare cost, latency, and reliability against the existing GKE deployments.

**Memory phrase.**

> "GKE worker = Always pooling. Cloud Run service = Request-driven."

> "Push for request-driven processing; continuous CPU or worker pools for long-running pull subscriptions."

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

***

## TOP 201–225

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
| 221 | das Zimmer      | room                 | pokój               |
| 222 | der Schlüssel   | key                  | klucz               |
| 223 | der Koffer      | suitcase             | walizka             |
| 224 | die Tasche      | bag                  | torba               |
| 225 | der Rucksack    | backpack             | plecak              |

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

***

## TOP 226–250

| Nr  | Niemiecki   | Angielski               | Polski              |
|-----|-------------|-------------------------|---------------------|
| 226 | links       | left                    | w lewo / po lewej   |
| 227 | rechts      | right                   | w prawo / po prawej |
| 228 | geradeaus   | straight ahead          | prosto              |
| 229 | zurück      | back                    | z powrotem          |
| 230 | weit        | far                     | daleko              |
| 231 | nah         | near / close            | blisko              |
| 232 | oben        | above / upstairs        | na górze            |
| 233 | unten       | below / downstairs      | na dole             |
| 234 | draußen     | outside                 | na zewnątrz         |
| 235 | drinnen     | inside                  | wewnątrz            |
| 236 | neben       | next to / beside        | obok                |
| 237 | gegenüber   | opposite / across from  | naprzeciwko         |
| 238 | durch       | through                 | przez               |
| 239 | bis         | until / up to           | do / aż do          |
| 240 | entlang     | along                   | wzdłuż              |
| 241 | abfahren    | to depart               | odjeżdżać           |
| 242 | einsteigen  | to get on / to get in   | wsiadać             |
| 243 | aussteigen  | to get off / to get out | wysiadać            |
| 244 | umsteigen   | to change / to transfer | przesiadać się      |
| 245 | abbiegen    | to turn                 | skręcać             |
| 246 | parken      | to park                 | parkować            |
| 247 | fliegen     | to fly                  | latać / lecieć      |
| 248 | buchen      | to book                 | rezerwować          |
| 249 | reservieren | to reserve              | rezerwować          |
| 250 | abholen     | to pick up              | odbierać            |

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

Workload Identity Federation can aso be combined with IAM roles adn attribute-based conditions to restrict access to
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

***

## TOP 251–275

| Nr  | Niemiecki      | Angielski                | Polski               |
|-----|----------------|--------------------------|----------------------|
| 251 | das Geschäft   | shop / store             | sklep                |
| 252 | der Supermarkt | supermarket              | supermarket          |
| 253 | der Markt      | market                   | rynek / targ         |
| 254 | der Preis      | price                    | cena                 |
| 255 | die Rechnung   | bill / invoice           | rachunek / faktura   |
| 256 | die Kasse      | checkout / cash register | kasa                 |
| 257 | das Bargeld    | cash                     | gotówka              |
| 258 | die Karte      | card / map               | karta / mapa         |
| 259 | der Rabatt     | discount                 | rabat / zniżka       |
| 260 | das Angebot    | offer / special offer    | oferta / promocja    |
| 261 | die Größe      | size                     | rozmiar / wielkość   |
| 262 | die Farbe      | color                    | kolor                |
| 263 | die Kleidung   | clothing                 | odzież / ubrania     |
| 264 | die Hose       | trousers / pants         | spodnie              |
| 265 | das Hemd       | shirt                    | koszula              |
| 266 | das T-Shirt    | T-shirt                  | koszulka             |
| 267 | die Jacke      | jacket                   | kurtka               |
| 268 | der Schuh      | shoe                     | but                  |
| 269 | das Kleid      | dress                    | sukienka             |
| 270 | passen         | to fit / to suit         | pasować              |
| 271 | anprobieren    | to try on                | przymierzać          |
| 272 | wählen         | to choose                | wybierać             |
| 273 | wechseln       | to change / to exchange  | zmieniać / wymieniać |
| 274 | sparen         | to save                  | oszczędzać           |
| 275 | einkaufen      | to shop                  | robić zakupy         |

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

***

| Question                      | Key takeaways                                                  |
|-------------------------------|----------------------------------------------------------------|
| Q36 - Secret Manager          | Centralized, encrypted, IAM-controlled secret storage          |
| Q37 - Spring Boot integration | Spring Cloud GCP, ADC, native secret injection                 |
| Q38 - Secret injection        | Environment variables ar startup; mounted volumes at read time |
| Q39 - Secret rotation         | Overlapping credentials, dynamic refresh, revision rollout     |
| Q40 - Credential leakage      | Revoke first, contain, investigate, remediate, prevent         |

***

## TOP 276–300

| Nr  | Niemiecki       | Angielski  | Polski           |
|-----|-----------------|------------|------------------|
| 276 | das Restaurant  | restaurant | restauracja      |
| 277 | das Café        | café       | kawiarnia        |
| 278 | die Speisekarte | menu       | menu / karta dań |
| 279 | das Frühstück   | breakfast  | śniadanie        |
| 280 | das Mittagessen | lunch      | obiad            |
| 281 | das Abendessen  | dinner     | kolacja          |
| 282 | das Brot        | bread      | chleb            |
| 283 | das Brötchen    | bread roll | bułka            |
| 284 | die Butter      | butter     | masło            |
| 285 | der Käse        | cheese     | ser              |
| 286 | das Fleisch     | meat       | mięso            |
| 287 | der Fisch       | fish       | ryba             |
| 288 | das Ei          | egg        | jajko            |
| 289 | das Gemüse      | vegetables | warzywa          |
| 290 | das Obst        | fruit      | owoce            |
| 291 | der Apfel       | apple      | jabłko           |
| 292 | die Kartoffel   | potato     | ziemniak         |
| 293 | der Reis        | rice       | ryż              |
| 294 | die Milch       | milk       | mleko            |
| 295 | der Kaffee      | coffee     | kawa             |
| 296 | der Tee         | tea        | herbata          |
| 297 | der Saft        | juice      | sok              |
| 298 | das Bier        | beer       | piwo             |
| 299 | der Hunger      | hunger     | głód             |
| 300 | der Durst       | thirst     | pragnienie       |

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

If necessary, I would introduce an external connection pooler such as PgBouncer to reduce the number of physical database 
connections.

If these measures were insufficient because of actual database resource limitations, I would vertically scale Cloud SQL
or evaluate Spanner for long-term horizontal transactional scaling.

> Key exam takeaway: Optimize connection management before scaling the database. In Google Cloud certificate questions,
prefer the least complex solution that satisfies the requirements without introducing unnecessary cost or architectural
changes.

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

***

**60. How would you handle database schema migrations during a zero-downtime deployment?**

I would use the Expand and Contract pattern to ensure backward compatibility between database schema versions during a
zero-downtime deployment.

First, I would introduce non-blocking schema changes, such as adding new columns ot tables, without removing existing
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
 
***

## Field 3.3 — Firestore, Spanner & Data Modeling.

**61. What is the difference between document-oriented and relational data modeling?**

Relational data modeling organizes data into tables with predefined schemas, primary keys, foreign keys, and relationships.
It typically uses normalization to minimize data duplication and SQL joins to retrieve related information.

Document-oriented data modeling organizes data into self-contained documents with flexible schemas. Documents can contain 
nested objects and arrays, and different documents within the same collection may have different fields.

Document-oriented databases often use denormalization to optimize common application access patterns and reduce the need
for joins. However, this can introduce data duplication and additional consistency-management challenges.

Google Cloud SQL and Spanner are examples of relational databases, while Firestore is an example of a document-oriented
database. Bigtable belongs to a different NoSQL category called wide-column databases.

> Key exam takeaway: Relational data modeling is primarily organized around entities and relationships, while document-oriented
data modeling is primarily organized around application access patterns. Choose the database based on how the application
reads, writes and maintains data - not simply whether its schema is flexible.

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
| Download objects                              | `roles/stoirage.objectViewer`                   |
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











