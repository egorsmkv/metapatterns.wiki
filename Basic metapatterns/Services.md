<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Services.png" alt="A diagram for Services, in abstractness-subdomain-sharding coordinates." loading="lazy" width=100%/>
</a>
</div>

*Divide and conquer\.* Gain flexibility through decoupling subdomains\.

<ins>Known as:</ins> Services, Domain Services \[[FSA](<Books referenced#fsa>) and [SAHP](<Books referenced#sahp>), [but not](<Ambiguous patterns#domain-services>) [DDD](<Books referenced#ddd>)\], Modules \[[DDD](<Books referenced#ddd>)\]\.

<ins>Structure:</ins> A component per subdomain\.

<ins>Type:</ins> System topology\.

| *Benefits* | *Drawbacks* |
| --- | --- |
| Supports large codebases | Global use cases are hard to debug |
| Multiple development teams and technologies | Poor latency in global use cases |
| Forces may vary by subdomain | No good way to share state between services |
|  | The domain structure should never change |
|  | Operational complexity |

<ins>References:</ins> \[[FSA](<Books referenced#fsa>)\] has a chapter on *Service\-Based Architecture*; \[[MP](<Books referenced#mp>)\] is dedicated to *Microservices*\.

Splitting a [*Monolith*](<Monolith>) by *subdomain* allows for mostly independent properties, development, and deployment of the resulting components \(distributed *services* or colocated *modules*\)\. However, for the system to benefit from the division, the subdomains must be loosely coupled and, ideally, of comparable size\. In that case the partitioning can reduce complexity of the project’s code by cutting accidental dependencies between the subdomains\. Moreover, if one of the resulting services grows unmanageably large, it can often be further partitioned by sub\-subdomains to form a [*Cell*](#cell-wso2-definition-service-of-services-domain-uber-definition-cluster)\. This flexibility is paid for through the complexity and performance of use cases which involve multiple subdomains\. Another issue to remember is that boundaries between services are [nearly impossible](https://martinfowler.com/bliki/MonolithFirst.html) to move at later project stages as the services grow to vary in technologies and implementation styles, thus separation into services assumes perfect practical knowledge of the domain and relatively stable requirements\.

> [Research](https://www.qsm.com/team-size-can-be-key-successful-software-project) shows that when more than five programmers work on the same subject, their performance degrades\. Therefore, if we want our employees to be efficient, they should be grouped into small teams and each team should be given ownership of a dedicated component\.

### Performance

Interservice communication is relatively slow and resource\-consuming, therefore it should be kept to a minimum\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Services.png" alt="Performance of Services is the best when the request is limited to a single service and the worst when the state of several services needs to be synchronized." loading="lazy" width=100%/>
</a>
</div>

The perfect case is when a single service has enough authority to answer a client’s request or process an event\. That case should not be that rare as a service covers a whole subdomain while subdomains are expected to be loosely coupled \(by definition\)\.

Worse is when an event starts a chain reaction throughout the system, likely looping back a response to the original service or changing the target state of another controlled subsystem\.

In the slowest scenario a service needs to synchronize its state with multiple other services, usually via *locks* and *distributed transactions*\.

Multiple [instances](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) of an individual service may be deployed to improve throughput of the system\. However, such a case will likely need a [*Middleware*](<Middleware>) or [*Load Balancer*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) to distribute interservice requests among the instances and a [*Shared Repository*](<Shared Repository>) to store and synchronize any non\-shardable \(accessed by several instances\) state\.

### Dependencies

When we see a service to *request* help from other services and then receive the results \(in a *confirmation* message\), that service [*orchestrates*](<Orchestration>) the services it uses\. Services often orchestrate each other because the subdomain a service is dedicated to is not independent of other subdomains\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-1.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-1.png" alt="With request/confirm a service depends on whatever it uses." loading="lazy" width=100%/>
</a>
</div>

Another way for services to communicate is [*choreography*](<Choreography>) – when a service sends a *command* or publishes a *notification* and does not expect any response\. This is characteristic of [*Pipelines*](<Pipeline>) which are covered in the next chapter\. Right now we should note that orchestration and choreography may be intermixed, in which case a service depends on all the services it uses or subscribes to\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-2.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-2.png" alt="With pub/sub a service depends on its notification sources." loading="lazy" width=100%/>
</a>
</div>

If the system relies on notifications \(services publish *domain events*\), it is possible to avoid interservice *queries* \(pairs of a *read* request and confirmation with the data retrieved\) by aggregating data from notifications in a [*CQRS* \(or *materialized*\) *View*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>), which can reside [in memory](https://martinfowler.com/bliki/MemoryImage.html) or in a database\. Views can be planted inside every service that needs data owned by other services or can be gathered into a dedicated [*Query Service*](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>)\. Though the main goal of *CQRS Views* is to resolve distributed joins from databases of multiple services, they also help [remove dependencies](<Indirection in commands and queries#query-olap-systems>) in the code of services and optimize out interservice queries, simplifying APIs and improving performance\. Further examples will be discussed in the chapter on [*Polyglot Persistence*](<Polyglot Persistence>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-3.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-3.png" alt="A CQRS view breaks dependencies between services." loading="lazy" width=100%/>
</a>
</div>

In general, a large service should wrap its dependencies with an [*Anticorruption Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), following the ideas of [*Hexagonal Architecture*](<Hexagonal Architecture>)\. The layer consists of [*Adapters*](https://refactoring.guru/design-patterns/adapter) \[[GoF](<Books referenced#gof>)\] between the internal domain model of the service and the APIs of the components it uses\. The *Adapters* isolate the business logic from the external environment, granting that no change in the interface of an external service or library may ever take much work to support on the side of the team that writes our business logic as all the ensuing updates are limited to a small adapter\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-4.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-4.png" alt="Adapters isolate a service from its dependencies." loading="lazy" width=100%/>
</a>
</div>

### Applicability

*Services* are <ins>good</ins> for:

- *Large projects\.* With multiple services developed independently, a project may grow well above 1 000 000 lines of code and still be comfortable to work on as every team needs to know only the medium\-sized component it owns\.
- *Specialized teams\.* Each service would often be written and supported by a dedicated team that invests its time in learning its subdomain\. This way no one needs to have a detailed knowledge of the full set of requirements, which is next to impossible in large domains\.
- *Varied forces*\. In system and embedded programming, components of wildly varying behaviors need to be managed\. Each of them is controlled by a dedicated service \(called *driver*\) which adapts to the specifics of the managed subsystem\.
- *Flexible scaling\.* Some services may be under more load than others\. It makes sense to deploy multiple instances of heavily loaded services\.


*Services* <ins>should be avoided</ins> in:

- *Cohesive domains\.* If everything strongly depends on everything, any attempt to cut the knot with interfaces is going to [make things worse](<Modules and complexity#coupling-and-cohesion>) unless the project is already dying because of its huge codebase, in which case you have nothing to lose\.
- *Unfamiliar domains*\. If you don’t understand the intricacies of the system you are going to build, you may [misalign the interfaces](https://martinfowler.com/bliki/MonolithFirst.html) and, by the time that the mistakes come to light, the architecture will be too hard to change \[[LDDD](<Books referenced#lddd>)\]\. The coupled *Services* you get may actually be worse than a [*Monolith*](<Monolith>)\.
- *Quick start*\. It takes effort to design good interfaces and contracts for *Services* and managing multiple deployment units is not free of trouble\. Debugging will be an issue\.
- *Low latency*\. If the system as a whole needs to react to events in real time, complex services should be avoided\. Nevertheless, an individual service can provide low latency for local use cases \(when a single service has enough authority to react to the incoming event\), wherefore [simple non\-blocking actors](#asynchronous-modules-modular-monolith-modulith-embedded-actors) are widely used in [control software](<Four kinds of software#control-real-time-hardware-input>)\.


### Relations

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Services.png" alt="Splitting an Orchestrator into Backends for Frontends." loading="lazy" width=100%/>
</a>
</div>

- Division by subdomain can be applied to [*Layers*](<Layers>) to form [*Sandwich*](<Sandwich>) \(partial subdivision\) or [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>) \(layers of services\); to [*Proxy*](<Proxy>), [*Orchestrator*](<Orchestrator>), or [*API Gateway*](<Orchestrator#api-gateway>) to make [*Backends for Frontends*](<Backends for Frontends (BFF)>); to a [\(shared\) database](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) resulting in [*Polyglot Persistence*](<Polyglot Persistence>)\.
- Services can be extended with a [*Proxy*](<Proxy>), [*Orchestrator*](<Orchestrator>), [*Middleware*](<Middleware>), or [*Shared Repository*](<Shared Repository>)\.
- Each service can be implemented by [*Layers*](<Layers>) \(making a [*layered service*](<Layered Services>)\), [*Hexagonal Architecture*](<Hexagonal Architecture>), or a [*Cell*](<Hexagonal Architecture#cell-cluster-domain>)\.


## Variants by isolation

Division by subdomain is so commonplace and varied that no universal terminology emerged over the years\. Below is my summary, in no way complete, of several ways such systems vary\. Each section lists the well\-known architectures it applies to\.

First and foremost, there are multiple grades between a cohesive [*Monolith*](<Monolith>) and distributed *Services*\. You should choose incrementally when to stop because the benefits of these next stages \(color\-coded below\) may not outweigh their drawbacks for your project\.

> I review here only the most common options while a few more esoteric architectures are found in [Volodymyr Pavlyshyn’s overview](https://volodymyrpavlyshyn.medium.com/monoliths-microlith-moduliths-self-contained-systems-a-system-of-systems-nano-services-cf3e9e1869c0)\. 

### Synchronous modules: Modular Monolith \(Modulith\)

The first stage to take when designing a large project is the division of the codebase into loosely coupled modules that match subdomains \(*bounded contexts* \[[DDD](<Books referenced#ddd>)\]\)\. If successful, that parallelizes development to a team per module while the entire application still runs in a single process, thus it stays easy to debug, the modules can share data, and any crash kills the whole system \(you don’t need to take care of partial failures\)\. You pay by establishing boundaries which will not be easy to move in the future\.

| *Benefits* | *Drawbacks* |
| --- | --- |
| Multi\-team development | Subdomain boundaries are settled |

### Asynchronous modules: Modular Monolith \(Modulith\), Embedded [Actors](#actors)

The next stage is separating the modules’ execution threads and data\. Each module becomes a kind of [*actor*](https://en.wikipedia.org/wiki/Actor_model) that communicates with other components through messaging\. Now your modules don’t block each other’s execution and you can [replay events](http://ithare.com/chapter-vc-modular-architecture-client-side-on-debugging-distributed-systems-deterministic-logic-and-finite-state-machines/) at the cost of nightmarish debugging and no clean way to share data between or synchronize the state of the components\.

| *Benefits* | *Drawbacks* |
| --- | --- |
| Multi\-team development | Subdomain boundaries are settled |
| Event replay | No good way to share data or synchronize state |
| Some independence of module qualities | Hard to debug |

### Multiple processes

There is also the option of running system components as separate binaries which lets them vary in technologies, allows for granular updates, and addresses stability \(a web browser does not stop when one of its tabs crashes\)\. But it adds a whole dimension of error recovery and partially executed scenarios\. Moreover, divergency of technologies makes moving pieces of code between the services impossible\.

| *Benefits* | *Drawbacks* |
| --- | --- |
| Multi\-team development | Subdomain boundaries are frozen |
| Event replay | No good way to share data or synchronize state |
| Independence of component qualities and technologies | Hard to debug |
| Single\-component updates | Needs error recovery routines |
| Software fault isolation | Data inconsistencies after partial crashes |
| Limited granular scalability |  |

### Distributed runtime: Backend [Actors](#actors)

Modern distributed [runtimes](https://en.wikipedia.org/wiki/Runtime_system) create a virtual namespace that may be deployed on a single machine or over a network\. They may redistribute running components over servers in a way to minimize network communication and may offer distributed debugging\. With [*Actors*](https://en.wikipedia.org/wiki/Actor_model), if one of them crashes, that generates a message to another actor which may decide on how to handle the error\. The convenience of using a runtime has the dark side of vendor lock\-in\.

| *Benefits* | *Drawbacks* |
| --- | --- |
| Multi\-team development | Subdomain boundaries are frozen |
| Event replay | No good way to share data or synchronize state |
| Independence of component qualities ~and technologies~ | Hard to debug |
| Single\-component updates | Needs error recovery routines |
| Full fault isolation | ~Data inconsistencies after partial crashes~ |
| Full dynamic granular scalability | Vendor lock\-in |
|  | Moderate communication overhead |
|  | Moderate performance overhead caused by the framework |

### Distributed services: Service\-Based Architecture, Space\-Based Architecture, Microservices

Fully autonomous services run on dedicated servers or virtual machines\. This way you employ resources of multiple servers, but the communication between them is both unstable \(requests may be lost, reordered or duplicated\) and slow and debugging tends to be very hard\. [*Mesh*](<Mesh>)\-based \([*Microservices*](<Mesh#service-mesh>) and [*Space\-Based*](<Mesh#space-based-architecture>)\) architectures provide dynamic scaling under load\.

| *Benefits* | *Drawbacks* |
| --- | --- |
| Multi\-team development | Subdomain boundaries are frozen |
| Event replay | No ~good~ way to share data or synchronize state |
| Independence of component qualities and technologies | Very hard to debug |
| Single\-component updates | Needs error recovery routines |
| Full fault isolation | Data inconsistencies after partial crashes |
| Full \(dynamic for *Mesh*\) granular scalability | High communication overhead |

## Variants by communication

Services also differ in the way they communicate which influences some of their properties:

### Direct method calls

When components run inside the same process and share execution threads, one component can call another\. That is blazingly fast and efficient, but you should take care to protect the module’s state from simultaneous access by multiple threads \(and yes, [*deadlocks*](https://en.wikipedia.org/wiki/Deadlock_(computer_science)) do happen in practice\)\. Moreover, it is hard to know what the module you call is going to call in its turn, while you are waiting on it – thus no matter how much you optimize your code, its performance depends on that of other components, often in subtle ways\.

### RPCs and commands \(request/confirm pairs\)

If a service [calls into another service](https://en.wikipedia.org/wiki/Remote_procedure_call) or requests it to act and return results \(this is how method calls are implemented in distributed systems\) it has to store the state of the scenario it is executing for the duration of the call \(until the confirmation message is received\)\. That uses resources: the stored state is kept in RAM and the interruption and resumption of the execution wastes CPU cycles on context switch and on the resulting cache misses\. Blocked threads are especially heavy while coroutines or fibers are more lightweight but are still not free\.

Another trouble with distributed systems comes from error recovery: if your component did not receive a timely response, you don’t know if your request was \(or is being, or will be\) executed by its target – and you need to be really careful about possible data corruption if you retry it and it is executed twice \[[MP](<Books referenced#mp>)\]\.

> If a request is duplicated \(as a slow network, overloaded service, or lost confirmation may cause a retry\), it is important to make sure that the second \(or parallel\) execution of the request does not change the system’s data\. This is achieved either by using [*idempotent*](https://en.wikipedia.org/wiki/Idempotence#Computer_science_examples) logic \(which is based on assignment instead of increasing or decreasing values in place\), or by writing the id of the last processed message to the database \(and checking that the incoming message’s id is greater than the one found in the database\) \[[MP](<Books referenced#mp>)\]\.

On the bright side, [*orchestration*](<Orchestration>) is human\- and debugger\-friendly as it keeps consecutive actions close together in the code\. Therefore, synchronous interaction is the default mode of communication in many projects\.

### Notifications \(pub/sub\) and shared data

A service may do something, publish a notification or write results to a shared datastore for other services to process, and forget about the task as it has completed its role\. [*Choreography*](<Choreography>) is resource\-efficient, but you need to find and read multiple pieces of code which are spread out over several services to understand or debug the whole use case\.

### \(inexact\) No communication

Finally, some kinds of services, namely [*device drivers*](#inexact-device-drivers-pedestal) and [*Nanoservices*](#inexact-nanoservices-api-layer), never communicate with each other\. Strictly speaking, such services don’t make a system – instead, they are isolated *Monoliths* which are managed by a higher\-level component \(OS kernel for drivers, client or a [*Gateway*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) for *Nanoservices*\)\.

Nevertheless, it is a fun fact that if the services don’t intercommunicate, the main drawbacks of the *Services* architecture disappear:

- There is no slow and error\-prone interservice communication \(they never communicate\!\)\.
- It’s not hard to debug multi\-service use cases \(there are no such scenarios\!\)\.
- The services don’t corrupt data on crash \(there are no distributed transactions\)\.


## Variants by size

Last but not least, the simplest classification of subdomain\-separated components is by their size:

### Whole subdomain: [\(Sub\-\)Domain Services, Macroservices](<Sandwich#service-based-architecture>)

Each *Domain Service* \[[FSA](<Books referenced#fsa>)\] \(*Macroservice*\) of [*Service\-Based Architecture*](#service-based-architecture-sba-macroservices) implements a whole subdomain\. It is the product of the full\-time work of a dedicated team\. A project is unlikely to have more than 10 of such services \(in part because the number of top\-level subdomains in any domain is usually limited\)\.

### Part of a subdomain: [Microservices](#microservices)

*Microservices* enthusiasts estimate the best size of a component of their architecture to be below a month of development by a single team\. That allows for a complete rewrite instead of refactoring in case the requirements change\. When a team completes one microservice it can start working on another, probably related, one while still maintaining its previous work\. A project is likely to contain from tens to few hundreds of microservices\.

### Class\-like: [Actors](#actors)

An [*actor*](https://volodymyrpavlyshyn.medium.com/actors-actor-systems-as-massively-distributed-scalability-architecture-5e40f5ea9e86) is an object with a message\-based interface\. They are used correspondingly\. Though the size of an actor may vary, as does the size of an OOP class, it is still very likely to be written by a single programmer\.

### Single function: FaaS, Nanoservices

A [*nanoservice*](https://medium.com/@ido.vapner/unlocking-the-power-of-nano-services-a-new-era-in-microservices-architecture-22647ea36f22) is a single function \([FaaS](https://en.wikipedia.org/wiki/Function_as_a_service) \[[DDS](<Books referenced#dds>)\]\) usually deployed to a *serverless* provider\. Nanoservices are used as API method handlers or as building blocks for [*Pipelines*](<Pipeline>)\. 

## Variants by internal structure

A service is not necessarily monolithic inside\. Because a service is encapsulated from its users by its interface, it can have any kind of internal structure\. The most common cases, which can be intermixed together, are:

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Subtypes%20of%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Subtypes%20of%20Services.png" alt="A monolithic service, layered service, hexagonal services, scaled service, and a Cell interconnected into a single system." loading="lazy" width=100%/>
</a>
</div>

### [Monolithic](<Monolith>) service

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Monolithic.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Monolithic.png" alt="A diagram of a monolithic component." loading="lazy" width=27%/>
</a>
</div>

A *monolithic service* is a service with no definite internal structure, probably small enough to allow for complete rewrite instead of refactoring – the ideal of proponents of [*Microservices*](#microservices)\. It is simple & stupid to implement but relies on external sources of persistent data\. For example, *device drivers* and [*Actors*](#actors) usually get their \(persisted\) configuration during initialization\. A monolithic backend service may receive all the data it needs in incoming requests, via a query to another service, or by reading it from a [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>)\.

### [Hexagonal](<Hexagonal Architecture>) service

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Hexagonal.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Hexagonal.png" alt="A core connected to: a protocol adapter, a Database Abstraction Layer with a database behind it, and an adapter with a library behind it." loading="lazy" width=100%/>
</a>
</div>

A *hexagonal service* has its external dependencies isolated behind vendor\-agnostic interfaces\.

This is a real\-world application of [*Hexagonal Architecture*](<Hexagonal Architecture>) which both ensures that the business logic does not depend on specific technologies and protects from vendor lock\-in\. It is highly recommended for long\-lived projects\.

### [Scaled](<Shards>) service

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Scaled.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Scaled.png" alt="Stateless instances between a load balancer and a database; stateful shards behind a sharding proxy." loading="lazy" width=100%/>
</a>
</div>

With *scaled services* there are multiple [*instances*](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) of a service\. In most cases they [*share a database*](<Shared Repository>) \(though sometimes the database may be [*sharded*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) or [*replicated*](<Shards#persistent-copy-replica>) together with the service that uses it\) and get their requests through a [*Load Balancer* or *Sharding Proxy*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>)\.

### [Layered](<Layers>) service

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Layered.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Layered.png" alt="The integration, core and database layers." loading="lazy" width=84%/>
</a>
</div>

A *layered service* is [divided into *layers*](<Layered Services#orchestrated-three-layered-services>)\. This approach is very common both with backend *\(micro\-\)services*, where at least the database is separated from the business logic, and with *device drivers* in system programming, where hardware\-specific low\-level interrupt handlers and register access are separated from the main logic and high\-level OS interface\.

Layering provides all of the benefits from the [*Layers*](<Layers>) pattern, including support for [conflicting forces](<Forces, asynchronicity, and distribution>), which may manifest, for example, as the ability to deploy the database to a dedicated server in backend or as a very low latency in the hardware\-facing layer of a device driver\.

Another benefit comes from the existence of the upper integration layer which may [orchestrate interactions with other services](<Orchestration#mutual-orchestration>), isolating the lower layers from external dependencies\.

### [Cell](<Hexagonal Architecture#cell-cluster-domain>) \(WSO2 definition\) \(service of services\), Domain \(Uber definition\), Cluster

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Cell.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Cell.png" alt="Three subservices behind a Cell gateway. Two of them share a database." loading="lazy" width=100%/>
</a>
</div>

When a service is split into a set of subservices, it makes [a kind of *Hexagonal Architecture*](<Hexagonal Architecture#cell-cluster-domain>) called [*Cell*](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md) \(WSO2 name\), [*Domain*](https://www.uber.com/blog/microservice-architecture/) \(Uber name\), or *Cluster* \[[DEDS](<Books referenced#deds>)\]\. All the incoming communication passes through a [*Cell Gateway*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) which encapsulates the *Cell* from its environment\. Outgoing communication may involve the *Cell Gateway* or dedicated [*Adapters*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) \(*Anticorruption Layer* \[[DDD](<Books referenced#ddd>)\]\) A *Cell* may deploy its own [*Middleware*](<Middleware>) and/or [*share a database*](<Shared Repository>) among its components\. 

[*Cell\-Based Architecture*](<Hierarchy#in-depth-hierarchy-cell-based-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services>) \([according to WSO2](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md), as opposed to [Amazon's alias](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/what-is-a-cell-based-architecture.html) for [*Shards*](<Shards>)\) appears when there is a need to recursively split a service, either because it grew too large or because it makes sense to use several incompatible technologies for its parts\. It may also be applied to group services if there are too many of them in the system\.

[*Domain\-Oriented Microservice Architecture*](<Service-Oriented Architecture (SOA)#domain-oriented-microservice-architecture-doma>) \(DOMA\) is a [*SOA*](<Service-Oriented Architecture (SOA)>)\-style layered system of *Cells*\.

## Examples

*Services* are pervasive among advanced architectures which either build around a layer of services that contains the bulk of the business logic \([*Proxy*](<Proxy>), [*Orchestrator*](<Orchestrator>), [*Middleware*](<Middleware>) and [*Shared Repository*](<Shared Repository>)\) or use small services as an extension of the main monolithic component \([*PlugIns*](<Plugins>) and [*Hexagonal Architecture*](<Hexagonal Architecture>)\)\. [*Polyglot Persistence*](<Polyglot Persistence>), [*Backends for Frontends*](<Backends for Frontends (BFF)>) and [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>) go all out partitioning the system into interconnected layers of services\. [*Hierarchy*](<Hierarchy>) and [*Mesh*](<Mesh>) require the services to implement or use a polymorphic interface to simplify the components that manage them\.

Examples of *Services* include:

- [*Service\-Based Architecture*](#service-based-architecture-sba-macroservices) with subdomain\-sized services which may share a database\.
- Highly scalable, and usually smaller, [*Microservices*](#microservices)\.
- [*Actors*](#actors) that are like classes with asynchronous interfaces\.
- [*Nanoservices*](#inexact-nanoservices-api-layer) – stand\-alone functions deployed to a cloud\.
- [*Device Drivers*](#inexact-device-drivers-pedestal) that interface hardware components inside an operating system\.


### [Service\-Based Architecture](<Sandwich#service-based-architecture>) \(SBA\), [Macroservices](#whole-subdomain-sub-domain-services-macroservices)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service-Based%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service-Based%20Architecture.png" alt="Three interconnected services, two of which share a database." loading="lazy" width=100%/>
</a>
</div>

This is the simplest use of *Services* where each subdomain gets a dedicated component\. A *Service\-Based Architecture* \(*SBA*\) \[[FSA](<Books referenced#fsa>)\] or *Macroservices* tends to consist of a few coarse\-grained services, some of which may [*share a database*](<Shared Repository>) and thus have little direct communication\. An [*API Gateway*](<Orchestrator#api-gateway>) is often present as well, making the *SBA* a kind of [*Sandwich*](<Sandwich>)\.

### Microservices

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Microservices.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Microservices.png" alt="Multiple instances of several services connected to their sidecars which are connected to a shared mesh engine. Instances of each service access its single database." loading="lazy" width=100%/>
</a>
</div>

*Microservices* \[[MP](<Books referenced#mp>), [FSA](<Books referenced#fsa>)\] are usually smaller than components of *Service\-Based Architecture* and feature multiple services per subdomain with strict decoupling: no [*Shared Database*](<Shared Repository>), independent \(and often dynamic\) scaling and deployment\. Even [*orchestration*](<Orchestration>) and distributed transactions \([*Sagas*](<Orchestrator#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator>)\) are considered to be a smell of bad design\.

*Microservices* fit loosely coupled domains with parts which [vary drastically](https://medium.com/swlh/stop-this-microservices-madness-8e4e0695805b) in both forces and technologies\. Any attempt to use them for an unfamiliar domain is [calling for trouble](https://martinfowler.com/bliki/MonolithFirst.html)\. Some authors insist that the “micro\-” means that a microservice should not be larger in scope than a couple of weeks of work for a programming team\. That allows rewriting one from scratch instead of refactoring\. Others assert that too high a granularity makes everything [overcomplicated](https://dwmkerr.com/the-death-of-microservice-madness-in-2018/)\. Such a diversity of opinions may mean that the applicability and the very definition of *Microservices* varies from domain to domain\.

This architecture usually relies on a [*Service Mesh*](<Middleware#service-mesh>) for [*Middleware*](<Middleware>) where common functionality, like logging, is implemented in co\-located [*Sidecars*](<Proxy#on-the-system-side-sidecar>)\. A layer of [*Orchestrators*](<Orchestrator>) \(called *Integration Microservices*\) [may be present](https://github.com/wso2/reference-architecture/blob/master/api-driven-microservice-architecture.md), resulting in [*Cell\-Based Architecture*](<Hierarchy#in-depth-hierarchy-cell-based-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services>) or [*Backends for Frontends*](<Backends for Frontends (BFF)>)\.

*Dynamically scaled* [*Pools*](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) of service instances are common thanks to the elasticity of hosting in a cloud\. Extreme elasticity requires [*Space\-Based Architecture*](<Mesh#space-based-architecture>), which puts a [distributed in\-memory database](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>) node in each *Sidecar*\.

> Some authors [distinguish](https://medium.com/@ali.gelenler/architectural-styles-vs-architectural-patterns-7fab51713470) between *architectural patterns* and *architecture styles* \(*architectures*\) \[[FSA](<Books referenced#fsa>), [MP](<Books referenced#mp>)\]\. The difference is similar to that between libraries and frameworks: you use a library or pattern \(e\.g\. division of a component into [*Layers*](<Layers>) or [*Services*](#)\) when you think that it will help your needs, but you build your entire system according to the rules of a framework or style \(such as *Microservices* or [*Enterprise SOA*](<Service-Oriented Architecture (SOA)#enterprise-soa>)\)\. This book does not accent that difference – instead, it boils down styles to combinations of patterns\.

### [Actors](<Mesh#actors>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Actors.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Actors.png" alt="Actors running over an actor framework." loading="lazy" width=100%/>
</a>
</div>

An [*actor*](https://volodymyrpavlyshyn.medium.com/actors-actor-systems-as-massively-distributed-scalability-architecture-5e40f5ea9e86) is an entity with private data and a public message queue\. They are like objects with the difference that actors communicate only by sending each other asynchronous messages\. The fact that a single execution thread may serve thousands of actors makes actor systems an extremely lightweight approach to asynchronous programming\. As an actor is usually single\-threaded, there is no place for *mutexes* and *deadlocks* in the code and it is possible to [replay events](https://martinfowler.com/eaaDev/EventSourcing.html)\. Non\-blocking [*Proactors*](<Monolith#proactor-one-thread-many-tasks>) are often used in [real\-time systems](<Four kinds of software#control-real-time-hardware-input>)\.

*Actors* have long been used in telephony \(which is the domain where real\-time communication meets complex logic and low resources\) and with the invention of distributed runtime environments \(e\.g\. Erlang/OTP or Akka\) they found their place in messengers and banking which need to interconnect millions of users while providing personalized experience and history for everyone\. Every user gets an actor that represents them in the system by communicating both with other actors \(forming a kind of [*Mesh*](<Mesh>)\) and with the user’s client application\(s\)\.

If we apply a bit of generalization, we can deduce that any server or backend service is an actor because its data cannot be accessed from outside and asynchronous IP packets are its only means of communication\. Services of [*Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>) closely match this definition\.

> A [*deadlock*](https://en.wikipedia.org/wiki/Deadlock_(computer_science)) happens when several threads in a system wait for each other to release unique resources they have each taken\. As no thread involved in the *deadlock* can continue its operation, the system cannot complete its task\. A single\-threaded actor cannot *deadlock* because it does not contain multiple threads in the first place\.

### \(inexact\) [Nanoservices](<Pipeline#function-as-a-service-faas-nanoservices-pipelined>) \(API layer\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Nanoservices%20-%20API%20Layer.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Nanoservices%20-%20API%20Layer.png" alt="Nanoservices dedicated to Get and Post methods between a client and a shared database." loading="lazy" width=82%/>
</a>
</div>

Though *Nanoservices* are defined by their size \(a single function\), not system topology, I want to mention a specific application from Diego Zanon’s book *Building Serverless Web Applications*\. That example is interesting because it comprises a single layer of isolated functions \(each providing a single API method\) which may share functionality by including code from a common repository\. As nanoservices of this kind never interact directly \([they rely](<Shared data>) on a [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) instead\) the common drawbacks of *Services* \(poor debugging and high latency\) don’t apply to them\.

### \(inexact\) [Device Drivers](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), [Pedestal](<Hexagonal Architecture#pedestal>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Drivers.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Drivers.png" alt="Applications call a System Call Interface which dispatches their requests to device drivers." loading="lazy" width=100%/>
</a>
</div>

An operating system must run efficiently with an unpredictable combination of hardware components, any of which can come from different manufacturers\. It is impossible to know all the combinations beforehand\. Thus it builds a [*Pedestal*](https://alistair.cockburn.us/hexagonal-architecture) by employing one service \(called [*driver*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>)\) per hardware device\. A driver *adapts* a manufacturer\- and model\-specific hardware interface to the generic interface of the OS *kernel*, allowing for the kernel to operate the hardware it controls without the detailed knowledge of the model\. Internally, a driver is usually [*layered*](<Layers#embedded-systems>):

- The lowest layer, called the [*Hardware Abstraction Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) \(*HAL*\), provides a model\-independent interface for a whole family of devices from a manufacturer\. 
- The next layer of a driver is likely to contain manufacturer\-specific algorithms for efficient use of the hardware\.
- The third layer, if present, is probably busy with high\-level tasks which are common for all devices of the given type and may be implemented by the kernel programmers\.


The whole system of kernel, drivers, and user applications comprises the [*Microkernel*](<Microkernel>) architecture which bridges resource consumers and resource providers\. As the drivers don’t need to coordinate themselves \(this is done by the kernel\), they don’t really make a system of *Services* and thus don’t have the corresponding drawbacks\.

## Evolutions

*Services* are subject to a wide array of evolutions, just like the other basic metapatterns\. These are summarized below and detailed in [Appendix E](<Evolutions of architectures>)\.

### [Evolutions that restructure services](<Evolutions of Services that restructure services>)

*Services* work well when each service matches a subdomain and is developed by a single team\. If those premises change, you’ll need to restructure the services:

- A new feature request may emerge outside of any of the existing subdomains, creating a new service, or a service may grow too large to be developed by a single team, calling for division\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Split.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Split.png" alt="A service is split in half." loading="lazy" width=100%/>
</a>
</div>

- Two services may become so strongly coupled that they fare better if merged together, or the entire system may need to be glued back into a [*Monolith*](<Monolith>) if the domain knowledge changes or if interservice communication strongly degrades performance\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Merge.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Merge.png" alt="Two services are merged." loading="lazy" width=100%/>
</a>
</div>

- Alternatively, coupled services may be clustered into co\-deployed [*Cells*](<Hexagonal Architecture#cell-cluster-domain>) to reduce operational complexity\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Cluster.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Cluster.png" alt="Services are grouped into Cells, reducing their interdependencies." loading="lazy" width=100%/>
</a>
</div>

### [Evolutions that add layers](<Evolutions of Services that add layers>)

The most common modifications of a system of *Services* involve supplementary system\-wide layers which compensate for the inability of the services to [share](<Sharing functionality or data among services>) anything among themselves:

- A [*Middleware*](<Middleware>) tracks all the deployed service instances\. It mediates the communication between them and may manage their scaling and failure recovery\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20add%20Middleware.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20add%20Middleware.png" alt="The communication aspect of services can be covered by a dedicated middleware." loading="lazy" width=100%/>
</a>
</div>

- [*Sidecars*](<Proxy#on-the-system-side-sidecar>) of a [*Service Mesh*](<Middleware#service-mesh>) make a virtual layer of shared libraries for the [*Microservices*](#microservices) it hosts\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Multifunctional%20-%20Service%20Mesh.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Multifunctional%20-%20Service%20Mesh.png" alt="Scaled services reside on a shared layer of sidecars which is placed on top of a shared mesh engine. All instances of each service access the service's database." loading="lazy" width=100%/>
</a>
</div>

- A [*Shared Database*](<Shared Repository>) simplifies the initial phases of development and interservice communication and enables the use of *Services* in [data\-centric domains](<Shared data>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20to%20Shared%20Database.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20to%20Shared%20Database.png" alt="The data of individual services is merged into a shared repository." loading="lazy" width=100%/>
</a>
</div>

- [*Proxies*](<Proxy>) stand between the system and its clients and take care of shared aspects that otherwise would need to be implemented by every service\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20add%20Proxy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20add%20Proxy.png" alt="Generic aspects of services move to a shared proxy." loading="lazy" width=100%/>
</a>
</div>

- An [*Orchestrator*](<Orchestrator>) is the single place where the high\-level logic of all use cases resides\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20use%20Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20use%20Orchestrator.png" alt="The application logic is extracted from individual services into a shared orchestrator." loading="lazy" width=100%/>
</a>
</div>

- Transforming *Services* into a [*Sandwich*](<Sandwich>) greatly simplifies their integration\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20to%20Sandwich.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20to%20Sandwich.png" alt="The application and data parts of services are separated from the domain logic and merged into system-wide layers, resulting in a Sandwich." loading="lazy" width=100%/>
</a>
</div>

### Evolutions of individual services

Each service starts as either a [*Monolith*](<Monolith>) or as [*Layers*](<Layers>) and may undergo the corresponding evolutions:

- [*Layers*](<Layers>) help to reuse third\-party components \(e\.g\. a database\), organize the code, support conflicting forces and the upper layer of the service may [orchestrate other services](<Orchestration#mutual-orchestration>)\.
- [*Sandwich*](<Sandwich>) or [*Cell*](<Hexagonal Architecture#cell-cluster-domain>) subdivide the code into smaller components and allow for the deployment of  multiple teams\.
- A service may use a [*Load Balancer*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) or a load balancing [*Middleware*](<Middleware>) to scale\. Its [*instances*](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) usually rely on a [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) for persistence\.
- [*Polyglot Persistence*](<Polyglot Persistence>) or [*CQRS*](<Layered Services#command-query-responsibility-segregation-cqrs>) may be used inside a service to improve the performance of its data layer\.
- [*CQRS Views*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) or a [*Query Service*](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>) help reconstruct the state of other services from *event sourcing*\.
- [*Hexagonal Architecture*](<Hexagonal Architecture>) isolates the business logic of the service from external dependencies\.
- In rare cases [*Plugins*](<Plugins>) or [*Scripts*](<Microkernel#interpreter-script-domain-specific-language-dsl>) help to vary the behavior of a service\.


## Summary

*Services* deal with large projects by dividing them into subdomain\-aligned components of smaller sizes which can be handled by dedicated teams\. These may vary in technologies and quality attributes\. However, services have a hard time cooperating in anything, from sharing data to debugging, and come with an innate performance penalty\. There are a few options halfway between [*Monolith*](<Monolith>) and *Distributed Services* that have milder benefits and drawbacks\.

| \<\< [Layers](<Layers>) | ^ [Basic metapatterns](<Basic metapatterns>) ^ | [Pipeline](<Pipeline>) \>\> |
| --- | --- | --- |