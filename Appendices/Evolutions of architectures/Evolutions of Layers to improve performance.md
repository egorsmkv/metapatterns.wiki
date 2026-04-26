Є кілька способів поліпшити продуктивність [*шарової системи*](<Layers>)\. Один із них ми вже [обговорили](<Evolutions of Shards that share data#use-space-based-architecture>) для [*Shards*](<Shards>):

- [*Space\-Based Architecture*](<Mesh#space-based-architecture>) розміщує базу даних і бізнес\-логіку поряд та динамічно масштабує їх обидві\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Space-Based%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Space-Based%20Architecture.png" alt="Базу даних перенесено до Data Grid, що дає масштабовану Space-Based Architecture." loading="lazy" width=100%/>
</a>
</div>

Інші способи тут нові, тож заслуговують на докладнішу увагу:

- Об'єднання кількох шарів поліпшує затримку, усуваючи накладні витрати комунікації\.
- Масштабування деяких шарів може поліпшити пропускну здатність, але погіршити затримку\.
- [*Polyglot Persistence*](<Polyglot Persistence>) — це назва для використання кількох спеціалізованих баз даних\.


<a id="merge-several-layers"></a>

## Об'єднати кілька шарів

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Merge.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Merge.png" alt="Прикладний і доменний шари об'єднано." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Layers](<Layers>) або [Monolith](<Monolith>)

<ins>Ціль</ins>: поліпшити продуктивність\.

<ins>Передумова</ins>: шари мають спільну мову програмування, апаратне середовище та якості\.

Якщо розробка вашої системи [завершена](<Architecture and product life cycle#death-the-ultimate-release--monolith>) \(змін не очікується\), і вам справді потрібні додаткові 5% приросту продуктивності, можна спробувати об'єднати все назад у *Monolith* або [*3\-Tier*](<Layers#three-tier-architecture>) систему \(front, back, data\)\.

<ins>Переваги</ins>:

- Дозволяє агресивні оптимізації продуктивності\.
- Систему може стати легше налагоджувати\.


<ins>Недоліки</ins>:

- Код заморожено — його буде значно важче розвивати\.
- Ваші команди втрачають здатність працювати незалежно\.


<ins>Подальші кроки</ins>:

- [*Shard*](<Shards>) усю систему\.


<a id="scale-individual-layers"></a>

## Масштабувати окремі шари

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers_%20Shard.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers_%20Shard.png" alt="Прикладний і доменний шари зашарджено незалежно." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Layers](<Layers>), [Shards](<Shards>), часто [Load Balancer](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) \([Proxy](<Proxy>)\)\.

<ins>Ціль</ins>: масштабувати систему\.

<ins>Передумова</ins>: деякі шари [не мають стану](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) або обмежені [даними одного клієнта](<Shards#temporary-state-create-on-demand-actors>)\.

Можна створити кілька екземплярів шарів; їхня кількість і розгортання можуть [відрізнятися від шару до шару](<Forces, asynchronicity, and distribution#distribution>)\. Це може працювати безшовно, якщо кожен екземпляр шару, що отримує подію, здатну запустити сценарій використання, знає екземпляр наступного шару, з яким треба взаємодіяти\. Інакше вам знадобиться *Load Balancer*\.

<ins>Переваги</ins>:

- Гнучка масштабованість\.
- Краща відмовостійкість\.
- Можливе спільне розгортання з клієнтами\.


<ins>Недоліки</ins>:

- Складніша експлуатація \(більше частин, за якими треба стежити\)\.


<ins>Подальші кроки</ins>:

- [*Space\-Based Architecture*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>) масштабує шар даних\.
- [*Polyglot Persistence*](<Polyglot Persistence>) поліпшує продуктивність шару даних\.


<a id="use-multiple-databases"></a>

## Використати кілька баз даних

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Polyglot%20Persistence.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Polyglot%20Persistence.png" alt="Шар бази даних поділено на спеціалізовані бази даних, що дає Polyglot Persistence." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Layers](<Layers>), [Polyglot Persistence](<Polyglot Persistence>)\.

<ins>Ціль</ins>: оптимізувати продуктивність обробки даних\.

<ins>Передумова</ins>: є ізольовані сценарії використання для даних або їхніх підмножин\.

Якщо ви відокремили *команди* \(запити запису\) від *запитів* \(запити читання\), можна обслуговувати запити через [репліки бази даних лише для читання](<Polyglot Persistence#read-only-replicas>), а основну базу даних зарезервувати для команд\.

Якщо типи ваших даних або алгоритми обробки даних відрізняються, можна розгорнути кілька [спеціалізованих баз даних](<Polyglot Persistence#specialized-databases>), кожна з яких відповідає окремій підмножині ваших потреб\. Це дозволяє досягти найкращої продуктивності в дуже різних випадках\.

<ins>Переваги</ins>:

- Найкраща продуктивність для всіх сценаріїв використання\.
- Готові спеціалізовані алгоритми обробки даних\.
- Реплікація може допомогти з відновленням після помилок\.


<ins>Недоліки</ins>:

- Комусь доведеться вивчити й адмініструвати всі ці бази даних\.
- Підтримання узгодженості баз даних потребує зусиль, а затримка реплікації може негативно вплинути на UX\.


<ins>Подальші кроки</ins>:

- Обслуговуйте запити читання й запису різними бекендами згідно з [*Command\-Query Responsibility Segregation \(CQRS\)*](<Layered Services#command-query-responsibility-segregation-cqrs>)\.
- Розділіть бекенд на [*сервіси*](<Services>), що відповідають уже відокремленим базам даних\.


| \<\< [Еволюції Layers, що допомагають великим проєктам](<Evolutions of Layers that help large projects>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Еволюції Layers для здобуття гнучкості](<Evolutions of Layers to gain flexibility>) \>\> |
| --- | --- | --- |
