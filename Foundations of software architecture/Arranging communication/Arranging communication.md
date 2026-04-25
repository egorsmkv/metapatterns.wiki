Коли проєкт зростає, він зазвичай ділиться на сервіси, модулі або як би ви не називали компоненти, що відповідають його піддоменам \(або обмеженим контекстам, якщо вони невеликі\):

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Monolith%20to%20Services.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Communication/Monolith%20to%20Services.png" alt="Моноліт, поділений на сервіси." loading="lazy" width=100%/>
</a>
</div>

Однак системні сценарії використання потребують співпраці між кількома такими сервісами, тож нам потрібен спосіб організувати їхню комунікацію\.

Оскільки інтеграція не є унікальною для розподілених систем, ми почнемо з розгляду знайомих парадигм програмування, а потім застосуємо ті самі ідеї до архітектури\.

## Зміст:

- [Programming and architectural paradigms](<Programming and architectural paradigms>)
- [Orchestration](<Orchestration>)
- [Choreography](<Choreography>)
- [Shared data](<Shared data>)
- [Comparison of communication styles](<Comparison of communication styles>)

| \<\< [Four kinds of software](<Four kinds of software>) | ^ [Foundations of software architecture](<Foundations of software architecture>) ^ | [Programming and architectural paradigms](<Programming and architectural paradigms>) \>\> |
| --- | --- | --- |
