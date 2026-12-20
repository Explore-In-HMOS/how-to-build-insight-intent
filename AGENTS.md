# How To Build Insight Intent

HarmonyOS smart watch codelab that exposes three watch shortcuts to the system as InsightIntents (voice or AI triggers) using the decorator-based API: "show heart rate" (`@InsightIntentPage` on the heart rate dashboard), "get heart rate" (`@InsightIntentFunction` with a typed `@InsightIntentFunctionMethod` returning `bpm`), "start running" (`@InsightIntentLink`) and "call emergency" (`@InsightIntentEntry` with an `InsightIntentEntryExecutor` that pushes the emergency page). A home screen lists the same shortcuts so the flows can be tried without voice. Heart rate, workout timer and call progress are mock data driven by view models. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `@ComponentV2` and state management V2 (`@ObservedV2`, `@Trace`, `@Local`), `Navigation` with id `mainNav` |
| SDK | HarmonyOS 6.1.0(23), target and compatible (`build-profile.json5`); InsightIntent decorators need API 20 or later |
| Kits | Ability Kit (`InsightIntentEntry`, `InsightIntentEntryExecutor`, `InsightIntentFunction`, `InsightIntentFunctionMethod`, `InsightIntentLink`, `InsightIntentPage`, `insightIntent`), Performance Analysis Kit (`hilog`), ArkUI |
| Permissions | None |
| Bundle | `com.hmosdemos.wearable.how_to_build_insight_intent` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/NavigationPage.ets` | `@Entry`, `Navigation` with `.id('mainNav')`, route builder, pushes `HomePage` on appear |
| `entry/src/main/ets/pages/HomeScreen.ets` | Shortcut list |
| `entry/src/main/ets/pages/HeartRateDashboardPage.ets` | `@InsightIntentPage` (`ShowHeartRate`, `navigationId: 'mainNav'`, `navDestinationName: 'HeartRatePage'`); refreshes every 2 s |
| `entry/src/main/ets/pages/WorkoutPage.ets`, `EmergencyCallPage.ets` | Workout timer and mock emergency call screens |
| `entry/src/main/ets/intents/HeartRateFunction.ets` | `GetHeartRate` function method |
| `entry/src/main/ets/intents/StartRunningLinkIntent.ets` | `StartRunning` link intent with an `activityType` parameter mapping |
| `entry/src/main/ets/intents/EmergencyEntryIntent.ets` | `CallEmergency` entry executor (`UI_ABILITY_FOREGROUND`), navigates through `NavigationService` |
| `entry/src/main/ets/services/NavigationService.ets` | Singleton `NavPathStack` and the `Page` enum (route names) |
| `entry/src/main/ets/model/`, `viewmodel/` | Mock repositories and timer-driven view models |

## How the intents are wired

- `Page` enum values are the `NavDestination` names; `navDestinationName` in `@InsightIntentPage` must equal `Page.HEART_RATE_PAGE` (`HeartRatePage`) and `navigationId` must equal the `Navigation` id.
- The entry executor reuses the `NavigationService` singleton instead of loading content itself.
- `@InsightIntentLink` declares no `uri` and the module has no App Linking skills, so the link intent cannot open the app; a real deep link needs App Linking with a verified domain.
- Voice triggering cannot be reproduced on the emulator; use the home shortcuts.
- Every view model that starts a `setInterval` clears it in `aboutToDisappear`; keep that for new screens.

## Build and run

1. Open the repository root in DevEco Studio 6.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs. If SportWatch is mentioned, write "SportWatch (Lite Wearable)".
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
