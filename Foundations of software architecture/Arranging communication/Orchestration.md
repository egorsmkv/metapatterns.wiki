Найпростіший спосіб інтегрувати сервіси — додати над ними координаційний шар, який називають [*Orchestrator*](<Orchestrator>) за аналогією з людиною, що розподіляє партії в оркестрі:

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Services%20to%20Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Services%20to%20Orchestrator.png" alt="Після поділу моноліту на сервіси додається оркестратор, який спілкується з клієнтом і з кожним сервісом." loading="lazy" width=100%/>
</a>
</div>

Перевага в тому, що ваш *Orchestrator* має явний код для кожного сценарію використання, який він покриває, а кожен виконуваний сценарій отримує пов'язаний потік, корутину або об'єкт, тож ви можете під'єднатися до *Orchestrator* і налагоджувати будь-який сценарій використання крок за кроком\. Вам також не потрібно хвилюватися про узгодженість стану сервісів, адже вони пасивні, а всі зміни в системі керуються *Orchestrator*\.

Оркестрація є типовим підходом для однопроцесних \(настільних\) застосунків, де швидше викликати оркестрований модуль і повернутися, ніж надсилати йому повідомлення\. Однак у розподілених системах оркестрація подвоює комунікаційні накладні витрати \(порівняно з [хореографією](<Choreography>) або [спільними даними](<Shared data>)\), бо кожен виклик методу в оркестрований сервіс використовує два повідомлення: запит і підтвердження\.

<a id="roles"></a>

## Ролі

У бекенді, що обслуговує клієнтські запити, *Orchestrator* бере на себе роль [*Facade*](https://refactoring.guru/design-patterns/facade) \[[GoF](<Books referenced#gof>)\] — модуля, який надає та реалізує високорівневий інтерфейс для багатокомпонентної системи\. Він надсилає запити до нижчих сервісів і чекає на їхні підтвердження — режим дії, який можна обгорнути в [*RPC*](https://en.wikipedia.org/wiki/Remote_procedure_call) \(*remote procedure call*\)\. Стан кожного сценарію, який виконує фасад, зберігається у стеку викликів пов'язаного потоку або корутини \(для реалізацій [*Reactor*](<Monolith#single-threaded-reactor-one-thread-one-task>) або [*Half\-Sync/Half\-Async*](<Monolith#inexact-half-synchalf-async-coroutines-or-fibers>) відповідно\) або в окремому об'єкті \(для [*Proactor*](<Monolith#proactor-one-thread-many-tasks>)\)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Facade.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Facade.png" alt="Фасад використовує пари повідомлень запит/підтвердження для комунікації із сервісами, які він оркеструє." loading="lazy" width=100%/>
</a>
</div>

*Facade* також підтримує паралельне опитування сервісів і збирання повернених даних в одне повідомлення через патерни *Splitter* та *Aggregator* із \[[EIP](<Books referenced#eip>)\]\. Це зменшує затримку \(і споживання ресурсів, оскільки вся задача завершується швидше\) для запитів [scatter або gather](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/scatter-gather.html) порівняно з послідовним виконанням\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Facade%20-%20Parallel.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Facade%20-%20Parallel.png" alt="Фасад одночасно ініціює комунікацію з кожним сервісом, який він оркеструє, у стилі fan-out." loading="lazy" width=90%/>
</a>
</div>

Вбудоване й системне програмування — сфери, що займаються автоматизацією [*керування*](<Four kinds of software#control-real-time-hardware-input>) апаратним або розподіленим програмним забезпеченням, — використовують *Orchestrators* як [*Mediators*](https://refactoring.guru/design-patterns/mediator) \[[GoF](<Books referenced#gof>)\] — компоненти, які підтримують узгоджений стан усієї системи \(і, відповідно, будь-якого апаратного забезпечення, яким вона може керувати\), виконуючи системну реакцію на будь-яку спостережувану зміну в будь-якій складовій системи\. Mediator працює в неблокувальному режимі fire-and-forget, який більше характерний для хореографії, що розглядається [нижче](<Choreography>)\. Це також означає, що ви не зможете налагоджувати сценарій використання як потік — бо [у програмному забезпеченні керування немає наперед визначених сценаріїв](https://medium.com/itnext/control-and-processing-software-9011fee8bc66)\!

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Mediator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Mediator.png" alt="Mediator отримує вхідні дані від одного компонента, обробляє їх і ініціює дії в інших компонентах." loading="lazy" width=100%/>
</a>
</div>

Така різниця може корінитися в напрямку потоку керування та інформації: у бекенді він надходить як високорівнева команда, тоді як системи керування реагують на низькорівневі події\.

<a id="dependencies"></a>

## Залежності

Типово *Orchestrator* залежить від кожного сервісу, яким керує\. Це означає, що зміна інтерфейсу або контракту сервісу, спричинена виправленням помилки, додаванням функції чи оптимізацією продуктивності, потребує відповідних змін в *Orchestrator*\. Це прийнятно, оскільки клієнтська високорівнева логіка *Orchestrator* зазвичай розвивається значно швидше, ніж бізнес-правила нижчого шару сервісів; тому команда оркестратора, не обмежена іншими компонентами, що залежать від нього, імовірно, випускатиме релізи набагато частіше за будь-яку іншу команду\. Однак зі зростанням кількості керованих сервісів і довжини їхніх API зростає і обсяг інформації, яку команда *Orchestrator* має пам'ятати, та потік змін, які їй потрібно інтегрувати у свій код\. Для великого проєкту навантаження з підтримки *шару оркестрації* може паралізувати його розробку — це була одна з головних причин занепаду [*Enterprise SOA*](<Service-Oriented Architecture (SOA)#enterprise-soa>), де [*ESB*](<Orchestrator#enterprise-service-bus-esb>) оркеструвала всі взаємодії в системі, зокрема між доменними сервісами та компонентами утилітарного шару\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Orchestrator%20-%20Dependencies.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Orchestrator%20-%20Dependencies.png" alt="Оркестратор залежить від кожного сервісу, який використовує." loading="lazy" width=100%/>
</a>
</div>

Інший варіант, що з'являється в [*Plugins*](<Plugins>) і розвивається в [*Microkernel*](<Microkernel>) та [*Hexagonal Architecture*](<Hexagonal Architecture>), походить із [*інверсії залежностей*](https://en.wikipedia.org/wiki/Dependency_inversion_principle): *Orchestrator* визначає [*SPI*](https://en.wikipedia.org/wiki/Service_provider_interface) \(*service provider interface*\) для кожного сервісу\. Це змушує кожен сервіс залежати від *Orchestrator*, тож одній команді *Orchestrator* не потрібно відстежувати оновлення API багатьох сервісів — натомість вона ініціює зміни у власному темпі\. Однак за такого підходу проєктування SPI потребує координації команд з обох боків, а вже усталений інтерфейс стає важко змінювати\. Найвідоміший приклад модулів, що реалізують SPI, — драйвери ОС\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Microkernel%20-%20Dependencies.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Microkernel%20-%20Dependencies.png" alt="У Microkernel кожен керований сервіс залежить від окремого Service Provider Interface мікроядра." loading="lazy" width=100%/>
</a>
</div>

Ба більше, деякі домени розвивають цю ідею в [*Hierarchy*](<Hierarchy>): коли сервіси реалізують пов'язані поняття, вони можуть відповідати одному SPI, спрощуючи *Orchestrator* \(бо більше не потрібно пам'ятати багато інтерфейсів\)\. Так буває з телекомунікаційними або платіжними шлюзами, а також може траплятися з деревами товарних категорій в онлайн-маркетплейсах\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Hierarchy%20-%20Dependencies.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Hierarchy%20-%20Dependencies.png" alt="В ієрархії кожен дочірній компонент залежить від того самого Service Provider Interface свого батьківського компонента." loading="lazy" width=100%/>
</a>
</div>

Усі види оркестрації дозволяють легко додавати нові сценарії використання, які можуть навіть залучати нові сервіси, бо це нічого не змінює в наявному коді\. Однак видалення або реструктуризація \(поділ чи об'єднання\) раніше інтегрованих сервісів потребує значної роботи в оркестраторі, крім випадку *Hierarchy*, де всі сервіси реалізують той самий інтерфейс, а отже код в *Orchestrator* майже не залежить від конкретної дитини\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Orchestrator%20add%20a%20Use%20Case.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Orchestrator%20add%20a%20Use%20Case.png" alt="Додавання нового сценарію використання до оркестрованої системи змінює лише оркестратор." loading="lazy" width=100%/>
</a>
</div>

<a id="mutual-orchestration"></a>

## Взаємна оркестрація

У деяких системах є кілька сервісів, які мають власні типи клієнтів \(наприклад, працівників різних відділів\)\. Кожен із сервісів намагається обробляти запити своїх клієнтів самостійно, але час від часу все одно потребує допомоги від інших частин системи\. Це створює парадоксальний випадок, коли кілька сервісів оркеструють один одного:

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Mutual%20Orchestration%20-%201.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Mutual%20Orchestration%20-%201.png" alt="Набір сервісів, які викликають один одного під час виконання запитів своїх клієнтів." loading="lazy" width=100%/>
</a>
</div>

Оскільки кожен сервіс залежить від API інших, будь-яка зміна будь-якого інтерфейсу або композиції такої системи потребує згоди й співпраці кожної команди, бо впливає на код усіх сервісів\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Mutual%20Orchestration%20-%202.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Mutual%20Orchestration%20-%202.png" alt="Кожен сервіс залежить від кожного іншого сервісу, який він викликає." loading="lazy" width=100%/>
</a>
</div>

У реальному житті сервіси, ймовірно, шаруваті, а їхні верхні шари діють як внутрішні та зовнішні *Orchestrators*\. Шарування ізолює взаємозалежності до відносно невеликих компонентів [прикладного рівня](<Layers#application-use-cases-or-integration>) і певною мірою розв'язує на перший погляд контрінтуїтивний випадок взаємної оркестрації, адже тепер існує явний, хоч і фрагментований, системний шар оркестрації\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Mutual%20Orchestration%20-%203.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Mutual%20Orchestration%20-%203.png" alt="У Layered Services лише прикладні шари сервісів викликають один одного." loading="lazy" width=100%/>
</a>
</div>

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Mutual%20Orchestration%20-%204.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Mutual%20Orchestration%20-%204.png" alt="У Layered Services лише прикладні шари сервісів є взаємозалежними." loading="lazy" width=100%/>
</a>
</div>

<a id="summary"></a>

## Підсумок

Оркестрація представляє [сценарії використання](<Layers#application-use-cases-or-integration>) як код, дозволяючи оркестрованій системі підтримувати багато складних сценаріїв\. Робота з помилками така ж тривіальна, як коректна обробка винятків\. Цей підхід обмінює продуктивність на ясність\.

| \<\< [Парадигми програмування та архітектури](<Programming and architectural paradigms>) | ^ [Організація комунікації](<Arranging communication>) ^ | [Хореографія](<Choreography>) \>\> |
| --- | --- | --- |
