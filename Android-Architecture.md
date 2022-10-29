[Guide to app architecture](https://d.android.com/jetpack/guide)  

[Как собирается Android-приложение?](https://itsobes.ru/AndroidSobes/kak-sobiraetsia-android-prilozhenie)  
[Какова структура Android-проекта?](https://itsobes.ru/AndroidSobes/kakova-struktura-android-proekta)  
[Опишите архитектуру платформы Android](https://itsobes.ru/AndroidSobes/opishite-arhitekturu-platformy-android)  
[Что происходит, когда пользователь кликает на иконку приложения?](https://itsobes.ru/AndroidSobes/chto-proiskhodit-kogda-polzovatel-klikaet-na-ikonku-prilozheniia)  
[Как система создает новый процесс и стартует приложение?](https://itsobes.ru/AndroidSobes/kak-sistema-sozdaet-novyi-protsess-i-startuet-prilozhenie)



**Android**  
ОС для смартфонов, планшетов, носимой электроники и бытовых устройств с открытым исходным кодом, основанная на ядре Linux. Android использует собственную реализацию виртуальной машины Java - ART и позволяет запускать Java-приложения, управляющие устройством через разработанные Google библиотеки

**ART**  
Android Runtime (ART) - среда выполнения приложений Android, замена Dalvik, преобразовывает байт-код приложений в собственные инструкции, которые выполняются на устройстве

**jar**  
Java Archive. Содержит классы Java, может использоваться как в Android-приложениях, так и в чистой Java

[**aar**](https://d.android.com/studio/projects/android-library)  
Android Archive. Аналогичен модулю приложения Android. Может включать исходный код (классы и методы Java), файлы ресурсов, манифест. Может содержать библиотеки C/C++

[**ANR**](https://d.android.com/topic/performance/vitals/anr)  
Application Not Responding – системный диалог для пользователя, когда приложение зависает. Отображается если: не поступает ответа от UI (нажатие на экран) за 5 сек, broadcastReceiver не завершил выполнение за 10 сек. Частая причина ANR – IO-операции в главном потоке (чтение/запись в бд)

[**AIDL**](https://d.android.com/guide/components/aidl)  
Android Interface Definition Language. Язык межпроцессного взаимодействия. Разные процессы не имеют общего пространства памяти, поэтому данные между процессами передаются через сообщения. Интерфейс передачи данных создается на языке AIDL. AIDL поддерживает передачу объектов Parcelable и Serializable



# APK

[Опишите структуру APK-файла](https://itsobes.ru/AndroidSobes/opishite-strukturu-apk-faila)

Android Package (APK) - формат файла приложения, используемый для распространения и установки. Содержит весь код приложения: файлы .dex, ресурсы, ассеты, манифест

**.dex**  
DEX файл – результат компиляции кода Android-приложения. Расшифровывается как Dalvik Executable, но несмотря на это используется и на устройствах со средой исполнения ART. В Java-программах каждый .java файл компилируется в отдельный .class файл. DEX аналогичен файлам .class, но содержит байткод всего приложения (или части приложения в случае Multidex), а не одного класса

**Как уменьшить APK?**  
Подключить Proguard, избавиться от неиспользуемых ресурсов с помощью `shrinkResources`, избавиться от ресурсов сторонних библиотек, которые не подходят под вашу локаль, с помощью `resConfigs`, использовать webp и VectorDrawable



# Android App Bundle

AAB - файловый формат публикации приложений для Android. AAB содержит код и ресурсы, необходимые для конфигурации конкретного устройства. Если пользователь изменит язык устройства или набор функций, магазин приложений может запросить дополнительные разделенные APK для удовлетворения изменившихся требований



# Build Variants & Product Flavors

[Configure build variants](https://d.android.com/studio/build/build-variants)  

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

def buildType = gradle.startParameter.taskNames.any { 
    it.toLowerCase().contains("debug") 
} ? "debug" : "release"
```



# NDK

[Как вызвать нативный код?](https://itsobes.ru/JavaSobes/kak-vyzvat-nativnyi-kod)

Native Development Kit – набор инструментов, которые помогают работать с кодом, написанным на языках C и C++. NDK предоставляет API для доступа к физическим компонентам девайса, таким как сенсоры. Кроме того NDK позволяет скомпилировать и включить в APK C/C++ код, используя Gradle. NDK часто используется в геймдеве для увеличения производительности и для ручного управления памятью. Для взаимодействия нативного и Java-кода используется собственный интерфейс Java - JNI, он определяет способ взаимодействия байт-кода, который Android компилирует из управляемого кода (написанного на языках программирования Java или Kotlin), с собственным кодом (написанным на C/C++)

**JNI**  
Java Native Interface. Стандартный механизм для запуска кода под управлением JVM, который написан на языках C/C++ или Ассемблере и скомпонован в виде динамических библиотек; позволяет не использовать статическое связывание. Это даёт возможность вызова функции C/C++ из программы на Java, и наоборот



# Debugger

• устанавливать точки останова (поэтапное выполнение программ)  
• проверять значения переменных  

**Запустить отладку**  
• Run -> Attach Debugger to Android Process (или иконка жука со стрелкой)  
• Нажать иконку жука  
• Открыть окно Debug  

**Breakpoints**  
Точки останова. Позволяют приостанавливать выполнение приложения на нужной строчке кода, проверять значения переменных и продолжать выполнение кода строчка за строчкой



# Shrink, obfuscate, and optimize

[Shrink, obfuscate, and optimize your app](https://d.android.com/studio/build/shrink-code)  

**Proguard**  
[Что такое Consumer Proguard?](https://itsobes.ru/AndroidSobes/chto-takoe-consumer-proguard)  
Инструмент оптимизации и обфускации (запутывание) Java кода. Proguard удаляет неиспользуемые классы и методы из уже скомпилированного приложения. Это позволяло решать проблему 64К методов до появления MultiDex. Java- и Dalvik-байткод легко декомпилировать. Для серверного Java-приложения это не проблема, а вот к байткоду приложения под Android доступ имеет любой пользователь. Proguard обфусцирует код, что усложняет задачу декомпиляции. Этот инструмент обрабатывает уже скомпилированный Java код, так что он должен работать с любым JVM языком. Сам язык для Proguard безразличен, важен только байткод. Все манипуляции Proguard с байткодом можно разделить на 3 основных категории: Code shrinking, Optimisation и Obfuscation

**R8**  
Используется вместо Proguard начиная с версии AGP 3.4

**Проблема 64k методов**  
Это ограничение на количество методов в одном .dex-файле. Максимальное количество методов в .dex-файле равно 65536. На ранних версиях Андроида приложение могло иметь только один .dex-файл. Проблема 64К ограничивала количество методов в приложении. Один класс в Java может иметь максимум 64К методов. В Андроиде .dex-файл сделан по образу .class и поэтому наследует это ограничение. Причина ограничения в том, что под индексы ссылок на методы в java- и dalvik-байткоде выделено 16 бит. Т.е. максимальное число 2^16 = 65536. На ранних версиях Андроида единственным решением было уменьшение количества методов. Для этого использовался Proguard. Сейчас проблема решается включением Multidex. В этом случае приложение может иметь более одного .dex-файла

**@Keep**  
Гарантирует, что аннотированный класс или метод не будет удален при минимизации кода во время сборки. Обычно добавляется к методам и классам, доступ к которым осуществляется через рефлексию, чтобы компилятор не рассматривал код как неиспользуемый. Классы и методы @Keep всегда появляются в APK-файле, даже если вы никогда не ссылаетесь на эти классы и методы в логике приложения



# Gradle

[Compatibility Matrix](https://docs.gradle.org/current/userguide/compatibility.html)

Система автоматической сборки проектов

**kapt**  
Обработчики аннотаций поддерживаются с помощью плагина кампилятора kapt (замена annotationProcessor). Kapt использует компилятор Java для запуска обработчиков аннотаций

**ksp**  
Kotlin Symbol Processing - используется для легковесных подключаемых модулей. Работает до 2 раз быстрее kapt, не привязан к JVM, минимизирует время сборки

**gradle.properties**  
[Build Environment](https://docs.gradle.org/current/userguide/build_environment.html)
```yml
# When configured, Gradle will run in incubating parallel mode.
# This option should only be used with decoupled projects. More details, visit
# http://www.gradle.org/docs/current/userguide/multi_project_builds.html#sec:decoupled_projects
org.gradle.parallel=true

# AndroidX package structure to make it clearer which packages are bundled with the
# Android operating system, and which are packaged with your app"s APK
# https://developer.android.com/topic/libraries/support-library/androidx-rn
android.useAndroidX=true

# Automatically convert third-party libraries to use AndroidX
android.enableJetifier=true

# Kotlin code style for this project: "official" or "obsolete"
kotlin.code.style=official

# Access to all resources in all modules
android.nonTransitiveRClass=false

# Disable unused features for all project
android.defaults.buildFeatures.aidl=false
android.defaults.buildFeatures.buildConfig=false
android.defaults.buildFeatures.compose=false
android.defaults.buildFeatures.dataBinding=false
android.defaults.buildFeatures.prefab=false
android.defaults.buildFeatures.renderScript=false
android.defaults.buildFeatures.resValues=false
android.defaults.buildFeatures.shaders=false
android.defaults.buildFeatures.viewBinding=false
```



# Reflection API

Механизм исследования данных о программе во время её выполнения. Рефлексия позволяет исследовать информацию о полях, методах и конструкторах классов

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