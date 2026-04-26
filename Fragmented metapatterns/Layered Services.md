<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Layered%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Layered%20Services.png" alt="Діаграма Layered Services у координатах абстрактність-піддомен-шардинг." loading="lazy" width=100%/>
</a>
</div>

*Розріжте торт\.* Поділіть кожен сервіс на шари\.

<ins>Структура:</ins> Субдоменні сервіси, поділені на шари\.

<ins>Тип:</ins> Реалізація [*Services*](<Services>), [*Pipeline*](<Pipeline>) або [*Monolith*](<Monolith>)\.

*Layered Services* - це парасолькова архітектура для поширених реалізацій систем [*Services*](<Services>)\. Вона не вводить жодних особливих можливостей, оскільки шари повністю інкапсульовані сервісом, до якого належать\. Утім, оскільки сервіси можуть комунікувати на різних шарах, дослідження цієї теми дає кілька корисних уроків\.

<a id="performance"></a>

### Продуктивність

*Layered Services* з погляду продуктивності схожі на [*Services*](<Services>): сценарії використання, що залучають один сервіс, найшвидші, а ті, що потребують синхронізації станів кількох сервісів, найповільніші\.

Помітні особливості *Layered Services* включають:

- Незалежне масштабування шарів сервісів\. Поширено мати кілька [екземплярів](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) \(кількість яких відрізняється від сервісу до сервісу й динамічно змінюється під навантаженням\) шарів, що містять бізнес\-логіку, тоді як відповідні шари даних \(бази даних\) обмежені одним екземпляром\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layered%20Services%20-%20sharding.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layered%20Services%20-%20sharding.png" alt="Використання масштабованих безстанових сервісів і балансувальників навантаження у Layered Services." loading="lazy" width=100%/>
</a>
</div>

- Можливість встановлювати додаткові канали комунікації між нижчими шарами, щоб підтримувати бази даних [*CQRS*](#command-query-responsibility-segregation-cqrs) \([репліки читання/запису](<Polyglot Persistence#read-only-replicas>) тієї самої бази даних\) або [*CQRS Views*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) \(кешовані підмножини даних з інших сервісів\) \[[MP](<Books referenced#mp>)\]\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layered%20Services%20-%20channels.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layered%20Services%20-%20channels.png" alt="Потоки даних у Three-Layered Services: від шару data до шару data, від шару domain до шару data і між двома компонентами рівня domain." loading="lazy" width=100%/>
</a>
</div>

<a id="variants"></a>

## Варіанти

*Layered Services* відрізняються кількістю [шарів](<Layers>) і шаром, через який комунікують [сервіси](<Services>):

- У [*Orchestrated Three\-Layered Services*](#orchestrated-three-layered-services) шар application будь\-якого сервісу може викликати той самий шар в інших сервісах\.
- У [*Choreographed Two\-Layered Services*](#choreographed-two-layered-services) доменні шари сервісів збираються в *Pipeline*\.
- [*Command Query Responsibility Segregation*](#command-query-responsibility-segregation-cqrs) транслює зміни з транзакційної бази даних до аналітичної\.


<a id="orchestrated-three-layered-services"></a>

## Orchestrated Three\-Layered Services

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Three-Layered%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Three-Layered%20Services.png" alt="У тришарових сервісах шар application кожного сервісу викликає шар domain свого сервісу та шари application інших сервісів." loading="lazy" width=100%/>
</a>
</div>

Імовірно, найпоширеніша бекенд\-архітектура має [три шари](<Layers#domain-driven-design-ddd-layers>): [*прикладний*](<Layers#application-use-cases-or-integration>), [*доменний*](<Layers#domain-business-rules-or-model>) та *інфраструктурний* \[[DDD](<Books referenced#ddd>)\]\. Прикладний шар [*оркеструє*](<Orchestration>) доменний шар\.

Якщо таку архітектуру поділити на [сервіси](<Services>), кожен із них отримує частину кожного шару, включно з application, а це означає, що тепер є стільки *Orchestrators*, скільки сервісів\. Кожен *Orchestrator* реалізує API свого сервісу, інтегруючи \(викликаючи або надсилаючи повідомлення до\) шар domain свого сервісу й API інших сервісів, що робить усі *Orchestrators* взаємозалежними:

<a id="dependencies"></a>

### Залежності

Верхній \([*application*](<Layers#application-use-cases-or-integration>)\) шар кожного сервісу оркеструє і свій середній \(*domain*\) шар, і верхні шари інших сервісів, що призводить до [взаємної оркестрації та взаємозалежностей](<Orchestration#mutual-orchestration>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Mutual%20Orchestration%20-%204.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Mutual%20Orchestration%20-%204.png" alt="У Layered Services взаємозалежні лише прикладні шари сервісів." loading="lazy" width=100%/>
</a>
</div>

Добре те, що більшість коду належить до шару domain, який залежить лише від своїх баз даних\. Погано те, що зміни в application одного сервісу можуть вплинути на шари application усіх інших сервісів\.

<a id="relations"></a>

### Відносини

*Three\-layered services*:

- Реалізують [*Services*](<Services>)\.
- Походять від [*Layers*](<Layers>) і [*Services*](<Services>)\.
- Мають кілька [*Integration \(sub\)Services*](<Orchestrator#integration-micro-service-application-service>) \([*Orchestrators*](<Orchestrator>)\)\.


<a id="evolutions"></a>

### Еволюції

*Orchestrated Layered Services* можуть стати зв'язаними, що розв'язується або об'єднанням їхніх шарів:

- Частину або весь [*шар application*](<Layers#application-use-cases-or-integration>) можна об'єднати в спільний [*Orchestrator*](<Orchestrator>)\.
- Деякі або всі [*бази даних*](<Layers#data-persistence>) можна об'єднати в [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) або спільно використовувати як [*Polyglot Persistence*](<Polyglot Persistence>)\.
- І шар *application*, і шар *data* можна об'єднати в [*Sandwich*](<Sandwich>)*\.*


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Three-Layered%20Services%20-%201.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Three-Layered%20Services%20-%201.png" alt="Діаграми Three-Layered Services із частково об'єднаним шаром application, частково об'єднаними базами даних і спільними базами даних, а також Sandwich." loading="lazy" width=84%/>
</a>
</div>

або побудовою похідних наборів даних:

- [*CQRS View*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) всередині сервісу агрегує будь\-які події з інших сервісів, які цікавлять його власника\.
- Виділений [*Query Service*](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>) захоплює стан усієї системи, підписуючись на події від усіх сервісів\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Three-Layered%20Services%20-%202.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Three-Layered%20Services%20-%202.png" alt="Діаграми Three-Layered Services, що використовують CQRS views і Query Service." loading="lazy" width=100%/>
</a>
</div>

Якщо сервіси стають завеликими:

- Середній шар можна розділити на [*Sandwiches*](<Sandwich>) або [*Cells*](<Hexagonal Architecture#cell-cluster-domain>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Three-Layered%20Services%20-%203.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Three-Layered%20Services%20-%203.png" alt="Шар domain великого тришарового сервісу розділено на компоненти підпіддоменів, що дає Sandwich Cell." loading="lazy" width=100%/>
</a>
</div>

<a id="choreographed-two-layered-services"></a>

## Choreographed Two\-Layered Services

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Two-Layered%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Two-Layered%20Services.png" alt="Компоненти доменного рівня у двошарових сервісах беруть участь у кількох pipelines і мають доступ до баз даних свого сервісу." loading="lazy" width=100%/>
</a>
</div>

Якщо немає [*оркестрації*](<Orchestration>), немає ролі для [*шару application*](<Layers#application-use-cases-or-integration>)\. [*Хореографовані*](<Choreography>) системи складаються з сервісів, що реалізують окремі кроки обробки запиту\. Послідовність дій \(*інтеграційна логіка*\), яку тришарові системи розміщували в [*Orchestrators*](<Orchestrator>), тепер переходить у граф каналів подій між сервісами\. Це означає, що при хореографії високорівнева частина бізнес\-логіки \(сценарії використання\) існує поза кодом складових сервісів\.

### Залежності

Залежності ідентичні залежностям [*Pipeline*](<Pipeline>) або [*хореографованих*](<Choreography>) [*Services*](<Services>), за винятком того, що кожен сервіс також залежить від своєї бази даних\.

### Відносини

*Two\-layered services*:

- Реалізують [*Pipeline*](<Pipeline>)\.
- Походять від [*Layers*](<Layers>) і [*Pipeline*](<Pipeline>)\.


### Еволюції

Якщо *Choreographed Layered Services* стають зв'язаними:

- *Бізнес\-логіку* двох або більше сервісів можна об'єднати, що дає [*Polyglot Persistence*](<Polyglot Persistence>)\.
- Деякі бази даних можна об'єднати в [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) або спільно використовувати як [*Polyglot Persistence*](<Polyglot Persistence>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Two-Layered%20Services%20-%201.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Two-Layered%20Services%20-%201.png" alt="Діаграми Two-Layered Services із частково об'єднаним шаром domain, частково об'єднаними базами даних і спільними базами даних." loading="lazy" width=100%/>
</a>
</div>

[*CQRS Views*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) або [*Query Services*](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>) також є варіантом:

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Two-Layered%20Services%20-%202.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Two-Layered%20Services%20-%202.png" alt="Діаграми Two-Layered Services, що використовують CQRS views і Query Service." loading="lazy" width=100%/>
</a>
</div>

Перерослий сервіс можна:

- Розділити навпіл


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Two-Layered%20Services%20-%203.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Two-Layered%20Services%20-%203.png" alt="Шар domain великого двошарового сервісу розділено навпіл." loading="lazy" width=100%/>
</a>
</div>

<a id="command-query-responsibility-segregation-cqrs"></a>

## [Command Query Responsibility Segregation](<Sandwich#command-query-responsibility-segregation-cqrs>) \(CQRS\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/CQRS.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/CQRS.png" alt="Запити на запис від клієнта йдуть до бекенду запису й бази даних OLTP, яка живить бази даних OLAP. Запити на читання йдуть до масштабованого бекенду читання і масштабованої бази даних OLAP." loading="lazy" width=100%/>
</a>
</div>

*Command Query Responsibility Segregation* \(*CQRS*\) \[[MP](<Books referenced#mp>), [LDDD](<Books referenced#lddd>)\] - це, по суті, поділ [шаруватого](<Layers>) застосунку або сервісу на два \(рідко більше\) [сервіси](<Services>), один із яких відповідає за доступ на запис \(обробку *команд*\) до доменних даних, тоді як інший або інші відповідають за доступ на читання \(*запитів*\), тим самим [створюючи](<Pipelines in architectural patterns>) конвеєр даних [*pipeline*](<Pipeline>) \(див\. діаграму нижче\)\. Така архітектура має сенс, коли операції запису й читання не спираються на спільне бачення \(*моделі*\) домену: наприклад, записи є окремими змінами \([*OLTP*](https://en.wikipedia.org/wiki/Online_transaction_processing)\), що потребують перехресних перевірок і валідації вводу, тоді як читання показують агреговані дані \([*OLAP*](https://en.wikipedia.org/wiki/Online_analytical_processing)\) і можуть довго виконуватися \(тобто [*forces*](<Forces, asynchronicity, and distribution>) для шляхів читання й запису відрізняються\)\. Якщо в коді немає чого спільно використовувати, чому б не розділити реалізації?

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/CQRS%20-%20pipeline%20view.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/CQRS%20-%20pipeline%20view.png" alt="У CQRS дані течуть від клієнта до бекенду запису, потім до бази даних OLTP, до бази даних OLAP, до бекенду читання і, нарешті, повертаються до клієнта." loading="lazy" width=100%/>
</a>
</div>

Цей поділ приносить переваги й недоліки [*Services*](<Services>): команди й запити можуть відрізнятися технологіями \(зокрема схемами баз даних або навіть типами\), силами й командами ціною [узгодженості](https://en.wikipedia.org/wiki/Eventual_consistency) \(затримки реплікації бази даних\) і зростання складності системи\. Крім того, для застосунків з інтенсивним читанням бази даних читання легко масштабувати\.

*CQRS* має кілька варіацій:

- База даних може бути спільною, команди й запити можуть використовувати виділені бази даних, або сервіс читання може підтримувати [*Memory Image*](https://martinfowler.com/bliki/MemoryImage.html) / [*Materialized View*](<Polyglot Persistence#memory-image-materialized-view>), що живиться подіями від сервісу запису \(як в інших видах *Layered Services*\)\.
- [Реплікацію](<Shards#persistent-copy-replica>) даних можна реалізувати як [*pipeline*](<Pipeline>) між базами даних \(на основі нічних знімків або [реплікації на основі журналу](https://www.dremio.com/wiki/log-based-replication/)\) або як [пряму стрічку подій](https://martinfowler.com/bliki/EagerReadDerivation.html) від OLTP\-коду до бази даних OLAP\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/CQRS%20-%20subtypes.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/CQRS%20-%20subtypes.png" alt="У CQRS бази даних OLAP отримують дані з бази даних OLTP або з подій, що походять із бекенду запису. Альтернативно бекенди читання й запису можуть спільно використовувати базу даних." loading="lazy" width=100%/>
</a>
</div>

Варто зазначити, що тоді як звичайні *Layered Services* зазвичай комунікують через свої верхньорівневі компоненти, які керують сценаріями використання, система *CQRS* тримається разом поширенням змін даних через свій найнижчий шар\.

Приклади: Martin Fowler має [коротку статтю](https://martinfowler.com/bliki/CQRS.html), а Microsoft - [довшу](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)\.

### Залежності

Кожен бекенд залежить від своєї бази даних \(її технології та схеми\)\. Реплікація даних OLTP до OLAP потребує додаткової залежності, що відповідає способу реалізації реплікації:

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/CQRS.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/CQRS.png" alt="У CQRS кожен сервіс залежить від своєї бази даних, тоді як база даних OLAP залежить від джерела своєї стрічки подій." loading="lazy" width=100%/>
</a>
</div>

### Відносини

*CQRS*:

- Реалізує [*Monolith*](<Monolith>) \(цілу *систему* або один [*сервіс*](<Services>)\)\.
- Походить від [*Layers*](<Layers>) і [*Pipeline*](<Pipeline>)\.
- Є розвитком [*Polyglot Persistence*](<Polyglot Persistence>)\.


### Еволюції

- Зазвичай вам знадобиться [*Reverse Proxy*](<Proxy#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway>) або [*API Gateway*](<Proxy#api-gateway>), щоб відокремити команди від запитів\.
- Якщо команди й запити змішуються, бізнес\-логіку можна об'єднати, але бази даних залишити окремими, що дає [*Polyglot Persistence*](<Polyglot Persistence>)\.
- І бекенди читання, і бекенди запису можна розділити на [*Layers*](<Layers>) або [*Services*](<Services>) \(що дає [*Cells*](<Hexagonal Architecture#cell-cluster-domain>)\)\.
- Застосування [*Space\-Based Architecture*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>) може додатково поліпшити продуктивність\.
- Можна одночасно використовувати кілька схем або навіть видів баз даних OLAP \([*Polyglot Persistence*](<Polyglot Persistence>)\)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/CQRS.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/CQRS.png" alt="Діаграми CQRS за API Gateway, з одним бекендом, з кількома базами даних OLAP, з шаровими бекендами, Cells для бекендів і Data Grid для бази даних." loading="lazy" width=100%/>
</a>
</div>

<a id="summary"></a>

## Підсумок

*Layered Services* - це парасольковий патерн, що поєднує:

- *Three\-Layered Services*, де кожен сервіс [*оркеструє*](<Orchestration>) інші сервіси\.
- *Two\-Layered Services*, що утворюють [*Pipeline*](<Pipeline>)\.
- *CQRS*, що розділяє шляхи обробки запитів читання й запису\.


| \<\< [Фрагментовані метапатерни](<Fragmented metapatterns>) | ^ [Фрагментовані метапатерни](<Fragmented metapatterns>) ^ | [Polyglot Persistence](<Polyglot Persistence>) \>\> |
| --- | --- | --- |
