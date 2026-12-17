# Lexora - English Dictionary App

**An offline English dictionary app built with Flutter and GetX. It has fast search, meanings, examples, text-to-speech pronunciation, and translation.**

<p>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/GetX-8E24AA?style=for-the-badge&logo=flutter&logoColor=white" alt="GetX" />
  <img src="https://img.shields.io/badge/Offline-2E7D32?style=for-the-badge" alt="Offline" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

## Overview

Lexora is an English dictionary app. I built it with Flutter and GetX, following the "Annotated Paper" design. The app works fully offline. There's no login and no backend. Words come from a local JSON file, and settings save with SharedPreferences, so you can look up words anywhere.

## Key Features

- **Fast offline search** - word lookup from a local dataset, no network needed
- **Word entries** - meanings, examples, and structured definitions
- **Pronunciation** - text-to-speech playback, plus audio for spoken examples
- **Translation** - built-in word translation for quick understanding
- **Share words** - share entries with other apps
- **Design** - light and dark themes that update live, shared text and spacing styles, and one app bar that lifts as you scroll

## Tech Stack

| Area | Technology |
| :--- | :--- |
| Framework | Flutter (Dart) |
| State management | GetX (controllers + bindings) |
| Data | Local JSON dataset, SharedPreferences |
| Speech and audio | flutter_tts, audioplayers |
| Translation | translator |
| UI | Google Fonts, ScreenUtil, cached network images, custom design tokens |

## Project Structure

```
lib/
  constant/        Static design tokens (colors, strings)
  core/theme/      AppColors (reactive light/dark), typography, spacing/radius/motion
                   tokens, ThemeController, TextScaleController
  core/bindings/   InitialBinding - repositories + app-wide controllers
  data/            Models, local JSON datasource, repositories
                   (a clean seam for swapping in a real API later)
  routes/          AppRoutes + GetPage route table
  widget/          Shared design-system widgets
  modules/         One folder per screen: controllers/ (GetX) + views/, bindings/
assets/
  data/            dictionary_seed.json - curated word entries
```

## Getting Started

This repo has the `lib/` and `assets/` folders. You generate the platform folders on your machine:

```bash
git clone https://github.com/erfanworks/lexora-dictionary-app.git
cd lexora-dictionary-app
flutter create . --project-name lexora --org com.lexora
flutter pub get
flutter run
```

`flutter create .` adds `android/`, `ios/`, etc. around the existing `lib/`, `pubspec.yaml`, and `assets/` without touching them.

## Design Notes

- Dictionary data lives in `assets/data/dictionary_seed.json` and matches `WordEntry.fromJson` exactly, so swapping in a real API later only touches `LocalDictionaryRepository`.
- Light and dark colors come from `AppColors` at runtime. Compile-time `const` tokens stay where const constructors need them.
- I used `withAlpha()` instead of the deprecated `withOpacity()`.

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.

## Developer

I built this app. I'm [Md. Erfan Hasnat](https://github.com/erfanworks), a Flutter developer for iOS and Android apps.
Portfolio: https://shawon-flutter.vercel.app
