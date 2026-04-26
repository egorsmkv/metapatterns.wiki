<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Layers.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Layers.png" alt="Діаграма для Layered Architecture у координатах абстрактності, піддоменів і шардингу." loading="lazy" width=100%/>
</a>
</div>

*Ще один шар непрямості\.* Не змішуйте бізнес\-логіку з деталями реалізації\.

<ins>Відомий як:</ins> Layers \[[POSA1](<Books referenced#posa1>), [POSA4](<Books referenced#posa4>)\], Layered Architecture \[[SAP](<Books referenced#sap>), [FSA](<Books referenced#fsa>), [LDDD](<Books referenced#lddd>)\], Multitier Architecture і N\-tier Architecture \[[LDDD](<Books referenced#lddd>)\]\.

<ins>Структура:</ins> компонент на кожен рівень абстрактності\.

<ins>Тип:</ins> топологія системи, реалізація\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Швидкий старт розробки | Швидко деградує зі зростанням проєкту |
| Просте налагодження | Важко розробляти більш ніж кількома командами |
| Добра продуктивність | Не розв'язує конфлікти сил між піддоменами |
| Команди розробки можуть спеціалізуватися | Не підтримує агресивні оптимізації |
| Бізнес\-логіка інкапсульована |  |
| Дає змогу розв'язувати конфліктні сили |  |
| Розгортання на виділеному обладнанні |  |
| Шари без бізнес\-логіки придатні для повторного використання |  |

<ins>Посилання:</ins> \[[POSA1](<Books referenced#posa1>)\] і \[[FSA](<Books referenced#fsa>)\] докладно обговорюють шарове програмне забезпечення; \[[DDD](<Books referenced#ddd>)\] просуває шаровий стиль; більшість архітектур у Herberto Graça [Software Architecture Chronicles](https://herbertograca.com/2017/07/03/the-software-architecture-chronicles/) є шаровими\. У Wiki є доволі [добра стаття](https://en.wikipedia.org/wiki/Multitier_architecture)\.

Шарування системи створює інтерфейси між її рівнями абстрактності \(високорівневими [сценаріями використання](#application-use-cases-or-integration), нижчорівневою [доменною логікою](#domain-business-rules-or-model), інфраструктурою\), водночас зберігаючи монолітну згуртованість усередині кожного рівня\. Це дає і просте налагодження всередині кожного окремого шару \(не потрібно стрибати в іншу мову програмування або заново під'єднувати налагоджувач до віддаленого сервера\), і достатню гнучкість для виділеної команди, інструментів, розгортання й політик масштабування для кожного\. Хоча шаровий код трохи кращий за [*Monolith*](<Monolith>) завдяки розділенню відповідальностей, один із верхніх шарів \(бізнес\-логіки\) усе одно може вирости надто великим для ефективної розробки\.

Поділ системи на шари схильний розв'язувати конфлікти сил між її абстрактними й оптимізованими частинами: бізнес\-логіка верхнього рівня швидко змінюється й не потребує великої оптимізації \(бо її методи викликають нечасто\), тож її можна писати високорівневою мовою програмування\. Натомість інфраструктура, яку викликають тисячі разів на секунду, має стабільні робочі процеси, але повинна бути ретельно оптимізована й надзвичайно добре протестована\.

Багато патернів мають один або кілька шарів, поділених за піддоменами, що дає шар *сервісів*\. Це не створює штрафів, доки сервіси повністю незалежні \(початковий шар мав нульову зв'язність між піддоменами\), що трапляється, якщо кожен із них працює з окремою підмножиною запитів \(як у [*Backends for Frontends*](<Backends for Frontends (BFF)>)\) або хореографованим верхнім шаром \(як у [*Polyglot Persistence*](<Polyglot Persistence>), [*Hexagonal Architecture*](<Hexagonal Architecture>) або [*Hierarchy*](<Hierarchy>)\), що фактично зводиться до тих самих “окремих підмножин підзапитів”\. Однак якщо сервіси, що утворюють шар, мають взаємодіяти між собою, ви одразу отримуєте весь набір проблем із налагодженням, спільним використанням даних і продуктивністю, характерний для архітектури [*Services*](<Services>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Misc/Layers%20of%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Misc/Layers%20of%20Services.png" alt="Діаграми Backends for Frontends і Services з Polyglot Persistence." loading="lazy" width=100%/>
</a>
</div>

> Завдяки суттєвим перевагам, малим недолікам і багатьом еволюціям, які він підтримує, *Layers* став типовою архітектурою для початку нових проєктів\.

### Продуктивність

Продуктивність шарової системи формується двома чинниками:

- Комунікація між шарами повільніша, ніж усередині шару\. Компоненти шару можуть напряму звертатися до даних один одного, тоді як доступ до іншого шару залучає трансформацію даних \(бо інтерфейси зазвичай працюють з узагальненими структурами даних\), серіалізацію і часто IPC або мережеву взаємодію\.
- Частота й гранулярність подій або дій зростає, коли ми рухаємося від верхніх, більш абстрактних шарів до нижчорівневих компонентів, що взаємодіють з OS або обладнанням\.


> Ідеальний компонент має бути замінним і придатним для повторного використання\. Щойно компонент виставляє в інтерфейсі деталі своєї реалізації, як\-от робочі процеси або типи даних, він стає несумісним з іншими можливими реалізаціями, а його інтерфейс може зазнати значних змін із розвитком внутрішності компонента\. Тому добре поводжені компоненти зазвичай мають інтерфейси, описані найзагальнішими термінами, що потребує перетворення вхідних даних у внутрішні формати й тим самим штрафує продуктивність\.

Є кілька оптимізацій, щоб пропускати міжшарові виклики:

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layers-caching.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layers-caching.png" alt="Кешування останнього відомого стану системи в її найвищому шарі." loading="lazy" width=100%/>
</a>
</div>

*Кешування*: верхній шар схильний *моделювати* \(кешувати останній відомий стан\) шари під ним\. Так він може поводитися так, ніби знає стан усієї системи, не запитуючи фактичний стан обладнання під усіма шарами\. Такий підхід універсальний для [*керівного програмного забезпечення*](<Four kinds of software#control-real-time-hardware-input>)\. Наприклад, набір для моніторингу мережі показує останній відомий стан усіх компонентів, за якими спостерігає, не запитуючи їх фактично: він підписаний на сповіщення і пам'ятає, що кожен пристрій повідомляв раніше\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layers-aggregation.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layers-aggregation.png" alt="Агрегація подій від обладнання найнижчим шаром шарової системи." loading="lazy" width=100%/>
</a>
</div>

*Агрегація*: нижній шар збирає кілька подій перед повідомленням шару над ним, щоб не бути надто балакучим\. Приклад — [IIoT](https://en.wikipedia.org/wiki/Industrial_internet_of_things) польовий шлюз, який збирає дані з усіх датчиків у будівлі й надсилає їх одним звітом на сервер\. Або передавання даних мережею, де нижчорівневий драйвер збирає кілька пакетів даних від обладнання й надсилає підтвердження для кожного, чекаючи завершення дейтаграми або передавання файлу\. Він повідомляє клієнта лише один раз, коли всі дані зібрані й цілісність підтверджено\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layers-batching.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layers-batching.png" alt="Надсилання пакетних команд аж до найнижчого шару системи." loading="lazy" width=100%/>
</a>
</div>

*Пакетування*: верхній шар формує чергу команд і надсилає її як одну задачу до шару під ним\. Це трапляється в драйверах для складного нижчорівневого обладнання, як принтери, або в доступі до бази даних як *stored procedures*\. \[[POSA4](<Books referenced#posa4>)\] описує цей підхід як патерни *Combined Method*, *Enumeration Method* і *Batch Method*\. Мови програмування й фреймворки можуть реалізувати *foreach* і *map/reduce*, що дозволяють одній команді працювати з кількома порціями даних\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layers-injection.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Layers-injection.png" alt="Перенесення частини бізнес-логіки з найвищого шару до найнижчого шару системи." loading="lazy" width=100%/>
</a>
</div>

*Ін'єкція стратегії*: верхній шар встановлює обробник подій \(hook або [*Ambassador Plugin*](<Plugins#ambassador-plugin-logic-extension>)\) у нижній шар\. Мета hook — виконувати базове попереднє оброблення, фільтрування, агрегацію й ухвалення рішень, щоб обробляти більшість подій автономно, ескалюючи до верхнього шару лише виняткові або важливі випадки\. Це може допомогти в критичних до часу доменах, таких як високочастотна торгівля\.

Шари можна масштабувати незалежно, як [показують](<Forces, asynchronicity, and distribution#distribution>) поширені вебзастосунки, що складаються з дуже масштабованого й ресурсомісткого фронтенду, частково масштабованого бекенду і немасштабованого шару даних\. Інший приклад — OS \(нижній шар\), що запускає кілька користувацьких застосунків \(верхній шар\)\.

### Залежності

Зазвичай верхній шар залежить від *API* \(application programming interface\) шару безпосередньо під ним\. Це має сенс, бо чим нижчий шар, тим стабільніший він зазвичай: користувацьке програмне забезпечення оновлюється щодня або щотижня, тоді як драйвери обладнання можуть не змінюватися роками\. Оскільки кожне оновлення компонента може дестабілізувати інші компоненти, які від нього залежать, значно краще, щоб компонент, який швидко розвивається, залежав від інших, а не навпаки\.

Деякі домени, включно з вбудованими системами й телекомунікаціями, потребують поліморфних нижчих шарів, бо працюють із різним обладнанням або протоколами комунікації\. У такому разі верхній шар \(наприклад ядро OS\) визначає *service provider interface* \(*SPI*\), який реалізує кожен варіант нижнього шару \(наприклад драйвер пристрою\)\. Це дозволяє одній реалізації верхнього шару бути сумісною з будь\-яким підкласом нижнього шару\. Такий підхід уможливлює [*Plugins*](<Plugins>), [*Microkernel*](<Microkernel>) і [*Hexagonal Architecture*](<Hexagonal Architecture>)\.

Також може бути шар [*Adapter*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) між SPI вашої системи й зовнішнім API\. Його називають *Anticorruption Layer* \[[DDD](<Books referenced#ddd>)\], [*Database Abstraction Layer*](https://en.wikipedia.org/wiki/Database_abstraction_layer) / *Database Access Layer* \[[POSA4](<Books referenced#posa4>)\] / *Data Mapper* \[[PEAA](<Books referenced#peaa>)\], *OS Abstraction Layer* або *Platform Abstraction Layer / Hardware Abstraction Layer*, залежно від того, який компонент він адаптує\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Layers-1.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Layers-1.png" alt="Окремі шари можуть залежати від API інших шарів, SPI або обох. В останньому випадку шар між SPI і API є адаптером." loading="lazy" width=89%/>
</a>
</div>

Шар може бути *closed* \(*strict*\) або *open* \(*relaxed*\)\. Шар над закритим шаром залежить лише від закритого шару безпосередньо під ним: він не бачить крізь нього\. І навпаки, шар над відкритим шаром залежить і від відкритого шару, і від шару під ним\. Відкритий шар прозорий\. Це допомагає тримати шар, який інкапсулює один або два піддомени, малим: якби такий шар був закритим, йому довелося б копіювати значну частину інтерфейсу шару під ним лише для передавання вхідних запитів, які він не обробляє\. Оптимізація відкритого шару має ціну: команда, що працює над шаром над відкритим шаром, має вивчити два API, які можуть мати несумісну термінологію\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Layers-2.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Layers-2.png" alt="Залежності для відкритих і закритих шарів." loading="lazy" width=93%/>
</a>
</div>

Якщо вам колись потрібно *масштабувати* \(запустити кілька екземплярів\) шар, ви можете помітити, що шар, який надсилає запити, природно підтримує кілька екземплярів: адреса екземпляра додається до кожного запиту, щоб цільовий шар знав, куди надіслати відповідь\. З іншого боку, якщо є кілька екземплярів шару, який ви викликаєте, потрібен різновид [*Load Balancer*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>), щоб розподіляти запити між екземплярами\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Layers-3.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Layers-3.png" alt="Load balancer допомагає напряму звертатися до кількох екземплярів шару під ним." loading="lazy" width=93%/>
</a>
</div>

### Застосовність

*Layers* <ins>добре підходять</ins> для:

- *Малих і середніх проєктів\.* Відокремлення бізнес\-логіки від нижчорівневого коду має бути достатнім, щоб комфортно працювати з кодовими базами до 100 000 рядків\.
- *Спеціалізованих команд*\. Можна мати команду на шар: одні люди, сильні в оптимізації, працюють над високонавантаженою інфраструктурою, інші спілкуються з клієнтами і пишуть бізнес\-логіку\.
- *Розгортання на спеціальному обладнанні\.* Екземпляри фронтенду працюють на клієнтських пристроях, бекенд потребує багато RAM, шар даних вимагає великого HDD і захисту\. Немає способу об'єднати їх в один узагальнений компонент\.
- *Гнучкого масштабування\.* Звично мати сотні або тисячі екземплярів фронтенду, які обслуговуються кількома процесами бекенду, що використовують одну базу даних\.
- *Систем реального часу\.* Компоненти обладнання й мережеві події часто потребують, щоб програмне забезпечення відповідало в межах заданого часового обмеження\. Це досяжно через відокремлення критичного до часу коду від обчислень зі звичайним пріоритетом\. Див\. [*Hexagonal Architecture*](<Hexagonal Architecture>) і [*Microkernel*](<Microkernel>) для кращих рішень\.


*Layers* <ins>погані</ins> для:

- *Великих проєктів\.* Ви все одно ввійдете в *монолітне пекло* \[[MP](<Books referenced#mp>)\], якщо досягнете 1 000 000 рядків коду\.
- *Ухвалення рішень із малою затримкою*\. Якщо бізнес\-логіка має застосовуватися в реальному часі, ви не можете терпіти додаткову затримку, спричинену міжшаровою комунікацією\.


### Зв'язки

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Layers.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Layers.png" alt="Поділ шару на сервіси і поділ сервісу на шари." loading="lazy" width=100%/>
</a>
</div>

*Layers*:

- Можна застосувати до внутрішності будь\-якого модуля; наприклад, шарування [*Services*](<Services>) дає [*Layered Services*](<Layered Services>)\.
- Можна змінити через [*Plugins*](<Plugins>) або розширити [*Proxy*](<Proxy>), [*Orchestrator*](<Orchestrator>) та/або [*Shared Repository*](<Shared Repository>), щоб утворити додатковий шар\.
- Можна реалізувати через [*Services*](<Services>), отримавши шари сервісів, наявні в [*Sandwich*](<Sandwich>), [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>), [*Backends for Frontends*](<Backends for Frontends (BFF)>) або [*Polyglot Persistence*](<Polyglot Persistence>)\.
- Може бути тісно пов'язаний із [*Hexagonal Architecture*](<Hexagonal Architecture>) або похідною [*Separated Presentation*](<Hexagonal Architecture#upper-half-separated-presentation-open-host-service>)\.
- Шар часто служить як [*Proxy*](<Proxy>), [*Orchestrator*](<Orchestrator>) та/або [*\(Shared\) Repository*](<Shared Repository>)\.


## Варіанти за ізоляцією

Є [кілька ступенів](<Forces, asynchronicity, and distribution>) ізоляції шарів між неструктурованим [*Monolith*](<Monolith>) і розподіленими *Tiers*\. Усі вони широко використовуються на практиці: кожен крок додає свої специфічні переваги й недоліки до попередніх етапів, аж доки в якийсь момент не стане розумніше відмовитися від наступної угоди, бо її мінуси надто незручні\.

### Синхронні шари, Layered Monolith

Спочатку ви відокремлюєте високорівневу логіку від нижчорівневих деталей реалізації\. Потім малюєте інтерфейси між ними\. Шари все ще викликатимуть один одного напряму, але код принаймні впорядковано в певну структуру, і тепер можна залучити дві\-три виділені команди, по одній на шар\. Ціна низька: новостворені інтерфейси заважатимуть агресивній оптимізації продуктивності\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Структурований код | Втрачені можливості оптимізації |
| Дві або три команди |  |

### Асинхронні шари

Наступним кроком можна ізолювати потоки виконання і шари даних\. Шари комунікуватимуть лише через повідомлення всередині процесу, які повільніші за прямі виклики і важчі для налагодження, але тепер кожен шар може працювати у власному темпі — необхідна умова для інтерактивних систем\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Структурований код | Немає можливостей оптимізації |
| Дві або три команди | Деякі труднощі з налагодженням |
| Шари можуть відрізнятися затримкою |  |

### Процес на кожен шар

Далі можна запустити кожен шар в окремому процесі\. Потрібно спроєктувати ефективний спосіб комунікації між ними, але тепер шари можуть відрізнятися технологіями, захистом, частотою розгортання і навіть стабільністю: збій одного шару не впливає на інші\. Крім того, можна масштабувати кожен шар, щоб краще використати доступні ядра CPU\. Однак доведеться заплатити ще важчим налагодженням, нижчою продуктивністю й потребою подбати про відновлення після помилок, бо якщо один компонент падає, інші ймовірно лишаться в неузгодженому стані\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Структурований код | Немає можливостей оптимізації |
| Дві або три команди | Проблемне налагодження |
| Шари можуть відрізнятися затримкою | Деякий штраф продуктивності |
| Шари можуть відрізнятися технологіями | Потрібно вирішити відновлення після помилок |
| Шари розгортаються незалежно |  |
| Ізоляція захисту програмного забезпечення |  |
| Ізоляція відмов програмного забезпечення |  |
| Обмежена масштабованість |  |

### Розподілені рівні

Нарешті, можна відокремити обладнання, на якому працюють процеси, повністю перейшовши до розподіленості\. Це дає змогу точно налаштовувати конфігурацію системи, запускати частини системи близько до клієнтів і фізично ізолювати найзахищеніші компоненти, а масштабованість буде обмежена лише бюджетом\. Ціна — затримка і досвід налагодження\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Структурований код | Немає можливостей оптимізації |
| Дві або три команди | Ще гірше налагодження |
| Шари можуть відрізнятися затримкою | Чіткий штраф продуктивності |
| Шари можуть відрізнятися технологіями | Потрібно вирішити відновлення після помилок |
| Шари розгортаються незалежно |  |
| Повна ізоляція захисту |  |
| Повна ізоляція відмов |  |
| Повна масштабованість |  |
| Шари відрізняються конфігурацією обладнання |  |
| Розгортання близько до клієнтів |  |

## Варіанти ролей шару

Хоча структура кожної програмної системи унікальна, є спільний набір ролей або функцій, які має покривати її код\. Загальновідомо, що шматок коду має [*робити щось одне і робити це добре*](https://en.wikipedia.org/wiki/Unix_philosophy#Do_One_Thing_and_Do_It_Well), тому код, написаний для підтримки одного виду функціональності, схильний триматися разом і зрештою опинятися у виділеному шарі системи\. Це також допомагає командам спеціалізуватися й тримає їхнє когнітивне навантаження низьким, обмежуючи обсяг коду, з яким вони працюють, що забезпечує високу продуктивність\.

Цій ясності дизайну, яка розділяє технічно різні частини, протистоїть набір прагматичних [*сил*](<Forces, asynchronicity, and distribution#requirements-and-forces>), які змушують тримати код разом:

- Продуктивність легко оптимізувати всередині компонента, тоді як будь\-яка комунікація між компонентами, ймовірно, буде значно повільнішою\.
- Якщо багато різних робочих процесів проходять через набір компонентів, цим компонентам потрібні великі інтерфейси, які потребують значних зусиль для проєктування, реалізації й підтримки\. Ви можете витрачати більше часу на підтримку ідеальної архітектури, ніж на написання бізнес\-логіки, яка заробляє гроші компанії\.
- Чим більше компонентів, тим важче їх розгортати й підтримувати узгодженими, не кажучи про відновлення після помилок\. Крім того, зі зростанням кількості системних компонентів загальна картина стає невловимою, і скоро не залишається нікого, хто знає, як змінити систему за потреби\.


Балансування [згуртовувачів і роз'єднувачів](<Cohesers and decouplers>), наведених вище, дає грубозернисті системні компоненти, кожен із яких покриває кілька аспектів; деякі реальні композиції показано в [розділі прикладів](#examples) далі\. Але спершу потрібно побачити, які ролі може містити системний шар:

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Layer%20Roles.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Layer%20Roles.png" alt="Стек шарів: клієнт або користувач, інтерфейс, застосунок, домен, узагальнений код, комунікація, дані, операційна система й обладнання." loading="lazy" width=100%/>
</a>
</div>

### Інтерфейс \(API або UI\)

Якщо система обслуговує людину або віддалене клієнтське програмне забезпечення, у ній є частина, звана *інтерфейсом*, що займається комунікацією й перекладом між внутрішньою моделлю даних системи та моделлю, зручною для клієнтів\.

Оскільки *інтерфейс* представляє систему її клієнтам, він за визначенням є різновидом [*Proxy*](<Proxy>) \[[GoF](<Books referenced#gof>)\]\. Якщо клієнт — інша програмна система, *інтерфейс* називають *Application Programming Interface* \(*API*\) і, ймовірно, реалізують як [*Gateway*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), який отримує повідомлення через добре відомий протокол, перевіряє його коректність і автентичність відправника, а корисне навантаження повідомлення пересилає до шару нижче\. У більшості випадків він також надсилає відповіді й повідомлення\-сповіщення, виконуючи зворотні задачі: переклад із внутрішнього формату даних системи у щось зручніше для клієнтів і надсилання отриманого повідомлення через мережевий протокол\.

Коли система взаємодіє з людиною, вона виставляє інший вид *інтерфейсу* — [*Human\-Machine Interface* \(*HMI*\) або *User Interface* \(*UI*\)](<Proxy#user-interface-presentation-layer-separated-presentation-command-line-interface-cli-graphical-user-interface-gui-frontend-human-machine-interface-hmi-man-machine-interface-mmi-operator-interface>)\. Основи його дії подібні до описаної вище взаємодії між програмними системами, за винятком того, що люди віддають перевагу візуальній або текстовій інформації замість високоструктурованого інтернет\-протоколу\.

Ще один, менш поширений вид інтерфейсу називається *Service Provider Interface* \(*SPI*\)\. Його оголошує система, що покладається на зовнішній компонент, а реалізують автори цього компонента, щоб зробити його під'єднуваним до системи\. *SPI* використовують у топологіях [*Plugins*](<Plugins>) і [*Microkernel*](<Microkernel>), де драйвери пристроїв — найвідоміший приклад під'єднуваних компонентів\.

Інші види *Proxies* адаптують систему до чужих інтерфейсів:

- [*Anticorruption Layer* або *Open Host Service*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) перекладає між двома програмними підсистемами, щоб послабити залежності між ними\.
- [*Hardware Abstraction Layer* або *Operating System Abstraction Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) стоїть між системою та підлеглим обладнанням або OS відповідно, щоб зробити систему переносною\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Interface%20-%20Kinds.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Interface%20-%20Kinds.png" alt="Сервіс, обгорнутий gateway з API, user interface, Anticorruption Layer, plugin і Open Host Service з Published Language." loading="lazy" width=100%/>
</a>
</div>

*Proxy*, що реалізує *інтерфейс*, може жити у виділеному шарі \(і може бути кілька *Proxies*, поставлених один за одним, наприклад *Gateway* за [*Firewall*](<Proxy#firewall-api-rate-limiter-api-throttling>)\) або бути об'єднаним із сусіднім шаром: наприклад, [*API Gateway*](<Proxy#api-gateway>) виконує ролі і *інтерфейсу*, і [*застосунку*](#application-use-cases-or-integration)\.

Шар інтерфейсу може містити кілька компонентів \(сервісів, модулів або високорівневих класів\), коли система під ним підтримує кілька видів клієнтів: банк, імовірно, надає вебінтерфейс, мобільний застосунок і кінцеву точку SWIFT\. Див\. [*Backends for Frontends*](<Backends for Frontends (BFF)>) для детального опису\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Interface%20-%20Derived.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Interface%20-%20Derived.png" alt="Діаграми API Gateway і Backends for Frontends." loading="lazy" width=100%/>
</a>
</div>

### Застосунок \(сценарії використання або інтеграція\)

*Застосунок* визначає, *що* робить система\. Якщо вона звернена до клієнтів, *застосунок* виконує команди клієнта, звані *сценаріями використання*, через ланцюжки викликів до своєї [*моделі*](#domain-business-rules-or-model), яка знає, *як* виконувати прості дії — будівельні блоки, з яких складається сценарій використання\.

Наприклад, щоб переказати гроші між рахунками, *застосунок* просить *модель*:

- Перевірити, що клієнт є власником рахунку, з якого списують кошти\.
- Обчислити комісію банку за переказ\.
- Відняти суму переказу й комісію з рахунку клієнта\.
- Додати комісію на рахунок банку\.
- Повідомити банк отримувача, щоб він додав переказану суму на цільовий рахунок\.


Він також відповідає за роботу з будь\-якою помилкою, що може виникнути в процесі\. Наприклад, якщо цільовий рахунок не існує або заблокований, *застосунок* має і повернути кошти клієнту, і повернути змістовне повідомлення про помилку бажаною мовою клієнта\.

Інше програмне забезпечення, зване [*керівними системами*](<Four kinds of software#control-real-time-hardware-input>), пишуть для нагляду за обладнанням або програмними сутностями\. У такому разі немає клієнтських запитів або сценаріїв використання; натомість система реагує на сигнали від керованих компонентів\. Саме шар застосунку відповідає за поведінку системи: якщо датчик диму виявляє пожежу, застосунок наказує сигналізації звучати\. Цю роль називають *інтеграцією*: система діє як живий організм, усі частини якого впорядковано рухаються у відповідь на стимул, сприйнятий органом чуття\.

Коли застосунок живе у виділеному шарі, його називають [*Orchestrator*](<Orchestrator>)\. Як і шар [*інтерфейсу*](#interface-api-or-ui), шар *застосунку* може містити кілька компонентів: банк, імовірно, матиме окремі застосунки для клієнтів і менеджерів\. Відповідний патерн також називається [*Backends for Frontends*](<Backends for Frontends (BFF)>) \(у цій топології між [*Proxies*](<Proxy>) і *Orchestrators* мало відмінностей\)\.

Деякі системи не мають ролі *застосунку*: вони структуровані як [*Pipelines*](<Pipeline>), тож усе, що входить з одного кінця системи, проходить через усі її компоненти й виходить, перетравлене, з іншого\. У такому разі саме структура системи — зв'язки між компонентами — керує порядком подій\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Application%20-%20Derived.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Application%20-%20Derived.png" alt="Backends for Frontends між gateway і монолітним сервісом; pipeline з логікою сценарію використання, жорстко вбудованою у зв'язки графа." loading="lazy" width=100%/>
</a>
</div>

### Domain \(business rules or model\)

Шар *Domain* *моделює* реальну систему, якою ваше програмне забезпечення керує або яку емулює\. Він містить правила, що описують, *як* робити все, що можуть хотіти клієнти, або *як* має працювати обладнання, яким ви керуєте\.

Повертаючись до банківського прикладу, шар *domain* може:

- Знайти, чи рахунок дійсний і хто ним володіє\.
- Обчислити комісію\.
- Додати гроші на рахунок або відняти їх\.
- Переказати гроші до іншого банку\.


І має кілька прихованих прийомів, щоб гарантувати, що нічого з того, що він робить із грошима, не буде втрачено, навіть якщо мережа від'єднається або обладнання, на якому він працює, відмовить\.

У більшості випадків шар *domain* найбільший; саме він робить програмне забезпечення цінним для бізнесу, бо фактично *робить* те, заради чого існує програмне забезпечення\. Це також [єдиний шар, у якому OOP\-класи можуть моделювати реальні сутності](http://tedfelix.com/software/jacobson1992.html)\.

Як найбільший шар, *domain* першим поділяють:

- Найпоширеніший спосіб — розділити його на *піддомени*, слабко зв'язані підмножини функціональності системи, що дає [*Services*](<Services>) \(коли інші шари фрагментовані вздовж тих самих ліній або репліковані між компонентами піддоменів\) або [*Sandwich*](<Sandwich>)\.
- Рідкісні випадки дозволяють [*ієрархічну* декомпозицію](<Hierarchy>), де більшість компонентів змішує ролі [*застосунку*](#application-use-cases-or-integration) і *domain*\.
- Нарешті, можна використовувати окремі *моделі* для внесення змін \(виконання *команд*\) і для аналітики \(виконання *запитів*\), що породжує [*Command Query Responsibility Segregation* \(*CQRS*\)](<Layered Services#command-query-responsibility-segregation-cqrs>)\. Це має сенс, бо команда зазвичай залучає багато полів одного запису \(рядка бази даних\), тоді як запит проходить вибраними рядками всіх записів; вони відрізняються тим, як отримують і обробляють дані\. Поширено мати запис, обгорнутий в OOP\-клас у моделі команд, тоді як модель запитів, якщо її не пропущено повністю, надає прямий доступ до бази даних\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Domain%20-%20Derived.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Domain%20-%20Derived.png" alt="Діаграми Services, Sandwich, Hierarchy і Command-Query Responsibility Segregation." loading="lazy" width=74%/>
</a>
</div>

### Узагальнений код \(бібліотеки й утиліти\)

*Узагальнений код* — це щось не пов'язане з вашим бізнесом, але все ж використане вашою логікою: алгоритм обходу графа, e\-mail\-сервер або навіть фреймворк комп'ютерного зору для виявлення дубльованих аватарів користувачів\.

У більшості випадків *узагальнений код* лишається разом із [кодом рівня *domain*](#domain-business-rules-or-model), який його викликає\. Однак коли шар *domain* поділяють на сервіси, з'являються [кілька варіантів](<Sharing functionality or data among services>):

- Якщо *узагальнений код* не спільний, він переходить у сервіс, який його використовує\. Див\. [*Services*](<Services>)\.
- Якщо його потрібно спільно використовувати, його можна:
  - Винести у виділений сервіс, як у [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>)\.
  - Реплікувати як [*Sidecar*](<Proxy#on-the-system-side-sidecar>), прикріплений до кожного екземпляра кожного сервісу, який його використовує\.
  - Скопіювати в кодові бази сервісів, щоб кожна команда могла змінювати його незалежно від інших команд — див\. *Separate Ways* у \[[DDD](<Books referenced#ddd>)\]\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Generic%20Code%20-%20Derived.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Generic%20Code%20-%20Derived.png" alt="Діаграми Services, Service-Oriented Architecture і Microservices із sidecars, з компонентами, що несуть узагальнений код, виділеними." loading="lazy" width=100%/>
</a>
</div>

### Комунікація \(middleware\)

Якщо система складається з кількох компонентів, їм потрібен спосіб комунікувати — від простих викликів методів усередині процесу до складного [протоколу розподіленого консенсусу](https://en.wikipedia.org/wiki/Paxos_(computer_science))\. *Комунікаційна інфраструктура*, якщо використовується послідовно по всій системі, утворює окремий віртуальний \(що поєднує окремо розгорнуті вузли\) системний шар, званий [*Middleware*](<Middleware>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Communication%20-%20Derived.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Communication%20-%20Derived.png" alt="Кілька екземплярів комунікаційної бібліотеки, представлених як віртуальний шар middleware." loading="lazy" width=100%/>
</a>
</div>

### Дані \(persistence\)

Більшість систем, крім найпростіших [*Pipelines*](<Pipeline>), мають стан: вони щось пам'ятають про своїх користувачів або середовище:

- Backend зазвичай *зберігає* корисні факти до *бази даних*, яка утворює виділений *шар збереження*\.
- [*Керівна система* реального часу](<Four kinds of software#control-real-time-hardware-input>) не має розкоші звертатися до чогось віддаленого, тому її стан вбудований у пам'ять у [шарі *domain*](#domain-business-rules-or-model)\.
- Складні розподілені фреймворки, що реалізують [*Actors*](<Services#actors>) або [*Space\-Based Architecture*](<Mesh#space-based-architecture>), тримають дані кожного сервісу в пам'яті цього сервісу для швидкого доступу і водночас записують усі зміни в постійне сховище даних для відновлення після відмов\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Data%20-%20Derived.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Data%20-%20Derived.png" alt="Діаграми трирівневої системи, ієрархічної керівної системи і Space-Based Architecture." loading="lazy" width=100%/>
</a>
</div>

Якщо *шар збереження* стає вузьким місцем продуктивності системи, що часто трапляється, одним із [ліків](<Shared Repository#evolutions>) є використання кількох спеціалізованих сховищ даних, що веде до [*Polyglot Persistence*](<Polyglot Persistence>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Data%20-%20Evolutions.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Data%20-%20Evolutions.png" alt="Сервіс із балансуванням навантаження над базою даних еволюціонує в моноліт із двома спеціалізованими базами даних або в безстановий сервіс із балансуванням навантаження над репліками бази даних з одним лідером." loading="lazy" width=100%/>
</a>
</div>

### Операційна система й обладнання

Ваше програмне забезпечення завжди працює на *обладнанні* і зазвичай покладається на *операційну систему* \(*OS*\) для доступу до файлів і мережі та керування пам'яттю\. Хоча багато сучасних бекендів не зважають на такі нижчорівневі деталі й опускають їх на діаграмах, вбудоване або системне програмне забезпечення напряму комунікує зі своєю *OS* або *обладнанням*, роблячи відповідні компоненти незамінними частинами топології\.

Інтеграція кількох частин *обладнання* в інтелектуально поведінкову систему зазвичай є тим, заради чого пишуть [*керівне програмне забезпечення*](<Four kinds of software#control-real-time-hardware-input>)\. Такі системи [часто дотримуються](<Four kinds of software#variants>) архітектур [*Pedestal*](<Hexagonal Architecture#pedestal>), [*Actors*](<Services#class-like-actors>) або [*Hierarchy*](<Hierarchy>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/Control%20-%20variants.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/4Kinds/Control%20-%20variants.png" alt="Діаграми керівних систем з такими архітектурами: монолітна, actors, Pedestal, ієрархічна." loading="lazy" width=100%/>
</a>
</div>

## Приклади

Поняття шарування здається настільки природним для нашого мислення, що більшість відомих архітектур шарові\. Не дивно, що є кілька підходів до призначення функціональних шарів і їхніх назв:

- [*ECB*](#entity-control-boundary-ecb-entity-boundary-control-ebc-boundary-control-entity-bce) розрізняє шар, звернений до клієнта, сценарії використання і доменну логіку\.
- [*DDD*](#domain-driven-design-ddd-layers) додає інфраструктурний шар\.
- [*Tiers*](#three-tier-architecture) — розподілені *Layers*, що зазвичай включають фронтенд, бекенд і базу даних\.
- [Шарування вбудованої системи](#embedded-systems) часто відповідає його ланцюгу постачання\.


### Entity\-Control\-Boundary \(ECB\), Entity\-Boundary\-Control \(EBC\), Boundary\-Control\-Entity \(BCE\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/ECB.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/ECB.png" alt="Шари boundary, control і entity." loading="lazy" width=100%/>
</a>
</div>

[*Entity\-Control\-Boundary*](https://en.wikipedia.org/wiki/Entity%E2%80%93control%E2%80%93boundary) \(*ECB*\) або інші комбінації цих слів \(*EBC* і *BCE*\) позначають систему з таких шарів:

- *Boundary* — шар, який [взаємодіє з *клієнтами* або *користувачами* системи](#interface-api-or-ui)\. Див\. [*Proxy*](<Proxy>)\.
- *Control* — шар, який [містить *сценарії використання*](#application-use-cases-or-integration): послідовності дій над внутрішністю системи, які потрібно виконати, щоб обробити клієнтський запит або відповісти на дію користувача\. Див\. [*Orchestrator*](<Orchestrator>)\.
- *Entity* — основна частина бізнес\-логіки й даних системи\.


Ближчий погляд на систему *ECB* може виявити дрібнозернистішу структуру, що нагадує [*Backends for Frontends*](<Backends for Frontends (BFF)>) або [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>), бо кожен шар складається з модулів або об'єктів:

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/ECB%20as%20SOA.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/ECB%20as%20SOA.png" alt="Шари boundary, control і entity, кожен поділений на кілька сервісів." loading="lazy" width=100%/>
</a>
</div>

### Domain\-Driven Design \(DDD\) Layers

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/DDD.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/DDD.png" alt="Чотири шари Domain-Driven Design: презентація, застосунок, домен та інфраструктура." loading="lazy" width=86%/>
</a>
</div>

\[[DDD](<Books referenced#ddd>)\], методологія для бекенд\-розробки масштабу підприємства, розширює більш узагальнений [*Entity\-Control\-Boundary*](#entity-control-boundary-ecb-entity-boundary-control-ebc-boundary-control-entity-bce) новим шаром *Infrastructure*, відповідальним за ролі [*комунікації*](#communication-middleware) і [*збереження*](#data-persistence), яких немає в більшості настільних застосунків\. Його шари називаються:

- *Presentation* \([*User Interface*](<Proxy#user-interface-presentation-layer-separated-presentation-command-line-interface-cli-graphical-user-interface-gui-frontend-human-machine-interface-hmi-man-machine-interface-mmi-operator-interface>)\) — компонент, звернений до користувача \(фронтенд, UI\)\. Він має швидко реагувати на введення користувача\. Див\. [*Separated Presentation*](<Hexagonal Architecture#upper-half-separated-presentation-open-host-service>)\.
- *Application* \([*Integration*](#application-use-cases-or-integration), *Service*\) — високорівневі сценарії, що будуються поверх API шару *domain*\. Його має бути легко змінювати й розгортати\. Див\. [*Orchestrator*](<Orchestrator>)\.
- *Domain* \([*Model*](#domain-business-rules-or-model), *Business Rules*\) — основна частина бізнес\-логіки середнього й низького рівнів\. Зазвичай має бути добре протестована й продуктивна\.
- *Infrastructure* \(*Utility*, *Data Access*\) — утилітарні компоненти без бізнес\-логіки\. Їхня стабільність і продуктивність критичні для бізнесу, але оновлення їхнього коду рідкісні\.


Наприклад, система онлайн\-банкінгу складається з:

- шару презентації, який є його фронтендом;
- прикладного шару, що реалізує послідовності кроків для платежу, переказу з картки на картку і перегляду історії транзакцій клієнта;
- доменного шару, який містить класи для різних видів карток і рахунків;
- інфраструктурного шару з базою даних і бібліотеками для шифрування та міжбанківської комунікації\.


Однак на практиці ви значно частіше зустрінете похідну [*DDD\-style Hexagonal Architecture*](<Hexagonal Architecture#ddd-style-hexagonal-architecture-onion-architecture-clean-architecture>), ніж оригінальні *DDD Layers*\.

### Three\-Tier Architecture

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Three-Tier.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Three-Tier.png" alt="Чотири екземпляри шару presentation звертаються до двох екземплярів шару logic, які звертаються до однієї бази даних." loading="lazy" width=100%/>
</a>
</div>

Тут фокус — на розподілі компонентів по неоднорідному обладнанню \(*Tiers*\):

- Рівень *Presentation* \([*Frontend*](<Proxy#user-interface-presentation-layer-separated-presentation-command-line-interface-cli-graphical-user-interface-gui-frontend-human-machine-interface-hmi-man-machine-interface-mmi-operator-interface>)\) — користувацький застосунок, що працює на обладнанні користувача\. Він дуже масштабований і чутливий до введення, але незахищений\.
- Рівень *Logic* \(*Backend*\) — бізнес\-логіка, розгорнута на боці постачальника сервісу\. Її масштабованість переважно обмежена виділеним фінансуванням, захист добрий, але затримка висока\.
- Рівень *Data* \(*Database*\) — постачальник сервісу бази даних, що працює на виділеному сервері\. Вона не масштабована, але дуже захищена\.


У цьому випадку поділ на шари розв'язує конфлікт між масштабованістю, затримкою, захистом і вартістю, як докладно обговорено в [розділі про розподіленість](<Forces, asynchronicity, and distribution#distribution>)\.

> *Tiers* не мапляться на *Layers* напряму\. Наприклад, бібліотека підтримки протоколу, яку використовують для комунікації між сервісами, належить до найнижчого \(інфраструктурного\) шару, але до середнього \(бекенд\) рівня\. Розбіжність коріниться в різній природі \([поглядів моделі *4\+1*](https://en.wikipedia.org/wiki/4%2B1_architectural_view_model)\) цих патернів: *Layers* показують логічну композицію системи, тоді як *Tiers* стосуються її фізичної структури \(розгортання\)\.

### Вбудовані системи

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Embedded.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Embedded.png" alt="Вбудована система з такими парами шарів: користувацький інтерфейс і людино-машинний інтерфейс, набір розробки програмного забезпечення і шар апаратної абстракції, прошивка й обладнання." loading="lazy" width=100%/>
</a>
</div>

Системи bare metal і micro\-OS, що працюють на бюджетних чипах, використовують іншу термінологію, не уніфіковану між доменами\. Узагальнений приклад містить:

- *Presentation* — рушій UI, який використовує *HMI*\. Він може бути сторонньою бібліотекою або входити до *SDK*\.
- [*Human\-Machine Interface*](<Proxy#user-interface-presentation-layer-separated-presentation-command-line-interface-cli-graphical-user-interface-gui-frontend-human-machine-interface-hmi-man-machine-interface-mmi-operator-interface>) \(*HMI*, також *MMI*\) — UI і високорівнева бізнес\-логіка для користувацьких сценаріїв, написані [реселером із доданою вартістю](https://en.wikipedia.org/wiki/Value-added_reseller)\.
- *Software Development Kit* \(*SDK*\) — бізнес\-логіка середнього рівня і драйвери пристроїв, написані [виробником оригінального обладнання](https://en.wikipedia.org/wiki/Original_equipment_manufacturer)\.
- [*Hardware Abstraction Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) \(*HAL*\) — нижчорівневий код, що абстрагує регістри обладнання для повторного використання коду між апаратними платформами\.
- *Firmware of Hardware Components* — зазвичай закритий бінарний код, наперед запрограмований у чипах виробниками чипів\.
- Саме *обладнання*\.


Варто зазначити, що в цьому підході шари утворюють тісно зв'язані пари\. Кожну пару реалізує окрема сторона ланцюга постачання, що є додатковою силою, яка формує систему в шари\.

Приклад такої системи можна знайти у старому мобільному телефоні або цифровій камері\.

## Еволюції

*Layers* мають недоліки, які можуть змусити систему еволюціонувати\. Нижче наведено підсумок таких еволюцій, а більше деталей можна знайти в [Додатку E](<Evolutions of architectures>)\.

### [Еволюції, що створюють більше шарів](<Evolutions of Layers that make more layers>)

Не всі шарові архітектури однаково шарові\. [*Monolith*](<Monolith>) із [*Proxy*](<Proxy>) або базою даних уже ступив у сферу *Layers*, але ще далекий від отримання всіх переваг\. Така система може продовжити рух кількома шляхами, які раніше [обговорювалися для *Monolith*](<Monolith#evolutions-to-layers>):

- Використання *бази даних* \(якщо ви її не використовуєте\) дає змогу покластися на ретельно оптимізовану найсучаснішу підсистему для оброблення й зберігання даних\.
- [*Proxies*](<Proxy>) — такі самі універсальні модулі, придатні для повторного використання, які можна додавати за потреби\.
- Реалізація [*Orchestrator*](<Orchestrator>) поверх системи може покращити досвід програмування і продуктивність під час виконання для клієнтів\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Layers.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Layers.png" alt="Діаграма викликів у шаровій системі. Один запит від клієнта перекладається Orchestrator на кілька викликів до нижчих шарів." loading="lazy" width=100%/>
</a>
</div>

Також поширено:

- Ділити бізнес\-логіку на два шари\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20in%20Two.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20in%20Two.png" alt="Backend поділено на шари application і domain." loading="lazy" width=100%/>
</a>
</div>

### [Еволюції, що допомагають великим проєктам](<Evolutions of Layers that help large projects>)

Головний недолік \(і водночас перевага\) *Layers* — значна або вся бізнес\-логіка тримається разом в одному чи двох компонентах\. Це дає просте налагодження й швидку розробку на початкових етапах, але сповільнює й ускладнює роботу зі зростанням проєкту \[[MP](<Books referenced#mp>)\]\. Єдиний спосіб для зростаючого проєкту вижити й продовжувати еволюціонувати з прийнятною швидкістю — поділити бізнес\-логіку на кілька менших, [а отже менш складних](<Modules and complexity>), компонентів, що відповідають піддоменам \(*обмеженим контекстам* \[[DDD](<Books referenced#ddd>)\]\)\. Є кілька варіантів, застосовність яких залежить від домену:

- У [*Sandwich*](<Sandwich>) середній шар з основною бізнес\-логікою ділиться на [*Services*](<Services>), лишаючи верхній [*Orchestrator*](<Orchestrator>) і нижні шари [*бази даних*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) недоторканими для майбутніх еволюцій\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20Domain%20to%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20Domain%20to%20Services.png" alt="Шар domain поділено на компоненти піддоменів, утворюючи Sandwich." loading="lazy" width=100%/>
</a>
</div>

- Іноді бізнес\-логіку можна представити як набір спрямованих графів, відомий як [*Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20to%20Event-Driven%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20to%20Event-Driven%20Architecture.png" alt="Backend поділено на pipeline." loading="lazy" width=100%/>
</a>
</div>

- Якщо вам пощастило, ваш домен утворює [*Top\-Down Hierarchy*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Hierarchy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Hierarchy.png" alt="Нижчі шари системи поділено, утворюючи ієрархію." loading="lazy" width=100%/>
</a>
</div>

### [Еволюції, що покращують продуктивність](<Evolutions of Layers to improve performance>)

Є кілька способів покращити продуктивність шарової системи\. Один ми вже [обговорили для *Shards*](<Shards#evolutions-that-share-data>):

- [*Space\-Based Architecture*](<Mesh#space-based-architecture>) розміщує базу даних і бізнес\-логіку разом та динамічно масштабує обидві\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Space-Based%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Space-Based%20Architecture.png" alt="База даних мігрує до Data Grid, утворюючи масштабовану Space-Based Architecture." loading="lazy" width=100%/>
</a>
</div>

Інші нові:

- Об'єднання кількох шарів покращує затримку, усуваючи накладні витрати комунікації\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Merge.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Merge.png" alt="Шари application і domain об'єднано." loading="lazy" width=100%/>
</a>
</div>

- [Масштабування](<Shards>) деяких шарів може покращити пропускну здатність\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers_%20Shard.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers_%20Shard.png" alt="Шари application і domain незалежно шардовані." loading="lazy" width=100%/>
</a>
</div>

- [*Polyglot Persistence*](<Polyglot Persistence>) — назва для використання кількох спеціалізованих баз даних\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Polyglot%20Persistence.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Polyglot%20Persistence.png" alt="Шар бази даних поділено на спеціалізовані бази даних, утворюючи Polyglot Persistence." loading="lazy" width=100%/>
</a>
</div>

### [Еволюції для здобуття гнучкості](<Evolutions of Layers to gain flexibility>)

Остання група еволюцій — про те, як зробити систему адаптивнішою\. Ми вже обговорили такі [еволюції для *Monolith*](<Monolith#evolutions-with-plugins>):

- Поведінку системи можна змінювати через [*Plugins*](<Plugins>)\.
- [*Hexagonal Architecture*](<Hexagonal Architecture>) дає змогу абстрагувати бізнес\-логіку від технологій, використаних у проєкті\.
- [*Scripts*](<Microkernel#interpreter-script-domain-specific-language-dsl>) дозволяють кастомізувати логіку системи для кожного клієнта окремо\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Layers%20-%20Further%202.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Layers%20-%20Further%202.png" alt="Діаграми Layers із плагінами, Layers зі скриптами і Hexagonal Architecture з шаровим ядром." loading="lazy" width=100%/>
</a>
</div>

Є одна нова еволюція, яка змінює верхній шар \(*оркестрації*\):

- [Шар оркестрації](<Orchestrator>) можна поділити на [*Backends for Frontends*](<Backends for Frontends (BFF)>), щоб відповідати індивідуальним потребам кількох видів клієнтів\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Backends%20for%20Frontends.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Backends%20for%20Frontends.png" alt="Шар application поділено на Backends for Frontends." loading="lazy" width=100%/>
</a>
</div>

## Підсумок

*Layered architecture* відокремлює високорівневу логіку від нижчорівневих деталей\. Вона краща для проєктів середнього розміру, бо підтримує швидку розробку двома або трьома командами, достатньо гнучка для розв'язання конфліктних сил і дає багато варіантів подальшої еволюції, що стане в пригоді, коли проєкт виросте в розмірі та складності\.

| \<\< [Shards](<Shards>) | ^ [Базові метапатерни](<Basic metapatterns>) ^ | [Services](<Services>) \>\> |
| --- | --- | --- |
