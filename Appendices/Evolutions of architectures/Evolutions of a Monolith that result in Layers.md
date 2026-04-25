Another drawback of [*Monolith*](<Monolith>) is its … er … monolithism\. The entire application exposes a single set of qualities and all its parts \(if they ever emerge\) are deployed together\. However, life awards flexibility: parts of a system may benefit from being written in varying languages and styles, deployed with different frequency and amount of testing, sometimes to specific hardware or end users’ devices\. They may need to [vary in security and scalability](<Forces, asynchronicity, and distribution#distribution>) as well\. Enter [*Layers*](<Layers>) – a subdivision by the *level of abstractness*:

- Most *Monoliths* can be divided into three or four [*layers*](<Layers>)\.
- It is common to see the database separated from the main application\.
- [*Proxies*](<Proxy>) \(e\.g\. [*Firewall*](<Proxy#firewall-api-rate-limiter-api-throttling>), [*Cache*](<Proxy#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache>), [*Reverse Proxy*](<Proxy#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway>)\) are common additions to the system\.
- An [*Orchestrator*](<Orchestrator>) adds a layer of indirection to simplify the system’s API for its clients\.


## Divide into Layers

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Layers.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Layers.png" alt="A monolith is split into application, domain and database layers." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Layers](<Layers>)\.

<ins>Ціль</ins>: let parts of the system vary in qualities, improve the structure of the code\.

<ins>Передумова</ins>: there is a natural way to separate the high\-level logic from the low level implementation details and dependencies\.

Most systems apply *layering* by default as it grants a lot of flexibility at very little cost\. [Common sets of layers](<Layers#examples>) are: [UI](<Layers#interface-api-or-ui>), [tasks](<Layers#application-use-cases-or-integration>) \(orchestration\), [domain](<Layers#domain-business-rules-or-model>) \(detailed business rules\) and infrastructure \(database and libraries\) or frontend, backend and data\.

<ins>Переваги</ins>:

- It is a natural way to specialize and decouple two or three development teams\.
- The layers may vary in virtually any quality:
  - They are deployed and scaled independently\.
  - They may run on different hardware, including client devices\.
  - They may vary in programming language, paradigm and release cycle\.
- Most changes are isolated to a single layer\.
- Layering opens a way to many evolutions of the system\.
- The code [becomes easier to read](<Modules and complexity>)\.


<ins>Недоліки</ins>:

- Dividing an existing application into *Layers* may take some effort\.
- There is a small performance penalty\.


## Use a database

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20add%20Database.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20add%20Database.png" alt="The data of a monolithic system is moved to a database, leaving the business logic stateless." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Layers](<Layers>), [Shared Database](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) \([Shared Repository](<Shared Repository>)\)\.

<ins>Ціль</ins>: avoid implementing a datastore\.

<ins>Передумова</ins>: the system needs to query \(maybe also persist\) a large amount of data\.

A datastore is non\-trivial to implement\. While ordinary files are good for small volumes of data, as your needs grow so needs to grow your technology\. Deploy a database\.

<ins>Переваги</ins>:

- A well\-known database is sure to be more reliable than any in\-house implementation\.
- Many databases provide heavily optimized algorithms for querying data\.
- You can choose other hardware to deploy the database to\.
- Your \(now stateless\) application will be easy to scale\.


<ins>Недоліки</ins>:

- Databases are complex and require fine\-tuning\.
- You cannot adapt the database engine to your evolving needs\.
- Most databases do not scale\.
- You are stepping right into [vendor lock\-in](https://en.wikipedia.org/wiki/Vendor_lock-in)\.


<ins>Подальші кроки</ins>:

- Deploy multiple [*instances*](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) of your application behind a [*Load Balancer*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>)\.
- Continue the transition to [*Layers*](<Layers>) by separating the high\-level and low\-level business logic\.
- [*Polyglot Persistence*](<Polyglot Persistence>) improves performance of the data layer\.
- [*CQRS*](<Layered Services#command-query-responsibility-segregation-cqrs>) passes read and write requests through dedicated services\.
- [*Space\-Based Architecture*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>) is low latency and allows for dynamic scalability of the whole system, including the data layer\.
- [*Hexagonal Architecture*](<Hexagonal Architecture>) will allow you to switch to another database in the future\.


## Add a Proxy

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20add%20Proxy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20add%20Proxy.png" alt="A part of generic functionality of a monolith is moved to a proxy." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Layers](<Layers>), [Proxy](<Proxy>)\.

<ins>Ціль</ins>: avoid implementing generic functionality\.

<ins>Передумова</ins>: Your system serves clients \(as opposed to [controlling hardware](<Four kinds of software#control-real-time-hardware-input>)\)\.

A *Proxy* is placed between your system and its clients to provide generic functionality that otherwise would have to be implemented by the system\. The kinds of *Proxy* to use with [*Monolith*](<Monolith>) are: [*Firewall*](<Proxy#firewall-api-rate-limiter-api-throttling>), [*Cache*](<Proxy#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache>), [*Reverse Proxy*](<Proxy#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway>), and [*Adapter*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>)\. Multiple *Proxies* can be deployed\.

<ins>Переваги</ins>:

- You save some time \(and money\) on development\.
- A well\-known *Proxy* is likely to be more secure and reliable than an in\-house implementation\.
- You can select hardware to deploy the *Proxy* to\.


<ins>Недоліки</ins>:

- Latency degrades, except for [*Response Cache*](<Proxy#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache>) where it depends on frequency of requests\.
- The *Proxy* may fail, which increases the chance of failure of your system\.
- Beware of [vendor lock\-in](https://en.wikipedia.org/wiki/Vendor_lock-in)\.


<ins>Подальші кроки</ins>:

- Another kind of *Proxy* may be added\.
- Some systems employ a *Proxy* per client, leading to [*Backends for Frontends*](<Backends for Frontends (BFF)>)\.


## Add an Orchestrator

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20add%20Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20add%20Orchestrator.png" alt="An orchestrator is added to a monolithic system, allowing for higher-level client requests." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Layers](<Layers>), [Orchestrator](<Orchestrator>)\.

<ins>Ціль</ins>: provide a high\-level API for clients to improve their developer experience and performance\.

<ins>Передумова</ins>: the API of your system is fine\-grained and there are common use cases which repeat certain sequences of calls to your API\.

A well\-designed *Orchestrator* should provide a high\-level API which is intuitive, easy to use, and coarse\-grained to minimize the number of interactions between the system and its clients\. An old way to access the original system’s API may still be maintained for rare use cases or legacy client applications \([*open* orchestration](<Orchestrator#open-or-relaxed>)\)\. As a matter of fact, you program common logic on behalf of your clients\.

<ins>Переваги</ins>:

- Client applications become easier to write\.
- Latency improves\.


<ins>Недоліки</ins>:

- You get yet another moving part to design, test, deploy, and observe; and lots of meetings between development teams for a bonus\.
- The new coarse\-grained interface will likely be less powerful than the original one\.


<ins>Подальші кроки</ins>:

- [*Backends for Frontends*](<Backends for Frontends (BFF)>) use an *Orchestrator* per client type\.


## Подальші кроки

Applying one of the evolutions discussed above does not prevent you from following another one of them, or even the same one for a second time:

- A layer can be split into two layers\.
- A database can be added\.
- Multiple kinds of *Proxies* are OK\.
- If you don’t have an *orchestration layer* yet, you may add one\.


Those were evolutions from *Layers* to [*Layers*](<Layers>)\.

Another set of evolutions stems from splitting one or more *layers* into [*Services*](<Services>):

- Splitting a [*Proxy*](<Proxy>) and/or [*Orchestrator*](<Orchestrator>) yields [*Backends for Frontends*](<Backends for Frontends (BFF)>) where requests from each kind of client are processed by a dedicated component\.
- Splitting the layer with the main business logic results in [*Services*](<Services>), possibly augmented with layers of [*Middleware*](<Middleware>), [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>), [*Proxies*](<Proxy>) and/or [*Orchestrator*](<Orchestrator>)\. If all the other layers remain monolithic, it is a [*Sandwich*](<Sandwich>)\.
- Splitting the *database layer* leads to [*Polyglot Persistence*](<Polyglot Persistence>) with specialized storages\.
- If all the layers share the domain dimension and are split along it, [*Layered Services*](<Layered Services>) \(or its subtype [*CQRS*](<Layered Services#command-query-responsibility-segregation-cqrs>)\) emerge\.
- If each layer is split along its own domain, the system follows [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>) that is built around component reuse\.
- Finally, some domains support [*Hierarchy*](<Hierarchy>) – a tree\-like architecture where each layer takes a share of the system’s functionality\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Layers%20-%20Further%201.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Layers%20-%20Further%201.png" alt="Diagrams of Backends for Frontends over Layers, Service-Oriented Architecture, Sandwich, Layered Services, Hierarchy, and Layers with Polyglot Persistence." loading="lazy" width=100%/>
</a>
</div>

In addition,

- Distributed systems usually allow for the [scaling](<Shards>) of one or more layers\.
- A layer may employ [*Plugins*](<Plugins>) for better customizability\.
- The UI and infrastructure layers may be split and abstracted according to the rules of [*Hexagonal Architecture*](<Hexagonal Architecture>) \(or its subtype [*Separated Presentation*](<Hexagonal Architecture#upper-half-separated-presentation-open-host-service>)\)\.
- The system can often be extended with [*Scripts*](<Microkernel#interpreter-script-domain-specific-language-dsl>), resulting in a kind of [*Microkernel*](<Microkernel>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Layers%20-%20Further%202.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Layers%20-%20Further%202.png" alt="Diagrams of Layers with plugins, Layers with scripts, and Hexagonal Architecture with a layered core." loading="lazy" width=100%/>
</a>
</div>

| \<\< [Evolutions of a Monolith that lead to Shards](<Evolutions of a Monolith that lead to Shards>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Evolutions of a Monolith that make Services](<Evolutions of a Monolith that make Services>) \>\> |
| --- | --- | --- |