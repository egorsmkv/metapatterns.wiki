Уявіть підземелля з драконами\. Воно складається із залів, з'єднаних тунелями\. Кожен зал *згуртований*\. Тунелі — вузькі інтерфейси, які *розв'язують* їх\. Зал аморфний: він може мати будь\-яку форму, але не може відкриватися до іншого залу інакше як через тунель — такі правила гри\. Тунелі одночасно обмежують свободу залів і з'єднують їх\.

## Принципи SOLID

Якщо *cohesion* і *decoupling* диктують архітектуру програмного забезпечення, вони мають проявлятися в її принципах\. Погляньмо на [SOLID](https://en.wikipedia.org/wiki/SOLID):

- *Single responsibility principle*, також відомий як [*do one thing and do it well*](https://en.wikipedia.org/wiki/Unix_philosophy#Do_One_Thing_and_Do_It_Well), — загальна порада тримати непов'язану функціональність розв'язаною\.
- *Open\-closed principle* і *Liskov substitution principle* відокремлюють логіку батьківського класу або код, що його використовує, відповідно від функціональності підкласів\.
- *Interface segregation principle* відокремлює незалежні частини інтерфейсу об'єкта\.
- *Dependency inversion principle* відокремлює користувачів об'єкта від його реалізації\.


Майте на увазі, що кожен із цих принципів сам по собі передбачає розв'язування, яке не є безкоштовним: ваше програмне забезпечення може отримати забагато рухомих частин і строгих правил, щоб лишатися простим для читання й підтримки\.

> Коли ми обираємо між згуртованістю і розв'язуванням, ми обираємо між одним компонентом і парою компонентів, з'єднаних обмежувальним правилом\. Що більше розв'язування, то більше компонентів і правил потрібно обробляти\. Рано чи пізно кількість окремих компонентів і правил перевантажить будь\-якого розробника\.

## Патерни Gang of Four

Тепер обговорімо щось практичніше, а саме \[[GoF](<Books referenced#gof>)\] [патерни](https://en.wikipedia.org/wiki/Design_Patterns#Patterns_by_type), які здаються винахідливими, але хакерськими способами переставити ролі у вашому коді\. Вони перевизначають звичайні правила OOP, що корисно, коли потрібна додаткова гнучкість\. Наприклад, *creational patterns* втручаються в зазвичай згуртовану послідовність *select type – create – initialize – use* під час роботи з об'єктом\.

Деякі патерни забезпечують базове розв'язування:

- [*Adapter*](https://refactoring.guru/design-patterns/adapter) перекладає між двома взаємодійними компонентами, щоб вони могли еволюціонувати незалежно\.
- [*Observer*](https://refactoring.guru/design-patterns/observer) відокремлює подію від реакцій, які вона спричиняє, реєструючи обробники під час виконання\.
- [*Chain of Responsibility*](https://refactoring.guru/design-patterns/chain-of-responsibility) відокремлює виклик методу від виконання методу\. Виклик методу об'єкта клієнтом запускає відповідний метод іншого об'єкта\.


Інші розбивають функціональність або дані класу на дві чи більше частин і жонглюють ними під час виконання:

- [*Proxy*](https://refactoring.guru/design-patterns/proxy) відокремлює представлення об'єкта від реалізації, уможливлюючи ліниве завантаження або віддалений доступ\.
- [*Flyweight*](https://refactoring.guru/design-patterns/flyweight) відокремлює незмінні дані\-члени класу, щоб економити пам'ять через об'єднання кількох екземплярів ідентичних даних\.
- [*Strategy*](https://refactoring.guru/design-patterns/strategy) і [*Decorator*](https://refactoring.guru/design-patterns/decorator) відокремлюють вимір функціональності об'єкта, щоб дозволити зміни під час виконання або композицію поведінки об'єкта відповідно\.
- [*State*](https://refactoring.guru/design-patterns/state) розділяє поведінку об'єкта на кілька класів на основі стану об'єкта\.
- [*Template Method*](https://refactoring.guru/design-patterns/template-method) відокремлює кілька аспектів поведінки класу від його головного алгоритму й загортає варіації цих аспектів у підкласи\.
- [*Bridge*](https://refactoring.guru/design-patterns/bridge) відокремлює високорівневу ієрархію класів від їхніх низькорівневих деталей реалізації, які можуть містити ортогональну ієрархію\.
- [*Memento*](https://refactoring.guru/design-patterns/memento) відокремлює час життя стану об'єкта від самого об'єкта\.


З іншого боку, кілька патернів збирають окремі компоненти разом:

- [*Command*](https://refactoring.guru/design-patterns/command) збирає всі дані, потрібні для виклику методу\.
- [*Mediator*](https://refactoring.guru/design-patterns/mediator) — згуртована реалізація сценаріїв використання з кількома об'єктами\.
- [*Composite*](https://refactoring.guru/design-patterns/composite) і [*Facade*](https://refactoring.guru/design-patterns/facade) представляють кілька об'єктів як згуртовану сутність\. *Composite* транслює виклик до свого інтерфейсу кожному об'єкту, який містить, тоді як *Facade* [оркеструє](<Orchestration>) загорнуту підсистему\.
- [*Abstract Factory*](https://refactoring.guru/design-patterns/abstract-factory) і [*Builder*](https://refactoring.guru/design-patterns/builder) інкапсулюють *вибір типу* і *ініціалізацію* для кількох пов'язаних ієрархій, щоб клієнтський код отримував об'єкти з набору узгоджених типів\. Крім того, *Builder* перехресно зв'язує створені об'єкти у згуртовану підсистему, яка повертається клієнту *builder* як ціле\.


Решта патернів вибирає аспект або два поведінки об'єкта і переносить їх в інше місце:

- [*Iterator*](https://refactoring.guru/design-patterns/iterator) переносить код обходу елементів контейнера з клієнтів контейнера в реалізацію контейнера, відокремлюючи його клієнтів від алгоритму ітерації\.
- [*Visitor*](https://refactoring.guru/design-patterns/visitor) збирає дії, які клієнт має виконати над кожним видом об'єктів в ієрархії, відокремлюючи їх від класів, що утворюють ієрархію\.
- *Interpreter* відокремлює клієнтські сценарії від решти системи, записуючи їх спеціальною мовою і запускаючи в захищеному середовищі\.
- [*Prototype*](https://refactoring.guru/design-patterns/prototype) зв'язує *вибір типу* і *ініціалізацію* разом та відокремлює їх від *створення* об'єкта\.
- [*Singleton*](https://refactoring.guru/design-patterns/singleton) зв'язує *створення* і *ініціалізацію* глобального об'єкта з кожним викликом його методів\.
- [*Factory Method*](https://refactoring.guru/design-patterns/factory-method) відокремлює *ініціалізацію* від *вибору типу* і приховує обидва від користувачів класу\.


Як бачимо, кожен патерн \[[GoF](<Books referenced#gof>)\] зводиться до зв'язування \(роблення *згуртованим*\) та/або розділення \(*розв'язування*\) певної функціональності або відповідальностей\.

## Архітектурні метапатерни

Нарешті, завершіть книжку ітерацією метапатернами й поглядом на їхні корені крізь призму об'єднання й розділення\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Basic.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Basic.png" alt="Діаграми Monolith, Shards, Layers, Services і Pipeline з виділеними згуртованими й розв'язаними компонентами." loading="lazy" width=100%/>
</a>
</div>

[Базові архітектури](<Basic metapatterns>):

- [*Monolith*](<Monolith>) тримає все разом для швидких і брудних проєктів:
  - Повна *cohesiveness* дає низьку latency, економну продуктивність і просте налагодження\.
- [*Shards*](<Shards>) нарізають великомасштабний застосунок на кілька екземплярів:
  - *Decoupling* екземплярів уможливлює масштабування, але жертвує консистентністю спільних даних\.
- [*Layers*](<Layers>) відокремлюють високорівневий код від низькорівневої реалізації:
  - *Cohesion* усередині шару робить його простим для реалізації й налагодження\.
  - *Decoupled* шари можуть відрізнятися технологіями й властивостями, але дещо повільніші й важкі для глибокого налагодження\.
- [*Services*](<Services>) ділять складну систему на піддомени:
  - *Cohesiveness* сервісу тримає його простим і ефективним, коли йому не треба радитися з іншими сервісами\.
  - *Decoupling* дозволяє розробку більших кодових баз кількома спеціалізованими командами, але глобальні сценарії використання стають складними\.
- [*Pipeline*](<Pipeline>) розділяє обробку даних на самодостатні кроки:
  - *Decoupling* спрощує перекомпонування або розширення системи, але збільшує latency\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Extension.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Extension.png" alt="Діаграми Services with middleware, Services with shared repository, Services with proxy, Services with orchestrator і Sandwich з виділеними cohesive і decoupled components." loading="lazy" width=100%/>
</a>
</div>

[Групування пов'язаної функціональності](<Extension metapatterns>):

- [*Middleware*](<Middleware>) відокремлює реалізацію комунікації та/або керування екземплярами від бізнес\-логіки:
  - *Cohesive* шар комунікації надійний і уніфікований, тому його легко вивчити\.
  - *Decoupling* комунікаційних concerns від бізнес\-логіки спрощує останню\.
- [*Shared Repository*](<Shared Repository>) відокремлює дані від коду, уможливлюючи [data\-centric programming](<Shared data>):
  - *Cohesive* дані консистентні й прості в обробці\.
  - *Decoupled* бізнес\-логіку можна масштабувати або поділяти [незалежно](<Programming and architectural paradigms#procedural-data-centric-paradigm--shared-data>) від даних\.
- [*Proxy*](<Proxy>) виступає посередником між системою і клієнтами, беручи на себе один або кілька аспектів їхньої комунікації:
  - *Cohesive* крайовим компонентом легше керувати і його легше захищати\.
  - *Decoupling* загальних аспектів спрощує бізнес\-логіку, але зазвичай збільшує latency\.
- [*Orchestrator*](<Orchestrator>) збирає безліч складних сценаріїв використання у виділений шар:
  - *Cohesive* сценарії використання легко розуміти й налагоджувати\.
  - *Decoupling* [сценаріїв використання](<Layers#application-use-cases-or-integration>) від [доменного logic](<Layers#domain-business-rules-or-model>) дозволяє варіації технологій, але збільшує latency і ускладнює глибоке налагодження\.
- [*Sandwich*](<Sandwich>) віддаляє і control, і data від доменних правил, які стають сегментованими:
  - *Cohesive* протокол, сценарії використання й дані інтегрують систему\.
  - *Decoupling* компонентів піддоменів один від одного й від загальносистемних шарів тримає кожну частину системи достатньо малою й незалежною\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Fragmented.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Fragmented.png" alt="Діаграми Layered Services, Services with Polyglot Persistence, Backends for Frontends, Service-Oriented Architecture і Top-Down Hierarchy з виділеними cohesive і decoupled components." loading="lazy" width=100%/>
</a>
</div>

[Decoupled топології](<Fragmented metapatterns>):

- [*Layered Services*](<Layered Services>) спершу decouple піддомени, а потім шари в кожному піддомені:
  - *Decoupled* піддомени дозволяють розробку кількома командами й великі codebases, але ускладнюють глобальні сценарії використання\. *Decoupled* шари уможливлюють варіації технологій усередині піддомену і [обмежують взаємозалежності](<Orchestration#mutual-orchestration>) між піддоменами до одного шару\.
- [*Polyglot Persistence*](<Polyglot Persistence>) ділить дані між кількома сховищами даних:
  - *Decoupling* покращує продуктивність через спеціалізацію баз даних ціною консистентності\.
- [*Backends for Frontends*](<Backends for Frontends (BFF)>) виділяють один або два компоненти \(a [*Proxy*](<Proxy>) та/або [*Orchestrator*](<Orchestrator>)\) для кожного виду клієнта\.
  - *Decoupling* дозволяє кастомізацію для кожного типу клієнта, але ускладнює спільне використання функціональності між клієнтами\.
- [*Service\-Oriented Architecture*](<Service-Oriented Architecture (SOA)>) спершу розділяє велику систему на шари, потім ділить кожен шар на сервіси:
  - *Decoupling* шарів дивним чином уможливлює повторне використання, бо будь\-який компонент верхнього шару може звертатися до кожного компонента під ним\. *Decoupling* сервісів усередині шарів дозволяє розробку кількома командами\. Недоліки: висока latency, складність системи й взаємозалежності\.
- [*Hierarchy*](<Hierarchy>) рекурсивно відокремлює загальну й спеціалізовану логіку, долаючи складність:
  - *Cohesive* загальна й піддоменно\-специфічна бізнес\-логіка допомагає читабельності й налагодженню\.
  - *Decoupled* шари й піддомени дозволяють модифікацію і розширення локальної функціональності ціною продуктивності\.


<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Implementation.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Heart/Implementation.png" alt="Діаграми Plugins, Hexagonal Architecture, Microkernel і Mesh з виділеними cohesive і decoupled components." loading="lazy" width=100%/>
</a>
</div>

[Реалізація компонентів](<Implementation metapatterns>):

- [*Plugins*](<Plugins>) відокремлюють customizable аспекти поведінки системи:
  - *Decoupling* кількох аспектів системи дозволяє fine\-tuned behavior, але потребує ретельного дизайну й може знижувати продуктивність\.
- [*Hexagonal Architecture*](<Hexagonal Architecture>) ізолює бізнес\-логіку від зовнішніх залежностей:
  - *Decoupling* захищає від vendor lock\-in і підтримує автоматичне тестування ціною втрачених можливостей оптимізації\.
- [*Microkernel*](<Microkernel>) виступає посередником між споживачами ресурсів і постачальниками ресурсів:
  - *Cohesive* керування ресурсами оптимізує використання ресурсів\.
  - *Decoupling* дозволяє безшовну заміну постачальників ресурсів\.
- [*Mesh*](<Mesh>) агрегує розподілені компоненти у віртуальний шар:
  - Віртуальна *cohesion* приховує складність розподіленої комунікації від клієнтського коду\.
  - Фактичне *decoupling* \(розподілення\) вузлів уможливлює масштабування і fault tolerance\.


| \<\< [Cohesers і decouplers](<Cohesers and decouplers>) | ^ [Серце архітектури програмного забезпечення](<The heart of software architecture>) ^ | [Оберіть власну архітектуру](<Choose your own architecture>) \>\> |
| --- | --- | --- |
