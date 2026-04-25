Not all the layered architectures are equally layered\. A [*Monolith*](<Monolith>) with a [*Proxy*](<Proxy>) or database has already stepped into the realm of [*Layers*](<Layers>) but is far from reaping all of its benefits\. It may continue its journey in a few ways that [were earlier discussed](<Evolutions of a Monolith that result in Layers>) for *Monolith*:

- Employing a *database* \(if you don’t use one\) lets you rely on a thoroughly optimized state\-of\-the\-art subsystem for data processing and storage\.
- [*Proxies*](<Proxy>) are similarly reusable generic modules to be added at will\.
- Implementing an [*Orchestrator*](<Orchestrator>) on top of your system may improve programming experience and runtime performance for your clients\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Layers.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Layers.png" alt="A diagram of calls in a layered system. A single request from a client is translated by an Orchestrator into multiple calls to lower layers." loading="lazy" width=100%/>
</a>
</div>

It is also common to:

- Segregate the business logic into two [*layers*](<Layers>)\.


## Split the business logic into two layers

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20in%20Two.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20in%20Two.png" alt="A backend is subdivided into application and domain layers." loading="lazy" width=100%/>
</a>
</div>

<ins>Patterns</ins>: [Layers](<Layers>)\.

<ins>Goal</ins>: let parts of the business logic vary in qualities, improve the structure of the code\.

<ins>Prerequisite</ins>: the high\-level and low\-level logic are loosely coupled\.

It is often possible to split a backend into [integration](<Layers#application-use-cases-or-integration>) \([orchestration](<Orchestration>)\) and [domain](<Layers#domain-business-rules-or-model>) layers\. That allows for one team to specialize in customer use cases while the other one delves deep into the domain knowledge and infrastructure\.

<ins>Pros</ins>: 

- You get an extra development team\.
- High\-level use cases may be deployed separately from business rules\.
- The layers may diverge in technologies and styles\.
- The code may [become less complex](<Modules and complexity>)\.


<ins>Cons</ins>: 

- There is a small performance penalty\.
- In\-depth debugging becomes harder\.


| \<\< [Evolutions of Shards that share logic](<Evolutions of Shards that share logic>) | ^ [Evolutions of architectures](<Evolutions of architectures>) ^ | [Evolutions of Layers that help large projects](<Evolutions of Layers that help large projects>) \>\> |
| --- | --- | --- |