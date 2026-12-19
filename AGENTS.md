# GeoPulse - Location-based Notes Sample App

HarmonyOS smart watch app that shows a Map Kit map centred on the user, lets the user drop a named marker at the current position, stores it in a relational database and posts a local notification when the watch comes within 100 m of a saved marker. A Lottie splash screen leads to the map page; location is polled every second while a `dataTransfer` continuous task keeps the app running in the background. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `PageMap` builder |
| SDK | HarmonyOS 5.0.1(13), target and compatible (`build-profile.json5`) |
| Kits | Map Kit (`MapComponent`, markers, my-location layer), Location Kit (`geoLocationManager.getCurrentLocation`), Notification Kit, ArkData (`relationalStore`), Background Tasks (`@ohos.resourceschedule.backgroundTaskManager`, `wantAgent`), Basic Services Kit |
| Permissions | `ohos.permission.INTERNET`, `ohos.permission.LOCATION`, `ohos.permission.APPROXIMATELY_LOCATION`, `ohos.permission.KEEP_BACKGROUND_RUNNING` |
| Background mode | `backgroundModes: ["dataTransfer"]` on `EntryAbility` |
| OHPM packages | `@ohos/lottie` ^2.0.0 (declared in the root `oh-package.json5`) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/SplashPage.ets` | Entry page: Lottie splash for 2 s, then replaces itself with `Index` in the `NavPathStack` |
| `entry/src/main/ets/pages/Index.ets` | Map, "add marker" bar, 1 s location polling, proximity check and notifications |
| `entry/src/main/ets/util/ProximityChecker.ets` | Haversine distance, 100 m radius, notifies each marker once, at most one notification per minute |
| `entry/src/main/ets/util/BackgroundTaskHelper.ets` | Starts and stops the `DATA_TRANSFER` continuous task |
| `entry/src/main/ets/util/LocationUtil.ets`, `util/Constants.ets` | Location permission check and request |
| `entry/src/main/ets/service/Rdb.ets`, `service/LocationTable.ets` | RDB wrapper and the `favoriteTable` CRUD |
| `entry/src/main/ets/constants/CommonConstantsDb.ets` | Store config (`favorites.db`) and table schema |
| `entry/src/main/ets/animation/LottieAnimation.ets` | Canvas Lottie player; animation in `resources/rawfile/pin_location.json` |

## Before it runs

- Map Kit only renders when the app is signed with a profile from AppGallery Connect for a project with Map Kit enabled; the auto-generated debug signature is not enough. `bundleName` is `com.hmosdemos.wearable.geo_pulse`; change it to your own AppGallery Connect app.
- The watch needs location (GPS) on and internet access for map tiles.
- Notifications must be allowed when the app asks (`requestEnableNotification`).

## Build and run

1. Open the repository root in DevEco Studio 5.0.1 or later; the first sync runs `ohpm install` (pulls `@ohos/lottie`).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use a manual AppGallery Connect profile (see above) with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Stop the polling interval and the continuous task in `aboutToDisappear`, as `Index.ets` does.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`) or `agconnect-services.json`.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
