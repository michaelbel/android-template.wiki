[**RemoteViews**](https://d.android.com/reference/kotlin/android/widget/RemoteViews)  
View, которая может отображаться в другом процессе. Поддерживает ограниченное количество виджетов. Используется для виджетов или уведомлений. Клики обрабатываются через PendingIntent



# View

[Creating a View Class](https://d.android.com/training/custom-views/create-view)  
[View](https://d.android.com/reference/android/view/View)  
[ViewGroup](https://d.android.com/reference/android/view/ViewGroup)  
[View Binding](https://d.android.com/topic/libraries/view-binding)

[Как создать кастомную View?](https://itsobes.ru/AndroidSobes/kak-sozdat-kastomnuiu-view)  
[Как реализовать метод View.onMeasure()?](https://itsobes.ru/AndroidSobes/kak-realizovat-metod-view-onmeasure)  
[Как реализовать метод View.onDraw()?](https://itsobes.ru/AndroidSobes/kak-realizovat-metod-view-ondraw)  
[В чем разница между invalidate() и requestLayout()?](https://itsobes.ru/AndroidSobes/v-chem-raznitsa-mezhdu-invalidate-i-requestlayout)  
[Как работает метод dispatchTouchEvent()?](https://itsobes.ru/AndroidSobes/kak-rabotaet-metod-dispatchtouchevent)  
[Для чего нужен метод onInterceptTouchEvent()?](https://itsobes.ru/AndroidSobes/dlia-chego-nuzhen-metod-onintercepttouchevent)  
[Для чего нужен метод View.forceLayout()?](https://itsobes.ru/AndroidSobes/dlia-chego-nuzhen-metod-view-forcelayout)  
[Назовите основные MotionEvent Actions](https://itsobes.ru/AndroidSobes/nazovite-osnovnye-motionevent-actions)  
[Как Touch Event доставляется до таргет-view?](https://itsobes.ru/AndroidSobes/kak-touch-event-dostavliaetsia-do-target-view)

**onMeasure()**  

**onLayout()**  

**onDraw()**  

**requestLayout()**  

**invalidate()**  
Вызывает перерисовку view. Результат вызова этого метода – асинхронный вызов `onDraw()`. Используется, когда нужно перерисовать view без изменения размеров, например, когда изменяется цвет бэкграунда

**forceLayout()**  

**dispatchTouchEvent()**  

**onInterceptTouchEvent()**  



# TextView

[**PrecomputedText**](https://d.android.com/reference/android/text/PrecomputedText)
```kotlin
```

[**Spannable**](https://d.android.com/reference/android/text/Spannable)  
Spannable – это интерфейс, характеризующий текст, который имеет стилистическую разметку. Например с помощью Spannable можно создать текст, часть которого окрашена в иной цвет. Метод Spannable.setSpan() принимает произвольный объект типа Object, который используется для разметки. Этот метод не бросает исключений. Классы, которые реализуют интерфейс Spannable, должны игнорировать неподдерживаемые объекты разметки. [ForegroundColorSpan](https://d.android.com/reference/kotlin/android/text/style/ForegroundColorSpan) – один из примеров класса-разметки. Этот класс используется для изменения цвета текста

**Compound Drawable**  
Это drawable, который можно добавить в TextView. Эффективнее, чем использовать LinearLayout



# RecyclerView

[**RecyclerView**](https://d.android.com/reference/kotlin/androidx/recyclerview/widget/RecyclerView)  
Улучшенная замена ListView. Bмеет более гибкий API, хороший дизайн, соответствует принципу единственной ответственности. Переиспользует viewholders при скролле. Разделяет хранение и отображение данных. Можно изменить UI в runtime с помощью LayoutManager. Логика анимаций вынесена в ItemAnimator

**DiffUtil**  
Для оптимизации: метод areContentTheSame проверяет только те поля объекта, которые видны на экране

**setHasFixedSize**  
Если true - никакой контент или дочерние view внутри RecyclerView не влияют на его высоту или ширину. Владея этой информацией, RecyclerView не выполнит лишние измерения

**setHasStableIds**  
Если true - сообщает RecyclerView, что нужно ориентироваться, помимо позиций, ещё и на stableId элементов. Рекомендуется использовать stableId для каждого ViewHolder — это помогает RecyclerView переиспользовать view, если меняется список

**setNestedScrollingEnabled**  
Если вам не нужно, чтобы этот контейнер прокручивался внутри другого скролла, тогда передавайте false. Отключение позволяет не выполнять дополнительные вычисления для жестов

**Предзагрузка?**  
**ViewPool?**  
**Prerender animations**



# ScrollView

[ScrollView](https://d.android.com/reference/android/widget/ScrollView)  
[NestedScrollView](https://d.android.com/reference/androidx/core/widget/NestedScrollView)

**fillViewport**  
Определяет, должно ли ScrollView растягивать свое содержимое для заполнения области просмотра



# Constraintlayout

**Constraintlayout**  
ViewGroup, которая позволяет гибко размещать и изменять размеры виджетов

[**Guideline**](https://d.android.com/reference/androidx/constraintlayout/widget/Guideline)  
Вспомогательный класс, работающий внутри Constraintlayout. Виджеты могут использовать Guideline для позиционирования

**Flow**  
Позволяет размещать виджеты, на которые есть ссылки, горизонтально или вертикально, подобно цепочке

**chain**  
Группа виджетов, связанных друг с другом двунаправленными ограничениями

**baseline**  

**guideline**  



# CoordinatorLayout

[**CoordinatorLayout**](https://d.android.com/reference/androidx/coordinatorlayout/widget/CoordinatorLayout)  
Сверхмощный FrameLayout. Предназначен для взаимодействия дочерних виджетов между собой, например: drawer layout, floatingactionbutton