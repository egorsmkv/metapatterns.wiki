Unique evolutions of a [*Sandwich*](<Sandwich>) involve the system’s domain logic or its topology:

- The [*domain\-level*](<Layers#domain-business-rules-or-model>) *services* are independent enough to be easily added or removed\.
- In most cases they share technologies, allowing for splitting or merging of the services\.
- If the services are found to be strongly coupled, they can be merged into a monolithic layer, likely to be subdivided in a better way later on\.
- Alternatively, the subdomains can be further decoupled\.


## Add or remove a domain\-level service

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Sandwich%20add%20remove%20Service.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Sandwich%20add%20remove%20Service.png" alt="One of the domain-level services is removed and another one is added." loading="lazy" width=100%/>
</a>
</div>

<ins>Patterns</ins>: [Sandwich](<Sandwich>)\.

<ins>Goal</ins>: maintain effective development\.

<ins>Prerequisite</ins>: a new subdomain emerges or an old one becomes obsolete\.

Though the *Sandwich* architecture allows for subdomains to be pretty independent in their logic, you should update your system’s high\-level structure whenever there are drastic changes in the domain knowledge or functional requirements\. Creation or deletion of a component often means forming or disbanding a team \(see [*Inverse Conway Maneuver*](https://martinfowler.com/bliki/ConwaysLaw.html)\)\.

<ins>Pros</ins>: 

- The system architecture is clear as it follows the domain knowledge\.
- The development teams remain narrowly specialized, thus effective\.
- Dead domain\-level code is easily identified and removed\.


<ins>Cons</ins>: 

- You may need to update your database schema\.
- A newly established team takes time to learn its area of responsibility, while disbanding an old team disrupts almost everyone on the project\.


## Split or merge domain\-level services

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Sandwich%20split%20merge%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Sandwich%20split%20merge%20Services.png" alt="One domain-level service is split in half while two other services are merged together." loading="lazy" width=100%/>
</a>
</div>

<ins>Patterns</ins>: [Sandwich](<Sandwich>)\.

<ins>Goal</ins>: maintain effective development\.

<ins>Prerequisite</ins>: business requirements gradually diverge from your original vision\.

[Ideally](<Modules and complexity#coupling-and-cohesion>), each service should be kept cohesive, while the services should be decoupled from each other\. However, business likes to mess up your plans\. If you ignore the results, your teams will be slowed down by mutual dependencies or become overburdened by the size of the components which they maintain\. Therefore restructure both the system and teams once the divergence between the domain knowledge and system architecture starts to negatively impact development\.

> If an architecture is misaligned with the domain which it models, some components implement functions which don’t properly belong to them while others need a lot of help from their neighbors\. There are many dependencies between components which both increase complexity \(you cannot develop a component without knowing other components\) and slow down the system \(calls between components tend to be inefficient\)\.

<ins>Pros</ins>: 

- The system architecture is realigned with the domain knowledge\.
- System components remain cohesive inside and decoupled from each other\.
- The development teams are narrowly specialized, thus effective\.


<ins>Cons</ins>: 

- You will have to update the database schema and integration logic \(use cases\)\.
- Splitting or merging teams disrupts them\.


## Merge all the domain\-level services together

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Sandwich%20to%20Layers.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Sandwich%20to%20Layers.png" alt="The entire domain layer is merged, resulting in Layers." loading="lazy" width=100%/>
</a>
</div>

<ins>Patterns</ins>: [Layers](<Layers>)\.

<ins>Goal</ins>: improve the system performance and, possibly, development efficiency\.

<ins>Prerequisite</ins>: the project is small but found to be strongly coupled\.

Often the project grows in an unexpected manner\. If you see that the domain\-level services interact intensely, that likely means that you chose a wrong architecture\. Revert to *Layers* to remove the artificial interfaces\. You may also consider merging the domain\-level teams if there are not too many people in them\.

<ins>Pros</ins>: 

- Less indirection and boilerplate code\.
- Improved performance which can be further optimized\.


<ins>Cons</ins>: 

- Now all the teams face higher system complexity\.
- The teams will share the codebase which means a high level of interdependency\.


## Subdivide both shared layers

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Sandwich%20to%20Layered%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Sandwich%20to%20Layered%20Services.png" alt="The integration and data layers are divided into subdomains, producing Three-Layered Services." loading="lazy" width=100%/>
</a>
</div>

<ins>Patterns</ins>: [Three\-Layered Services](<Layered Services#orchestrated-three-layered-services>) \([Layered Services](<Layered Services>)\)\.

<ins>Goal</ins>: fine\-grained scalability, database performance optimization, limited fault tolerance\.

<ins>Prerequisite</ins>: the subdomains are loosely coupled in both use cases and data\.

It is natural to divide a *Sandwich* into [*Services*](<Services>), but only if your domain is not [data\-centric](<Programming and architectural paradigms#procedural-data-centric-paradigm--shared-data>) \(built around a [*Shared Repository*](<Shared Repository>)\) and your use cases are not too complex \(requiring an [*Orchestrator*](<Orchestrator>)\)\.

<ins>Pros</ins>: 

- Independent scaling and deployment of the services\.
- Database technologies can be chosen on a per service basis\.
- Simpler application and database components\.
- Limited fault tolerance – if one of the services fails, others may still respond to clients\.


<ins>Cons</ins>: 

- Complex use cases are hard to implement or debug\.
- Poor latency for use cases that involve multiple subdomains\.
- Any coupling in the data impairs performance and increases costs\.
- Now you’ll have much more work for your DevOps\.


| \<\< [Evolutions of an Orchestrator](<Evolutions of an Orchestrator>) | ^ [Evolutions of architectures](<Evolutions of architectures>) ^ | [Format of a metapattern](<Format of a metapattern>) \>\> |
| --- | --- | --- |