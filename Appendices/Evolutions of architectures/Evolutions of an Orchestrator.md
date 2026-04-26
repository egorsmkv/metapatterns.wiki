Використання [*Orchestrator*](<Orchestrator>) має дві пастки:

- Система стає повільнішою, бо залучено забагато комунікації\.
- Один *Orchestrator* може виявитися надто великим і негнучким\.


Є один спосіб протидіяти першому пункту й більше способів розв'язати другий:

- Поділити *Orchestrator* за піддоменами системи, сформувавши [*Layered Services*](<Layered Services>) і мінімізувавши мережеву комунікацію\.
- Поділити *Orchestrator* за типом клієнта, сформувавши [*Backends for Frontends*](<Backends for Frontends (BFF)>)\.
- Додати ще один [*шар*](<Layers>) оркестрації\.
- Побудувати [*Top\-Down Hierarchy*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>)\.


<a id="subdivide-to-form-layered-services"></a>

## Поділити, щоб сформувати Layered Services

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Layered%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Layered%20Services.png" alt="Orchestrator поділено на компоненти піддоменів, що стають прикладними шарами відповідних services." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Orchestrated Three\-Layered Services](<Layered Services#orchestrated-three-layered-services>) \([Layered Services](<Layered Services>) \([Services](<Services>), [Layers](<Layers>)\)\)\.

<ins>Ціль</ins>: спростити *Orchestrator*, дати командам сервісів володіти оркестрацією, розв'язати сили для сервісів, поліпшити продуктивність\.

<ins>Передумова</ins>: високорівнева \([оркестраційна](<Orchestration>)\) логіка слабко зв'язана між піддоменами\.

Якщо логіка *оркестрації* здебільшого відповідає піддоменам, її можна відповідно поділити\. Кожен сервіс отримує частину *Orchestrator*, яка переважно працює з його піддоменом, але може викликати інші сервіси за потреби\. У результаті [кожен сервіс оркеструє кожен інший сервіс](<Orchestration#mutual-orchestration>)\. Утім, значна частина оркестрації стає внутрішньою для сервісу, а отже, залучено менше мережевих викликів\.

<ins>Переваги</ins>:

- Ви розділяєте велику кодову базу *Orchestrator*\.
- Продуктивність поліпшується\.
- Сервіси стають незалежнішими у своїх атрибутах якості\.


<ins>Недоліки</ins>:

- Ви втрачаєте *команду оркестрації*, що працює з клієнтами: тепер кожній команді сервісу доведеться взаємодіяти зі своїми клієнтами\.
- Команди сервісів стають взаємозалежними \(маючи рівні права\), що може спричинити повільну розробку й неоптимальні рішення\.
- Немає способу спільно використовувати код між різними сценаріями використання або навіть одночасно побачити всі сценарії\.


<ins>Подальші кроки</ins>:

- [*CQRS Views*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) або [*Query Service*](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>) допомагають сервісу звертатися до даних, що належать іншим сервісам, і поєднувати їх, далі зменшуючи потребу в міжсервісній комунікації\.


<a id="subdivide-to-form-backends-for-frontends"></a>

## Поділити, щоб сформувати Backends for Frontends

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Backends%20for%20Frontends.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Backends%20for%20Frontends.png" alt="Orchestrator поділено на Backends for Frontends." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Backends for Frontends](<Backends for Frontends (BFF)>), [Orchestrator](<Orchestrator>)\.

<ins>Ціль</ins>: спростити *Orchestrator*, залучити команду для кожного типу клієнта, розв'язати якості для клієнтів\.

<ins>Передумова</ins>: клієнти відрізняються робочими процесами й силами\.

Коли сценарії використання для клієнтів відрізняються, має сенс дати кожному типу клієнта окремий *Orchestrator*\.

<ins>Переваги</ins>:

- Менші *Orchestrators* незалежні за якостями, технологіями й командами\.
- Менші *Orchestrators* є… ну, меншими\.


<ins>Недоліки</ins>:

- Немає доброго способу [спільно використовувати код](<Sharing functionality or data among services>) між *Orchestrators*\.


<ins>Подальші кроки</ins>:

- Можливо, ви захочете додати специфічні для клієнтів [*Proxies*](<Proxy>) і, можливо, розмістити їх поряд з *Orchestrators*, щоб уникнути додаткового мережевого переходу\.
- Додавання ще одного спільного [*Orchestrator*](<Orchestrator>) під тими, що призначені для клієнтів, створює місце для спільного використання функціональності між *Orchestrators*\.
- Якщо ви запускаєте [*Microservices*](<Services#microservices>) поверх [*Service Mesh*](<Mesh#service-mesh>), [*Sidecars*](<Proxy#on-the-system-side-sidecar>) можуть допомогти спільно використовувати узагальнений код\.


<a id="add-a-layer-of-orchestration"></a>

## Додати шар оркестрації

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20add%20Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20add%20Orchestrator.png" alt="Orchestrator поділено на пару простого й складного orchestrators." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Orchestrator](<Orchestrator>), [Layers](<Layers>)\.

<ins>Ціль</ins>: швидко реалізовувати прості сценарії використання, водночас підтримуючи складні\.

<ins>Передумова</ins>: сценарії використання відрізняються за складністю\.

Можна використати два або три *фреймворки оркестрації* \(рушії\), що відрізняються складністю\. Простого декларативного інструмента може вистачити для більшості користувацьких запитів, із поверненням до спеціально написаного коду для рідкісних складних випадків\.

<ins>Переваги</ins>:

- Прості сценарії легко писати\.
- Ви зберігаєте добру гнучкість із рукописним кодом, коли він потрібен\.


<ins>Недоліки</ins>:

- Потрібно вивчати кілька технологій\.
- Більше компонентів означає більше відмов і більше адміністрування\.
- Продуктивність складних запитів може постраждати від більшої непрямості\.


<ins>Подальші кроки</ins>:

- Розділити один або кілька отриманих шарів оркестрації, щоб сформувати [*Layered Services*](<Layered Services>), [*Backends for Frontends*](<Backends for Frontends (BFF)>), [*Hierarchy*](<Hierarchy>) або [*Cell\-Based Architecture*](<Hierarchy#in-depth-hierarchy-cell-based-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services>)\.


<a id="form-a-hierarchy"></a>

## Сформувати Hierarchy

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Hierarchy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Orchestrator%20to%20Hierarchy.png" alt="Orchestrator поділено на hierarchy." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Top\-Down Hierarchy](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>) \([Hierarchy](<Hierarchy>)\)\.

<ins>Ціль</ins>: спростити *Orchestrator* і, якщо можливо, сервіси\.

<ins>Передумова</ins>: домен ієрархічний\.

Якщо *Orchestrator* стає надто складним, деякі домени \(наприклад IIoT або telecom\) заохочують використовувати дерево *Orchestrators*, де кожен шар опікується одним аспектом домену, а найузагальненіша функціональність обслуговується в корені\.

<ins>Переваги</ins>:

- Кілька спеціалізованих команд і технологій\.
- Невелика кодова база на команду\.
- Прийнятна тестованість\.
- Певне розв'язування атрибутів якості\.


<ins>Недоліки</ins>:

- Важко налагоджувати\.
- Погана затримка в глобальних сценаріях, якщо кілька шарів *hierarchy* не розміщені поряд\.


| \<\< [Еволюції Proxy](<Evolutions of a Proxy>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Еволюції Sandwich](<Evolutions of a Sandwich>) \>\> |
| --- | --- | --- |
