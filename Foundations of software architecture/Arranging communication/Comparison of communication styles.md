Ми коротко розглянули три підходи до комунікації: оркестрацію, хореографію та спільні дані\. Згадаймо, коли має сенс використовувати кожен із них\.

[*Orchestration*](<Orchestration>) будується навколо [сценаріїв використання](<Layers#application-use-cases-or-integration>)\. Їх легко програмувати й додавати, якими б складними вони не ставали\. Тож якщо ваш \(під\)домен зв'язний або ваше розуміння його ще розвивається, це правильний шлях: ви зможете змінювати високорівневу логіку будь-яким уявним способом, бо виражаєте її зручним імперативним кодом\.

[*Shared data*](<Shared data>) — це все про… гм… доменні дані\. Якщо ви справді \(вважаєте, що\) знаєте свій домен і він має справу зі зв'язаними даними, це ваш шанс\. Ви навіть можете додати *Orchestrator*, якщо є сценарії використання, що охоплюють кілька піддоменів\. Бізнес-логіку буде легко розширювати, тоді як зміни в схемі даних напевно спричинять хаос\.

[*Choreography*](<Choreography>) окупається для слабко зв'язаних доменів із кількома простими сценаріями використання\. Вона має добру продуктивність і гнучкість, але їй бракує виразної сили оркестрації, і вона стає дуже заплутаною, коли кількість задач і компонентів зростає\. Найкраще вона працює з незалежними командами та відкладеною обробкою — коли користувачі не чекають негайних результатів своїх дій\.

Є порада [від Microsoft](https://learn.microsoft.com/en-us/azure/architecture/patterns/choreography) і \[[DEDS](<Books referenced#deds>)\], яка цілком слушна: використовуйте хореографію для комунікації між *обмеженими контекстами* \(піддоменами\), але повертайтеся до оркестрації \(або, можливо, спільних даних\) усередині кожного контексту\. Справді, піддомени, ймовірно, слабко зв'язані, а більшість користувацьких запитів не перетинає меж піддоменів — це дає надію, що їхні взаємодії нечисленні й не критичні за часом\. Якщо дотримуватися цієї поради, ми отримуємо [*Cell\-Based Architecture*](<Hierarchy#in-depth-hierarchy-cell-based-microservice-architecture-wso2-version-segmented-microservice-architecture-services-of-services-clusters-of-services>) \([визначення WSO2](https://github.com/wso2/reference-architecture/blob/master/reference-architecture-cell-based.md)\), яка поєднує найкраще з двох світів: оркестрацію та/або спільні дані для сильно зв'язаних частин і хореографію між ними\.

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Cell-Based%20Architecture.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Cell-Based%20Architecture.png" alt="Діаграма Cell-Based Architecture." loading="lazy" width=100%/>
</a>
</div>

До речі, ви могли помітити кілька дивних випадків:

- [*Orchestrator*](<Orchestrator>) у [системі керування](<Four kinds of software#control-real-time-hardware-input>) не виконує сценарії, а його спосіб дії нагадує хореографію\.
- Хореографована система може використовувати [спільний формат повідомлень](<Shared Repository#inexact-stamp-coupling>), через що вона нагадує систему зі спільними даними, хоча спільної бази даних немає\.
- Спільну базу даних можна використати, щоб [реалізувати messaging](<Shared Repository#persistent-event-log-shared-event-store>) для оркестрованої або хореографованої системи, фактично перетворивши її на [*Middleware*](<Middleware>)\.


Це, ймовірно, означає, що наше розрізнення режимів комунікації дещо штучне, і, можливо, варто шукати ще невідому глибшу модель\.

| \<\< [Спільні дані](<Shared data>) | ^ [Організація комунікації](<Arranging communication>) ^ | [Базові метапатерни](<Basic metapatterns>) \>\> |
| --- | --- | --- |
