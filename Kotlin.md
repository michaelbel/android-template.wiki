[Android’s Kotlin-first approach](https://d.android.com/kotlin/first)  
[Kotlin style guide](https://d.android.com/kotlin/style-guide)  
[RedMadRobot Kotlin Style Guide](https://github.com/RedMadRobot/kotlin-style-guide)

**Features**  
Null safety, интерполяция строк ($), выведение типов (val number = 10), extensions, lambdas, data classes, inline classes, delegates

**Null safety**  
Cистема типов Kotlin различает ссылки на nullable и not null. Для безопасных вызовов в используются операторы `?.` и `?:` (элвис). Для утверждающего вызова оператор `!!`

**What is the difference between val and var?**  
var — изменяемая переменная, val — постоянная переменная, которая может быть инициарована только 1 раз

**What is the difference between val and const val?**  
Оба представляют неизменяемые значения, доступные только для чтения и действующие как final в Java. Переменные val используются для объявления значений времени выполнения (run time), а const val для объявления значений времени компеляции (compile time). Const должен использоваться только с примитивными типами данных, а не для функций и конструкторов

**When to use lateinit and lazy keywords in kotlin?**  
lateinit используется с изменяемыми значениями, а lazy с неизменяемыми. lateinit инициализирует переменную только тогда, когда это требуется в первый раз. lazy — есть определенные классы, инициализация объектов которых занимает так много времени, что приводит к задержке всего процесса создания класса

**What is difference between companion object and object?**  
compation object инициализируется при загрузке класса, в который он включен. Object по умолчанию инициализируется лениво — при первом обращении

**Why kotlin classes are final by default?**  
Если бы классы были открыты по умолчанию и мы бы забыли пометить класс как final, могли бы возникнуть проблемы. Но когда мы забываем пометить класс как open и расширяем его — компилятор нас уведомляет и никаких проблем не возникает

**Difference between == operator and === operator?**  
Оператор == сравнивает значения переменных, а оператор === проверяет, равны ли ссылки на переменную.  
val number = Integer(1)  
val anotherNumber = Integer(1)  
number == anotherNumber // true (structural equality)  
number === anotherNumber // false (referential equality)

**How to check if lateinit property is initialized or not?**  
С помощью метода isInitialized(). Пример: kotlin this::variableName.isInitialized

**When to use lateinit and lazy keywords in kotlin?**  
Lateinit используется с изменяемыми переменными, а lazy — с неизменяемыми. Lazy инициализирует переменную только тогда, когда это впервые необходимо. Есть определенные классы, инициализация объектов которых очень сложна и занимает так много времени, что приводит к задержке всего процесса создания класса

**What is difference between companion object and object?**  
Companion object инициализируется при загрузке класса. Объект по умолчанию инициализируется лениво — при первом обращении

**Why kotlin classes are final by default?**  
Если бы классы были открыты по умолчанию и мы бы забыли пометить класс как final могли бы возникнуть проблемы. Если мы не пометим класс как open и попытаемся расширить его — компилятор нас уведомит об ошибке

**How to create a singleton in Kotlin?**  
Just use object

**What are advantages to when over switch in kotlin?**  
Он более лаконичный и мощный, чем традиционный switch. When может использоваться как выражение или как утверждение

**What are primary and secondary constructors in Kotlin?**  
Primary constructor инициализируется в заголовке класса, идет после имени класса с использованием ключевого слова constructor. Параметры в основном конструкторе необязательны. Первичный конструктор не может содержать никакого кода, код инициализации может быть помещен в отдельный блок инициализатора с префиксом ключевого слова init. Secondary constructor - котлин может иметь один или несколько вторичных конструкторов. Вторичные конструкторы позволяют инициализировать переменные, а также предоставляют некоторую логику классу. Они начинаются с ключевого слова constructor

**What are Higher Order Functions?**  
Функция высшего порядка - это функция, которая принимает функции как параметры или возвращает функцию

**varargs**  
We can pass n number of parameters to a vararg variable of the defined data type or even of a generic type

**init**  
Это обычная inline-функция, которая обрабатывается до вызова конструктора класса



# Types

**Byte**  
Хранит целое число от -128 до 127 и занимает 1 байт

**Short**  
Хранит целое число от -32 768 до 32 767 и занимает 2 байта

**Int**  
Хранит целое число от -2 147 483 648 (-231) до 2 147 483 647 (231 - 1) и занимает 4 байта

**Long**  
Хранит целое число от –9 223 372 036 854 775 808 (-263) до 9 223 372 036 854 775 807 (263-1) и занимает 8 байт

**UByte**  
Хранит целое число от 0 до 255 и занимает 1 байт

**UShort**  
Хранит целое число от 0 до 65 535 и занимает 2 байта

**UInt**  
Хранит целое число от 0 до 232 - 1 и занимает 4 байта

**ULong**  
Хранит целое число от 0 до 264-1 и занимает 8 байт

**Float**  
Хранит число с плавающей точкой от -3.4*1038 до 3.4*1038 и занимает 4 байта

**Double**  
Хранит число с плавающей точкой от ±5.0*10-324 до ±1.7*10308 и занимает 8 байт

**Boolean**  
Может хранить одно из двух значений: true (истина) или false (ложь)

**Char**  
Отдельный символ, который заключается в одинарные кавычки

**String**  
Строка представляет последовательность символов, заключенную в двойные кавычки, либо в тройные двойные кавычки

**Number**  
Суперкласс для всех классов платформы, представляющих числовые значения

**Float vs Double?**  
Точность Double в 2 раза выше, чем Float. Double занимает 64 бит и может содержать 15 чисел после запятой, Float - 32 бит и 7 чисел после запятой

**Целочисленные типы?**  
Объекты целочисленных типов хранят целые числа. Byte, Short, Int, Long. Начиная с Kotlin 1.5: UByte, UShort, UInt, ULong. Кроме чисел в десятичной системе мы можем определять числа в двоичной и шестнадцатеричной системах. Шестнадцатеричная запись числа начинается с 0x, затем идет набор символов от 0 до F, которые представляют число. Двоичная запись числа предваряется символами 0b, после которых идет последовательность из нулей и единиц

**Числа с плавающей точкой?**  
Позволяют хранить дробные числа. В качестве разделителя целой и дробной части применяется точка. Double поддерживает экспоненциальную запись

```kotlin
val a: Byte = -10
val b: Short = 45
val c: Int = -250
val d: Long = 30000L

val a: UByte = 10U
val b: UShort = 45U
val c: UInt = 250U
val d: ULong = 30000U

val a: Int = 0x0A1 // 161

val a: Int = 0b0101 // 5
val b: Int = 0b1011 // 11

val height: Double = 1.78
val pi: Float = 3.14F

val d: Double = 23e3 // 23 000
val g: Double = 23e-3 // 0.023

val a: Boolean = true
val b: Boolean = false

val a: Char = 'A'
val b: Char = 'B'
val c: Char = 'T'

val t: Char = '\t' // табуляция
val n: Char = '\n' // перевод строки
val r: Char = '\r' // возврат каретки
val a: Char = '\'' // одинарная кавычка
val b: Char = '\"' // двойная кавычка
val c: Char = '\\' // обратный слеш

val name: String = "Michael"
val name: String = """Michael"""
```

```kotlin
val range: IntRange = 1..5 // [1, 2, 3, 4, 5]
val range: CharRange = 'a'..'d'
val range: LongRange = 0L..1L
val range: ClosedRange<String> = "a".."d"

val range: IntProgression = 5 downTo 1 // 5 4 3 2 1
val range: IntProgression = 1..10 step 2 // 1 3 5 7 9
val range: IntProgression = 10 downTo 1 step 3 // 10 7 4 1
val range: IntProgression = 1 until 9 // 1 2 3 4 5 6 7 8
val range: IntProgression = 1 until 9 step 2 // 1 3 5 7

val isInRange: Boolean = 5 in 1..5
val isNotInRange: Boolean = 5 !in 1..5

val numbers: Array<Int> = arrayOf(1, 2, 3, 4, 5)
val numbers = Array(3) { 5 } // [5, 5, 5]

var i = 1;
val numbers = Array(3) { i++ * 2 } // [2, 4, 6]

val numbers: IntArray = intArrayOf(1, 2, 3, 4, 5)
val doubles: DoubleArray = doubleArrayOf(2.4, 4.5, 1.2)

val numbers: IntArray = IntArray(3) { 5 }
val doubles: DoubleArray = DoubleArray(3) { 1.5 }

val table: Array<Array<Int>> = Array(3) { Array(5) { 0 } } // двумерный массив
```

```kotlin
fun changeNumbers(vararg values: Int, koef: Int) {}

val numbers: IntArray = intArrayOf(1, 2, 3, 4)
changeNumbers(*numbers, koef = 2)
```

```kotlin
val a: Int = 65 % 10  // 5. Возвращает остаток от целочисленного деления двух чисел
```

**Any**  
Аналог Object в Java, но с меньшим количеством методов: equals, hashCode, toString. Все классы в Kotlin являются наследниками Any.

**Unit**  
Аналог void в Java. В выражении возвращаемый тип можно не указывать, если функция ничего не возвращает. В стандартной библиотеке Kotlin Unit определён как объект, наследуемый от Any и содержащий единственный метод, переопределяющий toString().

**Notning**  
Класс, который является наследником любого класса в Kotlin, даже класса с модификатором final. Nothing нельзя создать — у него приватный конструктор. Так как невозможно передать или вернуть тип Nothing, он описывает результат «функции, которая никогда ничего не вернёт». Примером может быть функция, которая выбрасывает exception или в которой запущен бесконечный цикл: в любом из этих случаев она никогда не вернёт значения. В приложениях — независимо от того, какой тип данных возвращает функция, — она может никогда не вернуть данные, потому что произошла ошибка или вычисления затянулись на неопределённый срок. В этом случае имеет смысл использовать Nothing. Который никогда не возвращает управление назад. Используют для методов Error, которые пробрасывают ошибку. Никогда ничего не вернет. Это как прыгнуть с обрыва. Unit - прыгнуть с обрыва на веревке и вернуться назад без результата.

```kotlin
TODO("do this") // Пример функции Nothing
```



# Lambdas

```kotlin
val printer: (String) -> Unit = { message: String -> 
    println(message) 
}

printer("Hello")

val empty: (value: String) -> Boolean
    get() = { it.isEmpty() }

empty("World)
```



# Delegates

Делегирование представляет паттерн объектно-ориентированного программирования, который позволяет одному объекту делегировать/перенаправить все запросы другому объекту. В определенной степени делегирование может выступать альтернативой наследованию
```kotlin
interface Messenger {
    fun send(message: String)
}

class InstantMessenger: Messenger {
    override fun send(message: String) {
        println(message)
    }
}

class SmartPhone(name: String, messenger: Messenger): Messenger by messenger

val telegram = InstantMessenger()
val pixel = SmartPhone("Pixel 5", telegram)
pixel.send("Hello World")
```



# Delegated Properties

Делегированные свойства позволяют делегировать получение или присвоение их значения во вне - другому классу. Это позволяет нам добавить некоторую дополнительную логику при операции со свойствами, например, логгирование, какую-то предобработку и т.д

```kotlin
class Person(personName: String) {
    var name: String by LoggerDelegate(personName)
}

class LoggerDelegate(private var personName: String) {

    operator fun getValue(thisRef: Person, property: KProperty<*>): String {
        return personName
    }

    operator fun setValue(thisRef: Person, property: KProperty<*>, value: String) {
        personName = value
    }
}

val tom = Person("Tom")
tom.name = "Bob"
println(tom.name)
```

**by**  
Делегирует реализацию интерфейса другому объекту. Делегирует реализацию средств доступа для свойства другому объекту

**lazy**  
Используется, когда требуется объявить переменную, но отложить инициализацию.
* `LazyThreadSafetyMode.SYNCHRONIZED` - Используется по умолчанию. Значение вычисляется только в одном потоке выполнения, и все остальные потоки могут видеть одно и то же значение
* `LazyThreadSafetyMode.PUBLICATION` - Используется, когда синхронизация не требуется, тогда несколько потоков смогут исполнять вычисление одновременно
* `LazyThreadSafetyMode.NONE` - Используется, если инициализация всегда будет происходить в одном потоке исполнения. Не гарантирует никакой потокобезопасности и связанных с этим дополнительных затрат
```kotlin
val name: String by lazy(::getName)
val name: String by lazy(LazyThreadSafetyMode.PUBLICATION) {
    getName()
}
```



# Extensions

Kotlin позволяет расширять класс путём добавления нового функционала, не наследуясь от этого класса. Kotlin поддерживает функции-расширения и свойства-расширения. Для того, чтобы объявить функцию-расширение, нужно указать в качестве префикса расширяемый тип. Расширения вычисляются статически. Расширения на самом деле не проводят никаких модификаций с классами, которые они расширяют. Объявляя расширение, вы создаёте новую функцию, а не новый член класса.

**Extensions under the hood?**  
Как статические функции в Java



# Inline Functions

Встроенная функция инструктирует компилятор вставлять полное тело функции везде, где эта функция используется в коде. В Kotlin существует модификатор inline, которым можно пометить функцию. Основное его предназначение - повысить производительность. Чтобы понять за счёт чего она повышается, нужно вспомнить лямбда-выражения. Как правило, лямбда-выражения компилируются в анонимные классы. То есть каждый раз, когда используется лямбда-выражение, создаётся дополнительный класс. Отсюда вытекают дополнительные накладные расходы у функций, которые принимают лямбду в качестве аргумента. Если же функцию отметить модификатором inline, то компилятор не будет создавать анонимные классы и их объекты для каждого лямбда-выражения, а просто вставит код её реализации в место вызова. Или другими словами встроит её. Inline-функция инструктирует компилятор вставлять полное тело функции везде, где эта функция используется в коде.

**inline**  
Указывает компилятору встроить функцию и лямбда-выражение на стороне вызова.

**noinline**  
Модификатор inline влияет и на функцию, и на лямбду, переданную ей: они обе будут встроены в место вызова. Если вы хотите, чтобы некоторые лямбды, переданные inline-функции, не были встроены, то отметьте их модификатором noinline. Разница между ними в том, что встраиваемая лямбда может быть вызвана только внутри inline-функции, либо может быть передана в качестве встраиваемого аргумента. В то время как noinline-лямбды можно хранить внутри полей, передавать куда-либо итд.

**crossinline**  
Запрещает нелокальные возвраты в лямбде, передаваемом встроенной функции

**reified**  
Может использоваться только в inline функциях. Обозначает, что параметр типа будет доступен во время компиляции

```kotlin
inline val Int.toHexColor: String
    get() = String.format("#%06X", 0xFFFFFF and this)

fun <T> lazyUnsafe(initializer: () -> T): Lazy<() -> T> {
    return lazy(LazyThreadSafetyMode.NONE) { initializer }
}
```



# Infix Functions

Инфиксная функция используется для вызова функции без использования скобок. Под капотом компилируются в обычные статические методы Java

**infix**  
Позволяет вызывать функцию в инфиксной записи

```kotlin
infix fun Int.add(b: Int): Int = this + b
val y: Int = 10 add 20
```



# Collections

Коллекции - контейнеры для хранения данных. Kotlin не имеет собственной библиотеки коллекций и полностью полагается на классы коллекций, которые предоставляет Java. В то же время эти коллекции в Kotlin расширяются дополнительными возможностями. В Kotlin коллекции разделяются на изменяемые (mutable) и неизменяемые (immutable) коллекции. Mutable-коллекция может изменяться, в нее можно добавлять, в ней можно изменять, удалять элементы. Immutable-коллекция также поддерживает добавление, замену и удаление данных, однако в процессе подобных операций коллекция будет заново пересоздаваться

**Iterable**  
Находится на вершине коллекций. Все изменяемый коллекции реализуют интерфейс MutableIterable - он представляет функцию итератора для перебора коллекции

**Collection**  
Для изменения данных определен интерфейс MutableCollection, который расширяет интерфейс Collection и предоставляет методы для удаления и добавления элементов
* add(element): добавляет элемент
* remove(element): удаляет элемент
* addAll(elements): добавляет набор элементов
* removeAll(elements): удаляет набор элементов
* clear(): удаляет все элементы из коллекции

**List**  
Представляет обычный список. MutableList - представляет изменяемый список
```kotlin
val people: List<String> = listOf("Tom", "Sam", "Bob", "Mike")
val people: MutableList<String> = mutableListOf("Tom", "Sam", "Bob", "Mike")
val people: ArrayList<String> = arrayListOf("Tom", "Sam", "Bob", "Mike") // java collections
```

**Set**  
Представляет неупорядоченную коллекцию элементов, не допускающую дублирования элементов. MutableSet - предствляет изменяемую неупорядоченную коллекцию уникальных элементов. Интерфейс MutableSet реализуется следующими типами изменяемых наборов: LinkedHashSet: объединяет возможности хеш-таблицы и связанного списка, HashSet: представляет хеш-таблицу
```kotlin
val people: Set<String> = setOf("Tom", "Sam", "Bob", "Mike")
val people: MutableSet<String> = mutableSetOf("Tom", "Sam", "Bob", "Mike")
val people: HashSet<String> = hashSetOf("Tom", "Sam", "Bob", "Mike") // java collections
val people: LinkedHashSet<String> = linkedSetOf("Tom", "Sam", "Bob", "Mike") // java collections
```

**Map**  
Не расширяет Collection и представляет набор пар ключ-значение, где каждому ключу сопоставляет некоторое значение. Все ключи в коллекции являются уникальными. Изменяемые коллекции представлены интерфейсом MutableMap. Интерфейс MutableMap реализуется рядом коллекций: 
HashMap: простейшая реализация интерфейса MutableMap, не гарантирует порядок элементов в коллекции, LinkedHashMap: представляет комбинацию HashMap и связанного списка
```kotlin
val people: Map<Int, String> = mapOf(1 to "Tom", 2 to "Sam", 3 to "Bob")
val people: MutableMap<Int, String> = mutableMapOf(1 to "Tom", 2 to "Sam", 3 to "Bob")
val people: LinkedHashMap<Int, String> = linkedMapOf(1 to "Tom", 2 to "Sam", 3 to "Bob") // java collections
val people: HashMap<Int, String> = hashMapOf(1 to "Tom", 2 to "Sam", 3 to "Bob") // java collections
val people: ArrayMap<Int, String> = arrayMapOf(1 to "Tom", 2 to "Sam", 3 to "Bob") // android collections
```

**ArrayList**  

**LinkedList**  

**HashMap**  



# Sequences

Стандартная библиотека Kotlin, помимо коллекций, содержит еще один тип контейнера - последовательности `Sequence<T>`. Последовательности предлагают те же функции, что и `Iterable`, но реализуют другой подход к многоэтапной обработке коллекции. Когда обработка `Iterable` включает в себя несколько шагов, они выполняются с нетерпением: каждый шаг обработки завершается и возвращает свой результат - промежуточную коллекцию. Следующий шаг выполняется для этой коллекции. В свою очередь, многоступенчатая обработка последовательностей по возможности выполняется лениво: фактические вычисления происходят только тогда, когда запрашивается результат всей цепочки обработки. Также различается порядок выполнения операций: `Sequence` выполняет все этапы обработки один за другим для каждого отдельного элемента. В свою очередь, `Iterable` завершает каждый шаг для всей коллекции, а затем переходит к следующему шагу. Таким образом, последовательности позволяют избежать построения результатов промежуточных шагов, тем самым улучшая производительность всей цепочки обработки коллекции. Однако ленивый характер последовательностей добавляет некоторые накладные расходы, которые могут быть значительными при обработке небольших коллекций или выполнении более простых вычислений. Следовательно, вы должны рассмотреть как `Sequence`, так и `Iterable`, и решить, какой из них лучше для вашего случая.



# Sealed Classes

Изолированные классы и интерфейсы позволяют выразить ограниченные иерархии классов, которые обеспечивают больший контроль над наследованием. Во время компиляции известны все прямые наследники изолированного класса. Никакие другие наследники не могут появиться после компиляции модуля с изолированным классом. Например, сторонние клиенты не могут расширить ваш изолированный класс в своем коде. Таким образом, каждый экземпляр изолированного класса имеет тип из ограниченного набора, который известен при компиляции этого класса. То же самое справедливо для изолированных интерфейсов и их реализаций: новые реализации не могут появиться после компиляции модуля с изолированным интерфейсом. Изолированные классы похожи на enum-классы: набор значений enum типа также ограничен, но каждая enum-константа существует только в единственном экземпляре, в то время как наследник изолированного класса может иметь несколько экземпляров, которые могут нести в себе какое-то состояние. Сам по себе изолированный класс является абстрактным, он не может быть создан напрямую и может иметь абстрактные компоненты

```kotlin
sealed interface Error

sealed class IOError(): Error

class FileReadError(val file: File): IOError()
class DatabaseError(val source: DataSource): IOError()

object RuntimeError: Error
```



# Data Classes

Это класс для хранения некоторых данных. При компиляции такого класса компилятор автоматически добавляет в класс функции с определенной реализацией, которая учитывает свойства класса, которые определены в первичном конструкторе:  
`equals()` сравнивает два объекта на равенство  
`hashCode()` возвращает хеш-код объекта  
`toString()` возвращает строковое представление объекта  
`copy()` копирует данные объекта в другой объект

В методы класса попадают переменные, переданные в конструктор. На вопрос почему так — Андрей Бреслав ответил, что брать еще и поля не переданные в конструкторе сложно и запарно. От data класса нельзя наследовать потому, что при наследовании нагенеренный код не был бы корректным
```kotlin
data class Person(val name: String, val age: Int)
val alice: Person = Person("Alice", 24)
val (name, age) = alice // Декомпозиция на переменные
```



# Enums

Перечисления представляют тип данных, который позволяет определить набор логически связанных констант
```kotlin
enum class Day {
    MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY
}

enum class Day(val value: Int) {
    MONDAY(1), TUESDAY(2), WEDNESDAY(3), THURSDAY(4), FRIDAY(5), SATURDAY(6), SUNDAY(7)

    fun getDuration(day: Day): Int {
        return value - day.value;
    }
}

val day: Day = Day.FRIDAY
println(day.name)    // FRIDAY. Возвращает название константы в виде строки
println(day.ordinal) // 4. Возвращает порядковый номер константы
```



# Scope functions

Функции контекста. Функции области видимости. Позволяют выполнить для некоторого объекта некоторый код в виде лямбда-выражение. При вызове подобной функции, создается временная область видимости. В этой области видимости можно обращаться к объекту без использования его имени. Scoped functions are functions that execute a block of code within the context of an object. There are five scoped functions in kotlin: let, run, with, also and apply. Scope function различаются результатом, который они возвращают

**let**  
Лямбда-выражение в функции let в качестве параметра it получает объект, для которого вызывается функция. Возвращаемый результат функции let представляет результат данного лямбда-выражения
```kotlin
email?.let { 
    println("Email: $it") 
}
email?.let(::println)
```

**run**  
Лямбда-выражение в функции run в качестве параметра this получает объект, для которого вызывается функция. Возвращаемый результат функции run представляет результат данного лямбда-выражения
```kotlin
val tom = Person("Tom", null)
val validationResult = tom.email?.run {"valid"} ?: "undefined"
```

**with**  
Позволяет выполнить несколько операций над одним объектом, не повторяя его имени. Функция принимает два аргумента - объект и лямбда-выражение. Первый аргумент преобразуется в получатель лямбда-выражения. К получателю можно обращаться через this
```kotlin
with(email) {
    substring(1)
    this.take(1)
}
```

**apply**  
Лямбда-выражение в функции apply в качестве параметра this получает объект, для которого вызывается функция. Возвращаемым результатом функции фактически является передаваемый в функцию объект для которого выполняется функция
```kotlin
val person = Person("Tom")
person.apply { 
    tom.name = "Sam"
}
```

**also**  
Лямбда-выражение в функции also в качестве параметра it получает объект, для которого вызывается функция. Возвращаемым результатом функции фактически является передаваемый в функцию объект для которого выполняется функция. Эта функция аналогична функции apply за тем исключением, что внутри also объект, над которым выполняется блок кода, доступен через параметр it
```kotlin
val person = Person("Tom")
person.also { 
    it.name = "Sam"
}
```



# Special Identifiers

**it**  
Используется внутри лямбды, чтобы косвенно ссылаться на ее параметр

**field**  
Автоматически генерируемое поле, которое непосредственно хранит значение свойства
```kotlin
var age: Int = 18
    set(value) {
        if (value < 100) {
            field = value
        }
    }
```



# Keywords and operators

**continue**  
Переходит к следующему шагу ближайшего вложенного цикла. Иногда при использовании цикла возникает необходимость при некоторых условиях не дожидаться выполнения всех инструкций в цикле, перейти к новой итерации. В данном случае когда n будет равно 5, сработает оператор continue. И последующая инструкция, которая выводит на консоль квадрат числа, не будет выполняться. Цикл перейдет к обработке следующего элемента в массиве
```kotlin
for (n in 1..8) {
    if (n == 5) continue
    println(n * n)
}
```

**break**  
Завершает выполнение цикла. При некоторых условиях нам вовсе надо выйти из цикла, прекратить его выполнение. В данном случае когда n окажется равен 5, то с помощью оператора break будет выполнен выход из цикла. Цикл полностью завершится
```kotlin
for (n in 1..8) {
    if (n == 5) break
    println(n * n)
}
```

**expect**  
Используется в Kotlin Multiplatform. Уведомляет компилятор о том, что код требует некоторой реализации для конкретной платформы
```kotlin
expect fun randomUUID(): String
```

**actual**  
Используется в Kotlin Multiplatform. Сообщает компилятору, что мы предоставили реализацию для конкретной платформы
```swift
import platform.Foundation.NSUUID

actual fun randomUUID(): String = NSUUID().UUIDString() // iOS
```

```kotlin
import java.util.UUID

actual fun randomUUID(): String = UUID.randomUUID().toString() // Android
```



# Modifiers

**open**  
Применяется, чтобы функции и свойства базового класса можно было переопределять

**abstract**  
Нельзя создать объект абстрактного класса, такой класс можно только унаследовать. Могут иметь абстрактные методы и свойства, которые не содержат реализацию и не хранят значения. Если класс наследуется от абстрактного класса, то он должен либо реализовать все его абстрактные методы и свойства, либо также быть абстрактным

**interface**  
Интерфейсы представляют контракт, который должен реализовать класс. Интерфейсы могут содержать объявления свойств и функций, а также их реализацию по умолчанию. Мы не можем напрямую создать объект интерфейса, так как интерфейс не поддерживает конструкторы и просто представляет шаблон, которому класс должен соответствовать. При применении интерфейса класс должен реализовать все его абстрактные методы и свойства, а также может предоставить свою реализацию для тех свойств и методов, которые уже имеют реализацию по умолчанию
```kotlin
open class Video {
    open fun play() {}
}

interface AudioPlayable {
    fun play() {}
}

class MediaPlayer: Video(), AudioPlayable {
    override fun play() {
        super<Video>.play()
        super<AudioPlayable>.play()
    }
}
```

**inner**  
Вложенный класс по умолчанию не имеет доступа к свойствам и функциям внешнего класса. Чтобы вложенный класс мог иметь доступ к свойствам и функциям внешнего класса, необходимо определить вложенный класс с ключевым словом inner
```kotlin
class A {
    private val n: Int = 1
        
    inner class B {
        private val n: Int = 1
            
        fun action() {
            println(n)        // n из класса B
            println(this.n)   // n из класса B
            println(this@B.n) // n из класса B
            println(this@A.n) // n из класса A
        }
    }
}
```

**private**  
Видны только в том файле, в котором определены

**protected**  
Видны в классах, в которых определены и в классах-наследниках

**internal**  
Виден на уровне модуля. Не будут индексироваться в других модулях, не будут перегружать компилятор и автодополнение

**public**  
Видны везде. Общедоступный модификатор по умолчанию



# Generics

Generics или обобщения представляют технику, посредством которой методы и классы могут использовать объекты, типы которых на момент определения классов и функций неизвестны. Обобщения позволяют определять шаблоны, в которые можно подставлять различные типы. Ограничения обобщений (generic constraints) ограничивают набор типов, которые могут передаваться вместо параметра в обобщениях. По умолчанию ко всем параметрам типа также применяется ограничение в виде типа Any?. То есть определение параметра типа <T> фактически аналогично определению <T: Any?>

**in**  

**out**  

**where**  
Используется для указания нескольких ограничений типов

```kotlin
class Person<T>(val id: T, val name: String)

fun <T> display(obj: T) {
    println(obj)
}

val tom: Person<Int> = Person(367, "Tom")
val bob: Person<String> = Person("A65", "Bob")

display("Hello Kotlin")
display(1234)
display(true)

fun <T: Comparable<T>> getBiggest(a: T, b: T): T {
    return if (a > b) a else b
}

fun <T> getBiggest(a: T, b: T): T where T: Comparable<T>, T: Number {
    return if (a > b) a else b
}

class Messenger<T> where T: Serializable, T: Parcelable {
    fun convert(obj: T) {}
}
```



# Exceptions

Исключение представляет событие, которое возникает при выполнении программы и нарушает ее нормальной ход. Конструкция try может возвращать значение
```kotlin
try {
    // код, генерирующий исключение
} catch (e: Exception) {
    // обработка исключения
} finally {
    // постобработка
}
```

**throw**  
Генерирует исключение
```kotlin
throw Exception("Invalid value")
```



# Smart casts

**is**  
Проверяет выражение на пренадлежность к определенному типу данных
```kotlin
hello is String
hello !is Int
```

**as**  
Приводит значения одного типа к другому
```kotlin
hello as String
hello as? String
```



# Operator overloading

**operator**  
Позволяет определить для типов ряд встроенных операторов
```kotlin
class Counter(var value: Int) {
    operator fun plus(counter: Counter): Counter {
        return Counter(this.value + counter.value)
    }

    operator fun minus(counter: Counter): Counter {
        return Counter(this.value - counter.value)
    }

    operator fun compareTo(counter: Counter): Int {
        return this.value - counter.value
    }
}

operator fun Counter.plus(value: Int): Counter {
    return Counter(this.value + value)
}

operator fun Int.plus(counter: Counter): Counter {
    return Counter(this + counter.value)
}

val counter1 = Counter(5)
val counter2 = Counter(7)

val plus: Counter = counter1 + counter2
val plus: Counter = 4 + counter1
val plus: Counter = counter1 + 4
val minus: Counter = counter1 - counter2
val compareTo: Boolean = counter1 > counter2
```



# Context Receivers

```kotlin
fun Float.dp(view: View) = this * view.resources.displayMetrics.dencity

context(View)
fun Float.dp() = this * resources.displayMetrics.dencity
```



# Parcelable



# Type-safe builders (DSL)

Типобезопасные статически-типизированные билдеры 
```kotlin
data class User(
    var location: Location? = null
)

data class Location(
    var long: String = ""
) {
    fun long(lambda: () -> String) {
        this.long = lambda()
    }
}

fun user(lambda: User.() -> Unit): User {
    val user = User()
    user.apply(lambda)
    return user
}

fun location(lambda: Location.() -> Unit): Location {
    val location = Location()
    location.apply(lambda)
    return location
}

val user = user {
    location = location {
        long { "30.0" }
    }
}
```



# Type Aliases

**typealias**  
Псевдонимы типов предоставляют альтернативные имена для существующих типов. Если имя типа слишком длинное, вы можете ввести другое более короткое имя и использовать вместо него новое
```kotlin
typealias OnClick = (view: View) -> Unit

class A {
    inner class Inner
}

typealias AInner = A.Inner

typealias Predicate<T> = (T) -> Boolean

fun foo(p: Predicate<Int>) = p(42)

fun main() {
    val f: (Int) -> Boolean = { it > 0 }
    println(foo(f)) // prints "true"

    val p: Predicate<Int> = { it > 0 }
    println(listOf(1, -2).filter(p)) // prints "[1]"
}
```



# Annotations

**@JvmStatic**  
Сообщает компилятору, что метод является статическим и может использоваться в коде Java

**@JvmOverloads**  
Чтобы использовать значения по умолчанию, переданные в качестве аргумента в коде Kotlin из кода Java

**@JvmField**  
Для доступа к полям класса Kotlin из кода Java без использования каких-либо геттеров и сеттеров