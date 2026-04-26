<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Sandwich.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Sandwich.png" alt="Діаграма Sandwich Architecture у координатах абстрактності, піддоменів і шардингу." loading="lazy" width=100%/>
</a>
</div>

*Ідіть шляхом найменшого опору\.* Діліть там, де зв'язність слабка\.

<ins>Структура:</ins> Шар доменних сервісів між спільними інтеграційним і дата-шарами\.

<ins>Тип:</ins> Топологія системи, реалізація\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Підтримує середні й великі кодові бази | Агресивна оптимізація неможлива |
| Кілька спеціалізованих команд розробки | Низька відмовостійкість |
| Є багато шляхів еволюції системи |  |

<ins>Посилання:</ins> Немає відомих мені\.

*Sandwich* — це \(під\)система посередині між [*Layers*](<Layers>) і [*Services*](<Services>)\. Вона виникає, коли *шаруватий* компонент переростає свою архітектуру, а його середній \([*доменний*](<Layers#domain-business-rules-or-model>)\) шар, який зазвичай є найбільшим і найменш згуртованим, ділиться на піддомени, тоді як [*прикладний*](<Layers#application-use-cases-or-integration>) і [*шар даних*](<Layers#data-persistence>) залишаються цілими\. Інше, менш поширене походження — \(під\)система [*\(Micro\)Services*](<Services#part-of-a-subdomain-microservices>), яка стає настільки сильно зв'язаною, що її потрібно частково об'єднати\.

*Sandwich*, названий за формою своєї діаграми, містить такі компоненти:

- Спільний [*інтеграційний шар*](<Layers#application-use-cases-or-integration>), який приймає клієнтські запити й диспетчеризує їх до нижчих *доменних сервісів*\. Хоча цей шар може або реалізовувати сценарії використання як [*Orchestrator*](<Orchestrator>), або пересилати кожну клієнтську дію до відповідного сервісу як [*Proxy*](<Proxy>), або робити і те, й інше як [*API Gateway*](<Orchestrator#api-gateway>), він залишається компонентом, що зв'язує всю систему докупи\.
- [*Доменні*](<Layers#domain-business-rules-or-model>) [*сервіси*](<Services#distributed-services-service-based-architecture-space-based-architecture-microservices>) \(якщо розподілені\) або [*модулі*](<Services#synchronous-modules-modular-monolith-modulith>) \(інакше\), які реалізують основну масу бізнес-логіки системи й тому містять більшість її коду\.
- Спільний [*шар даних*](<Layers#data-persistence>), з яким працюють сервіси верхнього шару\. Це може бути база даних \(забезпечує збереження\) або стан застосунку в пам'яті\.


*Sandwiches* часто виникають природно, але їх не розпізнають як окрему архітектуру\. Фактично мені довелося вигадати назву для цієї топології системи\.

<a id="performance"></a>

### Продуктивність

Оскільки сервіси [*доменного* рівня](<Layers#domain-business-rules-or-model>) рідко взаємодіють між собою, продуктивність *Sandwich* подібна до [*Layers*](<Layers>) з тим самим типом розгортання \(компоненти *Sandwich* можуть бути розміщені разом або ні\)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Sandwich.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Sandwich.png" alt="Потік керування й даних ідентичний у Sandwich і Layers." loading="lazy" width=100%/>
</a>
</div>

<a id="dependencies"></a>

### Залежності

[*Інтеграційний* шар](<Layers#application-use-cases-or-integration>) *Sandwich* залежить від кожного сервісу всередині *Sandwich*\. Самі сервіси залежать від [*шару даних*](<Layers#data-persistence>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Sandwich.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Sandwich.png" alt="Інтеграційний шар залежить від кожного сервісу. Кожен сервіс залежить від шару даних." loading="lazy" width=87%/>
</a>
</div>

Наявність двох спільних шарів дає три варіанти виклику [*доменних*](<Layers#domain-business-rules-or-model>) компонентів:

- Найпоширеніший підхід — [*оркестрація*](<Orchestration>) інтеграційним шаром\.
- [Орієнтовані на дані](<Programming and architectural paradigms#procedural-data-centric-paradigm--shared-data>) домени можуть покладатися на [*сповіщення про зміну даних*](<Shared data#full-featured>)\.
- [*Хореографія*](<Choreography>) через publish/subscribe трапляється рідко, бо поступається двом іншим варіантам:
  - Вона не допомагає розв'язати піддоменні сервіси, які все одно залишаються зв'язаними спільними шарами\.
  - *Publish/subscribe* потребує додаткових бібліотек і налаштування, тоді як сховище даних, яке часто підтримує сповіщення, уже є на місці\.
  - Крім того, *оркестрація* дає значно кращий контроль над логікою сценаріїв використання й обробкою помилок, ніж *хореографія*\.


<a id="applicability"></a>

### Застосовність

*Sandwich* <ins>пасує</ins>:

- *Проєктам середнього розміру зі складною доменною логікою\.* Поділ *доменного* шару тримає складність коду під контролем і підтримує розробку кількома командами з малим збільшенням операційного навантаження\.
- *Швидкій розробці звичайних систем\.* Якщо ви не стикаєтеся зі складними силами, тримайте архітектуру [простою й тупою](https://en.wikipedia.org/wiki/KISS_principle), але все ж гнучкою — саме таким є прагматичний *Sandwich*\. За потреби ви зможете еволюціонувати його в майбутньому\.
- *Доменам, орієнтованим на дані\.* Ця архітектура дозволяє всім сервісам працювати з тим самим набором даних, де кожен читає й записує частини, залучені в його бізнес-логіку\.


*Sandwich* <ins>не допомагає</ins>:

- *Проєктам із великою кількістю сценаріїв використання\.* Оскільки [*інтеграційний* шар](<Layers#application-use-cases-or-integration>) залишається монолітним, він усе ще може вийти з-під контролю, вимагаючи перетворення системи на [*Layered Services*](<Layered Services#orchestrated-three-layered-services>)\.
- *Величезним системам\.* І [*інтеграційний*](<Layers#application-use-cases-or-integration>), і [*шар даних*](<Layers#data-persistence>) у такому випадку громіздкі\.
- *Вимогливим силам\.* Архітектура *Sandwich* — майстер на всі руки, але не майстер ні в чому\. Загалом це середній бекенд: ні дуже еластичний, ні дуже гнучкий, ні з малою затримкою\.


<a id="relations"></a>

### Зв'язки

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Sandwich.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Sandwich.png" alt="Переходи між Layers, Sandwich, Service-Based Architecture і Layered Services." loading="lazy" width=100%/>
</a>
</div>

*Sandwich*:

- Є системою в переході між [*Layers*](<Layers>) і [*Services*](<Services>)\.
- Є [*Layers*](<Layers>) із середнім шаром, поділеним на сервіси, або [*Services*](<Services>), затиснутими між шарами\.
- Може реалізовувати [*Monolith*](<Monolith>) або *сервіс*\.
- Часто надає внутрішній устрій [*Cell*](<Hexagonal Architecture#cell-cluster-domain>)\.
- Містить [*Shared Repository*](<Shared Repository>) і [*Orchestrator*](<Orchestrator>) та/або [*Proxy*](<Proxy>)\.


> [*Cell*](<Hexagonal Architecture#cell-cluster-domain>) інкапсулює кілька сервісів, щоб їх можна було розглядати як єдину сутність із метою зменшити кількість компонентів верхнього рівня системи\. Зазвичай взаємозалежні сервіси, які тісно спілкуються, кластеризують в одну *Cell*, що схиляє внутрішній устрій *Cell* до подальшого об'єднання для зменшення комунікаційних накладних витрат і кількості шаблонного коду\. Такий сценарій часто завершується *Sandwich*, замкненим усередині *Cell*\.

## Приклади

Хоча більшість реальних *Sandwiches* лишаються поза увагою як нестандартні архітектури, є два добре задокументовані й вузько спеціалізовані випадки цієї топології в [орієнтованих на дані](<Programming and architectural paradigms#procedural-data-centric-paradigm--shared-data>) доменах і кілька менш суворих загальних випадків:

- [*Blackboard System*](#blackboard-system) описує, як спеціалізовані алгоритми співпрацюють, намагаючись розв'язати недетерміновану проблему\.
- [*Space\-Based Architecture*](#space-based-architecture) запускає кілька екземплярів сервісів, розміщених разом із розподіленою базою даних у пам'яті\.
- [*Service\-Based Architecture*](#service-based-architecture) складається з великих сервісів, які часто спільно використовують базу даних\.
- [*Nanoservices*](#nanoservices) — система функцій, розгорнутих у хмарі\.
- [*Command Query Responsibility Segregation*](#command-query-responsibility-segregation-cqrs) використовує різні моделі для сценаріїв читання\-запису і лише читання\.
- [*Replicated Load\-Balanced Services*](#inexact-replicated-load-balanced-services-lambdas) — ідентичні екземпляри безстанового сервісу, які звертаються до спільної бази даних\.


<a id="blackboard-system"></a>

### [Blackboard](<Shared Repository#blackboard>) System

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Blackboard.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Blackboard.png" alt="Blackboard System містить керування, яке оркеструє джерела знань, що звертаються до blackboard зі спільними даними." loading="lazy" width=100%/>
</a>
</div>

Деякі домени [складні й погано структуровані](http://i.stanford.edu/pub/cstr/reports/cs/tr/86/1123/CS-TR-86-1123.pdf): є лише розмите розуміння того, як вхідні дані пов'язані з вихідними, тому ви не можете написати один алгоритм для розв'язання задачі\. Якщо вам пощастило мати величезний розмічений набір даних, можна спробувати навчити нейронну мережу\. Якщо прикладів небагато, у вас проблеми\.

[*Blackboard Systems*](https://en.wikipedia.org/wiki/Blackboard_system) \[[POSA1](<Books referenced#posa1>), [POSA4](<Books referenced#posa4>)\] були винайдені пів століття тому для недетермінованих проблем: розпізнавання мовлення або зображень, рентгеноструктурного аналізу білків чи навіть відстеження ворожих підводних човнів або літаків\-невидимок\. У таких випадках вхідні дані шумні й рідкісні, а вихідні можуть варіюватися безмежно, тому потрібно проходити шлях спроб і помилок, пропонуючи, уточнюючи й порівнюючи багато можливих розв'язань, щоб дійти до чогось правдоподібного\.

Система складається з:

- [*Blackboard*](<Shared Repository#blackboard>) — [*спільне сховище даних*](<Shared Repository>), що містить усі поточні знання про проблему, а саме вхідні дані й гіпотези\. Він поділений на рівні абстракції, що простягаються від початкових вхідних даних через кілька проміжних представлень до вихідної структури даних\. Кожен рівень зазвичай містить кілька спроб розв'язання\.
- *Джерела знань* — незалежні спеціалізовані компоненти, які обробляють дані з нижчого рівня, щоб створити гіпотезу вищого рівня\. Наприклад, у розпізнаванні голосу джерело знань може прочитати звукову хвилю й записати літеру, яку ця хвиля кодує\. Інше джерело знань може читати літери й виводити англійські слова, ще інше — шукати французькі слова\. А фінальне збирає слова в речення\.
- [*Керування*](<Orchestrator>) — [*планувальник*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>), який призначає процесорний час для джерел знань\. Він балансує якість і швидкість спроб розв'язання на основі поточного прогресу й залишкового часу\.


Ця архітектура найкраще використовує кожен шар системи:

- *Керування* потрібне, щоб обрізати експоненційне зростання можливих розв'язань, бо системних ресурсів недостатньо, щоб перевірити всі\.
- Незалежні *джерела знань* легко додавати або прибирати, дозволяючи розробникам пробувати різні алгоритми без змін в інших компонентах\.
- *Blackboard* забезпечує співпрацю джерел знань, кожне з яких обмежене малою частиною загального розв'язання\.


<a id="space-based-architecture"></a>

### [Space\-Based Architecture](<Mesh#space-based-architecture>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Multifunctional%20-%20Space-Based%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Multifunctional%20-%20Space-Based%20Architecture.png" alt="Space-Based Architecture складається з таких шарів: messaging grid, processing grid, масштабовані processing units, data grid, менеджер розгортання і постійна база даних." loading="lazy" width=100%/>
</a>
</div>

*Space\-Based Architecture* \[[SAP](<Books referenced#sap>), [FSA](<Books referenced#fsa>)\] — надзвичайно еластична альтернатива [*Microservices*](<Services#microservices>), яка працює для [орієнтованих на дані](<Programming and architectural paradigms#procedural-data-centric-paradigm--shared-data>) доменів\. Кожна *processing unit* — сервіс [доменного рівня](<Layers#domain-business-rules-or-model>) — розміщена разом із реплікою всіх даних системи в пам'яті, що робить і доступ до даних, і створення нових екземплярів *processing units* блискавично швидкими\. Як типово для *Sandwiches*, *processing units* можуть бути [*оркестровані*](<Orchestration>) [*processing grid*](<Orchestrator>) або можуть [*підписуватися на зміни*](<Shared data#full-featured>) у спільному [*data grid*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>); ця архітектура достатньо гнучка, щоб дозволити вибір [парадигми комунікації](<Arranging communication>) окремо для кожного запиту\.

Окрім *processing units*, що містять головну бізнес-логіку, *Space\-Based Architecture* включає:

- *Messaging grid*, який є [*Proxy*](<Proxy>) \(комбінацією [*Gateway*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), [*Dispatcher*](<Proxy#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway>) і [*Load Balancer*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>)\), що приймає, попередньо обробляє й зберігає клієнтські запити\. Прості запити пересилаються до найменш завантаженої *processing unit* \(сервісу з [доменною логікою](<Layers#domain-business-rules-or-model>)\), а все складне йде до *processing grid*\.
- *Processing grid* — опційний [*Orchestrator*](<Orchestrator>), який керує багатокроковими робочими процесами для складних запитів із розгалуженнями й обробкою помилок\.
- [*Data grid*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>) — розподілена база даних у пам'яті\. Вона побудована з кешувальних вузлів [*Mesh*](<Mesh>), розміщених разом з екземплярами *processing units*, що робить доступ до бази надзвичайно швидким\. Однак за швидкість і масштабованість доводиться платити стабільністю: будь-які дані в пам'яті схильні зникати\. Тому *data grid* резервує всі зміни в повільнішу *постійну базу даних*\.
- *Deployment manager* — [*Middleware*](<Middleware>), який створює й знищує екземпляри *processing units* \(попарно з вузлами *data grid*\), так само як [*Service Mesh*](<Middleware#service-mesh>) робить для [*Microservices*](<Services#microservices>) \(попарно з [*Sidecars*](<Proxy#on-the-system-side-sidecar>)\)\. Однак, на відміну від *Service Mesh*, він не надає інфраструктуру повідомлень, бо *processing units* спілкуються через спільні дані в *data grid*, а не надсилають повідомлення\.


Оскільки *Space\-Based Architecture* запускає кожен компонент у [*Mesh*](<Mesh>), вона уникає недоліків *Sandwich*, пов'язаних із відмовостійкістю і продуктивністю бази даних, обмінюючи їх на можливість конфліктів запису, коли кілька клієнтів одночасно змінюють один і той самий фрагмент даних\.

<a id="service-based-architecture"></a>

### [Service\-Based Architecture](<Services#service-based-architecture-sba-macroservices>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Service-Based%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Service-Based%20Architecture.png" alt="Sandwich-подібна топологія з користувацьким інтерфейсом, шаром доменних сервісів і спільною базою даних." loading="lazy" width=95%/>
</a>
</div>

*Service\-Based Architecture* \[[FSA](<Books referenced#fsa>) [але не](<Ambiguous patterns#service-based-architecture>) [DEDS](<Books referenced#deds>)\] — найпрагматичніша й найменш чітко визначена з топологій на основі *Services* \(звідси й назва\)\. У базовій *Service\-Based Architecture* [*сервіси піддоменів*](<Services#whole-subdomain-sub-domain-services-macroservices>) інтегруються шаром [*User Interface*](<Proxy#user-interface-presentation-layer-separated-presentation-command-line-interface-cli-graphical-user-interface-gui-frontend-human-machine-interface-hmi-man-machine-interface-mmi-operator-interface>), зазвичай *Frontend*, і є одна [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>)\. Однак, оскільки для *Service\-Based Architecture* немає правил, для зручності програмістів можуть використовуватися кілька баз даних або дрібніші *GUI*, розкладаючи архітектуру *Sandwich* заради менш зв'язаних [*Layered Service*s](<Layered Services>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Service-Based%20to%20Layered%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Service-Based%20to%20Layered%20Services.png" alt="Sandwich-подібна топологія зі спільним користувацьким інтерфейсом і базою даних поступово перетворюється на шарові сервіси." loading="lazy" width=100%/>
</a>
</div>

<a id="nanoservices"></a>

### [Nanoservices](<Services#inexact-nanoservices-api-layer>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Nanoservices.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Nanoservices.png" alt="Nanoservices утворюють Sandwich-подібну архітектуру. Верхній шар є API Gateway для оркестрованої системи або шлюзом для конвеєрних Nanoservices. Нижній шар є спільним сховищем даних." loading="lazy" width=100%/>
</a>
</div>

*Nanoservices* — слабко визначена архітектура, побудована з *функцій* \([FaaS](https://en.wikipedia.org/wiki/Function_as_a_service)\), окремо розгорнутих у хмарі\. Вона дуже еластична й покладається на хмарного провайдера в операційній підтримці, заощаджуючи витрати малого бізнесу\.

Оскільки один *nanoservice* замалий, щоб реалізувати сценарій використання, має існувати [*інтеграційний шар*](<Layers#application-use-cases-or-integration>), який приймає клієнтські або користувацькі запити, запускає кілька *nanoservices* для їх виконання й повертає відповідь\. Інтеграційний шар може бути [*Frontend*](<Proxy#user-interface-presentation-layer-separated-presentation-command-line-interface-cli-graphical-user-interface-gui-frontend-human-machine-interface-hmi-man-machine-interface-mmi-operator-interface>), [*API Gateway*](<Orchestrator#api-gateway>) або [*Event Mediator*](<Orchestrator#event-mediator>) для [*оркестрованих Nanoservices*](<Services#inexact-nanoservices-api-layer>) чи звичайним [*Gateway*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), який ініціює [*конвеєрний*](<Pipeline>) сценарій і отримує його відповідь від [*хореографованої* системи](<Pipeline#function-as-a-service-faas-nanoservices-pipelined>)\.

Оскільки кожен *nanoservice* не має стану, щоб система мала стан, має бути *сховище даних*\. І оскільки кожен *nanoservice* може робити одну річ \(читати, писати або шукати\), *сховище даних* має бути [*спільним*](<Shared Repository>), щоб бути хоч якось корисним\.

Цей приклад показує, як дрібнозерниста декомпозиція бізнес-логіки неминуче приводить до архітектури *Sandwich*\.

<a id="command-query-responsibility-segregation-cqrs"></a>

### [Command Query Responsibility Segregation](<Layered Services#command-query-responsibility-segregation-cqrs>) \(CQRS\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/CQRS.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/CQRS.png" alt="Велика модель читання і менша модель запису між користувацьким інтерфейсом і базою даних." loading="lazy" width=84%/>
</a>
</div>

[*Command Query Responsibility Segregation*](https://martinfowler.com/bliki/CQRS.html) \(*CQRS*\) — принцип, який вимагає відокремлення компонентів, що обробляють *команди* \(запити, які змінюють дані системи\), від *запитів* \(запитів, які аналізують дані\)\. Поділ неминуче відбувається на [*доменному*](<Layers#domain-business-rules-or-model>) \(*модельному*\) рівні, утворюючи окремі [*Write Model*](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs) \([*Command Model*](https://martinfowler.com/bliki/CQRS.html)\) і [*Read Model*](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs) \([*Query Model*](https://martinfowler.com/bliki/CQRS.html), [*Thin Read Layer*](https://cqrs.wordpress.com/wp-content/uploads/2010/11/cqrs_documents.pdf)\)\.

У найпростішому випадку [*шар даних*](<Layers#data-persistence>) лишається монолітним, як показано на діаграмі вище\. Це допомагає розв'язати об'єктно\-орієнтований код із великою кількістю логіки, який підтримує узгодженість даних і бізнес-обмеження під час редагування, від коду пошуку й агрегації, якому потрібен прямий доступ до бази даних для виконання складних SQL-запитів\. Якщо цього недостатньо, можна обміняти складність на продуктивність, використавши спеціалізовані бази даних: [*OLTP*](https://en.wikipedia.org/wiki/Online_transaction_processing) для *Write Model* і [*OLAP*](https://en.wikipedia.org/wiki/Online_analytical_processing) для *Read Model*, як [описано в *Layered Services*](<Layered Services#command-query-responsibility-segregation-cqrs>):

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/CQRS%20to%20Layered%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/CQRS%20to%20Layered%20Services.png" alt="Єдина база даних Sandwich-подібного CQRS зі спільною базою даних ділиться на бази OLTP і OLAP, утворюючи Layered Services." loading="lazy" width=100%/>
</a>
</div>

<a id="inexact-replicated-load-balanced-services-lambdas"></a>

### \(inexact\) [Replicated Load\-Balanced Services](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>), Lambdas

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Shards%20-%20Pool.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Shards%20-%20Pool.png" alt="Балансувальник навантаження з'єднує нового клієнта з вільним екземпляром безстанового бекенду, який звертається до бази даних, спільної для всіх екземплярів бекенду." loading="lazy" width=100%/>
</a>
</div>

Реплікація [*доменного*](<Layers#domain-business-rules-or-model>) [*рівня*](<Layers#distributed-tiers>) системи вздовж осі [*шардингу*](<Metapatterns#the-system-of-coordinates>) також приводить до *Sandwich*-подібної топології, хоча зі зміненими властивостями: якщо поділ початкового *Sandwich* вздовж осі [*піддоменів*](<Metapatterns#the-system-of-coordinates>) дозволяє розробку кількома командами й легку інтеграцію нової функціональності, то реплікація вздовж осі *шардингу* лише спрощує додавання або видалення екземплярів середнього рівня у міру зміни навантаження системи\.

*Replicated Load\-Balanced Services* \[[DDS](<Books referenced#dds>)\] — загальна назва для запуску кількох екземплярів безстанового сервісу, які [*спільно використовують базу даних*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) і працюють під [*Load Balancer*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>)\. [*Lambdas*](https://jesseduffield.com/Notes-On-Lambda/) — синонім схожої конфігурації від провайдерів хмарних обчислень \(див\. [*Nanoservices*](#nanoservices)\)\.

## Еволюції

Компоненти *Sandwich* надають багато способів змінювати систему; унікальні еволюції докладно описано в [Додатку E](<Evolutions of a Sandwich>):

### [Основні еволюції](<Evolutions of a Sandwich>)

[Деякі еволюції](<Evolutions of a Sandwich>) стосуються [доменної логіки](<Layers#domain-business-rules-or-model>) системи або її топології:

- *Доменні сервіси* достатньо незалежні, щоб їх можна було легко додавати або прибирати\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Sandwich%20add%20remove%20Service.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Sandwich%20add%20remove%20Service.png" alt="Один із сервісів доменного рівня прибрано, а інший додано." loading="lazy" width=100%/>
</a>
</div>

- У більшості випадків вони спільно використовують технології, що дозволяє ділити або об'єднувати сервіси\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Sandwich%20split%20merge%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Sandwich%20split%20merge%20Services.png" alt="Один сервіс доменного рівня поділено навпіл, тоді як два інші сервіси об'єднано." loading="lazy" width=100%/>
</a>
</div>

- Якщо виявиться, що сервіси сильно зв'язані, їх можна об'єднати в монолітний шар, який, імовірно, пізніше буде поділено кращим способом\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Sandwich%20to%20Layers.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Sandwich%20to%20Layers.png" alt="Увесь шар domain об'єднано, що дає Layers." loading="lazy" width=100%/>
</a>
</div>

- Альтернативно, піддомени можна додатково розв'язати\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Sandwich%20to%20Layered%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Sandwich%20to%20Layered%20Services.png" alt="Шари integration і data поділено на піддомени, утворюючи Three-Layered Services." loading="lazy" width=100%/>
</a>
</div>

### [Еволюції шару даних](<Evolutions of a Shared Repository>)

Якщо [*шар даних*](<Layers#data-persistence>) стає вузьким місцем продуктивності, його можна [поділити як *Shared Repository*](<Shared Repository#evolutions>):

- [*Шардувати*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) базу даних, якщо її записи взаємно незалежні, або [*реплікувати*](<Shards#persistent-copy-replica>) її, якщо систему перевантажує трафік читання\.
- Застосуйте [*Space\-Based Architecture*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>), якщо еластичність важливіша за узгодженість\.
- Поділіть дані на бази даних, приватні для доменних сервісів, перетворюючи систему на [*Orchestrated*](<Orchestrator>) [*Services*](<Services>)\.
- Розгорніть спеціалізовані бази даних \([*Polyglot Persistence*](<Polyglot Persistence>)\)\.


### [Еволюції прикладного шару](<Evolutions of an Orchestrator>)

Якщо [*інтеграційний* шар](<Layers#application-use-cases-or-integration>) містить сценарії використання й стає громіздким, його слід поділити, дотримуючись [еволюцій *Orchestrator*](<Orchestrator#evolutions>):

- На [*Services*](<Services>), якщо сценарії використання групуються навколо піддоменів\.
- На [*Backends for Frontends*](<Backends for Frontends (BFF)>), якщо система обслуговує кілька типів клієнтів\.
- На [*Layers*](<Orchestrator#layered>), якщо одні сценарії використання прості, а інші складні\.
- На [*Hierarchy*](<Orchestrator#a-service-per-subdomain-hierarchy>), якщо сценарії використання містять і загальну, і спеціалізовану логіку\.


## Підсумок

*Sandwich* — прагматична архітектура посередині між [*Layers*](<Layers>) і [*Services*](<Services>)\. Вона поєднує простоту й гнучкість, уникаючи зайвих зусиль сьогодні й залишаючи багато шляхів еволюції на майбутнє\.

| \<\< [Orchestrator](<Orchestrator>) | ^ [Extension metapatterns](<Extension metapatterns>) ^ | [Fragmented metapatterns](<Fragmented metapatterns>) \>\> |
| --- | --- | --- |
