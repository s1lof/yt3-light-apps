# YouTube Lite + Twitch Lite for Lenovo YT3-X50M

Two separate Android app variants in one Android Studio project. Minimum Android version: 6.0 (API 23); intended test device: Android 10 / LineageOS.

## What this first build contains
- Separate YouTube Lite and Twitch Lite APK variants.
- Native dark header, loading progress, refresh control, back navigation, and offline error state.
- Video/site playback is provided by the official mobile websites inside Android System WebView.
- No analytics, ad SDKs, background services, or extra permissions beyond network access.

## Build
Open this folder in Android Studio (JDK 17; Android SDK Platform 35; Android Gradle Plugin 8.6.1), then run:

```bash
gradle :app:assembleYoutubeDebug :app:assembleTwitchDebug
```

APK outputs:
- `app/build/outputs/apk/youtube/debug/app-youtube-debug.apk`
- `app/build/outputs/apk/twitch/debug/app-twitch-debug.apk`

## Important limitations
This is a lightweight WebView client, not an independent reimplementation of YouTube or Twitch. Sign-in, playback, chat, subscriptions, and available quality options depend on what each service allows in its mobile website and on the installed Android System WebView version. Twitch may restrict some playback features in embedded browsers. The first step is to install and test both apps on the actual tablet before adding features.
