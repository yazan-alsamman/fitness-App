# Setup Guide

This guide will help you set up the wger Flutter application for development and production use.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [Building for Production](#building-for-production)
- [Troubleshooting](#troubleshooting)

## Prerequisites

### Required Software

1. **Flutter SDK** (>= 3.8.0)
   - Download from [flutter.dev](https://flutter.dev/docs/get-started/install)
   - Verify installation: `flutter doctor`

2. **Dart SDK** (>= 3.8.0)
   - Included with Flutter SDK

3. **Git**
   - Download from [git-scm.com](https://git-scm.com/downloads)

### Platform-Specific Requirements

#### Android Development

- **Android Studio** or **Android SDK Command Line Tools**
- **Java Development Kit (JDK)** 11 or later
- **Android SDK** (API level 21 or higher)
- Set `ANDROID_HOME` environment variable

#### iOS Development (macOS only)

- **Xcode** (latest version recommended)
- **CocoaPods**: `sudo gem install cocoapods`
- **Xcode Command Line Tools**: `xcode-select --install`

#### Web Development

- **Chrome** browser for testing

#### Desktop Development

- **Linux**: GTK development libraries
- **macOS**: Xcode Command Line Tools
- **Windows**: Visual Studio with C++ development tools

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/wger-flutter.git
cd wger-flutter
```

### 2. Install Dependencies

```bash
flutter pub get
```

### 3. Install Platform-Specific Dependencies

#### iOS (macOS only)

```bash
cd ios
pod install
cd ..
```

### 4. Run Code Generation

If you're working with models or providers that require code generation:

```bash
flutter pub run build_runner build --delete-conflicting-outputs
```

## Configuration

### Environment Variables

Create a `.env` file in the root directory (if needed):

```env
API_BASE_URL=https://your-api-url.com
API_KEY=your-api-key
```

### API Configuration

Configure your backend API endpoint in the application settings or configuration files.

### Localization

The app supports multiple languages. To add or update translations:

1. Edit files in `lib/l10n/`
2. Run: `flutter gen-l10n`

## Running the Application

### Development Mode

#### Run on Connected Device/Emulator

```bash
flutter run
```

#### Run on Specific Platform

```bash
# Android
flutter run -d android

# iOS (macOS only)
flutter run -d ios

# Web
flutter run -d chrome

# Linux
flutter run -d linux

# macOS
flutter run -d macos

# Windows
flutter run -d windows
```

#### Run in Debug Mode

```bash
flutter run --debug
```

#### Run in Release Mode

```bash
flutter run --release
```

### Hot Reload

While the app is running:
- Press `r` in the terminal for hot reload
- Press `R` for hot restart
- Press `q` to quit

## Building for Production

### Android

#### APK

```bash
flutter build apk --release
```

#### App Bundle (for Play Store)

```bash
flutter build appbundle --release
```

The output will be in `build/app/outputs/bundle/release/app-release.aab`

### iOS (macOS only)

```bash
flutter build ios --release
```

Then open `ios/Runner.xcworkspace` in Xcode to archive and upload to App Store.

### Web

```bash
flutter build web --release
```

The output will be in `build/web/`

### Desktop

#### Linux

```bash
flutter build linux --release
```

#### macOS

```bash
flutter build macos --release
```

#### Windows

```bash
flutter build windows --release
```

## Testing

### Run Unit Tests

```bash
flutter test
```

### Run Integration Tests

```bash
flutter test integration_test/
```

### Run Tests with Coverage

```bash
flutter test --coverage
```

## Troubleshooting

### Common Issues

#### Flutter Doctor Issues

Run `flutter doctor` to identify and fix common setup issues:

```bash
flutter doctor -v
```

#### Dependency Issues

If you encounter dependency conflicts:

```bash
flutter pub cache repair
flutter clean
flutter pub get
```

#### iOS Pod Issues

```bash
cd ios
pod deintegrate
pod install
cd ..
```

#### Build Issues

Clean and rebuild:

```bash
flutter clean
flutter pub get
flutter run
```

#### Code Generation Issues

```bash
flutter pub run build_runner clean
flutter pub run build_runner build --delete-conflicting-outputs
```

### Platform-Specific Issues

#### Android

- Ensure `ANDROID_HOME` is set correctly
- Check that Android SDK is properly installed
- Verify Java JDK version compatibility

#### iOS

- Ensure Xcode is up to date
- Run `pod repo update` if CocoaPods issues occur
- Check signing certificates in Xcode

#### Web

- Clear browser cache
- Check browser console for errors
- Ensure CORS is properly configured for API calls

## Development Tools

### Recommended IDE

- **VS Code** with Flutter and Dart extensions
- **Android Studio** with Flutter plugin
- **IntelliJ IDEA** with Flutter plugin

### Useful Commands

```bash
# Format code
dart format .

# Analyze code
flutter analyze

# Check for outdated packages
flutter pub outdated

# Upgrade Flutter
flutter upgrade
```

## Additional Resources

- [Flutter Documentation](https://flutter.dev/docs)
- [Dart Documentation](https://dart.dev/guides)
- [Flutter Cookbook](https://flutter.dev/docs/cookbook)
- [wger API Documentation](https://wger.de/api/v2/)

## Getting Help

If you encounter issues not covered in this guide:

1. Check existing [GitHub Issues](https://github.com/yourusername/wger-flutter/issues)
2. Search [Discussions](https://github.com/yourusername/wger-flutter/discussions)
3. Create a new issue with detailed information

## Next Steps

After setup:

1. Read [CONTRIBUTING.md](CONTRIBUTING.md) for development guidelines
2. Check [README.md](README.md) for project overview
3. Review the codebase structure
4. Start contributing!

