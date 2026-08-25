# Admin Management of User Accounts

| | |
|---|---|
| **ID** | US-004 |
| **Feature** | F-01 — User Registration & Login |
| **Epic** | EP-001 — Secure User Registration |
| **Status** | Draft |
| **Date** | 2026-08-25 |

## Background

Part of feature *User Registration & Login*.

## Acceptance Criteria

### Story

- Given a site admin, when accessing the admin panel, then they can view the user accounts and associated statuses.
- When a user requires assistance, then the admin can initiate a password reset on behalf of the user.

### Epic

- Given a new user, when they register, then their account should be verified via email link.
- Given a registered user, when they log in, then their session should be encrypted.
- Given a user who requests a password reset, when the process is completed, then a secure token is used for resetting the password.

## Proposed Solution

### Functional Specification

## S-001

### Purpose
This specification defines the functionalities for site administrators to manage user accounts, including viewing user statuses and initiating password resets.

### Scope
The scope of this specification is limited to admin account management functionalities within the E-commerce Platform Service, specifically focusing on user account status viewing and password reset initiation.

### Non-Goals
1. User account creation
2. User self-service password resets
3. General user account management by non-admin users
4. Product management functionalities
5. Viewing or editing user financial details
6. Inventory management
7. Order processing
8. Payment processing
9. User authentication
10. Profile customization by users

### Key Entities
- **AdminAccount**: AdminIdentifier (String), PermissionsLevel (String)
- **UserAccount**: UserIdentifier (String), Status (Enum: Active, Inactive, Suspended), Email (String)
- **PasswordResetRequest**: RequestIdentifier (String), UserIdentifier (String), AdminInitiator (AdminAccount), RequestDate (DateTime)

### Functional Requirements
- FR-001: E-commerce Platform Service MUST allow admin accounts to view a list of user accounts.
- FR-002: E-commerce Platform Service MUST display associated statuses of user accounts for admin view.
- FR-003: E-commerce Platform Service MUST enable admins to initiate password reset requests on behalf of users.
- FR-004: E-commerce Platform Service MUST validate admin permissions before displaying user status information.
- FR-005: E-commerce Platform Service MUST NOT allow unauthorized password reset initiation.
- FR-006: E-commerce Platform Service SHOULD log all admin activities related to account management for audit purposes.

### Assumptions
- A-001: Admins are authenticated through a preceding process [FR-001, FR-003].
- A-002: User accounts have identifiable statuses [FR-002].
- A-003: Admins have necessary permissions for account management [FR-004, FR-005].

### Success Criteria
- SC-001: 95% of admin page loads display user account data correctly (P1).
- SC-002: 100% of unauthorized password reset attempts are denied (P2).
- SC-003: 90% of password reset requests are processed successfully (P1).

### Priority Levels
- P1: FR-001, FR-003
- P2: FR-002, FR-004, FR-005
- P3: FR-006

### Edge Cases
- EC-001: Given an admin without the necessary permissions, when attempting to view user statuses, then access is denied.
- EC-002: Given a user with a suspended status, when an admin initiates a password reset, then the system logs the action and allows the reset.
- EC-003: Given a partially loaded user, when an admin views the user list, then only complete records are displayed, ignoring corrupt data.

### Independent Testability
- Preconditions: A test admin account exists, at least one user account with status.
- User Action: Admin attempts to view user statuses and initiate a password reset.
- Observable Outcome: The admin successfully views statuses, initiates a relevant password reset, and receives error messages for unauthorized actions.

### Separation of Concerns
This specification does not delve into technical implementation, focusing instead on admin capabilities for account status viewing and password resets strictly as outlined by business requirements. Integration with authentication and external email services will focus on logical coordination, without implementation specifics.

### Technical Design

## S-001

### Contracts & Interfaces

1. **API Contracts**:
   - **GET /api/v1/admin/users**: 
     - Description: Retrieve a list of user accounts with their statuses.
     - Response: List of `UserAccount` objects.
   - **POST /api/v1/admin/users/{userId}/password-reset**:
     - Description: Initiate a password reset for a user.
     - Request: `userId` as path parameter, payload includes `AdminAccount` identifier.
     - Response: `PasswordResetRequest` object.

2. **Data Model Changes**:
   - **UserAccount Table**:
     - Columns: UserIdentifier, Status, Email.
     - Index on `Status` for optimized query performance.
   - **PasswordResetRequest Table**:
     - Columns: RequestIdentifier, UserIdentifier, AdminInitiator, RequestDate.
     - Index on `AdminInitiator`.
   - No changes to AdminAccount Table assumed. [NEEDS CLARIFICATION: Confirm existing columns].

### Test Strategy

1. **Test Cases**:
   - **Test FR-001 & FR-002**:
     - Validate response structure of `/api/v1/admin/users`.
     - Ensure the list includes all user statuses accurately.
   - **Test FR-003**:
     - Validate successful invocation of password reset using `/api/v1/admin/users/{userId}/password-reset`.
     - Test that `PasswordResetRequest` is correctly persisted.
   - **Test FR-004**:
     - Verify permission checks prevent unauthorized actions.
   - **Test FR-005**:
     - Confirm that unauthorized requests to `/password-reset` are denied with a proper error code.
   - **Test FR-006**:
     - Check audit logs for all admin actions via logging.

### Implementation Approach

1. **Core Implementation Logic**:
   - **UserService**: Refactor existing methods or add `getAllUsers()` and `initiatePasswordReset()`:
     - `List<UserAccount> getAllUsers(AdminAccount admin)`: Validates admin permissions and retrieves all user accounts.
     - `PasswordResetRequest initiatePasswordReset(UserAccount user, AdminAccount admin)`: Validates permissions, logs action, and creates a reset request.
   - **LoggingService**: New class to centralize audit logging.
     - `void logAdminAction(String actionDescription, AdminAccount admin)`: Logs actions.

2. **Inter-service Calls & Async Patterns**:
   - Synchronous calls within `UserService` to handle account retrieval and password reset initiation.
   - Async background task may be added for sending out password reset emails after `PasswordResetRequest` creation (future enhancement).
   
3. **Architectural Decision Records**:
   - **ADR-001: Use Indexing for UserAccount.Status**
     - Context: Frequent queries on user status expected.
     - Decision: Add an index on `Status` column.
     - Rationale: Improves query performance for admin status views.
     - Alternative: No index, rejected for performance concerns.
   - **ADR-002: Standard Logging Service**
     - Context: Need for centralized logging.
     - Decision: Implement `LoggingService`.
     - Rationale: Ensures consistent audit logging.
     - Alternative: In-line logging, rejected for poor maintainability.

### Simplicity Gate Assessment

- **Assessment**: `appropriate`
  - System design maps each FR to technical elements. No over-engineering or under-specification was identified; all API contracts correspond directly to functional requirements.

### Affected Services and API Changes

- **Affected Service**: Only E-commerce Platform Service.
- **API Changes**:
  - Added end points for viewing users and initiating password resets.
  - Role-based authorization incorporated into endpoints.

## Affected Services

- `S-001`

## API Changes

| Service | Endpoint | Method | Change |
|---------|----------|--------|--------|
| `S-001` | `/api/v1/admin/users` | GET | new |
| `S-001` | `/api/v1/admin/users/{userId}/reset-password` | POST | new |

## Open Questions / Gaps

_No gaps identified._