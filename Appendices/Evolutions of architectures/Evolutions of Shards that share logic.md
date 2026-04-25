Other cases are better solved by extracting the logic that manipulates multiple [*shards*](<Shards>):

- Splitting a [*service*](<Services>) \(as discussed [above](<Evolutions of Shards that share data#split-a-service-with-the-coupled-data>)\) yields a component that represents both shared data and shared logic\.
- Adding a [*Middleware*](<Middleware>) lets the shards communicate with each other without keeping direct connections\. It also may do housekeeping: error recovery, replication, and scaling\.
- A [*Sharding Proxy*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) hides the existence of the shards from clients\.
- An [*Orchestrator*](<Orchestrator>) calls \(or messages\) multiple shards to serve a user request\. That relieves the shards of the need to coordinate their states and actions by themselves\.


## Add a Middleware

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20add%20Middleware.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20add%20Middleware.png" alt="A middleware manages shards and lets them communicate to each other." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Shards](<Shards>), [Middleware](<Middleware>), [Layers](<Layers>)\.

<ins>Ціль</ins>: simplify communication between shards, their deployment, and recovery\.

<ins>Передумова</ins>: many shards need to exchange information, some may fail\.

A *Middleware* transports messages between shards, checks their health and recovers ones which have crashed\. It may manage data replication and deployment of software updates as well\.

<ins>Переваги</ins>:

- The shards become simpler because they don’t need to track each other\.
- There are many good third\-party implementations\.


<ins>Недоліки</ins>:

- Performance may degrade\.
- Components of the *Middleware* are new points of failure\.


## Add a Sharding Proxy

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20add%20Load%20Balancer.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20add%20Load%20Balancer.png" alt="A sharding proxy relieves clients from the need to find the appropriate shard." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Shards](<Shards>), [Sharding Proxy](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) \([Proxy](<Proxy>)\), [Layers](<Layers>)\.

<ins>Ціль</ins>: simplify the code on the client side, hide your implementation from clients\.

<ins>Передумова</ins>: each client connects directly to the shard which owns their data\.

The client application may know the address of the shard which serves it and connect to it without intermediaries\. That is the fastest means of communication, but it prevents you from changing the number of shards or other details of your implementation without updating all the clients, which may be unachievable\. An intermediary may help\.

<ins>Переваги</ins>:

- Your system becomes isolated from its clients\.
- You can put generic aspects into the *Proxy* instead of implementing them in the shards\.
- *Proxies* are readily available\.


<ins>Недоліки</ins>:

- The extra network hop increases latency unless you deploy the *Sharding Proxy* as an [*Ambassador*](<Proxy#on-the-client-side-ambassador>) co\-located with every client, which brings back the issue of client software updates\.
- The *Sharding Proxy* is a single point of failure unless [*replicated*](<Shards#persistent-copy-replica>)\.


## Move the integration logic into an Orchestrator

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20use%20Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20use%20Orchestrator.png" alt="The high-level logic of shards moves to a shared orchestrator which integrates the data stored within and processed by individual shards." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Shards](<Shards>), [Orchestrator](<Orchestrator>), [Layers](<Layers>)\.

<ins>Ціль</ins>: isolate the shards from awareness of each other\.

<ins>Передумова</ins>: the shards are coupled via their high\-level logic\.

When a high\-level scenario uses multiple shards \([*Scatter\-Gather* and *MapReduce*](<Orchestrator#api-composer-remote-facade-gateway-aggregation-composed-message-processor-scatter-gather-mapreduce>) are the simplest examples\), the way to follow is to extract all such scenarios into a dedicated stateless module\. That makes the shards independent of each other\.

<ins>Переваги</ins>:

- The shards don’t have to be aware of each other\.
- The high\-level logic can be written in a high\-level language by a dedicated team\.
- The high\-level logic can be deployed independently\.
- The main code should become much simpler\.


<ins>Недоліки</ins>:

- Latency will increase\.
- The *Orchestrator* becomes a single point of failure with a good chance to corrupt your data\.


<ins>Подальші кроки</ins>:

- [*Shard* or *replicate* the *Orchestrator*](<Orchestrator#scaled>) to support higher load and to remain online if it fails\.
- *Persist* the *Orchestrator* \(give it a dedicated database\) to make sure that it does not leave half\-committed transactions upon failure\.
- *Divide* the *Orchestrator* [into *Backends for Frontends*](<Evolutions of Layers to gain flexibility#divide-the-orchestration-layer-into-backends-for-frontends>) or a [*SOA*\-style layer](<Orchestrator#a-service-per-use-case-soa-style>) if you have multiple kinds of clients or workflows, respectively\.


| \<\< [Evolutions of Shards that share data](<Evolutions of Shards that share data>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Evolutions of Layers that make more layers](<Evolutions of Layers that make more layers>) \>\> |
| --- | --- | --- |