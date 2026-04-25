There are several ways to improve the performance of a [*layered system*](<Layers>)\. One we have [already discussed](<Evolutions of Shards that share data#use-space-based-architecture>) for [*Shards*](<Shards>):

- [*Space\-Based Architecture*](<Mesh#space-based-architecture>) co\-locates the database and business logic and scales both dynamically\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Space-Based%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Space-Based%20Architecture.png" alt="The database is migrated to a Data Grid, resulting in a scalable Space-Based Architecture." loading="lazy" width=100%/>
</a>
</div>

Others are new here and thus deserve more attention:

- Merging several layers improves latency by eliminating the communication overhead\.
- Scaling some of the layers may improve throughput but degrade latency\.
- [*Polyglot Persistence*](<Polyglot Persistence>) is the name for using multiple specialized databases\.


## Merge several layers

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Merge.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Merge.png" alt="The application and domain layers are merged." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Layers](<Layers>) or [Monolith](<Monolith>)

<ins>Ціль</ins>: improve performance\.

<ins>Передумова</ins>: the layers share programming language, hardware setup and qualities\.

If your system’s development [is finished](<Architecture and product life cycle#death-the-ultimate-release--monolith>) \(no changes are expected\) and you really need that extra 5% performance improvement, then you can try merging everything back into a *Monolith* or a [*3\-Tier*](<Layers#three-tier-architecture>) system \(front, back, data\)\.

<ins>Переваги</ins>:

- Enables aggressive performance optimizations\.
- The system may become easier to debug\.


<ins>Недоліки</ins>:

- The code is frozen – it will be much harder to evolve\.
- Your teams lose the ability to work independently\.


<ins>Подальші кроки</ins>:

- [*Shard*](<Shards>) the entire system\.


## Scale individual layers

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers_%20Shard.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers_%20Shard.png" alt="The application and domain layers are independently sharded." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Layers](<Layers>), [Shards](<Shards>), often [Load Balancer](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) \([Proxy](<Proxy>)\)\.

<ins>Ціль</ins>: scale the system\.

<ins>Передумова</ins>: some layers are [stateless](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) or limited to the [data of a single client](<Shards#temporary-state-create-on-demand-actors>)\.

Multiple instances or layers can be created, with their number and deployment [varying from layer to layer](<Forces, asynchronicity, and distribution#distribution>)\. That may work seamlessly if each instance of the layer which receives an event which can start a use case knows the instance of the next layer to communicate to\. Otherwise you will need a *Load Balancer*\.

<ins>Переваги</ins>:

- Flexible scalability\.
- Better fault tolerance\.
- Co\-deployment with clients is possible\.


<ins>Недоліки</ins>:

- More complex operations \(more parts to keep an eye on\)\.


<ins>Подальші кроки</ins>:

- [*Space\-Based Architecture*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>) scales the data layer\.
- [*Polyglot Persistence*](<Polyglot Persistence>) improves performance of the data layer\.


## Use multiple databases

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Polyglot%20Persistence.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Polyglot%20Persistence.png" alt="The database layer is subdivided into specialized databases, resulting in Polyglot Persistence." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Layers](<Layers>), [Polyglot Persistence](<Polyglot Persistence>)\.

<ins>Ціль</ins>: optimize performance of data processing\.

<ins>Передумова</ins>: there are isolated use cases for or subsets of the data\.

If you have separated *commands* \(write requests\) from *queries* \(read requests\), you can serve the queries with [read\-only replicas](<Polyglot Persistence#read-only-replicas>) of the database while the main database is reserved for the commands\.

If your types of data or data processing algorithms vary, you may deploy several [specialized databases](<Polyglot Persistence#specialized-databases>), each matching a subset of your needs\. That lets you achieve the best performance in widely diverging cases\.

<ins>Переваги</ins>:

- The best performance for all the use cases\.
- Specialized data processing algorithms out of the box\.
- Replication may help with error recovery\.


<ins>Недоліки</ins>:

- Someone will need to learn and administer all those databases\.
- Keeping the databases consistent takes effort and the replication delay may negatively affect UX\.


<ins>Подальші кроки</ins>:

- Serve read and write requests with different backends according to [*Command\-Query Responsibility Segregation \(CQRS\)*](<Layered Services#command-query-responsibility-segregation-cqrs>)\.
- Separate the backend into [*services*](<Services>) which match the already separated databases\.


| \<\< [Evolutions of Layers that help large projects](<Evolutions of Layers that help large projects>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Evolutions of Layers to gain flexibility](<Evolutions of Layers to gain flexibility>) \>\> |
| --- | --- | --- |