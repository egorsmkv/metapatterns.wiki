<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Microkernel.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Microkernel.png" alt="Діаграма Microkernel у координатах абстрактність-піддомен-шардинг." loading="lazy" width=100%/>
</a>
</div>

*Комунізм\.* Діліться ресурсами між споживачами\.

<ins>Відомий як:</ins> Microkernel \[[POSA1](<Books referenced#posa1>), [POSA4](<Books referenced#posa4>), але [не](<Ambiguous patterns#microkernel>) [SAP](<Books referenced#sap>) і [FSA](<Books referenced#fsa>)\]\.

<ins>Структура:</ins> Шар [*Orchestrators*](<Orchestrator>) поверх [*Middleware*](<Middleware>) поверх шару [*Services*](<Services>)\.

<ins>Тип:</ins> Топологія системи, реалізація\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Складність системи рівномірно розподілена між компонентами | API і SPI дуже важко змінювати |
| Поліморфізм постачальників ресурсів | Продуктивність неоптимальна |
| Компоненти можуть мати незалежні якості | Затримка часто непередбачувана |
| Постачальник ресурсу можна реалізувати й тестувати ізольовано |  |
| Кожен застосунок ізольований мікроядром у пісочниці |  |
| Система платформонезалежна |  |

<ins>Посилання:</ins> Патерн Microkernel у \[[POSA1](<Books referenced#posa1>)\]\.

У той час як звичайні [*Plugins*](<Plugins>) і [*Hexagonal Architecture*](<Hexagonal Architecture>) тримають бізнес\-логіку в монолітному компоненті ядра, *Microkernel* розглядає ядро як тонкий [*Middleware*](<Middleware>) \(званий *microkernel*\), що з'єднує користувацькі застосунки \(*зовнішні сервіси*\) з постачальниками ресурсів \(*внутрішніми сервісами*\)\. Відповідний *ресурс* може бути будь\-чим: від часу CPU або RAM до бізнес\-функцій\. Зовнішні сервіси комунікують із мікроядром через його *API*, тоді як внутрішні сервіси реалізують *service provider interfaces* \(*SPI*\) мікроядра \(зазвичай є різновид внутрішнього сервісу й SPI для кожного типу ресурсу\)\.

З одного боку, патерн дуже специфічний і здається езотеричним\. З іншого - він незамінний у багатьох доменах і має значно більше реальних появ, ніж можна було б очікувати\. *Microkernel* знаходить своє місце там, де є різноманітні застосунки, яким потрібно використовувати кілька спільних ресурсів, причому кожен ресурс незалежний від інших і потребує складного керування\.

<a id="performance"></a>

### Продуктивність

*Microkernel*, будучи додатковим шаром непрямої взаємодії, погіршує продуктивність\. Фактичний масштаб варіюється від кількох відсотків для *OSes* і *virtualizers* до порядку величини для *scripts*\. Серйозніший аспект продуктивності полягає в тому, що затримка стає непередбачуваною, щойно системі починає бракувати одного зі спільних ресурсів: пам'яті, дискового простору, часу CPU або навіть сховища для видалених об'єктів\. Саме тому [системи реального часу](<Four kinds of software#control-real-time-hardware-input>) покладаються на мінімалістичні [real\-time OS](https://en.wikipedia.org/wiki/Real-time_operating_system) або навіть працюють безпосередньо на апаратному забезпеченні\.

Поширено бачити, як компоненти системи комунікують безпосередньо через спільну пам'ять або сокети, обходячи *microkernel*, щоб пом'якшити накладні витрати продуктивності, які він додає\.

<a id="dependencies"></a>

### Залежності

*Застосунки* залежать від *API* *microkernel*, тоді як *постачальники* залежать від його *SPI*\. З одного боку, це ізолює застосунки й постачальників одне від одного, дозволяючи їм розвиватися незалежно\. З іншого боку, API та SPI мікроядра мають бути дуже стабільними, щоб підтримувати старіші версії компонентів, які мікроядро інтегрує\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Microkernel.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Dependencies/Microkernel.png" alt="Застосунки залежать від API мікроядра. Постачальники залежать від його SPI." loading="lazy" width=100%/>
</a>
</div>

<a id="applicability"></a>

### Застосовність

*Microkernel* <ins>застосовний</ins> у:

- *Системному програмуванні\.* Ви керуєте системними ресурсами й сервісами, які використовуватимуть недовірені клієнтські застосунки\. Сховайте реальні ресурси за довіреним proxy\-шаром\. Будьте готові змінити апаратну платформу без впливу на наявний клієнтський код\.
- *Фреймворках, що інтегрують кілька піддоменів\.* Компонент microkernel координує кілька спеціалізованих бібліотек\. Його API є [*Facade*](https://refactoring.guru/design-patterns/facade) \[[GoF](<Books referenced#gof>)\] для керованої функціональності\.
- *Скриптах або* [*DSL*](https://en.wikipedia.org/wiki/Domain-specific_language)*\.* Microkernel є [*Interpreter*](#interpreter-script-domain-specific-language-dsl) \[[GoF](<Books referenced#gof>)\], який дає коду ваших клієнтів змогу керувати нижчою системою\.


*Microkernel* <ins>не пасує</ins>:

- *Зв'язаним доменам\.* Будь\-який ступінь зв'язності між постачальниками ресурсів ускладнює microkernel і його SPI та, ймовірно, погіршує продуктивність, яку, однак, можна врятувати введенням каналів прямої комунікації між постачальниками\.


<a id="relations"></a>

### Відносини

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Microkernel.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Microkernel.png" alt="Microkernel як middleware і як orchestrator; застосування Microkernel Architecture як Backends for Frontends." loading="lazy" width=100%/>
</a>
</div>

*Microkernel*:

- Є спеціалізацією [*Plugins*](<Plugins>)\.
- Пов'язаний із [*Backends for Frontends*](<Backends for Frontends (BFF)>), що є шаром [*Orchestrators*](<Orchestrator>) поверх шару [*Services*](<Services>); *Microkernel* додає між ними [*Middleware*](<Middleware>)\.
- Є різновидом двошарової [*SOA*](<Service-Oriented Architecture (SOA)#enterprise-soa>) з [*ESB*](<Orchestrator#enterprise-service-bus-esb>)\.
- Шар *microkernel* служить як \(реалізує\) [*Middleware*](<Middleware>) для верхніх \(*зовнішніх*\) [*Services*](<Services>) і часто є [*Orchestrator*](<Orchestrator>) для нижчих \(*внутрішніх*\) *Services*\.
- Може бути реалізований через [*Mesh*](<Mesh>)\.


<a id="examples"></a>

## Приклади

*Microkernel* може з'являтися в багатьох формах:

- [*Operating System*](#operating-system) ділить апаратні ресурси між багатьма застосунками\.
- [*Software Framework*](#software-framework-pluggable-component-framework) надає уніфікований інтерфейс для доступу до кількох бібліотек\.
- [*Virtualizer*](#virtualizer-hypervisor-container-orchestrator-distributed-runtime) підтримує узагальнений інтерфейс для запуску гостьового програмного забезпечення на будь\-якій host OS і апаратному забезпеченні\.
- [*Interpreter*](#interpreter-script-domain-specific-language-dsl) виконує клієнтські скрипти в пісочниці\.
- [*Configurator*](#configurator-configuration-file) налаштовує систему відповідно до конфігураційного файла\.
- [*Saga Engine*](#saga-engine) виконує розподілені транзакції\.
- [*AUTOSAR Classic Platform*](#autosar-classic-platform) надає автомобільним застосункам доступ до будь\-якого чипа на борту\.


<a id="operating-system"></a>

### Operating System

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/OS.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/OS.png" alt="Кожен застосунок комунікує зі своїм runtime, що взаємодіє зі спільним ядром операційної системи, яке комунікує з драйверами пристроїв, що адаптують апаратні компоненти." loading="lazy" width=100%/>
</a>
</div>

Початкове натхнення для *Microkernel*, а саме *операційні системи*, дає майже ідеальний приклад патерну, хоча їхні ядра не настільки “micro\-” \(якщо тільки ви не запускаєте [MINIX](https://en.wikipedia.org/wiki/Minix_3#Architecture) або [QNX](https://en.wikipedia.org/wiki/QNX#Technology)\)\. [*Драйвери* пристроїв](<Services#inexact-device-drivers-pedestal>) \(*внутрішні сервіси*\) інкапсулюють доступні апаратні ресурси \(див\. [*Pedestal*](<Hexagonal Architecture#pedestal>)\) і роблять їх доступними для користувацьких *застосунків* \(*зовнішніх сервісів*\) через *ядро* ОС\. *Драйвери* для певного виду підсистеми \(наприклад, мережевого адаптера або дискового накопичувача\) поліморфні щодо ядра й відповідають установленому апаратному забезпеченню\.

<a id="software-framework-pluggable-component-framework"></a>

### Software Framework, Pluggable Component Framework

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Framework.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Framework.png" alt="Фреймворк є facade між користувацьким застосунком і кількома нижчорівневими компонентами." loading="lazy" width=100%/>
</a>
</div>

У *Software Framework* або *Pluggable Component Framework* \[[DDD](<Books referenced#ddd>)\] *microkernel* \(*абстрактне ядро* \[[DDD](<Books referenced#ddd>)\]\) є [*Facade*](<Orchestrator>) \[[GoF](<Books referenced#gof>)\], що інтегрує набір бібліотек і виставляє дружній до користувача високорівневий інтерфейс\. [PAM](https://docs.oracle.com/cd/E23824_01/html/819-2145/pam-01.html) виглядає як досить добрий приклад\.

<a id="virtualizer-hypervisor-container-orchestrator-distributed-runtime"></a>

### Virtualizer, Hypervisor, Container Orchestrator, [Distributed Runtime](<Services#distributed-runtime-backend-actors>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Virtualizer.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Virtualizer.png" alt="Virtualizer стоїть між користувацькими застосунками та кількома екземплярами операційної системи, кожен із яких працює на окремому комп'ютері." loading="lazy" width=100%/>
</a>
</div>

*Hypervisors* \(Xen\), PaaS і [FaaS](https://shivangsnewsletter.com/p/why-doesnt-cloudflare-use-containers), *container orchestrators* \(Kubernetes\) \[[DDS](<Books referenced#dds>)\] і розподілені *actor frameworks* \(Akka, Erlang/Elixir/OTP\) використовують ресурси нижчого комп'ютера або комп'ютерів для запуску гостьових застосунків\. Hypervisor віртуалізує ресурси одного комп'ютера, тоді як distributed runtime керує ресурсами кількох серверів; в останньому випадку є кілька екземплярів одного виду *внутрішнього сервера*, що абстрагує host\-систему\.

<a id="interpreter-script-domain-specific-language-dsl"></a>

### Interpreter, Script, Domain\-Specific Language \(DSL\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Interpreter.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Interpreter.png" alt="Кожен скрипт працює поверх свого екземпляра interpreter. Усі інтерпретатори спільно використовують набір бібліотек." loading="lazy" width=100%/>
</a>
</div>

Надані користувачами *scripts* запускаються *Interpreter* \[[GoF](<Books referenced#gof>)\], який також дає їм доступ до набору встановлених бібліотек\. *Interpreter* є microkernel, а синтаксис скрипту або [*DSL*](https://en.wikipedia.org/wiki/Domain-specific_language), який він інтерпретує, є API мікроядра\.

<a id="configurator-configuration-file"></a>

### Configurator, Configuration File

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Config%20file.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Config%20file.png" alt="Configurator запускається під час старту системи, читає конфігураційний файл і налаштовує систему сервісів." loading="lazy" width=100%/>
</a>
</div>

*Configuration files* можна розглядати як короткоживучі *scripts*, що конфігурують нижчі модулі під час старту системи\. Парсер конфігураційного файла є тимчасовим *microkernel*\.

<a id="saga-engine"></a>

### [Saga](<Orchestrator#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator>) Engine

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Saga%20engine.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/Saga%20engine.png" alt="Saga engine викликає кілька сервісів, виконуючи кілька короткоживучих sagas." loading="lazy" width=100%/>
</a>
</div>

[*Saga*](<Orchestrator#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator>) \[[MP](<Books referenced#mp>)\] оркеструє розподілені транзакції\. Вона може бути написана на *DSL*, який потребує компілятора або інтерпретатора, тобто *microkernel*, для виконання\.

<a id="autosar-classic-platform"></a>

### AUTOSAR Classic Platform

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/AUTOSAR%20classic.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/4/AUTOSAR%20classic.png" alt="AUTOSAR Classic визначає три сегментовані шари: застосунки, середовище виконання зі спільною Virtual Functional Bus і базове програмне забезпечення з узагальненими та апаратно-специфічними сервісами." loading="lazy" width=100%/>
</a>
</div>

[Сумнозвісний](https://www.reddit.com/r/embedded/comments/leq366/comment/gmiq6d0/) [автомобільний стандарт](https://www.autosar.org/fileadmin/standards/R20-11/CP/AUTOSAR_EXP_VFB.pdf), хоча й просувається як [*SOA*](<Service-Oriented Architecture (SOA)#misapplied-automotive-soa>), структурований як розподілений / віртуалізований *Microkernel*\. Шар застосунків складається з мережі *software components*, розподілених по сотнях чипів, які з якоїсь таємничої причини називають *electronic control units* \(*ECU*s\)\. Шляхи комунікації між програмними компонентами і значна частина коду є статичними \(автоматично згенерованими під час компіляції\)\. Програмний компонент може отримувати доступ до апаратного забезпечення свого ECU через стандартні інтерфейси\.

*Microkernel* проявляється як *Virtual Functional Bus* \(*VFB*\), який, будучи *розподіленим* [*Middleware*](<Middleware>), забезпечує комунікацію між *застосунками*, віртуалізуючи кілька *Runtime Environments* \(*RTEs*\) - локальних [системних інтерфейсів](https://www.autosar.org/fileadmin/standards/R22-11/CP/AUTOSAR_EXP_LayeredSoftwareArchitecture.pdf)\.

<a id="summary"></a>

## Підсумок

*Microkernel* - це повсюдний підхід до спільного використання ресурсів між споживачами, де і постачальники ресурсів, і споживачі можуть бути написані зовнішніми компаніями\.

| \<\< [Hexagonal Architecture](<Hexagonal Architecture>) | ^ [Метапатерни реалізації](<Implementation metapatterns>) ^ | [Mesh](<Mesh>) \>\> |
| --- | --- | --- |
