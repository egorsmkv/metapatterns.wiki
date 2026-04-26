[*Services*](<Services>) добре працюють, коли кожен сервіс відповідає піддомену і розробляється однією командою\. Якщо ці передумови змінюються, систему доведеться перебудовувати:

- Новий запит на функціональність може з'явитися поза будь\-яким із наявних піддоменів, створюючи новий сервіс\.
- Сервіс може вирости надто великим для розробки однією командою, що вимагатиме поділу\.
- Два сервіси можуть стати настільки сильно зв'язаними, що їм краще бути об'єднаними\.
- Усю систему може знадобитися склеїти назад у [*Monolith*](<Monolith>), якщо знання домену змінюється або міжсервісна комунікація сильно погіршує продуктивність\.
- Або зв'язані сервіси можна згрупувати в спільно розгортувані [*Cells*](<Hexagonal Architecture#cell-cluster-domain>), щоб зменшити експлуатаційну складність\.


<a id="add-or-split-a-service"></a>

## Додати або розділити сервіс

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Split.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Split.png" alt="Сервіс розділено навпіл." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Services](<Services>)\.

<ins>Ціль</ins>: залучити до проєкту ще одну команду, зменшити розмір наявного сервісу\.

<ins>Передумова</ins>: є слабко зв'язаний \(новий або наявний\) піддомен, який \(поки що\) не має окремого сервісу\.

Якщо потрібно додати нову функціональність, яка природно не вкладається в один із наявних сервісів, можна створити новий сервіс і, можливо, дати йому нову команду\.

Якщо один із ваших сервісів виріс надто великим, слід пошукати спосіб поділити його \(імовірно, через етап [*Sandwich*](<Sandwich>) зі спільними [*Orchestrator*](<Orchestrator>) і [*базою даних*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>)\), щоб зменшити розмір і, відповідно, складність його коду та залучити кілька команд до роботи над отриманими \(під\)сервісами\. Утім, це має сенс лише тоді, коли старий сервіс не має високої згуртованості; інакше [отримана підсистема може бути складнішою](<Modules and complexity#coupling-and-cohesion>) за початковий сервіс\.

<ins>Переваги</ins>:

- Ви отримуєте додаткову команду розробки\.
- Складність коду зменшується \(коли розділяємо наявний сервіс\) або не зростає \(коли додаємо новий\)\.
- Новий сервіс масштабується незалежно\.


<ins>Недоліки</ins>:

- Ви збільшуєте експлуатаційну складність, створюючи новий компонент системи й кілька міжкомпонентних залежностей\.
- З'являється нова точка відмови, а отже, баги й відмови стають імовірнішими\.
- Продуктивність \(або принаймні затримка й економічна ефективність\) системи погіршиться, бо міжсервісна комунікація повільна\.
- Налагоджувати сценарії використання, що зачіпають і старий, і новий сервіс, може бути важко\.


<a id="merge-services"></a>

## Об'єднати сервіси

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Merge.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Merge.png" alt="Два сервіси об'єднано." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Services](<Services>), [Monolith](<Monolith>) або [Layers](<Layers>)\.

<ins>Ціль</ins>: прийняти зв'язування піддоменів і поліпшити продуктивність\.

<ins>Передумова</ins>: сервіси використовують сумісні технології\.

Якщо ви бачите, що кілька сервісів взаємодіють між собою майже так само інтенсивно, як викликають власні внутрішні методи, вони, ймовірно, належать разом\.

Якщо ваші сценарії використання мають надто велику затримку або ви платите забагато за CPU і трафік, проблема може походити з міжсервісної комунікації, і об'єднання сервісів має допомогти\. Немає сервісів — немає болю\.

Або ж, коли знання домену змінюється \[[DDD](<Books referenced#ddd>)\], вам може довестися об'єднати значну частину коду лише для того, щоб потім знову поділити його за оновленими межами піддоменів\. Це означає [багато роботи без причини](https://martinfowler.com/bliki/MonolithFirst.html)\.

<ins>Переваги</ins>:

- Поліпшена продуктивність\.
- Частинам об'єднаного коду стає легко звертатися одна до одної й спільно використовувати дані\.
- Новий об'єднаний *сервіс* або *Monolith* легше налагоджувати, ніж початкові *Services*\.


<ins>Недоліки</ins>:

- Команди розробки стають ще взаємозалежнішими\.
- Немає доброго способу варіювати якості за піддоменом\.
- Ви втрачаєте гранулярну масштабованість за піддоменом\.
- Об'єднана кодова база може бути надто великою для комфортної розробки\.
- Якщо щось падає, падає все\.


<a id="cluster-services"></a>

## Кластеризувати сервіси

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Cluster.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Services_%20Cluster.png" alt="Сервіси згруповано в Cells, що зменшує їхні взаємозалежності." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Cell](<Hexagonal Architecture#cell-cluster-domain>) \([Hexagonal Architecture](<Hexagonal Architecture>), [Services](<Services>)\)\.

<ins>Ціль</ins>: зменшити експлуатаційну складність, розв'язати піддомени і поліпшити продуктивність\.

<ins>Передумова</ins>: є виразні піддомени\.

Коли сервісів надто багато, ніхто не бачить повної картини: які компоненти беруть участь у сценарії використання і чому світ системи працює саме так\. Крім того, керувати десятками чи сотнями різних сервісів і баз даних важко й помилконебезпечно\.

Тому кластеризуйте сервіси, що належать до спільного піддомену, у спільно розгортувану згуртовану *Cell*\.

<ins>Переваги</ins>:

- Керувати десятьма *Cells* значно легше, ніж сотнею сервісів\.
- Піддомени стають чіткішими й незалежнішими, бо їхні взаємозалежності стають явними\.
- Менше трафіку, оскільки сервіси, що тісно взаємодіють, тепер розміщені разом\.
- Нижчі вимоги до зберігання даних, оскільки вміст *Cell* може [спільно використовувати базу даних](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>)\.
- Немає шаблонного коду для версіонування або [представлень даних](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) всередині *Cell*\.


<ins>Недоліки</ins>:

- Команди розробки, що працюють над сервісами однієї *Cell*, мають синхронізувати свої дії\.
- *Cell* зазвичай масштабується як ціле\.


<ins>Подальші кроки</ins>:

- Завершити інкапсуляцію *Cell* за допомогою [*Adapters*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) і [*Ambassador Plugins*](<Plugins#ambassador-plugin-logic-extension>)\.
- Перетворити будь\-які сильно зв'язані *Cells* на [*Sandwiches*](<Sandwich>)\.


| \<\< [Еволюції Layers для здобуття гнучкості](<Evolutions of Layers to gain flexibility>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Еволюції Services, що додають шари](<Evolutions of Services that add layers>) \>\> |
| --- | --- | --- |
