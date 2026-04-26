Оскільки архітектурні патерни зазвичай не залежать від технологій, їх мають переважно формувати фундаментальні принципи інженерії програмного забезпечення\. А оскільки ті самі принципи, імовірно, працюють на кожному рівні програмної системи, можна очікувати, що за подібних обставин подібні структури з'являтимуться на багатьох рівнях програмного забезпечення\. Це не завжди досяжно, бо загальносистемний масштаб \(тобто наявність кількох клієнтів і бібліотек\) та розподілена природа \(робота зі збоями окремих компонентів\) багатьох патернів системної архітектури не мають прямих відповідників у меншому однопроцесному програмному забезпеченні\. Тому ми очікуємо фрактальної природи для більш загальних патернів, тоді як вузькоспеціалізовані присутні лише в одному чи двох масштабах проєктування програмного забезпечення\.

Ще одна думка: людині не властиво винаходити щось нове; ми значно краще імітуємо й комбінуємо те, що бачимо довкола\. Саме тому так важко знайти справжню ксенопсихологію в літературі або кіно, аж до того, що однойменний Alien — лише переросла [паразитоїдна оса](https://en.wikipedia.org/wiki/Parasitoid_wasp)\. Звідси інший шлях: виявляти патерни, які ми знаємо з інженерії програмного забезпечення, у світі довкола нас, як автори \[[POSA2](<Books referenced#posa2>)\] робили десятиліття тому\.

Рушаймо\!

## [Базові метапатерни](<Basic metapatterns>)

[Базові патерни](<Basic metapatterns>) закладають фундамент будь\-якої системи, прокладаючи способи розділити її на компоненти, щоб опанувати її [складність](<Modules and complexity>)\. Ми спостерігатимемо їх довкола:

### [Monolith](<Monolith>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Monolith.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Monolith.png" alt="Діаграма Monolith із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Monolith*](<Monolith>) означає інкапсуляцію: ми використовуємо річ, не заглядаючи всередину:

- Ви взаємодієте зі своїм псом \(або смартфоном\) через їхній інтерфейс, не думаючи про внутрішній устрій\.
- Функція відкриває своє ім'я, аргументи і, можливо, коментарі\. Реалізація прихована від користувачів\.
- Об'єкт має список публічних методів\.
- Модуль або бібліотека експортує кілька функцій для використання клієнтами\.
- Програма конфігурується через параметри командного рядка й керується через [CLI](https://en.wikipedia.org/wiki/Command-line_interface)\. Нам байдуже, як працюють утиліти Linux \(наприклад *top* або *cat*\): ми просто їх запускаємо\.
- Ціла розподілена система може бути прихована за вебсторінкою у браузері, і ви навіть не уявляєте її складності, якщо не працювали над чимось подібним\.


### [Shards](<Shards>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Shards.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Shards.png" alt="Діаграма Shards із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Shards*](<Shards>) — про наявність кількох екземплярів чогось, які часто відрізняються даними:

- Компанія наймає багато програмістів, щоб прискорити розробку своїх проєктів\.
- Носити два мобільні телефони від різних операторів також відповідає цьому патерну\.
- Так роблять сучасні процесори потужнішими: додають ядра, а не змушують їх працювати швидше\.
- Об'єкти в OOP — ідеальний приклад кількох екземплярів, що відрізняються даними\.
- Запуск кількох оболонок у Linux — різновид sharding\.
- Клієнтський застосунок багатокористувацької онлайн\-гри — це shard\.


### [Layers](<Layers>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Layers.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Layers.png" alt="Діаграма Layered Architecture із поясненнями." loading="lazy" width=95%/>
</a>
</div>

[*Layers*](<Layers>) — це розділення відповідальностей між зовнішніми й внутрішніми компонентами:

- Узимку ми носимо м'який одяг на тілі, теплий светр поверх нього і вітрозахисну куртку як зовнішній шар\.
- Об'єкт складається з високорівневих публічних методів, низькорівневих приватних частин і даних\.
- OS має UI, що працює над програмним забезпеченням простору користувача, над ядром OS, над драйверами пристроїв, над апаратним забезпеченням\.
- Ваш веббраузер виконує фронтенд, який спілкується з бекендом, що використовує базу даних\.


### [Services](<Services>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Services.png" alt="Діаграма Services із поясненнями." loading="lazy" width=95%/>
</a>
</div>

[*Services*](<Services>) зводяться до композиції та [розділення відповідальностей](https://en.wikipedia.org/wiki/Separation_of_concerns):

- Ми маємо ноги, руки та інші спеціалізовані частини тіла\.
- Гаджет містить спеціалізовані чипи для дій, які підтримує\.
- \[[GoF](<Books referenced#gof>)\] радить об'єкт, що включає менші об'єкти \(composition over inheritance\)\.
- Застосунки часто делегують частини своєї логіки спеціалізованим модулям або бібліотекам\.
- OS виділяє драйвер для кожного встановленого апаратного забезпечення\. Крім того, вона надає користувачам багато інструментів замість того, щоб вирішувати всі потреби користувачів усередині ядра\.
- \[[DDD](<Books referenced#ddd>)\] описує спосіб поділити велику систему на слабо зв'язані компоненти\.


### [Pipeline](<Pipeline>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Pipeline.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Pipeline.png" alt="Діаграма Pipeline із поясненнями." loading="lazy" width=95%/>
</a>
</div>

[*Pipeline*](<Pipeline>) — про покрокову трансформацію даних:

- Патерн отримав назву від реального трубопроводу\.
- Схожі структури можна побачити в [клітинному метаболізмі](https://en.wikipedia.org/wiki/Metabolism)\.
- Це основа [функціонального програмування](<Programming and architectural paradigms#functional-decentralized-streaming-paradigm--choreography>)\.
- Інструменти командного рядка Linux часто майстерно компонуються в конвеєри\.
- Апаратне забезпечення повне конвеєрів: від [CPU](https://en.wikipedia.org/wiki/Instruction_pipelining) і [GPU](https://en.wikipedia.org/wiki/Graphics_pipeline) до обробки аудіо й відео\.
- Нарешті, майстер UI проводить користувачів через послідовність екранів\.


## [Метапатерни розширення](<Extension metapatterns>)

[Патерн розширення](<Extension metapatterns>) інкапсулює один або два аспекти реалізації системи\. Він може з'явитися лише на рівнях проєктування, які мають ці конкретні аспекти:

### [Middleware](<Middleware>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Middleware.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Middleware.png" alt="Діаграма Services with middleware із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Middleware*](<Middleware>) абстрагує масштабування та/або взаємодію:

- Мережа поштових відділень — це middleware: ви кидаєте лист у поштову скриньку, і він чарівним чином з'являється біля дверей адресата\.
- [Автобусний парк](https://en.wikipedia.org/wiki/Bus_depot) може означати парк, що випускає стільки автобусів, скільки потрібно для трафіку, або автостанцію, куди люди приходять по поїздку незалежно від конкретної моделі транспортного засобу\.
- Апаратне забезпечення повне іншого виду [шин](https://en.wikipedia.org/wiki/Bus_(computing)), що уніфікують засоби комунікації\.
- TCP і UDP сокети приховують деталі базової мережі\.
- Розподілений [акторний фреймворк](<Services#actors>) дозволяє актору звертатися до іншого актора, не знаючи, де його розгорнуто\.


### [Shared Repository](<Shared Repository>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Shared%20Repository.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Shared%20Repository.png" alt="Діаграма Services зі спільним репозиторієм із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Shared Repository*](<Shared Repository>) надає сховище даних та/або сповіщення про зміну даних:

- Усі в кімнаті можуть використовувати ~чорну~білу дошку, щоб виражати ідеї й обмінюватися ними\.
- Інтернет\-форум працює схожим способом: люди публікують там аргументи, щоб інші їх бачили й отримували сповіщення про відповіді\.
- RAM і кеші CPU — різновиди спільних сховищ\. Кеші CPU [синхронізуються через сповіщення](https://en.wikipedia.org/wiki/Cache_coherency_protocols_(examples))\.
- [*Observer*](https://refactoring.guru/design-patterns/observer) \[[GoF](<Books referenced#gof>)\] — про отримання сповіщень, коли спільний об'єкт змінюється\.
- Сервіси або екземпляри сервісів можуть спільно використовувати базу даних\.


### [Proxy](<Proxy>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Proxy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Proxy.png" alt="Діаграма Services with proxy із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Proxy*](<Proxy>) ізолює систему від середовища, перекладаючи між внутрішніми й зовнішніми протоколами та/або реалізуючи загальні аспекти комунікації:

- Вам може знадобитися перекладач, щоб розуміти іноземців, або секретар для рутинних задач\. Місцевий гід поєднує обидві ролі\.
- Adapter робить кілька апаратних роз'ємів \(або програмних фреймворків\) сумісними\.
- Ваш Wi\-Fi маршрутизатор — proxy між ноутбуком і інтернетом\.
- Компілятор — різновид proxy між вихідним кодом і байткодом\.


### [Orchestrator](<Orchestrator>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Orchestrator.png" alt="Діаграма Services with orchestrator із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Orchestrator*](<Orchestrator>) інтегрує кілька компонентів, реалізуючи високорівневі сценарії використання та/або тримаючи їх синхронізованими:

- Водій таксі оркеструє внутрішні частини свого авто\.
- [*Facade*](https://refactoring.guru/design-patterns/facade) \[[GoF](<Books referenced#gof>)\] надає високорівневий інтерфейс для системи, тоді як [*Mediator*](https://refactoring.guru/design-patterns/mediator) \[[GoF](<Books referenced#gof>)\] інтегрує систему, поширюючи зміни, ініційовані компонентами системи\.
- Компонувальник компонує робочу програму з роз'єднаних модулів\.


### [Sandwich](<Sandwich>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Sandwich.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Sandwich.png" alt="Діаграма Sandwich Architecture із поясненнями." loading="lazy" width=91%/>
</a>
</div>

У [*Sandwich*](<Sandwich>) різноманітний і сегментований шар із найціннішим кодом керується й утримується на місці іншими, згуртованими шарами:

- Sandwich — очевидний приклад\.
- Так ми робимо пуховики й теплоізоляцію загалом\.
- [Клітинна мембрана](https://en.wikipedia.org/wiki/Cell_membrane), що містить багато транспортерів і рецепторів, виглядає саме так\.


## [Фрагментовані метапатерни](<Fragmented metapatterns>)

[Фрагментований патерн](<Fragmented metapatterns>) використовує малі спеціалізовані компоненти для випадку, який важко розв'язати загальними засобами\. Високий ступінь спеціалізації веде до ще меншої кількості прикладів:

### [Polyglot Persistence](<Polyglot Persistence>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Polyglot%20Persistence.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Polyglot%20Persistence.png" alt="Діаграма Services with Polyglot Persistence із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Polyglot Persistence*](<Polyglot Persistence>) — про наявність кількох контейнерів для даних:

- Склад або вантажне судно має спеціальні зони зберігання з додатковими засобами для займистих, токсичних і заморожених товарів\.
- Комп'ютер має кеші CPU, RAM, flash і жорсткі диски для тимчасового або постійного зберігання даних\.
- Є map, list і array, кожен зі своїми перевагами й недоліками\. Великий клас часто використовуватиме два або три види контейнерів, і не без причини\.


### [Backends for Frontends](<Backends for Frontends (BFF)>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Backends%20for%20Frontends.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Backends%20for%20Frontends.png" alt="Діаграма Services with Backends for Frontends із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Backends for Frontends*](<Backends for Frontends (BFF)>) — про індивідуальне ставлення до різних видів клієнтів:

- Банк, імовірно, резервує кілька працівників для заможних клієнтів\.
- Wi\-Fi маршрутизатор має багато інтерфейсів керування: веб, мобільний застосунок, CLI і, мабуть, [TR\-069](https://en.wikipedia.org/wiki/TR-069)\.
- Багатокористувацька гра може надавати настільні й мобільні клієнтські застосунки\.


### [Service\-Oriented Architecture](<Service-Oriented Architecture (SOA)>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Service-Oriented%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Service-Oriented%20Architecture.png" alt="Діаграма Service-Oriented Architecture із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*SOA*](<Service-Oriented Architecture (SOA)>) застосовує техніки OOP, включно з повторним використанням компонентів, для роботи зі складними системами:

- Саме це є всередині вашого авто\. Багато його внутрішніх частин покладаються на акумулятор авто для живлення замість малої батареї всередині кожного компонента\.
- Міста побудовані так само: школи, ринки й залізниці обслуговують багато будинків\.
- Те саме з операційними системами простору користувача: є спільний UI framework, який взаємодіє з потрібною кількістю застосунків, кожен із яких викликає спільні бібліотеки \(DLLs\)\.


### [Hierarchy](<Hierarchy>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Hierarchy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Hierarchy.png" alt="Діаграма Hierarchy із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Hierarchy*](<Hierarchy>) розподіляє складність системи по кількох рівнях:

- Так керують великими компаніями й арміями\.
- Великі проєкти [складаються](<Cohesers and decouplers#building-a-hierarchy>) із сервісів, які містять модулі, які містять класи, які містять методи\.


## [Метапатерни реалізації](<Implementation metapatterns>)

[Патерн реалізації](<Implementation metapatterns>) підсвічує своєрідні внутрішні структури компонента\. Такі патерни глибоко спеціалізовані:

### [Plugins](<Plugins>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Plugins.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Plugins.png" alt="Діаграма Plugins Architecture із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Plugins*](<Plugins>) роблять поведінку компонента гнучкою, делегуючи її частини малим зовнішнім доповненням:

- Так ми використовуємо інструменти для роботи: людина стає копачем, коли їй дають лопату\.
- [*Strategy*](https://refactoring.guru/design-patterns/strategy) \[[GoF](<Books referenced#gof>)\] — саме це\.


### [Hexagonal Architecture](<Hexagonal Architecture>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Hexagonal%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Hexagonal%20Architecture.png" alt="Діаграма Hexagonal Architecture із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Hexagonal Architecture*](<Hexagonal Architecture>) захищає внутрішній устрій системи від середовища:

- Дриль або викрутка має змінні насадки\.
- Жива клітина інкапсульована своєю [мембраною](https://en.wikipedia.org/wiki/Cell_membrane) і покладається на [білкові адаптери](https://en.wikipedia.org/wiki/Membrane_protein) для взаємодії із середовищем\. [Різновид *Hexagonal Architecture*](<Hexagonal Architecture#cell-cluster-domain>) назвали на її честь\.
- [*OS Abstraction Layer* і *Hardware Abstraction Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) у вбудованих системах або [*Anti\-Corruption Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) у \[[DDD](<Books referenced#ddd>)\] — усе про це\.
- [*Impure/pure/impure sandwich*](https://blog.ploeh.dk/2020/03/02/impureim-sandwich/) у функціональному програмуванні тісно пов'язаний\. В обох випадках ядро системи не може напряму змінювати нічого поза собою \(будь\-яка зовнішня комунікація спирається на *adapters*\), і воно [детерміноване, якщо однопотокове](http://ithare.com/chapter-vc-modular-architecture-client-side-on-debugging-distributed-systems-deterministic-logic-and-finite-state-machines/)\.


### [Microkernel](<Microkernel>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Microkernel.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Microkernel.png" alt="Діаграма Microkernel із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Microkernel*](<Microkernel>) розподіляє блага постачальників ресурсів між користувачами ресурсів:

- Це як банк, який бере гроші в багатих, щоб розподілити їх між бідними\.
- Саме для цього існує OS\. Її планувальник розподіляє CPU, підсистема пам'яті розподіляє RAM, а драйвери пристроїв надають доступ до периферії\.
- Хмарні сервіси базуються на спільному використанні обчислювальних ресурсів між клієнтами\.


### [Mesh](<Mesh>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Mesh.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Mesh.png" alt="Діаграма Services over mesh із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Mesh*](<Mesh>) схожий на низові рухи: самоорганізація і виживання через надлишковість:

- Мурахи й бджоли малі, автономні й ефективні\. Їхня сила походить із кількості\.
- Дорожні мережі й електромережі не руйнуються, якщо деякі компоненти пошкоджені, бо вони дуже надлишкові\.
- Торенти, мобільний зв'язок та інфраструктура Internet відомі стійкістю\.


## Підсумок

Архітектурні патерни мають паралелі у природному світі, суспільстві та/або різних рівнях комп'ютерного апаратного й програмного забезпечення\. Знання про них допомагає відчути рушійні сили за патернами і бути гнучкішими й креативнішими у використанні відомих патернів і створенні нових\.

| \<\< [Архітектура й життєвий цикл продукту](<Architecture and product life cycle>) | ^ [Analytics](<Analytics>) ^ | [Серце архітектури програмного забезпечення](<The heart of software architecture>) \>\> |
| --- | --- | --- |
