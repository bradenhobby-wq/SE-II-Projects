# Feature: User Authentication and Verification
**Feature ID:** 11
**Branch pattern:** `feature/user-authentication-and-verification`
**Status:** Draft
**Created:** 2026-10-12
**Input:** Control access to the POS by account and role; support log in and log out; maintain employee passwords.
**Depends on:** [Feature 9 — Employees Access Management](feature-9-employees-access-management.md)

## User Stories

### US-11.1: Employee Able To Log In
**As a** employee
**I want to** be able to log into the app
**So that** I can do my job

**Priority:** P1
**Independent test:** Have an employee log onto the app
**Acceptance scenarios:** see ### US-11.1 under Acceptance
Criteria

### US-11.2: Employee Can Access Correct Pages
**As a** employee
**I want to** be able to access the page corresponding to my role
**So that** I can use the services I need for my job

**Priority:** P1
**Independent test:** Have every type of employee navigate to their page
**Acceptance scenarios:** see ### US-11.2 under Acceptance
Criteria

### US-11.3: Employee Able To Log Out
**As a** employee
**I want to** be able to log out of the app
**So that** someone can't access my account on the device I was using

**Priority:** P1
**Independent test:** Have an employee log in and log out
**Acceptance scenarios:** see ### US-11.3 under Acceptance
Criteria

### US-11.4: Employee Logged Out After Inactivity
**As a** employee
**I want to** be logged out after I am not active for a while
**So that** I don't accidently leave the account open for malicious users

**Priority:** P2
**Independent test:** An employee logs in, stops being active for the time listed in FR-001, and the system logs the user out after a warning
**Acceptance scenarios:** see ### US-11.4 under Acceptance
Criteria

## Requirements
### Functional Requirements
- **FR-001**: When `currentTime` is four hours [NEED CONFIRMATION ON MAX INACTIVE TIME] greater than `lastLogonTime`, ask the user if they are logged in. If the user does not respond in 10 seconds, delete the user object.
- **FR-002**: System MUST create a user when an employee successfully logs in
- **FR-003**: System MUST update `currentTime` every second
- **FR-004**: When the user does not have a active app on an active device, `active` becomes false. I.e., when the laptop is closed or the app is clicked off of, `active` becomes false.
- **FR-005**: When `active` is false, set `lastLogonTime` to `currentTime`
- **FR-006**: If no user exists in the current session, the system shows the login screen.
- **FR-007**: The "Warehouse Manager," "Shipping Clerk," "Inventory Clerk," "Warehouse Worker," and "Driver" pages should be empty and deleted after this feature is programmed. The pages only exist to make sure the verification is functional
- **FR-008**: Pages accessible by a certain role MUST only be viewable by that role. It is not enough for other roles to not be able to go to that page, it should not appear on their side at all
- **FR-009**: The "Warehouse Manager" page is only accessible by an `Employee` with the `Employee.role` "Warehouse Manager"
- **FR-010**: The "Shipping Clerk" page is only accessible by an `Employee` with the `Employee.role` "Shipping Clerk"
- **FR-011**: The "Inventory Clerk" page is only accessible by an `Employee` with the `Employee.role` "Inventory Clerk"
- **FR-012**: The "Warehouse Worker" page is only accessible by an `Employee` with the `Employee.role` "Warehouse Worker"
- **FR-013**: The "Driver" page is only accessible by an `Employee` with the `Employee.role` "Driver"
- **FR-014**: The "Company" page is only accessible by an `Employee` with the `Employee.role` "Company Manager"
- **FR-015**: The "Customer" page is only accessible by a `Customer`
- **FR-016**: Each dummy page will have a list of `TestingObject` objects. Each page will be able to add, edit, and view the list of `TestingObject`. These objects have no purpose other than testing that the results are saved to the pages. Plus, they provide non-sensitive data for offensive penetration testing.
- **FR-017**: The password MUST have one uppercase letter, one lowercase letter, one special character, one number, and at least fifteen total characters. If the password doesn't have this, the system MUST NOT let the employee create their password
- **FR-018**: The employee must enter a verification code from their email to first create their password
- **FR-019**: Company Managers do not have the same access as Warehouse Warehouse Managers. Company Managers only have access to their Warehouses
- **FR-020**: A `Customer` is only given access to the Customer Orders page and no analytics.
- **FR-021**: To deactivate a `TestingObject`, change `active` to false
- **FR-022**: `finishingOrder` and `orderId` do not have any purpose currently. Just ensure that the program can change them easily. They will be set in Feature 15, Customer Self Service Ordering.

## Key Entities
- **User**: A temporary object to keep track of an employee's current session.
## Data Model Requirements
### `CustomerUser` table
| Field | Type | Rules |
|-------|------|-------|
| `customer` | CUSTOMER | Required |
| `lastLogonTime` | STRING(200) | Required |
| `currentTime` | STRING(200) | Required |
| `userId` | INTEGER PK | Auto-increment |
| `finishingOrder` | BOOLEAN | Required; default false |
| `orderId` | INTEGER | Not required |
| `active` | BOOLEAN | Default true |


### `EmployeeUser` table
| Field | Type | Rules |
|-------|------|-------|
| `employee` | EMPLOYEE | Required |
| `lastLogonTime` | STRING(200) | Required |
| `currentTime` | STRING(200) | Required |
| `userId` | INTEGER PK | Auto-increment |
| `active` | BOOLEAN | Default true |

### `TestingObject` table
| Field | Type | Rules |
|-------|------|-------|
| `name` | STRING(50) | Required |
| `Description` | STRING(100) | Required |
| `id` | INTEGER PK | Auto-increment |

## Acceptance Criteria

### US-11.1 — Employee Able To Log In
#### Scenario: Password Created On First Log In
* **Given** an employee exists and hasn't created a password
* **When** they first log in
* **Then** they have to go through the "Change Password" process outlined in Feature 9 before they log in
#### Scenario: User Created On First Log In
* **Given** an employee exists
* **When** they log in
* **Then** a new user is created with the correct employee
#### Scenario: Log In Successful
* **Given** an employee exists who already created a password
* **When** they log in with the correct password
* **Then** the API returns '200' and the employee see their dashboard
#### Scenario: Invalid Credentials Rejected
* **Given** an employee exists who already created a password
* **When** they log in with the INCORRECT password
* **Then** the API returns '400'
* **And** the system responds "Invalid username or password"

### US-11.2 — Employee Can Access Correct Pages
#### Scenario: Correct Pages Shown
* **Given** an employee exists
* **When** they log into their account
* **Then** the pages they need to access are shown
* **And** pages they are NOT ALLOWED to access are NOT SHOWN
#### Scenario: User Can Navigate to Proper Pages
* **Given** an employee is logged in
* **When** they click on a page in their dashboard
* **Then** the API returns '200' and they can see the page contents


### US-11.3 — Employee Able To Log Out
#### Scenario: User Logs Out
* **Given** an employee is logged in
* **When** they click the button to log out
* **And** they click "Yes" in response to the "Are you sure you want to log out?" pop up
* **Then** they are logged out of their account
* **And** their current user object is deleted
#### Scenario: User Cancels Log Out
* **Given** an employee is logged in
* **When** they click the button to log out
* **And** they click "No" in response to the "Are you sure you want to log out?" popup
* **Then** they are NOT logged out of their account

### US-11.4 — Employee Logged Out After Inactivity
#### Scenario: System Asks User If They Are Active
* **Given** an employee is logged in but not active
* **When** they have been inactive for at least four hours
* **Then** the system asks them "Are you still active?"
#### Scenario: System Kicks User Out After Inactivity
* **Given** an employee has logged in and been inactive for four hours
* **And** the system asks if they are active
* **When** they do not respond within 10 seconds
* **Then** they are logged out of their account
* **And** their current user object is deleted
#### Scenario: User Is Still Active
* **Given** an employee has logged in and been inactive for four hours
* **And** the system asks if they are active
* **When** they click "Yes" within 10 seconds
* **Then** they are NOT logged out of their account


# Assumptions
- [Feature 7 — Customers Management](feature-7-customers-management.md) and [Feature 9 — Employees Access Management](feature-9-employees-access-management.md) must be built before implementing this feature.
- Users will be able to login, change their password, and only have access to what their role is allowed. However, no actual functions will be built besides the barebones test screens.

## Edge Cases
- Empty required field → Return 400 Bad Request 
- Cross-user access → Return 404 Not Found
- Duplicate / invalid input → Return 400 Bad Request


## Data Ownership & Isolation
The user can access any object that their role is allowed to access. A role is allowed to access certain objects, but they can access any one of those objects (under their warehouse and company, of course).
| Rule | Requirement |
|------|-------------|
| **Read scope** | Filter query to only return data when `req.user.role` for that page equals `user.role` (user being an `EmployeeUser` or `CustomerUser`) |
| **Write scope** | Allow update/delete only when `req.user.role` for that page equals `user.role` | 
| **Create scope** | New objects can only be created by a user when `req.user.role` equals `user.role` |
| **Cross-user access** | A resource that is not accessible by the current `user.role` → `404` (not `403`) |
| **UI scope** | UI shows only data returned for the signed-in user |
| **Implementation** | Shared helper in `app/authorization/` — do not duplicate scope in every
controller |



## API Requirements
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/temporary/ShippingClerk/:id` | Yes | Retrieve all `TestingObject` objects matching search query |
| `PUT` | `/warehouse/temporary/ShippingClerk/:id` | Yes | Edit an existing `TestingObject` object |
| `POST` | `/warehouse/temporary/ShippingClerk/:id` | Yes | Create a `TestingObject` object |

| `GET` | `/warehouse/temporary/InventoryClerk/:id` | Yes | Retrieve all `TestingObject` objects matching search query |
| `PUT` | `/warehouse/temporary/InventoryClerk/:id` | Yes | Edit an existing `TestingObject` object |
| `POST` | `/warehouse/temporary/InventoryClerk/:id` | Yes | Create a `TestingObject` object |

| `GET` | `/warehouse/temporary/WarehouseWorker/:id` | Yes | Retrieve all `TestingObject` objects matching search query |
| `PUT` | `/warehouse/temporary/WarehouseWorker/:id` | Yes | Edit an existing `TestingObject` object |
| `POST` | `/warehouse/temporary/WarehouseWorker/:id` | Yes | Create a `TestingObject` object |

| `GET` | `/warehouse/temporary/driver/:id` | Yes | Retrieve all `TestingObject` objects matching search query |
| `PUT` | `/warehouse/temporary/driver/:id` | Yes | Edit an existing `TestingObject` object |
| `POST` | `/warehouse/temporary/driver/:id` | Yes | Create a `TestingObject` object |

| `GET` | `/warehouse/temporary/CompanyWarehouse Manager/:id` | Yes | Retrieve all `TestingObject` objects matching search query |
| `PUT` | `/warehouse/temporary/CompanyWarehouse Manager/:id` | Yes | Edit an existing `Testing` object |
| `POST` | `/warehouse/temporary/CompanyWarehouse Manager/:id` | Yes | Create a `TestingObject` |

| `GET` | `/warehouse/temporary/Warehouse Manager/:id` | Yes | Retrieve all `Testing` objects matching search query |
| `PUT` | `/warehouse/temporary/Warehouse Manager/:id` | Yes | Edit an existing `Testing` object |
| `POST` | `/warehouse/temporary/Warehouse Manager/:id` | Yes | Create a `TestingObject` |

| `GET` | `/warehouse/temporary/Customer/:id` | Yes | Retrieve all `Testing` objects matching search query |
| `PUT` | `/warehouse/temporary/Customer/:id` | Yes | Edit an existing `Testing` object |
| `POST` | `/warehouse/temporary/Customer/:id` | Yes | Create a `TestingObject` |

**Create request body:**
```json
{
  "name": "GTA 6",
  "description": "So it's not stuck in perpetual development?",
}
```

Success response ( 200 / 201 ):
```json
{
  "name": "GTA 6",
  "description": "So it's not stuck in perpetual development?",
}
```

Error response: 
* 400 Bad Request (Empty Required Fields):
  { "message": "Required fields are not filled out by user" }

Not found / not owned: 404 (do not use 403 )


## Screen Requirements
### View: Testing Objects List — route name `/app/Testing[Role Name]`
- **Heading / Purpose:** "Testing Objects Overview for [Role Name]" - displays all matching Testing Objects.
- **Primary Action:** **Add New Testing Object** `add` - opens the creation dialog/form
- **Fields & Controls:**
    - Search input with `aria-label="Search Testing Objects"`
    - Table/Grid displaying `name` and `description`
    - Item row actions: **Edit** (`aria-label="Edit Testing Object"`), **Deactivate** (`aria-label="Deactivate Testing Object"`)
- **Empty state:** "No Testing Objects found. Click 'Add New Testing Objects' to get started."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load Testing Objects. Please refresh." on network or server failure.
**App chrome:**
- Does not add any links to this page on the MenuBar. This page is only meant for testing. Delete this page following the implementation of this feature.


### View: Create/Edit Testing Objects - route `/app/Testing[Role Name]/[new|id]`

- **Heading / Purpose:** "Create/Edit Testing Objects" - allows users to specify properties for a Testing Object.
- **Primary action** **"Save Testing Object"** `save` - validates inputs and submits `POST`/`PUT` payload.
- **Fields & Controls:**
    - Input field: `name` (required, text) with `aria-label="Name"`
    - Input field: `description` (required, text) with `aria-label="Description"`
    - Secondary action: **"Cancel"** button - routes back to `/app/Testing[Role Name]`
- **Empty State:** N/A (blank form for creation and loaded form for editing)
- **Loading / error:**
    - Error messages for empty input in required fields; `v-alert type="error">` at top of page with message "Must fill out [Field_Name]"



## Definition of Done
* [ ] Backend and frontend implemented per this spec (**FR-00N** satisfied)
* [ ] **Success Criteria (SC-00N)** met
* [ ] All mapped tests pass (`npm test`)
* [ ] Test Coverage Map complete
* [ ] `features/reference/data-model.md` updated (if schema changed)
* [ ] `features/reference/api.md` updated (if API changed)
* [ ] `features/reference/behavior.md` updated (if product rules changed)


## Out of Scope
* Password reset, password keys, third-party authentication codes
* Automatic analysis of user activity to discover compromised accounts