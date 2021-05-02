[Core App Quality Checklist](https://developer.android.com/quality)   
[Recent Release Notes](https://developer.android.com/jetpack/androidx/versions/all-channel)   
[AndroidX Maven Repository Artifacts](https://mvnrepository.com/artifact/androidx)

# YouTube Channels
[Google Developers](https://www.youtube.com/channel/UC_x5XG1OV2P6uZZ5FSM9Ttw)   
[Android Developers](https://www.youtube.com/channel/UCVHFbqXqoYvEWM1Ddxl0QDg)

# Sample Repositories
[GitHub Android](https://github.com/android)   
[GitHub Android Jetpack](https://github.com/androidx)   
[Github YouTube](https://github.com/youtube)   
[GitHub Google](https://github.com/google)   
[GitHub Google Archive](https://github.com/googlearchive)   
[GitHub Google Samples](https://github.com/googlesamples)   
[GitHub Google Codelabs](https://github.com/googlecodelabs)   
[GitHub Google Developer Training](https://github.com/google-developer-training)   
[GitHub Google Ads](https://github.com/googleads)   
[GitHub Firebase](https://github.com/firebase)

***

## Базовые компоненты приложения
**Activity** — представляет UI и функциональность, видимы пользователю.   
**Service** — используется для выполнения долгих операций, которые не требуют взаимодействия с пользователем.   
**BroadcastReceiver** — принимает и обрабатывает события, отправляемые внутри приложения или из других приложений.   
**ContentProvider** — используется для обмена данными с другими приложениями.

### Activity
https://developer.android.com/reference/android/app/Activity   
**Lifecycle**

***

onCreate() - вызывается только 1 раз, когда Activity создается. Внутри него вызывается метод setContentView().
onStart() - Activity отрисована и видна пользователю.
onResume() - вызывается перед тем, как Activity станет доступна для взаимодействия с пользователем.
onPause() - метод симметричный onResume(), пользователь больше не может взаимодействовать с Activity.
onStop() - метод симметричный onStart(), вызывается, когда Activity больше не видна пользователю.
onDestroy() - метод симметричный onCreate(), вызывается перед тем, как Activity будет уничтожена системой.
Samples

Пользователь жмет Home - вызывается onPause() - onStop, когда пользователь откроет приложение снова вызывается onStart() - onResume().
Пользователь переход на другую Activity внутри приложения методом startActivity() - вызывается onPause() - onStop, пользователь возвращается на предыдущую Activity - вызывается onStart() - onResume().
Пользователь меняет ориентацию экрана - Activity пересоздается: onPause() - onStop() - onDestroy() - onCreate() - onStart() - onResume().
Launch modes

standart - 
singleTop - 
singleTask - 
singleInstance - 

Service vs IntentService
https://developer.android.com/guide/components/services

https://developer.android.com/reference/android/app/IntentService

Service является базовым классом для служб Android, который может быть расширен для создания любой из них. Класс, который напрямую расширяет Service запускается в основном потоке. По этой причине он блокирует UI (если он есть) и должен использоваться только для кратковременных задач. Для более длительных задач лучше использовать другие потоки.

IntentService является подклассом Service, который обрабатывает асинхронные запросы (выраженные как «Intent») по требованию. Клиенты отправляют запросы через вызовы startService(Intent). Служба запускается по мере необходимости, по очереди обрабатывает каждую Intent с помощью рабочего потока и останавливается, когда заканчивается работа. Написание IntentServiceможет быть довольно простым; просто расширьте класс IntentService и переопределите метод onHandleIntent(Intent intent), в котором вы можете управлять всеми входящими запросами.



BroadcastReceiver
https://developer.android.com/reference/android/content/BroadcastReceiver



ContentProvider
https://developer.android.com/reference/android/content/ContentProvider

ContentProvider управляет доступом к структурированному набору данных. Он инкапсулирует данные и предоставляет механизмы для определения их безопасности. ContentProvider - это стандартный интерфейс, который соединяет данные в одном процессе с кодом, запущенным в другом процессе.



Fragment
https://developer.android.com/reference/android/app/Fragment

Получить ссылку на фрагмент: findFragmentByTag() или findFragmentById().

Lifecycle

onAttach() - 
onCreate() - 
onCreateView() - 
onAcyivityCreated() - 
onViewStateRestored() - 
onStart() - 
onResume() - 
onPause() - 
onStop() - 
onDestroyView() - 
onDestroy() - 
onDetach() - 
FragmentManager

commit() - асинхронный метод, транзакция добавляется в очередь главного потока и выполняется при первой возможности. Если вызвать executePendingTransactions() после метода commit(), то транзакция станет синхронной.
commitNow() - синхронный метод
commitAllowingStateLoss - это метод commit() + мы говорим системе, что готовы к потере состояния и исключение бросать не нужно
setRetainInstance - 

addOnBackStackChangeListener - 


Intent & PendingIntent
https://developer.android.com/reference/android/content/Intent

https://developer.android.com/reference/android/app/PendingIntent

Cases

Запустить новый экземпляр Activity, передав Intent методу startActivity().
Запустить службу для выполнения одноразовой операции (например, скачать файл), передав Intent в startService().
Отправить трансляцию другим приложениям, передавав Intent в sendBroadcast(), sendOrderedBroadcast() или sendStickyBroadcast().
Flags

FLAG_ACTIVITY_NEW_TASK - 
FLAG_ACTIVITY_SINGLE_TOP - 
FLAG_ACTIVITY_CLEAR_TOP - 
Виды:

Явный - точно знаем, что хотим запустить, например activity или service
Неявный - мы объявляем действие, например, поделиться ссылкой и система Android определит какие компоненты зарегистрированы для обработки этого действия.

Sensor
https://developer.android.com/reference/android/hardware/Sensor

https://developer.android.com/reference/android/hardware/SensorManager

https://developer.android.com/reference/android/hardware/SensorEvent

https://developer.android.com/reference/android/hardware/SensorEventListener

Sensor: Предоставляет методы для определения возможностей, которые доступны конкретному датчику.

SensorManager: Предоставляет методы регистрации активности с датчиков и их калибровки.

SensorEvent: Предоставляет необработанные данные датчика, включая информацию о точности.

SensorEventListener: Интерфейс, который определяет методы обратного вызова, которые будут получать уведомления о событиях датчика.


SDK
Android 5.0 Lollipop (21)

Material Design
Уведомления на экране блокировки
Компилятор ART (Android Runtime) вместо Dalvik
Android 5.1 Lollipop (22)

Поддержка 2 SIM-карт
Android 6.0 Marshmallow (23)

Android Pay
Doze Mode
Chrome Custom Tabs
Permissions
Android 7.0 Mougat (24)

Режим многооконного разделения экрана
Режим «Картинка в картинке»
Аппаратная поддержка режима виртуальной реальности
Android 7.1 Mougat (25)

App Shortcuts
Android 8.0 Oreo (26)

Android 8.1 Oreo (27)

Android 9 Pie (28)

Android 10 (29)

Android 11 (30)

Поддержка 5G

Jetpack
https://developer.android.com/jetpack



Navigation

https://developer.android.com/guide/navigation



App Startup

https://developer.android.com/topic/libraries/app-startup



Paging

https://developer.android.com/topic/libraries/architecture/paging/v3-network-db



DataStore


SharedPreferences
https://developer.android.com/reference/android/content/SharedPreferences

SharedPreferences - интерфейс для доступа и изменения данных и настроек.

commit() - синхронно записывает настройки в хранилище. Когда 2 редактора одновременно изменяют настройки, побеждает тот, который последним вызвал фиксацию.
apply() - асинхронно записывает изменения на диск и не уведомляет об ошибках. Если другой редактор в этом SharedPreference выполняет commit(), в то время как apply() еще не завершен - commit () будет блокироваться до тех пор, пока все асинхронные фиксации не будут завершены.


Doze Mode
https://developer.android.com/training/monitoring-device-state/doze-standby



RecyclerView
https://developer.android.com/reference/kotlin/androidx/recyclerview/widget/RecyclerView



Material Design
https://developer.android.com/guide/topics/ui/look-and-feel



LiveData
https://developer.android.com/reference/android/arch/lifecycle/LiveData

https://developer.android.com/topic/libraries/architecture/livedata

MediatorLiveData - 
value - 
postValue - 
active() - 
onInactive() - 


ViewModel
https://developer.android.com/reference/androidx/lifecycle/ViewModel

https://developer.android.com/topic/libraries/architecture/viewmodel

https://developer.android.com/reference/kotlin/androidx/lifecycle/AndroidViewModel

https://developer.android.com/reference/android/arch/lifecycle/AndroidViewModel

AndroidViewModel - 
viewModelScope - 


View
https://developer.android.com/guide/topics/ui/custom-components

https://developer.android.com/training/custom-views/create-view

https://developer.android.com/reference/android/view/View

https://developer.android.com/reference/android/view/ViewGroup

View - 
ViewGroup - 
invalidate() - 
onLayout() - 
onDraw() - 
onMeasure() - 


ConstraintLayout
https://developer.android.com/reference/androidx/constraintlayout/widget/Group



Bundle
https://developer.android.com/reference/android/os/Bundle



Camera
CameraX
Camera2


Room


Realm


Moxy


Dalvik vs ART

Lru Cache

Dialog vs DialogFragment


DI
Dagger - 
Hilt - 
Koin - 
Kodein - 
@Inject - 
Module - 
Component - 
SubComponent - 
Scope - 
@Singleton - 
@Provide - 
@Binds - 
Named - 


Animations
https://developer.android.com/reference/android/animation/ValueAnimator

https://developer.android.com/reference/android/animation/ObjectAnimator

ValueAnimator - 
ObjectAnimator - 


Zygote 


Spannable
https://developer.android.com/reference/android/text/Spannable



Context
https://developer.android.com/reference/android/content/Context

Application context - 
Activity context - 


AndroidManifest
https://developer.android.com/guide/topics/manifest/manifest-intro



AsyncTask 
https://developer.android.com/reference/android/os/AsyncTask



Data Binding
https://developer.android.com/topic/libraries/data-binding



AIDL
https://developer.android.com/guide/components/aidl

AIDL - Android Interface Definition Language