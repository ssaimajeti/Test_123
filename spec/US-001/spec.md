# User Registration with Email Verification

| | |
|---|---|
| **ID** | US-001 |
| **Feature** | F-01 — User Registration & Login |
| **Epic** | EP-001 — Secure User Registration |
| **Status** | Draft |
| **Date** | 2026-08-25 |

## Background

Part of feature *User Registration & Login*.

## Acceptance Criteria

### Story

- [ ] Given a user signs up with an email, When the email is submitted, Then an email verification link is sent.
- [ ] Given the user clicks the verification link, When the link is valid, Then the email is confirmed and the user is registered.

### Epic

- [ ] Given a new user, when they register, then their account should be verified via email link.
- [ ] Given a registered user, when they log in, then their session should be encrypted.
- [ ] Given a user who requests a password reset, when the process is completed, then a secure token is used for resetting the password.

## Proposed Solution

### Functional Specification

## S-001

### Purpose
This specification defines the functional requirements for implementing user registration with email verification in the E-commerce Platform Service to ensure user identity confirmation.

### Scope
This spec covers functionalities of the Authentication Service within the E-commerce Platform Service related to user registration and email verification.

### Non-Goals
1. OAuth or third-party authentication
2. Management of user accounts post-registration
3. Verification of non-email identifiers
4. UI/UX design details
5. Payment processing tasks
6. Product catalog management
7. Shopping cart operations
8. Integration with social media platforms
9. Mobile app functionalities
10. Notification systems beyond email verification

### Key Entities
- **User**
  - email: string
  - isVerified: boolean
  - registrationDate: datetime
- **VerificationToken**
  - token: string
  - expirationDate: datetime
  - userEmail: string

### Functional Requirements

FR-001: The Authentication Service SHALL accept a user's email and initiate registration.
FR-002: The Authentication Service MUST generate a verification token upon registration initiation.
FR-003: The Authentication Service SHALL send an email containing the verification link to the user’s registered email.
FR-004: The Authentication Service MUST ensure the verification link includes a valid token.
FR-005: The Authentication Service SHALL verify the token when a user clicks the verification link.
FR-006: The Authentication Service MUST mark the user as verified upon successful token validation.
FR-007: The Authentication Service SHALL NOT register a user if the token is invalid.
FR-008: The Authentication Service MUST reject expired verification tokens.
FR-009: The Authentication Service SHOULD allow resending verification emails upon user request.
FR-010: The Authentication Service SHALL update user records with registration completion and verification status.

### Assumptions Propagation

No assumptions identified.

### Success Criteria

SC-001: 95% of users receive the verification email within 5 minutes upon registration.
SC-002: 90% of email verification tokens are validated successfully on first attempt.

### Priority Levels

P1: FR-001, FR-003, FR-005, FR-006
P2: FR-007, FR-008, FR-009, FR-010
P3: FR-002, FR-004

### Edge Cases

EC-001: Given a user registers with an invalid email, When the email fails to validate, Then the registration is rejected.
EC-002: Given a user clicks an expired token link, When attempting verification, Then the system notifies expiration.
EC-003: Given a user clicks the verification link twice, When the link is already verified, Then the system confirms registration but does not re-mark as verified.
EC-004: Given a verification email is not received, When a resend request is made, Then a new verification email is issued.
EC-005: Given a user attempts to register with an already verified email, When submitting registration, Then the system notifies duplication.

### Independent Testability

Minimum Test Scenario:
- Preconditions: The user has provided a valid email and initiated registration. The verification email has been sent.
- User Action: The user clicks the verification link.
- Outcome: The user's email is marked verified, and registration completes without errors.

### Technical Design

## S-001

### Contracts & Interfaces

#### API Changes

1. **POST /api/v1/auth/register**: Accepts JSON body with a single attribute:
   - `email`: string (required, must be a valid email format).
   - On success, returns HTTP 202 with body: `{ "message": "Verification email sent." }`
   - On failure due to invalid email, returns HTTP 400.

2. **GET /api/v1/auth/verify**: Endpoint to verify the user email.
   - Query parameters: `token`: string (required).
   - On success, returns HTTP 200 with body: `{ "message": "Email successfully verified." }`
   - On token invalidation or expiration, returns HTTP 400 or 410 respectively.

3. **POST /api/v1/auth/resend-verification**: Accepts JSON body with attribute:
   - `email`: string (required).
   - On success, returns HTTP 200 with `{ "message": "Verification email resent." }`
   - On failure, returns HTTP 400 or 404 if the email does not exist or is already verified.

#### Data Model Changes

1. **Tables**:
   - **User** Table:
     - columns: `email` (string, PK), `isVerified` (boolean), `registrationDate` (datetime).
     - indexes: `email` as unique index.

   - **VerificationToken** Table:
     - columns: `token` (string, PK), `expirationDate` (datetime), `userEmail` (string, FK).
     - indexes: `token` as primary key.

### Test Strategy

1. **Test Case 1: Registration and Verification Process**
   - Validate `POST /api/v1/auth/register` to ensure a valid registration email is accepted and returns HTTP 202.
   - Validate `GET /api/v1/auth/verify` using a valid token returns HTTP 200.

2. **Test Case 2: Expired Token Handling**
   - Verify that `GET /api/v1/auth/verify` using an expired token returns HTTP 410.

3. **Test Case 3: Resend Verification Email**
   - Validate `POST /api/v1/auth/resend-verification` RESOLVES if the email is not verified.

4. **Test Case 4: Double Click on Verification Link**
   - Ensure `GET /api/v1/auth/verify` returns HTTP 200 on subsequent clicks after the first verification.

5. **Test Case 5: Invalid Email Registration**
   - Validate `POST /api/v1/auth/register` rejects invalid email formats and returns HTTP 400.

### Implementation Approach

#### Core Logic

1. **RegistrationService**
   - `registerUser(String email)`: Validates the email and initiates a new user registration by generating a `VerificationToken` stored in `VerificationToken` table. Triggers `EmailService` to send verification link.

2. **VerificationService**
   - `verifyEmail(String token)`: Checks the `VerificationToken` table for a valid, non-expired token. If valid, updates the `User` table setting `isVerified` to true.

3. **EmailService**
   - `sendVerificationEmail(String email, String token)`: Composes and sends out verification emails containing the verification link.

#### Architecture Decision Records (ADRs)

- **ADR-001**: Use of JWT for Verification Tokens
  - **Context**: Tokens are used to validate email verification links.
  - **Decision**: Use JWT for creating tokens as they are self-contained.
  - **Rationale**: JWT tokens are easy to maintain, and integrity is ensured.
  - **Alternative**: Custom tokens requiring database lookup each time, rejected due to increased load.

- **ADR-002**: Adoption of Spring Boot Security
  - **Context**: Authentication mechanisms within the Authentication Service.
  - **Decision**: Use Spring Boot Security for managing authentication.
  - **Rationale**: Standard within the organization, robust support.
  - **Alternative**: Implementing a custom solution, rejected for complexity.

### Simplicity Gate Assessment

- **appropriate**: All designed elements are directly serving FRs listed in the functional specification.
- ADRs ensure alignment with technological and organizational standards.

### Affected Services and API Changes

- **Service**: E-commerce Platform Service
- **Affected Endpoints**: Addition of `POST /api/v1/auth/register`, `GET /api/v1/auth/verify`, `POST /api/v1/auth/resend-verification`.

## Affected Services

- `S-001`

## API Changes

| Service | Endpoint | Method | Change |
|---------|----------|--------|--------|
| `S-001` | `/api/v1/auth/register` | POST | modify |
| `S-001` | `/api/v1/auth/verify` | POST | new |

## Open Questions / Gaps

_No gaps identified._