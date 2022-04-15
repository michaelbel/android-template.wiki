[Kotlin coroutines on Android](https://developer.android.com/kotlin/coroutines)  
[Flows on Android](https://developer.android.com/kotlin/flow)  
[Use Kotlin coroutines with Architecture components](https://developer.android.com/topic/libraries/architecture/coroutines)  
[Best practices for coroutines in Android](https://developer.android.com/kotlin/coroutines/coroutines-best-practices)  
[Scope Functions](https://kotlinlang.org/docs/reference/scope-functions.html)  
[Improve app performance with Kotlin coroutines](https://d.android.com/kotlin/coroutines/coroutines-adv)

[Coroutines Features](https://d.android.com/kotlin/coroutines#features)

**CoroutineScope**  
Отслеживает любую корутину, которую он создает, используя launch или async

**CoroutineContext**  
Определяет поведение корутины

**Job**  
Это описание корутины. Каждая корутина, которую вы создаете с помощью launch или async, возвращает экземпляр Job, который однозначно идентифицирует корутину и управляет ее жизненным циклом.

**suspend**  
Обозначает функцию или лямбда как приостанавливаемую (используется как сопрограмма).  
A suspending function is simply a function that can be paused and resumed at a later time. They can execute a long running operation and wait for it to complete without blocking

**launch**  
Запускает новую сопрограмму и не возвращает результат вызывающей стороне. Любую работу, которая считается «выстрелил и забыл», можно запустить с помощью запуска

**async**  
запускает новую сопрограмму и позволяет вам вернуть результат с помощью функции приостановки await

**withContext**  
Переносит выполнение текущей корутины на новый контекст, в большинстве случаев на новый диспетчер

**runCatching**  
Вызывает указанный функциональный блок и возвращает его инкапсулированный результат, если вызов был успешным, перехватывая любое исключение Throwable, которое было сгенерировано при выполнении функции блока, и инкапсулируя его как сбой

**runBlocking**  
Запускает новую корутину и блокирует текущий поток до его завершения. Эта функция не должна использоваться из корутины. Он предназначен для соединения обычного блокирующего кода с библиотеками, написанными в стиле приостановки, для использования в основных функциях и в тестах

# Dispatchers
[Coroutine context and dispatchers](https://kotlinlang.org/docs/coroutine-context-and-dispatchers.html)

**Dispatcher.Default**  
Диспетчер по умолчанию используется, когда в области действия явно не указан другой диспетчер. Он представлен использует общий фоновый пул потоков. Этот диспетчер оптимизирован для выполнения задач с интенсивным использованием ЦП вне основного потока. Примеры использования включают сортировку списка и синтаксический анализ JSON

**Dispatcher.IO**  
Этот оператор оптимизирован для выполнения дискового или сетевого ввода-вывода вне основного потока. Примеры включают использование Room, чтение файлов или запись в них, а также выполнение любых сетевых операций

**Dispatcher.Main**  
Выполнит suspend функции и обычные функции на main потоке (основном потоке Android), отдавая предпочтение обычным функциям. Это следует использовать только для взаимодействия с пользовательским интерфейсом и выполнения быстрой работы. Пример: обновление объектов LiveData

**Dispatcher.Main.immediate**  
Выполнит suspend функции и обычные функции на main потоке по порядку

# Flow

**[Flow](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-flow/index.html)**  
Асинхронный поток данных, который последовательно выдает значения и завершается нормально или с исключением

**[SharedFlow](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-shared-flow/index.html)**  
Горячий поток. Генерирует события, даже если вы не вызываете collect() на нем. Может иметь несколько подписчиков

**[MutableSharedFlow](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-mutable-shared-flow/index.html)**  

**[StateFlow](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-state-flow/index.html)**  
Это специализация SharedFlow. Доставляет последнее событие только новым подписчикам

**[MutableStateFlow](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-mutable-state-flow/index.html)**  

**flowOf**  
Cоздает поток из набора переданных в функцию значений
```kotlin
val numberFlow: Flow<Int> = flowOf(1, 2, 3, 5, 8)
```

**asFlow**  
Стандартные коллекции и последовательности в Kotlin имеют метод расширения asFlow(), который позволяет преобразовать коллекцию или последовательность в поток
```kotlin
val numberFlow: Flow<Int> = (1..5).asFlow()
val nameFlow: Flow<String> = listOf("Tom", "Sam", "Bob").asFlow()
```

**flowOn**  
Изменить CoroutineContext потока. flowOn изменяет CoroutineContext восходящего потока, то есть производитель и любые промежуточные операторы, применяемые до (или выше) flowOn. Если имеется несколько операторов flowOn, каждый из них изменяет восходящий поток относительно своего текущего местоположения.
```kotlin
flowOf("A", "B", "C")
    .catch { Timber.e(it) }
    .flowOn(Dispatchers.IO)
    .collect {}
```

**collect**  
Получить все значения в потоке по мере их создания
```kotlin
flowOf("A", "B", "C")
    .collect {} // A, B, C
```

**collectLatest**  
Оператор терминального потока, который собирает данный поток с заданным действием. Принципиальное отличие от collect заключается в том, что когда исходный поток выдает новое значение, блок действий для предыдущего значения отменяется
```kotlin
flow {
    emit(1)
    delay(50)
    emit(2)
}.collectLatest { value ->
    println("collect $value")
    delay(100)
    println("$value collected")
} // collect 1, collect 2, 2 collected
```

**catch**  
Оператор обработки исключений
```kotlin
newsRepository.favoriteLatestNews
    .catch { exception -> notifyError(exception) }
    .collect { favoriteNews ->
        // Update View with the latest favorite news
    }
```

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
nameFlow.lastOrNull() // null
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
nameFlow.singleOrNull() // null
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
Объединяет два потока в один, после применения к их элементам функции преобразования. Последние элементы потоков всегда объединяются. 
```kotlin
flowOf("A", "B")
    .combine(flowOf("1", "2", "3")) { a, b ->
        a + b
    } // A1, B1, B2, B3
```

**combineTransform**  
Возвращает поток, значения которого генерируются функцией преобразования, обрабатывающей последние переданные значения каждым потоком
```kotlin
combineTransform(
    flowOf("A", "B", "C"), 
    flowOf("1", "2", "3")
) { letter, number ->
    val result = "$letter$number"
    emit(result)
} // A1, B1, B2, C2, C3
```

**drop**  
Удаляет из потока определенное количество элементов. В качестве параметра принимает количество элементов с начала потока, которые надо убрать
```kotlin
val nameFlow: Flow<String> = listOf("Tom", "Bob", "Kate", "Sam", "Alice").asFlow()
nameFlow.drop(3) // Sam, Alice
```

**dropWhile**  
Удаляет из потока элементы, пока они не начнут соответствовать некоторому условию
```kotlin
val peopleFlow: Flow<Person> = listOf(
    Person("Tom", 37),
    Person("Alice", 32),
    Person("Bill", 5),
    Person("Sam", 14),
    Person("Bob", 25)
).asFlow()
 
peopleFlow.dropWhile { person -> person.age > 17 } // Bill, Sam, Bob
```

**filter**  
Фильтрует объекты в потоке
```kotlin
val peopleFlow: Flow<Person> = listOf(
    Person("Tom", 37),
    Person("Bill", 5),
    Person("Sam", 14),
    Person("Bob", 21)
).asFlow()
 
peopleFlow.filter { person -> person.age > 17 } // Tom, Bob
```

**filterNot**  
Фильтрует поток, оставляя те элементы, которые не соответствуют условию
```kotlin
val peopleFlow: Flow<Person> = listOf(
    Person("Tom", 37),
    Person("Bill", 5),
    Person("Sam", 14),
    Person("Bob", 21)
).asFlow()
 
peopleFlow.filterNot { person -> person.age > 17 } // Bill, Sam
```

**filterNotNull**  
Фильтрует поток, удаляя все элементы, которые равны null
```kotlin
val peopleFlow: Flow<Person?> = listOf(
    Person("Tom", 37),
    null
    Person("Sam", 14),
    null
).asFlow()
 
peopleFlow.filterNotNull() // Tom, Sam
```

**filterIsInstance**  
```kotlin
val anyFlow: Flow<Any> = listOf(
    "Alice",
    1,
    "Bob",
    2
).asFlow()

anyFlow.filterIsInstance<Int>() // 1, 2
```

**map**  
Преобразует данные потока. В качестве параметра он принимает функцию преобразования. Функция преобразования принимает в качестве единственного параметра объект из потока и возвращает преобразованные данные
```kotlin
val peopleFlow: Flow<Person> = listOf(
    Person("Tom", 37),
    Person("Sam", 41),
    Person("Bob", 21),
    Person("Bill", 5)
).asFlow()

peopleFlow.map { person -> person.name } // Tom, Sam, Bob, Bill

peopleFlow
    .map { person -> object {
        val name: String = person.name
        val isAdult: Boolean = person.age > 17
    } }
```

**mapNotNull**  
Возвращает поток, содержащий только ненулевые результаты применения заданной функции преобразования к каждому значению исходного потока
```kotlin
val peopleFlow: Flow<Person?> = listOf(
    Person("Tom", 37),
    null,
    Person("Sam", 41),
    null,
    Person("Bob", 21),
    null,
    Person("Bill", 5)
).asFlow()

peopleFlow.mapNotNull { person -> person?.name } // Tom, Sam, Bob, Bill
```

**onEach**  
Применяет к элементам потока определенную функцию перед тем, как они будут переданы в возвращаемый поток
```kotlin
val numberFlow: Flow<Int> = flowOf(1, 2, 3)
numberFlow.onEach { delay(1000L) }
```

**take**  
Ограничивает количество элементов в потоке. В качестве параметра принимает количество элементов с начала потока, которые надо оставить
```kotlin
val nameFlow: Flow<String> = listOf("Tom", "Bob", "Kate", "Sam", "Alice").asFlow()
nameFlow.take(3) // Tom, Bob, Kate
```

**takeWhile**  
Выбирает из потока элементы, пока будет истино некоторое условие
```kotlin
val peopleFlow: Flow<Person> = listOf(
    Person("Tom", 37),
    Person("Alice", 32),
    Person("Bill", 5),
    Person("Sam", 14),
    Person("Bob", 25)
).asFlow()
 
peopleFlow.takeWhile { person -> person.age > 17 } // Tom, Alice
```

**transform**  
Выполняем преобразование объектов в потоке. В отличие от map позволяет использовать функцию emit(), чтобы передавать в поток произвольные объекты
```kotlin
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
    } // Tom, Bob

val numberFlow: Flow<Int> = listOf(2, 3, 4).asFlow()
numberFlow
    .transform { number ->
        emit(number)
        emit(number * number)
    } // 2, 4, 3, 9, 4, 16
```

**transformLatest**  
Возвращает поток, который создает элемент с помощью функции преобразования каждый раз, когда исходный поток выдает значение. Когда исходный поток выдает новое значение, предыдущий блок преобразования отменяется
```kotlin
flow {
    emit("A")
    delay(100)
    emit("B")
}.transformLatest { value ->
    emit(value)
    delay(200)
    emit(value + "_last")
} // A, B, B_last
```

**transformWhile**  
Применяет функцию преобразования к каждому значению данного потока, пока эта функция возвращает значение true
```kotlin
```

**zip**  
Позволяет объединить 2 потока данных. Оператор zip принимает два параметра. Первый параметр - поток данных, с которым надо выполнить объединение. Второй параметр - собственно функция объединения. Она принимает соответствующие элементы обоих потоков в качестве параметров и возвращает результат их объединения
```kotlin
val nameFlow: Flow<String> = listOf("Tom", "Bob", "Sam").asFlow()
val ageFlow: Flow<Int> = listOf(37, 41, 25).asFlow()
nameFlow
    .zip(ageFlow) { name, age -> Person(name, age) }
    .collect { person -> println("Name: ${person.name}, Age: ${person.age}") }
```

**debounce**  
Не позволяет выполнить операцию, пока не истечет установленный таймер. Удобно для полей ввода текста. После получения события запускается таймер. Если новое событие приходит, когда таймер активен - таймер перезапускается. Если таймер истек, мы испускаем последний испущенный элемент
```kotlin
flow {
    emit(1)
    delay(90)
    emit(2)
    delay(90)
    emit(3)
    delay(1010)
    emit(4)
    delay(1010)
    emit(5)
}.debounce(1000) // 3, 4, 5
```

**sample**  
Подобно debounce используется для фильтрации элементов потока, но имеет отличие - вместо проверка интервала от последнего элемента запускается периодически и отправляет последний элемент за интервал. Например, поток выдает элементы каждые 50 мс, и если применить выборку в 100 мс, получим каждый второй элемент. С оператором debounce получили бы только элемент 9. 
```kotlin
flow {
    repeat(10) {
        emit(it)
        delay(50)
    }
}.sample(100) // 1, 3, 5, 7, 9
```

**flatMapMerge**  
Сопоставляет каждый элемент потока с новым потоком, представленным операцией преобразования, а затем объединяет элементы этих потоков и сглаживает его
```kotlin
flowOf(1, 2, 3)
    .flatMapMerge { number: Int ->
        flowOf("$number A", "$number B")
    } // 1A, 1B, 2A, 2B, 3A, 3B
```

**flatMapConcat**  
Подобен flatMapMerge, но здесь потоки объединяются, а не сливаются. Важно: flatmapMerge имеет лучшую производительность, поскольку может обрабатывать потоки параллельно
```kotlin
flowOf(1, 2, 3)
    .flatMapConcat { number: Int ->
        flowOf("$number A", "$number B")
    } // 1A, 1B, 2A, 2B, 3A, 3B
```

**flatMapLatest**  
Возвращает поток, который переключается на новый поток, создаваемый функцией преобразования, каждый раз, когда исходный поток выдает значение. Когда исходный поток выдает новое значение, предыдущий поток, созданный блоком преобразования, отменяется
```kotlin
flow {
    emit("A")
    delay(100)
    emit("B")
}.flatMapLatest { value ->
    flow {
        emit(value)
        delay(200)
        emit(value + "_last")
    }
} // A, B, B_last
```

**buffer**  
Не меняет поток элементов, а помогает с производительностью. Если мы добавим буфер между операторfvb onEach и collect, он создаст отдельную сопрограмму для параллельного сбора элементов из оператора onEach в соответствии с предоставленной емкостью буфера. Это позволит нам собрать все элементы за 300 мс, так как все операторские операции не должны выполняться последовательно
```kotlin
flowOf("A", "B", "C")
    .onEach  { delay(300) } // Output takes 900ms as all items are processed sequentially

flowOf("A", "B", "C")
    .onEach  { delay(300) }
    .buffer(3) // Output takes 300ms as all items are processed in parallel at buffer operator 
               // and delivered to collect immediately.
```

**onEmpty**  
Вызывает действие, если поток завершается без испускания элементов
```kotlin
val nameFlow: Flow<String> = flowOf()
nameFlow.onEmpty {
    emit("Bob")
    emit("Alice")
} // Bob, Alice
```

**What is the Coroutine Dispatcher?**  
The coroutine context includes a coroutine dispatcher (see CoroutineDispatcher) that determines what thread or threads the corresponding coroutine uses for its execution. The coroutine dispatcher can confine coroutine execution to a specific thread, dispatch it to a thread pool, or let it run unconfined

**What is Coroutinescope?**  
A CoroutineScope defines a lifecycle, a lifetime, for Coroutines that are built and launched from it.… Any launch- or async- Coroutine built from a CoroutineScope will, if it is still running, be canceled when its CoroutineScope lifecycle ends

**Difference between launch v/s await?**  
The launch is basically fire and forget. Async is basically performing a task and return a result. … async{ }, which has an await() function returns the result of the coroutine

**What is withContext?**  
withContext is nothing but another way of writing the async where one does not have to write await(). When withContext, is used, it runs the tasks in series instead of parallel

**Какие бывают типы функций над потоками?**  
В зависимости от того, возвращают они конкретное значение или обработанный поток эти функции делятся на два вида: терминальные функции и промежуточные функции. Терминальные функции потоков представляют suspend-функции, которые позволяют непосредственно получать объекты из потока или возвращают какое-то конечное значение: collect, toList, toSet first, firstOrNull, last, lastOrNull, single, singleOrNull, count, reduce, fold. Промежуточные функции принимают поток и возвращают обработанный поток: combine, drop, filter, filterNot, filterNotNull, map, onEach, take, transform, zip