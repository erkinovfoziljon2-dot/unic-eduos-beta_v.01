# Database Architecture — EduOS Beta

## 1. Domain Model

The database should be designed as a multi-tenant, relational domain model with strong separation between identity, organizational structure, learning operations, and system administration. The model must support one center today and many organizations, branches, and modules later without requiring a structural rewrite.

### Identity
Purpose:
- manage authentication identity and account lifecycle

Responsibilities:
- store user identity records
- support login and account status
- link users to organizations and roles

Relationships:
- one identity can map to one user profile
- one identity can have many role assignments
- one identity can have many audit events

Future scalability:
- supports centralized identity management across branches and organizations
- can later support SSO and external identity providers

Ownership:
- owned by the identity domain and shared by all modules

### Users
Purpose:
- represent the human-facing user profile used by the product

Responsibilities:
- store personal and contact information
- define display name and profile metadata
- link a user to a role, branch, and organization

Relationships:
- one user belongs to one organization and one branch in most cases
- one user may have many role assignments
- one user may be linked to many student, teacher, parent, or administrative records depending on role

Future scalability:
- supports multi-branch and multi-role participation
- allows future profile enrichment without changing the core identity structure

Ownership:
- owned by the identity domain, but referenced by all operational modules

### Roles
Purpose:
- define controllable user roles within the platform

Responsibilities:
- represent role definitions such as student, teacher, parent, receptionist, administrator
- provide a stable classification mechanism for permissions

Relationships:
- many users can have many roles through role assignment records
- roles can be attached to multiple permission sets

Future scalability:
- supports future organizational role customization and multi-tenant policy models

Ownership:
- owned by the identity and authorization layer

### Permissions
Purpose:
- represent authorization capabilities independently from role labels

Responsibilities:
- define access capabilities such as view, edit, approve, export, or manage
- support policy-based access checks

Relationships:
- many permissions belong to many roles
- permissions may be inherited or grouped into permission sets

Future scalability:
- supports future RBAC and ABAC-style evolution without rewriting the data model

Ownership:
- owned by the authorization layer and used across all domains

### Students
Purpose:
- represent learners in the system

Responsibilities:
- store learner profile data
- link students to groups, enrollments, progress, and results
- support education-specific lifecycle states

Relationships:
- one student may have one primary user profile, but can also be linked through a separate identity record depending on system design
- one student may belong to many enrollments and many groups
- one student may have many attendance records, homework submissions, exam results, and progress entries

Future scalability:
- supports many branches and many organizations without changing the core student structure

Ownership:
- owned by the student domain and shared by academic and reporting modules

### Parents
Purpose:
- represent guardians or related adults linked to students

Responsibilities:
- store contact and relationship information
- connect parents to students and communication workflows

Relationships:
- many parents can relate to many students through a bridge entity
- parents may receive notifications and participate in communication workflows

Future scalability:
- supports family-based structure and future parent communication features

Ownership:
- owned by the student and family support domain

### Teachers
Purpose:
- represent instructional staff

Responsibilities:
- connect teachers to courses, groups, lessons, and assessments
- support teaching-related operations and reporting

Relationships:
- one teacher may be assigned to many courses and groups
- one teacher may have many lessons and assessments
- one teacher may have many attendance and evaluation outcomes

Future scalability:
- supports department, branch, and organization-wide teaching structures

Ownership:
- owned by the academic operations domain

### Reception
Purpose:
- represent front-desk or operations-facing staff roles

Responsibilities:
- support visitor-related and operations-related workflows
- connect operational activities to the organization

Relationships:
- one reception role is usually linked to a user profile and organization context
- may create or manage operational records such as attendance intake or visitor-related events

Future scalability:
- supports branch-level operational workflows and future service desk functions

Ownership:
- owned by the operations domain

### Administrators
Purpose:
- represent management and platform oversight roles

Responsibilities:
- oversee configuration, governance, and platform-level settings
- manage organizational policies and advanced controls

Relationships:
- one administrator is linked to a user profile and role assignments
- administrators may manage organization-wide settings and reporting workflows

Future scalability:
- supports central administration across many organizations and branches

Ownership:
- owned by the administration and governance domain

### Courses
Purpose:
- represent educational offerings

Responsibilities:
- define course structure, metadata, and curriculum ownership
- support grouping and enrollment operations

Relationships:
- many courses belong to one organization and branch
- many courses can have many groups and many enrollments
- many courses can be taught by many teachers

Future scalability:
- supports multiple curricula, multilingual content, and future cataloging features

Ownership:
- owned by the academic domain

### Groups
Purpose:
- represent organizational units for learners and instruction

Responsibilities:
- organize students and teachers into classes or cohorts
- support attendance and progress grouping

Relationships:
- many groups belong to one course or organizational unit
- many students can belong to many groups over time
- many teachers can be assigned to many groups

Future scalability:
- supports complex scheduling, multi-branch grouping, and future cohort-based analysis

Ownership:
- owned by the academic operations domain

### Enrollments
Purpose:
- represent the association between students and courses or program offerings

Responsibilities:
- track student participation over time
- record enrollment lifecycle status

Relationships:
- many enrollments belong to one student
- many enrollments belong to one course or program
- one enrollment may be linked to many attendance, submissions, results, and progress records

Future scalability:
- supports future academic lifecycle management and program-based operations

Ownership:
- owned by the student academic domain

### Lessons
Purpose:
- represent scheduled teaching sessions or units of instruction

Responsibilities:
- track teaching sessions and their context
- connect lessons to courses, groups, and teachers

Relationships:
- many lessons belong to one course or group
- one lesson may have many attendance events

Future scalability:
- supports scheduling, calendar expansion, and future classroom operations

Ownership:
- owned by the academic domain

### Attendance
Purpose:
- record learners’ attendance and presence

Responsibilities:
- track attendance status for lessons or sessions
- support reporting and compliance workflows

Relationships:
- many attendance records belong to one enrollment or student
- many attendance records belong to one lesson or session

Future scalability:
- supports high-volume reporting and future attendance analytics

Ownership:
- owned by the attendance operations domain

### Homework
Purpose:
- define assignments and learning tasks

Responsibilities:
- manage assignment metadata and due dates
- link tasks to courses, groups, and students

Relationships:
- many homework entries belong to one course or group
- many submissions belong to one homework item

Future scalability:
- supports assignment management for many branches and future automated workflows

Ownership:
- owned by the academic learning domain

### Submissions
Purpose:
- store learner submissions for assignments and learning tasks

Responsibilities:
- capture submission status and submission metadata
- support evaluation workflows

Relationships:
- many submissions belong to one homework item
- many submissions belong to one student or enrollment

Future scalability:
- supports future collaboration, feedback, and review features

Ownership:
- owned by the homework and assessment domain

### Exams
Purpose:
- represent assessments or evaluations

Responsibilities:
- define exam structure and scheduling
- link exams to courses and groups

Relationships:
- many exams belong to one course or group
- many results belong to one exam

Future scalability:
- supports large-scale assessment programs and reporting needs

Ownership:
- owned by the assessment domain

### Results
Purpose:
- store exam or assessment outcomes

Responsibilities:
- record results, scores, and evaluation details
- support ranking and progress calculations

Relationships:
- many results belong to one exam
- many results belong to one student or enrollment

Future scalability:
- supports future analytics and longitudinal performance views

Ownership:
- owned by the assessment and performance domain

### Progress
Purpose:
- represent learner advancement over time

Responsibilities:
- track milestones, completion, and learning progression
- support reporting dashboards and longitudinal evaluation

Relationships:
- many progress records belong to one student or enrollment
- progress can be linked to courses, exams, and achievements

Future scalability:
- supports sophisticated analytics and personalized educational journeys

Ownership:
- owned by the progress and analytics domain

### Ranks
Purpose:
- represent ranking categories or standings

Responsibilities:
- define rank levels or classification rules
- connect performance results to a ranking model

Relationships:
- many results or achievements can map to one rank
- one rank may be used across many organizations or branches

Future scalability:
- supports future gamified or achievement-style educational experiences without changing the core model

Ownership:
- owned by the performance and reward domain

### Achievements
Purpose:
- represent accomplishments or rewards

Responsibilities:
- store achievement definitions and earned awards
- link achievements to students and learning milestones

Relationships:
- many achievements may be earned by many students through a bridge record
- achievements may relate to courses, exams, or progress milestones

Future scalability:
- supports future recognition systems and multi-organizational reward logic

Ownership:
- owned by the performance and engagement domain

### Notifications
Purpose:
- handle reminders, alerts, and communication events

Responsibilities:
- store notification payloads and status
- support delivery channels and visibility rules

Relationships:
- many notifications belong to one user or many users through distribution records
- notifications can be linked to multiple domain events

Future scalability:
- supports future integrations such as Telegram and mobile push channels

Ownership:
- owned by the communication domain

### Settings
Purpose:
- store configuration for organizations, branches, roles, and features

Responsibilities:
- manage system settings and tenant preferences
- hold feature flags and configuration values

Relationships:
- many settings belong to one organization or branch
- settings may apply to many modules

Future scalability:
- supports multi-tenant and multi-language configuration with minimal rework

Ownership:
- owned by the platform configuration domain

### Audit Logs
Purpose:
- provide a complete record of important system activity

Responsibilities:
- log changes, access, and sensitive operations
- support compliance and forensic review

Relationships:
- many audit log entries belong to one actor and one target entity
- entries may reference many modules and record prior and new values

Future scalability:
- supports enterprise-level auditing, reporting, and future compliance requirements

Ownership:
- owned by the platform security and governance domain

## 2. Entity Relationships

### One-to-One
Use one-to-one relationships only where the data is truly singular and tightly coupled.
Examples:
- user profile to identity record
- organization settings to a primary configuration record

### One-to-Many
Use one-to-many relationships for the majority of domain ownership.
Examples:
- organization to branches
- branch to courses
- course to groups
- student to enrollments
- enrollment to attendance

### Many-to-Many
Use many-to-many relationships through bridge tables when entities can be associated in flexible ways.
Examples:
- students and groups
- teachers and courses
- parents and students
- roles and permissions
- users and notifications

### Cascade Rules
- use cascade deletes only for dependent records that should disappear with their parent
- avoid cascading deletes for important historical or auditable data
- prefer soft delete for business records and preserve links where possible

### Deletion Rules
- hard delete should be avoided for business records whenever possible
- use soft delete for content and domain records
- preserve audit logs and security records even if the related entity is removed

### Integrity Rules
- every foreign key should point to a valid, well-defined parent record
- orphan records should be prevented where business logic requires ownership
- referential integrity should be enforced at the database level whenever practical

## 3. Database Principles

### Primary Keys
Use immutable, globally unique identifiers for core entities.
- prefer UUIDs for distributed and future integration-friendly design
- ensure keys are not based on human-entered values

### UUID Usage
- use UUIDs for primary keys on core business entities
- use UUIDs for tenant, organization, branch, and user references where cross-system consistency matters
- keep IDs opaque to clients wherever practical

### Foreign Keys
- every relationship should be explicitly enforced through foreign keys
- avoid implicit relationships that are only enforced in application code

### Indexes
- index foreign keys and frequently filtered columns
- index search and lookup columns such as email, name, status, organization, branch, and role
- use composite indexes where queries naturally filter by multiple values

### Soft Delete
- use soft delete for operational and business data
- preserve data history without making records appear active
- ensure active queries exclude soft-deleted rows by default

### Created At / Updated At
- every major entity should include created_at and updated_at
- these fields support auditing, change detection, and reporting

### Audit Fields
- include created_by, updated_by, deleted_at, and deletion reason where appropriate
- audit records should be structured and standardized

### Naming Conventions
- use lowercase snake_case for table and column names
- use singular table names for domain entities where practical
- use descriptive names that reflect business meaning
- use consistent suffixes for joins and status columns

### Migration Strategy
- use versioned, incremental migrations
- preserve backward compatibility where possible
- avoid destructive changes in shared tables without a migration plan
- review schema evolution impact before introducing breaking changes

## 4. Naming Rules

### Tables
- users, roles, permissions, students, parents, teachers, courses, groups, enrollments, attendance, homework, submissions, exams, results, progress, ranks, achievements, notifications, settings, audit_logs

### Columns
- use clear names such as organization_id, branch_id, parent_id, student_id, course_id, created_at, updated_at

### Join Tables
- use descriptive names such as student_group_memberships, teacher_course_assignments, role_permission_assignments

### Status Fields
- use status or state columns with consistent values such as active, inactive, pending, archived, deleted

## 5. Scalability Strategy

### 1 Branch
The architecture supports one branch with a simple, direct domain model and a clear ownership pattern.

### 10 Branches
The model remains stable because organization and branch context are first-class dimensions for many records. This avoids overloading the core domain with branch-specific assumptions.

### 100 Branches
The same structure remains viable because the data model is designed around explicit tenant context and stable domain relationships. Performance and operational concerns are managed through indexing, partitioning strategy, and careful query design later.

### Multiple Organizations
The model is designed to support multi-organization operations through shared domain entities and clear organization ownership. Organization-level separation is treated as a core architectural concern, not an afterthought.

### Why this scales
- tenant and organizational context are treated as first-class concerns
- domain relationships are explicit and stable
- shared concepts are normalized rather than duplicated
- future analytics and integrations can be layered on without redesign

## 6. Risks
- Over-normalization may make simple workflows harder to implement
- Poorly defined ownership may create ambiguity across branches and organizations
- Inconsistent soft-delete rules may complicate reporting and cleanup
- Weak audit design may reduce compliance readiness
- Overuse of wide tables may reduce maintainability over time

## 7. Recommendations
- Treat organization and branch as core dimensions in the data model
- Keep domain ownership explicit and consistent
- Standardize soft-delete behavior and audit fields across all major entities
- Introduce permissions and role assignment as distinct concerns from raw user identity
- Design for future analytics by preserving stable event and timeline data
- Keep the schema modular enough that new domains can be added without rework

## 8. Future Compatibility
This database architecture is designed to remain compatible with multi-branch, multi-organization, multilingual, mobile, integration, and analytics growth. The structure supports future expansion because it separates identity, organization context, learning operations, and governance clearly.

The long-term goal is not just to store data today, but to preserve clean, extensible, and trustworthy domain relationships for the next decade of product growth.
