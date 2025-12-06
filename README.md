# Unity Toast/Snackbar Package + Weather App

## What this repo contains
- A small cross-platform native UI helper (`ToastPlugin`) to show short messages:
  - Android → native `Toast`.
  - iOS     → `UIAlertController` auto-dismissing (acts as simple Snackbar).
  - Editor  → `Debug.Log`.
- `ToastButton` prefab script to show a message when clicked.
- `WeatherAppController` which gets device location (or uses override coords), queries a weather API (default: open-meteo), and displays the current temperature via `ToastPlugin`.
- Unit tests using Unity Test Framework (NUnit).

## How to install
1. Import the Temperature Package in Your Project.
2. For iOS: make sure `Assets/Plugins/iOS/ToastBridge.m` and `ToastBridge.h` are present (they compile into the Xcode project automatically).
3. For Android: no extra native Java files required (uses Unity's `AndroidJavaObject`).

## How to use
1. Add `ToastButton` to a UI Button or any clickable GameObject. Set `message` in inspector.
2. Add `WeatherAppController` to an empty GameObject in scene. Configure:
   - `useDeviceLocation` (true to use GPS).
   - `overrideLatitude` / `overrideLongitude` used as fallback.
   - `apiEndpointTemplate` - replace with your weather API endpoint if desired.
3. Build & run on Android/iOS device. Click the prefab/button to see native toast/alert.

## Architecture
- `ToastPlugin` (static): platform branching and native call wrappers.
- `IToastService` + `ToastServiceUnity`: DI-friendly layer for unit testing.
- `WeatherAppController`: location → HTTP → JSON parse → show via `ToastPlugin`.
- Tests: use EditMode tests to validate JSON parsing and small unit behavior; use mock `IToastService` to test message deliver without native UI.

## Testing framework used
- Unity Test Framework (NUnit based).
- Place tests in `Assets/Tests/` and run them with Unity's Test Runner.

## Notes & improvements
- iOS “Snackbar” is approximated with an auto-dismissing `UIAlertController`. For Material-style Snackbars, implement a custom native view or an in-Unity overlay.
- To unit test networking flow, abstract `UnityWebRequest` calls behind an interface and inject a fake responder in tests.
