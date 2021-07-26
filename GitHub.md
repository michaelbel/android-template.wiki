## GitFlow
.github/CODEOWNERS  
`* @michaelbel`

## GitHub Actions
1. Настраиваем `signinConfig` в `build.gradle`. Берем переменные из локального файла, если он есть и из `Actions Secret`, если сборка удаленная.
1. Перейти в `Settings` — `Secrets` и добавить переменные `keyAlias`, `keyPassword` и `storePassword`.