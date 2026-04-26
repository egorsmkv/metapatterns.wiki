<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Orchestrator.png" alt="Діаграма Services з Orchestrator у координатах абстрактності, піддоменів і шардингу." loading="lazy" width=100%/>
</a>
</div>

*Один перстень, щоб керувати всіма\.* Створіть сервіс для інтеграції інших сервісів\.

<ins>Відомий як:</ins> Orchestrator \[[MP](<Books referenced#mp>), [FSA](<Books referenced#fsa>)\], Orchestrated Services, Service Layer \[[PEAA](<Books referenced#peaa>)\], [Application Layer](<Layers#application-use-cases-or-integration>) \[[DDD](<Books referenced#ddd>)\], Wrapper Facade \[[POSA4](<Books referenced#posa4>)\], Multi\-Worker \[[DDS](<Books referenced#dds>)\], Control, Workflow Owner \[[FSA](<Books referenced#fsa>)\] у [Microservices](<Services#microservices>) і Processing Grid \[[FSA](<Books referenced#fsa>)\] у [Space\-Based Architecture](<Sandwich#space-based-architecture>)\.

<ins>Структура:</ins> Шар високорівневої бізнес-логіки, побудований поверх нижчорівневих сервісів\.

<ins>Тип:</ins> Компонент розширення\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Відокремлює інтеграційні аспекти від сервісів — розв'язує API сервісів | Може збільшити затримку для глобальних сценаріїв використання |
| Глобальні сценарії використання можна змінювати й розгортати незалежно від сервісів | Якості сервісів певною мірою зв'язуються |
| Розв'язує сервіси від клієнтів системи | Проєктування API є додатковим кроком перед реалізацією |

<ins>Посилання:</ins> \[[FSA](<Books referenced#fsa>)\] обговорює оркестрацію у розділах про *Event\-Driven Architecture*, *Service\-Oriented Architecture* і *Microservices*\. \[[MP](<Books referenced#mp>)\] описує *Sagas* на основі оркестрації, а її Order Service діє як *Application Service*, не називаючи патерн явно\. \[[POSA4](<Books referenced#posa4>)\] визначає кілька варіантів *Facade*\.

*Orchestrator*, названий за людиною, яка розподіляє музичні партії в оркестрі, бере на себе глобальні сценарії використання \(ті, що залучають кілька сервісів\), дозволяючи кожному сервісу спеціалізуватися на власному піддомені й, в ідеалі, забути про існування всіх інших сервісів\. Так високорівнева логіка всієї системи \(яка часто змінюється\) зберігається \(і розгортається\) разом, ізольовано від зазвичай складніших піддоменно-специфічних сервісів\. Виділення [шару](<Layers>) для глобальних сценаріїв робить їх відносно легкими для реалізації й налагодження, тоді як відповідна команда розробки, що спілкується з клієнтами, захищає інші вузько сфокусовані команди від переривань\. Ціна використання *Orchestrator* — і гірша продуктивність порівняно з базовими [*Services*](<Services>), що покладаються на [*хореографію*](<Choreography>) \[[FSA](<Books referenced#fsa>), [MP](<Books referenced#mp>)\], і певна зв'язаність властивостей оркестрованих сервісів, бо *Orchestrator* зазвичай ставиться до кожного сервісу однаково\.

*Orchestrator* виконує дві тісно пов'язані ролі:

- Як [*Mediator*](https://refactoring.guru/design-patterns/mediator) \[[GoF](<Books referenced#gof>), [SAHP](<Books referenced#sahp>)\] він підтримує узгодженість станів нижчих компонентів \(сервісів\), поширюючи зміни, що виникають в одному компоненті, на решту системи\. Ця роль помітна в програмному забезпеченні [*керування*](<Four kinds of software#control-real-time-hardware-input>), пронизуючи автомобільну, аерокосмічну та IoT-індустрії\. Роль *Mediator* також проявляється як [*Saga*](#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator)\.
- Як [*Facade*](https://refactoring.guru/design-patterns/facade) \[[GoF](<Books referenced#gof>)\] він будує високорівневі сценарії з менших кроків, наданих сервісами або модулями, якими керує\. Ця роль очевидна для [систем *обробки*](<Four kinds of software#computational-single-run-user-input>), де клієнти спілкуються з *Facade*, але також присутня в програмному забезпеченні *керування*, бо іноді проста подія може запустити складний багатокомпонентний сценарій, яким керує системний *Orchestrator*\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Misc/Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Misc/Orchestrator.png" alt="Потоки керування у Facade і Mediator." loading="lazy" width=100%/>
</a>
</div>

Системи [*обробки* даних](<Four kinds of software#computational-single-run-user-input>), наприклад бекенди, можуть розгортати кілька [екземплярів](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) *Orchestrators* без стану, щоб покращити стабільність і продуктивність\. Натомість *Orchestrator* у програмному забезпеченні [*керування*](<Four kinds of software#control-real-time-hardware-input>) містить найвищорівневий погляд на стан системи, тому його нелегко реплікувати \(бо будь-який реплікований стан потрібно підтримувати синхронізованим, що вносить затримку або неузгодженість в ухвалення рішень\)\.

<a id="performance"></a>

### Продуктивність

Порівняно з [*хореографією*](<Choreography>) [*оркестрація*](<Orchestration>) зазвичай погіршує затримку, бо включає додаткові кроки комунікації між *Orchestrator* і оркестрованими компонентами\. Однак ефекти слід оцінювати окремо для кожного випадку, бо є винятки принаймні в таких випадках:

- *Orchestrator* може кешувати стан оркестрованої системи, отримуючи можливість негайно відповідати на запити читання без потреби опитувати нижчі компоненти\. Це дуже поширено в [*системах керування*](<Four kinds of software#control-real-time-hardware-input>)\.
- *Orchestrator* може зберегти запит запису, відповісти клієнтові, а потім почати фактичну обробку\. Персистентність гарантує, що запит зрештою буде завершено, бо його можна перезапустити\.
- *Orchestrator* може виконувати кілька підзапитів паралельно, зменшуючи затримку порівняно з ланцюжком хореографованих подій\.
- У високонавантаженій або критичній до затримки системі оркестровані сервіси можуть встановлювати прямі потоки даних, які обходять *Orchestrator*\. Класичний приклад — [VoIP](https://en.wikipedia.org/wiki/Voice_over_IP), де логіка встановлення дзвінка \(SIP\) проходить через оркеструючий сервер, а голос або відео \(RTP\) передається потоком напряму між клієнтами\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Orchestrator.png" alt="Кешування, рання відповідь, паралельне виконання і пряма комунікація між сервісами як техніки оптимізації для Orchestrated Services." loading="lazy" width=100%/>
</a>
</div>

Я не бачу, як оркестрація може впливати на пропускну здатність, бо в більшості випадків *Orchestrator* можна масштабувати\. Однак масштабування послаблює узгодженість, бо тоді жоден екземпляр *Orchestrator* не має ексклюзивного контролю над станом системи\.

<a id="dependencies"></a>

### Залежності

*Orchestrator* може залежати від *APIs* сервісів, які оркеструє, або визначати *SPIs*, які вони мають реалізувати; перший режим природний для його аспекту [*Facade*](https://refactoring.guru/design-patterns/facade) \[[GoF](<Books referenced#gof>)\], а другий — для [*Mediator*](https://refactoring.guru/design-patterns/mediator) \[[GoF](<Books referenced#gof>)\]:

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Orchestrator.png" alt="Facade залежить від кожного сервісу. Навпаки, кожен сервіс залежить від mediator." loading="lazy" width=100%/>
</a>
</div>

Якщо *Orchestrator* додається для інтеграції наявних компонентів, він використовуватиме їхні API\.

У великих проєктах, де кожен сервіс отримує окрему команду, API потрібно узгоджувати заздалегідь, і вони, ймовірно, належатимуть оркестрованим сервісам\.

Менші системи однієї команди зазвичай розробляються згори вниз, де *Orchestrator* є першим компонентом для реалізації, тому він визначає інтерфейси, які використовує\.

Так само [системи керування](<Four kinds of software#control-real-time-hardware-input>) схильні розвертати залежності: їхні сервіси залежать від SPI оркестратора — або тому, що їхні події походять із сервісів \(тож сервіси мають мати простий спосіб зв'язатися з *Orchestrator*\), або щоб забезпечити поліморфізм між низькорівневими компонентами\. Докладніше див\. [розділ про *оркестрацію*](<Orchestration>)\.

<a id="applicability"></a>

### Застосовність

*Orchestrators* <ins>сяють</ins> у:

- *Великих проєктах\.* Поділ бізнес-логіки на високорівневий [*прикладний*](<Layers#application-use-cases-or-integration>) \(*Orchestrator*\) і кілька [піддоменних *Services*](<Services#whole-subdomain-sub-domain-services-macroservices>), на які він покладається, забезпечує чудове розв'язання коду й спеціалізацію команд\.
- *Спеціалізованих командах\.* Як покращення над [*Services*](<Services>), команди, що розвивають глибоке знання піддоменів, делегують комунікацію з клієнтами прикладній команді\.
- *Складних і нестабільних вимогах*\. *Інтеграційний* шар \(*Orchestrator*\) має бути достатньо високорівневим і простим, щоб легко розширюватися або змінюватися для покриття більшості клієнтських запитів чи маркетингових експериментів без значної допомоги доменних команд\.


*Orchestrators* <ins>провалюються</ins> у:

- *Величезних проєктах\.* Принаймні один аспект складності почне боліти\. Або кількість піддоменних сервісів і розмір їхніх API зроблять неможливим для програміста *Orchestrator* знайти правильні методи для виклику, або сам *Orchestrator* стане некерованим через кількість і довжину своїх сценаріїв використання\. Це можна вирішити, поділивши *Orchestrator* на шар сервісів \(що дає [*Backends for Frontends*](<Backends for Frontends (BFF)>) або [*Cell\-Based Architecture*](<Hierarchy#in-depth-hierarchy-cell-based-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services>)\) чи на кілька шарів \(часто отримуючи [*Top\-Down Hierarchy*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>)\)\. Також можна піти до [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>), бо вона має більш дрібнозернисті компоненти\.
- *Малих проєктах*\. Накладні витрати реалізації на визначення й стабілізацію API сервісів і штраф продуктивності від додаткового мережевого переходу можуть переважити додаткову гнучкість від наявності *Orchestrator* як окремого системного компонента\.
- *Малій затримці*\. Будь-який системний сценарій використання робитиме кілька викликів між застосунком \(*Orchestrator*\) і сервісами, де кожна взаємодія додає затримку\.


<a id="relations"></a>

### Зв'язки

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Orchestrator.png" alt="Orchestrator для моноліту, шарів, шардів і сервісів." loading="lazy" width=100%/>
</a>
</div>

*Orchestrator*:

- Розширює [*Services*](<Services>) або, рідко, [*Monolith*](<Monolith>), [*Shards*](<Shards>) чи [*Layers*](<Layers>) \(утворюючи *Layers*\)\.
- Може бути об'єднаний із [*Proxy*](<Proxy>) в [*API Gateway*](<Proxy#api-gateway>), з [*Middleware*](<Middleware>) в [*Event Mediator*](<Middleware#event-mediator>) або з [*Middleware*](<Middleware>) і [*Adapters*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) в [*Enterprise Service Bus*](<Middleware#enterprise-service-bus-esb>)\.
- Є спеціальним випадком \(один сервіс\) [*Backends for Frontends*](<Backends for Frontends (BFF)>), [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>) або \(2-шарової\) [*Hierarchy*](<Hierarchy>)\.
- Є частиною [*Sandwich*](<Sandwich>)\.
- Може бути реалізований через [*Microkernel*](<Microkernel>)\.


## Варіанти за прозорістю

Схоже, *Orchestrator*, так само як [*шар*](<Layers>), яким він і є, [може бути](<Layers#dependencies>) *відкритим* \(*relaxed*\) або *закритим* \(*strict*\):

<a id="closed-or-strict"></a>

### Closed або strict

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Closed.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Closed.png" alt="Orchestrator опосередковує кожен запит від кожного клієнта." loading="lazy" width=90%/>
</a>
</div>

*Strict* або *закритий Orchestrator* ізолює оркестровані сервіси від їхніх користувачів: усі запити проходять через *Orchestrator*, і сервісам не потрібно спілкуватися між собою\.

<a id="open-or-relaxed"></a>

### Open або relaxed

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Open.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Open.png" alt="Orchestrator опосередковує багатокроковий клієнтський запит, але прозорий для простіших запитів." loading="lazy" width=92%/>
</a>
</div>

*Open Orchestrator* реалізує підмножину системних сценаріїв, які потребують суворої узгодженості даних, тоді як менш вимогливі запити йдуть від клієнтів напряму до нижчих сервісів, що покладаються на [*хореографію*](<Choreography>) або [*спільні дані*](<Shared data>) для комунікації\. Така система жертвує ясністю дизайну, щоб уникнути частини недоліків і *хореографії*, і *оркестрації*:

- Команда розробки оркестратора, яка може бути перевантажена або повільно реагувати, не залучена до реалізації більшості сценаріїв використання\.
- Більшість сценаріїв використання уникає штрафу продуктивності, спричиненого оркестрацією\.
- Відмова *Orchestrator* не вимикає всю систему\.
- *Relaxed Orchestrator* усе ще дозволяє синхронізовані зміни даних у кількох сервісах, чого доволі важко досягти з хореографією\.


## Варіанти за структурою \(можна комбінувати\)

Шар оркестрації \([прикладний](<Layers#application-use-cases-or-integration>) \[[DDD](<Books referenced#ddd>)\] / [інтеграційний](https://github.com/wso2/reference-architecture/blob/master/event-driven-api-architecture.md) / [композитний](https://github.com/wso2/reference-architecture/blob/master/event-driven-api-architecture.md)\) має кілька структурних \(реалізаційних\) варіантів:

<a id="monolithic"></a>

### [Monolithic](<Monolith>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Monolythic.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Monolythic.png" alt="Orchestrator спілкується з кількома сервісами." loading="lazy" width=42%/>
</a>
</div>

Розгортається один *Orchestrator*\. Цей варіант пасує звичайним проєктам середнього розміру, але провалюється для всього вимогливішого, бо *Orchestrator* обмежує пропускну здатність, стає єдиною точкою відмови й може вирости надто складним для комфортної розробки\.

<a id="scaled"></a>

### [Scaled](<Shards>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Scaled.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Scaled.png" alt="Кілька екземплярів Orchestrator без стану стоять за Load Balancer і зберігають свої дії в спеціалізованій спільній базі даних." loading="lazy" width=100%/>
</a>
</div>

Висока доступність потребує розгортання кількох [екземплярів](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) *Orchestrator* без стану\. *Mediator* \([*Saga*](#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator), *Orchestrator* для запису\) може зберігати стан поточної транзакції в [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>), щоб гарантувати: якщо він упаде, завжди є інший екземпляр, готовий взяти його роботу\.

Високонавантажені системи також потребують кількох екземплярів *Orchestrators*, бо одного екземпляра недостатньо для обробки вхідного трафіку\.

> Не всі дані однакові\. Наприклад, онлайн-магазин має різні вимоги до надійності вмісту кошика покупців і платежів\. Якщо поточні кошики покупців спорожніють після падіння сервера магазину, це лише дрібна незручність\. Однак будь-яка втрата фінансових даних або пошкоджений грошовий переказ — справжня проблема\. Тому онлайн-магазин може реалізувати кошик простим *Orchestrator* у пам'яті, але має дуже обережно ставитися до платіжного робочого процесу, кожен крок якого має зберігатися до надійної бази даних\.

<a id="layered"></a>

### [Layered](<Layers>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Layered.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Layered.png" alt="Простий Orchestrator викликає сервіси або складний Orchestrator, який також викликає ті самі сервіси." loading="lazy" width=100%/>
</a>
</div>

\[[FSA](<Books referenced#fsa>)\] описує варіант шаруватого [*Event Mediator*](#event-mediator)\. Запит клієнта приходить у найвищий шар *Orchestrator*, який використовує найпростіший \(і найменш гнучкий\) фреймворк\. Якщо запит виявляється складним, його пересилають до другого шару, що базується на потужнішій технології\. А якщо він відмовляє або потребує людського рішення, його знову пересилають до ще складнішого спеціально пристосованого шару оркестрації\.

Це дозволяє розробникам отримати переваги високорівневої декларативної мови у переважній більшості сценаріїв, відкочуючись до рукописного коду для кількох складних випадків\. Вибір не безкоштовний: програмістам потрібно вивчати кілька технологій, міжшарове налагодження зовсім не просте, а продуктивність, імовірно, буде гіршою, ніж у монолітного *Orchestrator*\.

Схожий приклад — використання [*API Composer*](#api-composer-remote-facade-gateway-aggregation-composed-message-processor-scatter-gather-mapreduce) для верхнього шару, за яким ідуть [*Process Manager*](#process-manager-orchestrator) і [*Saga Engine*](#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator)\.

<a id="a-service-per-client-type-backends-for-frontends"></a>

### Сервіс на тип клієнта \([Backends for Frontends](<Backends for Frontends (BFF)>)\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20BFF.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20BFF.png" alt="Кожен клієнт спілкується зі своїм Orchestrator." loading="lazy" width=100%/>
</a>
</div>

Якщо ваші клієнти сильно відрізняються робочими процесами \(наприклад [OLAP](https://en.wikipedia.org/wiki/Online_analytical_processing) і [OLTP](https://en.wikipedia.org/wiki/Online_transaction_processing), або користувацькі й адміністративні інтерфейси\), варто розглянути реалізацію окремих *Orchestrators*\. Це робить кожен клієнтсько-специфічний *Orchestrator* меншим і згуртованішим, ніж була б уніфікована реалізація, і дає більше незалежності командам, відповідальним за різні типи клієнтів\.

Цей патерн відомий як [*Backends for Frontends*](<Backends for Frontends (BFF)>) і має власний розділ\.

<a id="a-service-per-subdomain-hierarchy"></a>

### Сервіс на піддомен \([Hierarchy](<Hierarchy>)\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Hierarchy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20Hierarchy.png" alt="Верхньорівневий Orchestrator спілкується з нижчорівневими Orchestrators, кожен із яких керує групою сервісів." loading="lazy" width=100%/>
</a>
</div>

У великих системах один *Orchestrator* дуже ймовірно переросте себе й стане вузьким місцем розробки \(див\. [*Enterprise Service Bus*](#enterprise-service-bus-esb)\)\. Побудова [*ієрархії*](<Hierarchy>) *Orchestrators* може допомогти \[[FSA](<Books referenced#fsa>)\], але лише якщо сам домен ієрархічний\. Верхньорівневий компонент може навіть бути [*Reverse Proxy*](<Proxy#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway>), якщо жодні сценарії використання не перетинають меж піддоменів або якщо підоркестратори використовують [хореографію](<Choreography>), що дає плоску [*Cell\-Based Architecture*](<Hierarchy#in-depth-hierarchy-cell-based-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services>)\. Інакше це деревоподібний [*Orchestrator of Orchestrators*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>)\.

<a id="a-service-per-use-case-soa-style"></a>

### Сервіс на сценарій використання \(у стилі [SOA](<Service-Oriented Architecture (SOA)>)\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20SOA.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Orchestrator%20-%20SOA.png" alt="Є кілька Orchestrators, які використовують той самий набір сервісів." loading="lazy" width=100%/>
</a>
</div>

\[[SAHP](<Books referenced#sahp>)\] радить одноцільові *Orchestrators* у [*Microservices*](<Services#microservices>): кожен *Orchestrator* керує одним сценарієм використання\. Це дає дрібнозернисту масштабованість, але швидко приведе до інтеграційного пекла, бо нові сценарії постійно додаються до системи\. Загалом таке використання *Orchestrators* нагадує [*шар задач*](<Service-Oriented Architecture (SOA)#enterprise-soa>) у [*SOA*](<Service-Oriented Architecture (SOA)>)\.

## Приклади

*Orchestrator* може функціонувати одним із таких способів:

- [*API Composer*](#api-composer-remote-facade-gateway-aggregation-composed-message-processor-scatter-gather-mapreduce) розподіляє частини клієнтського запиту між кількома сервісами для паралельного виконання\.
- [*Process Manager*](#process-manager-orchestrator) ділить запит на послідовні кроки й наглядає за їх виконанням\.
- [*Saga*](#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator) застосовує зміну до кількох сервісів у режимі «все або нічого»\.
- [*Integration Service*](#integration-micro-service-application-service) — повнофункціональний сервіс, який значною мірою покладається на допомогу інших сервісів\.
- [*Front Controller*](#inexact-front-controller) описує перший сервіс у *Pipeline*, коли він отримує сповіщення від інших сервісів, щоб знати поточний статус кожного запиту\.


Є також кілька патернів, що мають інші функції на додачу до оркестрації:

- [*API Gateway*](#api-gateway) поєднує *API Composer* \(оркестрація запиту\) і *Gateway* \(робота з протоколами й журналюванням\)\.
- [*Event Mediator*](#event-mediator) — це *Process Manager* із можливостями *Middleware*\.
- [*Enterprise Service Bus*](#enterprise-service-bus-esb) — оркеструючий *Message Bus* \(multi-protocol *Middleware*\)\.


<a id="api-composer-remote-facade-gateway-aggregation-composed-message-processor-scatter-gather-mapreduce"></a>

### API Composer, Remote Facade, Gateway Aggregation, Composed Message Processor, Scatter\-Gather, MapReduce

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/API%20Composer.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/API%20Composer.png" alt="API Composer викликає сервіси паралельно. Scatter/Gather або MapReduce викликає шарди паралельно." loading="lazy" width=100%/>
</a>
</div>

*API Composer* \[[MP](<Books referenced#mp>)\] — різновид [*Facade*](https://refactoring.guru/design-patterns/facade) \[[GoF](<Books referenced#gof>)\], який зменшує затримку системи, перекладаючи високорівневе вхідне повідомлення в набір нижчорівневих внутрішніх повідомлень, надсилаючи їх відповідним [сервісам](<Services>) паралельно, чекаючи результатів і збираючи останні у відповідь на початкове повідомлення\. Таку логіку часто можна визначати декларативно у сторонньому інструменті без написання низькорівневого коду\. *Remote Facade* \[[PEAA](<Books referenced#peaa>)\] — схожий патерн, що робить синхронні виклики до нижчих компонентів; він існує, щоб реалізувати грубозернистий протокол із клієнтами системи, щоб клієнт міг отримати потрібне одним запитом\. [*Gateway Aggregation*](https://learn.microsoft.com/en-us/azure/architecture/patterns/gateway-aggregation) — узагальнення цих патернів\.

*Composed Message Processor* \[[EIP](<Books referenced#eip>)\] розбирає *API Composer* на менші компоненти: він використовує *Splitter* \[[EIP](<Books referenced#eip>)\], щоб поділити запит на менші частини, *Router* \[[EIP](<Books referenced#eip>)\], щоб надіслати кожну частину адресату, і *Aggregator* \[[EIP](<Books referenced#eip>)\], щоб зібрати відповіді в одне повідомлення\. На відміну від *API Composer*, він також може адресувати [*Shards*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) або [*Replicas*](<Shards#persistent-copy-replica>)\. [*Scatter\-Gather*](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/scatter-gather.html) \[[EIP](<Books referenced#eip>), [DDS](<Books referenced#dds>)\] транслює копію вхідного повідомлення кожному адресату, тому не має *Splitter* \(хоча \[[DDS](<Books referenced#dds>)\], здається, ігнорує цю різницю\)\. [*MapReduce*](https://en.wikipedia.org/wiki/MapReduce) \[[DDS](<Books referenced#dds>)\] схожий на *Scatter\-Gather*, але підсумовує отримані результати, щоб отримати одне значення замість їх конкатенації\.

Якщо *API Composer* має виконувати послідовні дії \(наприклад, спершу отримати ідентифікатор користувача за іменем користувача, а потім отримати дані користувача за ідентифікатором користувача\), він стає *Process Manager*, який може потребувати певного кодування\.

*API Composer* зазвичай розгортається як частина [*API Gateway*](#api-gateway)\.

Приклад: Microsoft має [статтю](https://learn.microsoft.com/en-us/azure/architecture/patterns/gateway-aggregation) про агрегацію\.

<a id="process-manager-orchestrator"></a>

### Process Manager, Orchestrator

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Process%20Manager.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Process%20Manager.png" alt="Orchestrator викликає кілька сервісів один за одним." loading="lazy" width=100%/>
</a>
</div>

*Process Manager* \[[EIP](<Books referenced#eip>), [LDDD](<Books referenced#lddd>)\] \(у \[[FSA](<Books referenced#fsa>)\] просто *Orchestrator*\) — різновид *Facade*, який перекладає високорівневі задачі в послідовності нижчорівневих кроків\. Цей підтип *Orchestrator* приймає клієнтський запит, зберігає його стан, виконує наперед запрограмовані кроки обробки запиту й повертає відповідь\. Кожен крок *Process Manager* схожий на цілу задачу *API Composer*: він генерує набір паралельних запитів до внутрішніх сервісів, чекає результатів і зберігає їх для подальшого використання в наступних кроках або фінальній відповіді\. Сценарії, які він виконує, можуть розгалужуватися за умовами\.

*Process Manager* може бути реалізований мовою загального призначення, декларативним описом для стороннього інструмента або їх сумішшю\.

*Process Manager* зазвичай є частиною [*API Gateway*](#api-gateway), [*Event Mediator*](#event-mediator) або [*Enterprise Service Bus*](#enterprise-service-bus-esb)\.

Приклад: \[[FSA](<Books referenced#fsa>)\] наводить кілька прикладів\.

<a id="orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator"></a>

### \(Orchestrated\) Saga, Saga Orchestrator, [Saga Execution Component](<Microkernel#saga-engine>), Transaction Script, Coordinator

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Saga.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Saga.png" alt="Atomically Consistent Saga відкочує зміни після невдалого запису. Eventually Consistent Saga повторює невдалий запис, доки він не буде успішним." loading="lazy" width=100%/>
</a>
</div>

*\(Orchestrated* \[[SAHP](<Books referenced#sahp>)\]*\) Saga* \[[LDDD](<Books referenced#lddd>)\], *Saga Orchestrator* \[[MP](<Books referenced#mp>)\] або [*Saga Execution Component*](https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf) — підтип *Process Manager*, спеціалізований на *розподілених транзакціях*\. Його назва походить від епічних історій, сплетених із кількох епізодів\.

- *Atomically Consistent Saga* \[[SAHP](<Books referenced#sahp>)\] \(типове значення терміна\) складається з наперед запрограмованої послідовності пар дій \{“do”, “undo”\}\. Коли вона запускається, вона проходить послідовність “do”, доки або завершується \(тобто транзакція успішна\), або відмовляє\. Невдала *Atomically Consistent Saga* починає проходити свою послідовність “undo”, щоб відкотити вже зроблені зміни\.
- Натомість *Eventually Consistent Saga* \[[SAHP](<Books referenced#sahp>)\] завжди повторює записи, доки всі вони не будуть успішними\.


*Saga* часто програмується декларативно в сторонньому [*Saga Framework*](<Microkernel#saga-engine>), який можна інтегрувати в будь-який сервіс, що має виконувати *розподілену транзакцію*\. Однак цілком імовірно, що такий сервіс сам є [*Integration Service*](#integration-micro-service-application-service), бо, здається, [оркеструє](<Orchestration>) інші сервіси\.

*Saga* грає ролі і *Facade*, перекладаючи один транзакційний запит у серію викликів API сервісів, і *Mediator*, підтримуючи узгодженість станів сервісів \(транзакція успішна або відмовляє як ціле\)\. Іноді *Saga* може включати запити до зовнішніх сервісів \(які не є частинами системи, яку ви розробляєте\)\.

*Transaction Script* \[[PEAA](<Books referenced#peaa>), [LDDD](<Books referenced#lddd>)\] — процедура, що виконує транзакцію, можливо, над кількома базами даних \[[LDDD](<Books referenced#lddd>)\]\. На відміну від *Saga*, він синхронний, написаний мовою загального призначення й не потребує спеціального фреймворку для запуску\. Він працює з базами даних напряму, тоді як *Saga* зазвичай надсилає команди сервісам\. *Transaction Script* може повертати дані своєму викликачеві\.

*Coordinator* \[[POSA3](<Books referenced#posa3>)\] — узагальнений патерн для компонента, який керує кількома задачами \(наприклад оновленнями програмного забезпечення кількох компонентів\), щоб досягти результату «все або нічого» \(якщо будь-яке оновлення відмовляє, інші компоненти відкочуються\)\.

Приклад: \[[SAHP](<Books referenced#sahp>)\] досліджує багато типів *Sagas*, а \[[MP](<Books referenced#mp>)\] має коротший опис\.

<a id="integration-micro-service-application-service"></a>

### Integration \(Micro\-\)Service, Application Service

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Integration%20Service.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Integration%20Service.png" alt="Integration Service — повнофункціональний сервіс, що стоїть між клієнтом і рештою сервісів системи." loading="lazy" width=100%/>
</a>
</div>

[*Integration Service*](https://github.com/wso2/reference-architecture/blob/master/event-driven-api-architecture.md) — повномасштабний сервіс \(часто з окремою базою даних\), який виконує високорівневі сценарії, делегуючи основну частину роботи кільком іншим сервісам \(показово, делегування одному компоненту утворює [*Layers*](<Layers>)\)\. Хоча *Integration Service* зазвичай має обидві функції *Orchestrator*, у [*системі керування*](<Four kinds of software#control-real-time-hardware-input>) його роль *Mediator* помітніша, тоді як у [програмному забезпеченні *обробки*](<Four kinds of software#computational-single-run-user-input>) він поводитиметься радше як *Facade*\. Система з *Integration Service* часто нагадує неглибоку [*Top\-Down Hierarchy*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>)\.

Приклад: Order Service у \[[MP](<Books referenced#mp>)\], здається, відповідає опису\.

<a id="inexact-front-controller"></a>

### \(inexact\) [Front Controller](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Front%20Controller.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Front%20Controller.png" alt="Front Controller — перший сервіс Pipeline, який отримує сповіщення про статус від кожного іншого сервісу й відповідає на клієнтський запит статусу." loading="lazy" width=100%/>
</a>
</div>

*Front Controller* \[[SAHP](<Books referenced#sahp>) [але не](<Ambiguous patterns#front-controller>) [PEAA](<Books referenced#peaa>)\] — назва першого \(клієнтського\) сервісу [*Pipeline*](<Pipeline>) у [*Choreographed Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>), коли цей сервіс збирає інформацію про статус кожного запиту, який він обробив і переслав вниз за *Pipeline\.* Статус отримується через прослуховування сповіщень від нижчих сервісів і одразу доступний клієнтам *Front Controller*, нагадуючи функцію [*Query Service*](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>) \([*Polyglot Persistence*](<Polyglot Persistence>)\) та [*Application Service*](#integration-micro-service-application-service)\.

<a id="api-gateway"></a>

### [API Gateway](<Proxy#api-gateway>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/API%20Gateway.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/API%20Gateway.png" alt="API Gateway одночасно перекладає протокол клієнта в протокол системи й викликає сервіси паралельно." loading="lazy" width=100%/>
</a>
</div>

*API Gateway* \[[MP](<Books referenced#mp>)\] — компонент, який обробляє клієнтські запити \(і інкапсулює реалізацію клієнтських протоколів\) як [*Gateway*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) \(різновид [*Proxy*](<Proxy>)\), але також ділить кожен клієнтський запит на кілька запитів до внутрішніх сервісів як *API Composer* або *Process Manager* \(які є *Orchestrators*\)\. Це поширений патерн для бекенд-рішень, бо він надає всі засоби ізолювати стабільне ядро реалізації системи від її мінливих клієнтів\. Зазвичай сторонній фреймворк реалізує й розміщує разом обидва його аспекти, а саме *Proxy* і *Orchestrator*, спрощуючи розгортання і покращуючи затримку\.

Приклад: докладна стаття від [Microsoft](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/gateway)\.

<a id="event-mediator"></a>

### [Event Mediator](<Middleware#event-mediator>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Event%20Mediator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Event%20Mediator.png" alt="Event Mediator викликає обробники подій один за одним." loading="lazy" width=100%/>
</a>
</div>

*Event Mediator* \[[FSA](<Books referenced#fsa>)\] — *оркеструючий* [*Middleware*](<Middleware>)\. Він не лише приймає запити від клієнтів і перетворює кожен запит на багатокроковий сценарій використання \(як *Process Manager*\), а й керує розгорнутими екземплярами сервісів і діє як середовище, що їх викликає\. Ба більше, на відміну від звичайного *Middleware*, він, здається, знає про всі типи повідомлень у системі й про те, до якого сервісу кожне повідомлення потрібно переслати, що концентрує величезну складність в одному компоненті, який навіть не дотримується принципу розділення відповідальностей\. \[[FSA](<Books referenced#fsa>)\] рекомендує будувати ієрархію *Event Mediators* від кількох постачальників, ще більше ускладнюючи архітектуру\.

Приклад: Mediator Topology у розділі \[[FSA](<Books referenced#fsa>)\] про Event\-Driven Architecture\.

<a id="enterprise-service-bus-esb"></a>

### [Enterprise Service Bus](<Middleware#enterprise-service-bus-esb>) \(ESB\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Enterprise%20Service%20Bus.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Enterprise%20Service%20Bus.png" alt="Enterprise Service Bus розташований між фрагментованими шарами задач і сутностей Service-Oriented Architecture. Він опосередковує всі виклики й повідомлення між компонентами системи." loading="lazy" width=100%/>
</a>
</div>

[*Enterprise Service Bus*](https://www.confluent.io/learn/enterprise-service-bus/) \(*ESB*\) \[[FSA](<Books referenced#fsa>)\] — розрослий [*Event Mediator*](#event-mediator), що вбирає багато [*наскрізних аспектів*](https://en.wikipedia.org/wiki/Cross-cutting_concern), зокрема переклад протоколів, для якого використовує принаймні один [*Adapter*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) на сервіс \(як це робить [*Message Bus*](<Middleware#message-bus>)\)\. Поєднання центральної ролі в організаціях і його складності було серед головних причин занепаду [*Enterprise Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)#enterprise-soa>)\.

Приклад: Orchestration\-Driven Service\-Oriented Architecture у \[[FSA](<Books referenced#fsa>)\], [як вона народжується](http://memeagora.blogspot.com/2009/01/tactics-vs-strategy-soa-tarpit-of.html) і [як помирає](http://memeagora.blogspot.com/2009/03/triumph-of-hope-over-reason-soa-tarpit.html) від Neal Ford\.

## [Еволюції](<Evolutions of an Orchestrator>)

Використання *Orchestrator* має дві пастки:

- Система стає повільнішою, бо залучено забагато комунікації\.
- Один *Orchestrator* може вирости надто великим і негнучким\.


Є [один спосіб протидіяти першому пункту й більше ніж один спосіб розв'язати другий](<Evolutions of an Orchestrator>):

- Поділити *Orchestrator* за піддоменами системи, утворюючи [*Layered Services*](<Layered Services#orchestrated-three-layered-services>) і мінімізуючи мережеву комунікацію\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Layered%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Layered%20Services.png" alt="Orchestrator поділено на піддоменні компоненти, які стають прикладними шарами відповідних сервісів." loading="lazy" width=100%/>
</a>
</div>

- Поділити *Orchestrator* за типом клієнта, утворюючи [*Backends for Frontends*](<Backends for Frontends (BFF)>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Backends%20for%20Frontends.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Backends%20for%20Frontends.png" alt="Orchestrator поділено на Backends for Frontends." loading="lazy" width=100%/>
</a>
</div>

- Додати ще один [*шар*](<Layers>) оркестрації\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20add%20Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20add%20Orchestrator.png" alt="Orchestrator поділено на пару простого і складного Orchestrators." loading="lazy" width=100%/>
</a>
</div>

- Побудувати [*Top\-Down Hierarchy*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Hierarchy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Hierarchy.png" alt="Orchestrator поділено на ієрархію." loading="lazy" width=100%/>
</a>
</div>

## Підсумок

*Orchestrator* виділяє високорівневу логіку вашої системи й тримає її разом у шарі, який інтегрує інші компоненти\. Однак поділ бізнес-логіки на два шари створює багато комунікації, що шкодить продуктивності\.

| \<\< [Proxy](<Proxy>) | ^ [Extension metapatterns](<Extension metapatterns>) ^ | [Sandwich](<Sandwich>) \>\> |
| --- | --- | --- |
