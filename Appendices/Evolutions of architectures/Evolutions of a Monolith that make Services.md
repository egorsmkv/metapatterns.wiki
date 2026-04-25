The final major drawback of [*Monolith*](<Monolith>) is the cohesiveness of its code\. The rapid start of development begets a major obstacle for project growth: every developer needs to know the entire codebase to be productive and changes made by individual developers overlap and may break each other\. Such distress is usually solved by dividing the project into components along *subdomain boundaries* \(which tend to match [*bounded contexts*](https://martinfowler.com/bliki/BoundedContext.html) \[[DDD](<Books referenced#ddd>)\]\)\. However, that requires a lot of work, and good boundaries and APIs are [hard to design](https://martinfowler.com/bliki/MonolithFirst.html)\. Thus many organizations prefer a slower iterative transition\.

- A *Monolith* can be split into [*Services*](<Services>) right away\.
- Or only the new features may be added as new services\.
- Or the weakly coupled parts of existing functionality may be separated, one at a time\.
- Some domains allow for sequential [data processing](<Four kinds of software#streaming-continuous-raw-data-input>) best described by [*Pipelines*](<Pipeline>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith_%20Services%20and%20Pipeline.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith_%20Services%20and%20Pipeline.png" alt="In Services a single component executes a client request while in Pipeline there is no use case owner." loading="lazy" width=100%/>
</a>
</div>

## Divide into Services

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Services.png" alt="A monolith is subdivided into services." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Services](<Services>)\.

<ins>Ціль</ins>: facilitate development by multiple teams, improve the code, decouple qualities of subdomains\.

<ins>Передумова</ins>: there is a natural way to split the business logic into loosely coupled subdomains, and the subdomain boundaries are sure to never change in the future\.

Splitting a *Monolith* into *Services* by subdomain [is risky in the early stages of a project](https://martinfowler.com/bliki/MonolithFirst.html) while the domain understanding is evolving \([in\-process *modules*](<Services#synchronous-modules-modular-monolith-modulith>) are less risky but provide fewer benefits\)\. However, this is the way to go as soon as the codebase becomes unwieldy due to its size\.

<ins>Переваги</ins>:

- Supports multiple, relatively independent and specialized development teams\.
- Lowers the penalty imposed by the project’s size and complexity on the velocity of development and product quality\.
- Each team may choose the best fitting technologies for its service\.
- The services can differ in [non\-functional requirements](https://en.wikipedia.org/wiki/Non-functional_requirement)\.
- Flexible deployment and scaling\.
- A certain degree of error tolerance for asynchronous systems\.


<ins>Недоліки</ins>:

- It takes lots of work to split a *Monolith*\.
- Any future changes to the overall structure of the domain will be hard to implement\.
- Sharing data between services is complicated and error\-prone\.
- System\-wide use cases are hard to understand and debug\.
- There is a moderate performance penalty for system\-wide use cases\.


## Add or split a service

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20Split%20Service.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20Split%20Service.png" alt="A service is split from a monolith." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Services](<Services>)\.

<ins>Ціль</ins>: [stop digging](https://en.wikipedia.org/wiki/Law_of_holes), get some work for novices who don’t know the entire project\.

<ins>Передумова</ins>: the new functionality you are adding or the part you are splitting is weakly coupled to the bulk of the existing *Monolith*\.

If your [*Monolith*](<Monolith>) is already hard to manage, but a new functionality is needed, you can try dedicating a separate service to the new feature\(s\)\. This way the *Monolith* does not become larger – it is even possible that you will move a part of its code to the newly established service\.

If you are not adding a new feature but need to change an old one – use the chance to make the existing *Monolith* smaller by first separating the functionality which you are going to change from its bulk\. At the very minimum this two\-step process lowers the probability of breaking something unrelated to the changes of behavior required\.

<ins>Переваги</ins>:

- The legacy code does not increase in size and complexity\.
- The new service is transferred to a dedicated team which does not need to know the legacy system\.
- The new service can be experimented with and even rewritten from scratch\.
- The likely faults of the new service don’t crash the main application\.
- The new service can be tested and deployed in isolation\.
- The new service can be scaled independently\.


<ins>Недоліки</ins>:

- The new service will have a hard time sharing data or code with the main application\.
- Use cases that involve both the new service and the old application are hard to debug\.
- There is a moderate performance penalty for using the service\.


<ins>Подальші кроки</ins>:

- [Continue disassembling](https://martinfowler.com/bliki/StranglerFigApplication.html) the *Monolith*\.


## Divide into a Pipeline

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Pipeline.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Pipeline.png" alt="A Monolith is transformed into a pipeline." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Pipeline](<Pipeline>) \([Services](<Services>)\)\.

<ins>Ціль</ins>: decrease the complexity of the code, make it easy to experiment with the steps of data processing, distribute the task over multiple CPU cores, processors or computers\.

<ins>Передумова</ins>: the domain can be represented as a sequence of coarse\-grained data processing steps\.

If you can treat your application as a chain of independent steps that transform the input data, you can rely on the OS to schedule them and you can also dedicate a development team to each of the steps\. This is the default solution for a system that [processes a stream](<Four kinds of software#streaming-continuous-raw-data-input>) of a single type of data \(video, audio, measurements\)\. It has excellent flexibility\.

<ins>Переваги</ins>:

- Nearly abolishes the influence of project size on development velocity\.
- The project’s teams become almost independent\.
- Flexible deployment and scaling\.
- Naturally supports event replay for reproducing bugs, testing or benchmarking individual components\.
- It is possible to have multiple implementations of each of the steps of data processing\.
- Does not need any manual scheduling or thread synchronization\.


<ins>Недоліки</ins>:

- Latency may skyrocket\.
- As the number of supported scenarios grows, so does the number of components and *pipelines*\. Soon there’ll be nobody who understands the system as a whole\.


## Подальші кроки

As your knowledge of the domain and your business requirements change, you may need to move some functionality between the services to keep them loosely coupled\. Sometimes you have to merge two or three services together\. So it goes\.

Systems of [*Services*](<Services>) or [*Pipelines*](<Pipeline>) are quite often extended with special kinds of [*layers*](<Layers>):

- [*Middleware*](<Middleware>) takes care of deployment, intercommunication and scaling of services\.
- [*Shared Repository*](<Shared Repository>) lets services operate on and communicate through [shared data](<Shared data>)\.
- [*Proxies*](<Proxy>) are ready\-to\-use components that add generic functionality to the system\.
- [*Orchestrator*](<Orchestrator>) encapsulates use cases that involve multiple services, so that the services don’t need to know about each other\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Services%20-%20Further%201.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Services%20-%20Further%201.png" alt="Diagrams of Services with a proxy, Services with an orchestrator, Services with a middleware, and Services with a shared database." loading="lazy" width=100%/>
</a>
</div>

Each service, being a smaller *Monolith*, may evolve on its own\. Most of the evolutions of [*Monolith*](<Monolith>) are applicable\. The most common examples include:

- [*Scaled \(Sharded\) Service*](<Services#scaled-service>) with a [*Load Balancer*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) and [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) to support high load\.
- [*Layered Service*](<Services#layered-service>) to improve the code structure and decouple deployment of parts of a service\.
- [*Cell*](<Services#cell-wso2-definition-service-of-services-domain-uber-definition-cluster>) \(*Service of Services*\) to involve multiple teams and technologies within a single subdomain\.
- [*Hexagonal Service*](<Services#hexagonal-service>) to escape vendor lock\-in\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Services%20-%20Further%202.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Services%20-%20Further%202.png" alt="Diagrams of a scaled service, layered service, Cell, and a service that implements Hexagonal Architecture." loading="lazy" width=100%/>
</a>
</div>

| \<\< [Evolutions of a Monolith that result in Layers](<Evolutions of a Monolith that result in Layers>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Evolutions of a Monolith that rely on Plugins](<Evolutions of a Monolith that rely on Plugins>) \>\> |
| --- | --- | --- |