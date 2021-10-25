[Kotlin style guide](https://developer.android.com/kotlin/style-guide)  
[RedMadRobot Kotlin Style Guide](https://github.com/RedMadRobot/kotlin-style-guide)  
[Kotlin Interview Cheat Sheet](https://medium.com/@kvkvkapilvij/kotlin-interview-cheat-sheet-c62e7850ba73)

**What is the difference between val and var?**  
var — изменяемая переменная, val — постоянная переменная, которая может быть инициарована только 1 раз.

**What is the difference between val and const val?**  
Оба представляют неизменяемые значения, доступные только для чтения и дейтсвующие как final в Java. Переменные val используются для объявления значений времени выполнения (run time), а const val для объявления значений времени компеляции (compile time). Const должен использоваться только с примитивными типами данных, а не для функций и конструкторов.

**When to use lateinit and lazy keywords in kotlin?**  
lateinit используется с изменяемыми значениями, а lazy с неизменяемыми. lateinit инициализирует переменную только тогда, когда это требуется в первый раз. lazy — есть определенные классы, инициализация объектов которых занимает так много времени, что приводит к задержке всего процесса создания класса.

**What is difference between companion object and object?**  

**Why kotlin classes are final by default?**  

**Difference between == operator and === operator?**  

**How to check if lateinit property is initialized or not?**  
С помощью метода isInitialized(). Пример: kotlin this::variableName.isInitialized

**When to use lateinit and lazy keywords in kotlin?**  

**What is difference between companion object and object?**  

**Difference between safe calls(?.) and Non-null Assertion(!!)?**  

**Why kotlin classes are final by default?**  

**What is significance of annotations : @JvmStatic, @JvmOverloads, and @JvmFiled in Kotlin?**

**How to create a singleton in Kotlin?**

**What are advantages to when over switch in kotlin?**

**What are primary and secondary constructors in Kotlin?**

**What are Higher Order Functions?**

# Extensions
[Kotlin Extensions﻿](https://kotlinlang.ru/docs/reference/extensions.html)  
Kotlin позволяет расширять класс путём добавления нового функционала, не наследуясь от этого класса. Kotlin поддерживает функции-расширения и свойства-расширения. Для того, чтобы объявить функцию-расширение, нам нужно указать в качестве префикса расширяемый тип. Расширения вычисляются статически. Расширения на самом деле не проводят никаких модификаций с классами, которые они расширяют. Объявляя расширение, вы создаёте новую функцию, а не новый член класса.

**What are extension functions in Kotlin?**  

# Null Safety
[Kotlin Null-Safety](https://kotlinlang.ru/docs/reference/null-safety.html)  
Система типов Kotlin различает ссылки на те, которые могут иметь значение null (nullable ссылки) и те, которые таковыми быть не могут (non-null ссылки). Безопасные вызовы `?.` полезны в цепочках. Элвис-оператор `?:` — если у нас есть nullable ссылка, мы можем либо провести проверку этой ссылки и использовать её, либо использовать non-null значение.

# Inline Functions
[Kotlin Inline Functions](https://kotlinlang.ru/docs/reference/inline-functions.html)  
В Kotlin существует модификатор inline, которым можно пометить функцию. Основное его предназначение - повысить производительность. Чтобы понять за счёт чего она повышается, нужно вспомнить лямбда-выражения. Как правило, лямбда-выражения компилируются в анонимные классы. То есть каждый раз, когда используется лямбда-выражение, создаётся дополнительный класс. Отсюда вытекают дополнительные накладные расходы у функций, которые принимают лямбду в качестве аргумента. Если же функцию отметить модификатором inline, то компилятор не будет создавать анонимные классы и их объекты для каждого лямбда-выражения, а просто вставит код её реализации в место вызова. Или другими словами встроит её.

**inline**  
Указывает компилятору встроить функцию и лямбда-выражение на стороне вызова.

**noinline**  
Модификатор inline влияет и на функцию, и на лямбду, переданную ей: они обе будут встроены в место вызова. Если вы хотите, чтобы некоторые лямбды, переданные inline-функции, не были встроены, то отметьте их модификатором noinline. Разница между ними в том, что встраиваемая лямбда может быть вызвана только внутри inline-функции, либо может быть передана в качестве встраиваемого аргумента. В то время как noinline-лямбды можно хранить внутри полей, передавать куда-либо итд.

**reified**  
Обозначает параметр типа встроенной функции, как доступный во время выполнения. Это ключевое слово, которое может быть использовано только в inline-функциях. Его цель - получение доступа к информации о типе класса.

# Infix Functions
**What are infix functions?**

# Delegates
[Kotlin Delegates](https://kotlinlang.ru/docs/reference/delegated-properties.html)  
Делегат — это всего лишь класс, который передает значение свойству и обрабатывает его изменения. Благодаря этому мы можем перемещать или делегировать логику геттера и сеттера из самого свойства в отдельный класс и переиспользовать логику. Делегат — это класс с двумя методами: для получения и присвоения значения свойству. Чтобы у него было больше информации, он получает свойство, которое работает через инстанс класса `KProperty` и объект, у которого есть это свойство через `thisRef`. Существует несколько основных видов свойств, которые мы реализовываем каждый раз вручную в случае их надобности. Однако намного удобнее было бы реализовать их раз и навсегда и положить в какую-нибудь библиотеку. Примеры таких свойств:
* ленивые свойства (lazy properties): значение вычисляется один раз, при первом обращении
* свойства, на события об изменении которых можно подписаться (observable properties)
* свойства, хранимые в ассоциативном списке, а не в отдельных полях

# Collections
[Kotlin Collections](https://kotlinlang.ru/docs/reference/collections.html)  

**MutableList**  

# Sequences
[Kotlin Sequences](https://kotlinlang.org/docs/sequences.html)  
Стандартная библиотека Kotlin, помимо коллекций, содержит еще один тип контейнера - последовательности `Sequence<T>`. Последовательности предлагают те же функции, что и `Iterable`, но реализуют другой подход к многоэтапной обработке коллекции. Когда обработка `Iterable` включает в себя несколько шагов, они выполняются с нетерпением: каждый шаг обработки завершается и возвращает свой результат - промежуточную коллекцию. Следующий шаг выполняется для этой коллекции. В свою очередь, многоступенчатая обработка последовательностей по возможности выполняется лениво: фактические вычисления происходят только тогда, когда запрашивается результат всей цепочки обработки. Также различается порядок выполнения операций: `Sequence` выполняет все этапы обработки один за другим для каждого отдельного элемента. В свою очередь, `Iterable` завершает каждый шаг для всей коллекции, а затем переходит к следующему шагу. Таким образом, последовательности позволяют избежать построения результатов промежуточных шагов, тем самым улучшая производительность всей цепочки обработки коллекции. Однако ленивый характер последовательностей добавляет некоторые накладные расходы, которые могут быть значительными при обработке небольших коллекций или выполнении более простых вычислений. Следовательно, вы должны рассмотреть как `Sequence`, так и `Iterable`, и решить, какой из них лучше для вашего случая.

# Sealed Classes
[Kotlin Sealed Classes](https://kotlinlang.ru/docs/reference/sealed-classes.html)  
Изолированные классы используются для отражения ограниченных иерархий классов, когда значение может иметь тип только из ограниченного набора, и никакой другой. Они являются, по сути, расширением enum-классов: набор значений enum типа также ограничен, но каждая enum-константа существует только в единственном экземпляре, в то время как наследник изолированного класса может иметь множество экземпляров, которые могут нести в себе какое-то состояние.

**What are sealed classes in kotlin?**

# Types
**Any**  
Класс Any находится на вершине иерархии — все классы в Kotlin являются наследниками Any. Any — это аналог Object в Java, но с меньшим количеством методов: equals, hashCode, toString.

**Unit**  
Эквивалентен void в Java. В выражении возвращаемый тип можно не указывать, если функция ничего не возвращает. В стандартной библиотеке Kotlin Unit определён как объект, наследуемый от Any и содержащий единственный метод, переопределяющий toString().

**Notning**  
Nothing — класс, который является наследником любого класса в Kotlin, даже класса с модификатором final. При этом Nothing нельзя создать — у него приватный конструктор. Так как невозможно передать или вернуть тип Nothing, он описывает результат «функции, которая никогда ничего не вернёт». Примером может быть функция, которая выбрасывает exception или в которой запущен бесконечный цикл: в любом из этих случаев она никогда не вернёт значения. В приложениях — независимо от того, какой тип данных возвращает функция, — она может никогда не вернуть данные, потому что произошла ошибка или вычисления затянулись на неопределённый срок. В этом случае имеет смысл использовать Nothing. Который никогда не возвращает управление назад. Используют для методов Error, которые пробрасывают ошибку. Никогда ничего не вернет. Это как прыгнуть с обрыва. Unit - прыгнуть с обрыва на веревке и вернуться назад без результата.

# Data Classes
[Kotlin Data Classes](https://kotlinlang.ru/docs/reference/data-classes.html)

**What are data classes in kotlin?**  

# Lambdas
[Kotlin Lambdas](https://kotlinlang.ru/docs/reference/lambdas.html)

# Coroutines
[Coroutines on Android](https://developer.android.com/kotlin/coroutines)  
[Flows on Android](https://developer.android.com/kotlin/flow)  
[Use Kotlin coroutines with Architecture components](https://developer.android.com/topic/libraries/architecture/coroutines)  
[Best practices for coroutines in Android](https://developer.android.com/kotlin/coroutines/coroutines-best-practices)  
[Scope Functions](https://kotlinlang.org/docs/reference/scope-functions.html)  

**Dispatchers**

**Dispatcher.Default**

**Dispatcher.Main**

**Dispatcher.IO**

# Scope functions
[Kotlin Scope Functions](https://kotlinlang.ru/docs/reference/scope-functions.html)  

**What are scope functions in Kotlin?**  

Scoped functions are functions that execute a block of code within the context of an object. There are five scoped functions in kotlin: let, run, with, also and apply.

**let**  

**run**  

**with**  
Позволяет выполнить несколько операций над одним объектом, не повторяя его имени. Функция принимает два аргумента - объект и лямбда-выражение. Первый аргумент преобразуется в получатель лямбда-выражения. К получателю можно обращаться через this.

**apply**  
Работает почти так же, как with, но возвращает объект, переданный в аргументе. Полезна в тех случаях, когда требуется создание экземпляра, у которого следует инициализировать некоторые свойства.

**also**  
Метод для обмена значениями между двумя переменными без участия третьей переменной.

# Special Identifiers
**it**  
Используется внутри лямбды, чтобы косвенно ссылаться на ее параметр.

**field**  
Используется внутри метода доступа свойства для ссылки на backing field свойства.

# Parcelable
[Parcelable implementation generator](https://d.android.com/kotlin/parcelize)

# Keywords and operators
https://kotlinlang.ru/docs/reference/keyword-reference.html

**break**  
Завершает выполнение цикла

**continue**  
Переходит к следующему шагу ближайшего вложенного цикла

**throw**  
Вызывает исключение

**typealias**  
Объявляет псевдоним типа

# Modifiers

**crossline**  
Запрещает нелокальные возвраты в лямбде, передаваемом встроенной функции

**infix**  
Позволяет вызывать функцию в инфиксной записи

**open**  
Позволяет создавать подклассы класса или переопределять элемент

**operator**  
Обозначает функцию как перегрузку оператора или реализацию соглашения

**suspend**  
Обозначает функцию или лямбда как приостанавливаемую (используется как сопрограмма)

**protected**  

**private**  

**internal**  

**public**  