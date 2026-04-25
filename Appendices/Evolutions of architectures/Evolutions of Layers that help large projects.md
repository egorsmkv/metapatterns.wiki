The main drawback \(and benefit\) of [*Layers*](<Layers>) is that much or all of the business logic is kept together in one or two components\. That allows for easy debugging and fast development in the initial stages of the project but slows down and complicates work as the project [grows in size](<Architecture and product life cycle#youth-development-of-features--fragmented-architectures>)\. The only way for a growing project to survive and continue evolving at a reasonable speed is to divide its business logic into several smaller, thus less [complex](<Modules and complexity>), components that match subdomains \(*bounded contexts* \[[DDD](<Books referenced#ddd>)\]\)\. There are several options for such a change whose applicability depends on the domain:

- In a [*Sandwich*](<Sandwich>) the middle layer with the main business logic is divided into [*Services*](<Services>) leaving the upper [*Orchestrator*](<Orchestrator>) and lower [*database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) layers intact for future evolutions\.
- Sometimes the business logic can be represented as a set of directed graphs which is known as [*Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>)\.
- If you are lucky, your domain is naturally a [*Top\-Down Hierarchy*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>)\.


## Divide the domain layer into Services

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20Domain%20to%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20Domain%20to%20Services.png" alt="The domain layer is split into subdomain components, making a Sandwich." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Sandwich](<Sandwich>) \([Layers](<Layers>), [Services](<Services>), [Shared Database](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) \([Shared Repository](<Shared Repository>)\), [Orchestrator](<Orchestrator>)\)\.

<ins>Ціль</ins>: make the code simpler and let several teams work on the project efficiently\.

<ins>Передумова</ins>: the low\-level business logic comprises loosely coupled subdomains\.

It is very common for a system’s domain to consist of weakly interacting *bounded contexts* \[[DDD](<Books referenced#ddd>)\]\. They are integrated through high\-level use cases and/or [relations in data](<Shared data>)\. For such a system it is relatively easy to divide the [domain logic](<Layers#domain-business-rules-or-model>) into *Services* while leaving the integration and data layers shared, yielding a *Sandwich*\.

<ins>Переваги</ins>:

- You get multiple specialized development teams\.
- The largest and most complex piece of code is split into several smaller components\.
- There is more flexibility with deployment and scaling\.


<ins>Недоліки</ins>:

- Future changes in the overall structure of the domain will be harder to implement\.
- System\-wide use cases become somewhat harder to debug as they span over many components\.
- Performance may degrade if the *Services* and *Orchestrator* become distributed\.


<ins>Подальші кроки</ins>:

- Continue by splitting the *Orchestrator* and *database*, resulting in [*Orchestrated Three\-Layered Services*](<Layered Services#orchestrated-three-layered-services>)\.
- Divide the *Orchestrator* \(by type of client\) into [*Backends for Frontends*](<Backends for Frontends (BFF)>)\.
- Use multiple databases in [*Polyglot Persistence*](<Polyglot Persistence>)\.
- Scale well with [*Space\-Based Architecture*](<Mesh#space-based-architecture>)\.


## Build an Event\-Driven Architecture over a Shared Database

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20to%20Event-Driven%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20to%20Event-Driven%20Architecture.png" alt="A backend is subdivided into a pipeline." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Event\-Driven Architecture](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>) \([Pipeline](<Pipeline>) \([Services](<Services>)\)\), [Shared Database](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) \([Shared Repository](<Shared Repository>)\)\.

<ins>Ціль</ins>: untangle the code, support multiple teams, improve scalability\.

<ins>Передумова</ins>: use cases are sequences of loosely coupled coarse\-grained steps\.

If your system has a well\-defined workflow for processing every kind of input request, it can be divided into several [*subdomain services*](<Services#whole-subdomain-sub-domain-services-macroservices>), each hosting a few related steps of multiple use cases\. Each service subscribes to inputs from other services and/or system’s clients and publishes output events\.

<ins>Переваги</ins>:

- The code is divided into much smaller \(and simpler\) segments\.
- It is easy to add new steps or use cases as the structure is quite flexible\.
- You open a way to having several almost independent teams, one per service\.
- You can achieve flexible deployment and scaling as the services are stateless, but you need a *Middleware* for that\.
- The architecture naturally supports event replay as the means of reproducing bugs or testing / benchmarking individual components\.
- There is no need for explicit scheduling or thread synchronization\.


<ins>Недоліки</ins>:

- The system as a whole is hard to debug\.
- You will have to live with high latency\.
- You may end up with too many components which are interconnected in too many ways\.


<ins>Подальші кроки</ins>:

- Add a [*Middleware*](<Middleware>) that supports scaling and failure recovery\.
- Split the *Shared Database* by subdomain, yielding [*Choreographed Two\-Layered Services*](<Layered Services#choreographed-two-layered-services>)\.
- Scale with [*Space\-Based Architecture*](<Mesh#space-based-architecture>)\.
- Extract the logic of use cases into an [*Orchestrator*](<Orchestrator>)\.


## Build a Top\-Down Hierarchy

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Hierarchy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Hierarchy.png" alt="The lower layers of a system are subdivided, resulting in a hierarchy." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Top\-Down Hierarchy](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>) \([Hierarchy](<Hierarchy>)\)\.

<ins>Ціль</ins>: untangle the code, support multiple teams, earn fine\-grained scalability\.

<ins>Передумова</ins>: the domain is hierarchical\.

Splitting the lower layers into independent components with identical interfaces simplifies the managing code and allows the managed components to be deployed, developed, and run independently of each other\. Ideally, the mid\-layer components should participate in decision\-making so that the uppermost component is kept relatively simple\.

<ins>Переваги</ins>:

- Hierarchy is easy to develop and support with multiple teams\.
- Individual components are straightforward to modify or replace\.
- The components scale, deploy, and run independently\.
- The system is quite fault tolerant\.


<ins>Недоліки</ins>:

- It takes time and skill to figure out good interfaces\.
- There are many components to administer\.
- Latency is suboptimal for system\-wide use cases\.


| \<\< [Evolutions of Layers that make more layers](<Evolutions of Layers that make more layers>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Evolutions of Layers to improve performance](<Evolutions of Layers to improve performance>) \>\> |
| --- | --- | --- |