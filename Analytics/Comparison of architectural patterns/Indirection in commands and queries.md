*Ми можемо розв'язати будь\-яку проблему, ввівши додатковий рівень indirection*, стверджує [старий афоризм](https://en.wikipedia.org/wiki/Fundamental_theorem_of_software_engineering)\. Ми не пояснюватимемо, як це правило керує [deep learning](https://en.wikipedia.org/wiki/Deep_learning), принаймні поки що\. Натомість зосередьмо зусилля на indirection у комунікації між services\.

Кожен компонент оперує власною [*domain model*](<Layers#domain-business-rules-or-model>) \[[DDD](<Books referenced#ddd>)\], яка перетворюється на objects та/або procedures, зручні для використання в піддомені компонента\. Однак якщо система охоплює кілька піддоменів, найкращі models для її частин починають не збігатися\. Крім того, вони, ймовірно, поступово розходитимуться з часом, коли вимоги накопичуються й [проєкт дорослішає](<Architecture and product life cycle>)\.

Якщо ми хочемо, щоб кожен module або service продовжував працювати з model, яка відповідає його потребам, потрібно захистити його від впливу models інших компонентів, застосувавши між ними indirection — translator\.

> У системі [*Services*](<Services>), присвячених піддоменам, service може потребувати entities, визначених у піддомені іншого service\. Наприклад, software фінансового й recruiting departments працює з employees, але employee data, потрібні кожному department, різні\. Крім того, вони відрізняються від employee records у HR department, який відповідає за додавання, редагування й видалення employees\. Ми не хочемо, щоб accountants проводили ночі в пошуках кореляції між salaries, birthday horoscopes від HR і MBTI tests від recruiters\.

## Command \(OLTP\) systems

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Indirection-Command.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Indirection-Command.png" alt="Dependency diagrams для Anticorruption Layer, Open Host Service і Orchestrated Services." loading="lazy" width=100%/>
</a>
</div>

Найчастіше наша система складається із services, які command один одного: через [RPC](https://en.wikipedia.org/wiki/Remote_procedure_call)s, requests або навіть notifications — неважливо як, один компонент робить call to action, якому інші мають підкоритися\.

У такому випадку ми застосовуємо [*Adapter*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) між двома services або [*Orchestrator*](<Orchestrator>), коли для виконання нашої command потрібна cooperation кількох services:

- [*Anticorruption Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) — це *Adapter* на боці dependent service: щойно ми викликаємо інший service, ми починаємо залежати від його interface, тоді як в наших інтересах ізолюватися від його особливостей і можливих майбутніх змін\. Тому краще написати й підтримувати компонент, що перекладає foreign interface, визначений у термінах foreign domain model, у терміни, зручні для нашого code\. Навіть якщо ми підписуємося на notifications, нам також може знадобитися *Adapter*, щоб трансформувати їхній payload\.
- [*Open Host Service*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) живе з іншого боку connection: це *Adapter*, який команда service provider встановлює, щоб приховати implementation details свого service від users\. Зазвичай він перекладає з domain model provider у більш generic \(subdomain\-agnostic\) interface, придатний для services, що реалізують інші піддомени\.
- [*Orchestrator*](<Orchestrator>) \(який може бути [*API Composer*](<Orchestrator#api-composer-remote-facade-gateway-aggregation-composed-message-processor-scatter-gather-mapreduce>), [*Process Manager*](<Orchestrator#process-manager-orchestrator>) або [*Saga Orchestrator*](<Orchestrator#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator>)\) розносить command до кількох services, чекає, доки кожен виконає свою частину, і прибирає після можливих failures\. Він зазвичай складніший за інші translators через залучену coordination logic\.


## Query \(OLAP\) systems

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Indirection-Query.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Indirection-Query.png" alt="Dependency diagrams для CQRS View, Reporting Database і Query Service." loading="lazy" width=100%/>
</a>
</div>

У системі часто є інший аспект комунікації, а саме collection and analysis information\. І він наштовхується на інший набір проблем, яким не допоможе простий interface translation\.

Кожен service оперує й зберігає data у власному format і schema, що відповідають його *domain model*, як обговорено вище\. Коли іншому service потрібно аналізувати foreign data відповідно до власної domain model, він стикається з тим, що foreign format\(s\) і schema\(s\) не дозволяють ефективної processing; у найгіршому випадку довелося б прочитати й re\-process увесь dataset foreign service, щоб виконати query\.

Рішення використовує intermediate database як translator з preferred data access mode, format і schema provider до consumer:

- [*CQRS View*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) живе в data consumer і aggregates stream of changes, опублікований data provider\. Так consumer може знати все потрібне про state provider без interservice call\.
- [*Data Mesh*](<Pipeline#data-mesh>) — про те, що кожен service exposes general\-use public interface для streaming та/або querying своїх data\. Підтримка такого interface часто потребує, щоб service налаштував internal [*Reporting Database*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>)\.
- [*Query Service*](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>) aggregates streams із кількох services, щоб зібрати їхні data разом і зробити доступними для efficient queries \(joins\)\.


## Змішаний випадок

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Indirection-Plugin.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Indirection-Plugin.png" alt="Service, який injects plugin в інший service і streams data для використання plugin." loading="lazy" width=93%/>
</a>
</div>

[*Ambassador Plugins*](<Plugins#ambassador-plugin-logic-extension>) \([звані *Extensions* в Uber](https://www.uber.com/en-UA/blog/microservice-architecture/)\) використовують і logic, і data indirection\. Коли service має змінити поведінку іншого service, він і пише *Plugin* для target service, і розширює stream domain events opaque data fields, потрібними новоствореному *Plugin* для роботи без консультації origin service\. Host \(*Plugin*’s target\) service передає extra data fields до *Plugin*, який обробляє їх і зберігає потрібні data в dedicated table у database свого host\.

Коли service з *Plugins* має ухвалити decision, він викликає кожен registered *Plugin* як частину workflow\. *Plugin* читає data, які зберіг у host database, обробляє їх відповідно до business rules або свого origin subdomain і повертає results — без жодних slow і failure\-prone interservice calls\!

## Підсумок

Ми бачимо, що хоча command\-dominated \(*operational* або *transactional*\) і query\-dominated \(*analytical*\) systems відрізняються проблемами, архітектурні рішення, які вони застосовують для decouple component services, ідеально збігаються:

- [*Anticorruption Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) або [*CQRS View*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) використовується на боці consumer,
- [*Open Host Service*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) або [*Reporting Database*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) [*Data Mesh*](<Pipeline#data-mesh>) — на боці provider,
- [*Orchestrator*](<Orchestrator>) або [*Query Service*](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>) координує кількох providers\.


Це показує, що принципи software architecture глибші за дихотомію [CQRS](https://en.wikipedia.org/wiki/Command_Query_Responsibility_Segregation)\.

| \<\< [Dependency inversion в архітектурних патернах](<Dependency inversion in architectural patterns>) | ^ [Порівняння архітектурних патернів](<Comparison of architectural patterns>) ^ | [Неоднозначні патерни](<Ambiguous patterns>) \>\> |
| --- | --- | --- |
