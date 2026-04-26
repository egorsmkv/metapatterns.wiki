Програмні продукти відрізняються своїми цілями, які, на диво, визначають їхню структуру й роботу\. Основні властивості програмного забезпечення утворюють радше нечіткий неперервний простір, ніж строгий набір добре визначених варіантів класифікації\. Розгляньмо два його виміри:

<a id="source-of-inputs"></a>

### Джерело вхідних даних

Деякі системи отримують вхідні дані від користувачів через текстові команди або UI-контроли, часто опосередковано через мережевий протокол\. Такі вхідні дані дуже змістовні, структуровані й компактні: обробка однієї користувацької команди часто залучає велику частину функціональності програми\.

Інший тип систем працює з бінарними даними або сигналами, що надходять від апаратного забезпечення\. Такі джерела вхідних даних мають низьке інформаційне навантаження: оцифрований фільм на порядки більший за книгу, написану людською мовою, і все одно пропускає багато деталей початкового тексту\. Сирі вхідні дані часто потребують контексту \(стану програми\), щоб зрозуміти їхнє значення: та сама послідовність бітів може трактуватися як частина відео, аудіо, виконуваного файла або архіву, а правильна інтерпретація відома лише з команди, яку виконує ваша програма, та з імені й заголовка файла, який вона обробляє\.

<a id="latency-constraints"></a>

### Обмеження затримки

Програми, що керують апаратним забезпеченням або взаємодіють із користувачами, мають відповідати на вхідні дані в реальному часі\. Мілісекунди затримки призводять до всіляких поганих наслідків — від негативних відгуків і втрачених бізнес-можливостей до втрачених людських життів \(що з погляду бізнесу те саме\)\. Такий тип програмного забезпечення ніколи не може блокувати виконання або запускати довгі обчислення й мусить тримати всі залучені дані в пам'яті\.

Інші програми не так обмежені часом: вони довго виконують одну задачу, звертаючись у процесі до багатьох файлів або віддалених сервісів\. Вони можуть використовувати потужніші алгоритми ухвалення рішень і всі дані світу, але відповідають повільніше\.

Ці виміри утворюють чотири крайні випадки, що відрізняються архітектурними стилями:

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/4%20Kinds.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/4%20Kinds.png" alt="Діаграми систем керування, інтерактивних, потокових та обчислювальних систем." loading="lazy" width=100%/>
</a>
</div>

<a id="control-real-time-hardware-input"></a>

## Керування \(реальний час, вхідні дані від апаратного забезпечення\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/Control%20-%20main.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/Control%20-%20main.png" alt="Система керування отримує подію від апаратного компонента, обробляє її апаратним драйвером, передає результат посереднику, який викликає інший драйвер, що активує інше обладнання." loading="lazy" width=100%/>
</a>
</div>

Застосунок *керування* наглядає за кількома апаратними або програмними інтерфейсами з метою підтримувати певний системний *інваріант*:

- Програма fly-by-wire отримує показники сенсорів літака й налаштовує його [актуатори](https://en.wikipedia.org/wiki/Actuator), щоб утримувати апарат на курсі, який і є інваріантом\.
- Коли телефонний шлюз отримує запит вихідного дзвінка від одного з пристроїв, якими керує, він перевіряє набраний номер, ініціює вхідний дзвінок до відповідного інтерфейсу й з'єднує голосовий канал між пристроями, щойно адресат приймає дзвінок\. Інваріант полягає в тому, що дзвінки живуть парами: якщо дзвінок входить, його треба відхилити або похідний дзвінок має вийти з пристрою\.
- [*Container Orchestrator*](<Microkernel#virtualizer-hypervisor-container-orchestrator-distributed-runtime>) перевіряє здоров'я сервісів, якими керує, і перезапускає будь-який, що повільно відповідає на keep-alive-запит, гарантуючи, що всі сервіси online\.


Оскільки програмне забезпечення керування має швидко реагувати, воно не має часу читати зі сховища або отримувати від інших компонентів дані, потрібні для ухвалення рішень\. Тому воно мусить будувати й підтримувати в пам'яті *модель* системи, якою керує:

- Автопілот знає останні виміряні координати літака, швидкість, кути й стани всіх його актуаторів\.
- Телефонний застосунок моделює і телефони та акаунти, за якими наглядає, і дзвінки, наявні в системі\.
- Менеджер контейнерів пам'ятає стан кожного сервісу, який контролює, час останньої перевірки здоров'я й статистику користувацьких запитів \(кількість запитів і час обробки\)\.


Коли програма отримує інформацію від компонента, яким керує, вона оновлює свою модель у пам'яті новими даними й перевіряє, чи цільовий інваріант досі виконується:

- Літак має залишатися на курсі, інакше потрібно налаштувати його [кути](https://en.wikipedia.org/wiki/Aircraft_principal_axes) або тягу\.
- Якщо є новий вхідний дзвінок, VoIP-шлюз має створити відповідний вихідний дзвінок\.
- Якщо відомо, що сервіс певний час не відповідав, його потрібно вбити й перезапустити\.


Після ініціювання компенсувальної дії модель відповідно оновлюється, і програмне забезпечення продовжує обробляти події\. За якийсь час воно має отримати події, які підтвердять, що інваріант відновлено:

- Нові показники сенсорів покажуть, що літак повернувся на курс\.
- Вихідний дзвінок буде прийнято, і шлюз з'єднає голосовий шлях між сторонами дзвінка\.
- Контейнер буде успішно перезапущено й обслуговуватиме користувацькі запити\.


Потік змін через систему має **M**-подібну форму: він починається як низькорівнева подія, інтерпретується апаратним драйвером або стеком протоколів і піднімається до [*Orchestrator*](<Orchestrator>), який оновлює свою модель і вирішує, чи потрібна реакція; потім ця реакція спускається аж до того самого або іншого низькорівневого інтерфейсу\.

### Варіанти

На архітектурному рівні системи керування є [подієво-орієнтованими](https://en.wikipedia.org/wiki/Event-driven_programming): їхні компоненти спілкуються повідомленнями\. Я знаю кілька архітектур:

- [*Monolith*](<Monolith>) — найпростіша й найшвидша реалізація, зазвичай достатньо мала, щоб усе виконувалося в одному [суперциклі](https://blog.mbedded.ninja/programming/design-patterns/how-to-write-super-loops-in-firmware/)\.
- Звичайні \([*хореографовані*](<Choreography>)\) [*Actors*](<Services#actors>) підходять системам із тривіальною логікою, але масивним масштабом, як бекенди месенджерів\. Кожен актор моделює компонент \(віддалений пристрій або користувача\), з яким взаємодіє, і глобальної моделі немає, окрім реєстру акторів\.
- [*Pedestal*](<Hexagonal Architecture#pedestal>) — краще рішення для складних \([*згуртованих*](<Modules and complexity#coupling-and-cohesion>)\) систем, яким потрібне централізоване керування\. У ньому [*Orchestrator*](<Orchestrator>) містить модель усієї системи й інтеграційну логіку\. Кожен апаратний компонент інкапсульовано [*driver*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), який приховує його специфіку від бізнес-логіки, що живе в незалежному від апаратного забезпечення, а отже повторно використовуваному й портованому, *Orchestrator*\.
- [*Hierarchical Orchestrator*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>) може керувати ще складнішими системами\. *Orchestrator* може працювати синхронно з поліморфними спеціалізованими компонентами або асинхронно\. В останньому випадку кожен підоркестратор реагує незалежно на основі власної моделі, але також надсилає сповіщення високорівневому компоненту, який будує глобальну стратегію й програмує менші моделі підоркестраторів\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/Control%20-%20variants.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/Control%20-%20variants.png" alt="Діаграми систем керування з такими архітектурами: монолітна, актори, Pedestal, ієрархічна." loading="lazy" width=100%/>
</a>
</div>

### Патерни

У програмному забезпеченні керування помітні такі патерни:

- [*Actors*](<Services#actors>) — поділ домену на самостійно узгоджені асинхронні сутності дозволяє тонко керувати порядком виконання системних активностей за умови, що ми запускаємо [витісняльний планувальник](https://micrium.atlassian.net/wiki/spaces/osiiidoc/pages/131347/Preemptive+Scheduling) \(з [POSIX-потоками реального часу](https://man7.org/linux/man-pages/man7/sched.7.html) або [RTOS](https://en.wikipedia.org/wiki/Real-time_operating_system)\): можна надати найвищий пріоритет читанню даних із комунікаційних інтерфейсів \(які швидко переповняться, якщо дані не забирати\), зробити реакцію на події трохи менш терміновою й усе ще залишити трохи процесорного часу для довготривалих задач на кшталт доступу до файлів або стратегічного планування\.
- [*Proactor*](<Monolith#proactor-one-thread-many-tasks>) — майже кожен компонент однопотоковий, реактивний і неблокувальний, що робить систему дуже чутливою до подій\. Недолік — неможливість представити багатокроковий сценарій як одну функцію; це зазвичай неважливо, бо жоден наперед визначений сценарій не переживає подієво-орієнтовану реальність неушкодженим\. Іти запланованим шляхом означає прямувати в могилу\. Рухайтеся крок за кроком, перевіряючи небезпеки щомілісекунди й будучи готовими відскочити від будь-якої наближеної проблеми\.
- [*Mediator*](https://refactoring.guru/design-patterns/mediator) \[[GoF](<Books referenced#gof>)\] \(різновид [*Orchestrator*](<Orchestrator>)\) — коли ви покладаєтеся на інформацію з кількох пристроїв або інтерфейсів і керуєте ними, вам потрібна єдина сутність, яка знає, що відбувається, ухвалює обґрунтовані рішення й диспетчеризує команди для виконання\. Вона інтегрує всі нижчорівневі компоненти в цілісну систему\. Це *Mediator*\.
- [*Pedestal*](<Services#inexact-device-drivers-pedestal>) \(різновид [*Hexagonal Architecture*](<Hexagonal Architecture>)\) — апаратні компоненти швидко застарівають, і якщо ви хочете, щоб ваше програмне забезпечення прожило десятиліття, ви маєте вміти змінювати їх за бажанням\. А якщо ви хочете запускати, тестувати й налагоджувати код на настільному комп'ютері, вам часто потрібно [створити стаб](https://martinfowler.com/articles/mocksArentStubs.html) або [замокати обладнання](https://stackoverflow.com/questions/38745542/unit-testing-application-interface-to-hardware-to-mock-or-not)\. Тому обгорніть кожен апаратний компонент окремим [*driver*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), який надає загальний інтерфейс верхнім шарам системи\. Так ви зможете емулювати або замінювати обладнання разом із його *driver*\.
- [*Hierarchy*](<Hierarchy>) — якщо ви керуєте різноманітними інтерфейсами з однаковою роллю \(телефонні протоколи, провайдери акаунтів або платіжні системи\), ви хочете зробити їх поліморфними відносно головної прикладної логіки\. В інших випадках, як [IIoT](https://en.wikipedia.org/wiki/Industrial_internet_of_things), може знадобитися негайно реагувати з малою точністю і коригувати дії після того, як ви витратили більше часу на краще планування; це досягається через ієрархію feedback loops\.


### Реалізація

У коді ми можемо \(або не можемо\) бачити [*State*](https://refactoring.guru/design-patterns/state) \[[GoF](<Books referenced#gof>)\] \(також *Objects for States* \[[POSA4](<Books referenced#posa4>)\]\) поруч з апаратними або протокольними інтерфейсами, але високорівнева логіка, ймовірно, залежатиме від кількох параметрів, що створить забагато комбінацій, щоб записати їх як класи станів, тому її зазвичай кодують як дерево рішень\.

Компоненти системи \(*Actors*\) мають приватні дані в пам'яті й спілкуються лише повідомленнями\. Вони зазвичай однопотокові й неблокувальні \(*Proactor*\): так єдині блокування в системі — ті, що захищають черги повідомлень *actors* і глобальний менеджер пам'яті, а в них немає нічого складного, на чому можна заблокуватися на помітний час\. І оскільки ніщо ніколи не блокується, уся система надзвичайно чутлива до подій\.

Повідомлення можуть диспетчеризуватися через багаторівневі індексні масиви або [*Visitors*](https://refactoring.guru/design-patterns/visitor) \[[GoF](<Books referenced#gof>)\]\. Черги повідомлень можуть бути спільними \(черга на пріоритет потоку\) або приватними \(черга на компонент\)\. За спільних черг адресат повідомлення має або визначатися з його типу \(коли є один екземпляр кожного виду системного компонента\), або зберігатися в заголовку повідомлення\.

<a id="interactive-soft-real-time-user-input"></a>

## Інтерактивні \(м'який реальний час, користувацький ввід\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/Interactive%20-%20main.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/Interactive%20-%20main.png" alt="Workflow інтерактивної системи з подією, що надходить із шару presentation до model і назад." loading="lazy" width=100%/>
</a>
</div>

*Інтерактивне* програмне забезпечення працює з користувачами, які очікують негайного зворотного зв'язку на свої дії\. Приклади:

- Desktop і mobile застосунки, від текстових редакторів до браузерів\.
- Прості ігри, як шахи або тетріс\.
- UI вбудованих пристроїв, таких як годинники або системи кондиціювання\.


[Шар користувацького інтерфейсу](<Layers#interface-api-or-ui>) \([*Separated Presentation*](<Hexagonal Architecture#upper-half-separated-presentation-open-host-service>)\) отримує ввід \(події миші, клавіатури або touchscreen\), інтерпретує його як дію користувача на основі поточного *стану* застосунку \(натискання Enter у текстовому редакторі може розбити рядок тексту навпіл, почати новий рядок або навіть активувати пункт меню\), пересилає дію на нижчі рівні програмного забезпечення й показує отриманий зворотний зв'язок, утворюючи **U**-подібний потік\.

### Варіанти

Інтерактивні системи відрізняються кількома способами:

- Шар presentation може чекати, поки бізнес-логіка виконає дію користувача, блокуючи подальший користувацький ввід і оновлення екрана \(контролер кондиціонера\), або може асинхронно передати команду нижчому шару й продовжувати обробляти новий ввід користувача та показувати прогрес уже запущених задач \(багато ігор\), поки головна програма зайнята командою\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/Interactive%20-%20variants%201.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/Interactive%20-%20variants%201.png" alt="За блокувальної взаємодії між шарами presentation і model користувацький інтерфейс заморожений на час обробки. За неблокувальної він здебільшого активний." loading="lazy" width=100%/>
</a>
</div>

- Можуть бути окремі модулі для обробки користувацького вводу й виводу \([сімейство *MVC*](<Hexagonal Architecture#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine>) патернів\), або обидва можуть проходити через той самий стек компонентів \([сімейство *MVP*](<Hexagonal Architecture#model-view-presenter-mvp-model-view-adapter-mva-model-view-viewmodel-mvvm-model-1-mvc1-document-view>)\)\. Асиметричний підхід працює із сирим вводом контролера, що потрібно більшості ігор, тоді як двонапрямний потік оперує UI-віджетами, наданими операційною системою хоста або GUI-фреймворком\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/Interactive%20-%20variants%202.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/Interactive%20-%20variants%202.png" alt="Model-View-Controller має окремі компоненти для вводу й виводу. У Model-View-Presenter обидва шари над model беруть участь і у вводі, і у виводі." loading="lazy" width=100%/>
</a>
</div>

### Патерни

Ви, ймовірно, зустрінете:

- [*Separated Presentation*](<Hexagonal Architecture#upper-half-separated-presentation-open-host-service>) — бізнес-логіка не знає про реалізацію UI-шару, хоча це може бути не так для деяких ігор, що покладаються на *game development frameworks*\. Цей патерн зазвичай реалізується через:
  - [*Model\-View\-Presenter*](<Hexagonal Architecture#model-view-presenter-mvp-model-view-adapter-mva-model-view-viewmodel-mvvm-model-1-mvc1-document-view>) \(MVP\) — два вхідні шари: *view*, який приймає ввід і показує вивід, та *presenter*, який перекладає між бізнес-логікою, що називається *model*, і view\.
  - [*Model\-View\-ViewModel*](<Hexagonal Architecture#model-view-presenter-mvp-model-view-adapter-mva-model-view-viewmodel-mvvm-model-1-mvc1-document-view>) \(MVVM\) також має два шари, але проміжний *ViewModel* [binds](https://en.wikipedia.org/wiki/Data_binding) до view і несе його стан\.
  - [*Model\-View\-Controller*](<Hexagonal Architecture#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine>) \(MVC\) відокремлює ввід \(*controller*\) від виводу \(*view*\)\.
- [*State*](https://refactoring.guru/design-patterns/state) \[[GoF](<Books referenced#gof>)\], розділений у \[[POSA4](<Books referenced#posa4>)\] на *Objects for States*, *Methods for States* і *Collections for States*, помітний в іграх, хоча не завжди реалізується явно\.
- [*Flyweight*](https://refactoring.guru/design-patterns/flyweight), [*Command*](https://refactoring.guru/design-patterns/command), [*Observer*](https://refactoring.guru/design-patterns/observer) і багато інших патернів \[[GoF](<Books referenced#gof>)\] походять із desktop software і [часто можуть з'являтися](https://gameprogrammingpatterns.com/contents.html) в іграх\.


### Реалізація

Шар presentation може викликатися настільним середовищем або працювати в окремому потоці, наприклад для відтворення анімацій\.

Бізнес-логіка, ймовірно, покладається на власні потоки, принаймні для довготривалих дій\.

Presentation зазвичай підписується на оновлення від бізнес-логіки\.

<a id="streaming-continuous-raw-data-input"></a>

## Streaming \(неперервний, сирий ввід даних\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/Streaming%20-%20main.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/Streaming%20-%20main.png" alt="Streaming-система є конвеєром кроків обробки даних." loading="lazy" width=100%/>
</a>
</div>

*Streaming* система обробляє довгу послідовність подібних подій або пакетів даних, зазвичай трансформуючи окремі елементи наперед визначеним способом:

- Кожна сторона аудіодзвінка або відеоконференції працює з вхідними й вихідними медіапотоками\. Наприклад, обробка вхідного аудіопотоку включає: збереження аудіопакетів у [jitter buffer](https://bloggeek.me/webrtcglossary/jitter-buffer/) для відновлення їхнього порядку, [компенсацію втрачених пакетів](https://en.wikipedia.org/wiki/Packet_loss_concealment), декодування, еквалізацію й відтворення\. Вихідне аудіо проходить такі кроки: [придушення або скасування відлуння](https://en.wikipedia.org/wiki/Echo_suppression_and_cancellation), зменшення шуму, еквалізація, кодування, додавання мережевих заголовків і надсилання пакетів у мережу\.
- Система розпізнавання зображень застосовує [довгу послідовність трансформацій](https://keras.io/examples/vision/image_classification_from_scratch/#build-a-model) до кожного вхідного зображення\.
- Апаратне забезпечення часто працює з потоками\. Наприклад, [CPU instruction pipeline](https://en.wikipedia.org/wiki/Instruction_pipelining) містить щонайменше: вибірку інструкції, декодування інструкції та вибірку регістрів, виконання, доступ до пам'яті і запис регістра\. Процесори високого класу можуть мати до 20 стадій\.
- Багато інструментів командного рядка UNIX обробляють потоки рядків тексту, дозволяючи складну обробку тексту через ланцюжок наявних утиліт \[[DDIA](<Books referenced#ddia>)\]\.


Streaming зазвичай передає дані через ланцюжок трансформацій \([*pipeline*](<Pipeline>)\), які відрізняються функціональністю, але лишаються приблизно на одному рівні абстрактності: немає менеджерів або ієрархії\. Така **–**-подібна структура дозволяє всім спеціалізованим компонентам паралельно працювати зі своїми частинами потоку, що збільшує пропускну здатність системи, але має помірну або високу затримку\.

### Варіанти

Оскільки [*Pipelines*](<Pipeline>) потокової обробки можуть використовувати кілька ядер CPU і спеціалізоване апаратне забезпечення, вони трапляються всюди — від найнижчорівневішого firmware до великомасштабних розподілених систем\. \[[DDIA](<Books referenced#ddia>)\] класифікує їх на:

- [*Stream processing*](<Pipeline#stream-processing-nearline-system>), де pipeline завжди жива й чекає на новий ввід\.
- [*Batch processing*](<Pipeline#batch-processing-offline-system>), де pipeline працює, доки не завершить обробку вхідного файла\.


### Патерни

- [*Pipes and Filters*](<Pipeline#pipes-and-filters-workflow-system>) — *той самий* патерн потокової обробки, що описує pipelines: система побудована з *filters* \(окремих кроків обробки даних\), з'єднаних через *pipes* \(канали даних\)\.


- [*Choreographed Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>) \(EDA\) і [*Data Mesh*](<Pipeline#data-mesh>) — деревоподібні pipelines, що обробляють потоки доменних подій або даних відповідно\.


\[[EIP](<Books referenced#eip>)\] сповнена патернів для розподіленої обробки потоків подій\.

### Реалізація

Кожен filter, імовірно, працює у власному потоці й не знає про інші filters: він знає лише, звідки взяти ввід і куди проштовхнути вивід\. Одна поширена проблема — [уповільнити](https://medium.com/@beeindian04/back-pressure-in-data-pipeline-bdc25c6c1d79) занадто швидкого виробника даних або масштабувати споживачів, коли в pipe між ними накопичується забагато проміжних даних\.

<a id="computational-single-run-user-input"></a>

## Обчислювальні \(один запуск, користувацький ввід\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/Computational%20-%20main.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/Computational%20-%20main.png" alt="Обчислювальна система виконує кілька викликів до нижчої ОС протягом одного запуску." loading="lazy" width=100%/>
</a>
</div>

Нарешті, є велика група застосунків, створених для обробки довготривалих команд:

- Наукове обчислення працює днями або тижнями, щоб дати уявлення про фізичну реальність або перевірити нову теорію\.
- Компілятор створює platform-specific binary, обробляючи текстові файли з кодом програми\.
- Інтерпретатор виконує scripted actions від імені користувача\.


У кожному випадку застосунок починає з parsing \(інтерпретації\) вводу, потім виконує його покроково \(і, ймовірно, у циклі\), а завершує виведенням результатів запуску, утворюючи **W**-подібний потік\.

### Варіанти

Деякі обчислювальні системи одноразові з hard-coded задачею \(обчислення Pi\), тоді як інші можуть виконувати різноманітні користувацькі сценарії \(script interpreters\)\.

### Патерни

Довготривалі програми з користувацьким вводом, імовірно, найпоширеніший, найдавніший і найкраще вивчений тип програмного забезпечення, який також надихнув багато design patterns\. Особливо важливі:

- [*Interpreter*](<Microkernel#interpreter-script-domain-specific-language-dsl>), який підтримує дуже складні користувацькі команди\.
- [*Facade*](https://refactoring.guru/design-patterns/facade) \[[GoF](<Books referenced#gof>)\] або [*Process Manager*](<Orchestrator#process-manager-orchestrator>) \(різновиди [*Orchestrator*](<Orchestrator>)\), що виконує користувацьку команду як послідовність викликів нижчорівневих компонентів\.


### Реалізація

У вас, імовірно, є певний *parser* \(складний для SQL або дуже простий для command-line parameters\), який перетворює користувацький ввід на [syntax tree](https://en.wikipedia.org/wiki/Abstract_syntax_tree) або набір flags відповідно\. Потім є певний *main loop*, який ітеративно виконує дії, наперед визначені або закодовані в розібраному дереві, доки не буде виконано *exit condition* або не буде оброблено весь ввід\.

Будь-які виклики зовнішніх компонентів \(OS або libraries\), ймовірно, будуть блокувальними, бо обчислення не має швидко реагувати на будь-який додатковий ввід: фактично воно не читає жодного вводу й не змінює свою поведінку протягом усього запуску\.

Частини обчислень можна винести на [SIMD](https://en.wikipedia.org/wiki/Single_instruction,_multiple_data) або [GPU](https://en.wikipedia.org/wiki/Graphics_processing_unit)/[TPU](https://en.wikipedia.org/wiki/Tensor_Processing_Unit), бо це значно пришвидшує number crunching, часто характерний для довготривалих обчислень\.

<a id="mixed-cases"></a>

## Змішані випадки

Більшість реального програмного забезпечення надто складна, щоб укластися в описану вище класифікацію\. Воно зазвичай поєднує парадигми, або змішуючи їх, щоб знайти золоту середину, або реалізуючи дві чи три з них одночасно\. Розгляньмо кілька випадкових прикладів, щоб побачити, як це відбувається:

<a id="camera"></a>

### Камера

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/Camera.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/Camera.png" alt="Внутрішні компоненти камери з виділеною інтерактивною, керувальною та streaming-комунікацією." loading="lazy" width=100%/>
</a>
</div>

Цифрова камера містить підсистеми різних типів:

- Є інтерактивний [користувацький інтерфейс](<Layers#interface-api-or-ui>), який приймає команди для інших компонентів і показує або відеопотік із матриці, або меню налаштувань камери\.
- Шар керування надає feedback loops, щоб утримувати фокус камери на вибраному об'єкті й зберігати загальний рівень яскравості та баланс кольорів під час зйомки в автоматичному режимі\.
- Image processing pipeline застосовує noise reduction, rescaling і color correction, а потім або передає отримані кадри в UI, щоб показати їх на екрані, або продовжує стискати кадр і зберігати його як файл\.


<a id="3d-action-game"></a>

### 3D action game

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/3D%20action.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/3D%20action.png" alt="Game framework отримує дані від апаратного забезпечення й надсилає подію до бізнес-логіки, яка оновлює кілька ігрових об'єктів. Нарешті framework надсилає оновлення до апаратного забезпечення." loading="lazy" width=100%/>
</a>
</div>

Ігри з 3D-графікою часто обходять [настільне середовище](https://en.wikipedia.org/wiki/Desktop_environment) операційної системи хоста і звертаються до нижчих апаратних драйверів, щоб досягти тонкого контролю й кращої продуктивності\. Такі застосунки, хоч і вдають із себе інтерактивне програмне забезпечення, кероване користувацьким вводом, сильно нагадують системи керування, бо опитують апаратне забезпечення з фіксованою частотою \(частотою кадрів гри\)\.

<a id="sql-database"></a>

### SQL database

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/Database.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/Database.png" alt="Внутрішній устрій бази даних із такими групами компонентів: session, parser, task, metadata manager і tables." loading="lazy" width=100%/>
</a>
</div>

SQL-бази даних підтримують кілька типів користувацьких команд:

- [*Data definition*](https://en.wikipedia.org/wiki/Data_definition_language) і [*data control*](https://en.wikipedia.org/wiki/Data_control_language) *languages* \(*DDL* / *DCL*\) керують метаданими бази даних: визначеннями таблиць і дозволами користувачів відповідно\.
- [*Data manipulation*](https://en.wikipedia.org/wiki/Data_manipulation_language) і [*data query*](https://en.wikipedia.org/wiki/Data_query_language) *languages* \(*DML* / *DQL*\) записують у таблиці й читають із них\.
- [*Procedural language*](https://neon.tech/postgresql/postgresql-plpgsql/introduction-to-postgresql-stored-procedures) \(*PL*\) програмує визначені користувачем функції \(*stored procedures*\)\.


Кожен тип команди обробляється по-своєму:

- Коли parser розпізнає DDL- або DCL-запит, він викликає відповідний метод, що читає або змінює метадані\. Якщо таблицю потрібно змінити, дія або заблокує таблицю на час операції, або потребуватиме складного workaround, щоб дозволити іншим сесіям звертатися до таблиці, поки її реструктуризують\.
- DML- або DQL-ввід компілюється в дерево елементарних операцій \(читання, умови, joins тощо\), яке потім передається *query optimizer* для перестановки в лінійну послідовність операцій, що враховує розміри таблиць і типи індексів\. Виконання отриманого *pipeline* залежить від його типу:
  - Оскільки *query* \(DQL\) нічого не змінює, він лише [резервує віртуальний *snapshot*](https://en.wikipedia.org/wiki/Multiversion_concurrency_control) поточного стану таблиць, запускає скомпільований pipeline на *snapshot* \(імовірно, це займає певний час\), потоково передає вивід клієнтові й, нарешті, звільняє snapshot\.
  - *Commands* \(*DML*\) змінюють дані, тому включають кілька додаткових кроків\. Snapshot також виділяється, але тепер він доступний для запису і зберігає всі зміни бази даних, які робить pipeline команди\. Кожна зміна також записується в [*Write\-Ahead Log*](https://en.wikipedia.org/wiki/Write-ahead_logging) \(*WAL*\) [*buffer*](https://stackoverflow.com/questions/39879754/wal-buffers-fills-before-the-transaction-commits)\. Коли pipeline або transaction-обгортка завершується, рушій бази даних перевіряє, що дані, змінені у snapshot, досі не змінені в головній базі даних\. У разі конфлікту snapshot і WAL buffer відкидаються, новий snapshot виділяється поверх конфліктних змін у головному сховищі, і команда застосовується повторно\. Щойно конфліктів немає, WAL buffer flush-иться у *WAL file*, який є єдиним джерелом істини для відновлення бази даних після збою\. Після цього зміни зі snapshot інтегруються в головне сховище даних, позначаючи всі оновлені структури даних як *dirty*\. Snapshot і WAL buffer звільняються, команда повертає користувачеві кількість змінених рядків, а інший фоновий потік ліниво flush-ить брудні дані у файлову систему або мережеве сховище\.


*Snapshotting* \([MVCC](https://en.wikipedia.org/wiki/Multiversion_concurrency_control)\) дозволяє довготривалим запитам \([OLAP](https://en.wikipedia.org/wiki/Online_analytical_processing)\) повертати узгоджені дані \(без повідомлення про будь-які конкурентні зміни від команд\), а командам \([OLTP](https://en.wikipedia.org/wiki/Online_transaction_processing)\) — commit-итися [без потреби блокувати](https://en.wikipedia.org/wiki/Optimistic_concurrency_control) записи бази даних\.

- PL-запити ідентифікуються за ключовими словами й пересилаються до PL-специфічного парсера, який перевіряє їхній синтаксис, компілює визначені користувачем функції в певний псевдокод і зберігає їх для подальшого використання запитами або командами\.


Тут ми маємо:

- Динамічно створювані *streaming pipelines*, що представляють DQL- і DML-запити\.
- Сильну опору на parsers і compilers, як в *обчислювальному* програмному забезпеченні\.
- Довготривалий головний застосунок, який працює з багатьма користувацькими запитами, що часто мають виконуватися швидко, як в *інтерактивних* застосунках\.


\[[DDIA](<Books referenced#ddia>)\] присвячена реалізації баз даних, які справді значно складніші й різноманітніші за те, що я описав вище\.

<a id="summary"></a>

## Підсумок

Ми можемо розрізнити чотири типи систем, що відрізняються цілями, архітектурою й кодом:

- *Керування* — наглядає за апаратним забезпеченням і має реагувати з надзвичайно малою затримкою\. Воно ніколи не блокується й покладається на модель системи в пам'яті, якою керує\.
- *Інтерактивні* — працюють із користувачами, мають обробляти їхні дії й надавати зворотний зв'язок майже в реальному часі\. Їхній user-facing шар зазвичай відокремлений від головної логіки\.
- *Streaming* — обробляє нудні послідовності елементів даних\. Такі системи зазвичай збираються з single-purpose компонентів\.
- *Обчислювальні* — виконують довготривале обчислення\. Вони парсять користувацький ввід, щоб зрозуміти задачу, потім занурюються в свій engine, щоб виконати її, і нарешті виводять результат\.


Складне реальне програмне забезпечення зазвичай поєднує два або три з цих підходів\.

| \<\< [Сили, асинхронність і розподіленість](<Forces, asynchronicity, and distribution>) | ^ [Основи архітектури програмного забезпечення](<Foundations of software architecture>) ^ | [Організація комунікації](<Arranging communication>) \>\> |
| --- | --- | --- |
