We’ve seen a single pattern come under many names, as happens with [*Orchestrator*](<Orchestrator>), and also one name used for multiple topologies, as with [*Services*](<Services>), which may [orchestrate each other](<Orchestration#mutual-orchestration>), make a [*Pipeline*](<Pipeline>), or be components of the [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>) \(*SOA*\)\. On top of that, there are several pattern names that are often believed to be unambiguous while each of them sees conflicting definitions in books or over the web \(thanks to [*Semantic Diffusion*](https://martinfowler.com/bliki/SemanticDiffusion.html) or independent coining of the term by multiple authors\)\. Let’s explore the last kind, which is the most dangerous both for your understanding of other people and for your time wasted in arguments\.

### Monolith

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-Monolith.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-Monolith.png" alt="Diagrams of a Monolith as a single component, a co-deployed system, a synchronous distributed system, a Layered Architecture, and modules with a shared database." loading="lazy" width=100%/>
</a>
</div>

The old books, namely \[[GoF](<Books referenced#gof>)\] and \[[POSA1](<Books referenced#posa1>)\], described a *tightly coupled* [*unstructured* system](<Monolith>), where anything depends on everything, as *monolithic*, which matched the meaning of the word in Latin – “single stone”\.

Then something evil happened – I believe that the proponents of [*SOA*](<Service-Oriented Architecture (SOA)>), backed by the hype and money they had earned from corporations, started labeling any *non\-distributed* system as *monolithic*, obviously to contrast the negative connotation of the word to their own most progressive design\.

It took only a decade for the karma to strike back – when the new generation behind [*Microservices*](<Services#microservices>) redefined *monolithic* as a *single unit of deployment* – to call the now obsolescent *SOA* systems [*Distributed Monoliths*](<Service-Oriented Architecture (SOA)#distributed-monolith>) \[[MP](<Books referenced#mp>)\] because their services used to grow so coupled that they had to be deployed together\.

The novel misnomers, [*Layered Monolith*](<Layers#synchronous-layers-layered-monolith>) \[[FSA](<Books referenced#fsa>)\] and [*Modular Monolith*](<Services#asynchronous-modules-modular-monolith-modulith-embedded-actors>) \[[FSA](<Books referenced#fsa>)\], which denote an application partitioned by abstractness or subdomain, respectively, add to the confusion\.

### Reactor

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Subtypes%20of%20Monolith.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Subtypes%20of%20Monolith.png" alt="Control flow diagrams for Reactor, Proactor, and Half-Sync/Half-Async." loading="lazy" width=100%/>
</a>
</div>

People [tend to call](http://ithare.com/category/reactors/) any event\-driven service a *Reactor*\. In fact, there are three patterns that describe threading models for an event\-handling system:

- A [*Reactor*](<Monolith#multi-threaded-reactor-a-thread-per-task>) \[[POSA2](<Books referenced#posa2>)\] runs each task in a dedicated thread and blocks it on any calls outside of the component\. That allows for normal *imperative programming* but is resource\-consuming and not very responsive or flexible\.
- A [*Proactor*](<Monolith#proactor-one-thread-many-tasks>) \[[POSA2](<Books referenced#posa2>)\] relies on a single thread to serve all the system’s tasks in an interleaved manner, just like an OS uses a CPU core to run multiple processes\. The resulting non\-blocking code is fragmented \(thus known as *callback hell*\) but it can address any incoming event immediately\. This suits [real\-time control systems](<Four kinds of software#control-real-time-hardware-input>)\.
- [*Half\-Sync/Half\-Async*](<Monolith#inexact-half-synchalf-async-coroutines-or-fibers>) \[[POSA2](<Books referenced#posa2>)\] is what we know better as *coroutines* or *fibers* – there are multiple *Reactor*\-like lightweight threads that block on a *Proactor*\-like engine which translates between synchronous calls from the user code and asynchronous system events\.


In most cases we’ll hear of *Proactor* being called *Reactor* – probably because *Reactor* was historically the first and the simplest of the three patterns, and it is similar in name to *reactive programming* found in *Proactor*\.

### Microkernel

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-Microkernel.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-Microkernel.png" alt="Diagrams of Microkernel according to Pattern-Oriented Software Architecture and of Plugins Architecture" loading="lazy" width=80%/>
</a>
</div>

*Microkernel* is another notable case\. The confusion over it goes all the way back to \[[POSA1](<Books referenced#posa1>)\] which used [operating systems](<Microkernel#operating-system>) as examples of [*Plugin Architecture*](<Plugins>)\. I believe that it was a mismatch:

- An operating system is mainly about sharing the resources of producers among consumers, where both the producers and consumers may be written by external teams\. The *kernel* itself does not feature much logic – its role is to connect the other components together\.
- *Plugins*, on the other hand, extend or modify the business logic of the *core* – which alone is the reason for the system to exist and is in no way “*micro\-*” as it got the bulk of the system’s code\. In many such systems *plugins* are utterly optional – which cannot be said of *OS drivers*\.


Thus, here we have two architectural patterns of arguably similar structure \([*Microkernel/Plugins*](<Plugins>) of \[[SAP](<Books referenced#sap>), [FSA](<Books referenced#fsa>)\] omit 3 of 5 components of the original [*Microkernel*](<Microkernel>) of \[[POSA1](<Books referenced#posa1>), [POSA4](<Books referenced#posa4>)\]\) but very different intent and action known under the same name\.

### Domain Services

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-DomainServices.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-DomainServices.png" alt="Diagrams of domain services according to Domain-Driven Design and Fundamentals of Software Architecture." loading="lazy" width=74%/>
</a>
</div>

I was told that [*Domain Services*](<Services#whole-subdomain-sub-domain-services-macroservices>) of \[[FSA](<Books referenced#fsa>)\] are an incorrect term – because a *domain service* is always limited to the [*domain* layer](<Layers#domain-driven-design-ddd-layers>) of \[[DDD](<Books referenced#ddd>)\] while those of \[[FSA](<Books referenced#fsa>)\] also cover the [*application*](<Layers#application-use-cases-or-integration>) and, maybe, *infrastructure*\.

I believe that both definitions are technically correct, if the difference in the meaning of *domain* is accounted for\. In \[[FSA](<Books referenced#fsa>)\] *domain* is almost synonymous with a *bounded context* of \[[DDD](<Books referenced#ddd>)\], while \[[DDD](<Books referenced#ddd>)\] more often uses that word for the name of its middle layer which contains *business rules*\.

### Service\-Based Architecture

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-ServiceBasedArchitecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-ServiceBasedArchitecture.png" alt="Diagrams of Service-Based Architecture, Microservices, and Service-Oriented Architecture." loading="lazy" width=100%/>
</a>
</div>

\[[DEDS](<Books referenced#deds>)\] calls anything service\-based a *service\-based architecture*\.

\[[FSA](<Books referenced#fsa>)\] differentiates [*Microservices*](<Services#microservices>) and [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>), leaving whatever remains \(large [subdomain\-scale services](<Services#whole-subdomain-sub-domain-services-macroservices>)\) under the name of [*Service\-Based Architecture*](<Services#service-based-architecture-sba-macroservices>)\.

Both definitions are technically correct\. One is wider than the other\.

### Front Controller

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-FrontController.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-FrontController.png" alt="Diagrams of Front Controller according to Patterns of Enterprise Application Architecture and Software Architecture: the Hard Parts." loading="lazy" width=70%/>
</a>
</div>

\[[PEAA](<Books referenced#peaa>) and [POSA4](<Books referenced#posa4>)\] define [*Front Controller*](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/ff648617(v=pandp.10)?redirectedfrom=MSDN) as an [*MVC*](<Hexagonal Architecture#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine>) derivative for backend programming\. In this pattern multiple web pages share a request processing component which turns the incoming requests into commands and forwards them to appropriate page classes\.

The definition from \[[SAHP](<Books referenced#sahp>)\] is much more interesting – it describes an [*Choreographed Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>) with a [*Query Service*](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>) embedded in the first \(client\-facing\) service\. The [*Front Controller*](<Orchestrator#inexact-front-controller>) subscribes to notifications from downstream services to know the status of every request it has passed to the [*pipeline*](<Pipeline>)\.

### Cells

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-Cells.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-Cells.png" alt="Diagrams of WSO2 Cells and Amazon Cells." loading="lazy" width=100%/>
</a>
</div>

The fresh *Cell\-Based Architecture* also has multiple definitions\. 

- WSO2 [wrote](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md) about a [*Cell*](<Hexagonal Architecture#cell-cluster-domain>) as a group of services which is encapsulated from the remaining system by a [*Gateway*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) \(for incoming traffic\) and sometimes *Adapters* \(for outgoing traffic\) and often uses a dedicated [*Middleware*](<Middleware>) – causing each *Cell*, though internally distributed, to be treated by other components as a single service\. This makes designing and managing a large system a bit simpler by introducing a [*hierarchy*](<Hierarchy>)\.
- Amazon [promotes](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/what-is-a-cell-based-architecture.html) its [*Cells*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) as [*Shards*](<Shards>) of the whole system which run in multiple geographic regions\. That grants fault tolerance and improves performance as each client has an instance of the system deployed to a nearby datacenter, but it does not have much impact on organization and complexity of the code\.


This case looks like Amazon’s hijacking and redefining a popular emerging technology, though I may be wrong about that as I did not investigate the history of the term\. 

### Nanoservices

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-Nanoservices.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-Nanoservices.png" alt="Diagrams of Nanoservices as an API layer over a shared database, a pipeline, a Space-Based Architecture, actors, and a Service-Based Architecture." loading="lazy" width=100%/>
</a>
</div>

The *Nanoservices* pattern is another emerging technology and it seems to have never been strictly defined\. Most sources agree that a [*nanoservice*](<Services#single-function-faas-nanoservices>) is a cloud\-based function \([*FaaS*](https://en.wikipedia.org/wiki/Function_as_a_service)\), similar to a *service* with a single API method but, just as with the old good [*services*](<Services>), they differ in the ways they use the novel technology:

- Diego Zanon in *Building Serverless Web Applications* proposes a [single layer of nanoservices](<Services#inexact-nanoservices-api-layer>), each implementing a method of the system’s public API, to be used as a thin backend\.
- [Here](https://increment.com/software-architecture/the-rise-of-nanoservices/) we have nanoservices [built into](<Pipeline#function-as-a-service-faas-nanoservices-pipelined>) a [*Pipeline*](<Pipeline>), similar to [*Choreographed Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>)\. 
- [Another article](https://medium.com/@ido.vapner/unlocking-the-power-of-nano-services-a-new-era-in-microservices-architecture-22647ea36f22) proposes to [\(re\)use them](<Service-Oriented Architecture (SOA)#nanoservices>) in [*SOA*](<Service-Oriented Architecture (SOA)>) style\.


Moreover, there are a couple of sources that call a nanoservice something totally different:

- [There is a concept](https://nanoservices.io/docs/docs/building/introduction/) of nanoservice as a module that can run both as a separate service and as a part of a binary – allowing for a team to choose if they want their system to run as a single process or become distributed\. *Nano\-* is because an in\-process module is more lightweight than a [*microservice*](<Services#microservices>)\. This idea resembles [*Modular Monolith*](<Services#asynchronous-modules-modular-monolith-modulith-embedded-actors>) and [*Actor Frameworks*](<Services#actors>)\.
- And [here](https://dev.to/siy/nanoservices-or-alternative-to-monoliths-and-microservices-12bb) we have something akin to [*Space\-Based Architecture*](<Mesh#space-based-architecture>) but it is also called *Nanoservices* – as the proposed framework makes new components so easy to create that programmers tend to write many smaller *nanoservices* instead of a single [*microservice*](<Services#part-of-a-subdomain-microservices>)\.


In my opinion, the disarray happened because the notion of *making smaller microservices* got hyped but was never adopted widely enough to become an industry standard, therefore everybody follows their own vision about what *smaller* means\.

### Summary

A few names of architectural patterns cause confusion as the meaning of each of them changes from source to source\. This book aims at identifying such issues and building a cohesive understanding of software and system architecture, similar to the *ubiquitous language* of \[[DDD](<Books referenced#ddd>)\]\.

| \<\< [Indirection in commands and queries](<Indirection in commands and queries>) | ^ [Analytics](<Analytics>) ^ | [Architecture and product life cycle](<Architecture and product life cycle>) \>\> |
| --- | --- | --- |