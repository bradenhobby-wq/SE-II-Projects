# Feature: Bill Of Lading
**Feature ID:** 5
**Branch pattern:** `feature/bills-of-lading-maintenance`
**Status:** Draft
**Created:** 2026-10-06
**Input:** Maintain bills of lading - contains dates, customer info, and the items ordered
**Depends on:** [Feature 10 — Merchandise Management](feature-10-merchandise-management.md) [Feature 11 - User Authentication And Verification](feature-11-user-authentication-and-verification.md)

## User Stories
### US-5.1: Add Bill of Lading
**As a** inventory/shipping clerk
**I want to** record Bills of Lading when a shipment is received
**So that** we can check the shipment with our order

**Priority:** P1
**Independent test:** As an inventory/shipping clerk, create a Bill of Lading
**Acceptance scenarios:** see ### US-5.1 under Acceptance
Criteria

### US-5.2: Edit Bill of Lading
**As a** inventory/shipping clerk
**I want to** edit a bill of lading
**So that** we can correct any errors made during the recording

**Priority:** P1
**Independent test:** As an inventory/shipping clerk, edit a Bill of Lading, verify that the changes are saved correctly
**Acceptance scenarios:** see ### US-5.2 under Acceptance
Criteria

### US-5.3: Deactivate Bill of Lading
**As a** inventory/shipping clerk
**I want to** deactivate a bill of lading
**So that** we can keep the bills of lading updated

**Priority:** P1
**Independent test:** As an inventory/shipping clerk, deactivate a Bill of Lading
**Acceptance scenarios:** see ### US-5.3 under Acceptance
Criteria

### US-5.4: Search Bills of Lading
**As a** inventory/shipping clerk
**I want to** be able to search bills of lading using either `BillOfLading.date` or `BillOfLading.orderNumber`
**So that** I can easily access information about past bills of lading

**Priority:** P2
**Independent test:** Inventory/shipping clerk calls `BillOfLading.search` with the info they want to search by; bills of lading with matching information is returned
**Acceptance scenarios:** see ### US-5.4 under Acceptance
Criteria

## Requirements
### Functional Requirements
- **FR-001**: All recorded dates must be in MM/DD/YYYY format
- **FR-002**: Search results must appear within 10 seconds 99% of the time
- **FR-003**: Only inventory or shipping clerks can add, edit, or deactivate a `BillOfLading`
- **FR-004**: The user can search by order name or by date
- **FR-005**: Only the fields completed in the edit form are actually saved to the object
- **FR-006**: The `orderNumber` for a `BillOfLading` should equal the `orderNumber` of the `SupplierOrder` that the `BillOfLading` is supposed to verify.

## Key Entities
- **Bill of Lading**: Contains all of the info in a bill of lading. Used to verify the shipment against the SupplierOrder.
## Data Model Requirements
### `BillOfLading` table
| Field | Type | Rules |
|-------|------|-------|
| `orderName` | STRING(50) | Required |
| `orderDate` | STRING(50) | Required |
| `shippedDate` | STRING(50) | Required |
| `orderNumber` | STRING(50) PK | Auto-increment, is the equavilent of an id |
| `poNumber` | STRING(50) | Required |
| `orders` | MERCHANDISE LIST | Default null, dynamically sized, not required upon initialization |
| `totalQty` | INTEGER | Default 0, calculated based on `orders` |
| `totalCost` | INTEGER | Default 0, calculated based on `orders` |
| `receiverName` | STRING(50) | Required, is the name of the employee who receives the shipment |
| `active` | BOOLEAN | Default false |

## Acceptance Criteria

### US-5.1 — Add Bill of Lading
#### Scenario: Bill of Lading Successfully Added
* **Given** an inventory/shipping clerk is logged in and authorized
* **When** the clerk fills out a form to add a bill of lading
* **Then** a `BillOfLading` is created with the correct information
* **And** the system responds "Bill of Lading successfully created"
#### Scenario: Date Format Incorrect
* **Given** an inventory/shipping clerk is logged in and authorized
* **When** the clerk fills out a form to add a bill of lading
* **And** the date is not entered in MM/DD/YYYY format
* **Then** a `BillOfLading` is not created
* **And** the system responds "Enter dates in MM/DD/YYYY format"

### US-5.2 — Edit Bill of Lading
#### Scenario: Bill of Lading Successfully Edited
* **Given** an inventory/shipping clerk is logged in and authorized
* **When** a clerk fills out a form to edit a bill of lading
* **Then** the changes are saved to the `BillOfLading`
* **And** the system responds "Changes saved to [`BillOfLading.orderName`]
#### Scenario: Date Entered Incorrectly
* **Given** an inventory/shipping clerk is logged in and authorized
* **When** a clerk fills out a form to edit a bill of lading
* **Then** a `BillOfLading` is not saved
* **And** the system responds "Enter dates in MM/DD/YYYY format"

### US-5.3 — Deactivate Bill of Lading
#### Scenario: Bill of Lading Successfully Deactivated
* **Given** an inventory/shipping clerk is logged in and authorized
* **When** the clerk selects and confirms the bill of lading to be deactivated
* **Then** `active` is set to false and the bill of lading does not show up on the Bill of Lading page

### US-5.4 — Search Bills of Lading
#### Scenario: Search Successful by Date
* **Given** an inventory clerk is logged in and authorized
* **When** the clerk searches for a bill of lading by `orderNumber`, `orderDate`, `shippedDate`, and/or `receiverName`
* **Then** exact matches are first in the search results, followed by partial matches
* **And** there are no more than 20 search results


# Assumptions
- [Feature 4 — Supplier Orders Management](feature-4-supplier-orders-management.md) needs to be built before implementing this feature.
- Checking the `BillOfLading` vs the matching `SupplierOrder` is not supposed to be implemented yet.

## Edge Cases
- Empty required field → Return 400 Bad Request 
- Cross-user access → Return 404 Not Found
- Duplicate / invalid input → Return 400 Bad Request


## Data Ownership & Isolation
The user can access any object that their role is allowed to access. A role is allowed to access certain objects, but they can access any one of those objects (under their warehouse and company, of course).
| Rule | Requirement |
|------|-------------|
| **Read scope** | Filter query to only return data when `req.user.employee.role` equals `Inventory Clerk` or `Shipping Clerk` |
| **Write scope** | Allow update/delete only when `req.user.employee.role` equals `Inventory Clerk` or `Shipping Clerk` |
| **Create scope** | New `BillOfLading` objects can only be created by a user whose `req.user.employee.role` equals `Inventory Clerk` or `Shipping Clerk` |
| **Cross-user access** | A resource that is not accessible by a `Inventory Clerk` or `Shipping Clerk` → `404` (not `403`) |
| **UI scope** | UI shows only data returned for the signed-in user |
| **Implementation** | Shared helper in `app/authorization/` — do not duplicate scope in every
controller |



## API Requirements
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/BillsOfLading/:id` | Yes | Retrieve all Bills of Lading matching search query |
| `PUT` | `/warehouse/BillsOfLading/:id` | Yes | Edit an existing Bill of Lading |
| `POST` | `/warehouse/BillsOfLading/:id` | Yes | Create a Bill of Lading |
**Create request body:**
```json
{
  "orderName": "Q4 Warehouse Restock - Electronics",
  "orderDate": "11-18-2026",
  "shippedDate": "11-22-2026",
  "orderNumber": "ORD-2026-0849",
  "poNumber": "PO-99412"
  "productSku": "SDF-WER-389",
  "productSku": "DSH-UIE-134",
  "productSku": "AWI-RJG-142",
  "productSku": "DSH-OWR-390",
  "receiverName": "Bill",
}
```

Success response ( 200 / 201 ):
```json
{
  "orderName": "Q4 Warehouse Restock - Electronics",
  "orderDate": "11-18-2026",
  "shippedDate": "11-22-2026",
  "orderNumber": "ORD-2026-0849",
  "poNumber": "PO-99412"
  "orders": [
    {
      "sku": "SDF-WER-389", 
      "quantityPerCase": 50,
      "numOfCases": 6,
      "unitPrice": 12.99
    },
    {
      "sku": "DSH-UIE-134",
      "quantityPerCase": 30,
      "numOfCases": 8,
      "unitPrice": 8.99
    },
    {
      "sku": "AWI-RJG-142",
      "quantityPerCase": 36,
      "numOfCases": 5,
      "unitPrice": 7.59
    },
    {
      "sku": "DSH-OWR-390",
      "quantityPerCase": 60,
      "numOfCases": 9,
      "unitPrice": 11.99
    }
  ]
  
  "receiverName": "Bill",
}
```

Error response: 
* 400 Bad Request (Incorrect Date Format):
  { "message": "Enter dates in MM/DD/YYYY format" }
* 400 Bad Request (Empty Required Fields):
  { "message": "Required fields are not filled out by user" }

Not found / not owned: 404 (do not use 403 )


## Screen Requirements
### View: Bills of Lading List — route name `/app/BillsOfLading`
- **Heading / Purpose:** "Bills of Lading Overview" - displays all matching bills of lading.
- **Primary Action:** **Add New Bill of Lading** `add` - opens the creation dialog/form
- **Fields & Controls:**
    - Search input with `aria-label="Search Bills of Lading"`
    - Table/Grid displaying `orderName`, `orderDate`, `supplierName`, and `totalCost`; `supplierName` is retrieved by referencing the database for a `SupplierOrder` matching `orderNumber`, then `Supplier` via `supplierNumber`
    - Item row actions: **Edit** (`aria-label="Edit Bill of Lading"`), **Deactivate** (`aria-label="Deactivate Bill of Lading"`)
- **Empty state:** "No Bills of Lading found. Click 'Add New Bill of Lading' to get started."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load Bills of Lading. Please refresh." on network or server failure.
**App chrome:**
- Adds a link for "Bills of Lading" to the main menu


### View: Create/Edit Bill of Lading - route `/app/BillsOfLading/[new|id]`
- **Heading / Purpose:** "Create/Edit Bills of Lading" - allows users to specify properties for a Bill of Lading.
- **Primary action** **"Save Bill of Lading"** `save` - validates inputs and submits `POST`/`PUT` payload.
- **Fields & Controls:**
    - Input field: `orderName` (required, text) with `aria-label="Order Name"`
    - Input field: `orderDate` (required, text) with `aria-label="Order Date"`
    - Input field: `shippedDate` (required, text) with `aria-label="Shipped Date"`
    - Input field: `orderNumber` (required, text) with `aria-label="Order Number"`
    - Input field: `poNumber` (required, text) with `aria-label="Po Number"`
    - Checkbox: `active` (optional, boolean, defaults to checked) with `aria-label="Active"`
    - Button: `addMerchandise` (appends a new blank row to `merchandise[]`) with `aria-label="Add Merchandise"`
    - Repeating group: `order[]` (required, minimum 1 item; dynamically added/removed)
        - Searchable dropdown (combobox): `order[].productSku` (required, queries `GET /warehouse/CommonItems?search={input}`, displays `[SKU] - [Product Name]`, stores `sku` in `Merchandise` object) with `aria-label="Product Search"`
        - Input field: `order[].cases` (required, integer, min 1) with `aria-label="Number of Cases"`
        - Input field: `order[].qtyPerCase` (required, integer, min 1) with `aria-label="Quantity Per Case"`
        - Input field: `order[].price` (required, decimal, min 0.01) with `aria-label="Unit Price"`
    - Button: `removeMerchandise` (removes this row from `order[]`) with `aria-label="Remove Merchandise Item"`
    - Input field: `receiverName` (required, text) with `aria-label="Receiver Name"`
    - Secondary action: **"Cancel"** button - routes back to `/app/BillsOfLading`
- **Empty State:** N/A (blank form for creation and loaded form for editing)
- **Loading / error:**
    - Field error messages for invalid input; `v-alert type="error">` at top of page with message "Invalid input in [Field_Name]"
    - Field error messages for invalid date format; `v-alert type="error">` at top of page with message "Invalid date format entered in [Field_Name]"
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
* Analysis of supplier consistency ([Feature 17](./feature-17-supplier-reliability-grading.md))
* Verification of received supplier order ([Feature 6](./feature-6-receiving-shipments-maintenance.md))