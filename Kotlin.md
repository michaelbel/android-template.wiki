[Android’s Kotlin-first approach](https://d.android.com/kotlin/first)  
[Kotlin style guide](https://d.android.com/kotlin/style-guide)  
[RedMadRobot Kotlin Style Guide](https://github.com/RedMadRobot/kotlin-style-guide)

**What is the difference between val and var?**  
var — изменяемая переменная, val — постоянная переменная, которая может быть инициарована только 1 раз.

**What is the difference between val and const val?**  
Оба представляют неизменяемые значения, доступные только для чтения и дейтсвующие как final в Java. Переменные val используются для объявления значений времени выполнения (run time), а const val для объявления значений времени компеляции (compile time). Const должен использоваться только с примитивными типами данных, а не для функций и конструкторов.

**When to use lateinit and lazy keywords in kotlin?**  
lateinit используется с изменяемыми значениями, а lazy с неизменяемыми. lateinit инициализирует переменную только тогда, когда это требуется в первый раз. lazy — есть определенные классы, инициализация объектов которых занимает так много времени, что приводит к задержке всего процесса создания класса.

**What is difference between companion object and object?**  
compation object инициализируется при загрузке класса, в который он включен. Object по умолчанию инициализируется лениво — при первом обращении.

**Why kotlin classes are final by default?**  
Если бы классы были открыты по умолчанию и мы бы забыли пометить класс как final, могли бы возникнуть проблемы. Но когда мы забываем пометить класс как open и расширяем его — компилятор нас уведомляет и никаких проблем не возникает.

**Difference between == operator and === operator?**  
Оператор == сравнивает значения переменных, а оператор === проверяет, равны ли ссылки на переменную.  
val number = Integer(1)  
val anotherNumber = Integer(1)  
number == anotherNumber // true (structural equality)  
number === anotherNumber // false (referential equality)

**How to check if lateinit property is initialized or not?**  
С помощью метода isInitialized(). Пример: kotlin this::variableName.isInitialized

**When to use lateinit and lazy keywords in kotlin?**  
Lateinit используется с изменяемыми переменными, а lazy — с неизменяемыми. Lazy инициализирует переменную только тогда, когда это впервые необходимо. Есть определенные классы, инициализация объектов которых очень сложна и занимает так много времени, что приводит к задержке всего процесса создания класса.

**What is difference between companion object and object?**  
Companion object инициализируется при загрузке класса. Объект по умолчанию инициализируется лениво — при первом обращении.

**Why kotlin classes are final by default?**  
Если бы классы были открыты по умолчанию и мы бы забыли пометить класс как final могли бы возникнуть проблемы. Если мы не пометим класс как open и попытаемся расширить его — компилятор нас уведомит об ошибке.

**How to create a singleton in Kotlin?**  
Just use object. For example: object ASingleton.

**What are advantages to when over switch in kotlin?**  
Он более лаконичный и мощный, чем традиционный switch. When может использоваться как выражение или как утверждение.

**What are primary and secondary constructors in Kotlin?**  
Primary constructor инициализируется в заголовке класса, идет после имени класса с использованием ключевого слова constructor. Параметры в основном конструкторе необязательны. Первичный конструктор не может содержать никакого кода, код инициализации может быть помещен в отдельный блок инициализатора с префиксом ключевого слова init. Secondary constructor - котлин может иметь один или несколько вторичных конструкторов. Вторичные конструкторы позволяют инициализировать переменные, а также предоставляют некоторую логику классу. Они начинаются с ключевого слова constructor.

**What are Higher Order Functions?**  
Функция высшего порядка - это функция, которая принимает функции как параметры или возвращает функцию.

**What is Varargs?**  
We can pass n number of parameters to a vararg variable of the defined data type or even of a generic type.

**init**  
Это обычная inline-функция, которая обрабатывается до вызова конструктора класса

# Annotations

**@JvmStatic**  
Сообщает компилятору, что метод является статическим и может использоваться в коде Java.

**@JvmOverloads**  
Чтобы использовать значения по умолчанию, переданные в качестве аргумента в коде Kotlin из кода Java.

**@JvmFiled**  
Для доступа к полям класса Kotlin из кода Java без использования каких-либо геттеров и сеттеров.

# Delegates
[Kotlin Delegates](https://kotlinlang.ru/docs/reference/delegated-properties.html)  
Делегат — это всего лишь класс, который передает значение свойству и обрабатывает его изменения. Благодаря этому мы можем перемещать или делегировать логику геттера и сеттера из самого свойства в отдельный класс и переиспользовать логику. Делегат — это класс с двумя методами: для получения и присвоения значения свойству. Чтобы у него было больше информации, он получает свойство, которое работает через инстанс класса `KProperty` и объект, у которого есть это свойство через `thisRef`. Существует несколько основных видов свойств, которые мы реализовываем каждый раз вручную в случае их надобности. Однако намного удобнее было бы реализовать их раз и навсегда и положить в какую-нибудь библиотеку. Примеры таких свойств:
* ленивые свойства (lazy properties): значение вычисляется один раз, при первом обращении
* свойства, на события об изменении которых можно подписаться (observable properties)
* свойства, хранимые в ассоциативном списке, а не в отдельных полях

**lazy**  
Используется, когда требуется объявить переменную, но отложить инициализацию.
* `LazyThreadSafetyMode.SYNCHRONIZED` - Используется по умолчанию. Значение вычисляется только в одном потоке выполнения, и все остальные потоки могут видеть одно и то же значение.
* `LazyThreadSafetyMode.PUBLICATION` - Используется, когда синхронизация не требуется, тогда несколько потоков смогут исполнять вычисление одновременно.
* `LazyThreadSafetyMode.NONE` - Используется, если инициализация всегда будет происходить в одном потоке исполнения. Не гарантирует никакой потокобезопасности и связанных с этим дополнительных затрат.

# Extensions
[Kotlin Extensions﻿](https://kotlinlang.ru/docs/reference/extensions.html)  

**What are extension functions in Kotlin?**  
Kotlin позволяет расширять класс путём добавления нового функционала, не наследуясь от этого класса. Kotlin поддерживает функции-расширения и свойства-расширения. Для того, чтобы объявить функцию-расширение, нужно указать в качестве префикса расширяемый тип. Расширения вычисляются статически. Расширения на самом деле не проводят никаких модификаций с классами, которые они расширяют. Объявляя расширение, вы создаёте новую функцию, а не новый член класса.

**Extensions under the hood?**  
Как статические функции в Java

# Null Safety
[Kotlin Null-Safety](https://kotlinlang.ru/docs/reference/null-safety.html)  
Система типов Kotlin различает ссылки на те, которые могут иметь значение null (nullable ссылки) и те, которые таковыми быть не могут (non-null ссылки). Безопасные вызовы ?. полезны в цепочках. Элвис-оператор ?: — если у нас есть nullable ссылка, мы можем либо провести проверку этой ссылки и использовать её, либо использовать non-null значение.

# Inline Functions
[Kotlin Inline Functions](https://kotlinlang.ru/docs/reference/inline-functions.html)  

**What are inline functions?**  
Встроенная функция инструктирует компилятор вставлять полное тело функции везде, где эта функция используется в коде. В Kotlin существует модификатор inline, которым можно пометить функцию. Основное его предназначение - повысить производительность. Чтобы понять за счёт чего она повышается, нужно вспомнить лямбда-выражения. Как правило, лямбда-выражения компилируются в анонимные классы. То есть каждый раз, когда используется лямбда-выражение, создаётся дополнительный класс. Отсюда вытекают дополнительные накладные расходы у функций, которые принимают лямбду в качестве аргумента. Если же функцию отметить модификатором inline, то компилятор не будет создавать анонимные классы и их объекты для каждого лямбда-выражения, а просто вставит код её реализации в место вызова. Или другими словами встроит её. Inline-функция инструктирует компилятор вставлять полное тело функции везде, где эта функция используется в коде.

**inline**  
Указывает компилятору встроить функцию и лямбда-выражение на стороне вызова.

**noinline**  
Модификатор inline влияет и на функцию, и на лямбду, переданную ей: они обе будут встроены в место вызова. Если вы хотите, чтобы некоторые лямбды, переданные inline-функции, не были встроены, то отметьте их модификатором noinline. Разница между ними в том, что встраиваемая лямбда может быть вызвана только внутри inline-функции, либо может быть передана в качестве встраиваемого аргумента. В то время как noinline-лямбды можно хранить внутри полей, передавать куда-либо итд.

**crossinline**  
Запрещает нелокальные возвраты в лямбде, передаваемом встроенной функции

**reified**  
Может использоваться только в inline функциях. Обозначает, что параметр типа будет доступен во время компиляции

# Infix Functions

**What are infix functions?**  
Инфиксная функция используется для вызова функции без использования скобок. Под капотом компилируются в обычные статические методы Java.

```kotlin
infix fun Int.add(b: Int): Int = this + b
val y: Int = 10 add 20
```

**infix**  
Позволяет вызывать функцию в инфиксной записи

# Collections
[Kotlin Collections](https://kotlinlang.ru/docs/reference/collections.html)  

**ArrayList**  

**LinkedList**  

**HashSet**  

**Поиск по коллекции?**  
```kotlin 
fun filterByQuery(query: String): List<String> {
    return namesList.filter { it.contains(query.toRegex()) }
}
```

# Sequences
[Kotlin Sequences](https://kotlinlang.org/docs/sequences.html)  
Стандартная библиотека Kotlin, помимо коллекций, содержит еще один тип контейнера - последовательности `Sequence<T>`. Последовательности предлагают те же функции, что и `Iterable`, но реализуют другой подход к многоэтапной обработке коллекции. Когда обработка `Iterable` включает в себя несколько шагов, они выполняются с нетерпением: каждый шаг обработки завершается и возвращает свой результат - промежуточную коллекцию. Следующий шаг выполняется для этой коллекции. В свою очередь, многоступенчатая обработка последовательностей по возможности выполняется лениво: фактические вычисления происходят только тогда, когда запрашивается результат всей цепочки обработки. Также различается порядок выполнения операций: `Sequence` выполняет все этапы обработки один за другим для каждого отдельного элемента. В свою очередь, `Iterable` завершает каждый шаг для всей коллекции, а затем переходит к следующему шагу. Таким образом, последовательности позволяют избежать построения результатов промежуточных шагов, тем самым улучшая производительность всей цепочки обработки коллекции. Однако ленивый характер последовательностей добавляет некоторые накладные расходы, которые могут быть значительными при обработке небольших коллекций или выполнении более простых вычислений. Следовательно, вы должны рассмотреть как `Sequence`, так и `Iterable`, и решить, какой из них лучше для вашего случая.

# Sealed Classes
[Kotlin Sealed Classes](https://kotlinlang.ru/docs/reference/sealed-classes.html)  
Изолированные или запечатанные классы используются для отражения ограниченных иерархий классов, когда значение может иметь тип только из ограниченного набора, и никакой другой. Enum-классы на стероидах: набор значений enum типа также ограничен, но каждая enum-константа существует только в единственном экземпляре, в то время как наследник изолированного класса может иметь множество экземпляров, которые могут нести в себе какое-то состояние.

**What are sealed classes in kotlin?**  
Запечатанные классы аналогичны Enum-классам: набор значений для Enum также ограничен, но каждая константа Enum существует только как единственный экземпляр, тогда как подкласс запечатанного класса может иметь несколько экземпляров, каждый со своим собственным состоянием. Sealed класс является абстрактным по умолчанию.

# Types
**Any**  
Аналог Object в Java, но с меньшим количеством методов: equals, hashCode, toString. Все классы в Kotlin являются наследниками Any.

**Unit**  
Аналог void в Java. В выражении возвращаемый тип можно не указывать, если функция ничего не возвращает. В стандартной библиотеке Kotlin Unit определён как объект, наследуемый от Any и содержащий единственный метод, переопределяющий toString().

**Notning**  
Класс, который является наследником любого класса в Kotlin, даже класса с модификатором final. Nothing нельзя создать — у него приватный конструктор. Так как невозможно передать или вернуть тип Nothing, он описывает результат «функции, которая никогда ничего не вернёт». Примером может быть функция, которая выбрасывает exception или в которой запущен бесконечный цикл: в любом из этих случаев она никогда не вернёт значения. В приложениях — независимо от того, какой тип данных возвращает функция, — она может никогда не вернуть данные, потому что произошла ошибка или вычисления затянулись на неопределённый срок. В этом случае имеет смысл использовать Nothing. Который никогда не возвращает управление назад. Используют для методов Error, которые пробрасывают ошибку. Никогда ничего не вернет. Это как прыгнуть с обрыва. Unit - прыгнуть с обрыва на веревке и вернуться назад без результата.
// пример: метод TODO или в дженериках

# Data Classes
[Kotlin Data Classes](https://kotlinlang.ru/docs/reference/data-classes.html)

**What are data classes in kotlin?**  
Это класс для хранения некоторых данных. При компиляции такого класса компилятор автоматически добавляет в класс функции с определенной реализацией, которая учитывает свойства класса, которые определены в первичном конструкторе:  
equals() сравнивает два объекта на равенство  
hashCode() возвращает хеш-код объекта  
toString() возвращает строковое представление объекта  
copy() копирует данные объекта в другой объект

В методы класса попадают переменные, переданные в конструктор. На вопрос почему так — Андрей Бреслав ответил, что брать еще и поля не переданные в конструкторе сложно и запарно.

От data класса нельзя наследовать потому, что при наследовании нагенеренный код не был бы корректным.

# Lambdas
[Kotlin Lambdas](https://kotlinlang.ru/docs/reference/lambdas.html)

# Coroutines
[Coroutines on Android](https://developer.android.com/kotlin/coroutines)  
[Flows on Android](https://developer.android.com/kotlin/flow)  
[Use Kotlin coroutines with Architecture components](https://developer.android.com/topic/libraries/architecture/coroutines)  
[Best practices for coroutines in Android](https://developer.android.com/kotlin/coroutines/coroutines-best-practices)  
[Scope Functions](https://kotlinlang.org/docs/reference/scope-functions.html)

**What is the Coroutine Dispatcher?**  
The coroutine context includes a coroutine dispatcher (see CoroutineDispatcher) that determines what thread or threads the corresponding coroutine uses for its execution. The coroutine dispatcher can confine coroutine execution to a specific thread, dispatch it to a thread pool, or let it run unconfined.

**What is Coroutinescope?**  
A CoroutineScope defines a lifecycle, a lifetime, for Coroutines that are built and launched from it.… Any launch- or async- Coroutine built from a CoroutineScope will, if it is still running, be canceled when its CoroutineScope lifecycle ends.

**Difference between launch v/s await?**  
The launch is basically fire and forget. Async is basically performing a task and return a result. … async{ }, which has an await() function returns the result of the coroutine.

**What is withContext?**  
withContext is nothing but another way of writing the async where one does not have to write await(). When withContext, is used, it runs the tasks in series instead of parallel.

**Dispatcher.Default**

**Dispatcher.Main**
Выполнит suspend функции и обычные функции на main потоке, отдавая предпочтение обычным функциям

**Dispatcher.Main.immediate**
Выполнит suspend функции и обычные функции на main потоке по порядку

**Dispatcher.IO**

Flow

**Какие бывают типы функций над потоками?**  
В зависимости от того, возвращают они конкретное значение или обработанный поток эти функции делятся на два вида: терминальные функции и промежуточные функции

**Терминальные функции потоков?**  
Терминальные функции потоков (Terminal operators) представляют suspend-функции, которые позволяют непосредственно получать объекты из потока или возвращают какое-то конечное значение: collect, toList, toSet first, firstOrNull, last, lastOrNull, single, singleOrNull, count, reduce, fold

**Промежуточные функции потоков?**  
Промежуточные функции (Intermediate operator) принимают поток и возвращают обработанный поток: combine, drop, filter, filterNot, filterNotNull, map, onEach, take, transform, zip

**flowOf**  
Cоздает поток из набора переданных в функцию значений
```kotlin
val numberFlow: Flow<Int> = flowOf(1, 2, 3, 5, 8)
numberFlow.collect { number -> println(number) }
```

**asFlow**  
Стандартные коллекции и последовательности в Kotlin имеют метод расширения asFlow(), который позволяет преобразовать коллекцию или последовательность в поток
```kotlin
val numberFlow: Flow<Int> = (1..5).asFlow()
numberFlow.collect { number -> println(number) }
 
val nameFlow: Flow<String> = listOf("Tom", "Sam", "Bob").asFlow()
nameFlow.collect({ name -> println(name) })
```

**collect**  
Получает из потока переданные значения

**collectLatest**  

**toList**  
Преобразует поток значений в коллекцию List

**toSet**  
Преобразует поток значений в коллекцию Set

**toCollection**  

**first**  
Получает первый объект из потока
```kotlin
val nameFlow: Flow<String> = listOf("Tom", "Bob", "Kate", "Sam", "Alice").asFlow()
nameFlow.first() // Tom
nameFlow.first { name -> name.length > 3 } // Kate
```

**firstOrNull**  
Получает первый объект из потока или null, если список пустой или условию не соответствует ни один из элементов потока
```kotlin
val nameFlow: Flow<String> = listOf<String>().asFlow()
nameFlow.firstOrNull()
nameFlow.firstOrNull { name -> name.length > 3 }
```

**last**  
Получает последний объект из потока
```kotlin
val nameFlow: Flow<String> = listOf("Tom", "Bob", "Kate", "Sam", "Alice").asFlow()
nameFlow.last() // Alice
```

**lastOrNull**  
Получает последний объект из потока или null
```kotlin
val nameFlow: Flow<String> = listOf<String>().asFlow()
nameFlow.lastOrNull()
```

**single**  
Возвращает единственный элемент потока, если поток содержит только один элемент. Если поток не содержит элементов генерируется исключение NoSuchElementException, а если в потоке больше одного элемента - исключение IllegalStateException
```kotlin
val nameFlow: Flow<String> = listOf("Tom").asFlow()
nameFlow.single() // Tom
```

**singleOrNull**  
Ожидает получение одного объекта из потока или null, если поток пуст или если в потоке больше одного элемента
```kotlin
val nameFlow: Flow<String> = listOf("Tom", "Bob").asFlow()
nameFlow.singleOrNull()
```

**count**  
Получить количество элементов в потоке
```kotlin
val nameFlow: Flow<String> = listOf("Tom", "Bob", "Kate", "Sam", "Alice").asFlow()
nameFlow.count() // 5
nameFlow.count { name -> name.length > 3 } // 2
```

**reduce**  
Получает результат определенной операции над элементами потока. Сводит все значения потока к одному значению. Первый параметр при первом запуске представляет первый объект потока, а при последующих запусках - результат функции над предыдущими объектами. А второй параметр функции - следующий объект
```kotlin
val numberFlow: Flow<Int> = listOf(1, 2, 3).asFlow()
numberFlow.reduce { accumulator, value -> accumulator + value } // 6

val nameFlow: Flow<String> = listOf("Tom", "Bob", "Kate", "Sam", "Alice").asFlow()
nameFlow.reduce { accumulator, value -> "$accumulator $value" } // Tom Bob Kate Sam Alice
```

**fold**  
Получает результат определенной операции над элементами потока, в отличие от функции reduce() принимает начальное значение. Сводит все элементы потока в один.
```kotlin
val nameFlow: Flow<String> = listOf("Tom", "Bob", "Kate", "Sam", "Alice").asFlow()
nameFlow.fold("Names:") { accumulator, value -> "$accumulator $value" } // Names: Tom Bob Kate Sam Alice
```

**combine**  
Объединяет два потока в один, после применения к их элементам функции преобразования

**combineTransform**  

**drop**  
Удаляет из потока определенное количество элементов. В качестве параметра принимает количество элементов с начала потока, которые надо убрать
```kotlin
val nameFlow: Flow<String> = listOf("Tom", "Bob", "Kate", "Sam", "Alice").asFlow()
nameFlow
    .drop(3)
    .collect { name -> println(name) } // Sam, Alice
```

**dropWhile**  

**filter**  
Выполняет фильтрацию объектов в потоке
```kotlin
data class Person(val name: String, val age: Int)

val peopleFlow: Flow<Person> = listOf(
    Person("Tom", 37),
    Person("Bill", 5),
    Person("Sam", 14),
    Person("Bob", 21),
).asFlow()
 
peopleFlow
    .filter { person -> person.age > 17 }
    .collect { person -> println("name: ${person.name}, age: ${person.age}") }
```

**filterNot**  
Фильтрует поток, оставляя те элементы, которые не соответствуют условию

**filterNotNull**  
Фильтрует поток, удаляя все элементы, которые равны null

**filterIsInstance**  

**map**  
Преобразует данные потока. В качестве параметра он принимает функцию преобразования. Функция преобразования принимает в качестве единственного параметра объект из потока и возвращает преобразованные данные
```kotlin
data class Person(val name: String, val age: Int)

val peopleFlow: Flow<Person> = listOf(
    Person("Tom", 37),
    Person("Sam", 41),
    Person("Bob", 21),
    Person("Bill", 5)
).asFlow()

peopleFlow
    .map{ person -> person.name }
    .collect { personName -> println(personName) }

peopleFlow
    .map { person -> object {
        val name: String = person.name
        val isAdult: Boolean = person.age > 17
    } }
    .collect { user -> println("name: ${user.name}, adult: ${user.isAdult}") }
```

**mapNotNull**  

**onEach**  
Применяет к элементам потока определенную функцию перед тем, как они будут переданы в возвращаемый поток

**take**  
Ограничивает количество элементов в потоке. В качестве параметра принимает количество элементов с начала потока, которые надо оставить
```kotlin
val nameFlow: Flow<String> = listOf("Tom", "Bob", "Kate", "Sam", "Alice").asFlow()
nameFlow
    .take(3)
    .collect { user -> println(user) } // Tom, Bob, Kate
```

**takeIf**  

**takeWhile**  
Выбирает из потока элементы, пока будет истино некоторое условие
```kotlin
data class Person(val name: String, val age: Int)

val peopleFlow: Flow<Person> = listOf(
    Person("Tom", 37),
    Person("Alice", 32),
    Person("Bill", 5),
    Person("Sam", 14),
    Person("Bob", 25),
).asFlow()
 
peopleFlow
    .takeWhile { person -> person.age > 17 }
    .collect { person -> println("name: ${person.name}, age: ${person.age}") } // Tom, Alice
```

**takeUnless**  

**transform**  
Выполняем преобразование объектов в потоке. В отличие от map позволяет использовать функцию emit(), чтобы передавать в поток произвольные объекты
```kotlin
data class Person(val name: String, val age: Int)

val peopleFlow: Flow<Person> = listOf(
    Person("Tom", 37),
    Person("Bill", 5),
    Person("Sam", 14),
    Person("Bob", 21),
).asFlow()

peopleFlow
    .transform { person ->
        if (person.age > 17) {
            emit(person.name)
        }
    }
    .collect { personName -> println(personName) } // Tom, Bob

val numberFlow: Flow<Int> = listOf(2, 3, 4).asFlow()
numberFlow
    .transform { number ->
        emit(number)
        emit(number * number)
    }
    .collect { number -> println(number) } // 2, 4, 3, 9, 4, 16
```

**transformLatest**  

**transformWhile**  

**zip**  
Позволяет объединить 2 потока данных. Оператор zip принимает два параметра. Первый параметр - поток данных, с которым надо выполнить объединение. Второй параметр - собственно функция объединения. Она принимает соответствующие элементы обоих потоков в качестве параметров и возвращает результат их объединения
```kotlin
data class Person(val name: String, val age: Int)

val nameFlow: Flow<String> = listOf("Tom", "Bob", "Sam").asFlow()
val ageFlow: Flow<Int> = listOf(37, 41, 25).asFlow()
nameFlow
    .zip(ageFlow) { name, age -> Person(name, age) }
    .collect { person -> println("Name: ${person.name}, Age: ${person.age}") }
```

**debounce**  
**sample**  
**flatMapMerge**  
**flatMapConcat**  
**flatMapLatest**  
**buffer**  

StateFlow

SharedFlow

MutableStateFlow

MutableSharedFlow

# Scope functions
[Kotlin Scope Functions](https://kotlinlang.ru/docs/reference/scope-functions.html)  

**What are scope functions in Kotlin?**  
Scoped functions are functions that execute a block of code within the context of an object. There are five scoped functions in kotlin: let, run, with, also and apply. Scope function различаются результатом, который они возвращают.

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

**open**  
Позволяет создавать подклассы класса или переопределять элемент

**operator**  
Обозначает функцию как перегрузку оператора или реализацию соглашения

**suspend**  
Обозначает функцию или лямбда как приостанавливаемую (используется как сопрограмма).  
A suspending function is simply a function that can be paused and resumed at a later time. They can execute a long running operation and wait for it to complete without blocking.

# Access Modifiers

**protected**  
Видимый внутри конкретного класса или файла, а также в подкласса того конкретного класса, в котором он объявлен

**private**  
Видимый внутри этого конкретного класса или файла, содержащего объявление

**internal**  
Виден на уровне модуля. Например, классы, которые мы используем только в одном конкретном модуле, помеченные как internal, не будут индексироваться в других модулях, мы не будет перегружать компилятор и автодополнение

**public**  
Видим везде. Общедоступный модификатор применяется по умолчанию

# Context Receivers

```kotlin
fun Float.dp(view: View) = this * view.resources.displayMetrics.dencity

context(View)
fun Float.dp() = this * resources.displayMetrics.dencity
```