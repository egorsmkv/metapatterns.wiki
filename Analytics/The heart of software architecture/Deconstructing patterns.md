Уявіть підземелля з драконами\. Воно складається із залів, з'єднаних тунелями\. Кожен зал *cohesive*\. Тунелі — narrow interfaces, які *decouple* їх\. Зал аморфний: він може мати будь\-яку форму, але не може відкриватися до іншого залу інакше як через тунель — такі rules of the game\. Тунелі одночасно обмежують свободу залів і з'єднують їх\.

## Принципи SOLID

Якщо *cohesion* і *decoupling* диктують software architecture, вони мають проявлятися в її principles\. Погляньмо на [SOLID](https://en.wikipedia.org/wiki/SOLID):

- *Single responsibility principle*, також відомий як [*do one thing and do it well*](https://en.wikipedia.org/wiki/Unix_philosophy#Do_One_Thing_and_Do_It_Well), — загальна порада тримати unrelated functionality decoupled\.
- *Open\-closed principle* і *Liskov substitution principle* decouple logic parent class або code, що його використовує, відповідно від functionality subclasses\.
- *Interface segregation principle* decouples independent parts interface object\.
- *Dependency inversion principle* decouples users object від його implementation\.


Майте на увазі, що кожен із цих principles сам по собі передбачає decoupling, який не є безкоштовним: ваше software може отримати забагато moving parts і strict rules, щоб лишатися простим для читання й підтримки\.

> Коли ми обираємо між cohesion і decoupling, ми обираємо між одним компонентом і парою компонентів, з'єднаних constraint rule\. Що більше decoupling, то більше components і rules потрібно обробляти\. Рано чи пізно кількість individual components і rules перевантажить будь\-якого developer\.

## Патерни Gang of Four

Тепер обговорімо щось практичніше, а саме \[[GoF](<Books referenced#gof>)\] [patterns](https://en.wikipedia.org/wiki/Design_Patterns#Patterns_by_type), які здаються ingenious, але hacky способами переставити roles у вашому code\. Вони перевизначають звичайні OOP rules, що корисно, коли потрібна extra flexibility\. Наприклад, *creational patterns* втручаються в зазвичай cohesive послідовність *select type – create – initialize – use* під час роботи з object\.

Деякі patterns забезпечують базовий decoupling:

- [*Adapter*](https://refactoring.guru/design-patterns/adapter) перекладає між двома interacting components, щоб вони могли еволюціонувати незалежно\.
- [*Observer*](https://refactoring.guru/design-patterns/observer) decouples event від reactions, які він спричиняє, реєструючи handlers at runtime\.
- [*Chain of Responsibility*](https://refactoring.guru/design-patterns/chain-of-responsibility) відокремлює method invocation від method execution\. Виклик method object клієнтом запускає відповідний method іншого object\.


Інші розбивають functionality або data class на дві чи більше частин і жонглюють ними at runtime:

- [*Proxy*](https://refactoring.guru/design-patterns/proxy) відокремлює representation object від implementation, уможливлюючи lazy loading або remote access\.
- [*Flyweight*](https://refactoring.guru/design-patterns/flyweight) відокремлює immutable data member class, щоб економити memory через merge кількох instances identical data\.
- [*Strategy*](https://refactoring.guru/design-patterns/strategy) і [*Decorator*](https://refactoring.guru/design-patterns/decorator) decouple dimension functionality object, щоб дозволити runtime changes або composition поведінки object відповідно\.
- [*State*](https://refactoring.guru/design-patterns/state) розділяє behavior object на кілька classes на основі state object\.
- [*Template Method*](https://refactoring.guru/design-patterns/template-method) decouples кілька aspects поведінки class від його main algorithm і wraps variations цих aspects у subclasses\.
- [*Bridge*](https://refactoring.guru/design-patterns/bridge) відокремлює high\-level hierarchy classes від їхніх low\-level implementation details, які можуть містити orthogonal hierarchy\.
- [*Memento*](https://refactoring.guru/design-patterns/memento) decouples lifetime state object від самого object\.


З іншого боку, кілька patterns збирають окремі components разом:

- [*Command*](https://refactoring.guru/design-patterns/command) збирає всі data, потрібні для виклику method\.
- [*Mediator*](https://refactoring.guru/design-patterns/mediator) — cohesive implementation multi\-object use cases\.
- [*Composite*](https://refactoring.guru/design-patterns/composite) і [*Facade*](https://refactoring.guru/design-patterns/facade) представляють multiple objects як cohesive entity\. *Composite* транслює call до свого interface кожному object, який містить, тоді як *Facade* [orchestrates](<Orchestration>) wrapped subsystem\.
- [*Abstract Factory*](https://refactoring.guru/design-patterns/abstract-factory) і [*Builder*](https://refactoring.guru/design-patterns/builder) інкапсулюють *type selection* і *initialization* для кількох related hierarchies, щоб client code отримував objects з набору consistent types\. Крім того, *Builder* cross\-links створені objects у cohesive subsystem, який повертається client *builder* як ціле\.


Решта patterns вибирає aspect або два поведінки object і переносить їх в інше місце:

- [*Iterator*](https://refactoring.guru/design-patterns/iterator) переносить code for traversal elements container з clients container в implementation container, decoupling його clients від iteration algorithm\.
- [*Visitor*](https://refactoring.guru/design-patterns/visitor) збирає actions, які client має виконати над кожним kind of object у hierarchy, decoupling їх від classes, що утворюють hierarchy\.
- *Interpreter* decouples client scenarios від решти системи, записуючи їх dedicated language і запускаючи в protected environment\.
- [*Prototype*](https://refactoring.guru/design-patterns/prototype) binds *type selection* і *initialization* разом та decouples їх від object *creation*\.
- [*Singleton*](https://refactoring.guru/design-patterns/singleton) binds *creation* і *initialization* global object до кожного call його methods\.
- [*Factory Method*](https://refactoring.guru/design-patterns/factory-method) decouples *initialization* від *type selection* і приховує обидва від users class\.


Як бачимо, кожен патерн \[[GoF](<Books referenced#gof>)\] зводиться до binding \(роблення *cohesive*\) та/або separating \(*decoupling*\) певної functionality або responsibilities\.

## Архітектурні метапатерни

Нарешті, завершіть книжку ітерацією метапатернами й поглядом на їхні корені крізь призму unification і separation\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Basic.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Basic.png" alt="Діаграми Monolith, Shards, Layers, Services і Pipeline з виділеними cohesive і decoupled components." loading="lazy" width=100%/>
</a>
</div>

[Базові архітектури](<Basic metapatterns>):

- [*Monolith*](<Monolith>) тримає все разом для quick and dirty projects:
  - Total *cohesiveness* дає низьку latency, cost\-efficient performance і просте налагодження\.
- [*Shards*](<Shards>) нарізають large\-scale application на кілька instances:
  - *Decoupling* instances уможливлює scaling, але жертвує consistency shared data\.
- [*Layers*](<Layers>) відокремлюють high\-level code від low\-level implementation:
  - *Cohesion* усередині layer робить його простим для implementation і debugging\.
  - *Decoupled* layers можуть відрізнятися technologies і properties, але дещо повільніші й важкі для in\-depth debugging\.
- [*Services*](<Services>) ділять complex system на subdomains:
  - *Cohesiveness* service тримає його простим і efficient, коли йому не треба радитися з іншими services\.
  - *Decoupling* дозволяє розробку larger codebases кількома specialized teams, але global use cases стають complicated\.
- [*Pipeline*](<Pipeline>) segregates data processing у self\-contained steps:
  - *Decoupling* спрощує reassembling або expanding system, але збільшує latency\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Extension.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Extension.png" alt="Діаграми Services with middleware, Services with shared repository, Services with proxy, Services with orchestrator і Sandwich з виділеними cohesive і decoupled components." loading="lazy" width=100%/>
</a>
</div>

[Групування related functionality](<Extension metapatterns>):

- [*Middleware*](<Middleware>) відокремлює implementation communication та/або instance management від business logic:
  - *Cohesive* communication layer надійний і uniform, тому його легко вивчити\.
  - *Decoupling* communication concerns від business logic спрощує останню\.
- [*Shared Repository*](<Shared Repository>) dissociates data from code, уможливлюючи [data\-centric programming](<Shared data>):
  - *Cohesive* data consistent і проста в обробці\.
  - *Decoupled* business logic можна scale або subdivide [незалежно](<Programming and architectural paradigms#procedural-data-centric-paradigm--shared-data>) від data\.
- [*Proxy*](<Proxy>) mediates між system і clients, беручи на себе один або кілька aspects їхньої communication:
  - *Cohesive* edge component легше manage і secure\.
  - *Decoupling* generic aspects спрощує business logic, але зазвичай збільшує latency\.
- [*Orchestrator*](<Orchestrator>) збирає multitude complex use cases у dedicated layer:
  - *Cohesive* use cases легко comprehend і debug\.
  - *Decoupling* [use cases](<Layers#application-use-cases-or-integration>) від [domain logic](<Layers#domain-business-rules-or-model>) дозволяє variation in technologies, але збільшує latency і ускладнює in\-depth debugging\.
- [*Sandwich*](<Sandwich>) distantiates і control, і data від domain rules, які стають segmented:
  - *Cohesive* protocol, use cases і data інтегрують систему\.
  - *Decoupling* subdomain components один від одного й від system\-wide layers тримає кожну частину системи достатньо малою й independent\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Fragmented.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Fragmented.png" alt="Діаграми Layered Services, Services with Polyglot Persistence, Backends for Frontends, Service-Oriented Architecture і Top-Down Hierarchy з виділеними cohesive і decoupled components." loading="lazy" width=100%/>
</a>
</div>

[Decoupled topologies](<Fragmented metapatterns>):

- [*Layered Services*](<Layered Services>) спершу decouple subdomains, а потім layers у кожному subdomain:
  - *Decoupled* subdomains дозволяють multi\-team development і large codebases, але ускладнюють global use cases\. *Decoupled* layers уможливлюють variation in technologies усередині subdomain і [limit interdependencies](<Orchestration#mutual-orchestration>) між subdomains до одного layer\.
- [*Polyglot Persistence*](<Polyglot Persistence>) ділить data між multiple data stores:
  - *Decoupling* покращує performance через database specialization ціною consistency\.
- [*Backends for Frontends*](<Backends for Frontends (BFF)>) виділяють один або два components \(a [*Proxy*](<Proxy>) та/або [*Orchestrator*](<Orchestrator>)\) для кожного виду client\.
  - *Decoupling* дозволяє customization на per\-client\-type basis, але ускладнює sharing functionality між clients\.
- [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>) спершу segregates large system into layers, потім subdivides each layer into services:
  - *Decoupling* layers дивним чином enables reuse, бо будь\-який component upper layer може access кожен component below it\. *Decoupling* services within layers дозволяє multi\-team development\. Недоліки: high latency, system complexity і interdependencies\.
- [*Hierarchy*](<Hierarchy>) рекурсивно відокремлює general і specialized logic, tackling complexity:
  - *Cohesive* general і subdomain\-specific business logic допомагає readability і debugging\.
  - *Decoupled* layers і subdomains дозволяють modification і expansion local functionality ціною performance\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Implementation.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Implementation.png" alt="Діаграми Plugins, Hexagonal Architecture, Microkernel і Mesh з виділеними cohesive і decoupled components." loading="lazy" width=100%/>
</a>
</div>

[Реалізація компонентів](<Implementation metapatterns>):

- [*Plugins*](<Plugins>) відокремлюють customizable aspects поведінки system:
  - *Decoupling* кількох aspects system дозволяє fine\-tuned behavior, але потребує careful design і може знижувати performance\.
- [*Hexagonal Architecture*](<Hexagonal Architecture>) ізолює business logic від external dependencies:
  - *Decoupling* захищає від vendor lock\-in і підтримує automatic testing ціною втрачених optimization opportunities\.
- [*Microkernel*](<Microkernel>) mediates між resource consumers і resource producers:
  - *Cohesive* resource management оптимізує resource usage\.
  - *Decoupling* дозволяє seamless replacement resource providers\.
- [*Mesh*](<Mesh>) aggregates distributed components у virtual layer:
  - Virtual *cohesion* приховує complexity distributed communication від client code\.
  - Actual *decoupling* \(distribution\) nodes уможливлює scaling і fault tolerance\.


| \<\< [Cohesers і decouplers](<Cohesers and decouplers>) | ^ [Серце software architecture](<The heart of software architecture>) ^ | [Оберіть власну архітектуру](<Choose your own architecture>) \>\> |
| --- | --- | --- |
