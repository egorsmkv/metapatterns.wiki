Ця частина присвячена аналізу архітектурних [метапатернів](<Metapatterns>), адже якщо таксономія патернів у цій книжці є кроком уперед порівняно зі станом мистецтва, вона має дати плоди, які ми зможемо зібрати\.

У мене не було часу дослідити кожну ідею, зібрану під час написання книжки й публікації окремих розділів для зворотного зв'язку\. Нижче наведено кілька таких відкладених тем, які в майбутньому можуть стати додатковими розділами:

- Деякі архітектурні патерни \(*CQRS*, *Cache*, *Microservices* тощо\) з'являються під кількома метапатернами\. Кожен окремий випадок має власну історію, що навчає і про потреби програмних систем, і про використання метапатернів\.
- Є різні способи поділити компонент на підкомпоненти: [*Layers of Services*](<Service-Oriented Architecture (SOA)>) відрізняються від [*Layered Services*](<Layered Services>)\. Це варто дослідити\.
- Архітектурна якість може залежати від структури системи\. Наприклад, клієнтський запит можна розділити на три підзапити, які обробляються послідовно або паралельно, залежно від топології \(наприклад [*Pipeline*](<Pipeline>), [*Orchestrated Services*](<Orchestrator#api-composer-remote-facade-gateway-aggregation-composed-message-processor-scatter-gather-mapreduce>) або [*Replicas*](<Shards#persistent-copy-replica>)\), тож саме топологія визначає latency\. Можна навіть записати формули на кшталт:
  - L = L1 \+ L2 \+ L3 для *Pipeline*,
  - L = MAX\(L1, L2, L3\) для *Orchestrated Services*, що працюють паралельно,
  - L = MIN\(L1, L2, L3\) для *Replicas* із [*Request Hedging*](https://grpc.io/docs/guides/request-hedging/)\.


Інші менші теми, які я зміг розглянути, стали такими розділами:

- [Порівняння](<Comparison of architectural patterns>) способів, якими різні архітектури [спільно використовують функціональність або дані](<Sharing functionality or data among services>), [будують pipelines](<Pipelines in architectural patterns>) і використовують [dependency inversion](<Dependency inversion in architectural patterns>) та [indirection](<Indirection in commands and queries>)\.
- [Неоднозначні патерни](<Ambiguous patterns>), значення яких відрізняється від автора до автора\.
- [Еволюція архітектури програмного забезпечення](<Architecture and product life cycle>) протягом життєвого циклу продукту\.
- [Реальні приклади](<Real-world inspirations for architectural patterns>), які надихають метапатерни\.
- [Cohesion і decoupling](<The heart of software architecture>) як головні архітектурні рушії: їхній [вплив на forces](<Cohesers and decouplers>), [взаємодія в патернах](<Deconstructing patterns>) і, нарешті, короткий посібник із [вибору архітектури](<Choose your own architecture>), придатної для вашого проєкту\.


## Зміст:

- [Порівняння архітектурних патернів](<Comparison of architectural patterns>)
  - [Спільне використання функціональності або даних між сервісами](<Sharing functionality or data among services>)
  - [Pipelines в архітектурних патернах](<Pipelines in architectural patterns>)
  - [Dependency inversion в архітектурних патернах](<Dependency inversion in architectural patterns>)
  - [Indirection у commands і queries](<Indirection in commands and queries>)
- [Неоднозначні патерни](<Ambiguous patterns>)
- [Архітектура й життєвий цикл продукту](<Architecture and product life cycle>)
- [Реальні джерела натхнення для архітектурних патернів](<Real-world inspirations for architectural patterns>)
- [Серце архітектури програмного забезпечення](<The heart of software architecture>)
  - [Cohesers і decouplers](<Cohesers and decouplers>)
  - [Деконструкція патернів](<Deconstructing patterns>)
  - [Оберіть власну архітектуру](<Choose your own architecture>)

| \<\< [Mesh](<Mesh>) | ^ [Головна](<Home>) ^ | [Порівняння архітектурних патернів](<Comparison of architectural patterns>) \>\> |
| --- | --- | --- |
