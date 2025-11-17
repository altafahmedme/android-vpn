# CLAUDE.md - ProtonVPN Android

> **AI Assistant Guide**: This document provides comprehensive information about the ProtonVPN Android codebase structure, conventions, and workflows for AI assistants working with this repository.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Build System](#build-system)
4. [Architecture](#architecture)
5. [Code Conventions](#code-conventions)
6. [Development Workflows](#development-workflows)
7. [Testing](#testing)
8. [Common Tasks](#common-tasks)
9. [Key Patterns](#key-patterns)
10. [Important Notes](#important-notes)

---

## Project Overview

**Project:** ProtonVPN for Android
**License:** GPLv3
**Primary Language:** Kotlin (transitioning from Java)
**Build System:** Gradle 8.2+ with Kotlin DSL
**Min SDK:** 23 (Android 6.0)
**Target SDK:** 34 (Android 14)
**Architecture:** MVVM with Jetpack Compose + ViewBinding (dual UI)
**Dependency Injection:** Hilt/Dagger
**Database:** Room with auto-migrations

### Key Technologies

- **UI:** Jetpack Compose (new), ViewBinding (legacy), Android TV Leanback
- **Async:** Kotlin Coroutines & Flow
- **Network:** Retrofit, ProtonCore Network layer
- **Database:** Room with 34 versions, auto-migrations
- **DI:** Hilt/Dagger 2.49
- **VPN Backends:** OpenVPN (native C++), WireGuard
- **Testing:** JUnit 4, Mockk, Espresso, Compose Testing, Fusion
- **Code Quality:** Detekt, Checkstyle (legacy Java)
- **Serialization:** Kotlinx Serialization (JSON/CBOR)
- **Observability:** Sentry, ProtonCore Telemetry

---

## Repository Structure

### Top-Level Directories

```
android-vpn/
├── app/                          # Main application module
├── buildSrc/                     # Custom Gradle build logic
├── config/                       # Configuration files (Detekt, etc.)
├── detekt-custom-rules/          # Custom code quality rules
├── detekt-gitlab-output-plugin/  # CI integration for Detekt
├── gradle/                       # Gradle wrapper
├── metadata/                     # F-Droid store listings
├── observability/                # Observability modules
│   ├── domain/                   # Observability domain models
│   └── tools/                    # Observability tooling
├── openvpn/                      # OpenVPN native library (C++/SWIG)
├── release_tests/                # Release-specific tests
├── shared-test-code/             # Shared test utilities & mocks
├── .gitlab-ci.yml                # CI/CD pipeline configuration
├── build.gradle                  # Root build configuration
├── settings.gradle.kts           # Module includes & ProtonCore integration
├── gradle.properties             # Gradle properties
├── ProtonStyle.xml               # Java code style (import in Android Studio)
└── Makefile                      # Docker/deployment helpers
```

### App Module Structure

**Base Package:** `com.protonvpn.android`

```
app/src/main/java/com/protonvpn/android/
├── api/                          # API layer (Retrofit, ProtonVPN API)
├── appconfig/                    # App configuration & settings
├── auth/                         # Authentication (VpnUser, login/logout)
├── base/                         # Base classes & UI components
├── components/                   # Reusable Android components
├── db/                           # Room database
├── di/                           # Hilt dependency injection modules
├── logging/                      # Logging infrastructure
├── managed/                      # Enterprise/MDM features
├── models/                       # Data models
├── netshield/                    # NetShield ad-blocking feature
├── notifications/                # Push notifications
├── partnerships/                 # Partnership integrations
├── quicktile/                    # Quick settings tile
├── redesign/                     # NEW Compose-based UI (active development)
│   ├── app/                      # App-level components
│   ├── countries/                # Country/server list
│   ├── home_screen/              # Home screen
│   ├── main_screen/              # Main navigation
│   ├── recents/                  # Recent connections
│   ├── search/                   # Server search
│   ├── settings/                 # Settings screens
│   ├── uicatalog/                # UI component catalog (dev)
│   ├── upgrade/                  # Upgrade flows
│   └── vpn/                      # VPN status & controls
├── servers/                      # Server management
├── settings/                     # Settings data layer
├── telemetry/                    # Analytics & telemetry
├── tv/                           # Android TV UI (Leanback)
├── ui/                           # LEGACY ViewBinding-based UI
│   ├── home/                     # Home screens
│   ├── login/                    # Login flows
│   ├── settings/                 # Settings screens
│   └── vpn/                      # VPN UI components
├── utils/                        # Utility classes
└── vpn/                          # VPN core logic
    ├── openvpn/                  # OpenVPN backend
    └── wireguard/                # WireGuard backend
```

### Source Sets

```
app/src/
├── main/                         # Common code for all variants
├── test/                         # Unit tests (JVM)
├── androidTest/                  # Instrumented tests (Android device/emulator)
├── google/                       # Google Play Services flavor
├── vanilla/                      # Non-Google flavor
├── black/                        # Black/test environment flavor
├── dev/                          # Dev flavor (different app ID, debug features)
└── testGoogle/                   # Google-specific unit tests
```

---

## Build System

### Gradle Structure

- **Root:** `build.gradle` (Groovy) - Root project configuration
- **App:** `app/build.gradle` (Groovy) - Main app module
- **Settings:** `settings.gradle.kts` (Kotlin) - Module includes, ProtonCore integration
- **buildSrc:** Custom build logic for version management

### Build Variants (3 Dimensions)

ProtonVPN uses **3 build dimensions** creating multiple build variant combinations:

#### 1. Environment Dimension
- **`production`** (default) - Production API environment
- **`black`** - Test/staging environment with configurable endpoints

#### 2. Functionality Dimension
- **`google`** (default) - With Google Play Services
- **`vanilla`** - Without Google Play Services (F-Droid compatible)

#### 3. Distribution Dimension
- **`playStore`** (default) - Google Play Store (requires `google` flavor)
- **`amazon`** - Amazon App Store
- **`direct`** - Direct APK distribution
- **`openSource`** - F-Droid/open source builds
- **`dev`** - Development builds (allows logcat, different app ID)

#### Common Build Variants

```bash
# Debug builds
./gradlew assembleProductionVanillaOpenSourceDebug  # F-Droid debug
./gradlew assembleProductionGooglePlayStoreDebug    # Play Store debug
./gradlew assembleBlackGoogleDevDebug               # Dev build with test env

# Release builds
./gradlew assembleProductionVanillaOpenSourceRelease  # F-Droid release
./gradlew assembleProductionGooglePlayStoreRelease    # Play Store release
```

### Version Management

Versions are **automatically generated from Git tags** via `buildSrc/GitFullVersionNameSource.kt`:

- **Version Name Format:** `M.m.D.R`
  - `M.m` - Major.minor from latest Git tag
  - `D` - Commits since tag on development
  - `R` - Commits on release branch

- **Version Code Format:** `6MMmmDDRR` (decimal)
  - Hardcoded prefix `6` (legacy ABI split compatibility)
  - Max: 2,000,000,000 (Android limit)

### ProtonCore Integration

ProtonCore is integrated via the `includeCoreBuild` plugin in `settings.gradle.kts`:

```kotlin
includeCoreBuild {
    // Can specify branch or commit to override default
    // branch.set("feature/my-branch")
    // commit.set("abc123...")
}
```

**Current ProtonCore Version:** 26.0.1

### Important Gradle Properties

```properties
# gradle.properties
org.gradle.caching=true                    # Enable build cache
org.gradle.daemon=true                     # Use Gradle daemon
org.gradle.parallel=true                   # Parallel builds
org.gradle.jvmargs=-Xmx4608m               # 4.6GB heap for Gradle

# Optional: Enable redesign test features (UI catalog)
# redesignTestBuild=true

# Optional: Override ProtonCore with local sources
# auto.include.git.dirs=../
# local.git.proton-libs=../proton-libs
```

---

## Architecture

### MVVM Pattern

The app follows **MVVM (Model-View-ViewModel)** architecture:

```
┌─────────────┐
│    View     │ (Composables, Activities, Fragments)
└──────┬──────┘
       │ observes State/Events
       ▼
┌─────────────┐
│ ViewModel   │ (UI logic, state management)
└──────┬──────┘
       │ calls
       ▼
┌─────────────┐
│  Use Cases  │ (Business logic)
└──────┬──────┘
       │ uses
       ▼
┌─────────────┐
│  Managers   │ (Data management, shared state)
└──────┬──────┘
       │ accesses
       ▼
┌─────────────┐
│ Repository  │ (Data sources: API, DB, DataStore)
└─────────────┘
```

### Key Architectural Components

#### ViewModels (38+ files)
- Extend `androidx.lifecycle.ViewModel`
- Located in feature packages (e.g., `redesign/home_screen/ui/HomeViewModel.kt`)
- Examples:
  - `app/src/main/java/com/protonvpn/android/redesign/main_screen/ui/MainViewModel.kt`
  - `app/src/main/java/com/protonvpn/android/redesign/countries/ui/CountriesViewModel.kt`
  - `app/src/main/java/com/protonvpn/android/redesign/settings/ui/SettingsViewModel.kt`

#### Use Cases (17+ files)
- Single-purpose business logic classes
- Organized in `*/usecase/` directories
- Examples:
  - `auth/usecase/VpnLogin.kt`
  - `auth/usecase/Logout.kt`
  - `auth/usecase/CurrentUser.kt`
  - `managed/usecase/AutoLogin.kt`

#### Managers (20+ classes)
- **Heavy use of Manager pattern** for shared state
- Injected as singletons via Hilt
- Examples:
  - `VpnConnectionManager` - VPN connection lifecycle
  - `ServerManager2` - Server data management
  - `ProfileManager` - VPN profile management
  - `UserPlanManager` - Subscription management
  - `RecentsManager` - Recent connections
  - `GlobalSettingsManager` - Global app settings

#### Repositories (Limited)
- `PartnershipsRepository.kt`
- `CertificateRepository.kt`
- **Note:** Most data access is through Managers (legacy pattern)

### Dependency Injection (Hilt)

**DI Modules Location:** `app/src/main/java/com/protonvpn/android/di/`

Key modules:
- `AppModule.kt` - Application-level dependencies
- `AuthModule.kt` - Authentication dependencies
- `AppDatabaseModule.kt` - Database provision
- `CoreTelemetryModule.kt` - Telemetry integration
- `PlansModule.kt` - Subscription/plan modules
- `Annotations.kt` - Custom DI qualifiers (@MainScope, @VpnScope, etc.)

**Application Class:** `ProtonApplicationHilt` (Hilt-enabled)

### Database (Room)

**Database Class:** `app/src/main/java/com/protonvpn/android/db/AppDatabase.kt`

- **Current Version:** 34
- **Auto-migrations:** Yes (recent versions)
- **Manual Migrations:** 33 migrations defined
- Extends `BaseDatabase` from ProtonCore
- Composition pattern: Implements multiple database interfaces

**Key Entities (28+):**
- ProtonCore entities: `Account`, `User`, `Session`, `Address`, etc.
- VPN-specific: `VpnUser`, `RecentConnectionEntity`, `DefaultConnectionEntity`

**Type Converters:** Multiple for complex types (JSON, enums, etc.)

### UI Architecture (Dual System)

#### 1. **Redesign (Compose)** - Active Development

**Location:** `app/src/main/java/com/protonvpn/android/redesign/`

- Modern Jetpack Compose UI
- Material 3 theming
- Compose Navigation
- 121 files and growing

**Key Components:**
- `MainActivity.kt` - Main Compose entry point
- `HomeScreen.kt` - Home screen
- `CountriesList.kt` - Server/country list
- `SettingsScreen.kt` - Settings

**Custom Compose Components:**
- `ProtonAlert`, `ProtonTextField`, `ProtonSnackbar`
- `ProtonButton`, `ProtonSwitch`

#### 2. **Legacy UI (ViewBinding)** - Maintenance Mode

**Location:** `app/src/main/java/com/protonvpn/android/ui/`

- Traditional XML layouts with ViewBinding
- Activities and Fragments
- Being gradually migrated to Compose

#### 3. **TV UI (Leanback)** - Specialized

**Location:** `app/src/main/java/com/protonvpn/android/tv/`

- Android TV optimized UI (49 files)
- Uses Leanback library
- Separate presenters, activities, fragments

### VPN Backend Architecture

**Backend Provider:** `ProtonVpnBackendProvider` selects appropriate backend

**Two Backends:**
1. **OpenVPN** (`vpn/openvpn/`)
   - Native C++ implementation in `:openvpn` module
   - SWIG bindings for Java/Kotlin
   - CMake build system
   - Supports: x86, x86_64, armeabi-v7a, arm64-v8a

2. **WireGuard** (`vpn/wireguard/`)
   - Integrated as library: `me.proton.vpn:wireguard-android`
   - Modern, faster protocol

**VPN Services:**
- `OpenVPNWrapperService` - OpenVPN VPN service
- `WireguardWrapperService` - WireGuard VPN service

---

## Code Conventions

### Language Guidelines

#### Kotlin (Preferred)
- **All new code MUST be written in Kotlin**
- **Existing Java code:** Only modify if necessary, consider migrating to Kotlin
- Use Kotlin idioms: `data class`, `sealed class`, `object`, extension functions
- Leverage Kotlin features: null safety, coroutines, flows

#### Java (Legacy)
- Only maintained for existing code
- Do not write new Java code
- Code style: Import `ProtonStyle.xml` in Android Studio
  - `File > Settings > Editor > Code Style > Import Scheme > ProtonStyle.xml`

### Code Style

#### Kotlin Style (ktlint)
- Uses **ktlint with default rules**
- Automatically checked in CI via Detekt
- Run locally: `./gradlew detekt`

#### Detekt Configuration
- Custom config: `config/detekt/custom-config.yml`
- Custom rules: `:detekt-custom-rules` module
  - `MissingInjectScope` - Ensures proper Hilt scoping
- Downloads latest rules from ProtonCore

### Naming Conventions

#### Packages
- Pattern: `com.protonvpn.android.<feature>.<layer>`
- Layers: `ui/`, `data/`, `usecase/`
- Examples:
  - `com.protonvpn.android.redesign.home_screen.ui`
  - `com.protonvpn.android.auth.usecase`

#### Classes
- **ViewModels:** `<Feature>ViewModel` (e.g., `HomeViewModel`, `CountriesViewModel`)
- **Use Cases:** `<Action><Entity>` (e.g., `VpnLogin`, `GetConnectingDomain`)
- **Managers:** `<Domain>Manager` (e.g., `VpnConnectionManager`, `ServerManager2`)
- **Composables:** PascalCase (e.g., `HomeScreen`, `CountriesList`)

#### Files
- Kotlin files: `PascalCase.kt`
- One public class per file (prefer)
- File name matches primary class name

### Best Practices

#### Coroutines & Flow
- **Always use coroutines** for async operations (not callbacks/RxJava)
- Use `Flow` for reactive streams
- Inject `DispatcherProvider` for testability (not `Dispatchers.IO` directly)

#### Dependency Injection
- **Always use Hilt `@Inject` constructor injection**
- Use `@Singleton`, `@ActivityScoped`, `@ViewModelScoped` appropriately
- Custom scopes: `@VpnScope`, `@MainScope` (see `di/Annotations.kt`)

#### State Management
- **ViewModels:** Use `StateFlow` or `State<T>` for UI state
- **Managers:** Use `Flow` for observable data
- **DataStore:** For preferences (not SharedPreferences)
- **Room:** For persistent data

#### Error Handling
- Use `Result<T>` or `ApiResult<T>` for operation results
- Catch and log exceptions appropriately
- Use `ProtonLogger` for logging (not `Log` or `println`)

#### Security
- **NEVER commit secrets** (API keys, credentials, certificates)
- **Avoid common vulnerabilities:** Command injection, XSS, SQL injection
- **Review ProGuard rules** when adding reflection-dependent code

---

## Development Workflows

### Initial Setup

```bash
# 1. Clone repository
git clone <repository-url>
cd android-vpn

# 2. Install dependencies (required)
# - Android SDK (target SDK 34, build tools 34.0.0)
# - Android NDK (version 23.1.7779620)
# - CMake (for native builds)
# - SWIG (for OpenVPN bindings)

# 3. Build debug variant
./gradlew assembleProductionVanillaOpenSourceDebug

# 4. Or open in Android Studio
# File > Open > select android-vpn directory
```

### Common Development Commands

```bash
# Build specific variant
./gradlew assembleProductionGooglePlayStoreDebug
./gradlew assembleProductionVanillaOpenSourceRelease

# Install to device
./gradlew installProductionGooglePlayStoreDebug

# Run unit tests
./gradlew test
./gradlew testProductionGooglePlayStoreDebugUnitTest

# Run instrumented tests (requires device/emulator)
./gradlew connectedAndroidTest

# Code quality checks
./gradlew detekt                    # Kotlin static analysis
./gradlew checkstyle                # Java code style (legacy)

# Update license attributions (after adding dependencies)
./gradlew updateLicensesJson

# Generate coverage report
./gradlew jacocoTestReport coverageReport

# Clean build
./gradlew clean
```

### Code Quality Checks (CI)

The CI automatically runs these checks on all pull requests:

```bash
# Run all checks locally before pushing
./gradlew detekt
./gradlew checkstyle  # For Java code
./gradlew test
./gradlew connectedAndroidTest  # Requires device/emulator
```

### Release Builds

```bash
# Requires signing keys
./gradlew assembleProductionVanillaOpenSourceRelease \
  -PkeyStoreFilePath=<keystore> \
  -PkeyStoreKeyAlias=<alias> \
  -PkeyStorePassword=<pass> \
  -PkeyStoreKeyPassword=<key-pass>
```

### Working with ProtonCore

#### Use Published Version (Default)
- ProtonCore 26.0.1 is automatically fetched from Maven

#### Override with Specific Branch/Commit
Edit `settings.gradle.kts`:
```kotlin
includeCoreBuild {
    branch.set("feature/my-needed-fix")
    // or
    commit.set("abc123...")
}
```

#### Use Local ProtonCore Sources
Edit `gradle.properties`:
```properties
auto.include.git.dirs=../
local.git.proton-libs=../proton-libs
```

### Git Workflow

**Main Branches:**
- `development` - Main development branch
- `master` - Production/stable branch

**Feature Branches:**
- Pattern: `feature/<feature-name>`
- Create from `development`
- Merge back to `development` via merge request

**Release Process:**
- Managed via GitLab CI/CD (`.gitlab-ci-release.yml`)
- Automated versioning from Git tags
- Multi-stage pipeline: build → sign → test → publish

### CI/CD Pipeline

**Pipeline Stages:**
1. `prepare` - Detekt analysis, dependency checks
2. `build` - Build APKs/AABs for all variants
3. `sign` - Sign release builds
4. `test` - Unit tests, instrumented tests
5. `report` - Code coverage, test reports
6. `publish` - Deploy to Play Store/F-Droid/GitHub

**Test Environments:**
- Unit tests run on CI runners
- Instrumented tests run on Firebase Test Lab (see `firebase-device-config.yml`)

---

## Testing

### Test Structure

```
app/src/
├── test/                         # Unit tests (JVM) - 83 files
│   └── com/protonvpn/app/       # Mirrors main package structure
├── androidTest/                  # Instrumented tests (Android) - 81 files
│   └── com/protonvpn/
│       ├── actions/              # Test actions & helpers
│       ├── base/                 # Base test classes
│       ├── matchers/             # Custom Espresso matchers
│       ├── testRules/            # Custom test rules
│       ├── tests/                # Actual test suites
│       └── testsHelper/          # Test utilities
└── testGoogle/                   # Google-flavor specific tests
```

**Shared Test Utilities:** `:shared-test-code` module

### Unit Testing (JVM)

**Location:** `app/src/test/`
**Framework:** JUnit 4, Mockk, Robolectric
**Count:** 83 test files

**Example Test:**
```kotlin
// app/src/test/com/protonvpn/app/vpn/VpnConnectionManagerTests.kt
class VpnConnectionManagerTests {
    @Test
    fun `connection succeeds with valid server`() {
        // Test logic
    }
}
```

**Run Tests:**
```bash
./gradlew test                                      # All unit tests
./gradlew testProductionGooglePlayStoreDebugUnitTest  # Specific variant
```

### Instrumented Testing (Android)

**Location:** `app/src/androidTest/`
**Framework:** Espresso, AndroidX Test, Compose Testing, Fusion (Proton framework)
**Count:** 81 test files

**Test Organization:**
- `tests/vpn/` - VPN connection tests
- `tests/signin/` - Login/authentication tests
- `tests/settings/` - Settings tests
- `tests/upgrade/` - Upgrade flow tests

**Run Tests:**
```bash
./gradlew connectedAndroidTest                      # All instrumented tests
./gradlew connectedProductionGooglePlayStoreDebugAndroidTest  # Specific variant
```

**Test Configuration:**
- Uses **AndroidX Test Orchestrator** (isolated test execution)
- Runs on **Firebase Test Lab** in CI (see `firebase-device-config.yml`)

### Shared Test Code (`:shared-test-code` module)

Reusable test utilities across modules:

**Key Test Utilities:**
- `MockVpnBackend` - Mock VPN backend for testing
- `MockUserRepository` - Mock user data
- `FakeWorkManager` - WorkManager mock
- `MockRequestDispatcher` - OkHttp MockWebServer dispatcher
- `InMemoryDataStore` - DataStore for testing
- `MockedServers` - Server data fixtures
- `TestDispatcherProvider` - Coroutine dispatchers for tests

**Usage:**
```kotlin
// In test file
@Inject lateinit var mockVpnBackend: MockVpnBackend

@Before
fun setup() {
    mockVpnBackend.setConnectResult(Result.success())
}
```

### Code Coverage

**Tool:** Jacoco
**Variant:** `blackGooglePlayStoreDebug`

**Generate Report:**
```bash
./gradlew jacocoTestReport coverageReport
```

**Output:** `app/build/reports/jacoco/jacocoTestReport/`

**Coverage Goals:**
- Target: 70%+ instruction coverage (adjust as needed)
- CI enforces coverage thresholds

### Testing Best Practices

1. **Write tests for new features** - All new features should have tests
2. **Mirror package structure** - Test packages should mirror main packages
3. **Use shared test utilities** - Leverage `:shared-test-code` module
4. **Mock external dependencies** - Use Mockk for mocking
5. **Test ViewModel logic** - ViewModels should have comprehensive tests
6. **Use TestDispatcherProvider** - For predictable coroutine testing
7. **Compose Testing** - Use `createComposeRule()` for Compose UI tests

---

## Common Tasks

### Adding a New Feature

1. **Choose location:**
   - **New Compose UI:** `redesign/<feature>/`
   - **Legacy UI:** `ui/<feature>/`
   - **Shared logic:** `<feature>/`

2. **Create structure:**
   ```
   redesign/my_feature/
   ├── ui/
   │   ├── MyFeatureScreen.kt       # Composable
   │   └── MyFeatureViewModel.kt    # ViewModel
   ├── usecase/
   │   └── MyFeatureUseCase.kt      # Business logic
   └── data/
       └── MyFeatureRepository.kt   # Data access (if needed)
   ```

3. **Add DI module (if needed):**
   ```kotlin
   // di/MyFeatureModule.kt
   @Module
   @InstallIn(SingletonComponent::class)
   object MyFeatureModule {
       @Provides
       @Singleton
       fun provideMyFeatureRepository(): MyFeatureRepository = ...
   }
   ```

4. **Add navigation (Compose):**
   ```kotlin
   // redesign/main_screen/ui/nav/MainNavHost.kt
   composable("myFeature") {
       MyFeatureScreen(...)
   }
   ```

5. **Write tests:**
   - Unit tests: `app/src/test/com/protonvpn/app/redesign/my_feature/`
   - Instrumented tests: `app/src/androidTest/com/protonvpn/tests/my_feature/`

6. **Update license attributions (if added dependencies):**
   ```bash
   ./gradlew updateLicensesJson
   ```

### Adding a New Dependency

1. **Add to `app/build.gradle`:**
   ```groovy
   dependencies {
       implementation "com.example:library:1.0.0"
   }
   ```

2. **Sync project:**
   ```bash
   ./gradlew --refresh-dependencies
   ```

3. **Update license attributions:**
   ```bash
   ./gradlew updateLicensesJson
   ```

4. **Commit changes:**
   - Include updated `app/src/main/assets/open_source_licenses.js`

### Modifying Database Schema

1. **Update entity:**
   ```kotlin
   @Entity
   data class MyEntity(
       @PrimaryKey val id: String,
       val newField: String  // New field
   )
   ```

2. **Increment database version:**
   ```kotlin
   // db/AppDatabase.kt
   @Database(version = 35, ...)  // Increment from 34
   ```

3. **Add migration:**
   ```kotlin
   val MIGRATION_34_35 = object : Migration(34, 35) {
       override fun migrate(database: SupportSQLiteDatabase) {
           database.execSQL("ALTER TABLE MyEntity ADD COLUMN newField TEXT NOT NULL DEFAULT ''")
       }
   }
   ```

4. **Test migration:**
   - Write migration test in `app/src/androidTest/`
   - Run instrumented tests

### Adding a New Build Flavor

1. **Define flavor in `app/build.gradle`:**
   ```groovy
   flavorDimensions "environment", "functionality", "distribution"
   productFlavors {
       myFlavor {
           dimension "distribution"
           applicationIdSuffix ".myflavor"
       }
   }
   ```

2. **Create source set (optional):**
   ```
   app/src/myFlavor/
   ├── java/
   ├── res/
   └── AndroidManifest.xml
   ```

3. **Test build:**
   ```bash
   ./gradlew assembleProductionGoogleMyFlavorDebug
   ```

### Debugging Common Issues

#### Build Failures

**Issue:** "Could not resolve ProtonCore dependencies"
- **Solution:** Check `settings.gradle.kts`, ensure ProtonCore version is available

**Issue:** "NDK not found"
- **Solution:** Install NDK version 23.1.7779620 via SDK Manager

**Issue:** "Out of memory" during build
- **Solution:** Increase heap in `gradle.properties`: `org.gradle.jvmargs=-Xmx6g`

#### Test Failures

**Issue:** Instrumented tests fail to install
- **Solution:** Check device API level matches test requirements (API 23+)

**Issue:** Flaky tests
- **Solution:** Use `TestDispatcherProvider` for coroutines, increase timeouts

#### VPN Connection Issues (Development)

**Issue:** VPN won't connect in debug builds
- **Solution:** Check VPN permissions in manifest, ensure valid server data

**Issue:** OpenVPN backend crashes
- **Solution:** Check NDK ABI matches device architecture

---

## Key Patterns

### 1. ViewModel + Use Case Pattern

**Structure:**
```kotlin
// ViewModel
class MyFeatureViewModel @Inject constructor(
    private val myUseCase: MyUseCase
) : ViewModel() {
    private val _state = MutableStateFlow(MyState())
    val state: StateFlow<MyState> = _state.asStateFlow()

    fun performAction() {
        viewModelScope.launch {
            myUseCase().collect { result ->
                _state.update { it.copy(data = result) }
            }
        }
    }
}

// Use Case
class MyUseCase @Inject constructor(
    private val repository: MyRepository
) {
    operator fun invoke(): Flow<Result<Data>> = flow {
        emit(repository.getData())
    }
}
```

### 2. Manager Pattern (Legacy, but Widely Used)

**Structure:**
```kotlin
@Singleton
class MyManager @Inject constructor(
    private val dataStore: DataStore<Preferences>
) {
    private val _data = MutableStateFlow<Data?>(null)
    val data: StateFlow<Data?> = _data.asStateFlow()

    suspend fun updateData(newData: Data) {
        _data.value = newData
        dataStore.updateData { it.copy(data = newData) }
    }
}
```

**Usage in ViewModel:**
```kotlin
class MyViewModel @Inject constructor(
    private val myManager: MyManager
) : ViewModel() {
    val data = myManager.data.stateIn(
        viewModelScope,
        SharingStarted.WhileSubscribed(5000),
        null
    )
}
```

### 3. Compose Navigation Pattern

**NavHost:**
```kotlin
@Composable
fun MyNavHost(navController: NavHostController) {
    NavHost(navController, startDestination = "home") {
        composable("home") { HomeScreen(navController) }
        composable("details/{id}") { backStackEntry ->
            DetailsScreen(id = backStackEntry.arguments?.getString("id"))
        }
    }
}
```

**Navigation:**
```kotlin
// In ViewModel
class MyViewModel @Inject constructor(
    private val navigator: Navigator
) : ViewModel() {
    fun navigateToDetails(id: String) {
        navigator.navigate("details/$id")
    }
}
```

### 4. Hilt Injection Pattern

**Constructor Injection (Preferred):**
```kotlin
class MyRepository @Inject constructor(
    private val api: MyApi,
    private val dao: MyDao
) {
    // Implementation
}
```

**Module for Interfaces:**
```kotlin
@Module
@InstallIn(SingletonComponent::class)
abstract class MyModule {
    @Binds
    abstract fun bindRepository(impl: MyRepositoryImpl): MyRepository
}
```

### 5. Flow Collection in Compose

**Preferred Pattern:**
```kotlin
@Composable
fun MyScreen(viewModel: MyViewModel = hiltViewModel()) {
    val state by viewModel.state.collectAsStateWithLifecycle()

    // UI based on state
    when (state) {
        is Loading -> LoadingIndicator()
        is Success -> SuccessView(state.data)
        is Error -> ErrorView(state.error)
    }
}
```

### 6. Error Handling Pattern

**API Calls:**
```kotlin
sealed class ApiResult<out T> {
    data class Success<T>(val data: T) : ApiResult<T>()
    data class Error(val error: ApiError) : ApiResult<Nothing>()
}

suspend fun fetchData(): ApiResult<Data> = try {
    ApiResult.Success(api.getData())
} catch (e: Exception) {
    ApiResult.Error(e.toApiError())
}
```

---

## Important Notes

### What to Do

1. **Always write new code in Kotlin** (not Java)
2. **Use Jetpack Compose for new UI** (`redesign/` package)
3. **Write tests for new features** (unit + instrumented)
4. **Follow MVVM architecture** (ViewModel + Use Case/Manager + Repository)
5. **Use Hilt for dependency injection** (constructor injection)
6. **Use coroutines and Flow** for async operations
7. **Run code quality checks before committing** (`./gradlew detekt`)
8. **Update license attributions** after adding dependencies (`./gradlew updateLicensesJson`)
9. **Use `ProtonLogger`** for logging (not `Log` or `println`)
10. **Test on multiple build variants** (especially `vanilla` and `google` flavors)

### What to Avoid

1. **Don't write new Java code** - Use Kotlin for all new code
2. **Don't use legacy UI patterns for new features** - Use Compose (`redesign/`)
3. **Don't commit secrets** - API keys, credentials, certificates
4. **Don't use `Dispatchers.IO` directly** - Inject `DispatcherProvider`
5. **Don't use `SharedPreferences`** - Use DataStore for preferences
6. **Don't use callbacks/RxJava** - Use coroutines and Flow
7. **Don't skip code quality checks** - Run `detekt` before committing
8. **Don't modify ProtonCore code directly** - Submit PRs to ProtonCore repository
9. **Don't introduce security vulnerabilities** - Review OWASP Top 10
10. **Don't break existing tests** - Ensure all tests pass before committing

### Security Considerations

1. **Certificate Pinning** - Configured per flavor, do not disable in production
2. **ProGuard/R8** - Ensure new code is properly obfuscated in release builds
3. **VPN Permissions** - Handle VPN permissions carefully (critical for app function)
4. **API Keys** - Never commit API keys, use build config or environment variables
5. **User Data** - Encrypt sensitive user data, use Room encryption if needed
6. **Network Security** - Use TLS for all network calls, validate certificates
7. **Input Validation** - Validate all user input, especially for VPN configuration
8. **Logging** - Do not log sensitive data (passwords, tokens, PII)

### Performance Considerations

1. **Large Database** - Use paging (Paging 3) for large lists
2. **Image Loading** - Use Glide with appropriate caching
3. **VPN Connection** - Minimize overhead on VPN connection path (critical)
4. **Memory Leaks** - Use LeakCanary in debug builds
5. **Startup Time** - Avoid heavy operations in `Application.onCreate()`
6. **Compose Performance** - Use `remember`, `derivedStateOf`, `LaunchedEffect` appropriately
7. **Background Work** - Use WorkManager for deferrable background tasks

### Accessibility

1. **Content Descriptions** - Provide content descriptions for all UI elements
2. **Touch Targets** - Ensure minimum 48dp touch target size
3. **Color Contrast** - Follow WCAG guidelines for color contrast
4. **Screen Readers** - Test with TalkBack enabled
5. **Compose Semantics** - Use `semantics` modifier for custom components

### Localization

**Supported Locales:** 38 languages (see `app/build.gradle`)

1. **String Resources** - Use `strings.xml` for all user-facing text
2. **Pluralization** - Use quantity strings for plurals
3. **RTL Support** - Test RTL layouts for Arabic, Persian, etc.
4. **Date/Time Formatting** - Use locale-aware formatting
5. **Number Formatting** - Use locale-aware number formatting

### Multi-Module Considerations

When working with the multi-module structure:

1. **`:app`** - Main application, depends on all modules
2. **`:openvpn`** - Android library, no app dependencies
3. **`:observability:domain`** - JVM library, no Android dependencies
4. **`:observability:tools`** - Android library
5. **`:shared-test-code`** - Test utilities, use in test dependencies only

**Dependency Direction:** Feature modules → Core modules (avoid circular dependencies)

### UI Catalog (Developer Tool)

**Access:** `uicatalog://` deep link (dev/debug builds only)

- Preview all Compose components
- Useful for UI development and testing
- Enable with `redesignTestBuild=true` in `gradle.properties`

### Enterprise/MDM Features

If working on enterprise features:

1. **App Restrictions** - See `app/src/main/res/xml/app_restrictions.xml`
2. **Auto-Login** - `managed/usecase/AutoLogin.kt`
3. **Managed Configurations** - Test with TestDPC or similar MDM tool

---

## Quick Reference

### File Locations

| Purpose | Location |
|---------|----------|
| Compose UI (new) | `app/src/main/java/com/protonvpn/android/redesign/` |
| Legacy UI | `app/src/main/java/com/protonvpn/android/ui/` |
| VPN Logic | `app/src/main/java/com/protonvpn/android/vpn/` |
| Database | `app/src/main/java/com/protonvpn/android/db/AppDatabase.kt` |
| DI Modules | `app/src/main/java/com/protonvpn/android/di/` |
| Managers | `app/src/main/java/com/protonvpn/android/*Manager.kt` (scattered) |
| Unit Tests | `app/src/test/com/protonvpn/app/` |
| Instrumented Tests | `app/src/androidTest/com/protonvpn/` |
| Shared Test Utils | `shared-test-code/src/main/` |
| Build Config | `app/build.gradle` |
| ProGuard Rules | `app/proguard-rules.pro` |

### Common Commands

```bash
# Build
./gradlew assembleProductionVanillaOpenSourceDebug  # F-Droid debug
./gradlew assembleProductionGooglePlayStoreDebug    # Play Store debug

# Test
./gradlew test                                      # Unit tests
./gradlew connectedAndroidTest                      # Instrumented tests

# Quality
./gradlew detekt                                    # Kotlin linting
./gradlew updateLicensesJson                        # Update licenses

# Clean
./gradlew clean                                     # Clean build
```

### Key Dependencies

| Library | Purpose | Version |
|---------|---------|---------|
| ProtonCore | Proton shared infrastructure | 26.0.1 |
| Hilt | Dependency injection | 2.49 |
| Compose | UI toolkit | 1.6.x |
| Kotlin | Language | 1.9.22 |
| Coroutines | Async programming | 1.7.x |
| Room | Database | 2.6.x |
| Retrofit | HTTP client | 2.9.x |
| Mockk | Testing | 1.13.x |

---

## Additional Resources

### Documentation
- **README.md** - Project overview, build instructions
- **ProtonStyle.xml** - Java code style configuration
- **config/detekt/** - Kotlin code quality rules
- **metadata/** - F-Droid store listings

### External References
- [ProtonCore Documentation](https://github.com/ProtonMail/protoncore_android)
- [Jetpack Compose](https://developer.android.com/jetpack/compose)
- [Hilt Documentation](https://dagger.dev/hilt/)
- [Kotlin Coroutines](https://kotlinlang.org/docs/coroutines-overview.html)
- [Room Persistence Library](https://developer.android.com/training/data-storage/room)

### CI/CD
- `.gitlab-ci.yml` - Main CI pipeline
- `.gitlab-ci-firebase.yml` - Firebase Test Lab configuration
- `.gitlab-ci-release.yml` - Release pipeline

### Tools
- **Android Studio** - Recommended IDE
- **ktlint** - Kotlin linting (integrated via Detekt)
- **Detekt** - Static analysis for Kotlin
- **Jacoco** - Code coverage
- **LeakCanary** - Memory leak detection (debug)

---

## Changelog

**Last Updated:** 2025-11-17
**ProtonCore Version:** 26.0.1
**Database Version:** 34
**Gradle Version:** 8.2.2
**Kotlin Version:** 1.9.22

### Recent Changes
- ProtonCore upgraded to 26.0.1
- Database version 34 with auto-migrations
- Active migration to Jetpack Compose (redesign/)
- Fido2 security key support added
- Updated to Android 14 (SDK 34)

---

**For AI Assistants:** This document is your comprehensive guide to the ProtonVPN Android codebase. When working on tasks:

1. **Always consult this document first** for conventions and patterns
2. **Follow the established architecture** (MVVM, Hilt, Compose)
3. **Write tests** for all new features
4. **Run quality checks** before completing tasks
5. **Ask for clarification** if conventions are unclear

Remember: Code quality, security, and test coverage are critical for this production VPN application. When in doubt, prioritize correctness over speed.
