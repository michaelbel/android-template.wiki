[RxJava: Reactive Extensions for the JVM](https://github.com/ReactiveX/RxJava)

**Streams**  
Observable, Single, Completable, Maybe, Flowable

**Subjects**  
Subject – это абстрактный класс в RxJava, одновременно расширяющий класс Observable и реализующий интерфейс Observer. Subject – это hot observable. Виды: Publish, Replay, Behavior, Async, Unicast

**subscribeOn**  

**observeOn**  

**Schedulers⁠.io()**  

**Schedulers⁠.computation()**  

**flatMap()**  

**concatMap()**  

**switchMap()**  



***



# Disposable

**Disposable**  
Интерфейс с методами dispose() и isDisposed(). Работае как оболочка над другими операторами

**CompositeDisposable**  
Объединяет несколько disposable, которые могут быть удалены одновременно



# Observable

Представляет стрим объектов. Подписчики на Observable имеют коллбэки onNext(value), onComplete(), onError(throwable). onNext() может не вызываться, или вызываться произвольное количество раз. При завершении стрима вызывается onComplete() или onError()



# Single

Отправляет объект, который принимается в коллбэке onSuccess(value), или бросает исключение в коллбэк onError(throwable) в случае ошибки



# Completable

Не возвращает никакого значения. На подписчиках вызывается onComplete() при удачном завершении или onError(throwable) в случае ошибки



# Maybe

Может отработать как Single или как Completable. На подписчиках вызывается один из трех коллбэков: onSuccess(value), onComplete() без какого-либо значения, или onError(throwable). Каждый из коллбэков может быть вызван один раз или не вызван вообще



# Flowable

Работает как Observable, но поддерживает backpressure по умолчанию

**Backpressure**  
Это ситуация, когда Rx-продюсер производит больше элементов, чем может обработать консьюмер. Например Observable создает 1000 элементов в секунду, а Observer обрабатывает 1 элемент в секунду. Observable имеет бесконечный буфер, в который будут добавляться элементы до тех пор, пока не случится OutOfMemoryError. В случаях когда возможна ситуация backpressure, следует использовать Flowable в качестве Rx-стрима. Flowable можно создать из Observable методом toFlowable(), который принимает объект типа BackpressureStrategy как параметр. BackpressureStrategy – это enum, который задает стратегию обработки backpressure. Значения BackpressureStrategy:  
MISSING. Продюсер не имеет стратегию работы с backpressure. В этом случае консьюмер должен решать проблему переполнения. Эта конфигурация полезна в случае, когда обработка backpressure задается операторами onBackpressure...(). Если backpressure не обрабатывается, то будет брошено исключение MissingBackpressureException    
• BackpressureStrategy.ERROR. В случае backpressure бросается исключение MissingBackpressureException  
• BackpressureStrategy.BUFFER. Все элементы добавляются в буфер, пока не будут обработаны консьюмером  
• BackpressureStrategy.DROP. Все новые элементы, которые консьюмер не успевает обработать, удаляются и не доставляются консьюмеру  
• BackpressureStrategy.LATEST. Стратегия противоположная Drop. Консьюмер получает только самый последний элемент, созданный продюсером, когда освобождается



# PublishSubject

Подписчики получают новые данные с момента подписки. PublishSubject не кэширует и не рассылает прошлые элементы (студент слушает лекцию с того момента, как вошел в аудиторию)



# ReplaySubject

Подписчики получают все данные, отправленные до подписки и все новые данные с момента подписки (студент опоздал на лекцию, но получает ее содержимое с самого начала). Если ReplaySubject создается фабричным методом createWithSize(size: Int), то подписчики будут получать только заданное количество элементов, отправленных в прошлом



# BehaviorSubject

Подписчики получат последний элемент данных, разосланный до подписки и все новые данные с момента подписки



# AsyncSubject

Подписчики получат только самый последний элемент данных, который был отправлен перед вызовом onComplete() (студент пришел на пару и получил только домашку)



# UnicastSubject

Работает также как ReplaySubject, но может иметь только одного подписчика. Все последующие подписчики получают onError() с IllegalStateException