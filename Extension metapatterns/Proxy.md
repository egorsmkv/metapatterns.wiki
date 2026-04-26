<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Proxy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Proxy.png" alt="Діаграма Services із Proxy у координатах абстрактності, піддоменів і шардингу." loading="lazy" width=100%/>
</a>
</div>

*Чи варто будувати стіну?* Шар непрямості між вашою системою та її клієнтами\.

<ins>Відомий як:</ins> [Proxy](https://refactoring.guru/design-patterns/proxy) \[[GoF](<Books referenced#gof>)\]\.

<ins>Структура:</ins> Шар, який попередньо обробляє та/або маршрутизує користувацькі запити\.

<ins>Тип:</ins> Компонент розширення\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Відокремлює наскрізні аспекти від сервісів | Єдина точка відмови |
| Розв'язує систему від її клієнтів | Більшість *Proxies* погіршують затримку |
| Мала поверхня атаки |  |
| Кілька типів *Proxies* доступні готовими |  |

<ins>Посилання:</ins> Половина \[[DDS](<Books referenced#dds>)\] присвячена використанню *Proxies*\. Див\. також: \[[POSA4](<Books referenced#posa4>)\] про *Proxy*; [Chris Richardson](https://microservices.io/patterns/apigateway.html) і [Microsoft](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/gateway) про *API Gateway*; [Martin Fowler](https://martinfowler.com/articles/gateway-pattern.html) про *Gateway*, *Facade* і *API Gateway*\.

*Proxy* стоїть між реалізацією \(під\)системи та її користувачами\. Він отримує запит від клієнта, виконує певну попередню обробку, а потім пересилає запит до нижчорівневого компонента\. Іншими словами, *Proxy* інкапсулює вибрані аспекти комунікації системи з її клієнтами, слугуючи ще одним шаром непрямості\. Він також може розв'язувати внутрішній устрій системи від змін у публічному протоколі\. [Головні функції](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/gateway) *Proxy* включають:

- *Ізоляція* — *Proxy* приховує від клієнтів внутрішній устрій системи за ним\. Це і покращує безпеку, бо доступ до інших компонентів системи контролюється, і дозволяє змінювати компоненти або структуру системи, бо ніщо зовнішнє не знає, що стоїть за *Proxy*\.
- *Переклад* — *Proxy* може перетворювати між внутрішнім протоколом системи та її опублікованими інтерфейсами\. [*User Interface*](#user-interface-presentation-layer-separated-presentation-command-line-interface-cli-graphical-user-interface-gui-frontend-human-machine-interface-hmi-man-machine-interface-mmi-operator-interface) — перекладальний *Proxy*, доведений до крайності: він представляє внутрішні дані й команди системи як зрозумілу людині інформацію\.
- *Маршрутизація* — *Proxy* відстежує адреси розгорнутих екземплярів компонентів системи й здатен переслати клієнтський запит до [*шарда*](<Shards>) або [*сервісу*](<Services>), який може його обробити\. Клієнтам потрібно знати лише публічну адресу *Proxy*\. *Proxy* також може відповісти самостійно, якщо запит недійсний або в кеші *Proxy* є відповідна відповідь\.
- *Розвантаження* — *Proxy* може реалізовувати загальні аспекти \([*наскрізні аспекти*](https://en.wikipedia.org/wiki/Cross-cutting_concern)\) публічного інтерфейсу системи, як автентифікація, авторизація, шифрування, журналювання запитів, підтримка вебпротоколу тощо, які інакше довелося б реалізувати нижчим компонентам системи\. Це дозволяє сервісам зосередитися на тому, заради чого ви їх пишете, — бізнес-логіці\.


<a id="performance"></a>

### Продуктивність

Більшість типів *Proxies* обмінює затримку \(додатковий мережевий перехід\) на якусь іншу якість:

- [*Firewall*](#firewall-api-rate-limiter-api-throttling) уповільнює обробку добрих запитів, але *захищає* систему від атак\.
- І [*Load Balancer*](#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler), і [*Dispatcher*](#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway) дозволяють використовувати кілька серверів \(з ідентичними або спеціалізованими компонентами відповідно\), щоб покращити *пропускну здатність* системи, але все одно додають до мінімальної затримки\.
- [*Adapter*](#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver) додає *сумісність*, але його ціна в затримці вища, ніж у інших *Proxies*, бо він не лише пересилає початкове повідомлення, а й змінює його корисне навантаження — дія, що включає обробку даних і серіалізацію\.


[*Cache*](#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache) у цьому сенсі трохи дивний\. Він покращує затримку і пропускну здатність для повторних запитів, але погіршує затримку для унікальних\. Крім того, його часто розміщують разом з іншим типом *Proxy*, щоб уникнути додаткового мережевого переходу між *Proxies*, що робить кешування майже безкоштовним з погляду затримки\.

<a id="dependencies"></a>

### Залежності

*Proxies* сильно відрізняються функціональністю й рівнем втручання\. Найзагальніші *Proxies*, як *Firewalls*, можуть нічого не знати про систему або її клієнтів\. *Response Cache* або *Adapter* має розбирати вхідні повідомлення, тому залежить від протоколу комунікації й формату повідомлень\. *Load Balancer* або *Dispatcher* знає і протокол, і склад системи\.

Насправді, оскільки *Proxies* зазвичай отримують свої залежності через конфігурацію під час запуску або через API, немає потреби змінювати код *Proxy* щоразу, коли щось змінюється в нижчій системі\.

<a id="applicability"></a>

### Застосовність

*Proxy* <ins>допомагає</ins> з:

- *Багатокомпонентними системами\.* Наявність кількох типів та/або екземплярів сервісів означає потребу знати адреси компонентів, щоб звертатися до них\. *Proxy* інкапсулює це знання й може також надавати іншу спільну функціональність як додаткову перевагу\.
- *Динамічним масштабуванням або шардингом\.* *Proxy* і знає структуру системи \(адресу кожного екземпляра сервісу\), і доставляє користувацькі запити, тому це місце для реалізації *шардингу* \(коли екземпляр сервісу [присвячений підмножині користувачів](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>)\) або *балансування навантаження* \(коли будь-який екземпляр сервісу може [обслуговувати будь-якого користувача](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>)\), а також навіть керування розміром пулу екземплярів сервісу\.
- *Кількома клієнтськими протоколами*\. Коли *Proxy* є кінцевою точкою для користувачів системи, він може перекладати кілька зовнішніх \(користувацьких\) протоколів в уніфіковане внутрішнє представлення\.
- *Безпекою системи\.* Хоча *Proxy* не робить систему безпечнішою сам по собі, він знімає тягар міркувань безпеки із сервісів, що реалізують бізнес-логіку, покращуючи розділення відповідальностей і роблячи компоненти системи простішими й тупішими\. Готовий *Proxy* може бути менш вразливим порівняно з внутрішньо розробленими сервісами \(але не нехтуйте [безпекою через неясність](https://en.wikipedia.org/wiki/Security_through_obscurity)\!\)\.


*Proxy* <ins>шкодить</ins>:

- *Критичним шляхам реального часу\.* Він додає додатковий перехід в обробку запиту, збільшуючи затримку для ретельно оптимізованих сценаріїв використання\. Такі запити можуть потребувати обходу *Proxies*\.


<a id="relations"></a>

### Зв'язки

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Proxy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Proxy.png" alt="Proxy для моноліту, шардів, шарів і сервісів." loading="lazy" width=100%/>
</a>
</div>

*Proxy*:

- Розширює [*Monolith*](<Monolith>) або [*Layers*](<Layers>) \(утворюючи *Layers*\), [*Shards*](<Shards>) чи [*Services*](<Services>)\.
- Може бути розширений іншим *Proxy* або об'єднаний з [*Orchestrator*](<Orchestrator>) в [*API Gateway*](<Orchestrator#api-gateway>)\.
- Може бути частиною [*Sandwich*](<Sandwich>)\.
- Принаймні один *Proxy* на [*сервіс*](<Services>) використовують [*Message Bus*](<Middleware#message-bus>), [*Enterprise Service Bus*](<Middleware#enterprise-service-bus-esb>), [*Service Mesh*](<Mesh#service-mesh>) і [*Hexagonal Architecture*](<Hexagonal Architecture>)\.
- Є спеціальним випадком \(коли є один тип клієнта\) [*Backends for Frontends*](<Backends for Frontends (BFF)>)\.


## Варіанти за прозорістю

*Proxy* [може або повністю ізолювати систему, яку представляє, або лише допомагати встановлювати з'єднання](https://community.f5.com/kb/technicalarticles/what-is-a-proxy/282718) між клієнтами й серверами\. Це нагадує [закриті й відкриті шари](<Layers#dependencies>), бо *Proxy* є [шаром](<Layers>) між системою та її клієнтами\.

<a id="full-proxy"></a>

### Full Proxy

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Full%20Proxy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Full%20Proxy.png" alt="Full proxy опосередковує всі повідомлення між клієнтом і сервером." loading="lazy" width=94%/>
</a>
</div>

*Full Proxy* обробляє кожне повідомлення між системою та її клієнтами\. Він повністю ізолює систему й може втручатися в протоколи, але ресурсомісткий і додає затримку\. [*Adapters*](#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver) і [*Response Caches*](#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache) завжди є *Full Proxies*\.

<a id="half-proxy"></a>

### Half\-Proxy

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Half%20Proxy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Half%20Proxy.png" alt="Half-proxy перехоплює лише запит встановлення сесії і прозорий для подальшої комунікації в межах сесії між клієнтом і сервером." loading="lazy" width=100%/>
</a>
</div>

*Half\-Proxy* перехоплює, аналізує й маршрутизує запит встановлення сесії від клієнта, але потім виходить із циклу\. Він може все ще пересилати наступні повідомлення, не заглядаючи в їхній вміст, або навіть допомогти з'єднати клієнта й сервер напряму; це відомо як [*direct server return*](https://www.haproxy.com/glossary/what-is-direct-server-return-dsr) *\(DSR\)*\. Цей підхід швидший і значно менш ресурсомісткий, але також менш безпечний і менш гнучкий, ніж *Full Proxy*\. [*Firewall*](#firewall-api-rate-limiter-api-throttling), [*Load Balancer*](#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler) або [*Reverse Proxy*](#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway) можуть діяти як *Half\-Proxy*\. Сервери IP-телефонії часто використовують *DSR*: сервер допомагає сторонам дзвінка знайти одна одну й встановити пряму медіакомунікацію\.

## Варіанти за розміщенням

Оскільки *Proxy* стоїть між \(під\)системою та її клієнтом\(ами\), можна уявити кілька способів його розгортання й узагальнити це спостереження на інші типи компонентів:

<a id="separate-deployment-standalone"></a>

### Окреме розгортання: Standalone

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Proxy%20placement%20-%20Standalone.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Proxy%20placement%20-%20Standalone.png" alt="Standalone proxy розміщений між клієнтом і шаром сервісів." loading="lazy" width=100%/>
</a>
</div>

Ми можемо розгорнути *Proxy* як окремий системний компонент\. Це має недолік додаткового мережевого переходу \(вища затримка\) на шляху кожного клієнтського запиту до системи й назад, але цього не уникнути в таких випадках:

- *Proxy* використовує багато системних ресурсів, тому його не можна розмістити разом з іншим компонентом\. Це здебільшого стосується [*Firewall*](#firewall-api-rate-limiter-api-throttling) і [*Cache*](#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache)\.
- *Proxy* має стан і працює з кількома сервісами, що справедливо для [*Load Balancer*](#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler), [*Reverse Proxy*](#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway) або [*API Gateway*](#api-gateway)\.


<a id="on-the-system-side-sidecar"></a>

### На боці системи: Sidecar

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Proxy%20placement%20-%20Sidecar.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Proxy%20placement%20-%20Sidecar.png" alt="Sidecar розміщений разом із сервісами і перекладає протокол клієнта в API сервісу." loading="lazy" width=100%/>
</a>
</div>

Ми часто можемо розмістити *Proxy* разом з нашою системою, коли остання не розподілена\. Це уникає додаткової мережевої затримки, трафіку, операційної складності й не додає нового обладнання, яке може відмовити в найневдаліший момент\. Таке розміщення називається *Sidecar* \[[DDS](<Books referenced#dds>)\] \(за аналогією з мотоциклетною коляскою\), і воно здебільшого застосовне до [*Adapters*](#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver)\.

Варто зазначити, що *Sidecar* — спільне розміщення узагальненого компонента і бізнес-логіки — радше DevOps-підхід, ніж архітектурний патерн, тому його можна побачити в різних використаннях \[[DDS](<Books referenced#dds>)\]:

- Як *Proxy* між компонентом і його клієнтами\.
- Як додатковий [*сервіс*](<Services>), що надає спостережуваність або конфігурує головний сервіс\.
- Як [*шар*](<Layers>) із утилітами загального призначення\.
- Як *Adapter* для [*Middleware*](<Middleware>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Sidecars.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Sidecars.png" alt="Proxy між сервісом і його клієнтом; між сервісом і middleware; розширення поруч із сервісом; утилітарний шар під сервісом." loading="lazy" width=100%/>
</a>
</div>

[*Service Mesh*](<Mesh#service-mesh>) \([*Middleware*](<Middleware>) для [*Microservices*](<Services#microservices>)\) інтенсивно використовує *Sidecars*, щоб розміщувати будь-який узагальнений код разом із кожним екземпляром *Microservice*\.

<a id="on-the-client-side-ambassador"></a>

### На боці клієнта: Ambassador

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Proxy%20placement%20-%20Ambassador.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Proxy%20placement%20-%20Ambassador.png" alt="Ambassador працює на боці клієнта й перекладає протокол клієнта в протокол, який використовується із сервісом." loading="lazy" width=100%/>
</a>
</div>

Нарешті, *Proxy* може бути розміщений разом із клієнтами компонента, стаючи *Ambassador* \[[DDS](<Books referenced#dds>)\]\. Його сценарії використання включають:

- Системи з малою затримкою зі [*шардами* зі станом](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>): кожен клієнт має звертатися до шарда, який має його дані, і *Proxy* знає, як його обрати\.
- [*Adapters*](#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver), що допомагають клієнтським застосункам використовувати оптимізований або захищений протокол\.


Зокрема, [*Plugin*](<Plugins>) може діяти як *Ambassador* для своєї початкової підсистеми\. Він ухвалює локальні рішення в деяких сценаріях, тоді як інші змушують його спілкуватися із сервісом, який він представляє\. Див\. [*Ambassador Plugin*](<Plugins#ambassador-plugin-logic-extension>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Ambassador%20Plugin.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Ambassador%20Plugin.png" alt="Ambassador plugin є частиною одного сервісу, розміщеною всередині іншого сервісу. Коли його викликають, він може консультуватися зі своїм початковим сервісом або ухвалювати незалежні рішення." loading="lazy" width=100%/>
</a>
</div>

## Приклади

*Proxies* повсюдні в бекенд\-системах, бо використання одного або кількох із них звільняє нижчий код від потреби надавати шаблонну небізнесову функціональність\. Звично мати кілька типів *Proxies*, розгорнутих послідовно \(наприклад [*API Gateways*](#api-gateway) за [*Load Balancers*](#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler) за [*Firewall*](#firewall-api-rate-limiter-api-throttling)\), багато з яких [*об'єднані в пул*](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) для покращення продуктивності й стабільності\. Також можна використовувати кілька типів *Proxies* паралельно, кожен для свого типу клієнта, отримуючи [*Backends for Frontends*](<Backends for Frontends (BFF)>)\.

Оскільки *Proxies* використовуються для багатьох цілей, є різноманітні спеціалізації й назви\. Нижче дуже груба категоризація, ускладнена тим, що реальні *Proxies* часто реалізують кілька категорій одночасно:

> Наприклад, NGINX заявляє, що є: HTTP\-вебсервером, [*Reverse Proxy*](#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway), [*Cache*](#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache) вмісту, [*Load Balancer*](#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler), TCP/UDP *Proxy*\-сервером і поштовим *Proxy*\-сервером — усе одразу\.

- [*Firewall*](#firewall-api-rate-limiter-api-throttling) захищає систему від атак\.
- [*Response Cache*](#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache) повторно використовує відповіді системи, щоб зменшити навантаження на неї\.
- [*Load Balancer*](#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler) рівномірно розподіляє запити між кількома екземплярами сервісу\.
- [*Reverse Proxy*](#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway) диспетчеризує запити, що приходять через одну точку входу, до кількох внутрішніх сервісів\.
- [*Adapter*](#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver) перекладає між парою протоколів або інтерфейсів\.
- [*API Gateway*](#api-gateway) розбирає клієнтський протокол, інтерпретує складені запити й пересилає підзапити кільком внутрішнім сервісам\.
- [*User Interface*](#user-interface-presentation-layer-separated-presentation-command-line-interface-cli-graphical-user-interface-gui-frontend-human-machine-interface-hmi-man-machine-interface-mmi-operator-interface) представляє систему способом, зручним для взаємодії з людиною\.


<a id="firewall-api-rate-limiter-api-throttling"></a>

### Firewall, \(API\) Rate Limiter, API Throttling

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Firewall.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Firewall.png" alt="Firewall пропускає запит від доброго клієнта, тоді як запити від зловмисного клієнта блокуються." loading="lazy" width=92%/>
</a>
</div>

*Firewall* — компонент для білого й чорного списків мережевого трафіку, здебільшого для захисту від атак\. Можна використовувати і узагальнені апаратні *Firewalls* на зовнішньому периметрі для захисту від brute force і \(D\)DoS, і складніші правила доступу на другому шарі програмних *Firewalls*, щоб захистити критичні дані й сервіси від неавторизованого доступу\.

[*Rate Limiting*](https://testfully.io/blog/api-rate-limit/) гарантує, що жоден клієнт не використовує забагато ресурсів системи: він задає ліміт кількості запитів від одного джерела, які система може обробити за одиницю часу\. Усі запити понад ліміт відхиляються\.

*Throttling* відрізняється від *Rate Limiting* тим, що запити понад ліміт ставляться в чергу для пізнішої обробки, фактично уповільнюючи комунікацію з агресивними клієнтами\.

<a id="response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache"></a>

### Response Cache, Read\-Through Cache, Write\-Through Cache, Write\-Behind Cache, Cache, Caching Layer, [Distributed Cache, Replicated Cache](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Cache.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Cache.png" alt="Cache проксіює запити й запам'ятовує відповіді, щоб скоротити обробку майбутніх запитів." loading="lazy" width=100%/>
</a>
</div>

Якщо система часто отримує однакові запити, можна запам'ятовувати її відповіді на найчастіші з них і повертати кешовану відповідь без повної повторної обробки запиту\. Насправді все складніше, бо користувачі схильні змінювати дані, які система зберігає, що потребує різних *політик оновлення кешу*\. *Response Cache* може бути розміщений разом із [*Load Balancer*](#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler), або його можна \[[DDS](<Books referenced#dds>)\] [*шардувати*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) \(кожен *Cache* обробляє унікальну підмножину запитів\) та/або [*реплікувати*](<Shards#persistent-copy-replica>) \(усі *Caches* схожі\), і тоді він потребує власного *Load Balancer*\.

Він називається *Response Cache*, бо зберігає відповіді системи на запити її користувачів, або просто *Cache* \[[DDS](<Books referenced#dds>)\], бо це найпоширеніший тип *Cache* у системній архітектурі\.

Якщо кешована підсистема — база даних, можна розрізняти запити читання й запису:

- [*Read\-Through Cache*](https://www.enjoyalgorithms.com/blog/read-through-caching-strategy) — коли *Cache* оновлюється на промаху для запиту читання, але прозорий для запитів запису або інвалідований ними\.
- [*Write\-Through Cache*](https://www.enjoyalgorithms.com/blog/write-through-caching-strategy) — коли *Cache* оновлюється запитами запису, що проходять через нього\.
- [*Write\-Behind*](https://www.enjoyalgorithms.com/blog/write-behind-caching-pattern) — коли *Cache* агрегує кілька запитів запису, щоб пізніше надіслати їх у базу даних пакетом, заощаджуючи пропускну здатність і, можливо, об'єднуючи кілька оновлень того самого ключа\.


Можна об'єднати кілька серверів у віртуальний *Caching Layer* \[[DDS](<Books referenced#dds>)\]:

- У найпростішому випадку, який не потребує жодної додаткової інструментації окрім [*Load Balancer*](#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler), екземпляри *Caches* незалежні й можуть повертати застарілі результати\.
- У *Distributed Cache*, керованому [*Sharding Proxy*](#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler), кожен сервер \([*шард*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>)\) тримає підмножину кешованих даних, дозволяючи кешувати набори даних, які не вміщуються в пам'ять одного комп'ютера\.
- У *Replicated Cache* набори даних усіх серверів ідентичні й синхронізуються за будь-якої модифікації\. Це масштабує пропускну здатність кешу, але потребує певного рушія синхронізації, як [*Data Grid*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>)\.


<a id="load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler"></a>

### Load Balancer, Sharding Proxy, Cell Router, Messaging Grid, Scheduler

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Load%20Balancer.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Load%20Balancer.png" alt="Load Balancer пересилає клієнтський запит до будь-якого вільного екземпляра сервісу без стану. Sharding Proxy пересилає клієнтський запит до шарда, що містить дані клієнта." loading="lazy" width=100%/>
</a>
</div>

Тут ми маємо апаратний або програмний компонент, який розподіляє користувацький трафік між кількома [екземплярами](<Shards>) сервісу:

- *Sharding Proxy* \[[DDS](<Books referenced#dds>)\] обирає [*шард*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) на основі конкретних даних, наявних у запиті \(маршрутизація запитів на 7 рівні OSI\), для системи, де кожен шард володіє частиною стану системи, тому лише один \(або кілька для [*реплікованих*](<Shards#persistent-copy-replica>) *шардів*\) із шардів має дані, потрібні для обробки клієнтського запиту\.
- [*Load Balancer*](https://en.wikipedia.org/wiki/Load_balancing_(computing)) \[[DDS](<Books referenced#dds>)\] для [*пулу екземплярів без стану*](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) або [*реплік*](<Shards#persistent-copy-replica>), або *Messaging Grid* \[[FSA](<Books referenced#fsa>)\] у [*Space\-Based Architecture*](<Sandwich#space-based-architecture>) рівномірно розподіляє вхідний трафік між ідентичними обробниками запитів \([4 рівень OSI](https://en.wikipedia.org/wiki/OSI_model), балансування навантаження\), щоб захистити будь-який екземпляр нижчої системи від перевантаження\. У деяких випадках він має знати про сесію \(обробляти 7 рівень OSI\), щоб гарантувати, що всі запити від клієнта пересилаються до того самого екземпляра сервісу \[[DDS](<Books referenced#dds>)\]\.
- Він може пересилати запити читання до [*реплік лише для читання*](<Polyglot Persistence#read-only-replicas>) даних, тоді як запити запису надсилаються до головної бази даних \(поведінка, схожа на [*CQRS*](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)\)\.
- [*Cell Router*](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/cell-routing.html) обирає датацентр, найближчий до розташування користувача\.


*Load Balancers* дуже поширені у високонавантажених бекенд\-системах\. Системи високої доступності розгортають кілька екземплярів *Load Balancer* паралельно, щоб лишатися функціональними, якщо один із *Load Balancers* відмовить\. CPU\-інтенсивні застосунки \(наприклад 3D\-ігри\) часто публікують асинхронні задачі для виконання *Thread Pools* під наглядом *Scheduler*\. Схожий патерн трапляється в ядрах ОС і фреймворках *fiber* або *actor*, де обмежений набір прив'язаних до CPU потоків планується для запуску значно більшої кількості задач\.

<a id="dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway"></a>

### Dispatcher, Reverse Proxy, Ingress Controller, Edge Service, Microgateway

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Dispatcher.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Dispatcher.png" alt="Dispatcher відкриває інтерфейс, який об'єднує інтерфейси сервісів нижче." loading="lazy" width=100%/>
</a>
</div>

[*Reverse Proxy*, *Ingress Controller*](https://traefik.io/blog/reverse-proxy-vs-ingress-controller-vs-api-gateway/), [*Edge Service*](https://medium.com/knerd/api-infrastructure-at-knewton-whats-in-an-edge-service-51a3777aeb41) або [*Microgateway*](https://github.com/wso2/reference-architecture/blob/master/event-driven-api-architecture.md) — маршрутизатор, що стоїть між інтернетом і внутрішньою мережею організації\. Він дозволяє клієнтам використовувати публічну адресу системи, не знаючи, як і де обробляються їхні запити\. Він розбирає користувацькі запити й пересилає їх до внутрішнього сервера на основі тіла запиту\. *Reverse Proxy* можна розширити функціональністю брандмауера, завершення SSL, балансування навантаження й кешування\. Приклади включають Nginx\.

*Dispatcher* \[[POSA1](<Books referenced#posa1>)\] — схожий компонент для однопроцесного застосунку\. Він обслуговує складний інтерфейс командного рядка, приймаючи й попередньо обробляючи користувацькі команди лише для того, щоб переслати кожну команду модулю, який знає, як її обробити\. Модулі можуть реєструвати свої команди в *Dispatcher* під час запуску або в коді може бути статична таблиця диспетчеризації\.

Ви могли помітити, що *Dispatcher* або *Reverse Proxy* дуже схожий на [*Load Balancer* або *Sharding Proxy*](#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler): вони відрізняються переважно тим, яка система лежить під ними — [*Services*](<Services>) чи [*Shards*](<Shards>)\.

<a id="adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver"></a>

### Adapter, [Anticorruption Layer, Abstraction Layer](<Hexagonal Architecture#lower-half-pedestal-abstraction-layer-anticorruption-layer>), [Open Host Service](<Hexagonal Architecture#upper-half-separated-presentation-open-host-service>), Gateway, Message Translator, API Service, Cell Gateway, \(inexact\) Backend for Frontend, Database Access Layer, Data Mapper, Repository, [Driver](<Services#inexact-device-drivers-pedestal>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Adapter.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Adapter.png" alt="Adapter між клієнтом і постачальником сервісу перекладає між їхніми протоколами." loading="lazy" width=100%/>
</a>
</div>

[*Adapter*](https://refactoring.guru/design-patterns/adapter) \[[GoF](<Books referenced#gof>), [DDS](<Books referenced#dds>)\] — здебільшого *Proxy* без стану, який перекладає між внутрішнім і публічним протоколами та форматами API\. Його часто можна розмістити разом із *Reverse Proxy*\. Коли він адаптує повідомлення, його називають *Message Translator* \[[EIP](<Books referenced#eip>), [POSA4](<Books referenced#posa4>)\]\.

Оскільки *Adapter* адаптує у двох напрямах, його часто знаходять між двома компонентами \(у [*Hexagonal Architecture*](<Hexagonal Architecture>)\) або між компонентом і [*Middleware*](<Middleware>) \(у [*Enterprise Service Bus*](<Middleware#enterprise-service-bus-esb>) і [*Service Mesh*](<Middleware#service-mesh>)\)\.

У \[[DDD](<Books referenced#ddd>)\], коли один компонент \(*споживач*\) залежить від іншого \(*постачальника*\), між ними може бути *Adapter*, щоб розв'язати їх\. Він називається *Anticorruption Layer* \[[DDD](<Books referenced#ddd>)\] \(бо захищає свій хост від змін у залежностях\), коли належить команді споживача, або *Open Host Service* \[[DDD](<Books referenced#ddd>)\] \(через готовність обслуговувати будь-яких клієнтів\), якщо постачальник додає його, щоб надати один або кілька стабільних інтерфейсів \(*Published Languages* \[[DDD](<Books referenced#ddd>)\]\)\.

*Gateway* \[[PEAA](<Books referenced#peaa>)\] або [*API Service*](https://backendless.com/what-is-api-as-a-service/) часто означає *Adapter* із додатковою функціональністю, як *Reverse Proxy*, авторизація й автентифікація\. [*Cell Gateway*](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md) — *Gateway* для [*Cell*](<Hexagonal Architecture#cell-cluster-domain>)\.

Коли *Gateway* перекладає один публічний метод API у кілька викликів до внутрішніх сервісів, він стає *API Gateway* \[[MP](<Books referenced#mp>)\], який є агрегатом *Proxy* \(для перекладу протоколу\) і [*Orchestrator*](<Orchestrator>)\.

*Adapter* між кінцевим клієнтом \(вебінтерфейсом, мобільним застосунком тощо\) і API системи часто називають [*Backend for Frontend*](<Backends for Frontends (BFF)>)\. Він розв'язує UI від API системи, яким володіє бекенд, даючи командам обох компонентів свободу працювати з меншою синхронізацією\.

*Adapters* між програмним забезпеченням і апаратними компонентами називаються драйверами пристроїв \(*Drivers*\)\.

Є також ціла купа *Abstraction Layers*, що мають на меті захистити бізнес-логіку від її середовища; ідея, яку [доведено до досконалості](<Hexagonal Architecture#lower-half-pedestal-abstraction-layer-anticorruption-layer>) в [*Hexagonal Architecture*](<Hexagonal Architecture>):

- [*Hardware Abstraction Layer*](https://en.wikipedia.org/wiki/Hardware_abstraction) \(*HAL*\) приховує деталі обладнання, щоб зробити код переносним\.
- [*Operating System Abstraction Layer*](https://en.wikipedia.org/wiki/Operating_system_abstraction_layer) \(*OSAL*\) або *Platform Abstraction Layer* \(*PAL*\) абстрагує ОС, щоб зробити застосунок кросплатформним\.
- [*Database Abstraction Layer*](https://en.wikipedia.org/wiki/Database_abstraction_layer) \(*DBAL* або *DAL*\), *Database Access Layer* \[[POSA4](<Books referenced#posa4>)\] або *Data Mapper* \[[PEAA](<Books referenced#peaa>)\] намагається допомогти будувати застосунки, незалежні від бази даних, роблячи всі бази даних однаковими на вигляд\.
- [*Repository*](https://martinfowler.com/eaaCatalog/repository.html) \[[PEAA](<Books referenced#peaa>), [DDD](<Books referenced#ddd>)\] надає методи для доступу до запису, збереженого в базі даних, так, ніби це об'єкт у пам'яті застосунку\.


> *Adapter* створює [шар непрямості](https://en.wikipedia.org/wiki/Fundamental_theorem_of_software_engineering) між вашим кодом і бібліотекою або сервісом, які він використовує\. Якщо інтерфейс зовнішнього компонента зміниться або вам потрібно буде замінити цю річ несумісною реалізацією від іншого постачальника, а ваш код звертається до компонента напряму, вам доведеться робити багато змін по всьому коду\. Однак якщо між ними є *Adapter*, ваш код залежить лише від інтерфейсу *Adapter*\. І коли зовнішній компонент змінюється або замінюється, змінитися має лише відносно мала реалізація *Adapter*, тоді як ваш головний код благословенно не знає, що лежить за межами *Adapter*\.

<a id="api-gateway"></a>

### [API Gateway](<Orchestrator#api-gateway>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/API%20Gateway.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/API%20Gateway.png" alt="API Gateway одночасно перекладає протокол клієнта в протокол системи й викликає сервіси паралельно." loading="lazy" width=100%/>
</a>
</div>

*API Gateway* \[[MP](<Books referenced#mp>)\] — злиття [*Gateway*](#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver) \(*Proxy*\) і [*API Composer*](<Orchestrator#api-composer-remote-facade-gateway-aggregation-composed-message-processor-scatter-gather-mapreduce>) \([*Orchestrator*](<Orchestrator>)\)\. Аспект *Gateway* інкапсулює зовнішній \(публічний\) протокол, тоді як *API Composer* перекладає високорівневі публічні методи API системи в кілька \(зазвичай паралельних\) викликів до API внутрішніх компонентів, збирає результати й поєднує їх у відповідь\.

*API Gateway* [розглянуто докладніше](<Orchestrator#api-gateway>) у *Orchestrator*\.

<a id="user-interface-presentation-layer-separated-presentation-command-line-interface-cli-graphical-user-interface-gui-frontend-human-machine-interface-hmi-man-machine-interface-mmi-operator-interface"></a>

### User Interface, Presentation Layer, [Separated Presentation](<Hexagonal Architecture#upper-half-separated-presentation-open-host-service>), Command Line Interface \(CLI\), Graphical User Interface \(GUI\), Frontend, Human\-Machine Interface \(HMI\), Man\-Machine Interface \(MMI\), Operator Interface

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/User%20Interface.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/User%20Interface.png" alt="Інтерфейс користувача стоїть між людиною й програмним забезпеченням. Він отримує введення мишею і створює виведення на дисплеї." loading="lazy" width=100%/>
</a>
</div>

*Adapter* між людиною й комп'ютерною системою називається [*User Interface*](<Layers#interface-api-or-ui>) \(*UI*\) або *Presentation Layer* \[[DDD](<Books referenced#ddd>)\]\. Хоча *UI* переважно перекладає дії користувача в команди до нижчої системи й представляє результати, які система повертає, та іншу інформацію, нібито важливу для користувача, він також може містити [*інтеграційну логіку*](<Layers#application-use-cases-or-integration>) \(сценарії використання\), яка може бути тісно зв'язана з візуальною поведінкою\. *UI* буває кількох різновидів:

- *Command Line Interface* \(*CLI*\) — текстовий і послідовний: виконує одну команду за раз\. Це найпростіший тип *UI*\.
- *Graphical User Interface* \(*GUI*\) побудований навколо графічного представлення інформації й елементів керування\. Він може покладатися на віконну систему нижчої ОС, сторонній фреймворк або будувати щось унікальне, що трапляється в іграх\.
- *Frontend* — [*Ambassador*](#on-the-client-side-ambassador), який працює в браузері клієнта від імені системи\.
- [*Human\-Machine Interface*](https://en.wikipedia.org/wiki/User_interface#Terminology) \(*HMI*\) або *Man\-Machine Interface* \(*MMI*\) зазвичай використовується для взаємодії людини з вбудованою системою\. Іноді цей термін може включати і апаратне забезпечення введення / виведення \(наприклад мишу і дисплей або сенсорний екран\), і програмне забезпечення, що ним керує\.
- [*Operator Interface*](https://en.wikipedia.org/wiki/User_interface#Terminology) — *HMI*, який надає користувачеві доступ до системи з кількох вбудованих пристроїв\.


[*Separated Presentation*](https://martinfowler.com/eaaDev/SeparatedPresentation.html) — фактично інша назва *User Interface*, але цей патерн фокусується на замінності будь-якої реалізації *UI*: тією самою системою можна керувати через *CLI*, *GUI* або *Frontend*, не помічаючи різниці\. Багато варіантів *Separated Presentation* відомі як сімейства патернів [*MVP*](<Hexagonal Architecture#model-view-presenter-mvp-model-view-adapter-mva-model-view-viewmodel-mvvm-model-1-mvc1-document-view>) і [*MVC*](<Hexagonal Architecture#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine>), які розглядаються в [*Hexagonal Architecture*](<Hexagonal Architecture>)\.

## [Еволюції](<Evolutions of a Proxy>)

Зазвичай мало сенсу позбуватися *Proxy*, щойно його інтегровано в систему\. Єдиний реальний недолік використання *Proxy* — незначне збільшення затримки для користувацьких запитів, яке можна пом'якшити створенням [обхідних каналів](#half-proxy) між клієнтами й сервісом, що потребує малої затримки\. Інший недолік патерну, те що *Proxy* є єдиною точкою відмови, компенсується розгортанням кількох екземплярів *Proxy*\.

Оскільки *Proxies* зазвичай є сторонніми продуктами, [ми мало що можемо в них змінити](<Evolutions of a Proxy>):

- Можна додати інший тип *Proxy* поверх наявного\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Proxy%20add%20Proxy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Proxy%20add%20Proxy.png" alt="Proxy додано поверх наявного proxy." loading="lazy" width=100%/>
</a>
</div>

- Можна використати стек *Proxies* на клієнта, утворюючи *Backends for Frontends*\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Proxy%20to%20Backends%20for%20Frontends.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Proxy%20to%20Backends%20for%20Frontends.png" alt="Proxy поділено на Backends for Frontends." loading="lazy" width=100%/>
</a>
</div>

## Підсумок

*Proxy* представляє вашу систему її клієнтам і бере на себе деякі аспекти комунікації\. Часто можна побачити кілька *Proxies*, розгорнутих послідовно, бо їх зазвичай можна складати в стек\.

| \<\< [Shared Repository](<Shared Repository>) | ^ [Extension metapatterns](<Extension metapatterns>) ^ | [Orchestrator](<Orchestrator>) \>\> |
| --- | --- | --- |
