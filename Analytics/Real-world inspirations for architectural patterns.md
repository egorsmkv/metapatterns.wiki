Оскільки архітектурні патерни зазвичай technology\-independent, їх мають переважно формувати foundational principles software engineering\. А оскільки ті самі principles, імовірно, працюють на кожному рівні software system, можна очікувати, що за подібних обставин подібні structures з'являтимуться на багатьох рівнях software\. Це не завжди досяжно, бо system\-wide scope \(тобто наявність multiple clients і libraries\) та distributed nature \(робота з faults окремих components\) багатьох patterns system architecture не мають прямих відповідників у меншому single\-process software\. Тому ми очікуємо fractal nature для більш generic patterns, тоді як narrowly specialized ones присутні лише в одному чи двох scopes software design\.

Ще одна думка: людині не властиво invent something new; ми значно краще імітуємо й комбінуємо те, що бачимо довкола\. Саме тому так важко знайти genuine xenopsychology у literature або movies, аж до того, що однойменний Alien — лише переросла [parasitoid wasp](https://en.wikipedia.org/wiki/Parasitoid_wasp)\. Звідси інший шлях: виявляти patterns, які ми знаємо з software engineering, у світі довкола нас, як автори \[[POSA2](<Books referenced#posa2>)\] робили decades ago\.

Рушаймо\!

## [Базові метапатерни](<Basic metapatterns>)

[Базові патерни](<Basic metapatterns>) закладають фундамент будь\-якої system, прокладаючи способи *divide* її на components, щоб *conquer* її [complexity](<Modules and complexity>)\. Ми спостерігатимемо їх довкола:

### [Monolith](<Monolith>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Monolith.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Monolith.png" alt="Діаграма Monolith із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Monolith*](<Monolith>) означає encapsulation: ми використовуємо річ, не заглядаючи всередину:

- Ви взаємодієте зі своїм собакою \(або смартфоном\) через їхній interface, не думаючи про internals\.
- Function exposes своє name, arguments і, можливо, comments\. Implementation прихована від users\.
- Object має list of public methods\.
- Module або library exports кілька functions для використання clients\.
- Program configured через command line parameters і managed через [CLI](https://en.wikipedia.org/wiki/Command-line_interface)\. Нам байдуже, як працюють Linux utilities \(наприклад *top* або *cat*\): ми просто їх запускаємо\.
- Ціла distributed system може бути прихована за web page у browser, і ви навіть не уявляєте її complexity, якщо не працювали над чимось подібним\.


### [Shards](<Shards>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Shards.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Shards.png" alt="Діаграма Shards із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Shards*](<Shards>) — про наявність кількох instances чогось, які часто відрізняються data:

- Company employs багато programmers, щоб прискорити development своїх projects\.
- Носити два mobile phones від різних operators також відповідає цьому pattern\.
- Так роблять modern processors потужнішими: додають cores, а не змушують їх працювати faster\.
- Objects в OOP — ідеальний приклад multiple instances, що відрізняються data\.
- Запуск кількох shells у Linux — різновид sharding\.
- Client application multi\-user online game — це shard\.


### [Layers](<Layers>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Layers.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Layers.png" alt="Діаграма Layered Architecture із поясненнями." loading="lazy" width=95%/>
</a>
</div>

[*Layers*](<Layers>) — це separation of responsibilities між external і internal components:

- Узимку ми носимо soft clothes на тілі, warm sweater поверх них і wind\-proof jacket як external layer\.
- Object складається з high\-level public methods, low\-level privates і data\.
- OS має UI, що працює над user\-space software над OS kernel над device drivers над hardware\.
- Ваш web browser виконує frontend, який communicates to backend, який uses database\.


### [Services](<Services>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Services.png" alt="Діаграма Services із поясненнями." loading="lazy" width=95%/>
</a>
</div>

[*Services*](<Services>) зводяться до composition і [separation of concerns](https://en.wikipedia.org/wiki/Separation_of_concerns):

- Ми маємо legs, arms та інші specialized members\.
- Gadget містить specialized chips для activities, які підтримує\.
- \[[GoF](<Books referenced#gof>)\] радить object incorporating smaller objects \(composition over inheritance\)\.
- Applications часто delegate частини своєї logic specialized modules або libraries\.
- OS виділяє driver для кожного installed hardware\. Крім того, вона надає users багато tools замість того, щоб вирішувати всі user needs усередині kernel\.
- \[[DDD](<Books referenced#ddd>)\] описує спосіб subdivide large system на loosely coupled components\.


### [Pipeline](<Pipeline>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Pipeline.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Pipeline.png" alt="Діаграма Pipeline із поясненнями." loading="lazy" width=95%/>
</a>
</div>

[*Pipeline*](<Pipeline>) — про stepwise transformation data:

- Pattern отримав назву від real\-world plumbing\.
- Схожі arrangements можна побачити в [cellular metabolism](https://en.wikipedia.org/wiki/Metabolism)\.
- Це основа [functional programming](<Programming and architectural paradigms#functional-decentralized-streaming-paradigm--choreography>)\.
- Linux command line tools часто майстерно composed into pipelines\.
- Hardware повне pipelines: від [CPU](https://en.wikipedia.org/wiki/Instruction_pipelining) і [GPU](https://en.wikipedia.org/wiki/Graphics_pipeline) до audio і video processing\.
- Нарешті, UI wizard проводить users через series of screens\.


## [Extension metapatterns](<Extension metapatterns>)

[Extension pattern](<Extension metapatterns>) інкапсулює один або два aspects implementation system\. Він може з'явитися лише на design levels, які мають ці конкретні aspects:

### [Middleware](<Middleware>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Middleware.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Middleware.png" alt="Діаграма Services with middleware із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Middleware*](<Middleware>) abstracts scaling та/або intercommunication:

- Мережа post offices — це middleware: ви кидаєте letter у mailbox, і він automagically з'являється біля дверей destination\.
- [Bus depot](https://en.wikipedia.org/wiki/Bus_depot) може означати bus garage, що deploys as many buses as needed для traffic, або bus station, куди люди приходять за ride незалежно від exact vehicle model\.
- Hardware повне іншого виду [buses](https://en.wikipedia.org/wiki/Bus_(computing)), що unify means of communication\.
- TCP і UDP sockets приховують details underlying network\.
- Distributed [actor framework](<Services#actors>) дозволяє actor address іншого actor, не знаючи, де він deployed\.


### [Shared Repository](<Shared Repository>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Shared%20Repository.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Shared%20Repository.png" alt="Діаграма Services with shared repository із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Shared Repository*](<Shared Repository>) надає data storage та/або data change notifications:

- Усі в кімнаті можуть використовувати ~black~whiteboard, щоб виражати й обмінюватися ideas\.
- Internet forum працює схожим способом: люди post arguments there, щоб інші їх бачили й отримували notifications про answers\.
- RAM і CPU caches — різновиди shared repositories\. CPU caches [kept synchronized through notifications](https://en.wikipedia.org/wiki/Cache_coherency_protocols_(examples))\.
- [*Observer*](https://refactoring.guru/design-patterns/observer) \[[GoF](<Books referenced#gof>)\] — про getting notified, коли shared object changes\.
- Services або service instances можуть share database\.


### [Proxy](<Proxy>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Proxy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Proxy.png" alt="Діаграма Services with proxy із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Proxy*](<Proxy>) ізолює system від environment, перекладаючи між internal і external protocols та/або реалізуючи generic aspects communication:

- Вам може знадобитися translator, щоб розуміти foreign people, або secretary для routine tasks\. Local guide поєднує обидві roles\.
- Adapter робить кілька hardware plugs \(або software frameworks\) compatible\.
- Ваш Wi\-Fi router — proxy між laptop і Internet\.
- Compiler — різновид proxy між source code і bytecode\.


### [Orchestrator](<Orchestrator>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Orchestrator.png" alt="Діаграма Services with orchestrator із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Orchestrator*](<Orchestrator>) інтегрує кілька components, реалізуючи high\-level use cases та/або тримаючи їх in sync:

- Taxi driver orchestrates internals свого car\.
- [*Facade*](https://refactoring.guru/design-patterns/facade) \[[GoF](<Books referenced#gof>)\] надає high\-level interface для system, тоді як [*Mediator*](https://refactoring.guru/design-patterns/mediator) \[[GoF](<Books referenced#gof>)\] integrates system, spreading changes, initiated by system components\.
- Linker composes working program із disjunct modules\.


### [Sandwich](<Sandwich>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Sandwich.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Sandwich.png" alt="Діаграма Sandwich Architecture із поясненнями." loading="lazy" width=91%/>
</a>
</div>

У [*Sandwich*](<Sandwich>) varied і segmented layer із найціннішим code operated і held in place іншими, cohesive layers:

- Sandwich — очевидний приклад\.
- Так ми робимо down jackets і thermal insulation загалом\.
- [Cell membrane](https://en.wikipedia.org/wiki/Cell_membrane), що містить багато transporters і receptors, виглядає саме так\.


## [Fragmented metapatterns](<Fragmented metapatterns>)

[Fragmented pattern](<Fragmented metapatterns>) використовує малі specialized components для випадку, який важко розв'язати generic means\. Високий ступінь specialization веде до ще меншої кількості examples:

### [Polyglot Persistence](<Polyglot Persistence>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Polyglot%20Persistence.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Polyglot%20Persistence.png" alt="Діаграма Services with Polyglot Persistence із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Polyglot Persistence*](<Polyglot Persistence>) — про наявність multiple containers for data:

- Warehouse або cargo ship має dedicated storage areas з extra facilities для combustible, toxic і frozen goods\.
- Computer має CPU caches, RAM, flash і hard drives для temporary або permanent data storage\.
- Є map, list і array, кожен зі своїми pros and cons\. Large class часто використовуватиме two or three kinds containers і не без причини\.


### [Backends for Frontends](<Backends for Frontends (BFF)>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Backends%20for%20Frontends.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Backends%20for%20Frontends.png" alt="Діаграма Services with Backends for Frontends із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Backends for Frontends*](<Backends for Frontends (BFF)>) — про індивідуальне ставлення до різних kinds of clients:

- Bank, імовірно, reserve кілька employees для rich clients\.
- Wi\-Fi router має багато management interfaces: web, mobile application, CLI і, мабуть, [TR\-069](https://en.wikipedia.org/wiki/TR-069)\.
- Multiplayer game може надавати desktop і mobile client applications\.


### [Service\-Oriented Architecture](<Service-Oriented Architecture (SOA)>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Service-Oriented%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Service-Oriented%20Architecture.png" alt="Діаграма Service-Oriented Architecture із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*SOA*](<Service-Oriented Architecture (SOA)>) застосовує OOP techniques, включно з component reuse, для роботи зі complex systems:

- Саме це є всередині вашого car\. Багато його internals покладаються на battery car для power supply замість small battery inside every component\.
- Cities built так само: schools, markets і railways serve multiple houses\.
- Те саме з user space operating systems: є shared UI framework, який interfaces with as\-many\-as\-needed applications, кожен із яких calls shared libraries \(DLLs\)\.


### [Hierarchy](<Hierarchy>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Hierarchy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Hierarchy.png" alt="Діаграма Hierarchy із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Hierarchy*](<Hierarchy>) розподіляє complexity system по multiple levels:

- Так керують large companies і armies\.
- Large projects [складаються](<Cohesers and decouplers#building-a-hierarchy>) із services, які містять modules, які містять classes, які містять methods\.


## [Implementation metapatterns](<Implementation metapatterns>)

[Implementation pattern](<Implementation metapatterns>) підсвічує peculiar internal arrangements компонента\. Такі patterns глибоко specialized:

### [Plugins](<Plugins>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Plugins.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Plugins.png" alt="Діаграма Plugins Architecture із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Plugins*](<Plugins>) роблять behavior компонента flexible, делегуючи його parts малим external additions:

- Так ми використовуємо tools для роботи: man стає digger, коли йому дають shovel\.
- [*Strategy*](https://refactoring.guru/design-patterns/strategy) \[[GoF](<Books referenced#gof>)\] — саме це\.


### [Hexagonal Architecture](<Hexagonal Architecture>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Hexagonal%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Hexagonal%20Architecture.png" alt="Діаграма Hexagonal Architecture із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Hexagonal Architecture*](<Hexagonal Architecture>) захищає internals system від environment:

- Drill або screwdriver має replaceable bits\.
- Living cell encapsulated своєю [membrane](https://en.wikipedia.org/wiki/Cell_membrane) і покладається на [protein adapters](https://en.wikipedia.org/wiki/Membrane_protein) для interactions with environment\. [Різновид *Hexagonal Architecture*](<Hexagonal Architecture#cell-cluster-domain>) назвали на її честь\.
- [*OS Abstraction Layer* і *Hardware Abstraction Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) в embedded systems або [*Anti\-Corruption Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) у \[[DDD](<Books referenced#ddd>)\] — усе про це\.
- [*Impure/pure/impure sandwich*](https://blog.ploeh.dk/2020/03/02/impureim-sandwich/) у functional programming тісно пов'язаний\. В обох випадках core system не може напряму змінювати нічого outside itself \(будь\-яка external communication relies on *adapters*\), і він [deterministic if single\-threaded](http://ithare.com/chapter-vc-modular-architecture-client-side-on-debugging-distributed-systems-deterministic-logic-and-finite-state-machines/)\.


### [Microkernel](<Microkernel>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Microkernel.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Microkernel.png" alt="Діаграма Microkernel із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Microkernel*](<Microkernel>) shares goods resource providers among resource users:

- Це як bank, який бере money from the rich, щоб розподілити їх among the poor\.
- Саме для цього існує OS\. Її scheduler shares CPU, memory subsystem shares RAM, а device drivers provide access to peripherals\.
- Cloud services базуються на sharing computation resources among clients\.


### [Mesh](<Mesh>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Mesh.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Mesh.png" alt="Діаграма Services over mesh із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Mesh*](<Mesh>) схожий на grassroots movements: self\-organizing і survival through redundancy:

- Ants і bees малі, autonomous і efficient\. Їхня сила походить із кількості\.
- Road networks і power grids не collapse, якщо деякі components damaged, бо вони highly redundant\.
- Torrents, mobile communications і Internet infrastructure відомі robustness\.


## Підсумок

Архітектурні патерни мають parallels у natural world, society та/або різних рівнях computer hardware і software\. Знання про них допомагає відчути driving forces за patterns і бути гнучкішими й креативнішими у використанні відомих patterns і створенні нових\.

| \<\< [Архітектура й життєвий цикл продукту](<Architecture and product life cycle>) | ^ [Analytics](<Analytics>) ^ | [Серце software architecture](<The heart of software architecture>) \>\> |
| --- | --- | --- |
