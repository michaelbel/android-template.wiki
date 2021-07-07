## Extension Functions
[Kotlin Extensions﻿ Site](https://kotlinlang.ru/docs/reference/extensions.html)  
Kotlin позволяет расширять класс путём добавления нового функционала, не наследуясь от этого класса. Kotlin поддерживает функции-расширения и свойства-расширения. Для того, чтобы объявить функцию-расширение, нам нужно указать в качестве префикса расширяемый тип. Расширения вычисляются статически. Расширения на самом деле не проводят никаких модификаций с классами, которые они расширяют. Объявляя расширение, вы создаёте новую функцию, а не новый член класса.

## Null Safety
[Kotlin Null-Safety Site](https://kotlinlang.ru/docs/reference/null-safety.html)  
Система типов Kotlin различает ссылки на те, которые могут иметь значение null (nullable ссылки) и те, которые таковыми быть не могут (non-null ссылки). Безопасные вызовы `?.` полезны в цепочках. Элвис-оператор `?:` — если у нас есть nullable ссылка, мы можем либо провести проверку этой ссылки и использовать её, либо использовать non-null значение.

***

# Features
Lambda expressions - 
Inline functions - 
Null-safety - 
Smart casts - 
String templates - 
Properties - 
Primary constructors - 
First-class delegation - 
Data classes - 
Coroutines - 
Sealed classes
List & MutableList

# Coroutines
[**Coroutines on Android**](https://developer.android.com/kotlin/coroutines)  
[**Flows on Android**](https://developer.android.com/kotlin/flow)  
[**Use Kotlin coroutines with Architecture components**](https://developer.android.com/topic/libraries/architecture/coroutines)  
[**Best practices for coroutines in Android**](https://developer.android.com/kotlin/coroutines/coroutines-best-practices)

## Dispatchers
**Dispatcher Default** —  
**Dispatcher Main** —  
**Dispatcher IO** —  

## Scopes
[Scope Functions](https://kotlinlang.org/docs/reference/scope-functions.html)  
**GlobalScope** —  
**CoroutineScope** —  

# Inline Function

# Delegates

# Sequences

# Sealed classes

# Unit, Any, Nothing

# Parcelize
[Parcelable implementation generator](https://developer.android.com/kotlin/parcelize)

## Keywords and operators
https://kotlinlang.ru/docs/reference/keyword-reference.html

**break** - завершает выполнение цикла
**continue** - переходит к следующему шагу ближайшего вложенного цикла
**throw** - вызывает исключение
**typealias** - объявляет псевдоним типа
**Notning** - тип, наследуемый от Any. Который никогда не возвращает управление назад. Используют для методов Error, которые пробрасывают ошибку. Никогда ничего не вернет. Это как прыгнуть с обрыва. Unit - прыгнуть с обрыва на веревке и вернуться назад без результата.

Модификаторы

**crossline** - запрещает нелокальные возвраты в лямбде, передаваемом встроенной функции
**infix** - позволяет вызывать функцию в инфиксной записи
**inline** - указывает компилятору встроить функцию и лямбда-выражение на стороне вызова
**open** - позволяет создавать подклассы класса или переопределять элемент
**operator** - обозначает функцию как перегрузку оператора или реализацию соглашения
**reified** - обозначает параметр типа встроенной функции, как доступная во время выполнения
**sealed** - объявляет изолированный класс (класс с ограниченным подклассом)
**suspend** - обозначает функцию или лямбда как приостанавливаемую (используется как сопрограмма)

Special Identifiers

**field** - используется внутри метода доступа свойства для ссылки на backing field свойства
**it** - используется внутри лямбды, чтобы косвенно ссылаться на ее параметр

object
**Any** - как Object в Java

**let** - 
**run** - 
**with** - позволяет выполнить несколько операций над одним объектом, не повторяя его имени. Функция принимает два аргумента - объект и лямбда-выражение. Первый аргумент преобразуется в получатель лямбда-выражения. К получателю можно обращаться через this.
apply - работает почти так же, как with, но возвращает объект, переданный в аргументе. Полезна в тех случаях, когда требуется создание экземпляра, у которого следует инициализировать некоторые свойства.
**also** - метод для обмена значениями между двумя переменными без участия третьей переменной.
**takeIf** - 
**takeUnless** - 