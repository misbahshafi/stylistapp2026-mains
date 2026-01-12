# Stylist AI - Flutter Mobile App

A beautiful AI-powered personal stylist mobile application built with Flutter and Supabase.

## Features

- **Authentication**: Secure email/password login and sign up with Supabase
- **Wardrobe Management**: Add, categorize, and organize clothing items
- **Outfit Generation**: AI-powered outfit suggestions based on preferences
- **Analytics Dashboard**: Track your style metrics and statistics
- **Travel Mode**: Create packing lists for trips
- **Shopping Suggestions**: Get personalized clothing recommendations

## Prerequisites

- Flutter SDK (v3.0.0 or higher)
- Dart SDK (included with Flutter)
- Android Studio or Xcode (for running on devices/emulators)
- Supabase account

## Setup Instructions

### 1. Update Supabase Credentials

Open `lib/main.dart` and replace the placeholder values:

```dart
const supabaseUrl = 'YOUR_SUPABASE_URL';
const supabaseAnonKey = 'YOUR_SUPABASE_ANON_KEY';
```

Get these values from your Supabase project dashboard.

### 2. Install Dependencies

```bash
flutter pub get
```

### 3. Run the App

#### On Android Emulator:
```bash
flutter run -d emulator-5554
```

#### On iOS Simulator:
```bash
flutter run -d iPhone
```

#### On Physical Device:
```bash
flutter run
```

## Project Structure

```
lib/
├── main.dart                 # App entry point
├── providers/
│   └── auth_provider.dart   # Authentication logic
├── screens/
│   ├── auth/
│   │   └── login_screen.dart
│   ├── home/
│   │   └── home_screen.dart
│   ├── wardrobe/
│   │   └── wardrobe_screen.dart
│   ├── generate_outfit/
│   │   └── generate_outfit_screen.dart
│   ├── analytics/
│   │   └── analytics_screen.dart
│   ├── travel/
│   │   └── travel_screen.dart
│   └── shopping/
│       └── shopping_screen.dart
└── widgets/
    └── drawer_menu.dart
```

## Database Schema

The app uses Supabase with the following tables:

- `users` - User authentication (handled by Supabase Auth)
- `clothing_items` - User's wardrobe items
- `outfits` - Generated outfit combinations
- `outfit_items` - Items included in each outfit
- `packing_lists` - Travel packing lists
- `user_preferences` - User style preferences

## Building for Release

### Android APK:
```bash
flutter build apk
```

### iOS IPA:
```bash
flutter build ios
```

## Troubleshooting

### "flutter: command not found"
Make sure Flutter is added to your PATH. See [Flutter Installation Guide](https://flutter.dev/docs/get-started/install).

### Build errors
Try these steps:
```bash
flutter clean
flutter pub get
flutter run
```

### Supabase connection issues
- Verify your Supabase URL and anon key are correct
- Check that you're connected to the internet
- Ensure Supabase project is active

## Support

For more information, visit:
- [Flutter Documentation](https://flutter.dev/docs)
- [Supabase Documentation](https://supabase.com/docs)
