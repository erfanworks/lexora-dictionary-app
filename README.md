# Lexora — English Dictionary App

**A fully offline English dictionary app built with Flutter & GetX — fast search, meanings, examples, text-to-speech pronunciation, and translation.**

<p>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/GetX-8E24AA?style=for-the-badge&logo=flutter&logoColor=white" alt="GetX" />
  <img src="https://img.shields.io/badge/Offline-2E7D32?style=for-the-badge" alt="Offline" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

## Overview

Lexora is an English dictionary app implementing the "Annotated Paper" design spec in Flutter + GetX. It is fully offline — no auth, no backend — powered by a local JSON dataset and SharedPreferences, so word lookup works anywhere without a connection.

## Key Features

- **Instant offline search** — word lookup against a local dataset, no network required
- **Rich word entries** — meanings, examples, and structured definitions
- **Pronunciation** — text-to-speech playback plus audio support for spoken examples
- **Translation** — built-in word translation for quick understanding
- **Share words** — share entries with other apps
- **Polished design system** — reactive light/dark themes, typography and spacing tokens, and a single global app bar that raises on scroll

## Tech Stack

| Area | Technology |
| :--- | :--- |
| Framework | Flutter (Dart) |
| State management | GetX (controllers + bindings) |
| Data | Local JSON dataset, SharedPreferences |
| Speech & audio | flutter_tts, audioplayers |
| Translation | translator |
| UI | Google Fonts, ScreenUtil, cached network images, custom design tokens |

## Project Structure

```
lib/
  constant/        Static design tokens (colors, strings)
  core/theme/      AppColors (reactive light/dark), typography, spacing/radius/motion
                   tokens, ThemeController, TextScaleController
  core/bindings/   InitialBinding — repositories + app-wide controllers
  data/            Models, local JSON datasource, repositories
                   (a clean seam for swapping in a real API later)
  routes/          AppRoutes + GetPage route table
  widget/          Shared design-system widgets
  modules/         One folder per screen: controllers/ (GetX) + views/, bindings/
assets/
  data/            dictionary_seed.json — curated word entries
```

## Getting Started

This repository is a `lib/` + `assets/` source tree — platform folders are generated locally:

```bash
git clone https://github.com/erfanworks/lexora-dictionary-app.git
cd lexora-dictionary-app
flutter create . --project-name lexora --org com.lexora
flutter pub get
flutter run
```

`flutter create .` scaffolds `android/`, `ios/`, etc. around the existing `lib/`, `pubspec.yaml`, and `assets/` without touching them.

## Design Notes

- Dictionary data lives in `assets/data/dictionary_seed.json` and matches `WordEntry.fromJson` exactly, so swapping in a real API later only touches `LocalDictionaryRepository`.
- Dynamic light/dark colors come from `AppColors`; compile-time `const` tokens are kept where const constructors require them.
- `withAlpha()` is used throughout instead of the deprecated `withOpacity()`.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

## Developer

Built by [Md. Erfan Hasnat](https://github.com/erfanworks) — Flutter Developer | iOS & Android Apps | Full-Cycle Product Dev.
Portfolio: https://shawon-flutter.vercel.app
