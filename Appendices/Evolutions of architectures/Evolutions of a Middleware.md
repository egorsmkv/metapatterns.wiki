[*Middleware*](<Middleware>) навряд чи буде видалено \(хоча його можна замінити\), щойно його вбудовано в систему\. Еволюцій небагато, бо *Middleware* є стороннім продуктом, який навряд чи будуть змінювати:

- Якщо використовуване *Middleware* не відповідає бажаному режиму комунікації між деякими вашими сервісами, можна розгорнути друге спеціалізоване *Middleware*\.
- Якщо потрібно об’єднати кілька наявних систем, це робиться додаванням ще одного шару *Middleware*, що приводить до [*Bottom\-Up Hierarchy \(Bus of Buses\)*](<Hierarchy#bottom-up-hierarchy-bus-of-buses-network-of-networks>)\.


## Додати вторинне Middleware

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Middleware%20add%20Middleware.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Middleware%20add%20Middleware.png" alt="Спеціалізоване middleware додано до системи, яка вже має узагальнене middleware." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Middleware](<Middleware>)\.

<ins>Ціль</ins>: підтримати спеціалізовану комунікацію між [масштабованими](<Shards#stateless-pool-instances-replicated-load-balanced-services-work-queue-lambdas>) сервісами\.

<ins>Передумова</ins>: система покладається на *Middleware* для масштабування\.

Якщо поточне *Middleware* надто узагальнене для потреб системи, можна додати ще одне для спеціалізованої комунікації\. Нове *Middleware* не керує екземплярами сервісів\.

<ins>Переваги</ins>:

- Підтримує спеціалізовану комунікацію без потреби писати код для відстеження екземплярів сервісів\.


<ins>Недоліки</ins>:

- Вам усе одно потрібно повідомляти нове *Middleware*, коли екземпляр сервісу створюється або зникає\.
- З’являється додатковий компонент для адміністрування\.


## Об’єднати дві системи, побудувавши Bottom\-Up Hierarchy

<div align="center">
<a href="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Middleware%20to%20Bus%20of%20Buses.png">
<img src="https://raw.githubusercontent.com/denyspoltorak/metapatterns/main/ArchitecturalMetapatterns/Evolutions/2/Middleware%20to%20Bus%20of%20Buses.png" alt="Низькорівневе middleware з’єднує кілька високорівневих middlewares." loading="lazy" width=100%/>
</a>
</div>

<ins>Патерни</ins>: [Bottom\-up Hierarchy](<Hierarchy#bottom-up-hierarchy-bus-of-buses-network-of-networks>) \([Hierarchy](<Hierarchy>), [Middleware](<Middleware>)\)\.

<ins>Ціль</ins>: інтегрувати дві системи без важкого рефакторингу\.

<ins>Передумова</ins>: обидві системи використовують *Middleware*\.

Якщо ми не можемо змінити спосіб, у який сервіси кожної підсистеми використовують її *Middleware*, слід додати нове *Middleware*, щоб з’єднати наявні *Middleware*\.

<ins>Переваги</ins>:

- Не потрібно чіпати нічого в наявних сервісах\.


<ins>Недоліки</ins>:

- Продуктивність страждає через подвійне перетворення між протоколами\.
- З’являється новий компонент, який може відмовити \(жалюгідно\)\.


| \<\< [Еволюції Pipeline](<Evolutions of a Pipeline>) | ^ [Еволюції архітектур](<Evolutions of architectures>) ^ | [Еволюції Shared Repository](<Evolutions of a Shared Repository>) \>\> |
| --- | --- | --- |
