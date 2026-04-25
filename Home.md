# Вікі архітектурних патернів

Цей сайт має кілька цілей:

1. #### Стати вікі архітектурних патернів

   Тут є багато патернів. Я витратив понад рік на збирання архітектурних патернів і стилів, пов'язаних зі структурою системи. 

   Тут ви знайдете [*Microservices*](<Services#Microservices>) і [*Microkernel*](<Microkernel>), але не [*Test-Driven Development*](https://herbertograca.com/2018/08/27/distillation-of-tdd-where-did-it-all-go-wrong/) (це патерн методології) чи [*Dead Letter Channel*](https://www.enterpriseintegrationpatterns.com/patterns/messaging/DeadLetterChannel.html) (це патерн комунікації).

2. #### Показати, що патерни утворюють ієрархію

   Патернів надто багато. Тому деякі з них схожі, адже людський розум може винайти лише обмежену кількість різних речей. Ця вікі групує патерни за їхньою структурою та функцією, а також описує конкретні особливості, сценарії використання, переваги й недоліки для кожної групи патернів загалом, щоб окреслити ширшу картину й уникнути повторів. 

   Наприклад, [*Scatter-Gather* і *MapReduce*](<Orchestrator#api-composer-remote-facade-gateway-aggregation-composed-message-processor-scatter-gather-mapreduce>) майже ідентичні (*Scatter-Gather* не має кроку Reduce), тоді як їхній зв'язок із [*Saga*](<Orchestrator#orchestrated-saga-saga-orchestrator-saga-execution-component-transaction-script-coordinator>) віддаленіший, але все одно простежуваний (кожен із трьох патернів координує компоненти системи).

3. #### Дати інтуїтивний спосіб вивчати патерни

   Коли патерни впорядковані в ієрархію, обсяг інформації, яку потрібно запам'ятати для вивчення нового патерну, значно зменшується, бо він відрізняється від інших патернів своєї групи лише дрібними деталями.

   Крім того, якщо ми можемо перелічити патерни й побачити, як вони пов'язані між собою, то можемо [порівнювати їх](<Comparison of architectural patterns>) і навіть знаходити порожні місця в наших знаннях - саме так я відкрив [*Polyglot Persistence*](<Polyglot Persistence>).

З чого почати:

* [Покажчик патернів](<Appendix I. Index of patterns>)
* [Діаграми та нотація](<About this book#diagrams>)
* [Базова теорія](<Metapatterns>)

Ви можете завантажити це як книгу з [GitHub](https://github.com/denyspoltorak/metapatterns) або [Leanpub](https://leanpub.com/metapatterns) (де також є кілька відгуків і докладний зміст). Робота ліцензована за [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).

Будь-яка допомога з контентом, зокрема додавання нових патернів або виправлення вже описаних, буде доречною.

## Зміст:

### [Вступ](<Introduction>)

- [Про цю книгу](<About this book>)
- [Метапатерни](<Metapatterns>)

### [Основи архітектури програмного забезпечення](<Foundations of software architecture>)

- [Модулі та складність](<Modules and complexity>)
- [Сили, асинхронність і розподіленість](<Forces, asynchronicity, and distribution>)
- [Чотири види програмного забезпечення](<Four kinds of software>)
- [Організація комунікації](<Arranging communication>)
  - [Парадигми програмування та архітектури](<Programming and architectural paradigms>)
  - [Оркестрація](<Orchestration>)
  - [Хореографія](<Choreography>)
  - [Спільні дані](<Shared data>)
  - [Порівняння стилів комунікації](<Comparison of communication styles>)

### [Базові метапатерни](<Basic metapatterns>)

- [Monolith](<Monolith>)
- [Shards](<Shards>)
- [Layers](<Layers>)
- [Services](<Services>)
- [Pipeline](<Pipeline>)

### [Метапатерни розширення](<Extension metapatterns>)

- [Middleware](<Middleware>)
- [Shared Repository](<Shared Repository>)
- [Proxy](<Proxy>)
- [Orchestrator](<Orchestrator>)
- [Sandwich](<Sandwich>)

### [Фрагментовані метапатерни](<Fragmented metapatterns>)

- [Layered Services](<Layered Services>)
- [Polyglot Persistence](<Polyglot Persistence>)
- [Backends for Frontends (BFF)](<Backends for Frontends (BFF)>)
- [Service-Oriented Architecture (SOA)](<Service-Oriented Architecture (SOA)>)
- [Hierarchy](<Hierarchy>)

### [Метапатерни реалізації](<Implementation metapatterns>)

- [Plugins](<Plugins>)
- [Hexagonal Architecture](<Hexagonal Architecture>)
- [Microkernel](<Microkernel>)
- [Mesh](<Mesh>)

### [Аналітика](<Analytics>)

- [Порівняння архітектурних патернів](<Comparison of architectural patterns>)
  - [Спільне використання функціональності або даних між сервісами](<Sharing functionality or data among services>)
  - [Pipeline в архітектурних патернах](<Pipelines in architectural patterns>)
  - [Інверсія залежностей в архітектурних патернах](<Dependency inversion in architectural patterns>)
  - [Непряма взаємодія в командах і запитах](<Indirection in commands and queries>)
- [Неоднозначні патерни](<Ambiguous patterns>)
- [Архітектура та життєвий цикл продукту](<Architecture and product life cycle>)
- [Реальні джерела натхнення для архітектурних патернів](<Real-world inspirations for architectural patterns>)
- [Серце архітектури програмного забезпечення](<The heart of software architecture>)
  - [Згуртовувачі та роз'єднувачі](<Cohesers and decouplers>)
  - [Деконструкція патернів](<Deconstructing patterns>)
  - [Обери власну архітектуру](<Choose your own architecture>)

### [Додатки](<Appendices>)

- [Подяки](<Acknowledgements>)
- [Згадані книги](<Books referenced>)
- [Авторські права](<Copyright>)
- [Застереження](<Disclaimer>)
- [Еволюції архітектур](<Evolutions of architectures>)
  - [Еволюції Monolith, що ведуть до Shards](<Evolutions of a Monolith that lead to Shards>)
  - [Еволюції Monolith, що приводять до Layers](<Evolutions of a Monolith that result in Layers>)
  - [Еволюції Monolith, що створюють Services](<Evolutions of a Monolith that make Services>)
  - [Еволюції Monolith, що спираються на Plugins](<Evolutions of a Monolith that rely on Plugins>)
  - [Еволюції Shards, що спільно використовують дані](<Evolutions of Shards that share data>)
  - [Еволюції Shards, що спільно використовують логіку](<Evolutions of Shards that share logic>)
  - [Еволюції Layers, що створюють більше шарів](<Evolutions of Layers that make more layers>)
  - [Еволюції Layers, що допомагають великим проєктам](<Evolutions of Layers that help large projects>)
  - [Еволюції Layers для поліпшення продуктивності](<Evolutions of Layers to improve performance>)
  - [Еволюції Layers для здобуття гнучкості](<Evolutions of Layers to gain flexibility>)
  - [Еволюції Services, що перебудовують сервіси](<Evolutions of Services that restructure services>)
  - [Еволюції Services, що додають шари](<Evolutions of Services that add layers>)
  - [Еволюції Pipeline](<Evolutions of a Pipeline>)
  - [Еволюції Middleware](<Evolutions of a Middleware>)
  - [Еволюції Shared Repository](<Evolutions of a Shared Repository>)
  - [Еволюції Proxy](<Evolutions of a Proxy>)
  - [Еволюції Orchestrator](<Evolutions of an Orchestrator>)
  - [Еволюції Sandwich](<Evolutions of a Sandwich>)
- [Формат метапатерну](<Format of a metapattern>)
- [Глосарій](<Glossary>)
- [Історія змін](<History of changes>)
- [Покажчик патернів](<Index of patterns>)

| \<\< [Покажчик патернів](<Index of patterns>) |  | [Вступ](<Introduction>) \>\> |
| --- | --- | --- |
