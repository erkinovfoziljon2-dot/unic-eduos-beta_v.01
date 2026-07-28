# Identity, Authentication & Authorization Architecture — EduOS Beta

## 1. Identity Architecture

EduOS should implement a centralized identity system that separates authentication, authorization, user profiles, and organizational context. This ensures that identity decisions are consistent across students, parents, teachers, reception, administrators, and future roles.

The identity architecture should be built around the following principles:
- identity is a platform concern, not a feature concern
- roles and permissions must be managed centrally
- user records must remain separate from direct access decisions
- organization and branch context must be part of identity evaluation
- security controls must be enforced at the application boundary, not only in the UI

The identity model should support:
- one identity per user account
- one user profile per account in the common case
- multiple role assignments over time
- organization-aware access evaluation
- future support for external identity providers and SSO

## 2. Authentication Strategy

### Recommended Beta Authentication Methods
The Beta should use a conservative and secure authentication set:
- Email + Password for standard accounts
- Phone OTP for fast login and account recovery
- Magic Link as an optional secondary method for trusted users

### Why these methods
- Email + Password is familiar, broadly supported, and suitable for administrative and staff accounts.
- Phone OTP is highly practical for mobile-first users and for quick sign-in flows.
- Magic Link reduces password fatigue and improves usability for less technical users.

### Methods not recommended for Beta
- Google Login should not be the primary Beta method unless there is a clear product need and a strong identity integration plan.
- Telegram Login should be considered only as a future integration because it introduces additional operational and security considerations.

### Authentication recommendations for Beta
- support Email + Password as the primary method
- support Phone OTP as a secondary or alternative method
- optionally support Magic Link for staff or low-friction access flows
- keep Google Login as a future enhancement rather than a core Beta requirement
- avoid introducing Telegram Login in Beta unless the product strategy specifically demands it

### Authentication advantages and trade-offs
Email + Password:
- Advantages: familiar, flexible, easy to support
- Disadvantages: password fatigue, phishing risk, stronger need for reset and recovery controls

Phone OTP:
- Advantages: fast, mobile-friendly, strong for verification flows
- Disadvantages: requires reliable SMS delivery and careful handling of phone number privacy

Magic Link:
- Advantages: low friction, good for secure access and passwordless user experience
- Disadvantages: email delivery dependency and more careful handling of link expiration

## 3. Authorization Strategy

EduOS should use a flexible Role-Based Access Control model with policy-driven evaluation. Permissions must never be hardcoded into components, routes, or feature-specific logic.

### Core model
- Roles define broad responsibilities
- Permissions define specific capabilities
- Permission groups organize related capabilities for easier management
- Policies evaluate the user’s role, organization context, branch context, and requested action

### Current roles
- Student
- Parent
- Teacher
- Reception
- Administrator
- Super Administrator
- Guest

### Future roles
- Psychologist
- Mentor
- Finance
- Marketing
- Branch Manager
- Content Manager
- Support

The architecture should support these future roles by making role definitions data-driven rather than hardcoded.

### Permission design
Permissions should be expressed as capability-based actions such as:
- view_student
- edit_student
- create_course
- approve_attendance
- export_reports
- manage_users
- manage_settings

Permission groups should organize permissions into logical sets such as:
- student_management
- attendance_management
- reporting
- admin_operations
- communication

### Permission inheritance
The model should support inheritance where appropriate, but the design should remain explicit and auditable. For example:
- a Teacher role may inherit a base instructional permission set
- an Administrator may inherit a broader operational set
- a Super Administrator may inherit all management capabilities with stricter control boundaries

### Authorization rules
- authorization must be evaluated centrally
- UI should not be trusted as the sole enforcement mechanism
- every sensitive action must be checked server-side
- permission evaluation should consider organization, branch, and role context

## 4. Security Principles

### Password hashing
Passwords should be hashed using a strong adaptive algorithm with a per-password salt. The implementation should avoid weak or legacy hashing strategies.

### Input validation
All input must be validated at the server boundary.
- validate required fields
- reject malformed data
- enforce length and format rules
- sanitize content where appropriate

### CSRF protection
Protect state-changing requests against cross-site request forgery through appropriate token or same-site cookie policy.

### XSS protection
- encode output appropriately
- avoid unsafe rendering patterns
- treat user-generated content as untrusted content

### SQL Injection prevention
- use parameterized queries or safe query builders
- never concatenate untrusted values into database queries

### Rate limiting
Apply rate limiting to:
- login attempts
- password reset requests
- OTP requests
- sensitive account operations

### Brute-force protection
- lock accounts after repeated failed attempts
- introduce temporary delays or cooldowns
- log suspicious repeated authentication failures

### Secure cookies
- use HttpOnly cookies for session tokens where applicable
- use Secure and SameSite protections
- avoid exposing sensitive tokens to JavaScript where not necessary

### Secrets management
- secrets must never be hardcoded in source code
- use environment-based or secret-management systems
- rotate secrets regularly and limit access

## 5. Session Management

### Session lifetime
Session lifetime should be short by default for security. A reasonable approach is:
- short-lived access sessions for active use
- refresh tokens or sliding sessions for convenience

### Refresh tokens
Refresh tokens should be stored securely and rotated when used. They should be invalidated on logout or suspicious activity.

### Remember Me
Remember Me should be optional and should create a longer-lived session with stronger controls. It should not be the default behavior for sensitive roles.

### Device management
The system should track the devices or sessions used to access the account. This supports:
- visible active sessions
- remote logout capability
- unusual device detection

### Logout strategy
- logout should invalidate the current session
- refresh tokens should be revoked
- the user should be signed out from all devices when appropriate for account recovery or security events

### Inactive sessions
Inactive sessions should expire automatically after a defined timeout. The timeout should be shorter for sensitive admin operations and longer for less sensitive staff workflows.

## 6. Audit Strategy

The system should maintain a comprehensive audit trail for identity and permission events.

### Login history
Record:
- login time
- success or failure
- method used
- device context
- IP and location context where available

### Permission changes
Record:
- role updates
- permission assignment changes
- role inheritance changes
- effective permission changes

### Security events
Record:
- password resets
- failed login attempts
- lockouts
- device changes
- token refresh or invalidation events
- suspicious activity alerts

### Device history
Record:
- device identifiers
- user agent information
- last used timestamps
- session activity patterns

### Admin actions
Record significant administrative operations such as:
- assigning roles
- disabling accounts
- resetting authentication factors
- changing organization or branch access

## 7. Privacy Principles

### Student data
Student data should be protected through strict access control and limited visibility. Only authorized roles should be able to view or change it.

### Parent data
Parent data should be protected and shared only where there is a legitimate educational or operational need.

### Teacher data
Teacher data should be limited to authorized staff and administrative personnel appropriate to the workflow.

### Personal information
Personal information should be minimized, protected, and access-controlled. Sensitive fields should not be exposed more broadly than necessary.

### Sensitive information
Sensitive information requires stronger controls such as:
- separate access policy
- restricted storage and retrieval
- audit logging
- limited retention

## 8. Future Compatibility

The identity architecture should support future expansion into:
- multiple organizations and branches
- external identity providers
- mobile applications
- Telegram-based workflows
- advanced analytics with privacy-safe access patterns
- future roles such as psychologist, finance, marketing, and support

The identity layer should remain flexible by keeping role and permission definitions data-driven rather than tightly coupled to code. This allows the platform to grow without redesigning the security model every time a new role or workflow is introduced.

## 9. Risks

- Overly simple role design may become insufficient as new roles and workflows appear
- Hardcoded permission checks may create security drift and maintenance problems
- Weak session controls may increase account takeover risk
- Incomplete audit trails may reduce trust and compliance readiness
- Poor separation between identity and business data may make role-based access harder to enforce consistently

## 10. Recommendations

- Use centralized identity and policy evaluation across the platform
- Keep roles and permissions data-driven
- Use a layered authentication strategy with Email + Password and Phone OTP in Beta
- Treat session management, audit logging, and privacy controls as core platform requirements
- Enforce authorization on the server-side for every protected action
- Prepare the system for future SSO and external identity providers without redesigning the core model
- Keep security controls consistent across web and future mobile experiences
