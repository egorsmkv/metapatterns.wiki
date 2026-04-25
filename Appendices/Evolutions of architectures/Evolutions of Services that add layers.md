The most common modifications to a [system of *Services*](<Services>) involve supplementary system\-wide *layers* which compensate for the inability of the *Services* to share anything among themselves:

- A [*Middleware*](<Middleware>) knows of all the deployed service [instances](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>)\. It mediates communication between them and may manage their scaling and failure recovery\.
- [*Sidecars*](<Proxy#on-the-system-side-sidecar>) of a [*Service Mesh*](<Mesh#service-mesh>) make a virtual layer of [shared libraries](<Sharing functionality or data among services>) for the [*Microservices*](<Services#microservices>) it hosts\.
- A [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) simplifies the initial phases of development and provides data consistency and [interservice communication](<Shared data>)\.
- [*Proxies*](<Proxy>) stand between the system and its clients and take care of shared aspects that otherwise would need to be implemented by every service\.
- An [*Orchestrator*](<Orchestrator>) is the single place for the high\-level logic of every use case\.
- Transforming *Services* into a [*Sandwich*](<Sandwich>) greatly simplifies their integration\.


## Add a Middleware

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20add%20Middleware.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20add%20Middleware.png" alt="The communication aspect of services can be covered by a dedicated middleware." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Middleware](<Middleware>), [Services](<Services>)\.

<ins>Ціль</ins>: take care of scaling, recovery, and interservice communication without programming it\.

<ins>Передумова</ins>: communication between the services is uniform\.

Distributed systems may fail in a zillion ways\. You want to ruminate neither on that nor on [heisenbugs](https://en.wikipedia.org/wiki/Heisenbug)\. And you probably want to have a framework for scaling the services and restarting them after failure\. Get a third\-party *Middleware*\! Let your programmers write the business logic, not infrastructure\.

<ins>Переваги</ins>:

- You don't invest your time in infrastructure\.
- Scaling and error recovery are made easy\.


<ins>Недоліки</ins>:

- There may be a performance penalty which becomes worse for uncommon patterns of communication\.
- The *Middleware* may be a single point of failure\.


<ins>Подальші кроки</ins>:

- Use a [*Service Mesh*](<Mesh#service-mesh>) for dynamic scaling and as a way to implement [shared aspects](<Sharing functionality or data among services>)\.


## Use a Service Mesh

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Multifunctional%20-%20Service%20Mesh.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Multifunctional%20-%20Service%20Mesh.png" alt="Scaled services reside on a shared layer of sidecars which is placed on top of a shared mesh engine. All instances of each service access the service's database." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Service Mesh](<Mesh#service-mesh>) \([Mesh](<Mesh>), [Middleware](<Middleware>)\), [Sidecar](<Proxy#on-the-system-side-sidecar>) \([Proxy](<Proxy>)\), [Services](<Services>)\.

<ins>Ціль</ins>: support dynamic scaling and interservice communication out of the box; share libraries among the services\.

<ins>Передумова</ins>: service instances are mostly [stateless](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>)\.

The [*Microservices*](<Services#microservices>) architecture boasts dynamic scaling under load thanks to its *Mesh*\-based *Middleware*\. It also allows for the services to share libraries in *Sidecars* – additional containers co\-located with each service instance – to avoid duplication of generic code among the services\.

<ins>Переваги</ins>:

- Dynamic scaling and error recovery\.
- Available out of the box\.
- Provides a way to implement shared aspects \(cross\-cutting concerns\) once and use the resulting libraries in every service\.


<ins>Недоліки</ins>:

- Performance degrades because of the complex distributed infrastructure\.
- You may suffer vendor lock\-in\.


## Use a Shared Repository

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20to%20Shared%20Database.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20to%20Shared%20Database.png" alt="The data of individual services is merged into a shared repository." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Shared Repository](<Shared Repository>), [Services](<Services>)\.

<ins>Ціль</ins>: let the services [share data](<Shared data>), don’t invest in operating multiple databases\.

<ins>Передумова</ins>: the services use a uniform approach to persisting their data\.

You don’t really need every service to have a private database\. A shared one is enough in many cases\.

<ins>Переваги</ins>:

- It is easy for the services to share and synchronize data\.
- Lower operational complexity\.
- No data duplication\.


<ins>Недоліки</ins>:

- All the services depend on the database schema which becomes hard to alter\.
- The single database will limit performance of the system\.
- It may also become a single point of failure\.


<ins>Подальші кроки</ins>:

- [*Space\-Based Architecture*](<Mesh#space-based-architecture>) scales the data layer but it is a simple key\-value store\.
- [*Polyglot Persistence*](<Polyglot Persistence>) is about having multiple specialized databases\.


## Add a Proxy

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20add%20Proxy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20add%20Proxy.png" alt="Generic aspects of services move to a shared proxy." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Proxy](<Proxy>), [Services](<Services>)\.

<ins>Ціль</ins>: use a common infrastructure component on behalf of your entire system\.

<ins>Передумова</ins>: the system serves its clients in a uniform way\.

Putting a generic component between the system and its clients helps the programmers concentrate on business logic rather than protocols, infrastructure or even security\.

<ins>Переваги</ins>:

- You get a choice of generic functionality without investing development time\.
- It is an additional layer that isolates your system from both clients and attackers\.


<ins>Недоліки</ins>:

- There is a latency penalty caused by the extra network hop\.
- Each *Proxy* may be a single point of failure or at least needs some admin oversight\.


<ins>Подальші кроки</ins>:

- You can always add another kind of [*Proxy*](<Proxy>)\.
- If there are multiple clients that differ in their protocols, you can employ a stack of *Proxies* per client, resulting in [*Backends for Frontends*](<Backends for Frontends (BFF)>)\.


## Use an Orchestrator

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20use%20Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20use%20Orchestrator.png" alt="The application logic is extracted from individual services into a shared orchestrator." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Orchestrator](<Orchestrator>), [Services](<Services>)\.

<ins>Ціль</ins>: have the high\-level logic of use cases distilled as intelligible code\.

<ins>Передумова</ins>: the use cases comprise sequences of high\-level steps \(which is very likely to be true for a system of [*subdomain services*](<Services#whole-subdomain-sub-domain-services-macroservices>)\)\.

When a use case jumps over several services in a dance of [*choreography*](<Choreography>), there is no easy way to understand it as there is no single place to see it in the code\. It may be even worse with [*Pipelined*](<Pipeline>) systems where use cases are embodied in the structure of event channels between the components\.

Extract the high\-level business logic from the choreographed services or their interconnections and put it into a dedicated component\.

<ins>Переваги</ins>:

- You are not limited in the number and complexity of use cases anymore\.
- Global use cases become much easier to debug\.
- You have a new team dedicated to the interaction with customers, freeing the other teams to study their parts of the domain or work on improvements\.
- Many changes in the high\-level logic can be implemented and deployed without touching the main services\.
- The extra layer decouples the main services from the system’s clients and from each other\.


<ins>Недоліки</ins>:

- There is a performance penalty because the number of messages per use case doubles\.
- The *Orchestrator* may become a single point of failure\.
- Some flexibility is lost as the *Orchestrator* couples qualities of the services\.


<ins>Подальші кроки</ins>:

- If there are several clients that strongly vary in workflows, you can apply [*Backends for Frontends*](<Backends for Frontends (BFF)>) with an *Orchestrator* per client\.
- If the *Orchestrator* grows too large, it [can be divided](<Orchestrator#variants-by-structure-can-be-combined>) into layers, services or both, the latter option resulting in a [*Top\-Down Hierarchy*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>)\.
- The *Orchestrator* can be [scaled](<Orchestrator#scaled>) and can have its own database\.


## Make a Sandwich

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20to%20Sandwich.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20to%20Sandwich.png" alt="The application and data parts of services are separated from the domain logic and merged into system-wide layers, resulting in a Sandwich." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Sandwich](<Sandwich>) \([Layers](<Layers>), [Services](<Services>), [Shared Database](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) \([Shared Repository](<Shared Repository>)\), [Orchestrator](<Orchestrator>)\)\.

<ins>Ціль</ins>: simplify integration of tightly coupled services\.

<ins>Передумова</ins>: the services have compatible technologies in their use cases and data layers\.

Tightly coupled services waste a lot of programming effort and performance on boilerplate communication and data transfer\. At the same time, their [*domain* logic](<Layers#domain-business-rules-or-model>) remains fairly independent, making full merge into a [*Monolith*](<Monolith>) impractical\.

Try merging only the [*use cases*](<Layers#application-use-cases-or-integration>) and [*persistence*](<Layers#data-persistence>) while leaving the *domain* layer subdivided\.

<ins>Переваги</ins>:

- *Use cases* become much easier to debug\.
- No boilerplate code for communication between the services\.
- No data duplication or data transfer among the services\.
- You have a new team dedicated to use cases and interaction with customers\.
- Many changes in *use cases* can be implemented and deployed without touching the *domain* logic\.


<ins>Недоліки</ins>:

- The services are coupled in their properties\.
- There are single points of failure that leave the system totally inoperational\.
- The *Shared Database* limits the system’s performance\.


<ins>Подальші кроки</ins>:

- [*Space\-Based Architecture*](<Mesh#space-based-architecture>) scales the *data* layer\.


| \<\< [Evolutions of Services that restructure services](<Evolutions of Services that restructure services>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Evolutions of a Pipeline](<Evolutions of a Pipeline>) \>\> |
| --- | --- | --- |