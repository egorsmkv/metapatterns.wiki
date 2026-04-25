Кілька архітектурних патернів містять односпрямований потік даних — [*pipeline*](https://en.wikipedia.org/wiki/Pipeline_(software))\. Строго кажучи, кожен data packet у pipeline має:

- Рухатися системою тим самим *route* без loops\.
- Бути того самого *type*, утворюючи *data stream*\.
- Зберігати свою *identity* дорогою\.
- Зберігати *temporal order*: послідовність packets лишається тією самою в усьому pipeline\.


Дотримання всіх цих пунктів дає *Pipes and Filters* — одну з найстаріших відомих архітектур\. Але є й інші архітектури, що відкидають одну або кілька умов:

## [Pipes and Filters](<Pipeline#pipes-and-filters-workflow-system>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-PipesAndFilters.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-PipesAndFilters.png" alt="Pipes and Filters, де data stream починається з source, проходить кілька filters і завершується в sink." loading="lazy" width=100%/>
</a>
</div>

[*Pipes and Filters*](<Pipeline#pipes-and-filters-workflow-system>) — це покрокова [обробка data stream](<Four kinds of software#streaming-continuous-raw-data-input>)\. Кожен шматок data \(video frame, рядок text або database record\) проходить через усю систему\.

Цю архітектуру легко будувати, і вона має широкий спектр застосувань — від hardware до data analytics\. Хоча кожен pipeline спеціалізований для одного use case, новий часто можна зібрати з того самого набору generic components; цією навичкою майстерно володіють Linux admins через shell scripts\.

## [Choreographed Event\-Driven Architecture](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-EventDrivenArchitecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-EventDrivenArchitecture.png" alt="Приклад доставки parcels з різними pipelines для окремих parcels і trucks of parcels." loading="lazy" width=100%/>
</a>
</div>

Послаблення умов *type* і *identity* відкриває шлях до [*Choreographed Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>), у якій service публікує notifications про все, що робить і що може бути цікавим іншим services\. У такій системі:

- Є кілька типів events, що рухаються в різних напрямах, ніби кілька branched pipelines побудовано поверх одного набору services\.
- Service може aggregate кілька incoming events, щоб пізніше, коли виконається певна умова, опублікувати одну, на вигляд unrelated, event\. Наприклад, warehouse delivery збирає individual orders, доки не набере truckload або доки не настане вечір і нові orders більше не приймаються\.


Ця архітектура покриває значно складніші use cases, ніж [*Pipes and Filters*](<Pipeline#pipes-and-filters-workflow-system>), бо в системі присутні кілька pipelines і тому що processing an event може мати loosely related consequences \(як із parcel і truck\)\.

## [Command Query Responsibility Segregation](<Layered Services#command-query-responsibility-segregation-cqrs>) \(CQRS\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-CQRS.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-CQRS.png" alt="У CQRS data проходить через pipeline, утворений command backend, OLTP database, OLAP database і query backend." loading="lazy" width=100%/>
</a>
</div>

Коли data з events зберігається для майбутнього використання \(як в aggregation вище\), *type* і *temporal order* ігноруються, але data *identity* може зберігатися\. [Система на основі *CQRS*](<Layered Services#command-query-responsibility-segregation-cqrs>) розділяє шляхи для write \(*command*\) і read \(*query*\) requests, утворюючи різновид data processing pipeline з database посередині, яка зберігає events на невизначений час\. Саме database переставляє порядок events, бо record, який вона зберігає, може бути queried будь\-коли, можливо через рік після додавання — або ніколи\.

## [Model\-View\-Controller](<Hexagonal Architecture#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine>) \(MVC\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-MVC.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-MVC.png" alt="Events від mouse проходять до controller і model, а events від model - до view і display." loading="lazy" width=100%/>
</a>
</div>

[*Model\-View\-Controller*](<Hexagonal Architecture#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine>) повністю ігнорує обмеження *type* і *identity*\. Це coarse\-grained pattern, де input source створює багато видів events, що йдуть до main module, який щось робить і виводить інший stream of events без очевидного зв'язку з input\. Mouse click не обов'язково спричиняє screen redraw, тоді як redraw може відбутися за timer без user actions\. Фактично патерн поєднує два різні короткі pipelines\.

## Підсумок

Є чотири архітектури з односпрямованим потоком даних, характерним для [*pipelines*](<Pipeline>):

- [*Pipes and Filters*](<Pipeline#pipes-and-filters-workflow-system>),
- [*Choreographed Event\-Driven Architecture* \(*EDA*\)](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>),
- [*Command \(and\) Query Responsibility Segregation* \(*CQRS*\)](<Layered Services#command-query-responsibility-segregation-cqrs>),
- [*Model\-View\-Controller* \(*MVC*\)](<Hexagonal Architecture#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine>)\.


Перші дві, як справжні pipelines, побудовані навколо data processing і transformation, тоді як для інших це лише aspect of implementation: їхнє розділення input і output дає пари streams\.

| \<\< [Спільне використання функціональності або даних між services](<Sharing functionality or data among services>) | ^ [Порівняння архітектурних патернів](<Comparison of architectural patterns>) ^ | [Dependency inversion в архітектурних патернах](<Dependency inversion in architectural patterns>) \>\> |
| --- | --- | --- |
