[Migrate your build configuration from Groovy to KTS ](https://d.android.com/studio/build/migrate-to-kts)

**Git commits count**  
```kotlin
val gitVersion: Int by lazy {
    val stdout = ByteArrayOutputStream()
    rootProject.exec {
        commandLine("git", "rev-list", "--count", "HEAD")
        standardOutput = stdout
    }
    stdout.toString().trim().toInt()
}
```