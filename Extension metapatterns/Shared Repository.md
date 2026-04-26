<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Shared%20Repository.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Shared%20Repository.png" alt="Діаграма Services зі спільним репозиторієм у координатах абстрактність-піддомен-шардинг." loading="lazy" width=100%/>
</a>
</div>

*Знання саме по собі є силою\.* Ділитися даними просто \(& тупо\)\.

<ins>Відомий як:</ins> Shared Repository \[[POSA4](<Books referenced#posa4>)\]\.

<ins>Структура:</ins> Шар даних, спільний для високорівневих компонентів\.

<ins>Тип:</ins> Розширення для [*Services*](<Services>) або [*Shards*](<Shards>)\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Підтримує домени зі зв'язаними даними | Єдина точка відмови |
| Реалізує аспекти доступу до даних і синхронізації \(узгодженість\) | Усі сервіси залежать від схеми спільних даних |
| Допомагає заощадити на обладнанні, ліцензіях, трафіку й адмініструванні | Одна технологія бази даних може не однаково добре пасувати потребам усіх сервісів |
| Швидкий старт проєкту | Обмежує масштабованість |

<ins>Посилання:</ins> \[[DDIA](<Books referenced#ddia>)\] уся про бази даних; \[[FSA](<Books referenced#fsa>)\] має розділи про *Service\-Based Architecture* і *Space\-Based Architecture*; \[[DEDS](<Books referenced#deds>)\] працює зі *Shared Event Store\.*

*Shared Repository* будує комунікацію в системі навколо її даних, що природно для [орієнтованих на дані доменів](<Shared data>) і кількох [екземплярів сервісу без стану](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>), та часто може спростити розробку системи [*Services*](<Services>), яким потрібно обмінюватися даними\. Він покриває такі аспекти:

- Зберігання всіх доменних даних\.
- Підтримання самоугодженості даних через атомарні транзакції для використання прикладним кодом\.
- Комунікація між сервісами \(якщо репозиторій підтримує сповіщення про зміну даних\)\.
- Агрегація даних і аналітика \(якщо рушій бази даних підтримує складні запити\)\.


Недоліки — широка зв'язаність \(важко змінити річ, яку використовують у багатьох місцях по всій системі\) і обмежена масштабованість \(навіть розподілені бази даних борються з розподіленими блокуваннями і потребою підтримувати дані вузлів синхронізованими\)\.

<a id="performance"></a>

### Продуктивність

Спільна база даних із гарантіями узгодженості \([ACID](https://en.wikipedia.org/wiki/ACID)\), імовірно, зменшує загальне споживання ресурсів порівняно з однією базою на сервіс \(бо сервісам не потрібно реалізовувати й оновлювати [*CQRS views*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) даних інших сервісів\), але збільшує затримку й може стати вузьким місцем продуктивності системи\. Крім того, використовуючи спільну базу даних, сервіси втрачають можливість обирати технології баз даних, які найкраще пасують їхнім задачам і даним\.

Інша небезпека — блокування записів усередині бази даних\. Різні сервіси можуть використовувати різний порядок таблиць у транзакціях, потрапляючи в взаємні блокування в рушії бази даних, що проявляються як тайм-аути транзакцій\.

Нетранзакційні розподілені бази даних можуть бути дуже швидкими, коли розміщені разом із сервісами \(див\. [*Space\-Based Architecture*](<Mesh#space-based-architecture>)\), але споживання ресурсів стає дуже високим через пов'язане дублювання даних \(бо кожен екземпляр кожного сервісу отримує копію всього набору даних\), а одночасні записи можуть пошкодити дані \(спричинити неузгодженості або конфлікти злиття\)\.

<a id="dependencies"></a>

### Залежності

Зазвичай кожен сервіс залежить від репозиторію\. Якщо репозиторій не надає сповіщень про зміни даних, сервісам може знадобитися пряме спілкування; у такому разі вони також залежатимуть один від одного через [*хореографію*](<Choreography>) або *взаємну* [*оркестрацію*](<Orchestration>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/SharedRepository-1.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/SharedRepository-1.png" alt="Якщо спільний репозиторій підтримує сповіщення, сервіси залежать лише від репозиторію. Інакше кожен сервіс також залежить від своїх джерел подій." loading="lazy" width=100%/>
</a>
</div>

Залежність від технології репозиторію і схеми даних небезпечна для довготривалих проєктів, бо обидві рано чи пізно можуть потребувати змін\. Розв'язування коду від сховища даних робиться через [ще один шар непрямості](https://en.wikipedia.org/wiki/Fundamental_theorem_of_software_engineering), який називається [*Database Abstraction Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) \(*DAL*\), *Database Access Layer* \[[POSA4](<Books referenced#posa4>)\] або *Data Mapper* \[[PEAA](<Books referenced#peaa>)\]\. DAL, який перекладає між схемою даних і API бази даних з одного боку та SPI бізнес-логіки з іншого, може жити всередині кожного сервісу або обгортати базу даних:

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/SharedRepository-2.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/SharedRepository-2.png" alt="Кожен сервіс може мати приватний Database Abstraction Layer, або може бути один спільний Database Abstraction Layer, розміщений разом зі спільним репозиторієм." loading="lazy" width=100%/>
</a>
</div>

Проте DAL не прибирає спільних залежностей, а лише додає певну гнучкість\. Схоже, існує особливий тип зв'язності через спільні компоненти: якщо одному сервісу потрібно змінити схему або технологію бази даних, щоб краще відповідати своїм потребам, він не може цього зробити, бо інші компоненти покладаються на стару схему й технологію \(і використовують їх\)\. Навіть розгортання другої бази даних, приватної для сервісу, часто не є варіантом, бо немає зручного способу підтримувати бази даних синхронізованими\.

<a id="applicability"></a>

### Застосовність

*Shared Repository* <ins>добрий</ins> для:

- *Орієнтованих на дані доменів\.* Якщо більшість даних вашого домену використовується в кожному піддомені, тримати будь-яку їх частину приватною для одного сервісу буде болем у дизайні системи\. Приклади включають [систему резервування квитків](<Shared data>) і навіть гру minesweeper\.
- *Масштабованого сервісу\.* Коли ви запускаєте кілька [екземплярів](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) сервісу, як у [*Microservices*](<Services#microservices>), екземпляри, ймовірно, будуть ідентичними й без стану, а дані сервісу винесені в базу даних, спільну для екземплярів\.
- *Величезних наборів даних\.* Іноді потрібно працювати з великою кількістю даних\. Нерозумно \(тобто дорого\) передавати їх потоком і реплікувати між сервісами лише заради забезпечення їхньої ізоляції\. Поділіться ними натомість\. Якщо дані не вміщуються у звичайну базу даних, якийсь тип [*Space\-Based Architecture*](<Mesh#space-based-architecture>) \(яку [саме для цього винайшли](https://en.wikipedia.org/wiki/Space-based_architecture#History)\) може стати вашим другом\.
- *Швидких простих проєктів\.* Не переінженерюйте, якщо проєкт не проживе достатньо довго, щоб отримати користь від своєї гнучкості\. Також можна заощадити долар-другий на сховищі\.


*Shared Repository* <ins>поганий</ins> для:

- *Швидко еволюціонуючих, складних проєктів\.* Оскільки все змінюється, ви просто не зможете придумати стабільну схему, а кожна зміна схеми бази даних ламає всі сервіси\.
- *Різних сил і алгоритмів\.* Різні сервіси можуть потребувати різних типів баз даних для ефективної роботи\.
- *Big data з випадковими записами\.* Ваші дані не вміщуються на одному сервері\. Якщо ви хочете уникнути конфліктів запису, потрібно тримати всі вузли бази даних синхронізованими, що вбиває продуктивність\. Якщо дозволити їм усім асинхронно транслювати свої зміни, ви отримаєте колізії\. Можливо, спершу варто розв'язати й [*shard*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) дані настільки, наскільки можливо, а потім звернути увагу на езотеричні бази даних, спеціалізовані кеші і навіть спеціально створене [*Middleware*](<Middleware>), щоб вибратися з проблеми\.


<a id="relations"></a>

### Зв'язки

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Shared%20Repository.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Shared%20Repository.png" alt="Shared repository для Services, Shards і Service-Oriented Architecture." loading="lazy" width=100%/>
</a>
</div>

*Shared Repository*:

- Розширює [*Services*](<Services>), [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>), [*Shards*](<Shards>) або іноді [*Layers*](<Layers>)\.
- Є частиною [*Sandwich*](<Sandwich>), [persistent *Middleware*](<Middleware#persistent-event-log-shared-event-store>) або [*Nanoservices*](<Pipeline#function-as-a-service-faas-nanoservices-pipelined>)\.
- [Тісно пов'язаний](https://itnext.io/a-practical-guide-to-modular-monoliths-with-net-59da23c01137) із [*Middleware*](<Middleware>)\.
- Може бути реалізований через [*Mesh*](<Mesh>)\.


## Приклади

*Shared Repository* — споріднений із [*Middleware*](<Middleware>)\. Якщо *Middleware* допомагає прямій комунікації між сервісами \(*shared-nothing* обмін повідомленнями\), то *Shared Repository* дає їм непряму комунікацію через доступ до зовнішнього стану \(подібно до *shared memory*\), який зазвичай зберігає всі дані домену\.

*Shared Repository* може надавати узагальнений інтерфейс \(наприклад SQL\) або спеціалізований API \(з обізнаним про домен [*Adapter*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) / [*ORM*](https://en.wikipedia.org/wiki/Object%E2%80%93relational_mapping) для бази даних\)\. *Repository* може бути чим завгодно: від тривіальної файлової системи ОС або блоку пам'яті, доступного всім компонентам, до звичайної бази даних або розподіленого [*tuple space*](https://en.wikipedia.org/wiki/Tuple_space) на основі [*Mesh*](<Mesh>):

- [*Shared Database*](#shared-database-integration-database-data-domain-database-of-service-based-architecture), [*Shared File System*](#shared-file-system) і [*Shared Memory*](#shared-memory) — саме те, що ви думаєте\.
- [*Blackboard*](#blackboard) надає спільний простір рішень для співпраці кількох алгоритмів над задачею\.
- [*Data Grid*](#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache) — розподілена база даних у пам'яті, яка реплікує дані між багатьма екземплярами різних сервісів\.
- [*Persistent Event Log*](#persistent-event-log-shared-event-store) зберігає кожне повідомлення, надіслане між сервісами, для можливого майбутнього використання\.
- [*Stamp Coupling*](#inexact-stamp-coupling) — підхід до збирання даних, розподілених між компонентами *Pipeline*\.


<a id="shared-database-integration-database-data-domain-database-of-service-based-architecture"></a>

### Shared Database, Integration Database, Data Domain, Database of [Service\-Based Architecture](<Sandwich#service-based-architecture>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Shared%20Database.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Shared%20Database.png" alt="Кілька сервісів звертаються до спільної бази даних і опційно спілкуються одне з одним напряму." loading="lazy" width=93%/>
</a>
</div>

*Shared Database* \[[EIP](<Books referenced#eip>)\], [*Integration Database*](https://martinfowler.com/bliki/IntegrationDatabase.html)*,* або *Data Domain* \[[SAHP](<Books referenced#sahp>)\] — одна база даних, доступна кільком [сервісам](<Services>)\. Сервіси можуть підписуватися на тригери зміни даних у самій базі або прямо повідомляти одне одного про доменні події\. Останнє часто трапляється в [*Service\-Based Architecture*](<Services#service-based-architecture-sba-macroservices>), яка складається з великих сервісів, присвячених піддоменам\.

<a id="shared-file-system"></a>

### Shared File System

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Shared%20files.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Shared%20files.png" alt="Алгоритм обробляє пакет вхідних файлів і записує вихідні файли. Його вихід стає входом для іншого алгоритму. Алгоритми утворюють конвеєр." loading="lazy" width=100%/>
</a>
</div>

Оскільки файлова система є різновидом спільного словника, запис і читання файлів можна використовувати для передавання даних між застосунками\. [Обробний](<Four kinds of software#streaming-continuous-raw-data-input>) [*Pipeline*](<Pipeline>), який зберігає проміжні результати у файлах, виграє від можливості перезапустити обчислення з останнього успішного кроку, бо файли постійні \[[DDIA](<Books referenced#ddia>)\]\.

<a id="shared-memory"></a>

### Shared Memory

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Shared%20memory.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Shared%20memory.png" alt="Ділянки спільної пам'яті (кільцеві буфери) між двома процесами утворюють пару каналів подій." loading="lazy" width=100%/>
</a>
</div>

Кілька акторів \(процеси, модулі, драйвери пристроїв\) спілкуються через одну або кілька взаємно доступних структур даних \(масиви, дерева або словники\)\. Доступ до спільного об'єкта може потребувати певної синхронізації \(наприклад взяття *mutex*\) або використовувати [*атомарні змінні*](https://codescoddler.medium.com/concurrency-made-simple-the-role-of-atomic-variables-8327b9b35023)\. Попри те, що комунікація через *спільну пам'ять* є заклятим ворогом \([*shared-nothing*](https://www.scylladb.com/glossary/shared-nothing-architecture/)\) обміну повідомленнями, її фактично використовують для реалізації обміну повідомленнями: високонавантажені багатопроцесні системи \(веббраузери і високочастотний трейдинг\) покладаються на поштові скриньки у спільній пам'яті для обміну повідомленнями між своїми [складовими процесами](<Services#multiple-processes>)\.

<a id="blackboard"></a>

### [Blackboard](<Sandwich#blackboard-system>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Blackboard.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Blackboard.png" alt="Blackboard System містить керування, яке оркеструє джерела знань, що звертаються до blackboard зі спільними даними." loading="lazy" width=100%/>
</a>
</div>

[*Blackboard*](https://hillside.net/plop/plop97/Proceedings/lalanda.pdf) \[[POSA1](<Books referenced#posa1>), [POSA4](<Books referenced#posa4>)\] використовували для недетермінованих обчислень, де кілька алгоритмів конкурували й співпрацювали, поступово будуючи розв'язання з неповних входів\. Компонент *керування* \([*Orchestrator*](<Orchestrator>)\) планує роботу кількох *джерел знань* \([*Services*](<Services>)\), які інкапсулюють алгоритми обробки даних, збережених у *blackboard* \(*Shared Repository*\), названому на честь відомого інструмента співпраці для мозкового штурму\. Цей підхід, імовірно, був витіснений згортковими нейронними мережами\.

Приклади: кілька сценаріїв використання [згадані у Wikipedia](https://en.wikipedia.org/wiki/Blackboard_system)\.

<a id="data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache"></a>

### Data Grid of [Space\-Based Architecture](<Sandwich#space-based-architecture>) \(SBA\), [Replicated Cache, Distributed Cache](<Proxy#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Data%20Grid.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Data%20Grid.png" alt="Шар масштабованих processing units, кожна з яких з'єднана з вузлом бази даних у пам'яті через рушій реплікації даних, що спілкується з постійною базою даних через readers і writers." loading="lazy" width=100%/>
</a>
</div>

[*Space\-Based Architecture*](https://en.wikipedia.org/wiki/Space-based_architecture) \(*SBA*\) \[[SAP](<Books referenced#sap>), [FSA](<Books referenced#fsa>)\] — це [*Service Mesh*](<Mesh#service-mesh>) \([*Middleware*](<Middleware>) на основі [*Mesh*](<Mesh>) із принаймні одним [*Proxy*](<Proxy>) на екземпляр сервісу\), який також реалізує [*tuple space*](https://en.wikipedia.org/wiki/Tuple_space) у пам'яті \(спільний словник\)\. Хоча він не надає повноцінного інтерфейсу бази даних, він має дуже добру продуктивність, еластичність і відмовостійкість, а деякі реалізації дозволяють працювати з наборами даних, значно більшими за все, що можуть проковтнути звичайні бази даних\. Недоліки включають колізії запису й високі операційні витрати \(величезний трафік для реплікації даних і багато оперативної пам'яті для зберігання реплік\)\.

Головні компоненти архітектури:

- *Processing Units* — [*Services*](<Services>) з бізнес-логікою\. Може бути один клас *Processing Units*, через що *SBA* схожа на [*Pool*](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) \([*Shards*](<Shards>)\), або кілька класів, і тоді архітектура стає схожою на [*Microservices*](<Services#microservices>) зі *Shared Database*\.
- *Data Grid* \(*Replicated Cache* \[[SAHP](<Books referenced#sahp>)\]\) — база даних у пам'яті на основі [*Mesh*](<Mesh>)\. Кожен вузол *Data Grid* розміщений разом з одним екземпляром *Processing Unit*, надаючи останній дуже швидкий доступ до даних\. Зміни даних реплікуються по grid його віртуальним *Data Replication Engine*, який зазвичай реалізований кожним вузлом grid\.
- *Persistent Database* — зовнішня база даних, яку *Data Grid* реплікує \(кешує\)\. Її схема інкапсульована в *Readers* і *Writers*\.
- *Data Readers* — компоненти, що читають будь-які дані, недоступні в *Data Grid*, із *Persistent Database*\. У більшості випадків *Readers* використовуються під час старту системи, щоб завантажити весь вміст бази даних у пам'ять вузлів\.
- *Data Writers* — компоненти, що реплікують зміни, зроблені в *Data Grid*, до постійного сховища, щоб гарантувати, що оновлення не загубляться, якщо систему вимкнуть\. Може бути пара *Reader* і *Writer* на клас *Processing Units* \(піддомен\) або глобальна пара, що обробляє всі запити читання й запису\.


*SBA* забезпечує майже ідеальну масштабованість \(висока пропускна здатність читання й запису, бо всі дані [кешовані](<Polyglot Persistence#database-cache-cache-aside>)\) та еластичність \(нові екземпляри *Processing Units* створюються й ініціалізуються дуже швидко, бо копіюють свої дані з уже запущених одиниць без потреби звертатися до *Persistent Database*\)\. Хоча для менших наборів даних уся база даних [реплікується](<Shards#persistent-copy-replica>) на кожен вузол grid \(*Replicated Cache* mode\), *Space\-Based Architecture* також дозволяє обробляти набори даних, що не вміщуються в пам'ять одного вузла, призначаючи кожному вузлу [*shard*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) набору даних \(*Distributed Cache* mode\)\.

Недоліки цієї архітектури:

- Структурна й операційна складність\.
- Дуже базовий словникоподібний інтерфейс *tuple space* \(без joins або інших складних операцій\)\.
- Високий трафік для реплікації даних між вузлами\.
- Колізії даних, якщо кілька клієнтів одночасно змінюють той самий фрагмент даних\.


<a id="persistent-event-log-shared-event-store"></a>

### [Persistent Event Log, Shared Event Store](<Middleware#persistent-event-log-shared-event-store>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Shared%20Database%20-%20Event%20Log.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Shared%20Database%20-%20Event%20Log.png" alt="Сервіс публікує повідомлення у спільний журнал подій, який і зберігає повідомлення до спільного сховища подій, і пересилає повідомлення іншим сервісам." loading="lazy" width=95%/>
</a>
</div>

База даних, яка зберігає події \(*журнал подій* для міжсервісних подій, *сховище подій* для змін внутрішнього стану\), [може використовуватися](<Shared data#messaging>) як [*Middleware*](<Middleware>): виробник подій записує свої події в тему в репозиторії, а споживачі подій отримують сповіщення, щойно з'являється новий запис\.

<a id="inexact-stamp-coupling"></a>

### \(inexact\) Stamp Coupling

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Stamp%20Coupling.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Stamp%20Coupling.png" alt="Повідомлення збирає частини даних, проходячи через конвеєр." loading="lazy" width=100%/>
</a>
</div>

*Stamp Coupling* \[[SAHP](<Books referenced#sahp>)\] трапляється, коли одна структура даних проходить через увесь [*Pipeline*](<Pipeline>), а окремі поля структури даних призначені для окремих кроків обробки \(як адміністративні офіси колись ставили rubber stamp на паперові документи, що проходили через них\)\.

[*Хореографована*](<Choreography>) система без спільних баз даних не має способу агрегувати дані, розкидані між її кількома сервісами\. Якщо нам потрібно зібрати все відоме про користувача або покупку, ми пропускаємо повідомлення-запит через систему, і кожен сервіс додає до нього все, що знає про суб'єкт \(так само як поштові відділення додають свої *штампи* до листа\)\. Уніфіковане повідомлення стає різновидом віртуального \(тимчасового\) *Shared Repository*, до якого сервіси \(*Content Enrichers* за \[[EIP](<Books referenced#eip>)\]\) записують\. Це також проявляється в залежностях: усі сервіси [залежать від формату повідомлення-запиту](<Choreography#dependencies>), як залежали б від схеми *Shared Repository*, замість залежати один від одного, як зазвичай у *Pipelines*\.

## [Evolutions](<Evolutions of a Shared Repository>)

Коли база даних з'являється, вона навряд чи зникне\. Я бачу [такі еволюції](<Evolutions of a Shared Repository>) для покращення продуктивності шару даних:

- [Shard](<Shards>) базу даних\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database_%20Shard.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database_%20Shard.png" alt="Спільну базу даних зашардовано так, що кожен екземпляр бази даних містить підмножину даних," loading="lazy" width=100%/>
</a>
</div>

- Використати [*Space\-Based Architecture*](<Mesh#space-based-architecture>) для динамічної масштабованості\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Space-Based%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Space-Based%20Architecture.png" alt="Спільна база даних мігрує до Data Grid, утворюючи Space-Based Architecture" loading="lazy" width=100%/>
</a>
</div>

- Поділити дані на приватні бази даних\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Services.png" alt="Спільну базу даних поділено на бази даних, присвячені піддоменам, утворюючи Layered Services." loading="lazy" width=100%/>
</a>
</div>

- Розгорнути спеціалізовані бази даних \([*Polyglot Persistence*](<Polyglot Persistence>)\)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Polyglot%20Persistence.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Polyglot%20Persistence.png" alt="Спільна база даних мігрує до спеціалізованих баз даних." loading="lazy" width=100%/>
</a>
</div>

## Підсумок

*Shared Repository* інкапсулює дані системи, дозволяючи [орієнтовану на дані](<Shared data>) розробку й запускаючи [*Service\-Based*](<Services#service-based-architecture-sba-macroservices>) архітектури через спрощення міжсервісних взаємодій\. Його недоліки — заморожена схема даних і обмежена продуктивність\.

| \<\< [Middleware](<Middleware>) | ^ [Extension metapatterns](<Extension metapatterns>) ^ | [Proxy](<Proxy>) \>\> |
| --- | --- | --- |
