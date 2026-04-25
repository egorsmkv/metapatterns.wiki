[*Pipeline*](<Pipeline>) [inherits its set of evolutions from *Services*](<Services#evolutions>)\. Components can be added, split in two, merged or replaced\. Many systems employ a [*Middleware*](<Middleware>) \(pub/sub or pipeline framework\), [*Shared Repository*](<Shared Repository>) \(which may be a database or file system\) or [*Proxies*](<Proxy>)\.

There are a couple of *Pipeline*\-specific evolutions:

- The first service of the *Pipeline* can be promoted to [*Front Controller*](<Orchestrator#inexact-front-controller>) which tracks status updates for every request it handles\.
- Adding an [*Orchestrator*](<Orchestrator>) turns a [*Pipeline*](<Pipeline>) into [*Services*](<Services>)\. As the high\-level business logic moves to the orchestration layer, the services don’t need to interact directly, the interservice communication channels disappear and the system becomes identical to [*Orchestrated Services*](<Orchestrator>)\.


## Promote a service to Front Controller

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Pipeline%20promote%20Front%20Controller.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Pipeline%20promote%20Front%20Controller.png" alt="The first service of a pipeline subscribes to notifications from other services and thus becomes a Front Controller." loading="lazy" width=100%/>
</a>
</div>

<ins>Patterns</ins>: [Front Controller](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>) \([Polyglot Persistence](<Polyglot Persistence>), [Orchestrator](<Orchestrator>)\), [Pipeline](<Pipeline>) \([Services](<Services>)\)\.

<ins>Goal</ins>: allow for clients to query the state of their requests\.

<ins>Prerequisite</ins>: request processing steps are slow \(may depend on human action\)\.

If request processing steps require heavy calculations or manual action, clients may want to query the status of their requests and analysts may want to see bottlenecks in the *Pipeline*\. Let the first service in the *Pipeline* track the state of all the running requests by subscribing to status notifications from other services\.

<ins>Pros</ins>: 

- The state of each running request is readily available\.


<ins>Cons</ins>: 

- The first service in the pipeline depends on every other service\.


<ins>Further steps</ins>:

- The *Front Controller* may be further promoted to [*Orchestrator*](<Orchestrator>) if there is a need to support many complex scenarios\.


## Add an Orchestrator

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Pipeline%20use%20Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Pipeline%20use%20Orchestrator.png" alt="Adding an orchestrator transforms a pipeline into Orchestrated Services." loading="lazy" width=100%/>
</a>
</div>

<ins>Patterns</ins>: [Orchestrator](<Orchestrator>), [Services](<Services>)\.

<ins>Goal</ins>: support many use cases\.

<ins>Prerequisite</ins>: performance degradation is acceptable\.

When a [*choreographed*](<Choreography>) system is extended with more and more use cases, it is very likely to fall into integration hell where nobody understands how its components interrelate\. Extract the workflow logic into a dedicated service\.

<ins>Pros</ins>: 

- New use cases are easy to add\.
- Complex scenarios are supported\.
- The services don’t depend on each other\.
- There is a single client\-facing team, other teams are not under pressure from the business\.
- It is easier to run actions in parallel\.
- Global scenarios become debuggable\.
- The services don’t need to be redeployed when the high\-level logic changes\.


<ins>Cons</ins>: 

- The number of messages in the system doubles, thus its performance may degrade\.
- The *Orchestrator* may become a development and performance bottleneck or a single point of failure\.


<ins>Further steps</ins>:

- If there are several clients that strongly vary in workflows, you can apply [*Backends for Frontends*](<Backends for Frontends (BFF)>) with an *Orchestrator* per client\.
- If the *Orchestrator* grows too large, it can be [divided](<Orchestrator#variants-by-structure-can-be-combined>) into layers, services or both, the latter option resulting in a [*Top\-Down Hierarchy*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>)\.
- The *Orchestrator* can be [scaled](<Orchestrator#scaled>) and can have its own database\.


| \<\< [Evolutions of Services that add layers](<Evolutions of Services that add layers>) | ^ [Evolutions of architectures](<Evolutions of architectures>) ^ | [Evolutions of a Middleware](<Evolutions of a Middleware>) \>\> |
| --- | --- | --- |