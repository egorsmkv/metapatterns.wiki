Now that we’ve seen patterns decomposed into decoupling and cohesion, we can try reconstructing architecture based on your project’s needs\.

## Project size

The project’s expected size is among the main determinants of the project’s architecture as both overgrown components and excessive fragmentation handicap development and maintenance\. A moderate number of components of moderate size is the desired zone of comfort\.

Therefore, a one day task will likely be [*monolithic*](<Monolith>), a man\-month of work needs [*layering*](<Layers>) while anything larger calls for at least partial separation into *subdomain* [*modules*](<Services#synchronous-modules-modular-monolith-modulith>) or [*services*](<Services#distributed-services-service-based-architecture-space-based-architecture-microservices>)\. Very large projects may require further subdivision into [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>) \(*SOA*\) or [*Cell\-Based Architecture*](<Hierarchy#in-depth-hierarchy-cell-based-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services>) \(a kind of [*Hierarchy*](<Hierarchy>)\)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Size-1.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Size-1.png" alt="Diagrams of Monolith, Layers, Services, Service-Oriented Architecture, and Cell-Based Architecture." loading="lazy" width=100%/>
</a>
</div>

Any inherent decoupling within your domain is another factor to consider in the initial design\. For example, the layer with [*domain* logic](<Layers#domain-business-rules-or-model>) is very likely to contain independent subdomains which naturally make modules or services at next to no development or runtime cost \(see [*Sandwich*](<Sandwich>)\)\. Likewise, [*Top\-Down Hierarchy*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>) is a good fit for a hierarchical domain\. A domain that builds around stepwise processing of data or events may be modeled as a [*Pipeline*](<Pipeline>), which is a very flexible architectural style\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Size-2.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Size-2.png" alt="Diagrams of Sandwich, Top-Down Hierarchy, and Pipeline." loading="lazy" width=100%/>
</a>
</div>

The number of teams you start the project with is also important\. For the teams to be as efficient as possible you want them to be almost independent\. As every team gets ownership of one or two components, you must assure that the architecture has enough modules or services for the teams to specialize, because anything shared will likely become a bottleneck\. For example, you can hardly employ more than 3 teams with a [*layered architecture*](<Layers>) as there are only so many layers in any system\. Thus, having a large number of teams strongly hints at [*Services*](<Services>), [*Pipeline*](<Pipeline>), [*SOA*](<Service-Oriented Architecture (SOA)>), or [*Hierarchy*](<Hierarchy>)\.

If not all the teams are available from day one, it is still preferable to initially set up component boundaries for the prospective number of teams because subdividing an already implemented component is a terrible experience\. However, it may be [easier and safer](https://martinfowler.com/bliki/MonolithFirst.html) for now to leave all the components running within a single process \(as [*modules*](<Services#asynchronous-modules-modular-monolith-modulith-embedded-actors>)\) to avoid the overhead of going distributed and have less trouble moving pieces of code around as needed \(as new requirements often make a joke of your original design\)\. You should be able to make *modules* into [*services*](<Services#distributed-services-service-based-architecture-space-based-architecture-microservices>) through moderate effort once that becomes an imperative\.

## Domain features

We’ve already seen above that hierarchical or pipelined domains enable the use of corresponding architectures\. There is more to it\.

Sometimes you expect to have many complex use cases which cannot be matched to your subdomains because every scenario involves multiple components, thus spreading over the entire system\. You would usually collect the global use cases into a dedicated component – an [*Orchestrator*](<Orchestrator>)\. And if the *Orchestrator* grows out of control, it is [subdivided](<Orchestrator#variants-by-structure-can-be-combined>) into layers or services\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Features-1.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Features-1.png" alt="Diagrams of Services with: a monolithic orchestrator, Backends for Frontends, an orchestrator per use case, a hierarchical orchestrator and a layered orchestrator." loading="lazy" width=100%/>
</a>
</div>

Other systems are built around data\. You cannot split it into private databases because almost every service needs access to the whole which necessitates a [*Shared Repository*](<Shared Repository>), or the highly performant [*Space\-Based Architecture*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Features-2.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Features-2.png" alt="Diagrams of Services with a shared database and Space-Based Architecture." loading="lazy" width=100%/>
</a>
</div>

Once you go distributed, you will likely employ a [*Middleware*](<Middleware>) to centralize communication between your services\. And you will have various [*Proxies*](<Proxy>), such as a [*Firewall*](<Proxy#firewall-api-rate-limiter-api-throttling>), a [*Reverse Proxy*](<Proxy#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway>), and a [*Response Cache*](<Proxy#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache>)\. You may even deploy a *Proxy* per kind of client if the clients vary in protocols, resulting in [*Backends for Frontends*](<Backends for Frontends (BFF)>) \(*BFF*\)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Features-3.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Features-3.png" alt="Diagrams of Services with a middleware, Services with a proxy, and Backends for Frontends." loading="lazy" width=100%/>
</a>
</div>

## Runtime performance

Moreover, there are non\-functional requirements, such as performance and fault tolerance\.

High throughput is achieved by [*sharding*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) or [*replicating*](<Shards#persistent-copy-replica>) your business logic or even your data\. Sharding also helps process huge datasets while replication improves fault tolerance\. [*Space\-Based Architecture*](<Sandwich#space-based-architecture>) replicates the entire dataset in memory for faster access\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-1.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-1.png" alt="Diagrams of stateless instances with a load balancer and a shared database, shards behind a sharding proxy, and replicas behind a load balancer." loading="lazy" width=100%/>
</a>
</div>

Alternatively, you may use several specialized databases \([*Polyglot Persistence*](<Polyglot Persistence>)\) or redesign a highly loaded part of your system as a self\-scaling [*Pipeline*](<Pipeline>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-2.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-2.png" alt="Diagrams of Services with Polyglot Persistence and a Cell with a scaled pipeline." loading="lazy" width=100%/>
</a>
</div>

Scalability under uneven load is achieved through [*Function as a Service*](<Services#single-function-faas-nanoservices>) \(*Nanoservices*\), [*Service\-Mesh*](<Mesh#service-mesh>)\-based [*Microservices*](<Services#microservices>) and, to a greater extent, [*Space\-Based Architecture*](<Mesh#space-based-architecture>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-3.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-3.png" alt="Diagrams of scaled single-layer Nanoservices, Microservices, and processing units of Space-Based Architecture." loading="lazy" width=100%/>
</a>
</div>

Fault tolerance requires you to have [*replicas*](<Shards#persistent-copy-replica>) of every component, including databases, ideally over multiple data centers\. If you are not that rich, be content with [*Actors*](<Services#actors>) or [*Mesh*](<Mesh>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-4.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-4.png" alt="Diagrams of whole-system replicas of Services with an API Gateway, actors running in a distributed framework, and a peer-to-peer mesh." loading="lazy" width=100%/>
</a>
</div>

Low latency makes you place simplified first response logic close to your input, leading to:

- [*Model\-View\-Presenter*](<Hexagonal Architecture#model-view-presenter-mvp-model-view-adapter-mva-model-view-viewmodel-mvvm-model-1-mvc1-document-view>) or [*Model\-View\-Controller*](<Hexagonal Architecture#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine>) pattern families for user interaction\.
- [*Layers*](<Layers>) with [*strategy injection*](<Layers#performance>) for single hardware input\.
- A [*Hierarchy*](<Hierarchy>) for distributed [*control*](<Four kinds of software#control-real-time-hardware-input>) systems such as [IIoT](https://en.wikipedia.org/wiki/Industrial_internet_of_things)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-5.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-5.png" alt="Shortcuts in the control flow of Model-View-Presenter, Model-View-Controller, Layers optimized through business logic injection, and Top-Down Hierarchy in a control system." loading="lazy" width=100%/>
</a>
</div>

## Flexibility

If your product needs customization, you go for [*Plugins*](<Plugins>)\.

If it is to survive for a decade, you need [*Hexagonal Architecture*](<Hexagonal Architecture>) to be able to swap vendors\.

If you mediate between resource or service providers and consumers, you build a [*Microkernel*](<Microkernel>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Flexibility-1.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Flexibility-1.png" alt="Diagrams of Plugins, Hexagonal Architecture, and Microkernel." loading="lazy" width=100%/>
</a>
</div>

When your teams develop services and you want them to be [less interdependent](<Indirection in commands and queries>), you insert an [*Anticorruption Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), [*Open Host Service*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), or [*CQRS View*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) between them\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Flexibility-2.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Flexibility-2.png" alt="Diagrams of Anticorruption Layer, Open Host Service, and CQRS View." loading="lazy" width=100%/>
</a>
</div>

When you have built a large system and really need that thorough data analytics, consider implementing a [*Data Mesh*](<Pipeline#data-mesh>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Data%20Mesh.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Data%20Mesh.png" alt="Data Mesh builds an extra graph of services that stream and process analytical data." loading="lazy" width=100%/>
</a>
</div>

## Every domain is unique

No one\-size\-fits\-all\. Embedded projects or single\-player games don’t have databases and run in a single process\. High Frequency Trading bypasses the OS kernel to save microseconds\. *Middleware* and distributed databases care about quorum and leader election\. Huge\-scale data processing must account for [bit flips](https://en.wikipedia.org/wiki/Soft_error)\. A medical device should never crash\. Banks store their history forever for external audits\.

There is no universal architecture\. No silver bullet pattern\. Patterns are mere tools\. Know your tools and choose wisely\.

## So it goes

Software architecture lies lifeless in my hands, devoid of its magical colors, *like the dead iguana*\.

| \<\< [Deconstructing patterns](<Deconstructing patterns>) | ^ [The heart of software architecture](<The heart of software architecture>) ^ | [Appendices](<Appendices>) \>\> |
| --- | --- | --- |