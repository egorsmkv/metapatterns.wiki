<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Layers.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Layers.png" alt="Діаграма для Layered Architecture у координатах abstractness-subdomain-sharding." loading="lazy" width=100%/>
</a>
</div>

*Yet another layer of indirection\.* Не змішуйте бізнес\-логіку з деталями реалізації\.

<ins>Відомий як:</ins> Layers \[[POSA1](<Books referenced#posa1>), [POSA4](<Books referenced#posa4>)\], Layered Architecture \[[SAP](<Books referenced#sap>), [FSA](<Books referenced#fsa>), [LDDD](<Books referenced#lddd>)\], Multitier Architecture і N\-tier Architecture \[[LDDD](<Books referenced#lddd>)\]\.

<ins>Структура:</ins> компонент на кожен рівень абстрактності\.

<ins>Тип:</ins> топологія системи, реалізація\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Швидкий старт розробки | Швидко деградує зі зростанням проєкту |
| Просте налагодження | Важко розробляти більш ніж кількома командами |
| Добра продуктивність | Не розв'язує force conflicts між піддоменами |
| Команди розробки можуть спеціалізуватися | Не підтримує агресивні оптимізації |
| Бізнес\-логіка інкапсульована |  |
| Дає змогу розв'язувати conflicting forces |  |
| Розгортання на dedicated hardware |  |
| Layers без бізнес\-логіки придатні для повторного використання |  |

<ins>Посилання:</ins> \[[POSA1](<Books referenced#posa1>)\] і \[[FSA](<Books referenced#fsa>)\] докладно обговорюють layered software; \[[DDD](<Books referenced#ddd>)\] просуває layered style; більшість архітектур у Herberto Graça [Software Architecture Chronicles](https://herbertograca.com/2017/07/03/the-software-architecture-chronicles/) є layered\. У Wiki є доволі [добра стаття](https://en.wikipedia.org/wiki/Multitier_architecture)\.

*Layering* системи створює інтерфейси між її рівнями абстрактності \(high\-level [use cases](#application-use-cases-or-integration), lower\-level [domain logic](#domain-business-rules-or-model), infrastructure\), водночас зберігаючи monolithic cohesiveness усередині кожного рівня\. Це дає і просте налагодження всередині кожного окремого layer \(не потрібно стрибати в іншу мову програмування або заново під'єднувати debugger до remote server\), і достатню гнучкість для виділеної команди, інструментів, розгортання й політик масштабування для кожного\. Хоча layered code трохи кращий за [*Monolith*](<Monolith>) завдяки separation of concerns, один із верхніх \(business logic\) layers усе одно може вирости надто великим для ефективної розробки\.

Поділ системи на layers схильний розв'язувати conflicts of forces між її абстрактними й оптимізованими частинами: top\-level business logic швидко змінюється й не потребує великої оптимізації \(бо її methods викликають нечасто\), тож її можна писати високорівневою мовою програмування\. Натомість infrastructure, яку викликають тисячі разів на секунду, має стабільні workflows, але повинна бути ретельно оптимізована й надзвичайно добре протестована\.

Багато патернів мають один або кілька layers, поділених за піддоменами, що дає layer of *services*\. Це не створює штрафів, доки services повністю незалежні \(початковий layer мав нульову coupling між піддоменами\), що трапляється, якщо кожен із них працює з окремою підмножиною requests \(як у [*Backends for Frontends*](<Backends for Frontends (BFF)>)\) або choreographed верхнім layer \(як у [*Polyglot Persistence*](<Polyglot Persistence>), [*Hexagonal Architecture*](<Hexagonal Architecture>) або [*Hierarchy*](<Hierarchy>)\), що фактично зводиться до тих самих “окремих підмножин subrequests”\. Однак якщо services, що утворюють layer, мають взаємодіяти між собою, ви одразу отримуєте весь набір проблем із налагодженням, спільним використанням даних і продуктивністю, характерний для архітектури [*Services*](<Services>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Misc/Layers%20of%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Misc/Layers%20of%20Services.png" alt="Діаграми Backends for Frontends і Services з Polyglot Persistence." loading="lazy" width=100%/>
</a>
</div>

> Завдяки суттєвим перевагам, малим недолікам і багатьом еволюціям, які він підтримує, *Layers* став типовою архітектурою для початку нових проєктів\.

### Продуктивність

Продуктивність layered system формується двома чинниками:

- Комунікація між layers повільніша, ніж усередині layer\. Компоненти layer можуть напряму звертатися до даних один одного, тоді як доступ до іншого layer залучає трансформацію даних \(бо інтерфейси зазвичай працюють із generic data structures\), serialization і часто IPC або networking\.
- Частота й granularity подій або дій зростає, коли ми рухаємося від верхніх, більш абстрактних layers до lower\-level components, що взаємодіють з OS або hardware\.


> Ідеальний компонент має бути замінним і придатним для повторного використання\. Щойно компонент виставляє в інтерфейсі деталі своєї реалізації, як\-от workflows або data types, він стає несумісним з іншими можливими реалізаціями, а його інтерфейс може зазнати значних змін із розвитком внутрішності компонента\. Тому well\-behaving components зазвичай мають інтерфейси, описані найзагальнішими термінами, що потребує перетворення inputs у внутрішні формати й тим самим штрафує продуктивність\.

Є кілька оптимізацій, щоб пропускати interlayer calls:

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layers-caching.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layers-caching.png" alt="Кешування останнього відомого стану системи в її найвищому layer." loading="lazy" width=100%/>
</a>
</div>

*Caching*: верхній layer схильний *моделювати* \(кешувати останній відомий стан\) layers під ним\. Так він може поводитися так, ніби знає стан усієї системи, не запитуючи actual state з hardware під усіма layers\. Такий підхід універсальний для [*control software*](<Four kinds of software#control-real-time-hardware-input>)\. Наприклад, network monitoring suite показує останній відомий стан усіх компонентів, за якими спостерігає, не запитуючи їх фактично: він підписаний на notifications і пам'ятає, що кожен device повідомляв раніше\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layers-aggregation.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layers-aggregation.png" alt="Aggregation подій від hardware найнижчим layer layered system." loading="lazy" width=100%/>
</a>
</div>

*Aggregation*: нижній layer збирає кілька подій перед повідомленням layer над ним, щоб не бути надто chatty\. Приклад — [IIoT](https://en.wikipedia.org/wiki/Industrial_internet_of_things) field gateway, який збирає дані з усіх sensors у будівлі й надсилає їх одним report на server\. Або передавання даних мережею, де low\-level driver збирає кілька data packets від hardware й надсилає acknowledgement для кожного, чекаючи завершення datagram або file transfer\. Він повідомляє клієнта лише один раз, коли всі дані зібрані й цілісність підтверджено\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layers-batching.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layers-batching.png" alt="Надсилання batch commands аж до найнижчого layer системи." loading="lazy" width=100%/>
</a>
</div>

*Batching*: верхній layer формує чергу команд і надсилає її як одну job до layer під ним\. Це трапляється в drivers для складного low\-level hardware, як printers, або в database access як *stored procedures*\. \[[POSA4](<Books referenced#posa4>)\] описує цей підхід як патерни *Combined Method*, *Enumeration Method* і *Batch Method*\. Мови програмування й frameworks можуть реалізувати *foreach* і *map/reduce*, що дозволяють одній command працювати з кількома pieces of data\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layers-injection.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layers-injection.png" alt="Перенесення частини business logic з найвищого layer до найнижчого layer системи." loading="lazy" width=100%/>
</a>
</div>

*Strategy injection*: верхній layer встановлює event handler \(hook або [*Ambassador Plugin*](<Plugins#ambassador-plugin-logic-extension>)\) у нижній layer\. Мета hook — виконувати базовий pre\-processing, filtering, aggregation і decision making, щоб обробляти більшість подій автономно, ескалюючи до верхнього layer лише виняткові або важливі випадки\. Це може допомогти в time\-critical domains, таких як high\-frequency trading\.

Layers можна масштабувати незалежно, як [показують](<Forces, asynchronicity, and distribution#distribution>) поширені web applications, що складаються з highly scalable і resource\-consuming frontend, somewhat scalable backend і unscalable data layer\. Інший приклад — OS \(нижній layer\), що запускає кілька користувацьких застосунків \(верхній layer\)\.

### Залежності

Зазвичай верхній layer залежить від *API* \(application programming interface\) layer безпосередньо під ним\. Це має сенс, бо чим нижчий layer, тим стабільніший він зазвичай: user\-facing software оновлюється щодня або щотижня, тоді як hardware drivers можуть не змінюватися роками\. Оскільки кожне оновлення компонента може дестабілізувати інші компоненти, які від нього залежать, значно краще, щоб компонент, який швидко розвивається, залежав від інших, а не навпаки\.

Деякі домени, включно з embedded systems і telecom, потребують polymorphic нижчих layers, бо працюють із різним hardware або communication protocols\. У такому разі верхній layer \(наприклад OS kernel\) визначає *service provider interface* \(*SPI*\), який реалізує кожен варіант нижнього layer \(наприклад device driver\)\. Це дозволяє одній реалізації верхнього layer бути interoperable з будь\-яким підкласом нижнього layer\. Такий підхід уможливлює [*Plugins*](<Plugins>), [*Microkernel*](<Microkernel>) і [*Hexagonal Architecture*](<Hexagonal Architecture>)\.

Також може бути layer [*Adapter*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) між SPI вашої системи й external API\. Його називають *Anticorruption Layer* \[[DDD](<Books referenced#ddd>)\], [*Database Abstraction Layer*](https://en.wikipedia.org/wiki/Database_abstraction_layer) / *Database Access Layer* \[[POSA4](<Books referenced#posa4>)\] / *Data Mapper* \[[PEAA](<Books referenced#peaa>)\], *OS Abstraction Layer* або *Platform Abstraction Layer / Hardware Abstraction Layer*, залежно від того, який компонент він adapts\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Layers-1.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Layers-1.png" alt="Окремі layers можуть залежати від APIs інших layers, SPIs або обох. В останньому випадку layer між SPI і API є adapter." loading="lazy" width=89%/>
</a>
</div>

Layer може бути *closed* \(*strict*\) або *open* \(*relaxed*\)\. Layer над closed layer залежить лише від closed layer безпосередньо під ним: він не бачить крізь нього\. І навпаки, layer над open layer залежить і від open layer, і від layer під ним\. Open layer прозорий\. Це допомагає тримати layer, який інкапсулює один або два subdomains, малим: якби такий layer був closed, йому довелося б копіювати значну частину інтерфейсу layer під ним лише для передавання incoming requests, які він не обробляє\. Оптимізація open layer має ціну: команда, що працює над layer над open layer, має вивчити два APIs, які можуть мати несумісну термінологію\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Layers-2.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Layers-2.png" alt="Залежності для open і closed layers." loading="lazy" width=93%/>
</a>
</div>

Якщо вам колись потрібно *scale* \(запустити кілька instances\) layer, ви можете помітити, що layer, який надсилає requests, природно підтримує кілька instances: адреса instance додається до кожного request, щоб destination layer знав, куди надіслати response\. З іншого боку, якщо є кілька instances layer, який ви викликаєте, потрібен різновид [*Load Balancer*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>), щоб dispatch requests між instances\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Layers-3.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Layers-3.png" alt="Load balancer допомагає напряму звертатися до кількох instances layer під ним." loading="lazy" width=93%/>
</a>
</div>

### Застосовність

*Layers* <ins>добре підходять</ins> для:

- *Малих і середніх проєктів\.* Відокремлення бізнес\-логіки від low\-level code має бути достатнім, щоб комфортно працювати з codebases до 100 000 рядків\.
- *Спеціалізованих команд*\. Можна мати команду на layer: одні люди, сильні в optimization, працюють над highly loaded infrastructure, інші спілкуються з customers і пишуть business logic\.
- *Розгортання на specific hardware\.* Frontend instances працюють на client devices, backend потребує багато RAM, data layer вимагає великого HDD і security\. Немає способу об'єднати їх в один generic component\.
- *Гнучкого scaling\.* Звично мати сотні або тисячі frontend instances, які обслуговуються кількома backend processes, що використовують одну database\.
- *Real\-time systems*\. Hardware components і network events часто потребують, щоб software відповідав у межах заданого time limit\. Це досяжно через відокремлення time\-critical code від normal priority calculations\. Див\. [*Hexagonal Architecture*](<Hexagonal Architecture>) і [*Microkernel*](<Microkernel>) для кращих рішень\.


*Layers* <ins>погані</ins> для:

- *Великих проєктів\.* Ви все одно ввійдете в *monolithic hell* \[[MP](<Books referenced#mp>)\], якщо досягнете 1 000 000 рядків коду\.
- *Low\-latency decision making*\. Якщо бізнес\-логіка має застосовуватися в real time, ви не можете терпіти extra latency, спричинену interlayer communication\.


### Зв'язки

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Layers.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Layers.png" alt="Поділ layer на services і поділ service на layers." loading="lazy" width=100%/>
</a>
</div>

*Layers*:

- Можна застосувати до внутрішності будь\-якого module; наприклад, layering [*Services*](<Services>) дає [*Layered Services*](<Layered Services>)\.
- Можна змінити через [*Plugins*](<Plugins>) або розширити [*Proxy*](<Proxy>), [*Orchestrator*](<Orchestrator>) та/або [*Shared Repository*](<Shared Repository>), щоб утворити додатковий layer\.
- Можна реалізувати через [*Services*](<Services>), отримавши layers of services, наявні в [*Sandwich*](<Sandwich>), [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>), [*Backends for Frontends*](<Backends for Frontends (BFF)>) або [*Polyglot Persistence*](<Polyglot Persistence>)\.
- Може бути тісно пов'язаний із [*Hexagonal Architecture*](<Hexagonal Architecture>) або похідною [*Separated Presentation*](<Hexagonal Architecture#upper-half-separated-presentation-open-host-service>)\.
- Layer часто служить як [*Proxy*](<Proxy>), [*Orchestrator*](<Orchestrator>) та/або [*\(Shared\) Repository*](<Shared Repository>)\.


## Варіанти за ізоляцією

Є [кілька ступенів](<Forces, asynchronicity, and distribution>) ізоляції layers між неструктурованим [*Monolith*](<Monolith>) і розподіленими *Tiers*\. Усі вони широко використовуються на практиці: кожен крок додає свої специфічні переваги й недоліки до попередніх етапів, аж доки в якийсь момент не стане розумніше відмовитися від наступної угоди, бо її мінуси надто незручні\.

### Synchronous layers, Layered Monolith

Спочатку ви відокремлюєте high\-level logic від low\-level implementation details\. Потім малюєте інтерфейси між ними\. Layers усе ще викликатимуть один одного напряму, але код принаймні впорядковано в певну структуру, і тепер можна залучити дві\-три виділені команди, по одній на layer\. Ціна низька: новостворені інтерфейси заважатимуть агресивній оптимізації продуктивності\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Структурований код | Втрачені можливості optimization |
| Дві або три команди |  |

### Asynchronous layers

Наступним кроком можна ізолювати execution threads і data layers\. Layers комунікуватимуть лише через in\-process messages, які повільніші за прямі виклики і важчі для налагодження, але тепер кожен layer може працювати у власному темпі — необхідна умова для interactive systems\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Структурований код | Немає можливостей optimization |
| Дві або три команди | Деякі труднощі з налагодженням |
| Layers можуть відрізнятися latency |  |

### A process per layer

Далі можна запустити кожен layer в окремому process\. Потрібно спроєктувати ефективний спосіб комунікації між ними, але тепер layers можуть відрізнятися technologies, security, deployment frequency і навіть stability: crash одного layer не впливає на інші\. Крім того, можна scale кожен layer, щоб краще використати доступні ядра CPU\. Однак доведеться заплатити ще важчим налагодженням, нижчою продуктивністю й потребою подбати про error recovery, бо якщо один компонент падає, інші ймовірно лишаться в inconsistent state\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Структурований код | Немає можливостей optimization |
| Дві або три команди | Проблемне налагодження |
| Layers можуть відрізнятися latency | Деякий штраф продуктивності |
| Layers можуть відрізнятися technologies | Потрібно вирішити error recovery |
| Layers розгортаються незалежно |  |
| Software security isolation |  |
| Software fault isolation |  |
| Обмежена scalability |  |

### Distributed tiers

Нарешті, можна відокремити hardware, на якому працюють processes, повністю перейшовши до distribution\. Це дає змогу fine\-tune конфігурацію системи, запускати частини системи близько до clients і фізично ізолювати найзахищеніші компоненти, а scalability буде обмежена лише бюджетом\. Ціна — latency і досвід налагодження\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Структурований код | Немає можливостей optimization |
| Дві або три команди | Ще гірше налагодження |
| Layers можуть відрізнятися latency | Чіткий штраф продуктивності |
| Layers можуть відрізнятися technologies | Потрібно вирішити error recovery |
| Layers розгортаються незалежно |  |
| Повна security isolation |  |
| Повна fault isolation |  |
| Повна scalability |  |
| Layers відрізняються hardware setup |  |
| Deployment close to clients |  |

## Варіанти ролей layer

Хоча структура кожної software system унікальна, є спільний набір ролей або функцій, які має покривати її код\. Загальновідомо, що шматок коду має [*do one thing, and do it well*](https://en.wikipedia.org/wiki/Unix_philosophy#Do_One_Thing_and_Do_It_Well), тому код, написаний для підтримки одного виду functionality, схильний триматися разом і зрештою опинятися в dedicated layer системи\. Це також допомагає командам спеціалізуватися й тримає їх cognitive load низьким, обмежуючи обсяг коду, з яким вони працюють, що забезпечує високу productivity\.

Цій ясності дизайну, яка розділяє технічно різні частини, протистоїть набір прагматичних [*forces*](<Forces, asynchronicity, and distribution#requirements-and-forces>), які змушують тримати код разом:

- Performance легко оптимізувати всередині компонента, тоді як будь\-яка комунікація між компонентами, ймовірно, буде значно повільнішою\.
- Якщо багато distinct workflows проходять через набір компонентів, цим компонентам потрібні великі інтерфейси, які потребують значних зусиль для проєктування, реалізації й підтримки\. Ви можете витрачати більше часу на підтримку ідеальної архітектури, ніж на написання бізнес\-логіки, яка заробляє гроші компанії\.
- Чим більше компонентів, тим важче їх розгортати й підтримувати consistent, не кажучи про error recovery\. Крім того, зі зростанням кількості системних компонентів big picture стає невловимою, і скоро не залишається нікого, хто знає, як змінити систему за потреби\.


Балансування [cohesers and decouplers](<Cohesers and decouplers>), наведених вище, дає coarse\-grained system components, кожен із яких покриває кілька concerns; деякі real\-world compositions показано в [розділі прикладів](#examples) далі\. Але спершу потрібно побачити, які ролі може містити system layer:

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Layer%20Roles.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Layer%20Roles.png" alt="Stack layers: client або user, interface, application, domain, generic code, communication, data, operating system і hardware." loading="lazy" width=100%/>
</a>
</div>

### Interface \(API or UI\)

Якщо система обслуговує людину або remote client software, у ній є частина, звана *interface*, що займається комунікацією й translation між внутрішньою data model системи та моделлю, зручною для clients\.

Оскільки *interface* представляє систему її clients, він за визначенням є різновидом [*Proxy*](<Proxy>) \[[GoF](<Books referenced#gof>)\]\. Якщо client — інша software system, *interface* називають *Application Programming Interface* \(*API*\) і, ймовірно, реалізують як [*Gateway*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), який отримує message через well\-known protocol, перевіряє його коректність і authenticity sender, а payload message пересилає до layer нижче\. У більшості випадків він також надсилає response і notification messages, виконуючи зворотні tasks: translation із внутрішнього data format системи у щось зручніше для clients і надсилання отриманого message через network protocol\.

Коли система взаємодіє з людиною, вона виставляє інший вид *interface* — [*Human\-Machine Interface* \(*HMI*\) або *User Interface* \(*UI*\)](<Proxy#user-interface-presentation-layer-separated-presentation-command-line-interface-cli-graphical-user-interface-gui-frontend-human-machine-interface-hmi-man-machine-interface-mmi-operator-interface>)\. Основи його дії подібні до описаної вище software\-to\-software interaction, за винятком того, що люди віддають перевагу visual або textual information замість highly structured Internet protocol\.

Ще один, менш поширений вид interface називається *Service Provider Interface* \(*SPI*\)\. Його оголошує система, що покладається на external component, а реалізують автори цього компонента, щоб зробити його pluggable into the system\. *SPI*s використовуються в топологіях [*Plugins*](<Plugins>) і [*Microkernel*](<Microkernel>), де device drivers — найвідоміший приклад pluggable components\.

Інші види *Proxies* адаптують систему до чужих інтерфейсів:

- [*Anticorruption Layer* або *Open Host Service*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) перекладає між двома software subsystems, щоб послабити залежності між ними\.
- [*Hardware Abstraction Layer* або *Operating System Abstraction Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) стоїть між системою та underlying hardware або OS відповідно, щоб зробити систему portable\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Interface%20-%20Kinds.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Interface%20-%20Kinds.png" alt="Service, обгорнутий gateway з API, user interface, Anticorruption Layer, plugin і Open Host Service з Published Language." loading="lazy" width=100%/>
</a>
</div>

*Proxy*, що реалізує *interface*, може жити в dedicated layer \(і може бути кілька *Proxies*, поставлених один за одним, наприклад *Gateway* за [*Firewall*](<Proxy#firewall-api-rate-limiter-api-throttling>)\) або бути об'єднаним із сусіднім layer: наприклад, [*API Gateway*](<Proxy#api-gateway>) виконує ролі і *interface*, і [*application*](#application-use-cases-or-integration)\.

Interface layer може містити кілька компонентів \(services, modules або high\-level classes\), коли система під ним підтримує кілька видів clients: банк, імовірно, надає web interface, mobile application і SWIFT endpoint\. Див\. [*Backends for Frontends*](<Backends for Frontends (BFF)>) для детального опису\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Interface%20-%20Derived.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Interface%20-%20Derived.png" alt="Діаграми API Gateway і Backends for Frontends." loading="lazy" width=100%/>
</a>
</div>

### Application \(use cases or integration\)

*Application* визначає, *що* робить система\. Якщо вона звернена до clients, *application* виконує client commands, звані *use cases*, через ланцюжки викликів до свого [*model*](#domain-business-rules-or-model), який знає, *як* виконувати прості дії — building blocks, з яких складається use case\.

Наприклад, щоб переказати гроші між рахунками, *application* просить *model*:

- Перевірити, що клієнт є власником рахунку, з якого списують кошти\.
- Обчислити комісію банку за переказ\.
- Відняти суму переказу й комісію з рахунку клієнта\.
- Додати комісію на рахунок банку\.
- Повідомити банк отримувача, щоб він додав переказану суму на target account\.


Він також відповідає за роботу з будь\-якою помилкою, що може виникнути в процесі\. Наприклад, якщо target account не існує або заблокований, *application* має і повернути кошти клієнту, і повернути meaningful error message бажаною мовою клієнта\.

Інше software, зване [*control systems*](<Four kinds of software#control-real-time-hardware-input>), пишуть для нагляду за hardware або software entities\. У такому разі немає client requests або use cases; натомість система реагує на signals від керованих components\. Саме application layer відповідає за поведінку системи: якщо smoke sensor виявляє пожежу, application наказує alarm звучати\. Цю роль називають *integration*: система діє як живий організм, усі частини якого впорядковано рухаються у відповідь на stimulus, сприйнятий sense\.

Коли application живе в dedicated layer, його називають [*Orchestrator*](<Orchestrator>)\. Як і [*interface*](#interface-api-or-ui) layer, *application* layer може містити кілька компонентів: банк, імовірно, матиме окремі applications для clients і managers\. Відповідний патерн також називається [*Backends for Frontends*](<Backends for Frontends (BFF)>) \(у цій топології між [*Proxies*](<Proxy>) і *Orchestrators* мало відмінностей\)\.

Деякі системи не мають ролі *application*: вони структуровані як [*Pipelines*](<Pipeline>), тож усе, що входить з одного кінця системи, проходить через усі її компоненти й виходить, перетравлене, з іншого\. У такому разі саме структура системи — зв'язки між компонентами — керує порядком подій\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Application%20-%20Derived.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Application%20-%20Derived.png" alt="Backends for Frontends між gateway і monolithic service; pipeline з use case logic, жорстко вбудованою в graph connections." loading="lazy" width=100%/>
</a>
</div>

### Domain \(business rules or model\)

*Domain* layer *моделює* real\-world system, якою ваше software керує або яку емулює\. Він містить rules, що описують, *як* робити все, що можуть хотіти clients, або *як* має працювати hardware, яким ви керуєте\.

Повертаючись до банківського прикладу, *domain* layer може:

- Знайти, чи рахунок valid і хто ним володіє\.
- Обчислити fee\.
- Додати гроші на рахунок або відняти їх\.
- Переказати гроші до іншого банку\.


І має деякі tricks up its sleeves, щоб гарантувати, що нічого з того, що він робить із грошима, не буде втрачено, навіть якщо мережа від'єднається або hardware, на якому він працює, відмовить\.

У більшості випадків *domain* layer найбільший; саме він робить software цінним для бізнесу, бо фактично *робить* те, заради чого існує software\. Це також [єдиний layer, у якому OOP classes можуть моделювати real\-world entities](http://tedfelix.com/software/jacobson1992.html)\.

Як найбільший layer, *domain* першим поділяють:

- Найпоширеніший спосіб — partition його на *subdomains*, loosely coupled підмножини functionality системи, що дає [*Services*](<Services>) \(коли інші layers fragmented уздовж тих самих ліній або replicated між subdomain components\) або [*Sandwich*](<Sandwich>)\.
- Рідкісні випадки дозволяють [*hierarchical* decomposition](<Hierarchy>), де більшість компонентів змішує ролі [*application*](#application-use-cases-or-integration) і *domain*\.
- Нарешті, можна використовувати окремі *models* для внесення змін \(виконання *commands*\) і для analytics \(виконання *queries*\), що породжує [*Command Query Responsibility Segregation* \(*CQRS*\)](<Layered Services#command-query-responsibility-segregation-cqrs>)\. Це має сенс, бо command зазвичай залучає багато fields одного record \(database row\), тоді як query проходить вибраними rows усіх records; вони відрізняються тим, як отримують і обробляють дані\. Поширено мати record, обгорнутий в OOP class у command model, тоді як query model, якщо її не пропущено повністю, надає прямий доступ до database\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Domain%20-%20Derived.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Domain%20-%20Derived.png" alt="Діаграми Services, Sandwich, Hierarchy і Command-Query Responsibility Segregation." loading="lazy" width=74%/>
</a>
</div>

### Generic code \(libraries and utilities\)

*Generic code* — це щось не пов'язане з вашим бізнесом, але все ж використане вашою логікою: graph traversal algorithm, e\-mail server або навіть computer vision framework для виявлення duplicate user avatars\.

У більшості випадків *generic code* лишається разом із [*domain*\-level code](#domain-business-rules-or-model), який його викликає\. Однак коли *domain* layer поділяють на services, з'являються [кілька варіантів](<Sharing functionality or data among services>):

- Якщо *generic code* не shared, він переходить у service, який його використовує\. Див\. [*Services*](<Services>)\.
- Якщо його потрібно shared, його можна:
  - Винести в dedicated service, як у [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>)\.
  - Реплікувати як [*Sidecar*](<Proxy#on-the-system-side-sidecar>), attached до кожного instance кожного service, який його використовує\.
  - Скопіювати в codebases services, щоб кожна команда могла змінювати його незалежно від інших команд — див\. *Separate Ways* у \[[DDD](<Books referenced#ddd>)\]\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Generic%20Code%20-%20Derived.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Generic%20Code%20-%20Derived.png" alt="Діаграми Services, Service-Oriented Architecture і Microservices with sidecars, з components, що несуть generic code, виділеними." loading="lazy" width=100%/>
</a>
</div>

### Communication \(middleware\)

Якщо система складається з кількох компонентів, їм потрібен спосіб комунікувати — від простих in\-process method calls до складного [distributed consensus protocol](https://en.wikipedia.org/wiki/Paxos_(computer_science))\. *Communication infrastructure*, якщо використовується послідовно по всій системі, утворює окремий virtual \(що поєднує separately deployed nodes\) system layer, званий [*Middleware*](<Middleware>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Communication%20-%20Derived.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Communication%20-%20Derived.png" alt="Кілька instances communication library, представлених як virtual middleware layer." loading="lazy" width=100%/>
</a>
</div>

### Data \(persistence\)

Більшість систем, крім найпростіших [*Pipelines*](<Pipeline>), stateful: вони щось пам'ятають про своїх users або environment:

- Backend зазвичай *persist* корисні facts до *database*, яка утворює dedicated *persistence layer*\.
- [Real\-time *control system*](<Four kinds of software#control-real-time-hardware-input>) не має розкоші звертатися до чогось remote, тому його state embedded in\-memory у [*domain* layer](#domain-business-rules-or-model)\.
- Складні distributed frameworks, що реалізують [*Actors*](<Services#actors>) або [*Space\-Based Architecture*](<Mesh#space-based-architecture>), тримають data кожного service в memory цього service для fast access і водночас back усі changes у persistent datastore для failure recovery\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Data%20-%20Derived.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Data%20-%20Derived.png" alt="Діаграми three-tier system, hierarchical control system і Space-Based Architecture." loading="lazy" width=100%/>
</a>
</div>

Якщо *persistence layer* стає bottleneck продуктивності системи, що часто трапляється, одним із [ліків](<Shared Repository#evolutions>) є використання кількох specialized datastores, що веде до [*Polyglot Persistence*](<Polyglot Persistence>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Data%20-%20Evolutions.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Data%20-%20Evolutions.png" alt="Load-balanced service над database еволюціонує в monolith із двома specialized databases або в load-balanced stateless service над database replicas з single leader." loading="lazy" width=100%/>
</a>
</div>

### Operating system and hardware

Ваше software завжди працює на *hardware* і зазвичай покладається на *operating system* \(*OS*\) для доступу до files і network та memory management\. Хоча багато modern backends не зважають на такі low\-level details і опускають їх на діаграмах, embedded або system software напряму комунікує зі своєю *OS* або *hardware*, роблячи відповідні компоненти незамінними частинами топології\.

Інтеграція кількох pieces of *hardware* в інтелектуально поведінкову систему зазвичай є тим, заради чого пишуть [*control software*](<Four kinds of software#control-real-time-hardware-input>)\. Такі системи [часто дотримуються](<Four kinds of software#variants>) архітектур [*Pedestal*](<Hexagonal Architecture#pedestal>), [*Actors*](<Services#class-like-actors>) або [*Hierarchy*](<Hierarchy>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/Control%20-%20variants.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/Control%20-%20variants.png" alt="Діаграми control systems з такими architectures: monolithic, actors, Pedestal, hierarchical." loading="lazy" width=100%/>
</a>
</div>

## Приклади

Поняття layering здається настільки природним для нашого мислення, що більшість відомих архітектур layered\. Не дивно, що є кілька підходів до призначення functionality layers і їхніх назв:

- [*ECB*](#entity-control-boundary-ecb-entity-boundary-control-ebc-boundary-control-entity-bce) розрізняє client\-facing layer, use cases і domain logic\.
- [*DDD*](#domain-driven-design-ddd-layers) додає infrastructure layer\.
- [*Tiers*](#three-tier-architecture) — розподілені *Layers*, що зазвичай включають frontend, backend і database\.
- [Layering embedded system](#embedded-systems) часто відповідає його supply chain\.


### Entity\-Control\-Boundary \(ECB\), Entity\-Boundary\-Control \(EBC\), Boundary\-Control\-Entity \(BCE\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/ECB.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/ECB.png" alt="Boundary, control і entity layers." loading="lazy" width=100%/>
</a>
</div>

[*Entity\-Control\-Boundary*](https://en.wikipedia.org/wiki/Entity%E2%80%93control%E2%80%93boundary) \(*ECB*\) або інші комбінації цих слів \(*EBC* і *BCE*\) позначають систему з таких layers:

- *Boundary* — layer, який [взаємодіє з *clients* або *users* системи](#interface-api-or-ui)\. Див\. [*Proxy*](<Proxy>)\.
- *Control* — layer, який [містить *use cases*](#application-use-cases-or-integration): послідовності дій над внутрішністю системи, які потрібно виконати, щоб обробити client request або відповісти на user action\. Див\. [*Orchestrator*](<Orchestrator>)\.
- *Entity* — основна частина бізнес\-логіки й data системи\.


Ближчий погляд на *ECB* system може виявити finer\-grained structure, що нагадує [*Backends for Frontends*](<Backends for Frontends (BFF)>) або [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>), бо кожен layer складається з modules або objects:

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/ECB%20as%20SOA.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/ECB%20as%20SOA.png" alt="Boundary, control і entity layers, кожен поділений на кілька services." loading="lazy" width=100%/>
</a>
</div>

### Domain\-Driven Design \(DDD\) Layers

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/DDD.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/DDD.png" alt="Чотири layers Domain-Driven Design: presentation, application, domain і infrastructure." loading="lazy" width=86%/>
</a>
</div>

\[[DDD](<Books referenced#ddd>)\], методологія для enterprise\-scale backend development, розширює більш generic [*Entity\-Control\-Boundary*](#entity-control-boundary-ecb-entity-boundary-control-ebc-boundary-control-entity-bce) новим layer *Infrastructure*, відповідальним за ролі [*communication*](#communication-middleware) і [*persistence*](#data-persistence), яких немає в більшості desktop applications\. Його layers називаються:

- *Presentation* \([*User Interface*](<Proxy#user-interface-presentation-layer-separated-presentation-command-line-interface-cli-graphical-user-interface-gui-frontend-human-machine-interface-hmi-man-machine-interface-mmi-operator-interface>)\) — user\-facing component \(frontend, UI\)\. Він має бути highly responsive to user's input\. Див\. [*Separated Presentation*](<Hexagonal Architecture#upper-half-separated-presentation-open-host-service>)\.
- *Application* \([*Integration*](#application-use-cases-or-integration), *Service*\) — high\-level scenarios, що будуються поверх API *domain* layer\. Його має бути легко змінювати й розгортати\. Див\. [*Orchestrator*](<Orchestrator>)\.
- *Domain* \([*Model*](#domain-business-rules-or-model), *Business Rules*\) — основна частина mid\- і low\-level business logic\. Зазвичай має бути добре протестована й performant\.
- *Infrastructure* \(*Utility*, *Data Access*\) — utility components без бізнес\-логіки\. Їхня stability і performance business\-critical, але updates їхнього коду рідкісні\.


Наприклад, online banking system складається з:

- presentation layer, який є його frontend;
- application layer, що реалізує послідовності steps для payment, card to card transfer і перегляду history of transactions клієнта;
- domain layer містить classes для різних видів cards і accounts;
- infrastructure layer з database і libraries для encryption та interbank communication\.


Однак на практиці ви значно частіше зустрінете похідну [*DDD\-style Hexagonal Architecture*](<Hexagonal Architecture#ddd-style-hexagonal-architecture-onion-architecture-clean-architecture>), ніж оригінальні *DDD Layers*\.

### Three\-Tier Architecture

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Three-Tier.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Three-Tier.png" alt="Чотири instances presentation layer звертаються до двох instances logic layer, які звертаються до однієї database." loading="lazy" width=100%/>
</a>
</div>

Тут фокус — на розподілі компонентів по heterogeneous hardware \(*Tiers*\):

- *Presentation* \([*Frontend*](<Proxy#user-interface-presentation-layer-separated-presentation-command-line-interface-cli-graphical-user-interface-gui-frontend-human-machine-interface-hmi-man-machine-interface-mmi-operator-interface>)\) tier — user\-facing application, що працює на hardware користувача\. Він дуже scalable і responsive, але insecure\.
- *Logic* \(*Backend*\) tier — business logic, розгорнута на боці service provider\. Її scalability переважно обмежена виділеним funding, security добра, але latency висока\.
- *Data* \(*Database*\) tier — database service provider, що працює на dedicated server\. Вона не scalable, але дуже secure\.


У цьому випадку поділ на layers розв'язує конфлікт між scalability, latency, security і cost, як докладно обговорено в [розділі про distribution](<Forces, asynchronicity, and distribution#distribution>)\.

> *Tiers* не мапляться на *Layers* напряму\. Наприклад, protocol support library, яку використовують для комунікації між services, належить до найнижчого \(infrastructure\) layer, але до середнього \(backend\) tier\. Розбіжність коріниться в різній природі \([views of the *4\+1 model*](https://en.wikipedia.org/wiki/4%2B1_architectural_view_model)\) цих патернів: *Layers* показують logical composition системи, тоді як *Tiers* стосуються її physical structure \(deployment\)\.

### Embedded systems

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Embedded.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Embedded.png" alt="Embedded system з такими парами layers: user interface і human-machine interface, software development kit і hardware abstraction layer, firmware і hardware." loading="lazy" width=100%/>
</a>
</div>

Bare metal і micro\-OS systems, що працюють на low\-end chips, використовують іншу термінологію, не уніфіковану між доменами\. Generic example містить:

- *Presentation* — UI engine, який використовує *HMI*\. Він може бути third\-party library або входити до *SDK*\.
- [*Human\-Machine Interface*](<Proxy#user-interface-presentation-layer-separated-presentation-command-line-interface-cli-graphical-user-interface-gui-frontend-human-machine-interface-hmi-man-machine-interface-mmi-operator-interface>) \(*HMI* aka *MMI*\) — UI і high\-level business logic для user scenarios, написані [value\-added reseller](https://en.wikipedia.org/wiki/Value-added_reseller)\.
- *Software Development Kit* \(*SDK*\) — mid\-level business logic і device drivers, написані [original equipment manufacturer](https://en.wikipedia.org/wiki/Original_equipment_manufacturer)\.
- [*Hardware Abstraction Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) \(*HAL*\) — low\-level code, що abstracts hardware registers для reuse коду між hardware platforms\.
- *Firmware of Hardware Components* — зазвичай closed\-source binary, pre\-programmed у chips chipmakers\.
- Саме *Hardware*\.


Варто зазначити, що в цьому підході layers утворюють strongly coupled pairs\. Кожну пару реалізує окрема сторона supply chain, що є додатковою force, яка формує систему в layers\.

Приклад такої системи можна знайти у старому mobile phone або digital camera\.

## Еволюції

Layers мають недоліки, які можуть змусити систему еволюціонувати\. Нижче наведено підсумок таких еволюцій, а більше деталей можна знайти в [Appendix E](<Evolutions of architectures>)\.

### [Еволюції, що створюють більше layers](<Evolutions of Layers that make more layers>)

Не всі layered architectures однаково layered\. [*Monolith*](<Monolith>) із [*Proxy*](<Proxy>) або database вже ступив у сферу *Layers*, але ще далекий від отримання всіх переваг\. Така система може продовжити рух кількома шляхами, які раніше [обговорювалися для *Monolith*](<Monolith#evolutions-to-layers>):

- Використання *database* \(якщо ви її не використовуєте\) дає змогу покластися на ретельно оптимізовану state\-of\-the\-art subsystem для data processing і storage\.
- [*Proxies*](<Proxy>) — такі самі універсальні модулі, придатні для повторного використання, які можна додавати за потреби\.
- Реалізація [*Orchestrator*](<Orchestrator>) поверх системи може покращити досвід програмування і продуктивність під час виконання для клієнтів\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Layers.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Layers.png" alt="Діаграма викликів у layered system. Один request від client перекладається Orchestrator на кілька calls до lower layers." loading="lazy" width=100%/>
</a>
</div>

Також поширено:

- Ділити business logic на два layers\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20in%20Two.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20in%20Two.png" alt="Backend поділено на application і domain layers." loading="lazy" width=100%/>
</a>
</div>

### [Еволюції, що допомагають великим проєктам](<Evolutions of Layers that help large projects>)

Головний недолік \(і водночас перевага\) *Layers* — значна або вся бізнес\-логіка тримається разом в одному чи двох компонентах\. Це дає просте налагодження й швидку розробку на початкових етапах, але сповільнює й ускладнює роботу зі зростанням проєкту \[[MP](<Books referenced#mp>)\]\. Єдиний спосіб для growing project вижити й продовжувати еволюціонувати з прийнятною швидкістю — поділити бізнес\-логіку на кілька менших, [а отже менш складних](<Modules and complexity>), компонентів, що відповідають subdomains \(*bounded contexts* \[[DDD](<Books referenced#ddd>)\]\)\. Є кілька варіантів, застосовність яких залежить від домену:

- У [*Sandwich*](<Sandwich>) середній layer з основною бізнес\-логікою ділиться на [*Services*](<Services>), лишаючи верхній [*Orchestrator*](<Orchestrator>) і нижній [*database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) layers intact для майбутніх еволюцій\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20Domain%20to%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20Domain%20to%20Services.png" alt="Domain layer поділено на subdomain components, утворюючи Sandwich." loading="lazy" width=100%/>
</a>
</div>

- Іноді business logic можна представити як набір directed graphs, відомий як [*Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20to%20Event-Driven%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20to%20Event-Driven%20Architecture.png" alt="Backend поділено на pipeline." loading="lazy" width=100%/>
</a>
</div>

- Якщо вам пощастило, ваш домен утворює [*Top\-Down Hierarchy*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Hierarchy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Hierarchy.png" alt="Lower layers системи поділено, утворюючи hierarchy." loading="lazy" width=100%/>
</a>
</div>

### [Еволюції, що покращують продуктивність](<Evolutions of Layers to improve performance>)

Є кілька способів покращити продуктивність layered system\. Один ми вже [обговорили для *Shards*](<Shards#evolutions-that-share-data>):

- [*Space\-Based Architecture*](<Mesh#space-based-architecture>) co\-locates database і business logic та dynamically scales обидва\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Space-Based%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Space-Based%20Architecture.png" alt="Database мігрує до Data Grid, утворюючи scalable Space-Based Architecture." loading="lazy" width=100%/>
</a>
</div>

Інші нові:

- Об'єднання кількох layers покращує latency, усуваючи communication overhead\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Merge.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Merge.png" alt="Application і domain layers об'єднано." loading="lazy" width=100%/>
</a>
</div>

- [Scaling](<Shards>) деяких layers може покращити throughput\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers_%20Shard.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers_%20Shard.png" alt="Application і domain layers незалежно sharded." loading="lazy" width=100%/>
</a>
</div>

- [*Polyglot Persistence*](<Polyglot Persistence>) — назва для використання кількох specialized databases\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Polyglot%20Persistence.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Polyglot%20Persistence.png" alt="Database layer поділено на specialized databases, утворюючи Polyglot Persistence." loading="lazy" width=100%/>
</a>
</div>

### [Еволюції для здобуття гнучкості](<Evolutions of Layers to gain flexibility>)

Остання група еволюцій — про те, як зробити систему адаптивнішою\. Ми вже обговорили такі [еволюції для *Monolith*](<Monolith#evolutions-with-plugins>):

- Поведінку системи можна змінювати через [*Plugins*](<Plugins>)\.
- [*Hexagonal Architecture*](<Hexagonal Architecture>) дає змогу абстрагувати бізнес\-логіку від технологій, використаних у проєкті\.
- [*Scripts*](<Microkernel#interpreter-script-domain-specific-language-dsl>) дозволяють кастомізувати логіку системи для кожного клієнта окремо\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Layers%20-%20Further%202.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Layers%20-%20Further%202.png" alt="Діаграми Layers with plugins, Layers with scripts і Hexagonal Architecture з layered core." loading="lazy" width=100%/>
</a>
</div>

Є одна нова еволюція, яка змінює верхній \(*orchestration*\) layer:

- [Orchestration layer](<Orchestrator>) можна поділити на [*Backends for Frontends*](<Backends for Frontends (BFF)>), щоб відповідати індивідуальним потребам кількох видів clients\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Backends%20for%20Frontends.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Backends%20for%20Frontends.png" alt="Application layer поділено на Backends for Frontends." loading="lazy" width=100%/>
</a>
</div>

## Підсумок

*Layered architecture* відокремлює high\-level logic від low\-level details\. Вона краща для medium\-sized projects, бо підтримує швидку розробку двома або трьома командами, достатньо гнучка для розв'язання conflicting forces і дає багато варіантів подальшої еволюції, що стане в пригоді, коли проєкт виросте в розмірі та складності\.

| \<\< [Shards](<Shards>) | ^ [Базові метапатерни](<Basic metapatterns>) ^ | [Services](<Services>) \>\> |
| --- | --- | --- |
