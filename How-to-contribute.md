# How to contribute?

You can always feel free to join us in this project and be part of it. We actually welcome you to do so.
However, there are some rules that you **_must_** follow in order to get the things right:

## 1. Google Services files
This project relies on Firebase for some services such as Crashlytics, distribution and so on. Because of that, you'll need to have both iOS & Android Google Services files on your project. Those files are embedded within it, but actually encrypted and you'll need to either have the key do decrypt it (not recommended) or have your own files which are already protected from being checked in version control.

To get the files, you should contact one of the mantainers or join us on Flutter Portugal's [Discord](https://discord.gg/cknGCs). 

The files must be placed in the following directories:

### Android
```
android/app/google-services.json
```

### iOS
```
ios/Runner/GoogleService-Info.plist
```
<br>

## 2. Use of `json_serializable`
If you clone this project, and because it relies on [json_serializable](https://pub.dev/packages/json_serializable) which generates JSON serializable Dart model classes, before running the first time, just make sure that you:

1. Update your packages by running `flutter pub get`
2. Run `flutter pub run build_runner build --delete-conflicting-outputs` to generate the model classes.

When you create a new class, follow the details given on the [package](https://pub.dev/packages/json_serializable) itself.
<br>
## 3. Use of `intl` tools
To make it easier to support and handle intl translations, this project takes advantage of **Flutter Intl**.
Please, make sure you have it enabled on your IDE, otherwise it won't be able to generate new translations automatically for you.
Check the details below for your IDE.
- [Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=localizely.flutter-intl#user-content-flutter-intl-initialize)
- [Android Studio / IntelliJ](https://plugins.jetbrains.com/plugin/13666-flutter-intl)

