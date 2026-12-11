# GeoTrail

GeoTrail is an Android travel exploration application built with Java and Firebase. Users can search countries, browse cities and landmarks with entrance fees and opening hours, discover random destinations, bookmark places, and view their saved stops per city.

## Features

- **Country & City Discovery**: Autocomplete country search across 10 supported countries (`United States of America`, `Italy`, `Japan`, `Turkey`, `Spain`, `Germany`, `France`, `Belgium`, `Bosnia and Herzegovina`, `Serbia`) with city listings loaded from Firebase Realtime Database and Firebase Storage.
- **City & Landmark Details**: Displays city descriptions, city map imagery, and landmark cards containing photos, details, entrance fees, and opening hours.
- **Random Destination Explorer**: Bottom-navigation shortcut that opens a randomly selected city from the loaded dataset.
- **Saved Places & City Routes**: Authenticated users can save or remove landmarks, review saved places grouped by city with collapsible panels (`SavingsActivity`), and inspect saved places per city alongside its map (`MyRoutesActivity`).
- **Authentication & Profile Management**: Two-step registration flow with username/email availability checks, password strength validation, Firebase Authentication sign-in/sign-out, and profile editing (`EditProfileActivity`).
- **Admin Data Management**: Fragment-based admin menu (`AdminMenuActivity`) for adding cities, uploading country/city/place/map images to Firebase Storage, and saving metadata to Firebase Realtime Database.

## Tech Stack

- **Language**: Java (Java 8 source/target compatibility)
- **Platform**: Android (`minSdk 24`, `compileSdk 34`)
- **Build System**: Gradle `8.7` with Android Gradle Plugin `8.6.0` and Version Catalog (`gradle/libs.versions.toml`)
- **UI**: AndroidX (`AppCompat`, `ConstraintLayout`, `CardView`, `Activity`), Material Components
- **Backend Services**: Firebase Authentication, Firebase Realtime Database, Firebase Storage, Firebase Analytics (Firebase BoM `33.7.0`)
- **Image Loading**: Glide `4.15.1`

## Project Structure

```text
.
├── app/
│   ├── build.gradle                  # App module dependencies & Android SDK config
│   ├── google-services.json          # Firebase client configuration
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml   # Permissions & activity declarations
│       │   ├── java/com/example/geotrail/
│       │   │   ├── MainActivity.java             # Splash loader & Firebase data preload
│       │   │   ├── FirstPageActivity.java        # Country search & bottom navigation hub
│       │   │   ├── CityExploringActivity.java    # City cards for a selected country
│       │   │   ├── CityDetailsActivity.java      # City overview, map, landmarks & saving
│       │   │   ├── SavingsActivity.java          # Saved landmarks grouped by city
│       │   │   ├── MyRoutesActivity.java         # City map & saved places list
│       │   │   ├── LoginActivity.java            # Firebase email/password login
│       │   │   ├── RegisterActivity.java         # Multi-step registration host
│       │   │   ├── UsernameFragment.java         # Step 1: username & region check
│       │   │   ├── RegistrationFragment.java     # Step 2: email & password validation
│       │   │   ├── EditProfileActivity.java      # Profile update screen
│       │   │   ├── SettingsActivity.java         # Settings & session sign-out
│       │   │   ├── AdminMenuActivity.java        # Admin data management host
│       │   │   ├── AddCountryDataFragment.java   # Add cities & country banner image
│       │   │   ├── AddCityDataFragment.java      # Upload city details & image
│       │   │   ├── AddPlaceDataFragment.java     # Upload landmark details & image
│       │   │   ├── AddMapFragment.java           # Upload city map image
│       │   │   ├── AddActivityDataFragment.java  # Activity data fragment placeholder
│       │   │   ├── CustomAdapter.java            # Spinner adapter
│       │   │   └── MainMethods.java              # Shared caches, country list & hashing
│       │   └── res/                              # Layouts, drawables, animations & themes
│       ├── test/java/com/example/geotrail/
│       └── androidTest/java/com/example/geotrail/
├── build.gradle                      # Top-level Gradle plugins
├── gradle/libs.versions.toml         # Centralized dependency versions
├── gradle.properties
├── gradlew / gradlew.bat
└── settings.gradle
```

## Getting Started

### Prerequisites

- Android Studio (with Android SDK API 34 installed)
- JDK 8 or higher (for Android Gradle Plugin 8.6.0, JDK 17 is recommended by Gradle/AGP)
- A Firebase project with **Authentication** (Email/Password), **Realtime Database**, and **Storage** enabled

### Setup & Build

1. **Clone the repository**:
   ```bash
   git clone https://github.com/caglarkc/GeoTrail.git
   cd GeoTrail
   ```

2. **Configure Firebase**:
   - Replace `app/google-services.json` with your own Firebase Android configuration if connecting to your own Firebase project.
   - Ensure your Firebase Realtime Database contains the `Data/Countries`, `Data/Cities`, and `Data/Places` nodes expected by the app (or populate them using `AdminMenuActivity`).

3. **Build the debug APK**:
   ```bash
   ./gradlew assembleDebug
   ```

4. **Run on a device or emulator**:
   Open the project in Android Studio and run the `app` configuration, or install the debug build via Gradle:
   ```bash
   ./gradlew installDebug
   ```
