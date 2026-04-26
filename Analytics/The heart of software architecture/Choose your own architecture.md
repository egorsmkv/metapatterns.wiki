Тепер, коли ми побачили патерни, розкладені на decoupling і cohesion, можна спробувати реконструювати архітектуру на основі потреб вашого проєкту\.

## Розмір проєкту

Очікуваний розмір проєкту — один із головних визначників його архітектури, бо і перерослі компоненти, і надмірна фрагментація шкодять розробці й супроводу\. Помірна кількість компонентів помірного розміру — бажана зона комфорту\.

Тому задача на один день, імовірно, буде [*monolithic*](<Monolith>), людино\-місяць роботи потребує [*layering*](<Layers>), а все більше вимагає принаймні часткового поділу на *subdomain* [*modules*](<Services#synchronous-modules-modular-monolith-modulith>) або [*services*](<Services#distributed-services-service-based-architecture-space-based-architecture-microservices>)\. Дуже великі проєкти можуть потребувати подальшого поділу в [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>) \(*SOA*\) або [*Cell\-Based Architecture*](<Hierarchy#in-depth-hierarchy-cell-based-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services>) \(різновид [*Hierarchy*](<Hierarchy>)\)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Size-1.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Size-1.png" alt="Діаграми Monolith, Layers, Services, Service-Oriented Architecture і Cell-Based Architecture." loading="lazy" width=100%/>
</a>
</div>

Будь\-який inherent decoupling у вашому домені — ще один фактор для initial design\. Наприклад, layer із [*domain* logic](<Layers#domain-business-rules-or-model>) дуже ймовірно містить independent subdomains, які природно утворюють modules або services майже без development або runtime cost \(див\. [*Sandwich*](<Sandwich>)\)\. Так само [*Top\-Down Hierarchy*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>) добре підходить для hierarchical domain\. Домен, побудований навколо покрокової обробки даних або events, можна моделювати як [*Pipeline*](<Pipeline>), що є дуже flexible architectural style\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Size-2.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Size-2.png" alt="Діаграми Sandwich, Top-Down Hierarchy і Pipeline." loading="lazy" width=100%/>
</a>
</div>

Кількість команд, з якою ви починаєте проєкт, також важлива\. Щоб команди були максимально ефективними, вони мають бути майже незалежними\. Оскільки кожна команда отримує ownership одного або двох компонентів, потрібно переконатися, що архітектура має достатньо modules або services для спеціалізації команд, бо все shared, ймовірно, стане bottleneck\. Наприклад, важко залучити понад 3 команди з [*layered architecture*](<Layers>), бо в будь\-якій системі є лише обмежена кількість layers\. Тому велика кількість команд явно натякає на [*Services*](<Services>), [*Pipeline*](<Pipeline>), [*SOA*](<Service-Oriented Architecture (SOA)>) або [*Hierarchy*](<Hierarchy>)\.

Якщо не всі команди доступні з першого дня, все одно бажано спочатку встановити межі компонентів для перспективної кількості команд, бо поділ уже реалізованого компонента — жахливий досвід\. Однак зараз може бути [легше й безпечніше](https://martinfowler.com/bliki/MonolithFirst.html) лишити всі компоненти працювати в одному процесі \(як [*modules*](<Services#asynchronous-modules-modular-monolith-modulith-embedded-actors>)\), щоб уникнути overhead distribution і мати менше проблем із переміщенням фрагментів коду за потреби \(бо нові вимоги часто висміюють початковий дизайн\)\. Ви маєте бути здатні перетворити *modules* на [*services*](<Services#distributed-services-service-based-architecture-space-based-architecture-microservices>) помірними зусиллями, коли це стане imperative\.

## Особливості домену

Ми вже бачили вище, що hierarchical або pipelined domains уможливлюють відповідні архітектури\. Але це ще не все\.

Іноді ви очікуєте багато складних сценаріїв використання, які не можна зіставити з піддоменами, бо кожен сценарій залучає кілька компонентів і тому розповзається по всій системі\. Зазвичай глобальні сценарії використання збирають у виділеному компоненті — [*Orchestrator*](<Orchestrator>)\. А якщо *Orchestrator* виходить з\-під контролю, його [ділять](<Orchestrator#variants-by-structure-can-be-combined>) на layers або services\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Features-1.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Features-1.png" alt="Діаграми Services with: monolithic orchestrator, Backends for Frontends, orchestrator per use case, hierarchical orchestrator і layered orchestrator." loading="lazy" width=100%/>
</a>
</div>

Інші системи побудовані навколо даних\. Їх не можна розділити на private databases, бо майже кожному сервісу потрібен доступ до цілого, що вимагає [*Shared Repository*](<Shared Repository>) або високопродуктивної [*Space\-Based Architecture*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Features-2.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Features-2.png" alt="Діаграми Services with shared database і Space-Based Architecture." loading="lazy" width=100%/>
</a>
</div>

Коли ви переходите до distributed, ймовірно використаєте [*Middleware*](<Middleware>) для централізації комунікації між сервісами\. І матимете різні [*Proxies*](<Proxy>), як\-от [*Firewall*](<Proxy#firewall-api-rate-limiter-api-throttling>), [*Reverse Proxy*](<Proxy#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway>) і [*Response Cache*](<Proxy#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache>)\. Можна навіть розгорнути *Proxy* для кожного виду клієнта, якщо клієнти відрізняються протоколами, отримавши [*Backends for Frontends*](<Backends for Frontends (BFF)>) \(*BFF*\)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Features-3.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Features-3.png" alt="Діаграми Services with middleware, Services with proxy і Backends for Frontends." loading="lazy" width=100%/>
</a>
</div>

## Продуктивність у середовищі виконання

Крім того, є нефункціональні вимоги, як\-от продуктивність і fault tolerance\.

Високий throughput досягається [*sharding*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) або [*replicating*](<Shards#persistent-copy-replica>) вашої бізнес\-логіки або навіть даних\. Sharding також допомагає обробляти величезні datasets, тоді як replication покращує fault tolerance\. [*Space\-Based Architecture*](<Sandwich#space-based-architecture>) replicates увесь dataset in memory для faster access\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-1.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-1.png" alt="Діаграми stateless instances with load balancer and shared database, shards behind sharding proxy, and replicas behind load balancer." loading="lazy" width=100%/>
</a>
</div>

Або можна використати кілька спеціалізованих баз даних \([*Polyglot Persistence*](<Polyglot Persistence>)\) чи перепроєктувати highly loaded частину системи як self\-scaling [*Pipeline*](<Pipeline>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-2.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-2.png" alt="Діаграми Services with Polyglot Persistence і Cell with scaled pipeline." loading="lazy" width=100%/>
</a>
</div>

Масштабованість за нерівномірного навантаження досягається через [*Function as a Service*](<Services#single-function-faas-nanoservices>) \(*Nanoservices*\), [*Service\-Mesh*](<Mesh#service-mesh>)\-based [*Microservices*](<Services#microservices>) і, більшою мірою, [*Space\-Based Architecture*](<Mesh#space-based-architecture>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-3.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-3.png" alt="Діаграми scaled single-layer Nanoservices, Microservices і processing units Space-Based Architecture." loading="lazy" width=100%/>
</a>
</div>

Fault tolerance потребує [*replicas*](<Shards#persistent-copy-replica>) кожного компонента, включно з базами даних, в ідеалі через кілька датацентрів\. Якщо ви не такі багаті, задовольніться [*Actors*](<Services#actors>) або [*Mesh*](<Mesh>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-4.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-4.png" alt="Діаграми whole-system replicas of Services with API Gateway, actors running in distributed framework, and peer-to-peer mesh." loading="lazy" width=100%/>
</a>
</div>

Low latency змушує розміщувати спрощену логіку першої відповіді близько до входу, що веде до:

- Родин патернів [*Model\-View\-Presenter*](<Hexagonal Architecture#model-view-presenter-mvp-model-view-adapter-mva-model-view-viewmodel-mvvm-model-1-mvc1-document-view>) або [*Model\-View\-Controller*](<Hexagonal Architecture#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine>) для взаємодії з користувачем\.
- [*Layers*](<Layers>) зі [*strategy injection*](<Layers#performance>) для single hardware input\.
- [*Hierarchy*](<Hierarchy>) для distributed [*control*](<Four kinds of software#control-real-time-hardware-input>) systems, таких як [IIoT](https://en.wikipedia.org/wiki/Industrial_internet_of_things)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-5.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-5.png" alt="Shortcuts in control flow of Model-View-Presenter, Model-View-Controller, Layers optimized through business logic injection, and Top-Down Hierarchy in control system." loading="lazy" width=100%/>
</a>
</div>

## Гнучкість

Якщо продукт потребує кастомізації, обирайте [*Plugins*](<Plugins>)\.

Якщо він має прожити десятиліття, потрібна [*Hexagonal Architecture*](<Hexagonal Architecture>), щоб мати змогу міняти постачальників\.

Якщо ви виступаєте посередником між resource або service providers і consumers, будуйте [*Microkernel*](<Microkernel>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Flexibility-1.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Flexibility-1.png" alt="Діаграми Plugins, Hexagonal Architecture і Microkernel." loading="lazy" width=100%/>
</a>
</div>

Коли команди розробляють сервіси і ви хочете, щоб вони були [менш interdependent](<Indirection in commands and queries>), вставте між ними [*Anticorruption Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), [*Open Host Service*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) або [*CQRS View*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Flexibility-2.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Flexibility-2.png" alt="Діаграми Anticorruption Layer, Open Host Service і CQRS View." loading="lazy" width=100%/>
</a>
</div>

Коли ви побудували велику систему і справді потребуєте ґрунтовної аналітики даних, розгляньте реалізацію [*Data Mesh*](<Pipeline#data-mesh>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Data%20Mesh.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Data%20Mesh.png" alt="Data Mesh будує extra graph services, що stream і process analytical data." loading="lazy" width=100%/>
</a>
</div>

## Кожен домен унікальний

Немає one\-size\-fits\-all\. Embedded projects або single\-player games не мають databases і працюють в одному process\. High Frequency Trading обходить OS kernel, щоб заощадити microseconds\. *Middleware* і distributed databases дбають про quorum і leader election\. Huge\-scale data processing має враховувати [bit flips](https://en.wikipedia.org/wiki/Soft_error)\. Medical device ніколи не повинен crash\. Banks зберігають history forever для external audits\.

Універсальної архітектури немає\. Немає silver bullet pattern\. Patterns — лише tools\. Знайте свої tools і обирайте мудро\.

## Так воно і йде

Архітектура програмного забезпечення лежить lifeless у моїх руках, позбавлена своїх магічних кольорів, *наче мертва ігуана*\.

| \<\< [Деконструкція патернів](<Deconstructing patterns>) | ^ [Серце архітектури програмного забезпечення](<The heart of software architecture>) ^ | [Додатки](<Appendices>) \>\> |
| --- | --- | --- |
