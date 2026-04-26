<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Polyglot%20Persistence.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Polyglot%20Persistence.png" alt="Діаграма Services з Polyglot Persistence у координатах абстрактність-піддомен-шардинг." loading="lazy" width=100%/>
</a>
</div>

*Відв'яжіть свої дані\.* Використовуйте кілька спеціалізованих баз даних\.

<ins>Відомий як:</ins> Polyglot Persistence\.

<ins>Структура:</ins> Шар сервісів даних, який використовують компоненти вищого рівня\.

<ins>Тип:</ins> Компонент розширення, похідний від [*Shared Repository*](<Shared Repository>)\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Продуктивність точно налаштована для різних типів даних і сценаріїв використання | Потрібно вивчити особливості кожної бази даних |
| Менше навантаження на кожну базу даних | Набагато більше роботи для DevOps\-команди |
| Бази даних можуть задовольняти конфліктні сили | Більше точок відмови в системі |
|  | Узгодженості важко або повільно досягти |

<ins>Посилання:</ins> [Оригінальна](https://martinfowler.com/bliki/PolyglotPersistence.html) і тісно пов'язана стаття [CQRS](https://martinfowler.com/bliki/CQRS.html) від Martin Fowler, розділ 7 \[[MP](<Books referenced#mp>)\], розділ 11 \[[DDIA](<Books referenced#ddia>)\] і багато інформації, розпорошеної по Web\.

Ви можете вибрати окрему технологію для кожного виду даних або патерну доступу до даних у своїй системі\. Це поліпшує продуктивність \(бо кожен рушій бази даних оптимізований для кількох сценаріїв використання\), розподіляє навантаження між базами даних і може розв'язувати конфлікти між силами \(наприклад, коли вам потрібні і низька затримка, і велике сховище\)\. Однак вам, імовірно, доведеться найняти кількох експертів, щоб найкраще використовувати й підтримувати кілька баз даних\. Ба більше, коли ваші дані розкидані між кількома базами даних, саме застосунок відповідає за їхню синхронізацію \(реалізуючи певний вид розподілених транзакцій або гарантуючи, що клієнти не отримають застарілі дані\)\.

<a id="performance"></a>

### Продуктивність

*Polyglot Persistence* прагне поліпшити продуктивність такими засобами:

- Оптимізуватися під [конкретні сценарії використання даних](#specialized-databases)\. Одна база даних не може бути доброю в усьому\.
- Переспрямовувати трафік читання до [баз даних-*реплік* лише для читання](#read-only-replicas)\. Тоді база даних-*лідер* з увімкненим записом обробляє лише запити на запис\.
- [*Кешувати* будь\-які часто використовувані дані](#database-cache-cache-aside) у швидкій базі даних у пам'яті, щоб більшість клієнтських запитів обслуговувалася без звернення до повільнішого постійного сховища\.
- Побудувати [*представлення* станів інших сервісів](#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh) у системі, щоб не запитувати їх\.
- Підтримувати зовнішній [*index*](#external-search-index) або [*Memory Image*](#memory-image-materialized-view) для задач, яким не потрібна історія змін\.
- [Виводити старі дані](#historical-data-data-archiving) у повільніше сховище\.
- Зберігати послідовні дані лише для читання [як файли](#data-file-content-delivery-network-cdn), часто близько до кінцевих користувачів, які їх завантажують\.


Розділення читання й запису вводить [replication lag](https://medium.com/@Ian_carson/replication-lag-82c736081e32), що болісно, коли узгодженість даних важлива для клієнтів системи\.

<a id="dependencies"></a>

### Залежності

Загалом кожен сервіс залежить від усіх баз даних, які використовує\. Також може бути додаткова залежність між базами даних, якщо вони ділять набір даних \(одна або більше баз є похідними\)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/PolyglotPersistence.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/PolyglotPersistence.png" alt="Бізнес-логіка залежить від кожної бази даних. Похідна база даних залежить від свого джерела даних." loading="lazy" width=100%/>
</a>
</div>

<a id="applicability"></a>

### Застосовність

*Polyglot Persistence* <ins>допомагає</ins>:

- *Проєктам із високим навантаженням і низькою затримкою\.* [*Specialized Databases*](#specialized-databases) сяють, коли отримують відповідні задачі\. [*Caching*](#database-cache-cache-aside) і [*Read\-Only Replicas*](#read-only-replicas) знімають навантаження з головної бази даних\. [*External Search Indices*](#external-search-index) рятують ситуацію\.
- *Event sourcing\.* [*Materialized Views*](#memory-image-materialized-view) підтримують поточні стани компонентів системи\.
- *Конфліктним силам*\. Екземпляр безстанового сервісу успадковує багато якостей бази даних, до якої звертається для конкретного запиту, що обробляє\. Коли є кілька баз даних, якості екземпляра сервісу можуть змінюватися від запиту до запиту залежно від того, яка база даних залучена\.


*Polyglot Persistence* може <ins>шкодити</ins>:

- *Малим проєктам\.* Правильно налаштувати й підтримувати кілька баз даних не так уже й легко\.
- *Високій доступності*\. Кожна база даних, яку використовує ваша система, схильна відмовляти у свій власний божевільний спосіб\.
- *Користувацькому досвіду*\. Для систем із розділенням читання й запису затримка реплікації між базами даних змусить вас [вибирати](https://medium.com/@Ian_carson/replication-lag-82c736081e32) між читанням змін із *лідера* \(бази даних запису\), додаванням коду синхронізації до застосунку для очікування оновлення бази даних читання і ризиком повернути користувачам застарілі результати\.


<a id="relations"></a>

### Відносини

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Polyglot%20Persistence.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Polyglot%20Persistence.png" alt="Polyglot Persistence для Monolith, Layers, Shards і Services." loading="lazy" width=100%/>
</a>
</div>

*Polyglot Persistence*:

- Розширює [*Monolith*](<Monolith>), [*Shards*](<Shards>), [*Layers*](<Layers>) або [*Services*](<Services>)\.
- Походить від [*Layers*](<Layers>) \(шару збереження\) або [*Shared Repository*](<Shared Repository>)\.
- Варіанти з похідними базами даних мають аспект [*Pipeline*](<Pipeline>) і тісно пов'язані з [*CQRS*](<Layered Services#command-query-responsibility-segregation-cqrs>)\.


<a id="examples-with-independent-storage"></a>

## Приклади з незалежним сховищем

Багато випадків *Polyglot Persistence* використовують кілька сховищ даних просто тому, що немає однієї технології, яка відповідає всім потребам застосунку\. Використані бази даних наповнені різними підмножинами даних системи:

- Кожен сервіс може мати власні приватні дані, коли [інший набір даних спільний](#private-and-shared-databases)\.
- Можна використовувати [спеціалізовані бази даних](#specialized-databases), що відрізняються технологіями зберігання й аналітики\.
- Багато видів даних можна [зберігати як файли](#data-file-content-delivery-network-cdn)\.


<a id="private-and-shared-databases"></a>

### Private and Shared Databases

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20Private%20and%20Shared.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20Private%20and%20Shared.png" alt="Підмножина даних, спільна між шардами і між сервісами." loading="lazy" width=100%/>
</a>
</div>

Якщо кілька сервісів або shards стають зв'язаними через підмножину даних системи, цю підмножину можна винести в окрему базу даних, доступну всім учасникам\. Усі інші дані лишаються приватними для [shards](<Shards>) або [services](<Services>)\.

<a id="specialized-databases"></a>

### Specialized Databases

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20Specialized.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20Specialized.png" alt="Сервіс, що використовує і SQL, і NoSQL бази даних." loading="lazy" width=100%/>
</a>
</div>

Бази даних [відрізняються оптимальними сценаріями використання](https://www.jamesserra.com/archive/2015/07/what-is-polyglot-persistence/)\. Ви можете застосувати кілька різних баз даних, щоб досягти найкращої продуктивності для кожного виду даних, який зберігаєте\.

<a id="data-file-content-delivery-network-cdn"></a>

### Data File, Content Delivery Network \(CDN\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20File%20Storage.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20File%20Storage.png" alt="Бекенд читає шаблони сторінок, тоді як фронтенд читає контент із мережі доставки контенту." loading="lazy" width=100%/>
</a>
</div>

Деяким даним добре лишатися у файлах\. Web-фреймворки завантажують шаблони вебсторінок із файлів ОС і зберігають зображення та відео у *Content Delivery Network* \(*CDN*\), яка реплікує дані по всьому світу, щоб кожен користувач завантажував контент із найближчого сервера \(що швидше й дешевше\)\.

<a id="examples-with-derived-storage"></a>

## Приклади з похідним сховищем

В інших випадках є одна база даних із можливістю запису \(*system of record* \[[DDIA](<Books referenced#ddia>)\]\), яка є головним *source of truth*, від якого виводяться інші бази даних\. Основна причина використовувати кілька баз даних - [звільнити головну базу від запитів читання](#read-only-replicas) і, можливо, підтримати додаткові якості: спеціальні види запитів, агрегацію для [*materialized*](#memory-image-materialized-view) і [*CQRS views*](#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh), повнотекстовий пошук для [*text indices*](#external-search-index), величезний розмір набору даних для [*historical data*](#historical-data-data-archiving) або низьку затримку для [*in\-memory cache*](#database-cache-cache-aside)\.

Оновлення похідних баз даних можуть надходити з:

- головної бази даних як [*Change Data Capture*](https://www.dremio.com/wiki/change-data-capture/) \(*CDC*\) \[[DDIA](<Books referenced#ddia>)\] \(лог змін\),
- застосунку після зміни головної бази даних \(див\. нижче стратегії кешування\),
- іншого сервісу як *потік подій* \[[DDIA](<Books referenced#ddia>), [MP](<Books referenced#mp>)\],
- виділеного *індексатора*, що періодично обходить головну базу даних або сайт\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20Derived%20Storage.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PP%20-%20Derived%20Storage.png" alt="Похідна база даних отримує дані з головної бази даних, від індексатора, який сканує головну базу даних, із подій застосунку або з подій, що походять з іншого сервісу." loading="lazy" width=100%/>
</a>
</div>

<a id="read-only-replicas"></a>

### Read\-Only [Replicas](<Shards#persistent-copy-replica>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Read-only%20Replica.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Read-only%20Replica.png" alt="Екземпляр бекенду пише до бази даних-лідера, яка транслює оновлення до реплік бази даних. Інші екземпляри бекенду читають із реплік." loading="lazy" width=75%/>
</a>
</div>

Розгортаються кілька екземплярів бази даних, і один із них є екземпляром *лідера* \[[DDIA](<Books referenced#ddia>)\], що обробляє всі записи в дані системи\. Зміни потім реплікуються до інших екземплярів \(через [*Change Data Capture*](https://www.dremio.com/wiki/change-data-capture/) \(*CDC*\)\), які використовуються для запитів читання\. Розподіл навантаження між кількома екземплярами збільшує максимальну пропускну здатність читання, на яку здатна система, бо база даних зазвичай є її вузьким місцем\. Наявність кількох запущених [*replicas*](<Shards#persistent-copy-replica>) значно поліпшує надійність і дає майже миттєве відновлення після відмов бази даних, бо будь\-яку репліку можна швидко підвищити до ролі лідера для обслуговування трафіку запису\.

<a id="database-cache-cache-aside"></a>

### Database [Cache](<Proxy#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache>), Cache\-Aside

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Cache-Aside.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Cache-Aside.png" alt="Cache hit читає лише з кешу; cache miss читає з кешу, читає з бази даних і пише до кешу; write пише до бази даних і кешу." loading="lazy" width=84%/>
</a>
</div>

Запити до бази даних ресурсоємні, тоді як бази даних масштабуються лише обмежено\. Це означає, що високонавантажена система виграє від обходу головної бази даних для якомога більшої кількості запитів; зазвичай це досягається зберіганням нещодавніх запитів і їхніх результатів у базі даних у пам'яті \([*Cache\-Aside*](https://www.enjoyalgorithms.com/blog/cache-aside-caching-strategy)\)\. Кожен вхідний запит спершу шукається у швидкому кеші, і якщо його знайдено, вам пощастило отримати результат негайно без звернення до головної бази даних\.

Підтримувати кеш узгодженим із головною базою даних - найважча частина\. Є чимало стратегій \(деякі з них розглядають [кеш як *Proxy*](<Proxy#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache>) для бази даних\): [write\-through](https://www.enjoyalgorithms.com/blog/write-through-caching-strategy), [write\-behind](https://www.enjoyalgorithms.com/blog/write-behind-caching-pattern), [write\-around](https://www.enjoyalgorithms.com/blog/write-around-caching-pattern) і [refresh\-ahead](https://www.enjoyalgorithms.com/blog/refresh-ahead-caching-pattern)\.

<a id="memory-image-materialized-view"></a>

### Memory Image, Materialized View

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Memory%20Image.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Memory%20Image.png" alt="Під час запуску сервіс читає з event store і пише до memory image. Під час виконання він читає з memory image і оновлює і memory image, і event store." loading="lazy" width=100%/>
</a>
</div>

*Event sourcing* \(із [*Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>) або [*Microservices*](<Services#microservices>)\) повністю про зміни\. Сервіс зберігає лише *зміни* своїх даних замість *поточних* даних\. У результаті сервіс має агрегувати свою історію в [*Memory Image*](https://martinfowler.com/bliki/MemoryImage.html) \(*Materialized View* \[[DDIA](<Books referenced#ddia>)\]\), завантажуючи snapshot і відтворюючи подальші події, щоб перебудувати свій поточний стан \(який інші архітектурні стилі зберігають у базах даних\) і почати працювати\.

<a id="reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh"></a>

### Reporting Database, CQRS View Database, Event\-Sourced View, Source\-Aligned \(Native\) Data Product Quantum \(DPQ\) of [Data Mesh](<Pipeline#data-mesh>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Reporting%20DB%20and%20CQRS%20View.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Reporting%20DB%20and%20CQRS%20View.png" alt="Сервіс читає з CQRS view, що агрегує оновлення, потоково передані іншим сервісом. Аналітик запитує reporting database, що агрегує потоки подій із головної бази даних." loading="lazy" width=100%/>
</a>
</div>

Загальновідомо, що база даних добра або для *OLTP* \(транзакцій\), або для *OLAP* \(запитів\)\. Тут маємо дві бази даних: одну, оптимізовану для команд \(трафіку запису, захищених транзакцій\), і іншу для складних аналітичних запитів\. Бази даних відрізняються щонайменше схемою \(OLAP-схема оптимізована для запитів\) і часто типом \(наприклад, SQL vs NoSQL\)\.

[*Reporting Database*](https://martinfowler.com/bliki/ReportingDatabase.html) \(або *Source\-Aligned \(Native\) Data Product Quantum* of [*Data Mesh*](<Pipeline#data-mesh>) \[[SAHP](<Books referenced#sahp>)\]\) виводить свої дані з бази даних із можливістю запису в тій самій підсистемі \(сервісі\), тоді як *CQRS View* \[[MP](<Books referenced#mp>)\] або *Event\-Sourced View* \[[DEDS](<Books referenced#deds>)\] живиться потоком подій з іншого сервісу, з якого фільтрує дані, релевантні власнику\. Так *CQRS View* дає своєму сервісу\-власнику змогу запитувати \(свою репліку\) даних, що початково належали іншим сервісам\.

<a id="query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh"></a>

### Query Service, [Front Controller](<Orchestrator#inexact-front-controller>), Data Warehouse, Data Lake, Aggregate Data Product Quantum \(DPQ\) of [Data Mesh](<Pipeline#data-mesh>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Query%20Service.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Query%20Service.png" alt="Кілька сервісів і транслюють оновлення, і запитують дані зі спільного query service." loading="lazy" width=100%/>
</a>
</div>

*Query Service* \[[MP](<Books referenced#mp>)\] \(або *Aggregate Data Product Quantum* of [*Data Mesh*](<Pipeline#data-mesh>) \[[SAHP](<Books referenced#sahp>)\]\) підписується на події з кількох повнофункціональних сервісів і агрегує їх у своїй базі даних, стаючи [*CQRS View*](#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh) кількох сервісів або навіть усієї системи\. Якщо будь\-якому іншому сервісу або аналітику даних потрібно обробити дані, що належать кільком сервісам, він отримує їх із *Query Service*, який уже об'єднав потоки даних і представляє join у зручний спосіб\.

[*Front Controller*](<Orchestrator#inexact-front-controller>) \[[SAHP](<Books referenced#sahp>) [але не](<Ambiguous patterns#front-controller>) [PEAA](<Books referenced#peaa>)\] - це *Query Service*, вбудований у перший \(користувацький\) сервіс [*Pipeline*](<Pipeline>)\. Він збирає оновлення статусу від downstream-компонентів *Pipeline*, щоб відстежувати стан кожного запиту, який обробляє *Pipeline*\.

*Data Warehouse* \[[SAHP](<Books referenced#sahp>)\] і *Data Lake* \[[SAHP](<Books referenced#sahp>)\] - це *аналітичні* бази даних, що напряму під'єднуються до *операційних* \(головних\) баз даних усіх сервісів системи й імпортують із них усі дані\. *Data Warehouse* перекладає імпортовані дані у власну уніфіковану схему, тоді як *Data Lake* зберігає імпортовані дані в початкових форматах\.

<a id="external-search-index"></a>

### External Search Index

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Search%20Index.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Search%20Index.png" alt="Зовнішній індекс отримує події з головного сховища даних. Сервіс запитує зовнішній індекс, щоб знайти ідентифікатори конкретних записів, які пізніше читає з головної бази даних." loading="lazy" width=100%/>
</a>
</div>

Деякі домени потребують виду пошуку, який звичайні рушії баз даних природно не підтримують\. Повнотекстовий пошук, особливо з підтримкою [NLP](https://en.wikipedia.org/wiki/Natural_language_processing), є одним із таких випадків\. Геопросторові дані можуть бути іншим\. Якщо вам комфортно з вашою основною базою або базами даних, ви можете налаштувати *External Search Index*, розгорнувши продукт, спеціально призначений для потрібного виду пошуку, і живити його оновленнями з вашої головної бази даних\.

<a id="historical-data-data-archiving"></a>

### Historical Data, Data Archiving

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Historical%20Data.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Historical%20Data.png" alt="Сервіс працює з операційною базою даних. Архіватор читає з операційної бази даних і пише до архіву. Аналітик читає і з архіву, і з операційної бази даних." loading="lazy" width=92%/>
</a>
</div>

Звично зберігати історію продажів у базі даних\. Однак після того, як минув місяць або два, дуже малоймовірно, що історичні записи колись редагуватимуться\. І хоча їх запитують дуже рідко, наприклад під час аудитів, вони все одно сповільнюють вашу базу даних\. Деякі бізнеси вивантажують будь\-які дані, старші за кілька місяців, у дешевше [*архівне сховище*](https://www.datacore.com/glossary/what-is-data-archiving/), яке не дозволяє змінювати дані й має обмежені можливості запитів, щоб тримати основні набори даних малими та швидкими\.

<a id="evolutions"></a>

## Еволюції

*Polyglot Persistence* із похідним сховищем часто можна підпорядкувати *CQRS*:

- Сервіс, який використовує бази даних читання й запису, [розділяється на окремі сервіси читання й запису](<Layered Services#command-query-responsibility-segregation-cqrs>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Polyglor%20Persistence%20-%201.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Polyglor%20Persistence%20-%201.png" alt="Шар backend, що використовує OLAP і OLTP бази даних, поділено на бекенди команд і запитів, що дає повноцінну Command-Query Responsibility Segregation." loading="lazy" width=100%/>
</a>
</div>

<a id="summary"></a>

## Підсумок

*Polyglot Persistence* використовує кілька спеціалізованих баз даних для поліпшення продуктивності, часто ціною остаточної узгодженості даних або реалізації транзакцій у застосунку\.

| \<\< [Layered Services](<Layered Services>) | ^ [Фрагментовані метапатерни](<Fragmented metapatterns>) ^ | [Backends for Frontends \(BFF\)](<Backends for Frontends (BFF)>) \>\> |
| --- | --- | --- |
