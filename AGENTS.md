# HIIT Squat Trainer

Smart wearable (HarmonyOS watch) squat trainer. A Lottie splash leads to a setup screen where the user picks a work duration and a squat target; the workout page counts squats from the accelerometer Z axis, runs a countdown, and gives haptic cues for start, reps, the halfway mark and the last 5 seconds. A detail page shows the result, and a progress page lists past sessions with totals, best reps, a daily streak and weekly reps, plus a "remind me tomorrow" button that publishes a reminder. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one `@Entry` page (`SplashPage`) hosting a `Navigation` with a `navDestination` builder; services use `@ObservedV2`/`@Trace` |
| SDK | HarmonyOS 5.0.1(13), compatible (`build-profile.json5`); no target set |
| Kits | Sensor Service Kit (`sensor` accelerometer, `vibrator`), ArkData (`preferences`), Background Tasks Kit (`reminderAgentManager`), Notification Kit |
| Third-party OHPM | `@ohos/lottie` ^2.0.0 (`entry/oh-package.json5`) |
| Permissions | `ohos.permission.ACCELEROMETER`, `ohos.permission.VIBRATE`, `ohos.permission.PUBLISH_AGENT_REMINDER` |
| Tested on | Huawei Watch 5, DevEco Studio simulator (README) |
| Bundle | `com.hmosdemos.wearable.workout_center` |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/SplashPage.ets` | Entry page: Lottie splash for 5 s, then `replacePath` to `Index`; owns the `Navigation` and the page map |
| `entry/src/main/ets/pages/Index.ets` | Duration and squat target steppers, streak and weekly stats, Start and Progress buttons |
| `entry/src/main/ets/pages/MainPage.ets` | Workout: countdown gauge, `sensor.on/off(ACCELEROMETER)`, rep counting, haptics |
| `entry/src/main/ets/pages/DetailPage.ets` | Session result, restart, reminder for tomorrow |
| `entry/src/main/ets/pages/ProgressPage.ets` | History list and aggregate stats, reminder button |
| `entry/src/main/ets/core/motion/SquatDetector.ets` | Squat detection: 8-sample baseline, smoothed Z offset, down/up thresholds, 650 ms minimum between reps |
| `entry/src/main/ets/core/services/TimerService.ets` | Singleton countdown, rep count, finish/tick callbacks |
| `entry/src/main/ets/core/services/WorkoutStorageService.ets` | Preferences store `workout_center_store`: preset, history (max 40), reminder id, stats and streak |
| `entry/src/main/ets/core/services/ReminderService.ets` | Timer reminder 24 h ahead; enables notifications first |
| `entry/src/main/ets/core/services/HapticService.ets` | Vibration durations per cue, 120 ms debounce |
| `entry/src/main/ets/animation/LottieAnimation.ets` | Canvas-based Lottie wrapper; plays `rawfile/splash.json` |
| `entry/src/main/ets/util/ConstantUI.ets` | Sizes and constants |

## How squat detection works

- `SquatDetector.accept(z, timestamp)` returns `true` once per rep: offset below `-1.45` marks "down", offset above `1.3` after down counts a rep.
- A gap of more than 2.2 s between samples resets the detector; thresholds are tuned for wrist motion and may need adjusting per device.
- Reps only count while `TimerService.status` is `RUNNING`, and never above the target.
- Always call `stopSensor()` (`sensor.off`) when leaving the workout page.

## Build and run

1. Open the repository root in DevEco Studio 5.0.1 or later; the first sync runs `ohpm install` for `@ohos/lottie`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch (rep counting needs a real accelerometer) or the emulator for UI. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Strings live in `entry/src/main/resources/base/element/string.json`; use `$r('app.string.*')`, not literals.
- Use `sensor.on/off` from Sensor Service Kit, not the deprecated `subscribeAccelerometer`.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`, `*.csr`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
