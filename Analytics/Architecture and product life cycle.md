У моїй практиці архітектура продукту змінюється протягом його життя\. Для R&D, коли в команді немає людей із релевантним досвідом, вона починається малою, поступово набуває гнучкості через fragmentation, росте й реструктурується відповідно до постійно змінного domain knowledge і business requirements, потім твердне, коли проєкт дозріває, і вмирає через performance optimizations та втрату досвіду, коли головні програмісти йдуть\. У більш буденних проєктах перші етапи можуть бути пропущені, бо досліджень потрібно небагато, і часто проєкт скасовують задовго до того, як його архітектура здається під власною вагою\. У будь\-якому разі розгляньмо повний життєвий цикл\.

### Infancy \(proof of concept\) – Monolith

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-1.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-1.png" alt="Діаграма monolith." loading="lazy" width=100%/>
</a>
</div>

Проєкт у невідомому домені починається скромно й мало, найімовірніше як proof of concept\. Потрібно писати швидко, щоб перевірити ідеї про те, як працює домен, не вкладаючи багато часу: ви часто можете помилятися тут і там, що змусить rethink і rewrite\.

### Childhood \(prototype\) – Layers

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-2.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-2.png" alt="Діаграми Layers і Hexagonal Architecture." loading="lazy" width=78%/>
</a>
</div>

Коли щось уже працює, можна почати осмислювати rules і code, який ви написали\. Що куди належить, що може змінюватися, які tests знадобляться? У цей момент ви чітко бачите рівні abstractness: high\-level [*application*](<Layers#application-use-cases-or-integration>) \(integration, orchestration\) logic, lower\-level [*domain*](<Layers#domain-business-rules-or-model>) \(business\) rules і generic *infrastructure* \[[DDD](<Books referenced#ddd>)\]\. Тепер, коли ви краще знаєте whats і hows, ви ділите code \(старий або rewritten from scratch\) на [*Layers*](<Layers>) або [*Hexagonal Architecture*](<Hexagonal Architecture>), щоб зробити його структурованим і гнучким, усе ще без heavy development overhead, спричиненого interfaces між subdomains\.

### Youth \(development of features\) – fragmented architectures

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-3.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-3.png" alt="Діаграми Layered Services, Orchestrated Services і Top-Down Hierarchy." loading="lazy" width=100%/>
</a>
</div>

Коли ви набуваєте domain experience, починаєте розрізняти subdomains \(або *bounded contexts* \[[DDD](<Books referenced#ddd>)\]\) і ізолювати їх, щоб зменшити [complexity](<Modules and complexity>) коду\. Layered structure перетворюється на систему компонентів, присвячених subdomain: [modules](<Services#synchronous-modules-modular-monolith-modulith>), [services](<Services#distributed-services-service-based-architecture-space-based-architecture-microservices>), [device drivers](<Services#inexact-device-drivers-pedestal>) — як би ви їх не називали протягом кар'єри\. Фактична архітектура слідує структурі домену; серед поширених прикладів — [*Layered Services*](<Layered Services>), [*Orchestrated Services*](<Orchestrator>) і [*Top\-Down Hierarchy*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>)\. Fragmentation системи дозволяє розробку кількома командами з різними technologies і styles, зменшує ripple effect змін і допомагає testability\. Однак use cases для системи загалом стають важчими для розуміння й виправлення — хоча б тому, що проходять через частини code, якими володіють кілька команд, — що не надто погано, якщо у вас достатньо humanpower для роботи\.

### Adulthood \(production\) – ad\-hoc composition

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-4.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-4.png" alt="Layered Services еволюціонують у pragmatic architecture, де application layers деяких services merged, тоді як domain layer іншого service subdivided." loading="lazy" width=100%/>
</a>
</div>

Коли продукт виходить на market, його development зазвичай сповільнюється, а більше уваги отримують corner cases і user experience\. Деякі \(часто найактивніші\) люди занудьгують і підуть з проєкту, а ваше розуміння домену знову зміниться на основі user experience і real\-life business needs \[[DDD](<Books referenced#ddd>)\]\. Ви можете виявити, що деякі компоненти, спроєктовані як independent, стали strongly coupled, і вам пощастить, якщо вони достатньо малі, щоб їх merge — саме тут fragmentation з попереднього етапу окупається\. Інші частини системи можуть перерости comfort zone програмістів і потребувати subdivision\. Архітектура стає асиметричною й pragmatic\.

### Old age \(support\) – back to Layers

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-5.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-5.png" alt="Діаграма Layers із кількома databases." loading="lazy" width=54%/>
</a>
</div>

Коли active development припиняється, ви втрачаєте ще більше людей і funding, дрейфуючи у support phase\. Ви навряд чи втримуєте найкращих програмістів: натомість отримаєте novices або навіть outsourced team\. Вони боротимуться за збереження структури системи — з її масою hacks минулих років — проти дедалі дивніших requests від бізнесу й customers, чиї природні бажання вже задоволені\. Це спричинить додавання ще більшої кількості hacks, а components будуть coupled або merged, щоб ці hacks landed, повертаючи архітектуру до [*Layers*](<Layers>), хоча цього разу з heavily oversized *layers*\.

### Death \(the ultimate release\) – Monolith

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-6.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Lifecycle-6.png" alt="Діаграма monolith із кількома databases." loading="lazy" width=55%/>
</a>
</div>

Якщо проєкту дозволяють померти, він може ще мати шанс на final release, спрямований на покращення performance і залишення golden standard для майбутніх поколінь users\. Heavy optimizations, імовірно, вимагатимуть merge layers, щоб уникнути всіх видів communication overhead, повертаючи систему назад до [*Monolith*](<Monolith>)\.

### So it goes

Хоча я спостерігав цикл розширення й схлопування архітектури в embedded software, вважаю, що ці forces застосовні до більшості видів systems\. Спершу потрібно рухатися швидко, і interfaces є тягарем\. Потім потрібна додаткова flexibility, яку вони дають, щоб зарезервувати простір для future design changes\. А коли потік змін припиняється, можна оптимізувати flexibility away, щоб зробити programming простішим, а code меншим і швидшим\. Однак останній transition не завжди застосовний: distributed system буде опиратися compacting, якщо її написано різними programming languages або якщо їй потрібні specialized hardware setups для належної роботи\.

### Повернення в часі

Може статися, що потрібно зробити крок назад життєвим циклом: наприклад, коли сам domain різко змінюється, з'являється новий standard або management вирішує, що ваш application для washing machines добре підходить для coffee machines, бо вони, по суті, роблять те саме: heating water, adding powder і stirring, але ви ніколи раніше не писали software для coffee machines, тому повертаєтеся до R&D phase\.

У таких випадках може бути легше переписати affected components from scratch, ніж намагатися rejuvenate і refit old code\. Пам'ятайте, що досвід залишається з вами: те, що спочатку було implemented as an improvised hack, буде враховано в redesigned architecture\. Це означає, що кожне переписування component додає йому longevity, бо його architecture точніше відповідає domain і потребує менше hacks \(які за визначенням inflexible і confusing\), щоб дійти до production\.

| \<\< [Неоднозначні патерни](<Ambiguous patterns>) | ^ [Analytics](<Analytics>) ^ | [Real\-world натхнення для архітектурних патернів](<Real-world inspirations for architectural patterns>) \>\> |
| --- | --- | --- |
