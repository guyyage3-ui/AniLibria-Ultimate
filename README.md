# AniLibria Ultimate

Неофициальный проект на основе открытого исходного кода AniLibria. Авторские права и лицензия GPL-3.0 сохранены.

## Состав проекта

- [Android-исходники](AniLibria-Ultimate-Android-Source-v2.zip) — Android-приложение на базе официального проекта.
- [Desktop-исходники](AniLibria-Ultimate-Desktop-Source-v2.zip) — настольное приложение на Electron.
- [Windows x64 preview](https://github.com/guyyage3-ui/AniLibria-Ultimate/releases/tag/v0.1.0-preview) — предварительная portable-сборка.

## Desktop

Распакуй Desktop-архив. Нужны Node.js 20+ и pnpm:

```powershell
pnpm install
pnpm start
pnpm pack:win
```

Возможности: каталог и расписание AniLibria, темы и анимации, локальные профили/списки/история, рекомендации на основе локальных данных, HLS-плеер, вход по одноразовому коду и серверная библиотека избранного аккаунта с постраничной загрузкой. Локальная история и списки не синхронизируются с аккаунтом.

## Android

Из корня Android-проекта, при установленных JDK и Android SDK:

```powershell
.\\gradlew.bat :media-mobile:assembleDebug :app-mobile:assembleDebug :app-tv:assembleDebug
```

В этой рабочей сессии APK не собран: JDK и Android SDK не были доступны.

## Статус и ограничения

Опубликованная Windows-сборка — предварительная; вход и воспроизведение HLS не проверялись вручную. Для актуальных изменений Desktop используй архив исходников выше и собери приложение локально. Синхронизация прогресса, загрузки, Watch Party и AI-функции не реализованы и не представлены как работающие.

## Лицензия

Производные изменения распространяются под GPL-3.0. См. [LICENSE](LICENSE). Исходный проект: [anilibria/anilibria-app](https://github.com/anilibria/anilibria-app).
