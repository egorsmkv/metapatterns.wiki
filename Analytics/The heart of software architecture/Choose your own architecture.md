Тепер, коли ми побачили патерни, розкладені на розв'язування і згуртованість, можна спробувати реконструювати архітектуру на основі потреб вашого проєкту\.

## Розмір проєкту

Очікуваний розмір проєкту — один із головних визначників його архітектури, бо і перерослі компоненти, і надмірна фрагментація шкодять розробці й супроводу\. Помірна кількість компонентів помірного розміру — бажана зона комфорту\.

Тому задача на один день, імовірно, буде [*монолітною*](<Monolith>), людино\-місяць роботи потребує [*шарування*](<Layers>), а все більше вимагає принаймні часткового поділу на [*модулі*](<Services#synchronous-modules-modular-monolith-modulith>) або [*сервіси*](<Services#distributed-services-service-based-architecture-space-based-architecture-microservices>) піддоменів\. Дуже великі проєкти можуть потребувати подальшого поділу в [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>) \(*SOA*\) або [*Cell\-Based Architecture*](<Hierarchy#in-depth-hierarchy-cell-based-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services>) \(різновид [*Hierarchy*](<Hierarchy>)\)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Size-1.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Size-1.png" alt="Діаграми Monolith, Layers, Services, Service-Oriented Architecture і Cell-Based Architecture." loading="lazy" width=100%/>
</a>
</div>

Будь\-яке природне розв'язування у вашому домені — ще один фактор для початкового дизайну\. Наприклад, шар із [*доменною логікою*](<Layers#domain-business-rules-or-model>) дуже ймовірно містить незалежні піддомени, які природно утворюють модулі або сервіси майже без витрат розробки або середовища виконання \(див\. [*Sandwich*](<Sandwich>)\)\. Так само [*Top\-Down Hierarchy*](<Hierarchy#top-down-hierarchy-orchestrator-of-orchestrators-presentation-abstraction-control-pac-hierarchical-model-view-controller-hmvc>) добре підходить для ієрархічного домену\. Домен, побудований навколо покрокової обробки даних або подій, можна моделювати як [*Pipeline*](<Pipeline>), що є дуже гнучким архітектурним стилем\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Size-2.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Size-2.png" alt="Діаграми Sandwich, Top-Down Hierarchy і Pipeline." loading="lazy" width=100%/>
</a>
</div>

Кількість команд, з якою ви починаєте проєкт, також важлива\. Щоб команди були максимально ефективними, вони мають бути майже незалежними\. Оскільки кожна команда отримує володіння одним або двома компонентами, потрібно переконатися, що архітектура має достатньо модулів або сервісів для спеціалізації команд, бо все спільне, ймовірно, стане вузьким місцем\. Наприклад, важко залучити понад 3 команди з [*шаровою архітектурою*](<Layers>), бо в будь\-якій системі є лише обмежена кількість шарів\. Тому велика кількість команд явно натякає на [*Services*](<Services>), [*Pipeline*](<Pipeline>), [*SOA*](<Service-Oriented Architecture (SOA)>) або [*Hierarchy*](<Hierarchy>)\.

Якщо не всі команди доступні з першого дня, все одно бажано спочатку встановити межі компонентів для перспективної кількості команд, бо поділ уже реалізованого компонента — жахливий досвід\. Однак зараз може бути [легше й безпечніше](https://martinfowler.com/bliki/MonolithFirst.html) лишити всі компоненти працювати в одному процесі \(як [*модулі*](<Services#asynchronous-modules-modular-monolith-modulith-embedded-actors>)\), щоб уникнути накладних витрат розподіленості і мати менше проблем із переміщенням фрагментів коду за потреби \(бо нові вимоги часто висміюють початковий дизайн\)\. Ви маєте бути здатні перетворити *модулі* на [*сервіси*](<Services#distributed-services-service-based-architecture-space-based-architecture-microservices>) помірними зусиллями, коли це стане необхідним\.

## Особливості домену

Ми вже бачили вище, що ієрархічні або конвеєрні домени уможливлюють відповідні архітектури\. Але це ще не все\.

Іноді ви очікуєте багато складних сценаріїв використання, які не можна зіставити з піддоменами, бо кожен сценарій залучає кілька компонентів і тому розповзається по всій системі\. Зазвичай глобальні сценарії використання збирають у виділеному компоненті — [*Orchestrator*](<Orchestrator>)\. А якщо *Orchestrator* виходить з\-під контролю, його [ділять](<Orchestrator#variants-by-structure-can-be-combined>) на layers або services\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Features-1.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Features-1.png" alt="Діаграми Services із: монолітним оркестратором, Backends for Frontends, оркестратором на сценарій використання, ієрархічним оркестратором і шаровим оркестратором." loading="lazy" width=100%/>
</a>
</div>

Інші системи побудовані навколо даних\. Їх не можна розділити на приватні бази даних, бо майже кожному сервісу потрібен доступ до цілого, що вимагає [*Shared Repository*](<Shared Repository>) або високопродуктивної [*Space\-Based Architecture*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Features-2.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Features-2.png" alt="Діаграми Services зі спільною базою даних і Space-Based Architecture." loading="lazy" width=100%/>
</a>
</div>

Коли ви переходите до розподіленості, ймовірно використаєте [*Middleware*](<Middleware>) для централізації комунікації між сервісами\. І матимете різні [*Proxies*](<Proxy>), як\-от [*Firewall*](<Proxy#firewall-api-rate-limiter-api-throttling>), [*Reverse Proxy*](<Proxy#dispatcher-reverse-proxy-ingress-controller-edge-service-microgateway>) і [*Response Cache*](<Proxy#response-cache-read-through-cache-write-through-cache-write-behind-cache-cache-caching-layer-distributed-cache-replicated-cache>)\. Можна навіть розгорнути *Proxy* для кожного виду клієнта, якщо клієнти відрізняються протоколами, отримавши [*Backends for Frontends*](<Backends for Frontends (BFF)>) \(*BFF*\)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Features-3.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Features-3.png" alt="Діаграми Services with middleware, Services with proxy і Backends for Frontends." loading="lazy" width=100%/>
</a>
</div>

## Продуктивність у середовищі виконання

Крім того, є нефункціональні вимоги, як\-от продуктивність і відмовостійкість\.

Висока пропускна здатність досягається [*шардингом*](<Shards#persistent-slice-sharding-shards-partitions-multitenancy-cells-amazon-definition>) або [*реплікацією*](<Shards#persistent-copy-replica>) вашої бізнес\-логіки або навіть даних\. Шардинг також допомагає обробляти величезні набори даних, тоді як реплікація покращує відмовостійкість\. [*Space\-Based Architecture*](<Sandwich#space-based-architecture>) реплікує увесь набір даних у пам'яті для швидшого доступу\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-1.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-1.png" alt="Діаграми безстанових екземплярів із балансувальником навантаження і спільною базою даних, шардів за sharding proxy і реплік за балансувальником навантаження." loading="lazy" width=100%/>
</a>
</div>

Або можна використати кілька спеціалізованих баз даних \([*Polyglot Persistence*](<Polyglot Persistence>)\) чи перепроєктувати високонавантажену частину системи як самомасштабований [*Pipeline*](<Pipeline>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-2.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-2.png" alt="Діаграми Services with Polyglot Persistence і Cell з масштабованим конвеєром." loading="lazy" width=100%/>
</a>
</div>

Масштабованість за нерівномірного навантаження досягається через [*Function as a Service*](<Services#single-function-faas-nanoservices>) \(*Nanoservices*\), [*Service\-Mesh*](<Mesh#service-mesh>)\-based [*Microservices*](<Services#microservices>) і, більшою мірою, [*Space\-Based Architecture*](<Mesh#space-based-architecture>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-3.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-3.png" alt="Діаграми масштабованих одношарових Nanoservices, Microservices і обробних вузлів Space-Based Architecture." loading="lazy" width=100%/>
</a>
</div>

Відмовостійкість потребує [*реплік*](<Shards#persistent-copy-replica>) кожного компонента, включно з базами даних, в ідеалі через кілька датацентрів\. Якщо ви не такі багаті, задовольніться [*Actors*](<Services#actors>) або [*Mesh*](<Mesh>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-4.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-4.png" alt="Діаграми реплік усієї системи Services з API Gateway, actors, що працюють у distributed framework, і peer-to-peer mesh." loading="lazy" width=100%/>
</a>
</div>

Низька затримка змушує розміщувати спрощену логіку першої відповіді близько до входу, що веде до:

- Родин патернів [*Model\-View\-Presenter*](<Hexagonal Architecture#model-view-presenter-mvp-model-view-adapter-mva-model-view-viewmodel-mvvm-model-1-mvc1-document-view>) або [*Model\-View\-Controller*](<Hexagonal Architecture#model-view-controller-mvc-action-domain-responder-adr-resource-method-representation-rmr-model-2-mvc2-game-development-engine>) для взаємодії з користувачем\.
- [*Layers*](<Layers>) зі [*strategy injection*](<Layers#performance>) для одного апаратного вводу\.
- [*Hierarchy*](<Hierarchy>) для розподілених [*керівних*](<Four kinds of software#control-real-time-hardware-input>) систем, таких як [IIoT](https://en.wikipedia.org/wiki/Industrial_internet_of_things)\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-5.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Performance-5.png" alt="Скорочення в control flow Model-View-Presenter, Model-View-Controller, Layers, оптимізованих через ін'єкцію бізнес-логіки, і Top-Down Hierarchy у control system." loading="lazy" width=100%/>
</a>
</div>

## Гнучкість

Якщо продукт потребує кастомізації, обирайте [*Plugins*](<Plugins>)\.

Якщо він має прожити десятиліття, потрібна [*Hexagonal Architecture*](<Hexagonal Architecture>), щоб мати змогу міняти постачальників\.

Якщо ви виступаєте посередником між постачальниками ресурсів або сервісів і споживачами, будуйте [*Microkernel*](<Microkernel>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Flexibility-1.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Flexibility-1.png" alt="Діаграми Plugins, Hexagonal Architecture і Microkernel." loading="lazy" width=100%/>
</a>
</div>

Коли команди розробляють сервіси і ви хочете, щоб вони були [менш interdependent](<Indirection in commands and queries>), вставте між ними [*Anticorruption Layer*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), [*Open Host Service*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>) або [*CQRS View*](<Polyglot Persistence#reporting-database-cqrs-view-database-event-sourced-view-source-aligned-native-data-product-quantum-dpq-of-data-mesh>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Flexibility-2.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Flexibility-2.png" alt="Діаграми Anticorruption Layer, Open Host Service і CQRS View." loading="lazy" width=100%/>
</a>
</div>

Коли ви побудували велику систему і справді потребуєте ґрунтовної аналітики даних, розгляньте реалізацію [*Data Mesh*](<Pipeline#data-mesh>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Data%20Mesh.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Variants/1/Data%20Mesh.png" alt="Data Mesh будує додаткові графові сервіси, що потоково передають і обробляють аналітичні дані." loading="lazy" width=100%/>
</a>
</div>

## Кожен домен унікальний

Немає універсального рішення\. Вбудовані проєкти або однокористувацькі ігри не мають баз даних і працюють в одному процесі\. High Frequency Trading обходить ядро ОС, щоб заощадити мікросекунди\. *Middleware* і розподілені бази даних дбають про кворум і вибір лідера\. Обробка даних величезного масштабу має враховувати [bit flips](https://en.wikipedia.org/wiki/Soft_error)\. Медичний пристрій ніколи не повинен падати\. Банки зберігають історію вічно для зовнішніх аудитів\.

Універсальної архітектури немає\. Немає срібної кулі серед патернів\. Патерни — лише інструменти\. Знайте свої інструменти й обирайте мудро\.

## Так воно і йде

Архітектура програмного забезпечення лежить lifeless у моїх руках, позбавлена своїх магічних кольорів, *наче мертва ігуана*\.

| \<\< [Деконструкція патернів](<Deconstructing patterns>) | ^ [Серце архітектури програмного забезпечення](<The heart of software architecture>) ^ | [Додатки](<Appendices>) \>\> |
| --- | --- | --- |
