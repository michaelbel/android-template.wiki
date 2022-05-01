[Guide to app architecture](https://developer.android.com/jetpack/guide)  
[Gson](https://github.com/google/gson)  
[Protocol Buffers](https://github.com/protocolbuffers/protobuf)  
[Kotlin Symbol Processing API](https://github.com/google/ksp)



**Android**  
Android is an open-source operating system used on mobile devices, including smartphones and tablets. Android applications run on their processes and instances of Dalvik Virtual Machine(DVM) or Android Runtime(ART)

**ART**  
Android Runtime (ART) is an application used as a runtime environment by the Android OS. As a result, it has replaced Dalvik, a discontinued process Virtual Machine (VM). ART translates the bytecode of an application into native instructions, which are carried out by the device's runtime environment

**APK**  
APK stands for Android Application Package. It is the compressed file format that is used for distributing and installing application software and middleware onto Google's Android operating system

**Explain the build process in Android?**  
1: Compiling the resources folder using the Android Asset Packaging Tool (AAPT) is the first step. These are compiled into a single class file called R.java, which contains only constants.  
2: The second step involves compiling the java source code into .class files using javac, which is then converted to Dalvik bytecode using the 'dx' tool inside the software development kit. Classes.ex is the final output file.  
3: Lastly, the Android apkbuilder needs to take all the inputs and build the Android Packaging Key (APK) file.

**Explain Android Architecture?**  
Android architecture describes the different layers in the Android stack. You will find your operating system, middleware, and essential applications on this list. In an android architecture, each layer provides different services to its above-layer. Android stack includes four layers:  
1: Android Applications  
2: Android Framework  
3: Libraries  
4: Linux Kernel

**Архитектуру платформы Android?**  
Архитектура состоит из пяти слоев:  
1: Ядро Linux. Сердце Android, в котором реализуется безопасность межпроцессного взаимодействия и низкоуровневая работа с памятью.  
2: Hardware Abstraction Layer (HAL). Интерфейсы для работы с железом. Драйвер для USB, Bluetooth, программный интерфейс OpenGL. Уровень, который дает платформо-независимость Android.  
3: Android Runtime и нативные библиотеки. То что выполняет пользовательский код: компиляторы, сборщик мусора, интерпретатор байткода.  
4: Android Framework. Java API, через которое пользовательская программа взаимодействует с системой. Обеспечение жизненного цикла системных компонентов.  
5: Android Applications. Непосредственно приложения, как пользовательские, так и системные (календарь, камера, и т.д.).

**Структура APK-файла**  
APK (Android Package) – это формат файла, который используется для распространения и установки мобильных приложений в операционной системе Android. APK представляет собой архив, который содержит следующие файлы:
• Папка META-INF:  
• MANIFEST.MF – манифест-файл, который содержит SHA-хэши всех файлов в APK-пакете;  
• Сертификат приложения;  
• Файлы с дополнительной метаинформацией.  
• lib – папка, содержащая скомпилированный код платформенно-зависимых библиотек. lib содержит подкаталоги для соответствующих платформ: armeabi, armeabi-v7a, arm64-v8a, x86, x86_64, mips.  
• res – папка, в которой лежат андроид-ресурсы в Binary XML формате.  
• assets – папка, содержащая ассеты приложения.  
• AndroidManifest.xml – манифест Андроид-приложения. Этот файл хранится в скомпилированном Binary XML формате.  
• classes.dex – один или несколько файлов, которые представляют собой код приложения, скомпилированный в Dalvik-байткод.  
• resources.arsc – файл, в котором хранится таблица маппинга id ресурсов в соответствующие файлы.  

**Структура Android-проекта?**  
В проекте обычно присутствуют следующие файлы и директории:

• AndroidManifest.xml – определение компонентов и требуемых возможностей девайса для приложения.  
• build.gradle – файлы конфигурации сборки для всего приложения и отдельных модулей.  
• src – исходный код классов и ресурсы проекта.  
• Файл .R – сгенерированный на этапе компиляции перечень всех ресурсов проекта.  
• assets – файлы, которые должны попасть в .apk как есть, без изменений.  
• res/drawable – директория для картинок (drawable-объектов).  
• res/layout – директория для файлов которые определяют UI приложения.  
• res/values – директория для различных XML-файлов с простыми ресурсами, такими как строки, цвета и числа.  
• res/mipmap – иконки для launcher-а разных разрешений.  
• res/menu – XML с определениями разных меню.  
• res/font – шрифты.  
• res/xml – XML файлы, доступные через Resources.getXML().  
• res/raw – различные файлы, доступные в виде потоков данных через Resources.openRawResource().  
• res/anim, res/animator – анимации.

**Разница между jar и aar?**  
jar и aar являются расширениями файлов-архивов, которые содержат части программ и используются в качестве библиотек в Android-приложениях. JAR – Java Archive. Содержит файлы классов, java-ресурсы, зависимые библиотеки, и другие необходимые для приложения файлы. JAR может использоваться как в Android-приложении, так и в приложении на чистой Java. AAR – Android Archive. Так же как и JAR является zip-архивом, но может использоваться только в Android-приложении. AAR содержит скомпилированный исходный код в файле classes.jar, Android-ресурсы, AndroidManifest, и другие файлы, входящие в состав APK

**Что происходит, когда пользователь кликает на иконку приложения?**  
Иконки установленных на телефоне приложений отображаются приложением-лаунчером. Когда пользователь кликает на иконку приложения, лаунчер вызывает startActivity(), в который передается интент с main активити этого приложения. Вызов startActivity() делегируется в ActivityManagerService через [Binder IPC](https://habr.com/ru/post/176093). После этого ActivityManagerService:
1: Получает информацию об активити методом PackageManager.resolveIntent();  
2: Сохраняет информацию об активити в интент, чтобы не выполнять резолюшн в будущем;  
3: Проверяет, имеет ли приложение-лаунчер достаточно прав, чтобы стартовать активити. Проверка выполняется в методе checkGrantUriPermissionLocked();  
4: Проверяет, существует ли ProcessRecord для процесса приложения, которое нужно запустить. Если ProcessRecord null, то создается новый процесс для запуска main активити.

**Как система создает новый процесс и стартует приложение?**  
1: ActivityManagerService стартует новый процесс методом startProcessLocked().  
2: Вызов startProcessLocked() делегируется в Process и далее делегируется в класс ZygoteProcess, который недоступен в публичном API.  
3: Класс ZygoteProcess работает с процессом zygote через сокет соединение. Вызов ZygoteProcess.start() делегируется в startViaZygote(), в котором аргументы метода start() преобразуются в ArrayList<String> в виде флагов, подобных флагам командной строки, и их значений.  
4: Далее список аргументов передается в метод zygoteSendArgsAndGetResult(). В этом методе осуществляется передача аргументов в процесс zygote и получение результата. Работа с сокетом происходит через класс ZygoteState, который хранит локальный сокет и input/output стримы.  
5: Zygote форкает себя и вызывает ZygoteInit.main(), который находит статический метод main() приложения в классе ActivityThread и стартует его.  

Статический метод main() – это входная точка любого Java-приложения. В приложениях под Android этот метод написан за нас и находится в классе ActivityThread. Метод ActivityThread.main() инициализирует ресурсы, необходимые для работы Android-приложения, и создает очередь сообщений главного потока. Для этого:  
1: Вызывается статический метод Looper.prepareMainLooper(). Этот метод делегирует вызов в метод prepare() и сохраняет созданный Looper в статической переменной sMainLooper. Если при вызове prepareMainLooper() переменная sMainLooper не null, то бросается исключение  
2: Создается объект ActivityThread. При этом на лупере главного потока создается объект Handler, который хранится как приватная переменная класса ActivityThread и реализует метод handleMessage(). Именно в этом методе обрабатываются сообщения системы, регулирующие жизненные циклы компонентов приложения  
3: Вызывается метод Looper.loop(). На данном этапе создана очередь сообщений и связанный с ней handler. Можно сказать, что Java-приложение уже инициализировано, но еще не стартовало как Android-приложение, т.к. Application.onCreate() еще не вызван

**Что такое flavor dimensions?**  
В некоторых случаях нужно получить сборку, содержащую конфигурации из разных flavor. Для комбинации нескольких flavor в одном build-варианте используется атрибут flavorDimensions. Dimensions комбинируются между собой, например minApi21FreeRelease

**Как фильтровать build-варианты?**  
При комбинации flavors и build-типов может создаваться много build-вариантов. Для фильтрации build-вариантов используется блок конфигурации variantFilter. variantFilter позволяет проитерироваться по возможным build-вариантам, проверить имена flavors и build-типа для каждого варианта и проигнорировать неиспользуемые build-варианты с помощью метода setIgnore(true)



# ANRs

[ANRs](https://d.android.com/topic/performance/vitals/anr)

Application Not Responding – это системный диалог, который показывается пользователю, когда андроид-приложение зависает. Система показывает ANR-диалог если:
1: Не поступает ответа на UI-событие, например нажатие на экран, в течение 5 секунд;  
2: BroadcastReceiver не завершил свое выполнение в течение 10 секунд.  

Частая причина возникновения ANR – это выполнение I/O операций, таких как чтение и запись в базу данных, в UI потоке.
Для избежания ANR следует выполнять любые потенциально длительные операции асинхронно в бэкграунд потоке



# AIDL

[Android Interface Definition Language (AIDL)](https://d.android.com/guide/components/aidl)  

**AIDL**  
Язык, который используется для межпроцессного взаимодействия в Андроиде. Разные процессы не имеют общего пространства памяти, поэтому данные между процессами передаются через сообщения. Интерфейс передачи данных создается на языке AIDL. AIDL поддерживает передачу объектов, реализующих Parcelable и Serializable

**Explain the Android Interface Definition Language?**  
Android Interface Definition Language allows communication between the client and service. For the communication between processes, the data is divided into small portions that are easily recognized by Android

[Configure your build](https://d.android.com/studio/build)



# NDK

**Android NDK** (Native Development Kit) – набор инструментов, которые помогают работать с кодом, написанным на языках C и C++. NDK предоставляет API для доступа к физическим компонентам девайса, таким как сенсоры. Кроме того NDK позволяет скомпилировать и включить в APK C/C++ код, используя Gradle. NDK часто используется в геймдеве для увеличения производительности и для ручного управления памятью. Для взаимодействия нативного и Java-кода используется JNI или JNA.

**Как вызвать нативный код?**  
Нативным (или машинным) кодом называется скомпилированный бинарный код. В него компилируется, например, код на C++. Java приложение может работать на любой платформе именно потому, что оно не компилируется в бинарник – вместо этого его байткод выполняется на виртуальной машине. Но порой нужно обратиться к готовой программе на другом языке, или воспользоваться специальными возможностями ОС. Если бинарный код поставляется в виде библиотеки (.dll в Windows, .so в Unix), у вас есть два варианта:  
JNI (Java Native Interface) – стандартный фреймворк взаимодействия с бинарным кодом. С ним можно в Java исходнике объявить метод без тела, а реализацию брать из бинарного файла. Простой пример использования читайте на хабре.  
JNA (Java Native Access) – сторонняя open-source библиотека, ставшая стандартом де-факто. Медленнее чем JNI, но гораздо проще в использовании. В отличие от JNI не требует кодогенерации и написания вспомогательной обвязки. Несколько примеров вызова из Java кода функций бинарных библиотек можно найти на википедии.  
Когда нативный код исполняемый (.exe в Windows, файл с правом x в Unix), можно запустить его отдельным процессом, как было описано ранее. Но если вы разрабатываете этот бинарный код самостоятельно, то лучше сэкономить на создании отдельного процесса, и выбрать вариант сборки в библиотеку.



# AppBundle

**App Bundle** – это формат архива, который используется для загрузки скомпилированного кода и ресурсов приложения в Google Play. Файл App Bundle имеет расширение .aab, но по сути является zip-архивом, также как .apk и .aar. По своей структуре .aab-пакет похож на .apk-файл. App Bundle содержит dex-файлы, ресурсы и ассеты приложения. App Bundle используется для сборки .apk-файлов, оптимизированных под конкретные конфигурации устройств. Если в Play Store загрузить приложение в виде .apk-файла, то этот файл будет доставляться всем пользователям, кто скачивает приложение. Каждый пользователь получит приложение с картинками для всех плотностей экрана, строками для всех языков, и т.д. Если же опубликовать приложение в виде .aab-файла, то Play Store использует загруженный App Bundle для создания нескольких .apk-файлов. Каждый .apk-файл будет отвечать конкретной конфигурации устройства. При установке приложения пользователь получит только те ресурсы, которые необходимы для корректной работы на его устройстве.



# APK

**Как уменьшить APK?**  
Подключить к своему приложению `Proguard`. Избавиться от неиспользуемых ресурсов с помощью атрибута `shrinkResources`. Избавиться от ресурсов сторонних библиотек, которые не подходят под вашу локаль, с помощью атрибута `resConfigs`. Сконвертировать все картинки в формат webp или VectorDrawable



# Studio

**Проверить новые версии зависимостей**  
`File` - `Project Structure` — `Suggestions`



# Gradle Plugin

**Инкрементальная сборка**  
Это сборка, которая позволяет избежать выполнения задач по сборке модулей, которые не изменились с момента предыдущей сборки.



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

```kotlin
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
```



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
Это ограничение на количество методов в одном .dex-файле. Максимальное количество методов в .dex-файле равно 65536. На ранних версиях Андроида приложение могло иметь только один .dex-файл. Проблема 64К ограничивала количество методов в приложении. Один класс в Java может иметь максимум 64К методов. В Андроиде .dex-файл сделан по образу .class и поэтому наследует это ограничение. Причина ограничения в том, что под индексы ссылок на методы в java- и dalvik-байткоде выделено 16 бит. Т.е. максимальное число 2^16 = 65536. На ранних версиях Андроида единственным решением было уменьшение количества методов. Для этого использовался Proguard. Сейчас проблема решается включением Multidex. В этом случае приложение может иметь более одного .dex-файла.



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



# Gradle

**Java version**  
`java -version`

**Получить SHA-1**  
`./gradlew signinReport`

**No cached version of com.google.dagger:dagger-compiler:2.22.1 available for offline mode**  
Отключить offline mode и выполнить команду rebuild

**error: package javax.annotation.processing does not exist import javax.annotation.processing.Generated;**  
Обновить версию Gradle-плагина, обновить версию Kotlin.

**Gradle: Download annotations-null.pom**  
Удалить из кода compileOptions: sourceCompatibility и targetCompatibility, связанные с JavaVersion.

**Получить текущий Build Type**  
```groovy
def buildType = gradle.startParameter.taskNames.any{ it.toLowerCase().contains("debug") } ? "debug" : "release"
```



# ExoPlayer



# Garbage Collector (GC)

Java-программисту не нужно следить за распределением памяти, так как сборщик мусора управляет памятью автоматически. Сборщик мусора запускается виртуальной машиной Java (JVM). Сборщик мусора — это низкоприоритетный процесс, который запускается периодически и освобождает память, использованную объектами, которые больше не нужны. Сборка мусора  —  это процесс восстановления заполненной памяти среды выполнения путем уничтожения неиспользуемых объектов. В таких языках, как C и C++, программист отвечает как за создание, так и за уничтожение объектов. Иногда программист может забыть уничтожить бесполезные объекты, и выделенная им память не освобождается. Расходуется все больше и больше системной памяти, и в конечном итоге она больше не выделяется. Такие приложения страдают от «утечек памяти». После определенного момента памяти уже не хватает для создания новых объектов, и программа нештатно завершается из-за OutOfMemoryErrors