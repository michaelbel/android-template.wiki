[**Guide to app architecture**](https://developer.android.com/jetpack/guide)  
[**GitHub Android Architecture Book**](https://github.com/AndroidArchitecture/AndroidArchitectureBook)  
[**Habr Многомодульность в Android с точки зрения архитектуры**](https://habr.com/ru/company/kaspersky/blog/422555)  
[**Java Design Patterns**](https://github.com/iluwatar/java-design-patterns)  
[**Kotlin Design Patterns**](https://github.com/dbacinski/Design-Patterns-In-Kotlin)  
[**Семантическое версионирование**](https://semver.org/lang/ru)  
[**LeakCanary**](https://github.com/square/leakcanary)

***

## Code Style
[Kotlin style guide](https://developer.android.com/kotlin/style-guide)   
[Surf Android Standart Code Style](https://github.com/surfstudio/SurfAndroidStandard/blob/dev/G-0.5.0/docs/main.md)   
[Surf Studio Java Code Style](https://github.com/surfstudio/java-code-style)   
[Habr Манифест чистого программирования](https://habr.com/ru/post/424051/)   
[Ajdevy Android Project Guidelines](https://gist.github.com/ajdevy/9e70df7b82e521668c15aaff24cd4e76)   
[Ribot Android Project Guidelines](https://github.com/ribot/android-guidelines/blob/master/project_and_code_guidelines.md)  
[Mustani Android Convention Cheatsheet](https://github.com/mastani/android-convention-cheatsheet)  
[RedMadRobot Kotlin Style Guide](https://github.com/RedMadRobot/kotlin-style-guide)

## Object-Oriented Programming (OOP)
**Объектно-ориентированное программирование (ООП)** - методология программирования, основанная на представлении программы в виде совокупности объектов, каждый из которых является экземпляром определенного класса, а классы образуют иерархию наследования.  
|Name|Summary|
|:--|:--|
|Инкапсуляция|Это контроль доступа к полям и методам объекта. Частью инкапсуляции является сокрытие данных через модификаторы доступа: public, private, protected|
|Полиморфизм|Свойство системы, позволяющее иметь множество реализаций одного интерфейса. Например, есть метод attach() и 3 класса реализуют его по разному: атака пушкой, мечом и копьем. При этом система ничего не знает про реализации и просто вызывает метод attach(), сигнатура которого одинакова для всех классов|
|Наследование|Механизм, позволяющий одним классам наследовать свойства и поведение других классов для дальнейшего расширения или модификации.|

## Абстракция
В ООП все крутится вокруг абстракции. Абстракция присуща для любого программирования, не только для ООП, поэтому она стоит отдельно. В ООП абстракция означает, что для каждого объекта мы задаём минимальное количество методов, полей и описаний, которые позволят нам решить задачу. Чем меньше характеристик, тем лучше абстракция, но ключевые характеристики убирать нельзя.

## Interface
Зачем нужен?

## Domain-Driven Design (DDD)
Domain-driven design. Предметно-ориентированное проектирование.

## SOLID
SOLID — Аббревиатура включающая 5 основных принципов ООП.  
|Name|Summary|
|:--|:--|
|Single Responsibility|Принцип единственной ответственности. Каждый класс должен решать только одну задачу. Одна функция должна выполнять только одно законченное действие.|
|Open-Closed|Программные сущности (классы, модули, функции) должны быть открыты для расширения, но не для модификации.|
|Liskov Substitution|Поведение методов в дочернем классе должно следовать принципам базового класса, а не изменять их. То есть, дочерний класс переопределяя методы или переменные, не должен менять заложенную логику базового класса. В этом примере Square должен быть отдельным классом и ни в коем случае не наследоваться от Rectangle. То есть, поведение методов не должно изменяться. Если написано, что метод возвращает ширину, значит он и должен возвращать ширину, а не что-то другое.|
|Interface Segregation|Создавайте узкоспециализированные интерфейсы, предназначенные для конкретного клиента. Клиенты не должны зависеть от интерфейсов, которые они не используют. Клиенты не должны реализовывать методы, которые им не нужно использовать. Интерфейс должен решать лишь какую-то одну задачу, поэтому всё, что выходит за рамки этой задачи, должно быть вынесено в другой интерфейс или интерфейсы.|
|Dependency Inversion|Объектом зависимости должна быть абстракция, а не что-то конкретное. Модули верхних уровней не должны зависеть от модулей нижних уровней. Оба типа модулей должны зависеть от абстракций. Абстракции не должны зависеть от деталей. Детали должны зависеть от абстракций. Например, у вас есть следующие модули в приложении: presentation(модуль для показа чего либо на экране) и data(модуль для хранения и получения данных). Соответственно presentation будет зависеть от модуля data, так как ему необходимо получать данные для отображения их на экране, но вот модулю data совсем не нужно ничего знать о presentation, ему абсолютно все равно, как эти данные будут отображаться, модуль data просто предоставляет данные.|

## Clean
|Name|Summary|
|:--|:--|
|MVC|Model-View-Controller|
|MVP|Model-View-Presenter|
|MVI|Model-View-Intent|
|MVVM|Model-View-ViewModel|

## Design Patterns
|Name|Summary|
|:--|:--|
|Singleton|Когда нам необходим один экземппляр объекта и глобальная точка доступа к нему. Пример: класс Application в Android.|
|Декаратор||

## Dependency Injection (DI)
[**Dependency injection in Android**](https://d.android.com/training/dependency-injection)  
DI увеличивает декомпозицию кода. Или простым языком — уменьшает связность разных участков кода, что даёт нам улучшенную тестируемость, масштабируемость и простоту.

Видеоуроки:  
[Основы Dagger](https://youtu.be/1dOsef2ZzQ8)  
[Организация модулей. Типы Inject. Способы доставки зависимостей](https://youtu.be/xif-1cnSHxs)