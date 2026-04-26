<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Hexagonal%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Hexagonal%20Architecture.png" alt="Діаграма Hexagonal Architecture у координатах абстрактність-піддомен-шардинг." loading="lazy" width=100%/>
</a>
</div>

*Не довіряй нікому\.* Захистіть свій код від зовнішніх залежностей\.

<ins>Відомий як:</ins> Hexagonal Architecture, або початково Ports and Adapters\.

<ins>Структура:</ins> Монолітна бізнес\-логіка, розширена набором пар \(adapter, component\), які інкапсулюють зовнішні залежності\.

<ins>Тип:</ins> Реалізація\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Ізолює бізнес\-логіку від зовнішніх залежностей, які стають замінними | Продуктивність неоптимальна |
| Програмістам бізнес\-логіки не потрібно вивчати зовнішні технології | Незалежні від постачальника інтерфейси треба спроєктувати до початку розробки |
| Полегшує використання заглушок і mock-об'єктів для тестування та розробки |  |
| Дає змогу якостям відрізнятися між зовнішніми компонентами й бізнес\-логікою |  |

<ins>Посилання:</ins> [Хроніки Herberto Graça](https://herbertograca.com/2017/07/03/the-software-architecture-chronicles/) є головною збіркою патернів із цього розділу\. *Hexagonal Architecture* має [оригінальну статтю](https://alistair.cockburn.us/hexagonal-architecture/) і короткий підсумок свого шаруватого варіанта в \[[LDDD](<Books referenced#lddd>)\]\. Більшість патернів *Separated Presentation* представлено у Wikipedia, а також є їхні збірки від [Martin Fowler](https://martinfowler.com/eaaDev/uiArchs.html), [Anthony Ferrara](https://blog.ircmaxell.com/2014/11/alternatives-to-mvc.html) і [Derek Greer](https://lostechies.com/derekgreer/2007/08/25/interactive-application-architecture/)\. *Cells* походять від [WSO2](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md) і [Uber](https://www.uber.com/en-UA/blog/microservice-architecture/)\.

*Hexagonal Architecture* \(пояснення назви див\. в [оригінальній статті](https://alistair.cockburn.us/hexagonal-architecture/)\) - це варіація [*Plugins*](<Plugins>), яка прагне самодостатності ядра бізнес\-логіки системи\. Вона ховає зовнішні компоненти, такі як бібліотеки, сервіси або бази даних, від яких бізнес\-логіка зазвичай залежала б, за [*adapters*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) \[[GoF](<Books referenced#gof>)\], що перекладають з інтерфейсу зовнішнього компонента на інтерфейс \([*API*](#upper-half-separated-presentation-open-host-service) або [*SPI*](#lower-half-pedestal-abstraction-layer-anticorruption-layer)\), визначений у термінах бізнес\-логіки\. Така непряма взаємодія не лише робить основну масу коду системи легкою для перенесення, тестування й запуску в ізоляції, а й дає змогу замінювати зовнішні компоненти та змінювати інтерфейси бізнес\-логіки або навіть її внутрішню структуру пізно в [життєвому циклі проєкту](<Architecture and product life cycle>)\.

Хоча різні види *Hexagonal Architecture* де\-факто є індустріальним стандартом, вони не позбавлені недоліків: [додатковий шар непрямої взаємодії](https://en.wikipedia.org/wiki/Fundamental_theorem_of_software_engineering) потребує ретельного планування з розумінням того, як система еволюціонуватиме, які види зовнішніх компонентів треба буде інтегрувати або на яких платформах система має працювати\. Він також додає шаблонний код і заважає агресивній оптимізації продуктивності, що покладалася б на особливості зовнішнього компонента, інтегрованого зараз\.

<a id="performance"></a>

### Продуктивність

*Hexagonal Architecture* - дивна істота з погляду продуктивності\. Узагальнені інтерфейси між ядром і *adapters* заважають оптимізації всієї системи й можуть додавати перемикання контексту\. Водночас кожен *adapter* концентрує весь специфічний для постачальника код для своєї зовнішньої залежності, що робить *adapter* ідеальним єдиним місцем для агресивної оптимізації експертом або консультантом, який добре знає адаптоване стороннє програмне забезпечення, але не має часу вивчати деталі вашої бізнес\-логіки\. Отже, одні можливості оптимізації втрачаються, а інші з'являються\.

Іноді система може виграти від прямої комунікації між *adapters*\. Однак це вимагає, щоб кілька з них були сумісними або поліморфними; у такому разі ваша *Hexagonal Architecture* фактично може бути різновидом неглибокої [*Hierarchy*](<Hierarchy>)\. Приклади включають сервіс, що використовує кілька баз даних, які синхронізуються через [*Change Data Capture*](https://www.dremio.com/wiki/change-data-capture/) \(*CDC*\), або телефонний шлюз, що з'єднує різні види голосових пристроїв\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Hexagonal%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Hexagonal%20Architecture.png" alt="Потік даних між adapters Hexagonal Architecture." loading="lazy" width=92%/>
</a>
</div>

<a id="dependencies"></a>

### Залежності

Кожен [*adapter*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) розриває залежність між ядром, що містить бізнес\-логіку, і адаптованим компонентом\. Це робить усі компоненти системи взаємно незалежними - і легко замінними та еволюційними - за винятком самих *adapters*, які достатньо малі, щоб бути переписаними за потреби\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Hexagonal%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Hexagonal%20Architecture.png" alt="У Hexagonal Architecture кожен adapter залежить від ядра і компонента або протоколу, який він адаптує." loading="lazy" width=88%/>
</a>
</div>

Утім, є прихована пастка проєктування [*дірявої абстракції*](https://en.wikipedia.org/wiki/Leaky_abstraction) - інтерфейсу, який виглядає узагальненим, але контракт якого відповідає компоненту, що він інкапсулює, через що змінити постачальника зовнішнього компонента значно важче, ніж очікувалося\.

<a id="applicability"></a>

### Застосовність

*Hexagonal Architecture* <ins>корисна</ins> для:

- *Середніх або більших компонентів\.* Програмістам не потрібно вивчати деталі зовнішніх технологій, і вони можуть зосередитися на бізнес\-логіці\. Код ядра стає меншим, оскільки всі деталі керування зовнішніми компонентами переміщуються в їхні *adapters*\.
- *Кросплатформної розробки\.* Ядро природно кросплатформне, бо не залежить від жодних \(платформоспецифічних\) бібліотек або фреймворків\.
- *Довгоживучих продуктів*\. Технології приходять і йдуть, ваш продукт залишається\. Завжди будьте готові змінити технології, які він використовує\.
- *Незнайомого домену\.* Ви не знаєте, яке навантаження має витримувати ваша база даних\. Ви не знаєте, чи обрана бібліотека достатньо стабільна для ваших потреб\. Будьте готові замінити постачальників навіть після публічного релізу продукту\.
- *Автоматизованого тестування\.* [Заглушки й mock-об'єкти](https://stackoverflow.com/questions/3459287/whats-the-difference-between-a-mock-stub) чудово зменшують навантаження на тестові сервери\. А заглушки для [SPI](#lower-half-pedestal-abstraction-layer-anticorruption-layer), які ви написали самі, - це простіше простого\.
- *Нульової толерантності до помилок\.* SPI дають змогу відтворювати події\. Якщо ваша бізнес\-логіка детермінована, ви можете [відтворювати помилки користувачів у своєму офісі](http://ithare.com/chapter-vc-modular-architecture-client-side-on-debugging-distributed-systems-deterministic-logic-and-finite-state-machines/)\.


*Hexagonal Architecture* <ins>не добра</ins> для:

- *Малих компонентів\.* Якщо бізнес\-логіки мало, майже нічого захищати, тоді як накладні витрати на визначення [SPI](#lower-half-pedestal-abstraction-layer-anticorruption-layer) і написання *adapters* для них високі порівняно із загальним часом розробки\.
- *Проєктів “написав і забув”\.* Ви не хочете витрачати час на довгострокову живучість свого коду\.
- *Швидкого старту*\. Вам треба показати результати просто зараз\. Немає часу на добру архітектуру\.
- *Низької затримки*\. *Adapters* сповільнюють комунікацію\. Це частково пом'якшується створенням [каналів прямої комунікації](#performance) між *adapters*, щоб обходити ядро\.


<a id="relations"></a>

### Відносини

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Hexagonal%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Hexagonal%20Architecture.png" alt="Діаграми Hexagonal Architecture з монолітним ядром, шаруватим ядром і Cell." loading="lazy" width=100%/>
</a>
</div>

*Hexagonal Architecture*:

- Є різновидом [*Plugins*](<Plugins>)\.
- Може бути неглибокою [*Hierarchy*](<Hierarchy>)\.
- Реалізує [*Monolith*](<Monolith>) або [*Layers*](<Layers>)\.
- Розширює [*Monolith*](<Monolith>), [*Layers*](<Layers>) або [*Services*](<Services>) одним або двома шарами [*Adapters*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>)\.
- [Сімейство патернів *MVC*](#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine) також [походить](<Pipelines in architectural patterns>) від [*Pipeline*](<Pipeline>)\.


<a id="variants-by-placement-of-adapters"></a>

## Варіанти за розміщенням adapters

У розподіленій або асинхронній *Hexagonal Architecture* є варіація щодо розгортання [*adapters*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), які можуть розміщуватися з компонентами, які вони адаптують, або поруч із ядром:

<a id="adapters-on-the-external-component-side"></a>

### Adapters на боці зовнішнього компонента

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Hexagonal%20-%20Adapters%20with%20Components.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Hexagonal%20-%20Adapters%20with%20Components.png" alt="Adapters, розміщені разом із зовнішніми компонентами, перекладають одне повідомлення від ядра у кілька викликів до адаптованих компонентів." loading="lazy" width=93%/>
</a>
</div>

Якщо ваша команда володіє адаптованим компонентом, *adapter* можна розмістити поруч із ним\. Зазвичай це має сенс, бо одне доменне повідомлення \(спроєктоване в термінах вашої бізнес\-логіки\) схильне розгортатися в серію викликів до зовнішнього компонента\. Що менше повідомлень ви надсилаєте, то швидша ваша система\.

<a id="adapters-on-the-core-side"></a>

### Adapters на боці ядра

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Hexagonal%20-%20Adapters%20with%20the%20Core.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Hexagonal%20-%20Adapters%20with%20the%20Core.png" alt="Adapters для зовнішніх сервісів і спільної бази даних розміщені разом із ядром." loading="lazy" width=100%/>
</a>
</div>

Іноді потрібно адаптувати зовнішній сервіс, який ви не контролюєте\. У такому разі єдиний реальний варіант - розмістити його *adapter* разом із вашою логікою ядра\. Для монолітного ядра \([*Ports and Adapters*](#ports-and-adapters-hexagonal-architecture)\) *adapters* можуть працювати в процесі ядра як звичайні модулі\. Розподілене ядро \([*Cell*](#cell-cluster-domain)\) вимагає, щоб *adapters* були самостійними компонентами, які, однак, можуть розміщуватися й розгортатися разом із ядром як [*Sidecars*](<Proxy#on-the-system-side-sidecar>)\.

<a id="variants-by-encapsulation"></a>

## Варіанти за інкапсуляцією

У більшості випадків компонент або підсистема бере участь у двох видах комунікації:

- Вхід/вихід від клієнтів, користувачів або мережевих пристроїв, які ми [малюємо на верхньому боці діаграм](<Metapatterns#the-system-of-coordinates>)\. Ці події ініціюють сценарії використання застосунку, тому їх називають [*primary* або *driving*](https://alistair.cockburn.us/hexagonal-architecture)\.
- Дії та виклики, ініційовані самим компонентом під час виконання сценарію використання\. Вони зазвичай спрямовані на інфраструктуру або зовнішні сервіси, називаються [*secondary* або *driven*](https://alistair.cockburn.us/hexagonal-architecture) і малюються на нижньому боці\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Hexagonal%20-%20Driving%20and%20Driven.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Hexagonal%20-%20Driving%20and%20Driven.png" alt="Ядро системи ізольоване adapters для такої комунікації: потік даних, входи REST і SSH; доступ до бази даних і бібліотеки; вихідний потік publish/subscribe." loading="lazy" width=100%/>
</a>
</div>

> Клієнтські вихідні *adapters*, такі як *view* у [*MVC*](#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine) або *responder* в [*ADR*](#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine), розглядаються як *primary*, навіть якщо їх викликає бізнес\-логіка\. Причина в тому, що такий *adapter* є частиною циклу зворотного зв'язку клієнта, який керує поведінкою системи\.

Ми можемо захистити компонент від його середовища, вставивши *adapters* у його *primary*, *secondary* або обидва шляхи комунікації:

<a id="upper-half-separated-presentation-open-host-service"></a>

### Верхня половина: [Separated Presentation](<Proxy#user-interface-presentation-layer-separated-presentation-command-line-interface-cli-graphical-user-interface-gui-frontend-human-machine-interface-hmi-man-machine-interface-mmi-operator-interface>), [Open Host Service](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Hexagonal%20-%20Driving.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Hexagonal%20-%20Driving.png" alt="Компонент надає API, який викликається GUI adapter для користувача системи, REST adapter для вебзастосунку і gRPC adapter для програмного клієнта." loading="lazy" width=100%/>
</a>
</div>

Ізоляція на вхідному \([*primary*, *driving*](https://alistair.cockburn.us/hexagonal-architecture)\) боці досягається проєктуванням *Application Programming Interface* \(*API*\), що надає доступ до сценаріїв використання вашого компонента, заради реалізації яких існує ваше програмне забезпечення, і написанням *adapters*, які перекладають ваш *API* у щось зручне для кожного виду комунікації, використовуваного вашими клієнтами\. Наприклад, вам можуть знадобитися настільний GUI, мобільний GUI, CLI, вебзастосунок \(REST\) і клієнтські \(JSON або gRPC\) *adapters*, усі побудовані поверх API вашого компонента\.

Ізоляція вхідного боку дає змогу використовувати вашу систему в різних середовищах і ролях, а також забезпечує автоматизоване тестування її бізнес\-логіки без важких для підтримки GUI\-тестів\.

> Хоча може здаватися, що бізнес\-логіка системи не може залежати від її [*інтерфейсу*](<Layers#interface-api-or-ui>) \(GUI або веб API\), бо саме інтерфейс викликає бізнес\-логіку, насправді бізнес\-логіка має підготувати дані, які повертає, у форматі, оголошеному інтерфейсом \(для вебпротоколу\), або вивести запитані дані у віджет \(для GUI\)\. Тому незалежність бізнес\-логіки потребує [*Adapter*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) для перекладу між доменними термінами, природними для бізнес\-логіки, і форматом даних, який використовує вебпротокол або GUI-фреймворк, що викликає бізнес\-логіку\.

[*Separated Presentation*](https://martinfowler.com/eaaDev/SeparatedPresentation.html) захищає бізнес\-логіку \(*model*\) від залежності на [*Presentation Layer*](<Proxy#user-interface-presentation-layer-separated-presentation-command-line-interface-cli-graphical-user-interface-gui-frontend-human-machine-interface-hmi-man-machine-interface-mmi-operator-interface>) \[[DDD](<Books referenced#ddd>)\] \(взаємодії з користувачем системи через вікно, командний рядок або вебсторінку\)\. Є [велика різноманітність](https://blog.ircmaxell.com/2014/11/alternatives-to-mvc.html) таких патернів, широко відомих як альтернативи *Model\-View\-Controller* \(*MVC*\), які утворюють три структурно різні групи:

- Двонапрямний потік - *view* \(компонент, звернений до користувача\) і приймає вхід, і створює вихід, і часто між ним та основною системою є додатковий *adapter*, що дає [*Layers*](<Layers>)\. Ці патерни утворюють сімейство [*Model\-View\-Presenter* \(*MVP*\)](#model-view-presenter-mvp-model-view-adapter-mva-model-view-viewmodel-mvvm-model-1-mvc1-document-view)\.
- Однонапрямний потік - *controller* приймає вхід, тоді як *view* лише створює вихід, [утворюючи](<Pipelines in architectural patterns#model-view-controller-mvc>) різновид [*Pipeline*](<Pipeline>)\. Такі патерни [пов'язані з *Model\-View\-Controller* \(*MVC*\)](#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine)\.
- Ієрархічні патерни з кількома *models*, [обговорені](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>) у розділі [*Hierarchy*](<Hierarchy>)\.


*Open Host Service* \[[DDD](<Books referenced#ddd>)\] - це корпоративний патерн про надання функціональності для використання іншими компонентами \(звідси назва\) через публікацію стабільного інтерфейсу, відомого як *Published Language* \[[DDD](<Books referenced#ddd>)\]\. Оскільки предметний сервіс має бути здатним змінюватися, а його клієнти можуть відрізнятися потребами, вимагаючи кількох *Published Languages*, *Open Host Service* зазвичай має *adapter* для кожної *Published Language*, яку надає, так само як *Separated Presentation* робить це для підтримуваних *UI*\.

> Як часто буває з патернами, є невелика різниця між тим, що клієнтський бік включає в *Separated Presentation* і *Open Host Service*: останній патерн включає adapters для інтерфейсів *Publish\-Subscribe*\. Жоден із цих двох патернів не надає непрямої взаємодії для вхідних даних або потоків подій\.

<a id="lower-half-pedestal-abstraction-layer-anticorruption-layer"></a>

### Нижня половина: [Pedestal](<Services#inexact-device-drivers-pedestal>), [Abstraction Layer, Anticorruption Layer](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Hexagonal%20-%20Driven.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Hexagonal%20-%20Driven.png" alt="Ядро використовує adapters для виклику бази даних, бібліотеки і зовнішнього сервісу." loading="lazy" width=93%/>
</a>
</div>

У багатьох випадках вам потрібно захистити компонент від його залежностей\. Якщо основна маса вашого коду залежить від певного зовнішнього постачальника сервісу або компонента, ви стикаєтеся з великим ризиком, званим [*прив'язкою до постачальника*](https://en.wikipedia.org/wiki/Vendor_lock-in): цей постачальник може припинити існування, бути придбаним і вбитим більшою компанією або значно підвищити ціну своїх сервісів\. Тому краще визначити *Service Provider Interface* \(*SPI*\) у термінах вашої бізнес\-логіки й написати *adapter* між ним і API зовнішнього постачальника\. Так ви зможете змінити зовнішнього постачальника, просто переписавши *adapter*\. Також буде легко перейти на нові версії API постачальника\. Набір *adapters* до сервісів, які використовує компонент, називається *Anticorruption Layer* \[[DDD](<Books referenced#ddd>)\], бо він захищає компонент від будь\-яких зовнішніх змін\.

Подібна ситуація є у вбудованому та системному програмуванні, де програмне забезпечення стикається з апаратним забезпеченням\. Апаратний компонент зазвичай перебуває у виробництві лише кілька років, перш ніж його замінить новіший і часто несумісний чип\. Ви маєте переконатися, що ваша бізнес\-логіка може працювати на будь\-якому апаратному забезпеченні, яке надає потрібні їй функції, тому пишете апаратно\-специфічні [*drivers*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), що адаптують інтерфейс цільового обладнання до очікувань вашої бізнес\-логіки\. *Drivers* утворюють [*Hardware Abstraction Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), тоді як уся архітектура називається [*Pedestal*](#pedestal)\.

Ще один поширений випадок - платформна незалежність: вам може знадобитися запускати код під різними операційними системами або хмарними оркестраторами, що потребує [*OS Abstraction Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) \(*OSAL*\) або [*Platform Abstraction Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) \(*PAL*\)\. І ви навіть можете використати [*Database Abstraction Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) \(*DAL*\), щоб почуватися безпечніше\.

> Вбудоване програмне забезпечення й операційні системи [не запускають сценарії використання](<Four kinds of software#control-real-time-hardware-input>) - вони реагують на події, що надходять від апаратного забезпечення\. Цей факт ламає модель *Hexagonal Architecture* про [*driving* і *driven* adapters](#variants-by-encapsulation): будь\-який апаратний компонент може керувати частиною поведінки системи, але жоден із них не ініціює сценарії використання\.

Додаткова перевага ізоляції від інфраструктури й зовнішніх сервісів через [*secondary* або *driven*](https://alistair.cockburn.us/hexagonal-architecture) *adapters* - можливість запускатися проти [*test doubles*](https://martinfowler.com/bliki/TestDouble.html): локальних [*stubs* або *mocks*](https://stackoverflow.com/questions/3459287/whats-the-difference-between-a-mock-stub), що замінюють зовнішню залежність, заощаджуючи час і гроші на тестуванні\. Вони також дають змогу реалізовувати бізнес\-логіку паралельно з бенчмаркінгом зовнішніх сервісів, які вона використовуватиме, і навіть замінити постачальника сервісу пізно в [життєвому циклі проєкту](<Architecture and product life cycle>)\.

> *Stubs* і *mocks* - це [*test doubles*](https://martinfowler.com/bliki/TestDouble.html), спрощені заміни реальних компонентів\. Їх використовують для запуску бізнес\-логіки в ізоляції, без потреби розгортати важкі бібліотеки або сервіси, від яких логіка може залежати\. *Stub* підтримує один сценарій використання в одному тестовому випадку, тоді як *mock* узагальненіший: його поведінка програмується окремо для кожного тесту\.

<a id="full-encapsulation-ports-and-adapters"></a>

### Повна інкапсуляція: [Ports and Adapters](#ports-and-adapters-hexagonal-architecture)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Hexagonal%20-%20Full%20Isolation.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Hexagonal%20-%20Full%20Isolation.png" alt="Система з ядром, повністю ізольованим adapters від входів і виходів. Ядро залежить лише від власних інтерфейсів." loading="lazy" width=100%/>
</a>
</div>

Повна ізоляція бізнес\-логіки, коли і *driving*, і *driven* комунікація опосередковується *adapters*, не лише збирає переваги обох описаних вище підходів, а й спрощує головну кодову базу, бо вся бізнес\-логіка написана у власних термінах, званих *ubiquitous language* \[[DDD](<Books referenced#ddd>)\]\. Це також знижує когнітивну складність, із якою стикаються її програмісти, бо їм не потрібно вивчати жодної зовнішньої технології, і [дає змогу відтворювати події для відтворення помилок](http://ithare.com/chapter-vc-modular-architecture-client-side-on-debugging-distributed-systems-deterministic-logic-and-finite-state-machines/) \(*будь\-яка відтворювана помилка - мертва помилка*\), якщо бізнес\-логіка детермінована\.

Патерн повної ізоляції бізнес\-логіки відомий як [*Ports and Adapters*](https://herbertograca.com/2017/09/14/ports-adapters-architecture/), тобто початкова [*Hexagonal Architecture*](https://alistair.cockburn.us/hexagonal-architecture)\.

<a id="examples"></a>

## Приклади

Кілька патернів застосовують принципи *Hexagonal Architecture* різною мірою:

- Патерни [сімейства *MVP*](#model-view-presenter-mvp-model-view-adapter-mva-model-view-viewmodel-mvvm-model-1-mvc1-document-view) додають один або два шари непрямої взаємодії між GUI або вебфреймворком і бізнес\-логікою\.
- Патерни [сімейства *MVC*](#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine) використовують окремі *adapters* для вхідного й вихідного потоків\.
- [*Pedestal*](#pedestal) обгортає кожен апаратний компонент *driver*\.
- [*Ports and Adapters*](#ports-and-adapters-hexagonal-architecture) повністю ізолює бізнес\-логіку системи від будь\-яких залежностей\.
- Є кілька [споріднених архітектур із шаруватими *cores*](#ddd-style-hexagonal-architecture-onion-architecture-clean-architecture)\.
- [*Cell*](#cell-cluster-domain) ізолює групу сервісів від решти системи\.


<a id="model-view-presenter-mvp-model-view-adapter-mva-model-view-viewmodel-mvvm-model-1-mvc1-document-view"></a>

### Model\-View\-Presenter \(MVP\), Model\-View\-Adapter \(MVA\), Model\-View\-ViewModel \(MVVM\), Model 1 \(MVC1\), Document\-View

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/MVP.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/MVP.png" alt="Потік керування Model-View-Presenter є циклом, що починається з GUI операційної системи, обробляється view, переходить до presenter, потім вниз до model і назад до операційної системи." loading="lazy" width=100%/>
</a>
</div>

Патерни в стилі *MVP* пропускають вхід і вихід користувача через один або кілька [*Presentation Layers*](<Proxy#user-interface-presentation-layer-separated-presentation-command-line-interface-cli-graphical-user-interface-gui-frontend-human-machine-interface-hmi-man-machine-interface-mmi-operator-interface>)\. Кожен патерн включає:

- *View* - інтерфейс, виставлений користувачам\. У термінах *Hexagonal Architecture* це *adapter* для GUI-фреймворку операційної системи\.
- Необов'язковий проміжний шар, що перекладає між *view* і *model*, корисний, коли внутрішнє представлення домену в *model* розходиться з тим, як його представляє користувачам *view*\. Саме цей компонент відрізняє патерни і за назвою, і за функцією\.
- *Model* - бізнес\-логіка й інфраструктура всієї системи, тепер незалежна від способу представлення \(CLI, UI або web\)\.


*Document\-View* \[[POSA1](<Books referenced#posa1>)\] і [*Model 1*](https://stackoverflow.com/questions/796508/what-is-the-actual-difference-between-mvc-and-mvc-model2) \(*MVC1*\) пропускають проміжний шар і з'єднують *view* безпосередньо з *model* \(*document*\)\. Це найпростіші патерни [*Separated Presentation*](https://martinfowler.com/eaaDev/SeparatedPresentation.html) для UI та вебзастосунків відповідно\.

У [*Model\-View\-Presenter*](https://herbertograca.com/2017/08/17/mvc-and-its-variants/#model-view-presenter) \(*MVP*\) *presenter* \([*Supervising Controller*](https://martinfowler.com/eaaDev/SupervisingPresenter.html)\) приймає вхід від *view*, інтерпретує його як виклик одного з методів *model*, отримує результати виклику й показує їх у *view*, який часто повністю дурний \([*Passive View*](https://martinfowler.com/eaaDev/PassiveScreen.html)\)\. Складна система може мати кілька пар *view\-presenter*, по одній на кожен екран UI\.

[*Model\-View\-Adapter*](https://blog.ircmaxell.com/2014/11/alternatives-to-mvc.html#MVA-Model-View-Adapter) \(*MVA*\) дуже схожий на *MVP*, але вибирає *adapter* окремо для кожної сесії, повторно використовуючи *view*\. Наприклад, неавторизований користувач, звичайний користувач і адміністратор отримували б доступ до *model* через різні *adapters*, які показували б їм лише дані й дії, доступні з їхніми дозволами\.

[*Model\-View\-ViewModel*](https://herbertograca.com/2017/08/17/mvc-and-its-variants/#model-view-view_model) \(*MVVM*\) використовує посередник зі станом \(*ViewModel* або [*Presentation Model*](https://martinfowler.com/eaaDev/PresentationModel.html)\), що нагадує [*Response Cache*](<Proxy#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache>), [*Materialized View*](<Polyglot Persistence#memory-image-materialized-view>), [*Reporting Database*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) або *Read Model* із [*CQRS*](<Layered Services#command-query-responsibility-segregation-cqrs>): він зберігає всі дані, показані у *view*, у формі, зручній для [зв'язування](https://en.wikipedia.org/wiki/Data_binding) з боку *view*\. Зміни у *view* поширюються до *ViewModel*, який перекладає їх у запити до нижчого застосунку \(справжньої *model*\)\. Зміни в *model* \(незалежні або спричинені діями користувача\) поширюються до *ViewModel* і зрештою до *view*\.

Усі ці патерни використовують віджети сучасних операційних систем або GUI-фреймворків, які обробляють введення мишею та клавіатурою, тим самим [усуваючи](https://mvc.givan.se/papers/Twisting_the_Triad.pdf) потребу в окремому \(вхідному\) *controller* \(див\. [нижче](#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine)\)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/MVP%20-%20subtypes.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/MVP%20-%20subtypes.png" alt="Діаграми MVP з парою view-presenter для кожного екрана, MVA з різними adapters для різних видів користувачів, MVVM з даними у ViewModel, а також прості Document-View і Model 1." loading="lazy" width=100%/>
</a>
</div>

<a id="model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine"></a>

### Model\-View\-Controller \(MVC\), Action\-Domain\-Responder \(ADR\), Resource\-Method\-Representation \(RMR\), Model 2 \(MVC2\), Game Development Engine

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/MVC.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/MVC.png" alt="Потік керування в Model-View-Controller починається з подій миші, які обробляє controller, що викликає model, яка викликає view, що оновлює дисплей." loading="lazy" width=100%/>
</a>
</div>

Коли вхід і вихід вашого представлення розходяться \(сирі рухи миші проти 3D-графіки в UI, HTTP-запити проти HTML-сторінок на вебсайтах\), має сенс розділити [*Presentation Layer*](<Proxy#user-interface-presentation-layer-separated-presentation-command-line-interface-cli-graphical-user-interface-gui-frontend-human-machine-interface-hmi-man-machine-interface-mmi-operator-interface>) на окремі компоненти для входу й виходу\.

*Model\-View\-Controller* \(*MVC*\) \[[POSA1](<Books referenced#posa1>), [POSA4](<Books referenced#posa4>)\] дає змогу кросплатформно розробляти рукописні UI-застосунки \(що було необхідним до появи універсальних UI-фреймворків\), абстрагуючи *model* системи \(її головну логіку й дані, ядро *Hexagonal Architecture*\) від її [користувацького інтерфейсу](<Layers#interface-api-or-ui>), що містить платформоспецифічні *controller* \(вхід\) і *view* \(вихід\):

- *Controller* перекладає сирий вхід у виклики API бізнес\-центричної model\. Він також може приховувати або блокувати віджети у *view*, коли це потрібно через вхід або якщо змінюється стан *model*\.
- *Model* - це основна маса UI\-агностичного коду, що виконує запити *controller* і сповіщає *view* та, необов'язково, *controller*, коли змінюються її дані\.
- Отримавши сповіщення, *view* читає, трансформує й представляє користувачеві підмножину даних *model*, яку охоплює\.


Кожен віджет на екрані [може мати](https://martinfowler.com/eaaDev/uiArchs.html#ModelViewController) власну пару *model\-view*\. Відсутність проміжного шару між *view* і *model* робить *view* важковаговим, бо він має перекладати формат даних *model* у щось придатне для представлення користувачам - недолік, який виправляють тришарові [патерни *MVP*, обговорені вище](#model-view-presenter-mvp-model-view-adapter-mva-model-view-viewmodel-mvvm-model-1-mvc1-document-view)\.

І [*Action\-Domain\-Responder*](https://github.com/pmjones/adr#action-domain-responder) \(*ADR*\), і [*Resource\-Method\-Representation*](https://herbertograca.com/2018/08/31/resource-method-representation/) \(*RMR*\) є патернами вебшару\. *Action* \(*method*\) приймає запит, викликає *domain* \(*resource*\), щоб внести зміни й отримати дані, і передає результати до *responder* \(*representation*\), який готує повідомлення відповіді або вебсторінку\. *ADR* технологічно нейтральний, тоді як *RMR* HTTP\-центричний\.

[*Model 2*](https://stackoverflow.com/questions/796508/what-is-the-actual-difference-between-mvc-and-mvc-model2) \(*MVC2*\) - схожий патерн зі світу Java з інтеграційною логікою, [реалізованою](https://github.com/pmjones/adr/blob/master/MVC-MODEL-2.md) у *controller*\.

[*Game development engine*](https://slideplayer.com/slide/12426213/) створює вищорівневу абстракцію над входом від миші / клавіатури / джойстика і виходом до звукової карти / GPU, тоді як потужніші рушії можуть також [моделювати фізику](https://discussions.unity.com/t/unity3d-architecture/565787) і взаємодії персонажів\. Роль дуже схожа на те, що робив початковий *MVC*, з кількома відмінностями:

- Іграм часто доводиться працювати з низькорівневими й дуже балакучими інтерфейсами апаратних компонентів, тому вхід і вихід розташовані на нижньому боці системної діаграми\.
- Сам фреймворк утворює згуртований шар, стаючи різновидом [*Microkernel*](<Microkernel>)\.


Ще одна відмінність полягає в тому, що хоча *MVC* дає змогу змінювати цільові платформи шляхом переписування своїх дрібних компонентів \(*view* і *controller*\), ви навряд чи змінюватимете свій ігровий фреймворк; натомість саме фреймворк робить усі платформи однаковими для вашого коду\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/MVC%20-%20subtypes.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/MVC%20-%20subtypes.png" alt="Діаграми MVC з окремою парою view-controller для кожного віджета, ADR і RMR, де action викликає responder, Model 2 з оркеструючим controller і game development engine." loading="lazy" width=100%/>
</a>
</div>

<a id="pedestal"></a>

### [Pedestal](<Services#inexact-device-drivers-pedestal>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Pedestal.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Pedestal.png" alt="Pedestal має керівний шар, що опосередковує апаратні драйвери, які обгортають кожен апаратний компонент. Операційна система додає kernel між драйверами і застосунком, що їх використовує." loading="lazy" width=100%/>
</a>
</div>

[*Pedestal*](https://alistair.cockburn.us/hexagonal-architecture) названий за формою своєї діаграми й описує систему, що керує кількома апаратними компонентами\. З одного боку, програмне забезпечення пишеться й стабілізується роками\. З іншого боку, для кожного виду апаратного компонента є багато версій і навіть постачальників, і вони змінюються з роками\. Тому основна маса програмного забезпечення, що містить системну логіку \(звану [*control*](<Orchestrator>)\), роз'єднується з обладнанням, яким керує, через використання апаратно-специфічних [*drivers*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>)\. У результаті зміни в обладнанні потребують оновлення лише відповідних *drivers*, а бізнес\-логіка лишається неушкодженою\.

Подібний патерн використовується з [*OS kernels*](<Microkernel#operating-system>), з поправкою на те, що бізнес\-логіка тепер розміщується в користувацьких застосунках, а *kernel* діє як [додатковий шар непрямої взаємодії](https://en.wikipedia.org/wiki/Fundamental_theorem_of_software_engineering)\.

<a id="ports-and-adapters-hexagonal-architecture"></a>

### [Ports and Adapters](#full-encapsulation-ports-and-adapters), Hexagonal Architecture

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Monolithic%20Hexagonal.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Monolithic%20Hexagonal.png" alt="Adapters Hexagonal Architecture перекладають між інтерфейсами її ядра та інтерфейсами адаптованих зовнішніх компонентів." loading="lazy" width=100%/>
</a>
</div>

[*Ports and Adapters*](https://alistair.cockburn.us/hexagonal-architecture/) - початкова *Hexagonal Architecture* - забезпечує повну ізоляцію своєї бізнес\-логіки \(ядра\), ін'єктуючи *adapters* в усі її [шляхи комунікації](#variants-by-encapsulation)\. У результаті ядро залежить лише від інтерфейсів, званих *ports* \(звідси назва патерну\), які сам визначає, з перевагами, обговореними [раніше в цьому розділі](#full-encapsulation-ports-and-adapters)\.

Так само як [*MVC*](#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine), на якому він базується, *Ports and Adapters* не переймається вмістом або структурою свого ядра: він цілком про ізоляцію ядра від його середовища\. Ядро може мати всередині [*Layers*](<Layers>), [*Modules*](<Services#synchronous-modules-modular-monolith-modulith>) або навіть [*Plugins*](<Plugins>), але патерн нічого про них не говорить\.

<a id="ddd-style-hexagonal-architecture-onion-architecture-clean-architecture"></a>

### DDD\-Style Hexagonal Architecture, Onion Architecture, Clean Architecture

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Layered%20Hexagonal.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Layered%20Hexagonal.png" alt="Потоки керування для зміни сутності у пуристичному Domain-Driven Design, прагматичному Domain-Driven Design і Onion Architecture." loading="lazy" width=100%/>
</a>
</div>

Оскільки *Hexagonal Architecture* побудована на ідеї [*Domain\-Driven Design*](https://en.wikipedia.org/wiki/Domain-driven_design) \(*DDD*\) ізолювати бізнес\-логіку за допомогою [*Adapters*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) \(див\. патерни [*Anticorruption Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) і [*Open Host Service*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>)\), її швидко інтегрували назад у DDD \[[LDDD](<Books referenced#lddd>)\]\. Однак, оскільки *Ports and Adapters* з'явилися пізніше за [оригінальну книгу DDD](<Books referenced#ddd>), немає універсальної згоди щодо того, як ця архітектура має працювати:

- Найчистіший спосіб - щоб шар [*domain*](<Layers#domain-business-rules-or-model>) не мав нічого спільного з базою даних: за цього підходу [*application*](<Layers#application-use-cases-or-integration>) просить [*repository*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) \(*adapter* бази даних\) створити *aggregates* \(доменні об'єкти\), потім виконує бізнес\-дії над aggregates і наказує repository зберегти змінені aggregates назад у базу даних\.
- Інші кажуть, що на практиці логіці всередині aggregate може знадобитися читати додаткову інформацію з бази даних або навіть залежати від результату збереження частин aggregate\. Отже, саме aggregate, а не *application*, має зберігати свої зміни, і логіка доступу до бази даних просочується в доменний шар\.
- [*Onion Architecture*](https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/) \(значення назви див\. в [оригінальній статті](https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/)\), один із ранніх розвитків *Hexagonal Architecture* і DDD, завжди розділяє доменний шар на *domain model* і *domain services*\. Шар *domain model* містить класи з бізнес\-даними й бізнес\-логікою, які завантажуються та зберігаються шаром *domain services* безпосередньо над ним\. А верхній шар *application services* керує сценаріями використання, викликаючи і domain services, і *domain model*\.
- Є також [*Clean Architecture*](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html), яка, здається, узагальнює наведені вище підходи, не заглиблюючись у практичні деталі, тому спосіб, яким вона зберігає aggregates, лишається загадкою\.


<a id="cell-cluster-domain"></a>

### Cell, Cluster, Domain

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Cell.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Cell.png" alt="Кілька підсервісів, що комунікують між собою, обгорнуті Cell Gateway, який приймає клієнтські запити, adapters для вихідної комунікації і plugin." loading="lazy" width=100%/>
</a>
</div>

[*Cell*](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md) \(назва WSO2\), *Cluster* \[[DEDS](<Books referenced#deds>)\] або [*Domain*](https://www.uber.com/en-UA/blog/microservice-architecture/) \(назва Uber\) - це інкапсульований кластер [*Services*](<Services>), який реалізує піддомен і зазвичай розгортається як єдина одиниця\. Він змодельований за живою клітиною, вміст якої ізольований мембраною\. [Як правило](https://learn.microsoft.com/en-us/azure/architecture/patterns/choreography) \[[DEDS](<Books referenced#deds>)\], комунікація всередині *Cell* синхронна, що дає змогу складним [*оркестрованим*](<Orchestration>) сценаріям використання, які залучають тісно зв'язані компоненти *Cell*\. Навпаки, *Cells* зазвичай слабко зв'язані, а комунікації між ними схильні бути асинхронними \([*choreography*](<Choreography>)\)\.

 *Cell* може природно виникнути, коли [*піддоменний сервіс*](<Services#whole-subdomain-sub-domain-services-macroservices>) стає завеликим для комфортної розробки, що зазвичай означає, що принаймні його [*доменний* шар](<Layers#domain-business-rules-or-model>) \(уже обмежений одним піддоменом\) треба поділити на компоненти підпіддоменів\. Якщо інші шари лишаються неушкодженими, це веде до [*Sandwich*](<Sandwich>), інакше результатом є підсистема [*Services*](<Services>) або [*Pipeline*](<Pipeline>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Cell%20-%20Basic%20-%20Subtypes.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Cell%20-%20Basic%20-%20Subtypes.png" alt="Діаграми для: Cell із Sandwich, Cell із сервісами і Cell із Pipeline." loading="lazy" width=88%/>
</a>
</div>

Інший спосіб появи *Cell* - коли архітектори надто зобов'язали себе щодо [*Microservices*](<Services#part-of-a-subdomain-microservices>), поступово [запровадили сотні з них](https://www.uber.com/en-UA/blog/microservice-architecture/) і перетворили свій проєкт на [*Microservice Hell*](https://www.reddit.com/r/programming/comments/10xvltx/microservice_hell/)\. Тепер їм потрібно згрупувати свої сервіси, щоб:

- Мати чітку високорівневу картину того, що відбувається в системі\.
- Відрізати випадкові залежності між сервісами та командами за ними\.
- Поліпшити затримку, розміщуючи поруч сервіси, які інтенсивно взаємодіють\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Cell%20-%20Basic%20-%20Evolutions.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Cell%20-%20Basic%20-%20Evolutions.png" alt="Шарувата система перетворюється на Cell на основі Sandwich. Група самостійних сервісів агрегується в Cell за Cell Gateway." loading="lazy" width=100%/>
</a>
</div>

У найпростішій реалізації вміст *Cell* приховано від клієнтів *Cell* за [*Cell Gateway*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), який діє як [*Open Host Service*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), дозволяючи змінювати будь\-що всередині *Cell* за бажанням без впливу на зовнішній світ\.

> На практиці є три види вихідного трафіку: відповіді на вхідні клієнтські запити, pub/sub-сповіщення і запити до зовнішніх сервісів\. У *Cell* відповіді точно проходять через *Cell Gateway* або генеруються ним\. Справді, відповідь зазвичай повторно використовує транспорт запиту, тому якщо запит прибуває до *Gateway*, відповідна відповідь також має починатися там\. *Notifications* важче визначити: з одного боку, вони є частиною API *Cell*, про який дбає *Gateway*\. Однак це означає, що нутрощі *Cell* мають знати про існування *Gateway*, щоб використовувати його для сповіщень, створюючи залежність, яка порушує [нормальний порядок для *шаруватої системи*](<Layers#dependencies>)\. Нарешті, вихідні запити обходять *Cell Gateway*, чия роль обмежена API *Cell*\.

Краще розвинені *Cells* використовують [*Adapters*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) для вихідних запитів, щоб побудувати [*Anticorruption Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), який захищає вміст *Cell* від змін у її середовищі\. Зверніть увагу, що, на відміну від [*Ports and Adapters*](#ports-and-adapters-hexagonal-architecture), для бази або баз даних *Cell* немає *Adapter*, оскільки вони всередині периметра *Cell*\.

Ще одне поліпшення, популяризоване Uber [*Domains*](https://www.uber.com/en-UA/blog/microservice-architecture/), - використання [*Ambassador Plugins*](<Plugins#ambassador-plugin-logic-extension>), які запускають бізнес\-логіку інших сервісів усередині вашої *Cell*\. Це і уникає повільних міжклітинних викликів, і підвищує відмовостійкість системи, оскільки кожна *Cell* тепер може працювати незалежно\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Cell%20-%20Full-Featured%20-%20Plugins.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Cell%20-%20Full-Featured%20-%20Plugins.png" alt="Ін'єкція частини бізнес-логіки Cell в іншу Cell як Ambassador Plugin поліпшує продуктивність, уникаючи дорогих міжклітинних викликів." loading="lazy" width=100%/>
</a>
</div>

> [В Uber](https://www.uber.com/en-UA/blog/microservice-architecture/) сервіс, відповідальний за статус водія, приймає *Plugins* від інших сервісів, таких як перевірки безпеки або відповідності вимогам, які можуть заблокувати появу водія в системі й відповіді на запити поїздок\.

*Cells* полегшують рекурсивну декомпозицію за субдоменом\. Вони є будівельними блоками для таких патернів:

- [*Cell\-Based Architecture*](<Hierarchy#in-depth-hierarchy-cell-based-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services>), яка є [*ієрархічними*](<Hierarchy>) [*Services*](<Services>)\.
- [*Domain\-Oriented Microservice Architecture*](<Service-Oriented Architecture (SOA)#domain-oriented-microservice-architecture-doma>), яка є [*SOA*](<Service-Oriented Architecture (SOA)>), підсиленою [*Ambassador Plugins*](<Plugins#ambassador-plugin-logic-extension>)\.


<a id="summary"></a>

## Підсумок

*Hexagonal Architecture* ізолює бізнес\-логіку компонента від його зовнішніх залежностей, вставляючи між ними *adapters*\. Вона захищає від прив'язки до постачальника і дає змогу пізно змінювати сторонні компоненти, але вимагає спроєктувати всі API до початку програмування й часто заважає оптимізаціям продуктивності\.

| \<\< [Plugins](<Plugins>) | ^ [Метапатерни реалізації](<Implementation metapatterns>) ^ | [Microkernel](<Microkernel>) \>\> |
| --- | --- | --- |
