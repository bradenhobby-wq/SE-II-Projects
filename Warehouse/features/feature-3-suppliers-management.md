# Feature: Suppliers Management
**Feature ID:** 3
**Branch pattern:** `feature/suppliers_management`
**Status:** Draft
**Created:** 2026-10-05
**Input:** Maintain suppliers - add, update, deactivate, and search to access their information
**Depends on:** [Feature 4 — Supplier Orders Management](feature-4-suppliers-orders-management.md) [Feature 11 - User Authentication And Verification](feature-11-user-authentication-and-verification.md)

## User Stories
### US-3.1: Add suppliers
**As a** inventory clerk or shipping clerk
**I want to** be able to add suppliers
**So that** we can easily order from multiple suppliers

**Priority:** P1
**Independent test:** Inventory/shipping clerk calls `Suppliers.add` with name, ipAddress, supplierNumber, supplierDescription, and contactInfo; supplier appears on `SuppliersList.list`
**Acceptance scenarios:** see ### US-3.1 under Acceptance
Criteria

### US-3.2: Edit Suppliers
**As a** inventory clerk or shipping clerk
**I want to** be able to edit the suppliers
**So that** supplier's info is updated and we can easily make orders

**Priority:** P1
**Independent test:** Inventory/shipping clerk calls `Suppliers.edit` with the attributes they want to edit (function will be overloaded); updated info appears in the Supplier object
**Acceptance scenarios:** see ### US-3.2 under Acceptance
Criteria

### US-3.3: Deactivate Suppliers
**As a** inventory clerk or shipping clerk
**I want to** be able to deactivate suppliers we no longer order from
**So that** the list of suppliers isn't cluttered

**Priority:** P1
**Independent test:** Inventory/shipping clerk calls `Suppliers.deactivate` with the supplier they want to deactivate; deactivated Supplier no longer appears in the `SupplierList`
**Acceptance scenarios:** see ### US-3.3 under Acceptance
Criteria

### US-3.4: Search Suppliers
**As a** inventory clerk or shipping clerk
**I want to** be able to search suppliers by name or ID
**So that** I can easily access information about suppliers

**Priority:** P2
**Independent test:** Inventory/shipping clerk calls `Suppliers.search` with the info (name or id) they want to search by; suppliers with matching information is returned
**Acceptance scenarios:** see ### US-3.4 under Acceptance
Criteria

## Requirements
### Functional Requirements
- **FR-001**: System MUST NOT allow duplicates of `supplierNumber`
- **FR-002**: supplierNumber MUST NOT increment when the suppliers are edited
- **FR-002**: System MUST NOT allow duplicate IP addresses
- **FR-003**: ONLY inventory clerks, shipping clerks, and management are ALLOWED to edit, update and deactivate suppliers
- **FR-004**: Search results MUST appear before 10 seconds have passed from the search query
- **FR-005**: Search results by name pull up any suppliers with the search phrase somewhere in the name
- **FR-006**: Search results by id pull up any suppliers with the matching id
- **FR-007**: Only the fields completed in the edit form are actually saved to the object
- **FR-008**: Only active objects are displayed in the UI
- **FR-009**: Only inventory clerks and shipping clerks can add, edit, or deactivate suppliers

## Key Entities
- **SuppliersList**: Contains a list of Suppliers to display on the UI
- **Suppliers**: Contains the information necessary to recognize and contact suppliers

## Data Model Requirements
### `SuppliersList` table
| Field | Type | Rules |
|-------|------|-------|
| `list` | SUPPLIERS LIST | Required |
| `numOfSuppliers` | INTEGER | Auto-increment |

### `Supplier` table
| Field | Type | Rules |
|-------|------|-------|
| `name` | STRING(50) | Required |
| `supplierNumber` | INTEGER PK | Auto-increment |
| `ipAddress` | STRING(20) | Required, unique |
| `contactInfo` | STRING(100) | Required |
| `industry` | STRING(50) | Required |
| `supplierDescription` | STRING(100) | Required |
| `orderHistory` | SUPPLIER_ORDER LIST | Not required on initialization, must resize to fit new objects |
| `receiedOrderHistory` | RECEIVED_ORDER LIST | Not required on initialization, must resize to fit new objects |
| `active` | BOOLEAN | Default true |

## Acceptance Criteria

### US-3.1 — Add suppliers
#### Scenario: Supplier Successfully Added
* **Given** an inventory/shipping clerk is logged in and authorized
* **When** the "Add Supplier" form is filled out and submitted
* **Then** the System responds "Supplier successfully added"
* **And** the supplier and their info are now visible on the "Suppliers" page
#### Scenario: IP Address Already Taken
* **Given** an inventory/shipping clerk is logged in and authorized
* **When** the "Add Supplier" form is filled out and submitted
* **And** the IP Address in the submitted form is already recorded for another supplier
* **Then** the System responds "IP Address already being used."
* **And** the supplier's info is not recorded

### US-3.2 — Edit suppliers
#### Scenario: Supplier Successfully Edited
* **Given** an inventory/shipping clerk is logged in and authorized
* **When** the "Edit Supplier" form is filled out and submitted
* **Then** the System responds "Supplier successfully edited"
* **And** the supplier's updated info is now visible on the "Suppliers" page
#### Scenario: IP Address Already Taken
* **Given** an inventory/shipping clerk is logged in and authorized
* **When** the "Edit Supplier" form is filled out and submitted
* **And** the IP Address in the submitted form is already recorded for another supplier
* **Then** the System responds "IP Address already being used."
* **And** the supplier's info is not recorded

### US-3.3 — Deactivate suppliers
#### Scenario: Supplier Successfully Deactivated
* **Given** an inventory/shipping clerk is logged in and authorized
* **When** the clerk selects a supplier and presses the "deactivate" button
* **Then** the System responds "[supplier name] is deactivated"
* **And** `active` is set to false and the supplier no longer appears on the supplier page

### US-3.4 — Search suppliers
#### Scenario: Only Relevant Search Results Appear
* **Given** an inventory/shipping clerk is logged in and authorized
* **When** the clerk searches for a supplier using their `name`, `supplierNumber`, and/or `contactInfo`
* **Then** exact matches are the first in the search results, followed by partial matches
* **And** there are no more than 5 search results


# Assumptions
- [Feature 11 — User Authentication and Verification](feature-11-user-authentication-and-verification.md) should already be built and a couple of accounts should be created for testing purposes.
- [Feature 6 — Receiving Shipments Maintenance] (feature-6-receiving-shipments-maintenance.md) and [Feature 4 — Supplier Order Management] (feature-4-supplier-order-management.md) should not be built yet. Wait to implement the attribute `receivedOrderHistory` and `orderHistory, leave it as null for now.

## Edge Cases
- Empty required field → Return 400 Bad Request 
- Cross-user access → Return 404 Not Found
- Duplicate / invalid input → Return 400 Bad Request


## Data Ownership & Isolation
The user can access any object that their role is allowed to access. A role is allowed to access certain objects, but they can access any one of those objects (under their warehouse and company, of course).
| Rule | Requirement |
|------|-------------|
| **Read scope** | Filter query to only return data when `req.user.employee.role` equals `Inventory Clerk`, `Shipping Clerk`, or `Manager` |
| **Write scope** | Allow update/delete only when `req.user.employee.role` equals `Inventory Clerk`, `Shipping Clerk`, or `Manager` |
| **Create scope** | New `Supplier` objects can only be created by a user whose `req.user.employee.role` equals `Inventory Clerk`, `Shipping Clerk`, or `Manager` |
| **Cross-user access** | A resource that is not accessible by a `Inventory Clerk`, `Shipping Clerk`, or `Manager` → `404` (not `403`) |
| **UI scope** | UI shows only data returned for the signed-in user |
| **Implementation** | Shared helper in `app/authorization/` — do not duplicate scope in every
controller |



## API Requirements
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/suppliers/:id` | Yes | Retrieve all suppliers matching search query |
| `PUT` | `/warehouse/suppliers/:id` | Yes | Edit an existing supplier |
| `POST` | `/warehouse/suppliers/:id` | Yes | Create a supplier |
**Create request body:**
```json
{
  "name": "Gatorade",
  "ipAddress": "122.140.201.66",
  "contactInfo": "Email: gatorade@gmail.com",
  "industry": "Hydration Drinks",
  "supplierDescription": "Powering the next generation of atheletes or something",
}
```

Success response ( 200 / 201 ):
```json
{
  "name": "Gatorade",
  "ipAddress": "122.140.201.66",
  "contactInfo": "Email: gatorade@gmail.com",
  "industry": "Hydration Drinks",
  "supplierDescription": "Powering the next generation of atheletes or something",
  "active": true,
  "supplierNumber": "ASHDF-123-WEJIF-23480",
}
```

Error response: 
* 400 Bad Request (Duplicate Entry):
  { "message": "IP address already in use" }
* 400 Bad Request (Empty Required Fields):
  { "message": "Required fields are not filled out by user" }

Not found / not owned: 404 (do not use 403 )


## Screen Requirements
### View: Suppliers List — route name `/app/suppliers`
- **Heading / Purpose:** "Suppliers Overview" - displays all matching suppliers.
- **Primary Action:** **Add New Supplier** `add` - opens the creation dialog/form
- **Fields & Controls:**
    - Search input with `aria-label="Search Suppliers"`
    - Table/Grid displaying `name`, `industry, and `supplierDescription`
    - Item row actions: **Edit** (`aria-label="Edit Supplier"`), **Deactivate** (`aria-label="Deactivate Supplier"`)
- **Empty state:** "No Suppliers found. Click 'Add New Supplier' to get started."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load Suppliers. Please refresh." on network or server failure.
**App chrome:**
- App bar includes persistent link to `/app/suppliers`


### View: Create/Edit Supplier - route `/app/suppliers/[new|id]`

- **Heading / Purpose:** "Create/Edit Supplier" - allows users to specify properties for a `Supplier`.
- **Primary action** **"Save Supplier"** `save` - validates inputs and submits `POST`/`PUT` payload.
- **Fields & Controls:**
    - Input field: `name` (required, text) with `aria-label="Name"`
    - Input field: `ipAddress` (required, text) with `aria-label="IP Address"`
    - Input field: `contactInfo` (required, text) with `aria-label="Contact Info"`
    - Input field: `industry` (required, text) with `aria-label="Industry"`
    - Input field: `supplierDescription` (required, text) with `aria-label="Supplier Description"`
    - Checkbox: `active` (optional, boolean, defaults to checked) with `aria-label="Active"`
    - Secondary action: **"Cancel"** button - routes back to `/app/suppliers`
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
* Warehouse ordering from suppliers ([Feature 4](./feature-4-supplier-orders-management.md))
* Analysis of the consistency of suppliers' shipments ([Feature 17](./feature-17-supplier-reliability-grading.md))