Коли проєкт зростає, він зазвичай ділиться на сервіси, модулі або як би ви не називали компоненти, що відповідають його піддоменам \(або обмеженим контекстам, якщо вони невеликі\):

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Monolith%20to%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Monolith%20to%20Services.png" alt="Моноліт, поділений на сервіси." loading="lazy" width=100%/>
</a>
</div>

Однак системні сценарії використання потребують співпраці між кількома такими сервісами, тож нам потрібен спосіб організувати їхню комунікацію\.

Оскільки інтеграція не є унікальною для розподілених систем, ми почнемо з розгляду знайомих парадигм програмування, а потім застосуємо ті самі ідеї до архітектури\.

## Зміст:

- [Парадигми програмування та архітектури](<Programming and architectural paradigms>)
- [Оркестрація](<Orchestration>)
- [Хореографія](<Choreography>)
- [Спільні дані](<Shared data>)
- [Порівняння стилів комунікації](<Comparison of communication styles>)

| \<\< [Чотири види програмного забезпечення](<Four kinds of software>) | ^ [Основи архітектури програмного забезпечення](<Foundations of software architecture>) ^ | [Парадигми програмування та архітектури](<Programming and architectural paradigms>) \>\> |
| --- | --- | --- |
