# How to Show Storage Statistics

HarmonyOS smart watch codelab that uses `storageStatistics` from Core File Kit. One page shows the device's built-in total and free storage (`getTotalSizeSync`, `getFreeSizeSync`) and the app's own installation, cache and data size (`getCurrentBundleStats`), formatted as B, KB, MB or GB. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one page (`pages/Index`, struct `StorageExample`) |
| SDK | HarmonyOS 6.0.0(20) compatible, 6.1.1(24) target (`build-profile.json5`) |
| Kits | Core File Kit (`storageStatistics`), Ability Kit, Performance Analysis Kit, ArkUI |
| Permissions | None |
| Bundle name | `com.hmosdemos.wearable.how_to_show_storage_statistics` |
| Tested on | Huawei Watch 5/6, Huawei Watch Kids X1 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | All logic: sync device totals in `aboutToAppear`, async bundle stats in a separate method, `formatSize` |
| `entry/src/main/module.json5` | Device type, abilities |

## Notes

- `aboutToAppear` stays synchronous; the async bundle query runs in its own method (`getOwnBundleStats`). Keep that split.
- `getCurrentBundleStats` has no error handling; a failure leaves the three app values at "—".

## Build and run

1. Open the repository root in DevEco Studio 6.1.1 or later (target SDK 6.1.1(24)); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
