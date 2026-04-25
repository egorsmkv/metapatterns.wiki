Зазвичай немає особливого сенсу позбуватися [*Proxy*](<Proxy>) після того, як його інтегровано в систему\. Його єдиний справжній недолік — невелике збільшення затримки для запитів користувачів, якому можна зарадити створенням [обхідних каналів](<Proxy#half-proxy>) між клієнтами й сервісом, якому потрібна низька затримка\. Інший недолік патерна, те що *Proxy* є єдиною точкою відмови, компенсується розгортанням кількох екземплярів *Proxy*\.

Оскільки *Proxies* зазвичай є сторонніми продуктами, ми можемо змінити в них дуже мало:

- Можна додати інший вид *Proxy* поверх наявного\.
- Можна використовувати стек *Proxies* для кожного клієнта, створюючи [*Backends for Frontends*](<Backends for Frontends (BFF)>)\.


## Додати ще один Proxy

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Proxy%20add%20Proxy.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Proxy%20add%20Proxy.png" alt="Proxy додано поверх наявного proxy." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Proxy](<Proxy>), [Layers](<Layers>)\.

<ins>Ціль</ins>: уникнути реалізації узагальненої функціональності\.

<ins>Передумова</ins>: у вас ще немає такого виду *Proxy*\.

Система не обмежена одним видом *Proxies*\. Оскільки *Proxy* представляє вашу систему, не змінюючи її функції, *Proxies* прозорі, а отже їх можна складати в стек\.

Часто має сенс колокувати програмні *Proxies* або використовувати багатофункціональний *Proxy*, щоб зменшити кількість мережевих переходів між клієнтами й системою\. Однак у сильно навантаженій системі *Proxies* можуть споживати багато ресурсів, тож у деяких випадках колокація дає зворотний ефект\.

<ins>Переваги</ins>:

- Ще один аспект вашої системи реалізовано за вас\.


<ins>Недоліки</ins>:

- Затримка погіршується\.
- Більше роботи для адміністраторів\.
- Ще одна можлива точка відмови\.


## Розгорнути Proxy для кожного типу клієнта

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Proxy%20to%20Backends%20for%20Frontends.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Proxy%20to%20Backends%20for%20Frontends.png" alt="Proxy поділено на Backends for Frontends." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Proxy](<Proxy>), [Backends for Frontends](<Backends for Frontends (BFF)>)\.

<ins>Ціль</ins>: дати аспектам комунікації змінюватися між видами клієнтів\.

<ins>Передумова</ins>: ваша система обслуговує кілька видів клієнтів\.

Якщо у вас є внутрішні й зовнішні клієнти або адміністратори й користувачі, може знадобитися варіювати налаштування *Proxies* для кожного виду клієнта, іноді аж до фізичного розділення шляхів мережевої комунікації, щоб кожен вид клієнта оброблявся відповідно до своєї пропускної здатності, пріоритету й дозволів\.

<ins>Переваги</ins>:

- Легко налаштувати різні аспекти комунікації для групи клієнтів\.


<ins>Недоліки</ins>:

- Більше роботи для адміністраторів, бо *Proxies* дублюються\.


| \<\< [Еволюції Shared Repository](<Evolutions of a Shared Repository>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Еволюції Orchestrator](<Evolutions of an Orchestrator>) \>\> |
| --- | --- | --- |
