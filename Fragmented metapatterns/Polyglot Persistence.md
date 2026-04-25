<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Polyglot%20Persistence.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Polyglot%20Persistence.png" alt="A diagram for Services with Polyglot Persistence, in abstractness-subdomain-sharding coordinates." loading="lazy" width=100%/>
</a>
</div>

*Unbind your data\.* Use multiple specialized databases\.

<ins>Known as:</ins> Polyglot Persistence\.

<ins>Structure:</ins> A layer of data services used by higher\-level components\.

<ins>Type:</ins> Extension component, derived from [*Shared Repository*](<Shared Repository>)\.

| *Benefits* | *Drawbacks* |
| --- | --- |
| Performance is fine\-tuned for various data types and use cases | The peculiarities of each database need to be learned |
| Less load on each database | Muсh more work for the DevOps team |
| The databases may satisfy conflicting forces | More points of failure in the system |
|  | Consistency is hard or slow to achieve |

<ins>References:</ins> The [original](https://martinfowler.com/bliki/PolyglotPersistence.html) and closely related [CQRS](https://martinfowler.com/bliki/CQRS.html) articles from Martin Fowler, chapter 7 of \[[MP](<Books referenced#mp>)\], chapter 11 of \[[DDIA](<Books referenced#ddia>)\] and much information dispersed all over the Web\.

You can choose a dedicated technology for each kind of data or pattern of data access in your system\. That improves performance \(as each database engine is optimized for a few use cases\), distributes load between the databases, and may solve conflicts between forces \(like when you need both low latency and large storage\)\. However, you’ll likely have to hire several experts to get the best use of and to support the multiple databases\. Moreover, having your data spread over multiple databases makes it the application’s responsibility to keep the data in sync \(by implementing some kind of distributed transactions or making sure that the clients don’t get stale data\)\.

### Performance

*Polyglot Persistence* aims at improving performance through the following means:

- Optimize for [specific data use cases](#specialized-databases)\. It is impossible for a single database to be good at everything\.
- Redirect read traffic to [read\-only database *replicas*](#read-only-replicas)\. The write\-enabled *leader* database then processes only the write requests\.
- [*Cache* any frequently used data](#database-cache-cache-aside) in a fast in\-memory database to let the majority of client requests be served without hitting the slower persistent storage\.
- Build a [*view* of the states of other services](#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh) in the system to avoid querying them\.
- Maintain an external [*index*](#external-search-index) or [*Memory Image*](#memory-image-materialized-view) for use with tasks that don’t need the history of changes\.
- [Purge old data](#historical-data-data-archiving) to a slower storage\.
- Store read\-only sequential [data as files](#data-file-content-delivery-network-cdn), often close to the end users who download them\.


Read\-write separation introduces a [replication lag](https://medium.com/@Ian_carson/replication-lag-82c736081e32) which is a pain when data consistency is important for the system’s clients\.

### Dependencies

In general, each service depends on all of the databases which it uses\. There may also be an additional dependency between the databases if they share a dataset \(one or more databases are derived\)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/PolyglotPersistence.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/PolyglotPersistence.png" alt="The business logic depends on every database. A derived database depends on its data source." loading="lazy" width=100%/>
</a>
</div>

### Applicability

*Polyglot Persistence* <ins>helps</ins>:

- *High load and low latency projects\.* [*Specialized Databases*](#specialized-databases) shine when given fitting tasks\. [*Caching*](#database-cache-cache-aside) and [*Read\-Only Replicas*](#read-only-replicas) take the load off the main database\. [*External Search Indices*](#external-search-index) save the day\.
- *Event sourcing\.* [*Materialized Views*](#memory-image-materialized-view) maintain the current states of the system’s components\.
- *Conflicting forces*\. An instance of a stateless service inherits many of the qualities of the database which it accesses for any given request it is processing\. When there are several databases, the qualities of a service instance may vary from request to request,depending on which database is involved\.


*Polyglot Persistence* may <ins>harm</ins>:

- *Small projects\.* Properly setting up and maintaining multiple databases is not that easy\.
- *High availability*\. Each database which your system uses will tend to fail in its own crazy way\.
- *User experience*\. For systems with read\-write database separation the replication lag between the databases will make you [choose](https://medium.com/@Ian_carson/replication-lag-82c736081e32) between reading changes from the *leader* \(write database\), adding synchronization code to your application to wait for the read database to be updated, and risking returning outdated results to the users\.


### Relations

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Polyglot%20Persistence.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Polyglot%20Persistence.png" alt="Polyglot Persistence for Monolith, Layers, Shards, and Services." loading="lazy" width=100%/>
</a>
</div>

*Polyglot Persistence*:

- Extends [*Monolith*](<Monolith>), [*Shards*](<Shards>), [*Layers*](<Layers>), or [*Services*](<Services>)\.
- Is derived from [*Layers*](<Layers>) \(persistence layer\) or [*Shared Repository*](<Shared Repository>)\.
- Variants with derived databases have an aspect of [*Pipeline*](<Pipeline>) and are closely related to [*CQRS*](<Layered Services#command-query-responsibility-segregation-cqrs>)\.


## Examples with independent storage

Many cases of *Polyglot Persistence* use multiple datastores just because there is no single technology that matches all the application’s needs\. The databases used are filled with different subsets of the system’s data:

- Each service may have its own private data when [another dataset is shared](#private-and-shared-databases)\.
- [Specialized databases](#specialized-databases) that differ in storage and analytical technologies may be used\.
- Many kinds of data can be [stored as files](#data-file-content-delivery-network-cdn)\. 


### Private and Shared Databases

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20Private%20and%20Shared.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20Private%20and%20Shared.png" alt="A subset of data shared between shards and between services." loading="lazy" width=100%/>
</a>
</div>

If several services or shards become coupled through a subset of the system’s data, that subset can be put into a separate database which is accessible to all the participants\. All the other data remains private to the [shards](<Shards>) or [services](<Services>)\.

### Specialized Databases

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20Specialized.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20Specialized.png" alt="A service which uses both SQL and NoSQL databases." loading="lazy" width=100%/>
</a>
</div>

Databases [vary in their optimal use cases](https://www.jamesserra.com/archive/2015/07/what-is-polyglot-persistence/)\. You can employ several different databases to achieve the best performance for each kind of data that you persist\.

### Data File, Content Delivery Network \(CDN\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20File%20Storage.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20File%20Storage.png" alt="A backend reads page templates while a frontend reads content from a content delivery network." loading="lazy" width=100%/>
</a>
</div>

Some data is happy to stay in files\. Web frameworks load web page templates from OS files and store images and videos in a *Content Delivery Network* \(*CDN*\) which replicates the data all over the world so that each user downloads the content from the nearest server \(which is faster and cheaper\)\.

## Examples with derived storage

In other cases there is a single writable database \(*system of record* \[[DDIA](<Books referenced#ddia>)\]\) which is the main *source of truth* from which the other databases are derived\. The primary reason to use several databases is to [relieve the main database of read requests](#read-only-replicas) and maybe support some additional qualities: special kinds of queries, aggregation for [*materialized*](#memory-image-materialized-view) and [*CQRS views*](#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh), full text search for [*text indices*](#external-search-index), huge dataset size for [*historical data*](#historical-data-data-archiving) or low latency for an [*in\-memory cache*](#database-cache-cache-aside)\.

The updates to the derived databases may come from:

- the main database as [*Change Data Capture*](https://www.dremio.com/wiki/change-data-capture/) \(*CDC*\) \[[DDIA](<Books referenced#ddia>)\] \(a log of changes\),
- the application after it changes the main database \(see caching strategies below\),
- another service as *event stream* \[[DDIA](<Books referenced#ddia>), [MP](<Books referenced#mp>)\],
- a dedicated *indexer* that periodically crawls the main database or web site\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20Derived%20Storage.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20Derived%20Storage.png" alt="A derived database is fed data from the main database, from an indexer which scans the main database, from application events, or from events originating with another service." loading="lazy" width=100%/>
</a>
</div>

### Read\-Only [Replicas](<Shards#persistent-copy-replica>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Read-only%20Replica.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Read-only%20Replica.png" alt="An instance of a backend writes to a leader database which streams updates to database replicas. Other backend instances read from the replicas." loading="lazy" width=75%/>
</a>
</div>

Multiple instances of the database are deployed and one of them is the *leader* \[[DDIA](<Books referenced#ddia>)\] instance which processes all writes to the system’s data\. The changes are then replicated to the other instances \(via [*Change Data Capture*](https://www.dremio.com/wiki/change-data-capture/) \(*CDC*\)\) which are used for read requests\. Distributing workload over multiple instances increases maximum read throughput which the system is capable of, as the database is usually the system’s bottleneck\. Having several running [*replicas*](<Shards#persistent-copy-replica>) greatly improves reliability and allows for nearly instant recovery of database failures as any replica may quickly be promoted to the leader role to serve write traffic\.

### Database [Cache](<Proxy#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache>), Cache\-Aside

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Cache-Aside.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Cache-Aside.png" alt="A cache hit only reads from the cache; a cache miss reads from the cache, reads from the database, and writes to the cache; a write writes to the database and to the cache." loading="lazy" width=84%/>
</a>
</div>

Database queries are resource\-heavy while databases scale only to a limited extent\. That means that a highly loaded system benefits from bypassing its main database with as many queries as possible, that is usually achieved by storing recent queries and their results in an in\-memory database \([*Cache\-Aside*](https://www.enjoyalgorithms.com/blog/cache-aside-caching-strategy)\)\. Each incoming query is first looked for in the fast cache, and if it is found then you are lucky to get the result immediately without having to consult the main database\.

Keeping the cache consistent with the main database is the hard part\. There are quite a few strategies \(some of them treat the [cache as a *Proxy*](<Proxy#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache>) for the database\): [write\-through](https://www.enjoyalgorithms.com/blog/write-through-caching-strategy), [write\-behind](https://www.enjoyalgorithms.com/blog/write-behind-caching-pattern), [write\-around](https://www.enjoyalgorithms.com/blog/write-around-caching-pattern) and [refresh\-ahead](https://www.enjoyalgorithms.com/blog/refresh-ahead-caching-pattern)\.

### Memory Image, Materialized View

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Memory%20Image.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Memory%20Image.png" alt="At startup a service reads from an event store and writes to a memory image. At runtime it reads from the memory image and updates both the memory image and event store." loading="lazy" width=100%/>
</a>
</div>

*Event sourcing* \(of [*Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>) or [*Microservices*](<Services#microservices>)\) is all about changes\. A service persists only *changes* to its data instead of the *current* data\. As a result, the service needs to aggregate its history into a [*Memory Image*](https://martinfowler.com/bliki/MemoryImage.html) \(*Materialized View* \[[DDIA](<Books referenced#ddia>)\]\) by loading a snapshot and replaying any further events to rebuild its current state \(which other architectural styles store in databases\) and start operating\.

### Reporting Database, CQRS View Database, Event\-Sourced View, Source\-Aligned \(Native\) Data Product Quantum \(DPQ\) of [Data Mesh](<Pipeline#data-mesh>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Reporting%20DB%20and%20CQRS%20View.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Reporting%20DB%20and%20CQRS%20View.png" alt="A service reads from a CQRS view which aggregates updates streamed by another service. An analyst queries a reporting database which aggregates a stream of events from the main database." loading="lazy" width=100%/>
</a>
</div>

It is common wisdom that a database is good for either *OLTP* \(transactions\) or *OLAP* \(queries\)\. Here we have two databases: one optimized for commands \(write traffic protected with transactions\) and another one for complex analytical queries\. The databases differ at least in schema \(OLAP schema is optimized for queries\) and often vary in type \(e\.g\. SQL vs NoSQL\)\.

A [*Reporting Database*](https://martinfowler.com/bliki/ReportingDatabase.html) \(or *Source\-Aligned \(Native\) Data Product Quantum* of [*Data Mesh*](<Pipeline#data-mesh>) \[[SAHP](<Books referenced#sahp>)\]\) derives its data from a write\-enabled database in the same subsystem \(service\) while a *CQRS View* \[[MP](<Books referenced#mp>)\] or *Event\-Sourced View* \[[DEDS](<Books referenced#deds>)\] is fed a stream of events from another service from which it filters the data relevant to its owner\. This way a *CQRS View* lets its owner service query \(its replica of\) the data that originally belonged to other services\.

### Query Service, [Front Controller](<Orchestrator#inexact-front-controller>), Data Warehouse, Data Lake, Aggregate Data Product Quantum \(DPQ\) of [Data Mesh](<Pipeline#data-mesh>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Query%20Service.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Query%20Service.png" alt="Several services both stream updates and query data from a shared query service." loading="lazy" width=100%/>
</a>
</div>

A *Query Service* \[[MP](<Books referenced#mp>)\] \(or *Aggregate Data Product Quantum* of [*Data Mesh*](<Pipeline#data-mesh>) \[[SAHP](<Books referenced#sahp>)\]\) subscribes to events from several full\-featured services and aggregates them into its database, making it a [*CQRS View*](#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh) of several services or even the whole system\. If any other service or a data analyst needs to process data which belongs to multiple services, it retrieves it from the *Query Service* which has already joined the data streams and represents the join in a convenient way\.

A [*Front Controller*](<Orchestrator#inexact-front-controller>) \[[SAHP](<Books referenced#sahp>) [but not](<Ambiguous patterns#front-controller>) [PEAA](<Books referenced#peaa>)\] is a *Query Service* embedded in the first \(user\-facing\) service of a [*Pipeline*](<Pipeline>)\. It collects status updates from downstream components of the *Pipeline* to track the state of every request being processed by the *Pipeline*\.

*Data Warehouse* \[[SAHP](<Books referenced#sahp>)\] and *Data Lake* \[[SAHP](<Books referenced#sahp>)\] are *analytical* databases that connect directly to and import all the data from the *operational* \(main\) databases of all the system’s services\. A *Data Warehouse* translates the imported data into its own unified schema while a *Data Lake* stores the imported data in its original formats\.

### External Search Index

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Search%20Index.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Search%20Index.png" alt="An external index receives events from the main datastore. A service queries the external index to find ids of specific records which it later reads from the main database." loading="lazy" width=100%/>
</a>
</div>

Some domains require a kind of search which is not naturally supported by ordinary database engines\. Full text search, especially [NLP](https://en.wikipedia.org/wiki/Natural_language_processing)\-enabled, is one such case\. Geospatial data may be another\. If you are comfortable with your main database\(s\), you can set up an *External Search Index* by deploying a product dedicated to the special kind of search that you need and feeding it updates from your main database\.

### Historical Data, Data Archiving

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Historical%20Data.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Historical%20Data.png" alt="A service works with an operational database. An archiver reads from the operational database and writes to an archive. An analyst reads from both the archive and operational database." loading="lazy" width=92%/>
</a>
</div>

It is common to store the history of sales in a database\. However, once a month or two has passed, it is very unlikely that the historical records will ever be edited\. And though they are queried on very rare occasions, like audits, they still slow down your database\. Some businesses offload any data older than a couple of months to a cheaper [*archive storage*](https://www.datacore.com/glossary/what-is-data-archiving/) which does not allow changes to the data and has limited query capabilities in order to keep the main datasets small and fast\.

## Evolutions

*Polyglot Persistence* with derived storage can often be made subject to *CQRS*:

- The service that uses the read and write databases is [split into separate read and write services](<Layered Services#command-query-responsibility-segregation-cqrs>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Polyglor%20Persistence%20-%201.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Polyglor%20Persistence%20-%201.png" alt="The backend layer that uses OLAP and OLTP databases is subdivided into command and query backends, resulting in full-featured Command-Query Responsibility Segregation." loading="lazy" width=100%/>
</a>
</div>

## Summary

*Polyglot Persistence* employs several specialized databases to improve performance, often at the cost of eventual data consistency or implementing transactions in the application\.

| \<\< [Layered Services](<Layered Services>) | ^ [Fragmented metapatterns](<Fragmented metapatterns>) ^ | [Backends for Frontends \(BFF\)](<Backends for Frontends (BFF)>) \>\> |
| --- | --- | --- |