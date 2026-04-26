<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Mesh.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Mesh.png" alt="Діаграма Services поверх mesh у координатах абстрактність-субдомен-шардинг." loading="lazy" width=100%/>
</a>
</div>

*Колективний розум\.* Переходьте до децентралізації\.

<ins>Відомий як:</ins> Mesh, Grid\.

<ins>Структура:</ins> Система взаємопов'язаних [*Shards*](<Shards>), які зазвичай утворюють [*Middleware*](<Middleware>)\.

<ins>Тип:</ins> Реалізація\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Немає єдиної точки відмови | Накладні витрати на адміністрування й безпеку |
| Система здатна самовідновлюватися | Продуктивність, імовірно, постраждає |
| Чудова масштабованість | Сам *Mesh* дуже важко налагоджувати |
| Доступний готовим | Ненадійність комунікації треба враховувати в коді |

<ins>Посилання:</ins> [Wikipedia](https://en.wikipedia.org/wiki/Network_topology#Classification) і \[[DDIA](<Books referenced#ddia>)\] про топологію та протоколи\. \[[FSA](<Books referenced#fsa>)\] про *Service Mesh* і *Space\-Based Architecture*\. [Довга](https://buoyant.io/service-mesh-manifesto) і [коротка](https://www.oracle.com/cloud/cloud-native/service-mesh/what-is-a-service-mesh/) стаття про *Service Mesh*\.

Якщо система має переживати відмови, усі її компоненти мають бути водночас [*шардованими*](<Shards>) і взаємопов'язаними; це утворює *Mesh* - мережу взаємодійних екземплярів \(*вузлів*\)\. У більшості випадків нижчий шар *shard* реалізує зв'язність, тоді як бізнес\-логіка розміщується у верхньому шарі або шарах\. Хоча компонент зв'язності зазвичай ідентичний у кожному вузлі системи, верхні компоненти можуть бути ідентичними, утворюючи [*Shards*](<Shards>), або різними, утворюючи [*Services*](<Services>)\.

Більшість *Meshes* підтримують динамічне додавання й видалення частин своїх мереж, що дає змогу масштабуватися вгору, масштабуватися вниз і відновлюватися після відмов\. Це досягається через гнучку мережеву топологію, у якій є шанс пропустити або продублювати запити, що може призвести до виконання однієї дії двома екземплярами сервісу паралельно або тим самим екземпляром двічі\. Ба більше, комунікація через *Mesh*, імовірно, буде повільнішою за пряму\.

<a id="performance"></a>

### Продуктивність

У більшості \(усіх?\) реалізацій користувацький *застосунок* розміщений поруч із *вузлом* *Mesh*, тому комунікація через *Mesh* не додає зайвого мережевого переходу \(який сильно погіршив би продуктивність\)\. Однак це справедливо лише тоді, коли вузол *Mesh* знає призначення повідомлення, яке має надіслати, тобто коли вже встановив канал комунікації до нього\. Знайти нове призначення не завжди легко, і це часто потребує звернення до реєстрів, а іноді й очікування стабілізації мережевої топології, що може включати таймаути \(подібні до тих, які ви могли бачити з торрентами\)\. З іншого боку, жодна інша архітектура не відома здатністю безшовно підтримувати величезні мережі\.

<a id="dependencies"></a>

### Залежності

*Mesh*, будучи *sharded Middleware*, успадковує залежності від обох батьківських метапатернів:

- Як і з [*Middleware*](<Middleware>), сервіси, що працюють поверх *Mesh*, залежать і від *API Mesh*, і один від одного \(або від спільного формату повідомлень, також відомого як [*Stamp Coupling*](<Shared Repository#inexact-stamp-coupling>), або від [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>), якщо вони [використовують її для комунікації](<Shared data>)\)\.
- Як і з [*Shards*](<Shards>), вузли *Mesh* мають комунікувати через протокол зі зворотною й прямою сумісністю, оскільки, ймовірно, будуть періоди, коли співіснуватимуть кілька версій вузлів *Mesh*\.


<a id="applicability"></a>

### Застосовність

*Mesh* <ins>ідеальний</ins> для:

- *Динамічного масштабування\.* Екземпляри сервісів можна швидко додавати або видаляти\.
- *Високої доступності\.* *Mesh* дуже важко вимкнути або вбити, бо він і створює нові екземпляри сервісів, що відмовили, і знаходить маршрути в обхід зламаних з'єднань\.


*Mesh* <ins>зазнає невдачі</ins> у:

- *Доменах із низькою затримкою\.* Поширення інформації через *Mesh* повільне й іноді ненадійне\.
- *Системах із критичною безпекою\.* Публічний *Mesh* має велику поверхню атаки, тоді як масштабованість приватних розгортань обмежена встановленим апаратним забезпеченням\.
- *Швидкому й брудному програмуванні*\. Можливе дублювання повідомлень може спричинити злісні помилки, якщо ігнорувати ризики\.


<a id="relations"></a>

### Відносини

*Mesh*:

- Неправильно використовує [*Shards*](<Shards>)\.
- Використовує [*Layers*](<Layers>)\.
- Є основою для запуску кількох екземплярів [*Monolith*](<Monolith>), [*Layers*](<Layers>) або [*Services*](<Services>)\.
- Реалізує розподілений [*Middleware*](<Middleware>), [*Shared Repository*](<Shared Repository>) або [*Microkernel*](<Microkernel>)\.


<a id="variants"></a>

## Варіанти

Відомо, що *Meshes* відрізняються:

<a id="by-structure"></a>

### За структурою

З'єднання в *Mesh* можуть бути:

- *Структурованими* або *заздалегідь визначеними* - *Mesh* попередньо спроєктований і жорстко з'єднаний\. Такий вид топології забезпечує надлишковість, але не масштабованість\.
- *Неструктурованими* або *ad\-hoc* - *вузли* можна додавати й видаляти під час виконання, що спричиняє перебудову *Mesh*\.


<a id="by-connectivity"></a>

### За зв'язністю

Кожен *вузол*:

- З'єднаний з усіма іншими вузлами - *fully connected Mesh*\. Такі *Meshes* обмежені за розміром, бо кількість взаємоз'єднань зростає як квадрат кількості вузлів\. Попри це, вони дають найкращу швидкість комунікації та гарантії доставки\.
- З'єднаний із деякими іншими вузлами\. Є багато можливих [*топологій*](https://en.wikipedia.org/wiki/Network_topology#Classification), і правильний вибір для конкретного завдання краще залишити експертам\.


<a id="by-the-number-of-mesh-layers"></a>

### За кількістю mesh\-шарів

З'єднані *вузли* *Mesh* можуть бути:

- Ідентичними \(одношаровий *Mesh*\)\. Вузол поводиться відповідно до свого місця в мережі\.
- Спеціалізованими \(багатошаровий *Mesh*\)\. Деякі вузли реалізують *trunk* \(маршрутизують повідомлення й керують топологією\), тоді як інші є *leaves* \(запускають користувацькі застосунки\)\.


<a id="examples"></a>

## Приклади

Різноманіття *Meshes* видно в таких прикладах:

- [*Peer\-to\-Peer Networks*](#peer-to-peer-networks) для спільного використання файлів, часу CPU або доступу до Інтернету\.
- [*Leaf\-Spine Architecture*](#leaf-spine-architecture-spine-leaf-architecture), що трапляється в датацентрах\.
- [*Actors*](#actors) - класоподібні програмні сутності, які комунікують через повідомлення\.
- [*Service Mesh*](#service-mesh), що розміщує *Microservices*\.
- [*Space\-Based Architecture*](#space-based-architecture) розміщує екземпляри сервісів поруч із вузлами розподіленої бази даних у пам'яті\.


<a id="peer-to-peer-networks"></a>

### Peer\-to\-Peer Networks

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/P2P.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/P2P.png" alt="Кожен застосунок з'єднаний із вузлом mesh. Вузли знаходять адреси один одного в реєстрі, а потім комунікують напряму." loading="lazy" width=100%/>
</a>
</div>

[*Peer to Peer*](https://en.wikipedia.org/wiki/Peer-to-peer) \(*P2P*\) мережі призначені для масового спільного використання ресурсів через нестабільні з'єднання\. Відповідним *ресурсом* можуть бути дані \(торренти, блокчейн, [P2PTV](https://en.wikipedia.org/wiki/P2PTV)\), час CPU \([добровільні обчислення](https://en.wikipedia.org/wiki/Volunteer_computing), [розподілена компіляція](https://en.wikipedia.org/wiki/Distcc)\) або доступ до Інтернету \([Tor](https://en.wikipedia.org/wiki/Tor_(network)), [I2P](https://en.wikipedia.org/wiki/I2P)\)\. У більшості випадків він спільно використовується через *неструктуровану* \(бо учасники приєднуються й виходять\) *двошарову* \(є спеціальні сервери, що реєструють і координують користувачів\) мережу, яка [накладена](https://en.wikipedia.org/wiki/Overlay_network) поверх Інтернету\. Усі leaf\-вузли запускають ідентичне вузькоспеціалізоване програмне забезпечення \(тобто або спільне використання файлів, або блокчейн, але не обидва одночасно\), яке надає клієнтам доступ до ресурсів інших вузлів, утворюючи різновид розподіленого [*Middleware*](<Middleware>) або [*Shared Repository*](<Shared Repository>)\.

Приклади: torrent, onion routing \(Tor\), blockchain\.

<a id="leaf-spine-architecture-spine-leaf-architecture"></a>

### Leaf\-Spine Architecture, Spine\-Leaf Architecture

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Leaf-Spine.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Leaf-Spine.png" alt="Кожен сервер датацентру з'єднаний із leaf-вузлом. Кожен leaf комунікує з кожним spine-вузлом." loading="lazy" width=81%/>
</a>
</div>

Ця [мережева архітектура датацентру](https://www.geeksforgeeks.org/spine-leaf-architecture/) є рідкісним прикладом *structured fully connected Mesh*\. Вона складається з клієнтських \(*leaf*\) і внутрішніх \(*spine*\) комутаторів\. Кожен *leaf* з'єднаний із кожним *spine*, що дає дуже високу пропускну здатність \(через розподіл трафіку багатьма маршрутами\), майже нечутливу до відмов окремого обладнання, бо завжди є багато паралельних з'єднань\.

<a id="actors"></a>

### [Actors](<Shards#temporary-state-create-on-demand-actors>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Actors.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Actors.png" alt="Кожен актор читає зі своєї черги повідомлень і пише до черг повідомлень інших акторів." loading="lazy" width=100%/>
</a>
</div>

Систему *Actors* можна класифікувати як повністю зв'язаний *Mesh*, де черги повідомлень акторів є вузлами *Mesh*\. Будь\-який актор може публікувати повідомлення в чергу будь\-якого іншого актора, про якого знає, оскільки всі актори спільно використовують віртуальний простір імен або фізичний адресний простір\.

<a id="service-mesh"></a>

### [Service Mesh](<Middleware#service-mesh>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Service%20Mesh.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Service%20Mesh.png" alt="Service Mesh складається із сервісів, кожен із яких з'єднаний із sidecar, під'єднаним до mesh-вузла. Mesh-вузли комунікують з інфраструктурою моніторингу й керування." loading="lazy" width=100%/>
</a>
</div>

[*Service Mesh*](https://buoyant.io/service-mesh-manifesto) \[[FSA](<Books referenced#fsa>), [MP](<Books referenced#mp>)\] - це розподілений [*Middleware*](<Middleware>) для запуску [*Microservices*](<Services#microservices>)\. Це двошаровий *Mesh*, що містить один або кілька керівних вузлів \(*control plane*\) і багато користувацьких вузлів \(*data plane*\)\. Кожен вузол *data plane* розміщує поруч:

- вузол рушія *Mesh*, що відповідає за зв'язність,
- один або кілька [*Sidecars*](<Proxy#on-the-system-side-sidecar>) \([*Proxies*](<Proxy>), де розміщується підтримка *cross\-cutting concerns* - ідентичний код для використання кожним сервісом, наприклад логування або шифрування\),
- користувацький *застосунок* \(*microservice*\), що відрізняється від вузла до вузла\.


*Control plane* \(пере\)запускає, оновлює, масштабує та збирає статистику з вузлів *data plane*\.

*Service Mesh* вирішує деякі слабкі місця наївних [*Services*](<Services>): він надає інструменти централізованого керування й дозволяє віртуальне [спільне використання](<Sharing functionality or data among services>) \(через створення фізичних копій\) бібліотек, доступних усім екземплярам сервісів\. Він також бере на себе масштабування та балансування навантаження\.

Готові до використання фреймворки *Service Mesh* популярні в архітектурі *Microservices*\.

<a id="space-based-architecture"></a>

### [Space\-Based Architecture](<Sandwich#space-based-architecture>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Space-Based%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Space-Based%20Architecture.png" alt="Кожен processing unit з'єднаний із вузлом data grid. Вузли напряму обмінюються оновленнями даних і зберігають їх у постійній базі даних через writer. Також є reader для ініціалізації вузлів." loading="lazy" width=100%/>
</a>
</div>

[*Space\-Based Architecture*](https://en.wikipedia.org/wiki/Space-based_architecture) \[[SAP](<Books referenced#sap>), [FSA](<Books referenced#fsa>)\] - це різновид [*Service Mesh*](#service-mesh) з інтегрованим [*Shared Repository*](<Shared Repository>) \([*tuple space*](https://en.wikipedia.org/wiki/Tuple_space) - спільний словник, званий [*Data Grid*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>)\) і [*Orchestrator*](<Orchestrator>) \(званий *Processing Grid*\)\. Користувацькі сервіси називаються *Processing Units*\. Вони можуть бути ідентичними \(утворюючи [*Shards*](<Shards>)\) або різними \(утворюючи [*Services*](<Services>)\)\. Ця архітектура використовується для:

- Високомасштабованих систем із відносно малими наборами даних, у яких увесь вміст бази даних реплікується в пам'ять кожного вузла\. Це обходить обмеження пропускної здатності та затримки звичайної бази даних\.
- Величезних наборів даних, де кожен вузол володіє частиною загальних даних\. Це обходить обмеження місткості сховища й затримки бази даних, яку навіть можна прибрати з циклу, залишивши *Mesh* єдиним сховищем даних\.


У *Processing Units* є кілька екземплярів тих самих даних\. Будь\-яка зміна даних в одному екземплярі має поширитися на інші екземпляри\. Це можна зробити кількома способами:

- Асинхронно, що спричиняє конфлікти, якщо ті самі дані одночасно змінюються деінде\.
- Синхронно, очікуючи результатів поширення та розв'язання конфліктів - різновид розподіленої транзакції з поганою затримкою\.
- Екземпляр отримує право запису на дані перед записом\. Це також погано для затримки, але може бути добрим вибором для рівномірно розподіленого навантаження, якщо рушій *Mesh* забезпечує тимчасову локальність запитів, тобто переспрямовує запити, що зачіпають ті самі дані, до того самого вузла\.


Вибір стратегії залежить від вашого домену\.

Дані в пам'яті у вузлах зазвичай завантажуються з *Persistent Database* під час ініціалізації системи, і будь\-яка зміна даних асинхронно реплікується назад до *Persistent Database*, яка слугує засобом відновлення після відмови в малоймовірному випадку, якщо весь *Mesh* впаде\.

<a id="summary"></a>

## Підсумок

*Mesh* - це шар взаємодійних екземплярів інфраструктурного компонента, що створює основу для запуску власних сервісів у розподіленому середовищі\. Ця архітектура відома своєю масштабованістю та відмовостійкістю, але вона надто складна для внутрішньої реалізації й може спричиняти накладні витрати продуктивності, адміністрування та розробки\.

| \<\< [Microkernel](<Microkernel>) | ^ [Метапатерни реалізації](<Implementation metapatterns>) ^ | [Аналітика](<Analytics>) \>\> |
| --- | --- | --- |
