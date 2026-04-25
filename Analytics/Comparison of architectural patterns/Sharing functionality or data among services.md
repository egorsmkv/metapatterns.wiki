Архітектурні патерни проявляють кілька способів спільного використання функціональності або даних між своїми компонентами\. Розгляньмо базовий приклад: виклики двох частин бізнес\-логіки потрібно логувати, причому logger робить щось складніше за прості console prints\. Бізнес\-логіці також потрібен доступ до system\-wide counter\.

## Direct call

Найпростіший спосіб використати shared functionality \(aspect\) — напряму викликати module, який її реалізує\. Це можливо, якщо users і provider aspect живуть в одному process, як у [*Monolith*](<Monolith>) або module\-based \(single application\) [*Layers*](<Layers>)\.

Sharing data всередині process схожий, але зазвичай потребує певного захисту, наприклад [RW lock](https://en.wikipedia.org/wiki/Readers%E2%80%93writer_lock), щоб серіалізувати доступ із кількох threads\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-DirectCall.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-DirectCall.png" alt="Logger і counter, доступні для direct calls усередині monolith або в infrastructure layer Layered Architecture." loading="lazy" width=100%/>
</a>
</div>

## Зробити dedicated service

У distributed system функціональність або дані для shared use можна розмістити в окремому service, доступному мережею; це дає [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>) для shared utilities або [*Shared Repository*](<Shared Repository>) / [*Polyglot Persistence*](<Polyglot Persistence>) для shared data\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-DedicatedService.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-DedicatedService.png" alt="Shared logger, розгорнутий як service у Service-Oriented Architecture. Shared counter, розгорнутий як stand-alone shared database у Polyglot Persistence." loading="lazy" width=100%/>
</a>
</div>

## Делегувати aspect

Менш очевидне рішення — [делегувати](https://datatracker.ietf.org/doc/html/rfc1925) наші потреби іншому layer системи\. Продовжуючи приклад із logging: [*Proxy*](<Proxy>) може логувати user requests, а [*Middleware*](<Middleware>) — interservice communication\. У багатьох випадках один із цих generic components можна сконфігурувати записувати всі calls до methods, які нам потрібно логувати, без змін у коді\!

Подібно service може [поводитися як function](<Programming and architectural paradigms#functional-decentralized-streaming-paradigm--choreography>): отримувати всі потрібні дані у вхідному message і надсилати всю свою роботу як output, лишаючи database access відповідальністю caller\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-Delegate.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-Delegate.png" alt="Message loggers у proxy і middleware. Request counter у gateway pipeline." loading="lazy" width=100%/>
</a>
</div>

## Реплікувати

Нарешті, кожен user компонента може отримати власну replica\. Це робиться неявно в [*Shards*](<Shards>) і явно в [*Service Mesh*](<Mesh#service-mesh>) [*Microservices*](<Services#microservices>) для libraries або [*Data Grid*](<Shared Repository#data-grid-of-space-based-architecture-sba-replicated-cache-distributed-cache>) [*Space\-Based Architecture*](<Mesh#space-based-architecture>) для data\.

Інший випадок replication — імпорт того самого code у кілька services, що трапляється в [single\-layer *Nanoservices*](<Services#inexact-nanoservices-api-layer>)\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-Duplicate.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Conclusion/Sharing-Duplicate.png" alt="Replicated loggers у кожному instance service у Shards, у code, imported кожним Nanoservice, і в sidecars Microservices. Replicated counter у Data Grid." loading="lazy" width=100%/>
</a>
</div>

## Підсумок

Є чотири базові способи shared use функціональності або даних у системі:

- Розгорнути все разом — messy, але швидко й просто\.
- Помістити потрібний компонент у shared service, доступний мережею — повільно й менш надійно\.
- Дати іншому layer системи реалізувати й використати потрібну function від вашого імені — легко, але generic, тому не завжди відповідає потребам вашого коду\.
- Зробити копію компонента для кожного його user — швидко й надійно, але копії важко тримати синхронізованими\.


| \<\< [Порівняння архітектурних патернів](<Comparison of architectural patterns>) | ^ [Порівняння архітектурних патернів](<Comparison of architectural patterns>) ^ | [Pipelines в архітектурних патернах](<Pipelines in architectural patterns>) \>\> |
| --- | --- | --- |
