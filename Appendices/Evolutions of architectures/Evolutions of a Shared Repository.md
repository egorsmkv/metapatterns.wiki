Щойно з'являється база даних, вона навряд чи зникне\. Я бачу такі еволюції для поліпшення продуктивності шару даних:

- [*Shard*](<Shards>) базу даних\.
- Використати [*Space\-Based Architecture*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>) для динамічної масштабованості\.
- Розділити дані на приватну базу даних для кожного сервісу\.
- Розгорнути спеціалізовані бази даних \([*Polyglot Persistence*](<Polyglot Persistence>)\)\.


<a id="shard-the-database"></a>

## Зашардити базу даних

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database_%20Shard.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database_%20Shard.png" alt="Спільну базу даних зашарджено так, що кожен екземпляр бази даних містить підмножину даних," loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Sharding](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) \([Shards](<Shards>)\), [Shared Repository](<Shared Repository>), можливо [Sharding Proxy](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>)\.

<ins>Ціль</ins>: збільшити місткість і продуктивність бази даних\.

<ins>Передумова</ins>: дані придатні до шардингу \(складаються з незалежних записів\)\.

Якщо ваша база даних перевантажена, а дані, які вона містить, описують незалежні сутності \(користувачів, компанії, продажі\), можна розгорнути кілька екземплярів бази даних із розподіленими між ними підмножинами даних\. Вам потрібно буде розгорнути *Sharding Proxy*, або сервіси самі муситимуть з'ясовувати, до якого *shard* бази даних звертатися, імовірно, через хешування *primary key* запису \[[DDIA](<Books referenced#ddia>)\]\. Також є добра ймовірність, що кілька менших таблиць доведеться реплікувати на всі shards або винести в [окрему *Shared Database*](<Polyglot Persistence#private-and-shared-databases>) \(що дасть [*Polyglot Persistence*](<Polyglot Persistence>)\)\.

Сучасні розподілені бази даних підтримують sharding готово, але переросла таблиця все одно може впливати на продуктивність бази даних\.

<ins>Переваги</ins>:

- Необмежена масштабованість\.
- Вам не потрібно змінювати постачальника бази даних\.
- Відмова одного екземпляра бази даних зачіпає небагатьох користувачів\.


<ins>Недоліки</ins>:

- Потрібно керувати багатьма екземплярами бази даних\.
- Застосунку або власному скрипту може знадобитися синхронізувати спільні таблиці між екземплярами\.
- Немає способу робити joins або запускати aggregate functions \(наприклад *sum* чи *count*\) над кількома shards — уся ця логіка переходить до сервісів, що використовують базу даних\.


<ins>Подальші кроки</ins>:

- [*Replicate*](<Shards#persistent-copy-replica>) кожен shard, щоб поліпшити відмовостійкість і, можливо, пропускну здатність читання\.
- [*Polyglot Persistence*](<Polyglot Persistence>) або [*CQRS*](<Layered Services#command-query-responsibility-segregation-cqrs>) описують попереднє обчислення агрегатів в іншій аналітичній базі даних \([*Reporting Database*](https://martinfowler.com/bliki/ReportingDatabase.html)\)\.
- [*Space\-Based Architecture*](<Mesh#space-based-architecture>) може бути дешевшою, бо масштабується динамічно\. Однак у типовій і високопродуктивній конфігурації вона схильна до колізій запису\.


<a id="use-space-based-architecture"></a>

## Використати Space\-Based Architecture

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Space-Based%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Space-Based%20Architecture.png" alt="Спільну базу даних перенесено до Data Grid, що дає Space-Based Architecture" loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Space\-Based Architecture](<Mesh#space-based-architecture>) \([Mesh](<Mesh>), [Shared Repository](<Shared Repository>)\)\.

<ins>Ціль</ins>: динамічно масштабувати пропускну здатність бази даних\.

<ins>Передумова</ins>: колізії даних прийнятні\.

*Space\-Based Architecture* \(SBA\) дублює вміст персистентної бази даних у розподілений *cache* у пам'яті, розміщений поряд із сервісами, якими керує *Middleware* цієї *SBA*\. Це робить більшість операцій доступу до бази даних дуже швидкими, якщо тільки не потрібно уникати колізій запису\. [*Mesh Middleware*](<Mesh#space-based-architecture>) автоматично масштабує і сервіси, і пов'язаний кеш даних під навантаженням, забезпечуючи майже ідеальну масштабованість\. Утім, ця архітектура дорога через обсяг трафіку й процесорного часу, витрачених на реплікацію даних між *Mesh nodes*\.

<ins>Переваги</ins>:

- Майже необмежена динамічна масштабованість\.
- Доступні готові рішення\.
- Дуже висока відмовостійкість\.


<ins>Недоліки</ins>:

- Вибирайте одне: колізії даних або погана продуктивність\.
- Низька затримка гарантована лише тоді, коли весь набір даних поміщається в пам'ять вузла\.
- Висока експлуатаційна вартість, бо вузли надсилатимуть один одному багато даних\.
- Немає підтримки аналітичних запитів\.


<a id="move-the-data-to-private-databases-of-services"></a>

## Перенести дані до приватних баз даних сервісів

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Services.png" alt="Спільну базу даних розділено на бази даних, присвячені піддоменам, що дає Layered Services." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Services](<Services>) або [Shards](<Shards>), [Layers](<Layers>)\.

<ins>Ціль</ins>: розв'язати сервіси або shards, прибрати вузьке місце продуктивності \(*Shared Database*\)\.

<ins>Передумова</ins>: доменні дані слабко зв'язані\.

Якщо дані чітко відповідають піддоменам, їх можна відповідно поділити\. Сервіси стануть [*хореографованими*](<Choreography>) \(або [*оркестрованими*](<Orchestration>), якщо мають [*інтеграційний шар*](<Orchestrator>)\) замість того, щоб взаємодіяти через [спільні дані](<Shared data>)\.

<ins>Переваги</ins>:

- Сервіси стають незалежними у своїх технологіях персистентності й обробки даних\.
- Продуктивність *шару даних*, який часто обмежує масштабованість системи, ймовірно, поліпшиться завдяки використанню менших спеціалізованих баз даних\.


<ins>Недоліки</ins>:

- Комунікація між сервісами й синхронізація їхніх даних стає головною проблемою\.
- Joins даних із різних піддоменів будуть недоступні\.
- Витрати, ймовірно, зростуть через передавання й дублювання даних між сервісами\.
- Вам доведеться адмініструвати кілька баз даних\.


<ins>Подальші кроки</ins>:

- [*CQRS Views*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) або [*Query Service*](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>) допомагають сервісу звертатися до даних, що належать іншим сервісам, і поєднувати їх\.


<a id="deploy-specialized-databases"></a>

## Розгорнути спеціалізовані бази даних

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Polyglot%20Persistence.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Shared%20Database%20to%20Polyglot%20Persistence.png" alt="Спільну базу даних перенесено до спеціалізованих баз даних." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Polyglot Persistence](<Polyglot Persistence>)\.

<ins>Ціль</ins>: поліпшити продуктивність і, можливо, відмовостійкість шару даних\.

<ins>Передумова</ins>: є різні типи даних або патерни доступу до даних\.

Дуже ймовірно, що ви можете або використати [*спеціалізовані бази даних*](<Polyglot Persistence#specialized-databases>) для різних типів даних, або розгорнути [*репліки лише для читання*](<Polyglot Persistence#read-only-replicas>) ваших даних для запитів\.

<ins>Переваги</ins>:

- Ви можете вибрати одну з багатьох спеціалізованих баз даних, доступних на ринку\.
- Є добра ймовірність суттєво поліпшити продуктивність\.
- Реплікація поліпшує відмовостійкість вашого шару даних\.


<ins>Недоліки</ins>:

- Може знадобитися зусилля, щоб вивчити нові технології й ефективно їх використовувати\.
- Комусь потрібно наглядати за новою базою \(або базами\) даних\.
- Імовірно, доведеться обходити *replication lag* \[[MP](<Books referenced#mp>)\]\.


| \<\< [Еволюції Middleware](<Evolutions of a Middleware>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Еволюції Proxy](<Evolutions of a Proxy>) \>\> |
| --- | --- | --- |
