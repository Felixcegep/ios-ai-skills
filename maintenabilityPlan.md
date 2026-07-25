For your SwiftUI codebase, I would use **three levels of maintenance checks**:

1. **Every feature or pull request**
2. **Every ~5,000 lines or monthly**
3. **Before every TestFlight/App Store release**

The 5,000-line checkpoint is useful, but it should be a deeper audit—not the first time you run tests.

## 1. Before adding a feature

Write down:

* What the feature must do
* Which models, views and services it will affect
* What can fail
* Which tests should prove it works
* Whether it changes stored SwiftData data

For example, before adding workout templates:

```text
Feature: Workout templates

Affected areas:
- WorkoutTemplate model
- Template library
- ActiveWorkout creation
- Import/export

Tests:
- Template creates the correct workout
- Exercise order is preserved
- Deleted exercises do not crash old templates
- Empty templates cannot start
```

This prevents features from spreading randomly across the project.

## 2. Every feature or pull request

Use this as your normal definition of done.

### Build quality

* Project builds from a clean state
* No new compiler warnings
* No force unwraps unless clearly justified
* No unexplained `try!`, `fatalError`, or ignored errors
* Debug prints are removed or use a proper logger
* Temporary code and commented-out code are removed

### Tests

Run:

* Tests for the changed feature
* Related model and service tests
* Important integration tests
* Relevant UI tests

You do not necessarily need to run every slow UI test after every tiny visual change. Your CI can run the complete suite automatically.

For GymTracker, always protect these critical flows:

* Start a workout
* Add and remove an exercise
* Complete a set
* Start and finish a rest timer
* Save a workout
* Open workout history
* Delete a workout
* Resume an active workout
* Export and import data
* Create a workout from a program

### Architecture review

Ask:

* Does the view contain business logic?
* Is the ViewModel becoming responsible for too many things?
* Is the same logic duplicated elsewhere?
* Is this code reusable because it truly represents one concept, or was it abstracted too early?
* Does the dependency direction make sense?
* Can this feature be tested without displaying SwiftUI?

A good dependency direction would be:

```text
SwiftUI View
    ↓
ViewModel / Feature Controller
    ↓
Domain Service
    ↓
Repository / SwiftData / HealthKit / External API
```

Avoid this:

```text
View
    ↓
SwiftData queries + calculations + timers + networking + navigation
```

### SwiftUI review

Check for:

* Large `body` implementations
* Repeated modifiers
* Unstable `ForEach` identifiers
* Views observing more state than necessary
* Expensive calculations inside `body`
* Navigation controlled by several unrelated booleans
* Tasks that continue after the view disappears
* State duplicated between a view and ViewModel

Extract a subview when it has a clear responsibility, not just because the parent file is long.

```swift
struct ActiveWorkoutView: View {
    var body: some View {
        VStack {
            WorkoutHeader()
            ExerciseList()
            WorkoutControls()
        }
    }
}
```

### SwiftData review

For every model change, verify:

* Existing users can still open their database
* Deleted relationships are handled safely
* Optional values are handled
* Cascade deletion behavior is intentional
* Old workouts do not depend on mutable exercise templates
* Import/export supports the new property
* Preview and seed data are updated

For workout history, store snapshots of important values. A historical workout should not unexpectedly change because the user later renames or deletes an exercise template.

## 3. Suggested code-size warning thresholds

These should trigger a review, not automatically fail the build.

| Item                  |    Review around |
| --------------------- | ---------------: |
| SwiftUI view file     |    300–400 lines |
| ViewModel             |    400–600 lines |
| Service or repository |    500–700 lines |
| Function              |      40–60 lines |
| Initializer           | 10–15 parameters |
| Nested conditions     |       3–4 levels |
| Single test file      |  800–1,000 lines |

A 700-line file can occasionally be coherent. A 150-line file can still be poorly designed. Responsibility matters more than the exact number.

Your existing files around 2,000 lines should be reviewed for separate responsibilities such as:

```text
ProgramDefinitionBuilderView
├── ProgramDefinitionBuilderView
├── ProgramMetadataSection
├── StageEditor
├── ExerciseSelectionSection
├── ProgressionConfigurationSection
├── ProgramValidationService
└── ProgramBuilderViewModel
```

Do not split them into random 200-line files. Split them according to concepts.

## 4. Every 5,000 lines or once per month

This is your deeper **codebase health audit**.

### Complete automated validation

Run:

* Clean build
* Entire unit test suite
* Entire integration test suite
* Critical UI test suite
* Tests on at least one supported iPhone simulator
* Tests using a fresh database
* Tests using an older migrated database

### Code cleanup

Search for:

```text
TODO
FIXME
HACK
fatalError
try!
as!
print(
DispatchQueue.main.async
Task.detached
```

Not every occurrence is wrong, but each should be intentional.

Also check:

* Dead code
* Unused assets
* Unused models
* Duplicate extensions
* Duplicate formatting logic
* Duplicate unit conversion logic
* Old feature flags
* Obsolete compatibility code
* Tests that never assert meaningful behavior

### Architecture health

Create a report showing:

* Ten largest Swift files
* Ten longest functions
* ViewModels with the most dependencies
* Models used by the most features
* Services importing SwiftUI unnecessarily
* Views directly accessing persistence
* Circular or unclear feature dependencies

For your application, pay particular attention to:

* Program engine complexity
* Active workout state
* Rest timer state
* Live Activity synchronization
* SwiftData object lifetime
* Exercise snapshot behavior
* Unit conversion
* Import/export compatibility

### Test health

Do not focus only on coverage percentage. Ask:

* Are the most dangerous behaviors tested?
* Would a broken workout save be detected?
* Would an incorrect progression calculation be detected?
* Would deleting a SwiftData object cause a test failure?
* Would an old backup failing to import be detected?
* Are UI tests failing because of actual bugs or unstable timing?

Track coverage as a trend. A fall from 65% to 45% is more useful information than demanding an arbitrary 90%.

### Performance health

Measure:

* App launch time
* Active workout screen load time
* History scrolling
* Large program loading
* SwiftData fetch duration
* Memory during a long workout
* Energy use from timers and Live Activities
* Build and test duration

Save baseline measurements so you can detect regressions.

## 5. Before every TestFlight release

Perform a release-specific check.

### Installation scenarios

Test:

* Fresh installation
* Upgrade from the previous version
* Upgrade with an existing workout in progress
* Upgrade with a large workout history
* App restored from backup
* App launched without network access

### User flows

Manually smoke-test:

```text
Launch
→ Start free workout
→ Add exercises
→ Complete sets
→ Use rest timer
→ Background the app
→ Open Live Activity
→ Return to the app
→ Finish workout
→ Save
→ Open history
→ Delete workout
```

Also test:

* Force quitting during a workout
* Locking and unlocking the phone
* Changing units
* Empty states
* Permission denial
* Importing invalid data
* Very long exercise names
* Large text accessibility settings
* VoiceOver for important controls

## 6. Automate the checks

Your CI pipeline should ideally run:

```text
1. Formatting check
2. SwiftLint
3. Build
4. Unit tests
5. Integration tests
6. Critical UI tests
7. Test result and coverage report
```

Protect your main branch so code cannot merge when:

* The project does not compile
* Tests fail
* New compiler warnings appear
* Formatting fails
* Required checks did not run

## 7. Recommended development cycle

Use this repeated cycle:

```text
Define feature
    ↓
Identify risks and tests
    ↓
Implement in small commits
    ↓
Add or update tests
    ↓
Run formatter and lint
    ↓
Run targeted tests
    ↓
Review architecture and duplication
    ↓
Run CI
    ↓
Merge
```

Then:

```text
Every 3–5 features or ~5,000 lines
    ↓
Full test suite
    ↓
Large-file review
    ↓
Dead-code cleanup
    ↓
Architecture review
    ↓
Performance comparison
    ↓
Documentation update
```

## 8. A practical maintenance scorecard

After each 5,000-line checkpoint, score each area from 1 to 5:

| Area          | Question                                       |
| ------------- | ---------------------------------------------- |
| Build         | Are there warnings or unstable configurations? |
| Tests         | Are critical behaviors protected?              |
| Architecture  | Are responsibilities clearly separated?        |
| Data          | Are migrations and relationships safe?         |
| SwiftUI       | Are state and rendering efficient?             |
| Performance   | Have important metrics regressed?              |
| Cleanup       | Is temporary or duplicate code accumulating?   |
| Documentation | Can another developer understand the system?   |

Anything scoring **2 or lower** becomes maintenance work before adding another major feature.

The most important principle is:

> Do not create a giant cleanup phase after development. Make cleanliness part of finishing every feature, then use the 5,000-line checkpoint to detect larger structural problems.

