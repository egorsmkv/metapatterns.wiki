Спільна база даних — найбільший гріх, коли ви архітектурно проєктуєте [*Microservices*](<Services#microservices>), але [*Space\-Based Architecture*](<Sandwich#space-based-architecture>) побудована навколо спільних даних\. Як ці підходи співіснують? Чи мають *Microservices* якийсь сенс, якщо відверте порушення їхніх правил усе одно приводить до успішних проєктів?

Інший програмістський парадокс дає підказку\. Був C\. Потім з'явився C\+\+, щоб убити C\. Потім ми отримали Rust, щоб убити C\+\+\. Тепер маємо C, C\+\+ і Rust, і всі вони живі та бадьорі\.

<a id="technologies-are-specialized"></a>

## Технології спеціалізовані

Коли з'являється нова технологія, вона має показати свою перевагу над наявними зрілими методами\. У більшості випадків це досягається спеціалізацією\. Чи автомобіль кращий за віслюка? Залежить\. Мабуть, так, коли є добрі дороги, багато пального і запчастин\. Автомобіль вузько спеціалізований, тому одні сфери успішно перейшли на автомобілі, а інші досі покладаються на віслюків\.

Те саме справедливо для мов програмування й архітектур\. C добрий, коли ви працюєте близько до апаратного забезпечення і потребуєте повного контролю над усім, що відбувається в системі\. C\+\+ добре підходить для поділу бізнес-логіки, але втратив простоту свого попередника\. Rust, імовірно, проявить себе в комунікаційних бібліотеках, які часто стають ціллю хакерів, хоча його широкого впровадження ми ще не побачили\. Отже, корисність \(і вибір\) інструмента або мови програмування залежить від обставин\.

Звернімо увагу на типовий код\. Він часто змішує:

- *Об'єктно-орієнтоване* програмування, яке ділить застосунок на дерево частин, що слабко взаємодіють\.
- *Функціональне* програмування, де вихід однієї функції стає входом іншої, включно з [ланцюжком методів](https://en.wikipedia.org/wiki/Method_chaining)\.
- *Процедурне* програмування, де кілька функцій звертаються до того самого набору даних; це також трапляється всередині класів, чиї численні методи працюють із приватними членами даних\.


Кожна [парадигма програмування](https://en.wikipedia.org/wiki/Programming_paradigm) пасує до власного типу задач\. Ба більше, ті самі три підходи знову з'являються на рівні системи:

<a id="object-oriented-centralized-shared-nothing-paradigm-orchestration"></a>

## Об'єктно-орієнтована \(централізована, shared nothing\) парадигма — оркестрація

Майже кожен програмний проєкт надто складний, щоб програміст міг утримати в голові всі деталі його вимог і реалізації\. Попри це, ці деталі потрібно записати й запустити як код\.

Старий добрий вихід із цієї проблеми називається [*розділяй і володарюй*](https://en.wikipedia.org/wiki/Divide-and-conquer_algorithm)\. Глобальна задача ділиться на кілька підзадач, і кожна підзадача знову й знову ділиться далі — доки отримані частини або не стають достатньо простими для прямого розв'язання, або [надто заплутаними](<Modules and complexity>) для подальшого поділу\. По суті, нам потрібно розділити *керування*, *логіку* й *дані* нашого домену в єдину ієрархію компонентів помірного розміру\.

Ми багато чули про те, що *логіку й дані* слід тримати разом: об'єкт \(або актор, або модуль, або сервіс — як би ви це не називали\) має володіти своїми даними, щоб гарантувати їхню узгодженість і приховати складність внутрішнього устрою компонента від його користувачів\. Якщо інкапсуляцію даних об'єкта порушено, код об'єкта не може ні довіряти цим даним, ні реструктуризувати їх\. З іншого боку, якщо дані прив'язані до логіки, яка з ними працює, усе разом стає корисною чорною скринькою, в яку не потрібно заглядати, щоб нею користуватися\.

Додавання *керування* до цієї суміші тонше, але не менш важливе за описану вище інкапсуляцію\. Якщо об'єкт наказує іншій сутності щось зробити, він має отримати результат делегованої дії, щоб знати, як продовжити власну задачу\. Повернення керування після виконання дії дає змогу відокремити високорівневу наглядову \(оркестраційну, інтеграційну\) логіку від низькорівневих алгоритмів, якими вона керує, додаючи структурі глибини\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Paradigms%20-%20Object-oriented.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Paradigms%20-%20Object-oriented.png" alt="Діаграма об'єктно-орієнтованої системи, побудованої через композицію." loading="lazy" width=100%/>
</a>
</div>

Здатність працювати зі складними доменами, зводячи ціле до самодостатніх частин, робить об'єктно-орієнтований дизайн повсюдним\. Коли цю парадигму застосовують до розподілених систем, вона породжує [*Microservices*](<Services#microservices>), [*Orchestrated Services*](<Orchestrator>) і [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Paradigms%20-%20Object-oriented%20-%20Variants.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Paradigms%20-%20Object-oriented%20-%20Variants.png" alt="Діаграми: Microservices, Orchestrated Services і Service-Oriented Architecture." loading="lazy" width=100%/>
</a>
</div>

<a id="functional-decentralized-streaming-paradigm-choreography"></a>

## Функціональна \(децентралізована, потокова\) парадигма — хореографія

Іноді вам не потрібен такий рівень точного налаштування поведінки системи, яку ви будуєте: вона працює як [конвеєрна лінія](https://en.wikipedia.org/wiki/Assembly_line) з високою пропускною здатністю й малою варіативністю\. Її логіка складається з кроків, схожих на робочі станції вздовж [стрічкового конвеєра](https://en.wikipedia.org/wiki/Conveyor_belt), через який течуть однаково структуровані частини даних, так само як товари на стрічці\. У такому разі контролювати майже нічого: якщо елемент добрий, він іде далі, інакше просто випадає з лінії\. Тут *керування* міститься в графі зв'язків*,* [доменна *логіка*](<Layers#domain-business-rules-or-model>) поділена, а *дані* копіюються між компонентами\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Paradigms%20-%20Functional.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Paradigms%20-%20Functional.png" alt="Діаграма конвеєра з компонентами, що реалізують кроки обробки даних." loading="lazy" width=100%/>
</a>
</div>

Функціональний або конвеєрний дизайн відомий своєю простотою й високою продуктивністю, бо більшість кроків обробки можна масштабувати\. Однак його прямолінійне застосування не має глибини, потрібної для роботи зі складними процесами, які перетворилися б на павутину зв'язків між сотнями функцій на одному рівні дизайну\. Він також неефективний для систем у стилі choose-your-own-adventure \([*керування*](<Four kinds of software#control-real-time-hardware-input>)\), де знадобилося б забагато надто коротких конвеєрів, що нівелювало б переваги парадигми\. І це може бути неправильний інструмент для малих змін у великих наборах даних, бо вам, імовірно, доведеться копіювати весь набір даних між складовими функціями\.

У розподілених системах функціональна парадигма маскується як [*Choreographed Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>), [*Data Mesh*](<Pipeline#data-mesh>) і різні [пакетні або потокові](<Pipeline#variants-by-scheduling>) обробні [*Pipelines*](<Pipeline#pipes-and-filters-workflow-system>) \[[DDIA](<Books referenced#ddia>)\]\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Paradigms%20-%20Functional%20-%20Variants.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Paradigms%20-%20Functional%20-%20Variants.png" alt="Діаграми Event-Driven Architecture і Data Mesh." loading="lazy" width=100%/>
</a>
</div>

<a id="procedural-data-centric-paradigm-shared-data"></a>

## Процедурна \(орієнтована на дані\) парадигма — спільні дані

Останній підхід — інтеграція через дані\. Є випадки, коли доменні дані й бізнес-логіка відрізняються за структурою: ви не можете поділити проєкт на об'єкти, бо кожна з багатьох частин його логіки має звертатися до кількох \(на перший погляд непов'язаних\) частин його даних\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Paradigms%20-%20Data-centric.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Paradigms%20-%20Data-centric.png" alt="Діаграма процедурної системи, де логіка й дані утворюють незалежні ієрархії." loading="lazy" width=100%/>
</a>
</div>

В орієнтованій на дані парадигмі *логіка* й *дані* структуруються незалежно\. У процедурному програмуванні, як і в об'єктно-орієнтованій парадигмі, *керування* реалізоване всередині логіки, що робить шар логіки ієрархічним \([*оркестрованим*](<Orchestration>)\)\. Інший, значно менш поширений, варіант покладається на [*Observer*](https://refactoring.guru/design-patterns/observer) \[[GoF](<Books referenced#gof>)\], щоб надавати сповіщення про зміну даних, у результаті чого прикладна логіка стає децентралізованою \([*хореографованою*](<Choreography>)\):

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Paradigms%20-%20Data-centric%20-%20Notifications.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Paradigms%20-%20Data-centric%20-%20Notifications.png" alt="Компоненти орієнтованої на дані системи покладаються на сповіщення про зміну даних." loading="lazy" width=100%/>
</a>
</div>

Орієнтований на дані підхід добре працює для проєктів середнього розміру зі стабільною моделлю даних \(наприклад, бронювання місць у потягах або гра в шахи\)\. Найвідоміші розподілені архітектури, орієнтовані на дані, включають [*Services with a Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) і [*Space\-Based Architecture*](<Sandwich#space-based-architecture>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Paradigms%20-%20Data-centric%20-%20Variants.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Paradigms%20-%20Data-centric%20-%20Variants.png" alt="Діаграми для Services зі спільною базою даних і Space-Based Architecture." loading="lazy" width=100%/>
</a>
</div>

<a id="composite-cases"></a>

## Складені випадки

Три парадигми програмування зазвичай співпрацюють:

- Звичайний клас є об'єктно-орієнтованим зовні, але процедурним усередині: кожен із його методів може звертатися до будь-якого приватного члена даних\. Крім того, код усередині методів може ланцюжити виклики функцій, локально застосовуючи функціональну парадигму\.
- [*Cell\-Based Architecture*](<Hierarchy#in-depth-hierarchy-cell-based-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services>) зазвичай використовує [*хореографію*](<Choreography>) \(pub/sub\) між [*Cells*](<Hexagonal Architecture#cell-cluster-domain>) і [*оркестрацію*](<Orchestration>) або комунікацію через [*спільну базу даних*](<Shared data>) усередині них \[[DEDS](<Books referenced#deds>)\]\.
- Система [*Services*](<Services>) \(або [*Space\-Based Architecture*](<Sandwich#space-based-architecture>)\) може інтегруватися через [*Orchestrator*](<Orchestrator>) і [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) \(або *processing grid* і [*data grid*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>) відповідно\), див\. [*Sandwich*](<Sandwich>)\.


<a id="reality-is-more-complex"></a>

## Реальність складніша

Ми розглянули кілька випадків, прямо підтриманих поширеними мовами програмування\. Однак існує велика кількість можливих комбінацій \(принаймні\) таких вимірів, кожна з яких утворює унікальну парадигму програмування:

- Синхронна \(виклики методів\) проти асинхронної \(обмін повідомленнями\), із близько пов'язаними:
  - Імперативна проти реактивної\.
  - Блокувальна проти неблокувальної\.
- Централізований \(оркестрований\) проти децентралізованого \(хореографованого\) потоку\.
- Спільні дані \(tuple space\) проти [shared nothing](https://en.wikipedia.org/wiki/Shared-nothing_architecture) \(обмін повідомленнями\)\.
- Команди \(актори\) проти сповіщень \(агенти\)\.
- Комунікація один-до-одного \(канали\) проти багато-до-одного \(поштові скриньки\) проти один-до-багатьох \(multicast\) проти багато-до-багатьох \(gossip\)\.


Деякі комбінації виглядають неможливими або непрактичними, інші вузько спеціалізовані й тому нечасті, а багато інших є буденними\. Обговорення всіх них потребувало б інсайтів від людей, які використовували їх на практиці, і для цього знадобилася б окрема книга\.

<a id="summary"></a>

## Підсумок

Ми розклали найпоширеніші парадигми програмування на їхні рушійні сили й показали, як ці сили формують розподілені архітектури:

- Об'єктно-орієнтована система покладається на ієрархічну декомпозицію складного домену, так само як це роблять [*SOA*](<Service-Oriented Architecture (SOA)>) і [*Orchestrated*](<Orchestrator>) *\(*[*Micro*](<Services#microservices>)*\-\)*[*Services*](<Services>)\.
- Функціональне програмування пропускає дані через послідовність трансформацій, і саме ця ідея лежить в основі [*Choreographed Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>) та [*Data Mesh*](<Pipeline#data-mesh>)\.
- Процедурний стиль дозволяє будь-якій частині логіки звертатися до всіх даних проєкту, нагадуючи [*Space\-Based Architecture*](<Sandwich#space-based-architecture>) і [*Services*](<Services>) *зі* [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>)\.


Тепер розгляньмо кожен із цих підходів докладно:

| \<\< [Організація комунікації](<Arranging communication>) | ^ [Організація комунікації](<Arranging communication>) ^ | [Оркестрація](<Orchestration>) \>\> |
| --- | --- | --- |
