Один із головних недоліків монолітної архітектури — її брак масштабованості: одного запущеного екземпляра вашої системи може не вистачити для обслуговування всіх клієнтів, скільки б ресурсів ви в нього не додавали\. Якщо це ваш випадок, варто розглянути [*Shards*](<Shards>) — *кілька екземплярів* моноліту\. Є такі варіанти:

- Самокеровані [*Shards*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) — кожен екземпляр володіє частиною даних системи й може взаємодіяти з усіма іншими екземплярами \(утворюючи [*Mesh*](<Mesh>)\)\.
- *Shards* із [*Sharding Proxy*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) — кожен екземпляр володіє частиною даних системи й покладається на зовнішній компонент, який вибирає shard для клієнта\.
- [*Pool of stateless instances*](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) із [*Load Balancer*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) і [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) — будь\-який екземпляр може обробити будь\-який запит, але база даних обмежує пропускну здатність\.
- [*Stateful instance per client*](<Shards#temporary-state-create-on-demand-actors>) із зовнішнім персистентним сховищем — кожен екземпляр володіє даними, пов'язаними зі своїм клієнтом, і працює у віртуальному середовищі \(тобто у веббраузері або [actor framework](<Services#distributed-runtime-backend-actors>)\)\.


<a id="implement-a-mesh-of-self-managed-shards"></a>

## Реалізувати Mesh самокерованих shards

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Mesh%20of%20Shards.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Mesh%20of%20Shards.png" alt="Кілька екземплярів monolith запущено як взаємодіючі shards, кожен із яких містить підмножину даних системи." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Sharding](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) \([Shards](<Shards>)\), [Mesh](<Mesh>)\.

<ins>Ціль</ins>: масштабувати застосунок із низькою затримкою та слабко зв'язаними даними\.

<ins>Передумова</ins>: дані застосунку можна розділити на напівнезалежні частини\.

Можна запустити кілька екземплярів застосунку \(*shards*\), де кожен екземпляр володіє частиною даних\. Наприклад, чат може розгорнути 16 серверів, кожен із яких відповідає за підмножину користувачів, чиї хешовані імена закінчуються конкретними 4 бітами \(від 0 до 15\)\. Однак деякі сценарії \(перейменування користувача, додавання контакту\) можуть вимагати взаємодії між shards\. І що сильніше зв'язаними стають shards, то складніший *mesh engine* потрібен для підтримки їхніх взаємодій, аж до реалізації розподілених транзакцій; на цьому етапі ви вже написали розподілену базу даних\.

<ins>Переваги</ins>:

- Система масштабується до наперед визначеної кількості екземплярів\.
- Ідеальна відмовостійкість, якщо реалізовано [replication](<Shards#persistent-copy-replica>) і відновлення після помилок\.
- Затримка лишається низькою\.


<ins>Недоліки</ins>:

- Пряма комунікація між shards \(логіка mesh engine\), імовірно, буде досить складною\.
- Intershard transactions повільні та/або складні й можуть пошкодити дані, якщо недостатньо протестовані\.
- Клієнт має знати, яким shards належать його дані, щоб скористатися низькою затримкою\. На боці клієнта можна використати [*Ambassador*](<Proxy#on-the-client-side-ambassador>) [*Sharding Proxy*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>)\.


<a id="split-data-to-isolated-shards-and-add-a-sharding-proxy"></a>

## Розділити дані на ізольовані shards і додати Sharding Proxy

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Isolated%20Shards%20with%20Load%20Balancer.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Isolated%20Shards%20with%20Load%20Balancer.png" alt="Кілька екземплярів monolith, кожен із підмножиною даних системи, запущено за sharding proxy." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Sharding](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) \([Shards](<Shards>)\), [Sharding Proxy](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) \([Proxy](<Proxy>)\), [Layers](<Layers>)\.

<ins>Ціль</ins>: масштабувати застосунок із даними, придатними до нарізання\.

<ins>Передумова</ins>: дані застосунку можна нарізати на незалежні, самодостатні частини\.

Якщо всі дані, з якими користувач працює прямо або опосередковано, ніколи не доступаються іншими користувачами, можна розгорнути кілька незалежних екземплярів \(*shards*\) застосунку, кожен із власним екземпляром бази даних\. Спеціальний вид *Proxy*, що називається *Sharding Proxy*, перенаправляє користувацький запит до shard, який має дані користувача\.

<ins>Переваги</ins>:

- Ідеальна статична \(наперед визначена кількість екземплярів\) масштабованість\.
- Відмова shard не впливає на користувачів інших shards\.
- [*Canary Release*](https://martinfowler.com/bliki/CanaryRelease.html) підтримується\.


<ins>Недоліки</ins>:

- *Sharding Proxy* є єдиною точкою відмови, якщо його не [*replicated*](<Shards#persistent-copy-replica>), і збільшує затримку, якщо його не розгорнуто як [*Ambassador*](<Proxy#on-the-client-side-ambassador>)\.


<a id="separate-the-data-layer-and-add-a-load-balancer"></a>

## Відокремити шар даних і додати Load Balancer

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Stateless%20Shards%20with%20Shared%20DB.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Stateless%20Shards%20with%20Shared%20DB.png" alt="Monolith перетворено на безстанові екземпляри, які працюють за балансувальником навантаження і звертаються до спільної бази даних." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Pool](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) \([Shards](<Shards>)\), [Shared Repository](<Shared Repository>), [Load Balancer](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) \([Proxy](<Proxy>)\), [Layers](<Layers>)\.

<ins>Ціль</ins>: досягти масштабованості з малими зусиллями\.

<ins>Передумова</ins>: є персистентні дані керованого розміру\.

Коли дані переходять в окремий шар \([*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) або [*Shared File System*](<Shared Repository#shared-file-system>)\), застосунок стає безстанним, і його екземпляри можна створювати та знищувати динамічно залежно від навантаження\. Однак *Shared Repository* стає вузьким місцем системи, якщо не використовується [*Space\-Based Architecture*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>)\.

<ins>Переваги</ins>:

- Легко реалізувати\.
- Динамічна масштабованість\.
- Відмова одного екземпляра зачіпає небагатьох користувачів\.
- [*Canary Release*](https://martinfowler.com/bliki/CanaryRelease.html) підтримується\.


<ins>Недоліки</ins>:

- База даних обмежує масштабованість і продуктивність системи\.
- *Load Balancer* і *Shared Repository* збільшують затримку та є єдиними точками відмови\.


<a id="dedicate-an-instance-to-each-client"></a>

## Присвятити екземпляр кожному клієнту

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Instance%20per%20Client.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Instance%20per%20Client.png" alt="Кожному користувачу виділяється тимчасовий екземпляр підсистеми, який завантажує його дані на початку сесії і зберігає всі зміни до бази даних." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Create on Demand](<Shards#temporary-state-create-on-demand-actors>) \([Shards](<Shards>)\), [Shared Repository](<Shared Repository>), [Virtualizer](<Microkernel#virtualizer-hypervisor-container-orchestrator-distributed-runtime>) \([Microkernel](<Microkernel>)\), [Layers](<Layers>)\.

<ins>Ціль</ins>: дуже низька затримка, динамічна масштабованість та ізоляція відмов\.

<ins>Передумова</ins>: дані кожного клієнта малі й незалежні від даних інших клієнтів\.

Кожен клієнт отримує екземпляр застосунку, який попередньо завантажує його дані в пам'ять\. Так усі дані миттєво доступні, а помилка обробки одного клієнта ніколи не впливає на інших клієнтів\. Оскільки системи зазвичай мають від тисяч до мільйонів клієнтів, запускати процес на кожного клієнта неефективно\. Натомість використовують легші сутності: вебзастосунок у браузері або *actor* у [розподіленому фреймворку](<Services#distributed-runtime-backend-actors>)\.

<ins>Переваги</ins>:

- Майже ідеальна динамічна масштабованість \(обмежена шаром персистентності\)\.
- Добра затримка, бо все відбувається в оперативній пам'яті\.
- Ізоляція відмов — одна з можливостей розподілених фреймворків\.
- Фреймворки доступні готовими\.


<ins>Недоліки</ins>:

- Фреймворки віртуалізації схильні вносити втрату продуктивності\.
- Може знадобитися вивчити нетипову технологію\.
- Масштабованість і продуктивність усе ще обмежені спільним шаром персистентності\.


## Подальші кроки

У більшості випадків *sharding* мало що змінює всередині застосунку, тому спільні еволюції для [*Monolith*](<Monolith>) \(до [*Layers*](<Layers>), [*Services*](<Services>) і [*Pipeline*](<Pipeline>)\) лишаються застосовними після sharding\. Зосередимося на їхній масштабованості:

- [*Layers*](<Layers>) можна масштабувати \(часто дуже суттєво\) і розгортати окремо, як [показує приклад *Three\-Tier Architecture*](<Forces, asynchronicity, and distribution#distribution>)\.
- [*Services*](<Services>) дозволяють subdomains масштабуватися незалежно за допомогою [*Load Balancers*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) або [*Middleware*](<Middleware>)\. Вони також поліпшують продуктивність зберігання даних, бо кожен сервіс використовує власну базу даних, яку часто вибирають так, щоб вона найкраще відповідала його окремим потребам\.
- Гранулярне масштабування можна застосувати до [*Pipelines*](<Pipeline>), але в багатьох випадках це не має особливого сенсу, бо компоненти pipeline зазвичай легкі й не мають стану, що робить масштабування pipeline як цілого простим\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Shards%20-%20Further%201.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Shards%20-%20Further%201.png" alt="Діаграми Layers з індивідуальним масштабуванням, Services із middleware та індивідуальним масштабуванням, і pipeline, масштабованого як ціле." loading="lazy" width=100%/>
</a>
</div>

Є специфічні еволюції [*Shards*](<Shards>), що працюють із їхніми недоліками:

- [*Space\-Based Architecture*](<Mesh#space-based-architecture>) повторно реалізує [*Shared Repository*](<Shared Repository>) за допомогою [*Mesh*](<Mesh>)\. Її головна мета — зробити шар даних динамічно масштабованим, але точні результати обмежені [теоремою CAP](https://en.wikipedia.org/wiki/CAP_theorem), тому, залежно від режиму дії, вона може надати дуже високу продуктивність без гарантій узгодженості для малого набору даних або прийнятну продуктивність для величезного набору даних\. Вона поєднує найкращі риси stateful [*Shards*](<Shards>) і [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) \(будучи варіантом еволюції для обох\), але може бути досить дорогою в експлуатації й не має алгоритмічної підтримки аналітичних запитів\.
- [*Orchestrator*](<Orchestrator>) є дзеркальним відображенням [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>), ще одним варіантом реалізації сценаріїв використання, які працюють із даними кількох shards без потреби, щоб shards взаємодіяли між собою\. Stateless *Orchestrators* масштабуються ідеально, але можуть пошкодити дані, якщо два з них пишуть у перетинний набір записів\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Shards%20-%20Further%202.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Shards%20-%20Further%202.png" alt="Діаграми Space-Based Architecture, що реплікує дані, і Shards із кількома orchestrators." loading="lazy" width=100%/>
</a>
</div>

| \<\< [Еволюції архітектур](<Evolutions of architectures>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Еволюції Monolith, що приводять до Layers](<Evolutions of a Monolith that result in Layers>) \>\> |
| --- | --- | --- |
