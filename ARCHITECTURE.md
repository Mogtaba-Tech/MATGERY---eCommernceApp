# Architecture

## Architectural Approach

MATGERY is structured around **Clean Architecture** with feature-oriented organization. The goal is to keep UI concerns, business rules, and data access responsibilities separate.

The principal layers are:

```text
Feature
├── presentation
│   ├── pages / screens
│   ├── widgets
│   └── cubit
├── domain
│   ├── entities
│   ├── repositories
│   └── usecases
└── data
    ├── models
    ├── datasources
    └── repository implementations
```

The exact folder and class names may differ between features.

## Layer Responsibilities

### Presentation
- Displays application screens and reusable widgets.
- Uses Cubit / BLoC to manage UI state.
- Sends user actions to the domain layer.
- Renders loading, success, empty, and error states.

### Domain
- Contains business entities and application rules.
- Defines repository contracts.
- Contains use cases where a feature requires explicit business operations.
- Does not depend on Flutter UI or Firebase implementation details.

### Data
- Implements domain repository contracts.
- Converts remote or local data into domain entities.
- Coordinates remote and local data sources.
- Contains data models and serialization logic.

## State Management

Cubit / BLoC is used to manage feature state and coordinate presentation updates. UI states should represent meaningful outcomes such as initial, loading, loaded, empty, and failure.

## Dependency Injection

GetIt is used as the service locator for registering and resolving application dependencies.

## Backend and Persistence

- Firebase Authentication: user authentication.
- Cloud Firestore: remote application data.
- Cloudinary: product and banner image hosting.
- Hive: selected local persistence, including cart and favorites data.
- SharedPreferences: lightweight local preferences where applicable.

## Data Flow

A typical read operation follows this direction:

```text
Screen
  ↓
Cubit
  ↓
Use Case (when implemented)
  ↓
Repository Contract
  ↓
Repository Implementation
  ↓
Remote / Local Data Source
  ↓
Firebase / Local Storage
```

The returned data is mapped into the appropriate model or entity and emitted to the UI through Cubit / BLoC state.

## Engineering Notes

- Keep Firebase and storage SDK calls inside data-layer implementations.
- Keep widgets focused on rendering and user interaction.
- Avoid placing business rules directly inside widgets.
- Handle loading, empty, and failure states explicitly.
- Do not commit API secrets, Firebase private credentials, signing keys, or production configuration files.
