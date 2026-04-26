Останній підхід — інтеграція через спільні дані \([*Shared Repository*](<Shared Repository>)\):

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Services%20to%20Shared%20Data.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Services%20to%20Shared%20Data.png" alt="Після поділу моноліту на сервіси для їх інтеграції використовується спільна база даних." loading="lazy" width=100%/>
</a>
</div>

Спільні дані — це «дошка», доступна кожному сервісу для читання й запису\. Вони пасивні \(бо керуються сервісами\) і не містять жодної логіки, окрім схеми даних, яка представляє частину доменного знання\. Це робить комунікацію через спільні дані антиподом [оркестрації](<Orchestration>), яка також має спільний компонент, [*Orchestrator*](<Orchestrator>), але він активний \(керує сервісами\) і містить бізнес-логіку, а не дані\.

Спільні дані можна використовувати для зберігання, messaging або для обох:

<a id="storage"></a>

## Зберігання

Найпоширеніший випадок спільних даних — сховище \(зазвичай база даних, іноді файлова система\) для \(під\)домену, який має функціонально незалежні сервіси, що працюють зі спільним набором даних\. Наприклад, сервіс купівлі квитків і сервіс повернення квитків спільно використовують базу даних деталей квитків\. Сервіс купівлі квитків читає доступні місця й заповнює дані квитка для покупок\. Сервіс повернення квитків має вміти знаходити всі квитки, куплені користувачем, і видаляти дані користувача з повернених місць\. Єдина комунікація між сервісами купівлі та повернення — спільна база даних квитків або місць, тож один із них бачить зміни, зроблені іншим, наступного разу, коли читає дані\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Purchase%20and%20Return.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Purchase%20and%20Return.png" alt="І сервіси купівлі, і сервіси повернення бачать та редагують усі дані системи." loading="lazy" width=100%/>
</a>
</div>

У цій моделі сервіси не залежать один від одного — натомість вони залежать від спільного \(доменного\) формату даних і технології бази даних\. Тому легко додавати, змінювати або видаляти сервіси, але важко змінювати структуру спільних даних і особливо постачальника бази даних\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Shared%20Data%20-%20Dependencies.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Shared%20Data%20-%20Dependencies.png" alt="Кожен сервіс залежить лише від спільної бази даних." loading="lazy" width=92%/>
</a>
</div>

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Shared%20Data%20add%20a%20Service.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Shared%20Data%20add%20a%20Service.png" alt="Додавання сервісу до системи, інтегрованої через спільні дані, не потребує змін в інших сервісах." loading="lazy" width=100%/>
</a>
</div>

Сервісам зазвичай потрібно координувати свої дії\. Найчастіше сервіси зі спільною базою даних покладаються на [*Middleware*](<Middleware>) для обміну повідомленнями\. Користувачі нашої квиткової системи захочуть отримувати сповіщення \(email, SMS або миттєвим повідомленням\), коли з'явиться вільне місце, яке їх цікавить\. Ми не ускладнюватимемо жоден із наявних сервісів інтеграцією з месенджерами, тому створимо новий сервіс сповіщень, який має відстежувати кожен повернений квиток, щоб перевірити, чи не хоче якийсь користувач його купити\. Це легко реалізувати так: сервіс повернення публікує подію повернення квитка, а сервіс сповіщень підписується на неї, домішуючи трохи хореографії в наш орієнтований на дані бекенд\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Notification%20to%20Notification.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Notification%20to%20Notification.png" alt="Діаграма квиткового сервісу, компоненти якого використовують прямий messaging для взаємної комунікації." loading="lazy" width=100%/>
</a>
</div>

Інший випадок трапляється в pipelines обробки даних, де елемент може періодично читати нові файли з папки або нові записи з таблиці бази даних, щоб уникнути реалізації сповіщень\. Це збільшує затримку й може спричиняти невелике навантаження на CPU, коли система простоює, але цілком нормально для довготривалих обчислень\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Shared%20files.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Shared%20files.png" alt="Покрокова обробка пакета файлів." loading="lazy" width=100%/>
</a>
</div>

Нарешті, є рідко вживаний варіант зовнішнього [*Scheduler*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>), який обирає сервіси для запуску на основі доступних даних\. Це відоме як патерн [*Blackboard*](<Shared Repository#blackboard>), і [щось подібне](<Monolith#inexact-reactor-with-extractors-phased-processing>) відбувається в 3D-ігрових рушіях\. *Scheduler* \(який, до речі, є [*Orchestrator*](<Orchestrator>)\) потрібен, коли ресурси CPU \(або GPU чи RAM\) значно менші за те, що споживали б сервіси, якби всі запускалися паралельно; тому їм потрібно задавати пріоритети, а ці пріоритети змінюються залежно від контексту, який регулярно оцінюється за даними системи\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Blackboard.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Blackboard.png" alt="Компоненти Blackboard Architecture." loading="lazy" width=100%/>
</a>
</div>

<a id="messaging"></a>

## Messaging

Інший, не такий очевидний, сценарій використання спільних даних — messaging, який реалізується тим, що відправник записує до \(спільної\) черги \(або журналу\), а отримувач чекає, щоб прочитати з неї\. Черги можна використовувати для будь-яких повідомлень: пар запит/підтвердження, команд або сповіщень\. Кожен сервіс може мати окрему чергу \(вхідну для режиму команд або вихідну для сповіщень\), пару черг \(повідомлення з виходу сервісу дублюються нижчим розподіленим [*Middleware*](<Middleware>) у вхідні черги їхніх адресатів\), або може бути черга на кожен канал комунікації, чи одна черга для всієї системи \(або глобальна черга на кожен пріоритет повідомлень\), де кожне повідомлення несе destination id \(для команд\) або topic \(для сповіщень\)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Queues.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Queues.png" alt="Діаграми для: черги на сервіс, окремих вхідних і вихідних черг, черги на канал і єдиної системної черги." loading="lazy" width=100%/>
</a>
</div>

Використання спільних даних для messaging перетворює наше сховище даних на [*Middleware*](<Middleware>)\. Залежності ідентичні до [залежностей у хореографії](<Choreography#dependencies>): кожен сервіс залежить від API своїх адресатів для команд або своїх джерел для сповіщень\.

Потрібен спосіб, щоб отримувач повідомлення дізнався про його прибуття й почав обробляти вхід\. Зазвичай messaging *Middleware* реалізує метод receive\(\), на якому сервіс блокується\. Однак застосунки з дуже малою затримкою, наприклад [HFT](https://en.wikipedia.org/wiki/High-frequency_trading), можуть [busy\-wait](https://en.wikipedia.org/wiki/Busy_waiting), багаторазово перечитуючи спільну пам'ять, щоб сервіс почав обробляти вхідні дані одразу після їх прибуття, оминаючи планувальник ОС\. Це найшвидший засіб комунікації, доступний у програмному забезпеченні\.

<a id="full-featured"></a>

## Повнофункціональний варіант

Нарешті, деякі \(зазвичай розподілені\) сховища даних реалізують сповіщення про зміну даних\. Це дозволяє сервісам спілкуватися через сховище даних у реальному часі, прибираючи і потребу в додатковому *Middleware*, і взаємозалежності між сервісами\. Така система відповідає патерну [*Shared Repository*](<Shared Repository>) із \[[POSA4](<Books referenced#posa4>)\], який був уточнений як [*Space\-Based Architecture*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>)\. У нашому прикладі сервіс сповіщень про доступні місця підписується на зміни в даних місць у базі даних — так йому взагалі не потрібно знати про існування інших сервісів\. Ми також можемо винести логіку email-сповіщень із сервісу купівлі квитків в окремий компонент, який відстежуватиме покупки в базі даних і надсилатиме придатну для друку версію кожного щойно придбаного квитка на email-адресу покупця, знайдену в деталях квитка в базі даних\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Notification%20inside%20the%20DB.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Notification%20inside%20the%20DB.png" alt="Діаграма квиткового сервісу, компоненти якого покладаються на сповіщення бази даних." loading="lazy" width=100%/>
</a>
</div>

<a id="summary"></a>

## Підсумок

Комунікація через спільні дані найкраще підходить для орієнтованих на дані доменів \(наприклад, купівлі квитків\)\. Вона дозволяє сервісам не знати про існування один одного, так само як і в оркестрації, але структуру доменних даних стає важко змінювати, бо на неї посилаються по всьому коду\. Спільні дані також можна використовувати для реалізації обміну повідомленнями\.

| \<\< [Хореографія](<Choreography>) | ^ [Організація комунікації](<Arranging communication>) ^ | [Порівняння стилів комунікації](<Comparison of communication styles>) \>\> |
| --- | --- | --- |
