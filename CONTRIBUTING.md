# Contributing to wger Flutter App

Thank you for your interest in contributing to wger! This document provides guidelines and instructions for contributing to the project.

## Code of Conduct

This project adheres to a Code of Conduct that all contributors are expected to follow. Please read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) before contributing.

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check the issue list as you might find that you don't need to create one. When you are creating a bug report, please include as many details as possible using the [bug report template](bug_report.md).

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion, please use the [feature request template](feature_request.md) and include:

- A clear and descriptive title
- A detailed description of the proposed enhancement
- Examples of how the enhancement would be used
- Any additional context or mockups

### Pull Requests

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Make your changes
4. Ensure your code follows the project's style guidelines
5. Write or update tests as needed
6. Ensure all tests pass (`flutter test`)
7. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
8. Push to the branch (`git push origin feature/AmazingFeature`)
9. Open a Pull Request

## Development Setup

### Prerequisites

- Flutter SDK >= 3.8.0
- Dart SDK >= 3.8.0
- Git
- A code editor (VS Code, Android Studio, or IntelliJ IDEA)

### Setting Up the Development Environment

1. Fork and clone the repository:
```bash
git clone https://github.com/yourusername/wger-flutter.git
cd wger-flutter
```

2. Install dependencies:
```bash
flutter pub get
```

3. Run code generation if needed:
```bash
flutter pub run build_runner build --delete-conflicting-outputs
```

4. Run the app:
```bash
flutter run
```

## Coding Standards

### Dart Style Guide

- Follow the [Effective Dart](https://dart.dev/guides/language/effective-dart) style guide
- Use `dart format` to format your code
- Follow the existing code style in the project

### Code Formatting

Before committing, run:
```bash
dart format .
```

### Linting

The project uses `flutter_lints`. Ensure your code passes linting:
```bash
flutter analyze
```

### Naming Conventions

- Use `lowerCamelCase` for variables, parameters, and named parameters
- Use `UpperCamelCase` for types and classes
- Use `lowercase_with_underscores` for library names, file names, and import prefixes
- Use `SCREAMING_CAPS` for constants

### Documentation

- Add documentation comments for public APIs
- Use `///` for documentation comments
- Keep comments up-to-date with code changes

## Testing

### Writing Tests

- Write unit tests for business logic
- Write widget tests for UI components
- Write integration tests for user flows
- Aim for high test coverage

### Running Tests

```bash
# Run all tests
flutter test

# Run tests with coverage
flutter test --coverage

# Run integration tests
flutter test integration_test/
```

## Commit Messages

Write clear and descriptive commit messages:

- Use the present tense ("Add feature" not "Added feature")
- Use the imperative mood ("Move cursor to..." not "Moves cursor to...")
- Limit the first line to 72 characters or less
- Reference issues and pull requests liberally

Example:
```
Add workout history screen

- Implement workout history list view
- Add date filtering functionality
- Include workout statistics display

Fixes #123
```

## Pull Request Process

1. Update the README.md with details of changes if applicable
2. Update the CHANGELOG.md with details of changes
3. Ensure all tests pass
4. Ensure code follows style guidelines
5. Request review from maintainers
6. Address any feedback or requested changes

## Project Structure

Understanding the project structure will help you contribute:

- `lib/core/` - Core functionality and utilities
- `lib/database/` - Database models and operations
- `lib/helpers/` - Helper functions
- `lib/models/` - Data models
- `lib/providers/` - State management
- `lib/screens/` - UI screens
- `lib/widgets/` - Reusable widgets
- `test/` - Unit and widget tests
- `integration_test/` - Integration tests

## Questions?

If you have questions about contributing, feel free to:

- Open an issue for discussion
- Check existing issues and discussions
- Contact the maintainers

Thank you for contributing to wger! 🎉

