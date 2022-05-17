[Optimize for Doze and App Standby](https://d.android.com/training/monitoring-device-state/doze-standby)

**Components**  
Activity, Service, BroadcastReceiver, ContentProvider



***



# Manifest

[**Android Manifest**](https://d.android.com/guide/topics/manifest/manifest-intro)  
Важный файл в корне проекта, который описывает информацию о приложении для инструментов сборки, операционной системы и Google Play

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



# Context

[**Context**](https://d.android.com/reference/android/content/Context)  
Божественный объект. Интерфейс к глобальной информации о среде приложения. Обеспечивает доступ к ресурсам и классам, специфичным для приложения, а также вызовы для операций на уровне приложения (запуск activity, service)

**Application context vs Activity context**  
Оба являются экземплярами Context, но application context привязан к жизненному циклу приложения, а activity context к жизненному циклу Activity. Имеют доступ к разной информации о среде приложения



# Application

[**Application**](https://d.android.com/reference/android/app/Application)  
Базовый класс для поддержания глобального состояния приложения. Создается перед любым другим классом при создании процесса приложения

[**Application.onCreate()**  
Вызывается при запуске приложения до того, как будут созданы какие-либо activities, services или receivers (за исключением ContentProvider). Реализации должны быть максимально быстрыми (например, с использованием ленивой инициализации), поскольку время, затраченное на эту функцию, напрямую влияет на производительность запуска первой activity, service или receiver

**registerActivityLifecycleCallbacks()**  
Метод, позволяющий зарегистрировать коллбэк, сообщающий о вызове методов lifecycle всех activity в приложении



# Activity

[Restrictions on starting activities from the background](https://d.android.com/guide/components/activities/background-starts)  
[Где хранятся данные onSaveInstanceState()?](https://itsobes.ru/AndroidSobes/gde-khraniatsia-dannye-onsaveinstancestate)

[**Activity**](https://d.android.com/reference/android/app/Activity)  
Представляет UI и функциональность, видимыe пользователю

**Lifecycle**  
• `onCreate()` – вызывается 1 раз, когда Activity создается. Внутри него вызывается метод setContentView()  
• `onStart()` – activity отрисована и видна пользователю  
• `onResume()` – вызывается перед тем, как Activity станет доступна для взаимодействия с пользователем  
• `onPause()` – метод симметричный onResume(), пользователь больше не может взаимодействовать с Activity  
• `onStop()` – метод симметричный onStart(), вызывается, когда Activity больше не видна пользователю  
• `onDestroy()` – метод симметричный onCreate(), вызывается перед тем, как Activity будет уничтожена системой

**Samples**  
• Пользователь жмет Home - вызывается onPause() - onStop, когда пользователь откроет приложение снова вызывается onStart() - onResume().  
• Пользователь переход на другую Activity внутри приложения методом startActivity() - вызывается onPause() - onStop, пользователь возвращается на предыдущую Activity - вызывается onStart() - onResume().  
• Пользователь меняет ориентацию экрана - Activity пересоздается: onPause() - onStop() - onDestroy() - onCreate() - onStart() - onResume().

**Launch Modes**  
• `standart` - Режим по умолчанию. Поведение Activity, установленного в этот режим, будет всегда создавать новую Activity, чтобы работать отдельно с каждым отправленным Intent. По сути, если для составления электронного письма отправлено 10 Intent-ов, должно быть запущено 10 Activity, чтобы обслуживать каждый Intent отдельно. В результате на устройстве может быть запущено неограниченное количество таких Activity  
• `singleTop` - Он ведет себя почти так же, как и standard, что означает, что экземпляров singleTop Activity можно создать столько, сколько мы захотим. Единственное отличие состоит в том, что если уже есть экземпляр Activity с таким же типом наверху стека в вызывающей задаче, не будет создано никакого нового Activity, вместо этого Intent будет отправлен существующему экземпляру Activity через метод onNewIntent()  
• `singleTask` - Activity с singleTask разрешено иметь только один экземпляр в системе (аля синглтон). Если в системе уже существует экземпляр Activity, вся задача, удерживающая экземпляр, будет перемещен наверх, а Intent будет предоставлен через метод onNewIntent(). В противном случае будет создано новое Activity и помещено в соответствующую задачу. Если в системе еще не было экземпляра singleTask Activity, будет создан новый, и он будет просто помещен вверх стека в той же задаче  
• `singleInstance` - Этот режим очень похож на singleTask, где в системе мог существовать только один экземпляр Activity. Разница в том, что задача, которая располагает этим Activity, может иметь только одно Activity — то, у которого атрибут singleInstance. Если из этого вида Activity вызывается другое Activity, автоматически создается новое задание для размещения этого нового Activity. Аналогичным образом, если вызывается singleInstance Activity, будет создана новая задача для размещения этого Activity

**Как пережить поворот экрана?**  
При повороте экрана активити уничтожается и создается заново. Вызываются коллбэки `onPause()`, `onStop()`, `onSaveInstanceState()`, `onDestroy()` – `onCreate()`, `onStart()`, `onRestoreInstanceState()`, `onResume()`. Чтобы сохранить состояние активити, вы должны переопределить метод `onSaveInstanceState()` и положить данные в `Bundle`. При реинициализации активити, Bundle с сохраненным состоянием передается в `onCreate()` и в `onRestoreInstanceState()`. Система вызывает `onSaveInstanceState()` и `onRestoreInstanceState()` только в том случае, когда необходимо сохранить состояние, например при повороте экрана или при убийстве активити для освобождения памяти. Данные коллбэки не вызываются, если пользователь выходит из активити нажав Back или если активити убивается вызовом `finish()`. `onSaveInstanceState()` вызывается после `onStop()` на версии API ≥ 28. На API < 28 этот коллбэк вызывается перед `onStop()` и нет гарантий до или после `onPause()`. `onRestoreInstanceState()` вызывается после `onStart()`.

**Когда onDestroy вызовется без onPause и onStop?**  
finish() в onCreate()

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



# Service

[**Service**](https://d.android.com/guide/components/services)  
Компонент для выполнения длительных операций в фоновом режиме. По умолчанию работает в главном потоке. Пример: проигрывание музыки, загрузка файла

**Foreground**

**Background**

**Bound** 

[**IntentService**](https://d.android.com/reference/android/app/IntentService)  
Является подклассом Service, который обрабатывает асинхронные запросы (выраженные как «Intent») по требованию. Клиенты отправляют запросы через вызовы startService(Intent). Служба запускается по мере необходимости, по очереди обрабатывает каждую Intent с помощью рабочего потока и останавливается, когда заканчивается работа. Написание IntentService может быть довольно простым; просто расширьте класс IntentService и переопределите метод onHandleIntent(Intent intent), в котором вы можете управлять всеми входящими запросами

**Lifecycle**  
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

[Broadcasts overview](https://developer.android.com/guide/components/broadcasts)

[**BroadcastReceiver**](https://d.android.com/reference/android/content/BroadcastReceiver)  
Используется для отправки и получения различных событий, например: загрузка системы, смена языка/способа ввода, переход в режим полета, зарядка батареи. Приложения могут уведомлять друг друга о загрузке новых данных. Приложения могут получать события 2 способами: через ресиверы, объявленные в манифесте и ресиверы, зарегистрированные в контексте. Если объявлен в манифесте, система запустит приложение при отправке рассылки. Диспетчер системных пакетов регистрирует приемник при установке приложения. Затем приемник становится отдельной точкой входа в приложение, что означает, что система может запустить приложение и доставить трансляцию, если он в данный момент не запущено. Система создает новый BroadcastReceiver объект для обработки каждой получаемой рассылки. Этот объект действителен только на время вызова onReceive(Context, Intent) (вызывается в основном потоке). Как только код возвращается из этого метода, система считает, что компонент больше не активен. Можно установить ограничения как для отправителя, так и для получателя рассылки. Разрешения позволяют ограничивать трансляции набором приложений, обладающих определенными разрешениями. В Android 4.0 и выше можно указать пакет с setPackage(String) при отправке трансляции. Система ограничивает трансляцию набором приложений, соответствующих пакету

**sendOrderedBroadcast(Intent, String)**  
Отправляет сообщения одному получателю за раз. Поскольку каждый получатель выполняется по очереди, он может передать результат следующему получателю или полностью прервать широковещательную рассылку, чтобы она не передавалась другим получателям. Запущенными получателями заказов можно управлять с помощью атрибута android:priority соответствующего фильтра намерений; приемники с одинаковым приоритетом будут запускаться в произвольном порядке

**sendBroadcast(Intent)**  
Отправляет сообщения всем получателям в неопределенном порядке. Это называется обычной трансляцией. Это более эффективно, но означает, что получатели не могут считывать результаты с других получателей, распространять данные, полученные от широковещательной передачи, или прерывать широковещательную рассылку

**LocalBroadcastManager.sendBroadcast**  
Отправляет широковещательные сообщения получателям, которые находятся в том же приложении, что и отправитель. Если вам не нужно отправлять трансляции между приложениями, используйте локальные трансляции. Реализация намного эффективнее (межпроцессное взаимодействие не требуется), и вам не нужно беспокоиться о каких-либо проблемах безопасности, связанных с тем, что другие приложения могут получать или отправлять ваши трансляции

**Ограничения**  
• Начиная с Android 7.0 (API 24) не работают ACTION_NEW_PICTURE и ACTION_NEW_VIDEO, и объявление получателя в манифесте для CONNECTIVITY_ACTION  
• Начиная с Android 8.0 (API 26) система ограничивает получателей, объявленных в манифесте для большинства трансляций не нацеленных конкретно на приложение, можно регистрировать вручную  
• Начиная с Android 9 (API 28) не работает получение данных о местонахождении пользователя или данные, позволяющие установить личность (NETWORK_STATE_CHANGED_ACTION)



# ContentProvider

[Content provider basics](https://d.android.com/guide/topics/providers/content-provider-basics)  
[Calendar provider](https://d.android.com/guide/topics/providers/calendar-provider)  
[Contacts Provider](https://d.android.com/guide/topics/providers/contacts-provider)

[**ContentProvider**](https://d.android.com/reference/android/content/ContentProvider)  
Предоставляет контент для приложений через единый интерфейс. Пример: доступ к словарям пользователя, хранилищу, контактам, календарям. ContentProvider работает как ворота: может дать доступ к файлу, или не дать, позволяет удалять файлы, проверяет permissions, которые рекомендуется использовать меньше, если это не файловый менеджер, для файлов есть специальный FileProvider, который может временно предоставлять доступ к файлу по uri, эта модель безопасна, когда в onActivityResult возвращается intent там есть флаг GRANT_URI_PERMISSION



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
• `onAttach()` - Когда фрагмент добавляется в FragmentManager и прикрепляется к Activity  
• `onCreate()` - Когда фрагмент создается. Этот метод вызывается после вызова соответствующего метода `onCreate()` у Activity  
• `onCreateView()` - Создается иерархия view. В этом методе можно установить, какой именно UI будет использовать фрагмент  
• `onViewCreated()` - Вызывается после создания представления фрагмента  
• `onAcyivityCreated()` - Вызывается после того, как отрабатывает метод Activity.onCreate()  
• `onViewStateRestored()` - Вызывается, когда состояние иерархии View восстановлено  
• `onStart()` - Вызывается, когда фрагмент становится видимым пользователю  
• `onResume()` - Вызывается, когда фрагмент становится активным для взаимодействия с пользователем  
• `onPause()` - Фрагмент остается видимым, но с ним уже нельзя взаимодействовать  
• `onStop()` - Фрагмент становится не видим пользователю  
• `onDestroyView()` - Метод, в котором фрагмент очищает ресурсы, связанные с иерархией View  
• `onDestroy()` - Вызывается перед тем, как фрагмент будет уничтожен системой  
• `onDetach()` - Вызывается перед тем, как фрагмент будет отсоединен от активити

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

**Lifecycle**  
• `onEnabled()` - Вызывается, когда пользователь добавляет на home screen первый инстанс виджета. При добавлении новых инстансов того же типа, onEnabled() вызываться не будет. В этом методе следует выполнять общие для всех инстансов виджета операции инициализации  
• `onUpdate()` - Вызывается при добавлении инстанса виджета. Также вызывается периодически через интервал времени, который был задан в AppWidgetProviderInfo. Этот метод используется для инициализации и обновления состояния  
• `onAppWidgetOptionsChanged()` - Вызывается при добавлении и при изменении размера  
• `onDeleted()` - Вызывается при удалении инстанса виджета  
• `onDisabled()` - Вызывается при удалении всех инстансов виджета. В этом методе следует освобождать ресурсы, созданные при инициализации в методе onEnabled()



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

[**Message**](https://d.android.com/reference/android/os/Message)  

[**MessageQueue**](https://d.android.com/reference/android/os/MessageQueue)  

[**Handler**](https://d.android.com/reference/android/os/Handler)  
Управляет потоками в приложении

[**HandlerThread**](https://d.android.com/reference/android/os/HandlerThread)  
HandlerThread – это наследник класса Thread, который создан для облегчения работы с лупером. При старте потока HandlerThread, looper инициализируется методом Looper.prepare() и вызывается HandlerThread.onLooperPrepared(). Этот метод можно переопределить в наследнике класса HandlerThread и использовать для выполнения подготовки перед зацикливанием лупера. По-умолчанию onLooperPrepared() имеет пустую реализацию. После onLooperPrepared() HandlerThread вызывает looper.loop(). Метод HandlerThread.getThreadHandler() возвращает объект Handler, который создается на связанном с тредом лупере. Также HandlerThread имеет методы quit() и quitSafe(), которые делегируют вызовы на соответствующие методы класса Looper

[**Looper**](https://d.android.com/reference/android/os/Looper)  
Обрабатывает сообщения MessageQueue

Приложения в Android запускаются в виртуальной машине, использующей Java Runtime. В Java вся работа выполняется в потоках. Поток заканчивает работу, когда отрабатывает метод run(). В Android главный (UI) поток не всегда занят выполнением какой-либо задачи и часто находится в ожидании действий пользователя или событий системы. Для реализации такого поведения в Android используются три сущности, которые работают вместе: Looper, MessageQueue и Handler. Looper запускает цикл обработки сообщений, связанный с потоком. Поток работает, пока связанный с ним лупер не будет остановлен. Для создания лупера, вызывается статический метод Looper.prepare(). Созданный лупер будет связан с потоком, в котором вызван этот метод. Для старта лупера используется статический метод Looper.loop(). Между вызовами методов prepare() и loop() обычно создается Handler, который будет обрабатывать сообщения, приходящие в MessageQueue лупера. Для остановки лупера используется метод quit() или quitSafely(). Разница между этими методами в том, что quit() останавливает лупер незамедлительно, а quitSafely() завершает обработку сообщений, которые уже добавлены в очередь. Эти методы не статические и вызываются на инстансе класса Looper. Получить лупер текущего потока можно статическим методом Looper.myLooper(). Лупер UI потока можно получить методом Looper.getMainLooper().

**Какие данные можно передать через MessageQueue?**  
Looper и handler работают с очередью сообщений. Эта очередь реализована классом MessageQueue. MessageQueue не имеет публичных методов для работы с сообщениями. Работа с очередью выполняется через методы класса Handler. MessageQueue хранит объекты класса Message. В объекте message можно передать Bundle, который добавляется и получается методами setData() и getData(). Помимо data-bundle в message есть два публичных поля типа int: arg1 и arg2, а также публичное поле obj типа Object. Эти поля используются в тех случаях, когда нужно передать целочисленное значение или произвольный объект, и нет необходимости создавать bundle. Также класс Message имеет публичное целочисленное поле what, которое по смыслу подобно параметру requestCode в методе startActivityForResult() и используется для определения о чем это сообщение. Класс Message имеет публичный конструктор, но вместо него рекомендуется использовать статические методы Message.obtain() или Handler.obtainMessage(). Методы obtain возвращают message из пула объектов. После обработки сообщения нужно вызвать метод Message.recycler(), для освобождения связанных ресурсов и возвращения объекта message в пул. Помимо объектов с данными в message можно задать callback типа Runnable, который будет вызван хэндлером после обработки сообщения. Для этого сообщение создается методом Message.obtain(handler: Handler, callback: Runnable).



# Parcelable

**Parcelable**  
Parcelable – это интерфейс, который совместно с классом Parcel реализует механизм сериализации в Android. Если класс реализует интерфейс Parcelable, поля класса сериализуются в методе writeToParcel(). Также parcelable класс обязан иметь статическое ненулевое поле, названное CREATOR типа Creator<T>. Интерфейс Creator<T> имеет два метода createFromParcel(parcel: Parcel): T и newArray(size: Int): Array<T>. Эти методы обратные writeToParcel() и используются для чтения данных из Parcel и создания объекта. Объект Parcelable записывается в контейнер Parcel, который имеет метод marshall(): Array<Byte> для представления объекта в виде массива байтов. Parcel предназначен для передачи данных при межпроцессорной коммуникации. При изменении структуры объекта или реализации метода writeToParcel() байтовое представление, которое возвращается методом marshall(), будет изменено. Поэтому строго не рекомендуется записывать его в персистентное хранилище.

**Что быстрее parcelable или serializable?**  
Быстрее Serializable. Существует расхожее мнение, что Serializable медленнее, чем Parcelable. Serializable использует рефлекшн и создает много дополнительных объектов, а в Parcelable разработчик сам указывает какие объекты сериализовать. Исходя из этого умозаключения, рекомендуется всегда использовать Parcelable. Но на самом деле такое сравнение Serializable и Parcelable не совсем честное. Дело в том, что в Serializable тоже есть режим «ручного управления». Чтобы не использовать рефлекшн и задать сериализуемые поля вручную, нужно использовать методы writeObject() и readObject() в serializable-классе. В этом случае Serializable работает быстрее, чем Parcelable