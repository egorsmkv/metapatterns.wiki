Employing an [*Orchestrator*](<Orchestrator>) has two pitfalls:

- The system becomes slower because too much communication is involved\.
- A single *Orchestrator* may be found to be too large and rigid\.


There is one way to counter the first point and more ways to solve the second one:

- Subdivide the *Orchestrator* by the system’s subdomains, forming [*Layered Services*](<Layered Services>) and minimizing network communication\.
- Subdivide the *Orchestrator* by the type of client, forming [*Backends for Frontends*](<Backends for Frontends (BFF)>)\.
- Add another [*layer*](<Layers>) of orchestration\.
- Build a [*Top\-Down Hierarchy*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>)\.


## Subdivide to form Layered Services

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Layered%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Layered%20Services.png" alt="An orchestrator is subdivided into subdomain components which become the application layers of respective services." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Orchestrated Three\-Layered Services](<Layered Services#orchestrated-three-layered-services>) \([Layered Services](<Layered Services>) \([Services](<Services>), [Layers](<Layers>)\)\)\.

<ins>Ціль</ins>: simplify the *Orchestrator*, let the service teams own orchestration, decouple forces for the services, improve performance\.

<ins>Передумова</ins>: the high\-level \([orchestration](<Orchestration>)\) logic is weakly coupled between the subdomains\.

If the *orchestration* logic mostly follows the subdomains, it may be possible to subdivide it accordingly\. Each service gets a part of the *Orchestrator* that mostly deals with its subdomain but may call other services when needed\. As a result, [each service orchestrates every other service](<Orchestration#mutual-orchestration>)\. Still, a large part of orchestration becomes internal to the service, meaning that fewer calls over the network are involved\.

<ins>Переваги</ins>:

- You subdivide the large *Orchestrator* codebase\.
- Performance is improved\.
- The services become more independent in their quality attributes\.


<ins>Недоліки</ins>:

- You lose the client\-facing *orchestration team* – now each service’s team will need to face its clients\.
- Service teams become interdependent \(while having equal rights\), which may result in slow development and suboptimal decisions\.
- There is no way to share code between different use cases or even take a look at all of the scenarios at once\.


<ins>Подальші кроки</ins>:

- [*CQRS Views*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) or a [*Query Service*](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>) help a service access and join data that belongs to other services, further reducing the need for interservice communication\.


## Subdivide to form Backends for Frontends

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Backends%20for%20Frontends.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Backends%20for%20Frontends.png" alt="An orchestrator is subdivided into Backends for Frontends." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Backends for Frontends](<Backends for Frontends (BFF)>), [Orchestrator](<Orchestrator>)\.

<ins>Ціль</ins>: simplify the *Orchestrator*, employ a team per client type, decouple qualities for clients\.

<ins>Передумова</ins>: clients vary in workflows and forces\.

When use cases for clients vary, it makes sense for each kind of client to have a dedicated *Orchestrator*\.

<ins>Переваги</ins>:

- The smaller *Orchestrators* are independent in qualities, technologies and teams\.
- The smaller *Orchestrators* are … well, smaller\.


<ins>Недоліки</ins>:

- There is no good way to [share code](<Sharing functionality or data among services>) between the *Orchestrators*\.


<ins>Подальші кроки</ins>:

- You may want to add client\-specific [*Proxies*](<Proxy>) and, maybe, co\-locate them with the *Orchestrators* to avoid the extra network hop\.
- Adding another shared [*Orchestrator*](<Orchestrator>) below the ones dedicated to clients creates a place for sharing functionality among the *Orchestrators*\.
- If you are running [*Microservices*](<Services#microservices>) over a [*Service Mesh*](<Mesh#service-mesh>), [*Sidecars*](<Proxy#on-the-system-side-sidecar>) may help to share generic code\.


## Add a layer of orchestration

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20add%20Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20add%20Orchestrator.png" alt="An orchestrator is subdivided into a pair of simple and complex orchestrators." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Orchestrator](<Orchestrator>), [Layers](<Layers>)\.

<ins>Ціль</ins>: implement simple use cases quickly, while still supporting complex ones\.

<ins>Передумова</ins>: use cases vary in complexity\.

You may use two or three *orchestration frameworks* \(engines\) which differ in complexity\. A simple declarative tool may be enough for the majority of user requests, reverting to custom\-tailored code for rare complex cases\.

<ins>Переваги</ins>:

- Simple scenarios are easy to write\.
- You retain good flexibility with hand\-written code when it is needed\.


<ins>Недоліки</ins>:

- Requires learning multiple technologies\.
- More components mean more failures and more administration\.
- Performance of complex requests may suffer from more indirection\.


<ins>Подальші кроки</ins>:

- Divide one or more of the resulting *orchestration layers* to form [*Layered Services*](<Layered Services>), [*Backends for Frontends*](<Backends for Frontends (BFF)>), [*Hierarchy*](<Hierarchy>), or [*Cell\-Based Architecture*](<Hierarchy#in-depth-hierarchy-cell-based-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services>)\.


## Form a Hierarchy

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Hierarchy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Hierarchy.png" alt="An orchestrator is subdivided into a hierarchy." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Top\-Down Hierarchy](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>) \([Hierarchy](<Hierarchy>)\)\.

<ins>Ціль</ins>: simplify the *Orchestrator* and, if possible, the services\.

<ins>Передумова</ins>: the domain is hierarchical\.

If an *Orchestrator* becomes too complex, some domains \(e\.g\. IIoT or telecom\) encourage using a tree of *Orchestrators*, with each layer taking care of one aspect of the domain, serving the most generic functionality at the root\.

<ins>Переваги</ins>:

- Multiple specialized teams and technologies\.
- Small codebase per team\.
- Reasonable testability\.
- Some decoupling of quality attributes\.


<ins>Недоліки</ins>:

- Hard to debug\.
- Poor latency in global scenarios unless several layers of the *hierarchy* are colocated\.


| \<\< [Evolutions of a Proxy](<Evolutions of a Proxy>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Evolutions of a Sandwich](<Evolutions of a Sandwich>) \>\> |
| --- | --- | --- |