Інший варіант інтеграції, названий *хореографією* за аналогією з нібито спонтанними взаємодіями танцівників, — побудувати [*Pipeline*](<Pipeline>), щоб пропускати кожен клієнтський запит через ланцюжок компонентів:

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Services%20to%20Pipeline.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Services%20to%20Pipeline.png" alt="Після поділу моноліту на сервіси їх збирають у конвеєр." loading="lazy" width=100%/>
</a>
</div>

У цьому випадку немає власника *робочих процесів*: кожен запит — це просто пакет даних, який багато разів трансформується, проходячи через *Pipeline*\. Налагодження здебільшого обмежене читанням логів, бо немає окремого компонента, до якого можна під'єднатися для покрокового виконання сценарію використання\. Також немає єдиного фрагмента коду, що визначає кожен із системних сценаріїв: їхня логіка виникає з графа каналів подій, які з'єднують сервіси, і з повідомлень, які надсилає кожен залучений обробник подій\. Узгодженість станів сервісів є відповідальністю самих сервісів, бо ніхто їх не наглядає\.

Світлий бік у тому, що немає комунікаційних накладних витрат від повідомлень-відповідей, бо відповідей немає: вартість обробки становить одне повідомлення на сервіс, тобто половину вартості оркестрованої архітектури\. Водночас повідомлення в хореографованих системах зазвичай довші, ніж в [оркестрації](<Orchestration>), бо кожне повідомлення має нести весь стан запиту: немає [*Orchestrator*](<Orchestrator>), який володіє станом і розподіляє частини корисного навантаження між залученими сервісами\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Pipeline%20Enricher.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Pipeline%20Enricher.png" alt="Запит збирає дані від кожного сервісу в конвеєрі, проходячи крізь ці сервіси." loading="lazy" width=100%/>
</a>
</div>

Затримка також може бути неоптимальною, бо розпаралелити виконання запиту легше сказати, ніж зробити: немає місця \(*Aggregator* \[[EIP](<Books referenced#eip>)\]\), де можна зібрати кілька пов'язаних повідомлень, а це також означає, що немає пов'язаної вартості ресурсів \(RAM і процесорного часу\) для зберігання їхніх фрагментів\. Зверніть увагу: коли додається *Aggregator*, він починає оркеструвати систему — стоїть між клієнтом і сервісами та втручається в трафік і логіку\. Він витрачає ресурси на зберігання отриманих повідомлень для агрегації, а повідомлення починають утворювати пари запит/підтвердження, характерні для оркестрації\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Pipeline%20Not%20Parallel.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Pipeline%20Not%20Parallel.png" alt="Orchestrator може виконувати підзапити паралельно, що неможливо для послідовного конвеєра." loading="lazy" width=100%/>
</a>
</div>

Ще одна проблема хореографії походить із її слабкості в обробці помилок\. Коли сервіс посеред конвеєра обробки запиту стикається з помилкою, він не може згенерувати свій нормальний вихід, який треба надіслати далі вниз за потоком\. Один варіант — заповнити null \(або значення помилки\), але тоді кожен отримувач повідомлення має пам'ятати про перевірку на null і знати, як працювати з помилкою\. Інший спосіб — додати окремий канал помилок для кожного сервісу, щоб відправляти туди невдалі запити, але це ускладнює структуру всієї системи\. Крім того, збій посеред обробки запиту може залишити сервіси з неузгодженими даними, якщо не приділити спеціальної уваги відкочуванню часткової зміни \(новим типом запиту, який компенсує початковий\)\. Зверніть увагу, що все це зручно обробляється *Orchestrator*\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Pipeline%20Error.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Pipeline%20Error.png" alt="Відкочування змін, зроблених сервісами, організованими в конвеєр." loading="lazy" width=100%/>
</a>
</div>

<a id="early-response"></a>

## Рання відповідь

Звичайний режим роботи конвеєра — надсилання кінцевих результатів обробки клієнтові — потребує або щоб хвіст конвеєра надсилав дані його голові, або щоб існував проміжний компонент зі станом, [*Gateway*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), який приймає клієнтський запит, пересилає його в голову конвеєра, чекає результат обробки на хвості конвеєра і повертає його клієнтові\. Це необхідно, бо клієнт зазвичай відкриває одне з'єднання, яке неможливо розділити між кількома сервісами, а саме між \(приймальною\) головою та \(відправним\) хвостом конвеєра\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Pipeline%20Gateway.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Pipeline%20Gateway.png" alt="Компонент, який приймає клієнтський запит, має надіслати відповідь назад. Це може бути окремий Gateway або перший сервіс зацикленого конвеєра." loading="lazy" width=100%/>
</a>
</div>

Gateway, якщо його використати, може розпаралелити обробку запитів [scatter або gather](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/scatter-gather.html), перетворившись на [*API Gateway*](<Orchestrator#api-gateway>), який є різновидом *Orchestrator*\. Це означає, що система змінює свою парадигму з хореографії на оркестрацію\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Gateway%20to%20API%20Gateway.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Gateway%20to%20API%20Gateway.png" alt="API Gateway виконує підзапити паралельно, тоді як конвеєр виконує їх послідовно, передаючи повідомлення ланцюжком сервісів." loading="lazy" width=100%/>
</a>
</div>

Можна уникнути і додавання *Gateway*, і циклічної залежності, якщо клієнтам не потрібні кінцеві результати обробки їхніх запитів негайно\. У такому разі сервіс, який приймає початковий запит, виконує свій \(перший\) крок обробки, надсилає відповідь клієнтові, а потім повідомляє сервіси далі за конвеєром\. Хоча такий сценарій здається малоймовірним, він трапляється в реальному житті, наприклад у доставці піци\. Щойно покупець заповнює контактні дані й оплачує їжу, замовлення можна підтвердити та передати на кухню\. Коли воно готове, його передають у доставку, і зрештою фізичний товар з'являється біля дверей покупця\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Pipeline%20Early%20Response.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Pipeline%20Early%20Response.png" alt="Перший сервіс конвеєра негайно відповідає клієнтові, водночас пересилаючи клієнтський запит іншим сервісам, які зрештою створять результат." loading="lazy" width=100%/>
</a>
</div>

*Рання відповідь* дозволяє хореографії проявитися в найчистішій формі: з розширюваністю, високою продуктивністю, але також великою затримкою\. Подібний підхід можна використати в [*Service\-Based Architecture*](<Services#service-based-architecture-sba-macroservices>) \(також *Macroservices*\) [для комунікації між сервісами](https://learn.microsoft.com/en-us/azure/architecture/patterns/choreography) \(*обмеженими контекстами*\), якщо їм потрібно лише повідомляти одне одного про події, не чекаючи відповідей\.

<a id="dependencies"></a>

## Залежності

Конвеєр можна побудувати з downstream- або upstream-залежностями чи зі спільною схемою\.

Якщо сервіси спілкуються командами, кожен сервіс залежить від усіх прямих адресатів своїх команд, бо має знати кожен API, який використовує\. Такий режим комунікації здебільшого застосовується з [*Actors*](<Services#class-like-actors>), на яких працюють вбудовані, телекомунікаційні, месенджерні та деякі банківські системи\. Downstream-залежності полегшують додавання вхідних ланцюжків \(upstream-сервісів, що працюють з новим апаратним забезпеченням або зовнішніми компонентами\), хоча будь-яка зміна на вихідному кінці конвеєра ламатиме вхідні частини, які надсилають повідомлення до зміненого компонента\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Downstream%20Dependencies.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Downstream%20Dependencies.png" alt="Додавання upstream-компонента в конвеєр на основі команд." loading="lazy" width=100%/>
</a>
</div>

Upstream-залежності походять із моделі [publish/subscribe](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern), де кожен сервіс транслює повідомлення про те, що він зробив, усім зацікавленим підписникам\. Такий спосіб побудови систем приводить у дію [*Event\-Driven Architecture*](<Pipeline#choreographed-broker-topology-event-driven-architecture-eda-event-collaboration>), яку використовують у високонавантажених бекендах\. Розширити або обрізати вже реалізоване дерево обробки запитів так само легко, як додати або прибрати підписників на наявні події, але створення нового джерела подій потребуватиме змін у downstream-компонентах\. Легке додавання downstream-гілок підтримує нові клієнтські досвіди й аналітичні функції, яких прагне бізнес\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Upstream%20Dependencies.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Upstream%20Dependencies.png" alt="Downstream-сервіси легко додаються до pub/sub-конвеєра, перетворюючи його на дерево." loading="lazy" width=100%/>
</a>
</div>

Останній варіант — увесь конвеєр використовує уніфікований формат повідомлень \([*Stamp Coupling*](<Shared Repository#inexact-stamp-coupling>)\), який часто містить одне окреме поле на кожен залучений сервіс\. Так сервіс залежить лише від заголовка повідомлення \(зі списком полів та ідентифікатором запису\) і формату єдиного поля, яке він читає \(зберігає дані\) або записує \(отримує дані як *Content Enricher* \[[EIP](<Books referenced#eip>)\]\)\. Це добре працює для системних запитів, але прив'язує всі сервіси до схеми повідомлення способом, подібним до доступу до спільної бази даних \(це розглядається [нижче](<Shared data>)\)\. Така архітектура розв'язує сервіси настільки, що будь-який із них можна вільно додати або прибрати разом із полем\(ями\) повідомлення, які він заповнює або читає\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Shared%20Message%20Format.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Shared%20Message%20Format.png" alt="Кожен компонент залежить від заголовка повідомлення та поля/полів повідомлення, до яких звертається." loading="lazy" width=100%/>
</a>
</div>

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Add%20Remove%20with%20Shared%20Message.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Add%20Remove%20with%20Shared%20Message.png" alt="Сервіс у конвеєрі зі спільним форматом повідомлення можна замінити іншим сервісом, якщо також замінити поля повідомлення, які він використовує." loading="lazy" width=100%/>
</a>
</div>

Особлива риса хореографії — можливість розрізати й перехресно з'єднувати конвеєри із сумісними інтерфейсами, змінивши один сервіс \(або навіть конфігурацію системи, якщо ви будуєте її через канали комунікації\)\. Це дає їй багато гнучкості — доки ви здатні осягнути всі залежності \(і канали\) у системі, що стає нетривіальним у міру її зростання\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Cross-link%20Pipeline.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Cross-link%20Pipeline.png" alt="Перехресне з'єднання незалежних конвеєрів шляхом встановлення нових потоків даних або подій." loading="lazy" width=100%/>
</a>
</div>

<a id="multi-choreography"></a>

## Мультихореографія

Дуже часто сервіс бере участь у кількох конвеєрах, особливо якщо він володіє базою даних: має бути сценарій використання, який заповнює дані, і принаймні ще один сценарій, який читає з цієї бази даних\. Кожен конвеєр змушує сервіс залежати від одного або кількох інтерфейсів, з якими він спілкується; ці інтерфейси часто належать кільком сервісам, зв'язуючи компоненти системи й ускладнюючи майбутні структурні зміни\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Multi-choreography.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Multi-choreography.png" alt="Набір сервісів бере участь у кількох конвеєрах." loading="lazy" width=100%/>
</a>
</div>

<a id="summary"></a>

## Підсумок

Загалом хореографія здається легковаговим підходом, що віддає перевагу пропускній здатності над затримкою і підходить для високонавантажених сценаріїв обмеженої складності\. Однак хореографована система, ймовірно, стане незрозумілою, якщо змусити її підтримувати більше ніж кілька сценаріїв використання\.

Є непоганий [огляд від Microsoft](https://learn.microsoft.com/en-us/azure/architecture/patterns/choreography)\.

| \<\< [Оркестрація](<Orchestration>) | ^ [Організація комунікації](<Arranging communication>) ^ | [Спільні дані](<Shared data>) \>\> |
| --- | --- | --- |
