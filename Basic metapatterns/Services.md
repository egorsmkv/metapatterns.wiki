<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Services.png" alt="Діаграма для Services у координатах abstractness-subdomain-sharding." loading="lazy" width=100%/>
</a>
</div>

*Divide and conquer\.* Здобудьте гнучкість через decoupling піддоменів\.

<ins>Відомий як:</ins> Services, Domain Services \[[FSA](<Books referenced#fsa>) and [SAHP](<Books referenced#sahp>), [but not](<Ambiguous patterns#domain-services>) [DDD](<Books referenced#ddd>)\], Modules \[[DDD](<Books referenced#ddd>)\]\.

<ins>Структура:</ins> компонент на піддомен\.

<ins>Тип:</ins> топологія системи\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Підтримує великі codebases | Глобальні use cases важко налагоджувати |
| Кілька команд розробки й технологій | Погана latency у глобальних use cases |
| Forces можуть відрізнятися за піддоменами | Немає доброго способу спільно використовувати стан між services |
|  | Структура домену ніколи не повинна змінюватися |
|  | Operational complexity |

<ins>Посилання:</ins> \[[FSA](<Books referenced#fsa>)\] має розділ про *Service\-Based Architecture*; \[[MP](<Books referenced#mp>)\] присвячено *Microservices*\.

Поділ [*Monolith*](<Monolith>) за *subdomain* дає переважно незалежні властивості, розробку й розгортання отриманих компонентів \(розподілених *services* або colocated *modules*\)\. Однак, щоб система отримала користь від поділу, піддомени мають бути loosely coupled і, в ідеалі, порівнянного розміру\. У такому разі partitioning може зменшити складність коду проєкту, відсікаючи accidental dependencies між піддоменами\. Крім того, якщо один з отриманих services виростає некеровано великим, його часто можна далі поділити за sub\-subdomains, утворивши [*Cell*](#cell-wso2-definition-service-of-services-domain-uber-definition-cluster)\. За цю гнучкість платять складністю і продуктивністю use cases, що залучають кілька піддоменів\. Ще одна проблема: межі між services [майже неможливо](https://martinfowler.com/bliki/MonolithFirst.html) перемістити на пізніх етапах проєкту, бо services починають відрізнятися технологіями й стилями реалізації; отже, поділ на services передбачає ідеальне практичне знання домену й відносно стабільні вимоги\.

> [Дослідження](https://www.qsm.com/team-size-can-be-key-successful-software-project) показує, що коли над одним предметом працює понад п'ять програмістів, їхня продуктивність падає\. Тому, якщо ми хочемо, щоб працівники були ефективними, їх слід групувати в малі команди й давати кожній ownership над окремим компонентом\.

### Продуктивність

Interservice communication відносно повільна й ресурсомістка, тому її слід мінімізувати\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Services.png" alt="Продуктивність Services найкраща, коли запит обмежений одним service, і найгірша, коли потрібно синхронізувати стан кількох services." loading="lazy" width=100%/>
</a>
</div>

Ідеальний випадок — коли один service має достатньо повноважень, щоб відповісти на запит клієнта або обробити подію\. Такий випадок не повинен бути рідкісним, бо service покриває цілий піддомен, а піддомени за визначенням очікуються loosely coupled\.

Гірше, коли подія запускає ланцюгову реакцію по всій системі, ймовірно повертаючи відповідь до початкового service або змінюючи target state іншої керованої підсистеми\.

У найповільнішому сценарії service має синхронізувати свій стан із кількома іншими services, зазвичай через *locks* і *distributed transactions*\.

Кілька [instances](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) окремого service можна розгорнути, щоб покращити throughput системи\. Однак такий випадок, імовірно, потребуватиме [*Middleware*](<Middleware>) або [*Load Balancer*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) для розподілу interservice requests між instances і [*Shared Repository*](<Shared Repository>) для зберігання й синхронізації будь\-якого non\-shardable \(доступного кільком instances\) стану\.

### Залежності

Коли service *запитує* допомогу в інших services, а потім отримує результати \(у *confirmation* message\), цей service [*orchestrates*](<Orchestration>) services, які використовує\. Services часто orchestrate один одного, бо піддомен, якому присвячено service, не є незалежним від інших піддоменів\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-1.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-1.png" alt="У request/confirm service залежить від усього, що використовує." loading="lazy" width=100%/>
</a>
</div>

Інший спосіб комунікації services — [*choreography*](<Choreography>): service надсилає *command* або публікує *notification* і не очікує відповіді\. Це характерно для [*Pipelines*](<Pipeline>), розглянутих у наступному розділі\. Зараз варто зазначити, що orchestration і choreography можуть змішуватися; у такому разі service залежить від усіх services, які він використовує або на які підписаний\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-2.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-2.png" alt="У pub/sub service залежить від джерел своїх notifications." loading="lazy" width=100%/>
</a>
</div>

Якщо система покладається на notifications \(services публікують *domain events*\), можна уникнути interservice *queries* \(пар *read* request і confirmation з отриманими даними\), агрегуючи дані з notifications у [*CQRS* \(або *materialized*\) *View*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>), яка може жити [в пам'яті](https://martinfowler.com/bliki/MemoryImage.html) або в базі даних\. Views можна розмістити всередині кожного service, якому потрібні дані, що належать іншим services, або зібрати в окремий [*Query Service*](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>)\. Хоча головна мета *CQRS Views* — розв'язати distributed joins із баз даних кількох services, вони також допомагають [прибрати залежності](<Indirection in commands and queries#query-olap-systems>) у коді services і оптимізувати interservice queries, спрощуючи APIs і покращуючи продуктивність\. Подальші приклади буде розглянуто в розділі про [*Polyglot Persistence*](<Polyglot Persistence>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-3.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-3.png" alt="CQRS view розриває залежності між services." loading="lazy" width=100%/>
</a>
</div>

Загалом великий service має обгортати свої залежності [*Anticorruption Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), дотримуючись ідей [*Hexagonal Architecture*](<Hexagonal Architecture>)\. Шар складається з [*Adapters*](https://refactoring.guru/design-patterns/adapter) \[[GoF](<Books referenced#gof>)\] між внутрішньою domain model service і APIs компонентів, які він використовує\. *Adapters* ізолюють бізнес\-логіку від зовнішнього середовища, гарантуючи, що жодна зміна інтерфейсу зовнішнього service або library не вимагатиме великої роботи від команди, яка пише нашу бізнес\-логіку, бо всі наступні оновлення обмежені малим adapter\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-4.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-4.png" alt="Adapters ізолюють service від його залежностей." loading="lazy" width=100%/>
</a>
</div>

### Застосовність

*Services* <ins>добре підходять</ins> для:

- *Великих проєктів\.* Із кількома services, що розробляються незалежно, проєкт може вирости значно понад 1 000 000 рядків коду й усе ще бути комфортним для роботи, бо кожній команді потрібно знати лише medium\-sized компонент, яким вона володіє\.
- *Спеціалізованих команд\.* Кожен service часто пише й підтримує dedicated team, яка інвестує час у вивчення свого піддомену\. Так нікому не потрібно мати детальне знання всього набору вимог, що майже неможливо у великих доменах\.
- *Різних forces*\. У system і embedded programming потрібно керувати компонентами з дуже різною поведінкою\. Кожен із них контролює dedicated service \(званий *driver*\), який адаптується до специфіки керованої підсистеми\.
- *Гнучкого масштабування\.* Деякі services можуть бути під більшим навантаженням, ніж інші\. Має сенс розгортати кілька instances heavily loaded services\.


*Services* <ins>варто уникати</ins> у:

- *Cohesive domains\.* Якщо все сильно залежить від усього, будь\-яка спроба розрубати вузол інтерфейсами [погіршить ситуацію](<Modules and complexity#coupling-and-cohesion>), якщо проєкт уже не помирає від величезної codebase; у такому разі вам нічого втрачати\.
- *Незнайомих доменах*\. Якщо ви не розумієте тонкощів системи, яку збираєтеся будувати, ви можете [неправильно вирівняти інтерфейси](https://martinfowler.com/bliki/MonolithFirst.html), і коли помилки проявляться, архітектуру буде надто важко змінити \[[LDDD](<Books referenced#lddd>)\]\. Coupled *Services*, які ви отримаєте, можуть бути гірші за [*Monolith*](<Monolith>)\.
- *Швидкого старту*\. Проєктування добрих інтерфейсів і контрактів для *Services* потребує зусиль, а керування кількома deployment units не обходиться без проблем\. Налагодження також стане проблемою\.
- *Низької latency*\. Якщо система загалом має реагувати на події в real time, складних services слід уникати\. Водночас окремий service може забезпечити low latency для локальних use cases \(коли один service має достатньо повноважень реагувати на вхідну подію\), тому [simple non\-blocking actors](#asynchronous-modules-modular-monolith-modulith-embedded-actors) широко використовують у [control software](<Four kinds of software#control-real-time-hardware-input>)\.


### Зв'язки

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Services.png" alt="Поділ Orchestrator на Backends for Frontends." loading="lazy" width=100%/>
</a>
</div>

- Поділ за піддоменом можна застосувати до [*Layers*](<Layers>), щоб утворити [*Sandwich*](<Sandwich>) \(частковий поділ\) або [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>) \(layers of services\); до [*Proxy*](<Proxy>), [*Orchestrator*](<Orchestrator>) або [*API Gateway*](<Orchestrator#api-gateway>), щоб створити [*Backends for Frontends*](<Backends for Frontends (BFF)>); до [\(shared\) database](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>), що дає [*Polyglot Persistence*](<Polyglot Persistence>)\.
- Services можна розширити [*Proxy*](<Proxy>), [*Orchestrator*](<Orchestrator>), [*Middleware*](<Middleware>) або [*Shared Repository*](<Shared Repository>)\.
- Кожен service можна реалізувати через [*Layers*](<Layers>) \(утворюючи [*layered service*](<Layered Services>)\), [*Hexagonal Architecture*](<Hexagonal Architecture>) або [*Cell*](<Hexagonal Architecture#cell-cluster-domain>)\.


## Варіанти за ізоляцією

Поділ за піддоменом настільки поширений і різноманітний, що універсальна термінологія так і не з'явилася\. Нижче — мій неповний підсумок кількох способів, у які такі системи відрізняються\. Кожен розділ перелічує відомі архітектури, до яких він застосовується\.

Насамперед є кілька градацій між cohesive [*Monolith*](<Monolith>) і розподіленими *Services*\. Варто інкрементально обирати, коли зупинитися, бо переваги наступних етапів \(позначені кольорами нижче\) можуть не переважити їхні недоліки для вашого проєкту\.

> Тут я розглядаю лише найпоширеніші варіанти, тоді як ще кілька екзотичніших архітектур є в [огляді Volodymyr Pavlyshyn](https://volodymyrpavlyshyn.medium.com/monoliths-microlith-moduliths-self-contained-systems-a-system-of-systems-nano-services-cf3e9e1869c0)\.

### Synchronous modules: Modular Monolith \(Modulith\)

Перший етап під час проєктування великого проєкту — поділ codebase на loosely coupled modules, що відповідають subdomains \(*bounded contexts* \[[DDD](<Books referenced#ddd>)\]\)\. Якщо це успішно, розробка паралелізується до команди на module, тоді як увесь застосунок усе ще працює в одному процесі, тож його легко налагоджувати, modules можуть спільно використовувати дані, а будь\-який crash валить усю систему \(не потрібно дбати про partial failures\)\. Плата — встановлення boundaries, які в майбутньому буде непросто перемістити\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Multi\-team development | Межі subdomain зафіксовані |

### Asynchronous modules: Modular Monolith \(Modulith\), Embedded [Actors](#actors)

Наступний етап — розділити execution threads і data модулів\. Кожен module стає різновидом [*actor*](https://en.wikipedia.org/wiki/Actor_model), що комунікує з іншими компонентами через messaging\. Тепер modules не блокують виконання один одного, і ви можете [replay events](http://ithare.com/chapter-vc-modular-architecture-client-side-on-debugging-distributed-systems-deterministic-logic-and-finite-state-machines/) ціною кошмарного налагодження та відсутності чистого способу спільно використовувати дані або синхронізувати стан компонентів\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Multi\-team development | Межі subdomain зафіксовані |
| Event replay | Немає доброго способу спільно використовувати дані або синхронізувати стан |
| Деяка незалежність qualities модулів | Важко налагоджувати |

### Multiple processes

Також можна запускати компоненти системи як окремі binaries, що дає їм змогу відрізнятися технологіями, дозволяє granular updates і покращує stability \(web browser не зупиняється, коли падає одна вкладка\)\. Але це додає цілий вимір error recovery і partially executed scenarios\. Крім того, divergency технологій робить перенесення шматків коду між services неможливим\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Multi\-team development | Межі subdomain заморожені |
| Event replay | Немає доброго способу спільно використовувати дані або синхронізувати стан |
| Незалежність qualities і технологій компонентів | Важко налагоджувати |
| Single\-component updates | Потрібні routines для error recovery |
| Ізоляція software faults | Data inconsistencies після partial crashes |
| Обмежена granular scalability |  |

### Distributed runtime: Backend [Actors](#actors)

Сучасні розподілені [runtimes](https://en.wikipedia.org/wiki/Runtime_system) створюють virtual namespace, який можна розгорнути на одній машині або через мережу\. Вони можуть перерозподіляти запущені компоненти між серверами так, щоб мінімізувати network communication, і можуть пропонувати distributed debugging\. З [*Actors*](https://en.wikipedia.org/wiki/Actor_model), якщо один із них падає, це генерує message іншому actor, який може вирішити, як обробити помилку\. Зручність runtime має темний бік — vendor lock\-in\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Multi\-team development | Межі subdomain заморожені |
| Event replay | Немає доброго способу спільно використовувати дані або синхронізувати стан |
| Незалежність qualities компонентів ~і технологій~ | Важко налагоджувати |
| Single\-component updates | Потрібні routines для error recovery |
| Повна fault isolation | ~Data inconsistencies після partial crashes~ |
| Повна dynamic granular scalability | Vendor lock\-in |
|  | Помірний communication overhead |
|  | Помірний performance overhead, спричинений framework |

### Distributed services: Service\-Based Architecture, Space\-Based Architecture, Microservices

Повністю автономні services працюють на dedicated servers або virtual machines\. Так ви використовуєте ресурси кількох серверів, але комунікація між ними і нестабільна \(requests можуть губитися, змінювати порядок або дублюватися\), і повільна, а налагодження зазвичай дуже важке\. Архітектури на основі [*Mesh*](<Mesh>) \([*Microservices*](<Mesh#service-mesh>) і [*Space\-Based*](<Mesh#space-based-architecture>)\) забезпечують dynamic scaling під навантаженням\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Multi\-team development | Межі subdomain заморожені |
| Event replay | Немає ~доброго~ способу спільно використовувати дані або синхронізувати стан |
| Незалежність qualities і технологій компонентів | Дуже важко налагоджувати |
| Single\-component updates | Потрібні routines для error recovery |
| Повна fault isolation | Data inconsistencies після partial crashes |
| Повна \(dynamic для *Mesh*\) granular scalability | Високий communication overhead |

## Варіанти за комунікацією

Services також відрізняються способом комунікації, що впливає на деякі їхні властивості:

### Direct method calls

Коли компоненти працюють усередині одного процесу й спільно використовують execution threads, один компонент може викликати інший\. Це надзвичайно швидко й ефективно, але потрібно подбати про захист стану module від одночасного доступу кількох потоків \(і так, [*deadlocks*](https://en.wikipedia.org/wiki/Deadlock_(computer_science)) справді трапляються на практиці\)\. Крім того, важко знати, що викличе module, який ви викликаєте, поки ви на нього чекаєте; тому хоч як ви оптимізуєте код, його продуктивність залежить від інших компонентів, часто тонкими способами\.

### RPCs and commands \(request/confirm pairs\)

Якщо service [викликає інший service](https://en.wikipedia.org/wiki/Remote_procedure_call) або просить його діяти й повернути результати \(саме так method calls реалізуються в розподілених системах\), він має зберігати стан сценарію, який виконує, на час виклику \(доки не отримає confirmation message\)\. Це використовує ресурси: збережений стан тримається в RAM, а переривання й відновлення виконання витрачає CPU cycles на context switch і спричинені ним cache misses\. Blocked threads особливо важкі, тоді як coroutines або fibers легші, але теж не безкоштовні\.

Інша проблема distributed systems — error recovery: якщо ваш компонент не отримав відповідь вчасно, ви не знаєте, чи ваш request був \(або виконується, або буде\) виконаний ціллю; і потрібно бути дуже обережним щодо можливої data corruption, якщо повторити його, а він виконається двічі \[[MP](<Books referenced#mp>)\]\.

> Якщо request дублюється \(бо повільна мережа, перевантажений service або втрачена confirmation можуть спричинити retry\), важливо переконатися, що друге \(або паралельне\) виконання request не змінить дані системи\. Це досягається або використанням [*idempotent*](https://en.wikipedia.org/wiki/Idempotence#Computer_science_examples) logic \(заснованої на присвоєнні замість збільшення чи зменшення значень на місці\), або записом id останнього обробленого message до database \(і перевіркою, що id incoming message більший за знайдений у database\) \[[MP](<Books referenced#mp>)\]\.

Позитивний бік: [*orchestration*](<Orchestration>) зручна для людей і debugger, бо тримає послідовні дії поруч у коді\. Тому synchronous interaction є типовим режимом комунікації в багатьох проєктах\.

### Notifications \(pub/sub\) and shared data

Service може щось зробити, опублікувати notification або записати результати до shared datastore для обробки іншими services і забути про завдання, бо свою роль він завершив\. [*Choreography*](<Choreography>) resource\-efficient, але для розуміння або налагодження всього сценарію використання потрібно знаходити й читати кілька шматків коду, розкиданих по кількох services\.

### \(inexact\) No communication

Нарешті, деякі види services, а саме [*device drivers*](#inexact-device-drivers-pedestal) і [*Nanoservices*](#inexact-nanoservices-api-layer), ніколи не комунікують між собою\. Строго кажучи, такі services не утворюють систему; натомість це ізольовані *Monoliths*, якими керує вищорівневий компонент \(OS kernel для drivers, client або [*Gateway*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) для *Nanoservices*\)\.

Водночас цікавий факт: якщо services не комунікують між собою, головні недоліки архітектури *Services* зникають:

- Немає повільної й error\-prone interservice communication \(вони ніколи не комунікують\!\)\.
- Не важко налагоджувати multi\-service use cases \(таких сценаріїв немає\!\)\.
- Services не пошкоджують дані під час crash \(немає distributed transactions\)\.


## Варіанти за розміром

Нарешті, найпростіша класифікація компонентів, розділених за піддоменами, — за їхнім розміром:

### Whole subdomain: [\(Sub\-\)Domain Services, Macroservices](<Sandwich#service-based-architecture>)

Кожен *Domain Service* \[[FSA](<Books referenced#fsa>)\] \(*Macroservice*\) у [*Service\-Based Architecture*](#service-based-architecture-sba-macroservices) реалізує цілий піддомен\. Це продукт повної зайнятості dedicated team\. Проєкт навряд чи матиме понад 10 таких services \(частково тому, що кількість top\-level subdomains у будь\-якому домені зазвичай обмежена\)\.

### Part of a subdomain: [Microservices](#microservices)

Прихильники *Microservices* оцінюють найкращий розмір компонента їхньої архітектури як менше місяця розробки однією командою\. Це дає змогу повністю переписати компонент замість refactoring, якщо вимоги зміняться\. Коли команда завершує один microservice, вона може почати працювати над іншим, імовірно спорідненим, усе ще підтримуючи попередній\. Проєкт, ймовірно, міститиме від десятків до кількох сотень microservices\.

### Class\-like: [Actors](#actors)

[*Actor*](https://volodymyrpavlyshyn.medium.com/actors-actor-systems-as-massively-distributed-scalability-architecture-5e40f5ea9e86) — це object з message\-based interface\. Їх використовують відповідно\. Хоча розмір actor може варіюватися, як і розмір OOP class, його все одно дуже ймовірно пише один програміст\.

### Single function: FaaS, Nanoservices

[*Nanoservice*](https://medium.com/@ido.vapner/unlocking-the-power-of-nano-services-a-new-era-in-microservices-architecture-22647ea36f22) — це одна function \([FaaS](https://en.wikipedia.org/wiki/Function_as_a_service) \[[DDS](<Books referenced#dds>)\]\), зазвичай розгорнута до *serverless* provider\. Nanoservices використовують як handlers API methods або як building blocks для [*Pipelines*](<Pipeline>)\.

## Варіанти за внутрішньою структурою

Service не обов'язково монолітний усередині\. Оскільки service інкапсульований від користувачів своїм інтерфейсом, він може мати будь\-яку внутрішню структуру\. Найпоширеніші випадки, які можна змішувати між собою:

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Subtypes%20of%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Subtypes%20of%20Services.png" alt="Monolithic service, layered service, hexagonal services, scaled service і Cell, з'єднані в одну систему." loading="lazy" width=100%/>
</a>
</div>

### [Monolithic](<Monolith>) service

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Monolithic.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Monolithic.png" alt="Діаграма monolithic component." loading="lazy" width=27%/>
</a>
</div>

*Monolithic service* — це service без визначеної внутрішньої структури, ймовірно достатньо малий, щоб дозволити повне переписування замість refactoring — ідеал прихильників [*Microservices*](#microservices)\. Його simple & stupid реалізувати, але він покладається на зовнішні джерела persistent data\. Наприклад, *device drivers* і [*Actors*](#actors) зазвичай отримують свою \(persisted\) конфігурацію під час initialization\. Monolithic backend service може отримувати всі потрібні дані у вхідних requests, через query до іншого service або читаючи їх із [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>)\.

### [Hexagonal](<Hexagonal Architecture>) service

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Hexagonal.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Hexagonal.png" alt="Core, з'єднаний із protocol adapter, Database Abstraction Layer із database позаду та adapter із library позаду." loading="lazy" width=100%/>
</a>
</div>

*Hexagonal service* має зовнішні залежності, ізольовані за vendor\-agnostic interfaces\.

Це реальне застосування [*Hexagonal Architecture*](<Hexagonal Architecture>), яке одночасно гарантує, що бізнес\-логіка не залежить від конкретних технологій, і захищає від vendor lock\-in\. Дуже рекомендовано для довгоживучих проєктів\.

### [Scaled](<Shards>) service

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Scaled.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Scaled.png" alt="Stateless instances між load balancer і database; stateful shards за sharding proxy." loading="lazy" width=100%/>
</a>
</div>

У *scaled services* є кілька [*instances*](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) service\. У більшості випадків вони [*спільно використовують database*](<Shared Repository>) \(хоча іноді database може бути [*sharded*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) або [*replicated*](<Shards#persistent-copy-replica>) разом із service, який її використовує\) і отримують requests через [*Load Balancer* або *Sharding Proxy*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>)\.

### [Layered](<Layers>) service

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Layered.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Layered.png" alt="Integration, core і database layers." loading="lazy" width=84%/>
</a>
</div>

*Layered service* [поділено на *layers*](<Layered Services#orchestrated-three-layered-services>)\. Цей підхід дуже поширений і в backend *\(micro\-\)services*, де принаймні database відокремлена від бізнес\-логіки, і в *device drivers* у system programming, де hardware\-specific low\-level interrupt handlers і register access відокремлені від main logic та high\-level OS interface\.

Layering дає всі переваги патерна [*Layers*](<Layers>), включно з підтримкою [conflicting forces](<Forces, asynchronicity, and distribution>), що може проявлятися, наприклад, як можливість розгорнути database на dedicated server у backend або як дуже низька latency у hardware\-facing layer device driver\.

Ще одна перевага походить від існування верхнього integration layer, який може [orchestrate interactions with other services](<Orchestration#mutual-orchestration>), ізолюючи нижчі layers від зовнішніх залежностей\.

### [Cell](<Hexagonal Architecture#cell-cluster-domain>) \(WSO2 definition\) \(service of services\), Domain \(Uber definition\), Cluster

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Cell.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Cell.png" alt="Три subservices за Cell gateway. Два з них спільно використовують database." loading="lazy" width=100%/>
</a>
</div>

Коли service розділяють на набір subservices, він утворює [різновид *Hexagonal Architecture*](<Hexagonal Architecture#cell-cluster-domain>) під назвою [*Cell*](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md) \(назва WSO2\), [*Domain*](https://www.uber.com/blog/microservice-architecture/) \(назва Uber\) або *Cluster* \[[DEDS](<Books referenced#deds>)\]\. Уся вхідна комунікація проходить через [*Cell Gateway*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), який інкапсулює *Cell* від його середовища\. Вихідна комунікація може залучати *Cell Gateway* або dedicated [*Adapters*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) \(*Anticorruption Layer* \[[DDD](<Books referenced#ddd>)\]\)\. *Cell* може розгорнути власний [*Middleware*](<Middleware>) та/або [*спільно використовувати database*](<Shared Repository>) між своїми компонентами\.

[*Cell\-Based Architecture*](<Hierarchy#in-depth-hierarchy-cell-based-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services>) \([за WSO2](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md), на відміну від [аліаса Amazon](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/what-is-a-cell-based-architecture.html) для [*Shards*](<Shards>)\) з'являється, коли потрібно рекурсивно розділити service: або тому, що він виріс надто великим, або тому, що для його частин має сенс використовувати кілька несумісних технологій\. Його також можна застосувати для групування services, якщо їх у системі забагато\.

[*Domain\-Oriented Microservice Architecture*](<Service-Oriented Architecture (SOA)#domain-oriented-microservice-architecture-doma>) \(DOMA\) — це layered system у стилі [*SOA*](<Service-Oriented Architecture (SOA)>), побудована з *Cells*\.

## Приклади

*Services* всюдисущі серед advanced architectures, які або будуються навколо шару services, що містить основну бізнес\-логіку \([*Proxy*](<Proxy>), [*Orchestrator*](<Orchestrator>), [*Middleware*](<Middleware>) і [*Shared Repository*](<Shared Repository>)\), або використовують малі services як розширення головного monolithic component \([*PlugIns*](<Plugins>) і [*Hexagonal Architecture*](<Hexagonal Architecture>)\)\. [*Polyglot Persistence*](<Polyglot Persistence>), [*Backends for Frontends*](<Backends for Frontends (BFF)>) і [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>) повністю розкладають систему на взаємопов'язані layers of services\. [*Hierarchy*](<Hierarchy>) і [*Mesh*](<Mesh>) потребують, щоб services реалізували або використовували polymorphic interface для спрощення компонентів, які ними керують\.

Приклади *Services*:

- [*Service\-Based Architecture*](#service-based-architecture-sba-macroservices) із services розміру піддомену, які можуть спільно використовувати database\.
- Highly scalable і зазвичай менші [*Microservices*](#microservices)\.
- [*Actors*](#actors), схожі на класи з асинхронними інтерфейсами\.
- [*Nanoservices*](#inexact-nanoservices-api-layer) — stand\-alone functions, розгорнуті в cloud\.
- [*Device Drivers*](#inexact-device-drivers-pedestal), що взаємодіють з апаратними компонентами всередині operating system\.


### [Service\-Based Architecture](<Sandwich#service-based-architecture>) \(SBA\), [Macroservices](#whole-subdomain-sub-domain-services-macroservices)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service-Based%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service-Based%20Architecture.png" alt="Три взаємопов'язані services, два з яких спільно використовують database." loading="lazy" width=100%/>
</a>
</div>

Це найпростіше використання *Services*, де кожен піддомен отримує виділений компонент\. *Service\-Based Architecture* \(*SBA*\) \[[FSA](<Books referenced#fsa>)\] або *Macroservices* зазвичай складається з кількох coarse\-grained services, деякі з яких можуть [*спільно використовувати database*](<Shared Repository>) і тому мають мало прямої комунікації\. Часто також присутній [*API Gateway*](<Orchestrator#api-gateway>), що робить *SBA* різновидом [*Sandwich*](<Sandwich>)\.

### Microservices

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Microservices.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Microservices.png" alt="Кілька instances кількох services, з'єднаних зі своїми sidecars, які з'єднані зі shared mesh engine. Instances кожного service звертаються до його single database." loading="lazy" width=100%/>
</a>
</div>

*Microservices* \[[MP](<Books referenced#mp>), [FSA](<Books referenced#fsa>)\] зазвичай менші за компоненти *Service\-Based Architecture* і мають кілька services на піддомен із суворим decoupling: без [*Shared Database*](<Shared Repository>), із незалежним \(і часто dynamic\) scaling та deployment\. Навіть [*orchestration*](<Orchestration>) і distributed transactions \([*Sagas*](<Orchestrator#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator>)\) вважають ознакою поганого дизайну\.

*Microservices* підходять loosely coupled domains із частинами, які [радикально відрізняються](https://medium.com/swlh/stop-this-microservices-madness-8e4e0695805b) і forces, і technologies\. Будь\-яка спроба використати їх для незнайомого домену [накликає біду](https://martinfowler.com/bliki/MonolithFirst.html)\. Деякі автори наполягають, що “micro\-” означає, що microservice не повинен мати scope більший за кілька тижнів роботи programming team\. Це дає змогу переписати його з нуля замість refactoring\. Інші стверджують, що надто висока granularity робить усе [overcomplicated](https://dwmkerr.com/the-death-of-microservice-madness-in-2018/)\. Така різноманітність думок може означати, що застосовність і саме визначення *Microservices* відрізняються від домену до домену\.

Ця архітектура зазвичай покладається на [*Service Mesh*](<Middleware#service-mesh>) для [*Middleware*](<Middleware>), де common functionality, наприклад logging, реалізована в colocated [*Sidecars*](<Proxy#on-the-system-side-sidecar>)\. Шар [*Orchestrators*](<Orchestrator>) \(званий *Integration Microservices*\) [може бути присутнім](https://github.com/wso2/reference-architecture/blob/master/api-driven-microservice-architecture.md), що дає [*Cell\-Based Architecture*](<Hierarchy#in-depth-hierarchy-cell-based-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services>) або [*Backends for Frontends*](<Backends for Frontends (BFF)>)\.

*Dynamically scaled* [*Pools*](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) service instances поширені завдяки elasticity cloud hosting\. Extreme elasticity потребує [*Space\-Based Architecture*](<Mesh#space-based-architecture>), яка ставить вузол [distributed in\-memory database](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>) у кожен *Sidecar*\.

> Деякі автори [розрізняють](https://medium.com/@ali.gelenler/architectural-styles-vs-architectural-patterns-7fab51713470) *architectural patterns* і *architecture styles* \(*architectures*\) \[[FSA](<Books referenced#fsa>), [MP](<Books referenced#mp>)\]\. Різниця схожа на різницю між libraries і frameworks: ви використовуєте library або pattern \(наприклад поділ компонента на [*Layers*](<Layers>) або [*Services*](#)\), коли вважаєте, що це допоможе вашим потребам, але будуєте всю систему за правилами framework або style \(наприклад *Microservices* чи [*Enterprise SOA*](<Service-Oriented Architecture (SOA)#enterprise-soa>)\)\. Ця книжка не акцентує цю різницю; натомість вона зводить styles до комбінацій patterns\.

### [Actors](<Mesh#actors>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Actors.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Actors.png" alt="Actors, що працюють поверх actor framework." loading="lazy" width=100%/>
</a>
</div>

[*Actor*](https://volodymyrpavlyshyn.medium.com/actors-actor-systems-as-massively-distributed-scalability-architecture-5e40f5ea9e86) — це сутність із private data і public message queue\. Вони схожі на objects, але actors комунікують лише надсиланням асинхронних messages\. Те, що один execution thread може обслуговувати тисячі actors, робить actor systems надзвичайно легким підходом до asynchronous programming\. Оскільки actor зазвичай single\-threaded, у коді немає місця для *mutexes* і *deadlocks*, а також можливо [replay events](https://martinfowler.com/eaaDev/EventSourcing.html)\. Non\-blocking [*Proactors*](<Monolith#proactor-one-thread-many-tasks>) часто використовують у [real\-time systems](<Four kinds of software#control-real-time-hardware-input>)\.

*Actors* давно використовують у telephony \(домені, де real\-time communication зустрічається зі складною логікою й малими ресурсами\), а з винайденням distributed runtime environments \(наприклад Erlang/OTP або Akka\) вони знайшли місце в messengers і banking, яким потрібно з'єднувати мільйони користувачів і забезпечувати кожному personalized experience та history\. Кожен користувач отримує actor, що представляє його в системі, комунікуючи і з іншими actors \(утворюючи різновид [*Mesh*](<Mesh>)\), і з клієнтськими застосунками користувача\.

Якщо трохи узагальнити, можна вивести, що будь\-який server або backend service є actor, бо його data недоступні ззовні, а asynchronous IP packets — єдиний засіб комунікації\. Services [*Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>) близько відповідають цьому визначенню\.

> [*Deadlock*](https://en.wikipedia.org/wiki/Deadlock_(computer_science)) відбувається, коли кілька потоків у системі чекають один на одного, щоб звільнити унікальні ресурси, які кожен уже захопив\. Оскільки жоден потік, залучений у *deadlock*, не може продовжити роботу, система не може завершити завдання\. Single\-threaded actor не може *deadlock*, бо в ньому із самого початку немає кількох потоків\.

### \(inexact\) [Nanoservices](<Pipeline#function-as-a-service-faas-nanoservices-pipelined>) \(API layer\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Nanoservices%20-%20API%20Layer.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Nanoservices%20-%20API%20Layer.png" alt="Nanoservices для Get і Post methods між client і shared database." loading="lazy" width=82%/>
</a>
</div>

Хоча *Nanoservices* визначаються своїм розміром \(одна function\), а не system topology, я хочу згадати конкретний приклад із книжки Diego Zanon *Building Serverless Web Applications*\. Він цікавий тим, що містить один layer ізольованих functions \(кожна надає один API method\), які можуть спільно використовувати functionality, включаючи код зі спільного repository\. Оскільки nanoservices такого типу ніколи не взаємодіють напряму \([вони покладаються](<Shared data>) на [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) натомість\), типові недоліки *Services* \(погане налагодження й висока latency\) до них не застосовуються\.

### \(inexact\) [Device Drivers](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), [Pedestal](<Hexagonal Architecture#pedestal>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Drivers.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Drivers.png" alt="Applications викликають System Call Interface, який диспетчеризує їхні requests до device drivers." loading="lazy" width=100%/>
</a>
</div>

Операційна система має ефективно працювати з непередбачуваною комбінацією апаратних компонентів, кожен із яких може походити від різних виробників\. Неможливо знати всі комбінації заздалегідь\. Тому вона будує [*Pedestal*](https://alistair.cockburn.us/hexagonal-architecture), використовуючи один service \(званий [*driver*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>)\) на hardware device\. Driver *adapts* manufacturer\- and model\-specific hardware interface до generic interface OS *kernel*, дозволяючи kernel працювати з керованим hardware без детального знання моделі\. Усередині driver зазвичай [*layered*](<Layers#embedded-systems>):

- Найнижчий layer, званий [*Hardware Abstraction Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) \(*HAL*\), надає model\-independent interface для цілої родини devices від виробника\.
- Наступний layer driver, імовірно, містить manufacturer\-specific algorithms для ефективного використання hardware\.
- Третій layer, якщо присутній, імовірно займається high\-level tasks, спільними для всіх devices цього типу, які можуть реалізувати kernel programmers\.


Уся система kernel, drivers і користувацьких застосунків утворює архітектуру [*Microkernel*](<Microkernel>), яка з'єднує resource consumers і resource providers\. Оскільки drivers не повинні координуватися між собою \(це робить kernel\), вони насправді не утворюють систему *Services* і тому не мають відповідних недоліків\.

## Еволюції

*Services* мають широкий спектр еволюцій, як і інші базові метапатерни\. Нижче наведено підсумок; деталі — в [Appendix E](<Evolutions of architectures>)\.

### [Еволюції, що реструктурують services](<Evolutions of Services that restructure services>)

*Services* добре працюють, коли кожен service відповідає піддомену й розробляється однією командою\. Якщо ці припущення змінюються, services потрібно реструктурувати:

- Новий feature request може з'явитися поза всіма наявними піддоменами, створюючи новий service, або service може вирости надто великим для однієї команди, що вимагатиме поділу\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Split.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Split.png" alt="Service поділено навпіл." loading="lazy" width=100%/>
</a>
</div>

- Два services можуть стати настільки strongly coupled, що їм краще об'єднатися, або всю систему може знадобитися склеїти назад у [*Monolith*](<Monolith>), якщо domain knowledge змінюється або interservice communication сильно погіршує продуктивність\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Merge.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Merge.png" alt="Два services об'єднано." loading="lazy" width=100%/>
</a>
</div>

- Або coupled services можна згрупувати в co\-deployed [*Cells*](<Hexagonal Architecture#cell-cluster-domain>), щоб зменшити operational complexity\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Cluster.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Cluster.png" alt="Services згруповано в Cells, що зменшує їхні interdependencies." loading="lazy" width=100%/>
</a>
</div>

### [Еволюції, що додають шари](<Evolutions of Services that add layers>)

Найпоширеніші модифікації системи *Services* залучають додаткові system\-wide layers, які компенсують нездатність services [спільно використовувати](<Sharing functionality or data among services>) щось між собою:

- [*Middleware*](<Middleware>) відстежує всі розгорнуті service instances\. Він опосередковує комунікацію між ними й може керувати scaling та failure recovery\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20add%20Middleware.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20add%20Middleware.png" alt="Communication aspect services може покриватися dedicated middleware." loading="lazy" width=100%/>
</a>
</div>

- [*Sidecars*](<Proxy#on-the-system-side-sidecar>) [*Service Mesh*](<Middleware#service-mesh>) утворюють virtual layer shared libraries для [*Microservices*](#microservices), які він hosts\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Multifunctional%20-%20Service%20Mesh.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Multifunctional%20-%20Service%20Mesh.png" alt="Scaled services reside на shared layer sidecars, розміщеному поверх shared mesh engine. Усі instances кожного service звертаються до database цього service." loading="lazy" width=100%/>
</a>
</div>

- [*Shared Database*](<Shared Repository>) спрощує початкові фази розробки й interservice communication та дозволяє використовувати *Services* у [data\-centric domains](<Shared data>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20to%20Shared%20Database.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20to%20Shared%20Database.png" alt="Дані individual services об'єднано у shared repository." loading="lazy" width=100%/>
</a>
</div>

- [*Proxies*](<Proxy>) стоять між системою та її clients і дбають про shared aspects, які інакше потрібно було б реалізувати в кожному service\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20add%20Proxy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20add%20Proxy.png" alt="Generic aspects services переходять до shared proxy." loading="lazy" width=100%/>
</a>
</div>

- [*Orchestrator*](<Orchestrator>) — єдине місце, де живе high\-level logic усіх use cases\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20use%20Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20use%20Orchestrator.png" alt="Application logic винесено з individual services у shared orchestrator." loading="lazy" width=100%/>
</a>
</div>

- Перетворення *Services* на [*Sandwich*](<Sandwich>) значно спрощує їхню інтеграцію\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20to%20Sandwich.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20to%20Sandwich.png" alt="Application і data parts services відокремлено від domain logic і об'єднано в system-wide layers, утворюючи Sandwich." loading="lazy" width=100%/>
</a>
</div>

### Еволюції окремих services

Кожен service починається або як [*Monolith*](<Monolith>), або як [*Layers*](<Layers>) і може пройти відповідні еволюції:

- [*Layers*](<Layers>) допомагають повторно використовувати third\-party components \(наприклад database\), організувати код, підтримати conflicting forces, а верхній layer service може [orchestrate other services](<Orchestration#mutual-orchestration>)\.
- [*Sandwich*](<Sandwich>) або [*Cell*](<Hexagonal Architecture#cell-cluster-domain>) ділять код на менші компоненти й дозволяють deployment кількома командами\.
- Service може використовувати [*Load Balancer*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) або load balancing [*Middleware*](<Middleware>) для scaling\. Його [*instances*](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) зазвичай покладаються на [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) для persistence\.
- [*Polyglot Persistence*](<Polyglot Persistence>) або [*CQRS*](<Layered Services#command-query-responsibility-segregation-cqrs>) можна використати всередині service для покращення продуктивності data layer\.
- [*CQRS Views*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) або [*Query Service*](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>) допомагають реконструювати стан інших services з *event sourcing*\.
- [*Hexagonal Architecture*](<Hexagonal Architecture>) ізолює бізнес\-логіку service від зовнішніх залежностей\.
- У рідкісних випадках [*Plugins*](<Plugins>) або [*Scripts*](<Microkernel#interpreter-script-domain-specific-language-dsl>) допомагають варіювати поведінку service\.


## Підсумок

*Services* працюють із великими проєктами, ділячи їх на менші компоненти, вирівняні за піддоменами, якими можуть займатися виділені команди\. Вони можуть відрізнятися технологіями й quality attributes\. Однак services важко співпрацюють у всьому: від спільного використання даних до налагодження, і мають вроджений штраф продуктивності\. Є кілька проміжних варіантів між [*Monolith*](<Monolith>) і *Distributed Services*, які мають м'якші переваги й недоліки\.

| \<\< [Layers](<Layers>) | ^ [Базові метапатерни](<Basic metapatterns>) ^ | [Pipeline](<Pipeline>) \>\> |
| --- | --- | --- |
