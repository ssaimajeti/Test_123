## S-001

### Contracts & Interfaces

#### API Contracts

**Endpoint: GET /api/v1/categories**
- **Description**: Retrieves all top-level product categories.
- **Response**: 
  - Status 200: Array of categories with fields `id`, `name`.
  - Status 500: Error message "Unable to retrieve categories."

**Endpoint: GET /api/v1/categories/{categoryId}/subcategories**
- **Description**: Retrieves subcategories of a specific category.
- **Path Parameters**: 
  - `categoryId` (String) - identifier of the parent category.
- **Response**:
  - Status 200: Array of subcategories with fields `id`, `name`.
  - Status 404: Error message "Category not found."
  - Status 500: Error message "Unable to retrieve subcategories."

**Endpoint: GET /api/v1/categories/{categoryId}/products**
- **Description**: Retrieves products associated with a specific category or subcategory.
- **Path Parameters**: 
  - `categoryId` (String) - identifier of the category.
- **Response**:
  - Status 200: Array of products with fields `id`, `name`.
  - Status 404: Error message "Category not found."
  - Status 500: Error message "Unable to retrieve products."

### Test Strategy

Tests SHALL be implemented using JUnit and Mockito for unit tests, and Spring Boot's test utilities for integration tests.

#### Test Cases

1. **Test: Retrieve Top-Level Categories**
   - **Validates**: API responses of `/api/v1/categories`.
   - **Criteria**: Ensure a 200 status code and response structure.

2. **Test: Retrieve Subcategories**
   - **Validates**: API responses of `/api/v1/categories/{categoryId}/subcategories`.
   - **Criteria**: Validate against category existence, ensuring appropriate status codes 200 or 404.

3. **Test: Retrieve Products for Category**
   - **Validates**: API responses of `/api/v1/categories/{categoryId}/products`.
   - **Criteria**: Response should be in expected format with status 200 or 404.

4. **Edge Cases Testing**
   - **Criteria**: No products (EC-001), corrupted data (EC-002), non-existent subcategory (EC-003), network error retrials (EC-004).

### Implementation Approach

#### Data Model Changes

**Table: categories**
- Columns:
  - `id` VARCHAR(255) PRIMARY KEY
  - `name` VARCHAR(255) NOT NULL
  - `parentCategoryId` VARCHAR(255) REFERENCES categories(id)

**Table: products**
- Columns:
  - `id` VARCHAR(255) PRIMARY KEY
  - `name` VARCHAR(255) NOT NULL
  - `categoryId` VARCHAR(255) REFERENCES categories(id)

Indexes SHALL be added on `categoryId` columns in both tables to optimize retrieval operations.

#### Core Implementation Logic

- **Class: CategoryController**
  - **Methods**:
    - `List<Category> getAllCategories()`: Handles `GET /api/v1/categories`.
    - `List<Category> getSubcategories(String categoryId)`: Handles `GET /api/v1/categories/{categoryId}/subcategories`.
    - `List<Product> getProducts(String categoryId)`: Handles `GET /api/v1/categories/{categoryId}/products`.

- **Class: CategoryService**
  - **Methods**:
    - `List<Category> fetchAllCategories()`
    - `List<Category> fetchSubcategories(String categoryId)`. Handles retrieval and validation of specified categories.

#### Inter-Service Calls and Async Patterns

No inter-service calls or asynchronous patterns SHALL be used in this implementation, as the scope primarily concerns data retrieval within a single service context.

### Architectural Decision Records (ADRs)

- **ADR-001: Use Standard Spring Boot Architecture**
  - **Context**: The application is built on Spring Boot; maintain consistency.
  - **Decision**: Utilize Spring Boot’s existing MVC framework.
  - **Rationale**: Familiarity, rapid development, and reduced complexity.
  - **Alternative**: Custom framework -- rejected due to increased complexity.

### Simplicity Gate Assessment

**Result**: Appropriate
- Every implemented technical element serves at least one specific functional requirement from FR-001 to FR-005.