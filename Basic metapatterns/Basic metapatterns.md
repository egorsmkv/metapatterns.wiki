Базові [метапатерни](<Metapatterns>) є водночас поширеними самостійними архітектурами й будівельними блоками для складніших систем\. Вони охоплюють однокомпонентну *монолітну* архітектуру та результати її поділу вздовж кожної з [координатних осей](<Metapatterns#the-system-of-coordinates>), а саме *абстрактності*, *піддомену* та *шардингу*:

### [Monolith](<Monolith>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Monolith.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Monolith.png" alt="Діаграма Monolith із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Monolith*](<Monolith>) — це однокомпонентна система, найпростіша можлива архітектура\. Її легко написати, але важко розвивати й підтримувати\.

*<ins>Охоплює</ins>*: Reactor, Proactor і Half\-Sync/Half\-Async\.

### [Shards](<Shards>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Shards.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Shards.png" alt="Діаграма Shards із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Shards*](<Shards>) — це кілька екземплярів [*Monolith*](<Monolith>)\. Вони масштабовані, але зазвичай потребують зовнішнього компонента для координації\.

*<ins>Охоплює</ins>*: Shards і Amazon Cells, Replicas, Pool of Stateless Instances та Create on Demand\.

### [Layers](<Layers>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Layers.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Layers.png" alt="Діаграма Layered Architecture із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Layers*](<Layers>) містять по одному компоненту на кожен рівень абстракції\. Шари можуть відрізнятися технологіями й forces та масштабуватися окремо\.

*<ins>Охоплює</ins>*: Layers і Tiers\.

### [Services](<Services>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Services.png" alt="Діаграма Services із поясненнями." loading="lazy" width=93%/>
</a>
</div>

[*Services*](<Services>) ділять систему на піддомени, часто утворюючи частини порівнянного розміру, які можна доручити окремим командам\. Однак систему з *Services* важко синхронізувати або налагоджувати\.

*<ins>Охоплює</ins>*: Service\-Based Architecture, Modular Monolith \(Modulith\), Microservices, Device Drivers і Actors\.

### [Pipeline](<Pipeline>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Pipeline.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Pipeline.png" alt="Діаграма Pipeline із поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Pipeline*](<Pipeline>) — це різновид [*Services*](<Services>) з односпрямованим потоком\. Кожен сервіс реалізує один крок обробки даних\. Система гнучка, але може вийти з\-під контролю\.

*<ins>Охоплює</ins>*: Pipes and Filters, Choreographed Event\-Driven Architecture і Data Mesh\.

| \<\< [Порівняння стилів комунікації](<Comparison of communication styles>) | ^ [Головна](<Home>) ^ | [Monolith](<Monolith>) \>\> |
| --- | --- | --- |
