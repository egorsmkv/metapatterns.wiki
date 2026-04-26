У моїй практиці архітектура продукту змінюється протягом його життя\. Для R&D, коли в команді немає людей із релевантним досвідом, вона починається малою, поступово набуває гнучкості через фрагментацію, росте й реструктурується відповідно до постійно змінного знання домену та бізнес\-вимог, потім твердне, коли проєкт дозріває, і вмирає через оптимізації продуктивності та втрату досвіду, коли головні програмісти йдуть\. У більш буденних проєктах перші етапи можуть бути пропущені, бо досліджень потрібно небагато, і часто проєкт скасовують задовго до того, як його архітектура здається під власною вагою\. У будь\-якому разі розгляньмо повний життєвий цикл\.

### Зародження \(proof of concept\) – Monolith

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-1.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-1.png" alt="Діаграма monolith." loading="lazy" width=100%/>
</a>
</div>

Проєкт у невідомому домені починається скромно й мало, найімовірніше як proof of concept\. Потрібно писати швидко, щоб перевірити ідеї про те, як працює домен, не вкладаючи багато часу: ви часто можете помилятися тут і там, що змусить переосмислювати й переписувати\.

### Дитинство \(prototype\) – Layers

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-2.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-2.png" alt="Діаграми Layers і Hexagonal Architecture." loading="lazy" width=78%/>
</a>
</div>

Коли щось уже працює, можна почати осмислювати правила й код, який ви написали\. Що куди належить, що може змінюватися, які тести знадобляться? У цей момент ви чітко бачите рівні абстрактності: високорівневу [*application*](<Layers#application-use-cases-or-integration>) \(*integration*, *orchestration*\) логіку, нижчорівневі [*domain*](<Layers#domain-business-rules-or-model>) \(бізнес\) правила і узагальнену *infrastructure* \[[DDD](<Books referenced#ddd>)\]\. Тепер, коли ви краще знаєте «що» і «як», ви ділите код \(старий або переписаний з нуля\) на [*Layers*](<Layers>) або [*Hexagonal Architecture*](<Hexagonal Architecture>), щоб зробити його структурованим і гнучким, усе ще без важких накладних витрат розробки, спричинених інтерфейсами між піддоменами\.

### Юність \(розробка функцій\) – фрагментовані архітектури

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-3.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-3.png" alt="Діаграми Layered Services, Orchestrated Services і Top-Down Hierarchy." loading="lazy" width=100%/>
</a>
</div>

Коли ви набуваєте доменного досвіду, починаєте розрізняти піддомени \(або *обмежені контексти* \[[DDD](<Books referenced#ddd>)\]\) і ізолювати їх, щоб зменшити [складність](<Modules and complexity>) коду\. Шарувата структура перетворюється на систему компонентів, присвячених піддоменам: [модулів](<Services#synchronous-modules-modular-monolith-modulith>), [сервісів](<Services#distributed-services-service-based-architecture-space-based-architecture-microservices>), [драйверів пристроїв](<Services#inexact-device-drivers-pedestal>) — як би ви їх не називали протягом кар'єри\. Фактична архітектура слідує структурі домену; серед поширених прикладів — [*Layered Services*](<Layered Services>), [*Orchestrated Services*](<Orchestrator>) і [*Top\-Down Hierarchy*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>)\. Фрагментація системи дозволяє розробку кількома командами з різними технологіями й стилями, зменшує хвильовий ефект змін і полегшує тестування\. Однак сценарії використання для системи загалом стають важчими для розуміння й виправлення — хоча б тому, що проходять через частини коду, якими володіють кілька команд, — що не надто погано, якщо у вас достатньо людей для роботи\.

### Зрілість \(production\) – ad\-hoc композиція

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-4.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-4.png" alt="Layered Services еволюціонують у прагматичну архітектуру, де application layers деяких services merged, тоді як domain layer іншого service subdivided." loading="lazy" width=100%/>
</a>
</div>

Коли продукт виходить на ринок, його розробка зазвичай сповільнюється, а більше уваги отримують крайові випадки й досвід користувачів\. Деякі \(часто найактивніші\) люди занудьгують і підуть з проєкту, а ваше розуміння домену знову зміниться на основі досвіду користувачів і реальних бізнес\-потреб \[[DDD](<Books referenced#ddd>)\]\. Ви можете виявити, що деякі компоненти, спроєктовані як незалежні, стали сильно зв'язаними, і вам пощастить, якщо вони достатньо малі, щоб їх об'єднати — саме тут фрагментація з попереднього етапу окупається\. Інші частини системи можуть перерости зону комфорту програмістів і потребувати поділу\. Архітектура стає асиметричною й прагматичною\.

### Старість \(підтримка\) – назад до Layers

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-5.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-5.png" alt="Діаграма Layers із кількома databases." loading="lazy" width=54%/>
</a>
</div>

Коли активна розробка припиняється, ви втрачаєте ще більше людей і фінансування, дрейфуючи у фазу підтримки\. Ви навряд чи втримуєте найкращих програмістів: натомість отримаєте новачків або навіть аутсорсингову команду\. Вони боротимуться за збереження структури системи — з її масою хаків минулих років — проти дедалі дивніших запитів від бізнесу й клієнтів, чиї природні бажання вже задоволені\. Це спричинить додавання ще більшої кількості хаків, а компоненти будуть зв'язані або об'єднані, щоб ці хаки потрапили в реліз, повертаючи архітектуру до [*Layers*](<Layers>), хоча цього разу з надмірно роздутими *шарами*\.

### Смерть \(остаточний реліз\) – Monolith

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-6.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-6.png" alt="Діаграма monolith із кількома databases." loading="lazy" width=55%/>
</a>
</div>

Якщо проєкту дозволяють померти, він може ще мати шанс на остаточний реліз, спрямований на покращення продуктивності й залишення золотого стандарту для майбутніх поколінь користувачів\. Важкі оптимізації, імовірно, вимагатимуть об'єднання шарів, щоб уникнути всіх видів накладних витрат комунікації, повертаючи систему назад до [*Monolith*](<Monolith>)\.

### Так воно і йде

Хоча я спостерігав цикл розширення й схлопування архітектури у вбудованому програмному забезпеченні, вважаю, що ці сили застосовні до більшості видів систем\. Спершу потрібно рухатися швидко, і інтерфейси є тягарем\. Потім потрібна додаткова гнучкість, яку вони дають, щоб зарезервувати простір для майбутніх змін дизайну\. А коли потік змін припиняється, можна прибрати зайву гнучкість оптимізацією, щоб зробити програмування простішим, а код меншим і швидшим\. Однак останній перехід не завжди застосовний: розподілена система буде опиратися ущільненню, якщо її написано різними мовами програмування або якщо їй потрібні спеціалізовані апаратні конфігурації для належної роботи\.

### Повернення в часі

Може статися, що потрібно зробити крок назад життєвим циклом: наприклад, коли сам домен різко змінюється, з'являється новий стандарт або менеджмент вирішує, що ваш застосунок для пральних машин добре підходить для кавомашин, бо вони, по суті, роблять те саме: нагрівають воду, додають порошок і перемішують, але ви ніколи раніше не писали програмне забезпечення для кавомашин, тому повертаєтеся до фази R&D\.

У таких випадках може бути легше переписати зачеплені компоненти з нуля, ніж намагатися омолодити й пристосувати старий код\. Пам'ятайте, що досвід залишається з вами: те, що спочатку було реалізовано як імпровізований хак, буде враховано в переробленій архітектурі\. Це означає, що кожне переписування компонента додає йому довговічності, бо його архітектура точніше відповідає домену і потребує менше хаків \(які за визначенням негнучкі й заплутані\), щоб дійти до production\.

| \<\< [Неоднозначні патерни](<Ambiguous patterns>) | ^ [Analytics](<Analytics>) ^ | [Реальні джерела натхнення для архітектурних патернів](<Real-world inspirations for architectural patterns>) \>\> |
| --- | --- | --- |
