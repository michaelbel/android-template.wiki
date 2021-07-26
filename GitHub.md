## GitFlow
.github/CODEOWNERS  
`* @michaelbel`

## GitHub Actions
1. Настраиваем `signinConfig` в `build.gradle`. Берем переменные из локального файла, если он есть и из `Actions Secret`, если сборка удаленная.
2. Перейти в `Settings` — `Secrets` и добавить переменные `keyAlias`, `keyPassword` и `storePassword`.
3. С помощью [этого сайта](https://www.base64decode.org) кодируем файл .jks