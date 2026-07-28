# Architecture Decision Record (ADR) — EduOS Beta

## 1. Architecture Overview
EduOS Beta should be built as a modular monolith with a strong domain-driven structure and clear boundaries between features. This approach is the best fit for the current beta because it supports rapid delivery, controlled complexity, and future growth without introducing the operational overhead of distributed services too early.

The system will be organized around a shared web application foundation, a single deployable backend, and a mobile-first frontend. The architecture should be modular enough that future features can evolve independently while remaining easy to reason about and maintain.

## 2. Architecture Decisions

### 2.1 Overall Architecture
Decision: Use a modular monolith architecture.

Why:
- It is simpler to develop, test, deploy, and operate than a microservices system at this stage.
- It supports a single application boundary while still allowing strong internal module separation.
- It aligns with the project goal of being maintainable for years without creating unnecessary infrastructure complexity.
- It allows the product to grow from one learning center to many without requiring a major rewrite.

### 2.2 Frontend Architecture
Decision: Build the frontend as a mobile-first React application with TypeScript, organized around feature modules and shared design primitives.

Structure:
- Feature-based modules will own their screens, routes, and local business flows.
- Shared components will be reused across modules and kept generic.
- Layout components will manage page structure, navigation, responsive behavior, and shell responsibilities.
- UI logic will remain separate from business logic and data fetching concerns.

Principles:
- Each feature module should be self-contained where possible.
- Shared UI elements should be designed for reuse, not for one-off use.
- Layout and page composition should be consistent across the product.
- The interface should remain usable on small screens before expanding to larger screens.

### 2.3 Backend Architecture
Decision: Use a single backend application with explicit module boundaries and clearly defined service responsibilities.

Philosophy:
- The backend should be organized by domain capabilities rather than by technical layers alone.
- Business rules should live in well-defined services or application use cases.
- Infrastructure concerns such as persistence, authentication, and notifications should remain separate from core domain logic.
- The backend should expose a consistent API surface that supports frontend needs without becoming overly coupled to UI structure.

Responsibilities:
- user and session management
- authorization and policy evaluation
- domain workflows and business rules
- persistence and transactional operations
- integration with external services when needed

### 2.4 Database Philosophy
Decision: Use a relational database as the primary persistence layer with normalized core structures and versioned schema evolution.

Normalization Rules:
- model each business concept once and avoid redundant storage
- keep one source of truth for shared entities
- use relationship tables where many-to-many or cross-entity associations exist
- avoid embedding business rules in denormalized structures

Entity Relationships:
- domains should be modeled with explicit relationships rather than hidden assumptions
- ownership and lifecycle relationships should be explicit and understandable
- the schema should support future modules without forcing rework of existing structures

Migration Strategy:
- schema changes must be introduced through versioned migrations
- migrations must be reversible where practical
- backward-compatible changes should be preferred over destructive changes
- every major domain change should be reviewed for impact on existing modules

Why this supports future growth:
- relational data models remain strong for multi-tenant and multi-module educational workflows
- new modules can be added without breaking the integrity of established data structures
- the schema can evolve in a controlled way as the product matures

### 2.5 Authentication Strategy
Decision: Use a standards-based authentication model that can support role-based access and future expansion across multiple centers.

Philosophy:
- authentication should be centralized and consistent across the product
- identity handling should not be embedded inside feature modules
- the system should support secure session handling and clear user identity representation

Session Management:
- sessions should be managed through secure, short-lived mechanisms with explicit expiration rules
- browser-based sessions should be protected against common attacks
- authentication state should be validated on each sensitive action

Permission Model:
- access should be derived from user identity, role, and contextual policy rather than hardcoded assumptions
- role definitions should be configurable and centrally managed wherever practical

### 2.6 Authorization
Decision: Enforce authorization through a centralized RBAC model and policy evaluation layer.

Why:
- role-based access control is the most maintainable approach for a multi-role learning environment
- it keeps authorization logic consistent across modules
- it reduces the chance of security issues caused by scattered permission checks
- it makes future expansion easier when new roles and rules are introduced

Important rule:
- permissions must never be hardcoded in UI components, route definitions, or isolated feature files
- authorization decisions must be evaluated through shared policy checks and validated at the application boundary

### 2.7 Folder Architecture
Decision: Organize the codebase by feature modules, with shared infrastructure separated from feature-specific logic.

Future modules should be added by grouping code around a domain concern rather than scattering it across generic folders. This preserves isolation and reduces unintended coupling.

The structure should support:
- feature-level ownership
- shared primitives for common UI and application concerns
- clear separation between infrastructure, domain logic, and presentation

### 2.8 State Management
Decision: Keep local UI state close to the component or feature that owns it, while using a separate server-state strategy for data fetched from the backend.

Local State:
- component state for transient UI concerns
- form state for short-lived interaction flows
- feature-specific state for UI orchestration

Server State:
- backend data should be handled through a dedicated caching and synchronization layer
- fetched data should be normalized and reused rather than duplicated across components
- stale data should be refreshed predictably and consciously

Why this approach:
- it avoids overusing global state for simple interactions
- it keeps the system understandable as features expand
- it reduces unnecessary re-fetching and state synchronization problems

### 2.9 API Strategy
Decision: Use a REST-style API for the initial architecture, with a clear versioning philosophy.

Why:
- REST is straightforward, widely understood, and well suited to a modular monolith with a growing feature set
- it supports predictable contracts for frontend and backend collaboration
- it can evolve over time without forcing the entire system to change at once

Versioning Philosophy:
- API changes should be versioned intentionally
- breaking changes should be avoided unless necessary and clearly planned
- stable contracts should be preserved where possible
- new functionality should be introduced without forcing existing clients to change unexpectedly

### 2.10 Error Handling
Decision: Use an application-wide error handling strategy with consistent boundaries for UI, API, and domain failures.

Approach:
- capture errors at the boundary where they occur
- convert them into structured application errors where possible
- present user-friendly messages without exposing sensitive internals
- log operational issues with enough context for debugging

Logging Strategy:
- logs should be structured and useful for support and development teams
- failures in authentication, authorization, persistence, and integrations should be clearly identifiable

Monitoring Strategy:
- monitoring should include availability, error rates, and key operational metrics
- production issues should be visible early and traceable to the right component or module

### 2.11 Security
Decision: Treat security as a first-class architectural concern and enforce it at every boundary.

Security Principles:
- validate all incoming data
- enforce authorization on every protected action
- never trust client-side state as the sole authority for access decisions
- protect secrets and sensitive configuration from exposure
- use least-privilege access patterns for services and integrations

Input Validation:
- incoming data should be validated at the API boundary
- validation rules should be clear and consistent
- invalid data should be rejected early and reported meaningfully

Authorization Checks:
- protected actions must always verify permissions before execution
- policy checks should be centralized and reusable

Secrets Management:
- secrets must be stored securely and never embedded in source code
- environment-based configuration should be used for sensitive values

### 2.12 Scalability
Decision: Design the system to scale horizontally in capability, not by prematurely splitting the architecture into many services.

Growth path:
- 1 center: single deployment, focused module boundaries, straightforward operations
- 10 centers: the same architecture remains effective with better configuration, role management, and operational monitoring
- 100 centers: the modular monolith can continue to scale if modules remain well isolated, data access is controlled, and future extraction is planned intentionally

Why this is sustainable:
- the domain structure is strong enough to support growth in users and features
- the system can add modules and integrations without a full rewrite
- if the product later becomes large enough to justify service decomposition, the existing boundaries will make that transition much safer

## 3. Decision Reasons
The selected architecture is intentionally conservative in execution but strong in structure. It prioritizes maintainability, clarity, and long-term growth over premature complexity. A modular monolith is the right choice because EduOS is still at an early stage and needs a foundation that is easy to evolve without turning every change into an infrastructure event.

The frontend and backend are both designed to remain understandable as the team grows. The database design is disciplined enough to preserve data integrity while allowing future modules. Authentication and authorization are treated as platform concerns rather than feature concerns, which reduces risk and supports security consistency.

## 4. Risks
- A modular monolith can become tightly coupled if team members ignore module boundaries.
- Authorization rules may become inconsistent if policy handling is not centralized.
- Poor API discipline could lead to fragile frontend-backend integration.
- Schema changes may become harder to manage if migrations are not treated as first-class work.
- Overuse of global state could make the frontend harder to reason about over time.

## 5. Trade-offs
- A modular monolith was chosen instead of microservices because the operational and organizational cost of distributed systems would outweigh the benefits at the current stage.
- A relational database was chosen instead of a more flexible document database because the product needs strong structure, integrity, and predictable relationships across core educational workflows.
- A standards-based authentication approach was chosen over ad hoc custom authentication because long-term security and interoperability matter more than short-term convenience.
- A feature-based frontend organization was chosen over a purely technical structure because it aligns better with product evolution and team ownership.

## 6. Future Compatibility
This architecture is designed to remain compatible with future growth. The modular boundaries can support additional educational modules, integration points, and multi-center operations. The authentication and authorization strategy remains flexible enough for expanded role models and organizational complexity. The API and database design can evolve without forcing an immediate rewrite.

The key compatibility principle is simple: preserve clear boundaries, strong contracts, and disciplined implementation practices so the system can grow without becoming fragile.

## 7. Recommended Next Step
The next step should be to define the first domain modules, shared contracts, and initial integration boundaries before implementation begins. This includes:
- identifying the first core modules for the beta scope
- defining the initial user and role model
- agreeing on the first API contract patterns
- defining the initial persistence model for core entities
- documenting the first implementation standards for the team
