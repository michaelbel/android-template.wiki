[Data and file storage overview](https://d.android.com/training/data-storage)  
[Optimize for Doze and App Standby](https://d.android.com/training/monitoring-device-state/doze-standby)  
[Monitor the Battery Level and Charging State](https://d.android.com/training/monitoring-device-state/battery-monitoring)  
[Monitor connectivity status and connection metering](https://d.android.com/training/monitoring-device-state/connectivity-status-type)  
[Determine and monitor the docking state and type](https://d.android.com/training/monitoring-device-state/docking-monitoring)

**В чем разница между Doze Mode и App Standby?**  
Doze и App Standby введены в Android 6.0 (API level 23). Это функции ОС, которые ограничивают работу приложений в бэкграунде для сохранения заряда батарейки. Основная разница в том, что Doze Mode – это режим операционной системы, который применяется на все установленные приложения, а App Standby – это состояние конкретного приложения. Система входит в Doze Mode, когда девайс не используется и не стоит на зарядке. Система периодически выходит из Doze для выполнения отложенных фоновых задач. Приложение, которое находится в фоне определенный период времени, входит в режим App Standby. Когда девайс ставится на зарядку все приложения выходят из состояния Standby.

# Components
[Activity](https://d.android.com/reference/android/app/Activity) — представляет UI и функциональность, видимыe пользователю.  
[Service](https://d.android.com/guide/components/services) — используется для выполнения долгих операций, которые не требуют взаимодействия с пользователем.  
[BroadcastReceiver](https://d.android.com/reference/android/content/BroadcastReceiver) — принимает и обрабатывает события, отправляемые внутри приложения или из других приложений.  
[ContentProvider](https://d.android.com/reference/android/content/ContentProvider) — используется для обмена данными с другими приложениями.

# Manifest
[App Manifest Overview](https://d.android.com/guide/topics/manifest/manifest-intro)  

**Android Manifest** — важный факл в корне проекта, который описывает информацию о приложении для инструментов сборки, операционной системы и Google Play.

**Может ли AndroidManifest содержать несколько main activity?**  
Под main activity понимается активити, у которой intent-filter содержит ACTION_MAIN и CATEGORY_LAUNCHER. В AndroidManifest можно добавить несколько main activity. Для каждой активити появится иконка в меню приложений. По-умолчанию будет использоваться иконка и имя приложения, заданные в атрибутах icon и label элемента application в манифесте. Эти атрибуты можно переопределить в элементе activity. Этот механизм может быть полезен для библиотек, которые используются в debug/testing билдах. Так библиотека leakcanary добавляет иконку для запуска своей активити из меню приложений.

# Intent
[Intent](https://developer.android.com/reference/android/content/Intent)  
[Intents and Intent Filters](https://d.android.com/guide/components/intents-filters)  
[PendingIntent](https://d.android.com/reference/android/app/PendingIntent)  
[Habr: Все о PendingIntents](https://habr.com/ru/company/otus/blog/560492)

**Intent**  
Абстрактное описание выполняемой операции.  

**PendingIntent**  
Описание намерения и целевого действия, которое нужно выполнить с ним. Предоставляя PendingIntent другому приложению, вы предоставляете ему право выполнять указанную вами операцию, как если бы это другое приложение было вами. При создании в PendingIntent записывается информация о желаемом интенте и о том, какой компонент будет запущен. Объекты PendingIntent переживают остановку процесса, поэтому система может использовать PendingIntent для старта приложения. Пример использования PendingIntent – создание уведомления. Метод `NotificationCompat.Builder.setContentIntent()` принимает PendingIntent, который выполняется, когда пользователь кликает на нотификацию.

**Назовите три основных применения интентов**
1. Запустить активити. Intent передается в метод startActivity() явно, либо разрешается с помощью механизма Intent Resolution.
2. Запустить сервис. Можно запустить сервис для выполнения единичной операции, передав Intent в startService().
3. Доставить броадкаст. Для отправки броадкаст-ивента в другие приложения интент передается в sendBroadcast(), sendOrderedBroadcast(), или sendStickyBroadcast().

|Intent Type|Summary|
|:---|:---|
|Explicit intents|Явный интент. Точно знаем, что хотим запустить, например activity или service.|
|Implicit intents|Неявный интент. Мы объявляем действие, например, поделиться ссылкой и система Android определит какие компоненты зарегистрированы для обработки этого действия.|

# Context
[Context](https://d.android.com/reference/android/content/Context)

**Чем отличается Activity Context от Application Context.**  
Оба они являются экземплярами Context, но экземпляр приложения привязан к жизненному циклу приложения, а экземпляр Activity привязан к жизненному циклу Activity. Таким образом, они имеют доступ к разной информации о среде приложения.

**Что такое утечка context?**  
Утечка activity и context — одно и то же, т.к. класс Activity – наследник класса Context. Memory leak в Java – это ситуация, когда объект больше не используется, но сборщик мусора не может удалить объект из памяти, потому что на него ссылаются другие объекты. Об утечке активити говорят, когда у активити вызван метод onDestroy(), но на активити все еще есть внешние ссылки. Например сохранение Activity Context в статическую переменную приводит к утечке. Activity – тяжелый объект, занимающий относительно много места в памяти, поэтому утечка объектов Activity – большая проблема для Android приложения. Частые утечки активити могут привести к OutOfMemoryError и крэшу приложения.

# Application
**Может ли приложение быть запущено в нескольких процессах?**  
Короткий ответ – Да. Но для начала давайте разберемся чем процесс отличается от потока. Процесс – это сущность на уровне ОС. Каждая программа может быть запущена в одном или нескольких процессах. Поток – это сущность на уровне Runtime Environment. Программа может выполняться в нескольких процессах. В каждом из процессов может быть создано несколько потоков (Java Threads). Вернемся к андроиду. В предыдущем посте мы рассмотрели базовые компоненты и узнали, что каждый из компонентов может быть точкой входа в приложение. По умолчанию компоненты приложения работают в дефолтном процессе, но каждый из компонентов <activity>, <service>, <receiver>, <provider> может иметь поле android:process=”<name>” в андроид манифесте. Кастомное значение этого поля явно говорит системе в каком процессе будет работать компонент. Важно: При старте нового процесса создается инстанс приложения и снова вызывается Application.onCreate(). Если в этом методе вы инициализируете модули или библиотеки, которые используются только в главном процессе, то не забывайте проверять, в каком процессе вы находитесь в момент инициализации.

**Приоритеты процессов**  
1. Видимый активный процесс (Foreground process). В этом процессе работает приложение, с которым взаимодействует пользователь. Процесс находится в этом состоянии в следующих случаях:
- Activity, у которой вызван onResume(), но еще не вызван onPause()
- Во время выполнения BroadcastReceiver.onReceive()
- Запущен Service и выполняется один из колбэков: onCreate(), onStart(), onDestroy()
2. Видимый процесс. Пользователь знает о приложении, запущенном в этом процессе, но не взаимодействует с ним:
- Activity у которой вызван onPause(), но еще не вызван onStop().
- Service, который запущен через Service.startForeground(). В этом случае пользователь видит нотификацию, связанную с сервисом.
- Service, выполняющий функцию, о которой пользователь осведомлен. Например input method service.
3. Background Service. Процесс с сервисом, запущенным командой startService().
4. Закэшированный процесс. К ним относятся пустые процессы, используемые при старте приложений, и процессы, в которых все активити в onStop() состоянии.  
Система убивает процессы в порядке возрастания их приоритета для восстановления ресурсов.

# Activity
[Activity](https://d.android.com/reference/android/app/Activity)  
[OnBackPressedDispatcher](https://d.android.com/reference/androidx/activity/OnBackPressedDispatcher)

|Lifecycle Method|Summary|
|:---|:---|
|`onCreate()`|Вызывается только 1 раз, когда Activity создается. Внутри него вызывается метод setContentView().|
|`onStart()`|Activity отрисована и видна пользователю.|
|`onResume()`|Вызывается перед тем, как Activity станет доступна для взаимодействия с пользователем.|
|`onPause()`|Метод симметричный onResume(), пользователь больше не может взаимодействовать с Activity.|
|`onStop()`|Метод симметричный onStart(), вызывается, когда Activity больше не видна пользователю.|
|`onDestroy()`|Метод симметричный onCreate(), вызывается перед тем, как Activity будет уничтожена системой.|

**Samples**
1. Пользователь жмет Home - вызывается onPause() - onStop, когда пользователь откроет приложение снова вызывается onStart() - onResume().
2. Пользователь переход на другую Activity внутри приложения методом startActivity() - вызывается onPause() - onStop, пользователь возвращается на предыдущую Activity - вызывается onStart() - onResume().
3. Пользователь меняет ориентацию экрана - Activity пересоздается: onPause() - onStop() - onDestroy() - onCreate() - onStart() - onResume().

|Launch Mode|Summary|
|:---|:---|
|standart|Режим по умолчанию. Поведение Activity, установленного в этот режим, будет всегда создавать новую Activity, чтобы работать отдельно с каждым отправленным Intent. По сути, если для составления электронного письма отправлено 10 Intent-ов, должно быть запущено 10 Activity, чтобы обслуживать каждый Intent отдельно. В результате на устройстве может быть запущено неограниченное количество таких Activity.|
|singleTop|Он ведет себя почти так же, как и standard, что означает, что экземпляров singleTop Activity можно создать столько, сколько мы захотим. Единственное отличие состоит в том, что если уже есть экземпляр Activity с таким же типом наверху стека в вызывающей задаче, не будет создано никакого нового Activity, вместо этого Intent будет отправлен существующему экземпляру Activity через метод onNewIntent()|
|singleTask|Activity с singleTask launchMode разрешено иметь только один экземпляр в системе (аля синглтон). Если в системе уже существует экземпляр Activity, вся задача, удерживающая экземпляр, будет перемещен наверх, а Intent будет предоставлен через метод onNewIntent(). В противном случае будет создано новое Activity и помещено в соответствующую задачу. Если в системе еще не было экземпляра singleTask Activity, будет создан новый, и он будет просто помещен вверх стека в той же задаче.|
|singleInstance|Этот режим очень похож на singleTask, где в системе мог существовать только один экземпляр Activity. Разница в том, что задача, которая располагает этим Activity, может иметь только одно Activity — то, у которого атрибут singleInstance. Если из этого вида Activity вызывается другое Activity, автоматически создается новое задание для размещения этого нового Activity. Аналогичным образом, если вызывается singleInstance Activity, будет создана новая задача для размещения этого Activity.|

**Как пережить поворот экрана?**  
При повороте экрана активити уничтожается и создается заново. Вызываются коллбэки `onPause()`, `onStop()`, `onSaveInstanceState()`, `onDestroy()` – `onCreate()`, `onStart()`, `onRestoreInstanceState()`, `onResume()`. Чтобы сохранить состояние активити, вы должны переопределить метод `onSaveInstanceState()` и положить данные в `Bundle`. При реинициализации активити, Bundle с сохраненным состоянием передается в `onCreate()` и в `onRestoreInstanceState()`. Система вызывает `onSaveInstanceState()` и `onRestoreInstanceState()` только в том случае, когда необходимо сохранить состояние, например при повороте экрана или при убийстве активити для освобождения памяти. Данные коллбэки не вызываются, если пользователь выходит из активити нажав Back или если активити убивается вызовом `finish()`. `onSaveInstanceState()` вызывается после `onStop()` на версии API ≥ 28. На API < 28 этот коллбэк вызывается перед `onStop()` и нет гарантий до или после `onPause()`. `onRestoreInstanceState()` вызывается после `onStart()`.

**В каком случае onDestroy вызовется без onPause и onStop?**  
Такое может произойти в единственном случае, когда метод finish() использован в коллбэке активити onCreate(). Всё дело в том, что onStop и onPause – коллбэки завершающих фаз для onStart и onResume соответственно. На момент вызова onCreate() эти фазы еще не случились.

**Нужно ли думать о сохранении состояния, если приложение поддерживает только портретную ориентацию?**  
Да. Поворот экрана – это частный случай Configuration Changes. Другой пример – изменение языка системы. Кроме того система может уничтожить активити, чтобы использовать занятые ей ресурсы. В этом случае состояние сохраняется и восстанавливается при пересоздании активити.

**Как прослушивать lifecycle коллбэки всех активити в приложении?**  
Класс Application имеет метод registerActivityLifecycleCallbacks(), который принимают параметром интерфейс ActivityLifecycleCallbacks. Этот метод позволяет зарегистрировать коллбэк, который сообщает о вызове методов жизненного цикла всех активити в приложении. Эта функциональность бывает полезна, когда вам необходимо узнать о создании активити, принадлежащей сторонней библиотеки (нет возможности изменить код активити). Также registerActivityLifecycleCallbacks() можно использовать если вы разработчик библиотеки, в которой необходимо знать о создании активити в приложении. Для удаления коллбэка используется метод unregisterActivityLifecycleCallbacks().

**Как изменилось поведение onResume() и onPause() в Android 10?**  
В Android 10 добавлена [поддержка foldables](https://d.android.com/guide/topics/ui/foldables) и девайсов с большим экраном. В связи с этим было изменено поведение коллбэков onResume() и onPause() в режиме multi-window. В Android 9 только активити, с которой взаимодействует пользователь, находилась в состоянии resumed, а все остальные активити на экране имели состояние paused. Начиная с Android 10, все видимые активити в режиме multi-window находятся в состоянии resumed. Это поведение называется [multi-resume](https://d.android.com/guide/topics/ui/foldables#multi-resume). Активити, с которой взаимодействует пользователь, называется topmost resumed. Для того, чтобы различать resumed и topmost resumed активити, в Android 10 добавлен коллбэк onTopResumedActivityChanged(isTopResumed: Boolean). Этот метод вызывается, когда активити получает или теряет состояние topmost.

**Какие ограничения на старт активити введены в Android 10?**  
В Android 10 введены [ограничения](https://d.android.com/guide/components/activities/background-starts) на старт активити из бэкграунда. Эти ограничения уменьшают случаи прерывания UX без активного действия со стороны пользователя. Вместо старта активити из бэкграунда предлагается использовать нотификации. Этот способ взаимодействия дает пользователю больше контроля над тем, какие приложения и когда запускаются. В случае со стартом активити приложение с foreground-сервисом рассматривается как работающее в бэкграунде. Чтобы приложение считалось запущенным в foreground, оно должно иметь активити в состоянии started. Помимо этого правила, существует [ряд исключений](https://d.android.com/guide/components/activities/background-starts#exceptions).

**Как запустить стек из нескольких активити?**  
Для старта стека из нескольких активити используется класс [TaskStackBuilder](https://d.android.com/reference/android/app/TaskStackBuilder). После вызова метода startActivities() (см. картинку), стартует только activity3. Информация об activity1 и activity2 хранится в стеке. Когда пользователь нажимает «назад», или на activity3 вызывается метод finish(), создается и стартует activity2. Этот механизм полезен для реализации роутинга при запуске приложения через deep link.

<img src="https://itsobes.ru/assets/AndroidSobes/149.jpg" width="400">

# Service

**Service**  
[Service](https://d.android.com/guide/components/services) — является базовым классом для служб Android, который может быть расширен для создания любой из них. Класс, который напрямую расширяет Service запускается в основном потоке. По этой причине он блокирует UI (если он есть) и должен использоваться только для кратковременных задач. Для более длительных задач лучше использовать другие потоки.  

**IntentService**  
[IntentService](https://d.android.com/reference/android/app/IntentService) — является подклассом Service, который обрабатывает асинхронные запросы (выраженные как «Intent») по требованию. Клиенты отправляют запросы через вызовы startService(Intent). Служба запускается по мере необходимости, по очереди обрабатывает каждую Intent с помощью рабочего потока и останавливается, когда заканчивается работа. Написание IntentServiceможет быть довольно простым; просто расширьте класс IntentService и переопределите метод onHandleIntent(Intent intent), в котором вы можете управлять всеми входящими запросами.  
[MediaBrowserServiceCompat](https://d.android.com/reference/androidx/media/MediaBrowserServiceCompat)

**В каком потоке работает сервис? В главном или фоновом?**  
Service по умолчанию работает в главном потоке, в андроиде это UI thread. На этот вопрос часто отвечают неправильно, потому что путают понятия фоновой задачи ([background task](https://d.android.com/training/best-background)) и фонового потока ([background thread](https://d.android.com/guide/components/processes-and-threads#WorkerThreads)). Андроид приложение может работать в фоновом режиме. Это значит, что пользователь не видит UI компоненты приложения, а активити на верхушке бэкстека находится в stopped состоянии. Для выполнения асинхронной операции в сервисе можно использовать [multithreading api](https://d.android.com/training/multiple-threads) андроида. Для выполнения всего кода сервиса асинхронно используется специальный вид сервиса, JobIntentService, который по умолчанию работает в фоновом потоке.

**Что такое Background и Foreground Service?**  
Любой сервис, не зависимо от того Started или Bound, по умолчанию Background. Это значит, что сервис работает как фоновая задача (не путать с фоновым потоком), не требующая взаимодействия с пользователем. Foreground Service – это сервис, о котором пользователь осведомлен. Это достигается с помощью отображения нотификации в статус-баре. Пример foreground сервиса – отображение нотификации при проигрывании музыки в приложении-плеере. Процесс в котором работает foreground сервис имеет больший приоритет, чем процесс с background сервисом. В примере с плеером foreground сервис выполняет сразу две функции: говорит системе, что этот процесс убивать не надо, т.к. пользователь взаимодействует с ним и обрабатывает нажатия на кнопки в нотификации. Запущенный сервис переводится в состояние foreground методом startForeground(int id, Notification notification), принимающим параметрами id нотификации и саму нотификацию, которая будет показана пользователю. Важно знать, что startForeground() вызывается у сервиса, который уже запущен как background сервис, например методом startService(). Для перевода foreground сервиса в состояние background используется метод stopForeground(boolean removeNotification). Этот метод не останавливает сервис (нужно вызвать stopService() или stopSelf()), но увеличивает шансы того, что система убьет процесс.

**Что такое IntentService/JobIntentService?**  
[IntentService](https://d.android.com/reference/android/app/IntentService) – это Service, который работает (выполняет код метода onHandleIntent()) в фоновом потоке. IntentService останавливается сам после завершения выполнения метода onHandleIntent(), т.е. не нужно вызывать stopSelf(). IntentService работает на одном фоновом потоке и выполняет задачи в порядке очереди. Используется когда нужно выполнить фоновую задачу (не привязанную активити) в фоновом потоке (не в UI треде). Начиная с Android 8.0 (API level 26) ОС ограничивает работу фоновых сервисов. IntentService – не исключение, поэтому если target api приложения – 26 или выше, используйте JobIntentService. JobIntentService используется для тех же целей, что и IntentService, и имеет похожий API. Для старта JobIntentService используется статический метод enqueueWork(), который использует Context.startService() для API level < 26 и JobScheduler.enqueue() для API level ≥ 26. После этого система стартует сервис и вызывает в фоновом потоке метод onHandleWork().

**Что такое и для чего нужен foreground service type?**  
В Android 10 добавили атрибут foregroundServiceType для элемента <service> в AndroidManifest. Этот атрибут дает понять системе к какой категории отнести сервис. В API level 29 существует [6 типов сервисов](https://d.android.com/about/versions/10/features#fg-service-types). Тип location влияет на список необходимых пермишенов для запроса локации. Получение локации из сервиса с типом location считается запросом из фореграунда и пермишн ACCESS_BACKGROUND_LOCATION не требуется. Остальные типы пока не имеют прямого влияния на работу приложения, но это может измениться в будущих версиях API.

**Какие ограничения связанные с фоновыми сервисами были добавлены в Android 8.0?**  
В Android 8.0 (API level 26) введены ограничения на работу с фоновыми сервисами. Эти ограничения касаются приложений с targetSdkVersion ≥ 26, но пользователь может включить ограничения для всех приложений в настройках. Начиная с Android 8.0, Фоновые сервисы работают пока пользователь взаимодействует с приложением. Система убивает все фоновые сервисы через несколько минут после того, как пользователь покидает приложение. Нельзя запустить фоновый сервис для приложения, с которым не взаимодействует пользователь. Вместо фоновых сервисов рекомендуется использовать [JobScheduler](https://d.android.com/reference/android/app/job/JobScheduler) или видимые сервисы. Чтобы запустить видимый сервис, нужно сначала запустить фоновый сервис методом startService(), а потом вызвать метод startForeground() на этом сервисе. Но, начиная с Android 8.0, нельзя запустить фоновый сервис, если пользователь не взаимодействует с приложением. Поэтому в API level 26 был добавлен метод startForegroundService(), который делает то же, что и startService(), но обещает системе, что метод startForeground() будет вызван сразу после старта сервиса. Если не вызывать startForeground(), то система убьет сервис через несколько секунд.

# BroadcastReceiver
[BroadcastReceiver](https://d.android.com/reference/android/content/BroadcastReceiver)

**Что такое и для чего используется BroadcastReceiver?**  
BroadcastReceiver – один из четырех основных компонентов. Реализует шаблон publisher-subscriber и используется для получения сообщений системы, других компонентов приложения и сторонних приложений. События обрабатываются в методе BroadcastReceiver.onReceive(), который вызывает система. BroadcastReceiver может быть точкой входа в приложение. Ресиверы, зарегистрированные в манифесте, принимают сообщения даже если приложение не запущено. В этом случае система стартует процесс с приложением и вызывает Application.onCreate() до вызова BroadcastReceiver.onReceive(). Пример использования: регистрация ресивера для прослушивания событий изменения языка в системе. Для этого используется ACTION_LOCALE_CHANGED. Полезно, если некоторые ресурсы (например сообщения об ошибках) локализуются на бэкенде. В этом случае можно отправить запрос с новой локалью на бэк.

# ContentProvider

**ContentProvider**  
[ContentProvider](https://d.android.com/reference/android/content/ContentProvider)

**ContentProvider**  
Управляет доступом к структурированному набору данных. Он инкапсулирует данные и предоставляет механизмы для определения их безопасности. ContentProvider - это стандартный интерфейс, который соединяет данные в одном процессе с кодом, запущенным в другом процессе.

**Что такое и для чего используется ContentProvider?**  
ContentProvider – один из четырех компонентов андроид приложения. ContentProvider используется для предоставления доступа к хранилищу данных приложения другим приложениям. ContentProvider прописывается в андроид манифесте, как элемент <provider>. Для доступа к данным контент провайдера используется класс ContentResolver. ContentResolver предоставляет CRUD API для доступа к хранилищу данных. ContentResolver определяет к какому провайдеру направить запрос. Выбранный ContentProvider обрабатывает запрос и возвращает данные обратно резолверу. ContentResolver передает результат пользователю, вызвавшему метод.

# Permissions
[RequiresPermission](https://d.android.com/reference/androidx/annotation/RequiresPermission)

**Как изменился location permission в Android 10?**  
В Android 10 добавлена возможность запретить получение данных локации, когда приложение работает в бэкграунде. Для реализации этой функциональности в Android API v29 добавлен новый permission `ACCESS_BACKGROUND_LOCATION`, который влияет только на запросы локации в бэкграунде. Запрос локации считается сделанным не из бэкраунда, в двух случаях:
1. Активити приложения видна пользователю, т.е. находится в состоянии `started`;
2. Запущен `foreground service`, у которого атрибут `foregroundServiceType` имеет значение `location`.  

`ACCESS_BACKGROUND_LOCATION` – это runtime permission. При запросе этого разрешения пользователь видит диалог с пунктами «Allow all the time» и «Allow only while using the app». Если запрашивать только стандартные разрешения ACCESS_FINE_LOCATION или ACCESS_COARSE_LOCATION, то диалог не будет иметь опцию «Allow all the time».

# Fragment
[Fragment](https://d.android.com/reference/android/app/Fragment)  

**Как получить ссылку на фрагмент из активити?**  
Системное API предоставляет два метода для поиска и получения фрагмента внутри активити: findFragmentByTag() и findFragmentById().
* findFragmentByTag() принимает параметром тег, который передается в методе add() или replace() или в XML в элементе <fragment>. Возвращает null, если фрагмент не найден.
* findFragmentById() принимает параметром id фрагмента. Если фрагмент добавляется методом add() или replace(), то id фрагмента – это id контейнера, который передается первым параметром. В случае добавления фрагмента через XML, id задается в элементе <fragment>. findFragmentById() возвращает null, если фрагмент не найден.

**Как передать параметры в конструктор фрагмента?**  
Параметры передаются в конструктор через Bundle, с помощью метода Fragment.setArgument(Bundle). Переданный bundle может быть получен через Fragment.getArguments() в соответствующем методе жизненного цикла фрагмента. Использование пары методов setArguments/getArguments гарантирует, что при пересоздании Bundle будет сериализован/десериализован, и данные восстановятся.

**Чем отличается tag в методах add() и addToBackStack()?**  
Tag в методе add() присваивается фрагменту. Fragment.getTag() возвращает этот тег. Тег фрагмента используется в методе findFragmentByTag(). Tag в методе addToBackStack() это на самом деле не tag, а name. Имя транзакции, которое присваивается объекту BackStackEntry и возвращается методом getName().

**Для чего нужен метод Fragment.setRetainInstance()?**  
Метод setRetainInstance() принимает boolean параметр. По умолчанию значение retainInstance фрагмента – false. Если retainInstance выставлен в true, то фрагмент переживает пересоздание хост-активити, например при повороте экрана. Когда активити пересоздается, фрагмент с retainInstance=true отсоединяется от старой активити и присоединяется к новой. Поэтому при пересоздании активити у фрагмента не вызываются методы onDestroy() и onCreate(), но вызываются onDetach(), onAttach() и onActivityCreated(). setRetainInstance() может быть использован только на фрагментах, не добавленных в backstack.

**Что такое Activity State Loss Exception? Для чего нужен commitAllowingStateLoss()?**  
Под Activity State Loss Exception понимается исключение вида: IllegalStateException: Can not perform this action after onSaveInstanceState with MyFragment. Это исключение случается, когда метод FragmentTransaction.commit() вызывается после Activity.onSaveInstanceState(). Когда пользователь уходит с активити, состояние сохраняется на случай, если активити будет уничтожена системой. Сохранение состояния происходит в методе onSaveInstanceState(). Если транзакция применяется после сохранения состояния, то транзакция не может быть сохранена и система бросает исключение. Метод commitAllowingStateLoss() делает то же, что и метод commit(), но говорит системе, что мы готовы к потере состояния и исключение бросать не нужно. Использование commitAllowingStateLoss() приводит к ситуациям такого вида: Пользователь возвращается на активити, которая была уничтожена системой. Пользователь ожидает увидеть UI, который отображался перед тем как он покинул активити, но транзакция с добавлением или удалением фрагмента не сохранилась и пользователь видит пустой экран или активити в неверном состоянии. Хорошей практикой считается использование commit(), а не commitAllowingStateLoss(). Если вы получаете репорты о state loss крэшах, пробуйте решить корень проблемы. Для этого не вызывайте commit() в onPause() или следующих после него методах. Тема Activity State Loss хорошо раскрывается в [этом посте](https://www.androiddesignpatterns.com/2013/08/fragment-transaction-commit-state-loss.html).

|Lifecycle Method|Summary|
|:---|:---|
|`onAttach()`|Когда фрагмент добавляется в FragmentManager и прикрепляется к Activity.|
|`onCreate()`|Когда фрагмент создается. Этот метод вызывается после вызова соответствующего метода `onCreate()` у Activity.|
|`onCreateView()`|Создается иерархия view. В этом методе можно установить, какой именно изуальный интерфейс будет использовать фрагмент.|
|`onViewCreated()`|Вызывается после создания представления фрагмента.|
|`onAcyivityCreated()`|Вызывается после того, как отрабатывает метод Activity.onCreate().|
|`onViewStateRestored()`|Вызывается, когда состояние иерархии View восстановлено.|
|`onStart()`|Вызывается, когда фрагмент становится видимым пользователю.|
|`onResume()`|Вызывается, когда фрагмент становится активным для взаимодействия с пользователем.|
|`onPause()`|Фрагмент остается видимым, но с ним уже нельзя взаимодействовать.|
|`onStop()`|Фрагмент становится не видим пользователю.|
|`onDestroyView()`|Метод, в котором фрагмент очищает ресурсы, связанные с иерархией View.|
|`onDestroy()`|Вызывается перед тем, как фрагмент будет уничтожен системой.|
|`onDetach()`|Вызывается перед тем, как фрагмент будет отсоединен от активити.|

**FragmentManager** —  

|Method|Summary|
|:---|:---|
|`commit()`|Асинхронный метод, транзакция добавляется в очередь главного потока и выполняется при первой возможности. Если вызвать executePendingTransactions() после метода commit(), то транзакция станет синхронной.|
|`commitNow()`|Синхронный метод.|
|`commitAllowingStateLoss()`|Это метод commit() + мы говорим системе, что готовы к потере состояния и исключение бросать не нужно.|

setRetainInstance - 
addOnBackStackChangeListener - 

# Sensor
[Sensors Overview](https://d.android.com/guide/topics/sensors)

[Sensor](https://d.android.com/reference/android/hardware/Sensor) — Предоставляет методы для определения возможностей, которые доступны конкретному датчику.  
[SensorManager](https://d.android.com/reference/android/hardware/SensorManager) — Предоставляет методы регистрации активности с датчиков и их калибровки.  
[SensorEvent](https://d.android.com/reference/android/hardware/SensorEvent) — Предоставляет необработанные данные датчика, включая информацию о точности.  
[SensorEventListener](https://d.android.com/reference/android/hardware/SensorEventListener) — Интерфейс, который определяет методы обратного вызова, которые будут получать уведомления о событиях датчика.

# SharedPreferences
[SharedPreferences](https://d.android.com/reference/android/content/SharedPreferences) — интерфейс для доступа и изменения данных и настроек.  

|Method|Summary|
|:---|:---|
|`commit()`|Синхронно записывает настройки в хранилище. Когда 2 редактора одновременно изменяют настройки, побеждает тот, который последним вызвал фиксацию.|
|`apply()`|Асинхронно записывает изменения на диск и не уведомляет об ошибках. Если другой редактор в этом SharedPreference выполняет commit(), в то время как apply() еще не завершен - commit () будет блокироваться до тех пор, пока все асинхронные фиксации не будут завершены.|

# View
[Optimizing Layout Hierarchies](https://d.android.com/training/improving-layouts/optimizing-layout)  
[Custom View Components](https://d.android.com/guide/topics/ui/custom-components)  
[Creating a View Class](https://d.android.com/training/custom-views/create-view)
[View](https://d.android.com/reference/android/view/View)  
[ViewGroup](https://d.android.com/reference/android/view/ViewGroup)  
[View Binding](https://d.android.com/topic/libraries/view-binding)
[The Life Cycle of a View in Android](https://proandroiddev.com/the-life-cycle-of-a-view-in-android-6a2c4665b95e)  

**Что такое RemoteViews?**  
Класс RemoteViews описывает иерархию View, которая может отрисовываться в другом процессе. Например RemoteViews используются при создании виджета или кастомного лэйаута для нотификации. При создании объекта RemoteViews в конструктор передается id лэйаута и имя пакета, в котором этот лэйаут хранится. RemoteViews позволяет обрабатывать клик ивенты. Реализуется это не с помощью листенера, а через PendingIntent. Метод RemoteViews.setOnClickPendingIntent(viewId: Int, pendingIntent: PendingIntent) выставляет PendingIntent, который будет вызван при клике на view с соответствующим id.

**Для чего нужен метод View.forceLayout()?**  
При вызове метода requestLayout() на ViewGroup, новое измерение дочерних view не гарантируется. Вместо этого используются закэшированные значения. Метод View.forceLayout() инвалидирует закэшированные размеры view, чем провоцирует измерение, при вызове requestLayout() на родительском ViewGroup. forceLayout() не вызывает requestLayout() на view, или ее родителях. Этот метод используется только в связке с requestLayout().

**Для чего нужен метод onInterceptTouchEvent()?**  
Метод ViewGroup.onInterceptTouchEvent(e: MotionEvent) позволяет перехватить ивент во ViewGroup и не отправлять его вниз по иерархии в таргет-view. Значение, возвращаемое методом onInterceptTouchEvent(), проверяется в dispatchTouchEvent(). Если onInterceptTouchEvent() возвращает false, то dispatchTouchEvent() ищет дочернюю view для обработки ивента и передает ивент вниз по иерархии. Если onInterceptTouchEvent() возвращает true, то ивент передается на обработку текущей ViewGroup в метод onTouchEvent(). При этом ивент все также передается по иерархии до таргет-view, но MotionEvent.getAction() будет иметь значение ACTION_CANCEL.

**Основные MotionEvent Actions?**  
ACTION_DOWN – это первый action, который доставляется в таргет-view, когда пользователь дотрагивается до экрана. Чтобы получить последующие actions, таргет-view должна вернуть true в методе onTouchEvent(). Это значит, что таргет-view заинтересована в обработке ивента. Если вернуть false из onTouchEvent() для ACTION_DOWN, то ивент пойдет на обработку вверх по иерархии, а последующие ивенты не будут доставляться в таргет-view.  
ACTION_MOVE – ивенты с этим action происходят, когда пользователь перемещает палец на экране. ACTION_MOVE ивенты будут доставляться только во view, которая вернула true из onTouchEvent() для ACTION_DOWN.  
ACTION_UP – последний action в серии тач ивентов. Он также доставляется только во view, которая начала обработку.  
ACTION_CANCEL – показывает, что текущий ивент был отменен. Ивенты с ACTION_CANCEL доставляются в таргет-view, если один из родительских ViewGroup перехватил ивент в методе onInterceptTouchEvent().

|Method|Description|
|:---|:---|
|`invalidate()`|Вызывает перерисовку view. Результат вызова этого метода – асинхронный вызов `onDraw()`. Используется, когда нужно перерисовать view без изменения размеров, например, когда изменяется цвет бэкграунда.|
|`requestLayout()`|Асинхронно вызывает методы `onMesure()` и `onLayout()` на текущей view и на всех родителях.|
|`onLayout()`||
|`onDraw()`||
|`onMeasure()`||

# RecyclerView
[RecyclerView](https://d.android.com/reference/kotlin/androidx/recyclerview/widget/RecyclerView)  
[GitHub RecyclerView PrefetchViewPool](https://github.com/vivid-money/prefetchviewpool)  
[Windows 11: Добавляем поддержку клавиатуры в Android-приложение](https://habr.com/ru/company/funcorp/blog/571952)

**В чем разница между ListView и RecyclerView?**  
RecyclerView был создан как улучшенная замена ListView. В целом RecyclerView имеет более гибкий API, чем ListView, благодаря хорошему дизайну и соответствию принципу единственной ответсвенности. Основные отличия следующие:
1. `RecyclerView` переиспользует ячейки списка при скроллинге. Для реализации этой логики используется класс `ViewHolder`.
В `ListView` тоже можно реализовать адаптер с `ViewHolder`, но это необязательно и требует написания бойлерплейт кода.
2. `RecyclerView` разделяет хранение данных и логику отображения. С `RecyclerView` легко изменить лэйаут в рантайме, используя различные реализации абстрактного класса `LayoutManager`.
3. Логика отображения анимации элементов вынесена из `RecyclerView` в класс `ItemAnimator`.

|Method|Description|
|:---|:---|
|`setHasFixedSize(boolean)`|Если устанавливаем в true, то это обозначает, что никакой контент или дочерние вьюхи внутри RecyclerView не влияют на его высоту или ширину. Владея этой информацией, RecyclerView не выполнит лишние измерения.|
|`Adapter.setHasStableIds(boolean)`|Если передаём true, это сообщает RecyclerView, что нужно ориентироваться, помимо позиций, ещё и на stableId элементов. Рекомендуется использовать stableId для каждого ViewHolder — это помогает RecyclerView переиспользовать вьюхи, если меняется список.|
|`setNestedScrollingEnabled(boolean)`|Если вам не нужно, чтобы этот контейнер прокручивался внутри другого скролла, тогда передавайте false. Отключение позволяет не выполнять дополнительные вычисления для жестов.|

# ScrollView
[ScrollView](https://d.android.com/reference/android/widget/ScrollView)  
[NestedScrollView](https://d.android.com/reference/androidx/core/widget/NestedScrollView)

|Method|Description|
|:---|:---|
|`fillViewport`|Определяет, должно ли ScrollView растягивать свое содержимое для заполнения области просмотра.|

# Notifications
[Create and Manage Notification Channels](https://d.android.com/training/notify-user/channels)  

**Что такое Notification Channel?**  
Начиная с Android 8.0 (API v26) каждому уведомлению должен быть присвоен Notification Channel. Уведомления, которые создаются без Notification Channel, не отображаются пользователю. При создании объекта NotificationChannel необходимо указать id канала, имя и приоритет. Также можно задать настройки канала, такие как звук и вибрацию. Эти настройки применяются для всех уведомлений канала, но могут быть переопределены в самом уведомлении. Созданные каналы отображаются в системных сеттингах приложения. Пользователь может отключать нотификации для определенного канала, а также изменять настройки канала.

# Bundle
[Bundle](https://d.android.com/reference/android/os/Bundle)

**В чем разница между Bundle и Intent?**  
[Bundle](https://d.android.com/reference/android/os/Bundle) – это класс, реализующий ассоциативный массив, т.е. хранящий пары ключ-значение. Имеет get() и put() методы для примитивов, строк и объектов, которые реализуют интерфейсы [Parcelable](https://d.android.com/reference/android/os/Parcelable) и [Serializable](https://d.android.com/reference/java/io/Serializable). Bundle используется для передачи данных между базовыми компонентами. Также рекомендуется использовать Bundle для передачи данных между процессами, потому что Bundle оптимизирован под маршалинг/демаршалинг.  
Intent описывает операцию к исполнению. Интенты используются при старте базовых компонент, например startActivity(intent: Intent) и startService(intent: Intent). Intent так же как и Bundle имеет get() и put() методы и используется для передачи данных. Но Intent не реализует ассоциативный массив, а лишь предоставляет интерфейс. Intent имеет внутри объект Bundle, куда делегируются переданные пары и уже Bundle используется для хранения и передачи данных.

# Animations
[ValueAnimator](https://d.android.com/reference/android/animation/ValueAnimator)  
[ObjectAnimator](https://d.android.com/reference/android/animation/ObjectAnimator)

# Spannable
[Spannable](https://d.android.com/reference/android/text/Spannable)

**Что такое Spannable?**  
Spannable – это интерфейс, характеризующий текст, который имеет стилистическую разметку. Например с помощью Spannable можно создать текст, часть которого окрашена в иной цвет. Метод Spannable.setSpan() принимает произвольный объект типа Object, который используется для разметки. Этот метод не бросает исключений. Классы, которые реализуют интерфейс Spannable, должны игнорировать неподдерживаемые объекты разметки. [ForegroundColorSpan](https://d.android.com/reference/kotlin/android/text/style/ForegroundColorSpan) – один из примеров класса-разметки. Этот класс используется для изменения цвета текста.

# Drawable
[Drawable](https://d.android.com/reference/android/graphics/drawable/Drawable)  
[Drawable resources](https://d.android.com/guide/topics/resources/drawable-resource)  

**Что такое Compound Drawable?**  
Compound Drawable – это картинка drawable, который можно добавить в TextView. Часто совместные картинка и текст верстаются с помощью LinearLayout, но использование Compound Drawable более эффективно. Для добавления Compound Drawable используется метод TextView.setCompoundDrawable(left: Drawable?, top: Drawable?, right: Drawable?, bottom: Drawable?). Drawable-объект передается в соответствующий параметр, который задает положение относительно текста. В остальные параметры передается null.

# Media
[Managing Audio Focus](https://d.android.com/guide/topics/media-apps/audio-focus)

# AIDL
[Android Interface Definition Language (AIDL)](https://d.android.com/guide/components/aidl)  

**AIDL** — язык, который используется для межпроцессного взаимодействия в Андроиде. Разные процессы не имеют общего пространства памяти, поэтому данные между процессами передаются через сообщения. Интерфейс передачи данных создается на языке AIDL. AIDL поддерживает передачу объектов, реализующих `Parcelable` и `Serializable`.

# ANRs
[ANRs](https://d.android.com/topic/performance/vitals/anr)  

Application Not Responding – это системный диалог, который показывается пользователю, когда андроид-приложение зависает. Система показывает ANR-диалог если:
* Не поступает ответа на UI-событие, например нажатие на экран, в течение 5 секунд;
* BroadcastReceiver не завершил свое выполнение в течение 10 секунд.  

Частая причина возникновения ANR – это выполнение I/O операций, таких как чтение и запись в базу данных, в UI потоке.
Для избежания ANR следует выполнять любые потенциально длительные операции асинхронно в бэкграунд потоке.

# Testing
[Understanding Unit Tests for Android in 2021](https://proandroiddev.com/understanding-unit-tests-for-android-in-2021-71984f370240)

Kotest  
JUnit  
Robolectric  
Espresso

# Window
**Window** – это абстрактный класс, который не является наследником Activity, Fragment или View. Класс Window контролирует что и как рисуется на экране. Активити имеет один инстанс Window, который можно получить методом getWindow(). Window, в свою очередь, имеет объект Surface и единственную иерархию View. Android-приложение использует WindowManager для создания объектов типа Window и Surface, на котором рисуется контент Window. Когда UI должен обновиться, на объекте Surface вызывается метод lockCanvas(), который возвращает объект типа Canvas. Canvas передается вниз по иерархии View, ассоциированной с Window, и каждая view рисует себя на канвасе.

# AppWidget
[Updating your widget for Android 12](https://medium.com/androiddevelopers/updating-your-widget-for-android-12-92e7de87424c)

**Ограничения у виджетов?**  
Виджеты ограничены по жестам, которые они могут обрабатывать. Доступны только touch и вертикальный swipe. Виджеты поддерживают только следующие лэйауты: FrameLayout, LinearLayout, RelativeLayout, GridLayout. Набор view тоже ограничен (полный список в документации).
Причина этого в том, что лэйауты виджетов основаны на RemoteViews.

|Lifecycle Method|Summary|
|:---|:---|
|`onEnabled()`|Вызывается, когда пользователь добавляет на home screen первый инстанс виджета. При добавлении новых инстансов того же типа, onEnabled() вызываться не будет. В этом методе следует выполнять общие для всех инстансов виджета операции инициализации.|
|`onUpdate()`|Вызывается при добавлении инстанса виджета. Также вызывается периодически через интервал времени, который был задан в AppWidgetProviderInfo. Этот метод используется для инициализации и обновления состояния.|
|`onAppWidgetOptionsChanged()`|Вызывается при добавлении и при изменении размера.|
|`onDeleted()`|Вызывается при удалении инстанса виджета.|
|`onDisabled()`|Вызывается при удалении всех инстансов виджета. В этом методе следует освобождать ресурсы, созданные при инициализации в методе onEnabled().|

# Collections
**Что такое ArrayMap и ArraySet?**  
ArrayMap<K, V> – это хранилище общего назначения пар ключ-значение. ArrayMap реализует интерфейс Map<K, V> и добавлен в Android SDK как более эффективная по памяти замена HashMap. Реализация ArrayMap похожа на SparseArray. ArrayMap хранит отсортированный массив хэш-кодов ключей и массив объектов ключ-значение. При добавлении элемента в ArrayMap, бинарным поиском ищется место (index) в массиве, куда будет добавлен хэш-код ключа. После этого ключ добавляется в массив объектов на место index * 2, а значение на место index * 2 + 1. Для разрешения коллизий используется метод открытой адресации. В случае коллизии, для места вставки хэш-кода используется соседнее место index + 1. В HashMap для разрешения коллизий используется метод цепочек. Как и SparseArray, ArrayMap медленнее, чем HashMap, потому что ищет позицию ключа бинарным поиском, а вставка и удаление элементов требуют выполнения вставки и удаления на массивах. В отличие от большинства стандартных Java-коллекций, ArrayMap при удалении элементов сокращает массивы, используемые для хранения данных. ArraySet<E> реализует интерфейсы Collection<E> и Set<E>. Соотносится с ArrayMap также как HashSet с HashMap, т.е. в качестве ключей выступают добавляемые элементы.

# Concurrency
**Что такое Looper?**  
Приложения в Android запускаются в виртуальной машине, использующей Java Runtime. В Java вся работа выполняется в потоках. Поток заканчивает работу, когда отрабатывает метод run(). В Android главный (UI) поток не всегда занят выполнением какой-либо задачи и часто находится в ожидании действий пользователя или событий системы. Для реализации такого поведения в Android используются три сущности, которые работают вместе: Looper, MessageQueue и Handler. Looper запускает цикл обработки сообщений, связанный с потоком. Поток работает, пока связанный с ним лупер не будет остановлен. Для создания лупера, вызывается статический метод Looper.prepare(). Созданный лупер будет связан с потоком, в котором вызван этот метод. Для старта лупера используется статический метод Looper.loop(). Между вызовами методов prepare() и loop() обычно создается Handler, который будет обрабатывать сообщения, приходящие в MessageQueue лупера. Для остановки лупера используется метод quit() или quitSafely(). Разница между этими методами в том, что quit() останавливает лупер незамедлительно, а quitSafely() завершает обработку сообщений, которые уже добавлены в очередь. Эти методы не статические и вызываются на инстансе класса Looper. Получить лупер текущего потока можно статическим методом Looper.myLooper(). Лупер UI потока можно получить методом Looper.getMainLooper().

**Что такое HandlerThread?**  
HandlerThread – это наследник класса Thread, который создан для облегчения работы с лупером. При старте потока HandlerThread, looper инициализируется методом Looper.prepare() и вызывается HandlerThread.onLooperPrepared(). Этот метод можно переопределить в наследнике класса HandlerThread и использовать для выполнения подготовки перед зацикливанием лупера. По-умолчанию onLooperPrepared() имеет пустую реализацию. После onLooperPrepared() HandlerThread вызывает looper.loop(). Метод HandlerThread.getThreadHandler() возвращает объект Handler, который создается на связанном с тредом лупере. Также HandlerThread имеет методы quit() и quitSafe(), которые делегируют вызовы на соответствующие методы класса Looper.

**Какие данные можно передать через MessageQueue?**  
Looper и handler работают с очередью сообщений. Эта очередь реализована классом MessageQueue. MessageQueue не имеет публичных методов для работы с сообщениями. Работа с очередью выполняется через методы класса Handler. MessageQueue хранит объекты класса Message. В объекте message можно передать Bundle, который добавляется и получается методами setData() и getData(). Помимо data-bundle в message есть два публичных поля типа int: arg1 и arg2, а также публичное поле obj типа Object. Эти поля используются в тех случаях, когда нужно передать целочисленное значение или произвольный объект, и нет необходимости создавать bundle. Также класс Message имеет публичное целочисленное поле what, которое по смыслу подобно параметру requestCode в методе startActivityForResult() и используется для определения о чем это сообщение. Класс Message имеет публичный конструктор, но вместо него рекомендуется использовать статические методы Message.obtain() или Handler.obtainMessage(). Методы obtain возвращают message из пула объектов. После обработки сообщения нужно вызвать метод Message.recycler(), для освобождения связанных ресурсов и возвращения объекта message в пул. Помимо объектов с данными в message можно задать callback типа Runnable, который будет вызван хэндлером после обработки сообщения. Для этого сообщение создается методом Message.obtain(handler: Handler, callback: Runnable).

# Parcelable

**Что такое Parcelable?**  
Parcelable – это интерфейс, который совместно с классом Parcel реализует механизм сериализации в Android. Если класс реализует интерфейс Parcelable, поля класса сериализуются в методе writeToParcel(). Также parcelable класс обязан иметь статическое ненулевое поле, названное CREATOR типа Creator<T>. Интерфейс Creator<T> имеет два метода createFromParcel(parcel: Parcel): T и newArray(size: Int): Array<T>. Эти методы обратные writeToParcel() и используются для чтения данных из Parcel и создания объекта. Объект Parcelable записывается в контейнер Parcel, который имеет метод marshall(): Array<Byte> для представления объекта в виде массива байтов. Parcel предназначен для передачи данных при межпроцессорной коммуникации. При изменении структуры объекта или реализации метода writeToParcel() байтовое представление, которое возвращается методом marshall(), будет изменено. Поэтому строго не рекомендуется записывать его в персистентное хранилище.

**Что быстрее parcelable или serializable?**  
Быстрее Serializable. Существует расхожее мнение, что Serializable медленнее, чем Parcelable. Serializable использует рефлекшн и создает много дополнительных объектов, а в Parcelable разработчик сам указывает какие объекты сериализовать. Исходя из этого умозаключения, рекомендуется всегда использовать Parcelable. Но на самом деле такое сравнение Serializable и Parcelable не совсем честное. Дело в том, что в Serializable тоже есть режим «ручного управления». Чтобы не использовать рефлекшн и задать сериализуемые поля вручную, нужно использовать методы writeObject() и readObject() в serializable-классе. В этом случае Serializable работает быстрее, чем Parcelable.