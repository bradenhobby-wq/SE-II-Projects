# Feature: Customers Management
**Feature ID:** 7
**Branch pattern:** `feature/customers-mangement`
**Status:** Draft
**Created:** 2026-10-08
**Input:** Maintain customers: add, update, deactivate customers
**Depends on:** [Feature 11 — User Authentication & Verification](feature-11-user-authentication-and-verification.md)

## User Stories
### US-7.1: Add Customers
**As a** shipping clerk or warehouse manager
**I want to** be able to add frequent customers
**So that** customers can create their account and easily order from us

**Priority:** P1
**Independent test:** Add a customer, verify they got an email to the account creation form
**Acceptance scenarios:** see ### US-7.1 under Acceptance
Criteria

### US-7.2: Create Customer Account
**As a** customer who received their account creation email
**I want to** be able to create my account
**So that** I can easily order from this warehouse

**Priority:** P1
**Independent test:** Fill out the login form in the email
**Acceptance scenarios:** see ### US-7.2 under Acceptance
Criteria

### US-7.3: Edit Customers
**As a** shipping clerk or warehouse manager
**I want to** be able to edit customers
**So that** customer information stays updated

**Priority:** P1
**Independent test:** Edit a customer, save changes, verify it saved correctly
**Acceptance scenarios:** see ### US-7.3 under Acceptance
Criteria

## US-7.4: Deactivate Customers
**As a** shipping clerk or warehouse manager
**I want to** be able to deactivate customers
**So that** customers who no longer order from us don't clutter our search results

**Priority:** P1
**Independent test:** Deactivate a customer object, verify it doesn't appear on the search results
**Acceptance scenarios:** see ### US-7.4 under Acceptance
Criteria

## US-7.5: Search Customers
**As a** shipping clerk, warehouse manager, or company manager
**I want to** be able to search customers
**So that** I can find information about our clients easily

**Priority:** P2
**Independent test:** Search for a customer using their name or ID
**Acceptance scenarios:** see ### US-7.5 under Acceptance
Criteria

## Requirements
### Functional Requirements
- **FR-001**: System MUST only allow shipping clerks and warehouse managers to edit, update, or deactivate customers. A company manager may view and search customers. 
- **FR-002**: A name, address, email, and id is required to create a `Customer`
- **FR-003**: Only the fields completed in the edit form are actually saved to the object
- **FR-004**: The password must have at least one special character, one lower case letter, one upper case letter, and one number. It must also be 15+ characters long
- **FR-005**: Only the fields completed in the edit form are actually saved to the object
- **FR-006**: Only active objects are displayed in the UI
- **FR-007**: The shipping clerk and warehouse manager cannot edit the customer's password, but they can edit the other information
- **FR-008**: A strong password will automatically be assigned to the customer as a temporary password, but the customer will be prompted to change their password when they click the link in the email.

## Key Entities
- **Customer**: Someone who orders shipments from the warehouse
## Data Model Requirements
### `Customer` table
| Field | Type | Rules |
|-------|------|-------|
| `address` | STRING(50) | Required |
| `name` | STRING(50) | Required |
| `email` | STRING(50) | Required |
| `id` | INTEGER PK | Required; auto-incremented |
| `password` | STRING(255) | Required; bcrypt hash only |
| `active` | BOOLEAN | Default true |

## Acceptance Criteria
### US-7.1 — Add Customers
#### Scenario: Account Creation Email Successfully Sent
* **Given** a shipping clerk is logged in and has navigated to the "Customers" page
* **When** the shipping clerk types in the customer's email in the "Add Customer" form
* **And** the customer clicks "Add Customer"
* **Then** the customer receives an email that allows them to set their password

### US-7.2 — Create Customer Account
#### Scenario: Customer Successfully Created
* **Given** a customer has navigated to the account creation form in their email
* **When** the customer fills out all of the fields in the form to create a `Customer`
* **And** the customer clicks "Save"
* **Then** a `Customer` is created
#### Scenario: Invalid Password
* **Given** a customer has navigated to the account creation form in their email
* **When** the customer fills out an invalid password in the "Create a Customer" form
* **And** the customer clicks "Save"
* **Then** the system does not create a customer
* **And** the customer is told the password requirements of the system
#### Scenario: Not All Fields Completed
* **Given** a customer has navigated to the account creation form in their email
* **When** the customer does NOT fill out all of the fields in the "Create a Customer" form
* **And** the customer clicks "Save"
* **Then** the system does not create a customer
* **And** the customer is told that they have to fill out all of the required fields
#### Scenario: Customer Cancels Form
* **Given** a customer has navigated to the account creation form in their email
* **And** the customer has started filling out a "Create a Customer" form
* **When** the customer clicks "Cancel"
* **Then** the UI returns to the previous screen

### US-7.3 — Edit Customers
#### Scenario: Edits Successfully Saved
* **Given** a shipping clerk has logged in and filled out a "Edit Customer" form
* **When** they click "Save"
* **Then** all changes made are saved to the `Customer` object
#### Scenario: Edits Cancelled
* **Given** a shipping clerk has logged in and started a "Edit Customer" form
* **When** they click "Cancel"
* **Then** the UI returns to the previous screen

### US-7.4 — Deactivate Customers
#### Scenario: Customer Successfully Deactivated
* **Given** a shipping clerk has logged in
* **When** they click "Deactivate" next to a `Customer` object
* **Then** `Customer.active` is changed to "false"
* **And** that `Customer` object no longer appears on the Customer page

### US-7.5 — Search Customers
#### Scenario: Relevant Search Results
* **Given** a shipping clerk has logged in
* **When** they search for a `Customer` using the "<identifier>" attribute
* **Then** exact matches appear first in the search results followed by partial matches
* **And** there are no more than 5 search results


Attributes
      | identifier |
      | name       |
      | id         |
      | address    |


# Assumptions
- [Feature 11 — User Authentication and Verification](feature-11-user-authentication-and-verification.md) must be built before implementing this feature.
- The customer will not be able to order yet. In this feature, the customer account will be shown an empty page just to test that the authorization works.

## Edge Cases
- Empty required field → Return 400 Bad Request 
- Cross-user access → Return 404 Not Found
- Duplicate / invalid input → Return 400 Bad Request


## Data Ownership & Isolation
The user can access any object that their role is allowed to access. A role is allowed to access certain objects, but they can access any one of those objects (under their warehouse and company, of course).
| Rule | Requirement |
|------|-------------|
| **Read scope** | Filter query to only return data when `req.user.employee.role` equals `Shipping Clerk`, `Company Manager`, or `Warehouse Manager` |
| **Write scope** | Allow update/delete only when `req.user.employee.role` equals `Shipping Clerk` or `Warehouse Manager` |
| **Create scope** | New `Customer` objects can only be created by a user whose `req.user.employee.role` equals `Shipping Clerk` or `Warehouse Manager` |
| **Cross-user access** | A resource that is not accessible by a `Shipping Clerk` or `Warehouse Manager` → `404` (not `403`) |
| **UI scope** | UI shows only data returned for the signed-in user |
| **Implementation** | Shared helper in `app/authorization/` — do not duplicate scope in every
controller |



## API Requirements
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/customers/:id` | Yes | Retrieve all Customers matching search query |
| `PUT` | `/warehouse/customers/:id` | Yes | Edit an existing Customer |
| `POST` | `/warehouse/customers/:id` | Yes | Create a Customer |
**Create request body:**
```json
{
  "address": "Someplace I'm Sure",
  "name": "Jeff",
  "email": "totallyReal@gmail.com",
}
```

Success response ( 200 / 201 ):
```json
{
  "address": "Someplace I'm Sure",
  "name": "Jeff",
  "email": "totallyReal@gmail.com",
}
```

Error response: 
* 400 Bad Request (Weak Password):
  { "message": "Password must be at least 15 characters long and have one number, uppercase letter, lowercase letter, and special symbol." }
* 400 Bad Request (Empty Required Fields):
  { "message": "Required fields are not filled out by user" }

Not found / not owned: 404 (do not use 403 )


## Screen Requirements
### View: Customer List — route name `/app/customer`
- **Heading / Purpose:** "Customer Overview" - displays all matching Customers.
- **Primary Action:** **Add New Customer** `add` - opens the creation dialog/form
- **Fields & Controls:**
    - Search input with `aria-label="Search Customers"`
    - Table/Grid displaying `address`, `name`, and `email`
    - Item row actions: **Edit** (`aria-label="Edit Customer"`), **Deactivate** (`aria-label="Deactivate Customer"`)
- **Empty state:** "No Customers found. Click 'Add New Customer' to get started."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load Customers. Please refresh." on network or server failure.
**App chrome:**
- Adds a link for "Customers" to the main menu


### View: Edit Customer - route `/app/customers/:id`

- **Heading / Purpose:** "Edit Customer" - allows users to specify properties for a Customer.
- **Primary action** **"Save Customer"** `save` - validates inputs and submits `POST`/`PUT` payload.
- **Fields & Controls:**
    - Input field: `address` (required, text) with `aria-label="Address"`
    - Input field: `name` (required, text) with `aria-label="Name"`
    - Input field: `email` (required, text) with `aria-label="Email"`
    - Checkbox: `active` (optional, boolean, defaults to checked) with `aria-label="Active"`
    - Secondary action: **"Cancel"** button - routes back to `/app/customers`
- **Empty State:** N/A (blank form for creation and loaded form for editing)
- **Loading / error:**
    - Field error messages for invalid input; `v-alert type="error">` at top of page with message "Invalid input in [Field_Name]"
    - Error messages for empty input in required fields; `v-alert type="error">` at top of page with message "Must fill out [Field_Name]"

### View: Create Customer - route `/app/customers/new`

- **Heading / Purpose:** "Create Customer" - allows users to specify properties for a Customer.
- **Primary action** **"Save Customer"** `save` - validates inputs and submits `POST`/`PUT` payload.
- **Fields & Controls:**
    - Input field: `address` (required, text) with `aria-label="Address"`
    - Input field: `name` (required, text) with `aria-label="Name"`
    - Input field: `email` (required, text) with `aria-label="Email"`
    - Checkbox: `active` (optional, boolean, defaults to checked) with `aria-label="Active"`
    - Secondary action: **"Cancel"** button - routes back to `/app/customers`
- **Empty State:** N/A (blank form for creation and loaded form for editing)
- **Loading / error:**
    - Field error messages for invalid input; `v-alert type="error">` at top of page with message "Invalid input in [Field_Name]"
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
* Customer orders ([Feature 8](./feature-8-customer-orders-management.md))