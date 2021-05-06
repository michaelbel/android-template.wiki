# Базовые компоненты приложения
[Activity](https://developer.android.com/reference/android/app/Activity) — представляет UI и функциональность, видимыe пользователю.  
[Service](https://developer.android.com/guide/components/services) — используется для выполнения долгих операций, которые не требуют взаимодействия с пользователем.  
[BroadcastReceiver](https://developer.android.com/reference/android/content/BroadcastReceiver) — принимает и обрабатывает события, отправляемые внутри приложения или из других приложений.  
[ContentProvider](https://developer.android.com/reference/android/content/ContentProvider) — используется для обмена данными с другими приложениями.

## Activity

### Lifecycle
**onCreate()** - вызывается только 1 раз, когда Activity создается. Внутри него вызывается метод setContentView().  
**onStart()** - activity отрисована и видна пользователю.  
**onResume()** - вызывается перед тем, как Activity станет доступна для взаимодействия с пользователем.  
**onPause()** - метод симметричный onResume(), пользователь больше не может взаимодействовать с Activity.  
**onStop()** - метод симметричный onStart(), вызывается, когда Activity больше не видна пользователю.  
**onDestroy()** - метод симметричный onCreate(), вызывается перед тем, как Activity будет уничтожена системой.

### Samples
1. Пользователь жмет Home - вызывается onPause() - onStop, когда пользователь откроет приложение снова вызывается onStart() - onResume().
2. Пользователь переход на другую Activity внутри приложения методом startActivity() - вызывается onPause() - onStop, пользователь возвращается на предыдущую Activity - вызывается onStart() - onResume().
3. Пользователь меняет ориентацию экрана - Activity пересоздается: onPause() - onStop() - onDestroy() - onCreate() - onStart() - onResume().

### Launch modes
**standart** —  
**singleTop** —  
**singleTask** —  
**singleInstance** —

## Service
[Service](https://developer.android.com/guide/components/services) — является базовым классом для служб Android, который может быть расширен для создания любой из них. Класс, который напрямую расширяет Service запускается в основном потоке. По этой причине он блокирует UI (если он есть) и должен использоваться только для кратковременных задач. Для более длительных задач лучше использовать другие потоки.  
[IntentService](https://developer.android.com/reference/android/app/IntentService) — является подклассом Service, который обрабатывает асинхронные запросы (выраженные как «Intent») по требованию. Клиенты отправляют запросы через вызовы startService(Intent). Служба запускается по мере необходимости, по очереди обрабатывает каждую Intent с помощью рабочего потока и останавливается, когда заканчивается работа. Написание IntentServiceможет быть довольно простым; просто расширьте класс IntentService и переопределите метод onHandleIntent(Intent intent), в котором вы можете управлять всеми входящими запросами.

## BroadcastReceiver
[BroadcastReceiver](https://developer.android.com/reference/android/content/BroadcastReceiver)

## ContentProvider
[ContentProvider](https://developer.android.com/reference/android/content/ContentProvider) — управляет доступом к структурированному набору данных. Он инкапсулирует данные и предоставляет механизмы для определения их безопасности. ContentProvider - это стандартный интерфейс, который соединяет данные в одном процессе с кодом, запущенным в другом процессе.

***

# AndroidManifest
[App Manifest Overview](https://developer.android.com/guide/topics/manifest/manifest-intro)

# AIDL
[Android Interface Definition Language (AIDL)](https://developer.android.com/guide/components/aidl)

# Intent
[Intent](https://developer.android.com/reference/android/content/Intent)  
[PendingIntent](https://developer.android.com/reference/android/app/PendingIntent)

## Виды
**Явный** — точно знаем, что хотим запустить, например activity или service  
**Неявный** — мы объявляем действие, например, поделиться ссылкой и система Android определит какие компоненты зарегистрированы для обработки этого действия.

## Flags
**FLAG_ACTIVITY_NEW_TASK** —  
**FLAG_ACTIVITY_SINGLE_TOP** —  
**FLAG_ACTIVITY_CLEAR_TOP** —

## Cases
1. Запустить новый экземпляр Activity, передав Intent методу startActivity().
2. Запустить службу для выполнения одноразовой операции (например, скачать файл), передав Intent в startService().
3. Отправить трансляцию другим приложениям, передавав Intent в sendBroadcast(), sendOrderedBroadcast() или sendStickyBroadcast().

# Fragment
[Fragment](https://developer.android.com/reference/android/app/Fragment)  
Получить ссылку на фрагмент: findFragmentByTag() или findFragmentById().

## Lifecycle
**onAttach()** —  
**onCreate()** —  
**onCreateView()** —  
**onAcyivityCreated()** —  
**onViewStateRestored()** —  
**onStart()** —  
**onResume()** —  
**onPause()** —  
**onStop()** —  
**onDestroyView()** —  
**onDestroy()** —  
**onDetach()** —

## FragmentManager —  

commit() - асинхронный метод, транзакция добавляется в очередь главного потока и выполняется при первой возможности. Если вызвать executePendingTransactions() после метода commit(), то транзакция станет синхронной.
commitNow() - синхронный метод
commitAllowingStateLoss - это метод commit() + мы говорим системе, что готовы к потере состояния и исключение бросать не нужно

setRetainInstance - 

addOnBackStackChangeListener - 

# Dependency Injection
[Dependency injection with Hilt](https://developer.android.com/training/dependency-injection/hilt-android)  
[Hilt & Dagger Annotations](https://developer.android.com/images/training/dependency-injection/hilt-annotations.pdf)

# ExoPlayer
[Habr Live Stream on mobile platforms](https://habr.com/ru/company/odnoklassniki/blog/467669/)

# Sensor
[Sensors Overview](https://developer.android.com/guide/topics/sensors)

[Sensor](https://developer.android.com/reference/android/hardware/Sensor) — Предоставляет методы для определения возможностей, которые доступны конкретному датчику.  
[SensorManager](https://developer.android.com/reference/android/hardware/SensorManager) — Предоставляет методы регистрации активности с датчиков и их калибровки.  
[SensorEvent](https://developer.android.com/reference/android/hardware/SensorEvent) — Предоставляет необработанные данные датчика, включая информацию о точности.  
[SensorEventListener](https://developer.android.com/reference/android/hardware/SensorEventListener) — Интерфейс, который определяет методы обратного вызова, которые будут получать уведомления о событиях датчика.

# App Startup
[App Startup Library](https://developer.android.com/topic/libraries/app-startup)

# Navigation
[Navigation Component](https://developer.android.com/guide/navigation)

# Paging
[Paging 3 library overview](https://developer.android.com/topic/libraries/architecture/paging/v3-overview)

<img src="prntscr.com/12l557l" width="192" align="left"/>
Чтобы при возврате на фрагмент с пагинацией восстановилась правильная позиция прокрутки нужно избавиться от flatMapLatest.

# DataStore
[DataStore Library](https://developer.android.com/topic/libraries/architecture/datastore)

# SharedPreferences
[SharedPreferences](https://developer.android.com/reference/android/content/SharedPreferences) — интерфейс для доступа и изменения данных и настроек.  
**commit()** — синхронно записывает настройки в хранилище. Когда 2 редактора одновременно изменяют настройки, побеждает тот, который последним вызвал фиксацию.  
**apply()** — асинхронно записывает изменения на диск и не уведомляет об ошибках. Если другой редактор в этом SharedPreference выполняет commit(), в то время как apply() еще не завершен - commit () будет блокироваться до тех пор, пока все асинхронные фиксации не будут завершены.

# Doze Mode
[Doze Mode](https://developer.android.com/training/monitoring-device-state/doze-standby)

# Material Design
[Material Design](https://developer.android.com/guide/topics/ui/look-and-feel)

# Widgets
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
## RecyclerView
[RecyclerView](https://developer.android.com/reference/kotlin/androidx/recyclerview/widget/RecyclerView)

# LiveData
https://developer.android.com/reference/android/arch/lifecycle/LiveData

https://developer.android.com/topic/libraries/architecture/livedata

MediatorLiveData - 
value - 
postValue - 
active() - 
onInactive() - 

# ViewModel
https://developer.android.com/reference/androidx/lifecycle/ViewModel

https://developer.android.com/topic/libraries/architecture/viewmodel

https://developer.android.com/reference/kotlin/androidx/lifecycle/AndroidViewModel

https://developer.android.com/reference/android/arch/lifecycle/AndroidViewModel

AndroidViewModel - 
viewModelScope - 

# Bundle
https://developer.android.com/reference/android/os/Bundle

# Camera
CameraX
Camera2

# Room

Lru Cache

Dialog vs DialogFragment

# Animations
https://developer.android.com/reference/android/animation/ValueAnimator

https://developer.android.com/reference/android/animation/ObjectAnimator

ValueAnimator - 
ObjectAnimator - 

# Spannable
https://developer.android.com/reference/android/text/Spannable

# Context
https://developer.android.com/reference/android/content/Context

Application context - 
Activity context - 