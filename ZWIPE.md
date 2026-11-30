# Why this branch exists

`zwipe-0.37` is upstream tag `tao-v0.37.0` plus two commits: the version reads 0.34.9, and the iOS event loop keeps running while a list scrolls. zwipe and cairn patch it in with `tao = { git = "https://github.com/scadoshi/tao", branch = "zwipe-0.37" }`.

Never open a pull request from this branch upstream. The version number is fake.

## iOS 27 needs tao 0.35 or newer

iOS 27 kills any app that hasn't adopted the UIScene lifecycle about 100ms after launch, in `_UIApplicationEvaluateRuntimeIssueForNoSceneLifecycleAdoption`. App Review rejected zwipe 1.10.2 build 80 for it on 2026-09-23.

The app needs two things. `UIApplicationSceneManifest` in `Info.plist` (zwipe sets it in `zwiper/Dioxus.toml`), because UIKit decides from that key alone. And a tao that serves its window from a `UISceneDelegate`, or UIKit connects a scene nothing draws into and the screen stays black.

tao added scene support in 0.35.0 (`src/platform_impl/ios/scene.rs`) and fixed an early release of the `UISceneConfiguration` in 0.37.0.

## Why the version reads 0.34.9

`dioxus-desktop` 0.7 requires `tao ^0.34`, and cargo silently ignores a patch outside that range. Calling this 0.34.9 lets the patch apply. `dioxus-desktop` 0.7.10 and `wry` 0.53.5 compile against tao 0.37 unchanged.

On Android, tao 0.37 renamed its JNI entry points (`onCreate`, `onResume` and the rest) and reads the activity's `id`, but dx 0.7.10 still generates an activity that calls the 0.34 names. zwipe's `zcripts/android/wry_activity.sh` rewrites it after every `dx bundle`.

## The iOS event loop runs mid-scroll

`src/platform_impl/ios/event_loop.rs` adds its three run-loop observers in `kCFRunLoopCommonModes`, where upstream uses `kCFRunLoopDefaultMode`, and treats `kCFRunLoopEntry` as a no-op instead of `unimplemented!()`.

Those observers are what hand the app its queued events. While a finger drags or a list glides, UIKit runs the main loop in `UITrackingRunLoopMode`, which upstream's observers don't watch, so on Dioxus every DOM edit and `eval` waited for the scroll to stop. Common modes include tracking mode, and entering it is what fires `kCFRunLoopEntry`. tao's macOS backend already uses common modes.

On an iPhone 16 (iOS 26.6) a mid-glide tap's update landed about 1.2s late before this, and while the list was still moving after.

Upstream PR tauri-apps/tao#1163 makes the same mode change but keeps the `unimplemented!()` arm.

## When to delete it

Delete the branch once a released `dioxus-desktop` takes tao 0.35 or newer and that tao registers the iOS observers in common modes. tao 0.38.0 still doesn't.

If dioxus moves first, put the observer commit on that exact tao tag under its real version, on a new branch. When both hold, drop the `[patch.crates-io]` line in zwipe and cairn, and drop `wry_activity.sh` once dx generates an activity with tao's JNI names. Keep the `Info.plist` key either way.

A patch that doesn't apply is only a warning, so check `cargo tree -i tao` after any change. Consumers pin a commit in `Cargo.lock`, so run `cargo update -p tao` after pushing here.
