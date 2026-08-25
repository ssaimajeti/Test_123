# Secure Password Reset via Token

| | |
|---|---|
| **ID** | US-003 |
| **Feature** | F-01 — User Registration & Login |
| **Epic** | EP-001 — Secure User Registration |
| **Status** | Draft |
| **Date** | 2026-08-25 |

## Background

Part of feature *User Registration & Login*.

## Acceptance Criteria

### Story

- Given a user requests a password reset, When a valid email is provided, Then a secure token is sent to the email.
- Given a user follows the token link, When the token is valid, Then the user can set a new password.

### Epic

- Given a new user, when they register, then their account should be verified via email link.
- Given a registered user, when they log in, then their session should be encrypted.
- Given a user who requests a password reset, when the process is completed, then a secure token is used for resetting the password.

## Proposed Solution

### Functional Specification

## S-001

### Purpose
To define the functional requirements for implementing a secure password reset feature via token in the E-commerce Platform Service, enhancing user account security.

### Scope
The specification covers secure password reset capabilities within the E-commerce Platform Service, specifically involving the sending of password reset tokens via email and setting new passwords using these tokens.

### Non-Goals
1. System performance optimization.
2. User interface design for the password reset feature.
3. Implementation of email delivery infrastructure.
4. Management of user profile information beyond password reset.
5. General user authentication functionalities unrelated to password reset.
6. Integration with external identity providers.
7. Logging and auditing of password reset actions.
8. User notification mechanisms beyond email.
9. Support for password recovery through other communication channels (e.g., SMS).
10. Handling of email bounces or delivery failures.

### Key Entities
- **User**
  - email: string
  - password: string
- **PasswordResetToken**
  - token: string
  - expiration_time: datetime
  - user_email: string
- **Email**
  - recipient: string
  - content: string
  - sent_time: datetime

### Functional Requirements
- FR-001: The system MUST send a password reset token to the user's registered email when a password reset is requested.
- FR-002: The system SHALL generate a unique, secure token for each password reset request.
- FR-003: The system MUST validate the provided email against registered user accounts before sending a token.
- FR-004: The system MUST allow users to set a new password given a valid token.
- FR-005: The system SHALL invalidate the token after a successful password reset.
- FR-006: The system MUST NOT allow password reset if the token is expired.
- FR-007: The system SHALL handle invalid token errors by rejecting the password reset attempt.

### Assumptions Propagation
- A-001: Users are registered with a valid email (Assumed: All users have verified emails).
- A-002: Users have access to their registered email accounts. (FR-001)

### Success Criteria
- SC-001: Password reset tokens sent via email equals 100% for valid requests.
- SC-002: Invalid token attempts are less than 5% of password reset attempts.
- SC-003: Successful password reset rate is at least 95% for valid tokens.

### Priority Levels
- P1: FR-001, FR-004
- P2: FR-002, FR-003, FR-005, FR-006, FR-007

### Edge Cases
- EC-001: Given a non-existent email, When a password reset request is made, Then the system SHALL NOT send a token.
- EC-002: Given an expired token, When a password reset is attempted, Then the system SHALL reject the reset.
- EC-003: Given an already used token, When a password reset is attempted, Then the system SHALL reject the reset.

### Independent Testability

**Preconditions:**
1. A user account with a registered, verified email.
2. The system has an active email sending capability.

**User Action:**
Request a password reset using the registered email.

**Observable Outcome:**
A password reset token email is received, and the user successfully resets the password using the token.

### Technical Design

## S-001

### Contracts & Interfaces

**API Endpoint Additions**

1. **POST /api/v1/password-reset-request**

    - **Request:**
      - `Content-Type`: application/json
      - Body:
        ```json
        {
          "email": "string"
        }
        ```
    - **Response:**
      - `200 OK`: Successful request, token sent if email exists.
      - `400 Bad Request`: Malformed request.
      - `404 Not Found`: Email not registered.

2. **POST /api/v1/password-reset**

    - **Request:**
      - `Content-Type`: application/json
      - Body:
        ```json
        {
          "token": "string",
          "new_password": "string"
        }
        ```
    - **Response:**
      - `200 OK`: Password successfully reset.
      - `400 Bad Request`: Malformed request.
      - `404 Not Found`: Invalid or expired token.

**Data Model Changes**

- **User Table**: No changes.
  
- **PasswordResetToken Table**:
  - `token VARCHAR(255)`
  - `expiration_time TIMESTAMP`
  - `user_email VARCHAR(255) REFERENCES User(email)`
  - Index on `token` for quick retrieval.

### Test Strategy

**Test Framework**: The Spring Boot project will utilize JUnit for unit tests and Mockito for mocking dependencies.

1. **Token Generation and Email Sending Tests**:
   - Verify `POST /api/v1/password-reset-request` validates email and sends a token.
   - Mock Email Service to confirm email is sent for valid user.

2. **Password Reset Validation Tests**:
   - Validate `token` and `new_password` fields in `POST /api/v1/password-reset`.
   - Confirm rejection for expired or used tokens.

3. **Edge Case Handling Tests**:
   - Ensure system doesn't send a token for non-existent emails.
   - Test expired token rejection.

### Implementation Approach

**Core Implementation Logic**

1. **UserAuthController Changes**:
   - Add methods `requestPasswordReset` and `resetPassword`.

2. **Token Generation**:
   - Implement in `AuthService`.
   - SecureRandom to generate tokens.
   - Store token and expiration in `PasswordResetToken` table.

3. **Token Validation**:
   - Validate token authenticity and expiration.
   - Successful validation leads to password hash update for users.

4. **Email Service Integration**:
   - Inject `EmailService` using Spring's Dependency Injection for sending emails.

5. **Security Considerations**:
   - Use BCrypt for password hashing in password reset implementation.

### Architectural Decision Records (ADRs)

**ADR-001: Use of PasswordResetToken Table**

- **Context**: Managing password reset token persistence and expiry.
- **Decision**: Introducing `PasswordResetToken` table to store and handle token data.
- **Rationale**: Improves lookup efficiency and expiry management.
- **Alternative**: Store tokens in-memory, rejected due to lack of persistence.

**ADR-002: Using SecureRandom for Token Generation**

- **Context**: Requirement for unique and secure token generation.
- **Decision**: Use `SecureRandom` for generating password reset tokens.
- **Rationale**: Ensures unpredictability and security of tokens.
- **Alternative**: Simple Random, rejected due to less security.

### Simplicity Gate Assessment

- **Status**: `appropriate`
  - Each API addition and data model change corresponds directly to a functional requirement (FR-001 to FR-007).
  - No unnecessary technical elements have been introduced.

### Affected Services and API Changes

- **Service**: E-commerce Platform Service
- **Affected Services**: None external; all changes contained within existing service scope.
- **API Changes**: Introduction of `POST /api/v1/password-reset-request` and `POST /api/v1/password-reset` endpoints to support secure password reset feature.

## Affected Services

- `S-001`

## API Changes

| Service | Endpoint | Method | Change |
|---------|----------|--------|--------|
| `S-001` | `/api/v1/reset-password-request` | POST | new |
| `S-001` | `/api/v1/reset-password` | POST | new |

## Open Questions / Gaps

_No gaps identified._