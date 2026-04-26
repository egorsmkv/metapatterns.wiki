*Ми можемо розв'язати будь\-яку проблему, ввівши додатковий рівень непрямої взаємодії*, стверджує [старий афоризм](https://en.wikipedia.org/wiki/Fundamental_theorem_of_software_engineering)\. Ми не пояснюватимемо, як це правило керує [deep learning](https://en.wikipedia.org/wiki/Deep_learning), принаймні поки що\. Натомість зосередьмо зусилля на непрямій взаємодії в комунікації між сервісами\.

Кожен компонент оперує власною [*доменною моделлю*](<Layers#domain-business-rules-or-model>) \[[DDD](<Books referenced#ddd>)\], яка перетворюється на об'єкти та/або процедури, зручні для використання в піддомені компонента\. Однак якщо система охоплює кілька піддоменів, найкращі моделі для її частин починають не збігатися\. Крім того, вони, ймовірно, поступово розходитимуться з часом, коли вимоги накопичуються й [проєкт дорослішає](<Architecture and product life cycle>)\.

Якщо ми хочемо, щоб кожен модуль або сервіс продовжував працювати з моделлю, яка відповідає його потребам, потрібно захистити його від впливу моделей інших компонентів, застосувавши між ними непряму взаємодію — перекладач\.

> У системі [*Services*](<Services>), присвячених піддоменам, сервіс може потребувати сутностей, визначених у піддомені іншого сервісу\. Наприклад, програмне забезпечення фінансового й рекрутингового відділів працює з працівниками, але дані працівників, потрібні кожному відділу, різні\. Крім того, вони відрізняються від записів працівників у HR-відділі, який відповідає за додавання, редагування й видалення працівників\. Ми не хочемо, щоб бухгалтери проводили ночі в пошуках кореляції між зарплатами, гороскопами за датою народження від HR і тестами MBTI від рекрутерів\.

## Command \(OLTP\) systems

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Indirection-Command.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Indirection-Command.png" alt="Діаграми залежностей для Anticorruption Layer, Open Host Service і Orchestrated Services." loading="lazy" width=100%/>
</a>
</div>

Найчастіше наша система складається із сервісів, які командують один одному: через [RPC](https://en.wikipedia.org/wiki/Remote_procedure_call)s, запити або навіть сповіщення — неважливо як, один компонент робить заклик до дії, якому інші мають підкоритися\.

У такому випадку ми застосовуємо [*Adapter*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) між двома сервісами або [*Orchestrator*](<Orchestrator>), коли для виконання нашої команди потрібна співпраця кількох сервісів:

- [*Anticorruption Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) — це *Adapter* на боці залежного сервісу: щойно ми викликаємо інший сервіс, ми починаємо залежати від його інтерфейсу, тоді як в наших інтересах ізолюватися від його особливостей і можливих майбутніх змін\. Тому краще написати й підтримувати компонент, що перекладає чужий інтерфейс, визначений у термінах чужої доменної моделі, у терміни, зручні для нашого коду\. Навіть якщо ми підписуємося на сповіщення, нам також може знадобитися *Adapter*, щоб трансформувати їхнє корисне навантаження\.
- [*Open Host Service*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) живе з іншого боку з'єднання: це *Adapter*, який команда постачальника сервісу встановлює, щоб приховати деталі реалізації свого сервісу від користувачів\. Зазвичай він перекладає з доменної моделі постачальника у більш узагальнений \(незалежний від піддомену\) інтерфейс, придатний для сервісів, що реалізують інші піддомени\.
- [*Orchestrator*](<Orchestrator>) \(який може бути [*API Composer*](<Orchestrator#api-composer-remote-facade-gateway-aggregation-composed-message-processor-scatter-gather-mapreduce>), [*Process Manager*](<Orchestrator#process-manager-orchestrator>) або [*Saga Orchestrator*](<Orchestrator#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator>)\) розносить команду до кількох сервісів, чекає, доки кожен виконає свою частину, і прибирає після можливих збоїв\. Він зазвичай складніший за інші перекладачі через залучену координаційну логіку\.


## Query \(OLAP\) systems

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Indirection-Query.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Indirection-Query.png" alt="Діаграми залежностей для CQRS View, Reporting Database і Query Service." loading="lazy" width=100%/>
</a>
</div>

У системі часто є інший аспект комунікації, а саме збирання й аналіз інформації\. І він наштовхується на інший набір проблем, яким не допоможе простий переклад інтерфейсів\.

Кожен сервіс оперує даними й зберігає їх у власному форматі та схемі, що відповідають його *доменній моделі*, як обговорено вище\. Коли іншому сервісу потрібно аналізувати чужі дані відповідно до власної доменної моделі, він стикається з тим, що чужі формати й схеми не дозволяють ефективної обробки; у найгіршому випадку довелося б прочитати й повторно обробити весь набір даних чужого сервісу, щоб виконати запит\.

Рішення використовує проміжну базу даних як перекладач із бажаного способу доступу до даних, формату й схеми постачальника до споживача:

- [*CQRS View*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) живе в споживачі даних і агрегує потік змін, опублікований постачальником даних\. Так споживач може знати все потрібне про стан постачальника без міжсервісного виклику\.
- [*Data Mesh*](<Pipeline#data-mesh>) — про те, що кожен сервіс виставляє публічний інтерфейс загального призначення для потокового передавання та/або запитування своїх даних\. Підтримка такого інтерфейсу часто потребує, щоб сервіс налаштував внутрішню [*Reporting Database*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>)\.
- [*Query Service*](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>) агрегує потоки з кількох сервісів, щоб зібрати їхні дані разом і зробити доступними для ефективних запитів \(об'єднань\)\.


## Змішаний випадок

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Indirection-Plugin.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Indirection-Plugin.png" alt="Сервіс, який ін'єктує plugin в інший сервіс і транслює дані для використання plugin." loading="lazy" width=93%/>
</a>
</div>

[*Ambassador Plugins*](<Plugins#ambassador-plugin-logic-extension>) \([звані *Extensions* в Uber](https://www.uber.com/en-UA/blog/microservice-architecture/)\) використовують і логіку, і непряму взаємодію з даними\. Коли сервіс має змінити поведінку іншого сервісу, він і пише *Plugin* для цільового сервісу, і розширює потік доменних подій непрозорими полями даних, потрібними новоствореному *Plugin* для роботи без консультації з початковим сервісом\. Хост \(цільовий сервіс *Plugin*\) передає додаткові поля даних до *Plugin*, який обробляє їх і зберігає потрібні дані у виділеній таблиці в базі даних свого хоста\.

Коли сервіс із *Plugins* має ухвалити рішення, він викликає кожен зареєстрований *Plugin* як частину робочого процесу\. *Plugin* читає дані, які зберіг у базі даних хоста, обробляє їх відповідно до бізнес\-правил або свого початкового піддомену і повертає результати — без жодних повільних і схильних до збоїв міжсервісних викликів\!

## Підсумок

Ми бачимо, що хоча системи, доміновані командами \(*операційні* або *транзакційні*\), і системи, доміновані запитами \(*аналітичні*\), відрізняються проблемами, архітектурні рішення, які вони застосовують для розв'язування компонентних сервісів, ідеально збігаються:

- [*Anticorruption Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) або [*CQRS View*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) використовується на боці споживача,
- [*Open Host Service*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) або [*Reporting Database*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) [*Data Mesh*](<Pipeline#data-mesh>) — на боці постачальника,
- [*Orchestrator*](<Orchestrator>) або [*Query Service*](<Polyglot Persistence#query-service-front-controller-data-warehouse-data-lake-aggregate-data-product-quantum-dpq-of-data-mesh>) координує кількох постачальників\.


Це показує, що принципи архітектури програмного забезпечення глибші за дихотомію [CQRS](https://en.wikipedia.org/wiki/Command_Query_Responsibility_Segregation)\.

| \<\< [Інверсія залежностей в архітектурних патернах](<Dependency inversion in architectural patterns>) | ^ [Порівняння архітектурних патернів](<Comparison of architectural patterns>) ^ | [Неоднозначні патерни](<Ambiguous patterns>) \>\> |
| --- | --- | --- |
