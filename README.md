# SMS Push SDK for Android

Android SDK для работы с push-уведомлениями, Firebase Cloud Messaging (FCM) и отображением rich-уведомлений и in-app баннеров.

## Модули

SDK разделен на 4 модуля, которые автоматически подтягиваются при подключении основного артефакта:

- **`sms-push-sdk-android`** — основной модуль инициализации и управления SDK.
- **`sms-sdk-firebase-messaging`** — интеграция с Firebase Cloud Messaging и обработка входящих push-токенов/сообщений.
- **`sms-sdk-network`** — сетевой слой для регистрации устройств и отправки аналитики доставки/кликов.
- **`sms-sdk-rich-push`** — отображение расширенных уведомлений и кастомных UI-баннеров поверх экрана приложения.

## Требования

- **minSdk:** 24 (Android 7.0)
- **compileSdk:** 37
- **Java / Kotlin:** Java 17+

## Установка

Добавьте Maven Central в `settings.gradle.kts` вашего проекта (обычно уже включен по умолчанию):

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
    }
}
