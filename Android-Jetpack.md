## Links
[Android Jetpack](https://developer.android.com/jetpack)  

# App Startup
[App Startup Library](https://developer.android.com/topic/libraries/app-startup)

# CameraX
[CameraX overview](https://developer.android.com/training/camerax)

# DataStore
[DataStore Library](https://developer.android.com/topic/libraries/architecture/datastore)

# Navigation
[Get started with the Navigation component](https://developer.android.com/guide/navigation/navigation-getting-started)  
[Navigation Component](https://developer.android.com/guide/navigation)

# Paging
[Paging 3 library overview](https://developer.android.com/topic/libraries/architecture/paging/v3-overview)

![screenshot](https://prntscr.com/12l557l)
1. Чтобы при возврате на фрагмент с пагинацией восстановилась правильная позиция прокрутки нужно избавиться от flatMapLatest.
2. viewLifecycleOwner.addRepeatingJob(Lifecycle.State.CREATED) в некоторых случаях может ломать сохранение позиции recyclerview

# ViewModel
https://developer.android.com/reference/androidx/lifecycle/ViewModel

https://developer.android.com/topic/libraries/architecture/viewmodel

https://developer.android.com/reference/kotlin/androidx/lifecycle/AndroidViewModel

https://developer.android.com/reference/android/arch/lifecycle/AndroidViewModel

AndroidViewModel - 
viewModelScope - 

# Room
[Save data in a local database using Room](https://developer.android.com/training/data-storage/room)

# WorkManager
[Schedule tasks with WorkManager](https://developer.android.com/topic/libraries/architecture/workmanager)