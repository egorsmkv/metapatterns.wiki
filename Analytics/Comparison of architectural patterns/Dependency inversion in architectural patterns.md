I am no fan of [*SOLID*](https://en.wikipedia.org/wiki/SOLID) – to the extent of being unable to remember what those five letters mean – thus I was really surprised to notice that one of its principles, namely [*dependency inversion*](https://en.wikipedia.org/wiki/Dependency_inversion_principle), is quite common with architectural patterns, which means that it is way more generic than *OOP* it is promoted for\.

Let’s see how dependency inversion is used on system level\.

## Patterns that build around it

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/DI-1.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/DI-1.png" alt="Plugins depend on the core's SPIs. There are multiple versions of plugins. Adapters of Hexagonal Architecture depend on both the core's SPIs and APIs of the adapted components." loading="lazy" width=100%/>
</a>
</div>

Both [*Plugins*](<Plugins>) and the derived [*Hexagonal Architecture*](<Hexagonal Architecture>) rely on dependency inversion for the same reason – to protect the *core*, which contains the bulk of the code, from variability in the external components it uses\. The *core* operates interfaces \([*SPI*](https://en.wikipedia.org/wiki/Service_provider_interface)s\) which it defines so that it may not care whatever is behind an interface\.

It is the nature of the polymorphic components that distinguishes the patterns:

- [*Plugins*](<Plugins>) allow for small pieces of code, typically contributed by outside developers, to provide customizable parts of the system’s algorithms and decision making\. Oftentimes the core team has no idea of how many diverse plugins will be written for their product\.
- [*Hexagonal Architecture*](<Hexagonal Architecture>) is about breaking dependency of the core on external libraries or services by employing [*adapters*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>)\. Each adapter depends both on the core’s SPI and on the API of the component which it adapts\. As interfaces and contracts vary among vendors and even versions of software, which we want to be interchangeable, we need adapters to wrap the external components to make them look identical to our core\. Besides, [*stub* or *mock*](https://stackoverflow.com/questions/3459287/whats-the-difference-between-a-mock-stub) adapters help develop and test the core in isolation\.


## Patterns that often rely on it

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/DI-2.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/DI-2.png" alt="In an operating system, device drivers depend on the kernel's SPIs. In a hierarchy, child nodes depend on their parent's SPI. Cell-Based Architecture uses adapters to break dependencies between Cells." loading="lazy" width=100%/>
</a>
</div>

A few more metapatterns tend to use this approach to earn its benefits, even though dependency inversion is not among their integral features:

- [*Microkernel*](<Microkernel>), yet another metapattern derived from [*Plugins*](<Plugins>), distributes resources of *providers* among *consumers*\. Polymorphism is crucial for some of its variants, including [*Operating System*](<Microkernel#operating-system>), but may rarely benefit others, such as [*Software Framework*](<Microkernel#software-framework-pluggable-component-framework>)\.
- [*Top\-Down Hierarchy*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>) distributes responsibility over a tree of components\. If the nodes of the tree are polymorphic, they are easier to operate, and there is dependency inversion\. However, in practice, a parent node may often be strongly coupled to the types of its children and access them directly\.
- In another kind of [*Hierarchy*](<Hierarchy>), namely [*Cell\-Based Architecture*](<Hierarchy#in-depth-hierarchy-cell-based-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services>) \(aka *Services of Services*\), each [*Cell*](<Hexagonal Architecture#cell-cluster-domain>) [may employ](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md) a [*Cell Gateway*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) and outbound [*Adapters*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) or [*Ambassador Plugins*](<Plugins#ambassador-plugin-logic-extension>) to isolate its business logic from the environment – just like its parent [*Hexagonal Architecture*](<Hexagonal Architecture>) does for a monolithic core\.


## Patterns that may use it

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/DI-3.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/DI-3.png" alt="Standard APIs are used between frontend and backend, and backend and database. CQRS views and adapters protect a service from dependencies on other services." loading="lazy" width=100%/>
</a>
</div>

Finally, two basic architectures, [*Layers*](<Layers>) and [*Services*](<Services>), may resort to something similar to dependency inversion to decouple their constituents:

- We often see a higher layer to depend on and a lower layer to implement a standardized interface, like POSIX or SQL, to achieve *interoperability* with other implementations \(which is yet another wording for polymorphism\)\.
- A service may follow the concept of [*Hexagonal Architecture*](<Hexagonal Architecture>) by using an [*Anti\-Corruption Layer*](<Services#dependencies>) or [*CQRS Views*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) as [*Adapters*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) that protect it from changes in other system components\.


## Summary

Many architectural patterns employ dependency inversion by adding:

- an *interface* to enable polymorphism of their lower\-level components or 
- [*Adapters*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) to protect a component from changes in its dependencies\.


The two approaches apply in different circumstances:

- If you can enforce your rules of the game on the suppliers of the external components, you merely *define an SPI*, and expect the suppliers to implement and obey it\.
- If the suppliers are independent and it is your side that adapts to their rules, you should *add Adapters* to translate between your lovely SPI and their whimsical APIs\.


| \<\< [Pipelines in architectural patterns](<Pipelines in architectural patterns>) | ^ [Comparison of architectural patterns](<Comparison of architectural patterns>) ^ | [Indirection in commands and queries](<Indirection in commands and queries>) \>\> |
| --- | --- | --- |