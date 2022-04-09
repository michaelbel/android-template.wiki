[Coroutines on Android](https://developer.android.com/kotlin/coroutines)  
[Flows on Android](https://developer.android.com/kotlin/flow)  
[Use Kotlin coroutines with Architecture components](https://developer.android.com/topic/libraries/architecture/coroutines)  
[Best practices for coroutines in Android](https://developer.android.com/kotlin/coroutines/coroutines-best-practices)  
[Scope Functions](https://kotlinlang.org/docs/reference/scope-functions.html)

# Dispatchers

**Dispatcher.Default**

**Dispatcher.IO**

**Dispatcher.Main**
Выполнит suspend функции и обычные функции на main потоке, отдавая предпочтение обычным функциям

**Dispatcher.Main.immediate**
Выполнит suspend функции и обычные функции на main потоке по порядку

# Flow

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
```kotlin
val numberFlow: Flow<Int> = flowOf(1, 2, 3)
val list: MutableList<Int> = mutableListOf()
numberFlow.toList()
numberFlow.toList(list)
```

**toSet**  
Преобразует поток значений в коллекцию Set
```kotlin
val numberFlow: Flow<Int> = flowOf(1, 2, 3)
val set: LinkedHashSet<Int> = linkedSetOf()
numberFlow.toSet()
numberFlow.toSet(set)
```

**toCollection**  
Collects given flow into a collection
```kotlin
val numberFlow: Flow<Int> = flowOf(1, 2, 3)
val collection: MutableList<Int> = mutableListOf()
numberFlow.toCollection(collection)
```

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
```kotlin
```

**combineTransform**  
```kotlin
```

**drop**  
Удаляет из потока определенное количество элементов. В качестве параметра принимает количество элементов с начала потока, которые надо убрать
```kotlin
val nameFlow: Flow<String> = listOf("Tom", "Bob", "Kate", "Sam", "Alice").asFlow()
nameFlow
    .drop(3)
    .collect { name -> println(name) } // Sam, Alice
```

**dropWhile**  
Удаляет из потока элементы, пока они не начнут соответствовать некоторому условию
```kotlin
data class Person(val name: String, val age: Int)

val peopleFlow: Flow<Person> = listOf(
    Person("Tom", 37),
    Person("Alice", 32),
    Person("Bill", 5),
    Person("Sam", 14),
    Person("Bob", 25)
).asFlow()
 
peopleFlow
    .dropWhile { person -> person.age > 17 }
    .collect { person -> println("name: ${person.name}, age: ${person.age}") } // Bill, Sam, Bob
```

**filter**  
Фильтрует объекты в потоке
```kotlin
data class Person(val name: String, val age: Int)

val peopleFlow: Flow<Person> = listOf(
    Person("Tom", 37),
    Person("Bill", 5),
    Person("Sam", 14),
    Person("Bob", 21)
).asFlow()
 
peopleFlow
    .filter { person -> person.age > 17 }
    .collect { person -> println("name: ${person.name}, age: ${person.age}") } // Tom, Bob
```

**filterNot**  
Фильтрует поток, оставляя те элементы, которые не соответствуют условию
```kotlin
data class Person(val name: String, val age: Int)

val peopleFlow: Flow<Person> = listOf(
    Person("Tom", 37),
    Person("Bill", 5),
    Person("Sam", 14),
    Person("Bob", 21)
).asFlow()
 
peopleFlow
    .filterNot { person -> person.age > 17 }
    .collect { person -> println("name: ${person.name}, age: ${person.age}") } // Bill, Sam
```

**filterNotNull**  
Фильтрует поток, удаляя все элементы, которые равны null
```kotlin
data class Person(val name: String, val age: Int)

val peopleFlow: Flow<Person?> = listOf(
    Person("Tom", 37),
    null
    Person("Sam", 14),
    null
).asFlow()
 
peopleFlow
    .filterNotNull()
    .collect { person -> println("name: ${person.name}, age: ${person.age}") } // Tom, Sam
```

**filterIsInstance**  
```kotlin
val anyFlow: Flow<Any> = listOf(
    "Alice",
    1,
    "Bob",
    2
).asFlow()

anyFlow
    .filterIsInstance<Int>()
    .collect { any -> printLn(any) } // 1, 2
```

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
    Person("Bob", 25)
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
    Person("Bob", 21)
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

**What is the Coroutine Dispatcher?**  
The coroutine context includes a coroutine dispatcher (see CoroutineDispatcher) that determines what thread or threads the corresponding coroutine uses for its execution. The coroutine dispatcher can confine coroutine execution to a specific thread, dispatch it to a thread pool, or let it run unconfined

**What is Coroutinescope?**  
A CoroutineScope defines a lifecycle, a lifetime, for Coroutines that are built and launched from it.… Any launch- or async- Coroutine built from a CoroutineScope will, if it is still running, be canceled when its CoroutineScope lifecycle ends

**Difference between launch v/s await?**  
The launch is basically fire and forget. Async is basically performing a task and return a result. … async{ }, which has an await() function returns the result of the coroutine

**What is withContext?**  
withContext is nothing but another way of writing the async where one does not have to write await(). When withContext, is used, it runs the tasks in series instead of parallel

