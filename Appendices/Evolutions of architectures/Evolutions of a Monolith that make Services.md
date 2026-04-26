Останній великий недолік [*Monolith*](<Monolith>) — згуртованість його коду\. Швидкий старт розробки породжує серйозну перешкоду для росту проєкту: кожному розробнику потрібно знати всю кодову базу, щоб бути продуктивним, а зміни окремих розробників перетинаються й можуть ламати одна одну\. Таку скруту зазвичай розв'язують поділом проєкту на компоненти вздовж *меж піддоменів* \(які зазвичай збігаються з [*обмеженими контекстами*](https://martinfowler.com/bliki/BoundedContext.html) \[[DDD](<Books referenced#ddd>)\]\)\. Однак це потребує багато роботи, а добрі межі й API [важко спроєктувати](https://martinfowler.com/bliki/MonolithFirst.html)\. Тому багато організацій віддають перевагу повільнішому ітеративному переходу\.

- *Monolith* можна одразу розділити на [*Services*](<Services>)\.
- Або лише нові функції можна додавати як нові сервіси\.
- Або слабко зв'язані частини наявної функціональності можна відокремлювати по одній\.
- Деякі домени допускають послідовну [обробку даних](<Four kinds of software#streaming-continuous-raw-data-input>), яку найкраще описує [*Pipelines*](<Pipeline>)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith_%20Services%20and%20Pipeline.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith_%20Services%20and%20Pipeline.png" alt="У Services один компонент виконує клієнтський запит, тоді як у Pipeline немає власника сценарію використання." loading="lazy" width=100%/>
</a>
</div>

<a id="divide-into-services"></a>

## Розділити на Services

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Services.png" alt="Monolith поділено на сервіси." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Services](<Services>)\.

<ins>Ціль</ins>: полегшити розробку кількома командами, поліпшити код, розв'язати якості піддоменів\.

<ins>Передумова</ins>: є природний спосіб розділити бізнес\-логіку на слабко зв'язані піддомени, і межі піддоменів гарантовано ніколи не зміняться в майбутньому\.

Поділ *Monolith* на *Services* за піддоменом [ризикований на ранніх етапах проєкту](https://martinfowler.com/bliki/MonolithFirst.html), поки розуміння домену розвивається \([внутрішньопроцесні *modules*](<Services#synchronous-modules-modular-monolith-modulith>) менш ризиковані, але дають менше переваг\)\. Утім, це правильний шлях, щойно кодова база стає незручною через свій розмір\.

<ins>Переваги</ins>:

- Підтримує кілька відносно незалежних і спеціалізованих команд розробки\.
- Знижує штраф, який розмір і складність проєкту накладають на швидкість розробки та якість продукту\.
- Кожна команда може вибрати технології, що найкраще підходять її сервісу\.
- Сервіси можуть відрізнятися [нефункціональними вимогами](https://en.wikipedia.org/wiki/Non-functional_requirement)\.
- Гнучке розгортання й масштабування\.
- Певний ступінь стійкості до помилок для асинхронних систем\.


<ins>Недоліки</ins>:

- Розділити *Monolith* — це багато роботи\.
- Будь\-які майбутні зміни загальної структури домену буде важко реалізувати\.
- Спільне використання даних між сервісами складне й помилконебезпечне\.
- Загальносистемні сценарії використання важко розуміти й налагоджувати\.
- Є помірна втрата продуктивності для загальносистемних сценаріїв використання\.


<a id="add-or-split-a-service"></a>

## Додати або виділити сервіс

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20Split%20Service.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20Split%20Service.png" alt="Сервіс виділено з monolith." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Services](<Services>)\.

<ins>Ціль</ins>: [перестати копати](https://en.wikipedia.org/wiki/Law_of_holes), знайти роботу для новачків, які не знають усього проєкту\.

<ins>Передумова</ins>: нова функціональність, яку ви додаєте, або частина, яку ви виділяєте, слабко зв'язана з основною масою наявного *Monolith*\.

Якщо вашим [*Monolith*](<Monolith>) уже важко керувати, але потрібна нова функціональність, можна спробувати присвятити цій новій можливості \(або можливостям\) окремий сервіс\. Так *Monolith* не стає більшим — навіть можливо, що ви перенесете частину його коду до щойно створеного сервісу\.

Якщо ви не додаєте нову функцію, а маєте змінити стару, скористайтеся нагодою зменшити наявний *Monolith*, спершу відокремивши функціональність, яку збираєтеся змінювати, від його основної маси\. Мінімально цей двоетапний процес знижує ймовірність зламати щось, не пов'язане з потрібними змінами поведінки\.

<ins>Переваги</ins>:

- Legacy code не збільшується в розмірі й складності\.
- Новий сервіс передається окремій команді, якій не потрібно знати legacy system\.
- Із новим сервісом можна експериментувати й навіть переписати його з нуля\.
- Імовірні помилки нового сервісу не валять основний застосунок\.
- Новий сервіс можна тестувати й розгортати ізольовано\.
- Новий сервіс можна масштабувати незалежно\.


<ins>Недоліки</ins>:

- Новому сервісу буде важко спільно використовувати дані або код з основним застосунком\.
- Сценарії використання, що зачіпають і новий сервіс, і старий застосунок, важко налагоджувати\.
- Використання сервісу має помірну втрату продуктивності\.


<ins>Подальші кроки</ins>:

- [Продовжити розбирання](https://martinfowler.com/bliki/StranglerFigApplication.html) *Monolith*\.


<a id="divide-into-a-pipeline"></a>

## Розділити на Pipeline

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Pipeline.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Pipeline.png" alt="Monolith перетворено на конвеєр." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Pipeline](<Pipeline>) \([Services](<Services>)\)\.

<ins>Ціль</ins>: зменшити складність коду, полегшити експерименти з кроками обробки даних, розподілити задачу між кількома ядрами CPU, процесорами або комп'ютерами\.

<ins>Передумова</ins>: домен можна представити як послідовність грубозернистих кроків обробки даних\.

Якщо ви можете трактувати свій застосунок як ланцюжок незалежних кроків, що перетворюють вхідні дані, можна покластися на ОС для їх планування, а також присвятити кожному кроку окрему команду розробки\. Це типове рішення для системи, яка [обробляє потік](<Four kinds of software#streaming-continuous-raw-data-input>) одного типу даних \(відео, аудіо, вимірювання\)\. Воно має чудову гнучкість\.

<ins>Переваги</ins>:

- Майже скасовує вплив розміру проєкту на швидкість розробки\.
- Команди проєкту стають майже незалежними\.
- Гнучке розгортання й масштабування\.
- Природно підтримує відтворення подій для відтворення помилок, тестування або бенчмаркінгу окремих компонентів\.
- Можна мати кілька реалізацій кожного кроку обробки даних\.
- Не потребує ручного планування або синхронізації потоків\.


<ins>Недоліки</ins>:

- Затримка може злетіти до неба\.
- Коли кількість підтримуваних сценаріїв зростає, зростає й кількість компонентів і *pipelines*\. Невдовзі не лишиться нікого, хто розуміє систему загалом\.


## Подальші кроки

Коли ваші знання домену та бізнес\-вимоги змінюються, може знадобитися переміщувати певну функціональність між сервісами, щоб вони лишалися слабко зв'язаними\. Іноді доводиться об'єднувати два або три сервіси\. Так воно буває\.

Системи [*Services*](<Services>) або [*Pipelines*](<Pipeline>) досить часто розширюють спеціальними видами [*layers*](<Layers>):

- [*Middleware*](<Middleware>) опікується розгортанням, міжсервісною комунікацією та масштабуванням сервісів\.
- [*Shared Repository*](<Shared Repository>) дозволяє сервісам працювати зі [спільними даними](<Shared data>) і взаємодіяти через них\.
- [*Proxies*](<Proxy>) — готові до використання компоненти, що додають системі узагальнену функціональність\.
- [*Orchestrator*](<Orchestrator>) інкапсулює сценарії використання, що зачіпають кілька сервісів, щоб сервісам не потрібно було знати один про одного\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Services%20-%20Further%201.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Services%20-%20Further%201.png" alt="Діаграми Services із proxy, Services із orchestrator, Services із middleware і Services зі спільною базою даних." loading="lazy" width=100%/>
</a>
</div>

Кожен сервіс, будучи меншим *Monolith*, може еволюціонувати самостійно\. Більшість еволюцій [*Monolith*](<Monolith>) застосовні\. Найпоширеніші приклади:

- [*Scaled \(Sharded\) Service*](<Services#scaled-service>) із [*Load Balancer*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) і [*Shared Database*](<Shared Repository#shared-database-integration-database-data-domain-database-of-service-based-architecture>) для підтримки високого навантаження\.
- [*Layered Service*](<Services#layered-service>) для поліпшення структури коду й розв'язування розгортання частин сервісу\.
- [*Cell*](<Services#cell-wso2-definition-service-of-services-domain-uber-definition-cluster>) \(*Service of Services*\), щоб залучити кілька команд і технологій у межах одного піддомену\.
- [*Hexagonal Service*](<Services#hexagonal-service>) для втечі від vendor lock\-in\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Services%20-%20Further%202.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Services%20-%20Further%202.png" alt="Діаграми масштабованого сервісу, шарового сервісу, Cell і сервісу, що реалізує Hexagonal Architecture." loading="lazy" width=100%/>
</a>
</div>

| \<\< [Еволюції Monolith, що приводять до Layers](<Evolutions of a Monolith that result in Layers>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Еволюції Monolith, що спираються на Plugins](<Evolutions of a Monolith that rely on Plugins>) \>\> |
| --- | --- | --- |
