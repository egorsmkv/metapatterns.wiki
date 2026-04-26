<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Backends%20for%20Frontends.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Backends%20for%20Frontends.png" alt="Діаграма Services з Backends for Frontends у координатах абстрактність-піддомен-шардинг." loading="lazy" width=100%/>
</a>
</div>

*Найміть місцевого провідника\.* Виділіть окремий сервіс для кожного виду клієнта\.

<ins>Відомий як:</ins> Backends for Frontends \(BFF\), [Layered Microservice Architecture](https://github.com/wso2/reference-architecture/blob/master/api-driven-microservice-architecture.md)\.

<ins>Структура:</ins> Шар інтеграційних сервісів поверх спільного шару основних сервісів\.

<ins>Тип:</ins> Компонент розширення, похідний від [*Orchestrator*](<Orchestrator>) та/або [*Proxy*](<Proxy>)\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Клієнти стають незалежними в протоколах, робочих процесах і, певною мірою, силах | Немає єдиного місця для наскрізних аспектів |
| Можна залучити спеціалізовану команду й технологію на кожного клієнта | Більше роботи для DevOps\-команди |
| Кілька *Orchestrators* менші й згуртованіші за початковий універсальний |  |

<ins>Посилання:</ins> [Оригінальна стаття](https://samnewman.io/patterns/architectural/bff/), [коротша](https://learn.microsoft.com/en-us/azure/architecture/patterns/backends-for-frontends) від Microsoft і [уривок](https://microservices.io/patterns/apigateway.html) з \[[MP](<Books referenced#mp>)\]\. Ось [референсні діаграми](https://github.com/wso2/reference-architecture/blob/master/api-driven-microservice-architecture.md) від WSO2 \(зверніть увагу на кілька пар *Microgateway* \+ *Integration Microservice*\)\.

Якщо певні аспекти обслуговування клієнтів нашої системи сильно відрізняються за типом клієнта \(наприклад, OLAP vs OLTP, користувач vs адміністратор, покупець vs продавець vs служба підтримки клієнтів\), має сенс використовувати окремий компонент \(титульний *Backend for Frontend* або *BFF*\) для кожного типу клієнта, щоб інкапсулювати варіацію\. Варіації протоколів вимагають кількох [*Proxies*](<Proxy>), варіації робочих процесів - кількох [*Orchestrators*](<Orchestrator>), а поєднання обох - [*API Gateways*](<Orchestrator#api-gateway>) або пар *Proxy \+ Orchestrator*\. Можна навіть змінювати мову програмування *BFF* окремо для кожного клієнта\. Недолік у тому, що коли клієнти отримують свої окремі *BFFs*, стає важко ділити між ними спільну функціональність, якщо тільки ви не готові додати ще один новий допоміжний [*сервіс*](<Services>) або [*шар*](<Layers>), який може використовувати кожен із них \(і який сильно пахнутиме [*SOA*](<Service-Oriented Architecture (SOA)>)\)\.

<a id="performance"></a>

### Продуктивність

Оскільки кілька *Orchestrators* у *BFF* не комунікують між собою, продуктивність патерну ідентична продуктивності [*Orchestrator*](<Orchestrator>): він також загалом сповільнює обробку запитів, але дає змогу виконувати кілька [специфічних оптимізацій](<Orchestrator#performance>), зокрема прямі канали комунікації між оркестрованими [сервісами](<Services>)\.

<a id="dependencies"></a>

### Залежності

Кожен *BFF* залежить від усіх сервісів, які використовує \(зазвичай від кожного сервісу в системі\)\. Самі сервіси, імовірно, незалежні, як це типово для [*оркестрованих* систем](<Orchestration>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Backends%20for%20Frontends.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Backends%20for%20Frontends.png" alt="Кожен Backend for Frontend залежить від кожного сервісу, який викликає." loading="lazy" width=91%/>
</a>
</div>

<a id="applicability"></a>

### Застосовність

*Backends for Frontends* <ins>добрі</ins> для:

- *Кількох клієнтських протоколів\.* Розгортання [*Gateway*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) для кожного протоколу ховає варіацію від нижчої системи\.
- *Кількох UI\.* Коли у вас одна команда на UI, кожна з них може [захотіти мати](https://netflixtechblog.com/embracing-the-differences-inside-the-netflix-api-redesign-15fd8b3dc49d) API, з яким їй зручно працювати\.
- *Радикально різних робочих процесів\.* Дайте кожній клієнтській команді розробки володіти компонентом і вибирати найкращі відповідні технології та практики\.


*Backends for Frontends* <ins>варто уникати</ins>, коли:

- *Клієнти здебільшого схожі\.* Важко ділити код і функціональність між *BFF*s\. Якщо клієнти мають багато спільного, спільні аспекти або знаходять місце у спільному монолітному шарі \(наприклад, кілька клієнтських протоколів вимагають кількох [*Gateways*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), але спільного [*Orchestrator*](<Orchestrator>)\), або дублюються\. *BFF* може бути не найкращим вибором: використовуйте натомість OOD \(conditions, factories, strategies, inheritance\), щоб обробляти відмінності клієнтів в одній кодовій базі\.


<a id="relations"></a>

### Відносини

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/BFF.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/BFF.png" alt="Діаграми Backends for Frontends поверх моноліту, шарів, шардів і сервісів." loading="lazy" width=100%/>
</a>
</div>

*Backends for Frontends*:

- Розширює [*Services*](<Services>) або рідко [*Monolith*](<Monolith>), [*Layers*](<Layers>) чи [*Shards*](<Shards>)\.
- Походить від клієнтського метапатерну розширення: [*Gateway*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), [*Orchestrator*](<Orchestrator>), [*API Gateway*](<Orchestrator#api-gateway>) або [*Event Mediator*](<Orchestrator#event-mediator>)\.


<a id="variants"></a>

## Варіанти

*Backends for Frontends* відрізняються видом компонента, який виділяється для кожного клієнта:

- [*Proxy*](#proxies) на клієнта, коли клієнти відрізняються протоколами\.
- [*Orchestrator*](#orchestrators) або [*Event Mediator*](#event-mediators) на клієнта для різних ролей клієнтів і сценаріїв використання\.
- [Пара *Proxy \+ Orchestrator*](#proxy--orchestrator-pairs) або [*API Gateway*](#api-gateways), коли клієнти відрізняються і протоколом, і роллю\.


<a id="proxies"></a>

### [Proxies](<Proxy>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/BFF%20-%20Gateways.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/BFF%20-%20Gateways.png" alt="Кожен gateway у шарі Backends for Frontends адаптує протокол свого клієнта й викликає сервіси доменного шару." loading="lazy" width=100%/>
</a>
</div>

Виділення [*Gateway*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) для кожного клієнта корисне, коли клієнти відрізняються режимом доступу до системи \(протоколи / шифрування / авторизація\), але не робочим процесом\.

<a id="orchestrators"></a>

### [Orchestrators](<Orchestrator>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/BFF%20-%20Orchestrators.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/BFF%20-%20Orchestrators.png" alt="Кожен orchestrator у шарі Backends for Frontends викликає сервіси доменного шару." loading="lazy" width=100%/>
</a>
</div>

[*Orchestrator*](<Orchestrator>) на клієнта має сенс, якщо клієнти використовують систему зовсім не пов'язаними способами, наприклад клієнти магазину мають мало спільного з його адміністраторами\.

<a id="proxy--orchestrator-pairs"></a>

### [Proxy](<Proxy>) \+ [Orchestrator](<Orchestrator>) pairs

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/BFF%20-%20Gateways%20+%20Orchestrators.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/BFF%20-%20Gateways%20+%20Orchestrators.png" alt="У кожній парі в шарі Backends for Frontends gateway адаптує протокол свого клієнта, тоді як orchestrator викликає сервіси доменного шару." loading="lazy" width=100%/>
</a>
</div>

Клієнти відрізняються і режимом доступу \(протоколом\), і робочим процесом\. [*Orchestrators*](<Orchestrator>) або [*Proxies*](<Proxy>) можна повторно використовувати, якщо деякі види клієнтів мають спільними лише протокол або [*прикладну логіку*](<Layers#application-use-cases-or-integration>)\.

<a id="api-gateways"></a>

### [API Gateways](<Orchestrator#api-gateway>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/BFF%20-%20API%20gateways.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/BFF%20-%20API%20gateways.png" alt="Кожен API Gateway у шарі Backends for Frontends і адаптує протокол свого клієнта, і оркеструє сервіси доменного шару." loading="lazy" width=100%/>
</a>
</div>

Клієнти відрізняються режимом доступу \(протоколом\) і робочим процесом, і є сторонній фреймворк [*API Gateway*](<Orchestrator#api-gateway>), який, здається, відповідає вашим вимогам із коробки\.

Кілька *API Gateways* відповідають буквальному значенню *Backends for Frontends*: кожна UI\-команда \([бекенд, мобільна, настільна](https://www.thoughtworks.com/insights/blog/bff-soundcloud) або [специфічна для кінцевого пристрою](https://netflixtechblog.com/embracing-the-differences-inside-the-netflix-api-redesign-15fd8b3dc49d) команда\) отримує трохи коду на боці бекенду, щоб адаптувати API й протоколи системи до своїх потреб, будуючи новий, імовірно вищорівневий спеціалізований API зі зручним транспортом\.

<a id="event-mediators"></a>

### [Event Mediators](<Orchestrator#event-mediator>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/BFF%20-%20Event%20mediators.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/3/BFF%20-%20Event%20mediators.png" alt="Кожен event mediator у шарі Backends for Frontends оркеструє сервіси доменного шару." loading="lazy" width=100%/>
</a>
</div>

\[[FSA](<Books referenced#fsa>)\] згадує, що кілька [*Event Mediators*](<Orchestrator#event-mediator>) можна розгорнути в [*Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>), щоб розділити кодову базу й поліпшити стабільність\.

<a id="evolutions"></a>

## Еволюції

Еволюції, специфічні для *BFF*, спрямовані на спільне використання логіки між *BFF*s:

- *BFF*s можна об'єднати в один [*Orchestrator*](<Orchestrator>), якщо їхня функціональність стає здебільшого ідентичною\.
- Спільний *orchestration* [*layer*](<Layers>) зі спільною функціональністю можна додати для використання *BFF*s\.
- Шар *Integration Services* під *BFF*s спрощує їх, надаючи спільні високорівневі API для отриманих [*Cells*](<Hexagonal Architecture#cell-cluster-domain>)\.
- [*Sidecars*](<Proxy#on-the-system-side-sidecar>) \(із [*Service Mesh*](<Mesh#service-mesh>)\) є способом ділити бібліотеки між *BFF*s\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/BFF.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/3/BFF.png" alt="Backends for Frontends можна об'єднати в Orchestrator, можуть ділити код через sidecars або винести спільну функціональність у dedicated orchestration layer чи Cell gateways." loading="lazy" width=100%/>
</a>
</div>

<a id="summary"></a>

## Підсумок

*Backends for Frontends* призначає [*Proxy*](<Proxy>) та/або [*Orchestrator*](<Orchestrator>) для кожного виду клієнта системи, щоб інкапсулювати клієнтоспецифічні сценарії використання та протоколи\. Недолік у тому, що немає пристойного способу ділити функціональність між *BFF*s\.

| \<\< [Polyglot Persistence](<Polyglot Persistence>) | ^ [Фрагментовані метапатерни](<Fragmented metapatterns>) ^ | [Service\-Oriented Architecture \(SOA\)](<Service-Oriented Architecture (SOA)>) \>\> |
| --- | --- | --- |
