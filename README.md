# AniLibria Ultimate

Неофициальный проект на основе открытого исходного кода AniLibria. Авторские права и лицензия GPL-3.0 сохранены.

## Скачать предварительную сборку

Все файлы находятся на странице [релиза v0.1.1-preview](https://github.com/guyyage3-ui/AniLibria-Ultimate/releases/tag/v0.1.1-preview):

- Windows x64 portable архив.
- Android APK для телефона.
- Android APK для Android TV.

Android APK подписаны debug-ключом и подходят для ручной проверки, но не для публикации в магазине.

## Исходники

- [Android-исходники](AniLibria-Ultimate-Android-Source-v2.zip) — официальный Android-проект с изменениями AniLibria Ultimate.
- [Desktop-исходники](AniLibria-Ultimate-Desktop-Source-v2.zip) — приложение на Electron.

## Возможности Desktop

Каталог и расписание AniLibria, темы и анимации, локальные профили/списки/история, рекомендации по локальным данным, HLS-плеер, вход по одноразовому коду и серверная библиотека избранного аккаунта с постраничной загрузкой. История и локальные списки хранятся на устройстве.

Чтобы запустить Desktop из исходников, нужны Node.js 20+ и pnpm:

```powershell
pnpm install
pnpm start
pnpm pack:win
```

## Сборка Android

Сборка проверена на JDK 17 и Android SDK Platform 36 / Build Tools 36.0.0:

```powershell
.\\gradlew.bat :media-mobile:assembleDebug :app-mobile:assembleDebug :app-tv:assembleDebug
```

Команда создаёт варианты APK для телефона и ТВ в соответствующих папках `build/outputs/apk/`.

## Ограничения preview

Вход в аккаунт и реальное HLS-воспроизведение не проверялись вручную. APK подписаны debug-ключом и не подготовлены к публикации в магазине. Синхронизация прогресса, загрузки видео, Watch Party и AI-функции не реализованы и не представлены как работающие.

## Лицензия

Производные изменения распространяются под GPL-3.0. См. [LICENSE](LICENSE). Исходный проект: [anilibria/anilibria-app](https://github.com/anilibria/anilibria-app).
