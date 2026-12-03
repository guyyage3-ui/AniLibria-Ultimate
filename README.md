# AniLibria Ultimate

Неофициальный проект на основе открытого исходного кода AniLibria. Авторские права и лицензия GPL-3.0 сохранены.

## Состав репозитория

- [Android-исходники](AniLibria-Ultimate-Android-Source.zip) — исходный Android-проект с изменениями AniLibria Ultimate.
- [Desktop-исходники](AniLibria-Ultimate-Desktop-Source.zip) — исходный код Windows-приложения на Electron.
- Windows x64 сборка подготовлена отдельно; её размер превышает ограничение обычной загрузки файла в репозиторий. До загрузки в Releases она доступна в локальном архиве сборки.

## Windows Desktop

Распакуй `AniLibria-Ultimate-Desktop-Source.zip`. В папке проекта нужны Node.js 20+ и pnpm:

```powershell
pnpm install
pnpm start
pnpm pack:win
```

Готовая portable-папка создаётся в `release-win-ready\win-unpacked`. Запускай `AniLibria Ultimate.exe`.

Desktop включает каталог и фильтры, темы Liquid Glass/Cyberpunk/Minimal/AMOLED Dark/Classic/Custom, настройки анимации и производительности, локальные профили и рекомендации, историю и продолжение просмотра, плеер HLS, авторизацию AniLibria по одноразовому коду и серверное избранное.

## Android

Распакуй Android-архив и собирай из корня Gradle-проекта:

```powershell
.\gradlew.bat :media-mobile:assembleDebug :app-mobile:assembleDebug :app-tv:assembleDebug
```

Нужны JDK и Android SDK, подходящие проекту. APK в этой сессии не собран, потому что JDK/SDK отсутствовали.

## Текущий статус и ограничения

Проект ещё не завершён. Android-интерфейс не доведён до полного соответствия Desktop. Общая синхронизация между устройствами, загрузка видео, Watch Party и AI-функции не реализованы: используемый API не предоставляет для них необходимой поддержки. Библиотека аккаунта AniLibria и локальная история просмотра — разные функции; серверные возможности зависят от API.

Windows-сборка упакована, но пользовательский вход и реальное воспроизведение HLS здесь не проходили ручную проверку.

## Лицензия и исходный проект

Производные изменения распространяются под GPL-3.0. См. [LICENSE](LICENSE). Исходный проект: [anilibria/anilibria-app](https://github.com/anilibria/anilibria-app).
