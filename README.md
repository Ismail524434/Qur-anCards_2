# Слова Корана — 1000 слов (мобильная версия)

Папка `www/` — само приложение (index.html, style.css, app.js + иконки и файлы для установки).
Всё остальное нужно только для сборки APK / iOS.

## Что изменено для телефонов
- Нативная озвучка в APK/iOS через плагин `@capacitor-community/text-to-speech` (в обычном браузере остаётся прежняя).
- Отступы под «чёлку» и системные панели, нормальный масштаб, без зума при вводе текста.
- Установка как приложение из браузера (PWA): манифест, иконки, работа без интернета после первой загрузки.

## Вариант 1 (самый простой, для Android и iPhone): через браузер
1. Выложи содержимое папки `www/` на GitHub Pages (в корень сайта).
2. Android (Chrome): меню ⋮ → «Установить приложение».
3. iPhone (Safari): «Поделиться» → «На экран “Домой”».
Озвучка работает голосами телефона. Арабский голос на iPhone: Настройки → Универсальный доступ → Речь → Голоса → Арабский.

## Вариант 2: APK для Android
Нужны: Node.js и Android Studio.

```bash
npm install @capacitor/core @capacitor/cli @capacitor/android @capacitor-community/text-to-speech
npx cap add android
npx cap sync
```

Затем в файле `android/app/src/main/AndroidManifest.xml`, внутри `<manifest>` (рядом с `<application>`), добавь:

```xml
<queries>
  <intent>
    <action android:name="android.intent.action.TTS_SERVICE" />
  </intent>
</queries>
```

Без этого блока озвучка на Android 11+ может молчать.

Сборка: `npx cap open android` → в Android Studio «Build → Build Bundle(s) / APK(s) → Build APK(s)».
Готовый файл: `android/app/build/outputs/apk/debug/app-debug.apk` — его можно ставить на телефон.
Для публикации в Google Play нужна подписанная release-сборка.

Перед сборкой поменяй `appId` в `capacitor.config.json` (сейчас `com.example.koranwords`) на свой уникальный.
Значок приложения: в Android Studio → правый клик на `res` → New → Image Asset → выбери `www/icons/icon-1024.png`.

На телефоне должен быть установлен «Синтез речи Google» с русским и арабским языками.

## Вариант 3: iPhone как настоящее приложение
Нужны Mac с Xcode и Apple ID.

```bash
npm install @capacitor/ios
npx cap add ios
npx cap sync
npx cap open ios
```

В Xcode выбери свою команду (Signing) и запусти на подключённом iPhone.
Бесплатный Apple ID даёт установку на свой телефон на 7 дней. Для постоянной установки, TestFlight и App Store нужна платная программа Apple Developer. На Windows собрать iOS-версию нельзя.

## Если озвучка молчит
- Проверь, что в системе есть голоса: арабский и русский.
- Если арабского голоса нет, приложение использует онлайн-озвучку (нужен интернет).
- После обновления плагина выполняй `npx cap sync`.
