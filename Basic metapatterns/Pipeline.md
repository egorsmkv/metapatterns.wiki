<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Pipeline.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Pipeline.png" alt="Діаграма для Pipeline у координатах abstractness-subdomain-sharding." loading="lazy" width=100%/>
</a>
</div>

*Ніколи не повертайся\.* Проштовхуйте дані крізь ланцюжок обробників\.

<ins>Відомий як:</ins> Pipeline \[[DDS](<Books referenced#dds>)\]\.

<ins>Структура:</ins> компонент на кожен крок обробки даних\.

<ins>Тип:</ins> топологія системи\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Дуже легко додавати або замінювати компоненти | Стає надто складним, коли кількість сценаріїв зростає |
| Кілька команд розробки й технологій | Погана затримка |
| Добра масштабованість | Значні накладні витрати на комунікацію |
| Компоненти можна повторно використовувати | Обробка помилок може бути нетривіальною |
| Компоненти можна тестувати ізольовано |  |

<ins>Посилання:</ins> *Pipes and Filters* визначено в \[[POSA1](<Books referenced#posa1>)\], і вони є основою для частини 3 \(Derived Data\) у \[[DDIA](<Books referenced#ddia>)\]\. У \[[DDS](<Books referenced#dds>)\] наведено огляд усіх різновидів *Pipelines* загалом, а \[[FSA](<Books referenced#fsa>)\] має розділ про *Event\-Driven Architecture*\. \[[DEDS](<Books referenced#deds>)\] присвячено *Event\-Driven Architecture*\. Розділ \[[SAHP](<Books referenced#sahp>)\] про *Data Mesh* написаний автором патерна\. \[[EIP](<Books referenced#eip>)\] — ціла книжка про розподілені *Pipelines*\.

*Pipeline* — це варіація [*Services*](<Services>) без користувацьких сесій \[[DDS](<Books referenced#dds>)\], з односпрямованим потоком даних і часто з одним типом повідомлень на кожен канал комунікації \(який у такому разі стає *потоком даних*\)\. Оскільки оброблені дані не повертаються до модуля, що запросив обробку, тут немає спільного поняття власності над запитом або високорівневої \([*інтеграційної*, *прикладної*](<Layers#application-use-cases-or-integration>)\) бізнес\-логіки; натомість її визначає граф зв'язків між компонентами\. З одного боку, оскільки всі задіяні сервіси рівноправні й нічого не знають один про одного \(їхні інтерфейси часто обмежені однією точкою входу\), загальний алгоритм дуже легко перебудувати\. З іншого боку, системі бракує виміру абстрактності, тому кожен новий сценарій використання будує окремий pipeline, і архітектура може легко перетворитися на хаос із тисяч внутрішньо взаємопов'язаних частин, коли кількість сценаріїв зростає\. Крім того, обробка помилок потребує окремих pipelines, які відкочують зміни стану системи, вже зафіксовані попередніми кроками невдалого сценарію\.

### Продуктивність

Оскільки будь\-яке завдання для pipeline, ймовірно, залучає всі \(або більшість, якщо він розгалужений\) його кроки, неможливо оптимізувати комунікацію так, щоб вона зникла\. Тому затримка зазвичай висока\. Однак компоненти pipeline часто не мають стану, тож кілька екземплярів окремих сервісів або цілих pipelines можуть працювати паралельно, роблячи *Pipeline* дуже масштабованою архітектурою\.

Ще один момент: локальний pipeline природно розподіляє навантаження між доступними ядрами процесора \(використовуючи один потік на компонент\) без явних блокувань або синхронізації потоків\.

### Залежності

Є три способи побудувати комунікацію в pipeline, і кожен має інші залежності:

- *Commands* змушують кожен сервіс залежати від сервісів, яким він надсилає повідомлення\. До такого pipeline легко додати новий вхід\.
- У *publish/subscribe* кожен сервіс залежить від сервісів, на які він підписаний\. Цей випадок сприяє downstream\-розгалуженню з кількома споживачами\.
- Сервіси можуть спільно використовувати *message schema*; у такому разі всі вони залежать від неї, а не один від одного\. Це дає змогу переставляти сервіси місцями\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Pipeline.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Pipeline.png" alt="Commands спричиняють downstream-залежності. Notifications спричиняють upstream-залежності. Якщо використовується спільна message schema, кожен компонент залежить від спільного повідомлення." loading="lazy" width=100%/>
</a>
</div>

Див\. докладніше обговорення в розділі [*Choreography*](<Choreography>)\.

### Застосовність

*Pipeline* <ins>добре підходить</ins> для:

- *Експериментальних алгоритмів\.* Ця архітектура дає змогу тестувати кроки обробки даних ізольовано й з'єднувати їх у складні системи без зміни наявного коду\.
- *Простого масштабування\.* Pipelines зазвичай рівномірно насичують усі доступні ядра процесора без потреби в спеціалізованих планувальниках\. Сервіси без стану можуть працювати розподілено, тож масштабованість *Pipeline* обмежена лише його каналами даних\.
- *Кастомізованих проєктів\.* Багато компонентів pipeline достатньо абстрактні, щоб їх було легко повторно використовувати, що значно знижує вартість послідовної розробки кастомізованих проєктів після того, як компанія побудує набір спільних багаторазових сервісів\.


*Pipeline* <ins>не працює</ins> для:

- *Великої кількості сценаріїв використання\.* Кількість компонентів та їхніх взаємодій буде приблизно пропорційною кількості підтримуваних сценаріїв і легко перевантажить будь\-якого розробника або архітектора, якщо з часом додавати нові сценарії\.
- *Складних сценаріїв використання*\. Будь\-яка умовна логіка, яка з [*orchestration*](<Orchestration>) записується двома\-трьома рядками коду, з [*choreography*](<Choreography>) ймовірно потребуватиме окремого pipeline та спеціальних сервісів\. Помилки й крайові випадки обробляти надзвичайно складно \[[FSA](<Books referenced#fsa>)\]\.
- *Низької затримки*\. Кожен крок пакета даних на його шляху між сервісами займає час, не в останню чергу через серіалізацію даних\. Крім того, наступний сервіс у ланцюжку може все ще обробляти попередні пакети даних або його активація залучає планувальник ОС\.


### Зв'язки

*Pipeline*:

- Є різновидом [*Services*](<Services>) з односпрямованою комунікацією і часто одним вхідним методом\.
- [Залучений](<Pipelines in architectural patterns>) у [*CQRS*](<Layered Services#command-query-responsibility-segregation-cqrs>), [*Polyglot Persistence* із derived databases](<Polyglot Persistence#examples-with-derived-storage>) та [*MVC*](<Hexagonal Architecture#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine>)\.
- Може бути розширений за допомогою [*Proxy*](<Proxy>), [*Middleware*](<Middleware>) або [*Shared Repository*](<Shared Repository>)\.


## Варіанти за плануванням виконання

Pipeline може бути або постійно активним, або запускатися лише час від часу:

### Stream processing, Nearline system

*Stream processing* \[[DDIA](<Books referenced#ddia>)\] — це коли компоненти pipeline \(*задачі, процесори, фільтри, сервіси* — як вам зручніше їх називати\) активно очікують на вхід і обробляють кожен елемент одразу після надходження\. Це дає *near\-real\-time* \(*nearline*\) затримку \[[DDIA](<Books referenced#ddia>)\], але pipeline тоді постійно використовує ресурси, навіть коли йому нічого обробляти\.

### Batch processing, Offline system

*Batch processing* \[[DDIA](<Books referenced#ddia>), [DDS](<Books referenced#dds>)\] відбувається, коли batch вхідних елементів спочатку збирають у сховищі, а потім pipeline запускають \(часто за розкладом\), щоб його обробити\. Такий режим дії називають *offline* \[[DDIA](<Books referenced#ddia>)\], бо результати обробки затримуються\. Натомість компанія економить ресурси, оскільки pipeline активний лише короткі проміжки часу\.

## Приклади

*Pipelines* можуть бути локальними або розподіленими, лінійними або розгалуженими \(зазвичай деревами, хоча на практиці трапляються й цикли\); вони можуть використовувати рушій зворотного зв'язку, щоб тримати пропускну здатність усіх компонентів рівномірною, сповільнюючи швидші кроки або масштабуючи повільніші\. У деяких системах *pipes* \(канали\) або *filters* \(сервіси\) зберігають дані\. *Pipes* можуть зберігати оброблені дані у файлах або базах даних, щоб забезпечити відновлення після помилок і [*event sourcing*](https://microservices.io/patterns/data/event-sourcing.html)\. Filters можуть читати з бази даних або писати до неї; така база часто [*спільна*](<Shared Repository>), якщо обробка даних спирається на стан системи\. Крім того, передавання даних через канал може бути реалізоване будь\-чим: від виклику методу наступного фільтра до pub/sub-фреймворку\.

Така різноманітність варіантів дає змогу використовувати pipelines у широкому спектрі доменів\. Водночас є кілька основних типів архітектур *Pipeline*:

- [*Pipes and Filters*](#pipes-and-filters-workflow-system) для локальної обробки потоків даних\.
- Розподілена й зазвичай розгалужена [*Choreographed Event\-Driven Architecture*](#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration)\.
- [*Data Mesh*](#data-mesh), що будує reporting pipeline для аналітичних даних\.
- Надзвичайно еластичні [*Pipelined Nanoservices*](#function-as-a-service-faas-nanoservices-pipelined)\.


### Pipes and Filters, Workflow System

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Pipes%20and%20Filters.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Pipes%20and%20Filters.png" alt="Pipeline, що з'єднує джерело, три фільтри й приймач." loading="lazy" width=100%/>
</a>
</div>

*Pipes and Filters* \[[POSA1](<Books referenced#posa1>), [POSA4](<Books referenced#posa4>), [EIP](<Books referenced#eip>)\] зазвичай називають лінійну локальну систему, яка отримує дані через своє *джерело*, передає їх крізь ланцюжок *фільтрів*, з'єднаних *каналами*, і виводить через *приймач*\. Увесь *pipeline* може працювати як один процес, щоб уникнути накладних витрат на серіалізацію даних\. Він може варіюватися від Unix shell script, що передає вміст файлу через серію утиліт, до апаратного pipeline для обробки зображень у відео[камері](<Four kinds of software#camera>)\. Фільтри зазвичай одноцільові \(обробляють один тип корисного навантаження\) і не мають стану\. У деяких випадках фільтр може використовувати спеціалізоване обладнання \(для шифрування або обробки аудіо/відео\)\. Увесь pipeline часто працює з одним форматом даних \([*Stamp Coupling*](<Shared Repository#inexact-stamp-coupling>)\)\.

Хоча найчастіше фільтр чекає на появу даних у своєму вхідному каналі, обробляє їх і проштовхує результат до вихідного каналу, дозволяючи кільком фільтрам працювати паралельно, деякі реалізації можуть дати джерелу змогу проштовхувати дані через увесь pipeline аж до приймача, коли кожен фільтр напряму викликає наступний фільтр у ланцюжку; або, навпаки, приймач може тягнути дані, роблячи прямі upstream\-виклики \[[POSA1](<Books referenced#posa1>)\]\. Останні два підходи прибирають потребу в каналах, але тоді обмежуються використанням одного ядра процесора\.

*Workflow* \[[DDIA](<Books referenced#ddia>), [DDS](<Books referenced#dds>)\] — сучасніша назва для схожої покрокової обробки, яка часто зберігає проміжні результати у файлі або базі даних і може працювати розподілено\. Однак це саме слово зазвичай описує послідовність високорівневих кроків у сценарії використання \[[PEAA](<Books referenced#peaa>)\] і є ще однією назвою для [*прикладної* або *інтеграційної* логіки](<Layers#application-use-cases-or-integration>)\.

Приклади: Unix shell pipes, обробка відеопотоків, багато типів апаратного забезпечення\.

### Choreographed \(Broker Topology\) Event\-Driven Architecture \(EDA\), Event Collaboration

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Event-Driven%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Event-Driven%20Architecture.png" alt="Event-Driven Architecture як розгалужений pipeline, побудований із групи сервісів." loading="lazy" width=100%/>
</a>
</div>

*Event\-Driven Architecture* \(*EDA*\) означає, що система побудована із сервісів, які використовують події для неблокувальної комунікації\. Ідея схожа на [actor model](https://en.wikipedia.org/wiki/Actor_model) у telecom та embedded programming\. Тож сама *EDA* нічого не визначає про структуру системи \(крім того, що вона не [*монолітна*](<Monolith>)\)\.

На практиці є [два різновиди](https://theburningmonk.com/2020/08/choreography-vs-orchestration-in-the-land-of-serverless/) *Event\-Driven Architectures*:

- [*Choreographed*](<Choreography>) */ Broker Topology* / [*Event Collaboration*](https://martinfowler.com/eaaDev/EventCollaboration.html) \[[DEDS](<Books referenced#deds>)\] — події є сповіщеннями \(зазвичай через publish/subscribe\), а сервіси утворюють деревоподібні структури, що відповідає нашому визначенню *Pipeline*\.
- [*Orchestrated*](<Orchestration>) */ Mediator Topology* / [*Request\-Response Collaboration*](https://martinfowler.com/eaaDev/RequestResponseCollaboration.html) — події є парами request/confirmation, і зазвичай є одна сутність, яка веде сценарій використання, надсилаючи запити й отримуючи підтвердження\. Така система відповідає нашому метапатерну [*Services*](<Services>), де supervisor є [*Orchestrator*](<Orchestrator>); його розглянуто в окремому розділі\.


Звичайна *Choreographed Event\-Driven Architecture* \[[SAP](<Books referenced#sap>), [FSA](<Books referenced#fsa>), [DDS](<Books referenced#dds>)\] будується як набір піддоменних сервісів \(подібних до сервісів батьківського метапатерна [*Services*](<Services>)\)\. Кожен сервіс підписується на сповіщення від інших сервісів, які використовує як вхід для дій або даних, і створює сповіщення, на які можуть спиратися інші сервіси\. Наприклад, сервіс електронної пошти може підписатися на сповіщення про помилки від інших сервісів системи, щоб повідомляти користувачам про проблеми, які виникають під час обробки їхніх замовлень\. Він також підпишеться на сповіщення про додавання, редагування й видалення від сервісу даних користувачів, щоб підтримувати свою базу контактів актуальною\.

Цей приклад показує кілька відмінностей від типової реалізації *Pipes and Filters*:

- Система підтримує кілька сценаріїв використання \(наприклад, реєстрацію користувача й обробку замовлення\)\.
- Сервіс має кілька точок входу \(email service містить order error handler і user created handler\)\.
- Сповіщення, яке створює сервіс, може мати багато підписників або не мати жодного \(нікому не потрібно реагувати на наше надсилання email користувачу\)\.


Ці пункти перетворюються на відмінність у структурі: якщо *Pipes and Filters* зазвичай є лінійним ланцюжком компонентів, то *EDA* передбачає кілька розгалужених \(а іноді й зациклених\) графів потоку подій поверх одного набору піддоменних сервісів\.

Конвеєрна *Event\-Driven Architecture* \(часто підсилена [event sourcing](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing)\) добре працює для високонавантажених систем помірного розміру, але більші проєкти, ймовірно, виростять надмірно складні графи потоків подій і залежностей сервісів\. Масштабованість архітектури обмежена базами даних сервісів і використаним pub/sub-фреймворком\.

*Event\-Driven Architecture* може містити [*Gateway*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) як звернене до користувача джерело й приймач подій та [*Middleware*](<Middleware>) для загальносистемного pub/sub-рушія\. [*Front Controller*](<Orchestrator#inexact-front-controller>) або [*Stamp Coupling*](<Shared Repository#inexact-stamp-coupling>) використовують, якщо важливо знати стан запитів, які обробляє pipeline\.

Приклади: високопродуктивні вебсервіси\.

### Data Mesh

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Data%20Mesh.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Data%20Mesh.png" alt="Data Mesh будує додатковий граф сервісів, які передають потоком і обробляють аналітичні дані." loading="lazy" width=100%/>
</a>
</div>

Передусім [*Data Mesh*](https://martinfowler.com/articles/data-mesh-principles.html) \[[LDDD](<Books referenced#lddd>), [SAHP](<Books referenced#sahp>)\] — це не [*Mesh*](<Mesh>), а радше *Pipeline*\. Ця архітектура застосовує [*CQRS*](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs) на рівні системи: вона розділяє інтерфейси й канали, через які сервіси змінюють свій стан \(відповідають *командам* або [*OLTP*](https://en.wikipedia.org/wiki/Online_transaction_processing) у *CQRS*\), і ті, що використовуються для отримання їхніх даних \(подібні до *запитів* або [*OLAP*](https://en.wikipedia.org/wiki/Online_analytical_processing)\)\. У результаті виникають дві підсистеми, що перекриваються, — *операційна* і *аналітична*, які мають більшість спільних вузлів\.

*Операційна підсистема* — це звичайні [*Microservices*](<Services#microservices>) або [*Event\-Driven Architecture*](#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration)\.

*Аналітична підсистема* містить *Data Product Quanta* \(*DPQ*\) — сервіси, що надають зручний доступ \(потокове передавання, повторне відтворення і, можливо, запитування\) до частин даних системи\. *DPQs* збираються в граф, подібний до *Event\-Driven Architecture*\. Є три види *DPQs* \[[SAHP](<Books referenced#sahp>)\]:

- *Source\-aligned \(native\) DPQ* \(*sDPQ*\) прив'язаний до операційного сервісу і передає його дані потоком \(або надає можливість запитувати їх\)\. Ймовірно, його реалізують як [*Reporting Database*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>)\.
- *Aggregate DPQ* \(*aDPQ*\) об'єднує й трансформує входи з кількох джерел \(*sDPQs* або інших *aDPQs*\)\. Він схожий на [*Query Service*](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>)\.
- *Fit\-for\-purpose \(custom\-made\) DPQ* \(*fDPQ*\) — це кінцевий користувацький \(листковий застосунок\) компонент даних *Data Mesh*\. Він може зібрати набір даних для машинного навчання або дати бізнес\-аналітику змогу провести дослідження\. *fDPQs* зазвичай короткоживучі одноразові компоненти\.


Є прагматичний варіант: дозволити операційному сервісу звертатися до *DPQs* аналітичної підсистеми, щоб запитувати дані інших сервісів замість прямого обміну повідомленнями з ними або реалізації [*CQRS View*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) і підписування її на події операційної підсистеми\.

### Function as a Service \(FaaS\), [Nanoservices](<Sandwich#nanoservices>) \(pipelined\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Nanoservices.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Nanoservices.png" alt="Багато Nanoservices звертаються до спільної бази даних, щоб реалізувати CRUD-функціональність." loading="lazy" width=100%/>
</a>
</div>

[*Nanoservice*](<Services#single-function-faas-nanoservices>) — це буквально [function as a service](https://en.wikipedia.org/wiki/Function_as_a_service) \(*FaaS*\) \[[DDS](<Books referenced#dds>)\]: компонент без стану \(а отже, ідеально масштабований\) з одним входом\. Вони можуть працювати у пропрієтарному хмарному [*Middleware*](<Middleware>) поверх [*Shared Database*](<Shared Repository>) і [з'єднуватися в pipelines](https://increment.com/software-architecture/the-rise-of-nanoservices/), по одному на сценарій використання\. Складність коду залишається низькою, але зі зростанням проєкту інтеграція швидко перетвориться на кошмар із сотень або тисяч взаємопов'язаних сервісів\.

*Nanoservices* добре підходять для швидкої розробки малих еластичних \(динамічно масштабованих\) застосунків\. Підтримуване навантаження обмежене *Shared Database*, а еволюційність проєкту — складністю сценаріїв\. Оскільки будь\-який сценарій використання залучатиме багато асинхронних кроків, затримка не є сильною стороною *Nanoservices*\.

## [Еволюції](<Evolutions of a Pipeline>)

*Pipeline* [успадковує свій набір еволюцій від *Services*](<Services#evolutions>)\. Filters можна додавати, ділити навпіл, об'єднувати або замінювати\. Багато систем використовують [*Middleware*](<Middleware>) \(pub/sub або pipeline-фреймворк\), [*Shared Repository*](<Shared Repository>) \(базу даних або файлову систему\) чи [*Proxies*](<Proxy>)\.

Є кілька [специфічних для pipeline еволюцій](<Evolutions of a Pipeline>), докладніше описаних у [Додатку E](<Evolutions of architectures>):

- Перший сервіс *Pipeline* можна підвищити до [*Front Controller*](<Orchestrator#inexact-front-controller>), який відстежує оновлення стану для кожного оброблюваного запиту\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Pipeline%20promote%20Front%20Controller.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Pipeline%20promote%20Front%20Controller.png" alt="Перший сервіс pipeline підписується на сповіщення від інших сервісів і таким чином стає Front Controller." loading="lazy" width=100%/>
</a>
</div>

- Додавання [*Orchestrator*](<Orchestrator>) перетворює *Pipeline* на звичайні [*Services*](<Services>)\. Коли високорівнева бізнес\-логіка переходить до оркестраційного шару, фільтри більше не повинні взаємодіяти напряму, тому канали міжфільтрової комунікації зникають, а система стає ідентичною до *Orchestrated Services*\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Pipeline%20use%20Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Pipeline%20use%20Orchestrator.png" alt="Додавання оркестратора перетворює конвеєр на Orchestrated Services." loading="lazy" width=100%/>
</a>
</div>

## Підсумок

*Pipeline* представляє алгоритм обробки даних як послідовність кроків\. Він не лише ділить код системи на менші компоненти, а й є дуже гнучким: його частини легко додавати, видаляти або замінювати\. Кілька сценаріїв використання можна побудувати поверх одного набору сервісів\. Масштабованість добра\. Event replay допомагає з налагодженням\. Однак операційна складність обмежує цю архітектуру меншими доменами з обмеженою кількістю сценаріїв\.

| \<\< [Services](<Services>) | ^ [Базові метапатерни](<Basic metapatterns>) ^ | [Extension metapatterns](<Extension metapatterns>) \>\> |
| --- | --- | --- |
