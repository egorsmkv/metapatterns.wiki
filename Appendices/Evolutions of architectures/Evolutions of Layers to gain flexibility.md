Остання група еволюцій, яку варто розглянути, стосується того, як зробити систему адаптивнішою\. Ми вже [обговорили](<Evolutions of a Monolith that rely on Plugins>) такі еволюції для [*Monolith*](<Monolith>):

- Поведінку системи можна змінювати через [*Plugins*](<Plugins>)\.
- [*Hexagonal Architecture*](<Hexagonal Architecture>) захищає бізнес\-логіку від залежностей на бібліотеки й бази даних\.
- [*Scripts*](<Microkernel#interpreter-script-domain-specific-language-dsl>) дозволяють налаштовувати логіку системи окремо для кожного клієнта\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Layers%20-%20Further%202.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Layers%20-%20Further%202.png" alt="Діаграми Layers із plugins, Layers із scripts та Hexagonal Architecture із шаровим ядром." loading="lazy" width=100%/>
</a>
</div>

Є також нова еволюція, що змінює верхній \(оркестраційний\) шар:

- *Orchestration layer* можна розділити на [*Backends for Frontends*](<Backends for Frontends (BFF)>), щоб відповідати потребам кількох типів клієнтів\.


<a id="divide-the-orchestration-layer-into-backends-for-frontends"></a>

## Розділити orchestration layer на Backends for Frontends

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Backends%20for%20Frontends.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Layers/Layers%20to%20Backends%20for%20Frontends.png" alt="Application layer розділено на Backends for Frontends." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Layers](<Layers>), [Backends for Frontends aka BFFs](<Backends for Frontends (BFF)>)\.

<ins>Ціль</ins>: дати кожному типу клієнта окрему команду розробки\.

<ins>Передумова</ins>: між типами клієнтів немає спільної високорівневої логіки\.

Можливо, ваша система має різні типи користувачів, наприклад покупців, продавців і адміністраторів, або веб\- і мобільні застосунки\. Підтримувати окремий інтеграційний модуль для кожного типу клієнта може бути легше, ніж тримати весь непов'язаний код разом в одному інтеграційному шарі\.

<ins>Переваги</ins>:

- Кожен тип клієнта отримує окрему команду, яка може вибрати найвідповідніші технології\.
- Ви позбуваєтеся єдиної великої кодової бази інтеграційного шару\.


<ins>Недоліки</ins>:

- Немає доброго способу спільно використовувати код між *BFFs* \(у [наївній реалізації](<Orchestrator#monolithic>)\)\.
- З'являються нові компоненти, які треба адмініструвати\.


<ins>Подальші кроки</ins>:

- [Розвивайте *BFFs*](<Backends for Frontends (BFF)#evolutions>), додаючи спільний *layer* або [*Sidecars*](<Proxy#on-the-system-side-sidecar>) для спільної функціональності\.


| \<\< [Еволюції Layers для поліпшення продуктивності](<Evolutions of Layers to improve performance>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Еволюції Services, що перебудовують сервіси](<Evolutions of Services that restructure services>) \>\> |
| --- | --- | --- |
