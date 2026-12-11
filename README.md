# Hive · Beekeeping Management

<img src="docs/logo.png" alt="Hive app logo" width="96">

Hive is a final-year Flutter capstone for managing hive records and inspections. The app provides a map with geolocation and markers, visit history, photo management, and a QR or barcode scanning screen.

## App workflows

Select an image to open the full panel.

| Hive records | Hive and visit details |
| :---: | :---: |
| [![Hive records](docs/screenshots/hive-records.webp)](docs/screenshots/hive-records.webp) | [![Hive and visit details](docs/screenshots/visits.webp)](docs/screenshots/visits.webp) |

| Home and geolocation | History and scanner |
| :---: | :---: |
| [![Home and geolocation](docs/screenshots/map.webp)](docs/screenshots/map.webp) | [![History and scanner](docs/screenshots/history.webp)](docs/screenshots/history.webp) |

| Registration | Sign-in, home and contact |
| :---: | :---: |
| [![Registration](docs/screenshots/onboarding.webp)](docs/screenshots/onboarding.webp) | [![Sign-in, home and contact](docs/screenshots/home.webp)](docs/screenshots/home.webp) |

## Technology

- Flutter and Dart
- Flutter Map, Geolocator, and `latlong2` for map and location features
- HTTP client integration for records and photos

## Source layout

- `lib/screens/ruche/` and `lib/screens/visite/` contain hive and inspection screens.
- `lib/screens/Map.dart` contains the map and marker logic.
- `lib/screens/gallery/` and `lib/screens/scanner_screen/` contain photo and scanner screens.

The source uses the Dart SDK range declared in `pubspec.yaml`. Features that call an API require a compatible backend configuration.

[Portfolio](https://aymen-mattoussi-portfolio.pages.dev/#projects)
