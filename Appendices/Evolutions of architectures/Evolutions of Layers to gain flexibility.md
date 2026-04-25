The last group of evolutions to consider is about making the system more adaptable\. We have [already discussed](<Evolutions of a Monolith that rely on Plugins>) the following evolutions for [*Monolith*](<Monolith>):

- The behavior of the system may be modified through [*Plugins*](<Plugins>)\.
- [*Hexagonal Architecture*](<Hexagonal Architecture>) protects the business logic from dependencies on libraries and databases\.
- [*Scripts*](<Microkernel#interpreter-script-domain-specific-language-dsl>) allow for customization of the system’s logic on a per client basis\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Layers%20-%20Further%202.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Layers%20-%20Further%202.png" alt="Diagrams of Layers with plugins, Layers with scripts, and Hexagonal Architecture with a layered core." loading="lazy" width=100%/>
</a>
</div>

There is also a new evolution that modifies the upper \(orchestration\) layer:

- The *orchestration layer* may be split into [*Backends for Frontends*](<Backends for Frontends (BFF)>) to match the needs of several kinds of clients\.


## Divide the orchestration layer into Backends for Frontends

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Backends%20for%20Frontends.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Backends%20for%20Frontends.png" alt="The application layer is split into Backends for Frontends." loading="lazy" width=100%/>
</a>
</div>

<ins>Patterns</ins>: [Layers](<Layers>), [Backends for Frontends aka BFFs](<Backends for Frontends (BFF)>)\.

<ins>Goal</ins>: let each kind of client get a dedicated development team\.

<ins>Prerequisite</ins>: no high\-level logic is shared between client types\.

It is possible that your system has different kinds of users, e\.g\. buyers, sellers, and admins; or web and mobile applications\. It may be easier to support a separate integration module per kind of client than to keep all the unrelated code together in a single integration layer\.

<ins>Pros</ins>:

- Each kind of client gets a dedicated team which may choose best fitting technologies\.
- You get rid of the single large codebase of the integration layer\.


<ins>Cons</ins>: 

- There is no good way to share code between the *BFFs* \(in [naive implementation](<Orchestrator#monolithic>)\)\.
- There are new components to administer\.


<ins>Further steps</ins>:

- [Evolve the *BFFs*](<Backends for Frontends (BFF)#evolutions>) through adding a shared *layer* or [*Sidecars*](<Proxy#on-the-system-side-sidecar>) for common functionality\.


| \<\< [Evolutions of Layers to improve performance](<Evolutions of Layers to improve performance>) | ^ [Evolutions of architectures](<Evolutions of architectures>) ^ | [Evolutions of Services that restructure services](<Evolutions of Services that restructure services>) \>\> |
| --- | --- | --- |