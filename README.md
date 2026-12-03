# Student Task & Study Planner

A Flutter mobile app for students to manage deadlines, study goals and progress, with a separate admin role for managing users and viewing workload analytics. Built for LDSCI6206 Fundamentals of Software Engineering (AE2).

## Dev notes

These are notes for us while we build the app, so we both follow the same structure.

### Project structure

The code is organised by **feature**. Each feature has its own folder, and inside it the code is split into **layers**. Anything used by more than one feature goes in `core/`.

```
lib/
├── main.dart              # app entry point: starts Firebase and wires everything together
├── core/                  # shared across features
│   ├── models/            # app_user.dart
│   ├── services/          # notification_service.dart
│   ├── routing/           # router.dart (routes + role-based redirects)
│   └── widgets/           # shared UI bits (buttons, theme, error banner)
├── auth/                  # Story 5: register, login, logout, password reset
├── tasks/                 # Stories 1 & 3: tasks, notes, links, reminders, offline
├── admin_users/           # Stories 4 & 6: user list, deactivate, change role
└── analytics/             # Story 2: module completion stats

test/                      # mirrors lib/ (e.g. test/tasks/task_repository_test.dart)
```

A feature folder only has the subfolders it actually needs. For example, `auth/` has no `models/` folder because it uses `AppUser` from `core/`.

### What each layer does

From the bottom up:

- **`models/`**: plain Dart classes that describe our data (`Task`, `AppUser`, `ModuleStats`). They're basically DTOs. Each one has `fromMap()` to build an object from a Firestore document and `toMap()` to turn it back into a map for saving. Models contain no logic.
- **`services/`**: thin wrappers around external things like device features and plugins. At the moment, the only one is `NotificationService`, which wraps the local notifications plugin. We wrap it so we can mock it in unit tests and handle notification permission being denied in one place. Firebase doesn't need a service wrapper because the SDK is already clean and has fakes for testing.
- **`repositories/`**: the only place that talks to Firebase. This is also where most of the business logic lives. For example, `TaskRepository.deleteTask()` deletes the task from Firestore *and* cancels its reminder through `NotificationService`. (Note that this is different from a backend "service layer": here, business logic goes in repositories, not services.)
- **`view_models/`**: hold the state for a screen (the task list, whether it's loading, any error message) and expose methods the UI can call. When the state changes, the screen rebuilds automatically. They're similar to controllers, except they stay alive while the screen is open.
- **`screens/`**: the UI. Screens read state from their ViewModel and pass user actions back to it, e.g. a tap on delete calls `viewModel.deleteTask(id)`. **Screens should never call Firebase directly or contain business rules.**

Each layer only talks to the one directly below it:

```
screens → view_models → repositories → services / Firebase SDK
```

#### Example: deleting a task

1. `TaskListScreen`: the user taps delete, so it calls `taskViewModel.deleteTask(id)`.
2. `TaskViewModel`: sets a loading state, calls the repository and turns any error into a message for the UI.
3. `TaskRepository`: deletes the Firestore document and calls `notificationService.cancel(...)`.
4. Firestore's live stream (`snapshots()`) sends the updated list back up, and the screen rebuilds on its own.

### The `core/` folder

`core/` is for anything shared by two or more features. If you find yourself importing something from another feature's folder (e.g. `analytics/` importing from `tasks/`), move it into `core/` instead. Features shouldn't depend on each other's internals.

The one deliberate link between features is that `TaskRepository` increments the counters in the `moduleStats` collection when a task is created or completed. It writes to Firestore directly, so it doesn't import anything from `analytics/`.

### How Firebase is used

We don't have our own backend server. Firebase does that job:

- **Firebase Authentication** handles registration, login, logout and password-reset emails.
- **Cloud Firestore** is our database. It stores data as collections of documents (roughly tables of rows):
  - `users/{uid}`: name, email, role (`student` / `admin`), active
  - `users/{uid}/tasks/{taskId}`: a student's tasks, including notes and links
  - `moduleStats/{module_week}`: anonymous completion counts for the admin analytics
- **Firestore Security Rules** (`firestore.rules`) act as our backend permission checks. For example, students can only access their own tasks, only admins can list users or change roles, and deactivated users are blocked. Anything that must actually be enforced goes in the rules, not just the UI.
- **Offline support** comes from Firestore's built-in cache. Writes made offline are saved locally straight away and synced when the connection comes back.

We're on the free Spark plan with no Cloud Functions, so there's no server code to deploy.

### How it's wired up in `main.dart`

`main.dart` is where everything gets connected:

1. Call `Firebase.initializeApp()` using `firebase_options.dart` (generated by `flutterfire configure`).
2. Create the shared instances: `FirebaseAuth.instance`, `FirebaseFirestore.instance` and `NotificationService`.
3. **Pass those into the repositories through their constructors** (dependency injection). Repositories must never create their own Firebase instances. This is what lets us pass in fakes (`fake_cloud_firestore`, `firebase_auth_mocks`, a mock `NotificationService`) in unit tests.
4. Provide the repositories and ViewModels to the widget tree using our state management package (TODO: confirm Riverpod or Provider).
5. Start the app with the router from `core/routing/`. It sends logged-out users to login, students to the task list and admins to the admin screens.

### Workflow

**Building a feature:** we're building one feature at a time, all the way through the layers, so there's something working at each stage. Within a feature, the order is:

```
model → service (if needed) → repository → view model → screen
```

Then write the tests for the repository and ViewModel in `test/<feature>/`.

**Feature order:** core models + Firebase setup (together) → `auth` → `tasks` and `admin_users` in parallel → `analytics` → security rules, tests and polish.

**Git:**
- Work on a branch per feature (e.g. `feature/tasks`) and merge into `main` once it runs.
- Make small commits with clear messages that say what changed (not "fix stuff").
- Never commit a Firebase service account key (any JSON file containing `"private_key"`). `firebase_options.dart` and `google-services.json` are fine to commit.
