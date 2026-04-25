A [*Middleware*](<Middleware>) is unlikely to be removed \(though it may be replaced\) once it is built into a system\. There are few evolutions as a *Middleware* is a third\-party product and is unlikely to be messed with:

- If the *Middleware* in use does not fit the preferred mode of communication between some of your services, there is an option to deploy a second specialized *Middleware*\.
- If several existing systems need to be merged, that is accomplished by adding yet another layer of *Middleware*, resulting in a [*Bottom\-Up Hierarchy \(Bus of Buses\)*](<Hierarchy#bottom-up-hierarchy-bus-of-buses-network-of-networks>)\.


## Add a secondary Middleware

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Middleware%20add%20Middleware.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Middleware%20add%20Middleware.png" alt="A specialized middleware added to a system that already has a generic middleware." loading="lazy" width=100%/>
</a>
</div>

<ins>Patterns</ins>: [Middleware](<Middleware>)\.

<ins>Goal</ins>: support specialized communication between [scaled](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) services\.

<ins>Prerequisite</ins>: the system relies on a *Middleware* for scaling\.

If the current *Middleware* is too generic for the system’s needs, you can add another one for specialized communication\. The new *Middleware* does not manage the instances of the services\.

<ins>Pros</ins>: 

- Supports specialized communication with no need to write code for tracking the instances of services\.


<ins>Cons</ins>: 

- You still need to notify the new *Middleware* when an instance of a service is created or dies\.
- There is an extra component to administer\.


## Merge two systems by building a Bottom\-Up Hierarchy

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Middleware%20to%20Bus%20of%20Buses.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Middleware%20to%20Bus%20of%20Buses.png" alt="A low-level middleware interconnects several higher-level middlewares." loading="lazy" width=100%/>
</a>
</div>

<ins>Patterns</ins>: [Bottom\-up Hierarchy](<Hierarchy#bottom-up-hierarchy-bus-of-buses-network-of-networks>) \([Hierarchy](<Hierarchy>), [Middleware](<Middleware>)\)\.

<ins>Goal</ins>: integrate two systems without a heavy refactoring\.

<ins>Prerequisite</ins>: both systems use *Middleware*s\.

If we cannot change the way each subsystem’s services use its *Middleware*, we should add a new *Middleware* to connect the existing *Middleware*s\.

<ins>Pros</ins>: 

- No need to touch anything in the existing services\.


<ins>Cons</ins>: 

- Performance suffers from the double conversion between protocols\.
- There is a new component to fail \(miserably\)\.


| \<\< [Evolutions of a Pipeline](<Evolutions of a Pipeline>) | ^ [Evolutions of architectures](<Evolutions of architectures>) ^ | [Evolutions of a Shared Repository](<Evolutions of a Shared Repository>) \>\> |
| --- | --- | --- |