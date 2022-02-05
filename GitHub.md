[How To Securely Build and Sign Your Android App With GitHub Actions](https://proandroiddev.com/how-to-securely-build-and-sign-your-android-app-with-github-actions-ad5323452ce)

# GitFlow

## Codeowners
.github/codeowners  
```yml
* @michaelbel
```

## Pull Request Template
.github/pull_request_template
```yml
**Task:**

**Screenshots:**
```

## Issue Template
[Configuring issue templates for your repository](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository). 

## Sponsorships

## Discussions

## Dependabot
.github/dependabot.yml
```yml
version: 2
updates:
  - package-ecosystem: gradle
    directory: "/"
    schedule:
      interval: "daily"
      time: "10:00"
    open-pull-requests-limit: 1000
    reviewers:
      - "michaelbel"
    assignees:
      - "michaelbel"
```

# GitHub Actions

### Cancel Previews Runs
```yml
- name: Cancel Previous Runs
  uses: styfle/cancel-workflow-action@0.9.1
  with:
    access_token: ${{ github.token }}
```

### Checkout Repo
### Setup JDK
### Decode Keystore File
### Set Decoded File Location as Environment
### Expose Version Name
### Build Debug Artifacts
### Build Release Artifacts
### Build Bundle Artifacts
### Upload Artifacts to Outputs
### Download a Build Artifact
### Create GitHub Release
### Distribute Artifacts via Firebase AppDistribution
### Push Telegram Message







1. Настраиваем `signinConfig` в `build.gradle`. Берем переменные из локального файла, если он есть и из `Actions Secret`, если сборка удаленная.
2. Перейти в `Settings` — `Secrets` и добавить переменные `keyAlias`, `keyPassword` и `storePassword`.
3. С помощью [этого сайта](https://www.base64decode.org) кодируем файл .jks