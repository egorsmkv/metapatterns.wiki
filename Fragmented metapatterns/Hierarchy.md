<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Hierarchy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Hierarchy.png" alt="Діаграма Hierarchy у координатах абстрактність-піддомен-шардинг." loading="lazy" width=100%/>
</a>
</div>

*Командуй і завойовуй\.* Побудуйте дерево відповідальностей\.

<ins>Структура:</ins> Дерево компонентів\.

<ins>Тип:</ins> Топологія системи або компонент розширення\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Дуже добре роз'єднує логіку | Глобальні сценарії використання може бути важко налагоджувати |
| Підтримує кілька команд розробки й технологій | Погана затримка для глобальних сценаріїв використання |
| Компоненти можуть відрізнятися якостями | Операційна складність |
| Низькорівневі компоненти легко замінювати | Повільний старт проєкту |
| Обмежена відмовостійкість |  |

<ins>Посилання:</ins> Жодного доброго, яке я знаю\.

Хоча ієрархічна декомпозиція застосовна не до кожного домену, вона, мабуть, є найкращим способом розподілити відповідальності між компонентами\. Вона обмежує зв'язки \(а отже, кількість інтерфейсів і контрактів, які потрібно пам'ятати\) кожного компонента його батьком і кількома дітьми, дозволяючи будувати складні \(і навіть заплутані\) системи простим способом\. Ієрархічна структура дуже гнучка, бо має [кілька шарів непрямої взаємодії](https://en.wikipedia.org/wiki/Fundamental_theorem_of_software_engineering) \(і часто поліморфізм\), що робить додавання, заміну або [stubbing/mocking](https://stackoverflow.com/questions/3459287/whats-the-difference-between-a-mock-stub) листових компонентів тривіальними\. Вона також досить відмовостійка, оскільки окремі піддерева працюють незалежно\.

Ця архітектура не повсюдна, бо мало доменів є справді ієрархічними\. Її висока фрагментація призводить до збільшеної затримки й поганого досвіду налагодження\. Крім того, інтерфейси компонентів потрібно проєктувати заздалегідь, і їх важко змінювати\.

<a id="performance"></a>

### Продуктивність

Жоден вид розподіленої ієрархії не дружній до затримки, бо багато сценаріїв використання залучають кілька мережевих переходів\. Що менше шарів ієрархії бере участь у задачі, то краща її продуктивність\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Hierarchy%20-%20speed.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Hierarchy%20-%20speed.png" alt="Порівняння затримки для ухвалення рішень на різних рівнях hierarchy." loading="lazy" width=100%/>
</a>
</div>

Підтримка високої пропускної здатності зазвичай вимагає розгортання кількох екземплярів кореневого компонента, що неможливо, якщо він зберігає стан \(у [*системах керування*](<Four kinds of software#control-real-time-hardware-input>)\) і стан не можна розділити на [*Shards*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>)\. Наведені нижче прийоми можуть допомогти розвантажити root:

- *Aggregation* \(уперше зустрінута в [*Layers*](<Layers>)\): вузол hierarchy збирає звіти від своїх дітей, агрегує їх в один пакет і надсилає агреговані дані вгору до свого parent\. Це значно зменшує трафік до root у великих мережах [IIoT](https://en.wikipedia.org/wiki/Industrial_internet_of_things)\.
- *Delegation* \(нагадує strategy injection і batching для [*Layers*](<Layers>)\): вузол має намагатися обробляти всі низькорівневі деталі комунікації зі своїми дітьми без консультацій із батьківським вузлом\. Для [системи керування](<Four kinds of software#control-real-time-hardware-input>) це означає, що її вузли середнього рівня мають реалізовувати цикли керування для більшості вхідних подій\. Для [системи обробки](<Four kinds of software#computational-single-run-user-input>) це означає, що її вузли середнього рівня мають виставляти грубозернисті інтерфейси своїм батькам, перекладаючи кожен виклик методу API у кілька викликів до дочірніх вузлів\.
- *Direct communication channels* \(раніше описані для [*Orchestrator*](<Orchestrator>)\): якщо вузли нижнього рівня мають обмінюватися даними, їхня комунікація не завжди має проходити через вузли вищого рівня\. Натомість вони можуть домовитися про прямий зв'язок \(відкрити сокет\), що обходить root of the hierarchy\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Hierarchy%20-%20optimizations.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Hierarchy%20-%20optimizations.png" alt="Aggregation даних у вузлах середнього рівня; автономне ухвалення рішень у вузлах середнього рівня; пряма комунікація між вузлами нижнього рівня hierarchy." loading="lazy" width=100%/>
</a>
</div>

<a id="dependencies"></a>

### Залежності

Parent node зазвичай визначає один \(для поліморфних дітей\) або більше \(інакше\) [*SPI*](https://en.wikipedia.org/wiki/Service_provider_interface), які реалізують його child nodes\. Інтерфейси розміщуються на боці parent, бо вузли нижнього рівня схильні бути менш стабільними \(часто додають нові їхні типи й замінюють старі\), тому ми не хочемо, щоб наша головна бізнес\-логіка залежала від них\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Hierarchy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Hierarchy.png" alt="У Hierarchy дочірній компонент залежить від SPI свого батьківського компонента. Якщо дочірні компоненти поліморфні, їхній батьківський компонент має один SPI." loading="lazy" width=100%/>
</a>
</div>

<a id="applicability"></a>

### Застосовність

*Hierarchy* <ins>пасує</ins> до:

- *Великих і величезних проєктів\.* Природний поділ і за рівнем абстрактності, і за субдоменом дає змогу використовувати менші модулі, в ідеалі з інтуїтивними інтерфейсами\. API, які кожна команда має вивчити, обмежені лише кількома, з якими її компонент взаємодіє напряму\.
- *Систем апаратних пристроїв\.* Реальні системи [IIoT](https://en.wikipedia.org/wiki/Industrial_internet_of_things) можуть використовувати ієрархію контролерів, щоб виграти від автономного ухвалення рішень і агрегації даних\.
- *Налаштування\.* Деревоподібна структура дає можливості для легкого налаштування\. Середня за розміром ієрархічна система може інтегрувати сотні листових типів\.
- *Живучості\.* Розподілена ієрархія зберігає обмежену функціональність навіть за відмови кількох своїх вузлів\.


*Hierarchy* <ins>провалюється</ins> з:

- *Згуртованими доменами\.* Горизонтальні взаємодії \(між вузлами, що належать одному шару\) роздувають інтерфейси, бо мають проходити через батьківські вузли\.
- *Швидким стартом\.* Знайти \(і перевірити\) добру ієрархічну доменну модель може бути важко, якщо взагалі можливо\. Налагодження початкової реалізації також не буде легким\.
- *Низькою затримкою\.* Загальносистемні сценарії залучають багато міжкомпонентних взаємодій, повільних у розподілених системах\.


<a id="relations"></a>

### Відносини

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Hierarchy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Hierarchy.png" alt="Діаграми Orchestrator of Orchestrators, Middleware of Middlewares і Services of Services." loading="lazy" width=100%/>
</a>
</div>

*Hierarchy*:

- Може застосовуватися до [*Orchestrator*](<Orchestrator>)*,* [*Middleware*](<Middleware>) або [*Services*](<Services>)\.


<a id="variants-by-structure-may-vary-per-node"></a>

## Варіанти за структурою \(можуть відрізнятися для кожного вузла\)

*Hierarchy* має різні форми, бо це радше підхід до дизайну, ніж готовий до використання патерн:

<a id="polymorphic-children"></a>

### Поліморфні діти

Усі керовані дочірні вузли виставляють той самий інтерфейс і контракт\. Це зазвичай спрощує реалізацію батьківського вузла і нагадує успадкування в OOD\.

Приклад: система пожежної сигналізації може трактувати всі свої датчики вогню як однакові пристрої, хоча реальне апаратне забезпечення походить від багатьох виробників\.

<a id="functionally-distinct-children"></a>

### Функціонально різні діти

Керівний вузол знає про кілька видів дітей, що відрізняються API та контрактами, як і при композиції в OOD\.

Приклад: логіці охоронної сигналізації може знадобитися розрізняти інфрачервоні датчики, на які впливають коти, і здебільшого захищені від котів датчики розбиття скла\.

<a id="variants-by-direction"></a>

## Варіанти за напрямком

*Hierarchy* може мати root [угорі](#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc) \(клієнтський бік\), [унизу](#bottom-up-hierarchy-bus-of-buses-network-of-networks) \(глибока інфраструктура\) або [не мати root взагалі](#in-depth-hierarchy-cell-based-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services) \(рекурсивна композиція\):

<a id="top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc"></a>

### Top\-Down Hierarchy: [Orchestrator](<Orchestrator>) of Orchestrators, Presentation\-Abstraction\-Control \(PAC\), Hierarchical [Model\-View\-Controller](<Hexagonal Architecture#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine>) \(HMVC\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Hierarchy%20-%20Top-down.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Hierarchy%20-%20Top-down.png" alt="Один компонент викликає два компоненти в шарі під ним, кожен із яких викликає два або три листові компоненти нижнього рівня." loading="lazy" width=100%/>
</a>
</div>

У найпоширенішому випадку *Hierarchy* застосовується до бізнес\-логіки, щоб побудувати шарувату систему, яка росте з одного узагальненого root високого рівня у рій спеціалізованих частин нижнього рівня\. Найочевидніші застосування - парсери протоколів, дерева рішень, [IIoT](https://en.wikipedia.org/wiki/Industrial_internet_of_things) \(наприклад, система пожежної сигналізації будівлі\) і [сучасні автомобільні](https://semiengineering.com/managing-todays-advanced-vehicle-networks-design-challenges/) мережі\. Marketplace, що дозволяє налаштовувані алгоритми пошуку й маркетингу в кожній категорії товарів, також може працювати на ієрархії сервісів, специфічних для категорій\.

[*Presentation\-Abstraction\-Control*](https://en.wikipedia.org/wiki/Presentation%E2%80%93abstraction%E2%80%93control) \(*PAC*\) \[[POSA1](<Books referenced#posa1>), [POSA4](<Books referenced#posa4>)\] застосовує *Top\-Down Hierarchy* до користувацького застосунку, надаючи кожному з отриманих [*layered*](<Layers>) вузлів власний віджет \(*presentation*\) на UI screen \(який є *presentation* root node\)\. *Controls* відповідають за комунікацію між вузлами й [інтеграційну логіку](<Layers#application-use-cases-or-integration>), тоді як [доменна логіка](<Layers#domain-business-rules-or-model>) і дані розміщені в *abstractions*\.

[*Hierarchical Model\-View\-Controller*](https://herbertograca.com/2017/08/17/mvc-and-its-variants/#hierarchical-model-view-controller) \(*HMVC*\) схожий, але його views мають прямий доступ до models, як у [*MVC*](<Hexagonal Architecture#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine>), і кожна model синхронізується з глобальними даними\. Цей патерн [використовувався](https://web.archive.org/web/20060319064042/http://www.javaworld.com/javaworld/jw-09-2000/jw-0908-letters.html) у [rich clients](https://en.wikipedia.org/wiki/Rich_client)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PAC.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/PAC.png" alt="І Presentation-Abstraction-Control, і Hierarchical Model-View-Controller є top-down hierarchies із трьохкомпонентними вузлами, які у другому патерні спільно використовують базу даних." loading="lazy" width=100%/>
</a>
</div>

<a id="bottom-up-hierarchy-bus-of-buses-network-of-networks"></a>

### Bottom\-Up Hierarchy: [Bus](<Middleware#message-bus>) of Buses, Network of Networks

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Hierarchy%20-%20Bottom-up.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Hierarchy%20-%20Bottom-up.png" alt="Integration middleware з'єднує middlewares двох систем." loading="lazy" width=100%/>
</a>
</div>

Інші випадки потребують побудови спільної основи для взаємної комунікації між кількома мережами, які відрізняються протоколами \(а можливо, і апаратним забезпеченням\)\. Root такої *Hierarchy* - це [*Middleware*](<Middleware>), достатньо узагальнений і потужний, щоб покрити потреби всіх спеціалізованих мереж, які він з'єднує\.

Приклад: [Automotive networks](https://www.mdpi.com/1424-8220/21/23/7917), інтеграція корпоративних мереж, [Інтернет](https://en.wikipedia.org/wiki/Internet_service_provider)\.

<a id="in-depth-hierarchy-cell-based-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services"></a>

### In\-Depth Hierarchy: [Cell](<Hexagonal Architecture#cell-cluster-domain>)\-Based \(Microservice\) Architecture \(WSO2 version\), Segmented Microservice Architecture, [Services](<Services>) of Services, Clusters of Services

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Cell-Based%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/Cell-Based%20Architecture.png" alt="Cells різних видів комунікують одна з одною через cell gateways." loading="lazy" width=100%/>
</a>
</div>

Коли кілька [*services*](<Services>) у системі виростають великими, у деяких випадках можна поділити кожен із них на *subservices*\. Кожна група отриманих subservices \(відома як [*Cell*](<Hexagonal Architecture#cell-cluster-domain>), [*Domain*](https://www.uber.com/blog/microservice-architecture/) або *Cluster* \[[DEDS](<Books referenced#deds>)\]\) зазвичай реалізує *bounded context* \[[DDD](<Books referenced#ddd>)\]\. Вона прихована за власним [*Cell Gateway*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) і може навіть використовувати власний [*Middleware*](<Middleware>)\. Subservices *Cell* можуть [*спільно використовувати database*](<Shared Repository>) і розгортатися як єдина одиниця\. Це тримає інтеграційну складність системи \(довжину її API та кількість одиниць розгортання\) розумною, водночас масштабуючи розробку між багатьма командами, кожна з яких володіє сервісом\. Якщо кожен екземпляр *Cell* володіє [*shard*](<Shards>) своєї бази даних, система [стає стабільнішою](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/what-is-a-cell-based-architecture.html), бо немає єдиної точки відмови \(крім [*Load Balancer*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) під назвою *Cell Router*\)\. Ще одна перевага в тому, що *Cells* можна розгортати в регіональних датацентрах, щоб поліпшити локальність для користувачів системи\. Однак це, імовірно, спричинить трафік синхронізації даних між датацентрами\.

[*Cell\-Based Architecture*](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md) \([*Segmented Microservice Architecture*](https://github.com/wso2/reference-architecture/blob/master/api-driven-microservice-architecture.md)\) можна розглядати як комбінацію *Orchestrator of Orchestrators* і *Bus of Buses*, де subservices є листовими вузлами обох *hierarchies*, а [*API Gateways*](<Proxy#api-gateway>) *Cells* - їхніми внутрішніми вузлами\.

Uber [скомпактував](https://www.uber.com/blog/microservice-architecture/) 2200 [*Microservices*](<Services#microservices>) у 70 *Cells*, організованих у [*SOA*](<Service-Oriented Architecture (SOA)>)\-style [*Layers*](<Layers>) під назвою [*Domain\-Oriented Microservice Architecture*](<Service-Oriented Architecture (SOA)#domain-oriented-microservice-architecture-doma>)\.

<a id="evolutions"></a>

## Еволюції

- Верхній компонент *Top\-Down Hierarchy* можна розділити на [*Backends for Frontends*](<Backends for Frontends (BFF)>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Hierarchy%20-%201.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/Hierarchy%20-%201.png" alt="Верхній шар top-down hierarchy поділено на Backends for Frontends." loading="lazy" width=100%/>
</a>
</div>

<a id="summary"></a>

## Підсумок

*Hierarchy* пасує проєкту будь\-якого розміру, бо рівномірно розподіляє складність між багатьма компонентами системи\. Однак вона має недоліки в продуктивності, налагоджуваності та операційній складності\. Ба більше, дуже мало доменів дозволяють безшовно застосувати цю архітектуру\.

| \<\< [Service\-Oriented Architecture \(SOA\)](<Service-Oriented Architecture (SOA)>) | ^ [Фрагментовані метапатерни](<Fragmented metapatterns>) ^ | [Метапатерни реалізації](<Implementation metapatterns>) \>\> |
| --- | --- | --- |
