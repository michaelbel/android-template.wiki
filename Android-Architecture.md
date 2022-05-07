[Guide to app architecture](https://developer.android.com/jetpack/guide)  
[Gson](https://github.com/google/gson)  
[Protocol Buffers](https://github.com/protocolbuffers/protobuf)

[Как собирается Android-приложение?](https://itsobes.ru/AndroidSobes/kak-sobiraetsia-android-prilozhenie)  
[Какова структура Android-проекта?](https://itsobes.ru/AndroidSobes/kakova-struktura-android-proekta)  
[Опишите архитектуру платформы Android](https://itsobes.ru/AndroidSobes/opishite-arhitekturu-platformy-android)  
[**Что происходит, когда пользователь кликает на иконку приложения?**](https://itsobes.ru/AndroidSobes/chto-proiskhodit-kogda-polzovatel-klikaet-na-ikonku-prilozheniia)  
[**Как система создает новый процесс и стартует приложение?**](https://itsobes.ru/AndroidSobes/kak-sistema-sozdaet-novyi-protsess-i-startuet-prilozhenie)



**Android**  
ОС для смартфонов, планшетов, носимой электроники и бытовых устройств с открытым исходным кодом, основанная на ядре Linux. Android использует собственную реализацию виртуальной машины Java - ART (Android Runtime) и позволяет запускать Java-приложения, управляющие устройством через разработанные Google библиотеки

**ART**  
Android Runtime (ART) is an application used as a runtime environment by the Android OS. As a result, it has replaced Dalvik, a discontinued process Virtual Machine (VM). ART translates the bytecode of an application into native instructions, which are carried out by the device's runtime environment

**jar**  

**aar**  

**Разница между jar и aar?**  
jar и aar являются расширениями файлов-архивов, которые содержат части программ и используются в качестве библиотек в Android-приложениях. JAR – Java Archive. Содержит файлы классов, java-ресурсы, зависимые библиотеки, и другие необходимые для приложения файлы. JAR может использоваться как в Android-приложении, так и в приложении на чистой Java. AAR – Android Archive. Так же как и JAR является zip-архивом, но может использоваться только в Android-приложении. AAR содержит скомпилированный исходный код в файле classes.jar, Android-ресурсы, AndroidManifest, и другие файлы, входящие в состав APK

[**ANRs**](https://d.android.com/topic/performance/vitals/anr)  
Application Not Responding – системный диалог, который показывается пользователю, когда приложение зависает. Система показывает ANR-диалог если: не поступает ответа на UI-событие, например нажатие на экран, в течение 5 секунд, broadcastReceiver не завершил свое выполнение в течение 10 секунд. Частая причина возникновения ANR – это выполнение IO-операций, таких как чтение и запись в базу данных в UI потоке.
Для избежания ANR следует выполнять любые потенциально длительные операции асинхронно в background-потоке

[**Android Interface Definition Language (AIDL)**](https://d.android.com/guide/components/aidl)  
Язык, который используется для межпроцессного взаимодействия в Андроиде. Разные процессы не имеют общего пространства памяти, поэтому данные между процессами передаются через сообщения. Интерфейс передачи данных создается на языке AIDL. AIDL поддерживает передачу объектов, реализующих Parcelable и Serializable



# APK

**Как уменьшить APK?**  
Подключить к своему приложению `Proguard`. Избавиться от неиспользуемых ресурсов с помощью атрибута `shrinkResources`. Избавиться от ресурсов сторонних библиотек, которые не подходят под вашу локаль, с помощью атрибута `resConfigs`. Сконвертировать все картинки в формат webp или VectorDrawable

**APK**  
APK stands for Android Application Package. It is the compressed file format that is used for distributing and installing application software and middleware onto Google's Android operating system

[Опишите структуру APK-файла](https://itsobes.ru/AndroidSobes/opishite-strukturu-apk-faila)



# AppBundle

**App Bundle** – это формат архива, который используется для загрузки скомпилированного кода и ресурсов приложения в Google Play. Файл App Bundle имеет расширение .aab, но по сути является zip-архивом, также как .apk и .aar. По своей структуре .aab-пакет похож на .apk-файл. App Bundle содержит dex-файлы, ресурсы и ассеты приложения. App Bundle используется для сборки .apk-файлов, оптимизированных под конкретные конфигурации устройств. Если в Play Store загрузить приложение в виде .apk-файла, то этот файл будет доставляться всем пользователям, кто скачивает приложение. Каждый пользователь получит приложение с картинками для всех плотностей экрана, строками для всех языков, и т.д. Если же опубликовать приложение в виде .aab-файла, то Play Store использует загруженный App Bundle для создания нескольких .apk-файлов. Каждый .apk-файл будет отвечать конкретной конфигурации устройства. При установке приложения пользователь получит только те ресурсы, которые необходимы для корректной работы на его устройстве



# Build Variants & Product Flavors

[**Configure build variants**](https://d.android.com/studio/build/build-variants)  
Настраиваемые варианты сборки, для создания разных версий приложения из одного проекта. Gradle использует определенный набор правил для объединения настроек, кода и ресурсов, настроенных в ваших типах сборки и вариантах продукта

```kts
buildTypes {
    release {
        isMinifyEnabled = true
        proguardFiles(getDefaultProguardFile("proguard-android.txt"), "proguard-rules.pro")
    }
    debug {
        applicationIdSuffix = ".debug"
        isDebuggable = true
    }
    qa {
        initWith(getByName("debug"))
        manifestPlaceholders["hostName"] = "internal.example.com"
        applicationIdSuffix = ".debugStaging"
    }
}
```

```groovy
flavorDimensions += "version"
productFlavors {
    demo {
        dimension = "version"
        applicationIdSuffix = ".demo"
        versionNameSuffix = "-demo"
    }
    full {
        dimension = "version"
        applicationIdSuffix = ".full"
        versionNameSuffix = "-full"
    }
}

def buildType = gradle.startParameter.taskNames.any{ it.toLowerCase().contains("debug") } ? "debug" : "release"
```



# NDK

**Android NDK** (Native Development Kit) – набор инструментов, которые помогают работать с кодом, написанным на языках C и C++. NDK предоставляет API для доступа к физическим компонентам девайса, таким как сенсоры. Кроме того NDK позволяет скомпилировать и включить в APK C/C++ код, используя Gradle. NDK часто используется в геймдеве для увеличения производительности и для ручного управления памятью. Для взаимодействия нативного и Java-кода используется JNI или JNA.

**Как вызвать нативный код?**  
Нативным (или машинным) кодом называется скомпилированный бинарный код. В него компилируется, например, код на C++. Java приложение может работать на любой платформе именно потому, что оно не компилируется в бинарник – вместо этого его байткод выполняется на виртуальной машине. Но порой нужно обратиться к готовой программе на другом языке, или воспользоваться специальными возможностями ОС. Если бинарный код поставляется в виде библиотеки (.dll в Windows, .so в Unix), у вас есть два варианта:  
JNI (Java Native Interface) – стандартный фреймворк взаимодействия с бинарным кодом. С ним можно в Java исходнике объявить метод без тела, а реализацию брать из бинарного файла. Простой пример использования читайте на хабре.  
JNA (Java Native Access) – сторонняя open-source библиотека, ставшая стандартом де-факто. Медленнее чем JNI, но гораздо проще в использовании. В отличие от JNI не требует кодогенерации и написания вспомогательной обвязки. Несколько примеров вызова из Java кода функций бинарных библиотек можно найти на википедии.  
Когда нативный код исполняемый (.exe в Windows, файл с правом x в Unix), можно запустить его отдельным процессом, как было описано ранее. Но если вы разрабатываете этот бинарный код самостоятельно, то лучше сэкономить на создании отдельного процесса, и выбрать вариант сборки в библиотеку



# ProGuard

[Shrink, obfuscate, and optimize your app](https://d.android.com/studio/build/shrink-code)  

Proguard — инструмент оптимизации и обфускации (запутывание) Java кода. Proguard удаляет неиспользуемые классы и методы из уже скомпилированного приложения. Это позволяло решать проблему 64К методов до появления MultiDex. Java- и Dalvik-байткод легко декомпилировать. Для серверного Java-приложения это не проблема, а вот к байткоду приложения под Android доступ имеет любой пользователь.
Proguard обфусцирует код, что усложняет задачу декомпиляции. Этот инструмент обрабатывает уже скомпилированный Java код, так что он должен работать с любым JVM языком. Точнее сказать, сам язык для Proguard безразличен, важен только байткод. Все манипуляции Proguard-а с байткодом можно разделить на 3 основных категории: Code shrinking, Optimisation и Obfuscation.
* Code shrinking — Да, довольно странная затея писать код, а потом его удалять, но это реальность Android-разработки. Речь, конечно, не о собственноручно написанном коде (хотя и такое бывает), а о тоннах мертвого груза, который приносят библиотеки всех сортов. Guava, Apache Commons, Google Play Services и другие ребята могут раздуть размер apk файла с 500кб до пары десятков мегабайт. Порой это заходит так далеко, что программа не может скомпилироваться из-за превышения Dalvik methods limit. Proguard поможет удалить весь неиспользуемый код и сократить размер приложения обратно до нескольких мегабайт.
* Optimisation — Помимо удаления ненужного кода, Proguard может оптимизировать код оставшийся. В его арсенале имеется control flow analysis, data-flow analysis, partial evaluation, static single assignment, global value numbering, liveness analysis. Proguard умеет выполнять peephole-оптимизации, уменьшать количество аллокаций переменных, упрощать хвостовые рекурсии и многое другое (wiki). Помимо таких общих операций, у Proguard есть оптимизации, полезные именно для Android-платформы, например, замена enum классов int-ами, удаление логгирующих инструкций.
* Obfuscation — Напоследок, Proguard может превратить весь ваш код в нечитабельное месиво переименовав все классы, методы и поля в наборы случайных (на самом деле не совсем случайных) букв. Это очень полезная опция, так как декомпилировать ваш apk-файл может любой желающий, а разбираться в обфусцированном коде хватит терпения не у каждого.

**Что такое Consumer Proguard?**  
Proguard удаляет весь неиспользуемый код подключенных библиотек, а также классы и методы, которые используются через Reflection. Если для своего приложения разработчик может написать Proguard-правила, сохраняющие такие классы, то для библиотеки это возможно сделать, только исследовав ее исходный код. Это довольно сложная задача, поэтому создание правил ложится на разработчиков библиотек. Если библиотека распространяется в формате jar, то разработчики часто документируют Proguard-правила. Пользователям библиотеки достаточно скопировать их в конфигурационный файл своего проекта. Если же библиотека поставляется в формате aar, то разработчики библиотеки могут запаковать Proguard-правила в aar-пакет. Для этого в gradle-файле библиотеки используется проперти consumerProguardFiles, которая принимает файл с правилами Proguard. В этом случае пользователям библиотеки не надо ничего делать. При сборке приложения Gradle автоматически проверяет все aar-библиотеки на наличие consumer proguard файлов и мержит их с конфигурационным файлом проекта.

**Чем Dalvik отличается от ART?**  
Dalvik – это виртуальная машина, которая использовалась с первой версии до Android v5.0. ART (Android Runtime) – это среда выполнения, которая заменила Dalvik начиная с Android v5.0. Основное отличие ART от Dalvik – это стратегия компиляции байткода в машинный код. Dalvik использует JIT-компиляцию (Just-in-time), при которой байткод компилируется во время работы программы. ART до Android v7.0 использует AOT-компиляцию (Ahead-of-Time), при которой приложение компилируется в машинный код во время установки. В Android v7.0 в ART был добавлен JIT-компилятор в дополнение к AOT. Смешанный подход помог смягчить недостатки AOT-компиляции.

**Что такое .dex файл?**  
DEX файл – это результат компиляции кода Android-приложения. DEX расшифровывается как Dalvik Executable, но несмотря на это используется и на устройствах со средой исполнения ART. В Java-программах каждый .java файл компилируется в отдельный .class файл. DEX аналогичен файлам .class, но содержит байткод всего приложения (или части приложения в случае Multidex), а не одного класса.

**Проблема 64k методов**  
Это ограничение на количество методов в одном .dex-файле. Максимальное количество методов в .dex-файле равно 65536. На ранних версиях Андроида приложение могло иметь только один .dex-файл. Проблема 64К ограничивала количество методов в приложении. Один класс в Java может иметь максимум 64К методов. В Андроиде .dex-файл сделан по образу .class и поэтому наследует это ограничение. Причина ограничения в том, что под индексы ссылок на методы в java- и dalvik-байткоде выделено 16 бит. Т.е. максимальное число 2^16 = 65536. На ранних версиях Андроида единственным решением было уменьшение количества методов. Для этого использовался Proguard. Сейчас проблема решается включением Multidex. В этом случае приложение может иметь более одного .dex-файла



# Gradle

**kapt**  
Обработчики аннотаций поддерживаются с помощью плагина кампилятора kapt (замена annotationProcessor). Kapt использует компилятор Java для запуска обработчиков аннотаций

**ksp**  
Kotlin Symbol Processing - используется для легковесных подключаемых модулей. Работает до 2 раз быстрее kapt, не привязан к JVM, минимизирует время сборки

**Java version**  
```shell
java -version
```

**Получить SHA-1**  
```shell
./gradlew signinReport
```



# Reflection API

```kotlin
data class Person(
    val name: String,
    val age: Int
)

val person = Person(
    name = "John",
    age = 21
)

val clazz: Class<Person> = person.javaClass

val field: Field = clazz.getDeclaredField("name")
field.isAccessible = true

println(field.get(person))
println(field.type)
println(field.declaringClass)
```



# Lint

[**Lint**](https://d.android.com/studio/write/lint)  
Инструмент сканирования кода
```shell
./gradlew lint
```



# Ktlint

[**Ktlint**](https://github.com/pinterest/ktlint)  
Линтер Kotlin со встроенным средством форматирования
```shell
./gradlew ktlintCheck
```



# Detekt

[**Detekt**](https://github.com/detekt/detekt)  
Статический анализатор кода для Kotlin

```shell
./gradlew detekt // запустить
./gradlew DetektGenerateConfig // сгенерировать файл конфигурации
```



# Spotless

[**Spotless**](https://github.com/diffplug/spotless)  
Плагин для форматирования кода

```shell
./gradlew spotlessCheck // запускает проверки и выдает ошибку, если какая-то проверка не прошла
./gradlew spotlessApply // запускает автоформатирование кода
```



# ExoPlayer