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