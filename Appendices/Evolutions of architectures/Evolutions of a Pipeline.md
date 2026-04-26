[*Pipeline*](<Pipeline>) [успадковує набір еволюцій від *Services*](<Services#evolutions>)\. Компоненти можна додавати, розділяти навпіл, об'єднувати або замінювати\. Багато систем використовують [*Middleware*](<Middleware>) \(pub/sub або pipeline-фреймворк\), [*Shared Repository*](<Shared Repository>) \(який може бути базою даних або файловою системою\) чи [*Proxies*](<Proxy>)\.

Є кілька еволюцій, специфічних для *Pipeline*:

- Перший сервіс *Pipeline* можна підвищити до [*Front Controller*](<Orchestrator#inexact-front-controller>), який відстежує оновлення статусу для кожного запиту, що його обробляє\.
- Додавання [*Orchestrator*](<Orchestrator>) перетворює [*Pipeline*](<Pipeline>) на [*Services*](<Services>)\. Коли високорівнева бізнес\-логіка переходить до оркестраційного шару, сервісам не потрібно взаємодіяти напряму, канали міжсервісної комунікації зникають, а система стає ідентичною [*Orchestrated Services*](<Orchestrator>)\.


<a id="promote-a-service-to-front-controller"></a>

## Підвищити сервіс до Front Controller

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Pipeline%20promote%20Front%20Controller.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Pipeline%20promote%20Front%20Controller.png" alt="Перший сервіс pipeline підписується на сповіщення від інших сервісів і так стає Front Controller." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Front Controller](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>) \([Polyglot Persistence](<Polyglot Persistence>), [Orchestrator](<Orchestrator>)\), [Pipeline](<Pipeline>) \([Services](<Services>)\)\.

<ins>Ціль</ins>: дати клієнтам змогу запитувати стан своїх запитів\.

<ins>Передумова</ins>: кроки обробки запиту повільні \(можуть залежати від дій людини\)\.

Якщо кроки обробки запиту потребують важких обчислень або ручної дії, клієнти можуть хотіти запитувати статус своїх запитів, а аналітики — бачити вузькі місця в *Pipeline*\. Дозвольте першому сервісу в *Pipeline* відстежувати стан усіх запущених запитів, підписавшись на статусні сповіщення від інших сервісів\.

<ins>Переваги</ins>:

- Стан кожного запущеного запиту легко доступний\.


<ins>Недоліки</ins>:

- Перший сервіс у pipeline залежить від усіх інших сервісів\.


<ins>Подальші кроки</ins>:

- *Front Controller* можна далі підвищити до [*Orchestrator*](<Orchestrator>), якщо потрібно підтримувати багато складних сценаріїв\.


<a id="add-an-orchestrator"></a>

## Додати Orchestrator

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Pipeline%20use%20Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Services/Pipeline%20use%20Orchestrator.png" alt="Додавання orchestrator перетворює pipeline на Orchestrated Services." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Orchestrator](<Orchestrator>), [Services](<Services>)\.

<ins>Ціль</ins>: підтримати багато сценаріїв використання\.

<ins>Передумова</ins>: погіршення продуктивності прийнятне\.

Коли [*хореографована*](<Choreography>) система розширюється дедалі більшою кількістю сценаріїв використання, вона дуже ймовірно потрапить в інтеграційне пекло, де ніхто не розуміє, як її компоненти пов'язані між собою\. Винесіть логіку робочого процесу в окремий сервіс\.

<ins>Переваги</ins>:

- Нові сценарії використання легко додавати\.
- Підтримуються складні сценарії\.
- Сервіси не залежать один від одного\.
- Є одна команда, що працює з клієнтами; інші команди не перебувають під тиском бізнесу\.
- Дії легше виконувати паралельно\.
- Глобальні сценарії стають придатними для налагодження\.
- Сервіси не потрібно повторно розгортати, коли змінюється високорівнева логіка\.


<ins>Недоліки</ins>:

- Кількість повідомлень у системі подвоюється, тому її продуктивність може погіршитися\.
- *Orchestrator* може стати вузьким місцем розробки й продуктивності або єдиною точкою відмови\.


<ins>Подальші кроки</ins>:

- Якщо є кілька клієнтів, чиї робочі процеси суттєво відрізняються, можна застосувати [*Backends for Frontends*](<Backends for Frontends (BFF)>) з окремим *Orchestrator* для кожного клієнта\.
- Якщо *Orchestrator* стає надто великим, його можна [розділити](<Orchestrator#variants-by-structure-can-be-combined>) на шари, сервіси або і те, й інше; останній варіант дає [*Top\-Down Hierarchy*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>)\.
- *Orchestrator* можна [масштабувати](<Orchestrator#scaled>) і він може мати власну базу даних\.


| \<\< [Еволюції Services, що додають шари](<Evolutions of Services that add layers>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Еволюції Middleware](<Evolutions of a Middleware>) \>\> |
| --- | --- | --- |
