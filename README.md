# Senior Android Interview Preparation

# Why use ViewModels?

ViewModel separates UI from business/state logic, survives configuration changes, and provides lifecycle-aware state management for scalable Android apps.

## Why ViewModel Exists

Before Android Architecture Components, Activities and Fragments handled:
- UI rendering
- API calls
- Database operations
- State management

This caused:
- Tight coupling
- Memory leaks
- State loss on rotation
- Difficult testing

ViewModel was introduced to solve these architectural problems.

---

## Internal Working

A ViewModel is scoped to a LifecycleOwner and stored inside a ViewModelStore.

Flow:
- Activity rotates
- Old Activity destroyed
- ViewModelStore retained
- New Activity receives same ViewModel instance

Internally:
- ViewModelProvider checks ViewModelStore
- Existing instance reused if available
- Cleared only when Activity finishes permanently

---

## Benefits

### 1. Survives Configuration Changes
- Rotation does not recreate data
- Prevents unnecessary API calls

### 2. Lifecycle-Aware
Using `viewModelScope` automatically cancels work when ViewModel clears.

### 3. Better Architecture
UI becomes reactive instead of imperative.

### 4. Testability
ViewModels are easier to unit test because they avoid direct Android UI dependencies.

---

## Production Example

Without ViewModel:
- Rotation triggers duplicate API calls
- UI flickers
- Scroll/filter state lost

With ViewModel:
- State retained
- UI instantly restored
- Better UX and performance

---

## Important Limitations

ViewModel:
- Does NOT survive process death
- Should NOT hold Activity/Fragment references
- Should NOT contain heavy business logic directly

---

## Common Interview Follow-Ups

- What happens during process death?
- Difference between ViewModel and SavedStateHandle?
- Can ViewModel leak memory?
- Why use StateFlow over LiveData?

---

## Follow-Up: Why should we not pass Context into ViewModel?

We avoid passing Context into ViewModel because it breaks lifecycle boundaries, risks memory leaks, and tightly couples business logic to the Android framework.

### Core Problem

ViewModel outlives Activities during configuration changes.

If ViewModel holds:
- Activity context
- Fragment context
- View references

then destroyed UI objects cannot be garbage collected.

This creates memory leaks.

---

### Internal Leak Flow

```text
ViewModel
   ↓
Activity Context
   ↓
View Hierarchy
   ↓
Large Memory Graph
```

Garbage collector sees strong references and cannot free memory.

---

### Safe vs Unsafe Context

#### Unsafe
- Activity context
- Fragment context
- View context

#### Safer
- Application context

For application-level needs:
- AndroidViewModel exists

---

### Why This Hurts Architecture

Passing Context:
- Couples ViewModel to Android framework
- Makes testing harder
- Mixes UI/system concerns with business logic

---

### Better Alternatives

#### Use Dependency Injection

Inject repositories/services instead of Context.

#### Use Abstractions

```kotlin
interface ResourceProvider {
    fun getString(id: Int): String
}
```

---

### When AndroidViewModel Is Acceptable

Only when:
- Application context is genuinely needed
- Work is app-wide/system-level

Examples:
- Room initialization
- File access
- WorkManager

---

### Common Interview Follow-Ups

- Difference between Activity and Application context?
- Can Application context leak?
- Why AndroidViewModel exists?
- How would you access resources safely?

---

## Follow-Up: When should we use AndroidViewModel vs ViewModel?

Default to ViewModel for clean architecture and testability, and use AndroidViewModel only when genuine application-level context is required.

### Core Difference

#### ViewModel
- Pure state holder
- No Android dependency

#### AndroidViewModel
- Extends ViewModel
- Provides Application context access

---

### Why ViewModel Should Be Default

Using ViewModel:
- Keeps architecture clean
- Improves testability
- Reduces Android framework coupling

Using AndroidViewModel unnecessarily:
- Creates tight coupling
- Encourages poor architecture
- Makes unit testing harder

---

### Valid Use Cases for AndroidViewModel

#### 1. Database Initialization

```kotlin
Room.databaseBuilder(application, AppDb::class.java, "db")
```

#### 2. Accessing System Services

```kotlin
application.getSystemService(Context.CONNECTIVITY_SERVICE)
```

#### 3. File System Access

```kotlin
application.cacheDir
```

#### 4. WorkManager or App-Level Services

Long-running app-wide operations.

---

### Wrong Usage Examples

#### Accessing Strings

```kotlin
application.getString(R.string.app_name)
```

Should use abstraction instead.

#### SharedPreferences

Should be injected through repositories/services.

#### UI Navigation

Navigation should remain inside UI layer.

---

### Better Alternative

Use dependency injection:

```kotlin
class MyViewModel(
    private val repository: UserRepository,
    private val resourceProvider: ResourceProvider
) : ViewModel()
```

---

### Modern Industry Trend

With Hilt/Koin:
- Application dependencies can be injected safely
- AndroidViewModel usage becomes less necessary

Modern best practice:
- Prefer ViewModel + dependency injection

---

### Common Interview Follow-Ups

- Can Hilt replace AndroidViewModel?
- Can Application context leak?
- How would you access resources safely?
- Why is AndroidViewModel less preferred today?

---

# Do you know about Single Activity Architecture? What are benefits and cons of using this?

Single Activity Architecture centralizes navigation and state management, making modern Android patterns easier to implement, but introduces complexity around fragments, back stack handling, and modularization.

## What is Single Activity Architecture?

Instead of multiple Activities:

```text
LoginActivity → HomeActivity → DetailActivity
```

Application uses:

```text
MainActivity
   ├── Fragment A
   ├── Fragment B
   └── Fragment C
```

Navigation is handled using Fragments and Navigation Component.

---

## Why It Became Popular

Older Android apps suffered from:
- Excessive Activity management
- Complex Intent navigation
- Shared state problems
- Boilerplate lifecycle handling

Single Activity Architecture simplified navigation and enabled modern MVVM patterns.

---

## Benefits

### 1. Centralized Navigation
- Navigation Component manages back stack
- Easier deep link handling
- Reduced Intent boilerplate

### 2. Shared State Management
Activity-scoped ViewModels simplify communication between fragments.

### 3. Better Modern UI Support
Works well with:
- Bottom navigation
- Nested navigation graphs
- Dynamic flows

### 4. Consistent Architecture

```text
UI → ViewModel → Repository
```

---

## Cons

### 1. Fragment Complexity
Fragments have complicated lifecycle behavior:
- onCreateView
- onViewCreated
- Nested fragment issues

### 2. Back Stack Complexity
Complex navigation flows often require custom handling.

### 3. God Activity Risk
Poorly designed apps may overload MainActivity.

### 4. Harder Modularization
Independent features become harder to isolate.

### 5. Deep Link Complexity
External entry points require internal routing logic.

---

## When NOT To Use It

Avoid Single Activity Architecture for:
- Extremely modular apps
- Independent feature flows
- Complex isolated experiences

Some banking and enterprise apps still use multiple activities.

---

## Future Trend

Jetpack Compose is reducing Fragment dependency while still following the Single Activity concept.

Modern direction:
- Single Activity + Compose Navigation

---

## Common Interview Follow-Ups

- How do you handle multiple back stacks?
- How do you avoid Fragment memory leaks?
- Fragment navigation vs Compose navigation?
- When would you still use multiple Activities?

---

## Follow-Up: How do you handle multiple back stacks in bottom navigation with Single Activity Architecture?

Use separate navigation graphs per tab with Navigation Component state saving (`saveState/restoreState`) to preserve independent back stacks for each bottom navigation tab.

### Problem Statement

Each bottom navigation tab should maintain its own independent navigation history.

Example:

```text
Home Tab:
Home → Detail → Comments

Search Tab:
Search → Result → Profile
```

Switching tabs should preserve each stack independently.

---

### Why This Is Challenging

Older Navigation Component versions used a single global back stack.

Problem:
- User navigates deep in Home tab
- Switches to Search
- Returns to Home
- Previous stack gets lost

---

### Recommended Modern Solution

Use:
- Navigation Component 2.4+
- Separate navigation graph per tab
- State saving/restoration

---

### Implementation Approach

#### Separate Graphs

```text
home_graph.xml
search_graph.xml
profile_graph.xml
```

#### Navigation Logic

```kotlin
navController.navigate(R.id.home_graph) {
    launchSingleTop = true
    restoreState = true
    popUpTo(navController.graph.startDestinationId) {
        saveState = true
    }
}
```

---

### Important Flags

#### saveState = true
Saves current tab state.

#### restoreState = true
Restores previous tab state.

#### launchSingleTop = true
Avoids duplicate destinations.

---

### Older Production Approach

Before Navigation 2.4:
- Multiple NavHostFragments were commonly used
- Each tab had independent NavController

Pros:
- True isolation

Cons:
- Higher memory usage
- More setup complexity

---

### Important Edge Cases

#### Tab Reselection
Expected behavior:
- Pop to root screen

#### Deep Links
Must navigate to correct tab and restore stack.

#### Back Button
Should first navigate within tab before exiting app.

#### Process Death
Requires proper state restoration.

---

### Internal Working

Navigation Component maintains:
- NavBackStackEntry
- Lifecycle state
- ViewModelStore per destination

This allows independent stack restoration.

---

### Common Interview Follow-Ups

- How do ViewModels behave across tabs?
- Multiple NavHosts vs single NavHost?
- How would you implement this in Compose?
- How do you debug back stack issues?

---
