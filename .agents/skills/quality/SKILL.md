---
name: Code Quality Principles (SOLID, KISS, DRY) for C#
description: Learn how to apply SOLID principles, KISS heuristic, and DRY rule in C# development to write maintainable and readable code.
framework: C#
---

## SOLID

**SOLID** — это акроним, обозначающий пять принципов проектирования в объектно-ориентированном программировании:
*   **S**ingle Responsibility (SRP): у класса должна быть только одна причина для изменения.
*   **O**pen-Closed (OCP): код должен быть открыт для расширения, но закрыт для модификации.
*   **L**iskov Substitution (LSP): подклассы должны быть заменяемы на экземпляры их суперклассов без нарушения корректности программы.
*   **I**nterface Segregation (ISP): клиенты не должны зависеть от интерфейсов, которые они не используют.
*   **D**ependency Inversion (DIP): высокоуровневые модули не должны зависеть от низкоуровневых; оба типа модулей должны зависеть от абстракций.

 [9](https://tr-page.yandex.ru/translate?lang=en-ru&url=https%3A%2F%2Fwww.c-sharpcorner.com%2Farticle%2Fthe-solid-principles-in-c-sharp%2F)[13](https://skillbox.ru/media/code/principy-solid-chto-eto-i-pochemu-ih-ispolzuyut-vse-senory/)

**В C#** эти принципы помогают создавать гибкую архитектуру. Например, для соблюдения SRP можно выделить отдельные классы для бизнес-логики и работы с данными. OCP реализуется через интерфейсы и наследование.

## KISS

**KISS** (Keep It Simple, Stupid) призывает избегать излишней сложности. В коде это значит:
*   делать методы короткими (до 50 строк), решающими одну задачу; [5](https://synergy.ru/akademiya/programming/kiss_yagni_dry_i_drugie_princzipov_kotoryie_dolzhen_znat_kazhdyij_razrabotchik)
*   использовать понятные, самодокументирующиеся имена переменных и методов; [5](https://synergy.ru/akademiya/programming/kiss_yagni_dry_i_drugie_princzipov_kotoryie_dolzhen_znat_kazhdyij_razrabotchik)
*   избегать сложных конструкций (например, глубоко вложенных switch-case); [16](https://habr.com/ru/articles/967732/)
*   не подключать библиотеки, если нужна всего одна функция. [15](https://skillbox.ru/media/code/printsip_kiss_v_programmirovanii/)

**Важно:** KISS не означает писать примитивный код. Простота измеряется числом сущностей, которые нужно держать в голове при чтении куска кода. [17](https://checkroi.ru/blog/principy-programmirovaniya-kiss-dry-solid/)

## DRY

**DRY** (Don't Repeat Yourself) означает, что каждый фрагмент знания должен быть описан один раз и использоваться многократно. В C# это проявляется в вынесении общей логики в отдельные методы, свойства или даже классы. [8](https://skillbox.ru/media/code/eto-klassika-eto-znat-nado-dry-kiss-solid-yagni-i-drugie-poleznye-sokrashcheniya/)[5](https://synergy.ru/akademiya/programming/kiss_yagni_dry_i_drugie_princzipov_kotoryie_dolzhen_znat_kazhdyij_razrabotchik)

**Пример:** если нужно валидировать email в нескольких местах, лучше создать универсальный метод `IsValidEmail`, чем писать эту логику в каждом контроллере.

## Как эти принципы работают вместе

Эти принципы не существуют изолированно. Например:
*   **SOLID** помогает структурировать код на уровне архитектуры (интерфейсы, абстракции), что напрямую способствует соблюдению DRY и упрощает следование KISS. [10](https://metanit.com/sharp/patterns/5.1.php)
*   **KISS** подсказывает, когда стоит отказаться от сложных паттернов в пользу простого решения. [16](https://habr.com/ru/articles/967732/)
*   **DRY** и **KISS** часто конфликтуют: вынесение общего кода в абстракцию может добавить лишний уровень и снизить читаемость. Здесь важно найти баланс. [17](https://checkroi.ru/blog/principy-programmirovaniya-kiss-dry-solid/)

## Чеклист для ревью

При code review задавайте себе эти вопросы:
*   Не выполняет ли класс сразу несколько несвязанных обязанностей (нарушение SRP)?
*   Можно ли заменить прямое изменение класса (например, в бизнес-логике) на расширение через интерфейс (OCP)?
*   Есть ли дублирование кода, которое можно вынести в переиспользуемый метод (DRY)?
*   Не усложнена ли логика лишними абстракциями (KISS)?

## Важное замечание

Любой принцип стоит применять с умом. Не стоит возводить их в абсолют — в некоторых узкоспециализированных или очень простых задачах они могут только усложнить код. Всегда оценивайте контекст и требования задачи.
