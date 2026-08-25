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