<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Shards.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Shards.png" alt="Діаграма для Shards у координатах abstractness-subdomain-sharding." loading="lazy" width=100%/>
</a>
</div>

*Атака клонів\.* Розв'яжіть проблему масштабованості найпрямішим способом\.

<ins>Відомий як:</ins> Shards, Instances, Replicas \[[DDS](<Books referenced#dds>)\]\.

<ins>Структура:</ins> набір функціонально ідентичних підсистем із незначною або відсутньою взаємною комунікацією\.

<ins>Тип:</ins> реалізація\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Добра масштабованість | Важко синхронізувати стан системи |
| Добра продуктивність | Потрібні операційні зусилля для розгортання або оновлення кількох компонентів |
| Краща latency та/або fault tolerance |  |

<ins>Посилання:</ins> \[[POSA3](<Books referenced#posa3>)\] присвячено pooling і resource management; \[[DDS](<Books referenced#dds>)\] розглядає *Shards*, *Replicas* і *Stateless Instances*; \[[DDIA](<Books referenced#ddia>)\] докладно охоплює sharding і синхронізацію *Replicas*; Amazon просуває full\-system sharding як [*Cell\-Based Architecture*](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/what-is-a-cell-based-architecture.html)\.

*Shards* — це кілька і, в більшості випадків, незалежних екземплярів компонента або підсистеми, до якої застосовано патерн\. Вони забезпечують масштабованість, часто redundancy, а іноді й locality, ціною нарізання або дублювання стану компонента \(writable data\), що очевидно не впливає на властиво stateless компоненти\. Більшість специфічних еволюцій цього патерна шукає спосіб координувати shards на рівні логіки або даних\.

> Існує споріднений метапатерн, [*Mesh*](<Mesh>), у якому екземпляри компонента тісно комунікують між собою\. Різниця між патернами полягає в силі взаємодій: тоді як кожен *shard* існує насамперед для обслуговування своїх клієнтів, пріоритет *Mesh node* — зберігати сам *Mesh* від ентропії, перетворюючи *Mesh* на надійний розподілений \(віртуальний\) шар\. Деякі системи, наприклад розподілені бази даних, займають проміжне положення: їхні shards або nodes і інтенсивно взаємодіють між собою, і виконують різні клієнтські запити\.

### Продуктивність

*Shard* зберігає продуктивність початкової підсистеми \(у найпростішому випадку — [*Monolith*](<Monolith>)\), доки працює незалежно\. Будь\-яке завдання, що залучає intershard communication, втрачає продуктивність через серіалізацію даних і network latency\. А щойно кільком shards потрібно синхронізувати свій стан, ви опиняєтеся перед дилемою: пошкодити consistency даних через write conflicts або вбити продуктивність distributed transactions \[[FSA](<Books referenced#fsa>)\]\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Shards.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Shards.png" alt="Продуктивність Shards найкраща, коли запит обмежений одним shard, і найгірша, коли потрібно синхронізувати стан кількох shards." loading="lazy" width=100%/>
</a>
</div>

[*Shared Repository*](<Shared Repository>) \(або його похідна, [*Space\-Based Architecture*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>)\) — поширене рішення, що дає кільком shards доступ до того самого dataset\. Однак воно не розв'язує конфлікт performance vs consistency \(який коріниться в [CAP theorem](https://en.wikipedia.org/wiki/CAP_theorem)\), а лише інкапсулює його складність усередині готового стороннього компонента, полегшуючи вам життя\.

### Залежності

Вам може знадобитися переконатися, що всі shards є екземплярами тієї самої версії вашого програмного забезпечення або принаймні що їхні інтерфейси й контракти backward\- і [forward\-compatible](https://en.wikipedia.org/wiki/Forward_compatibility)\.

### Застосовність

*Sharded* система має властивості патерна, який вона реплікує \(однокомпонентний [*Monolith*](<Monolith>), локальний [*layered*](<Layers>) застосунок або розподілені [*Services*](<Services>)\)\. Її особливості, що походять із масштабованості *Shards*, наведено нижче\.

*Shards* <ins>добре підходять</ins> для:

- *Високого або змінного навантаження\.* Вам потрібно scale up \(а іноді й down\) ваш сервіс\. Із *Shards* ви не обмежені CPU і пам'яттю одного сервера\.
- *Виживання після збоїв hardware\.* Поганий HDD або несправна RAM не вплинуть на бізнес, якщо є інший запущений екземпляр вашого застосунку\. Але переконайтеся, що ваш [*Load Balancer*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) та інтернет\-з'єднання також репліковані\.
- *Покращення worst case latency*\. Якщо ваш сервіс страждає від latency spikes, можна запустити кілька його replicas паралельно, транслювати кожен користувацький запит до всіх них і повертати найшвидшу відповідь\. Додавання однієї replica перетворює ваш p90 на [p99](https://dzone.com/articles/mastering-latency-with-p90-p99-and-mean-response-t)\.
- *Покращення locality\.* Світовий бізнес оптимізує latency і costs, розгортаючи екземпляр свого програмного забезпечення в локальному data center у кожному важливому регіоні \(або навіть у браузерах клієнтів\)\!
- [*Canary Release*](https://martinfowler.com/bliki/CanaryRelease.html)\. Можна розгорнути екземпляр застосунку з новим кодом поруч зі старими стабільними екземплярами\. Так оновлення тестується в production\.


<ins>Слабке місце</ins> *Shards*:

- *Спільні дані\.* Якщо кільком екземплярам вашого застосунку потрібно змінювати той самий dataset, це означає, що жоден із них належно не володіє даними; отже, доведеться покладатися на зовнішній компонент \(*data layer*, що передбачає [*Layers*](<Layers>) і [*Space\-Based Architecture*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>) або інший різновид [*Shared Repository*](<Shared Repository>)\)\.


### Зв'язки

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Shards.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Shards.png" alt="Масштабування одного сервісу або всієї системи." loading="lazy" width=100%/>
</a>
</div>

*Shards*:

- Застосовується до [*Monolith*](<Monolith>) або будь\-якого різновиду підсистеми\.
- Може бути розширений за допомогою [*Middleware*](<Middleware>), [*Shared Repository*](<Shared Repository>), [*Proxies*](<Proxy>) або [*Orchestrator*](<Orchestrator>)\.
- Є основою для [*Mesh*](<Mesh>)\.


## Варіанти за ізоляцією

Між single\-threaded компонентом і розподіленими *Shards* є проміжні кроки, які поступово посилюють плюси й мінуси наявності кількох екземплярів підсистеми:

### Multithreading

Перший і дуже поширений крок до масштабування компонента — запуск кількох execution threads\. Це намагається використати всі доступні ядра CPU або пропускну здатність пам'яті, але [потребує](http://ithare.com/multi-threading-at-business-logic-level-is-considered-harmful/) захищати дані від одночасного доступу кількох потоків, що, своєю чергою, може спричиняти deadlocks\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Обмежена масштабованість | Складніший доступ до даних |

### Multiple processes

Наступний етап — запуск кількох \(зазвичай single\-threaded\) екземплярів компонента в тій самій системі\. Якщо один із них падає, інші виживають\. Однак спільне використання даних між ними й налагодження multi\-instance сценаріїв стає нетривіальним\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Обмежена масштабованість | Нетривіальний доступ до спільних даних |
| Ізоляція software faults | Проблемне налагодження multi\-instance сценаріїв |

### Distributed instances

Нарешті, екземпляри підсистеми можна розподілити мережею, щоб досягти майже необмеженої масштабованості й fault tolerance, [пожертвувавши](https://en.wikipedia.org/wiki/CAP_theorem) consistency стану всієї системи\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Повна масштабованість | Немає доступу до спільних даних |
| Повна ізоляція fault | Важке multi\-instance налагодження |
|  | Немає доброго способу синхронізувати стан екземплярів |

## Приклади

Sharding часто можна прозоро застосувати до окремих компонентів систем [обробки даних](<Four kinds of software#streaming-continuous-raw-data-input>)\. Це не працює для [control systems](<Four kinds of software#control-real-time-hardware-input>), яким потрібні централізовані рішення на основі стану модельованої системи; цей стан має бути доступний цілком, тому основну бізнес\-логіку, що володіє моделлю \(останнім відомим станом системи\), не можна зашардити\.

Багато різновидів *Shards* потребують зовнішнього координувального модуля \([*Load Balancer*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>)\), щоб призначати завдання окремим екземплярам\. У деяких випадках координатор може бути неявним, наприклад OS socket або scheduler\. В інших він може бути реплікований і colocated із кожним клієнтом \(як [*Ambassador*](<Proxy#on-the-client-side-ambassador>)\)\.

Shards зазвичай не комунікують один з одним напряму\. Типовий виняток — [*Mesh*](<Mesh>), що охоплює розподілені бази даних і [*actor*](<Mesh#actors>) systems, які явно спираються на комунікацію між екземплярами\.

Є кілька підтипів sharding, які відрізняються способом роботи зі станом:

- [*Shards* або *Partitions*](#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition) — сталі екземпляри з унікальною підмножиною даних системи\.
- [*Replicas*](#persistent-copy-replica) — сталі екземпляри, що тримають копії тих самих даних\.
- [*Stateless Instances*](#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas) скидають свій стан після обробки запиту\.
- [*Actors*](#temporary-state-create-on-demand-actors) мають стан, але існують лише протягом клієнтської сесії\.


### Persistent slice: Sharding, Shards, Partitions, Multitenancy, Cells \(Amazon definition\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Shards%20-%20Sharding.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Shards%20-%20Sharding.png" alt="Sharding proxy під'єднує нового клієнта до shard, який містить дані для першої літери імені клієнта." loading="lazy" width=100%/>
</a>
</div>

*Shards* \[[DDS](<Books referenced#dds>)\] володіють неперетинними частинами стану системи\. Наприклад, sharded phonebook \(або DNS\) використовував би один shard для всіх контактів, що починаються на “A”, інший — для контактів на “B” тощо \(насправді вони використовують hashes \[[DDIA](<Books referenced#ddia>)\]\)\. Велика wiki або forum може працювати на кількох серверах, кожен із яких зберігає підмножину статей\. Це справжній [*sharding*](https://learn.microsoft.com/en-us/azure/architecture/patterns/sharding), який у світі баз даних також називають *partitioning* \[[DDIA](<Books referenced#ddia>)\]\.

> Імена не розподілені між літерами рівномірно\. Багато імен починаються з A, але мало з Q\. Якщо використовувати першу літеру імені користувача, щоб призначити його до shard, shard для користувачів з іменами на A буде значно більше навантажений, ніж той, що відповідає за літеру Q\. Тому real\-world системи покладаються на *hashing* \[[DDIA](<Books referenced#ddia>)\] — обчислення *checksum* імені користувача, що дає на вигляд випадкове число\. Потім ми ділимо checksum на загальну кількість shards і використовуємо остачу як id shard, де зберігаються дані користувача\. Наприклад, CRC16\(“Bender”\) = 52722\. Якщо маємо 10 shards, Bender потрапляє до \(52722 % 10 = 2\) третього\.

Ще один випадок використання *Shards* — коли постачальник сервісу виділяє цілий shard кожному клієнту, щоб забезпечити ізоляцію даних, стабільну продуктивність і безпеку\. Цей підхід протиставляється дешевшій [*Multitenancy*](https://en.wikipedia.org/wiki/Multitenancy), де кілька клієнтських організацій \(орендарів\) ділять shard\. У такому разі різні shards можна кастомізувати за функціональністю, доступними ресурсами й [SLA](https://en.wikipedia.org/wiki/Service-level_agreement), щоб надавати кращий сервіс дорожчим орендарям\.

*Cells*, згідно з [термінологією Amazon](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/what-is-a-cell-based-architecture.html), — це копії цілої системи, розгорнуті в кількох датацентрах, кожна з яких обслуговує локальних користувачів\. Локальність покращує затримку і економить інтернет\-трафік, а кілька запущених екземплярів системи забезпечують доступність\. Недолік цього підходу — складність і обсяг глобального трафіку, потрібного для синхронізації *Cells*\.

Зазвичай потрібен окремий [*Sharding Proxy*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) — різновид *Load Balancer* — щоб маршрутизувати клієнтські запити до shard, який володіє їхніми даними\. Однак є й інші варіанти \[[DDIA](<Books referenced#ddia>)\]:

- *Sharding Proxy* можна розгорнути як client\-side [*Ambassador*](<Proxy#on-the-client-side-ambassador>), щоб уникнути зайвого мережевого переходу\. Цей підхід потребує способу підтримувати *Ambassadors* актуальними щодо коду вашої системи\.
- Можна опублікувати вашу *sharding function* \[[DDS](<Books referenced#dds>)\] і кількість shards у публічному API, щоб клієнти самі обирали, до якого shard звертатися\. Це може працювати для внутрішніх клієнтів, реалізованих вашою або сусідньою командою\.
- Нарешті, кожен shard може вміти пересилати клієнтські запити до будь\-якого іншого shard, перетворюючи кожен shard на *Sharding Proxy* і точку входу до отриманого [*Mesh*](<Mesh>)\. Якщо клієнт звертається не до того shard, запит усе одно буде оброблено, хоча трохи повільніше, через пересилання між shards \[[DDIA](<Books referenced#ddia>)\]\.


*Sharding* розв'язує масштабування застосунку як щодо кількості клієнтів, так і щодо розміру даних\. Однак він добре працює лише тоді, коли дані кожного клієнта незалежні від даних інших клієнтів\. Крім того, якщо один із shards падає, інформація, якою він володіє, стає недоступною, якщо також не налаштовано *replication* \(див\. нижче\)\.

### Persistent copy: Replica

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Shards%20-%20Replica.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Shards%20-%20Replica.png" alt="Load balancer під'єднує нового клієнта до вільної репліки, яка поширює зміни клієнта до інших реплік." loading="lazy" width=100%/>
</a>
</div>

*Replicas* \[[DDS](<Books referenced#dds>)\] — це ідентичні копії stateful \(sub\)system\. Реплікація покращує пропускну здатність системи \(бо кожна репліка обслуговує клієнтські запити\) і її стабільність \(бо збій в одній репліці не впливає на інші, які можуть швидко забрати клієнтів відмовленої репліки\)\. Репліки також можна використовувати для покращення хвостової затримки через [*Request Hedging*](https://grpc.io/docs/guides/request-hedging/): кожен запит надсилається до кількох реплік паралельно, і ви використовуєте першу отриману відповідь\. Критично важливе обладнання [запускає три копії](https://en.wikipedia.org/wiki/Triple_modular_redundancy) і покладається на голосування більшості для результатів обчислень\.

Складність виникає через потребу тримати дані реплік синхронізованими\. Звичайний спосіб — дозволити реплікам спілкуватися між собою під час кожного оновлення даних\. Якщо комунікація синхронна, це може сильно сповільнити обробку запитів; якщо асинхронна, система страждає від конфліктів даних, коли кілька клієнтів одночасно змінюють те саме значення\. Код синхронізації доволі складний, тож ви, ймовірно, використаєте готовий фреймворк [*Space\-Based Architecture*](<Mesh#space-based-architecture>) замість написання власного\.

Ще один практичний варіант — тримати репліки лише приблизно ідентичними\. Так буває, коли ізольовані кеш\-сервери утворюють [*Caching Layer*](<Proxy#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache>)\. Оскільки клієнти схильні надсилати схожі запити, дані всередині кешу більш\-менш однакові за законом великих чисел\.

Якщо ваш трафік переважно читацький, можна перейти до [*Polyglot Persistence*](<Polyglot Persistence>), розділивши репліки на ролі повнофункціонального *leader* \[[DDIA](<Books referenced#ddia>)\] і [derived, read\-only *followers*](<Polyglot Persistence#read-only-replicas>)\. Followers обслуговують лише запити читання, тоді як leader обробляє запити запису, оновлює свої дані й транслює зміни всім followers\. Якщо leader помирає, одного з followers обирають новим leader\. Як уточнення цієї ідеї, код самого сервісу можна розділити на сервіси запису \(*command*\) і читання \(*query*\) \([*Command Query Responsibility Segregation*](<Layered Services#command-query-responsibility-segregation-cqrs>) aka *CQRS*\)\.

Нарешті, можна змішати sharding і replication, щоб переконатися, що дані кожного shard репліковані: або повністю між ідентичними компонентами \[[DDS](<Books referenced#dds>)\], або частинами по всій системі \[[DDIA](<Books referenced#ddia>)\]\. Це забезпечує відмовостійкість для обсягів даних, надто великих для зберігання без sharding\.

### Stateless: Pool, Instances, [Replicated Load\-Balanced Services](<Sandwich#inexact-replicated-load-balanced-services-lambdas>), Work Queue, Lambdas

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Shards%20-%20Pool.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Shards%20-%20Pool.png" alt="Load balancer під'єднує нового клієнта до вільного екземпляра stateless backend, який звертається до бази даних, спільної для всіх екземплярів backend." loading="lazy" width=100%/>
</a>
</div>

Заздалегідь визначену кількість \(*pool* \[[POSA3](<Books referenced#posa3>)\]\) екземплярів \(*workers*\) створюють під час ініціалізації системи \(*Work Queue* \[[DDS](<Books referenced#dds>)\]\)\. Коли система отримує завдання, [*Load Balancer*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) призначає його одному з незайнятих екземплярів, які називають *Replicated Load\-Balanced Services* \[[DDS](<Books referenced#dds>)\], із пулу\. Щойно екземпляр завершує обробку завдання, він повертається до пулу, а його стан скидається\. Добре відомий приклад цього патерна — [FastCGI](https://en.wikipedia.org/wiki/FastCGI)\.

Цей підхід дає змогу швидко виділяти worker для будь\-якого вхідного завдання, але використовує багато ресурсів навіть тоді, коли немає запитів для обслуговування, і система все одно може бути перевантажена під час пікового навантаження\. Крім того, заради збереження стану зазвичай залучено [*Shared Repository*](<Shared Repository>) \(базу даних або файлове сховище\), що обмежує масштабованість патерна\.

Багато хмарних сервісів реалізують динамічні пули, де кількість екземплярів \([*lambdas*](https://jesseduffield.com/Notes-On-Lambda/)\) зростає і зменшується відповідно до загального навантаження: якщо всі поточні екземпляри зайняті обслуговуванням користувацьких запитів, створюються нові й додаються до пулу\. Якщо частина екземплярів певний час незайнята, їх знищують\. Динамічне пулювання часто реалізують через [*Mesh*](<Mesh>), як у [*Microservices*](<Mesh#service-mesh>) або [*Space\-Based Architecture*](<Mesh#space-based-architecture>)\.

### Temporary state: Create on Demand, [Actors](<Services#actors>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Shards%20-%20Create%20on%20Demand.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Shards%20-%20Create%20on%20Demand.png" alt="Новий stateful instance створюється, коли новий клієнт під'єднується до системи." loading="lazy" width=100%/>
</a>
</div>

Екземпляр створюють для обслуговування вхідного запиту й знищують після завершення його обробки\. Під час створення його ініціалізують усіма клієнтськими даними, щоб він міг взаємодіяти з клієнтом без великої допомоги від бекенду\. Приклади: запуск вебзастосунків у браузерах клієнтів і виділені для клієнта [*actors*](<Services#class-like-actors>) у бекендах месенджерів\.

Цей підхід забезпечує ідеальну еластичність і гнучкість розгортання ціною повільнішого встановлення сесії, і зазвичай покладається на зовнішній спільний шар для збереження стану: екземпляри фронтенду ініціалізуються з бекенду і надсилають свої оновлення до нього, а сам бекенд використовує базу даних\.

## Еволюції

Для *Shards* є два види еволюцій: ті, що властиві зашардженому компоненту, і ті, що специфічні для патерна *Shards*\. Усі вони підсумовані нижче, а [Додаток E](<Evolutions of architectures>) подає більше деталей про другий вид\.

### Еволюції зашардженого monolith

Коли *Shards* застосовують до одного компонента, який є [*Monolith*](<Monolith>), отримана \(sub\)system наслідує більшість [еволюцій *Monolith*](<Monolith#evolutions>):

- [*Layers*](<Layers>) дають частинам системи відрізнятися за *якостями* \([*forces*](<Forces, asynchronicity, and distribution#conflicting-forces>)\) і [розгортанням](<Forces, asynchronicity, and distribution#distribution>)\. Можна інтегрувати різні сторонні компоненти, а код стає краще структурованим\.
- [*Services*](<Services>) або [*Pipeline*](<Pipeline>) допомагають розподілити роботу між кількома командами й можуть зменшити складність проєкту, якщо поділ дає слабко зв'язані компоненти\.
- [*Plugins*](<Plugins>) та їхні підтипи, а саме [*Hexagonal Architecture*](<Hexagonal Architecture>) і [*Scripts*](<Microkernel#interpreter-script-domain-specific-language-dsl>), роблять систему адаптивнішою\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20-%20General.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20-%20General.png" alt="Діаграми scaled Layers, Services із middleware, Pipeline, Plugins, Hexagonal Architecture і Scripts." loading="lazy" width=100%/>
</a>
</div>

Є перевага таких трансформацій, важлива в контексті *Shards*: у багатьох випадках отримані компоненти можна масштабувати незалежно, забезпечуючи краще використання ресурсів системою \(порівняно з масштабуванням *Monolith*\)\. Однак масштабування окремих сервісів зазвичай потребує [*Load Balancer*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) або [*Middleware*](<Middleware>), щоб розподіляти запити між масштабованими екземплярами\.

### [Еволюції, що спільно використовують дані](<Evolutions of Shards that share data>)

Проблема, властива *Shards*, — координація розгорнутих екземплярів, особливо якщо їхні дані стають зв'язаними\. Найпряміше рішення — дозволити екземплярам звертатися до спільних даних:

- Якщо потрібно спільно використовувати весь набір даних, його можна винести в шар [*Shared Repository*](<Shared Repository>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20to%20Shared%20DB.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20to%20Shared%20DB.png" alt="Дані shards переходять до спільної бази даних. Shards стають stateless і розгортаються за load balancer." loading="lazy" width=100%/>
</a>
</div>

- Якщо колізії даних прийнятні, [*Space\-Based Architecture*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>) обіцяє низьку затримку й динамічну масштабованість\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20to%20Space-Based%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20to%20Space-Based%20Architecture.png" alt="Дані shards переходять до Data Grid, утворюючи Space-Based Architecture." loading="lazy" width=100%/>
</a>
</div>

- Якщо зв'язаною стає лише частина даних системи, тільки її можна перенести до *Shared Repository*, змусивши кожен екземпляр керувати [двома сховищами даних: private і shared](<Polyglot Persistence#private-and-shared-databases>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20add%20Shared%20DB.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20add%20Shared%20DB.png" alt="Зв'язана підмножина даних системи зберігається у shared repository, тоді як основний обсяг даних зашарджений." loading="lazy" width=100%/>
</a>
</div>

- Ще один можливий варіант — виділити [service](<Services>), який володіє coupled data і завжди розгортається як один екземпляр\. Решта частин системи стає coupled до цього сервісу, а не одна до одної\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20split%20Shared%20Service.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20split%20Shared%20Service.png" alt="Зв'язану бізнес-логіку й дані відокремлено від shards у спільний singleton-сервіс." loading="lazy" width=100%/>
</a>
</div>

### [Еволюції, що спільно використовують логіку](<Evolutions of Shards that share logic>)

Інші випадки краще розв'язувати винесенням логіки, яка маніпулює кількома shards:

- Виділення [сервісу](<Services>) \(як обговорено вище\) дає компонент, який представляє і спільні дані, і спільну логіку\.
- Додавання [*Middleware*](<Middleware>) дає shards змогу комунікувати один з одним без підтримання прямих з'єднань\. Він також може виконувати housekeeping: відновлення після помилок, реплікацію і масштабування\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20add%20Middleware.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20add%20Middleware.png" alt="Middleware керує shards і дає їм змогу комунікувати між собою." loading="lazy" width=100%/>
</a>
</div>

- [*Sharding Proxy*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) приховує shards від клієнтів системи\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20add%20Load%20Balancer.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20add%20Load%20Balancer.png" alt="Sharding proxy звільняє клієнтів від потреби знаходити відповідний shard." loading="lazy" width=100%/>
</a>
</div>

- [*Orchestrator*](<Orchestrator>) викликає кілька shards, щоб обслужити користувацький запит\. Це знімає з shards потребу самостійно координувати свої стани й дії\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20use%20Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20use%20Orchestrator.png" alt="Високорівнева логіка shards переходить до shared orchestrator, який інтегрує дані, що зберігаються й обробляються окремими shards." loading="lazy" width=100%/>
</a>
</div>

## Підсумок

*Shards* — це кілька екземплярів компонента або підсистеми, завдяки чому він стає масштабованим і більш fault tolerant\. *Sharding* не змінює природу компонента, до якого застосовується, і зазвичай покладається на [*Load Balancer*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) або [*Middleware*](<Middleware>) для керування створеними екземплярами\. Його головна слабкість з'являється, коли *shards* мають комунікувати між собою, часто заради синхронізації даних\.

| \<\< [Monolith](<Monolith>) | ^ [Базові метапатерни](<Basic metapatterns>) ^ | [Layers](<Layers>) \>\> |
| --- | --- | --- |
