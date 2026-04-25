<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Shared%20Repository.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Shared%20Repository.png" alt="A diagram for Services with a shared repository, in abstractness-subdomain-sharding coordinates." loading="lazy" width=100%/>
</a>
</div>

*Knowledge itself is power\.* Sharing data is simple \(& stupid\)\.

<ins>Known as:</ins> Shared Repository \[[POSA4](<Books referenced#posa4>)\]\.

<ins>Structure:</ins> A layer of data shared among higher\-level components\.

<ins>Type:</ins> Extension for [*Services*](<Services>) or [*Shards*](<Shards>)\.

| *Benefits* | *Drawbacks* |
| --- | --- |
| Supports domains with coupled data | A single point of failure |
| Implements data access and synchronization \(consistency\) concerns | All the services depend on the schema of the shared data |
| Helps saving on hardware, licenses, traffic, and administration | A single database technology may not fit the needs of all the services equally well |
| Quick start for a project | Limits scalability |

<ins>References:</ins> \[[DDIA](<Books referenced#ddia>)\] is all about databases; \[[FSA](<Books referenced#fsa>)\] has chapters on *Service\-Based Architecture* and *Space\-Based Architecture*; \[[DEDS](<Books referenced#deds>)\] deals with *Shared Event Store\.*

A *Shared Repository* builds communication in the system around its data, which is natural for [data\-centric domains](<Shared data>) and multiple [instances of a stateless service](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) and may often simplify development of a system of [*Services*](<Services>) that need to exchange data\. It covers the following concerns:

- Storage of the entire domain data\.
- Keeping the data self\-consistent by providing atomic transactions for use by the application code\.
- Communication between the services \(if the repository supports notifications on data change\)\.
- Data aggregation and analytics \(if the database engine supports complex queries\)\.


The drawbacks are extensive coupling \(it’s hard to alter a thing which is used in many places throughout the entire system\) and limited scalability \(even distributed databases struggle against distributed locks and the need to keep their nodes’ data in sync\)\.

### Performance

A shared database with consistency guarantees \([ACID](https://en.wikipedia.org/wiki/ACID)\) is likely to lower the total resource consumption compared to one database per service \(as the services don’t need to implement and keep updated [*CQRS views*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) of other services’ data\) but it increases latency and it may become the system’s performance bottleneck\. Moreover, by using a shared database services lose the ability to choose the database technologies which best fit their tasks and data\.

Another danger lies with locking records inside the database\. Different services may use different order of tables in transactions, hitting deadlocks in the database engine which show up as transaction timeouts\.

Non\-transactional distributed databases may be very fast when colocated with the services \(see [*Space\-Based Architecture*](<Mesh#space-based-architecture>)\) but the resource consumption becomes very high because of the associated data duplication \(as every instance of each service gets a copy of the entire dataset\) and simultaneous writes may corrupt the data \(cause inconsistencies or merge conflicts\)\.

### Dependencies

Normally, every service depends on the repository\. If the repository does not provide notifications on changes to the data, the services may need to communicate directly, in which case they will also depend on each other through [*choreography*](<Choreography>) or *mutual* [*orchestration*](<Orchestration>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/SharedRepository-1.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/SharedRepository-1.png" alt="If the shared repository supports notifications, services depend only on the repository. Otherwise each service also depends on its event sources." loading="lazy" width=100%/>
</a>
</div>

The dependency on repository technology and a data schema is dangerous for long\-running projects as both of them may need to change sooner or later\. Decoupling the code from the data storage is done with [yet another layer of indirection](https://en.wikipedia.org/wiki/Fundamental_theorem_of_software_engineering) which is called a [*Database Abstraction Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) \(*DAL*\), a *Database Access Layer* \[[POSA4](<Books referenced#posa4>)\], or a *Data Mapper* \[[PEAA](<Books referenced#peaa>)\]\. The DAL, which translates between the data schema and database’s API on one side and the business logic’s SPI on the other side, may reside inside each service or wrap the database:

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/SharedRepository-2.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/SharedRepository-2.png" alt="Each service may have a private Database Abstraction Layer, or there may be one shared Database Abstraction Layer colocated with the shared repository." loading="lazy" width=100%/>
</a>
</div>

Still, the DAL does not remove shared dependencies and only adds some flexibility\. It seems that there is a peculiar kind of coupling through shared components: if one of the services needs to change the database schema or technology to better suit its needs, it is unable to do so because other components rely on \(and exploit\) the old schema and technology\. Even deploying a second database, private to the service, is often not an option, as there is no convenient way to keep the databases in sync\.

### Applicability

*Shared Repository* is <ins>good</ins> for:

- *Data\-centric domains\.* If most of your domain’s data is used in every subdomain, keeping any part of it private to a single service will be a pain in the system design\. Examples include a [ticket reservation system](<Shared data>) and even the minesweeper game\.
- *A scalable service\.* When you run several [instances](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) of a service, like in [*Microservices*](<Services#microservices>), the instances are likely to be identical and stateless, with the service’s data pushed out to a database shared among the instances\.
- *Huge datasets*\. Sometimes you may need to deal with a lot of data\. It is unwise \(meaning expensive\) to stream and replicate it between your services just for the sake of ensuring their isolation\. Share it instead\. If the data does not fit in an ordinary database, some kind of [*Space\-Based Architecture*](<Mesh#space-based-architecture>) \(which [was invented to this end](https://en.wikipedia.org/wiki/Space-based_architecture#History)\) may become your friend\.
- *Quick simple projects\.* Don’t over\-engineer if the project won’t live long enough to benefit from its flexibility\. You may also save a buck or two on the storage\.


*Shared Repository* is <ins>bad</ins> for:

- *Quickly evolving, complex projects\.* As everything changes, you just cannot devise a stable schema, while every change of the database schema breaks all the services\.
- *Varied forces and algorithms*\. Different services may require different kinds of databases to work efficiently\.
- *Big data with random writes*\. Your data does not fit on a single server\. If you want to avoid write conflicts, you must keep all the database nodes synchronized, which kills performance\. If you let them all broadcast their changes asynchronously, you get collisions\. You may want to first decouple and [*shard*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) the data as much as possible, and then turn your attention to esoteric databases, specialized caches, and even tailor\-made [*Middleware*](<Middleware>) to get out of the trouble\.


### Relations

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Shared%20Repository.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Shared%20Repository.png" alt="A shared repository for Services, Shards, and Service-Oriented Architecture." loading="lazy" width=100%/>
</a>
</div>

*Shared Repository*:

- Extends [*Services*](<Services>), [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>), [*Shards*](<Shards>), or occasionally [*Layers*](<Layers>)\.
- Is a part of a [*Sandwich*](<Sandwich>), [persistent *Middleware*](<Middleware#persistent-event-log-shared-event-store>), or [*Nanoservices*](<Pipeline#function-as-a-service-faas-nanoservices-pipelined>)\.
- Is [closely related](https://itnext.io/a-practical-guide-to-modular-monoliths-with-net-59da23c01137) to [*Middleware*](<Middleware>)\.
- May be implemented by a [*Mesh*](<Mesh>)\.


## Examples

*Shared Repository* is a sibling of [*Middleware*](<Middleware>)\. While a *Middleware* assists direct communication between services \(*shared\-nothing* messaging\), a *Shared Repository* grants them indirect communication through access to an external state \(similar to *shared memory*\) which usually stores all the data for the domain\.

A *Shared Repository* may provide a generic interface \(e\.g\. SQL\) or a custom API \(with a domain\-aware [*Adapter*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) / [*ORM*](https://en.wikipedia.org/wiki/Object%E2%80%93relational_mapping) for the database\)\. The *repository* can be anything ranging from a trivial OS file system or a memory block accessible from all the components to an ordinary database to a [*Mesh*](<Mesh>)\-based, distributed [*tuple space*](https://en.wikipedia.org/wiki/Tuple_space):

- A [*Shared Database*](#shared-database-integration-database-data-domain-database-of-service-based-architecture), [*Shared File System*](#shared-file-system), and [*Shared Memory*](#shared-memory) are just what you think they are\.
- A [*Blackboard*](#blackboard) provides a shared solution space for several algorithms to cooperate on a task\.
- A [*Data Grid*](#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache) is a distributed in\-memory database that replicates data among many instances of various services\.
- A [*Persistent Event Log*](#persistent-event-log-shared-event-store) stores every message sent between services for a possible future use\.
- [*Stamp Coupling*](#inexact-stamp-coupling) is an approach for collecting data spread over the components of a *Pipeline*\.


### Shared Database, Integration Database, Data Domain, Database of [Service\-Based Architecture](<Sandwich#service-based-architecture>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Shared%20Database.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Shared%20Database.png" alt="Several services access a shared database and optionally communicate with each other directly." loading="lazy" width=93%/>
</a>
</div>

*Shared Database* \[[EIP](<Books referenced#eip>)\], [*Integration Database*](https://martinfowler.com/bliki/IntegrationDatabase.html)*,* or *Data Domain* \[[SAHP](<Books referenced#sahp>)\] is a single database available to several [services](<Services>)\. The services may subscribe to data change triggers in the database itself or notify each other directly about domain events\. The latter is often the case with [*Service\-Based Architecture*](<Services#service-based-architecture-sba-macroservices>) which consists of large services dedicated to subdomains\.

### Shared File System

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Shared%20files.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Shared%20files.png" alt="An algorithm processes a batch of input files and writes output files. Its output becomes an input for another algorithm. The algorithms make a pipeline." loading="lazy" width=100%/>
</a>
</div>

As a file system is a kind of shared dictionary, writing and reading files can be used to transfer data between applications\. A [data processing](<Four kinds of software#streaming-continuous-raw-data-input>) [*Pipeline*](<Pipeline>) which stores intermediate results in files benefits from the ability to restart its calculation from the last successful step because files are persistent \[[DDIA](<Books referenced#ddia>)\]\.

### Shared Memory

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Shared%20memory.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Shared%20memory.png" alt="Areas of shared memory (ring buffers) between two processes make a pair of event channels." loading="lazy" width=100%/>
</a>
</div>

Several actors \(processes, modules, device drivers\) communicate through one or more mutually accessible data structures \(arrays, trees, or dictionaries\)\. Accessing a shared object may require some kind of synchronization \(e\.g\. taking a *mutex*\) or employ [*atomic variables*](https://codescoddler.medium.com/concurrency-made-simple-the-role-of-atomic-variables-8327b9b35023)\. Notwithstanding that communication via *shared memory* is the archenemy of \([*shared\-nothing*](https://www.scylladb.com/glossary/shared-nothing-architecture/)\) messaging it is actually used to implement messaging: high\-load multi\-process systems \(web browsers and high\-frequency trading\) rely on shared memory *mailboxes* for messaging between their [constituent processes](<Services#multiple-processes>)\.

### [Blackboard](<Sandwich#blackboard-system>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Blackboard.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Blackboard.png" alt="A Blackboard System includes a control which orchestrates knowledge sources which access a blackboard with shared data." loading="lazy" width=100%/>
</a>
</div>

[*Blackboard*](https://hillside.net/plop/plop97/Proceedings/lalanda.pdf) \[[POSA1](<Books referenced#posa1>), [POSA4](<Books referenced#posa4>)\] was used for non\-deterministic calculations where several algorithms were concurring and collaborating to gradually build a solution from incomplete inputs\. The *control* \([*Orchestrator*](<Orchestrator>)\) component schedules the work of several *knowledge sources* \([*Services*](<Services>)\) which encapsulate algorithms for processing the data stored in the *blackboard* \(*Shared Repository*\) named after the well\-known collaborative tool used for a brainstorming session\. This approach has likely been superseded by convolutional neural networks\.

Examples: several use cases are [mentioned on Wikipedia](https://en.wikipedia.org/wiki/Blackboard_system)\.

### Data Grid of [Space\-Based Architecture](<Sandwich#space-based-architecture>) \(SBA\), [Replicated Cache, Distributed Cache](<Proxy#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Data%20Grid.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Data%20Grid.png" alt="A layer of scaled processing units each connected to a node of an in-memory database over a data replication engine which communicates with a persistent database through readers and writers." loading="lazy" width=100%/>
</a>
</div>

The [*Space\-Based Architecture*](https://en.wikipedia.org/wiki/Space-based_architecture) \(*SBA*\) \[[SAP](<Books referenced#sap>), [FSA](<Books referenced#fsa>)\] is a [*Service Mesh*](<Mesh#service-mesh>) \(a [*Mesh*](<Mesh>)\-based [*Middleware*](<Middleware>) with at least one [*Proxy*](<Proxy>) per service instance\) which also implements an in\-memory [*tuple space*](https://en.wikipedia.org/wiki/Tuple_space) \(shared dictionary\)\. Although it does not provide a full\-featured database interface it has very good performance, elasticity, and fault tolerance, while some implementations allow for dealing with datasets which are much larger than anything digestible by ordinary databases\. Its drawbacks include write collisions and high operating costs \(huge traffic for data replication and lots of RAM to store the replicas\)\.

The main components of the architecture are:

- *Processing Units* – the [*Services*](<Services>) with the business logic\. There may be one class of *Processing Units*, making *SBA* look like [*Pool*](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) \([*Shards*](<Shards>)\), or multiple classes, in which case the architecture becomes similar to [*Microservices*](<Services#microservices>) with a *Shared Database*\.
- *Data Grid* \(*Replicated Cache* \[[SAHP](<Books referenced#sahp>)\]\) – a [*Mesh*](<Mesh>)\-based in\-memory database\. Each node of the *Data Grid* is co\-located with a single instance of a *Processing Unit*, providing the latter with very fast access to the data\. Changes to the data are replicated across the grid by its virtual *Data Replication Engine* which is usually implemented by every node of the grid\.
- *Persistent Database* – an external database which the *Data Grid* replicates \(caches\)\. Its schema is encapsulated in the *Readers* and *Writers*\.
- *Data Readers* – components that read any data unavailable in the *Data Grid* from the *Persistent Database*\. Most cases see *Readers* employed upon starting the system to upload the entire contents of the database into the memory of the nodes\.
- *Data Writers* – components that replicate the changes done in the *Data Grid* to the persistent storage to assure that no updates are lost if the system is shut down\. There can be a pair of *Reader* and *Writer* per class of *Processing Units* \(subdomain\) or a global pair that processes all read and write requests\.


*SBA* provides nearly perfect scalability \(high read and write throughput as all the data is [cached](<Polyglot Persistence#database-cache-cache-aside>)\) and elasticity \(new instances of *Processing Units* are created and initialized very quickly as they copy their data from already running units with no need to access the *Persistent Database*\)\. Though for smaller datasets the entire database is [replicated](<Shards#persistent-copy-replica>) to every node of the grid \(*Replicated Cache* mode\), *Space\-Based Architecture* also allows the processing of datasets that don’t fit into the memory of a single node by assigning each node a [*shard*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) of the dataset \(*Distributed Cache* mode\)\.

The drawbacks of this architecture include:

- Structural and operational complexity\.
- Very basic dictionary\-like interface of the *tuple space* \(no joins or other complex operations\)\.
- High traffic for data replication among the nodes\.
- Data collisions if multiple clients change the same piece of data simultaneously\.


### [Persistent Event Log, Shared Event Store](<Middleware#persistent-event-log-shared-event-store>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Shared%20Database%20-%20Event%20Log.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Shared%20Database%20-%20Event%20Log.png" alt="A service posts a message to a shared event log which both persists the message to a shared event store and forwards the message to other services." loading="lazy" width=95%/>
</a>
</div>

A database which stores events \(*event log* for interservice events, *event store* for internal state changes\) [can be used](<Shared data#messaging>) as a [*Middleware*](<Middleware>): an event producer writes its events to a topic in the repository while event consumers get notified as soon as a new record appears\.

### \(inexact\) Stamp Coupling

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Stamp%20Coupling.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Stamp%20Coupling.png" alt="A message collects pieces of data while passing through a pipeline." loading="lazy" width=100%/>
</a>
</div>

*Stamp Coupling* \[[SAHP](<Books referenced#sahp>)\] happens when a single data structure passes through an entire [*Pipeline*](<Pipeline>), with separate fields of the data structure targeting individual processing steps \(as administrative offices used to rubber stamp the paper documents which passed through them\)\.

A [*choreographed*](<Choreography>) system with no shared databases does not provide any way to aggregate the data spread over its multiple services\. If we need to collect everything known about a user or purchase, we pass a query message through the system, and every service appends to it whatever it knows of the subject \(just like post offices add their *stamps* to a letter\)\. The unified message becomes a kind of virtual \(temporary\) *Shared Repository* which the services \(*Content Enrichers* according to \[[EIP](<Books referenced#eip>)\]\) write to\. This also manifests in the dependencies: all the services [depend on the format of the query message](<Choreography#dependencies>) as they would on the schema of a *Shared Repository*, instead of depending on each other, as is usual with *Pipelines*\.

## [Evolutions](<Evolutions of a Shared Repository>)

Once a database appears, it is unlikely to go away\. I see the [following evolutions](<Evolutions of a Shared Repository>) to improve performance of the data layer:

- [Shard](<Shards>) the database\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database_%20Shard.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database_%20Shard.png" alt="The shared database is sharded so that each database instance holds a subset of data," loading="lazy" width=100%/>
</a>
</div>

- Use [*Space\-Based Architecture*](<Mesh#space-based-architecture>) for dynamic scalability\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Space-Based%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Space-Based%20Architecture.png" alt="The shared database is migrated to a Data Grid, resulting in Space-Based Architecture" loading="lazy" width=100%/>
</a>
</div>

- Divide the data into private databases\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Services.png" alt="The shared database is split into databases dedicated to subdomains, resulting in Layered Services." loading="lazy" width=100%/>
</a>
</div>

- Deploy specialized databases \([*Polyglot Persistence*](<Polyglot Persistence>)\)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Polyglot%20Persistence.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Polyglot%20Persistence.png" alt="The shared database is migrated to specialized databases." loading="lazy" width=100%/>
</a>
</div>

## Summary

A *Shared Repository* encapsulates a system’s data, allowing for [data\-centric](<Shared data>) development and kickstarting [*Service\-Based*](<Services#service-based-architecture-sba-macroservices>) architectures through simplifying interservice interactions\. Its downsides are a frozen data schema and limited performance\.

| \<\< [Middleware](<Middleware>) | ^ [Extension metapatterns](<Extension metapatterns>) ^ | [Proxy](<Proxy>) \>\> |
| --- | --- | --- |