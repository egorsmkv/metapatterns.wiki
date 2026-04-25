[*Services*](<Services>) work well when each service matches a subdomain and is developed by a single team\. If those premises change, you’ll need to restructure the system:

- A new feature request may emerge outside of any of the existing subdomains, creating a new service\.
- A service may grow too large to be developed by a single team, calling for division\.
- Two services may become so strongly coupled that they fare better when merged together\.
- The entire system may need to be glued back into a [*Monolith*](<Monolith>) if domain knowledge changes or interservice communication strongly degrades performance\.
- Alternatively, coupled services may be clustered into co\-deployed [*Cells*](<Hexagonal Architecture#cell-cluster-domain>) to reduce operational complexity\.


## Add or split a service

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Split.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Split.png" alt="A service is split in half." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Services](<Services>)\.

<ins>Ціль</ins>: get one more team to work on the project, decrease the size of an existing service\.

<ins>Передумова</ins>: there is a loosely coupled \(new or existing\) subdomain that does not have a dedicated service \(yet\)\.

If you need to add a new functionality that does not naturally fit into one of the existing services, you may create a new service and maybe get a new team for it\.

If one of your services has grown too large, you should look for a way to subdivide it \(likely through a [*Sandwich*](<Sandwich>) stage with a shared [*Orchestrator*](<Orchestrator>) and [*database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>)\) to decrease the size and, correspondingly, complexity of its code and get multiple teams to work on the resulting \(sub\)services\. However, that makes sense only if the old service is not highly cohesive – otherwise [the resulting subsystem may be more complex](<Modules and complexity#coupling-and-cohesion>) than the original service\.

<ins>Переваги</ins>:

- You get an extra development team\.
- The complexity of the code decreases \(splitting an existing service\) or does not increase \(adding a new one\)\.
- The new service is independently scalable\.


<ins>Недоліки</ins>:

- You add to the operations complexity by creating a new system component and several inter\-component dependencies\.
- There is a new point of failure, which means that bugs and outages become more likely\.
- Performance \(or at least latency and cost efficiency\) of the system will deteriorate because interservice communication is slow\.
- You may have a hard time debugging use cases that involve both the old and new service\.


## Merge services

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Merge.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Merge.png" alt="Two services are merged." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Services](<Services>), [Monolith](<Monolith>) or [Layers](<Layers>)\.

<ins>Ціль</ins>: accept the coupling of subdomains and improve performance\.

<ins>Передумова</ins>: the services use compatible technologies\.

If you see that several services communicate with each other almost as intensely as they call their internal methods, they probably belong together\.

If your use cases have too high a latency or you pay too much for CPU and traffic, the issue may originate with the interservice communication and merging the services should help\. No services, no pain\.

Alternatively, as domain knowledge changes \[[DDD](<Books referenced#ddd>)\], you may have to merge much of the code together only to subdivide it later along updated subdomain boundaries\. Which means you face [lots of work for no reason](https://martinfowler.com/bliki/MonolithFirst.html)\.

<ins>Переваги</ins>:

- Improved performance\.
- It becomes easy for parts of the merged code to access each other and share data\.
- The new merged *service* or *Monolith* is easier to debug than the original *Services*\.


<ins>Недоліки</ins>:

- The development teams become even more interdependent\.
- There is no good way to vary qualities by subdomain\.
- You lose granular scalability by subdomain\.
- The merged codebase may be too large for comfortable development\.
- If anything fails, everything fails\.


## Cluster services

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Cluster.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Cluster.png" alt="Services are grouped into Cells, reducing their interdependencies." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Cell](<Hexagonal Architecture#cell-cluster-domain>) \([Hexagonal Architecture](<Hexagonal Architecture>), [Services](<Services>)\)\.

<ins>Ціль</ins>: reduce operational complexity, decouple subdomains, and improve performance\.

<ins>Передумова</ins>: there are distinct subdomains\.

When there are too many services, none sees the big picture: which components are involved in a use case and why the system world the way it does\. Moreover, managing tens to hundreds of different services and databases is hard and error\-prone\.

Therefore cluster services that share a subdomain into a co\-deployed cohesive *Cell*\.

<ins>Переваги</ins>:

- Managing ten *Cells* is much easier than a hundred services\.
- More clear and independent subdomains as their interdependencies become explicit\.
- Lower traffic as closely communicating services are now co\-located\.
- Lower data storage requirements as the contents of a *Cell* may [share a database](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>)\.
- No boilerplate code for versioning or [data views](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) inside a *Cell*\.


<ins>Недоліки</ins>:

- The development teams that work on services that belong to a single *Cell* need to synchronize their actions\.
- A *Cell* is usually scaled as a whole\.


<ins>Подальші кроки</ins>:

- Complete *Cell* encapsulation through the use of [*Adapters*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) and [*Ambassador Plugins*](<Plugins#ambassador-plugin-logic-extension>)\.
- Transform any strongly coupled *Cells* into [*Sandwiches*](<Sandwich>)\.


| \<\< [Evolutions of Layers to gain flexibility](<Evolutions of Layers to gain flexibility>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Evolutions of Services that add layers](<Evolutions of Services that add layers>) \>\> |
| --- | --- | --- |