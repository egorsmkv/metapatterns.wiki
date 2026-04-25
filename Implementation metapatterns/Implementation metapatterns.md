Кілька топологій систем стосуються реалізації компонентів:

### [Plugins](<Plugins>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Plugins.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Plugins.png" alt="Діаграма Plugins Architecture з поясненнями." loading="lazy" width=100%/>
</a>
</div>

Патерн [*Plugins*](<Plugins>) стосується відокремлення головної логіки системи від налаштовуваних деталей її поведінки\. Це дає змогу використовувати ту саму кодову базу для кількох варіантів або клієнтів\.

*<ins>Включає</ins>*: Plug\-In Architecture, Addons, Strategy, Hooks\.

### [Hexagonal Architecture](<Hexagonal Architecture>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Hexagonal%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Hexagonal%20Architecture.png" alt="Діаграма Hexagonal Architecture з поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Hexagonal Architecture*](<Hexagonal Architecture>) - це спеціалізація [*Plugins*](<Plugins>), у якій кожну зовнішню залежність ізольовано за [*Adapter*](<Proxy#adapter-anticorruption-layer-abstraction-layer-open-host-service-gateway-message-translator-api-service-cell-gateway-inexact-backend-for-frontend-database-access-layer-data-mapper-repository-driver>), що спрощує оновлення або заміну сторонніх компонентів\.

*<ins>Включає</ins>*: Ports and Adapters, Onion Architecture, Clean Architecture; Model\-View\-Presenter \(MVP\), Model\-View\-ViewModel \(MVVM\), Model\-View\-Controller \(MVC\), Action\-Domain\-Responder \(ADR\), Pedestal і Cell \(Cluster або Domain\)\.

### [Microkernel](<Microkernel>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Microkernel.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Microkernel.png" alt="Діаграма Microkernel з поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Microkernel*](<Microkernel>) - це ще одне похідне від [*Plugins*](<Plugins>), із рудиментарним компонентом *core*, який виступає посередником між *споживачами* ресурсів \(*застосунками*\) і *постачальниками* ресурсів\. Мікроядро є [*Middleware*](<Middleware>) для *застосунків* і [*Orchestrator*](<Orchestrator>) для *постачальників*\.

*<ins>Включає</ins>*: operating system, software framework, virtualizer, distributed runtime, interpreter, configuration file, Saga Engine, AUTOSAR Classic Platform\.

### [Mesh](<Mesh>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Mesh.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Mesh.png" alt="Діаграма Services поверх mesh з поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Mesh*](<Mesh>) складається з shard\-ів, що взаємодіють між собою, кожен із яких може розміщувати застосунок\. Shard\-и зливаються в відмовостійкий розподілений [*Middleware*](<Middleware>)\.

*<ins>Включає</ins>*: grid; peer\-to\-peer networks, Leaf\-Spine Architecture, Actors, Service Mesh, Space\-Based Architecture\.

| \<\< [Hierarchy](<Hierarchy>) | ^ [Головна](<Home>) ^ | [Plugins](<Plugins>) \>\> |
| --- | --- | --- |
