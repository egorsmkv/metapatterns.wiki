<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Polyglot%20Persistence.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Polyglot%20Persistence.png" alt="Діаграма Services з Polyglot Persistence у координатах абстрактність-субдомен-шардинг." loading="lazy" width=100%/>
</a>
</div>

*Відв'яжіть свої дані\.* Використовуйте кілька спеціалізованих баз даних\.

<ins>Відомий як:</ins> Polyglot Persistence\.

<ins>Структура:</ins> Шар data services, який використовують компоненти вищого рівня\.

<ins>Тип:</ins> Компонент розширення, похідний від [*Shared Repository*](<Shared Repository>)\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Продуктивність точно налаштована для різних типів даних і сценаріїв використання | Потрібно вивчити особливості кожної бази даних |
| Менше навантаження на кожну базу даних | Набагато більше роботи для DevOps\-команди |
| Бази даних можуть задовольняти конфліктні сили | Більше точок відмови в системі |
|  | Узгодженості важко або повільно досягти |

<ins>Посилання:</ins> [Оригінальна](https://martinfowler.com/bliki/PolyglotPersistence.html) і тісно пов'язана стаття [CQRS](https://martinfowler.com/bliki/CQRS.html) від Martin Fowler, розділ 7 \[[MP](<Books referenced#mp>)\], розділ 11 \[[DDIA](<Books referenced#ddia>)\] і багато інформації, розпорошеної по Web\.

Ви можете вибрати окрему технологію для кожного виду даних або патерну доступу до даних у своїй системі\. Це поліпшує продуктивність \(бо кожен database engine оптимізований для кількох сценаріїв використання\), розподіляє навантаження між базами даних і може розв'язувати конфлікти між силами \(наприклад, коли вам потрібні і низька затримка, і велике сховище\)\. Однак вам, імовірно, доведеться найняти кількох експертів, щоб найкраще використовувати й підтримувати кілька баз даних\. Ба більше, коли ваші дані розкидані між кількома базами даних, саме застосунок відповідає за їхню синхронізацію \(реалізуючи певний вид розподілених транзакцій або гарантуючи, що клієнти не отримають застарілі дані\)\.

<a id="performance"></a>

### Продуктивність

*Polyglot Persistence* прагне поліпшити продуктивність такими засобами:

- Оптимізуватися під [конкретні сценарії використання даних](#specialized-databases)\. Одна база даних не може бути доброю в усьому\.
- Переспрямовувати read traffic до [read\-only database *replicas*](#read-only-replicas)\. Тоді write\-enabled *leader* database обробляє лише write requests\.
- [*Кешувати* будь\-які часто використовувані дані](#database-cache-cache-aside) у швидкій in\-memory database, щоб більшість клієнтських запитів обслуговувалася без звернення до повільнішого persistent storage\.
- Побудувати [*view* станів інших сервісів](#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh) у системі, щоб не запитувати їх\.
- Підтримувати зовнішній [*index*](#external-search-index) або [*Memory Image*](#memory-image-materialized-view) для задач, яким не потрібна історія змін\.
- [Виводити старі дані](#historical-data-data-archiving) у повільніше сховище\.
- Зберігати read\-only sequential [дані як файли](#data-file-content-delivery-network-cdn), часто близько до кінцевих користувачів, які їх завантажують\.


Розділення читання й запису вводить [replication lag](https://medium.com/@Ian_carson/replication-lag-82c736081e32), що болісно, коли узгодженість даних важлива для клієнтів системи\.

<a id="dependencies"></a>

### Залежності

Загалом кожен сервіс залежить від усіх баз даних, які використовує\. Також може бути додаткова залежність між базами даних, якщо вони ділять набір даних \(одна або більше баз є похідними\)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/PolyglotPersistence.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/PolyglotPersistence.png" alt="Бізнес-логіка залежить від кожної database. Похідна database залежить від свого джерела даних." loading="lazy" width=100%/>
</a>
</div>

<a id="applicability"></a>

### Застосовність

*Polyglot Persistence* <ins>допомагає</ins>:

- *Проєктам із високим навантаженням і низькою затримкою\.* [*Specialized Databases*](#specialized-databases) сяють, коли отримують відповідні задачі\. [*Caching*](#database-cache-cache-aside) і [*Read\-Only Replicas*](#read-only-replicas) знімають навантаження з головної бази даних\. [*External Search Indices*](#external-search-index) рятують ситуацію\.
- *Event sourcing\.* [*Materialized Views*](#memory-image-materialized-view) підтримують поточні стани компонентів системи\.
- *Конфліктним силам*\. Екземпляр stateless service успадковує багато якостей бази даних, до якої звертається для конкретного запиту, що обробляє\. Коли є кілька баз даних, якості екземпляра сервісу можуть змінюватися від запиту до запиту залежно від того, яка база даних залучена\.


*Polyglot Persistence* може <ins>шкодити</ins>:

- *Малим проєктам\.* Правильно налаштувати й підтримувати кілька баз даних не так уже й легко\.
- *Високій доступності*\. Кожна база даних, яку використовує ваша система, схильна відмовляти у свій власний божевільний спосіб\.
- *Користувацькому досвіду*\. Для систем із розділенням read\-write database replication lag між базами даних змусить вас [вибирати](https://medium.com/@Ian_carson/replication-lag-82c736081e32) між читанням змін із *leader* \(write database\), додаванням synchronization code до застосунку для очікування оновлення read database і ризиком повернути користувачам застарілі результати\.


<a id="relations"></a>

### Відносини

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Polyglot%20Persistence.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Polyglot%20Persistence.png" alt="Polyglot Persistence для Monolith, Layers, Shards і Services." loading="lazy" width=100%/>
</a>
</div>

*Polyglot Persistence*:

- Розширює [*Monolith*](<Monolith>), [*Shards*](<Shards>), [*Layers*](<Layers>) або [*Services*](<Services>)\.
- Походить від [*Layers*](<Layers>) \(persistence layer\) або [*Shared Repository*](<Shared Repository>)\.
- Варіанти з похідними базами даних мають аспект [*Pipeline*](<Pipeline>) і тісно пов'язані з [*CQRS*](<Layered Services#command-query-responsibility-segregation-cqrs>)\.


<a id="examples-with-independent-storage"></a>

## Приклади з незалежним сховищем

Багато випадків *Polyglot Persistence* використовують кілька datastores просто тому, що немає однієї технології, яка відповідає всім потребам застосунку\. Використані бази даних наповнені різними підмножинами даних системи:

- Кожен сервіс може мати власні private data, коли [інший набір даних спільний](#private-and-shared-databases)\.
- Можна використовувати [спеціалізовані бази даних](#specialized-databases), що відрізняються технологіями зберігання й аналітики\.
- Багато видів даних можна [зберігати як файли](#data-file-content-delivery-network-cdn)\.


<a id="private-and-shared-databases"></a>

### Private and Shared Databases

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20Private%20and%20Shared.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20Private%20and%20Shared.png" alt="Підмножина даних, спільна між shards і між services." loading="lazy" width=100%/>
</a>
</div>

Якщо кілька сервісів або shards стають зв'язаними через підмножину даних системи, цю підмножину можна винести в окрему базу даних, доступну всім учасникам\. Усі інші дані лишаються приватними для [shards](<Shards>) або [services](<Services>)\.

<a id="specialized-databases"></a>

### Specialized Databases

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20Specialized.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20Specialized.png" alt="Сервіс, що використовує і SQL, і NoSQL databases." loading="lazy" width=100%/>
</a>
</div>

Бази даних [відрізняються оптимальними сценаріями використання](https://www.jamesserra.com/archive/2015/07/what-is-polyglot-persistence/)\. Ви можете застосувати кілька різних баз даних, щоб досягти найкращої продуктивності для кожного виду даних, який зберігаєте\.

<a id="data-file-content-delivery-network-cdn"></a>

### Data File, Content Delivery Network \(CDN\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20File%20Storage.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20File%20Storage.png" alt="Backend читає page templates, тоді як frontend читає content із content delivery network." loading="lazy" width=100%/>
</a>
</div>

Деяким даним добре лишатися у файлах\. Web frameworks завантажують шаблони вебсторінок з OS files і зберігають images та videos у *Content Delivery Network* \(*CDN*\), яка реплікує дані по всьому світу, щоб кожен користувач завантажував content із найближчого сервера \(що швидше й дешевше\)\.

<a id="examples-with-derived-storage"></a>

## Приклади з похідним сховищем

В інших випадках є одна writable database \(*system of record* \[[DDIA](<Books referenced#ddia>)\]\), яка є головним *source of truth*, від якого виводяться інші бази даних\. Основна причина використовувати кілька баз даних - [звільнити головну базу від read requests](#read-only-replicas) і, можливо, підтримати додаткові якості: спеціальні види queries, aggregation для [*materialized*](#memory-image-materialized-view) і [*CQRS views*](#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh), full text search для [*text indices*](#external-search-index), величезний розмір набору даних для [*historical data*](#historical-data-data-archiving) або низьку затримку для [*in\-memory cache*](#database-cache-cache-aside)\.

Оновлення похідних баз даних можуть надходити з:

- головної бази даних як [*Change Data Capture*](https://www.dremio.com/wiki/change-data-capture/) \(*CDC*\) \[[DDIA](<Books referenced#ddia>)\] \(лог змін\),
- застосунку після зміни головної бази даних \(див\. нижче стратегії кешування\),
- іншого сервісу як *event stream* \[[DDIA](<Books referenced#ddia>), [MP](<Books referenced#mp>)\],
- виділеного *indexer*, що періодично обходить головну базу даних або сайт\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20Derived%20Storage.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20Derived%20Storage.png" alt="Похідна database отримує дані з main database, від indexer, який сканує main database, з application events або з events, що походять з іншого сервісу." loading="lazy" width=100%/>
</a>
</div>

<a id="read-only-replicas"></a>

### Read\-Only [Replicas](<Shards#persistent-copy-replica>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Read-only%20Replica.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Read-only%20Replica.png" alt="Екземпляр backend пише до leader database, яка транслює оновлення до database replicas. Інші backend instances читають із replicas." loading="lazy" width=75%/>
</a>
</div>

Розгортаються кілька екземплярів бази даних, і один із них є екземпляром *leader* \[[DDIA](<Books referenced#ddia>)\], що обробляє всі записи в дані системи\. Зміни потім реплікуються до інших екземплярів \(через [*Change Data Capture*](https://www.dremio.com/wiki/change-data-capture/) \(*CDC*\)\), які використовуються для read requests\. Розподіл навантаження між кількома екземплярами збільшує максимальну пропускну здатність читання, на яку здатна система, бо база даних зазвичай є її вузьким місцем\. Наявність кількох запущених [*replicas*](<Shards#persistent-copy-replica>) значно поліпшує надійність і дає майже миттєве відновлення після відмов бази даних, бо будь\-яку replica можна швидко підвищити до ролі leader для обслуговування write traffic\.

<a id="database-cache-cache-aside"></a>

### Database [Cache](<Proxy#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache>), Cache\-Aside

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Cache-Aside.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Cache-Aside.png" alt="Cache hit читає лише з cache; cache miss читає з cache, читає з database і пише до cache; write пише до database і cache." loading="lazy" width=84%/>
</a>
</div>

Запити до бази даних ресурсоємні, тоді як бази даних масштабуються лише обмежено\. Це означає, що високонавантажена система виграє від обходу головної бази даних для якомога більшої кількості queries; зазвичай це досягається зберіганням нещодавніх queries і їхніх результатів в in\-memory database \([*Cache\-Aside*](https://www.enjoyalgorithms.com/blog/cache-aside-caching-strategy)\)\. Кожен вхідний query спершу шукається у швидкому cache, і якщо його знайдено, вам пощастило отримати результат негайно без звернення до головної бази даних\.

Підтримувати cache узгодженим із головною базою даних - найважча частина\. Є чимало стратегій \(деякі з них розглядають [cache як *Proxy*](<Proxy#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache>) для бази даних\): [write\-through](https://www.enjoyalgorithms.com/blog/write-through-caching-strategy), [write\-behind](https://www.enjoyalgorithms.com/blog/write-behind-caching-pattern), [write\-around](https://www.enjoyalgorithms.com/blog/write-around-caching-pattern) і [refresh\-ahead](https://www.enjoyalgorithms.com/blog/refresh-ahead-caching-pattern)\.

<a id="memory-image-materialized-view"></a>

### Memory Image, Materialized View

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Memory%20Image.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Memory%20Image.png" alt="Під час startup сервіс читає з event store і пише до memory image. Під час runtime він читає з memory image і оновлює і memory image, і event store." loading="lazy" width=100%/>
</a>
</div>

*Event sourcing* \(із [*Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>) або [*Microservices*](<Services#microservices>)\) повністю про зміни\. Сервіс зберігає лише *зміни* своїх даних замість *поточних* даних\. У результаті сервіс має агрегувати свою історію в [*Memory Image*](https://martinfowler.com/bliki/MemoryImage.html) \(*Materialized View* \[[DDIA](<Books referenced#ddia>)\]\), завантажуючи snapshot і replay\-ячи подальші events, щоб перебудувати свій поточний стан \(який інші архітектурні стилі зберігають у базах даних\) і почати працювати\.

<a id="reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh"></a>

### Reporting Database, CQRS View Database, Event\-Sourced View, Source\-Aligned \(Native\) Data Product Quantum \(DPQ\) of [Data Mesh](<Pipeline#data-mesh>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Reporting%20DB%20and%20CQRS%20View.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Reporting%20DB%20and%20CQRS%20View.png" alt="Сервіс читає з CQRS view, що агрегує updates, streamed іншим сервісом. Analyst запитує reporting database, що агрегує stream events із main database." loading="lazy" width=100%/>
</a>
</div>

Загальновідомо, що база даних добра або для *OLTP* \(transactions\), або для *OLAP* \(queries\)\. Тут маємо дві бази даних: одну, оптимізовану для commands \(write traffic, захищений transactions\), і іншу для складних аналітичних queries\. Бази даних відрізняються щонайменше схемою \(OLAP schema оптимізована для queries\) і часто типом \(наприклад, SQL vs NoSQL\)\.

[*Reporting Database*](https://martinfowler.com/bliki/ReportingDatabase.html) \(або *Source\-Aligned \(Native\) Data Product Quantum* of [*Data Mesh*](<Pipeline#data-mesh>) \[[SAHP](<Books referenced#sahp>)\]\) виводить свої дані з write\-enabled database у тій самій підсистемі \(service\), тоді як *CQRS View* \[[MP](<Books referenced#mp>)\] або *Event\-Sourced View* \[[DEDS](<Books referenced#deds>)\] живиться потоком подій з іншого сервісу, з якого фільтрує дані, релевантні власнику\. Так *CQRS View* дає своєму сервісу\-власнику змогу запитувати \(свою replica\) даних, що початково належали іншим сервісам\.

<a id="query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh"></a>

### Query Service, [Front Controller](<Orchestrator#inexact-front-controller>), Data Warehouse, Data Lake, Aggregate Data Product Quantum \(DPQ\) of [Data Mesh](<Pipeline#data-mesh>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Query%20Service.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Query%20Service.png" alt="Кілька сервісів і транслюють updates, і запитують data зі shared query service." loading="lazy" width=100%/>
</a>
</div>

*Query Service* \[[MP](<Books referenced#mp>)\] \(або *Aggregate Data Product Quantum* of [*Data Mesh*](<Pipeline#data-mesh>) \[[SAHP](<Books referenced#sahp>)\]\) підписується на події з кількох повнофункціональних сервісів і агрегує їх у своїй базі даних, стаючи [*CQRS View*](#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh) кількох сервісів або навіть усієї системи\. Якщо будь\-якому іншому сервісу або data analyst потрібно обробити дані, що належать кільком сервісам, він отримує їх із *Query Service*, який уже об'єднав потоки даних і представляє join у зручний спосіб\.

[*Front Controller*](<Orchestrator#inexact-front-controller>) \[[SAHP](<Books referenced#sahp>) [але не](<Ambiguous patterns#front-controller>) [PEAA](<Books referenced#peaa>)\] - це *Query Service*, вбудований у перший \(користувацький\) сервіс [*Pipeline*](<Pipeline>)\. Він збирає status updates від downstream components *Pipeline*, щоб відстежувати стан кожного request, який обробляє *Pipeline*\.

*Data Warehouse* \[[SAHP](<Books referenced#sahp>)\] і *Data Lake* \[[SAHP](<Books referenced#sahp>)\] - це *аналітичні* бази даних, що напряму під'єднуються до *operational* \(main\) баз даних усіх сервісів системи й імпортують із них усі дані\. *Data Warehouse* перекладає імпортовані дані у власну уніфіковану схему, тоді як *Data Lake* зберігає імпортовані дані в початкових форматах\.

<a id="external-search-index"></a>

### External Search Index

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Search%20Index.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Search%20Index.png" alt="External index отримує events із main datastore. Сервіс запитує external index, щоб знайти ids конкретних records, які пізніше читає з main database." loading="lazy" width=100%/>
</a>
</div>

Деякі домени потребують виду пошуку, який звичайні database engines природно не підтримують\. Full text search, особливо з підтримкою [NLP](https://en.wikipedia.org/wiki/Natural_language_processing), є одним із таких випадків\. Geospatial data може бути іншим\. Якщо вам комфортно з вашою основною базою або базами даних, ви можете налаштувати *External Search Index*, розгорнувши продукт, спеціально призначений для потрібного виду пошуку, і живити його оновленнями з вашої головної бази даних\.

<a id="historical-data-data-archiving"></a>

### Historical Data, Data Archiving

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Historical%20Data.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Historical%20Data.png" alt="Сервіс працює з operational database. Archiver читає з operational database і пише до archive. Analyst читає і з archive, і з operational database." loading="lazy" width=92%/>
</a>
</div>

Звично зберігати історію продажів у базі даних\. Однак після того, як минув місяць або два, дуже малоймовірно, що історичні записи колись редагуватимуться\. І хоча їх запитують дуже рідко, наприклад під час audits, вони все одно сповільнюють вашу базу даних\. Деякі бізнеси вивантажують будь\-які дані, старші за кілька місяців, у дешевше [*archive storage*](https://www.datacore.com/glossary/what-is-data-archiving/), яке не дозволяє змінювати дані й має обмежені можливості запитів, щоб тримати основні набори даних малими та швидкими\.

<a id="evolutions"></a>

## Еволюції

*Polyglot Persistence* із похідним сховищем часто можна підпорядкувати *CQRS*:

- Сервіс, який використовує read і write databases, [розділяється на окремі read і write services](<Layered Services#command-query-responsibility-segregation-cqrs>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Polyglor%20Persistence%20-%201.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Polyglor%20Persistence%20-%201.png" alt="Backend layer, що використовує OLAP і OLTP databases, поділено на command і query backends, що дає повноцінну Command-Query Responsibility Segregation." loading="lazy" width=100%/>
</a>
</div>

<a id="summary"></a>

## Підсумок

*Polyglot Persistence* використовує кілька спеціалізованих баз даних для поліпшення продуктивності, часто ціною eventual data consistency або реалізації транзакцій у застосунку\.

| \<\< [Layered Services](<Layered Services>) | ^ [Фрагментовані метапатерни](<Fragmented metapatterns>) ^ | [Backends for Frontends \(BFF\)](<Backends for Frontends (BFF)>) \>\> |
| --- | --- | --- |
