Ми бачили, як один патерн має багато назв, як це трапляється з [*Orchestrator*](<Orchestrator>), а також як одну назву використовують для кількох топологій, як із [*Services*](<Services>), що можуть [оркеструвати одне одного](<Orchestration#mutual-orchestration>), утворювати [*Pipeline*](<Pipeline>) або бути компонентами [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>) \(*SOA*\)\. Крім того, є кілька назв патернів, які часто вважають однозначними, хоча кожна має суперечливі визначення у книжках або в інтернеті \(через [*Semantic Diffusion*](https://martinfowler.com/bliki/SemanticDiffusion.html) чи незалежне винайдення терміна кількома авторами\)\. Розгляньмо останній тип, найнебезпечніший і для вашого розуміння інших людей, і для часу, змарнованого в суперечках\.

### Monolith

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-Monolith.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-Monolith.png" alt="Діаграми Monolith як один компонент, спільно розгорнута система, синхронна розподілена система, Layered Architecture і модулі зі спільною базою даних." loading="lazy" width=100%/>
</a>
</div>

Старі книжки, а саме \[[GoF](<Books referenced#gof>)\] і \[[POSA1](<Books referenced#posa1>)\], описували [*неструктуровану* систему](<Monolith>) із тісною зв'язністю, де все залежить від усього, як *monolithic*, що відповідало значенню слова латиною — “єдиний камінь”\.

Потім сталося щось недобре: я вважаю, що прихильники [*SOA*](<Service-Oriented Architecture (SOA)>), підкріплені хайпом і грошима, які вони отримали від корпорацій, почали називати будь\-яку нерозподілену систему *monolithic*, очевидно, щоб протиставити негативну конотацію слова власному найпрогресивнішому дизайну\.

Знадобилося лише десятиліття, щоб карма повернулася: нове покоління за [*Microservices*](<Services#microservices>) перевизначило *monolithic* як *єдину одиницю розгортання*, щоб назвати тоді вже застарілі системи *SOA* [*Distributed Monoliths*](<Service-Oriented Architecture (SOA)#distributed-monolith>) \[[MP](<Books referenced#mp>)\], бо їхні сервіси ставали настільки зв'язаними, що їх доводилося розгортати разом\.

Нові некоректні назви, [*Layered Monolith*](<Layers#synchronous-layers-layered-monolith>) \[[FSA](<Books referenced#fsa>)\] і [*Modular Monolith*](<Services#asynchronous-modules-modular-monolith-modulith-embedded-actors>) \[[FSA](<Books referenced#fsa>)\], які позначають застосунок, поділений за абстрактністю або піддоменом відповідно, додають плутанини\.

### Reactor

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Subtypes%20of%20Monolith.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Subtypes%20of%20Monolith.png" alt="Діаграми потоку керування для Reactor, Proactor і Half-Sync/Half-Async." loading="lazy" width=100%/>
</a>
</div>

Люди [схильні називати](http://ithare.com/category/reactors/) будь\-який подієвий сервіс *Reactor*\. Насправді є три патерни, що описують моделі потоків для системи обробки подій:

- [*Reactor*](<Monolith#multi-threaded-reactor-a-thread-per-task>) \[[POSA2](<Books referenced#posa2>)\] запускає кожну задачу у виділеному потоці й блокує його на будь\-яких викликах за межі компонента\. Це дозволяє звичайне імперативне програмування, але споживає багато ресурсів і не дуже добре реагує чи гнучко працює\.
- [*Proactor*](<Monolith#proactor-one-thread-many-tasks>) \[[POSA2](<Books referenced#posa2>)\] покладається на один потік, який обслуговує всі системні задачі впереміш, як OS використовує ядро CPU для запуску кількох процесів\. Отриманий неблокувальний код фрагментований \(тому відомий як *callback hell*\), але може негайно реагувати на будь\-яку вхідну подію\. Це підходить [керівним системам реального часу](<Four kinds of software#control-real-time-hardware-input>)\.
- [*Half\-Sync/Half\-Async*](<Monolith#inexact-half-synchalf-async-coroutines-or-fibers>) \[[POSA2](<Books referenced#posa2>)\] — це те, що ми краще знаємо як *coroutines* або *fibers*: є кілька легких потоків у стилі *Reactor*, що блокуються на рушії в стилі *Proactor*, який перекладає між синхронними викликами з користувацького коду й асинхронними системними подіями\.


У більшості випадків ми чутимемо, як *Proactor* називають *Reactor*, імовірно тому, що *Reactor* історично був першим і найпростішим із трьох патернів, а назвою схожий на *reactive programming*, притаманний *Proactor*\.

### Microkernel

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-Microkernel.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-Microkernel.png" alt="Діаграми Microkernel за Pattern-Oriented Software Architecture і Plugins Architecture" loading="lazy" width=80%/>
</a>
</div>

*Microkernel* — ще один помітний випадок\. Плутанина з ним тягнеться аж до \[[POSA1](<Books referenced#posa1>)\], де [операційні системи](<Microkernel#operating-system>) використано як приклади [*Plugin Architecture*](<Plugins>)\. Я вважаю, що це була невідповідність:

- Операційна система головно про спільне використання ресурсів виробників між споживачами, де і виробники, і споживачі можуть бути написані зовнішніми командами\. Саме *kernel* не має багато логіки: його роль — з'єднувати інші компоненти\.
- *Plugins*, навпаки, розширюють або змінюють бізнес\-логіку ядра, яке саме є причиною існування системи і аж ніяк не “*micro\-*”, бо містить основну масу системного коду\. У багатьох таких системах *plugins* цілком необов'язкові, чого не можна сказати про драйвери OS\.


Отже, маємо два архітектурні патерни з, можливо, подібною структурою \([*Microkernel/Plugins*](<Plugins>) у \[[SAP](<Books referenced#sap>), [FSA](<Books referenced#fsa>)\] опускають 3 з 5 компонентів оригінального [*Microkernel*](<Microkernel>) у \[[POSA1](<Books referenced#posa1>), [POSA4](<Books referenced#posa4>)\]\), але дуже різними намірами й діями, відомі під тією самою назвою\.

### Domain Services

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-DomainServices.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-DomainServices.png" alt="Діаграми domain services за Domain-Driven Design і Fundamentals of Software Architecture." loading="lazy" width=74%/>
</a>
</div>

Мені казали, що [*Domain Services*](<Services#whole-subdomain-sub-domain-services-macroservices>) у \[[FSA](<Books referenced#fsa>)\] — некоректний термін, бо *domain service* завжди обмежений [*domain* layer](<Layers#domain-driven-design-ddd-layers>) у \[[DDD](<Books referenced#ddd>)\], тоді як у \[[FSA](<Books referenced#fsa>)\] вони також покривають [*application*](<Layers#application-use-cases-or-integration>) і, можливо, *infrastructure*\.

Я вважаю, що обидва визначення технічно коректні, якщо врахувати різницю в значенні *domain*\. У \[[FSA](<Books referenced#fsa>)\] *domain* майже синонім *bounded context* із \[[DDD](<Books referenced#ddd>)\], тоді як \[[DDD](<Books referenced#ddd>)\] частіше використовує це слово для назви свого середнього шару, що містить *business rules*\.

### Service\-Based Architecture

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-ServiceBasedArchitecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-ServiceBasedArchitecture.png" alt="Діаграми Service-Based Architecture, Microservices і Service-Oriented Architecture." loading="lazy" width=100%/>
</a>
</div>

\[[DEDS](<Books referenced#deds>)\] називає все service\-based *service\-based architecture*\.

\[[FSA](<Books referenced#fsa>)\] розрізняє [*Microservices*](<Services#microservices>) і [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>), залишаючи решту \(великі [сервіси масштабу піддомену](<Services#whole-subdomain-sub-domain-services-macroservices>)\) під назвою [*Service\-Based Architecture*](<Services#service-based-architecture-sba-macroservices>)\.

Обидва визначення технічно коректні\. Одне ширше за інше\.

### Front Controller

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-FrontController.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-FrontController.png" alt="Діаграми Front Controller за Patterns of Enterprise Application Architecture і Software Architecture: the Hard Parts." loading="lazy" width=70%/>
</a>
</div>

\[[PEAA](<Books referenced#peaa>) і [POSA4](<Books referenced#posa4>)\] визначають [*Front Controller*](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/ff648617(v=pandp.10)?redirectedfrom=MSDN) як похідний від [*MVC*](<Hexagonal Architecture#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine>) патерн для бекенд\-програмування\. У ньому кілька вебсторінок спільно використовують компонент обробки запитів, який перетворює вхідні запити на команди і пересилає їх до відповідних класів сторінок\.

Визначення з \[[SAHP](<Books referenced#sahp>)\] значно цікавіше: воно описує [*Choreographed Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>) із [*Query Service*](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>), вбудованим у перший сервіс, звернений до клієнта\. [*Front Controller*](<Orchestrator#inexact-front-controller>) підписується на сповіщення від нижчих сервісів, щоб знати статус кожного запиту, який він передав до [*pipeline*](<Pipeline>)\.

### Cells

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-Cells.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-Cells.png" alt="Діаграми WSO2 Cells і Amazon Cells." loading="lazy" width=100%/>
</a>
</div>

Свіжа *Cell\-Based Architecture* також має кілька визначень\.

- WSO2 [писала](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md) про [*Cell*](<Hexagonal Architecture#cell-cluster-domain>) як групу сервісів, інкапсульовану від решти системи [*Gateway*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) \(для вхідного трафіку\) і іноді *Adapters* \(для вихідного трафіку\), яка часто використовує виділений [*Middleware*](<Middleware>)\. Це змушує кожну *Cell*, хоч і внутрішньо розподілену, сприйматися іншими компонентами як один сервіс\. Так проєктування й керування великою системою стає трохи простішим завдяки введенню [*hierarchy*](<Hierarchy>)\.
- Amazon [просуває](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/what-is-a-cell-based-architecture.html) свої [*Cells*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) як [*Shards*](<Shards>) усієї системи, що працюють у кількох географічних регіонах\. Це дає відмовостійкість і покращує продуктивність, бо кожен клієнт має екземпляр системи, розгорнутий у найближчому датацентрі, але майже не впливає на організацію і складність коду\.


Цей випадок схожий на перехоплення і перевизначення популярної нової технології Amazon, хоча я можу помилятися, бо не досліджував історію терміна\.

### Nanoservices

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-Nanoservices.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Ambiguous-Nanoservices.png" alt="Діаграми Nanoservices як шар API над спільною базою даних, конвеєр, Space-Based Architecture, actors і Service-Based Architecture." loading="lazy" width=100%/>
</a>
</div>

Патерн *Nanoservices* — ще одна нова технологія, і, схоже, його ніколи строго не визначали\. Більшість джерел погоджується, що [*nanoservice*](<Services#single-function-faas-nanoservices>) — це хмарна функція \([*FaaS*](https://en.wikipedia.org/wiki/Function_as_a_service)\), схожа на *service* з одним методом API, але, як і зі старими добрими [*services*](<Services>), вони відрізняються способами використання нової технології:

- Diego Zanon у *Building Serverless Web Applications* пропонує [один шар наносервісів](<Services#inexact-nanoservices-api-layer>), кожен із яких реалізує метод публічного API системи, для використання як тонкий бекенд\.
- [Тут](https://increment.com/software-architecture/the-rise-of-nanoservices/) nanoservices [вбудовані](<Pipeline#function-as-a-service-faas-nanoservices-pipelined>) у [*Pipeline*](<Pipeline>), подібно до [*Choreographed Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>)\.
- [Інша стаття](https://medium.com/@ido.vapner/unlocking-the-power-of-nano-services-a-new-era-in-microservices-architecture-22647ea36f22) пропонує [\(повторно\) використовувати їх](<Service-Oriented Architecture (SOA)#nanoservices>) у стилі [*SOA*](<Service-Oriented Architecture (SOA)>)\.


Крім того, є кілька джерел, які називають *nanoservice* чимось зовсім іншим:

- [Є концепція](https://nanoservices.io/docs/docs/building/introduction/) *nanoservice* як модуля, що може працювати і як окремий сервіс, і як частина бінарного файла, дозволяючи команді обирати, чи хоче вона запускати систему як один процес, чи зробити її розподіленою\. *Nano\-* — бо внутрішньопроцесний модуль легший, ніж [*microservice*](<Services#microservices>)\. Ця ідея нагадує [*Modular Monolith*](<Services#asynchronous-modules-modular-monolith-modulith-embedded-actors>) і [*Actor Frameworks*](<Services#actors>)\.
- А [тут](https://dev.to/siy/nanoservices-or-alternative-to-monoliths-and-microservices-12bb) маємо щось подібне до [*Space\-Based Architecture*](<Mesh#space-based-architecture>), але це також називають *Nanoservices*, бо запропонований фреймворк робить створення нових компонентів настільки простим, що програмісти схильні писати багато менших *nanoservices* замість одного [*microservice*](<Services#part-of-a-subdomain-microservices>)\.


На мою думку, безлад стався тому, що ідея *зробити microservices меншими* отримала хайп, але ніколи не була достатньо широко прийнята, щоб стати галузевим стандартом, тому кожен дотримується власного бачення того, що означає *менший*\.

### Підсумок

Кілька назв архітектурних патернів спричиняють плутанину, бо значення кожної змінюється від джерела до джерела\. Ця книжка прагне виявляти такі проблеми й будувати цілісне розуміння програмної та системної архітектури, подібне до *ubiquitous language* у \[[DDD](<Books referenced#ddd>)\]\.

| \<\< [Непряма взаємодія в командах і запитах](<Indirection in commands and queries>) | ^ [Analytics](<Analytics>) ^ | [Архітектура й життєвий цикл продукту](<Architecture and product life cycle>) \>\> |
| --- | --- | --- |
