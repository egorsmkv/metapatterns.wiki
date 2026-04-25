Не всі шаруваті архітектури однаково шаруваті\. [*Monolith*](<Monolith>) із [*Proxy*](<Proxy>) або базою даних уже зайшов на територію [*Layers*](<Layers>), але ще далекий від отримання всіх його переваг\. Він може продовжити шлях кількома способами, які [раніше обговорювалися](<Evolutions of a Monolith that result in Layers>) для *Monolith*:

- Використання *бази даних* \(якщо ви її ще не використовуєте\) дає змогу покластися на ретельно оптимізовану сучасну підсистему для обробки й зберігання даних\.
- [*Proxies*](<Proxy>) — так само повторно використовувані узагальнені модулі, які можна додавати за потреби\.
- Реалізація [*Orchestrator*](<Orchestrator>) поверх вашої системи може поліпшити досвід програмування та продуктивність під час виконання для ваших клієнтів\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Layers.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Layers.png" alt="Діаграма викликів у шаруватій системі. Один запит від клієнта Orchestrator перетворює на кілька викликів нижчих шарів." loading="lazy" width=100%/>
</a>
</div>

Також часто:

- Розділяють бізнес\-логіку на два [*шари*](<Layers>)\.


## Розділити бізнес\-логіку на два шари

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20in%20Two.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20Split%20in%20Two.png" alt="Бекенд поділено на прикладний і доменний шари." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Layers](<Layers>)\.

<ins>Ціль</ins>: дати частинам бізнес\-логіки змінюватися за якостями, поліпшити структуру коду\.

<ins>Передумова</ins>: високорівнева й низькорівнева логіка слабко зв’язані\.

Часто бекенд можна розділити на [інтеграційний](<Layers#application-use-cases-or-integration>) \([оркестраційний](<Orchestration>)\) і [доменний](<Layers#domain-business-rules-or-model>) шари\. Це дає одній команді змогу спеціалізуватися на користувацьких сценаріях використання, тоді як інша глибоко занурюється в доменні знання та інфраструктуру\.

<ins>Переваги</ins>:

- Ви отримуєте додаткову команду розробки\.
- Високорівневі сценарії використання можна розгортати окремо від бізнес\-правил\.
- Шари можуть розходитися в технологіях і стилях\.
- Код може [стати менш складним](<Modules and complexity>)\.


<ins>Недоліки</ins>:

- Є невеликий штраф продуктивності\.
- Глибоке налагодження стає складнішим\.


| \<\< [Еволюції Shards, що спільно використовують логіку](<Evolutions of Shards that share logic>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Еволюції Layers, що допомагають великим проєктам](<Evolutions of Layers that help large projects>) \>\> |
| --- | --- | --- |
