# NFC HCE Simulator

Smart wearable (HarmonyOS watch) demo that simulates NFC Host Card Emulation (HCE) without any NFC API. A splash page forwards to a single emulator page for an "Access Card": Start runs a timed sequence of mock APDU steps (SELECT application, Auth request, Read data, Complete, one every 2 s) with an ACTIVE/INACTIVE indicator, toasts and a "Last Action" line; Stop ends it. A notice explains that third-party HCE is not available on wearables (Huawei Pay and system services only). Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder, `@ObservedV2` view models |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`PromptAction` toasts), Performance Analysis Kit (`hilog`). No NFC Kit: everything is simulated |
| Permissions | None |
| Modules | `entry` (HAP), `core` (HAR, `file:../core`) |
| Third-party packages | None |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Root `Navigation` on the shared `NavPathStack`; `routeMap` shows `SplashPage` for `Splash` and `HCEPage` for every other name |
| `entry/src/main/ets/pages/SplashPage.ets` | Pushes the route `PinEntry` on appear, which lands on `HCEPage` through the fallback branch |
| `entry/src/main/ets/pages/HCEPage.ets` | Emulator UI and the simulated transaction timer (`setInterval`, 2000 ms) |
| `entry/src/main/ets/viewmodels/SplashViewModel.ets` | Extends `BaseViewModel`; `splashStart()` (3 s delay, route `Dashboard`) is not called |
| `core/src/main/ets/components/CoreModule.ets` | Singleton holding colors, floats, media, strings and the navigation service |
| `core/src/main/ets/services/NavigationService.ets` | Singleton `NavPathStack` wrapper (`push`, `replace`, `pop`) |
| `core/src/main/ets/viewmodels/BaseViewModel.ets` | `navigateToPage`, `navigateAndClearStack` |
| `core/src/main/ets/constants/` | `CommonColors`, `CommonFloats` (sizes and margins used by `HCEPage`) |
| `core/src/ohosTest/`, `core/src/test/` | Template Hypium tests, no app-specific cases |

## Gotchas

- Route names are matched only against `Splash`; any other name renders `HCEPage`. Add explicit branches in `Index.ets` before adding pages.
- No NFC API is called and no NFC permission is declared; status values and transactions are fixed strings in `HCEPage.ets`. Keep docs clear that this is a simulation.
- `HCEPage` imports `core/src/main/ets/constants/CommonFloats` by source path instead of the HAR's `Index.ets` exports.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
