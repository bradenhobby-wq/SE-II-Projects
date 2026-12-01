# Feature: Merchandise Management
**Feature ID:** 10
**Branch pattern:** `feature/merchandise-management`
**Status:** Draft
**Created:** 2026-10-12
**Input:** The warehouse system maintains merchandise - add, update, delete. Only the warehouse system needs to do this. Any UI created in this feature is solely meant to test that the system can receive user input to maintain merchandise.

## User Stories
### US-10.1: Add Merchandise
**As a** warehouse system
**I want to** add merchandise object on the user's request
**So that** new merchandise can be recorded

**Priority:** P1
**Independent test:** The system creates new merchandise based on user input
**Acceptance scenarios:** see ### US-10.1 under Acceptance
Criteria

### US-10.2: Update Merchandise
**As a** warehouse system
**I want to** update the merchandise attributes
**So that** the merchandise is up to date

**Priority:** P1
**Independent test:** System edits existing merchandise based on user input
**Acceptance scenarios:** see ### US-10.2 under Acceptance
Criteria

### US-10.3: Delete Merchandise
**As a** warehouse system
**I want to** delete merchandise from the database
**So that** old merchandise objects don't take up valuable memory

**Priority:** P1
**Independent test:** Delete existing merchandise
**Acceptance scenarios:** see ### US-10.3 under Acceptance
Criteria

## Requirements
### Functional Requirements
- **FR-001**: System MUST receive the upc when creating `Merchandise.` This id will be used to retrieve the `UPC` and `Product` object
- **FR-002**: `price` and `totalPrice` must be stored rounded to two decimal places.
- **FR-003**: `totalQty` equals `cases` * `qtyPerCase`
- **FR-004**: `totalPrice` equals `price` * `totalQty`
- **FR-005**: Only the id for the product, `price`, `cases`, and `qtyPerCase` must be passed on to initialize `Merchandise.`
- **FR-006**: During the testing phase, only a `manager` is able to create merchandise
- **FR-007**: The "merchandise" page will be deleted immediately after testing
- **FR-008**: Only the fields completed in the edit form are actually saved to the object

## Key Entities
- **Merchandise**: The simplest unit of an order. It describes how many of a product is ordered at what cost.
## Data Model Requirements
### `Merchandise` table
| Field | Type | Rules |
|-------|------|-------|
| `upc` | STRING(30) | Required |
| `price` | DOUBLE | Required |
| `totalPrice` | DOUBLE | Required, calculated with the formula listed in FR-004 |
| `cases` | INTEGER | Required |
| `qtyPerCase` | INTEGER | Required |
| `totalQty` | INTEGER | Required, calculated with the formula listed in FR-003 |
| `id` | INTEGER PK | Auto-increment |
| `active` | BOOLEAN | Default true |

## Acceptance Criteria

### US-10.1 — Add Merchandise
#### Scenario: Merchandise Successfully Added
* **Given** a manager has logged in and navigated to the merchandise page
* **When** they submit the form to add merchandise
* **And** they fill out the  product id, price, number of cases, and quantity per case fields
* **Then** a merchandise object is created
* **And** the system responds "[Product Name] merchandise successfully added"
#### Scenario: Not All Required Fields Filled Out
* **Given** a manager has logged in and navigated to the merchandise page
* **When** they submit the form to add merchandise
* **And** they DID NOT fill out the  product id, price, number of cases, and quantity per case fields
* **Then** a merchandise object is NOT created
* **And** the system responds "Complete the following fields: [empty fields]"
#### Scenario: Cancel Button Clicked
* **Given** a manager has logged in and navigated to the merchandise page
* **When** they are filling out the form to add a merchandise object
* **And** they click the cancel button
* **Then** the merchandise is NOT created
* **And** the UI returns to the previous screen

### US-10.2 — Update Merchandise
#### Scenario: Information Successfully Updated
* **Given** a manager has logged in and navigated to the merchandise page
* **When** they submit the form to edit a merchandise page
* **Then** the merchandise is updated
* **And** the system responds "[Product Name] merchandise successfully updated"
#### Scenario: Cancel Button Clicked
* **Given** a manager has logged in and navigated to the merchandise page
* **When** they are filling out the form to edit a merchandise object
* **And** they click the cancel button
* **Then** the merchandise is NOT updated
* **And** the UI returns to the previous screen

### US-10.3 — Deactivate Merchandise
#### Scenario: Merchandise Sucessfully Deactivated
* **Given** a manager has logged in and navigated to the merchandise page
* **When** they confirm that they want to deactivate a merchandise object
* **Then** that merchandise is deactivated from the database and `active` is changed to false
* **And** the System responds "[Product Name] merchandise successfully deactivated"


# Assumptions
- [Feature 1 — Common Inventory Items Management](feature-1-common-inventory-items-management.md) and [Feature 11 — User Authentication & Verification](feature-11-user-authentication-and-verification.md) must be built before implementing this feature.
- The merchandise items will not be able to actually do anything yet. The pages outlined in this feature will only be used for testing. The only thing created in this feature that is of real significance is the `Merchandise` class, which will be crucial for other features.

## Edge Cases
- Empty required field → Return 400 Bad Request 
- Cross-user access → Return 404 Not Found
- Duplicate / invalid input → Return 400 Bad Request


## Data Ownership & Isolation
The user can access any object that their role is allowed to access. A role is allowed to access certain objects, but they can access any one of those objects (under their warehouse and company, of course).
| Rule | Requirement |
|------|-------------|
| **Read scope** | Filter query to only return data when `req.user.employee.role` equals `Inventory Clerk` or `Manager` |
| **Write scope** | Allow update/delete only when `req.user.employee.role` equals `Inventory Clerk` or `Manager` |
| **Create scope** | New `Merchandise` objects can only be created by a user whose `req.user.employee.role` equals `Inventory Clerk` or `Manager` |
| **Cross-user access** | A resource that is not accessible by a `Inventory Clerk` or `Manager` → `404` (not `403`) |
| **UI scope** | UI shows only data returned for the signed-in user |
| **Implementation** | Shared helper in `app/authorization/` — do not duplicate scope in every
controller |



## API Requirements
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/temporary/merchandise/:id` | Yes | Retrieve all merchandise matching search query |
| `PUT` | `/warehouse/temporary/merchandise/:id` | Yes | Edit existing merchandise |
| `POST` | `/warehouse/temporary/merchandise/:id` | Yes | Create merchandise |
**Create request body:**
```json
{
  "upc": "SDK-SDF-1209",
  "price": 6.99,
  "cases": 5,
  "qtyPerCase": 4,
  "totalQty": 12
}
```

Success response ( 200 / 201 ):
```json
{
  "upc": "SDK-SDF-1209",
  "price": 6.99,
  "cases": 5,
  "qtyPerCase": 4,
  "totalQty": 12
}
```

Error response: 
* 400 Bad Request (Empty Required Fields):
  { "message": "Required fields are not filled out by user" }

Not found / not owned: 404 (do not use 403 )


## Screen Requirements
### View: Merchandise List — route name `/app/merchandise`
- **Heading / Purpose:** "Merchandise Overview" - displays all matching Merchandise.
- **Primary Action:** **Add New Merchandise** `add` - opens the creation dialog/form
- **Fields & Controls:**
    - Search input with `aria-label="Search Merchandise"`
    - Table/Grid displaying `totalPrice`, `Product.name`, and `qtyPerCase` (Product being retrieved using `upc`)
    - Item row actions: **Edit** (`aria-label="Edit Merchandise"`), **Deactivate** (`aria-label="Deactivate Merchandise"`)
- **Empty state:** "No Merchandise found. Click 'Add New Merchandise' to get started."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load Merchandise. Please refresh." on network or server failure.
**App chrome:**
- Does not add any links to this page on the MenuBar. This page is only meant for testing.


### View: Create/Edit Merchandise - route `/app/merchandise/[new|id]`

- **Heading / Purpose:** "Create/Edit Merchandise" - allows users to specify properties for a Merchandise.
- **Primary action** **"Save Merchandise"** `save` - validates inputs and submits `POST`/`PUT` payload.
- **Fields & Controls:**
    - Searchable dropdown (combobox): `Product.sku` (required, queries `GET /warehouse/CommonItems?search={input}`, displays `[SKU] - [Product Name]`, stores `sku` in `Merchandise` object) with `aria-label="Product Search"`
    - Input field: `price` (required, double, minimum 0) with `aria-label="Price"`
    - Input field: `cases` (required, integer, minimum 1) with `aria-label="Number of Cases"`
    - Input field: `qtyPerCase` (required, integer, minimum 1) with `aria-label="Quantity Per Case"`
    - Checkbox: `active` (optional, boolean, defaults to checked) with `aria-label="Active"`
    - Secondary action: **"Cancel"** button - routes back to `/app/merchandise`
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
* Anything beyond creating `Merchandise` objects that are floating out there in memory without any current purpose is out of scope for this feature.