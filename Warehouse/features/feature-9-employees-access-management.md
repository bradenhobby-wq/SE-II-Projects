# Feature: Employees Access Management
**Feature ID:** 9
**Branch pattern:** `feature/employees-access-management`
**Status:** Draft
**Created:** 2026-10-11
**Input:** Maintain employees - add, edit and delete.

## User Stories
### US-9.1: Add Employees
**As a** Warehouse Manager
**I want to** be able to add employees
**So that** the employees list can be updated

**Priority:** P1
**Independent test:** The Warehouse Manager adds a new employee with a valid password
**Acceptance scenarios:** see ### US-9.1 under Acceptance
Criteria

### US-9.2: Update Employees
**As a** employee
**I want to** update my own information
**So that** the database is up to date

**Priority:** P1
**Independent test:** An existing employee updates their own information
**Acceptance scenarios:** see ### US-9.2 under Acceptance
Criteria

### US-9.3: Deactivate Employees
**As a** Warehouse Manager
**I want to** deactivate employees from the database
**So that** old employees do not have access anymore

**Priority:** P1
**Independent test:** Create an employee account, delete said account
**Acceptance scenarios:** see ### US-9.3 under Acceptance
Criteria

### US-9.4: Search Employees
**As a** Warehouse Manager
**I want to** search the employees
**So that** I can easily access their information

**Priority:** P2
**Independent test:** Create 20+ employees, search them by name/id
**Acceptance scenarios:** see ### US-9.4 under Acceptance
Criteria

## Requirements
### Functional Requirements
- **FR-001**: Warehouse Managers ALONE are ALLOWED TO search employees by name or id
- **FR-002**: Employees CANNOT update their role or employee id
- **FR-003**: The six roles are: 1. "Inventory Clerk" 2. "Warehouse Worker" 3. "Shipping Clerk" 4. "Driver" 5. "Warehouse Manager" 6. "Company Manager"
- **FR-004**: The Warehouse Manager enters in the information for the employees. All fields except for employee id and password are required
- **FR-005**: If the employee changes their password when editing their information, they must provide a verification code from their email
- **FR-007**: Only the fields completed in the edit form are actually saved to the object
- **FR-008**: The variable `warehouseId` is assigned automatically under creation. It is equal to the id of warehouse of the employee of the person who created this employee.
- **FR-009**: The employee will be emailed a temporary password when their account is first created. They will be taken to the forgot password page
- **FR-010**: The employee can only update their password, while the Warehouse Manager can update and see everything else

## Key Entities
- **Employee**: A worker for the warehouse who is allowed to perform certain tasks on the app
## Data Model Requirements
### `Employee` table
| Field | Type | Rules |
|-------|------|-------|
| `employeeId` | INTEGER PK | Auto-increment |
| `name` | STRING(100) | Required |
| `password` | STRING(255) | Bcrypt hash only |
| `role` | STRING(20) | Required; Only six roles in existence |
| `email` | STRING(40) | Required |
| `warehouseId` | INTEGER | Id of the warehouse in the current session |
| `active` | BOOLEAN | Default true |



## Acceptance Criteria

### US-9.1 — Add Employees
#### Scenario: Employee Successfully Added
* **Given** a Warehouse Manager has logged in and navigated to the employees page
* **When** they submit the form to add an employee
* **And** they DID specify the name, email, or role of an employee
* **Then** an employee account is created
* **And** the system responds "[Employee Name] successfully added"
#### Scenario: Not All Required Fields Filled Out
* **Given** a Warehouse Manager has logged in and navigated to the employees page
* **When** they submit the form to add an employee
* **And** they DID NOT specify either the name, email, or role of an employee
* **Then** an employee account is NOT created
* **And** the system responds "Complete the following fields: [empty fields]"
#### Scenario: Cancel Button Clicked
* **Given** a Warehouse Manager has logged in and navigated to the employees page
* **When** they are filling out the form to add an employee
* **And** they click the cancel button
* **Then** an employee account is NOT created
* **And** the UI returns to the previous screen

### US-9.2 — Update Employees
#### Scenario: Information Successfully Updated
* **Given** a Warehouse Manager has logged in and navigated to the employees page
* **When** they submit the form to edit an employee's information
* **Then** the employee account is updated
* **And** the system responds "[Employee Name] successfully updated"
#### Scenario: Verification Code Entered To Change Password
* **Given** an employee exists and changed their password
* **When** they enter the right verification code
* **And** they provide a strong password
* **Then** the API returns '200' and the password is saved
* **And** the system responds "Password successfully saved"
#### Scenario: Invalid Verification Code
* **Given** an employee exists
* **And** the employee has requested a verification code to change their password
* **When** they provide the incorrect verification code
* **Then** the API returns '400'
* **And** the system responds "Invalid verification code"
#### Scenario: Weak Password Rejected
* **Given** an employee exists and has requested to change their password
* **And** they have verified their email
* **When** they do NOT provide a strong password
* **Then** they are NOT logged in and the API returns '400'
* **And** the system responds "Password must be 15+ characters long and have one uppercase letter, lowercase letter, symbol, and number."
#### Scenario: Cancel Button Clicked
* **Given** a Warehouse Manager has logged in and navigated to the employees page
* **When** they are filling out the form to edit an employee
* **And** they click the cancel button
* **Then** the employee account is NOT updated
* **And** the UI returns to the previous screen

### US-9.3 — Deactivate Employees
#### Scenario: Employee Sucessfully Deactivated
* **Given** a Warehouse Manager has logged in and navigated to the employees page
* **When** they confirm that they want to deactivate an employee
* **Then** that employee no longer shows up on the employees page and `active` is changed to false
* **And** the System responds "[Employee Name] successfully deactivated"

### US-9.4 — Search Employees
#### Scenario: Matching Search Results Appear For Name
* **Given** a Warehouse Manager has logged in and navigated to the employees page 
* **When** the Warehouse Manager searches for an employee by `employeeId`, `name`, and/or `role`
* **Then** exact matches appear first in the search results followed by partial results
* **And** there are no more than 10 search results


# Assumptions
- [Feature 13 — Company Maintenance](feature-13-company-maintenance.md) must be built before implementing this feature.
- The employees will not be able to do anything yet. Their accounts will just exist for now.

## Edge Cases
- Empty required field → Return 400 Bad Request 
- Cross-user access → Return 404 Not Found
- Duplicate / invalid input → Return 400 Bad Request


## Data Ownership & Isolation
The user can access any object that their role is allowed to access. A role is allowed to access certain objects, but they can access any one of those objects (under their warehouse and company, of course).
| Rule | Requirement |
|------|-------------|
| **Read scope** | Filter query to only return data when `req.user.employee.role` equals `Warehouse Manager` or `Company Manager` |
| **Write scope** | Allow update/delete only when `req.user.employee.role` equals `Warehouse Manager` |
| **Create scope** | New `Employee` objects can only be created by a user whose `req.user.employee.role` equals `Warehouse Manager` |
| **Cross-user access** | A resource that is not accessible by a `Warehouse Manager` → `404` (not `403`) |
| **UI scope** | UI shows only data returned for the signed-in user |
| **Implementation** | Shared helper in `app/authorization/` — do not duplicate scope in every
controller |



## API Requirements
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/employees/:employeeId` | Yes | Retrieve all employees matching search query |
| `PUT` | `/warehouse/employees/:employeeId` | Yes | Edit an existing Employee |
| `POST` | `/warehouse/employees/:employeeId` | Yes | Create an employee |
**Create request body:**
```json
{
  "name": "Billy Bob",
  "role": "Shipping Clerk",
  "email": "real.person@realcompany.com",
  "warehouseId": 1
}
```

Success response ( 200 / 201 ):
```json
{
  "name": "Billy Bob",
  "role": "Shipping Clerk",
  "email": "real.person@realcompany.com",
  "warehouseId": 1
}
```

Error response: 
* 400 Bad Request (Weak Password):
  { "message": "Password must be at least 15 characters long and have one number, uppercase letter, lowercase letter, and special symbol." }
* 400 Bad Request (Empty Required Fields):
  { "message": "Required fields are not filled out by user" }

Not found / not owned: 404 (do not use 403 )


## Screen Requirements
### View: Employee List — route name `/app/employees`
- **Heading / Purpose:** "Employees Overview" - displays all matching Employees.
- **Primary Action:** **Add New Employee** `add` - opens the creation dialog/form
- **Fields & Controls:**
    - Search input with `aria-label="Search Employees"`
    - Table/Grid displaying `name`, `email`, and `role`
    - Item row actions: **Edit** (`aria-label="Edit Employee"`), **Deactivate** (`aria-label="Deactivate Employee"`)
- **Empty state:** "No Employees found. Click 'Add New Employee' to get started."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load Employees. Please refresh." on network or server failure.
**App chrome:**
- Adds a link for "Employees" to the main menu


### View: Create/Edit Employees - route `/app/employees/[new|id]`

- **Heading / Purpose:** "Create/Edit Employees" - allows Warehouse Managers to specify properties for an Employee. This page is for `Employees` with the role of `Warehouse Manager`.
- **Primary action** **"Save Employee"** `save` - validates inputs and submits `POST`/`PUT` payload.
- **Fields & Controls:**
    - Input field: `name` (required, text) with `aria-label="Name"`
    - Input field: `role` (required, text) with `aria-label="Role"`
    - Input field: `email` (required, text) with `aria-label="Email"`
    - Checkbox: `active` (optional, boolean, defaults to checked) with `aria-label="Active"`
    - Secondary action: **"Cancel"** button - routes back to `/app/employees`
- **Empty State:** N/A (blank form for creation and loaded form for editing)
- **Loading / error:**
    - Field error messages for invalid input; `v-alert type="error">` at top of page with message "Invalid input in [Field_Name]"
    - Error messages for empty input in required fields; `v-alert type="error">` at top of page with message "Must fill out [Field_Name]"

### View: Verify Email - route `/app/employees/VerifyEmail`

- **Heading / Purpose:** "Enter Email" - Employee is entering the email of the account that they want to change the password of.
- **Primary action** **"Verify Email"** `verify` - changes display on the page to enter verification code.
- **Fields & Controls:**
    - Input field: `email` (required, text) with `aria-label="Enter Email"`
    - Secondary action: **"Cancel"** button - routes back to `/app/login`
- **Empty State:** N/A (blank form for creation and loaded form for editing)
- **Loading / error:**
    - Field error messages for entering an email that doesn't exist; `v-alert type="error">` at top of page with message "Invalid email"

### View: Verify Email - route `/app/employees/VerifyEmail[verify]`
- **Heading / Purpose:** "Verify Email" - Employee is verifying they have access to that email.
- **Primary action** **"Enter"** `enter` - changes display on the page to change password if the verification code is correct.
- **Fields & Controls:**
    - Input field: `verificationCode` (required, text) with `aria-label="Verification code"`
    - Secondary action: **"Cancel"** button - routes back to `/app/login`
- **Empty State:** N/A (blank form for creation and loaded form for editing)
- **Loading / error:**
    - Field error messages for an invalid verification code; `v-alert type="error">` at top of page with message "Invalid verification code"

### View: Verify Email - route `/app/employees/VerifyEmail[change]`
- **Heading / Purpose:** "Change Password" - Employee is changing their password after they verified their email.
- **Primary action** **"Save"** `save` - validates inputs and submits `POST`/`PUT` payload.
- **Fields & Controls:**
    - Input field: `password` (required, text) with `aria-label="Enter New Password"`
    - Secondary action: **"Cancel"** button - routes back to `/app/login`
- **Empty State:** N/A (blank form for creation and loaded form for editing)
- **Loading / error:**
    - Field error messages for a weak password; `v-alert type="error">` at top of page with message "Password must be at least 15 characters long and have one number, uppercase letter, lowercase letter, and special symbol."


## Definition of Done
* [ ] Backend and frontend implemented per this spec (**FR-00N** satisfied)
* [ ] **Success Criteria (SC-00N)** met
* [ ] All mapped tests pass (`npm test`)
* [ ] Test Coverage Map complete
* [ ] `features/reference/data-model.md` updated (if schema changed)
* [ ] `features/reference/api.md` updated (if API changed)
* [ ] `features/reference/behavior.md` updated (if product rules changed)


## Out of Scope
* Password reset
* Requiring an employee account to access sensitive information ([Feature 11](./feature-11-user-authentication-and-verification.md))