Найпоширеніші модифікації [системи *Services*](<Services>) включають допоміжні загальносистемні *layers*, які компенсують нездатність *Services* спільно використовувати щось між собою:

- [*Middleware*](<Middleware>) знає про всі розгорнуті [екземпляри](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) сервісів\. Воно опосередковує комунікацію між ними й може керувати їхнім масштабуванням і відновленням після відмов\.
- [*Sidecars*](<Proxy#on-the-system-side-sidecar>) з [*Service Mesh*](<Mesh#service-mesh>) утворюють віртуальний шар [спільних бібліотек](<Sharing functionality or data among services>) для [*Microservices*](<Services#microservices>), які він розміщує\.
- [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) спрощує початкові фази розробки та забезпечує узгодженість даних і [міжсервісну комунікацію](<Shared data>)\.
- [*Proxies*](<Proxy>) стоять між системою та її клієнтами й опікуються спільними аспектами, які інакше довелося б реалізовувати кожному сервісу\.
- [*Orchestrator*](<Orchestrator>) є єдиним місцем для високорівневої логіки кожного сценарію використання\.
- Перетворення *Services* на [*Sandwich*](<Sandwich>) значно спрощує їхню інтеграцію\.


<a id="add-a-middleware"></a>

## Додати Middleware

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20add%20Middleware.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20add%20Middleware.png" alt="Аспект комунікації services може бути покритий окремим middleware." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Middleware](<Middleware>), [Services](<Services>)\.

<ins>Ціль</ins>: подбати про масштабування, відновлення та міжсервісну комунікацію без програмування цього вручну\.

<ins>Передумова</ins>: комунікація між сервісами уніфікована\.

Розподілені системи можуть падати мільйоном способів\. Ви не хочете розмірковувати ні про це, ні про [heisenbugs](https://en.wikipedia.org/wiki/Heisenbug)\. І, ймовірно, хочете мати фреймворк для масштабування сервісів і перезапуску їх після відмови\. Візьміть стороннє *Middleware*\! Нехай ваші програмісти пишуть бізнес\-логіку, а не інфраструктуру\.

<ins>Переваги</ins>:

- Ви не вкладаєте свій час в інфраструктуру\.
- Масштабування й відновлення після помилок стають простими\.


<ins>Недоліки</ins>:

- Можлива втрата продуктивності, яка посилюється для нетипових патернів комунікації\.
- *Middleware* може бути єдиною точкою відмови\.


<ins>Подальші кроки</ins>:

- Використати [*Service Mesh*](<Mesh#service-mesh>) для динамічного масштабування і як спосіб реалізувати [спільні аспекти](<Sharing functionality or data among services>)\.


<a id="use-a-service-mesh"></a>

## Використати Service Mesh

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Multifunctional%20-%20Service%20Mesh.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Multifunctional%20-%20Service%20Mesh.png" alt="Масштабовані сервіси розміщені на спільному шарі sidecar-компонентів, який стоїть поверх спільного рушія mesh. Усі екземпляри кожного сервісу звертаються до бази даних цього сервісу." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Service Mesh](<Mesh#service-mesh>) \([Mesh](<Mesh>), [Middleware](<Middleware>)\), [Sidecar](<Proxy#on-the-system-side-sidecar>) \([Proxy](<Proxy>)\), [Services](<Services>)\.

<ins>Ціль</ins>: підтримати динамічне масштабування й міжсервісну комунікацію готовими засобами; спільно використовувати бібліотеки між сервісами\.

<ins>Передумова</ins>: екземпляри сервісів переважно [без стану](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>)\.

Архітектура [*Microservices*](<Services#microservices>) може похвалитися динамічним масштабуванням під навантаженням завдяки своєму *Mesh*\-based *Middleware*\. Вона також дозволяє сервісам спільно використовувати бібліотеки в *Sidecars* — додаткових контейнерах, розміщених поряд із кожним екземпляром сервісу, — щоб уникнути дублювання узагальненого коду між сервісами\.

<ins>Переваги</ins>:

- Динамічне масштабування й відновлення після помилок\.
- Доступне готовими засобами\.
- Надає спосіб реалізувати спільні аспекти \(cross\-cutting concerns\) один раз і використовувати отримані бібліотеки в кожному сервісі\.


<ins>Недоліки</ins>:

- Продуктивність погіршується через складну розподілену інфраструктуру\.
- Ви можете постраждати від vendor lock\-in\.


<a id="use-a-shared-repository"></a>

## Використати Shared Repository

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20to%20Shared%20Database.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20to%20Shared%20Database.png" alt="Дані окремих сервісів об'єднано в спільному репозиторії." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Shared Repository](<Shared Repository>), [Services](<Services>)\.

<ins>Ціль</ins>: дати сервісам змогу [спільно використовувати дані](<Shared data>), не інвестувати в експлуатацію кількох баз даних\.

<ins>Передумова</ins>: сервіси використовують уніфікований підхід до персистентності своїх даних\.

Насправді не кожному сервісу потрібна приватна база даних\. У багатьох випадках достатньо однієї спільної\.

<ins>Переваги</ins>:

- Сервісам легко спільно використовувати й синхронізувати дані\.
- Нижча експлуатаційна складність\.
- Немає дублювання даних\.


<ins>Недоліки</ins>:

- Усі сервіси залежать від схеми бази даних, яку стає важко змінювати\.
- Єдина база даних обмежуватиме продуктивність системи\.
- Вона також може стати єдиною точкою відмови\.


<ins>Подальші кроки</ins>:

- [*Space\-Based Architecture*](<Mesh#space-based-architecture>) масштабує шар даних, але це просте сховище ключ\-значення\.
- [*Polyglot Persistence*](<Polyglot Persistence>) — про наявність кількох спеціалізованих баз даних\.


<a id="add-a-proxy"></a>

## Додати Proxy

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20add%20Proxy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20add%20Proxy.png" alt="Узагальнені аспекти сервісів переходять до спільного proxy." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Proxy](<Proxy>), [Services](<Services>)\.

<ins>Ціль</ins>: використати спільний інфраструктурний компонент від імені всієї системи\.

<ins>Передумова</ins>: система обслуговує своїх клієнтів уніфікованим способом\.

Розміщення узагальненого компонента між системою та її клієнтами допомагає програмістам зосередитися на бізнес\-логіці, а не на протоколах, інфраструктурі чи навіть безпеці\.

<ins>Переваги</ins>:

- Ви отримуєте вибір узагальненої функціональності без інвестування часу розробки\.
- Це додатковий шар, який ізолює вашу систему і від клієнтів, і від атакувальників\.


<ins>Недоліки</ins>:

- Є штраф затримки через додатковий мережевий перехід\.
- Кожен *Proxy* може бути єдиною точкою відмови або принаймні потребує певного адміністраторського нагляду\.


<ins>Подальші кроки</ins>:

- Завжди можна додати інший вид [*Proxy*](<Proxy>)\.
- Якщо є кілька клієнтів, що відрізняються своїми протоколами, можна використати stack *Proxies* для кожного клієнта, що дає [*Backends for Frontends*](<Backends for Frontends (BFF)>)\.


<a id="use-an-orchestrator"></a>

## Використати Orchestrator

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20use%20Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20use%20Orchestrator.png" alt="Прикладну логіку винесено з окремих сервісів у спільний orchestrator." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Orchestrator](<Orchestrator>), [Services](<Services>)\.

<ins>Ціль</ins>: мати високорівневу логіку сценаріїв використання, виокремлену в зрозумілому коді\.

<ins>Передумова</ins>: сценарії використання складаються з послідовностей високорівневих кроків \(що дуже ймовірно для системи [*сервісів піддоменів*](<Services#whole-subdomain-sub-domain-services-macroservices>)\)\.

Коли сценарій використання перестрибує через кілька сервісів у танці [*хореографії*](<Choreography>), його нелегко зрозуміти, бо в коді немає єдиного місця, де його видно\. Із [*конвеєрними*](<Pipeline>) системами може бути ще гірше, бо сценарії використання втілені в структурі каналів подій між компонентами\.

Винесіть високорівневу бізнес\-логіку з хореографованих сервісів або їхніх взаємозв'язків і помістіть її в окремий компонент\.

<ins>Переваги</ins>:

- Ви більше не обмежені кількістю та складністю сценаріїв використання\.
- Глобальні сценарії використання стає значно легше налагоджувати\.
- У вас є нова команда, присвячена взаємодії з клієнтами, що звільняє інші команди для вивчення своїх частин домену або роботи над поліпшеннями\.
- Багато змін у високорівневій логіці можна реалізувати й розгорнути, не торкаючись основних сервісів\.
- Додатковий шар розв'язує основні сервіси від клієнтів системи й один від одного\.


<ins>Недоліки</ins>:

- Є втрата продуктивності, бо кількість повідомлень на сценарій використання подвоюється\.
- *Orchestrator* може стати єдиною точкою відмови\.
- Частина гнучкості втрачається, бо *Orchestrator* зв'язує якості сервісів\.


<ins>Подальші кроки</ins>:

- Якщо є кілька клієнтів, чиї робочі процеси суттєво відрізняються, можна застосувати [*Backends for Frontends*](<Backends for Frontends (BFF)>) з окремим *Orchestrator* для кожного клієнта\.
- Якщо *Orchestrator* стає надто великим, його [можна розділити](<Orchestrator#variants-by-structure-can-be-combined>) на шари, сервіси або і те, й інше; останній варіант дає [*Top\-Down Hierarchy*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>)\.
- *Orchestrator* можна [масштабувати](<Orchestrator#scaled>) і він може мати власну базу даних\.


<a id="make-a-sandwich"></a>

## Зробити Sandwich

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20to%20Sandwich.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services%20to%20Sandwich.png" alt="Прикладні й дані частини services відокремлено від доменної логіки та об'єднано в загальносистемні layers, що дає Sandwich." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Sandwich](<Sandwich>) \([Layers](<Layers>), [Services](<Services>), [Shared Database](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) \([Shared Repository](<Shared Repository>)\), [Orchestrator](<Orchestrator>)\)\.

<ins>Ціль</ins>: спростити інтеграцію тісно зв'язаних сервісів\.

<ins>Передумова</ins>: сервіси мають сумісні технології у своїх шарах сценаріїв використання й даних\.

Тісно зв'язані сервіси витрачають багато зусиль програмування й продуктивності на шаблонну комунікацію та передавання даних\. Водночас їхня [*доменна* логіка](<Layers#domain-business-rules-or-model>) лишається доволі незалежною, що робить повне об'єднання в [*Monolith*](<Monolith>) непрактичним\.

Спробуйте об'єднати лише [*сценарії використання*](<Layers#application-use-cases-or-integration>) і [*збереження стану*](<Layers#data-persistence>), залишивши *доменний* шар розділеним\.

<ins>Переваги</ins>:

- *Сценарії використання* стає значно легше налагоджувати\.
- Немає шаблонного коду для комунікації між сервісами\.
- Немає дублювання даних або передавання даних між сервісами\.
- У вас є нова команда, присвячена сценаріям використання й взаємодії з клієнтами\.
- Багато змін у *сценаріях використання* можна реалізувати й розгорнути, не торкаючись *доменної* логіки\.


<ins>Недоліки</ins>:

- Сервіси зв'язані у своїх властивостях\.
- Є єдині точки відмови, що роблять систему повністю непрацездатною\.
- *Shared Database* обмежує продуктивність системи\.


<ins>Подальші кроки</ins>:

- [*Space\-Based Architecture*](<Mesh#space-based-architecture>) масштабує *data* layer\.


| \<\< [Еволюції Services, що перебудовують сервіси](<Evolutions of Services that restructure services>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Еволюції Pipeline](<Evolutions of a Pipeline>) \>\> |
| --- | --- | --- |
