Інші випадки краще розв'язувати винесенням логіки, що маніпулює кількома [*shards*](<Shards>):

- Виділення [*service*](<Services>) \(як обговорено [вище](<Evolutions of Shards that share data#split-a-service-with-the-coupled-data>)\) дає компонент, що представляє і спільні дані, і спільну логіку\.
- Додавання [*Middleware*](<Middleware>) дозволяє shards взаємодіяти між собою без підтримання прямих з'єднань\. Воно також може виконувати обслуговувальні задачі: відновлення після помилок, реплікацію й масштабування\.
- [*Sharding Proxy*](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) приховує існування shards від клієнтів\.
- [*Orchestrator*](<Orchestrator>) викликає \(або надсилає повідомлення\) кільком shards, щоб обслужити користувацький запит\. Це звільняє shards від потреби самостійно координувати свої стани й дії\.


<a id="add-a-middleware"></a>

## Додати Middleware

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20add%20Middleware.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20add%20Middleware.png" alt="Middleware керує shards і дає їм змогу взаємодіяти між собою." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Shards](<Shards>), [Middleware](<Middleware>), [Layers](<Layers>)\.

<ins>Ціль</ins>: спростити комунікацію між shards, їхнє розгортання та відновлення\.

<ins>Передумова</ins>: багатьом shards потрібно обмінюватися інформацією, деякі можуть відмовляти\.

*Middleware* транспортує повідомлення між shards, перевіряє їхній стан і відновлює ті, що впали\. Воно також може керувати реплікацією даних і розгортанням оновлень програмного забезпечення\.

<ins>Переваги</ins>:

- Shards стають простішими, бо їм не потрібно відстежувати один одного\.
- Є багато добрих сторонніх реалізацій\.


<ins>Недоліки</ins>:

- Продуктивність може погіршитися\.
- Компоненти *Middleware* стають новими точками відмови\.


<a id="add-a-sharding-proxy"></a>

## Додати Sharding Proxy

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20add%20Load%20Balancer.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20add%20Load%20Balancer.png" alt="Sharding proxy звільняє клієнтів від потреби знаходити відповідний shard." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Shards](<Shards>), [Sharding Proxy](<Proxy#load-balancer-sharding-proxy-cell-router-messaging-grid-scheduler>) \([Proxy](<Proxy>)\), [Layers](<Layers>)\.

<ins>Ціль</ins>: спростити код на боці клієнта, приховати вашу реалізацію від клієнтів\.

<ins>Передумова</ins>: кожен клієнт підключається напряму до shard, якому належать його дані\.

Клієнтський застосунок може знати адресу shard, що його обслуговує, і підключатися до нього без посередників\. Це найшвидший спосіб комунікації, але він заважає змінювати кількість шардів або інші деталі реалізації без оновлення всіх клієнтів, що може бути недосяжним\. Посередник може допомогти\.

<ins>Переваги</ins>:

- Ваша система стає ізольованою від своїх клієнтів\.
- Ви можете винести загальні аспекти в *Proxy* замість того, щоб реалізовувати їх у shards\.
- *Proxies* доступні готовими\.


<ins>Недоліки</ins>:

- Додатковий мережевий перехід збільшує затримку, якщо тільки ви не розгорнете *Sharding Proxy* як [*Ambassador*](<Proxy#on-the-client-side-ambassador>), розміщений поряд із кожним клієнтом, що повертає проблему оновлень клієнтського програмного забезпечення\.
- *Sharding Proxy* є єдиною точкою відмови, якщо його не [*replicated*](<Shards#persistent-copy-replica>)\.


<a id="move-the-integration-logic-into-an-orchestrator"></a>

## Перенести інтеграційну логіку в Orchestrator

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20use%20Orchestrator.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Shards/Shards%20use%20Orchestrator.png" alt="Високорівнева логіка shards переходить до спільного оркестратора, який інтегрує дані, збережені й оброблені окремими shards." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Shards](<Shards>), [Orchestrator](<Orchestrator>), [Layers](<Layers>)\.

<ins>Ціль</ins>: ізолювати shards від знання один про одного\.

<ins>Передумова</ins>: shards зв'язані через свою високорівневу логіку\.

Коли високорівневий сценарій використовує кілька shards \([*Scatter\-Gather* і *MapReduce*](<Orchestrator#api-composer-remote-facade-gateway-aggregation-composed-message-processor-scatter-gather-mapreduce>) — найпростіші приклади\), варто винести всі такі сценарії в окремий безстановий модуль\. Це робить shards незалежними один від одного\.

<ins>Переваги</ins>:

- Shards не мусять знати один про одного\.
- Високорівневу логіку може писати високорівневою мовою окрема команда\.
- Високорівневу логіку можна розгортати незалежно\.
- Основний код має стати значно простішим\.


<ins>Недоліки</ins>:

- Затримка збільшиться\.
- *Orchestrator* стає єдиною точкою відмови з доброю ймовірністю пошкодити ваші дані\.


<ins>Подальші кроки</ins>:

- [*Shard* або *replicate* *Orchestrator*](<Orchestrator#scaled>), щоб підтримати більше навантаження й лишатися онлайн у разі його відмови\.
- *Persist* *Orchestrator* \(дати йому окрему базу даних\), щоб переконатися, що в разі відмови він не лишить напівзафіксованих транзакцій\.
- *Розділити* *Orchestrator* [на *Backends for Frontends*](<Evolutions of Layers to gain flexibility#divide-the-orchestration-layer-into-backends-for-frontends>) або [*SOA*\-style layer](<Orchestrator#a-service-per-use-case-soa-style>), якщо у вас є кілька типів клієнтів або workflow відповідно\.


| \<\< [Еволюції Shards, що спільно використовують дані](<Evolutions of Shards that share data>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Еволюції Layers, що створюють більше шарів](<Evolutions of Layers that make more layers>) \>\> |
| --- | --- | --- |
