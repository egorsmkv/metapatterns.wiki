Остання група еволюцій, яку ми розглянемо, насправді не змінює монолітної природи застосунку\. Натомість її мета — поліпшити *налаштовуваність* [*Monolith*](<Monolith>):

- Звичайні [*Plugins*](<Plugins>) — найпряміший підхід, що спирається на замінні фрагменти логіки\.
- [*Hexagonal Architecture*](<Hexagonal Architecture>) — підтип *Plugins*, повністю зосереджений на ізоляції основного коду від будь\-яких сторонніх компонентів, які він використовує\.
- [*Scripts*](<Microkernel#interpreter-script-domain-specific-language-dsl>) — різновид [*Microkernel*](<Microkernel>) — ще один підтип *Plugins*, який дає користувачам системи повний контроль над її поведінкою\.


<a id="support-plugins"></a>

## Підтримати Plugins

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Plugins.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Plugins.png" alt="Plugins налаштовують поведінку monolith." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Plugins](<Plugins>)\.

<ins>Ціль</ins>: спростити налаштування поведінки застосунку\.

<ins>Передумова</ins>: кілька аспектів мають відрізнятися від клієнта до клієнта\.

*Plugins* створюють точки доступу до системи, які дозволяють інженерам збирати дані й керувати вибраними аспектами поведінки системи без потреби вивчати її реалізацію\.

<ins>Переваги</ins>:

- Систему можуть змінювати внутрішні й зовнішні програмісти, які не знають її внутрішніх деталей\.
- Налаштовані версії стає значно легше випускати й підтримувати\.


<ins>Недоліки</ins>:

- Щоб відкрити налаштовувані аспекти системи, можуть знадобитися значні зміни\.
- Тестованість погіршується через кількість можливих варіантів\.
- Продуктивність, імовірно, погіршиться\.


<a id="isolate-dependencies-with-hexagonal-architecture"></a>

## Ізолювати залежності за допомогою Hexagonal Architecture

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Hexagonal.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Hexagonal.png" alt="Базу даних, зовнішні бібліотеки й компонент підтримки протоколу відокремлено від бізнес-логіки та ізольовано адаптерами." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Hexagonal Architecture](<Hexagonal Architecture>) \([Plugins](<Plugins>)\)\.

<ins>Ціль</ins>: ізолювати бізнес\-логіку від зовнішніх залежностей\.

<ins>Передумова</ins>: у системі є сторонні або нестабільні компоненти\.

Основна бізнес\-логіка взаємодіятиме з усіма зовнішніми компонентами через API або SPI, визначені в термінах бізнес\-логіки\. Так вона взагалі ні від чого не залежатиме, а будь\-який компонент можна буде замінити іншою реалізацією або [стабом/моком](https://stackoverflow.com/questions/3459287/whats-the-difference-between-a-mock-stub)\.

<ins>Переваги</ins>:

- Прив'язку до постачальника усунуто\.
- Компонент можна замінити аж до самого кінця життєвого циклу системи\.
- Для тестування та локальної або ранньої розробки підтримуються стаби й моки\.
- Можна надати кілька реалізацій компонента\.


<ins>Недоліки</ins>:

- Потрібні додаткові зусилля, щоб визначити й використовувати інтерфейси\.
- Продуктивність погіршується, переважно через втрачені можливості оптимізації\.


<a id="add-an-interpreter-support-scripts"></a>

## Додати Interpreter \(підтримати Scripts\)

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Interpreter.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/Monolith/Monolith%20to%20Interpreter.png" alt="Високорівневу логіку переписано як scripts, які виконує інтерпретатор." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Scripts aka Interpreter](<Microkernel#interpreter-script-domain-specific-language-dsl>) \([Microkernel](<Microkernel>) \([Plugins](<Plugins>)\)\)\.

<ins>Ціль</ins>: дати користувачам системи змогу реалізовувати власну бізнес\-логіку\.

<ins>Передумова</ins>: домен можна представити високорівневими термінами\.

*Interpreter* дозволяє користувачам розробляти високорівневу бізнес\-логіку з нуля, програмуючи взаємодії наперед визначених будівельних блоків, реалізованих у ядрі системи\. Це дає неперевершену гнучкість ціною продуктивності й складності проєктування\.

<ins>Переваги</ins>:

- Ідеальна гнучкість і налаштовуваність для кожного користувача\.
- Високорівнева бізнес\-логіка пишеться високорівневими термінами, тож її швидко розробляти й легко розуміти\.


<ins>Недоліки</ins>:

- Потребує значних зусиль для правильного проєктування\.
- Якщо API надто дрібнозернистий, можлива велика втрата продуктивності\.
- Тестованість може бути проблемою\.


| \<\< [Еволюції Monolith, що створюють Services](<Evolutions of a Monolith that make Services>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Еволюції Shards, що спільно використовують дані](<Evolutions of Shards that share data>) \>\> |
| --- | --- | --- |
