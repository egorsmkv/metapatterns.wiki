Головний недолік \(і перевага\) [*Layers*](<Layers>) полягає в тому, що значна частина або вся бізнес\-логіка зберігається разом в одному чи двох компонентах\. Це дає легке налагодження й швидку розробку на початкових етапах проєкту, але сповільнює й ускладнює роботу, коли проєкт [зростає в розмірі](<Architecture and product life cycle#youth-development-of-features--fragmented-architectures>)\. Єдиний спосіб для зростаючого проєкту вижити й продовжувати розвиватися з розумною швидкістю — розділити його бізнес\-логіку на кілька менших, а отже менш [складних](<Modules and complexity>), компонентів, що відповідають піддоменам \(*обмеженим контекстам* \[[DDD](<Books referenced#ddd>)\]\)\. Є кілька варіантів такої зміни, застосовність яких залежить від домену:

- У [*Sandwich*](<Sandwich>) середній шар з основною бізнес\-логікою розділено на [*Services*](<Services>), тоді як верхній шар [*Orchestrator*](<Orchestrator>) і нижній шар [*база даних*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) залишаються незмінними для майбутніх еволюцій\.
- Іноді бізнес\-логіку можна представити як набір орієнтованих графів, що відомо як [*Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>)\.
- Якщо вам пощастить, ваш домен природно є [*Top\-Down Hierarchy*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>)\.


<a id="divide-the-domain-layer-into-services"></a>

## Розділити доменний шар на Services

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20Domain%20to%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20Domain%20to%20Services.png" alt="Доменний шар розділено на компоненти піддоменів, утворюючи Sandwich." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Sandwich](<Sandwich>) \([Layers](<Layers>), [Services](<Services>), [Shared Database](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) \([Shared Repository](<Shared Repository>)\), [Orchestrator](<Orchestrator>)\)\.

<ins>Ціль</ins>: зробити код простішим і дати кільком командам змогу ефективно працювати над проєктом\.

<ins>Передумова</ins>: низькорівнева бізнес\-логіка складається зі слабко зв'язаних піддоменів\.

Дуже часто домен системи складається зі слабо взаємодіючих *обмежених контекстів* \[[DDD](<Books referenced#ddd>)\]\. Вони інтегруються через високорівневі сценарії використання та/або [зв'язки в даних](<Shared data>)\. Для такої системи відносно легко розділити [доменну логіку](<Layers#domain-business-rules-or-model>) на *Services*, залишивши інтеграційний шар і шар даних спільними, що дає *Sandwich*\.

<ins>Переваги</ins>:

- Ви отримуєте кілька спеціалізованих команд розробки\.
- Найбільший і найскладніший фрагмент коду розділено на кілька менших компонентів\.
- З'являється більше гнучкості в розгортанні й масштабуванні\.


<ins>Недоліки</ins>:

- Майбутні зміни в загальній структурі домену буде важче реалізувати\.
- Загальносистемні сценарії використання стають дещо важчими для налагодження, бо охоплюють багато компонентів\.
- Продуктивність може погіршитися, якщо *Services* і *Orchestrator* стануть розподіленими\.


<ins>Подальші кроки</ins>:

- Продовжити, розділивши *Orchestrator* і *database*, що дасть [*Orchestrated Three\-Layered Services*](<Layered Services#orchestrated-three-layered-services>)\.
- Розділити *Orchestrator* \(за типом клієнта\) на [*Backends for Frontends*](<Backends for Frontends (BFF)>)\.
- Використати кілька баз даних у [*Polyglot Persistence*](<Polyglot Persistence>)\.
- Добре масштабуватися за допомогою [*Space\-Based Architecture*](<Mesh#space-based-architecture>)\.


<a id="build-an-event-driven-architecture-over-a-shared-database"></a>

## Побудувати Event\-Driven Architecture над Shared Database

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20to%20Event-Driven%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20to%20Event-Driven%20Architecture.png" alt="Бекенд поділено на конвеєр." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Event\-Driven Architecture](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>) \([Pipeline](<Pipeline>) \([Services](<Services>)\)\), [Shared Database](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) \([Shared Repository](<Shared Repository>)\)\.

<ins>Ціль</ins>: розплутати код, підтримати кілька команд, поліпшити масштабованість\.

<ins>Передумова</ins>: сценарії використання є послідовностями слабко зв'язаних грубозернистих кроків\.

Якщо ваша система має чітко визначений робочий процес для обробки кожного типу вхідного запиту, її можна розділити на кілька [*сервісів піддоменів*](<Services#whole-subdomain-sub-domain-services-macroservices>), кожен із яких містить кілька споріднених кроків багатьох сценаріїв використання\. Кожен сервіс підписується на входи від інших сервісів та/або клієнтів системи й публікує вихідні події\.

<ins>Переваги</ins>:

- Код розділено на значно менші \(і простіші\) сегменти\.
- Нові кроки або сценарії використання легко додавати, бо структура досить гнучка\.
- Ви відкриваєте шлях до кількох майже незалежних команд, по одній на сервіс\.
- Можна досягти гнучкого розгортання й масштабування, бо сервіси без стану, але для цього потрібне *Middleware*\.
- Архітектура природно підтримує відтворення подій як засіб відтворення помилок або тестування / бенчмаркінгу окремих компонентів\.
- Немає потреби в явному плануванні або синхронізації потоків\.


<ins>Недоліки</ins>:

- Систему загалом важко налагоджувати\.
- Вам доведеться жити з високою затримкою\.
- Можна отримати забагато компонентів, з'єднаних між собою забагатьма способами\.


<ins>Подальші кроки</ins>:

- Додати [*Middleware*](<Middleware>), що підтримує масштабування й відновлення після відмов\.
- Розділити *Shared Database* за піддоменом, отримавши [*Choreographed Two\-Layered Services*](<Layered Services#choreographed-two-layered-services>)\.
- Масштабуватися за допомогою [*Space\-Based Architecture*](<Mesh#space-based-architecture>)\.
- Винести логіку сценаріїв використання в [*Orchestrator*](<Orchestrator>)\.


<a id="build-a-top-down-hierarchy"></a>

## Побудувати Top\-Down Hierarchy

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Hierarchy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Hierarchy.png" alt="Нижні шари системи поділено, що дає hierarchy." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Top\-Down Hierarchy](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>) \([Hierarchy](<Hierarchy>)\)\.

<ins>Ціль</ins>: розплутати код, підтримати кілька команд, отримати дрібнозернисту масштабованість\.

<ins>Передумова</ins>: домен ієрархічний\.

Розділення нижніх шарів на незалежні компоненти з однаковими інтерфейсами спрощує керівний код і дозволяє керованим компонентам розгортатися, розроблятися й виконуватися незалежно один від одного\. В ідеалі компоненти середнього шару мають брати участь в ухваленні рішень, щоб найверхній компонент лишався відносно простим\.

<ins>Переваги</ins>:

- Hierarchy легко розробляти й підтримувати кількома командами\.
- Окремі компоненти просто змінювати або замінювати\.
- Компоненти масштабуються, розгортаються й виконуються незалежно\.
- Система досить відмовостійка\.


<ins>Недоліки</ins>:

- Потрібні час і навички, щоб визначити добрі інтерфейси\.
- Багато компонентів потрібно адмініструвати\.
- Затримка неоптимальна для загальносистемних сценаріїв використання\.


| \<\< [Еволюції Layers, що створюють більше шарів](<Evolutions of Layers that make more layers>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Еволюції Layers для поліпшення продуктивності](<Evolutions of Layers to improve performance>) \>\> |
| --- | --- | --- |
