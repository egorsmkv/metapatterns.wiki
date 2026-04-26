Ці патерни розширюють [*Services*](<Services>), [*Shards*](<Shards>) або навіть [*Monolith*](<Monolith>) шаром, який забезпечує один чи два аспекти поведінки системи й часто склеює інші компоненти докупи\.

### [Middleware](<Middleware>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Middleware.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Middleware.png" alt="Діаграма Services із middleware та поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Middleware*](<Middleware>) — це шар, який реалізує комунікацію між екземплярами компонентів системи, а також може керувати цими екземплярами\. Так кожен екземпляр звільняється від потреби відстежувати інші екземпляри, до яких звертається\.

*<ins>Містить</ins>*: \(Message\) Broker і Deployment Manager\.

### [Shared Repository](<Shared Repository>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Shared%20Repository.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Shared%20Repository.png" alt="Діаграма Services зі спільним репозиторієм та поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Shared Repository*](<Shared Repository>) зберігає дані системи, підтримує їхню цілісність через транзакції та може підтримувати підписки на зміни в підмножинах даних\. Це дозволяє іншим компонентам системи зосередитися на реалізації бізнес-логіки\.

*<ins>Містить</ins>*: Shared Database, Blackboard, Data Grid of Space\-Based Architecture, Shared Memory і Shared File System\.

### [Proxy](<Proxy>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Proxy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Proxy.png" alt="Діаграма Services із proxy та поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Proxy*](<Proxy>) виступає посередником між системою та її клієнтами, прозоро беручи на себе певну загальну функціональність\.

*<ins>Містить</ins>*: Full Proxy і Half\-Proxy; Sidecar і Ambassador; Firewall, Response Cache, Load Balancer, Reverse Proxy та різні Adapters, наприклад Anticorruption Layer, Open Host Service, багато Abstraction Layers, Repository і навіть User Interface\.

### [Orchestrator](<Orchestrator>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Orchestrator.png" alt="Діаграма Services з orchestrator та поясненнями." loading="lazy" width=100%/>
</a>
</div>

[*Orchestrator*](<Orchestrator>) реалізує сценарії використання як послідовності викликів до нижчих компонентів, які зазвичай залишаються необізнаними про існування одне одного\.

*<ins>Містить</ins>*: Workflow Owner, Application Layer, Facade, Mediator; API Composer, Scatter\-Gather, MapReduce, Process Manager, Saga Execution Component та Integration \(Micro\-\)Service\.

### [Sandwich](<Sandwich>)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Sandwich.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Contents/Sandwich.png" alt="Діаграма Sandwich Architecture та поясненнями." loading="lazy" width=93%/>
</a>
</div>

[*Sandwich*](<Sandwich>) ділить найбільший і слабко зв'язаний [*доменний* шар](<Layers#domain-business-rules-or-model>) на модулі або сервіси, тоді як інші шари залишаються монолітними\.

*<ins>Містить</ins>*: Service\-Based Architecture, Space\-Based Architecture, Blackboard Architecture, Nanoservices, Command Query Responsibility Segregation \(CQRS\)\.

| \<\< [Pipeline](<Pipeline>) | ^ [Home](<Home>) ^ | [Middleware](<Middleware>) \>\> |
| --- | --- | --- |
