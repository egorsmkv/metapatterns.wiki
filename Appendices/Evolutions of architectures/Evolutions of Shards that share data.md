Одна з проблем, властивих [*Shards*](<Shards>), — координація розгорнутих екземплярів, особливо якщо їхні дані стають зв'язаними\. Найпряміше розв'язання — дозволити екземплярам працювати з компонентом, що обгортає спільні дані:

- Якщо потрібно спільно використовувати весь набір даних, його можна винести в шар [*Shared Repository*](<Shared Repository>)\.
- Якщо колізії даних допустимі, [*Space\-Based Architecture*](<Mesh#space-based-architecture>) обіцяє низьку затримку й динамічну масштабованість\.
- Якщо зв'язаною стає частина даних системи, лише цю частину можна перенести до *Shared Repository*, через що кожен екземпляр керуватиме двома сховищами даних: [приватним і спільним](<Polyglot Persistence#private-and-shared-databases>)\.
- Інший варіант — виділити [*сервіс*](<Services>), який володітиме зв'язаними даними й завжди розгортатиметься як один екземпляр\. Решта частин системи стають зв'язаними з цим сервісом, а не одна з одною\.


<a id="move-all-the-data-to-a-shared-repository"></a>

## Перенести всі дані до Shared Repository

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20to%20Shared%20DB.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20to%20Shared%20DB.png" alt="Дані шардів переходять до спільної бази даних. Shards стають безстановими й розгортаються за балансувальником навантаження." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Pool](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) \([Shards](<Shards>)\), [Shared Database](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) \([Shared Repository](<Shared Repository>)\), [Load Balancer](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) \([Proxy](<Proxy>)\), [Layers](<Layers>)\.

<ins>Ціль</ins>: не боротися зі зв'язуванням shards, зберегти простоту\.

<ins>Передумова</ins>: система не перебуває під тиском розміру даних або затримки \(які можна усунути подальшими еволюціями\)\.

Якщо shard має доступатися до даних, що належать будь\-якому іншому shard, передумова незалежності shards починає розсипатися\. Заберіть усі дані всіх shards і, якщо можете, виштовхніть їх у *Shared Database* \(даних може бути забагато або доступ до бази даних може бути надто повільним\)\. Оскільки всі shards стають ідентичними, ви, ймовірно, додасте *Load Balancer*\.

<ins>Переваги</ins>:

- Ви можете вибрати одну з багатьох доступних спеціалізованих баз даних\.
- Безстанові екземпляри основного застосунку стають динамічно масштабованими\.
- Відмова одного екземпляра зачіпає небагатьох користувачів\.
- [*Canary Release*](https://martinfowler.com/bliki/CanaryRelease.html) підтримується\.


<ins>Недоліки</ins>:

- База даних обмежує масштабованість і продуктивність системи\.
- *Load Balancer* і *Shared Database* збільшують затримку та є єдиними точками відмови\.


<ins>Подальші кроки</ins>:

- [*Hexagonal Architecture*](<Hexagonal Architecture>) дозволить у майбутньому змінити базу даних\.
- [*Space\-Based Architecture*](<Mesh#space-based-architecture>) зменшує затримку, розміщуючи підмножини даних і ваш застосунок поряд\.
- [*Polyglot Persistence*](<Polyglot Persistence>) використовує кілька спеціалізованих баз даних, часто відокремлюючи команди й запити\. Це може суттєво розвантажити основну \(записувану\) базу даних\.
- [*CQRS*](<Layered Services#command-query-responsibility-segregation-cqrs>) іде ще далі, обробляючи запити читання й запису окремими *сервісами*\.


<a id="use-space-based-architecture"></a>

## Використати Space\-Based Architecture

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20to%20Space-Based%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20to%20Space-Based%20Architecture.png" alt="Дані шардів переходять до Data Grid, що дає Space-Based Architecture." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Space\-Based Architecture](<Mesh#space-based-architecture>) \([Mesh](<Mesh>), [Shared Repository](<Shared Repository>)\), [Shards](<Shards>), [Layers](<Layers>)\.

<ins>Ціль</ins>: не боротися зі зв'язуванням між shards, підтримувати високу продуктивність\.

<ins>Передумова</ins>: колізії даних прийнятні\.

*Space\-Based Architecture* — це *Mesh* вузлів, які складаються із застосунку й кешованої підмножини даних системи\. Вузол транслює будь\-які зміни своїх даних іншим вузлам і може запитувати в інших вузлів будь\-які потрібні йому дані\. Разом вузли *Mesh* тримають увесь набір даних кешованим у пам'яті\.

Хоча *Space\-Based Architecture* може надавати кілька режимів роботи, включно з репліками [single write / multiple read](<Polyglot Persistence#read-only-replicas>), вона найефективніша, коли між її вузлами немає синхронізації запису, тобто узгодженість даних жертвується заради продуктивності й масштабованості\.

<ins>Переваги</ins>:

- Необмежена динамічна масштабованість\.
- Доступні готові рішення\.
- Відмова одного екземпляра зачіпає небагатьох користувачів\.


<ins>Недоліки</ins>:

- Вибирайте одне: колізії даних або посередня продуктивність\.
- Низька затримка підтримується лише для наборів даних, що поміщаються в пам'ять одного вузла\.
- Висока експлуатаційна вартість, бо вузли обмінюються величезними обсягами даних\.
- Немає підтримки аналітичних запитів\.


<a id="use-a-shared-repository-for-a-coupled-subset-of-the-data"></a>

## Використати Shared Repository для зв'язаної підмножини даних

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20add%20Shared%20DB.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20add%20Shared%20DB.png" alt="Зв'язану підмножину даних системи збережено у спільному репозиторії, тоді як основний масив даних зашарджено." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Shards](<Shards>), [Private and Shared Databases](<Polyglot Persistence#private-and-shared-databases>) \([Polyglot Persistence](<Polyglot Persistence>)\), [Shared Database](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) \([Shared Repository](<Shared Repository>)\), [Layers](<Layers>)\.

<ins>Ціль</ins>: розв'язати зв'язування між shards без втрати продуктивності\.

<ins>Передумова</ins>: shards зв'язані через невелику підмножину даних\.

Якщо до підмножини даних звертаються всі shards, цю підмножину можна перенести до окремої бази даних, яка, ймовірно, буде швидкою хоча б тому, що вона мала\. Використання розподіленої бази даних, яка тримає свої дані синхронізованими на всіх shards, може бути ще швидшим\.

Цей підхід нагадує [*Shared Kernel*](https://ddd-practitioners.com/home/glossary/bounded-context/bounded-context-relationship/shared-kernel/) \[[DDD](<Books referenced#ddd>)\]\.

<ins>Переваги</ins>:

- Ви можете вибрати одну з багатьох доступних спеціалізованих баз даних\.


<ins>Недоліки</ins>:

- *Shared Database* збільшує затримку й є єдиною точкою відмови\.


<a id="split-a-service-with-the-coupled-data"></a>

## Виділити сервіс зі зв'язаними даними

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20split%20Shared%20Service.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20split%20Shared%20Service.png" alt="Зв'язану бізнес-логіку й дані відокремлено від shards у спільний singleton-сервіс." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Services](<Services>), [Shards](<Shards>)\.

<ins>Ціль</ins>: розв'язати зв'язування між shards гідним способом\.

<ins>Передумова</ins>: частина домену, що спричиняє зв'язування між shards, слабко зв'язана з рештою домену\.

Якщо частина домену надто згуртована, щоб її шардити, ми часто можемо перенести її з основного застосунку в окремий сервіс\. Так основний застосунок лишається зашардженим, тоді як новий сервіс існує як один екземпляр\. У рідкісних випадках є шанс повторно зашардити новий сервіс із ключем sharding, відмінним від того, що використовується для sharding основного застосунку\.

Цей підхід нагадує [*Shared Kernel*](https://ddd-practitioners.com/home/glossary/bounded-context/bounded-context-relationship/shared-kernel/) \[[DDD](<Books referenced#ddd>)\]\.

<ins>Переваги</ins>:

- Основний код має стати трохи простішим\.
- Новий сервіс можна віддати новій команді\.
- Новий сервіс може вибрати базу даних, що найкраще відповідає його потребам\.


<ins>Недоліки</ins>:

- Тепер важко спільно використовувати дані між новим сервісом і основним застосунком\.
- Сценарії, що використовують новий сервіс, важче налагоджувати\.
- Використання додаткового сервісу має помірну втрату продуктивності\.


| \<\< [Еволюції Monolith, що спираються на Plugins](<Evolutions of a Monolith that rely on Plugins>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Еволюції Shards, що спільно використовують логіку](<Evolutions of Shards that share logic>) \>\> |
| --- | --- | --- |
