# Components

[**Activity**](https://d.android.com/reference/android/app/Activity)  
Представляет UI и функциональность, видимыe пользователю

[**Service**](https://d.android.com/guide/components/services)  
Используется для выполнения долгих операций, которые не требуют взаимодействия с пользователем

[**BroadcastReceiver**](https://d.android.com/reference/android/content/BroadcastReceiver)  
Принимает и обрабатывает события, отправляемые внутри приложения или из других приложений

[**ContentProvider**](https://d.android.com/reference/android/content/ContentProvider)  
Используется для обмена данными с другими приложениями



# Manifest

[**Android Manifest**](https://d.android.com/guide/topics/manifest/manifest-intro)  
Важный файл в корне проекта, который описывает информацию о приложении для инструментов сборки, операционной системы и Google Play

**Несколько main activity?**  
Под main activity понимается активити, у которой intent-filter содержит ACTION_MAIN и CATEGORY_LAUNCHER. В AndroidManifest можно добавить несколько main activity. Для каждой активити появится иконка в меню приложений. По-умолчанию будет использоваться иконка и имя приложения, заданные в атрибутах icon и label элемента application в манифесте. Эти атрибуты можно переопределить в элементе activity. Этот механизм может быть полезен для библиотек, которые используются в debug/testing билдах. Так библиотека leakcanary добавляет иконку для запуска своей активити из меню приложений

**Manifest Variables**  
```xml
<meta-data
    android:name="apiKey"
    android:value="${apiKey}"/>
```
```kotlin
defaultConfig {
    manifestPlaceholders += mapOf("apiKey" to "key")
}
```



# Intent

[**Intent**](https://developer.android.com/reference/android/content/Intent)  
Абстрактное описание выполняемой операции. Применяются для запуска activity, service, broadcast receiver

**Explicit intent**  
Явный интент. Содержит явную информацию о классе или компоненте: точно знаем, что запускаем, например, activity или service. Чаще всего используются для старта компонентов внутри приложения
```kotlin
startActivity(Intent(context, MainActivity::class.java))
```

**Implicit intent**  
Неявный интент. Не содержит информацию о конкретном компоненте. Система использует косвенные атрибуты, такие как action, type и category для выбора стартуемого компонента. Механизм поиска компонента по атрибутам неявного интента называется Intent Resolution. Чаще всего используются для старта компонентов других приложений
```kotlin
startActivity(Intent(Intent.ACTION_CALL, "tel:88005553535".toUri()))
```

[**PendingIntent**](https://d.android.com/reference/android/app/PendingIntent)  
Описание намерения и целевого действия, которое нужно выполнить с ним. Предоставляя PendingIntent другому приложению, вы предоставляете ему право выполнять указанную вами операцию, как если бы это другое приложение было вами. При создании в PendingIntent записывается информация о желаемом интенте и о том, какой компонент будет запущен. Объекты PendingIntent переживают остановку процесса, поэтому система может использовать PendingIntent для старта приложения. Пример использования PendingIntent – создание уведомления. Метод NotificationCompat.Builder.setContentIntent() принимает PendingIntent, который выполняется, когда пользователь кликает на нотификацию.  
1: Отложенное выполнение. PendingIntent используется для описания интента с отложенным выполнением. Самый популярный пример – Notification. При создании нотификации мы указываем PendingIntent, который будет выполнен, когда пользователь жмакнет на уведомление.  
2: Взаимодействие между процессами. PendingIntent переживает остановку процесса и используется для взаимодействия между процессами. Так же, может использоваться для старта приложения. Пример с push-уведомлениями – пушка может прийти, когда приложение будет не запущено, и в зависимости от логики, можно стартануть приложение

**Структура объекта Intent?**  
Два основных атрибута интента: action и data.  
action – строковая переменная, задающая действие, которое будет выполнено.  
data – объект класса Uri, описывающий данные, над которыми будет выполнено действие.  
Например Intent с action == ACTION_CALL и data == Uri.parse("tel:$number") выполняет звонок на заданный номер телефона.  
Дополнительные атрибуты интента:  
category дает дополнительную информацию о действии, которое будет выполнено.  
type явно задает MIME type данных, которые передаются в data.  
component задает имя класса компонента (например Activity), который должен быть запущен. Если задать атрибут component, то все остальные атрибуты становятся опциональными.  
extras – объект Bundle, который содержит дополнительные данные, передаваемые компоненту с интентом.

Комбинация этих аттрибутов используется системой, для определения того, какой компонент запустить для обработки интента



# Context

[Context](https://d.android.com/reference/android/content/Context)

**Application Context vs Activity Context**  
Оба они являются экземплярами Context, но экземпляр приложения привязан к жизненному циклу приложения, а экземпляр Activity привязан к жизненному циклу Activity. Таким образом, они имеют доступ к разной информации о среде приложения.

**Что такое утечка context?**  
Утечка activity и context — одно и то же, т.к. класс Activity – наследник класса Context. Memory leak в Java – это ситуация, когда объект больше не используется, но сборщик мусора не может удалить объект из памяти, потому что на него ссылаются другие объекты. Об утечке активити говорят, когда у активити вызван метод onDestroy(), но на активити все еще есть внешние ссылки. Например сохранение Activity Context в статическую переменную приводит к утечке. Activity – тяжелый объект, занимающий относительно много места в памяти, поэтому утечка объектов Activity – большая проблема для Android приложения. Частые утечки активити могут привести к OutOfMemoryError и крэшу приложения.



# Application

**Может ли приложение быть запущено в нескольких процессах?**  
Короткий ответ – Да. Но для начала давайте разберемся чем процесс отличается от потока. Процесс – это сущность на уровне ОС. Каждая программа может быть запущена в одном или нескольких процессах. Поток – это сущность на уровне Runtime Environment. Программа может выполняться в нескольких процессах. В каждом из процессов может быть создано несколько потоков (Java Threads). Вернемся к андроиду. В предыдущем посте мы рассмотрели базовые компоненты и узнали, что каждый из компонентов может быть точкой входа в приложение. По умолчанию компоненты приложения работают в дефолтном процессе, но каждый из компонентов <activity>, <service>, <receiver>, <provider> может иметь поле android:process=”<name>” в андроид манифесте. Кастомное значение этого поля явно говорит системе в каком процессе будет работать компонент. Важно: При старте нового процесса создается инстанс приложения и снова вызывается Application.onCreate(). Если в этом методе вы инициализируете модули или библиотеки, которые используются только в главном процессе, то не забывайте проверять, в каком процессе вы находитесь в момент инициализации.

**Как и когда вызывается метод Application.onCreate()?**  
Инициализация приложения происходит в методе ActivityThread.main() до зацикливания очереди сообщений вызовом Looper.loop():
1: При создании объекта ActivityThread инициализируется приватное поле типа ApplicationThread;  
2: На ActivityThread вызывается метод attach(), в котором на ActivityManagerService вызывается метод attachApplication(). Этот метод получает объект ApplicationThread как параметр.  
3: В ActivityManagerService.attachApplication() происходит инициализация параметров, необходимых для старта приложения, и вызывается метод ApplicationThread.bindApplication().  
4: В методе bindApplication() составляется объект AppBindData, содержащий информацию о стартующем приложении, и отправляется сообщение через Handler c кодом BIND_APPLICATION в поле what и объектом AppBindData в поле data. Хэндлер добавляет сообщение в MessageQueue.  
5: После окончания отработки ActivityThread.main() и вызова метода Looper.loop() сообщение из очереди обрабатывается в методе handleMessage() хэндлера, созданного в ActivityThread.  
6: По what-коду сообщение передается в метод handleBindApplication(), который вызывает LoadedApk.makeApplication(), где создается объект класса Application методом Instrumentation.newApplication();  
7: Далее с созданным объектом Application в качестве параметра вызывается метод Instrumentation.callApplicationOnCreate(app), который и вызывает метод Application.onCreate().

**Приоритеты процессов**  
1: Видимый активный процесс (Foreground process). В этом процессе работает приложение, с которым взаимодействует пользователь. Процесс находится в этом состоянии в следующих случаях:  
- Activity, у которой вызван onResume(), но еще не вызван onPause()
- Во время выполнения BroadcastReceiver.onReceive()
- Запущен Service и выполняется один из колбэков: onCreate(), onStart(), onDestroy()
2: Видимый процесс. Пользователь знает о приложении, запущенном в этом процессе, но не взаимодействует с ним:  
- Activity у которой вызван onPause(), но еще не вызван onStop().
- Service, который запущен через Service.startForeground(). В этом случае пользователь видит нотификацию, связанную с сервисом.
- Service, выполняющий функцию, о которой пользователь осведомлен. Например input method service.
3: Background Service. Процесс с сервисом, запущенным командой startService().  
4: Закэшированный процесс. К ним относятся пустые процессы, используемые при старте приложений, и процессы, в которых все активити в onStop() состоянии.  
Система убивает процессы в порядке возрастания их приоритета для восстановления ресурсов.



# Activity

[Activity](https://d.android.com/reference/android/app/Activity)  
[Restrictions on starting activities from the background](https://d.android.com/guide/components/activities/background-starts)

**Lifecycle**  
`onCreate()` – вызывается 1 раз, когда Activity создается. Внутри него вызывается метод setContentView()  
`onStart()` – activity отрисована и видна пользователю  
`onResume()` – вызывается перед тем, как Activity станет доступна для взаимодействия с пользователем  
`onPause()` – метод симметричный onResume(), пользователь больше не может взаимодействовать с Activity  
`onStop()` – метод симметричный onStart(), вызывается, когда Activity больше не видна пользователю  
`onDestroy()` – метод симметричный onCreate(), вызывается перед тем, как Activity будет уничтожена системой

**Samples**  
1: Пользователь жмет Home - вызывается onPause() - onStop, когда пользователь откроет приложение снова вызывается onStart() - onResume().  
2: Пользователь переход на другую Activity внутри приложения методом startActivity() - вызывается onPause() - onStop, пользователь возвращается на предыдущую Activity - вызывается onStart() - onResume().  
3: Пользователь меняет ориентацию экрана - Activity пересоздается: onPause() - onStop() - onDestroy() - onCreate() - onStart() - onResume().

**Launch Modes**  
`standart` - Режим по умолчанию. Поведение Activity, установленного в этот режим, будет всегда создавать новую Activity, чтобы работать отдельно с каждым отправленным Intent. По сути, если для составления электронного письма отправлено 10 Intent-ов, должно быть запущено 10 Activity, чтобы обслуживать каждый Intent отдельно. В результате на устройстве может быть запущено неограниченное количество таких Activity  
`singleTop` - Он ведет себя почти так же, как и standard, что означает, что экземпляров singleTop Activity можно создать столько, сколько мы захотим. Единственное отличие состоит в том, что если уже есть экземпляр Activity с таким же типом наверху стека в вызывающей задаче, не будет создано никакого нового Activity, вместо этого Intent будет отправлен существующему экземпляру Activity через метод onNewIntent()  
`singleTask` - Activity с singleTask launchMode разрешено иметь только один экземпляр в системе (аля синглтон). Если в системе уже существует экземпляр Activity, вся задача, удерживающая экземпляр, будет перемещен наверх, а Intent будет предоставлен через метод onNewIntent(). В противном случае будет создано новое Activity и помещено в соответствующую задачу. Если в системе еще не было экземпляра singleTask Activity, будет создан новый, и он будет просто помещен вверх стека в той же задаче  
`singleInstance` - Этот режим очень похож на singleTask, где в системе мог существовать только один экземпляр Activity. Разница в том, что задача, которая располагает этим Activity, может иметь только одно Activity — то, у которого атрибут singleInstance. Если из этого вида Activity вызывается другое Activity, автоматически создается новое задание для размещения этого нового Activity. Аналогичным образом, если вызывается singleInstance Activity, будет создана новая задача для размещения этого Activity

**Как пережить поворот экрана?**  
При повороте экрана активити уничтожается и создается заново. Вызываются коллбэки `onPause()`, `onStop()`, `onSaveInstanceState()`, `onDestroy()` – `onCreate()`, `onStart()`, `onRestoreInstanceState()`, `onResume()`. Чтобы сохранить состояние активити, вы должны переопределить метод `onSaveInstanceState()` и положить данные в `Bundle`. При реинициализации активити, Bundle с сохраненным состоянием передается в `onCreate()` и в `onRestoreInstanceState()`. Система вызывает `onSaveInstanceState()` и `onRestoreInstanceState()` только в том случае, когда необходимо сохранить состояние, например при повороте экрана или при убийстве активити для освобождения памяти. Данные коллбэки не вызываются, если пользователь выходит из активити нажав Back или если активити убивается вызовом `finish()`. `onSaveInstanceState()` вызывается после `onStop()` на версии API ≥ 28. На API < 28 этот коллбэк вызывается перед `onStop()` и нет гарантий до или после `onPause()`. `onRestoreInstanceState()` вызывается после `onStart()`.

**Когда onDestroy вызовется без onPause и onStop?**  
finish() в onCreate()

**registerActivityLifecycleCallbacks()**  
Класс Application имеет метод registerActivityLifecycleCallbacks(), который принимают параметром интерфейс ActivityLifecycleCallbacks. Этот метод позволяет зарегистрировать коллбэк, который сообщает о вызове методов жизненного цикла всех активити в приложении. Эта функциональность бывает полезна, когда вам необходимо узнать о создании активити, принадлежащей сторонней библиотеки (нет возможности изменить код активити). Также registerActivityLifecycleCallbacks() можно использовать если вы разработчик библиотеки, в которой необходимо знать о создании активити в приложении. Для удаления коллбэка используется метод unregisterActivityLifecycleCallbacks().

**Как изменилось поведение onResume() и onPause() в Android 10?**  
В Android 10 добавлена [поддержка foldables](https://d.android.com/guide/topics/ui/foldables) и девайсов с большим экраном. В связи с этим было изменено поведение коллбэков onResume() и onPause() в режиме multi-window. В Android 9 только активити, с которой взаимодействует пользователь, находилась в состоянии resumed, а все остальные активити на экране имели состояние paused. Начиная с Android 10, все видимые активити в режиме multi-window находятся в состоянии resumed. Это поведение называется [multi-resume](https://d.android.com/guide/topics/ui/foldables#multi-resume). Активити, с которой взаимодействует пользователь, называется topmost resumed. Для того, чтобы различать resumed и topmost resumed активити, в Android 10 добавлен коллбэк onTopResumedActivityChanged(isTopResumed: Boolean). Этот метод вызывается, когда активити получает или теряет состояние topmost

**Как запустить стек из нескольких активити?**  
Для старта стека из нескольких активити используется класс [TaskStackBuilder](https://d.android.com/reference/android/app/TaskStackBuilder). После вызова метода startActivities() (см. картинку), стартует только activity3. Информация об activity1 и activity2 хранится в стеке. Когда пользователь нажимает «назад», или на activity3 вызывается метод finish(), создается и стартует activity2. Этот механизм полезен для реализации роутинга при запуске приложения через deep link
```kotlin
val taskStackBuilder = TaskStackBuilder.create(context)
    .addNextIntent(Intent(context, Activity1::class.java))
    .addNextIntent(Intent(context, Activity2::class.java))
    .addNextIntent(Intent(context, Activity3::class.java))
taskStackBuilder.startActivities()
```

[**Где хранятся данные onSaveInstanceState()?**](https://itsobes.ru/AndroidSobes/gde-khraniatsia-dannye-onsaveinstancestate/)



# Service

[**Service**](https://d.android.com/guide/components/services)  
Является базовым классом для служб Android, который может быть расширен для создания любой из них. Класс, который напрямую расширяет Service запускается в главном потоке. По этой причине он блокирует UI (если он есть) и должен использоваться только для кратковременных задач. Для более длительных задач лучше использовать другие потоки.  

[**IntentService**](https://d.android.com/reference/android/app/IntentService)  
Является подклассом Service, который обрабатывает асинхронные запросы (выраженные как «Intent») по требованию. Клиенты отправляют запросы через вызовы startService(Intent). Служба запускается по мере необходимости, по очереди обрабатывает каждую Intent с помощью рабочего потока и останавливается, когда заканчивается работа. Написание IntentServiceможет быть довольно простым; просто расширьте класс IntentService и переопределите метод onHandleIntent(Intent intent), в котором вы можете управлять всеми входящими запросами.  
[MediaBrowserServiceCompat](https://d.android.com/reference/androidx/media/MediaBrowserServiceCompat)

**Методы жизненного цикла сервиса?**  
Жизненный цикл сервиса различается для started и bound сервисов.  
Методы жизненного цикла started сервиса:  
onCreate() – вызывается, когда сервис создается системой. Для создания started сервиса используется метод startService().  
onStartCommand() – вызывается, когда сервис переходит в активное состояние. Код, который выполняет сервис, должен быть написан в этом методе.  
onDestroy() – вызывается, когда сервис уничтожается системой. Это происходит после вызова stopSelf() или stopService(). Также система может убить процесс с фоновым сервисом когда не хватает ресурсов или, начиная с Android 8.0, для ограничения фоновых работы.  
Методы жизненного цикла bound сервиса:  
onCreate() – вызывается когда первый клиент присоединяется к сервису вызовом bindService() с флагом BIND_AUTO_CREATE.  
onBind() – вызывается системой, когда первый клиент присоединяется к сервису вызовом метода bindService(). После вызова этого метода bound сервис переходит в активное состояние.  
onUnbind() – вызывается системой, когда все клиенты отсоединились от сервиса вызовом метода unbindService().  
onDestroy() – вызывается после onUnbind(), перед тем как система уничтожит сервис.  
Сервис может быть одновременно started и bound. В этом случае вызываются все методы жизненного цикла обоих типов сервисов. onDestroy() у такого сервиса вызывается когда все клиенты отсоединены и сервис остановлен вызовом метода stopSelf() или stopService(). Если же все клиенты отсоединяются, но сервис не остановлен, то вызывается метод onUnbind() и сервис продолжает работать. onUnbind() возвращает boolean. Если вернуть true, то при присоединении первого клиента после onUnbind() вызывается метод onRebind(), иначе вызывается onBind().

**В каком потоке работает сервис? В главном или фоновом?**  
Service по умолчанию работает в главном потоке, в андроиде это UI thread. На этот вопрос часто отвечают неправильно, потому что путают понятия фоновой задачи ([background task](https://d.android.com/training/best-background)) и фонового потока ([background thread](https://d.android.com/guide/components/processes-and-threads#WorkerThreads)). Андроид приложение может работать в фоновом режиме. Это значит, что пользователь не видит UI компоненты приложения, а активити на верхушке бэкстека находится в stopped состоянии. Для выполнения асинхронной операции в сервисе можно использовать [multithreading api](https://d.android.com/training/multiple-threads) андроида. Для выполнения всего кода сервиса асинхронно используется специальный вид сервиса, JobIntentService, который по умолчанию работает в фоновом потоке.

**Что такое Background и Foreground Service?**  
Любой сервис, не зависимо от того Started или Bound, по умолчанию Background. Это значит, что сервис работает как фоновая задача (не путать с фоновым потоком), не требующая взаимодействия с пользователем. Foreground Service – это сервис, о котором пользователь осведомлен. Это достигается с помощью отображения нотификации в статус-баре. Пример foreground сервиса – отображение нотификации при проигрывании музыки в приложении-плеере. Процесс в котором работает foreground сервис имеет больший приоритет, чем процесс с background сервисом. В примере с плеером foreground сервис выполняет сразу две функции: говорит системе, что этот процесс убивать не надо, т.к. пользователь взаимодействует с ним и обрабатывает нажатия на кнопки в нотификации. Запущенный сервис переводится в состояние foreground методом startForeground(int id, Notification notification), принимающим параметрами id нотификации и саму нотификацию, которая будет показана пользователю. Важно знать, что startForeground() вызывается у сервиса, который уже запущен как background сервис, например методом startService(). Для перевода foreground сервиса в состояние background используется метод stopForeground(boolean removeNotification). Этот метод не останавливает сервис (нужно вызвать stopService() или stopSelf()), но увеличивает шансы того, что система убьет процесс.

**Что такое IntentService/JobIntentService?**  
[IntentService](https://d.android.com/reference/android/app/IntentService) – это Service, который работает (выполняет код метода onHandleIntent()) в фоновом потоке. IntentService останавливается сам после завершения выполнения метода onHandleIntent(), т.е. не нужно вызывать stopSelf(). IntentService работает на одном фоновом потоке и выполняет задачи в порядке очереди. Используется когда нужно выполнить фоновую задачу (не привязанную активити) в фоновом потоке (не в UI треде). Начиная с Android 8.0 (API level 26) ОС ограничивает работу фоновых сервисов. IntentService – не исключение, поэтому если target api приложения – 26 или выше, используйте JobIntentService. JobIntentService используется для тех же целей, что и IntentService, и имеет похожий API. Для старта JobIntentService используется статический метод enqueueWork(), который использует Context.startService() для API level < 26 и JobScheduler.enqueue() для API level ≥ 26. После этого система стартует сервис и вызывает в фоновом потоке метод onHandleWork().

**Что такое и для чего нужен foreground service type?**  
В Android 10 добавили атрибут foregroundServiceType для элемента <service> в AndroidManifest. Этот атрибут дает понять системе к какой категории отнести сервис. В API level 29 существует [6 типов сервисов](https://d.android.com/about/versions/10/features#fg-service-types). Тип location влияет на список необходимых пермишенов для запроса локации. Получение локации из сервиса с типом location считается запросом из фореграунда и пермишн ACCESS_BACKGROUND_LOCATION не требуется. Остальные типы пока не имеют прямого влияния на работу приложения, но это может измениться в будущих версиях API.

**Какие ограничения связанные с фоновыми сервисами были добавлены в Android 8.0?**  
В Android 8.0 (API level 26) введены ограничения на работу с фоновыми сервисами. Эти ограничения касаются приложений с targetSdkVersion ≥ 26, но пользователь может включить ограничения для всех приложений в настройках. Начиная с Android 8.0, Фоновые сервисы работают пока пользователь взаимодействует с приложением. Система убивает все фоновые сервисы через несколько минут после того, как пользователь покидает приложение. Нельзя запустить фоновый сервис для приложения, с которым не взаимодействует пользователь. Вместо фоновых сервисов рекомендуется использовать [JobScheduler](https://d.android.com/reference/android/app/job/JobScheduler) или видимые сервисы. Чтобы запустить видимый сервис, нужно сначала запустить фоновый сервис методом startService(), а потом вызвать метод startForeground() на этом сервисе. Но, начиная с Android 8.0, нельзя запустить фоновый сервис, если пользователь не взаимодействует с приложением. Поэтому в API level 26 был добавлен метод startForegroundService(), который делает то же, что и startService(), но обещает системе, что метод startForeground() будет вызван сразу после старта сервиса. Если не вызывать startForeground(), то система убьет сервис через несколько секунд

[**AlarmManager**](https://d.android.com/reference/android/app/AlarmManager)  

[**WakeLock**](https://d.android.com/reference/android/os/PowerManager.WakeLock)  



# BroadcastReceiver

[**BroadcastReceiver**](https://d.android.com/reference/android/content/BroadcastReceiver)  
Один из четырех основных компонентов. Реализует шаблон publisher-subscriber и используется для получения сообщений системы, других компонентов приложения и сторонних приложений. События обрабатываются в методе BroadcastReceiver.onReceive(), который вызывает система. BroadcastReceiver может быть точкой входа в приложение. Ресиверы, зарегистрированные в манифесте, принимают сообщения даже если приложение не запущено. В этом случае система стартует процесс с приложением и вызывает Application.onCreate() до вызова BroadcastReceiver.onReceive(). Пример использования: регистрация ресивера для прослушивания событий изменения языка в системе. Для этого используется ACTION_LOCALE_CHANGED. Полезно, если некоторые ресурсы (например сообщения об ошибках) локализуются на бэкенде. В этом случае можно отправить запрос с новой локалью на бэк.

**What is a sticky broadcast?**  
Sticky broadcasts are used to communicate between applications. Users are not notified of these broadcasts. In the Android OS, applications are usually treated as separate users. For example: When you call registerReceiver() for that action — even with a null BroadcastReceiver — you receive the Intent that was the last broadcast for that action. In this way, you can determine the battery state without necessarily registering all future changes in the state of the battery.

**Какие ограничения на BroadcastReceiver были введены в Android 8.0?**  
Если ресивер зарегистрирован в андроид манифесте, приложение запускается в фоне каждый раз при отправке соответствующего броадкаст события. При отправке популярных событий системы (например CONNECTIVITY_ACTION) одновременно стартует много приложений, подписанных на эти события, что в свою очередь приводит к интенсивному использованию батарейки. Ограничения на броадкасты начали вводить в Android 7, но в 8й версии они стали более строгими и общими. Ограничения касаются приложений с targetSdkVersion = 26. Неявные (implicit) броадкасты, зарегистрированные в андроид манифесте, больше не работают (кроме некоторых исключений). Неявный броадкаст – это тот, который предназначается не для конкретного приложения. Например ACTION_LOCALE_CHANGED – неявный броадкаст, т.к. отправляется при изменении языка в системных настройках и принимается всеми приложениями с интент фильтром, содержащим этот action. Ограничения не касаются Явных (explicit) броадкастов, даже если они зарегистрированы в андроид манифесте. Пример явного броадкаста: ACTION_MY_PACKAGE_REPLACED отправляется только тому приложению, которое было обновлено. Разрешается динамическая регистрация неявных броадкастов через context.registerReceiver(). Такая регистрация действует только пока запущен процесс приложения. Ограничения не действуют на неявные броадкасты, которые требуют signature permission. Начиная с Android 8, вместо прослушивания неявных броадкастов предлагается использовать JobScheduler

```kotlin
```



# ContentProvider

[Content provider basics](https://d.android.com/guide/topics/providers/content-provider-basics)  
[Calendar provider](https://developer.android.com/guide/topics/providers/calendar-provider)  
[Contacts Provider](https://developer.android.com/guide/topics/providers/contacts-provider)

[**ContentProvider**](https://d.android.com/reference/android/content/ContentProvider)  
Предоставляет контент для приложений через единый интерфейс. Пример: доступ к словарям пользователя, хранилищу, контактам, календарям



# Permissions

[RequiresPermission](https://d.android.com/reference/androidx/annotation/RequiresPermission)  
[Request location permissions](https://d.android.com/training/location/permissions)



# Fragment

[**Fragment**](https://d.android.com/reference/android/app/Fragment)  
Часть UI, внутри Activity. Получить ссылку на фрагмент из activity можно через методы `findFragmentByTag()` и `findFragmentById()`

**Чем отличается tag в методах add() и addToBackStack()?**  
Tag в методе add() присваивается фрагменту. Fragment.getTag() возвращает этот тег. Тег фрагмента используется в методе findFragmentByTag(). Tag в методе addToBackStack() это на самом деле не tag, а name. Имя транзакции, которое присваивается объекту BackStackEntry и возвращается методом getName().

**setRetainInstance()**  
Метод setRetainInstance() принимает boolean параметр. По умолчанию значение retainInstance фрагмента – false. Если retainInstance выставлен в true, то фрагмент переживает пересоздание хост-активити, например при повороте экрана. Когда активити пересоздается, фрагмент с retainInstance=true отсоединяется от старой активити и присоединяется к новой. Поэтому при пересоздании активити у фрагмента не вызываются методы onDestroy() и onCreate(), но вызываются onDetach(), onAttach() и onActivityCreated(). setRetainInstance() может быть использован только на фрагментах, не добавленных в backstack.

**Activity State Loss Exception? Для чего нужен commitAllowingStateLoss()?**  
Это исключение вида: IllegalStateException: Can not perform this action after onSaveInstanceState with MyFragment. Генерируется, когда метод FragmentTransaction.commit() вызывается после Activity.onSaveInstanceState(). Когда пользователь уходит с активити, состояние сохраняется на случай, если активити будет уничтожена системой. Сохранение состояния происходит в методе onSaveInstanceState(). Если транзакция применяется после сохранения состояния, то транзакция не может быть сохранена и система бросает исключение. Метод commitAllowingStateLoss() делает то же, что и метод commit(), но говорит системе, что мы готовы к потере состояния и исключение бросать не нужно. Использование commitAllowingStateLoss() приводит к ситуациям такого вида: Пользователь возвращается на активити, которая была уничтожена системой. Пользователь ожидает увидеть UI, который отображался перед тем как он покинул активити, но транзакция с добавлением или удалением фрагмента не сохранилась и пользователь видит пустой экран или активити в неверном состоянии. Хорошей практикой считается использование commit(), а не commitAllowingStateLoss(). Если вы получаете репорты о state loss крэшах, пробуйте решить корень проблемы. Для этого не вызывайте commit() в onPause() или следующих после него методах. Тема Activity State Loss хорошо раскрывается в [этом посте](https://www.androiddesignpatterns.com/2013/08/fragment-transaction-commit-state-loss.html).

**Lifecycle**  
`onAttach()` - Когда фрагмент добавляется в FragmentManager и прикрепляется к Activity  
`onCreate()` - Когда фрагмент создается. Этот метод вызывается после вызова соответствующего метода `onCreate()` у Activity  
`onCreateView()` - Создается иерархия view. В этом методе можно установить, какой именно UI будет использовать фрагмент  
`onViewCreated()` - Вызывается после создания представления фрагмента  
`onAcyivityCreated()` - Вызывается после того, как отрабатывает метод Activity.onCreate()  
`onViewStateRestored()` - Вызывается, когда состояние иерархии View восстановлено  
`onStart()` - Вызывается, когда фрагмент становится видимым пользователю  
`onResume()` - Вызывается, когда фрагмент становится активным для взаимодействия с пользователем  
`onPause()` - Фрагмент остается видимым, но с ним уже нельзя взаимодействовать  
`onStop()` - Фрагмент становится не видим пользователю  
`onDestroyView()` - Метод, в котором фрагмент очищает ресурсы, связанные с иерархией View  
`onDestroy()` - Вызывается перед тем, как фрагмент будет уничтожен системой  
`onDetach()` - Вызывается перед тем, как фрагмент будет отсоединен от активити

**FragmentManager**  
Класс, отвечающий за работу с фрагментами: добавление, удаление, замена, back stack

**commit()**  
Асинхронный метод, транзакция добавляется в очередь главного потока и выполняется при первой возможности. Если вызвать executePendingTransactions() после метода commit(), то транзакция станет синхронной

**commitNow()**  
Синхронный метод

**commitAllowingStateLoss()**  
Работает как commit() + мы говорим системе, что готовы к потере состояния и исключение бросать не нужно



# Sensor

[**Sensor**](https://d.android.com/reference/android/hardware/Sensor)  
Предоставляет методы для определения возможностей, которые доступны конкретному датчику

[**SensorManager**](https://d.android.com/reference/android/hardware/SensorManager)  
Предоставляет методы регистрации активности с датчиков и их калибровки

[**SensorEvent**](https://d.android.com/reference/android/hardware/SensorEvent)  
Предоставляет необработанные данные датчика, включая информацию о точности

[**SensorEventListener**](https://d.android.com/reference/android/hardware/SensorEventListener)  
Интерфейс, который определяет методы обратного вызова, которые будут получать уведомления о событиях датчика



# SharedPreferences

[**SharedPreferences**](https://d.android.com/reference/android/content/SharedPreferences)  
Интерфейс для доступа к настройкам и их изменения

**commit()**  
Синхронно записывает настройки в хранилище. Когда 2 редактора одновременно изменяют настройки, побеждает тот, который последним вызвал фиксацию

**apply()**  
Асинхронно записывает изменения на диск и не уведомляет об ошибках. Если другой редактор в этом SharedPreference выполняет commit(), в то время как apply() еще не завершен - commit() будет блокироваться до тех пор, пока все асинхронные фиксации не будут завершены



# Notifications

[**Notification Channel**](https://d.android.com/training/notify-user/channels)  
Начиная с Android 8.0 (API level 26) для каждого уведомления необходимо указывать канал. Пользователь может управлять визуальным и звуковым поведением, которое будет применяться ко всем уведомлениям в канале. Например, разные каналы в приложении часы для будильников, таймеров, секундомеров

```kotlin
```



# Bundle

[**Bundle**](https://d.android.com/reference/android/os/Bundle)  

Указывать параметр capacity для лучшего перфоманса

**В чем разница между Bundle и Intent?**  
Bundle – это класс, реализующий ассоциативный массив, т.е. хранящий пары ключ-значение. Имеет get() и put() методы для примитивов, строк и объектов, которые реализуют интерфейсы [Parcelable](https://d.android.com/reference/android/os/Parcelable) и [Serializable](https://d.android.com/reference/java/io/Serializable). Bundle используется для передачи данных между базовыми компонентами. Также рекомендуется использовать Bundle для передачи данных между процессами, потому что Bundle оптимизирован под маршалинг/демаршалинг.  
Intent описывает операцию к исполнению. Интенты используются при старте базовых компонент, например startActivity(intent: Intent) и startService(intent: Intent). Intent так же как и Bundle имеет get() и put() методы и используется для передачи данных. Но Intent не реализует ассоциативный массив, а лишь предоставляет интерфейс. Intent имеет внутри объект Bundle, куда делегируются переданные пары и уже Bundle используется для хранения и передачи данных.



# Animations

[**ValueAnimator**](https://d.android.com/reference/android/animation/ValueAnimator)  

[**ObjectAnimator**](https://d.android.com/reference/android/animation/ObjectAnimator)  



# Drawable

[**Drawable**](https://d.android.com/reference/android/graphics/drawable/Drawable)  
Общая абстракция для чего-то, что можно нарисовать. Чаще всего - тип ресурса. В отличие от View не имеет возможностей получать события и взаимодецствовать с пользователем



# Testing

**UnitTest**  

**AndroidTest**  

Проверка не включены ли тестовые зависимости в релизную сборку
```script
./gradlew :app:dependencies --configuration releaseRuntimeClasspath | grep -e test -e junit
```

Kotest  
JUnit  
Robolectric  
Espresso



# Window

**Window**  
Это абстрактный класс, который не является наследником Activity, Fragment или View. Класс Window контролирует что и как рисуется на экране. Активити имеет один инстанс Window, который можно получить методом getWindow(). Window, в свою очередь, имеет объект Surface и единственную иерархию View. Android-приложение использует WindowManager для создания объектов типа Window и Surface, на котором рисуется контент Window. Когда UI должен обновиться, на объекте Surface вызывается метод lockCanvas(), который возвращает объект типа Canvas. Canvas передается вниз по иерархии View, ассоциированной с Window, и каждая view рисует себя на канвасе.



# AppWidget

**Ограничения у виджетов?**  
Виджеты ограничены по жестам, которые они могут обрабатывать. Доступны только touch и вертикальный swipe. Виджеты поддерживают только следующие лэйауты: FrameLayout, LinearLayout, RelativeLayout, GridLayout. Набор view тоже ограничен (полный список в документации).
Причина этого в том, что лэйауты виджетов основаны на RemoteViews.

**Что такое RemoteViewsService?**  
RemoteViewsService используется для создания виджетов (App Widget), которые отображают коллекции элементов. Доступ к данным, которые виджет показывает в виде коллекции, предоставляется через ContentProvider. В качестве адаптера выступает класс, реализующий интерфейс RemoteViewsFactory. Этот класс является прослойкой между данными в ContentProvider и UI-коллекцией. В качестве элементов коллекции выступают объекты RemoteViews. RemoteViewsService – это сервис, который который связывает виджет с определенной реализацией RemoteViewsFactory. Для создания виджета с коллекцией необходимо реализовать интерфейс RemoteViewsFactory и абстрактный класс RemoteViewsService.

|Lifecycle Method|Summary|
|:---|:---|
|`onEnabled()`|Вызывается, когда пользователь добавляет на home screen первый инстанс виджета. При добавлении новых инстансов того же типа, onEnabled() вызываться не будет. В этом методе следует выполнять общие для всех инстансов виджета операции инициализации.|
|`onUpdate()`|Вызывается при добавлении инстанса виджета. Также вызывается периодически через интервал времени, который был задан в AppWidgetProviderInfo. Этот метод используется для инициализации и обновления состояния.|
|`onAppWidgetOptionsChanged()`|Вызывается при добавлении и при изменении размера.|
|`onDeleted()`|Вызывается при удалении инстанса виджета.|
|`onDisabled()`|Вызывается при удалении всех инстансов виджета. В этом методе следует освобождать ресурсы, созданные при инициализации в методе onEnabled().|



# Collections

[**ArrayMap**](https://d.android.com/reference/android/util/ArrayMap)  
Коллекция, предназначенная для более эффективного использования памяти, чем традиционная HashMap
```kotlin
val people: ArrayMap<Int, String> = arrayMapOf(1 to "Tom", 2 to "Sam", 3 to "Bob")
```

[**ArraySet**](https://d.android.com/reference/android/util/ArraySet)  
Универсальная структура данных, для более эффективного использования памяти, чем традиционный HashSet.
```kotlin
val people: ArraySet<String> = arraySetOf("Tom", "Sam", "Bob")
```

[**ConcurrentHashMap**](https://d.android.com/reference/java/util/concurrent/ConcurrentHashMap)  
```kotlin
```

[**CopyOnWriteArrayList**](https://d.android.com/reference/java/util/concurrent/CopyOnWriteArrayList)  
```kotlin
```



# Concurrency

[Thread Annotations](https://developer.android.com/studio/write/annotations#thread-annotations)  

Thread safe (потокобезопасный) - может быть безопасно вызван из любого потока

**Main Thread**  

**Worker Thread**  

**Message**  

**MessageQueue**  

**Handler**  

**Looper**  
Приложения в Android запускаются в виртуальной машине, использующей Java Runtime. В Java вся работа выполняется в потоках. Поток заканчивает работу, когда отрабатывает метод run(). В Android главный (UI) поток не всегда занят выполнением какой-либо задачи и часто находится в ожидании действий пользователя или событий системы. Для реализации такого поведения в Android используются три сущности, которые работают вместе: Looper, MessageQueue и Handler. Looper запускает цикл обработки сообщений, связанный с потоком. Поток работает, пока связанный с ним лупер не будет остановлен. Для создания лупера, вызывается статический метод Looper.prepare(). Созданный лупер будет связан с потоком, в котором вызван этот метод. Для старта лупера используется статический метод Looper.loop(). Между вызовами методов prepare() и loop() обычно создается Handler, который будет обрабатывать сообщения, приходящие в MessageQueue лупера. Для остановки лупера используется метод quit() или quitSafely(). Разница между этими методами в том, что quit() останавливает лупер незамедлительно, а quitSafely() завершает обработку сообщений, которые уже добавлены в очередь. Эти методы не статические и вызываются на инстансе класса Looper. Получить лупер текущего потока можно статическим методом Looper.myLooper(). Лупер UI потока можно получить методом Looper.getMainLooper().

**HandlerThread**  
HandlerThread – это наследник класса Thread, который создан для облегчения работы с лупером. При старте потока HandlerThread, looper инициализируется методом Looper.prepare() и вызывается HandlerThread.onLooperPrepared(). Этот метод можно переопределить в наследнике класса HandlerThread и использовать для выполнения подготовки перед зацикливанием лупера. По-умолчанию onLooperPrepared() имеет пустую реализацию. После onLooperPrepared() HandlerThread вызывает looper.loop(). Метод HandlerThread.getThreadHandler() возвращает объект Handler, который создается на связанном с тредом лупере. Также HandlerThread имеет методы quit() и quitSafe(), которые делегируют вызовы на соответствующие методы класса Looper.

**Какие данные можно передать через MessageQueue?**  
Looper и handler работают с очередью сообщений. Эта очередь реализована классом MessageQueue. MessageQueue не имеет публичных методов для работы с сообщениями. Работа с очередью выполняется через методы класса Handler. MessageQueue хранит объекты класса Message. В объекте message можно передать Bundle, который добавляется и получается методами setData() и getData(). Помимо data-bundle в message есть два публичных поля типа int: arg1 и arg2, а также публичное поле obj типа Object. Эти поля используются в тех случаях, когда нужно передать целочисленное значение или произвольный объект, и нет необходимости создавать bundle. Также класс Message имеет публичное целочисленное поле what, которое по смыслу подобно параметру requestCode в методе startActivityForResult() и используется для определения о чем это сообщение. Класс Message имеет публичный конструктор, но вместо него рекомендуется использовать статические методы Message.obtain() или Handler.obtainMessage(). Методы obtain возвращают message из пула объектов. После обработки сообщения нужно вызвать метод Message.recycler(), для освобождения связанных ресурсов и возвращения объекта message в пул. Помимо объектов с данными в message можно задать callback типа Runnable, который будет вызван хэндлером после обработки сообщения. Для этого сообщение создается методом Message.obtain(handler: Handler, callback: Runnable).



# Parcelable

**Parcelable**  
Parcelable – это интерфейс, который совместно с классом Parcel реализует механизм сериализации в Android. Если класс реализует интерфейс Parcelable, поля класса сериализуются в методе writeToParcel(). Также parcelable класс обязан иметь статическое ненулевое поле, названное CREATOR типа Creator<T>. Интерфейс Creator<T> имеет два метода createFromParcel(parcel: Parcel): T и newArray(size: Int): Array<T>. Эти методы обратные writeToParcel() и используются для чтения данных из Parcel и создания объекта. Объект Parcelable записывается в контейнер Parcel, который имеет метод marshall(): Array<Byte> для представления объекта в виде массива байтов. Parcel предназначен для передачи данных при межпроцессорной коммуникации. При изменении структуры объекта или реализации метода writeToParcel() байтовое представление, которое возвращается методом marshall(), будет изменено. Поэтому строго не рекомендуется записывать его в персистентное хранилище.

**Что быстрее parcelable или serializable?**  
Быстрее Serializable. Существует расхожее мнение, что Serializable медленнее, чем Parcelable. Serializable использует рефлекшн и создает много дополнительных объектов, а в Parcelable разработчик сам указывает какие объекты сериализовать. Исходя из этого умозаключения, рекомендуется всегда использовать Parcelable. Но на самом деле такое сравнение Serializable и Parcelable не совсем честное. Дело в том, что в Serializable тоже есть режим «ручного управления». Чтобы не использовать рефлекшн и задать сериализуемые поля вручную, нужно использовать методы writeObject() и readObject() в serializable-классе. В этом случае Serializable работает быстрее, чем Parcelable



***



**В чем разница между Doze Mode и App Standby?**  
Doze и App Standby введены в Android 6.0 (API level 23). Это функции ОС, которые ограничивают работу приложений в бэкграунде для сохранения заряда батарейки. Основная разница в том, что Doze Mode – это режим операционной системы, который применяется на все установленные приложения, а App Standby – это состояние конкретного приложения. Система входит в Doze Mode, когда девайс не используется и не стоит на зарядке. Система периодически выходит из Doze для выполнения отложенных фоновых задач. Приложение, которое находится в фоне определенный период времени, входит в режим App Standby. Когда девайс ставится на зарядку все приложения выходят из состояния Standby