# Standards

Conventions every project built from this template follows.

## Models

Every model carries these fields:

| Field | Type | Meaning |
|-------|------|---------|
| `id` | `String` | Unique identifier |
| `createdAt` | `DateTime` | When the record was created |
| `updatedAt` | `DateTime?` | When it was last modified; null if never |

- Models are Freezed classes with JSON serialization.
- Feature models go in `lib/features/{feature}/data/models/`, cross-feature ones in `lib/shared/models/`.
- Models used in tests get a factory in `test/factories/`.

See `lib/features/home/data/models/item.dart` for an example.

## Naming
- **Files:** `snake_case.dart`
- **Classes:** `PascalCase`
- **Variables/Functions:** `camelCase`
- **Constants:** `kConstantName` (k prefix)
- **Private:** `_leadingUnderscore`

## File Organization

**BLoC Files:**
```
feature/presentation/bloc/
├── feature_bloc.dart      # Main BLoC + part declarations
├── feature_event.dart     # Freezed events (part of bloc)
└── feature_state.dart     # Freezed states (part of bloc)
```

**Model Files:**
```
feature/data/models/
└── feature_model.dart     # Freezed model + json_serializable
```
