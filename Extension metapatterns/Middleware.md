<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Middleware.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Middleware.png" alt="Діаграма Services із middleware у координатах абстрактність-піддомен-шардинг." loading="lazy" width=100%/>
</a>
</div>

*Межа між безладом і порядком проходить через логістику\.* Використовуйте спільний транспорт\.

<ins>Відомий як:</ins> \(Distributed\) Middleware\.

<ins>Структура:</ins> Низькорівневий шар, який забезпечує connectivity\.

<ins>Тип:</ins> Компонент розширення\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Відокремлює concerns connectivity від сервісів, які її використовують | Може стати єдиною точкою відмови |
| Прозоре масштабування компонентів | Може збільшити затримку |
| Доступний готовим продуктом | Generic *Middleware* може не пасувати специфічним потребам комунікації |

<ins>Посилання:</ins> \[[EIP](<Books referenced#eip>)\] містить багато матеріалу про реалізацію messaging *Middleware*\. \[[POSA4](<Books referenced#posa4>)\] має розділ про *Middleware*\. Однак ці книги старі\. \[[DEDS](<Books referenced#deds>)\] присвячена Kafka, але заходить надто далеко, рекламуючи її як [*Shared Event Store*](#persistent-event-log-shared-event-store)\. Також є [стаття у Wikipedia](https://en.wikipedia.org/wiki/Middleware_(distributed_applications))\.

Винесення транспорту в окремий шар звільняє компоненти, що реалізують бізнес-логіку, від потреби знати адреси й статуси екземплярів одне одного\. Сторонній *Middleware* промислового рівня, імовірно, буде стабільнішим і забезпечить краще відновлення після помилок, ніж будь-що, що середня компанія може дозволити собі реалізувати самостійно\.

*Middleware* може функціонувати як:

- *Message Broker* \[[POSA1](<Books referenced#posa1>), [POSA4](<Books referenced#posa4>), [EIP](<Books referenced#eip>), [MP](<Books referenced#mp>)\], який надає уніфікований засіб комунікації й реалізує деякі наскрізні функції, як збереження стану або логування повідомлень\.
- *Deployment Manager* \[[SAP](<Books referenced#sap>), [FSA](<Books referenced#fsa>)\], який збирає телеметрію й керує екземплярами сервісів для відновлення після помилок і динамічного масштабування\.


Оскільки *Middleware* повсюдний і не впливає на бізнес-логіку, його зазвичай опускають зі структурних діаграм\.

<a id="performance"></a>

### Продуктивність

*Middleware* може негативно впливати на продуктивність порівняно з прямою комунікацією між сервісами\. Старі реалізації \(star topology\) покладалися на *Broker* \[[POSA1](<Books referenced#posa1>), [POSA4](<Books referenced#posa4>), [EIP](<Books referenced#eip>)\], який додавав зайвий мережевий перехід для кожного повідомлення й обмежував масштабованість\. Новіші варіанти на основі [*Mesh*](<Mesh>) уникають цих недоліків, але дуже складні й можуть мати проблеми з узгодженістю \(згідно з [CAP theorem](https://en.wikipedia.org/wiki/CAP_theorem)\)\.

Тонший недолік у тому, що транспорти, які підтримує або рекомендує *Middleware*, можуть бути неоптимальними для деяких взаємодій у вашій системі, змушуючи програмістів обходити обмеження або будувати високорівневі протоколи поверх *Middleware*\. Обидва випадки можна пом'якшити, додавши можливість прямої комунікації між сервісами в обхід *Middleware* або використавши кілька спеціалізованих типів *Middleware*\. Однак це додає складності системі — саме тій проблемі, з якою *Middleware* обіцяв допомогти\.

<a id="dependencies"></a>

### Залежності

Кожен сервіс залежить і від *Middleware*, і від API кожного сервісу, з яким спілкується\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Middleware.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Middleware.png" alt="Кожен сервіс залежить від middleware і від кожного сервісу, який використовує." loading="lazy" width=100%/>
</a>
</div>

Можна вирішити використати [*Anticorruption Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) поверх вашого *Middleware* про всяк випадок, якщо в майбутньому доведеться змінити його постачальника\.

<a id="applicability"></a>

### Застосовність

*Middleware* <ins>допомагає</ins>:

- *Багатокомпонентним системам\.* Коли сервіс має кілька розгорнутих екземплярів, до яких потрібно звертатися, його клієнти мають знати адреси \(або мати канали до\) цих екземплярів і використовувати алгоритм вибору екземпляра\. Зі зростанням кількості сервісів зростає й обсяг інформації про інших, який кожен із них має відстежувати\. Гірше того, сервіси іноді падають або redeploy-яться, вимагаючи складних алгоритмів, що ставлять повідомлення в чергу, щоб доставити їх у правильному порядку, коли сервіс повернеться до життя\. Цілком логічно використати окремий компонент, який подбає про все це\.
- *Динамічному масштабуванню\.* Добре мати один компонент, який керує маршрутами для міжсервісного обміну повідомленнями з урахуванням щойно розгорнутих \(або знищених\) екземплярів сервісів\.
- [*Blue-green deployment*](https://martinfowler.com/bliki/BlueGreenDeployment.html)*,* [*canary release*](https://martinfowler.com/bliki/CanaryRelease.html)* або* [*dark launching*](https://martinfowler.com/bliki/DarkLaunching.html) *\(traffic mirroring\)*\. Коли комунікація централізована, легше повністю або частково перейти на нову версію сервісу\.
- *Стабільності системи\.* Більшість реалізацій *Middleware* гарантує доставку повідомлень за нестабільних мереж і компонентів, що відмовляють\. Багато з них persist-ять повідомлення, щоб відновлюватися після збоїв самого *Middleware*\.


*Middleware* <ins>шкодить</ins>:

- *Критичним real-time paths\.* Додатковий шар обробки повідомлень поганий для затримки\. Такі повідомлення можуть потребувати обходу *Middleware*\.


<a id="relations"></a>

### Зв'язки

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Middleware.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Middleware.png" alt="Middleware для Services, Shards і Service-Oriented Architecture." loading="lazy" width=100%/>
</a>
</div>

*Middleware*:

- Розширює [*Services*](<Services>), [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>) або, рідко, [*Shards*](<Shards>) чи [*Layers*](<Layers>)\.
- Може утворити [*Bus of Buses*](<Hierarchy#bottom-up-hierarchy-bus-of-buses-network-of-networks>) \([*Hierarchy*](<Hierarchy>)\) або бути об'єднаним з іншими *extension metapatterns*\.
- Тісно пов'язаний із [*Shared Repository*](<Shared Repository>)\. Persistent *Middleware* використовує *Shared Repository*\.
- Зазвичай реалізується через [*Mesh*](<Mesh>) або [*Microkernel*](<Microkernel>) \(який часто базується на *Mesh*\)\.


## Варіанти за функціональністю

У *Middleware* є кілька вимірів свободи, деякі з них можуть бути конфігурованими:

<a id="by-addressing-channels-actors-pubsub-gossip"></a>

### За адресацією \(channels, [actors](<Mesh#actors>), pub/sub, gossip\)

Системи відрізняються тим, як їхні компоненти адресують одне одного:

- *Channels* \(один до одного\) — компоненти, яким потрібно спілкуватися, встановлюють між собою канал повідомлень\. Після створення канал приймає повідомлення або потік даних на вхідному кінці і прозоро доставляє їх до вихідного кінця\. Приклади: сокети, Unix pipes і приватні чати\.
- *Actors* \(багато до одного\) — кожен компонент має публічну поштову скриньку\. Будь-який інший компонент, що знає його адресу або ім'я, може покласти в неї повідомлення\. Приклади: e-mail\.
- *Publish/subscribe* \(один до багатьох\) — компонент може публікувати події в темах\. Інші компоненти підписуються на ці теми, і один або всі підписники отримують копії опублікованої події\. Приклади: IP multicast і підписки на e-mail-сповіщення\.
- [*Gossip*](https://highscalability.com/gossip-protocol-explained/) \(багато до багатьох\) — екземпляр компонента періодично синхронізує свою версію стану системи з випадковими іншими екземплярами, які далі поширюють оновлення\. З часом дедалі більше учасників дізнаються про зміни в системі, що веде до остаточної узгодженості [*replicas*](<Shards#persistent-copy-replica>) стану системи\.


<a id="by-flow-notifications-requestconfirm-rpc"></a>

### За потоком \(сповіщеннями, request/confirm, RPC\)

Потік керування може використовувати один або кілька таких підходів:

- *Notifications* — компонент надсилає повідомлення про подію, що сталася, і насправді не переймається подальшими наслідками та не чекає відповіді\.
- *Request/confirm* — компонент надсилає повідомлення з проханням до іншого компонента щось зробити й повернути результат\. Тим часом відправник може виконувати інші задачі\. Запит зазвичай містить унікальний id, який буде додано до підтвердження, щоб *Middleware* знав, до якого з поточних запитів належить підтвердження\.
- *Remote procedure call* \(RPC\) зазвичай будується поверх протоколу request/confirm\. Різниця в тому, що відправник блокується на *Middleware*, чекаючи підтвердження, тому для прикладного коду весь процес надсилання запиту й очікування підтвердження виглядає як один виклик методу\.


<a id="by-delivery-guarantee"></a>

### За гарантією доставки

Якщо транспорт \(мережа\) або адресат відмовляє, повідомлення може не бути оброблене або може бути оброблене двічі через повторні спроби\. *Middleware* може [обіцяти доставляти повідомлення](https://blog.bytebytego.com/p/at-most-once-at-least-once-exactly):

- *Exactly once*\. Це найповільніший випадок, [реалізований через розподілені транзакції](https://docs.confluent.io/kafka/design/delivery-semantics.html)\. Якщо мережа, *Middleware* або обробник повідомлення відмовляє, немає побічного ефекту, і весь процес доставки й виконання повідомлення повторюється\. Контракт *exactly once* використовується у фінансових системах, де гроші не мають зникати або дублюватися під час переказу\.
- *At least once*\. У разі відмови повідомлення доставляється повторно, але попереднє повідомлення могло вже бути оброблене \(якщо втрачено лише підтвердження\), тому є шанс обробити повідомлення двічі\. Якщо повідомлення *idempotent* \[[MP](<Books referenced#mp>)\], тобто задає значення \(x = 42\) замість інкременту чи декременту \(x = x \+ 2\), його більш-менш безпечно обробляти кілька разів \(x = 42; x = 42; x = 42;\) і використовувати відносно швидку гарантію *exactly once*\.
- *At most once*\. Якщо щось відмовляє, повідомлення губиться й ніколи не повторюється\. Це найшвидша з трьох гарантій, придатна для застосунків моніторингу на кшталт датчиків погоди: не так страшно, якщо один вимір температури зникне, коли ви отримуєте сотні щодня\.
- *At will* \(без гарантії\)\. Як і з bare [UDP transport](https://en.wikipedia.org/wiki/User_Datagram_Protocol#Reliability_and_congestion_control), повідомлення може зникнути, дублюватися або прийти не за порядком\. Це пасує потоковим протоколам реального часу \(відео- або аудіодзвінки\), де прийнятно пропустити кадр, а кадр, що прийшов запізно, вже не має користі\. Кожен кадр містить порядковий номер, і саме застосунок має перевпорядкувати й дедуплікувати отримані кадри\.


<a id="by-persistence"></a>

### За збереженням стану

*Middleware* із гарантією доставки має зберігати повідомлення, доставка яких ще не підтверджена\. Вони можуть бути:

- Записані до бази даних *broker*\.
- Збережені в розподіленій базі даних у безброкерних \([*Mesh*](<Mesh>)\) системах\.
- Репліковані через сховище *Mesh* у пам'яті \(як [*Data Grid*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>)\)\.


Якщо повідомлення зберігаються безстроково, *Middleware* [стає](#persistent-event-log-shared-event-store) *Persistent* [*Event Log*](https://medium.com/sundaytech/event-sourcing-audit-logs-and-event-logs-deb8f3c54663) або навіть *Shared* [*Event Store*](https://cloudnative.ly/event-driven-architectures-edas-vs-event-sourcing-c8582578e87), де схеми збережених подій зв'язують залучені сервіси \[[DEDS](<Books referenced#deds>)\] так само, як схема бази даних робить це в [*Shared Repository*](<Shared Repository>)\.

<a id="by-structure-microkernel-mesh-broker"></a>

### За структурою \([Microkernel](<Microkernel>), [Mesh](<Mesh>), Broker\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Middleware%20-%20Structure.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Middleware%20-%20Structure.png" alt="У middleware кожен сервіс розміщений разом із узагальненим компонентом, який може бути вузлом mesh або пересилати запити сервісу до централізованого брокера як proxy." loading="lazy" width=100%/>
</a>
</div>

*Middleware* може бути:

- Реалізований нижчою операційною або системою віртуалізації \(див\. [*Microkernel*](<Microkernel>)\)\.
- Запущений як [*Mesh*](<Mesh>) з ідентичних модулів, спільно розгорнутий із розподіленими компонентами як [*Sidecars*](<Proxy#on-the-system-side-sidecar>)\.
- Покладатися на один *broker* \[[POSA1](<Books referenced#posa1>), [POSA4](<Books referenced#posa4>), [EIP](<Books referenced#eip>)\] для координації\.


Остання конфігурація простіша, але має єдину точку відмови, якщо не розгорнути кілька екземплярів брокера і не підтримувати їх синхронізованими\.

## Приклади

Є кілька патернів, що розширюють *Middleware* іншими функціями:

- [*Persistent Event Log*](#persistent-event-log-shared-event-store) дозволяє відтворювати минулі події\.
- [*Service Mesh*](#service-mesh) додає *Sidecar* зі спільними бібліотеками до кожного екземпляра сервісу, який хостить\.
- [*Message Bus*](#message-bus) використовує *Adapters* для підтримки різних протоколів\.
- [*Event Mediator*](#event-mediator) оркеструє обробку запитів для сервісів, які з'єднує\.
- [*Enterprise Service Bus*](#enterprise-service-bus-esb) і підтримує кілька протоколів, і оркеструє обробку запитів\.


<a id="persistent-event-log-shared-event-store"></a>

### [Persistent Event Log, Shared Event Store](<Shared Repository#persistent-event-log-shared-event-store>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Middleware%20-%20Shared%20Event%20Store.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Middleware%20-%20Shared%20Event%20Store.png" alt="І персистентний журнал подій, і спільне сховище подій поєднують функціональність middleware та спільного репозиторію." loading="lazy" width=100%/>
</a>
</div>

Коли *Middleware* зберігає повідомлення, він бере на себе функцію \(і недоліки\) [*Shared Repository*](<Shared Repository>)\. *Persistent Event Log* дозволяє відтворювати вхідні події для певного сервісу \(щоб допомогти сеансу налагодження або виправити дані, пошкоджені багом\), тоді як *Shared Event Store* також фіксує зміни внутрішніх станів сервісів \[[DEDS](<Books referenced#deds>)\], [замінюючи їхні приватні бази даних](https://cloudnative.ly/event-driven-architectures-edas-vs-event-sourcing-c8582578e87)\. Однак в обох підходах зміна поля події впливає на всі сервіси, що використовують подію, і може потребувати переписування всього журналу подій \(історії системи\) \[[DEDS](<Books referenced#deds>)\]\.

<a id="service-mesh"></a>

### [Service Mesh](<Mesh#service-mesh>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Microservices.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Microservices.png" alt="Кілька екземплярів кількох сервісів з'єднані зі своїми sidecar-компонентами, які з'єднані зі спільним рушієм mesh. Екземпляри кожного сервісу звертаються до його єдиної бази даних." loading="lazy" width=100%/>
</a>
</div>

*Service Mesh* \[[FSA](<Books referenced#fsa>), [MP](<Books referenced#mp>)\] — розумний *Middleware* на основі [*Mesh*](<Mesh>), який керує екземплярами сервісів і використовує принаймні один розміщений поруч [*Proxy*](<Proxy>) \(званий [*Sidecar*](<Proxy#on-the-system-side-sidecar>)\) на кожен розгорнутий екземпляр сервісу\. *Sidecars* можуть надавати трансляцію протоколів і покривати наскрізні аспекти, як шифрування або логування\. Вони є добрим місцем для спільних бібліотек\.

Внутрішній устрій [*Service Mesh*](<Mesh#service-mesh>) розглянуто в [розділі *Mesh*](<Mesh>)\.

<a id="message-bus"></a>

### Message Bus

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Message%20Bus.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Message%20Bus.png" alt="Message bus має адаптер на сервіс, щоб кожен сервіс міг використовувати власний протокол." loading="lazy" width=100%/>
</a>
</div>

*Message Bus* \[[EIP](<Books referenced#eip>)\] використовує один або кілька [*Adapters*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) на сервіс, щоб сервіси могли взаємодіяти навіть за різних протоколів\. Це допомагає інтегрувати застарілі сервіси без значних змін у їхньому коді, але погіршує загальну продуктивність, бо в кожному повідомленні може бути до двох трансляцій протоколів\.

<a id="event-mediator"></a>

### [Event Mediator](<Orchestrator#event-mediator>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Event%20Mediator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Event%20Mediator.png" alt="Event mediator викликає обробники подій один за одним." loading="lazy" width=100%/>
</a>
</div>

*Event Mediator* \[[FSA](<Books referenced#fsa>)\], який пронизує і [*Event\-Driven Architecture*s](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>), і [*Nanoservices*](<Pipeline#function-as-a-service-faas-nanoservices-pipelined>), поєднує *Middleware* \(для доставки повідомлень\) та [*Orchestrator*](<Orchestrator>) \(що координує високорівневі сценарії використання\)\. Повідомлення приходить до сервісу й отримує відповідь без жодного явного компонента на боці сервісу: воно з'являється *з повітря Middleware*, який реалізує всю інтеграційну логіку\.

Трохи більше деталей про *Event Mediator* [наведено в розділі *Orchestrator*](<Orchestrator#event-mediator>)\.

<a id="enterprise-service-bus-esb"></a>

### [Enterprise Service Bus](<Orchestrator#enterprise-service-bus-esb>) \(ESB\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Enterprise%20Service%20Bus.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/2/Enterprise%20Service%20Bus.png" alt="Enterprise Service Bus розташований між фрагментованими шарами задач і сутностей Service-Oriented Architecture. Він опосередковує всі виклики й повідомлення між компонентами системи." loading="lazy" width=100%/>
</a>
</div>

[*Enterprise Service Bus*](https://www.confluent.io/learn/enterprise-service-bus/) \(*ESB*\) \[[FSA](<Books referenced#fsa>)\] — суміш *Message Bus* і *Event Mediator*\. *ESB* поєднує *Middleware* і [*Orchestrator*](<Orchestrator>) та додає [*Adapter*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) на сервіс як доповнення\. Він виник, щоб з'єднувати компоненти, що походили з несумісних мереж організацій, придбаних корпорацією\.

Див\. [розділ про *Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)#enterprise-soa>)\.

## [Evolutions](<Evolutions of a Middleware>)

*Middleware* навряд чи буде видалено \(хоча його можуть замінити\), щойно його вбудовано в систему\. Для *Middleware* є [мало еволюцій](<Evolutions of a Middleware>), бо це зазвичай сторонній продукт, і тому його навряд чи змінюватимуть власними силами:

- Якщо *Middleware*, що використовується, не пасує бажаному режиму комунікації між деякими вашими сервісами, можна розгорнути другий, спеціалізований *Middleware*\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Middleware%20add%20Middleware.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Middleware%20add%20Middleware.png" alt="Спеціалізований middleware додано до системи, яка вже має узагальнений middleware." loading="lazy" width=100%/>
</a>
</div>

- Якщо потрібно об'єднати кілька наявних систем, це робиться додаванням ще одного шару *Middleware*, що дає [*Bottom\-up Hierarchy*](<Hierarchy#bottom-up-hierarchy-bus-of-buses-network-of-networks>) *\(Bus of Buses\)*\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Middleware%20to%20Bus%20of%20Buses.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Middleware%20to%20Bus%20of%20Buses.png" alt="Низькорівневий middleware з'єднує кілька middleware вищого рівня." loading="lazy" width=100%/>
</a>
</div>

## Підсумок

*Middleware* — готовий до використання компонент, який забезпечує систему сервісів засобами комунікації, масштабованості й відновлення після помилок\. Він дуже поширений у розподілених бекендах\.

| \<\< [Extension metapatterns](<Extension metapatterns>) | ^ [Extension metapatterns](<Extension metapatterns>) ^ | [Shared Repository](<Shared Repository>) \>\> |
| --- | --- | --- |
