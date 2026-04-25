<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Orchestrator.png" alt="A diagram for Services with an orchestrator, in abstractness-subdomain-sharding coordinates." loading="lazy" width=100%/>
</a>
</div>

*One ring to rule them all\.* Make a service to integrate other services\.

<ins>Known as:</ins> Orchestrator \[[MP](<Books referenced#mp>), [FSA](<Books referenced#fsa>)\], Orchestrated Services, Service Layer \[[PEAA](<Books referenced#peaa>)\], [Application Layer](<Layers#application-use-cases-or-integration>) \[[DDD](<Books referenced#ddd>)\], Wrapper Facade \[[POSA4](<Books referenced#posa4>)\], Multi\-Worker \[[DDS](<Books referenced#dds>)\], Control, Workflow Owner \[[FSA](<Books referenced#fsa>)\] of [Microservices](<Services#microservices>), and Processing Grid \[[FSA](<Books referenced#fsa>)\] of [Space\-Based Architecture](<Sandwich#space-based-architecture>)\.

<ins>Structure:</ins> A layer of high\-level business logic built on top of lower\-level services\.

<ins>Type:</ins> Extension component\.

| *Benefits* | *Drawbacks* |
| --- | --- |
| Separates integration concerns from the services – decouples the services’ APIs | May increase latency for global use cases |
| Global use cases can be changed and deployed independently from the services | Qualities of the services become coupled to an extent |
| Decouples the services from the system’s clients | API design is an extra step before implementation |

<ins>References:</ins> \[[FSA](<Books referenced#fsa>)\] discusses orchestration in its chapters on *Event\-Driven Architecture*, *Service\-Oriented Architecture*, and *Microservices*\. \[[MP](<Books referenced#mp>)\] describes orchestration\-based *Sagas* and its Order Service acts as an *Application Service* without explicitly naming the pattern\. \[[POSA4](<Books referenced#posa4>)\] defines several variants of *Facade*\.

An *Orchestrator*, named after the person that assigns musical parts in an orchestra, takes care of global use cases \(those involving multiple services\) thus allowing each service to specialize in its own subdomain and, ideally, forget about the existence of all the other services\. This way the entire system’s high\-level logic \(which is subject to frequent changes\) is kept \(and deployed\) together, isolated from usually more complex subdomain\-specific services\. Dedicating a [layer](<Layers>) to global scenarios makes them relatively easy to implement and debug, while the corresponding development team that communicates with clients shelters other narrow\-focused teams from disruptions\. The cost of employing an *Orchestrator* is both degraded performance when compared to basic [*Services*](<Services>) that rely on [*choreography*](<Choreography>) \[[FSA](<Books referenced#fsa>), [MP](<Books referenced#mp>)\] and some coupling of the properties of the orchestrated services as the *Orchestrator* usually treats every service in the same way\.

An *Orchestrator* fulfills two closely related roles:

- As a [*Mediator*](https://refactoring.guru/design-patterns/mediator) \[[GoF](<Books referenced#gof>), [SAHP](<Books referenced#sahp>)\] it keeps the states of the underlying components \(services\) consistent by propagating changes that originate in one component to the rest of the system\. This role is prominent in [*control* software](<Four kinds of software#control-real-time-hardware-input>), pervading automotive, aerospace, and IoT industries\. The *Mediator* role also emerges as [*Saga*](#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator)\.
- As a [*Facade*](https://refactoring.guru/design-patterns/facade) \[[GoF](<Books referenced#gof>)\] it builds high\-level scenarios out of smaller steps provided by the services or modules it controls\. This role is obvious for [*processing* systems](<Four kinds of software#computational-single-run-user-input>) where clients communicate with the *Facade*, but it is also featured in *control* software, because sometimes a simple event may trigger a complex multi\-component scenario managed by the system’s *Orchestrator*\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Misc/Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Misc/Orchestrator.png" alt="Control flows in a facade and mediator." loading="lazy" width=100%/>
</a>
</div>

[Data *processing*](<Four kinds of software#computational-single-run-user-input>) systems, such as backends, may deploy multiple [instances](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) of stateless *Orchestrators* to improve stability and performance\. In contrast, an *Orchestrator* in [*control* software](<Four kinds of software#control-real-time-hardware-input>) incorporates the highest\-level view of the system’s state thus it cannot be easily replicated \(as any replicated state must be kept synchronized, introducing delay or inconsistency in decision\-making\)\.

### Performance

When compared to [*choreography*](<Choreography>), [*orchestration*](<Orchestration>) usually worsens latency as it involves extra steps of communication between the *Orchestrator* and orchestrated components\. However, the effects should be estimated on case by case basis, as there are exceptions in at least the following cases:

- An *Orchestrator* may cache the state of the orchestrated system, gaining the ability to immediately respond to read requests with no need to query the underlying components\. This is very common with [*control* systems](<Four kinds of software#control-real-time-hardware-input>)\.
- An *Orchestrator* may persist a write request, respond to the client, and then start the actual processing\. Persistence grants that the request will eventually be completed as it can be restarted\.
- An *Orchestrator* may run multiple subrequests in parallel, reducing latency compared to a chain of choreographed events\.
- In a highly loaded or latency\-critical system, orchestrated services may establish direct data streams that bypass the *Orchestrator*\. A classic example is [VoIP](https://en.wikipedia.org/wiki/Voice_over_IP) where the call establishment logic \(SIP\) goes through an orchestrating server while the voice or video \(RTP\) is streaming directly between the clients\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Orchestrator.png" alt="Caching, early response, parallel execution, and direct communication between services as optimization techniques for Orchestrated Services." loading="lazy" width=100%/>
</a>
</div>

I don’t see how orchestration can affect throughput as in most cases the *Orchestrator* can be scaled\. However, scaling weakens consistency as then no instance of the *Orchestrator* has exclusive control over the system’s state\.

### Dependencies

An *Orchestrator* may depend on the *APIs* of the services it orchestrates or define *SPIs* for them to implement, with the first mode being natural for its [*Facade*](https://refactoring.guru/design-patterns/facade) \[[GoF](<Books referenced#gof>)\] aspect and the second one for the [*Mediator*](https://refactoring.guru/design-patterns/mediator) \[[GoF](<Books referenced#gof>)\]:

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Orchestrator.png" alt="A facade depends on every service. Contrariwise, every service depends on a mediator." loading="lazy" width=100%/>
</a>
</div>

If an *Orchestrator* is added to integrate existing components, it will use their APIs\.

In large projects, where each service gets a separate team, the APIs need to be negotiated beforehand, and will likely be owned by the orchestrated services\.

Smaller \(single\-team\) systems tend to be developed top\-down, with the *Orchestrator* being the first component to implement, thus it defines the interfaces it uses\. 

Likewise, [control systems](<Four kinds of software#control-real-time-hardware-input>) tend to reverse the dependencies, with their services depending on the orchestrator’s SPI – either because their events originate with the services \(so the services must have an easy way to contact the *Orchestrator*\) or to provide for polymorphism between the low\-level components\. See the [chapter on *orchestration*](<Orchestration>) for more details\.

### Applicability

*Orchestrators* <ins>shine</ins> with:

- *Large projects\.* The partition of business logic into a high\-level [*application*](<Layers#application-use-cases-or-integration>) \(*Orchestrator*\) and the multiple [subdomain *Services*](<Services#whole-subdomain-sub-domain-services-macroservices>) it relies on provides perfect code decoupling and team specialization\.
- *Specialized teams\.* As an improvement over [*Services*](<Services>), the teams which develop deep knowledge of subdomains will delegate communication with customers to the application team\.
- *Complex and unstable requirements*\. The *integration* layer \(*Orchestrator*\) should be high\-level and simple enough to be easily extended or modified to cover most of the customer requests or marketing experiments without much help from the domain teams\.


*Orchestrators* <ins>fail</ins> in:

- *Huge projects\.* At least one aspect of complexity is going to hurt\. Either the number of the subdomain services and the size of their APIs will make it impossible for an *Orchestrator* programmer to find the correct methods to call, or the *Orchestrator* itself will become unmanageable due to the number and length of its use cases\. This can be addressed by dividing the *Orchestrator* into a layer of services \(resulting in [*Backends for Frontends*](<Backends for Frontends (BFF)>) or [*Cell\-Based Architecture*](<Hierarchy#in-depth-hierarchy-cell-based-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services>)\) or multiple layers \(often yielding [*Top\-Down Hierarchy*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>)\)\. It is also possible to go for the [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>) as that has more fine\-grained components\.
- *Small projects*\. The implementation overhead of defining and stabilizing service APIs and the performance penalty of the extra network hop may outweigh the extra flexibility of having the *Orchestrator* as a separate system component\.
- *Low latency*\. Any system\-wide use case will make multiple calls between the application \(*Orchestrator*\) and services, with each interaction adding to the latency\.


### Relations

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Orchestrator.png" alt="Orchestrator for a monolith, layers, shards and services." loading="lazy" width=100%/>
</a>
</div>

*Orchestrator*:

- Extends [*Services*](<Services>) or, rarely, [*Monolith*](<Monolith>), [*Shards*](<Shards>), or [*Layers*](<Layers>) \(forming *Layers*\)\.
- Can be merged with a [*Proxy*](<Proxy>) into an [*API Gateway*](<Proxy#api-gateway>), with a [*Middleware*](<Middleware>) into an [*Event Mediator*](<Middleware#event-mediator>), or with a [*Middleware*](<Middleware>) and [*Adapters*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) into an [*Enterprise Service Bus*](<Middleware#enterprise-service-bus-esb>)\.
- Is a special case \(single service\) of [*Backends for Frontends*](<Backends for Frontends (BFF)>), [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>) or \(2\-layer\) [*Hierarchy*](<Hierarchy>)\.
- Is a part of [*Sandwich*](<Sandwich>)\.
- Can be implemented by a [*Microkernel*](<Microkernel>)\.


## Variants by transparency

It seems that an *Orchestrator*, just like a [*layer*](<Layers>), which it is, [can be](<Layers#dependencies>) *open* \(*relaxed*\) or *closed* \(*strict*\):

### Closed or strict

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Closed.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Closed.png" alt="An orchestrator mediates every request from every client." loading="lazy" width=90%/>
</a>
</div>

A *strict* or *closed Orchestrator* isolates the orchestrated services from their users – all the requests go through the *Orchestrator*, and the services don’t need to intercommunicate\. 

### Open or relaxed

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Open.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Open.png" alt="An orchestrator mediates a multi-step client request while it is transparent to simpler requests." loading="lazy" width=92%/>
</a>
</div>

An *open Orchestrator* implements a subset of system\-wide scenarios that require strict data consistency while less demanding requests go from the clients directly to the underlying services, which rely on [*choreography*](<Choreography>) or [*shared data*](<Shared data>) for communication\. Such a system sacrifices the clarity of design to avoid some of the drawbacks of both *choreography* and *orchestration*:

- The orchestrator development team, which may be overloaded or slow to respond, is not involved in implementing the majority of use cases\.
- Most of the use cases avoid the performance penalty caused by the orchestration\.
- Failure of the *Orchestrator* does not disable the entire system\.
- The relaxed *Orchestrator* still allows for synchronized changes of data in multiple services, which is rather hard to achieve with choreography\.


## Variants by structure \(can be combined\)

The orchestration \([application](<Layers#application-use-cases-or-integration>) \[[DDD](<Books referenced#ddd>)\] / [integration](https://github.com/wso2/reference-architecture/blob/master/event-driven-api-architecture.md) / [composite](https://github.com/wso2/reference-architecture/blob/master/event-driven-api-architecture.md)\) layer has several structural \(implementation\) options:

### [Monolithic](<Monolith>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Monolythic.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Monolythic.png" alt="An orchestrator communicates with several services." loading="lazy" width=42%/>
</a>
</div>

A single *Orchestrator* is deployed\. This option fits ordinary medium\-sized projects but fails for anything more demanding as the *Orchestrator* limits throughput, becomes a single point of failure, and may grow too complex for comfortable development\.

### [Scaled](<Shards>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Scaled.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Scaled.png" alt="Multiple instances of a stateless orchestrator are behind a load balancer and they persist their actions into a dedicated shared database." loading="lazy" width=100%/>
</a>
</div>

High availability requires multiple [instances](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) of a stateless *Orchestrator* to be deployed\. A *Mediator* \([*Saga*](#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator), writing *Orchestrator*\) may store the current transaction’s state in a [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) to assure that if it crashes there is always another instance ready to take up its job\.

High load systems also require multiple instances of *Orchestrators* because a single instance is not enough to handle the incoming traffic\.

> Not all data is made equal\. For example, an online store has different requirements for reliability of its buyers’ cart contents and the payments\. If the current buyers’ carts become empty when the store’s server crashes, that makes only a minor annoyance\. However, any financial data loss or a corrupted money transfer is a real trouble\. Therefore an online store may implement its cart with a simple in\-memory *Orchestrator*, but should be very careful about the payments workflow, every step of which must be persisted to a reliable database\. 

### [Layered](<Layers>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Layered.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Layered.png" alt="A simple orchestrator calls services or a complex orchestrator, which also calls the same services." loading="lazy" width=100%/>
</a>
</div>

\[[FSA](<Books referenced#fsa>)\] describes an option of a layered [*Event Mediator*](#event-mediator)\. A client’s request comes to the topmost layer of the *Orchestrator* which uses the simplest \(and least flexible\) framework\. If the request is found to be complex, it is forwarded to the second layer which is based on a more powerful technology\. And if it fails or requires a human decision then it is forwarded again to the even more complex custom\-tailored orchestration layer\.

That allows the developers to gain the benefits of a high\-level declarative language in a vast majority of scenarios while falling back to hand\-written code for a few complicated cases\. The choice is not free as programmers need to learn multiple technologies, interlayer debugging is anything but easy and performance is likely to be worse than that of a monolithic *Orchestrator*\.

A similar example is using an [*API Composer*](#api-composer-remote-facade-gateway-aggregation-composed-message-processor-scatter-gather-mapreduce) for the top layer, followed by a [*Process Manager*](#process-manager-orchestrator) and a [*Saga Engine*](#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator)\.

### A service per client type \([Backends for Frontends](<Backends for Frontends (BFF)>)\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20BFF.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20BFF.png" alt="Each client communicates with its own orchestrator." loading="lazy" width=100%/>
</a>
</div>

If your clients strongly differ in workflows \(e\.g\. [OLAP](https://en.wikipedia.org/wiki/Online_analytical_processing) and [OLTP](https://en.wikipedia.org/wiki/Online_transaction_processing), or user and admin interfaces\), implementing dedicated *Orchestrators* is an option to consider\. That makes each client\-specific *Orchestrator* smaller and more cohesive than the unified implementation would be and gives more independence to the teams responsible for different kinds of clients\.

This pattern is known as [*Backends for Frontends*](<Backends for Frontends (BFF)>) and has a chapter of its own\.

### A service per subdomain \([Hierarchy](<Hierarchy>)\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Hierarchy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Hierarchy.png" alt="A top-level orchestrator communicates with lower-level Orchestrators each of which manages a group of services." loading="lazy" width=100%/>
</a>
</div>

In large systems a single *Orchestrator* is very likely to become overgrown and turn into a development bottleneck \(see [*Enterprise Service Bus*](#enterprise-service-bus-esb)\)\. Building a [*hierarchy*](<Hierarchy>) of *Orchestrators* may help \[[FSA](<Books referenced#fsa>)\], but only if the domain itself is hierarchical\. The top\-level component may even be a [*Reverse Proxy*](<Proxy#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway>) if no use cases cross subdomain borders or if the sub\-orchestrators employ [choreography](<Choreography>), resulting in a flat [*Cell\-Based Architecture*](<Hierarchy#in-depth-hierarchy-cell-based-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services>)\. Otherwise it is a tree\-like [*Orchestrator of Orchestrators*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>)\.

### A service per use case \([SOA](<Service-Oriented Architecture (SOA)>)\-style\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20SOA.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20SOA.png" alt="There are several orchestrators which use the same set of services." loading="lazy" width=100%/>
</a>
</div>

\[[SAHP](<Books referenced#sahp>)\] advises for single\-purpose *Orchestrators* in [*Microservices*](<Services#microservices>): each *Orchestrator* manages one use case\. This enables fine\-grained scalability but will quickly lead to integration hell as new scenarios keep getting added to the system\. Overall, such a use of *Orchestrators* resembles the [*task layer*](<Service-Oriented Architecture (SOA)#enterprise-soa>) of [*SOA*](<Service-Oriented Architecture (SOA)>)\.

## Examples

An *Orchestrator* may function in one of the following ways:

- An [*API Composer*](#api-composer-remote-facade-gateway-aggregation-composed-message-processor-scatter-gather-mapreduce) distributes parts of a client request to multiple services for parallel execution\.
- A [*Process Manager*](#process-manager-orchestrator) splits a request into consecutive steps and oversees their execution\.
- A [*Saga*](#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator) applies a change to multiple services in an “all or nothing” way\.
- An [*Integration Service*](#integration-micro-service-application-service) is a full\-featured service which largely relies on help from other services\.
- [*Front Controller*](#inexact-front-controller) describes the first service in a *Pipeline* when it receives notifications from other services to know the ongoing status of every request\.


There are also several patterns that have other functions in addition to orchestration:

- An [*API Gateway*](#api-gateway) blends an *API Composer* \(orchestrating request\) and a *Gateway* \(dealing with protocols and logging\)\.
- An [*Event Mediator*](#event-mediator) is a *Process Manager* with *Middleware* capabilities\.
- An [*Enterprise Service Bus*](#enterprise-service-bus-esb) is an orchestrating *Message Bus* \(multi\-protocol *Middleware*\)\.


### API Composer, Remote Facade, Gateway Aggregation, Composed Message Processor, Scatter\-Gather, MapReduce

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/API%20Composer.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/API%20Composer.png" alt="An API Composer calls services in parallel. A Scatter/Gather or MapReduce calls shards in parallel." loading="lazy" width=100%/>
</a>
</div>

*API Composer* \[[MP](<Books referenced#mp>)\] is a kind of [*Facade*](https://refactoring.guru/design-patterns/facade) \[[GoF](<Books referenced#gof>)\] which decreases the system’s latency by translating a high\-level incoming message into a set of lower\-level internal messages, sending them to the corresponding [services](<Services>) in parallel, waiting for results and collecting the latter into a response to the original message\. Such a logic may often be defined declaratively in a third\-party tool without writing any low\-level code\. *Remote Facade* \[[PEAA](<Books referenced#peaa>)\] is a similar pattern which makes synchronous calls to the underlying components – it exists to implement a coarse\-grained protocol with the system’s clients, so that a client may achieve whatever it needs through a single request\. [*Gateway Aggregation*](https://learn.microsoft.com/en-us/azure/architecture/patterns/gateway-aggregation) is a generalization of these patterns\.

*Composed Message Processor* \[[EIP](<Books referenced#eip>)\] disassembles *API Composer* into smaller components: it uses a *Splitter* \[[EIP](<Books referenced#eip>)\] to subdivide the request into smaller parts, a *Router* \[[EIP](<Books referenced#eip>)\] to send each part to its recipient, and an *Aggregator* \[[EIP](<Books referenced#eip>)\] to collect the responses into a single message\. Unlike *API Composer*, it can also address [*Shards*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) or [*Replicas*](<Shards#persistent-copy-replica>)\. A [*Scatter\-Gather*](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/scatter-gather.html) \[[EIP](<Books referenced#eip>), [DDS](<Books referenced#dds>)\] broadcasts a copy of the incoming message to each recipient, thus it lacks a *Splitter* \(though \[[DDS](<Books referenced#dds>)\] seems to ignore this difference\)\. [*MapReduce*](https://en.wikipedia.org/wiki/MapReduce) \[[DDS](<Books referenced#dds>)\] is similar to *Scatter\-Gather* except that it summarizes the results received in order to yield a single value instead of concatenating them\.

If an *API Composer* needs to conduct sequential actions \(e\.g\. first get user id by user name, then get user data by user id\), it becomes a *Process Manager* which may require some coding\.

An *API Composer* is usually deployed as a part of an [*API Gateway*](#api-gateway)\.

Example: Microsoft has an [article](https://learn.microsoft.com/en-us/azure/architecture/patterns/gateway-aggregation) on aggregation\.

### Process Manager, Orchestrator

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Process%20Manager.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Process%20Manager.png" alt="The orchestrator calls several services one by one." loading="lazy" width=100%/>
</a>
</div>

*Process Manager* \[[EIP](<Books referenced#eip>), [LDDD](<Books referenced#lddd>)\] \(referred simply as *Orchestrator* in \[[FSA](<Books referenced#fsa>)\]\) is a kind of *Facade* that translates high\-level tasks into sequences of lower\-level steps\. This subtype of *Orchestrator* receives a client request, stores its state, runs pre\-programmed request processing steps, and returns a response\. Each of the steps of a *Process Manager* is similar to a whole task of an *API Composer* in that it generates a set of parallel requests to internal services, waits for the results and stores them for the future use in the following steps or final response\. The scenarios it runs may branch on conditions\.

A *Process Manager* may be implemented in a general\-purpose programming language, a declarative description for a third\-party tool, or a mixture thereof\.

A *Process Manager* is usually a part of an [*API Gateway*](#api-gateway), [*Event Mediator*](#event-mediator) or [*Enterprise Service Bus*](#enterprise-service-bus-esb)\.

Example: \[[FSA](<Books referenced#fsa>)\] provides several examples\.

### \(Orchestrated\) Saga, Saga Orchestrator, [Saga Execution Component](<Microkernel#saga-engine>), Transaction Script, Coordinator

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Saga.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Saga.png" alt="An atomically consistent saga rolls back changes after a failed write. An eventually consistent saga retries the failed write till it succeeds." loading="lazy" width=100%/>
</a>
</div>

*\(Orchestrated* \[[SAHP](<Books referenced#sahp>)\]*\) Saga* \[[LDDD](<Books referenced#lddd>)\], *Saga Orchestrator* \[[MP](<Books referenced#mp>)\] or [*Saga Execution Component*](https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf) is a subtype of *Process Manager* which is specialized in *distributed transactions*\. Its name comes from epic stories woven from multiple episodes\.

- An *Atomically Consistent Saga* \[[SAHP](<Books referenced#sahp>)\] \(which is the default meaning of the term\) comprises a pre\-programmed sequence of \{“do”, “undo”\} action pairs\. When it is run, it iterates through the “do” sequence till it either completes \(meaning that the transaction succeeded\) or fails\. A failed *Atomically Consistent Saga* begins iterating through its “undo” sequence to roll back the changes that were already made\. 
- In contrast, an *Eventually Consistent Saga* \[[SAHP](<Books referenced#sahp>)\] always retries its writes till all of them succeed\.


A *Saga* is often programmed declaratively in a third\-party [*Saga Framework*](<Microkernel#saga-engine>) which can be integrated into any service that needs to run a *distributed transaction*\. However, it is quite likely that such a service itself is an [*Integration Service*](#integration-micro-service-application-service) as it seems to [orchestrate](<Orchestration>) other services\.

A *Saga* plays the roles of both *Facade* by translating a single transaction request into a series of calls to the services’ APIs and *Mediator* by keeping the states of the services consistent \(the transaction succeeds or fails as a whole\)\. Sometimes a *Saga* may include requests to external services \(which are not parts of the system you are developing\)\.

A *Transaction Script* \[[PEAA](<Books referenced#peaa>), [LDDD](<Books referenced#lddd>)\] is a procedure that executes a transaction, possibly over multiple databases \[[LDDD](<Books referenced#lddd>)\]\. Unlike a *Saga*, it is synchronous, written in a general programming language, and does not require a dedicated framework to run\. It operates database\(s\) directly while a *Saga* usually sends commands to services\. A *Transaction Script* may return data to its caller\.

*Coordinator* \[[POSA3](<Books referenced#posa3>)\] is a generalized pattern for a component which manages multiple tasks \(e\.g\. software updates of multiple components\) to achieve “all or nothing” results \(if any update fails, other components are rolled back\)\.

Example: \[[SAHP](<Books referenced#sahp>)\] investigates many kinds of *Sagas* while \[[MP](<Books referenced#mp>)\] has a shorter description\.

### Integration \(Micro\-\)Service, Application Service

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Integration%20Service.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Integration%20Service.png" alt="An integration service is a full-featured service that stands between the client and the remaining services of the system." loading="lazy" width=100%/>
</a>
</div>

An [*Integration Service*](https://github.com/wso2/reference-architecture/blob/master/event-driven-api-architecture.md) is a full\-scale service \(often with a dedicated database\) that runs high\-level scenarios while delegating the bulk of the work to several other services \(remarkably, delegating to a single component forms [*Layers*](<Layers>)\)\. Though an *Integration Service* usually features both functions of *Orchestrator*, in a [*control* system](<Four kinds of software#control-real-time-hardware-input>) its *Mediator* role is more prominent while in [*processing* software](<Four kinds of software#computational-single-run-user-input>) it is going to behave more like the *Facade*\. A system with an *Integration Service* often resembles a shallow [*Top\-Down Hierarchy*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>)\.

Example: Order Service in \[[MP](<Books referenced#mp>)\] seems to fit the description\.

### \(inexact\) [Front Controller](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Front%20Controller.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Front%20Controller.png" alt="A Front Controller is the first service of a pipeline which receives status notifications from every other service and responds to the client's get status query." loading="lazy" width=100%/>
</a>
</div>

*Front Controller* \[[SAHP](<Books referenced#sahp>) [but not](<Ambiguous patterns#front-controller>) [PEAA](<Books referenced#peaa>)\] is the name for the first \(client\-facing\) service of a [*pipeline*](<Pipeline>) in [*Choreographed Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>) when that service collects information about the status of each request it has processed and forwarded down the *pipeline\.* The status is received by listening for notifications from the downstream services and is readily available for the *Front Controller*’s clients, resembling the function of [*Query Service*](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>) \([*Polyglot Persistence*](<Polyglot Persistence>)\) and [*Application Service*](#integration-micro-service-application-service)\.

### [API Gateway](<Proxy#api-gateway>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/API%20Gateway.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/API%20Gateway.png" alt="An API Gateway both translates from the client's to the system's protocol and calls services in parallel." loading="lazy" width=100%/>
</a>
</div>

An *API Gateway* \[[MP](<Books referenced#mp>)\] is a component that processes client requests \(and encapsulates an implementation of a client protocol\(s\)\) as a [*Gateway*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) \(a kind of [*Proxy*](<Proxy>)\) but also splits every client request into multiple requests to internal services as an *API Composer* or *Process Manager* \(which are *Orchestrators*\)\. It is a common pattern for backend solutions as it provides all the means to isolate the stable core of the system’s implementation from its fickle clients\. Usually a third\-party framework implements and colocates both its aspects, namely *Proxy* and *Orchestrator*, thus simplifying deployment and improving latency\.

Example: a thorough article from [Microsoft](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/gateway)\.

### [Event Mediator](<Middleware#event-mediator>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Event%20Mediator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Event%20Mediator.png" alt="An event mediator calls event processors one by one." loading="lazy" width=100%/>
</a>
</div>

*Event Mediator* \[[FSA](<Books referenced#fsa>)\] is an *orchestrating* [*Middleware*](<Middleware>)\. It not only receives requests from clients and turns each request into a multistep use case \(as a *Process Manager*\) but it also manages the deployed instances of services and acts as a medium which calls them\. Moreover, unlike an ordinary *Middleware*, it seems to be aware of all of the kinds of messages in the system and which service each message must be forwarded to, resulting in overwhelming complexity concentrated in a single component which does not even follow the principle of separation of concerns\. \[[FSA](<Books referenced#fsa>)\] recommends building a hierarchy of *Event Mediators* from several vendors, further complicating the architecture\.

Example: Mediator Topology in the chapter of \[[FSA](<Books referenced#fsa>)\] on Event\-Driven Architecture\.

### [Enterprise Service Bus](<Middleware#enterprise-service-bus-esb>) \(ESB\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Enterprise%20Service%20Bus.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Enterprise%20Service%20Bus.png" alt="An Enterprise Service Bus is between the fragmented task and entity layers of Service-Oriented Architecture. It mediates all calls and messages between the system components." loading="lazy" width=100%/>
</a>
</div>

[*Enterprise Service Bus*](https://www.confluent.io/learn/enterprise-service-bus/) \(*ESB*\) \[[FSA](<Books referenced#fsa>)\] is an overgrown [*Event Mediator*](#event-mediator) that incorporates lots of [*cross\-cutting concerns*](https://en.wikipedia.org/wiki/Cross-cutting_concern), including protocol translation for which it utilizes at least one [*Adapter*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) per service \(as a [*Message Bus*](<Middleware#message-bus>) does\)\. The combination of a central role in organizations and its complexity was among the main reasons for the demise of [*Enterprise Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)#enterprise-soa>)\.

Example: Orchestration\-Driven Service\-Oriented Architecture in \[[FSA](<Books referenced#fsa>)\], [how it is born](http://memeagora.blogspot.com/2009/01/tactics-vs-strategy-soa-tarpit-of.html) and [how it dies](http://memeagora.blogspot.com/2009/03/triumph-of-hope-over-reason-soa-tarpit.html) by Neal Ford\.

## [Evolutions](<Evolutions of an Orchestrator>)

Employing an *Orchestrator* has two pitfalls:

- The system becomes slower because too much communication is involved\.
- A single *Orchestrator* may grow too large and rigid\.


There is [one way to counter the first point and more than one to solve the second](<Evolutions of an Orchestrator>):

- Subdivide the *Orchestrator* by the system’s subdomains, forming [*Layered Services*](<Layered Services#orchestrated-three-layered-services>) and minimizing network communication\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Layered%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Layered%20Services.png" alt="An orchestrator is subdivided into subdomain components which become the application layers of respective services." loading="lazy" width=100%/>
</a>
</div>

- Subdivide the *Orchestrator* by the type of client, forming [*Backends for Frontends*](<Backends for Frontends (BFF)>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Backends%20for%20Frontends.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Backends%20for%20Frontends.png" alt="An orchestrator is subdivided into Backends for Frontends." loading="lazy" width=100%/>
</a>
</div>

- Add another [*layer*](<Layers>) of orchestration\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20add%20Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20add%20Orchestrator.png" alt="An orchestrator is subdivided into a pair of simple and complex orchestrators." loading="lazy" width=100%/>
</a>
</div>

- Build a [*Top\-Down Hierarchy*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Hierarchy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Hierarchy.png" alt="An orchestrator is subdivided into a hierarchy." loading="lazy" width=100%/>
</a>
</div>

## Summary

 An *Orchestrator* distills the high\-level logic of your system and keeps it together in a layer which integrates other components\. However, the separation of business logic into two layers results in much communication which impairs performance\.

| \<\< [Proxy](<Proxy>) | ^ [Extension metapatterns](<Extension metapatterns>) ^ | [Sandwich](<Sandwich>) \>\> |
| --- | --- | --- |