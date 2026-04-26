Є кілька топологій без загальносистемних шарів\. Деякі з них поєднують два або три ортогональні домени, що відрізняються за абстрактністю настільки, що сервіс \(обмежений піддоменом\) одного домену діє як шар для іншого домену\.

### [Layered Services](<Layered Services>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Layered%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Layered%20Services.png" alt="Діаграма Layered Services з поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Layered Services*](<Layered Services>) - це парасольковий метапатерн, який підсвічує деталі реалізації [*Services*](<Services>), [*Pipeline*](<Pipeline>) або [*Monolith*](<Monolith>)\.

*<ins>Включає</ins>*: Orchestrated Three\-Layered Services, Choreographed Two\-Layered Services, Command Query Responsibility Segregation \(CQRS\)\.

### [Polyglot Persistence](<Polyglot Persistence>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Polyglot%20Persistence.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Polyglot%20Persistence.png" alt="Діаграма Services з Polyglot Persistence з поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Polyglot Persistence*](<Polyglot Persistence>) стосується використання кількох сховищ даних, що відрізняються ролями або технологіями\. Кожен із компонентів верхнього рівня може мати доступ до будь\-якого сховища даних\. Кожне сховище даних є [*Shared Repository*](<Shared Repository>)\.

*<ins>Включає</ins>*: specialized databases, private and shared databases, data file, Content Delivery Network \(CDN\); read\-only replicas, Reporting Database, CQRS View Database, Memory Image, Query Service, search index, historical data, Cache\-Aside\.

### [Backends for Frontends](<Backends for Frontends (BFF)>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Backends%20for%20Frontends.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Backends%20for%20Frontends.png" alt="Діаграма Services з Backends for Frontends з поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Backends for Frontends*](<Backends for Frontends (BFF)>) мають сервіс \(*BFF*\) для кожного виду клієнта системи\. *BFF* може бути [*Proxy*](<Proxy>), [*Orchestrator*](<Orchestrator>) або обома\. Кожен *BFF* комунікує з усіма компонентами під ним\. Патерн виглядає як кілька *Proxies* або *Orchestrators*, розгорнутих паралельно\.

*<ins>Включає</ins>*: Layered Microservice Architecture\.

### [Service\-Oriented Architecture](<Service-Oriented Architecture (SOA)>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Service-Oriented%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Service-Oriented%20Architecture.png" alt="Діаграма Service-Oriented Architecture з поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*SOA*](<Service-Oriented Architecture (SOA)>) складається з трьох або чотирьох шарів сервісів, де кожен шар утворює домен\. Верхній шар містить [*Orchestrators*](<Orchestrator>), які часто є клієнтоспецифічними, так само як [*BFF*](<Backends for Frontends (BFF)>)*s*\. Другий шар охоплює бізнес\-правила й поділений на бізнес\-піддомени\. Нижчі шари - це бібліотеки та утиліти, згруповані за функціональністю й технологіями\. Будь\-який компонент може використовувати \(оркеструвати\) будь\-що під ним\.

*<ins>Включає</ins>*: Segmented Architecture; distributed monolith, enterprise SOA\.

### [Hierarchy](<Hierarchy>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Hierarchy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Hierarchy.png" alt="Діаграма Hierarchy з поясненнями." loading="lazy" width=100%/>
</a>
</div>

Деякі домени допускають [ієрархічну композицію](<Hierarchy>), де функціональність розподілена по дереву компонентів\.

*<ins>Включає</ins>*: Orchestrator of Orchestrators, Presentation\-Abstraction\-Control \(PAC\) and Hierarchical Model\-View\-Controller \(HMVC\), Bus of Buses, and Cell\-Based \(Microservice\) Architecture \(WSO2 version\) \(Services of Services\)\.

| \<\< [Sandwich](<Sandwich>) | ^ [Головна](<Home>) ^ | [Layered Services](<Layered Services>) \>\> |
| --- | --- | --- |
