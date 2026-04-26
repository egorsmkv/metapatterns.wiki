<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Plugins.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Plugins.png" alt="Діаграма Plugins Architecture у координатах абстрактність-субдомен-шардинг." loading="lazy" width=100%/>
</a>
</div>

*Надмірна спеціалізація породжує слабкість\.* Налаштовуйте систему через приєднувані модулі\.

<ins>Відомий як:</ins> Plug\-In Architecture \[[FSA](<Books referenced#fsa>)\], [Extension Architecture](https://www.uber.com/en-UA/blog/microservice-architecture/), \(хибно застосований\) Microkernel \(Architecture\) \[[POSA1](<Books referenced#posa1>), [POSA4](<Books referenced#posa4>), [SAP](<Books referenced#sap>), [FSA](<Books referenced#fsa>)\], Plugin \[[PEAA](<Books referenced#peaa>)\], [Strategy](https://refactoring.guru/design-patterns/strategy) \[[GoF](<Books referenced#gof>), [POSA4](<Books referenced#posa4>)\], Reflection \[[POSA1](<Books referenced#posa1>), [POSA4](<Books referenced#posa4>)\], Aspects, Hooks\.

<ins>Структура:</ins> [*Monolith*](<Monolith>), розширений одним або кількома модулями, що налаштовують його поведінку\.

<ins>Тип:</ins> Реалізація, компоненти розширення\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Деякі аспекти легко налаштовувати | Тестованість погана \(забагато комбінацій\) |
| Налаштована система відносно легка | Продуктивність неоптимальна |
| Підтримуються платформоспецифічні оптимізації | Проєктувати добрі API плагінів важко |
| Власні частини можна писати іншою мовою програмування або DSL |  |

<ins>Посилання:</ins> \[[SAP](<Books referenced#sap>)\] і \[[FSA](<Books referenced#fsa>)\] [помилково](<Ambiguous patterns#microkernel>) називають цей патерн *Microkernel* і присвячують йому розділи\.

Більшість систем потребує певного рівня налаштовуваності: від базового вибору кодека у відеоплеєрі до екранів, повних інструментів і майстрів, які відкриваються після оновлення тарифного плану\. Це досягається шляхом відокремлення функціональності ядра від її розширень, які розробляє або ваша команда, або зовнішні ентузіасти, щоб змінювати поведінку системи\. Ціна гнучкості сплачується складністю дизайну: потребою передбачити, які аспекти мають бути налаштовуваними і які API будуть добрими для відомих \(і невідомих\) сценаріїв використання розширеннями\. Інтенсивна комунікація між ядром і *plugins* негативно впливає на продуктивність\.

<a id="performance"></a>

### Продуктивність

Використання plugins зазвичай погіршує продуктивність\. Ефект може бути незначним для внутрішньопроцесних plugins \(таких як strategies або codecs\), але стає помітним, якщо залучена міжпроцесна комунікація або мережа\.

Єдиний випадок, коли plugin може поліпшити продуктивність системи, який я можу уявити, - це коли частина бізнес\-логіки клієнта переміщується в нижчий шар системи або в інший сервіс, утворюючи [*Ambassador Plugin*](#ambassador-plugin-logic-extension)\. Це схоже на [оптимізацію через ін'єкцію strategy для *Layers*](<Layers#performance>)\. Реальні приклади:

- Використання *stored procedures* у базах даних,
- правила HFT і таблиці цін, [завантажені](https://www.youtube.com/watch?v=sX2nF1fW7kI) у мережеву карту або FPGA,
- налаштування *Cells* [постачальника](<Hexagonal Architecture#cell-cluster-domain>) для різних потреб їхніх клієнтських *Cells* у [*Domain\-Oriented Microservice Architecture*](<Service-Oriented Architecture (SOA)#domain-oriented-microservice-architecture-doma>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Plugins-injection.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Performance/Plugins-injection.png" alt="Ін'єкція бізнес-логіки в Layers і Services." loading="lazy" width=100%/>
</a>
</div>

<a id="dependencies"></a>

### Залежності

Кожен *plugin* залежить від *API* ядра \(для *Addons*\) або *SPI* \(для *Plugins*\) щодо функціональності, яку він розширює\. Це робить API та SPI майже неможливими для зміни, лише для розширення, оскільки в полі зазвичай є багато plugins, частина з яких уже поза активною розробкою, що покладаються на будь\-який заданий метод уже опублікованих інтерфейсів\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Plugins.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Plugins.png" alt="Кожен plugin залежить від інтерфейсу ядра." loading="lazy" width=100%/>
</a>
</div>

<a id="applicability"></a>

### Застосовність

*Plugins* <ins>добрі</ins> для:

- *Лінійок продуктів\.* Спільна функціональність ядра і деякі *plugins* повторно використовуються багатьма варіантами продукту\. Налаштування під окремих клієнтів здебільшого будуються з наявних plugins\.
- *Фреймворків\.* Фреймворк - це функціональне ядро, яке налаштовують його користувачі\. Коли він постачається з набором plugins, він стає готовим до використання\.
- *Платформоспецифічних налаштувань\. Plugins* дають змогу і забезпечити нативний вигляд і поведінку \(наприклад, desktop vs mobile vs console\), і використовувати платформоспецифічне апаратне забезпечення\.


*Plugins* <ins>погано працюють</ins> у:

- *Високооптимізованих застосунках\.* Будь\-який узагальнений код схильний бути неефективним\. Узагальнений API, який обслуговує сімейство plugins, навряд чи буде оптимізований для використання будь\-яким одним із них\.


<a id="relations"></a>

### Відносини

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Plugins.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Plugins.png" alt="Monolith із plugins; layers із plugins; Cell із plugin." loading="lazy" width=100%/>
</a>
</div>

*Plugins*:

- Реалізують [*Monolith*](<Monolith>), [*Layers*](<Layers>) або [*Cell*](<Hexagonal Architecture#cell-cluster-domain>)\.
- Розширюють [*Monolith*](<Monolith>), [*Layers*](<Layers>) або [*Cell*](<Hexagonal Architecture#cell-cluster-domain>) одним або двома шарами сервісів\.


<a id="variants"></a>

## Варіанти

*Plugins* повсюдні, якщо вважати [*Strategy*](https://refactoring.guru/design-patterns/strategy) \[[GoF](<Books referenced#gof>)\] різновидом plugin\. Вони відрізняються:

<a id="by-the-direction-of-communication"></a>

### За напрямком комунікації

Plugin може:

- Надавати вхідні дані ядру \(як UI\-екрани та [CLI](https://en.wikipedia.org/wiki/Command-line_interface) з'єднання\)\.
- Отримувати вихідні дані від ядра \(наприклад, збір статистики\)\.
- Брати участь і у вході, і у виході \(як інструментування для перевірки працездатності\)\.
- Виконувати роль [*Controller*](<Orchestrator>) \(*Orchestrator*\) - plugin обробляє події від ядра і вирішує подальшу поведінку ядра\.
- Бути процесором даних - plugin реалізує частину алгоритму [обробки даних](<Four kinds of software#computational-single-run-user-input>), який запускається ядром\. Це дає змогу платформоспецифічним оптимізаціям на кшталт SIMD або DSP\.


<a id="by-linkage"></a>

### За зв'язуванням

Plugins можуть бути *вбудованими* або вибиратися динамічно:

- Кожен *flavor* \(наприклад, free, lite, pro, premium\) лінійки продуктів включає один набір plugins \(конфігурацію\), вбудований у застосунок\. Вебсервіси часто використовують такий вид налаштування для [*Multitenancy*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>)\.
- Інші системи вибирають та ініціалізують свої plugins під час запуску відповідно до конфігураційних файлів або ліцензій\.
- Ще інші підтримують динамічне приєднання й від'єднання plugins під час виконання\.


<a id="by-granularity"></a>

### За гранулярністю

Plugins бувають різного розміру:

- Маленькі функції або класи вбудовуються в ядро\. Здається, вони реалізують патерни проєктування [*Strategy*](https://refactoring.guru/design-patterns/strategy) \[[GoF](<Books referenced#gof>)\] / *Plugins* \[[PEAA](<Books referenced#peaa>)\]\.
- [*Aspects*](https://en.wikipedia.org/wiki/Aspect_(computer_programming)), такі як logging і memory management, пронизують систему й доступні з багатьох місць її коду\. *Reflection* \[[POSA1](<Books referenced#posa1>), [POSA4](<Books referenced#posa4>)\], імовірно, належить сюди\.
- Модулі під'єднуються як окремі системні компоненти\. Цей вид *Plugins* відповідає темі цієї книги й далі розвивається [*Hexagonal Architecture*](<Hexagonal Architecture>) і [*Microkernel*](<Microkernel>)\.


<a id="by-the-number-of-instances"></a>

### За кількістю екземплярів

Plugin може бути:

- *Обов'язковим* \(1 екземпляр\), як частина алгоритму, яку ядро використовує для обчислення\.
- *Необов'язковим* \(0 або 1 екземпляр\), як розумна схема забарвлення для текстового редактора\.
- *Підписним* \(0 або більше екземплярів\), як log output, що може йти в console, system log, log file або socket у будь\-якій комбінації, або в усі одразу\.


<a id="by-execution-mode"></a>

### За режимом виконання

Plugins можуть бути:

- Зв'язаними як бінарний код, що викликається з ядра\.
- Написаними [*domain\-specific language*](https://en.wikipedia.org/wiki/Domain-specific_language) \(*DSL*\) і [інтерпретованими](<Microkernel#interpreter-script-domain-specific-language-dsl>) ядром\.
- Віддаленими, доступними як автономний вебсервіс або навіть апаратний компонент, до якого ядро має звертатися через спеціальний протокол\.


<a id="examples"></a>

## Приклади

*Plugins* можуть відігравати різні ролі й займати різні місця в системі\. Хоча їхня класифікація та найменування ніколи не були добре усталеними, можна розрізнити такі види *plugins*, які не є взаємовиключними, тобто один застосунок може підтримувати деякі або всі з них одночасно:

- [Справжній *Plugin*](#true-plugin-or-plug-in) надає власну низькорівневу функціональність, наприклад відеокодек або національне правило розрахунку податків\.
- [*Ambassador Plugin*](#ambassador-plugin-logic-extension) ін'єктує частину бізнес\-логіки певного сервісу в інший сервіс\.
- [*Extension*](#extension) змінює робочий процес \(сценарії використання\) своєї цілі\.
- [*Addin*](#addin-or-add-in) - глибоко інтегрована необов'язкова частина логіки ядра системи\.
- [*Addon*](#inexact-addon-or-add-on) - доповнення, що обгортає застосунок для поліпшення користувацького досвіду\.


<a id="true-plugin-or-plug-in"></a>

### True Plugin \(or Plug\-in\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Plugins.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Plugins.png" alt="Кілька низькорівневих плагінів викликаються сценарієм використання, що працює в системі." loading="lazy" width=100%/>
</a>
</div>

Справжній *Plugin* реєструється в ядрі системи й викликається ним, щоб надати \(як алгоритм\) або розширити \(як власний крок\) конкретну низькорівневу функціональність\. Зазвичай його створює третя сторона\.

Налаштовуване програмне забезпечення часто виставляє кілька інтерфейсів для різних видів *Plugins*, деякі з яких є *необов'язковими* \(0 або 1 екземпляр\) або *підписними* \(кілька екземплярів\), як пояснено [раніше](#by-the-number-of-instances)\.

Приклади: кодеки у відеоплеєрі, правила розрахунку податків для певної країни в бухгалтерському ПЗ або фільтри у сніфері трафіку\.

<a id="ambassador-plugin-logic-extension"></a>

### [Ambassador](<Proxy#on-the-client-side-ambassador>) Plugin, Logic Extension

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Ambassador%20Plugin.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Ambassador%20Plugin.png" alt="Ambassador plugin є частиною одного сервісу, розміщеною всередині іншого сервісу. Коли його викликають, він може консультуватися зі своїм початковим сервісом або ухвалювати незалежні рішення." loading="lazy" width=100%/>
</a>
</div>

Сервіс може приймати *Plugins*, які [діють від імені рівноправних сервісів](https://www.uber.com/en-UA/blog/microservice-architecture/) \(є [*Ambassadors*](<Proxy#on-the-client-side-ambassador>)\) і реалізуються їхніми командами\. Це [інвертує залежності](<Dependency inversion in architectural patterns>): той, хто хоче вплинути на поведінку вашого сервісу, використовує ваш SPI, щоб ін'єктувати свій код у ваш сервіс, який в іншому залишається самодостатнім\. У результаті те, що раніше було загальносистемним робочим процесом, обмежується одним піддоменом\.

Хоча *Ambassador Plugin* \(також Uber [*Logic Extension*](https://www.uber.com/en-UA/blog/microservice-architecture/)\) може викликати сервіс, від імені якого діє, з погляду продуктивності бажано, щоб він ухвалював незалежні рішення без міжсервісних викликів \(він працює як розумний [*Cache*](<Proxy#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache>), що надає рішення замість даних\)\. Для рішень на основі даних *Ambassador* може потребувати непрозоро отримувати й зберігати дані \([*Data Extension*](https://www.uber.com/en-UA/blog/microservice-architecture/)\) у базі даних свого хоста\.

*Ambassador Plugins* широко використовуються в Uber [*Domain\-Oriented Microservice Architecture*](<Service-Oriented Architecture (SOA)#domain-oriented-microservice-architecture-doma>) для роз'єднання її [*Cells*](<Hexagonal Architecture#cell-cluster-domain>)\.

<a id="extension"></a>

### Extension

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Extension.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Extension.png" alt="Extension викликається як високорівнева частина сценарію використання системи." loading="lazy" width=100%/>
</a>
</div>

*Extension* змінює сценарії використання, модифікуючи бізнес\-логіку застосунку, але все ще викликається ядром застосунку\. *Extension* може встановити групу низькорівневих *Plugins*, які додають до низькорівневої функціональності системи інструменти, на які *Extension* покладається\.

Приклади: налаштування IDE\.

<a id="addin-or-add-in"></a>

### Addin \(or Add\-in\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Addin.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Addin.png" alt="Addin розміщений всередині системи й реалізує частину її потоку керування." loading="lazy" width=94%/>
</a>
</div>

*Add\-in* глибоко інтегрований із ядром: систему спочатку спроєктовано так, щоб надати йому ґрунтовний доступ до її нутрощів\. Він походить від творців системи або зовнішніх команд, які беруть на себе зобов'язання щодо ядра системи\.

Приклади: складні розширення для веббраузерів або генераторів статичних сайтів\.

<a id="inexact-addon-or-add-on"></a>

### \(inexact\) Addon \(or Add\-on\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Addon.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Addon.png" alt="Addon є шаром між системою та її клієнтом. Він перетворює один клієнтський запит на кілька викликів до нижчої системи." loading="lazy" width=100%/>
</a>
</div>

Хоча будь\-який із описаних вище варіантів *Plugins* іноді може називатися *addon*, існує різновид розширення системи, який ідеально відповідає значенню цього слова\.

Справжній *Addon* будується поверх API системи й викликає систему ззовні - це різновид зовнішнього [*Adapter*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) або навіть [*Orchestrator*](<Orchestrator>) для системи\.

Приклади: застосунки, що надають [користувацький інтерфейс](<Proxy#user-interface-presentation-layer-separated-presentation-command-line-interface-cli-graphical-user-interface-gui-frontend-human-machine-interface-hmi-man-machine-interface-mmi-operator-interface>) для інструментів командного рядка, таких як git\.

<a id="summary"></a>

## Підсумок

*Plugins* дають змогу налаштовувати поведінку компонента ціною підвищеної складності, поганої тестованості й дещо зниженої продуктивності\.

| \<\< [Метапатерни реалізації](<Implementation metapatterns>) | ^ [Метапатерни реалізації](<Implementation metapatterns>) ^ | [Hexagonal Architecture](<Hexagonal Architecture>) \>\> |
| --- | --- | --- |
