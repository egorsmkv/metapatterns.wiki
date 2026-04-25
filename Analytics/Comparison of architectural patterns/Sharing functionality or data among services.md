Architectural patterns manifest several ways of sharing functionality or data among their components\. Let’s consider a basic example: calls to two pieces of business logic need to be logged, while the logger is doing something more complex than mere console prints\. The business logic also needs to access a system\-wide counter\.

## Direct call

The simplest way to use a shared functionality \(aspect\) is to call the module which implements it directly\. This is possible if the users and the provider of the aspect reside in the same process, as in a [*Monolith*](<Monolith>) or module\-based \(single application\) [*Layers*](<Layers>)\.

Sharing data inside a process is similar, but usually requires some kind of protection, like an [RW lock](https://en.wikipedia.org/wiki/Readers%E2%80%93writer_lock), around it to serialize access from multiple threads\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-DirectCall.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-DirectCall.png" alt="A logger and counter accessible for direct calls inside a monolith or in an infrastructure layer of Layered Architecture." loading="lazy" width=100%/>
</a>
</div>

## Make a dedicated service

In a distributed system you can place the functionality or data to share into a separate service to be accessed over the network, yielding [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>) for shared utilities or a [*Shared Repository*](<Shared Repository>) / [*Polyglot Persistence*](<Polyglot Persistence>) for shared data\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-DedicatedService.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-DedicatedService.png" alt="A shared logger deployed as a service in Service-Oriented Architecture. A shared counter deployed as a stand-alone shared database in Polyglot Persistence." loading="lazy" width=100%/>
</a>
</div>

## Delegate the aspect

A less obvious solution is [delegating](https://datatracker.ietf.org/doc/html/rfc1925) our needs to another layer of the system\. To continue our example of logging, a [*Proxy*](<Proxy>) may log user requests and a [*Middleware*](<Middleware>) – interservice communication\. In many cases one of these generic components is configurable to record all calls to the methods which we need to log – with no changes to the code\!

In a similar way a service may [behave as a function](<Programming and architectural paradigms#functional-decentralized-streaming-paradigm--choreography>): receive all the data it needs in an input message and send back all its work as an output – and let the database access remain the responsibility of its caller\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-Delegate.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-Delegate.png" alt="Message loggers in a proxy and middleware. A request counter in a gateway of a pipeline." loading="lazy" width=100%/>
</a>
</div>

## Replicate it

Finally, each user of a component can get its own replica\. This is done implicitly in [*Shards*](<Shards>) and explicitly in a [*Service Mesh*](<Mesh#service-mesh>) of [*Microservices*](<Services#microservices>) for libraries or [*Data Grid*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>) of [*Space\-Based Architecture*](<Mesh#space-based-architecture>) for data\.

Another case of replication is importing the same code in multiple services, which happens in [single\-layer *Nanoservices*](<Services#inexact-nanoservices-api-layer>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-Duplicate.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-Duplicate.png" alt="Replicated loggers in each instance of a service in Shards, in code imported by every Nanoservice, and in sidecars of Microservices. A replicated counter in a Data Grid." loading="lazy" width=100%/>
</a>
</div>

## Summary

There are four basic ways to share functionality or data in a system:

- Deploy everything together – messy but fast and simple\.
- Place the component in question into a shared service to be accessed over the network – slow and less reliable\.
- Let another layer of the system both implement and use the needed function on your behalf – easy but generic, thus it may not always fit your code’s needs\.
- Make a copy of the component for each of its users – fast, reliable, but the copies are hard to keep in sync\.


| \<\< [Comparison of architectural patterns](<Comparison of architectural patterns>) | ^ [Comparison of architectural patterns](<Comparison of architectural patterns>) ^ | [Pipelines in architectural patterns](<Pipelines in architectural patterns>) \>\> |
| --- | --- | --- |