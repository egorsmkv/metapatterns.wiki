Я не фанат [*SOLID*](https://en.wikipedia.org/wiki/SOLID) — аж до того, що не можу запам'ятати, що означають ці п'ять літер, — тому був справді здивований, коли помітив, що один із його принципів, а саме [*dependency inversion*](https://en.wikipedia.org/wiki/Dependency_inversion_principle), доволі поширений в архітектурних патернах\. Це означає, що він значно загальніший, ніж *OOP*, для якого його просувають\.

Подивімося, як dependency inversion використовують на рівні системи\.

## Патерни, побудовані навколо нього

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/DI-1.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/DI-1.png" alt="Plugins залежать від SPIs core. Є кілька versions plugins. Adapters Hexagonal Architecture залежать і від SPIs core, і від APIs adapted components." loading="lazy" width=100%/>
</a>
</div>

І [*Plugins*](<Plugins>), і похідна [*Hexagonal Architecture*](<Hexagonal Architecture>) покладаються на dependency inversion з тієї самої причини: щоб захистити *core*, який містить основну частину коду, від мінливості зовнішніх компонентів, які він використовує\. *Core* оперує інтерфейсами \([*SPI*](https://en.wikipedia.org/wiki/Service_provider_interface)s\), які сам визначає, щоб йому було байдуже, що стоїть за інтерфейсом\.

Патерни відрізняє природа поліморфних компонентів:

- [*Plugins*](<Plugins>) дають малим фрагментам коду, зазвичай наданим зовнішніми розробниками, змогу надавати customizable частини системних алгоритмів і ухвалення рішень\. Часто core team не має уявлення, скільки різноманітних plugins буде написано для їхнього продукту\.
- [*Hexagonal Architecture*](<Hexagonal Architecture>) розриває залежність core від зовнішніх бібліотек або сервісів через [*adapters*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>)\. Кожен adapter залежить і від SPI core, і від API компонента, який адаптує\. Оскільки інтерфейси й контракти відрізняються між постачальниками і навіть версіями програмного забезпечення, які ми хочемо зробити взаємозамінними, нам потрібні adapters, щоб обгорнути зовнішні компоненти й зробити їх однаковими для core\. Крім того, [*stub* або *mock*](https://stackoverflow.com/questions/3459287/whats-the-difference-between-a-mock-stub) adapters допомагають розробляти й тестувати core ізольовано\.


## Патерни, що часто на нього покладаються

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/DI-2.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/DI-2.png" alt="В operating system device drivers залежать від SPIs kernel. В hierarchy child nodes залежать від SPI parent. Cell-Based Architecture використовує adapters, щоб розірвати dependencies між Cells." loading="lazy" width=100%/>
</a>
</div>

Ще кілька метапатернів схильні використовувати цей підхід, щоб отримати його переваги, хоча dependency inversion не є їхньою невіддільною рисою:

- [*Microkernel*](<Microkernel>), ще один метапатерн, похідний від [*Plugins*](<Plugins>), розподіляє ресурси *providers* між *consumers*\. Поліморфізм критичний для деяких його варіантів, включно з [*Operating System*](<Microkernel#operating-system>), але рідко корисний для інших, таких як [*Software Framework*](<Microkernel#software-framework-pluggable-component-framework>)\.
- [*Top\-Down Hierarchy*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>) розподіляє відповідальність по дереву компонентів\. Якщо вузли дерева поліморфні, ними легше керувати, і виникає dependency inversion\. Однак на практиці parent node часто може бути сильно зв'язаним із типами своїх children і звертатися до них напряму\.
- В іншому виді [*Hierarchy*](<Hierarchy>), а саме [*Cell\-Based Architecture*](<Hierarchy#in-depth-hierarchy-cell-based-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services>) \(aka *Services of Services*\), кожна [*Cell*](<Hexagonal Architecture#cell-cluster-domain>) [може використовувати](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md) [*Cell Gateway*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) і outbound [*Adapters*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) або [*Ambassador Plugins*](<Plugins#ambassador-plugin-logic-extension>), щоб ізолювати свою бізнес\-логіку від середовища — так само, як її батьківська [*Hexagonal Architecture*](<Hexagonal Architecture>) робить це для monolithic core\.


## Патерни, що можуть його використовувати

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/DI-3.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/DI-3.png" alt="Standard APIs використовуються між frontend і backend, а також backend і database. CQRS views і adapters захищають service від dependencies на інші services." loading="lazy" width=100%/>
</a>
</div>

Нарешті, дві базові архітектури, [*Layers*](<Layers>) і [*Services*](<Services>), можуть звертатися до чогось схожого на dependency inversion, щоб decouple свої складові:

- Ми часто бачимо, як вищий шар залежить від стандартизованого інтерфейсу, а нижчий шар реалізує його, наприклад POSIX або SQL, щоб досягти *interoperability* з іншими реалізаціями \(що є ще одним формулюванням поліморфізму\)\.
- Service може дотримуватися концепції [*Hexagonal Architecture*](<Hexagonal Architecture>), використовуючи [*Anti\-Corruption Layer*](<Services#dependencies>) або [*CQRS Views*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>) як [*Adapters*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), які захищають його від змін в інших компонентах системи\.


## Підсумок

Багато архітектурних патернів застосовують dependency inversion, додаючи:

- *interface*, щоб уможливити поліморфізм їхніх нижчорівневих компонентів, або
- [*Adapters*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), щоб захистити компонент від змін у його залежностях\.


Ці два підходи застосовуються за різних обставин:

- Якщо ви можете нав'язати свої правила гри постачальникам зовнішніх компонентів, ви просто *define an SPI* і очікуєте, що постачальники його реалізують і дотримуватимуться\.
- Якщо постачальники незалежні, а саме ваш бік адаптується до їхніх правил, слід *додати Adapters*, щоб перекладати між вашим прекрасним SPI і їхніми примхливими APIs\.


| \<\< [Pipelines в архітектурних патернах](<Pipelines in architectural patterns>) | ^ [Порівняння архітектурних патернів](<Comparison of architectural patterns>) ^ | [Indirection у commands і queries](<Indirection in commands and queries>) \>\> |
| --- | --- | --- |
