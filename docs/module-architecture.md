# Module Architecture — EduOS Beta

## 1. Complete Folder Structure

The project should follow a feature-based structure inside a single application boundary. The architecture is designed to support growth from one center to many organizations, multiple branches, additional education modules, and future mobile or integration needs.

```text
src/
  app/
    layouts/
    routes/
    shell/
    providers/
  features/
    identity/
    student/
    parent/
    teacher/
    reception/
    admin/
    courses/
    groups/
    attendance/
    homework/
    exams/
    rank/
    progress/
    notifications/
    reports/
    settings/
    shared/
  shared/
    components/
    hooks/
    lib/
    providers/
    services/
    types/
    config/
    utils/
    styles/
    assets/
  infrastructure/
    api/
    auth/
    storage/
    telemetry/
  config/
  styles/
  tests/
  docs/
```

## 2. Module Responsibilities

Each feature module owns its own domain experience and should remain isolated from other feature modules.

### Identity
Owns authentication state, user identity, session handling, and initial account context. This module should not contain business rules for other domains.

### Student
Owns student profiles, student-related workflows, and student-specific views. It should expose stable contracts for other modules that need student information.

### Parent
Owns parent and guardian relationships, family-linking logic, and parent-facing experiences.

### Teacher
Owns teacher profiles, instruction-related workflows, and teacher-specific operations.

### Reception
Owns front-desk and operations-facing workflows such as visitor handling, intake tasks, and basic administrative support flows.

### Admin
Owns system administration, organizational configuration, role oversight, and cross-feature management operations.

### Courses
Owns course definitions, curriculum structure, and course-level metadata.

### Groups
Owns grouping logic for learners, classes, cohorts, and organizational divisions.

### Attendance
Owns attendance tracking and attendance-related workflows.

### Homework
Owns homework assignment, delivery, review, and status tracking.

### Exams
Owns assessments, exam definition, scoring, and exam results.

### Rank
Owns ranking, standings, and performance-based classification logic.

### Progress
Owns longitudinal learning progress, milestone tracking, and progress summaries.

### Notifications
Owns notification creation, delivery channels, and notification preferences.

### Reports
Owns report generation, exports, and reporting configuration.

### Settings
Owns system and tenant-level settings that affect behavior across the product.

### Shared
Owns reusable platform-level primitives. Shared should be the only place for cross-cutting building blocks that many features need.

## 3. Shared Layer Explanation

The shared layer exists to prevent duplication and to keep the application consistent.

### components
Reusable UI building blocks such as buttons, cards, forms, modals, tables, and layout primitives.

### hooks
Reusable behavior hooks for state orchestration, data access, browser interaction, and shared UI concerns.

### lib
Core libraries, wrappers, or encapsulated integrations that support application development without being tied to one feature.

### providers
Shared context providers for application-wide concerns such as theme, localization, authentication context, and global configuration.

### services
Cross-cutting services such as API clients, notification abstractions, storage helpers, and shared domain services.

### types
Shared type definitions, interfaces, enums, and domain contracts that multiple features rely on.

### config
Configuration values, environment definitions, feature flags, and app-wide configuration constants.

### utils
Small reusable utility functions that do not belong to a specific feature.

### styles
Shared design tokens, theme definitions, global styles, spacing rules, and visual primitives.

### assets
Static files such as fonts, icons, images, and shared media resources.

## 4. Dependency Rules

These rules must be followed consistently.

- Features must not import directly from other features.
- Each feature should own its UI, logic, types, and local state.
- Shared code should be used whenever behavior or structure is reused across multiple modules.
- Business logic must remain separate from presentation code.
- Configuration belongs in the config layer, not inside feature implementations.
- Infrastructure concerns such as API access, storage, auth, and telemetry should be abstracted behind shared services.
- Modules should communicate through stable contracts, not through implementation details.
- Features should depend on shared abstractions rather than concrete implementations from other features.

## 5. Naming Conventions

Use consistent names so modules remain predictable as the system grows.

- Feature folders should use lowercase, descriptive names such as identity, student, attendance, reports.
- File names should be clear and purpose-driven, such as student.types.ts, attendance.service.ts, useAuth.ts.
- Components should use PascalCase.
- Hooks should use the prefix use.
- Types and interfaces should use PascalCase and descriptive names.
- Functions should use camelCase.
- Constants should use uppercase or constant-style naming where appropriate.
- Public module entry points should be centralized through an index file.

## 6. Best Practices

- Keep each feature module self-contained and easy to remove or replace.
- Prefer composition over large monolithic implementations.
- Keep module boundaries explicit and document them.
- Avoid circular dependencies by routing communication through shared contracts or shared services.
- Do not let components contain business logic that belongs in a service or domain layer.
- Keep shared code generic and reusable rather than feature-specific.
- Ensure every module has a clear owner responsible for its contracts and evolution.
- Treat module isolation as a first-class architectural requirement.

## 7. Future Expansion Strategy

New modules should be added as new feature folders under the features area. Each new module should include its own isolated UI, logic, types, and local contracts. If functionality is reused across many modules, it should move into shared rather than being duplicated inside individual features.

To remove a module safely:
- identify all dependencies through shared contracts
- move or retire any shared usage
- remove the module folder and its routes
- update configuration, permissions, and tests
- preserve compatibility where needed until the migration is complete

To avoid circular dependencies:
- centralize shared domain rules in the shared layer
- use interface-based contracts instead of direct cross-feature imports
- keep feature-to-feature communication minimal and intentional
- route cross-cutting concerns through shared services or providers

This structure is intentionally conservative in its early form but strong enough to support long-term growth. It protects maintainability, reduces coupling, and ensures that EduOS can evolve into a larger platform without becoming difficult to manage.
