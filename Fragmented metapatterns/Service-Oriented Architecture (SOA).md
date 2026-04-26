<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Service-Oriented%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Service-Oriented%20Architecture.png" alt="Діаграма Service-Oriented Architecture у координатах абстрактність-піддомен-шардинг." loading="lazy" width=100%/>
</a>
</div>

*Ціле дорівнює сумі частин\.* Розподілений [Object\-Oriented Design](https://en.wikipedia.org/wiki/Object-oriented_design)\.

<ins>Відомий як:</ins> Service\-Oriented Architecture \(SOA\), [Segmented Architecture](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-layered-segmented.md)\.

<ins>Структура:</ins> Зазвичай три шари сервісів, де кожен сервіс може звертатися до будь\-якого іншого сервісу у своєму або нижчих шарах\.

<ins>Тип:</ins> Топологія системи, похідна від [*Layers*](<Layers>)\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Підтримує величезні кодові бази | Дуже важко налагоджувати |
| Кілька команд розробки й технологій | Важко тестувати, бо багато залежностей |
| Сили можуть відрізнятися між компонентами | Дуже погана затримка |
| Розгортання на виділеному апаратному забезпеченні | Дуже висока DevOps\-складність |
| Дрібнозернисте масштабування | Команди сильно взаємозалежні |

<ins>Посилання:</ins> \[[FSA](<Books referenced#fsa>)\] має розділ про Orchestration\-Driven \(Enterprise\) Service\-Oriented Architecture\. \[[MP](<Books referenced#mp>)\] згадує Distributed Monolith\. Також є багато \(хоч і дещо суперечливого\) контенту в Web\.

*Service\-Oriented Architecture* виглядає як [застосування модульного або об'єктно\-орієнтованого дизайну](https://www.uber.com/en-UA/blog/microservice-architecture/) з подальшим розподілом отриманих компонентів мережею\. Система зазвичай містить три \(рідко чотири\) [*шари*](<Layers>) [*сервісів*](<Services>), де кожен сервіс має доступ до всіх сервісів під ним \(а іноді й до деяких у своєму шарі\)\. Сервіси лишаються малими, але зі зростанням їхньої кількості стає важко пам'ятати всі доступні методи API й контракти, які високорівневий компонент міг би використати\. Інша проблема походить з ідеї повторно використовуваних компонентів: кілька застосунків, написаних для різних клієнтів із різними робочими процесами, вимагають, щоб той самий сервіс поводився \(ледь\) по\-різному, або роздуваючи його API, або погіршуючи його зручність \(що означає, що до системи, ймовірно, додадуть новий кастомізований дублікат сервісу\)\. Сценарії використання повільні, бо між сервісами багато комунікації мережею\. Команди взаємозалежні, бо будь\-який сценарій використання залучає багато сервісів, кожним із яких володіє інша команда\. Тестованість погана, бо є забагато рухомих \(і незалежно оновлюваних\!\) частин\. Фундаментальна ідея повторного використання сервісів провалилася на практиці, але її дочірня архітектура, *SOA*, досі виживає в історичних середовищах\.

Хоча *SOA* втратила прихильність і рідко трапляється в сучасних проєктах, її можуть невдовзі воскресити low\-code і no\-code фреймворки для serverless\-систем \(наприклад, [*Nanoservices*](<Services#single-function-faas-nanoservices>)\): у неї все готово - повторне використання коду, гранулярне розгортання й еластичне масштабування\.

<a id="performance"></a>

### Продуктивність

*SOA* примітна своєю поганою затримкою, що виникає через інтенсивну комунікацію між розподіленими компонентами\. Навряд чи цьому можна якось допомогти, бо обробка запиту зазвичай залучає багато сервісів з усіх шарів\.

Попри це, патерн дає добру пропускну здатність, оскільки його компоненти без стану можна масштабувати окремо, лишаючи масштабованість системи обмеженою лише її базами даних, [*Middleware*](<Middleware>) ... і фінансуванням\.

<a id="dependencies"></a>

### Залежності

Кожен сервіс кожного шару залежить від усього, що використовує\. У результаті розробка низькорівневого \(утилітного\) компонента може бути паралізована, бо його вже використовують забагато сервісів, і жодні зміни не вітаються\. Тож команда пише нову версію своєї утиліти як новий сервіс, що зводить нанівець саму ідею повторного використання компонентів, на якій базувалася *SOA*\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Service-Oriented%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Service-Oriented%20Architecture.png" alt="Задачі залежать від сутностей. Сутності залежать від утиліт і бібліотек. Багато залежностей ускладнюють зміну майже будь-якого компонента." loading="lazy" width=88%/>
</a>
</div>

<a id="applicability"></a>

### Застосовність

*Service\-Oriented Architecture* <ins>корисна</ins> у:

- *Величезних проєктах\.* Можна залучити багато команд, кожна з яких обробляє помірний обсяг коду\. Однак залежності між командами й сумарна довжина API в системі все одно можуть [зупинити розробку](https://goomics.net/374)\.
- *Системі спеціалізованих апаратних пристроїв\.* Якщо багато різного апаратного забезпечення взаємодіє складними способами, система може природно відповідати опису *SOA*\. Не боріться з таким видом [закону Conway](https://en.wikipedia.org/wiki/Conway%27s_law)\.


*Service\-Oriented Architecture* <ins>шкодить</ins>:

- *Швидким проєктам\.* Будь\-яка функція потребує координації кількох команд, чого важко досягти на практиці\.
- *Доменам, чутливим до затримки*\. Надмірна розподіленість означає забагато обміну повідомленнями, що спричиняє зависоку затримку\.
- *Системам високої доступності*\. Компоненти можуть відмовляти\. Відмова нижчорівневого компонента зупинить велику частину системи, бо кожен нижчорівневий компонент використовується багатьма вищорівневими сервісами\.
- *Safety\-critical systems із частими оновленнями*\. *SOA* важко тестувати всебічно\. Або всі компоненти мають бути сертифіковані за суворим стандартом і вичерпним набором тестів, або будь\-яке оновлення одного компонента вимагає повторного тестування всієї системи\.


<a id="relations"></a>

### Відносини

*Service\-Oriented Architecture*:

- Є стеком [*Layers*](<Layers>), кожен із яких поділений на [*Services*](<Services>)\.
- Часто розширюється [*Enterprise Service Bus*](<Orchestrator#enterprise-service-bus-esb>) \(різновидом [*оркеструвального*](<Orchestrator>) [*Middleware*](<Middleware>)\) і однією або кількома [*Shared Databases*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>)\.


<a id="examples"></a>

## Приклади

Ця архітектура була розхайплена тоді, коли підприємства розширювалися, купуючи менші компанії та з'єднуючи їхні IT\-системи\. Отримані об'єднані системи лишалися гетерогенними, а досвід розробки - неприємним, що схиляло популярну думку до тоді нової ідеї [*Microservices*](<Services#microservices>)\. Оскільки майже всі перейшли від об'єднання наявних систем до невдалих спроб застосувати *Microservices* на практиці, шанс знайти чистий greenfield *SOA* проєкт у дикій природі досить низький\. Відомі приклади цієї топології включають:

- [*Distributed Monolith*](#distributed-monolith) із синхронними взаємодіями\.
- [*Enterprise SOA*](#enterprise-soa) з сумнозвісним *Enterprise Service Bus*\.
- [*Domain\-Oriented Microservice Architecture*](#domain-oriented-microservice-architecture-doma), побудовану з *Cells*\.
- [*Automotive SOA*](#misapplied-automotive-soa), яка насправді може бути *Microkernel*\.
- *SOA*\-топологію [*Nanoservices*](#nanoservices)\.


<a id="distributed-monolith"></a>

### Distributed Monolith

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Distributed%20Monolith.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Distributed%20Monolith.png" alt="Є три сегментовані шари: задачі, сервіси й інфраструктура. Кожен компонент шару звертається до кількох компонентів у шарах під ним." loading="lazy" width=100%/>
</a>
</div>

Якщо [*Monolith*](<Monolith>) стає надто складним і ненажерливим до ресурсів, найпростіший і дурний вихід із проблеми - розгорнути кожен із його компонентних модулів на окремому виділеному апаратному забезпеченні\. Отримані сервіси все ще комунікують синхронно й підлягають ефекту доміно під час відмови\. Таку архітектуру можна розглядати як \(сподіваємося\) проміжну структуру в переході до незалежніших і стабільніших керованих подіями [*Services*](<Services>) \(або [*Cells*](<Hexagonal Architecture#cell-cluster-domain>)\)\.

<a id="enterprise-soa"></a>

### Enterprise SOA

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Enterprise%20SOA.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Enterprise%20SOA.png" alt="Enterprise Service Bus з'єднує багатошарові сегментовані підсистеми, кожна з яких використовує власний протокол." loading="lazy" width=100%/>
</a>
</div>

Кілька систем [*Services*](<Services>), кожна з яких має [*API Gateway*](<Orchestrator#api-gateway>) і іноді [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>), інтегруються, створюючи нові перехресні з'єднання\. Значна частина оркестраційної логіки вилучається з *API Gateways* і повторно реалізується в [*оркеструвальному*](<Orchestrator>) [*Middleware*](<Middleware>) під назвою [*Enterprise Service Bus*](<Orchestrator#enterprise-service-bus-esb>) \(*ESB*\)\. Цей варіант дає швидку й лише помірно інтрузивну інтеграцію \(бо не потрібні зміни в сервісах, які реалізують основну масу бізнес\-логіки\), але єдиний [оркеструвальний](<Orchestration>) компонент \(*ESB*\) часто стає вузьким місцем для майбутньої розробки системи через свій розмір і складність\. Імовірно, якби оркестрація була інкапсульована в окремих *API Gateways*, із системою було б легше працювати \(що робить те, що зараз [маркетується WSO2](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md) як [*Cell\-Based Architecture*](<Hierarchy#in-depth-hierarchy-cell-based-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services>)\)\.

Шари *SOA*:

- *Business Process* \(*Task*\) - визначення сценаріїв використання для одного бізнес\-відділу, подібно до шару *API Gateways* у [*BFF*](<Backends for Frontends (BFF)>)\.
- *Services* \(*Enterprise*, *Entity*\) - реалізація бізнес\-логіки піддомену, яку використовують *задачі*\.
- *Components* \(*Application* & *Infrastructure*, *Utility*\) - зовнішні бібліотеки та внутрішні утиліти, спроєктовані для спільного використання шаром *сервісів*\.


<a id="domain-oriented-microservice-architecture-doma"></a>

### Domain\-Oriented Microservice Architecture \(DOMA\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/DOMA.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/DOMA.png" alt="Є п'ять шарів: сегментовані шлюзи, сегментована презентація, сегментований продукт із cells, сегментований business із cells і монолітна інфраструктура." loading="lazy" width=100%/>
</a>
</div>

Величезний бізнес може будувати *SOA* з [*Cells*](<Hexagonal Architecture#cell-cluster-domain>) \(званих *Domains*\) замість простих [*Services*](<Services>)\. Це значно спрощує:

- адміністрування \(через зменшення кількості компонентів на системному рівні: Uber [упакував](https://www.uber.com/blog/microservice-architecture/) 2200 [*Microservices*](<Services#microservices>) у 70 *Domains*\),
- рефакторинг окремих підсистем \(ізольованих за [*Cell Gateways*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>)\),
- розробку бізнес\-логіки \(бо програмістам потрібно вивчати набагато менше інтерфейсів компонентів, на які вони покладаються\)\.


Uber *DOMA* також [інтенсивно використовує](https://www.uber.com/blog/microservice-architecture/) [*Ambassador Plugins*](<Plugins#ambassador-plugin-logic-extension>), які програмісти з команди клієнтського сервісу розробляють для сервісів, на які покладаються\. Це дає cross\-*Domain* налаштування \(ін'єкцію бізнес\-логіки з іншої *Cell*\) поведінки сервісу без виконання \(повільних\) міжсервісних викликів\.

<a id="misapplied-automotive-soa"></a>

### \(misapplied\) [Automotive SOA](<Microkernel#autosar-classic-platform>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/SOA%20-%20AUTOSAR.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/SOA%20-%20AUTOSAR.png" alt="Користувацькі застосунки працюють поверх загальносистемної Virtual Functional Bus, яка комунікує з різними сервісами, що працюють на різних чипах у системі." loading="lazy" width=100%/>
</a>
</div>

*Automotive* architectures маркетуються як *SOA*, але старий [*AUTOSAR Classic*](<Microkernel#autosar-classic-platform>) більше схожий на [*Microkernel*](<Microkernel>) \(який справді подібний до двошарової *SOA* з [*ESB*](<Orchestrator#enterprise-service-bus-esb>)\), тоді як новіші системні діаграми нагадують [*Hierarchy*](<Hierarchy>)\. Тому їх розглянуто у відповідних розділах\.

<a id="nanoservices"></a>

### Nanoservices

Здається, деякі прихильники [*Nanoservices*](<Services#single-function-faas-nanoservices>) [сприймають їх](https://medium.com/@ido.vapner/unlocking-the-power-of-nano-services-a-new-era-in-microservices-architecture-22647ea36f22) як нову версію *SOA* - зі старою доброю обіцянкою повторно використовуваних компонентів\. Однак, оскільки ця обіцянка жалюгідно провалювалася ще з давніх днів OOP, не дивно, що [на практиці](https://increment.com/software-architecture/the-rise-of-nanoservices/) *Nanoservices* натомість використовують для побудови [*Pipelines*](<Pipeline>) з мінімальним або нульовим повторним використанням\.

<a id="evolutions"></a>

## Еволюції

*SOA* страждає від надмірного повторного використання і фрагментації\. Щоб це виправити, передусім кожен сервіс шару *компонентів* \([*утиліт*](<Layers#generic-code-libraries-and-utilities>)\) слід продублювати:

- У кожен *сервіс*, який його використовує, даючи розробникам бізнес\-логіки повний контроль над усім кодом, який вони використовують\. Тепер їм доведеться підтримувати кілька проєктів самостійно \(замість просити інші команди змінювати їхні компоненти\)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/SOA%20-%201.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/SOA%20-%201.png" alt="Спільні компоненти реплікуються в сервіси, які їх використовують." loading="lazy" width=100%/>
</a>
</div>

- Або в [*Sidecars*](<Proxy#on-the-system-side-sidecar>), якщо ви використовуєте [*Service Mesh*](<Mesh#service-mesh>), що дає значно менше мережевих переходів \(отже, нижчу затримку\) під час обробки запиту, але зберігає міжкомандні залежності\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/SOA%20-%202.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/SOA%20-%202.png" alt="Спільні компоненти реплікуються в sidecars." loading="lazy" width=100%/>
</a>
</div>

Це прибирає найбільшу й найочевиднішу частину фрагментації, змушуючи [*ESB*](<Orchestrator#enterprise-service-bus-esb>) \(якщо ви його використовуєте\) [*оркеструвати*](<Orchestration>) лише шар *entity*\.

Після цього можна розібратися з рештою оркестрації\. Ідея полягає в тому, щоб перемістити оркестраційну логіку з *ESB* в явний шар [*Orchestrators*](<Orchestrator>):

- Або монолітний *Orchestrator* поверх усіх сервісів\.
- Або [*Backends for Frontends*](<Backends for Frontends (BFF)>) з *Orchestrator* на кожен тип клієнта \(відділ підприємства\), якщо кожен клієнт використовує більшість сервісів\.
- Або перейти до [*Cells*](<Hexagonal Architecture#cell-cluster-domain>) з *Orchestrator* на кожен піддомен, якщо ваші клієнти прив'язані до піддоменів\.
- Або комбінація наведеного вище\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/SOA%20-%203.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/SOA%20-%203.png" alt="Діаграми Services з оркестратором, Backends for Frontends і Cell-Based Architecture." loading="lazy" width=100%/>
</a>
</div>

Ще один крок - розпакування [*Middleware*](<Middleware>), який підтримує кілька протоколів через [*Adapters*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>):

- Якщо у вас є [*Service Mesh*](<Mesh#service-mesh>), *Adapter* можна помістити в [*Sidecar*](<Proxy#on-the-system-side-sidecar>)\.
- Інакше є варіант [*ієрархічного Middleware*](<Hierarchy#bottom-up-hierarchy-bus-of-buses-network-of-networks>) \(*Bus of Buses*\), якщо тісно пов'язані компоненти мають спільні протоколи\.


Утім, еволюція [*Middleware*](<Middleware>) може не принести реальної користі, крім повного вилучення [*ESB*](<Orchestrator#enterprise-service-bus-esb>), що може бути не так уже й погано, якщо ним не зловживають\.

У будь\-якому разі багато еволюцій, імовірно, будуть дуже дорогими, тому має сенс проводити деякі з них поступово через різновид [strangler fig approach](https://martinfowler.com/bliki/StranglerFigApplication.html)\. Або дати архітектурі жити й померти такою, якою вона є\.

<a id="summary"></a>

## Підсумок

*Service\-Oriented Architecture* ділить кожен із шарів *інтеграції*, *домену* і *утиліт* на спільні сервіси\. Надмірна фрагментація й повторне використання погіршують продуктивність і швидкість розробки\. Попри це, відомо, що величезні проєкти виживають із цією архітектурою\.

| \<\< [Backends for Frontends \(BFF\)](<Backends for Frontends (BFF)>) | ^ [Фрагментовані метапатерни](<Fragmented metapatterns>) ^ | [Hierarchy](<Hierarchy>) \>\> |
| --- | --- | --- |
