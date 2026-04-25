One of the main drawbacks of the monolithic architecture is its lack of scalability – a single running instance of your system may not be enough to serve all its clients no matter how many resources you add in\. If that is the case, you should consider [*Shards*](<Shards>) – *multiple instances* of a monolith\. There are following options:

- Self\-managed [*Shards*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) – each instance owns a part of the system’s data and may communicate with all the other instances \(forming a [*Mesh*](<Mesh>)\)\.
- *Shards* with a [*Sharding Proxy*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) – each instance owns a part of the system’s data and relies on the external component to choose a shard for a client\.
- A [*Pool of stateless instances*](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) with a [*Load Balancer*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) and a [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) – any instance can process any request, but the database limits the throughput\.
- A [*stateful instance per client*](<Shards#temporary-state-create-on-demand-actors>) with an external persistent storage – each instance owns the data related to its client and runs in a virtual environment \(i\.e\. web browser or an [actor framework](<Services#distributed-runtime-backend-actors>)\)\.


## Implement a Mesh of self\-managed shards

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Mesh%20of%20Shards.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Mesh%20of%20Shards.png" alt="Several instances of a monolith are run as intercommunicating shards, each of which holds a subset of the system's data." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Sharding](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) \([Shards](<Shards>)\), [Mesh](<Mesh>)\.

<ins>Ціль</ins>: scale a low\-latency application with weakly coupled data\.

<ins>Передумова</ins>: the application’s data can be split into semi\-independent parts\.

It is possible to run several instances of an application \(*shards*\), with each instance owning a part of the data\. For example, a chat may deploy 16 servers , each responsible for a subset of users whose hashed names end in specific 4 bits \(0 to 15\)\. However, some scenarios \(renaming a user, adding a contact\) may require the shards to intercommunicate\. And the more coupled the shards become, the more complex a *mesh engine* is required to support their interactions, up to implementing distributed transactions, at that point you will have written a distributed database\.

<ins>Переваги</ins>:

- The system scales to a predefined number of instances\.
- Perfect fault tolerance if [replication](<Shards#persistent-copy-replica>) and error recovery are implemented\.
- Latency is kept low\.


<ins>Недоліки</ins>:

- Direct communication between shards \(the mesh engine logic\) is likely to be quite complex\.
- Intershard transactions are slow and/or complicated and may corrupt data if undertested\.
- A client must know which shards own its data to benefit from low latency\. An [*Ambassador*](<Proxy#on-the-client-side-ambassador>) [*Sharding Proxy*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) may be used on the client’s side\.


## Split data to isolated shards and add a Sharding Proxy

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Isolated%20Shards%20with%20Load%20Balancer.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Isolated%20Shards%20with%20Load%20Balancer.png" alt="Multiple instances of a monolith, each a subset of the system's data, are run behind a sharding proxy." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Sharding](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) \([Shards](<Shards>)\), [Sharding Proxy](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) \([Proxy](<Proxy>)\), [Layers](<Layers>)\.

<ins>Ціль</ins>: scale an application with sliceable data\.

<ins>Передумова</ins>: the application’s data can be sliced into independent, self\-sufficient parts\.

If all the data a user operates on, directly or indirectly, is never accessed by other users, then multiple independent instances \(*shards*\) of the application can be deployed, each owning an instance of a database\. A special kind of *Proxy*, called *Sharding Proxy*, redirects a user request to a shard that has the user’s data\.

<ins>Переваги</ins>:

- Perfect static \(predefined number of instances\) scalability\.
- Failure of a shard does not affect users of other shards\.
- [*Canary Release*](https://martinfowler.com/bliki/CanaryRelease.html) is supported\.


<ins>Недоліки</ins>:

- The *Sharding Proxy* is a single point of failure unless [*replicated*](<Shards#persistent-copy-replica>) and increases latency unless deployed as an [*Ambassador*](<Proxy#on-the-client-side-ambassador>)\.


## Separate the data layer and add a Load Balancer

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Stateless%20Shards%20with%20Shared%20DB.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Stateless%20Shards%20with%20Shared%20DB.png" alt="A monolith is transformed into stateless instances which run behind a load balancer and access a shared database." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Pool](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) \([Shards](<Shards>)\), [Shared Repository](<Shared Repository>), [Load Balancer](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) \([Proxy](<Proxy>)\), [Layers](<Layers>)\.

<ins>Ціль</ins>: achieve scalability with little effort\.

<ins>Передумова</ins>: there is persistent data of manageable size\.

As data moves into a dedicated layer \([*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) or [*Shared File System*](<Shared Repository#shared-file-system>)\), the application becomes stateless and instances of it can be created and destroyed dynamically depending on the load\. However, the *Shared Repository* becomes the system’s bottleneck unless [*Space\-Based Architecture*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>) is used\.

<ins>Переваги</ins>:

- Easy to implement\.
- Dynamic scalability\.
- Failure of a single instance affects few users\.
- [*Canary Release*](https://martinfowler.com/bliki/CanaryRelease.html) is supported\.


<ins>Недоліки</ins>:

- The database limits the system’s scalability and performance\.
- The *Load Balancer* and *Shared Repository* increase latency and are single points of failure\.


## Dedicate an instance to each client

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Instance%20per%20Client.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Instance%20per%20Client.png" alt="Each user is allocated a temporary instance of a subsystem which loads their data at the start of the session and persists any changes to the database." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Create on Demand](<Shards#temporary-state-create-on-demand-actors>) \([Shards](<Shards>)\), [Shared Repository](<Shared Repository>), [Virtualizer](<Microkernel#virtualizer-hypervisor-container-orchestrator-distributed-runtime>) \([Microkernel](<Microkernel>)\), [Layers](<Layers>)\.

<ins>Ціль</ins>: very low latency, dynamic scalability, and failure isolation\.

<ins>Передумова</ins>: each client’s data is small and independent of other clients\.

Each client gets an instance of the application which preloads their data into memory\. This way all the data is instantly accessible and a processing fault from one client never affects the other clients\. As systems tend to have thousands to millions of clients, it is inefficient to spawn a process per client\. Instead, more lightweight entities are used: a web app in a browser or an *actor* in a [distributed framework](<Services#distributed-runtime-backend-actors>)\.

<ins>Переваги</ins>:

- Nearly perfect dynamic scalability \(limited by the persistence layer\)\.
- Good latency as everything happens in RAM\.
- Fault isolation is one of the features of distributed frameworks\.
- Frameworks are available out of the box\.


<ins>Недоліки</ins>:

- Virtualization frameworks tend to introduce a performance penalty\.
- You may need to learn an uncommon technology\.
- Scalability and performance are still limited by the shared persistence layer\.


## Подальші кроки

In most cases *sharding* does not change much inside the application, thus the common evolutions for [*Monolith*](<Monolith>) \(to [*Layers*](<Layers>), [*Services*](<Services>), and [*Pipeline*](<Pipeline>)\) remain applicable after sharding\. We’ll focus on their scalability:

- [*Layers*](<Layers>) can be scaled \(often to a dramatic extent\) and deployed individually, as [exemplified by the *Three\-Tier Architecture*](<Forces, asynchronicity, and distribution#distribution>)\.
- [*Services*](<Services>) allow for subdomains to scale independently with the help of [*Load Balancers*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) or a [*Middleware*](<Middleware>)\. They also improve performance of data storage as each service uses its own database which is often chosen to best fit its distinct needs\.
- Granular scaling can apply to [*Pipelines*](<Pipeline>), but in many cases that does not make much sense as pipeline components tend to be lightweight and stateless, making it easy to scale the pipeline as a whole\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Shards%20-%20Further%201.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Shards%20-%20Further%201.png" alt="Diagrams of Layers with individual scaling, Services with a middleware and individual scaling, and pipeline scaled as a whole." loading="lazy" width=100%/>
</a>
</div>

There are specific evolutions of [*Shards*](<Shards>) that deal with their drawbacks:

- [*Space\-Based Architecture*](<Mesh#space-based-architecture>) reimplements [*Shared Repository*](<Shared Repository>) with [*Mesh*](<Mesh>)\. Its main goal is to make the data layer dynamically scalable, but the exact results are limited by the [CAP theorem](https://en.wikipedia.org/wiki/CAP_theorem) thus, depending on the mode of action, it can provide very high performance with no consistency guarantees for a small dataset, or reasonable performance for a huge dataset\. It blends the best features of stateful [*Shards*](<Shards>) and [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) \(being an option for either to evolve to\) but may be quite expensive to run and lacks algorithmic support for analytical queries\.
- [*Orchestrator*](<Orchestrator>) is a mirror image of [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>), another option to implement use cases that deal with data of multiple shards without the need for the shards to intercommunicate\. Stateless *Orchestrators* scale perfectly but may corrupt the data if two of them write to an overlapping set of records\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Shards%20-%20Further%202.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Shards%20-%20Further%202.png" alt="Diagrams of Space-Based Architecture that replicates data and Shards with multiple orchestrators." loading="lazy" width=100%/>
</a>
</div>

| \<\< [Evolutions of architectures](<Evolutions of architectures>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Evolutions of a Monolith that result in Layers](<Evolutions of a Monolith that result in Layers>) \>\> |
| --- | --- | --- |