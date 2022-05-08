[**Android Jetpack**](https://d.android.com/jetpack)  
Набор библиотек и инструментов, созданный командой Google для упрощения разработки под Android. Jetpack-библиотеки используют пакет androidx.*. Support-библиотеки также стали частью Jetpack



# Compose

[**Compose**](https://d.android.com/jetpack/compose)  
Cовременный декларативный набор инструментов для создания пользовательского интерфейса Android. Упрощает проектирование, связанное с созданием и обновлением пользовательских интерфейсов

[**Accompanist**](https://google.github.io/accompanist)  
Группа библиотек, целью которых является дополнение Jetpack Compose функциями, которые обычно требуются разработчикам, но пока недоступны

[**Immutable**](https://d.android.com/reference/kotlin/androidx/compose/runtime/Immutable)  



# Hilt

[Dependency injection with Hilt](https://d.android.com/training/dependency-injection/hilt-android)

Достоинства: валидация графа в момент компиляции. Если приложение запустилось, то как минимум всех зависимостей хватает.  
Недостатки: кодогенерация, замедляющая время сборки

**@HiltAndroidApp**  
Запускает генерацию кода Hilt. Базовый класс приложения служит контейнером зависимостей на уровне приложения

**@AndroidEntryPoint**  
Создает отдельный компонент Hilt для класса и предоставляет для него зависимости. Поддерживает: Activity, Fragment, View, Service, BroadcastReceiver, ViewModel

**@HiltViewModel**  
Предоставляет зависимости для ViewModel

**@Inject**  
Базовая аннотация, с помощью которой запрашивается зависимость

**@Module**  
Информирует Hilt о том, как предоставлять зависимости определенных типов

**@InstallIn**  
Информирует в каком классе Android будет использоваться или устанавливаться каждый модуль. SingletonComponent (Application), ViewModelComponent (ViewModel), ActivityComponent (Activity), FragmentComponent (Fragment), ViewComponent (View), ServiceComponent (Service)

**@Binds**  
Сообщает Hilt какую реализацию использовать, когда ему нужно предоставить реализацию интерфейса

**@Provide**  
Сообщает Hilt о том, как предоставлять экземпляры этого типа. Внедрение зависимостей в конструктор невозможно, если класс получен из внешней библиотеки (Room, Retrofit)

**@Qualifier**  
Позволяет предоставлять различные реализации одного и того же типа в качестве зависимостей

**@ApplicationContext**  
Переопределенный квалификатор контекста приложения

**@ActivityContext**  
Переопределенный квалификатор контекста активити

**Component scopes**  
По умолчанию все привязки в Hilt не имеют области действия. Это означает, что каждый раз, когда ваше приложение запрашивает привязку, Hilt создает новый экземпляр нужного типа. Hilt позволяет привязать область действия к определенному компоненту. Hilt создает привязку с ограниченной областью только один раз для каждого экземпляра компонента, на который распространяется привязка, и все запросы для этой привязки используют один и тот же экземпляр

| Android class | Generated component | Scope |
|:---|:---|:---|
| Application |	SingletonComponent | @Singleton |
| Activity | ActivityRetainedComponent | @ActivityRetainedScoped |
| ViewModel | ViewModelComponent | @ViewModelScoped |
| Activity | ActivityComponent | @ActivityScoped |
| Fragment | FragmentComponent | @FragmentScoped |
| View | ViewComponent | @ViewScoped |
| View annotated with @WithFragmentBindings | ViewWithFragmentComponent | @ViewScoped |
| Service | ServiceComponent | @ServiceScoped |

**Отложенная инициализация**  
Одна из распространенных наших разработческих проблем — это долгий старт приложения. Обычно причина в одном — мы слишком много всего грузим и инициализируем при старте. Кроме того, Dagger2 строит граф зависимостей в основном потоке. И часто далеко не все конструируемые Даггером объекты нужны сразу же. Поэтому библиотека дает нам возможность отложить инициализацию объекта до первого вызова с помощью интерфейсов `Provider<>` и `Lazy<>`

**Provider<>**  
До первого вызова get() Dagger не инициализирует данную зависимость. Но при каждом последующем вызове get() будет создаваться новый экземпляр зависимости. Provider нужен, когда мы провайдим какую-то мутабельную зависимость, меняющую свое состояние в течении времени, и при каждом обращении нам необходимо получать актуальное состояние
```kotlin
@Inject lateinit var dependency: Provider<Dependency>
dependency.get()
```

**Lazy<>**  
Dagger инициализирует зависимость при первом вызове get(). Далее Dagger кэширует проинициализированное значение зависимости и при повторном вызове get() выдает закэшированный объект. Если мы к зависимости добавим аннотацию @Singleton, то объект будет кешироваться для всего дерева зависимостей
```kotlin
@Inject lateinit var dependency: Lazy<Dependency>
dependency.get()
```

**Subcomponents**  



# LiveData

[**LiveData**](https://d.android.com/reference/android/arch/lifecycle/LiveData)  
Класс, который хранит данные и реализует паттерн Observable. LiveData учитывает жизненный цикл компонентов Android

**MediatorLiveData**  
Подкласс LiveData, который может наблюдать за другими объектами LiveData и реагировать на изменения в них. Объединяет несколько LiveData в один объект

**observe**  
Добавляет наблюдателя в список, события отправляются в главный поток, если у LiveData уже установлены данные, они будут доставлены наблюдателю. Будет получать события, пока находится в состоянии STARTED или RESUMED, будет автоматически удален при переходе в состояние DESTROYED. Если наблюдатель не активен - данные не доставляются, когда станет активен получит последние доступные данные

**observeForever**  
Добавляет наблюдателя в список, метот работает как observe, который всегда активен. Будет получать все события и никогда не будет автоматически удален. Чтобы прекратить наблюдение нужно вручную вызвать removeObserver. Используется в тестах

**viewLifecycleOwner**  
Класс Fragment реализует интерфейс LifecycleOwner, поэтому в метод LiveData.observe() первым параметром можно передавать this, также как в Activity. Но жизненный цикл View отличается от жизненного цикла фрагмента. Ивент из LiveData может прийти после вызова метода onDestroyView(). В этом случае View фрагмента занулится, и при попытке обновления UI будет брошен NullPointerException. Поэтому рекомендуется использовать метод viewLifecycleOwner, который возвращает объект LifecycleOwner, ассоциированный с жизненным циклом View

**setValue(T)**  
Устанавливает значение в LiveData. Если есть активные наблюдатели, значение будет отправлено им. Этот метод должен вызываться из главного потока

**postValue(T)**  
Устанавливает значение в LiveData. Метод можно вызвать из фонового потока

**map**  
Применяет заданную функцию на главном потоке к каждому значению, выдаваемому источником LiveData, и возвращает LiveData, который выдает результат преобразования

**switchMap**  
Преобразует каждый элемент исходной LiveData в новый промежуточный LiveData-стрим

**distinctUntilChanged**  
Возвращает новое значение, только если оно != предыдущему, для сравнения используется equals()

```kotlin
private val numberMutableLiveData: MutableLiveData<Number> = MutableLiveData(0)
val numberLiveData: LiveData<Number> = numberMutableLiveData

numberMutableLiveData.value = 100
numberMutableLiveData.postValue(100)

numberLiveData.observe(viewLifecycleOwner, Observer { number: Number ->
    println(number)
})
```



# Navigation

[**Navigation**](https://d.android.com/guide/navigation)  



# Paging

[**Paging**](https://d.android.com/topic/libraries/architecture/paging/v3-overview)  

> Чтобы при возврате на фрагмент с пагинацией восстановилась правильная позиция прокрутки нужно избавиться от flatMapLatest.
> viewLifecycleOwner.addRepeatingJob(Lifecycle.State.CREATED) в некоторых случаях может ломать сохранение позиции recyclerview.



# Room

**Room**  
Room реализует уровень абстракции над базой данных SQLite. API библиотеки Room заточено под использование для кэширования данных, полученных с бэкенда. Сегодня Room – это стандарт де-факто при работе с базой данных в Android-приложениях

**@Entity**  

**@Dao**  

**Room Migration**  
[Check Room Diff](https://hrankit.github.io/RoomSQLiteDifferenceFinder)  
Чтобы узнать что за ошибки в миграции необходимо взять из Android Logcat Expected и Found версии миграции и сравнить их через сайт. В Found необходимо заранее убрать ''null'', заменив на 'null'. Как правильно создана таблица можно увидеть в файле миграции, который генерирует студия.
|Type|Summary|
|:---|:---|
|TEXT|val it: String|
|INTEGER|val it: Int, val it: Long, val it: Boolean|
|REAL|val it: Double, val it: Float|



# ViewModel

**ViewModel**  
Предназначен для хранения данных, связанных с Ui и управления ими с учетом жизненного цикла. Позволяет данным сохраняться после изменения конфигурации.  
Под капотом?

**AndroidViewModel**  
ViewModel с контекстом приложения

**Является ли ViewModel заменой onSaveInstanceState()?**  
Нет. ViewModel и onSaveInstanceState() используются в разных ситуациях. onSaveInstanceState() предназначен для сохранения небольшого количества данных, которые позволяют восстановить состояние UI в следующих случаях: остановка процесса приложения для восстановления ресурсов памяти и изменение конфигурации. Не следует использовать onSaveInstanceState() для сохранения больших массивов данных. ViewModel переживает только изменение конфигурации, но уничтожается при остановке процесса. Это делает ViewModel менее универсальным механизмом, чем onSaveInstanceState(), но позволяет сохранять большие объекты во время изменения конфигурации и пересоздания активити.

**Как ViewModel переживает пересоздание активити?**  
FragmentActivity наследуется от класса ComponentActivity, который реализует метод getViewModelStore(): ViewModelStore интерфейса ViewModelStoreOwner. ComponentActivity использует переопределенный метод Activity.onRetainNonConfigurationInstance() для сохранения объекта ViewModelStore. Этот метод вызывается между onStop() и onDestroy() и возвращает произвольный объект, который сохраняется системой во время пересоздания активити. При вызове getViewModelStore(), ComponentActivity получает сохраненный ViewModelStore с помощью метода getLastNonConfigurationInstance().

[**Как ViewModel переживает пересоздание фрагмента?**](https://itsobes.ru/AndroidSobes/kak-viewmodel-perezhivaet-peresozdanie-fragmenta)



# WorkManager

Под капотом?



# View Binding

[**View Binding**](https://d.android.com/topic/libraries/view-binding)  
Привязка, упрощающая взаимодействие с view, объявленными в XML. Объявляется в Gradle-модуле и создает класс привязки для каждого файла разметки. Экземпляр класса привязки содержит прямые ссылки на все представления, имеющие идентификатор в соответствующем макете

**Activity**
```Kotlin
private lateinit var binding: ActivityViewBinding

override fun onCreate(savedInstanceState: Bundle?) {
    binding = ActivityViewBinding.inflate(layoutInflater)
}
```

**Fragment**  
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

**View**  
```Kotlin
private val binding = CustomVidgetBinding.inflate(LayoutInflater.from(context), this, true)
```

**ViewHolder**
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