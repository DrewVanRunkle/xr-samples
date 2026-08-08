# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

**Hello Android XR** is a single-module Android Studio (Gradle/Kotlin) sample app demonstrating core Android XR functionality: Spatial Panels, Orbiters, Environments, glTF 3D model rendering (an animated "Bugdroid" model), material/texture overrides, and runtime transform controls. It's a reference sample, not a production app — there is one Activity and no navigation graph, DI framework, networking, or persistence layer.

## Build & development commands

This is a standard Gradle Android project; there is no separate lint/test/build tooling beyond the Gradle wrapper.

```bash
./gradlew build          # full build (compiles, lints, assembles, unit tests)
./gradlew assembleDebug  # build debug APK only
./gradlew test           # run JVM unit tests (module :app)
./gradlew test --tests "com.example.helloandroidxr.SomeTest"  # run a single test class
./gradlew connectedAndroidTest  # run instrumented tests on a connected device/emulator
```

CI (`.github/workflows/ci.yml`) runs on JDK 17 and executes `./gradlew build` then `./gradlew test` on every push/PR to `main`.

There is no dedicated `lint`/`ktlint` invocation configured beyond what `./gradlew build` runs implicitly (Android Lint as part of the standard build lifecycle).

### Running the app

This app targets Android XR devices/emulators specifically (it also runs in a degraded 2D mode on non-XR devices/window sizes). Building it requires:
- Android Studio Canary (or the Gradle/CLI equivalent with a compatible Android XR SDK), since `compileSdk = 36` and the `androidx.xr.*` libraries are pre-release.
- An Android XR emulator image installed via the SDK Manager to actually exercise spatial features. On non-XR devices the app falls back to a non-spatial two-pane layout.

## Architecture

### Module layout

Single `:app` module (`app/src/main/java/com/example/helloandroidxr/`):

- `MainActivity.kt` — the sole Activity; sets content to `HelloAndroidXRApp()` wrapped in the theme.
- `ui/HelloAndroidXRApp.kt` — root composable and layout switching logic (see below).
- `ui/components/` — feature-level composables: `BugdroidModel`, `BugdroidControls`, `BugdroidSliderControls`, `EnvironmentControls`, `SearchBar`, `TextPane`.
- `ui/theme/` — standard Compose Material3 theme (`Color.kt`, `Theme.kt`, `Type.kt`).
- `viewmodel/BugdroidViewModel.kt` — single `ViewModel` holding all UI state for the model transform/visibility/animation.
- `environment/EnvironmentController.kt` — non-Composable class that talks directly to the XR `Session`/`SceneCore` APIs to manage environments and space mode.
- `assets/models/`, `assets/environments/`, `assets/textures/` — glTF models (`.glb`), IBL environment zips, and textures loaded at runtime via `Paths.get(...)` relative paths (not Android resource IDs).

### Spatial vs. non-spatial layout branching

The app has exactly one entry point (`HelloAndroidXRApp`) that branches on `LocalSpatialCapabilities.current.isSpatialUiEnabled`:
- **Spatial UI enabled** (running on/emulating an XR device in full-space mode): renders a `Subspace { SpatialRow { SpatialColumn { ... } } }` tree of `SpatialPanel`s (`SpatialLayout`), each panel movable/resizable, with `Orbiter`s anchored to panel edges for floating controls (search bar, environment controls).
- **Spatial UI disabled** (2D window, home space, or non-XR device): renders an ordinary Compose `NonSpatialTwoPaneLayout` that switches between side-by-side and top/bottom panes based on `WindowSizeClass`.

Both layout modes share the same three content blocks (`PrimaryContent`, `BlockOfContentOne`, `BlockOfContentTwo`), which themselves further branch on spatial capability/`LocalSpatialConfiguration.current.hasXrSpatialFeature` to decide whether to show the actual Bugdroid/environment/slider controls or a placeholder `TextPane`. When adding new spatial UI, follow this same pattern: build the composable content once, then place it into whichever container (`SpatialPanel`/`Orbiter` vs. plain `Surface`/`Row`/`Column`) the current mode requires — don't duplicate business logic per layout.

### State management

`BugdroidViewModel` is the single source of truth for all model transform state (`BugdroidUiState` → `ModelTransform`: scale, rotation, offset, material color, material properties, plus `showBugdroid`/`animateBugdroid`/`visibleSliderGroup`). It's a plain `StateFlow`-based `ViewModel` (no Hilt/DI — instantiated directly with `BugdroidViewModel()` in `HelloAndroidXRApp`). All mutations go through `update { currentState -> currentState.copy(...) }` and clamp values via `coerceIn` against the `MIN_*`/`MAX_*` constants defined at the top of the file — follow this pattern (immutable `copy`, explicit min/max constants) when adding new adjustable properties rather than allowing unclamped values.

`visibleSliderGroup: SliderGroup` is an enum used to ensure only one slider control group is shown at a time (an explicit state, not several independent booleans) — follow this pattern for other mutually-exclusive UI toggles.

### XR platform integration

Two areas talk directly to `androidx.xr.*` platform APIs rather than going through the ViewModel:

- **`EnvironmentController`** (`environment/EnvironmentController.kt`): wraps an XR `Session` + `CoroutineScope` to load/cache `GltfModel`/`ImageBasedLightingAsset` assets and switch `SpatialEnvironment` preferences, request full/home space, and toggle passthrough. It's constructed with `remember(activity) { EnvironmentController(session, activity.lifecycleScope) }` inside `EnvironmentControls` — one instance per activity, not shared globally. Assets are cached in an in-memory `HashMap` keyed by asset path so `GltfModel.create`/environment loads aren't repeated.
- **`BugdroidModel`** (`ui/components/BugdroidModel.kt`): loads the animated glTF model via `SpatialGltfModelSource.fromPath`, looks up a specific named node (`Droid_Solo:Bugdroid`) to apply a custom `KhronosPbrMaterial` override (base color / metallic / roughness driven by `ModelTransform`), and starts/stops a named animation (`Armature|Take 001|BaseLayer`) based on `animateBugdroid`. It's wrapped in `PlanarEmbeddedSubspace` to anchor the 3D entity inside the 2D layout, and scale is computed dynamically from the panel's measured size (`onSizeChanged`) combined with the user-controlled `modelTransform.scale`.

When touching either of these, note they reference specific glTF node/animation names by string (`"Droid_Solo:Bugdroid"`, `"Armature|Take 001|BaseLayer"`) that only exist in `bugdroid_animated_wave.glb` — changing the model asset requires updating these identifiers too.

### Dependency versions

Dependencies are centralized in `gradle/libs.versions.toml` (version catalog) and referenced via `libs.*` in `build.gradle.kts` files — add new dependencies there rather than hardcoding coordinates. Several `androidx.xr.*` libraries (`compose`, `scenecore`, `arcore`, `extensions-xr`) are pre-release alpha/beta versions tied to the Android XR SDK; `androidx-extensions-xr` is `compileOnly` (required for Proguard minification, not runtime).
