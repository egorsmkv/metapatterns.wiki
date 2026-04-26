Розгляньмо найпростіший можливий [метапатерн](<Metapatterns>) — *Monolith* — і подивімося, чого він може нас навчити\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Monolith.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Main/Monolith.png" alt="Діаграма для Monolith у координатах abstractness-subdomain-sharding." loading="lazy" width=100%/>
</a>
</div>

*Keep it simple, stupid\!* Якщо вам не потрібен модульний дизайн, навіщо ускладнювати?

<ins>Відомий як:</ins> Monolith, Monolithic Architecture\.

<ins>Структура:</ins> моноблок без сильної внутрішньої модульності\.

<ins>Тип:</ins> топологія системи, корінь ієрархії метапатернів\.

| *Переваги* | *Недоліки* |
| --- | --- |
| Швидкий старт розробки | Швидко деградує зі зростанням проєкту |
| Просте налагодження | Важко розробляти кількома командами |
| Найкраща latency | Не масштабується |
| Низьке споживання ресурсів | Не підтримує conflicting forces |
| Стан системи самоконсистентний | Будь\-який збій валить усю систему |

<ins>Посилання:</ins> [Big Ball of Mud](http://www.laputan.org/mud/) для філософського обговорення, [моя стаття](https://itnext.io/introduction-to-software-architecture-with-actors-part-2-on-handling-messages-940c62cb06dc) і \[[POSA2](<Books referenced#posa2>)\] для підтипів *Monolith*, обговорення Martin Fowler про [початок розробки з *Monolith*](https://martinfowler.com/bliki/MonolithFirst.html), \[[MP](<Books referenced#mp>)\] для [визначення *monolithic hell*](https://livebook.manning.com/book/microservices-patterns/chapter-1/25) і пост із [досвідом з перших рук](https://news.ycombinator.com/item?id=18442941)\.

Ми відмежовуємося від [визначення *Monolith* у systems architecture](<Ambiguous patterns#monolith>) як єдиної одиниці розгортання, бо наш головний фокус — внутрішня структура систем\. Натомість ми використовуватимемо старе визначення *monolithic* застосунку як згуртованої грудки коду без помітних компонентів \[[GoF](<Books referenced#gof>), [POSA1](<Books referenced#posa1>)\]\.

*Monolith* є немодульним \(не поділеним інтерфейсами\) вздовж усіх структурних вимірів\. Його повна згуртованість є і благословенням \(single\-step debugging, system\-wide optimizations\), і прокляттям \(messy code, відсутність масштабованості розробки й розгортання, нульова гнучкість\)\.

### Продуктивність

З одного боку, monolithic applications дають ідеальні можливості для оптимізації продуктивності, бо кожен фрагмент коду легко доступний з будь\-якого іншого\. З іншого боку, якщо застосунок stateful, доступ до стану може [обмежити виграш продуктивності](https://stackoverflow.com/questions/16571381/degrading-performance-when-increasing-number-of-cores) від використання кількох ядер CPU\. Крім того, великі *Monoliths* можуть стати надто хаотичними, щоб програмісти могли щось знайти, і надто складними та крихкими, щоб реалізувати будь\-які non\-local optimizations, здатні радикально покращити продуктивність\.

> Є багато видів bottlenecks, які обмежують продуктивність застосунку\. Щойно ви зміните код для використання кількох ядер CPU, може виявитися, що throughput програми [обмежений](https://en.wikipedia.org/wiki/Resource_contention) швидкістю жорсткого диска або мережевого інтерфейсу\. А коли ви оновите їх обох, то цілком можете натрапити на щось тонше, наприклад OS interrupts або [CPU cache coherence](https://www.youtube.com/watch?v=wGSSUSeaLgA)\.

Загалом крихітні *Monoliths* забезпечують найкращу latency і throughput на ядро CPU\. Більші performance\-critical проєкти можуть потребувати поділу коду на [*Layers*](<Layers>) або [*Services*](<Services>), щоб будь\-яка вручну оптимізована частина лишалася достатньо малою для керування\. Вищий throughput досяжний через розподілення програмного забезпечення між кількома комп'ютерами: [*Shards*](<Shards>) використовують кілька копій усієї системи, тоді як [*Pipeline*](<Pipeline>) може запускати кожен крок обробки даних на окремому сервері\.

### Залежності

Хоча *Monolith* є одним модулем, тобто між його частинами немає залежностей \(насправді все залежить від усього\), він усе одно може залежати від зовнішніх компонентів або сервісів, які використовує\. Такі залежності схильні спричиняти [*vendor lock\-in*](https://en.wikipedia.org/wiki/Vendor_lock-in) або робити програмне забезпечення залежним від ОС чи hardware\. [*Hexagonal Architecture*](<Hexagonal Architecture>) \(включно з [*MVP*](<Hexagonal Architecture#model-view-presenter-mvp-model-view-adapter-mva-model-view-viewmodel-mvvm-model-1-mvc1-document-view>) і [*MVC*](<Hexagonal Architecture#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine>)\) відв'язує монолітну реалізацію від її залежностей, ізолюючи останні за [*Adapters*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>)\.

### Застосовність

*Monolith* <ins>добре підходить</ins> для випадків, яким шкодить введення модульності:

- *Крихітні проєкти\.* Проєкт відносно малий \(менше 10 000 рядків\), а вимоги ніколи не зміняться \(наприклад, потрібно реалізувати застосунок для виконання конкретного математичного обчислення або бібліотеку, що підтримує усталений communication protocol\)\.
- *Ultra optimization\.* У вас уже є робоча й ретельно оптимізована система, але вам усе ще потрібні додаткові 5% продуктивності, досяжні через об'єднання всіх компонентів\.
- *Низька latency\.* Якщо потрібна ultra low latency для всього застосунку, будь\-яка асинхронна комунікація між його модулями неприйнятна\. Приклад: high\-frequency trading\.
- *Прототипування\.* Ви пишете прототип у домені, з яким не знайомі, і в процесі збираєте вимоги\. Шанси правильно з першого разу визначити weakly coupled subdomains \(які мають стати modules або services\) [доволі низькі](https://martinfowler.com/bliki/MonolithFirst.html), а неправильні межі модулів гірші, ніж відсутність модулів узагалі\. [На пізніших етапах](<Architecture and product life cycle>) проєкту, коли ви краще знатимете домен і користувачі схвалять початкову реалізацію, ви зможете розділити систему на компоненти значно краще, якщо й коли це знадобиться\. Водночас ви вже можете знати достатньо, щоб застосувати [*Layers*](<Layers>) або [*Hexagonal Architecture*](<Hexagonal Architecture>), які зберігають бізнес\-логіку монолітною, ізолюючи її від периферії та сторонніх бібліотек\.
- *Quick and dirty\.* У вас закінчуються час і гроші, і потрібно показати клієнтам щось просто зараз\. Немає часу думати, немає грошей доводити код до ідеалу, і післязавтра не настане\.


*Monolith* <ins>варто уникати</ins>, коли нам потрібні модулі:

- *Несумісні forces\.* Для різних підмножин функціональності є [conflicting *forces*](<Forces, asynchronicity, and distribution#conflicting-forces>) \(нефункціональні вимоги\)\. Вони потребують розділення системи на \(зазвичай асинхронні\) компоненти, кожен із яких спеціально спроєктований для задоволення власної підмножини forces\. Ваш головний інструмент — ретельний вибір відповідних технологій і архітектур для кожного компонента, що може дати проєкту змогу задовольнити всі нефункціональні вимоги, навіть якщо під час початкового аналізу задача здається неможливою\.
- *Довготривалі проєкти\.* Проєкт розвиватиметься з часом, і ви вважаєте, що можете передбачити загальний напрям майбутніх змін\. Модульність дає гнучкість, яка вам точно знадобиться\.
- *Більші codebases\.* Проєкт виростає понад середній розмір \(100 000 рядків коду\)\. Якщо не розділити його на менші компоненти, він виросте в [monolithic hell](https://livebook.manning.com/book/microservices-patterns/chapter-1/25), де розробка й налагодження сповільнюватимуться рік за роком, доки не досягнуть [terminal stage](https://news.ycombinator.com/item?id=18442941)\. Повільна розробка — це марнування грошей, і на зарплати, і на time to market\.
- *Кілька команд\.* Над проєктом працює кілька команд\. Міжкомандна комунікація складна й схильна до помилок, а об'єднання кількох команд відоме тим, що сильно знижує продуктивність програмістів \(яка досягає піку в командах із 5 або менше людей\)\. Явні інтерфейси між компонентами формалізують взаємозалежності між командами, знижуючи communication overhead\.
- *Fault tolerance\.* Ваш домен потребує відмовостійкості, що майже неможливо для великих монолітних застосунків\.
- *Resource\-limited\.* Ваш проєкт надто ресурсоємний для commodity hardware\. Навіть якщо зараз купити найкращий сервер під його потреби, завтра \(або на наступну Black Friday\) він захоче більше\.
- *Distributed setup\.* Ваш проєкт має працювати на кількох апаратних пристроях\. Один із типових прикладів — [web service](<Forces, asynchronicity, and distribution#distribution>) із frontend і backend\.


### Зв'язки

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Monolith.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Relations/Monolith.png" alt="Проміжні архітектури між Monolith і розподіленими Shards, Layers та Services." loading="lazy" width=100%/>
</a>
</div>

*Monolith*:

- Може бути розширений [*Proxy*](<Proxy>) або перетворений на [*Hexagonal Architecture*](<Hexagonal Architecture>) чи [*Plugins*](<Plugins>)\.
- Дає [*Layers*](<Layers>), [*Services*](<Services>) або [*Shards*](<Shards>), якщо розділити його вздовж вимірів *abstractness*, *subdomain* або *sharding* відповідно\. Усі відомі архітектури є комбінаціями цих трьох метапатернів\.
- Дає погляд з висоти на будь\-яку архітектуру\.


## Варіанти за внутрішньою структурою

*Monoliths* — це атоми, з яких створюють складніші архітектури; непрозорі будівельні блоки, кожен із яких задовольняє узгоджений набір forces\. Будь\-який окремий компонент складнішої архітектури або є монолітним, або інкапсулює інший архітектурний патерн, який можна розкласти на *Monoliths*, а будь\-яка архітектура виглядає монолітною для своїх клієнтів\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/MonolithAsUnzoomed.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/MonolithAsUnzoomed.png" alt="Sandwich Architecture виглядає як monolith, коли деталі її внутрішньої структури опущено." loading="lazy" width=100%/>
</a>
</div>

Є непорозуміння, бо *software architecture* досліджує внутрішність *applications* на рівні *modules* або навіть класів, тоді як *systems architecture* має справу з *distributed systems* і оперує *deployment units*, які часто містять кілька modules або навіть applications\. Кожна гілка архітектури [називає](<Ambiguous patterns#monolith>) свою атомарну одиницю *Monolith*, тому термін закріпився і за *module that cannot be subdivided*, як у \[[GoF](<Books referenced#gof>)\] і \[[POSA1](<Shared Repository#blackboard>)\], і за *\(sub\)system which must be deployed together*, як у сучасній літературі\.

Оскільки ми прагнемо побудувати єдину класифікацію для розподілених і локальних систем, нам потрібно трактувати обидва види компонентів однаково, незалежно від того, чи це [distributed services](<Services#distributed-services-service-based-architecture-space-based-architecture-microservices>), [co\-located *Actors*](<Services#distributed-runtime-backend-actors>) або [in\-process modules](<Services#asynchronous-modules-modular-monolith-modulith-embedded-actors>)\. Тому в межах цієї книжки ми дотримуватимемося визначення *Monolith* із \[[GoF](<Books referenced#gof>)\]: “Tight coupling leads to *monolithic* systems, where you can't change or remove a class without understanding and changing many other classes”\. Водночас нам потрібно врахувати кілька некоректних назв із system architecture\.

### True Monolith, Big Ball of Mud

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/True%20Monolith.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/True%20Monolith.png" alt="Квадрат, що представляє немодульний monolith." loading="lazy" width=83%/>
</a>
</div>

Справжній *Monolith* має [нечітку внутрішню структуру](http://laputan.org/mud/)\. Якщо в нього є компоненти, вони настільки тісно зв'язані, що вся система поводиться як один згуртований модуль\. Саме це ми досліджуємо в цьому розділі\.

### \(inexact\) Lambda Monolith, Monolambda, [Lambdalith](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Lambdalith.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Lambdalith.png" alt="Екземпляри stateless component між load balancer і database." loading="lazy" width=80%/>
</a>
</div>

[*Monolambda*](https://jesseduffield.com/Notes-On-Lambda/) або [*Lambdalith*](https://theburningmonk.com/2025/03/the-pros-and-cons-of-lambdalith/) — це динамічний [*Pool* stateless instances](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) системи\. Хоча кожен екземпляр може містити [*layers*](<Layers>) або [*subdomain modules*](<Services#synchronous-modules-modular-monolith-modulith>), ціле часто називають *Monolith* [тому, що воно розгортається як одна одиниця](<Ambiguous patterns#monolith>)\.

### \(misapplied\) [Layered Monolith](<Layers#synchronous-layers-layered-monolith>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Layered%20Monolith.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Layered%20Monolith.png" alt="Application, domain і infrastructure layers." loading="lazy" width=81%/>
</a>
</div>

Коли кажуть [*Layered Monolith*](<Layers#synchronous-layers-layered-monolith>) \[[FSA](<Books referenced#fsa>)\], мають на увазі нерозподілений застосунок із layered structure, тобто справжню архітектуру [*Layers*](<Layers>), яку буде розглянуто у відповідному розділі\. Його називають *Monolith* [лише тому, що він не розподілений](<Ambiguous patterns#monolith>)\. Водночас *Layers* схожі на *Monolith* у багатьох аспектах, включно з простим налагодженням і ризиком перерости comfort zone розробників\.

### \(misapplied\) [Modular Monolith](<Services#synchronous-modules-modular-monolith-modulith>) \(Modulith\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Modular%20Monolith.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Modular%20Monolith.png" alt="Діаграма subdomain services." loading="lazy" width=88%/>
</a>
</div>

[*Modular Monolith*](<Services#asynchronous-modules-modular-monolith-modulith-embedded-actors>) \(*Modulith*\) \[[FSA](<Books referenced#fsa>)\] — це single\-process application, поділений на modules, що відповідають subdomains\. Якщо modules комунікують через in\-process messaging, архітектура майже ідентична coarse\-grained [*Actors*](<Services#actors>), тому вона є *Monolith* лише за назвою\. *Modulith* [є різновидом](https://en.wikipedia.org/wiki/Duck_typing) [*Services*](<Services>): він підтримує розробку кількома командами, а асинхронний варіант важко налагоджувати\. Зв'язок із *Monolith* здебільшого обмежується неможливістю масштабувати окремі частини системи\.

### \(misapplied\) [Distributed Monolith](<Service-Oriented Architecture (SOA)#distributed-monolith>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Distributed%20Monolith.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Distributed%20Monolith.png" alt="Distributed monolith як три шари services." loading="lazy" width=100%/>
</a>
</div>

[*Distributed Monolith*](<Service-Oriented Architecture (SOA)#distributed-monolith>) \[[MP](<Books referenced#mp>)\] — це сильно розподілена система \(зазвичай [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>) або [*Services*](<Services>)\), де всі компоненти все ще потрібно розгортати разом через їхні взаємозалежності\. Кажуть, що він має недоліки і *Monolith* \(низька відмовостійкість та зв'язані release cycles\), і *Services* \(погана debuggability, висока latency й operational complexity\)\.

### \(inexact\) [Plugins](<Plugins>) and [Hexagonal Architecture](<Hexagonal Architecture>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Hexagonal%20Monolith.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Hexagonal%20Monolith.png" alt="Hexagonal Architecture з adapters між core і кожним компонентом, з яким core взаємодіє." loading="lazy" width=93%/>
</a>
</div>

[*Plugins*](<Plugins>) і [*Hexagonal Architecture*](<Hexagonal Architecture>) розширюють \(sub\)system зовнішніми компонентами\. Ці архітектури можна застосувати до *Monolith* без радикальної зміни його властивостей: його все ще відносно легко писати й налагоджувати, але важко підтримувати після переростання\. Тому зараз ми не обговорюватимемо ці модифікації, головно тому, що кожна з них має окремий розділ\.

## Приклади

Зазирнімо всередину *Monolith*\.

Будь\-який software module реагує на вхідні події або дані й створює вихідні події або дані\. Але є кілька базових способів реалізувати цей цикл:

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Subtypes%20of%20Monolith.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Subtypes%20of%20Monolith.png" alt="Діаграми control flow для Reactor, Proactor і Half-Sync/Half-Async." loading="lazy" width=100%/>
</a>
</div>

- *Reactor* запускає кожен запит в окремому потоці:
  - [Single\-threaded version](#single-threaded-reactor-one-thread-one-task) використовують для серіалізації доступу до hardware device\.
  - [Multi\-threaded *Reactor*](#multi-threaded-reactor-a-thread-per-task) — найпростіша реалізація backend\.
- [*Proactor*](#proactor-one-thread-many-tasks) покладається на короткі event handlers, щоб запускати кілька запитів в одному потоці\.
- [*Half\-Sync/Half\-Async*](#inexact-half-synchalf-async-coroutines-or-fibers) реалізує coroutines через зміну call stacks потоку\.
- [*\(Re\)Actor\-with\-Extractors*](#inexact-reactor-with-extractors-phased-processing) проводить усю систему через чергування фаз plan і execute, щоб працювати lock\-free\.


### Single\-threaded Reactor \(one thread, one task\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Reactor%20-%20Single%20Thread.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Reactor%20-%20Single%20Thread.png" alt="Один потік блокується на викликах до operating system, виконує запит, а потім інший запит, який мусить чекати в черзі." loading="lazy" width=100%/>
</a>
</div>

У [*Reactor*](https://www.dre.vanderbilt.edu/~schmidt/PDF/reactor-siemens.pdf) \[[POSA2](<Books referenced#posa2>)\] один потік чекає на вхідну подію або data packet, обробляє його blocking calls до underlying OS, hardware і external dependencies та повертає результат, знову й знову\.

Це має сенс, коли модуль володіє апаратним компонентом і надає до нього доступ, а той не може виконувати кілька дій одночасно, наприклад communication bus або HDD firmware, здатний виконувати одне read або write у будь\-який момент\.

### Multi\-threaded Reactor \(a thread per task\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Reactor%20-%20Multiple%20Threads.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Reactor%20-%20Multiple%20Threads.png" alt="Два потоки, кожен виконує один запит і блокується на доступі до operating system." loading="lazy" width=100%/>
</a>
</div>

[*Reactor*](https://www.dre.vanderbilt.edu/~schmidt/PDF/reactor-siemens.pdf) \[[POSA2](<Books referenced#posa2>)\] може використовувати кілька потоків, маючи їхній [*pool*](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>), що чекає на запит або дані\. Вхідна подія активує потік, який стає присвяченим її обробці, виконує кілька blocking calls і зрештою надсилає відповідь\. Коли обробка запиту завершена, потік повертається до пулу неактивних потоків, щоб чекати наступної події\.

Це типова проста й невибаглива реалізація backend services\. Її пастки — contention за shared resources, deadlocks і велике споживання пам'яті потоками рівня ОС\.

### Proactor \(one thread, many tasks\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Proactor.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Proactor.png" alt="Один потік обробляє повідомлення, що належать до кількох сценаріїв використання, у перемішаному порядку." loading="lazy" width=100%/>
</a>
</div>

У [*Proactor*](https://hillside.net/plop/plop97/Proceedings/pyarali.proactor.pdf) \[[POSA2](<Books referenced#posa2>)\] один потік обробляє всі вхідні події — і від clients модуля, і від hardware або dependencies, якими він керує\. Коли подію отримано, потік проходить короткий фрагмент відповідної бізнес\-логіки \(*event handler*\), який зазвичай виконує одну або кілька non\-blocking actions, наприклад надсилає messages іншим компонентам, пише в registers керованого hardware або ініціює async I/O\. Щойно event handler повертається, потік готовий обробляти наступні події\. Оскільки потік ніколи не блокується, він resource\-efficient і обслуговує багато interleaved tasks\.

Цей підхід добрий для real\-time systems, де thread synchronization здебільшого заборонена через пов'язані затримки, і для reactive [control](<Four kinds of software#control-real-time-hardware-input>) applications, які переважно адаптуються до середовища замість виконання заздалегідь запрограмованих сценаріїв\. Недолік — дуже погана структура коду й debuggability, бо будь\-яка складна поведінка розбита на багато незалежних event handlers\.

### \(inexact\) Half\-Sync/Half\-Async \(coroutines or fibers\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Half-Sync%20Half-Async.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Half-Sync%20Half-Async.png" alt="Система, поділена на два layers: верхній із coroutine на запит і нижній із generic event handling thread." loading="lazy" width=100%/>
</a>
</div>

[*Half\-Sync/Half\-Async*](https://www.dre.vanderbilt.edu/~schmidt/PDF/PLoP-95.pdf) \[[POSA2](<Books referenced#posa2>)\] спочатку описував взаємодію між user space і kernel threads в операційних системах, що не надто відрізняється від механізму coroutines і fibers\. Один потік \(або thread pool з одним потоком на ядро CPU\) обробляє всі вхідні події й у процесі перемикає свій стек викликів\.

Кожному вхідному запиту виділяють call stack, який зберігає стан обробки \(local variables і викликані methods\) запиту\. Коли йому потрібно звернутися до зовнішнього компонента, [runtime system](https://en.wikipedia.org/wiki/Runtime_system) зберігає stack запиту, виконує non\-blocking call, а execution thread повертається до свого початкового stack, щоб чекати на нову подію; processing stack запиту залишається frozen, доки ініційована дія не завершиться асинхронно\. Потім runtime перемикає execution thread назад до збереженого stack запиту й продовжує обробку, доки запит не завершиться, а його stack не буде видалено\.

Це робить програмування й налагодження такими ж простими, як із [*Reactor*](#single-threaded-reactor-one-thread-one-task) \(imperative style\), зберігаючи низьке споживання ресурсів і високу продуктивність [*Proactor*](#proactor-one-thread-many-tasks) \(reactive paradigm\)\. Coroutines і fibers використовують у дуже ефективних [game engines](https://www.gdcvault.com/play/1022186/Parallelizing-the-Naughty-Dog-Engine) і [databases](https://docs.seastar.io/master/tutorial.html#coroutines)\. Хоча *Half\-Sync/Half\-Async* має два layers \(не є справді монолітним\), я вважаю, що він належить поряд із *Reactor* і *Proactor*, які утворюють його верхню та нижню половини відповідно\.

### Сучасний стан

Ці патерни не широко відомі, і програмісти схильні змішувати їх, на краще чи на гірше\. Можна легко натрапити на heavily multithreaded big ball of mud, де одні потоки обслуговують користувацькі запити, а інші присвячені періодичним service routines\.

Крім того, люди [часто називають](<Ambiguous patterns#reactor>) будь\-який event\-driven service *Reactor*, спричиняючи плутанину серед тих, хто розрізняє ці три патерни\.

### \(inexact\) \(Re\)Actor\-with\-Extractors \(phased processing\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Reactor%20with%20Extractors.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Reactor%20with%20Extractors.png" alt="У фазі extraction компоненти викликають один одного й додають actions до своїх queues. У фазі reaction вони виконують actions зі своїх queues, але не взаємодіють. Фази чергуються." loading="lazy" width=100%/>
</a>
</div>

Як бонус, розгляньмо [нетрадиційну модель виконання](http://ithare.com/multi-coring-and-non-blocking-instead-of-multi-threading-with-a-script/3/), що підходить для game development або інших видів simulation із багатьма взаємодійними objects\.

Маємо довготривалу систему, де кожен simulated object зі складною поведінкою залежить від навколишніх objects\. Здоровий глузд пропонує два способи реалізувати це:

- [*Actors*](https://doc.akka.io/libraries/akka-core/current/typed/guide/actors-intro.html) \(asynchronous messaging, reactive programming\) — кожен [*actor*](<Services#class-like-actors>) \(simulated object\) працює single\-threaded і прокидається лише для обробки вхідних messages\. Під час обробки message actor може змінити свій стан та/або надіслати messages іншим actors\. Усі дані actor приватні, і між actors немає synchronous calls\. Добре те, що actors дуже ефективні у highly parallel tasks, бо в їхньому коді немає locks\. Погано те, що actors не мають способу синхронізувати свої стани: ви можете лише попросити іншого actor повідомити про свій стан, і відповідь може застаріти ще до того, як ви її отримаєте\. Також будь\-яка складна логіка, що залучає кілька actors, фрагментується на багато event handlers\.
- Протилежний підхід — дозволити simulated objects синхронно звертатися один до одного\. Це дає змогу писати складну логіку, яка залежить від станів кількох objects, але створює проблеми зі зміною станів objects із кількох потоків: їх потрібно захищати неефективними locks, а результатом стають жахливі deadlocks\.


Тут ми бачимо два погані варіанти на вибір\. Однак саме simulated nature системи рятує ситуацію: ми можемо *зупинити світ, щоб зійти*\. Запити objects один до одного й зміна їхніх станів не повинні відбуватися одночасно й підкорятися тим самим правилам\!

Simulation працює кроками\. Кожен крок складається з двох фаз:

- *Query phase* \(*extraction*\) — коли стани objects immutable, тому objects можуть комунікувати синхронно без locks\. У цій фазі кожен object збирає інформацію зі свого оточення \(інших objects\), планує свої дії й додає їх як commands до власної message queue\. Я припускаю, що objects також можуть надсилати commands один одному в цій фазі\.
- *Command phase* \(*reaction*\) — коли кожен object виконує свої заплановані \(queued\) actions, що змінюють його стан, але не може звертатися до інших objects\.


Кожна фаза триває, доки кожен object у системі не завершить свої завдання, заплановані для цієї конкретної фази\. Перемикання фаз контролює [*Scheduler*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>), який запускає objects на всіх доступних ядрах CPU\. Увесь процес нагадує [гру Mafia](https://en.wikipedia.org/wiki/Mafia_(party_game)) із публічними денними розмовами й прихованими нічними діями\.

*\(Re\)Actor\-with\-Extractors* — ідеальний приклад отримання переваг двох архітектур без сплати штрафів\. Він використовує і lockless parallelism у стилі *Actors* [*shared\-nothing*](https://en.wikipedia.org/wiki/Shared-nothing_architecture), і простоту synchronous access у [*shared\-memory*](https://en.wikipedia.org/wiki/Shared-memory_architecture), чергуючи ці режими через застосування [*CQRS principle*](https://en.wikipedia.org/wiki/Command_Query_Responsibility_Segregation) до time dimension\.

## Еволюції

Кожна архітектура має недоліки й схильна еволюціонувати різними способами, щоб їх усунути\. Нижче наведено короткий підсумок поширених еволюцій *Monolith*, а більше інформації доступно в [Appendix E](<Evolutions of architectures>)\.

### [Еволюції до Shards](<Evolutions of a Monolith that lead to Shards>)

Один із головних недоліків monolithic architecture — брак масштабованості: одного запущеного екземпляра системи може бути недостатньо, щоб обслужити всіх клієнтів, хоч скільки ресурсів ви додавали б\. Якщо це ваш випадок, варто розглянути [*Shards*](<Shards>) — *кілька екземплярів* *Monolith*\. Є такі варіанти:

- Self\-managed [*Shards*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) — кожен екземпляр володіє частиною даних системи й може комунікувати з усіма іншими екземплярами \(утворюючи [*Mesh*](<Mesh>)\)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Mesh%20of%20Shards.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Mesh%20of%20Shards.png" alt="Кілька екземплярів monolith запускаються як intercommunicating shards, кожен із яких тримає підмножину даних системи." loading="lazy" width=100%/>
</a>
</div>

- *Shards* із [*Sharding Proxy*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) — кожен екземпляр володіє частиною даних системи й покладається на зовнішній компонент, щоб вибрати shard для клієнта\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Isolated%20Shards%20with%20Load%20Balancer.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Isolated%20Shards%20with%20Load%20Balancer.png" alt="Кілька екземплярів monolith, кожен із підмножиною даних системи, працюють за sharding proxy." loading="lazy" width=100%/>
</a>
</div>

- [*Pool*](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) stateless instances із [*Load Balancer*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) і [*Shared Repository*](<Shared Repository>) — будь\-який екземпляр може обробити будь\-який запит, але shared database або file system обмежує throughput\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Stateless%20Shards%20with%20Shared%20DB.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Stateless%20Shards%20with%20Shared%20DB.png" alt="Monolith перетворено на stateless instances, що працюють за load balancer і звертаються до shared database." loading="lazy" width=100%/>
</a>
</div>

- [*Stateful Instance*](<Shards#temporary-state-create-on-demand-actors>) на клієнта із зовнішнім persistent storage — кожен екземпляр володіє даними свого клієнта й працює у virtual environment \(тобто web browser або [*Actor Framework*](<Microkernel#virtualizer-hypervisor-container-orchestrator-distributed-runtime>)\)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Instance%20per%20Client.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Instance%20per%20Client.png" alt="Кожному користувачу виділяється тимчасовий екземпляр підсистеми, що завантажує його дані на початку сесії й зберігає зміни до database." loading="lazy" width=100%/>
</a>
</div>

### [Еволюції до Layers](<Evolutions of a Monolith that result in Layers>)

Ще один недолік *Monolith* — його… е-е… монолітність\. Увесь застосунок має один набір qualities, і всі його частини \(якщо вони колись з'являться\) розгортаються разом\. Однак життя винагороджує гнучкість: частини системи можуть виграти від написання різними мовами й стилями, розгортання з різною частотою та обсягом тестування, іноді на специфічне hardware або devices кінцевих користувачів\. Їм також може знадобитися [відрізнятися за security і scalability](<Forces, asynchronicity, and distribution#distribution>)\. З'являються [*Layers*](<Layers>) — поділ за *level of abstractness*:

- Більшість *Monoliths* можна поділити на 3 або 4 layers різної abstractness\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Layers.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Layers.png" alt="Monolith поділено на application, domain і database layers." loading="lazy" width=100%/>
</a>
</div>

- Часто можна побачити, як database відокремлюють від main application\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20add%20Database.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20add%20Database.png" alt="Дані monolithic system перенесено до database, залишивши бізнес-логіку stateless." loading="lazy" width=100%/>
</a>
</div>

- [*Proxies*](<Proxy>) \(наприклад [*Firewall*](<Proxy#firewall-api-rate-limiter-api-throttling>), [*Cache*](<Proxy#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache>), [*Reverse Proxy*](<Proxy#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway>)\) — поширені доповнення до системи\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20add%20Proxy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20add%20Proxy.png" alt="Частину generic functionality monolith перенесено до proxy." loading="lazy" width=100%/>
</a>
</div>

- [*Orchestrator*](<Orchestrator>) додає шар непрямості, щоб спростити зовнішній API системи\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20add%20Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20add%20Orchestrator.png" alt="Orchestrator додано до monolithic system, що дозволяє вищорівневі клієнтські запити." loading="lazy" width=100%/>
</a>
</div>

### [Еволюції до Services](<Evolutions of a Monolith that make Services>)

Останній великий недолік *Monolith* — згуртованість його коду\. Швидкий старт розробки з *Monolith* породжує велику перешкоду зі зростанням проєкту: кожен розробник має знати всю codebase, щоб бути продуктивним, тоді як зміни окремих розробників перетинаються й можуть ламати одна одну\. Таке напруження зазвичай розв'язують поділом проєкту на modules уздовж *subdomain boundaries* \(які зазвичай збігаються з [bounded contexts](https://martinfowler.com/bliki/BoundedContext.html)\)\. Однак це потребує багато роботи, а добрі boundaries і APIs важко спроєктувати\. Тому багато організацій віддають перевагу повільнішому iterative transition\.

- *Monolith* можна одразу розділити на [*Services*](<Services>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Services.png" alt="Monolith поділено на services." loading="lazy" width=100%/>
</a>
</div>

- Можна додати feature або відокремити weakly coupled part у новий service\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20Split%20Service.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20Split%20Service.png" alt="Service відокремлено від monolith." loading="lazy" width=100%/>
</a>
</div>

- Деякі домени дозволяють sequential data processing, найкраще описаний [*Pipelines*](<Pipeline>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Pipeline.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Pipeline.png" alt="Monolith перетворено на pipeline." loading="lazy" width=100%/>
</a>
</div>

### [Еволюції з Plugins](<Evolutions of a Monolith that rely on Plugins>)

Остання група еволюцій насправді не змінює monolithic nature застосунку\. Натомість її мета — покращити customizability *Monolith*:

- Vanilla [*Plugins*](<Plugins>) — найпряміший підхід, що покладається на replaceable bits of logic\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Plugins.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Plugins.png" alt="Plugins кастомізують поведінку monolith." loading="lazy" width=100%/>
</a>
</div>

- [*Hexagonal Architecture*](<Hexagonal Architecture>) — підтип *Plugins*, що повністю про ізоляцію основного коду від будь\-яких third\-party components, які він використовує\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Hexagonal.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Hexagonal.png" alt="Database, external libraries і component підтримки протоколів відокремлено від бізнес-логіки та ізольовано adapters." loading="lazy" width=100%/>
</a>
</div>

- [*Scripts*](<Microkernel#interpreter-script-domain-specific-language-dsl>) — різновид [*Microkernel*](<Microkernel>), ще один підтип *Plugins*, який дає користувачам системи повний контроль над її поведінкою\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Interpreter.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Interpreter.png" alt="High-level logic переписано як scripts, що запускаються interpreter." loading="lazy" width=100%/>
</a>
</div>

## Підсумок

*Monolith* — це неструктурований застосунок\. Це найкраща архітектура для швидкого прототипування малою командою, і вона зазвичай дає найкраще співвідношення продуктивності до costs\. Однак вона не масштабується, не має гнучкості й стає некерованою зі зростанням обсягу коду\.

| \<\< [Базові метапатерни](<Basic metapatterns>) | ^ [Базові метапатерни](<Basic metapatterns>) ^ | [Shards](<Shards>) \>\> |
| --- | --- | --- |
