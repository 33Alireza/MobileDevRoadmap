<p align="center">
  <img alt="Mobile Development Roadmap" src="MobileDevelopment-Logo.png" width="320">
</p>

<h1 align="center">🚀 Mobile Development Roadmap</h1>

<p align="center">
  A practical, up-to-date guide to becoming a mobile engineer with Kotlin, Swift, Kotlin Multiplatform, React Native, .NET MAUI and Flutter.
</p>

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=kotlin,swift,js,ts,react,cs,dotnet,dart,flutter,androidstudio,firebase,supabase,github" alt="Tech stack icons">
  </a>
</p>

---

## 📑 Table of Contents

- [How to Use This Roadmap](#-how-to-use-this-roadmap)
- [Core Stack](#-core-stack)
- [Foundations](#-foundations)
- [Android Development](#-android-development)
- [iOS Development](#-ios-development)
- [Cross-Platform](#-cross-platform)
- [AI for Mobile](#-ai-for-mobile)
- [Version Control](#-version-control)
- [Cloud and Backend](#-cloud-and-backend)
- [Projects and Portfolio](#-projects-and-portfolio)
- [Contributing](#-contributing)

---

## 🧭 How to Use This Roadmap

This is an open-source roadmap for people who want to build real mobile apps, from first install to Play Store and App Store releases. It covers:

- 📱 Structured paths for **Android**, **iOS** and **cross-platform** (KMP, React Native, .NET MAUI, Flutter)
- 🧠 Architecture, testing and clean-code practices for mobile apps
- 🧩 The libraries, frameworks and tools used in modern production apps
- ☁️ Backend, CI/CD, testing, security and release workflows
- 🛠️ Project ideas that turn what you learn into a portfolio

**Suggested path**

```mermaid
flowchart LR
    A[Foundations] --> B{Pick a track}
    B --> C[Android: Kotlin + Compose]
    B --> D[iOS: Swift + SwiftUI]
    B --> E[Cross-platform: KMP, React Native, MAUI, Flutter]
    C --> F[Architecture, Data, Networking]
    D --> F
    E --> F
    F --> G[Testing, CI/CD, Release]
    G --> H[Portfolio and Open Source]
```

**Tips**

- Pick **one** track first and ship a small app before starting another.
- Every section has a **Goal**. If you can do the goal, move on. You don't need to memorize every bullet.
- Items marked *(legacy)* still exist in many codebases and job descriptions. Learn them after the modern approach, mainly to read and maintain old code.
- Items marked *(optional)* are useful but not required to get hired or ship.
- Prefer **official documentation** over random tutorials. Each track lists its best starting points.

---

## ✨ Core Stack

| Platform           | Language                | UI Framework                      | Official Start Here |
|--------------------|-------------------------|-----------------------------------|---------------------|
| **Android**        | Kotlin                  | Jetpack Compose                   | [developer.android.com/courses](https://developer.android.com/courses) |
| **iOS**            | Swift                   | SwiftUI                           | [developer.apple.com/tutorials/swiftui](https://developer.apple.com/tutorials/swiftui) |
| **Cross-Platform** | Kotlin                  | Kotlin Multiplatform + Compose MP | [kotlinlang.org/docs/multiplatform](https://kotlinlang.org/docs/multiplatform.html) |
| **Cross-Platform** | JavaScript / TypeScript | React Native (Expo)               | [reactnative.dev](https://reactnative.dev) |
| **Cross-Platform** | C#                      | .NET MAUI                         | [learn.microsoft.com/dotnet/maui](https://learn.microsoft.com/dotnet/maui/) |
| **Cross-Platform** | Dart                    | Flutter                           | [docs.flutter.dev](https://docs.flutter.dev) |

---

## 🧱 Foundations

Goal: Learn the skills every mobile developer needs, regardless of platform.

* **Programming basics**: variables, control flow, functions, OOP, error handling
* **Data structures and algorithms**: arrays, lists, maps, sets, stacks, queues, trees, sorting, searching, Big-O
* **How the internet works**: HTTP/HTTPS, DNS, REST, JSON, status codes, authentication basics
* **Command line basics**: navigating folders, running tools, reading logs
* **Git and GitHub**: see [Version Control](#-version-control)
* **UI/UX basics**: layout, typography, color, spacing, accessibility, platform design guidelines (Material Design, Apple HIG)
* **English for documentation**: most official docs and libraries are in English

---

## 🤖 Android Development

### 0) ⚙️ System and Tooling Setup

Goal: A fast, stable dev environment.

* **IDE**: Android Studio (includes a bundled JDK, SDK Manager and emulator)
* **Build system**: Gradle with Kotlin DSL and **version catalogs** (`libs.versions.toml`)
* **Devices**: Android Emulator (AVD) plus at least one real device for testing
* **Helpers**: SDKMAN! (JDK management), Homebrew (macOS)
* **Learn**: Logcat, Layout Inspector, device file explorer, `adb` basics

---

### 1) 🌌 Kotlin Programming Language

Goal: Write readable, idiomatic Kotlin.

* **Basics**: data types, variables (`val`/`var`), operators, string templates
* **Collections**: Array, List, Set, Map, TreeMap, Sequences
* **Control flow**: `if`, `when`, `for`, `while`, `break`/`continue`, ranges
* **Null safety and errors**: nullable types, safe call, Elvis operator, `try`/`catch`, `Result`
* **Functions**: lambdas, higher-order functions, extension functions, infix functions, default parameters, named arguments, scope functions (`let`, `apply`, `run`, `also`, `with`)
* **OOP**: classes and objects, constructors, inheritance, visibility modifiers, packages, `data class`, `abstract class`, `enum class`, `sealed class`/`sealed interface`, `interface`, `object`/`companion object`, nested and inner classes
* **Type system**: smart casts, safe casts, type checks, generics (variance, `reified`)
* **Advanced**: delegation (`by`), property delegates, operator overloading, `inline`/`value` classes, DSLs

---

### 2) 🧩 Android Fundamentals

Goal: Understand the platform lifecycle and app structure.

* **App components**: Activity, Service (foreground services), BroadcastReceiver, ContentProvider
* **App Manifest**, **Resources** (strings, drawables, qualifiers, localization), **Permissions**
* **Intents**: explicit/implicit, PendingIntent, deep links and App Links
* **Lifecycle**: Activity lifecycle, configuration changes, process death, saved state (`ViewModel` + `SavedStateHandle`)
* **Modern system behavior**: edge-to-edge UI, predictive back, Photo Picker, runtime permission flows
* **Core Jetpack libraries**: Core KTX, Lifecycle, ViewModel, Navigation, WorkManager, DataStore, Room, App Startup
* **View system *(legacy)***: XML layouts, ConstraintLayout, ViewBinding, RecyclerView, Fragments, custom views (Canvas, Paint). Learn enough to maintain existing apps.
* **Old libraries to recognize *(legacy)***: LiveData, DataBinding, Multidex, Slices, `AsyncTask`

---

### 3) 💎 Jetpack Compose

Goal: Build modern, reactive UIs with Material 3.

* **Composables**, **state and recomposition**, `remember`, `rememberSaveable`, state hoisting
* **Layouts**: Row, Column, Box, LazyColumn/LazyRow/LazyGrid, Modifiers, `ConstraintLayout` for Compose
* **Material 3**: theming, dynamic color, typography, Scaffold, top/bottom bars, FAB, Snackbar, dialogs, bottom sheets
* **Navigation**: Navigation Compose (and the newer Navigation 3), type-safe routes, argument passing, back stack
* **Side effects**: `LaunchedEffect`, `DisposableEffect`, `rememberCoroutineScope`, `collectAsStateWithLifecycle`
* **Animations**: `animate*AsState`, `AnimatedVisibility`, transitions, shared element transitions
* **Adaptive UI**: `WindowSizeClass`, adaptive layouts, foldables, tablets, ChromeOS
* **Accessibility**: content descriptions, semantics, TalkBack, touch target sizes
* **Interop**: `AndroidView` and `ComposeView` for migrating View-based screens
* **Compose performance**: stability, `derivedStateOf`, keys in lazy lists, Compose compiler metrics
* **Previews and tooling**: `@Preview`, Layout Inspector, UI tests

---

### 4) 🏢 Architecture and State Management

Goal: Scalable, testable app structure.

* **Layers**: UI → ViewModel → (optional) Use Cases → Repository → Data Sources
* **Patterns**: MVVM, MVI, Unidirectional Data Flow (UDF), single source of truth. MVP is *(legacy)*.
* **UI state**: immutable state classes, `StateFlow`, one-time events handled as state
* **Dependency Injection**: Hilt (built on Dagger), Koin, or manual DI. Learn why DI matters first.
* **Modularization**: `app`, `feature:*`, `core:*`, convention plugins, dynamic feature delivery
* **Principles**: separation of concerns, SOLID, pragmatic Clean Architecture
* **Read**: Google's official *Guide to app architecture*

---

### 5) 💉 Data and Persistence

Goal: Store and cache data safely.

* **Key-value and typed settings**: DataStore (Preferences and Proto). SharedPreferences is *(legacy)*.
* **SQL with Room**: entities, DAOs, relations, migrations, Flow queries, KSP
* **Offline-first**: local database as source of truth, caching, sync strategies, pagination
* **Files and media**: app-specific storage, Scoped Storage, MediaStore, Photo Picker
* **Encryption**: Android Keystore, Tink, SQLCipher. Note that the Jetpack `security-crypto` APIs are deprecated.

---

### 6) 🛜 Networking and APIs

Goal: Robust HTTP and real-time communication.

* **Concepts**: HTTP basics, REST, GraphQL, WebSocket, authentication (OAuth 2.0, JWT), token refresh
* **Resilience**: error handling, retries with backoff, timeouts, connectivity awareness, caching
* **Tools**:
    * REST: Retrofit + OkHttp, or Ktor Client
    * Serialization: kotlinx.serialization (Moshi is also fine; Gson is *legacy*)
    * GraphQL: Apollo Kotlin
    * WebSocket: OkHttp WebSocket, Ktor Client
    * Images: Coil
    * Pagination: Paging 3
    * Observability: OkHttp logging interceptor, Chucker or Flipper-style inspectors (debug builds only)
    * RxJava *(legacy)*

---

### 7) 🪶 Concurrency: Coroutines and Flow

Goal: Efficient, safe async programming.

* Suspend functions, `CoroutineScope`, structured concurrency, cancellation
* Dispatchers (`Main`, `IO`, `Default`), `viewModelScope`, `lifecycleScope`
* Builders: `launch`, `async`/`await`, `withContext`, `supervisorScope`
* Cold vs hot streams: `Flow`, `StateFlow`, `SharedFlow`, `stateIn`, `shareIn`
* Operators: `map`, `combine`, `flatMapLatest`, `debounce`, `catch`, `retry`, `distinctUntilChanged`
* Exception handling in coroutines, testing coroutines (`runTest`, Turbine)

---

### 8) 👾 Background Work and System APIs

Goal: Respect battery and system policies.

* **WorkManager** for deferrable and guaranteed work
* **Foreground services** (only when required) with the correct foreground service type
* Alarms and exact alarm restrictions
* Doze, App Standby, battery optimization, background execution limits
* Broadcasts and manifest vs runtime receivers
* Notifications: channels, styles, runtime notification permission, user-visible tasks

---

### 9) 💽 Device Capabilities

Goal: Integrate hardware and platform services.

* Location (Fused Location Provider), geofencing, Maps (Maps Compose)
* **CameraX** (photo, video, analysis), **Media3** (playback, ExoPlayer)
* Bluetooth LE, NFC, Wi-Fi, sensors (accelerometer, gyroscope)
* **Biometrics**, **Credential Manager** (passkeys, Sign in with Google)
* **Health Connect** (health and fitness data)
* Permissions UX: ask in context, handle "denied" gracefully

---

### 10) 🔥 Firebase and Backend Integrations

Goal: Ship faster with managed services.

* Authentication (email, OAuth, passkeys)
* Firestore / Realtime Database, Cloud Storage
* Crashlytics, Analytics, Performance Monitoring
* Remote Config, A/B Testing
* Firebase Cloud Messaging (push)
* App Distribution
* Alternatives: Supabase, Appwrite, a custom backend (see [Cloud and Backend](#-cloud-and-backend))

---

### 11) 🧪 Testing Strategy

Goal: Confident changes with fast feedback.

* Unit tests: JUnit 4/5, MockK or fakes, Turbine for Flow, `kotlinx-coroutines-test`
* UI tests: Compose UI testing, Espresso (for View-based screens)
* Robolectric for fast JVM tests of Android code
* Screenshot testing: Paparazzi or Roborazzi *(optional)*
* API tests with MockWebServer, contract tests for DTOs
* Test pyramid: many unit tests, fewer integration tests, few end-to-end tests
* Prefer **fakes** over heavy mocking where practical

---

### 12) 🫁 Performance and Quality

Goal: Smooth UX, small APKs, no leaks.

* **Profiling**: Android Studio Profiler (CPU, memory, network, energy), Perfetto, system tracing
* **Benchmarking**: Macrobenchmark, **Baseline Profiles**, startup optimization
* **Jank and responsiveness**: frame drops, ANRs, StrictMode
* **Leaks**: LeakCanary
* **Static analysis**: Android Lint, ktlint, Detekt, Spotless
* **Shrinking**: R8 rules, resource shrinking, app size analysis
* **Platform requirements**: keep up with target API level and 16 KB page size support for native code

---

### 13) 🔐 Security and Privacy

Goal: Protect users and comply with Google Play policies.

* HTTPS/TLS, Network Security Config, certificate pinning (know the trade-offs)
* Safe storage: Keystore, Tink, SQLCipher
* Biometric Prompt and device credentials
* **Play Integrity API**, tamper and root checks (as needed)
* Never ship secrets in the APK. Use a backend for sensitive keys.
* Permission best practices and data minimization
* Data Safety form, privacy policy, account deletion requirements
* OWASP MASVS as a checklist

---

### 14) 🛒 Build, Release and Play Console

Goal: Ship confidently and iteratively.

* Gradle Kotlin DSL, build types, product flavors, build variants
* Versioning (SemVer + `versionCode`), changelogs, release notes
* **Android App Bundles (AAB)**, signing configs, **Play App Signing**
* Play Console tracks: internal, closed, open, production, staged rollouts
* Store listing, screenshots, content rating, target audience
* In-App Updates, **Play Billing** (subscriptions and one-time purchases)
* Feature flags and Remote Config for safe launches

---

### 15) 🎡 CI/CD Automation

Goal: Repeatable builds, instant feedback.

* GitHub Actions, Bitrise or CircleCI
* Pipeline: assemble → unit tests → lint → static analysis → instrumented tests → artifact upload
* Gradle build cache, dependency caching, Gradle build scans
* Signing and secrets handled through CI secrets
* Fastlane or Gradle Play Publisher *(optional)*, Firebase App Distribution

---

### 16) 🔭 Monitoring and Observability

Goal: Know when things break, before users tell you.

* **Crash reporting**: Crashlytics, Sentry
* **Logs**: Timber, structured logs, log levels per build type
* **Performance**: Firebase Performance, Android vitals in Play Console
* **Advanced**: OpenTelemetry *(optional)*

---

### 17) 🪐 Beyond Phones

Goal: Expand to other form factors.

* Large screens, foldables and ChromeOS (adaptive layouts)
* Wear OS (Compose for Wear OS, Tiles, complications)
* Android TV / Google TV
* Android Auto and Android Automotive OS
* App widgets with **Glance**, App Shortcuts
* Dynamic feature modules and on-demand delivery

---

### 18) 🎨 Code Style, Docs and Collaboration

Goal: Sustainable, team-friendly code.

* Kotlin coding conventions and Android Kotlin style guide
* ktlint + Detekt
* ADRs (Architecture Decision Records), docs in repo
* Conventional Commits, PR templates, CODEOWNERS
* Feature flag and A/B experiment hygiene

---

### 19) ♻️ Quality Bar (Definition of Done)

A release-ready Android app should meet these:

* [ ] Unit tests cover business logic
* [ ] UI tests cover critical user flows
* [ ] Lint and Detekt are clean
* [ ] No known memory leaks (checked with LeakCanary)
* [ ] Fast cold start on a mid-range device (target under 2 seconds, measured with Macrobenchmark)
* [ ] Edge-to-edge, dark mode and dynamic type/font scaling look right
* [ ] Accessibility checks pass (TalkBack, contrast, touch targets)
* [ ] Localization-ready, RTL tested
* [ ] R8 minification and resource shrinking enabled and tested
* [ ] Crash-free sessions above 99.5% after release

---

## 🍎 iOS Development

### 1) ⚙️ macOS and Xcode Setup

Goal: Set up your environment and get comfortable with Xcode.

* A Mac is required for building and shipping iOS apps
* Install **Xcode** from the Mac App Store
* Learn the interface: editor, previews, simulator, debug area, project navigator
* Install Command Line Tools:
  ```bash
  xcode-select --install
  ```
* Learn schemes, targets, build configurations and `Info.plist` / build settings

---

### 2) 🍏 Understanding the Apple Ecosystem

Goal: Understand how Apple's platforms and distribution work.

* iOS, iPadOS, watchOS, tvOS, macOS, visionOS
* App lifecycle on Apple platforms (SwiftUI `App` lifecycle, scene phases)
* Apple Developer Program, App IDs, certificates, provisioning profiles, automatic signing
* Apple Human Interface Guidelines (HIG), the foundation of Apple UI design

---

### 3) 🕊️ Swift Programming Language: Basics

Goal: Build a strong foundation in Swift.

* Variables and constants (`let`/`var`), types, string interpolation
* Control flow: `if`, `switch` (pattern matching), loops, ranges
* Functions and closures
* Optionals: optional binding, `guard let`, `??` (nil-coalescing), optional chaining
* Structs, classes, enums with associated values
* Collections: Array, Dictionary, Set

---

### 4) 🦅 Swift: Intermediate Concepts

Goal: Understand intermediate language mechanics.

* Protocols and extensions
* Generics and `some`/`any` types
* Access control (`public`, `internal`, `fileprivate`, `private`)
* Error handling (`throws`, `do`-`try`-`catch`, `Result`)
* Initializers, computed properties, property observers, `mutating` methods
* Value types vs reference types
* Property wrappers

---

### 5) 🐦 Swift: Advanced Concepts

Goal: Write modern, safe Swift.

* Protocol-oriented programming
* Memory management: ARC, retain cycles, `weak`/`unowned`
* **Swift Concurrency**: `async`/`await`, `Task`, structured concurrency, `actor`, `@MainActor`, `Sendable`
* **Swift 6 language mode** and strict concurrency checking
* Macros and result builders (understand how SwiftUI uses them)
* Functional patterns: `map`, `filter`, `reduce`, `compactMap`

---

### 6) 🔷 SwiftUI Fundamentals

Goal: Learn the modern declarative UI framework.

* Declarative vs imperative UI
* Building blocks: `View`, `Text`, `Image`, `VStack`, `HStack`, `ZStack`, `List`, `ScrollView`, `LazyVStack`, `Form`
* Modifiers and layout system
* **State and data flow**:
    * `@State`, `@Binding`
    * `@Observable` (Observation framework), `@Bindable`
    * `@Environment`
    * `@StateObject`, `@ObservedObject`, `@EnvironmentObject` *(legacy, still common in older code)*
* Previews and the SwiftUI lifecycle
* Animations, transitions and gestures

---

### 7) 🧭 Navigation and App Structure (SwiftUI)

Goal: Structure multi-screen apps.

* `NavigationStack` with value-based navigation and `NavigationPath`
* `TabView`, sheets, full-screen covers, alerts and confirmation dialogs
* Passing data between screens, deep links and URL handling
* Coordinator/router patterns for larger apps

---

### 8) 🚉 Data Persistence

Goal: Store and manage data locally.

* `UserDefaults` / `@AppStorage` (simple settings)
* `FileManager` (documents and files)
* **SwiftData** (modern persistence, built on Core Data)
* Core Data *(legacy, still widely used)*
* **Keychain** for secrets and tokens
* CloudKit / iCloud sync

---

### 9) 🛜 Networking and APIs

Goal: Fetch and process real-world data.

* REST and JSON
* `URLSession` with `async`/`await`
* `Codable` for decoding and encoding
* Error handling, loading and empty states, retries
* Authentication (OAuth 2.0 / Sign in with Apple), token storage in Keychain
* Image loading and caching

---

### 10) 🛠️ App Architecture

Goal: Structure scalable, maintainable apps.

* MVVM with SwiftUI and `@Observable`
* Layered design: UI, domain/logic, data
* Dependency injection (initializer injection, SwiftUI `Environment`)
* The Composable Architecture (TCA) *(optional, popular in some teams)*
* MVC, VIPER *(legacy, know them for older codebases)*

---

### 11) 🎁 Swift Package Manager and Dependencies

Goal: Manage libraries efficiently.

* **Swift Package Manager (SPM)** inside Xcode, which is the default today
* Semantic versioning and dependency updates
* Splitting your app into local packages (modularization)
* CocoaPods and Carthage *(legacy)*
* Common packages: Kingfisher or Nuke (images), Lottie (animation), swift-log, swift-collections

---

### 12) 🗼 Design and UI/UX Principles

Goal: Build apps that feel native.

* Human Interface Guidelines
* Typography, spacing, color, alignment, SF Symbols, Dynamic Type
* Dark Mode and the latest Apple design language (Liquid Glass on current OS versions)
* Accessibility: VoiceOver, larger text, reduced motion, contrast
* iPad layouts, adaptive UI, Split View and multitasking

---

### 13) 🧰 UIKit Essentials

Goal: Read, maintain and extend UIKit code.

* `UIViewController` lifecycle
* Auto Layout, stack views, programmatic UI, Storyboards/XIBs
* `UITableView`, `UICollectionView` (diffable data sources, compositional layout)
* Navigation: `UINavigationController`, `UITabBarController`
* Delegation, `NotificationCenter`, target-action

> New apps should start with SwiftUI. UIKit still matters because large production apps and many libraries use it.

---

### 14) 🌈 SwiftUI and UIKit Interop

Goal: Bridge both frameworks.

* `UIViewRepresentable`, `UIViewControllerRepresentable`
* `UIHostingController` to embed SwiftUI in UIKit
* Migrating UIKit screens to SwiftUI gradually

---

### 15) 🪮 Reactive Programming *(optional)*

Goal: Handle async streams reactively.

* Combine: publishers, subscribers, operators, `@Published`
* `AsyncSequence` and `AsyncStream` (the modern alternative for many cases)
* When to use Combine vs `async`/`await`

---

### 16) 🧪 Testing

Goal: Ensure reliability.

* **Swift Testing** (`@Test`, `#expect`) for modern unit tests
* **XCTest** for UI tests, performance tests, and older codebases
* Mock network layers with protocols or `URLProtocol`
* Snapshot tests *(optional)*
* Test plans in Xcode, code coverage, TDD concepts

---

### 17) 🦾 Debugging and Profiling

Goal: Find and fix performance, memory and crash issues.

* Xcode debugger: breakpoints, watchpoints, view debugger, memory graph
* **Instruments**: Time Profiler, Allocations, Leaks, Energy, SwiftUI instrument
* Read and symbolicate crash reports (Xcode Organizer)
* Unified logging with `Logger` / `os_log`

---

### 18) 🛒 App Distribution and App Store

Goal: Prepare and publish your app.

* Apple Developer Program, certificates, App IDs, provisioning profiles
* App Store Connect, **TestFlight** (internal and external testing)
* App icons, launch screen, versioning (version and build number)
* Privacy manifests, App Privacy ("nutrition labels"), required-reason APIs, App Tracking Transparency
* App Review guidelines, submission, phased releases
* **StoreKit 2** for in-app purchases and subscriptions

---

### 19) 💇 Continuous Integration / Delivery (CI/CD)

Goal: Automate build, test and release.

* **Xcode Cloud**, GitHub Actions or Bitrise
* **Fastlane** for signing, builds, screenshots, uploads
* Automated tests and beta distribution
* Automated versioning and changelogs

---

### 20) 🏖️ Advanced Topics

Goal: Explore specialized Apple frameworks.

* Local and push notifications (APNs, Firebase Cloud Messaging)
* **Widgets**, **Live Activities**, App Extensions
* **App Intents**, Shortcuts and Siri integration
* Background tasks (`BGTaskScheduler`)
* CloudKit and iCloud sync
* On-device AI: Core ML, Vision, Natural Language, **Foundation Models** framework
* ARKit / RealityKit
* HealthKit, MapKit, Core Location, AVFoundation

---

### 21) 💫 Going Beyond

Goal: Expand beyond iPhone apps.

* macOS apps with SwiftUI
* watchOS, tvOS, visionOS
* Contribute to open-source Swift packages
* Publish your own Swift package
* Server-side Swift (Vapor, Hummingbird) *(optional)*

---

## 🌐 Cross-Platform

Goal: Ship to Android and iOS (and sometimes desktop and web) without maintaining two separate codebases.

Learning order used in this roadmap:

| # | Stack | Language | UI approach | Best fit |
|---|-------|----------|-------------|----------|
| 1 | [Kotlin Multiplatform](#kotlin-multiplatform-kmp) + [Compose Multiplatform](#compose-multiplatform-cmp) | Kotlin | Native UI, or shared Compose UI | Teams with Kotlin/Android skills, sharing logic with native feel |
| 2 | [React Native](#react-native) | JavaScript / TypeScript | Native views driven by React | Web and React developers, fast iteration with Expo |
| 3 | [.NET MAUI](#net-maui) | C# | XAML (or C# markup) | .NET shops, enterprise and line-of-business apps |
| 4 | [Flutter](#flutter-and-dart) | Dart | Own rendering engine (Impeller) | Pixel-identical custom UI on every platform |

> Pick **one** and go deep. Skills like architecture, networking, testing and CI/CD transfer between all of them.

---

### Kotlin Multiplatform (KMP)

Goal: Share business logic across Android, iOS, desktop and web while keeping the freedom to use native UI.

**Prerequisites**: solid Kotlin, plus basic Android and iOS knowledge.

#### 1) 🧠 Understand the Philosophy

* What KMP is, and what can be shared (logic, data, networking) vs what stays platform-specific
* How Kotlin compiles: JVM (Android, desktop), Kotlin/Native (iOS, macOS, Linux), Kotlin/JS and Kotlin/Wasm (web)
* Shared UI is optional. You can share only logic and keep SwiftUI and Jetpack Compose.

#### 2) ⚙️ Setup

* Android Studio or IntelliJ IDEA with the **Kotlin Multiplatform plugin**
* A Mac with Xcode if you want to build iOS
* Start from the official project wizard at [kmp.jetbrains.com](https://kmp.jetbrains.com)
* Use `kdoctor` to check your environment

#### 3) 🗂️ Project Structure

* `shared` module: common Kotlin code (`commonMain`, `androidMain`, `iosMain`, tests)
* `androidApp` (or `composeApp`): Android application
* `iosApp`: Xcode project (SwiftUI or UIKit) consuming the shared framework
* Gradle source sets and targets: `androidTarget()`, `iosArm64()`, `iosSimulatorArm64()`, `jvm()`, `js()`, `wasmJs()`
* `expect` / `actual` declarations to bridge platform differences

#### 4) 📦 Shared Code and Business Logic

* Models and use cases
* Networking: **Ktor**
* Serialization: **kotlinx.serialization**
* Database: **Room (KMP)** or **SQLDelight**
* Settings: **DataStore (KMP)** or multiplatform-settings
* Dependency injection: **Koin** (or kotlin-inject)
* Date and time: **kotlinx-datetime**
* Image loading: Coil 3 or Kamel

#### 5) 🔄 Coroutines and Flow in KMP

* Coroutines and Flow work across all targets
* Exposing Flows to Swift: **SKIE**, KMP-NativeCoroutines or callbacks
* Threading model of Kotlin/Native (modern memory manager)

#### 6) 🔌 Platform Integration

* Calling Swift/Objective-C APIs from Kotlin and Kotlin from Swift
* Platform APIs behind interfaces or `expect`/`actual` (files, Bluetooth, biometrics)
* Dependency management: Gradle, SPM and CocoaPods integration

#### 7) 🧪 Testing and Debugging

* `kotlin.test`, Kotest, Turbine
* Running tests on JVM and iOS simulator targets
* Debugging shared code from Android Studio and Xcode

#### 8) 🚀 Advanced Topics

* Compose Multiplatform for shared UI (next section)
* Publishing KMP libraries (Maven Central)
* Build pipelines and CI/CD for KMP (macOS runners for iOS)
* XCFrameworks, binary size and build-time optimization
* Gradual adoption in existing native apps

---

### Compose Multiplatform (CMP)

Goal: Build UIs for Android, iOS, desktop and web with one Kotlin codebase, powered by the Jetpack Compose model.

**Prerequisites**: Kotlin, Jetpack Compose, KMP basics.

#### 1) 🧠 Understand CMP

* What CMP is and how it relates to KMP (**KMP shares logic. CMP shares UI on top of KMP.**)
* Supported targets: Android, iOS, desktop (JVM), web (Wasm). Check the official docs for each target's current stability level.
* Differences from Jetpack Compose (some Android-only APIs are unavailable in common code)

#### 2) ⚙️ Setup

* KMP plugin, Compose Multiplatform Gradle plugin and Compose compiler plugin
* Generate a project with the KMP wizard and verify Android, iOS and desktop builds

#### 3) 🗂️ Project Structure

* `composeApp`: shared UI and logic (`commonMain`) plus platform source sets
* `iosApp`: thin Xcode host app
* `shared` (optional): non-UI shared code
* Entry points per platform: `MainActivity`, `main()` for desktop, `MainViewController` for iOS, `ComposeViewport` for web

#### 4) 🎨 Shared UI

* Material 3 in common code, theming, adaptive layouts
* **Resources library** (strings, images, fonts) in common code
* Navigation (Navigation Compose for KMP, Voyager, Decompose or Navigation 3)
* ViewModel and lifecycle in common code
* Previews, animations, gestures, text input and IME behavior per platform

#### 5) 🔗 Data and Business Logic Integration

* Wiring Koin, Ktor, Room/SQLDelight and DataStore into shared UI
* State holders and UDF with `StateFlow`

#### 6) 🎯 Target-Specific Customization

* `expect`/`actual` composables, native views interop (`UIKitView`, `SwingPanel`, `AndroidView`)
* Platform look and feel, safe areas, back gestures, window insets
* Accessibility per platform

#### 7) 🚢 Deploy and Optimize

* Packaging: AAB, iOS archive, desktop installers (`jpackage`), web bundles
* Startup time, binary size, memory, rendering performance
* CI/CD for multiple targets

---

### React Native

Goal: Build native iOS and Android apps with JavaScript/TypeScript and React.

**Prerequisites**: JavaScript or TypeScript, plus basic React.

#### 1) ⚙️ Setup

* Node.js (LTS), a package manager (npm, pnpm or yarn)
* **Expo** (the recommended framework for new projects), Android Studio, Xcode
* Development builds vs Expo Go, running on emulators and real devices
* React Native DevTools, Metro bundler, Fast Refresh

#### 2) 🧠 JavaScript and TypeScript Foundations

* ES6+: modules, destructuring, spread, `async`/`await`, Promises
* **TypeScript**: types, interfaces, generics, strict mode
* npm packages, `package.json`, linting (ESLint) and formatting (Prettier)

#### 3) ⚛️ React Fundamentals

* Components, JSX, props, state
* Hooks: `useState`, `useEffect`, `useMemo`, `useCallback`, `useRef`, custom hooks
* Context, lifting state up, composition over inheritance

#### 4) 🧱 Core Components and Styling

* `View`, `Text`, `Image`, `ScrollView`, `FlatList` / FlashList, `Pressable`, `TextInput`
* `StyleSheet`, Flexbox layout, responsive design, safe areas
* Platform differences (`Platform.select`), dark mode, theming
* NativeWind or other styling libraries *(optional)*

#### 5) 🧭 Navigation

* **Expo Router** (file-based) or **React Navigation**
* Stacks, tabs, drawers, modals
* Deep linking and universal links, auth flows

#### 6) 📡 State and Data

* Local state vs server state
* Zustand or Redux Toolkit for client state
* **TanStack Query** for fetching, caching and sync
* `fetch` or axios, schema validation with Zod

#### 7) 📀 Storage and Persistence

* MMKV or AsyncStorage for key-value data
* `expo-sqlite` for relational data, WatermelonDB *(optional)*
* `expo-secure-store` / Keychain for tokens

#### 8) 📸 Native Features

* Camera, image picker, location, maps
* Push notifications (Expo Notifications, FCM, APNs)
* Biometrics, file system, sensors
* Permissions UX

#### 9) ✂️ Animations and Gestures

* **Reanimated** and **Gesture Handler**
* Layout animations, shared transitions
* Skia for custom graphics *(optional)*

#### 10) 🏗️ Architecture and the New Architecture

* Feature-based folder structure, separation of UI, state and data
* **New Architecture**: Fabric renderer, TurboModules, JSI
* Hermes JavaScript engine
* Dependency boundaries and a typed API layer

#### 11) 🔌 Native Modules and Config

* Expo Modules API, TurboModules
* Config plugins and `expo prebuild`
* Writing small native code in Kotlin/Swift when a library doesn't exist

#### 12) 🧪 Testing

* Jest and React Native Testing Library
* End-to-end tests with Maestro or Detox
* Mocking network and native modules

#### 13) 🫁 Performance and Quality

* Avoid unnecessary re-renders, memoization, list virtualization
* React Compiler *(where supported)*
* Profiling with React DevTools and platform profilers
* Bundle size, startup time, ESLint + TypeScript in CI

#### 14) 🛒 Build, Release and CI/CD

* **EAS Build**, **EAS Submit**, **EAS Update** (over-the-air updates)
* App signing, store submission, versioning
* GitHub Actions, Fastlane *(optional)*

#### 15) 🔭 Monitoring and Security

* Sentry, Crashlytics, analytics
* Secure storage, certificate pinning (know the trade-offs), no secrets in the JS bundle
* Dependency updates and vulnerability scanning

---

### .NET MAUI

Goal: Build native Android, iOS, macOS and Windows apps from one C# / .NET codebase.

**Prerequisites**: C# basics. Note that building for iOS and macOS requires a Mac (or a networked Mac build host), and Windows apps are built on Windows. Xamarin.Forms reached end of support in May 2024, so new projects should use MAUI.

#### 1) ⚙️ Setup

* .NET SDK and the MAUI workload (`dotnet workload install maui`)
* **Visual Studio** on Windows, or **VS Code** with the .NET MAUI and C# Dev Kit extensions
* Android SDK and emulator, Xcode for iOS
* Hot Reload, device and emulator debugging

#### 2) 🧠 C# and .NET Foundations

* C# syntax, OOP, records, generics, LINQ
* `async`/`await`, `Task`, nullable reference types
* Dependency injection with `Microsoft.Extensions.DependencyInjection`
* NuGet packages and project files

#### 3) 🗂️ Project Structure

* Single-project structure, `Platforms/` folder, `MauiProgram.cs`
* Resources: fonts, images, app icon and splash screen
* App lifecycle and platform-specific entry points

#### 4) 🎨 UI with XAML

* XAML basics, layouts (`Grid`, `VerticalStackLayout`, `HorizontalStackLayout`, `FlexLayout`)
* Controls: `Label`, `Button`, `Entry`, `CollectionView`, `Image`
* Styles, resource dictionaries, themes and dark mode
* C# Markup and the .NET MAUI Community Toolkit *(optional)*
* Responsive and adaptive layouts, `OnPlatform` / `OnIdiom`

#### 5) 🧭 Navigation

* **Shell** navigation, routes, query parameters
* Modal pages, tabs, flyout
* Deep linking

#### 6) 🔗 MVVM and Data Binding

* Binding, `INotifyPropertyChanged`, commands
* **CommunityToolkit.Mvvm** (source generators)
* Converters, behaviors, validation

#### 7) 🛜 Networking and Data

* `HttpClient`, `System.Text.Json`, Refit *(optional)*
* SQLite (`sqlite-net`) or EF Core
* `Preferences` and `SecureStorage`
* Offline-first design and sync

#### 8) 📱 Device Features

* **MAUI Essentials**: connectivity, geolocation, sensors, share, clipboard, file picker, media picker
* Permissions, local and push notifications (Firebase / APNs)
* Biometrics and maps via platform APIs or plugins

#### 9) 🔌 Platform-Specific Code

* Partial classes and conditional compilation
* **Handlers** and handler customization
* Native library bindings
* Blazor Hybrid for sharing web UI *(optional)*

#### 10) 🧪 Testing

* xUnit or NUnit for logic, mocking with Moq or NSubstitute
* UI testing with Appium

#### 11) 🫁 Performance and Quality

* Profiling with `dotnet-trace` and platform profilers
* Startup time, trimming, AOT compilation, app size
* Analyzers, code style, nullable warnings as errors

#### 12) 🛒 Build, Release and CI/CD

* Signing for Android and iOS, publishing to Google Play and the App Store
* GitHub Actions or Azure DevOps pipelines (macOS runners for iOS)
* Versioning and release automation

---

### Flutter and Dart

#### 1) ⚙️ Introduction and Setup

Goal: Understand the ecosystem and run your first app.

* What Flutter is, how it renders its own UI (widgets, Dart, **Impeller** rendering engine)
* Install Flutter SDK, Android Studio or VS Code, emulator/simulator
* `flutter doctor`, hot reload, DevTools

#### 2) 🎯 Dart Programming Language

Goal: Be comfortable writing Dart.

* Variables, types, control flow, functions
* Classes, inheritance, mixins, generics, extension methods
* **Dart 3 features**: records, patterns, sealed classes, class modifiers
* Null safety, `async`/`await`, Futures and Streams, isolates

#### 3) ❄️ Project Structure

Goal: Understand how projects are organized.

* `lib/`, `pubspec.yaml`, assets, platform folders
* Packages and dependencies (`flutter pub add`)
* Flutter CLI: `run`, `build`, `analyze`, `test`
* Flavors and environments

#### 4) 💊 Widgets and Layouts

Goal: Build UIs with the widget tree.

* Stateless vs Stateful widgets, `BuildContext`
* Core widgets: Container, Row, Column, Stack, ListView, GridView, Expanded
* Constraints ("constraints go down, sizes go up"), alignment, padding, slivers

#### 5) 🧭 Navigation and Routing

Goal: Multi-screen apps with clean navigation.

* **go_router** (recommended), nested navigation, deep links
* Navigator 1.0 (`push`/`pop`) and named routes for basics
* Passing data, route guards (auth redirects)

#### 6) 📡 State Management (Basics)

Goal: Understand how Flutter rebuilds UI.

* `setState`, lifting state up, widget lifecycle (`initState`, `dispose`)
* `InheritedWidget`, `ValueNotifier`, `ChangeNotifier`

#### 7) 🎉 Styling and Theming

Goal: Consistent, themed UIs.

* Material 3 and Cupertino widgets
* `ThemeData`, color schemes, dark mode, custom fonts
* Reusable components and design tokens

#### 8) 🛜 Networking and APIs

Goal: Fetch and display real data.

* `http` or `dio`
* JSON parsing with `json_serializable`, `freezed` or `dart_mappable`
* Error handling, loading states, `FutureBuilder` / `StreamBuilder`
* Retrofit-style clients (`retrofit`, `chopper`) *(optional)*

#### 9) 📀 Local Storage and Persistence

Goal: Store data offline.

* Key-value: `shared_preferences`, `flutter_secure_storage`
* Databases: `drift`, `sqflite`, Isar or ObjectBox *(check maintenance status before choosing)*
* Caching strategies and local data models

#### 10) 🛰️ State Management (Advanced)

Goal: Manage complex state and separate logic from UI.

* **Riverpod** or **Bloc/Cubit** (pick one and learn it well), Provider *(legacy)*
* Dependency injection (`get_it`, `injectable`, or Riverpod itself)
* Architecture patterns: MVVM, Clean Architecture, repository pattern

#### 11) ✂️ Animations and Transitions

Goal: Smooth, meaningful motion.

* Implicit and explicit animations, `Tween`, `AnimationController`
* Hero animations, `AnimatedBuilder`
* Lottie and Rive

#### 12) 📜 Forms and Validation

Goal: Handle user input cleanly.

* `Form`, `TextFormField`, controllers, validators
* `flutter_form_builder` *(optional)*
* Keyboard handling and focus management

#### 13) ⛅ Firebase and Cloud Integration

Goal: Backend services for real apps.

* FlutterFire setup (`flutterfire configure`)
* Auth (email, Google, Apple), Firestore CRUD and streams, Storage
* Crashlytics, Analytics, Remote Config
* Alternative: Supabase

#### 14) 🎰 Notifications and Background Tasks

Goal: Real-time updates and background work.

* `firebase_messaging`, `flutter_local_notifications`
* `workmanager` and platform background limits
* App lifecycle states

#### 15) 🧹 App Architecture and Clean Code

Goal: Maintainable, scalable code.

* Feature-first folder structure, domain/data/presentation layers
* Repositories, use cases, entities
* Error and exception handling patterns (`Result`-style types)

#### 16) 📴 Offline-First and Sync

Goal: Apps that work online and offline.

* Local DB + remote API
* Sync conflicts, queued offline actions and retries

#### 17) 👘 Advanced UI and Custom Rendering

Goal: Custom, high-performance UI.

* `CustomPainter`, fragment shaders, `RepaintBoundary`
* Custom render objects and slivers
* Performance: `const` widgets, rebuild minimization, DevTools performance view

#### 18) 🍄 Native Platform Integration

Goal: Extend Flutter with native features.

* Platform channels, **Pigeon** for type-safe channels
* Embedding native views, FFI (C/C++ and `ffigen`/`jnigen`)
* Add-to-app (embedding Flutter into native apps) *(optional)*

#### 19) 🧪 Testing and QA

Goal: Automated quality.

* Unit, widget and integration tests
* `mocktail` / `mockito`, golden tests
* CI testing (GitHub Actions, Codemagic)

#### 20) 🍜 CI/CD and Deployment

Goal: Automate builds and releases.

* Flavors (dev, staging, prod)
* Fastlane, Codemagic or Bitrise
* App signing, Play Store and App Store publishing

#### 21) 🪖 Performance, Security and Analytics

Goal: Fast, secure, observable apps.

* DevTools: CPU, memory, jank, rebuild tracking, Impeller diagnostics
* Secure storage, code obfuscation, certificate pinning
* Analytics (Firebase Analytics, Mixpanel, PostHog), Crashlytics/Sentry

#### 22) 📎 Modularization and Monorepos

Goal: Scale to larger teams.

* Splitting code into packages (Dart workspaces / pub workspaces)
* **melos** for monorepo management
* Dependency and version management

#### 23) 🕸️ Flutter on Web and Desktop

Goal: One codebase, multiple targets.

* Flutter Web: responsive layouts, WebAssembly support, limitations (SEO, initial load)
* Desktop: Windows, macOS, Linux
* Adaptive and platform-specific UX

#### 24) 🚂 Flutter Internals

Goal: Understand how Flutter draws your app.

* Widget, Element and RenderObject trees
* Rendering pipeline, layers, **Impeller** (Skia is the older engine)
* Frame scheduling and shader compilation

#### 25) 📦 Plugin and Package Development

Goal: Build and share packages.

* `flutter create --template=plugin`
* Federated plugins, platform channels / Pigeon
* Publishing to pub.dev with docs and examples

#### 26) 🎈 Accessibility and Internationalization

Goal: Usable by everyone, everywhere.

* Semantics, TalkBack, VoiceOver
* `flutter_localizations`, `intl`, ARB files
* RTL support

#### 27) 🫀 Design Systems and UI Libraries

Goal: Consistent UI at scale.

* Reusable components, theme extensions, design tokens
* Material 3, Cupertino, community UI kits

#### 28) 🫁 Maintenance and Versioning

Goal: Keep apps healthy long-term.

* Versioning, changelogs, migrations, Flutter upgrade strategy
* Feature flags, remote config, backward compatibility

#### 29) 🛹 Expert Level: Contribute and Innovate

Goal: Become a recognized expert.

* Contribute to the Flutter SDK or popular packages
* Build open-source tools
* Follow the Flutter and Dart roadmaps and engine changes

---

## 🔮 AI for Mobile

Goal: Add useful AI features responsibly, and use AI tools to learn faster without skipping the fundamentals.

* **On-device ML**: ML Kit, LiteRT (formerly TensorFlow Lite), Core ML, Vision
* **On-device LLMs**: Gemini Nano (Android), Foundation Models framework (Apple platforms)
* **Cloud AI**: calling model APIs through your own backend or Firebase AI Logic, never with API keys embedded in the app
* **Product basics**: streaming responses in the UI, loading and error states, rate limits, cost, privacy
* **AI coding assistants**: use them for boilerplate, explanations and reviews. Read and understand generated code, write tests, and verify against official docs.
* **Prompt and context hygiene**: never paste secrets, keys or private user data into tools

---

## 🌿 Version Control

Goal: Master Git and GitHub for professional mobile workflows: collaboration, versioning, code reviews and CI.

### 1. Introduction to Version Control

* What version control is, local vs remote repositories, centralized vs distributed
* Git vs GitHub vs GitLab vs Bitbucket
* Install and configure Git (name, email, SSH key or credential manager)

### 2. Git Basics

* `git init`, staging, committing, `.gitignore`
* History: `git log`, `git diff`, `git show`
* Undoing changes: `restore`, `reset`, `revert`
* File operations: `add`, `rm`, `mv`

### 3. Remote Repositories

* Create a GitHub repository, `git remote add origin`
* Push, pull, fetch, clone
* Resolve merge conflicts

### 4. Branching and Merging

* Create, switch and delete branches (`git switch`)
* Merge vs rebase, `git stash`
* Strategies: feature branches, trunk-based development, Git Flow

### 5. Collaboration and Team Workflow

* Forking, pull requests, code reviews
* Branch protection, required checks
* Issues, Discussions, Projects, labels, CODEOWNERS

### 6. Advanced Git

* Tags and releases
* Cherry-pick, `reflog`, interactive rebase
* Submodules, Git hooks, Git LFS
* Bisect to find regressions

### 7. CI/CD Integration

* GitHub Actions workflows for Android, iOS and Flutter
* Automating tests, builds and store/TestFlight deployment
* Secrets and environment variables, build caching

### 8. Security and Best Practices

* Never commit secrets (use secret scanning and CI secrets)
* Personal access tokens, SSH keys, signed commits
* License file and a good README
* Conventional Commits

### 9. GitHub Power Features

* GitHub Projects, Pages, Packages, Wiki
* GitHub CLI (`gh`)
* Dependabot and code scanning

### 10. Real-World Practice

* Use Git inside Android Studio, Xcode and VS Code
* Contribute to an open-source project
* Automate versioning and releases

---

## 🧩 Cloud and Backend

Goal: Understand the services your app talks to.

* **Backend-as-a-Service**: Firebase, Supabase, Appwrite
* **Cloud platforms**: AWS (Amplify, Cognito, S3, Lambda), Google Cloud, Azure. Learn one well.
* **Authentication**: OAuth 2.0 / OpenID Connect, JWT, passkeys, Sign in with Apple/Google
* **API styles**: REST, GraphQL, gRPC
* **Push notifications**: FCM and APNs flow end to end
* **Storage and CDN**: file uploads, signed URLs, image optimization
* **Serverless basics**: cloud functions for secrets, payments, webhooks
* **Build a tiny backend**: Ktor, Node.js (Express/Fastify), or Vapor
* **Operations basics**: environments, logging, monitoring, rate limits, backups

---

## 💼 Projects and Portfolio

Goal: Learn by building. Ship each project with a clean README, screenshots and a short demo video.

### 1️⃣ Foundation Level: Core App Building

🎯 Focus: UI, logic and state management

* 🧮 **Calculator App**: UI basics, input handling, functions
* 📝 **Notes App**: CRUD, local storage (Room, SwiftData, Drift/Hive)
* 🌤️ **Weather App**: networking, API calls, JSON parsing
* 🔔 **Reminder App**: background tasks and notifications

🧩 *Concepts*: UI layout, input handling, local storage, REST APIs, state and lifecycle

### 2️⃣ Intermediate Level: Data and Architecture

🎯 Focus: cleaner, scalable, testable apps

* 💬 **Chat App**: real-time database or WebSockets
* 💰 **Expense Tracker**: MVVM, local caching, charts
* 📸 **Media Gallery App**: permissions, Photo Picker, system intents, data management

🧩 *Concepts*: architecture patterns, networking, caching, reactive updates

### 3️⃣ Advanced Level: Real-World Engineering

🎯 Focus: apply software engineering principles

* ☁️ **Cloud Notes App**: Firebase, Supabase, AWS or GCP backend with sync
* 🧠 **AI-Powered App**: ML Kit, Core ML or an LLM API through your backend
* 🛒 **E-Commerce Demo App**: multi-module design, testing, clean architecture, payments sandbox

🧩 *Concepts*: clean code, modularization, testing, dependency injection, security, cloud services

### 4️⃣ Cross-Platform Thinking

🎯 Focus: shared logic and reusable patterns

* 🔄 **Kotlin Multiplatform App**: shared data layer + native UI
* 🪶 **React Native, .NET MAUI, Compose Multiplatform or Flutter App**: one UI codebase on Android and iOS (and desktop/web where supported)
* 🍏 **SwiftUI Project**: declarative UI and modern Swift concurrency

🧩 *Concepts*: code sharing, UI abstraction, platform integration

### 5️⃣ Professional Branding and Growth

🎯 Focus: show your identity as a mobile engineer

* 🌍 Build a portfolio site (GitHub Pages, Notion or your own domain)
* 📱 Share projects with clean READMEs, screenshots and short videos
* 🚀 Publish at least one real app to the Play Store or App Store
* 🧾 Write mini case studies: What problem did I solve? What trade-offs did I make? What did I learn?
* 🌟 Contribute to open source (Kotlin, Swift, React Native, .NET MAUI or Flutter repositories)
* 🤝 Share what you learn: blog posts, talks, community answers

🧩 *Concepts*: communication, documentation, open-source collaboration, developer branding

---

## 🤝 Contributing

Contributions are welcome! You can help by:

* Fixing outdated tools, links or typos
* Suggesting better learning resources (prefer official docs and free material)
* Opening an issue for topics that are missing or unclear

Please keep entries short, practical and tied to a clear goal. Open a pull request with a short description of what changed and why.

---

👨‍💻 Created and maintained by [Alireza](https://github.com/33Alireza), mobile developer and open-source educator.