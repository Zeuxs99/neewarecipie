# NEWAA — The Essence of Every Flavor

**Student:** manandhar susan  
**Student ID:** 2024791172
**Course:** Mobile App Design (2026-2)

NEWAA is a Flutter recipe discovery app. Browse meal categories, search for dishes, view ingredients and cooking instructions, and save favorite recipes.

## Features
- Browse recipe categories and meals
- View recipe images, category, country/area, ingredients, measures, and instructions
- Search recipes with a clear no-results state
- Save and remove favorites; favorites persist using SharedPreferences
- Home, Search, and Favorites bottom navigation
- Loading, error, and retry states
- Surprise-me random recipe action
- About dialog with student name and ID

## Technology
- Flutter and Dart
- Flutter version used for verification: 3.50.1
- TheMealDB public API: https://www.themealdb.com/api.php
- http for network requests
- shared_preferences for local favorites

## Optional extensions implemented
- Surprise-me button that opens a random recipe
- Korean menu screen with the dishes and prices provided by the student
- Tappable Korean menu dishes with suggested recipes and links to recipe references

## Run locally
1. Install Flutter and Android Studio or configure an iOS simulator.
2. Clone this repository.
3. From the repository root, run `flutter pub get`.
4. Run `flutter run`.

The Android project is included in the repository. Its main manifest already grants internet access so recipe requests work on Android.

## Project structure
```text
lib/
  main.dart
  models/
  services/
  screens/
  widgets/
android/
test/
```





## Notes
The app requires an internet connection to retrieve recipes. TheMealDB is a third-party service and its availability may vary.
