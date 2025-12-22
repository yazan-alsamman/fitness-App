# wger Flutter App

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Flutter](https://img.shields.io/badge/Flutter-3.8+-blue.svg)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.8+-blue.svg)](https://dart.dev)

Self-hosted workout, nutrition and weight manager built with Flutter.

## Overview

wger is a comprehensive fitness application that helps you manage your workouts, track your nutrition, and monitor your weight progress. This Flutter application provides a modern, cross-platform solution for fitness enthusiasts who want to self-host their data.

## Features

- 💪 **Workout Management**: Create and manage your workout routines
- 🍎 **Nutrition Tracking**: Track your meals and nutritional intake
- 📊 **Weight Monitoring**: Monitor your weight progress over time
- 📱 **Cross-Platform**: Available on Android, iOS, Web, Linux, macOS, and Windows
- 🌍 **Multi-language Support**: Localized in multiple languages
- 🎨 **Modern UI**: Beautiful and intuitive user interface
- 🔒 **Self-Hosted**: Keep your data private and secure

## Screenshots

_Add screenshots of your app here_

## Requirements

- Flutter SDK >= 3.8.0
- Dart SDK >= 3.8.0
- Android Studio / VS Code with Flutter extensions
- For iOS: Xcode and CocoaPods
- For Android: Android SDK

## Getting Started

### Prerequisites

Make sure you have Flutter installed. If not, follow the [Flutter installation guide](https://flutter.dev/docs/get-started/install).

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/wger-flutter.git
cd wger-flutter
```

2. Install dependencies:
```bash
flutter pub get
```

3. Run the app:
```bash
flutter run
```

For more detailed setup instructions, see [SETUP.md](SETUP.md).

## Building

### Android

```bash
flutter build apk
# or for app bundle
flutter build appbundle
```

### iOS

```bash
flutter build ios
```

### Web

```bash
flutter build web
```

### Desktop (Linux/macOS/Windows)

```bash
flutter build linux
flutter build macos
flutter build windows
```

## Development

### Running Tests

```bash
flutter test
```

### Integration Tests

```bash
flutter test integration_test/
```

### Code Generation

If you modify models or providers that use code generation:

```bash
flutter pub run build_runner build --delete-conflicting-outputs
```

## Project Structure

```
lib/
├── core/           # Core functionality and utilities
├── database/       # Database models and operations
├── helpers/        # Helper functions and utilities
├── l10n/          # Localization files
├── models/         # Data models
├── providers/      # State management providers
├── screens/        # UI screens
├── theme/          # App theme configuration
└── widgets/        # Reusable widgets
```

## Contributing

We welcome contributions! Please read our [Contributing Guide](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## Security

For security concerns, please see [SECURITY.md](SECURITY.md).

## Support

- 📖 [Documentation](https://github.com/yourusername/wger-flutter/wiki)
- 🐛 [Report a Bug](https://github.com/yourusername/wger-flutter/issues/new?template=bug_report.md)
- 💡 [Request a Feature](https://github.com/yourusername/wger-flutter/issues/new?template=feature_request.md)
- 💬 [Discussions](https://github.com/yourusername/wger-flutter/discussions)

## Acknowledgments

- Built with [Flutter](https://flutter.dev)
- Uses [wger API](https://wger.de) for backend services

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

