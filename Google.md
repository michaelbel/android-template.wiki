[Gson](https://github.com/google/gson)  
[Protocol Buffers](https://github.com/protocolbuffers/protobuf)  
[Kotlin Symbol Processing API](https://github.com/google/ksp)  



# ExoPlayer

[ExoPlayer Site](https://exoplayer.dev)  
[ExoPlayer Guide](https://developer.android.com/guide/topics/media/exoplayer)  
[Media streaming with ExoPlayer](https://developer.android.com/codelabs/exoplayer-intro)  



# Material
[Material Design for Android](https://d.android.com/guide/topics/ui/look-and-feel)  
[Getting started with Material Components for Android](https://material.io/develop/android/docs/getting-started)  
[Responsive layouts for large screen development](https://d.android.com/large-screens)

Firebase

# AppDestribution

[Firebase AppDestribution Introduction](https://firebase.google.com/docs/app-distribution)  

`./gradlew assembleRelease` — создать сборку  
`./gradlew appDistributionLogin` — зарегистрировать приложение  
`./gradlew appDistributionUploadRelease` — загрузить сборку в AppTester  

1: Зарегистрировать аккаунт FirebaseAppDistribution с правами на публикацию в Google Cloud Console  
2: Во вкладке KEYS добавить ключ Json, он сразу загрузится, установить его в gradle как serviceCredentialsFile  
3: Сборки можно загружать напрямую на сайте firebase, без gradle