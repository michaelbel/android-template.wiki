[**Android Jetpack**](https://d.android.com/jetpack)  
Набор библиотек и инструментов, созданный командой Google для упрощения разработки под Android. Jetpack-библиотеки используют пакет androidx.*. Support-библиотеки также стали частью Jetpack.

# AppSearch
[AppSearch](https://d.android.com/jetpack/androidx/releases/appsearch)

# Biometric

# CameraX
[CameraX overview](https://d.android.com/training/camerax)

# Compose
[Thinking in Compose](https://d.android.com/jetpack/compose/mental-model)  
[Theming in Compose](https://developer.android.com/jetpack/compose/themes)  
[Tutorial: Jetpack Compose basics](https://developer.android.com/courses/pathways/compose)  
[API Guidelines for Jetpack Compose](https://github.com/androidx/androidx/blob/androidx-main/compose/docs/compose-api-guidelines.md)  
[Compose](https://d.android.com/jetpack/androidx/releases/compose)  
[Compose and other libraries](https://d.android.com/jetpack/compose/libraries)  
[Compose Academy](https://compose.academy)  
[Jetpack Compose Concepts Every Developer Should Know](https://medium.com/captech-corner/jetpack-compose-concepts-every-developer-should-know-5bcb47914542)  
[Compose Samples GitHub](https://github.com/android/compose-samples)  
[Accompanist: Utils for Jetpack Compose](https://google.github.io/accompanist)  
[Jetpack Compose Roadmap](https://d.android.com/jetpack/androidx/compose-roadmap)  
[Accompanist — первый аккорд. Обзор библиотеки для Jetpack Compose](https://habr.com/ru/company/surfstudio/blog/570994)  
[A Vocabulary of Jetpack Compose Terms](https://www.pamelaahill.com/post/a-vocabulary-of-jetpack-compose-terms)  
[Jetpack Compose: styling Text](https://alexzh.com/jetpack-compose-styling-text)  
[Jetpack Compose Catalog](https://jetpackcompose.app)  
[Observing Live connectivity status in Jetpack Compose way](https://medium.com/scalereal/observing-live-connectivity-status-in-jetpack-compose-way-f849ce8431c7)  
[ExpandableText in Jetpack Compose](https://proandroiddev.com/expandabletext-in-jetpack-compose-b924ea424774)  
[Official Jetpack Compose samples](https://github.com/android/compose-samples)  
[Accompanist](https://github.com/google/accompanist)  

**Scaffold**

# Constraintlayout
[Constraintlayout](https://d.android.com/jetpack/androidx/releases/constraintlayout)  
[ConstraintLayout in Compose](https://d.android.com/jetpack/compose/layouts/constraintlayout)

# CoordinatorLayout
[CoordinatorLayout](https://d.android.com/reference/androidx/coordinatorlayout/widget/coordinatorLayout)  
Позволяет контролировать взаимодействие дочерних View между собой. Одна из задач, которая решается с помощью CoordinatorLayout – скрыть ActionBar при скролле вниз и показать при скролле вверх. Для настройки поведения дочерних View используются Behaviors-атрибуты.
Кроме существующих реализаций Behaviors, таких как AppBarLayout.ScrollingViewBehavior, можно создавать кастомные. Для этого необходимо создать наследника класса CoordinatorLayout.Behavior и указать полное имя класса в атрибуте app:layout_behavior.

# DataBinding
[Data Binding Library](https://d.android.com/topic/libraries/data-binding)  

# DataStore
[DataStore](https://d.android.com/jetpack/androidx/releases/datastore)  
[DataStore Library](https://d.android.com/topic/libraries/architecture/datastore)

# DragAndDrop
[DragAndDrop](https://d.android.com/jetpack/androidx/releases/draganddrop)  

# Glance
[Glance](https://d.android.com/jetpack/androidx/releases/glance)  

# Hilt Dagger
[Dagger GitHub](https://github.com/google/dagger)  
[Hilt](https://d.android.com/jetpack/androidx/releases/hilt)  
[Dependency injection with Hilt](https://d.android.com/training/dependency-injection/hilt-android)  
[Hilt & Dagger Annotations](https://d.android.com/images/training/dependency-injection/hilt-annotations.pdf)  
[Dagger Hilt Release Notes](https://github.com/google/dagger/releases)

### Отложенная инициализация
Одна из распространенных наших разработческих проблем — это долгий старт приложения. Обычно причина в одном — мы слишком много всего грузим и инициализируем при старте. Кроме того, Dagger2 строит граф зависимостей в основном потоке. И часто далеко не все конструируемые Даггером объекты нужны сразу же. Поэтому библиотека дает нам возможность отложить инициализацию объекта до первого вызова с помощью интерфейсов `Provider<>` и `Lazy<>`.

**Provider<>**  
До первого вызова get() Dagger не инициализирует данную зависимость. Но при каждом последующем вызове get() будет создаваться новый экземпляр зависимости. Provider нужен, когда мы провайдим какую-то мутабельную зависимость, меняющую свое состояние в течении времени, и при каждом обращении нам необходимо получать актуальное состояние. 
 
```kotlin
@Inject lateinit var dependency: Provider<Dependency>
dependency.get()
```

**Lazy<>**
Dagger инициализирует зависимость при первом вызове get(). Далее Dagger кэширует проинициализированное значение зависимости и при повторном вызове get() выдает закэшированный объект. Если мы к зависимости добавим аннотацию @Singleton, то объект будет кешироваться для всего дерева зависимостей. 
  
```kotlin
@Inject lateinit var dependency: Lazy<Dependency>
dependency.get()
```

**@Inject**  
Базовая аннотация, с помощью которой запрашивается зависимость

**@Module**  
Классы, чьи методы предоставляют зависимости

**@InstallIn**  


**@Provide**  
Метод внутри @Module, говорящий Dagger, как мы хотим сконструировать и предоставить зависимость

**@Binds**  


**@Scope**  
Предоставляют возможность создания глобальных и локальных синглтонов

**@Qualifier**  
Если необходимы разные объекты одного типа

**@Singleton**  
Идентифицирует тип, экземпляр которого инжектор создает только один раз. Дополнительное хранение параметра как кэш в компоненте и не более

**Плюсы Dagger**  
Валидация графа в момент компиляции. Если приложение запустилось, то как минимум всех зависимостей хватает.

# LiveData
[LiveData](https://d.android.com/reference/android/arch/lifecycle/LiveData)  
[LiveData Overview](https://d.android.com/topic/libraries/architecture/livedata)  
[MediatorLiveData](https://d.android.com/reference/android/arch/lifecycle/MediatorLiveData)  

**LiveData**  
Класс, который хранит данные и реализует паттерн `Observable`. LiveData входит в Android Jetpack. Преимущество LiveData перед другими реализациями шаблона Observable в том, что LiveData заточена на работу с жизненными циклами Android компонентов, таких как `Activity`, `Fragment` и `Service`. Для подписки на обновления LiveData используется метод `observe()`, который принимает объект типа `LifecycleOwner` и функциональный интерфейс `Observer`. Интерфейс `LifecycleOwner` реализуется классами Android компонентов, например `AppCompatActivity`, `LifecycleService`, `Fragment`. LiveData доставляет данные только наблюдателям, которые находятся в активном состоянии. Observer входит в активное состояние, когда соответствующий ему lifecycle переходит в состояние `STARTED` или `RESUMED`. LiveData автоматически отписывает наблюдателей, когда их lifecycle переходит в состояние `DESTROYED`.

**В чем разница между LiveData.observe() и LiveData.observeForever()?**  
Метод `LiveData.observe()` принимает два параметра: `lifecycleOwner` и `observer`. LiveData следит за жизненным циклом lifecycleOwner, доставляет ивенты только активным подписчикам и удаляет подписчиков, которые перешли в состояние DESTROYED. Метод `LiveData.observeForever()` принимает один параметр: observer. Этот метод реализует классическую схему шаблона Observer-Observable. Ивенты доставляются подписчику всегда, незавимо от его состояния. Также существует симметричный метод LiveData.removeObserver(), созданный для ручного удаления подписчиков. Обычно метод observeForever() используется в тестах, а не в коде приложения.

**Как правильно подписываться на LiveData во фрагментах?**  
Класс Fragment реализует интерфейс LifecycleOwner, поэтому в метод LiveData.observe() первым параметром можно передавать this, также как в Activity. Но жизненный цикл View отличается от жизненного цикла фрагмента. Ивент из LiveData может прийти после вызова метода onDestroyView(). В этом случае View фрагмента занулится, и при попытке обновления UI будет брошен NullPointerException. Поэтому рекомендуется использовать метод getViewLifecycleOwner(), который возвращает объект LifecycleOwner, ассоциированный с жизненным циклом View.
В этом случае подписываться необходимо в методе onCreateView(), а после вызова onDestroyView() подписчик перейдет в состояние DESTROYED и автоматически отпишется от обновлений LiveData.

**Какие трансформации возможны на LiveData?**  
Трансформации LiveData производятся утилитным классом Transformations. Этот класс имеет три статических функции:
* map() преобразует каждый элемент LiveData. Аналогичен функции map на списках и в RxJava.
* switchMap() преобразует каждый элемент исходной LiveData в новый промежуточный LiveData-стрим. Аналогичен switchMap() в RxJava.
* distinctUntilChanged() не принимает параметров и возвращает новый объект LiveData, который уведомляет об обновлении только если следующий элемент не равен предыдущему. Для сравнения используется equals().

Помимо использования статических методов класса Transformations, можно подключить KTX расширения библиотеки LiveData и получить методы в качестве extension-функций.

**Как объединить несколько LiveData?**  
Для объединения нескольких LiveData используется класс MediatorLiveData. Метод MediatorLiveData.addSource() принимает два параметра: исходный LiveData и функциональный интерфейс Observer, который вызывается при обновлении исходного LiveData. Для объединения двух LiveData нужно добавить исходные LiveData методом addSource(), и на каждый ивент обновлять значение в MediatorLiveData.
Пример на картинке.

**Как создать кастомный transform-оператор LiveData?**  
Кастомный transform-оператор для LiveData создается следующим образом:
1. Объявляется extension-функция на классе LiveData, которая принимает функциональный тип как параметр.
2. Создается MediatorLiveData.
3. На MediatorLiveData вызывается метод addSource(). В этот метод первым аргументом передается LiveData, на который вызывается transform-оператор (т.е. this).
4. Вторым аргументом реализуется логика transform-оператора, с использованием функции, переданной в качестве параметра.

**What is Difference between setValue() and PostValue() in MutableLiveData?**  
Метод setValue должен вызываться из основного потока (main thread). Если нужно установить значение из фонового потока следует использовать postValue().

# Navigation
[Navigation](https://d.android.com/jetpack/androidx/releases/navigation)  
[Get started with the Navigation component](https://d.android.com/guide/navigation/navigation-getting-started)  
[Navigation Component](https://d.android.com/guide/navigation)  
[Navigation best practices for multi-module projects](https://d.android.com/guide/navigation/navigation-multi-module)  
[Animations in Navigation Compose](https://medium.com/androiddevelopers/animations-in-navigation-compose-36d48870776b)

# Paging
[Paging](https://d.android.com/jetpack/androidx/releases/paging)  
[Paging 3 library overview](https://d.android.com/topic/libraries/architecture/paging/v3-overview)

> Чтобы при возврате на фрагмент с пагинацией восстановилась правильная позиция прокрутки нужно избавиться от flatMapLatest.
> viewLifecycleOwner.addRepeatingJob(Lifecycle.State.CREATED) в некоторых случаях может ломать сохранение позиции recyclerview.

# Room
[Room](https://developer.android.com/jetpack/androidx/releases/room)  
[Save data in a local database using Room](https://d.android.com/training/data-storage/room)  
[Habr: Используем join в SQLite-запросах Room для android](https://habr.com/ru/post/570400)

**Room**  
Room реализует уровень абстракции над базой данных SQLite. API библиотеки Room заточено под использование для кэширования данных, полученных с бэкенда. Сегодня Room – это стандарт де-факто при работе с базой данных в Android-приложениях.

**Room Migration**  
[Check Room Diff](https://hrankit.github.io/RoomSQLiteDifferenceFinder)  
Чтобы узнать что за ошибки в миграции необходимо взять из Android Logcat Expected и Found версии миграции и сравнить их через сайт. В Found необходимо заранее убрать ''null'', заменив на 'null'. Как правильно создана таблица можно увидеть в файле миграции, который генерирует студия.
|Type|Summary|
|:---|:---|
|TEXT|val it: String|
|INTEGER|val it: Int, val it: Long, val it: Boolean|
|REAL|val it: Double, val it: Float|

### Migration
[AutoMigration](https://d.android.com/reference/androidx/room/AutoMigration)  
[Medium Room auto-migrations](https://medium.com/androiddevelopers/room-auto-migrations-d5370b0ca6eb)

# SplashScreen
[Migrate your existing splash screen implementation to Android 12](https://d.android.com/about/versions/12/splash-screen-migration)

# Startup  
[Startup](https://d.android.com/jetpack/androidx/releases/startup)  
[App Startup Library](https://d.android.com/topic/libraries/app-startup)

# View Binding
[View Binding](https://d.android.com/topic/libraries/view-binding)  
[ViewBindingPropertyDelegate](https://github.com/androidbroadcast/ViewBindingPropertyDelegate)

**Как использовать ViewBinding внутри View?**  

```Kotlin
private val binding = CustomVidgetBinding.inflate(LayoutInflater.from(context), this, true)
```

**Как использовать ViewBinding внутри Fragment?**  

```Kotlin
private var _binding: FragmentViewBinding? = null
private val binding: FragmentViewBindingget get() = _binding!!

override fun onCreateView(
    inflater: LayoutInflater,
    container: ViewGroup?,
    savedInstanceState: Bundle?
): View {
    _binding = DialogTransactionDetailBinding.inflate(inflater, container, false)
    return binding.root
}

override fun onDestroyView() {
    super.onDestroyView()
    _binding = null
}
```

**Как использовать ViewBinding внутри Activity?**
  
```Kotlin
private lateinit var binding: ActivityViewBinding

override fun onCreate(savedInstanceState: Bundle?) {
    binding = ActivityViewBinding.inflate(layoutInflater)
}
```

**Как использовать ViewBinding внутри ViewHolder?**
  
```Kotlin
override fun createViewHolder(parent: ViewGroup): Holder {
    val binding = ListItemBinding.inflate(
        LayoutInflater.from(parent.context),
        parent,
        false
    )
    return Holder(binding)
}

class Holder(
    private val binding: ListItemBinding
): ViewHolder(binding.root) {
```

# ViewModel
[ViewModel](https://d.android.com/reference/androidx/lifecycle/ViewModel)  
[ViewModel Overview](https://d.android.com/topic/libraries/architecture/viewmodel)  
[AndroidViewModel](https://d.android.com/reference/kotlin/androidx/lifecycle/AndroidViewModel)

**Для чего нужен класс ViewModel?**  
ViewModel – абстрактный класс, упрощающий реализацию паттерна MVVM в Android-приложении. В общем случае ViewModel используется следующим образом: создается наследник класса ViewModel, который реализует VM-логику в MVVM компоненте, объект ViewModel инстанциируется во View-слое (активити или фрагменте) с помощью delegated property viewModels(): val viewModel: MyViewModel by viewModels(), активити или фрагмент использует объект viewModel для получения обновлений UI. Объект, созданный с помощью by viewModels() переживает пересоздание активити и фрагмента при изменении конфигурации (например при повороте экрана). Объект ViewModel уничтожается только в случае, если соответсвующий View-класс не пересоздается. Для активити это происходит, когда вызывается onDestroy() после вызова метода finish(). В случае фрагмента – после вызова onDetach(). При уничтожении объекта ViewModel вызывается метод onCleared().

**What is Android View Model?**  
If you need to use context inside your ViewModel you should use AndroidViewModel (AVM), because it contains the application context. To retrieve the context call getApplication(), otherwise use the regular ViewModel (VM).

**Является ли ViewModel заменой onSaveInstanceState()?**  
Нет. ViewModel и onSaveInstanceState() используются в разных ситуациях. onSaveInstanceState() предназначен для сохранения небольшого количества данных, которые позволяют восстановить состояние UI в следующих случаях: остановка процесса приложения для восстановления ресурсов памяти и изменение конфигурации. Не следует использовать onSaveInstanceState() для сохранения больших массивов данных. ViewModel переживает только изменение конфигурации, но уничтожается при остановке процесса. Это делает ViewModel менее универсальным механизмом, чем onSaveInstanceState(), но позволяет сохранять большие объекты во время изменения конфигурации и пересоздания активити.

**Как ViewModel переживает пересоздание активити?**  
FragmentActivity наследуется от класса ComponentActivity, который реализует метод getViewModelStore(): ViewModelStore интерфейса ViewModelStoreOwner. ComponentActivity использует переопределенный метод Activity.onRetainNonConfigurationInstance() для сохранения объекта ViewModelStore. Этот метод вызывается между onStop() и onDestroy() и возвращает произвольный объект, который сохраняется системой во время пересоздания активити. При вызове getViewModelStore(), ComponentActivity получает сохраненный ViewModelStore с помощью метода getLastNonConfigurationInstance().

[**Как ViewModel переживает пересоздание фрагмента?**](https://itsobes.ru/AndroidSobes/kak-viewmodel-perezhivaet-peresozdanie-fragmenta/)

# ViewPager2
[ViewPager2](https://d.android.com/jetpack/androidx/releases/viewpager2)  
[Migrate from ViewPager to ViewPager2](https://d.android.com/training/animation/vp2-migration)

# WorkManager
[WorkManager](https://d.android.com/jetpack/androidx/releases/work)  
[Schedule tasks with WorkManager](https://d.android.com/topic/libraries/architecture/workmanager)