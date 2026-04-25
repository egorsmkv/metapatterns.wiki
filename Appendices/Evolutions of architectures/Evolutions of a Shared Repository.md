Once a database appears, it is unlikely to go away\. I see the following evolutions to improve performance of the data layer:

- [*Shard*](<Shards>) the database\.
- Use [*Space\-Based Architecture*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>) for dynamic scalability\.
- Divide the data into a private database per service\.
- Deploy specialized databases \([*Polyglot Persistence*](<Polyglot Persistence>)\)\.


## Shard the database

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database_%20Shard.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database_%20Shard.png" alt="The shared database is sharded so that each database instance holds a subset of data," loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Sharding](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) \([Shards](<Shards>)\), [Shared Repository](<Shared Repository>), maybe [Sharding Proxy](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>)\.

<ins>Ціль</ins>: increase capacity and performance of the database\.

<ins>Передумова</ins>: the data is shardable \(consists of independent records\)\.

If your database is overloaded and the data which it contains describes independent entities \(users, companies, sales\) you can deploy multiple instances of the database with subsets of the data distributed among them\. You will need to deploy a *Sharding Proxy* or the services will have to find out which database *shard* to access by themselves, likely through hashing the record’s *primary key* \[[DDIA](<Books referenced#ddia>)\]\. There is also a good chance that several smaller tables will have to be replicated to all the shards or moved to a [dedicated *Shared Database*](<Polyglot Persistence#private-and-shared-databases>) \(resulting in [*Polyglot Persistence*](<Polyglot Persistence>)\)\.

Modern distributed databases support sharding out of the box, but an overgrown table may still impact the performance of the database\.

<ins>Переваги</ins>:

- Unlimited scalability\.
- You don’t need to change your database vendor\.
- Failure of a single database instance affects few users\.


<ins>Недоліки</ins>:

- You need to manage many instances of the database\.
- The application or a custom script may have to synchronize shared tables among the instances\.
- There is no way to do joins or run aggregate functions \(such as *sum* or *count*\) over multiple shards – all that logic moves to the services that use the database\.


<ins>Подальші кроки</ins>:

- [*Replicate*](<Shards#persistent-copy-replica>) each shard to improve fault tolerance and possibly read throughput\.
- [*Polyglot Persistence*](<Polyglot Persistence>) or [*CQRS*](<Layered Services#command-query-responsibility-segregation-cqrs>) describe pre\-calculating aggregates into another analytical database \([*Reporting Database*](https://martinfowler.com/bliki/ReportingDatabase.html)\)\.
- [*Space\-Based Architecture*](<Mesh#space-based-architecture>) may be cheaper as it scales dynamically\. However, in its default and highly performant configuration it is prone to write collisions\.


## Use Space\-Based Architecture

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Space-Based%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Space-Based%20Architecture.png" alt="The shared database is migrated to a Data Grid, resulting in Space-Based Architecture" loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Space\-Based Architecture](<Mesh#space-based-architecture>) \([Mesh](<Mesh>), [Shared Repository](<Shared Repository>)\)\.

<ins>Ціль</ins>: scale throughput of the database dynamically\.

<ins>Передумова</ins>: data collisions are acceptable\.

*Space\-Based Architecture* \(SBA\) duplicates contents of a persistent database to a distributed in\-memory *cache* co\-located with the services managed by the *SBA*’s *Middleware*\. That makes most database access operations very fast unless one needs to avoid write collisions\. The [*Mesh Middleware*](<Mesh#space-based-architecture>) autoscales both the services and the associated data cache under load, granting nearly perfect scalability\. However, this architecture is costly because of the amount of traffic and CPU time spent on replicating data between the *Mesh nodes*\.

<ins>Переваги</ins>:

- Nearly unlimited dynamic scalability\.
- Off\-the\-shelf solutions are available\.
- Very high fault tolerance\.


<ins>Недоліки</ins>:

- Choose one: data collisions or poor performance\.
- Low latency is guaranteed only when the entire dataset fits in the memory of a node\.
- High operational cost because the nodes will send each other lots of data\.
- No support for analytical queries\.


## Move the data to private databases of services

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Services.png" alt="The shared database is split into databases dedicated to subdomains, resulting in Layered Services." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Services](<Services>) or [Shards](<Shards>), [Layers](<Layers>)\.

<ins>Ціль</ins>: decouple the services or shards, remove the performance bottleneck \(*Shared Database*\)\.

<ins>Передумова</ins>: the domain data is weakly coupled\.

If the data clearly follows subdomains, it may be possible to subdivide it accordingly\. The services will become [*choreographed*](<Choreography>) \(or [*orchestrated*](<Orchestration>) if they have an [*integration layer*](<Orchestrator>)\) instead of communicating through the [shared data](<Shared data>)\.

<ins>Переваги</ins>:

- The services become independent in their persistence and data processing technologies\.
- Performance of the *data layer*, which tends to limit the scalability of the system, will likely improve thanks to the use of smaller specialized databases\.


<ins>Недоліки</ins>:

- The communication between the services and the synchronization of their data becomes a major issue\.
- Joins of the data from different subdomains will not be available\.
- Costs are likely to increase because of data transfer and duplication between the services\.
- You will have to administrate multiple databases\.


<ins>Подальші кроки</ins>:

- [*CQRS Views*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) or a [*Query Service*](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>) help a service access and join data that belongs to other services\.


## Deploy specialized databases

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Polyglot%20Persistence.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Polyglot%20Persistence.png" alt="The shared database is migrated to specialized databases." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Polyglot Persistence](<Polyglot Persistence>)\.

<ins>Ціль</ins>: improve performance and maybe fault tolerance of the data layer\.

<ins>Передумова</ins>: there are diverse data types or patterns of data access\.

It is very likely that you can either use [*specialized databases*](<Polyglot Persistence#specialized-databases>) for various data types or deploy [*read\-only replicas*](<Polyglot Persistence#read-only-replicas>) of your data for queries\.

<ins>Переваги</ins>:

- You can choose one of the many specialized databases available on the market\.
- There is a good chance to significantly improve performance\.
- Replication improves fault tolerance of your data layer\.


<ins>Недоліки</ins>:

- It may take effort to learn the new technologies and use them efficiently\.
- Someone needs to see to the new database\(s\)\.
- You’ll likely need to work around *replication lag* \[[MP](<Books referenced#mp>)\]\.


| \<\< [Evolutions of a Middleware](<Evolutions of a Middleware>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Evolutions of a Proxy](<Evolutions of a Proxy>) \>\> |
| --- | --- | --- |