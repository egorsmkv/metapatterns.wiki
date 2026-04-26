Архітектурні патерни проявляють кілька способів спільного використання функціональності або даних між своїми компонентами\. Розгляньмо базовий приклад: виклики двох частин бізнес\-логіки потрібно логувати, причому логер робить щось складніше за прості виведення в консоль\. Бізнес\-логіці також потрібен доступ до загальносистемного лічильника\.

## Прямий виклик

Найпростіший спосіб використати спільну функціональність \(аспект\) — напряму викликати модуль, який її реалізує\. Це можливо, якщо користувачі й постачальник аспекту живуть в одному процесі, як у [*Monolith*](<Monolith>) або модульних \(з одним застосунком\) [*Layers*](<Layers>)\.

Спільне використання даних усередині процесу схоже, але зазвичай потребує певного захисту, наприклад [RW lock](https://en.wikipedia.org/wiki/Readers%E2%80%93writer_lock), щоб серіалізувати доступ із кількох потоків\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-DirectCall.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-DirectCall.png" alt="Логер і лічильник, доступні для прямих викликів усередині monolith або в інфраструктурному шарі Layered Architecture." loading="lazy" width=100%/>
</a>
</div>

## Зробити виділений сервіс

У розподіленій системі функціональність або дані для спільного використання можна розмістити в окремому сервісі, доступному мережею; це дає [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>) для спільних утиліт або [*Shared Repository*](<Shared Repository>) / [*Polyglot Persistence*](<Polyglot Persistence>) для спільних даних\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-DedicatedService.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-DedicatedService.png" alt="Спільний логер, розгорнутий як сервіс у Service-Oriented Architecture. Спільний лічильник, розгорнутий як окрема спільна база даних у Polyglot Persistence." loading="lazy" width=100%/>
</a>
</div>

## Делегувати аспект

Менш очевидне рішення — [делегувати](https://datatracker.ietf.org/doc/html/rfc1925) наші потреби іншому шару системи\. Продовжуючи приклад із логуванням: [*Proxy*](<Proxy>) може логувати запити користувачів, а [*Middleware*](<Middleware>) — міжсервісну комунікацію\. У багатьох випадках один із цих узагальнених компонентів можна сконфігурувати записувати всі виклики методів, які нам потрібно логувати, без змін у коді\!

Подібно сервіс може [поводитися як функція](<Programming and architectural paradigms#functional-decentralized-streaming-paradigm--choreography>): отримувати всі потрібні дані у вхідному повідомленні й надсилати всю свою роботу як вихідні дані, лишаючи доступ до бази даних відповідальністю викликача\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-Delegate.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-Delegate.png" alt="Логери повідомлень у proxy і middleware. Лічильник запитів у gateway pipeline." loading="lazy" width=100%/>
</a>
</div>

## Реплікувати

Нарешті, кожен користувач компонента може отримати власну репліку\. Це робиться неявно в [*Shards*](<Shards>) і явно в [*Service Mesh*](<Mesh#service-mesh>) [*Microservices*](<Services#microservices>) для бібліотек або [*Data Grid*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>) [*Space\-Based Architecture*](<Mesh#space-based-architecture>) для даних\.

Інший випадок реплікації — імпорт того самого коду в кілька сервісів, що трапляється в [одношарових *Nanoservices*](<Services#inexact-nanoservices-api-layer>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-Duplicate.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-Duplicate.png" alt="Репліковані логери в кожному екземплярі сервісу в Shards, у коді, імпортованому кожним Nanoservice, і в sidecars Microservices. Реплікований лічильник у Data Grid." loading="lazy" width=100%/>
</a>
</div>

## Підсумок

Є чотири базові способи спільного використання функціональності або даних у системі:

- Розгорнути все разом — неохайно, але швидко й просто\.
- Помістити потрібний компонент у спільний сервіс, доступний мережею — повільно й менш надійно\.
- Дати іншому шару системи реалізувати й використати потрібну функцію від вашого імені — легко, але узагальнено, тому не завжди відповідає потребам вашого коду\.
- Зробити копію компонента для кожного його користувача — швидко й надійно, але копії важко тримати синхронізованими\.


| \<\< [Порівняння архітектурних патернів](<Comparison of architectural patterns>) | ^ [Порівняння архітектурних патернів](<Comparison of architectural patterns>) ^ | [Pipelines в архітектурних патернах](<Pipelines in architectural patterns>) \>\> |
| --- | --- | --- |
