<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Services.png" alt="Діаграма для Services у координатах абстрактності, піддоменів і шардингу." loading="lazy" width=100%/>
</a>
</div>

*Розділяй і володарюй\.* Здобудьте гнучкість через роз'єднання піддоменів\.

<ins>Відомий як:</ins> Services, Domain Services \[[FSA](<Books referenced#fsa>) і [SAHP](<Books referenced#sahp>), [але не](<Ambiguous patterns#domain-services>) [DDD](<Books referenced#ddd>)\], Modules \[[DDD](<Books referenced#ddd>)\]\.

<ins>Структура:</ins> компонент на піддомен\.

<ins>Тип:</ins> топологія системи\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Підтримує великі кодові бази | Глобальні сценарії використання важко налагоджувати |
| Кілька команд розробки й технологій | Погана затримка у глобальних сценаріях використання |
| Сили можуть відрізнятися за піддоменами | Немає доброго способу спільно використовувати стан між сервісами |
|  | Структура домену ніколи не повинна змінюватися |
|  | Операційна складність |

<ins>Посилання:</ins> \[[FSA](<Books referenced#fsa>)\] має розділ про *Service\-Based Architecture*; \[[MP](<Books referenced#mp>)\] присвячено *Microservices*\.

Поділ [*Monolith*](<Monolith>) за *піддоменом* дає переважно незалежні властивості, розробку й розгортання отриманих компонентів \(розподілених *сервісів* або спільно розміщених *модулів*\)\. Однак, щоб система отримала користь від поділу, піддомени мають бути слабко зв'язаними і, в ідеалі, порівнянного розміру\. У такому разі розділення може зменшити складність коду проєкту, відсікаючи випадкові залежності між піддоменами\. Крім того, якщо один з отриманих сервісів виростає некеровано великим, його часто можна далі поділити за підпіддоменами, утворивши [*Cell*](#cell-wso2-definition-service-of-services-domain-uber-definition-cluster)\. За цю гнучкість платять складністю і продуктивністю сценаріїв використання, що залучають кілька піддоменів\. Ще одна проблема: межі між сервісами [майже неможливо](https://martinfowler.com/bliki/MonolithFirst.html) перемістити на пізніх етапах проєкту, бо сервіси починають відрізнятися технологіями й стилями реалізації; отже, поділ на сервіси передбачає ідеальне практичне знання домену й відносно стабільні вимоги\.

> [Дослідження](https://www.qsm.com/team-size-can-be-key-successful-software-project) показує, що коли над одним предметом працює понад п'ять програмістів, їхня продуктивність падає\. Тому, якщо ми хочемо, щоб працівники були ефективними, їх слід групувати в малі команди й давати кожній володіння окремим компонентом\.

### Продуктивність

Міжсервісна комунікація відносно повільна й ресурсомістка, тому її слід мінімізувати\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Services.png" alt="Продуктивність Services найкраща, коли запит обмежений одним сервісом, і найгірша, коли потрібно синхронізувати стан кількох сервісів." loading="lazy" width=100%/>
</a>
</div>

Ідеальний випадок — коли один сервіс має достатньо повноважень, щоб відповісти на запит клієнта або обробити подію\. Такий випадок не повинен бути рідкісним, бо сервіс покриває цілий піддомен, а піддомени за визначенням очікуються слабко зв'язаними\.

Гірше, коли подія запускає ланцюгову реакцію по всій системі, ймовірно повертаючи відповідь до початкового сервісу або змінюючи цільовий стан іншої керованої підсистеми\.

У найповільнішому сценарії сервіс має синхронізувати свій стан із кількома іншими сервісами, зазвичай через *блокування* і *розподілені транзакції*\.

Кілька [екземплярів](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) окремого сервісу можна розгорнути, щоб покращити пропускну здатність системи\. Однак такий випадок, імовірно, потребуватиме [*Middleware*](<Middleware>) або [*Load Balancer*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) для розподілу міжсервісних запитів між екземплярами і [*Shared Repository*](<Shared Repository>) для зберігання й синхронізації будь\-якого нешардованого \(доступного кільком екземплярам\) стану\.

### Залежності

Коли сервіс *запитує* допомогу в інших сервісів, а потім отримує результати \(у повідомленні *підтвердження*\), цей сервіс [*оркеструє*](<Orchestration>) сервіси, які використовує\. Services часто оркеструють один одного, бо піддомен, якому присвячено сервіс, не є незалежним від інших піддоменів\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-1.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-1.png" alt="У request/confirm сервіс залежить від усього, що використовує." loading="lazy" width=100%/>
</a>
</div>

Інший спосіб комунікації сервісів — [*хореографія*](<Choreography>): сервіс надсилає *команду* або публікує *сповіщення* і не очікує відповіді\. Це характерно для [*Pipelines*](<Pipeline>), розглянутих у наступному розділі\. Зараз варто зазначити, що оркестрація і хореографія можуть змішуватися; у такому разі сервіс залежить від усіх сервісів, які він використовує або на які підписаний\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-2.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-2.png" alt="У pub/sub сервіс залежить від джерел своїх сповіщень." loading="lazy" width=100%/>
</a>
</div>

Якщо система покладається на сповіщення \(сервіси публікують *доменні події*\), можна уникнути міжсервісних *запитів* \(пар запиту *read* і підтвердження з отриманими даними\), агрегуючи дані зі сповіщень у [*CQRS* \(або *materialized*\) *View*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>), яка може жити [в пам'яті](https://martinfowler.com/bliki/MemoryImage.html) або в базі даних\. Views можна розмістити всередині кожного сервісу, якому потрібні дані, що належать іншим сервісам, або зібрати в окремий [*Query Service*](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>)\. Хоча головна мета *CQRS Views* — розв'язати розподілені join із баз даних кількох сервісів, вони також допомагають [прибрати залежності](<Indirection in commands and queries#query-olap-systems>) у коді сервісів і оптимізувати міжсервісні запити, спрощуючи API і покращуючи продуктивність\. Подальші приклади буде розглянуто в розділі про [*Polyglot Persistence*](<Polyglot Persistence>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-3.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-3.png" alt="CQRS view розриває залежності між сервісами." loading="lazy" width=100%/>
</a>
</div>

Загалом великий сервіс має обгортати свої залежності [*Anticorruption Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), дотримуючись ідей [*Hexagonal Architecture*](<Hexagonal Architecture>)\. Шар складається з [*Adapters*](https://refactoring.guru/design-patterns/adapter) \[[GoF](<Books referenced#gof>)\] між внутрішньою доменною моделлю сервісу й API компонентів, які він використовує\. *Adapters* ізолюють бізнес\-логіку від зовнішнього середовища, гарантуючи, що жодна зміна інтерфейсу зовнішнього сервісу або бібліотеки не вимагатиме великої роботи від команди, яка пише нашу бізнес\-логіку, бо всі наступні оновлення обмежені малим адаптером\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-4.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Services-4.png" alt="Adapters ізолюють сервіс від його залежностей." loading="lazy" width=100%/>
</a>
</div>

### Застосовність

*Services* <ins>добре підходять</ins> для:

- *Великих проєктів\.* Із кількома сервісами, що розробляються незалежно, проєкт може вирости значно понад 1 000 000 рядків коду й усе ще бути комфортним для роботи, бо кожній команді потрібно знати лише компонент середнього розміру, яким вона володіє\.
- *Спеціалізованих команд\.* Кожен сервіс часто пише й підтримує виділена команда, яка інвестує час у вивчення свого піддомену\. Так нікому не потрібно мати детальне знання всього набору вимог, що майже неможливо у великих доменах\.
- *Різних сил*\. У системному й вбудованому програмуванні потрібно керувати компонентами з дуже різною поведінкою\. Кожен із них контролює виділений сервіс \(званий *драйвером*\), який адаптується до специфіки керованої підсистеми\.
- *Гнучкого масштабування\.* Деякі сервіси можуть бути під більшим навантаженням, ніж інші\. Має сенс розгортати кілька екземплярів сильно навантажених сервісів\.


*Services* <ins>варто уникати</ins> у:

- *Згуртованих доменах\.* Якщо все сильно залежить від усього, будь\-яка спроба розрубати вузол інтерфейсами [погіршить ситуацію](<Modules and complexity#coupling-and-cohesion>), якщо проєкт уже не помирає від величезної кодової бази; у такому разі вам нічого втрачати\.
- *Незнайомих доменах*\. Якщо ви не розумієте тонкощів системи, яку збираєтеся будувати, ви можете [неправильно вирівняти інтерфейси](https://martinfowler.com/bliki/MonolithFirst.html), і коли помилки проявляться, архітектуру буде надто важко змінити \[[LDDD](<Books referenced#lddd>)\]\. Зв'язані *Services*, які ви отримаєте, можуть бути гірші за [*Monolith*](<Monolith>)\.
- *Швидкого старту*\. Проєктування добрих інтерфейсів і контрактів для *Services* потребує зусиль, а керування кількома одиницями розгортання не обходиться без проблем\. Налагодження також стане проблемою\.
- *Низької затримки*\. Якщо система загалом має реагувати на події в реальному часі, складних сервісів слід уникати\. Водночас окремий сервіс може забезпечити низьку затримку для локальних сценаріїв використання \(коли один сервіс має достатньо повноважень реагувати на вхідну подію\), тому [прості неблокувальні actors](#asynchronous-modules-modular-monolith-modulith-embedded-actors) широко використовують у [керівному програмному забезпеченні](<Four kinds of software#control-real-time-hardware-input>)\.


### Зв'язки

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Services.png" alt="Поділ Orchestrator на Backends for Frontends." loading="lazy" width=100%/>
</a>
</div>

- Поділ за піддоменом можна застосувати до [*Layers*](<Layers>), щоб утворити [*Sandwich*](<Sandwich>) \(частковий поділ\) або [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>) \(шари сервісів\); до [*Proxy*](<Proxy>), [*Orchestrator*](<Orchestrator>) або [*API Gateway*](<Orchestrator#api-gateway>), щоб створити [*Backends for Frontends*](<Backends for Frontends (BFF)>); до [\(спільної\) бази даних](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>), що дає [*Polyglot Persistence*](<Polyglot Persistence>)\.
- Services можна розширити [*Proxy*](<Proxy>), [*Orchestrator*](<Orchestrator>), [*Middleware*](<Middleware>) або [*Shared Repository*](<Shared Repository>)\.
- Кожен сервіс можна реалізувати через [*Layers*](<Layers>) \(утворюючи [*шаровий сервіс*](<Layered Services>)\), [*Hexagonal Architecture*](<Hexagonal Architecture>) або [*Cell*](<Hexagonal Architecture#cell-cluster-domain>)\.


## Варіанти за ізоляцією

Поділ за піддоменом настільки поширений і різноманітний, що універсальна термінологія так і не з'явилася\. Нижче — мій неповний підсумок кількох способів, у які такі системи відрізняються\. Кожен розділ перелічує відомі архітектури, до яких він застосовується\.

Насамперед є кілька градацій між згуртованим [*Monolith*](<Monolith>) і розподіленими *Services*\. Варто інкрементально обирати, коли зупинитися, бо переваги наступних етапів \(позначені кольорами нижче\) можуть не переважити їхні недоліки для вашого проєкту\.

> Тут я розглядаю лише найпоширеніші варіанти, тоді як ще кілька екзотичніших архітектур є в [огляді Volodymyr Pavlyshyn](https://volodymyrpavlyshyn.medium.com/monoliths-microlith-moduliths-self-contained-systems-a-system-of-systems-nano-services-cf3e9e1869c0)\.

### Синхронні модулі: Modular Monolith \(Modulith\)

Перший етап під час проєктування великого проєкту — поділ кодової бази на слабко зв'язані модулі, що відповідають піддоменам \(*обмеженим контекстам* \[[DDD](<Books referenced#ddd>)\]\)\. Якщо це успішно, розробка паралелізується до команди на модуль, тоді як увесь застосунок усе ще працює в одному процесі, тож його легко налагоджувати, модулі можуть спільно використовувати дані, а будь\-який збій валить усю систему \(не потрібно дбати про часткові відмови\)\. Плата — встановлення меж, які в майбутньому буде непросто перемістити\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Розробка кількома командами | Межі піддоменів зафіксовані |

### Асинхронні модулі: Modular Monolith \(Modulith\), Embedded [Actors](#actors)

Наступний етап — розділити потоки виконання і дані модулів\. Кожен модуль стає різновидом [*actor*](https://en.wikipedia.org/wiki/Actor_model), що комунікує з іншими компонентами через повідомлення\. Тепер модулі не блокують виконання один одного, і ви можете [відтворювати події](http://ithare.com/chapter-vc-modular-architecture-client-side-on-debugging-distributed-systems-deterministic-logic-and-finite-state-machines/) ціною кошмарного налагодження та відсутності чистого способу спільно використовувати дані або синхронізувати стан компонентів\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Розробка кількома командами | Межі піддоменів зафіксовані |
| Відтворення подій | Немає доброго способу спільно використовувати дані або синхронізувати стан |
| Деяка незалежність якостей модулів | Важко налагоджувати |

### Кілька процесів

Також можна запускати компоненти системи як окремі бінарні файли, що дає їм змогу відрізнятися технологіями, дозволяє гранулярні оновлення і покращує стабільність \(веббраузер не зупиняється, коли падає одна вкладка\)\. Але це додає цілий вимір відновлення після помилок і частково виконаних сценаріїв\. Крім того, розбіжність технологій робить перенесення шматків коду між сервісами неможливим\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Розробка кількома командами | Межі піддоменів заморожені |
| Відтворення подій | Немає доброго способу спільно використовувати дані або синхронізувати стан |
| Незалежність якостей і технологій компонентів | Важко налагоджувати |
| Оновлення окремих компонентів | Потрібні процедури відновлення після помилок |
| Ізоляція програмних відмов | Неузгодженість даних після часткових збоїв |
| Обмежена гранулярна масштабованість |  |

### Розподілене середовище виконання: Backend [Actors](#actors)

Сучасні розподілені [середовища виконання](https://en.wikipedia.org/wiki/Runtime_system) створюють віртуальний простір імен, який можна розгорнути на одній машині або через мережу\. Вони можуть перерозподіляти запущені компоненти між серверами так, щоб мінімізувати мережеву комунікацію, і можуть пропонувати розподілене налагодження\. З [*Actors*](https://en.wikipedia.org/wiki/Actor_model), якщо один із них падає, це генерує повідомлення іншому actor, який може вирішити, як обробити помилку\. Зручність середовища виконання має темний бік — vendor lock\-in\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Розробка кількома командами | Межі піддоменів заморожені |
| Відтворення подій | Немає доброго способу спільно використовувати дані або синхронізувати стан |
| Незалежність якостей компонентів ~і технологій~ | Важко налагоджувати |
| Оновлення окремих компонентів | Потрібні процедури відновлення після помилок |
| Повна ізоляція відмов | ~Неузгодженість даних після часткових збоїв~ |
| Повна динамічна гранулярна масштабованість | Vendor lock\-in |
|  | Помірні комунікаційні накладні витрати |
|  | Помірні накладні витрати продуктивності, спричинені фреймворком |

### Розподілені сервіси: Service\-Based Architecture, Space\-Based Architecture, Microservices

Повністю автономні сервіси працюють на виділених серверах або віртуальних машинах\. Так ви використовуєте ресурси кількох серверів, але комунікація між ними і нестабільна \(запити можуть губитися, змінювати порядок або дублюватися\), і повільна, а налагодження зазвичай дуже важке\. Архітектури на основі [*Mesh*](<Mesh>) \([*Microservices*](<Mesh#service-mesh>) і [*Space\-Based*](<Mesh#space-based-architecture>)\) забезпечують динамічне масштабування під навантаженням\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Розробка кількома командами | Межі піддоменів заморожені |
| Відтворення подій | Немає ~доброго~ способу спільно використовувати дані або синхронізувати стан |
| Незалежність якостей і технологій компонентів | Дуже важко налагоджувати |
| Оновлення окремих компонентів | Потрібні процедури відновлення після помилок |
| Повна ізоляція відмов | Неузгодженість даних після часткових збоїв |
| Повна \(динамічна для *Mesh*\) гранулярна масштабованість | Високі комунікаційні накладні витрати |

## Варіанти за комунікацією

Services також відрізняються способом комунікації, що впливає на деякі їхні властивості:

### Прямі виклики методів

Коли компоненти працюють усередині одного процесу й спільно використовують потоки виконання, один компонент може викликати інший\. Це надзвичайно швидко й ефективно, але потрібно подбати про захист стану модуля від одночасного доступу кількох потоків \(і так, [*взаємні блокування*](https://en.wikipedia.org/wiki/Deadlock_(computer_science)) справді трапляються на практиці\)\. Крім того, важко знати, що викличе модуль, який ви викликаєте, поки ви на нього чекаєте; тому хоч як ви оптимізуєте код, його продуктивність залежить від інших компонентів, часто тонкими способами\.

### RPC і команди \(пари request/confirm\)

Якщо сервіс [викликає інший сервіс](https://en.wikipedia.org/wiki/Remote_procedure_call) або просить його діяти й повернути результати \(саме так виклики методів реалізуються в розподілених системах\), він має зберігати стан сценарію, який виконує, на час виклику \(доки не отримає повідомлення підтвердження\)\. Це використовує ресурси: збережений стан тримається в RAM, а переривання й відновлення виконання витрачає цикли CPU на перемикання контексту і спричинені ним промахи кешу\. Заблоковані потоки особливо важкі, тоді як корутини або файбери легші, але теж не безкоштовні\.

Інша проблема розподілених систем — відновлення після помилок: якщо ваш компонент не отримав відповідь вчасно, ви не знаєте, чи ваш запит був \(або виконується, або буде\) виконаний ціллю; і потрібно бути дуже обережним щодо можливого пошкодження даних, якщо повторити його, а він виконається двічі \[[MP](<Books referenced#mp>)\]\.

> Якщо запит дублюється \(бо повільна мережа, перевантажений сервіс або втрачене підтвердження можуть спричинити повторну спробу\), важливо переконатися, що друге \(або паралельне\) виконання запиту не змінить дані системи\. Це досягається або використанням [*ідемпотентної*](https://en.wikipedia.org/wiki/Idempotence#Computer_science_examples) логіки \(заснованої на присвоєнні замість збільшення чи зменшення значень на місці\), або записом id останнього обробленого повідомлення до бази даних \(і перевіркою, що id вхідного повідомлення більший за знайдений у базі даних\) \[[MP](<Books referenced#mp>)\]\.

Позитивний бік: [*оркестрація*](<Orchestration>) зручна для людей і налагоджувача, бо тримає послідовні дії поруч у коді\. Тому синхронна взаємодія є типовим режимом комунікації в багатьох проєктах\.

### Сповіщення \(pub/sub\) і спільні дані

Сервіс може щось зробити, опублікувати сповіщення або записати результати до спільного сховища даних для обробки іншими сервісами і забути про завдання, бо свою роль він завершив\. [*Хореографія*](<Choreography>) ефективно використовує ресурси, але для розуміння або налагодження всього сценарію використання потрібно знаходити й читати кілька шматків коду, розкиданих по кількох сервісах\.

### \(inexact\) No communication

Нарешті, деякі види сервісів, а саме [*драйвери пристроїв*](#inexact-device-drivers-pedestal) і [*Nanoservices*](#inexact-nanoservices-api-layer), ніколи не комунікують між собою\. Строго кажучи, такі сервіси не утворюють систему; натомість це ізольовані *Monoliths*, якими керує вищорівневий компонент \(ядро OS для драйверів, клієнт або [*Gateway*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) для *Nanoservices*\)\.

Водночас цікавий факт: якщо сервіси не комунікують між собою, головні недоліки архітектури *Services* зникають:

- Немає повільної й схильної до помилок міжсервісної комунікації \(вони ніколи не комунікують\!\)\.
- Не важко налагоджувати багатосервісні сценарії використання \(таких сценаріїв немає\!\)\.
- Services не пошкоджують дані під час збою \(немає розподілених транзакцій\)\.


## Варіанти за розміром

Нарешті, найпростіша класифікація компонентів, розділених за піддоменами, — за їхнім розміром:

### Whole subdomain: [\(Sub\-\)Domain Services, Macroservices](<Sandwich#service-based-architecture>)

Кожен *Domain Service* \[[FSA](<Books referenced#fsa>)\] \(*Macroservice*\) у [*Service\-Based Architecture*](#service-based-architecture-sba-macroservices) реалізує цілий піддомен\. Це продукт повної зайнятості виділеної команди\. Проєкт навряд чи матиме понад 10 таких сервісів \(частково тому, що кількість піддоменів верхнього рівня в будь\-якому домені зазвичай обмежена\)\.

### Part of a subdomain: [Microservices](#microservices)

Прихильники *Microservices* оцінюють найкращий розмір компонента їхньої архітектури як менше місяця розробки однією командою\. Це дає змогу повністю переписати компонент замість рефакторингу, якщо вимоги зміняться\. Коли команда завершує один microservice, вона може почати працювати над іншим, імовірно спорідненим, усе ще підтримуючи попередній\. Проєкт, ймовірно, міститиме від десятків до кількох сотень microservices\.

### Class\-like: [Actors](#actors)

[*Actor*](https://volodymyrpavlyshyn.medium.com/actors-actor-systems-as-massively-distributed-scalability-architecture-5e40f5ea9e86) — це об'єкт з інтерфейсом на основі повідомлень\. Їх використовують відповідно\. Хоча розмір actor може варіюватися, як і розмір OOP\-класу, його все одно дуже ймовірно пише один програміст\.

### Одна функція: FaaS, Nanoservices

[*Nanoservice*](https://medium.com/@ido.vapner/unlocking-the-power-of-nano-services-a-new-era-in-microservices-architecture-22647ea36f22) — це одна функція \([FaaS](https://en.wikipedia.org/wiki/Function_as_a_service) \[[DDS](<Books referenced#dds>)\]\), зазвичай розгорнута до *serverless*\-провайдера\. Nanoservices використовують як обробники методів API або як будівельні блоки для [*Pipelines*](<Pipeline>)\.

## Варіанти за внутрішньою структурою

Сервіс не обов'язково монолітний усередині\. Оскільки сервіс інкапсульований від користувачів своїм інтерфейсом, він може мати будь\-яку внутрішню структуру\. Найпоширеніші випадки, які можна змішувати між собою:

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Subtypes%20of%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Subtypes%20of%20Services.png" alt="Монолітний сервіс, шаровий сервіс, hexagonal-сервіси, масштабований сервіс і Cell, з'єднані в одну систему." loading="lazy" width=100%/>
</a>
</div>

### [Монолітний](<Monolith>) сервіс

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Monolithic.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Monolithic.png" alt="Діаграма монолітного компонента." loading="lazy" width=27%/>
</a>
</div>

*Монолітний сервіс* — це сервіс без визначеної внутрішньої структури, ймовірно достатньо малий, щоб дозволити повне переписування замість рефакторингу — ідеал прихильників [*Microservices*](#microservices)\. Його просто реалізувати, але він покладається на зовнішні джерела постійних даних\. Наприклад, *драйвери пристроїв* і [*Actors*](#actors) зазвичай отримують свою \(збережену\) конфігурацію під час ініціалізації\. Монолітний backend\-сервіс може отримувати всі потрібні дані у вхідних запитах, через запит до іншого сервісу або читаючи їх із [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>)\.

### [Hexagonal](<Hexagonal Architecture>) сервіс

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Hexagonal.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Hexagonal.png" alt="Ядро, з'єднане з адаптером протоколу, Database Abstraction Layer із базою даних позаду та адаптер із бібліотекою позаду." loading="lazy" width=100%/>
</a>
</div>

*Hexagonal\-сервіс* має зовнішні залежності, ізольовані за незалежними від постачальника інтерфейсами\.

Це реальне застосування [*Hexagonal Architecture*](<Hexagonal Architecture>), яке одночасно гарантує, що бізнес\-логіка не залежить від конкретних технологій, і захищає від vendor lock\-in\. Дуже рекомендовано для довгоживучих проєктів\.

### [Масштабований](<Shards>) сервіс

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Scaled.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Scaled.png" alt="Безстанові екземпляри між балансувальником навантаження і базою даних; станові шарди за sharding proxy." loading="lazy" width=100%/>
</a>
</div>

У *масштабованих сервісів* є кілька [*екземплярів*](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) сервісу\. У більшості випадків вони [*спільно використовують базу даних*](<Shared Repository>) \(хоча іноді база даних може бути [*шардована*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) або [*реплікована*](<Shards#persistent-copy-replica>) разом із сервісом, який її використовує\) і отримують запити через [*Load Balancer* або *Sharding Proxy*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>)\.

### [Шаровий](<Layers>) сервіс

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Layered.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Layered.png" alt="Шари integration, core і database." loading="lazy" width=84%/>
</a>
</div>

*Шаровий сервіс* [поділено на *шари*](<Layered Services#orchestrated-three-layered-services>)\. Цей підхід дуже поширений і в backend *\(micro\-\)services*, де принаймні база даних відокремлена від бізнес\-логіки, і в *драйверах пристроїв* у системному програмуванні, де апаратно\-специфічні нижчорівневі обробники переривань і доступ до регістрів відокремлені від основної логіки та високорівневого інтерфейсу OS\.

Шарування дає всі переваги патерна [*Layers*](<Layers>), включно з підтримкою [конфліктних сил](<Forces, asynchronicity, and distribution>), що може проявлятися, наприклад, як можливість розгорнути базу даних на виділеному сервері в backend або як дуже низька затримка у зверненому до обладнання шарі драйвера пристрою\.

Ще одна перевага походить від існування верхнього інтеграційного шару, який може [оркеструвати взаємодії з іншими сервісами](<Orchestration#mutual-orchestration>), ізолюючи нижчі шари від зовнішніх залежностей\.

### [Cell](<Hexagonal Architecture#cell-cluster-domain>) \(WSO2 definition\) \(service of services\), Domain \(Uber definition\), Cluster

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Cell.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service%20-%20Cell.png" alt="Три підсервіси за Cell gateway. Два з них спільно використовують базу даних." loading="lazy" width=100%/>
</a>
</div>

Коли сервіс розділяють на набір підсервісів, він утворює [різновид *Hexagonal Architecture*](<Hexagonal Architecture#cell-cluster-domain>) під назвою [*Cell*](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md) \(назва WSO2\), [*Domain*](https://www.uber.com/blog/microservice-architecture/) \(назва Uber\) або *Cluster* \[[DEDS](<Books referenced#deds>)\]\. Уся вхідна комунікація проходить через [*Cell Gateway*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), який інкапсулює *Cell* від його середовища\. Вихідна комунікація може залучати *Cell Gateway* або виділені [*Adapters*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) \(*Anticorruption Layer* \[[DDD](<Books referenced#ddd>)\]\)\. *Cell* може розгорнути власний [*Middleware*](<Middleware>) та/або [*спільно використовувати базу даних*](<Shared Repository>) між своїми компонентами\.

[*Cell\-Based Architecture*](<Hierarchy#in-depth-hierarchy-cell-based-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services>) \([за WSO2](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md), на відміну від [аліаса Amazon](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/what-is-a-cell-based-architecture.html) для [*Shards*](<Shards>)\) з'являється, коли потрібно рекурсивно розділити сервіс: або тому, що він виріс надто великим, або тому, що для його частин має сенс використовувати кілька несумісних технологій\. Його також можна застосувати для групування сервісів, якщо їх у системі забагато\.

[*Domain\-Oriented Microservice Architecture*](<Service-Oriented Architecture (SOA)#domain-oriented-microservice-architecture-doma>) \(DOMA\) — це шарова система у стилі [*SOA*](<Service-Oriented Architecture (SOA)>), побудована з *Cells*\.

## Приклади

*Services* всюдисущі серед просунутих архітектур, які або будуються навколо шару сервісів, що містить основну бізнес\-логіку \([*Proxy*](<Proxy>), [*Orchestrator*](<Orchestrator>), [*Middleware*](<Middleware>) і [*Shared Repository*](<Shared Repository>)\), або використовують малі сервіси як розширення головного монолітного компонента \([*PlugIns*](<Plugins>) і [*Hexagonal Architecture*](<Hexagonal Architecture>)\)\. [*Polyglot Persistence*](<Polyglot Persistence>), [*Backends for Frontends*](<Backends for Frontends (BFF)>) і [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>) повністю розкладають систему на взаємопов'язані шари сервісів\. [*Hierarchy*](<Hierarchy>) і [*Mesh*](<Mesh>) потребують, щоб сервіси реалізували або використовували поліморфний інтерфейс для спрощення компонентів, які ними керують\.

Приклади *Services*:

- [*Service\-Based Architecture*](#service-based-architecture-sba-macroservices) із сервісами розміру піддомену, які можуть спільно використовувати базу даних\.
- Дуже масштабовані й зазвичай менші [*Microservices*](#microservices)\.
- [*Actors*](#actors), схожі на класи з асинхронними інтерфейсами\.
- [*Nanoservices*](#inexact-nanoservices-api-layer) — автономні функції, розгорнуті в хмарі\.
- [*Device Drivers*](#inexact-device-drivers-pedestal), що взаємодіють з апаратними компонентами всередині операційної системи\.


### [Service\-Based Architecture](<Sandwich#service-based-architecture>) \(SBA\), [Macroservices](#whole-subdomain-sub-domain-services-macroservices)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service-Based%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Service-Based%20Architecture.png" alt="Три взаємопов'язані сервіси, два з яких спільно використовують базу даних." loading="lazy" width=100%/>
</a>
</div>

Це найпростіше використання *Services*, де кожен піддомен отримує виділений компонент\. *Service\-Based Architecture* \(*SBA*\) \[[FSA](<Books referenced#fsa>)\] або *Macroservices* зазвичай складається з кількох грубозернистих сервісів, деякі з яких можуть [*спільно використовувати базу даних*](<Shared Repository>) і тому мають мало прямої комунікації\. Часто також присутній [*API Gateway*](<Orchestrator#api-gateway>), що робить *SBA* різновидом [*Sandwich*](<Sandwich>)\.

### Microservices

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Microservices.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Microservices.png" alt="Кілька екземплярів кількох сервісів, з'єднаних зі своїми sidecars, які з'єднані зі спільним mesh engine. Екземпляри кожного сервісу звертаються до його єдиної бази даних." loading="lazy" width=100%/>
</a>
</div>

*Microservices* \[[MP](<Books referenced#mp>), [FSA](<Books referenced#fsa>)\] зазвичай менші за компоненти *Service\-Based Architecture* і мають кілька сервісів на піддомен із суворим роз'єднанням: без [*Shared Database*](<Shared Repository>), із незалежним \(і часто динамічним\) масштабуванням та розгортанням\. Навіть [*оркестрацію*](<Orchestration>) і розподілені транзакції \([*Sagas*](<Orchestrator#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator>)\) вважають ознакою поганого дизайну\.

*Microservices* підходять слабко зв'язаним доменам із частинами, які [радикально відрізняються](https://medium.com/swlh/stop-this-microservices-madness-8e4e0695805b) і силами, і технологіями\. Будь\-яка спроба використати їх для незнайомого домену [накликає біду](https://martinfowler.com/bliki/MonolithFirst.html)\. Деякі автори наполягають, що “micro\-” означає, що microservice не повинен мати обсяг більший за кілька тижнів роботи команди програмістів\. Це дає змогу переписати його з нуля замість рефакторингу\. Інші стверджують, що надто висока гранулярність робить усе [надмірно складним](https://dwmkerr.com/the-death-of-microservice-madness-in-2018/)\. Така різноманітність думок може означати, що застосовність і саме визначення *Microservices* відрізняються від домену до домену\.

Ця архітектура зазвичай покладається на [*Service Mesh*](<Middleware#service-mesh>) для [*Middleware*](<Middleware>), де спільна функціональність, наприклад логування, реалізована в спільно розміщених [*Sidecars*](<Proxy#on-the-system-side-sidecar>)\. Шар [*Orchestrators*](<Orchestrator>) \(званий *Integration Microservices*\) [може бути присутнім](https://github.com/wso2/reference-architecture/blob/master/api-driven-microservice-architecture.md), що дає [*Cell\-Based Architecture*](<Hierarchy#in-depth-hierarchy-cell-based-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services>) або [*Backends for Frontends*](<Backends for Frontends (BFF)>)\.

*Динамічно масштабовані* [*Pools*](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) екземплярів сервісів поширені завдяки еластичності хмарного хостингу\. Екстремальна еластичність потребує [*Space\-Based Architecture*](<Mesh#space-based-architecture>), яка ставить вузол [розподіленої бази даних у пам'яті](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>) у кожен *Sidecar*\.

> Деякі автори [розрізняють](https://medium.com/@ali.gelenler/architectural-styles-vs-architectural-patterns-7fab51713470) *архітектурні патерни* і *архітектурні стилі* \(*архітектури*\) \[[FSA](<Books referenced#fsa>), [MP](<Books referenced#mp>)\]\. Різниця схожа на різницю між бібліотеками і фреймворками: ви використовуєте бібліотеку або патерн \(наприклад поділ компонента на [*Layers*](<Layers>) або [*Services*](#)\), коли вважаєте, що це допоможе вашим потребам, але будуєте всю систему за правилами фреймворку або стилю \(наприклад *Microservices* чи [*Enterprise SOA*](<Service-Oriented Architecture (SOA)#enterprise-soa>)\)\. Ця книжка не акцентує цю різницю; натомість вона зводить стилі до комбінацій патернів\.

### [Actors](<Mesh#actors>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Actors.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Actors.png" alt="Actors, що працюють поверх actor framework." loading="lazy" width=100%/>
</a>
</div>

[*Actor*](https://volodymyrpavlyshyn.medium.com/actors-actor-systems-as-massively-distributed-scalability-architecture-5e40f5ea9e86) — це сутність із приватними даними і публічною чергою повідомлень\. Вони схожі на об'єкти, але actors комунікують лише надсиланням асинхронних повідомлень\. Те, що один потік виконання може обслуговувати тисячі actors, робить actor systems надзвичайно легким підходом до асинхронного програмування\. Оскільки actor зазвичай однопотоковий, у коді немає місця для *mutexes* і *взаємних блокувань*, а також можливо [відтворювати події](https://martinfowler.com/eaaDev/EventSourcing.html)\. Неблокувальні [*Proactors*](<Monolith#proactor-one-thread-many-tasks>) часто використовують у [системах реального часу](<Four kinds of software#control-real-time-hardware-input>)\.

*Actors* давно використовують у телефонії \(домені, де комунікація реального часу зустрічається зі складною логікою й малими ресурсами\), а з винайденням розподілених середовищ виконання \(наприклад Erlang/OTP або Akka\) вони знайшли місце в месенджерах і банкінгу, яким потрібно з'єднувати мільйони користувачів і забезпечувати кожному персоналізований досвід та історію\. Кожен користувач отримує actor, що представляє його в системі, комунікуючи і з іншими actors \(утворюючи різновид [*Mesh*](<Mesh>)\), і з клієнтськими застосунками користувача\.

Якщо трохи узагальнити, можна вивести, що будь\-який сервер або backend\-сервіс є actor, бо його дані недоступні ззовні, а асинхронні IP\-пакети — єдиний засіб комунікації\. Сервіси [*Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>) близько відповідають цьому визначенню\.

> [*Deadlock*](https://en.wikipedia.org/wiki/Deadlock_(computer_science)) відбувається, коли кілька потоків у системі чекають один на одного, щоб звільнити унікальні ресурси, які кожен уже захопив\. Оскільки жоден потік, залучений у *deadlock*, не може продовжити роботу, система не може завершити завдання\. Однопотоковий actor не може *deadlock*, бо в ньому із самого початку немає кількох потоків\.

### \(inexact\) [Nanoservices](<Pipeline#function-as-a-service-faas-nanoservices-pipelined>) \(API layer\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Nanoservices%20-%20API%20Layer.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Nanoservices%20-%20API%20Layer.png" alt="Nanoservices для методів Get і Post між клієнтом і спільною базою даних." loading="lazy" width=82%/>
</a>
</div>

Хоча *Nanoservices* визначаються своїм розміром \(одна функція\), а не топологією системи, я хочу згадати конкретний приклад із книжки Diego Zanon *Building Serverless Web Applications*\. Він цікавий тим, що містить один шар ізольованих функцій \(кожна надає один метод API\), які можуть спільно використовувати функціональність, включаючи код зі спільного репозиторію\. Оскільки nanoservices такого типу ніколи не взаємодіють напряму \([вони покладаються](<Shared data>) на [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) натомість\), типові недоліки *Services* \(погане налагодження й висока затримка\) до них не застосовуються\.

### \(inexact\) [Device Drivers](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), [Pedestal](<Hexagonal Architecture#pedestal>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Drivers.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Drivers.png" alt="Застосунки викликають System Call Interface, який диспетчеризує їхні запити до драйверів пристроїв." loading="lazy" width=100%/>
</a>
</div>

Операційна система має ефективно працювати з непередбачуваною комбінацією апаратних компонентів, кожен із яких може походити від різних виробників\. Неможливо знати всі комбінації заздалегідь\. Тому вона будує [*Pedestal*](https://alistair.cockburn.us/hexagonal-architecture), використовуючи один сервіс \(званий [*драйвером*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>)\) на апаратний пристрій\. Драйвер *адаптує* специфічний для виробника й моделі апаратний інтерфейс до узагальненого інтерфейсу *ядра* OS, дозволяючи ядру працювати з керованим обладнанням без детального знання моделі\. Усередині драйвер зазвичай [*шаровий*](<Layers#embedded-systems>):

- Найнижчий шар, званий [*Hardware Abstraction Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) \(*HAL*\), надає незалежний від моделі інтерфейс для цілої родини пристроїв від виробника\.
- Наступний шар драйвера, імовірно, містить специфічні для виробника алгоритми для ефективного використання обладнання\.
- Третій шар, якщо присутній, імовірно займається високорівневими задачами, спільними для всіх пристроїв цього типу, які можуть реалізувати програмісти ядра\.


Уся система ядра, драйверів і користувацьких застосунків утворює архітектуру [*Microkernel*](<Microkernel>), яка з'єднує споживачів ресурсів і постачальників ресурсів\. Оскільки драйвери не повинні координуватися між собою \(це робить ядро\), вони насправді не утворюють систему *Services* і тому не мають відповідних недоліків\.

## Еволюції

*Services* мають широкий спектр еволюцій, як і інші базові метапатерни\. Нижче наведено підсумок; деталі — в [Додатку E](<Evolutions of architectures>)\.

### [Еволюції, що реструктурують сервіси](<Evolutions of Services that restructure services>)

*Services* добре працюють, коли кожен сервіс відповідає піддомену й розробляється однією командою\. Якщо ці припущення змінюються, сервіси потрібно реструктурувати:

- Новий запит на функцію може з'явитися поза всіма наявними піддоменами, створюючи новий сервіс, або сервіс може вирости надто великим для однієї команди, що вимагатиме поділу\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Split.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Split.png" alt="Сервіс поділено навпіл." loading="lazy" width=100%/>
</a>
</div>

- Два сервіси можуть стати настільки тісно зв'язаними, що їм краще об'єднатися, або всю систему може знадобитися склеїти назад у [*Monolith*](<Monolith>), якщо знання домену змінюється або міжсервісна комунікація сильно погіршує продуктивність\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Merge.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Merge.png" alt="Два сервіси об'єднано." loading="lazy" width=100%/>
</a>
</div>

- Або зв'язані сервіси можна згрупувати в спільно розгорнуті [*Cells*](<Hexagonal Architecture#cell-cluster-domain>), щоб зменшити операційну складність\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Cluster.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Cluster.png" alt="Services згруповано в Cells, що зменшує їхні взаємозалежності." loading="lazy" width=100%/>
</a>
</div>

### [Еволюції, що додають шари](<Evolutions of Services that add layers>)

Найпоширеніші модифікації системи *Services* залучають додаткові загальносистемні шари, які компенсують нездатність сервісів [спільно використовувати](<Sharing functionality or data among services>) щось між собою:

- [*Middleware*](<Middleware>) відстежує всі розгорнуті екземпляри сервісів\. Він опосередковує комунікацію між ними й може керувати масштабуванням та відновленням після відмов\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20add%20Middleware.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20add%20Middleware.png" alt="Комунікаційний аспект сервісів може покриватися виділеним middleware." loading="lazy" width=100%/>
</a>
</div>

- [*Sidecars*](<Proxy#on-the-system-side-sidecar>) [*Service Mesh*](<Middleware#service-mesh>) утворюють віртуальний шар спільних бібліотек для [*Microservices*](#microservices), які він хостить\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Multifunctional%20-%20Service%20Mesh.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Multifunctional%20-%20Service%20Mesh.png" alt="Масштабовані сервіси перебувають на спільному шарі sidecars, розміщеному поверх спільного mesh engine. Усі екземпляри кожного сервісу звертаються до бази даних цього сервісу." loading="lazy" width=100%/>
</a>
</div>

- [*Shared Database*](<Shared Repository>) спрощує початкові фази розробки й міжсервісну комунікацію та дозволяє використовувати *Services* у [доменах, орієнтованих на дані](<Shared data>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20to%20Shared%20Database.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20to%20Shared%20Database.png" alt="Дані окремих сервісів об'єднано у спільний репозиторій." loading="lazy" width=100%/>
</a>
</div>

- [*Proxies*](<Proxy>) стоять між системою та її клієнтами і дбають про спільні аспекти, які інакше потрібно було б реалізувати в кожному сервісі\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20add%20Proxy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20add%20Proxy.png" alt="Узагальнені аспекти сервісів переходять до спільного proxy." loading="lazy" width=100%/>
</a>
</div>

- [*Orchestrator*](<Orchestrator>) — єдине місце, де живе високорівнева логіка всіх сценаріїв використання\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20use%20Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20use%20Orchestrator.png" alt="Прикладну логіку винесено з окремих сервісів у спільний orchestrator." loading="lazy" width=100%/>
</a>
</div>

- Перетворення *Services* на [*Sandwich*](<Sandwich>) значно спрощує їхню інтеграцію\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20to%20Sandwich.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20to%20Sandwich.png" alt="Прикладні й data-частини сервісів відокремлено від доменної логіки і об'єднано в загальносистемні шари, утворюючи Sandwich." loading="lazy" width=100%/>
</a>
</div>

### Еволюції окремих сервісів

Кожен сервіс починається або як [*Monolith*](<Monolith>), або як [*Layers*](<Layers>) і може пройти відповідні еволюції:

- [*Layers*](<Layers>) допомагають повторно використовувати сторонні компоненти \(наприклад базу даних\), організувати код, підтримати конфліктні сили, а верхній шар сервісу може [оркеструвати інші сервіси](<Orchestration#mutual-orchestration>)\.
- [*Sandwich*](<Sandwich>) або [*Cell*](<Hexagonal Architecture#cell-cluster-domain>) ділять код на менші компоненти й дозволяють розгортання кількома командами\.
- Сервіс може використовувати [*Load Balancer*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) або [*Middleware*](<Middleware>) з балансуванням навантаження для масштабування\. Його [*екземпляри*](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) зазвичай покладаються на [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) для збереження\.
- [*Polyglot Persistence*](<Polyglot Persistence>) або [*CQRS*](<Layered Services#command-query-responsibility-segregation-cqrs>) можна використати всередині сервісу для покращення продуктивності шару даних\.
- [*CQRS Views*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) або [*Query Service*](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>) допомагають реконструювати стан інших сервісів з *event sourcing*\.
- [*Hexagonal Architecture*](<Hexagonal Architecture>) ізолює бізнес\-логіку сервісу від зовнішніх залежностей\.
- У рідкісних випадках [*Plugins*](<Plugins>) або [*Scripts*](<Microkernel#interpreter-script-domain-specific-language-dsl>) допомагають варіювати поведінку сервісу\.


## Підсумок

*Services* працюють із великими проєктами, ділячи їх на менші компоненти, вирівняні за піддоменами, якими можуть займатися виділені команди\. Вони можуть відрізнятися технологіями й атрибутами якості\. Однак сервісам важко співпрацювати в усьому: від спільного використання даних до налагодження, і вони мають вроджений штраф продуктивності\. Є кілька проміжних варіантів між [*Monolith*](<Monolith>) і *Distributed Services*, які мають м'якші переваги й недоліки\.

| \<\< [Layers](<Layers>) | ^ [Базові метапатерни](<Basic metapatterns>) ^ | [Pipeline](<Pipeline>) \>\> |
| --- | --- | --- |
