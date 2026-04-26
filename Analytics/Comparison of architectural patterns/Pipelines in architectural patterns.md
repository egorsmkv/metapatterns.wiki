Кілька архітектурних патернів містять односпрямований потік даних — [*pipeline*](https://en.wikipedia.org/wiki/Pipeline_(software))\. Строго кажучи, кожен пакет даних у pipeline має:

- Рухатися системою тим самим *маршрутом* без циклів\.
- Бути того самого *типу*, утворюючи *потік даних*\.
- Зберігати свою *ідентичність* дорогою\.
- Зберігати *часовий порядок*: послідовність пакетів лишається тією самою в усьому pipeline\.


Дотримання всіх цих пунктів дає *Pipes and Filters* — одну з найстаріших відомих архітектур\. Але є й інші архітектури, що відкидають одну або кілька умов:

## [Pipes and Filters](<Pipeline#pipes-and-filters-workflow-system>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-PipesAndFilters.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-PipesAndFilters.png" alt="Pipes and Filters, де потік даних починається з джерела, проходить кілька фільтрів і завершується в приймачі." loading="lazy" width=100%/>
</a>
</div>

[*Pipes and Filters*](<Pipeline#pipes-and-filters-workflow-system>) — це покрокова [обробка потоку даних](<Four kinds of software#streaming-continuous-raw-data-input>)\. Кожен шматок даних \(кадр відео, рядок тексту або запис бази даних\) проходить через усю систему\.

Цю архітектуру легко будувати, і вона має широкий спектр застосувань — від апаратного забезпечення до аналітики даних\. Хоча кожен pipeline спеціалізований для одного сценарію використання, новий часто можна зібрати з того самого набору узагальнених компонентів; цією навичкою майстерно володіють адміністратори Linux через shell scripts\.

## [Choreographed Event\-Driven Architecture](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-EventDrivenArchitecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-EventDrivenArchitecture.png" alt="Приклад доставки посилок із різними pipelines для окремих посилок і вантажівок із посилками." loading="lazy" width=100%/>
</a>
</div>

Послаблення умов *типу* й *ідентичності* відкриває шлях до [*Choreographed Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>), у якій сервіс публікує сповіщення про все, що робить і що може бути цікавим іншим сервісам\. У такій системі:

- Є кілька типів подій, що рухаються в різних напрямах, ніби кілька розгалужених pipelines побудовано поверх одного набору сервісів\.
- Сервіс може агрегувати кілька вхідних подій, щоб пізніше, коли виконається певна умова, опублікувати одну, на вигляд непов'язану, подію\. Наприклад, доставка зі складу збирає окремі замовлення, доки не набере вантажівку або доки не настане вечір і нові замовлення більше не приймаються\.


Ця архітектура покриває значно складніші сценарії використання, ніж [*Pipes and Filters*](<Pipeline#pipes-and-filters-workflow-system>), бо в системі присутні кілька конвеєрів і тому що обробка події може мати слабо пов'язані наслідки \(як із посилкою і вантажівкою\)\.

## [Command Query Responsibility Segregation](<Layered Services#command-query-responsibility-segregation-cqrs>) \(CQRS\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-CQRS.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-CQRS.png" alt="У CQRS дані проходять через pipeline, утворений бекендом команд, базою даних OLTP, базою даних OLAP і бекендом запитів." loading="lazy" width=100%/>
</a>
</div>

Коли дані з подій зберігаються для майбутнього використання \(як в агрегації вище\), *тип* і *часовий порядок* ігноруються, але *ідентичність* даних може зберігатися\. [Система на основі *CQRS*](<Layered Services#command-query-responsibility-segregation-cqrs>) розділяє шляхи для запитів запису \(*command*\) і читання \(*query*\), утворюючи різновид pipeline обробки даних із базою даних посередині, яка зберігає події на невизначений час\. Саме база даних переставляє порядок подій, бо запис, який вона зберігає, можна запитати будь\-коли, можливо через рік після додавання — або ніколи\.

## [Model\-View\-Controller](<Hexagonal Architecture#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine>) \(MVC\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-MVC.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Pipelineliness-MVC.png" alt="Події від миші проходять до controller і model, а події від model - до view і display." loading="lazy" width=100%/>
</a>
</div>

[*Model\-View\-Controller*](<Hexagonal Architecture#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine>) повністю ігнорує обмеження *типу* й *ідентичності*\. Це coarse\-grained pattern, де джерело вводу створює багато видів подій, що йдуть до головного модуля, який щось робить і виводить інший потік подій без очевидного зв'язку з вводом\. Клік мишею не обов'язково спричиняє перемальовування екрана, тоді як перемальовування може відбутися за таймером без дій користувача\. Фактично патерн поєднує два різні короткі pipelines\.

## Підсумок

Є чотири архітектури з односпрямованим потоком даних, характерним для [*pipelines*](<Pipeline>):

- [*Pipes and Filters*](<Pipeline#pipes-and-filters-workflow-system>),
- [*Choreographed Event\-Driven Architecture* \(*EDA*\)](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>),
- [*Command \(and\) Query Responsibility Segregation* \(*CQRS*\)](<Layered Services#command-query-responsibility-segregation-cqrs>),
- [*Model\-View\-Controller* \(*MVC*\)](<Hexagonal Architecture#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine>)\.


Перші дві, як справжні pipelines, побудовані навколо обробки й трансформації даних, тоді як для інших це лише аспект реалізації: їхнє розділення вводу й виводу дає пари потоків\.

| \<\< [Спільне використання функціональності або даних між сервісами](<Sharing functionality or data among services>) | ^ [Порівняння архітектурних патернів](<Comparison of architectural patterns>) ^ | [Інверсія залежностей в архітектурних патернах](<Dependency inversion in architectural patterns>) \>\> |
| --- | --- | --- |
