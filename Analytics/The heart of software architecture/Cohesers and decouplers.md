Будь\-який проєкт має багато обмежень \(*forces*\), частина яких хоче, щоб певні частини його коду трималися разом \(*cohesive*\), тоді як інші штовхають до їх розділення \(*decoupled*\)\. Їхній баланс і resulting optimal architecture дуже плинні, бо кожна force в дії залежить від поточних обставин, історії проєкту та очікуваної еволюції\.

## Структура коду й рівень болю

Дослідимо, як force впливає на структуру проєкту\. Розгляньмо *clarity of code*, що визначає *development velocity*:

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Pain.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Pain.png" alt="Chart показує, що unstructured code є найменш болючим рішенням для tiny project, тоді як щось велике нестерпне, якщо не розкласти на services." loading="lazy" width=100%/>
</a>
</div>

Коли у вас 10 lines of business logic, ви, ймовірно, запишете їх як simple script\. Розділяти їх на classes або розгортати 5 services, кожен із 2 lines of code, — overkill, який зробить складність вашої infrastructure значно вищою за складність task at hand\.

На 100 lines of code вам, імовірно, буде комфортніше з procedures або навіть classes для поділу коду, бо тримати все разом уже починає боліти\. Ви переходите від найбільш cohesive implementation до іншої, певною мірою decoupled\. Хоч остання складніша в core, вона дозволяє менш болісне зростання, бо охоплює менші компоненти\.

Файл на 5 000 lines важко читати: потрібно розділити його на modules, кожен із яких містить classes, які містять methods, які містять code\. Ви будуєте ще один рівень ієрархії, щоб кількість items у кожній частині \(lines у method, methods у class, classes у module\) лишалася комфортно малою\.

На приблизно 100 000 lines можна почати розглядати подальший поділ проєкту на services: адже є merge conflicts, або compilation і testing усієї codebase займають час… у будь\-якому разі на цьому етапі дуже мало людей детально розуміє все, тому переваги co\-located усієї codebase \([*monorepo*](https://en.wikipedia.org/wiki/Monorepo)\) зменшуються, а нові недоліки з'являються\.

## Побудова hierarchy

Як видно з прикладу вище, code clarity сприяє *cohesiveness* \(усе разом\) для менших codebases, але *decoupling* \(частини розділені вузькими інтерфейсами\) для більших проєктів\. Можна сказати, що напрям, у якому нас штовхає розглянута force \(clarity\), залежить від розміру проєкту\. Це не унікальний випадок: багато forces працюють саме так, що й дає відому [діаграму complexity *Monolith* vs *Microservices*](https://martinfowler.com/bliki/MicroservicePremium.html)\.

Така поведінка типова для forces і, до речі, трапляється також під час редагування sorted data\. Array — найефективніша data structure для малої collection \(до приблизно 1 000 elements\), тоді як для більшої потрібні hash map або [B\-tree](https://en.wikipedia.org/wiki/B-tree) \(hierarchy of arrays\)\. Так само як database ділить oversized arrays, бо їх надто повільно редагувати, людський розум неефективний із великими collections подібних items і хоче реструктурувати їх у hierarchy\. Коли ми дивимося всередину service, бачимо лише classes, які він містить\. Коли досліджуємо class, перевіряємо list of methods, а не methods surrounding classes\. А коли відкриваємо method, намагаємося зрозуміти, як його lines of code працюють разом\. Так люди борються зі складністю: вибирають segment на одному level of abstraction і ігнорують усе довкола\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Hierarchy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Hierarchy.png" alt="Hierarchical decomposition logic на methods of classes у service порівнюється з decomposition data у B-tree." loading="lazy" width=100%/>
</a>
</div>

Hierarchy inherently додає певну незручність: traversing levels B\-tree сповільнює operations, а проєкт із багатьма files потребує часу для grasp\. Саме тому ми уникаємо deep hierarchies у менших проєктах \(або datasets\), але це все одно дуже низька ціна за те, щоб кожен individual component \(method, class або module у проєкті; array у B\-tree\) лишався достатньо малим і простим завдяки розподілу overall complexity \(або data\) по hierarchy\.

## Двонапрямні сили

Серед forces, які надають перевагу розкладанню проєкту на segments певного розміру:

- *Clarity* — як обговорено вище\.
- *Development velocity* — programmers [дуже продуктивні](https://realmensch.org/2018/05/04/we-are-all-10x-developers/), коли знають свій код і не витрачають час на комунікацію\. Проте є межа продуктивності для однієї людини, і якщо ви хочете, щоб проєкт розроблявся швидше, потрібно розділити його між кількома командами, пожертвувавши індивідуальною продуктивністю заради brute force\.
- *Latency* — погана для distributed system, але не набагато краща для large monolith, який може deadlock\. В ідеалі latency\-critical part слід відокремити в dedicated small component, розміщений близько до input і output hardware\.
- *Throughput* — з одного боку, interservice communication suboptimal через networking і serialization\. З іншого боку, є межа performance одного server, бо потужніше hardware надто дороге\. Дешевше встановити кілька commodity servers і прийняти communication penalty, ніж тримати всю систему на одному high\-end machine, щоб уникнути networking\.
- *Security* — один process легше audit і secure, ніж систему services\. Однак коли service росте, він може розвинути кілька interfaces і assimilate багато libraries\. Зрештою захистити цей mishmash стає значно важче, ніж створити secure perimeter навколо distributed system\.


## Cohesers

Інші forces переважно штовхають до об'єднання всього коду й даних:

- *Debuggability* — розподілену систему важко налагоджувати\. Потрібно досліджувати логи й під'єднувати налагоджувач до кількох сервісів, які можуть бути написані різними мовами програмування\. Налагоджувати один процес, навіть розміром 10 MLoC, майже завжди легше \(крім випадків, коли він недокументований\)\.
- *Data consistency* — коли все працює в одному потоці, не треба дбати про гонки даних, втрачені пакети або [ідемпотентність](https://dev.to/woovi/idempotence-what-is-and-how-to-implement-4bmc)\. [CAP theorem](https://en.wikipedia.org/wiki/CAP_theorem) на вашому боці\.
- *Data analysis* — важко збирати дані з кількох джерел\. Не можна використовувати SQL joins\. Проте колись у далекому майбутньому можна досягти межі продуктивності вашої єдиної бази даних, теоретично зробивши аналіз даних різновидом двоспрямованої сили\.


## Decouplers

А є forces, які намагаються тримати код фрагментованим:

- *Variability* — якщо проєкт має задовольнити багато [conflicting requirements](<Forces, asynchronicity, and distribution>), цього дуже важко досягти з uniform codebase, що працює в одному process\.
- *Location* — вам може знадобитися запускати частини системи на [devices кінцевих users](<Forces, asynchronicity, and distribution#distribution>), у [regional data centers](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) або навіть на [specialized hardware](<Microkernel#autosar-classic-platform>)\.
- *Organizational structure* — згідно з [Conway’s law](https://en.wikipedia.org/wiki/Conway%27s_law), примушування всіх працювати над shared component належить до головних killers team performance, особливо за наявності time zone differences\.


## Розширення і стискання

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Lifecycle.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Lifecycle.png" alt="Monolith перетворюється на Layered Services, чиї application layers частково merge, а domain layers split, щоб зрештою склеїтися в Layers із кількома databases." loading="lazy" width=100%/>
</a>
</div>

Як [обговорювалося раніше](<Architecture and product life cycle>), коли ви починаєте проєкт із побудови [PoC](https://en.wikipedia.org/wiki/Proof_of_concept#Software_development) або prototype, у вас мало коду і потрібно рухатися швидко\. Більшості *decouplers* ще немає, а *bidirectional forces* сприяють cohesion, тому ви не витрачаєте час на extra interfaces або fine\-grained services\. У вас немає кількох команд, які можуть стати жертвою Conway’s law\.

Щойно prototype approved, час готуватися до iterative development проєкту, який ніхто не розуміє наперед\. Requirements змінюватимуться багато разів\. Libraries і frameworks можуть працювати не так, як очікувалося\. External services можуть померти або змінитися\. Члени команди можуть піти або, гірше, прагнути спробувати новішу technology\. Вам потрібна вся flexibility у світі, а flexibility приходить через decoupling\. Але ви також покладаєтеся на speed, щоб залишатися попереду competitors, тому не можна зайти надто далеко: decoupling не безкоштовний\. Ви намагаєтеся уявити, що може змінитися в майбутньому, і підготуватися, ізолювавши would\-be affected parts well\-defined interfaces\.

Коли software дозріває, потік змін сповільнюється, а бізнес стає більш predictable або, радше, більш familiar\. Ви бачите, що деякі interfaces, які додали, ніколи реально не використовувалися: вони лише роблять проєкт складнішим; ви платите за decoupling, не отримуючи його переваг\. Інші виявилися надто restrictive і були removed\. Так система починає стискатися, спалюючи flexibility, яка більше не потрібна, і водночас ростучи в напрямах, яких спочатку не очікували\.

Нарешті, ви переходите до support phase\. Найкращі programmers ідуть до активніших проєктів\. Ті, хто їх замінює, не знають code\. Залишкова flexibility decomposes на користь quick hackarounds\. Те, що лишається, — потворний cohesive [evolutionary\-shaped mess](http://www.laputan.org/mud/), створений поколіннями ad\-hoc patches\.

| \<\< [Серце архітектури програмного забезпечення](<The heart of software architecture>) | ^ [Серце архітектури програмного забезпечення](<The heart of software architecture>) ^ | [Деконструкція патернів](<Deconstructing patterns>) \>\> |
| --- | --- | --- |
