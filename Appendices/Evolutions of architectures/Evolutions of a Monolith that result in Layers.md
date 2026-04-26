Інший недолік [*Monolith*](<Monolith>) — його… е-е… монолітність\. Увесь застосунок виставляє єдиний набір якостей, і всі його частини \(якщо вони взагалі виникають\) розгортаються разом\. Однак життя винагороджує гнучкість: частинам системи може бути корисно бути написаними різними мовами й стилями, розгортатися з різною частотою та обсягом тестування, іноді на специфічне апаратне забезпечення або пристрої кінцевих користувачів\. Вони також можуть потребувати [різної безпеки й масштабованості](<Forces, asynchronicity, and distribution#distribution>)\. Зустрічайте [*Layers*](<Layers>) — поділ за *рівнем абстрактності*:

- Більшість *Monoliths* можна розділити на три або чотири [*шари*](<Layers>)\.
- Базу даних часто відокремлюють від основного застосунку\.
- [*Proxies*](<Proxy>) \(наприклад [*Firewall*](<Proxy#firewall-api-rate-limiter-api-throttling>), [*Cache*](<Proxy#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache>), [*Reverse Proxy*](<Proxy#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway>)\) — поширені доповнення до системи\.
- [*Orchestrator*](<Orchestrator>) додає шар непрямості, щоб спростити API системи для її клієнтів\.


<a id="divide-into-layers"></a>

## Розділити на Layers

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Layers.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Layers.png" alt="Monolith розділено на шари застосунку, домену й бази даних." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Layers](<Layers>)\.

<ins>Ціль</ins>: дозволити частинам системи відрізнятися за якостями, поліпшити структуру коду\.

<ins>Передумова</ins>: є природний спосіб відокремити високорівневу логіку від низькорівневих деталей реалізації та залежностей\.

Більшість систем типово застосовують *шарування*, бо воно дає багато гнучкості за дуже малу ціну\. [Поширені набори шарів](<Layers#examples>): [інтерфейс користувача](<Layers#interface-api-or-ui>), [задачі](<Layers#application-use-cases-or-integration>) \(оркестрація\), [домен](<Layers#domain-business-rules-or-model>) \(детальні бізнес\-правила\) та інфраструктура \(база даних і бібліотеки\) або фронтенд, бекенд і дані\.

<ins>Переваги</ins>:

- Це природний спосіб спеціалізувати й розв'язати дві або три команди розробки\.
- Шари можуть відрізнятися практично будь\-якою якістю:
  - Вони розгортаються й масштабуються незалежно\.
  - Вони можуть працювати на різному апаратному забезпеченні, включно з клієнтськими пристроями\.
  - Вони можуть відрізнятися мовою програмування, парадигмою й циклом релізів\.
- Більшість змін ізольовано в одному шарі\.
- *Шарування* відкриває шлях до багатьох еволюцій системи\.
- Код [стає легше читати](<Modules and complexity>)\.


<ins>Недоліки</ins>:

- Поділ наявного застосунку на *Layers* може потребувати певних зусиль\.
- Є невелика втрата продуктивності\.


<a id="use-a-database"></a>

## Використати базу даних

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20add%20Database.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20add%20Database.png" alt="Дані монолітної системи перенесено до бази даних, залишивши бізнес-логіку без стану." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Layers](<Layers>), [Shared Database](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) \([Shared Repository](<Shared Repository>)\)\.

<ins>Ціль</ins>: уникнути реалізації сховища даних\.

<ins>Передумова</ins>: системі потрібно запитувати \(можливо, також зберігати\) великий обсяг даних\.

Сховище даних нетривіально реалізувати\. Звичайні файли добрі для малих обсягів даних, але коли ваші потреби ростуть, має рости й ваша технологія\. Розгорніть базу даних\.

<ins>Переваги</ins>:

- Відома база даних точно буде надійнішою за будь\-яку внутрішню реалізацію\.
- Багато баз даних надають сильно оптимізовані алгоритми для запитування даних\.
- Для розгортання бази даних можна вибрати інше апаратне забезпечення\.
- Ваш \(тепер без стану\) застосунок буде легко масштабувати\.


<ins>Недоліки</ins>:

- Бази даних складні й потребують тонкого налаштування\.
- Ви не можете адаптувати рушій бази даних до своїх мінливих потреб\.
- Більшість баз даних не масштабується\.
- Ви заходите прямо в [прив'язку до постачальника](https://en.wikipedia.org/wiki/Vendor_lock-in)\.


<ins>Подальші кроки</ins>:

- Розгорнути кілька [*екземплярів*](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) вашого застосунку за [*Load Balancer*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>)\.
- Продовжити перехід до [*Layers*](<Layers>), відокремивши високорівневу й низькорівневу бізнес\-логіку\.
- [*Polyglot Persistence*](<Polyglot Persistence>) поліпшує продуктивність шару даних\.
- [*CQRS*](<Layered Services#command-query-responsibility-segregation-cqrs>) пропускає запити читання й запису через окремі сервіси\.
- [*Space\-Based Architecture*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>) має низьку затримку й дозволяє динамічну масштабованість усієї системи, включно з шаром даних\.
- [*Hexagonal Architecture*](<Hexagonal Architecture>) дозволить вам у майбутньому перейти на іншу базу даних\.


<a id="add-a-proxy"></a>

## Додати Proxy

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20add%20Proxy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20add%20Proxy.png" alt="Частину узагальненої функціональності monolith перенесено до proxy." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Layers](<Layers>), [Proxy](<Proxy>)\.

<ins>Ціль</ins>: уникнути реалізації узагальненої функціональності\.

<ins>Передумова</ins>: ваша система обслуговує клієнтів \(на відміну від [керування апаратним забезпеченням](<Four kinds of software#control-real-time-hardware-input>)\)\.

*Proxy* розміщується між вашою системою та її клієнтами, щоб надати узагальнену функціональність, яку інакше довелося б реалізувати самій системі\. Види *Proxy*, які використовують із [*Monolith*](<Monolith>): [*Firewall*](<Proxy#firewall-api-rate-limiter-api-throttling>), [*Cache*](<Proxy#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache>), [*Reverse Proxy*](<Proxy#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway>) і [*Adapter*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>)\. Можна розгорнути кілька *Proxies*\.

<ins>Переваги</ins>:

- Ви заощаджуєте частину часу \(і грошей\) на розробці\.
- Відомий *Proxy*, імовірно, буде безпечнішим і надійнішим за внутрішню реалізацію\.
- Можна вибрати апаратне забезпечення для розгортання *Proxy*\.


<ins>Недоліки</ins>:

- Затримка погіршується, окрім [*Response Cache*](<Proxy#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache>), де це залежить від частоти запитів\.
- *Proxy* може відмовити, що підвищує ймовірність відмови вашої системи\.
- Остерігайтеся [прив'язки до постачальника](https://en.wikipedia.org/wiki/Vendor_lock-in)\.


<ins>Подальші кроки</ins>:

- Можна додати інший вид *Proxy*\.
- Деякі системи використовують *Proxy* на кожного клієнта, що веде до [*Backends for Frontends*](<Backends for Frontends (BFF)>)\.


<a id="add-an-orchestrator"></a>

## Додати Orchestrator

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20add%20Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20add%20Orchestrator.png" alt="Orchestrator додано до монолітної системи, що дозволяє вищорівневі клієнтські запити." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Layers](<Layers>), [Orchestrator](<Orchestrator>)\.

<ins>Ціль</ins>: надати клієнтам високорівневий API, щоб поліпшити досвід розробника і продуктивність\.

<ins>Передумова</ins>: API вашої системи дрібнозернистий, і є поширені сценарії використання, що повторюють певні послідовності викликів до вашого API\.

Добре спроєктований *Orchestrator* має надавати високорівневий API, який інтуїтивний, простий у використанні й грубозернистий, щоб мінімізувати кількість взаємодій між системою та її клієнтами\. Старий спосіб доступу до початкового API системи все ще можна підтримувати для рідкісних сценаріїв або застарілих клієнтських застосунків \([*open* orchestration](<Orchestrator#open-or-relaxed>)\)\. Фактично ви програмуєте спільну логіку від імені своїх клієнтів\.

<ins>Переваги</ins>:

- Клієнтські застосунки стає легше писати\.
- Затримка поліпшується\.


<ins>Недоліки</ins>:

- Ви отримуєте ще одну рухому частину, яку треба проєктувати, тестувати, розгортати й спостерігати; бонусом — багато зустрічей між командами розробки\.
- Новий грубозернистий інтерфейс, імовірно, буде менш потужним за початковий\.


<ins>Подальші кроки</ins>:

- [*Backends for Frontends*](<Backends for Frontends (BFF)>) використовують окремий *Orchestrator* для кожного типу клієнта\.


## Подальші кроки

Застосування однієї з обговорених вище еволюцій не заважає вам пройти ще одну з них або навіть ту саму вдруге:

- Шар можна розділити на два шари\.
- Можна додати базу даних\.
- Кілька видів *Proxies* — нормально\.
- Якщо у вас ще немає *шару оркестрації*, можна додати його\.


Це були еволюції від *Layers* до [*Layers*](<Layers>)\.

Інший набір еволюцій випливає з поділу одного або кількох *шарів* на [*Services*](<Services>):

- Поділ [*Proxy*](<Proxy>) та/або [*Orchestrator*](<Orchestrator>) дає [*Backends for Frontends*](<Backends for Frontends (BFF)>), де запити від кожного виду клієнта обробляє окремий компонент\.
- Поділ шару з основною бізнес\-логікою дає [*Services*](<Services>), можливо доповнені шарами [*Middleware*](<Middleware>), [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>), [*Proxies*](<Proxy>) та/або [*Orchestrator*](<Orchestrator>)\. Якщо всі інші шари лишаються монолітними, це [*Sandwich*](<Sandwich>)\.
- Поділ *шару бази даних* веде до [*Polyglot Persistence*](<Polyglot Persistence>) зі спеціалізованими сховищами\.
- Якщо всі шари спільно мають вимір домену й розділені вздовж нього, виникають [*Layered Services*](<Layered Services>) \(або їхній підтип [*CQRS*](<Layered Services#command-query-responsibility-segregation-cqrs>)\)\.
- Якщо кожен шар поділено вздовж власного домену, система слідує [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>), побудованій навколо повторного використання компонентів\.
- Нарешті, деякі домени підтримують [*Hierarchy*](<Hierarchy>) — деревоподібну архітектуру, де кожен шар бере на себе частину функціональності системи\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Layers%20-%20Further%201.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Layers%20-%20Further%201.png" alt="Діаграми Backends for Frontends над Layers, Service-Oriented Architecture, Sandwich, Layered Services, Hierarchy і Layers із Polyglot Persistence." loading="lazy" width=100%/>
</a>
</div>

Крім того:

- Розподілені системи зазвичай дозволяють [масштабування](<Shards>) одного або кількох шарів\.
- Шар може використовувати [*Plugins*](<Plugins>) для кращої налаштовуваності\.
- UI та інфраструктурні шари можна розділити й абстрагувати за правилами [*Hexagonal Architecture*](<Hexagonal Architecture>) \(або її підтипу [*Separated Presentation*](<Hexagonal Architecture#upper-half-separated-presentation-open-host-service>)\)\.
- Систему часто можна розширити [*Scripts*](<Microkernel#interpreter-script-domain-specific-language-dsl>), що дає різновид [*Microkernel*](<Microkernel>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Layers%20-%20Further%202.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Layers%20-%20Further%202.png" alt="Діаграми Layers із plugins, Layers із scripts і Hexagonal Architecture із шаровим ядром." loading="lazy" width=100%/>
</a>
</div>

| \<\< [Еволюції Monolith, що ведуть до Shards](<Evolutions of a Monolith that lead to Shards>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Еволюції Monolith, що створюють Services](<Evolutions of a Monolith that make Services>) \>\> |
| --- | --- | --- |
