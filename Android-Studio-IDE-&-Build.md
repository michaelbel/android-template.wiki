[**Configure your build**](https://d.android.com/studio/build)  
[**Connect to a device over Wi-Fi (Android 11+)**](https://d.android.com/studio/command-line/adb#connect-to-a-device-over-wi-fi-android-11+)

***

## Studio
Проверить новые версии зависимостей  
**File** -> **Project Structure** -> **Suggestions**

## Gradle Plugin
[Gradle Plugin Release Notes](https://d.android.com/studio/releases/gradle-plugin)

## Configure build variants
[Configure build variants](https://d.android.com/studio/build/build-variants)

## ProGuard
[Shrink, obfuscate, and optimize your app](https://d.android.com/studio/build/shrink-code)  
Proguard — инструмент оптимизации и обфускации (запутывание) Java кода. Proguard удаляет неиспользуемые классы и методы из уже скомпилированного приложения. Это позволяло решать проблему 64К методов до появления MultiDex. Java- и Dalvik-байткод легко декомпилировать. Для серверного Java-приложения это не проблема, а вот к байткоду приложения под Android доступ имеет любой пользователь.
Proguard обфусцирует код, что усложняет задачу декомпиляции. Этот инструмент обрабатывает уже скомпилированный Java код, так что он должен работать с любым JVM языком. Точнее сказать, сам язык для Proguard безразличен, важен только байткод. Все манипуляции Proguard-а с байткодом можно разделить на 3 основных категории: Code shrinking, Optimisation и Obfuscation.
* Code shrinking — Да, довольно странная затея писать код, а потом его удалять, но это реальность Android-разработки. Речь, конечно, не о собственноручно написанном коде (хотя и такое бывает), а о тоннах мертвого груза, который приносят библиотеки всех сортов. Guava, Apache Commons, Google Play Services и другие ребята могут раздуть размер apk файла с 500кб до пары десятков мегабайт. Порой это заходит так далеко, что программа не может скомпилироваться из-за превышения Dalvik methods limit. Proguard поможет удалить весь неиспользуемый код и сократить размер приложения обратно до нескольких мегабайт.
* Optimisation — Помимо удаления ненужного кода, Proguard может оптимизировать код оставшийся. В его арсенале имеется control flow analysis, data-flow analysis, partial evaluation, static single assignment, global value numbering, liveness analysis. Proguard умеет выполнять peephole-оптимизации, уменьшать количество аллокаций переменных, упрощать хвостовые рекурсии и многое другое (wiki). Помимо таких общих операций, у Proguard есть оптимизации, полезные именно для Android-платформы, например, замена enum классов int-ами, удаление логгирующих инструкций.
* Obfuscation — Напоследок, Proguard может превратить весь ваш код в нечитабельное месиво переименовав все классы, методы и поля в наборы случайных (на самом деле не совсем случайных) букв. Это очень полезная опция, так как декомпилировать ваш apk-файл может любой желающий, а разбираться в обфусцированном коде хватит терпения не у каждого.

**Проблема 64k методов** — 

## Lint
[Improve your code with lint checks](https://d.android.com/studio/write/lint)  
[Lint Issue Index](http://googlesamples.github.io/android-custom-lint-rules/checks/index.md)