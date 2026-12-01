# Feature: Supplier Order Management
**Feature ID:** 4
**Branch pattern:** `feature/supplier_orders_management`
**Status:** Draft
**Created:** 2026-10-06
**Input:** Maintain supplier orders - add, update, and deactivate orders. Also makes an order when stock gets low
**Depends on:** [Feature 10 — Merchandise Management](feature-10-merchandise-management.md) [Feature 11 - User Authentication And Verification](feature-11-user-authentication-and-verification.md)

## User Stories
### US-4.1: Add Orders
**As a** inventory/shipping clerk
**I want to** add Supplier Orders to be ordered on the specified date
**So that** we can restock our inventory

**Priority:** P1
**Independent test:** As an inventory/shipping clerk, send a Supplier Order to an office email and verify it sent correctly
**Acceptance scenarios:** see ### US-4.1 under Acceptance
Criteria

### US-4.2: Edit Orders
**As a** inventory/shipping clerk
**I want to** edit supplier orders
**So that** incorrect entries can be corrected

**Priority:** P1
**Independent test:** Send a supplier order, edit information, and check to see if the supplier is notified of the changes
**Acceptance scenarios:** see ### US-4.2 under Acceptance
Criteria

### US-4.3: Deactivate Orders
**As a** inventory/shipping clerk
**I want to** deactivate supplier orders
**So that** duplicate entries or cancelled orders are no longer recorded

**Priority:** P1
**Independent test:** Send a supplier order, deactivate the supplier order, check to see if the order is removed
**Acceptance scenarios:** see ### US-4.3 under Acceptance
Criteria

### US-4.4: Automatically Order Inventory When Supply Is Low
**As a** inventory/shipping clerk
**I want to** have orders automatically sent out when a product's "currentStock" is less than "minStock"
**So that** products will consistently be stocked

**Priority:** P1
**Independent test:** Change a product's "currentStock" to less than "minStock", then ensure that an order was automatically sent out
**Acceptance scenarios:** see ### US-4.4 under Acceptance
Criteria

### US-4.5: Search Supplier Orders
**As a** inventory/shipping clerk
**I want to** be able to search supplier orders using either `SupplierOrder.date` or `SupplierOrder.supplierNumber`
**So that** I can easily access information about supplier orders

**Priority:** P2
**Independent test:** Inventory/shipping clerk calls `SupplierOrders.search` with the info they want to search by; supplier orders with matching information is returned
**Acceptance scenarios:** see ### US-4.5 under Acceptance
Criteria

## Requirements
### Functional Requirements
- **FR-001**: System MUST send an email within 5 minute of the order being sent
- **FR-002**: Supplier Orders MUST be sent on the specified order date at 12 am
- **FR-003**: The Supplier Order orders `Product.maxStock` - `Product.currentStock` when it is automatically sent to replenish inventory
- **FR-003**: Supplier Orders MUST not allow attribute "order" to be edited past the order date
- **FR-004**: Add a Supplier Order to `SupplierOrdersList.list` every time a Supplier Order is created
- **FR-005**: All recorded dates must be in MM/DD/YYYY format.
- **FR-006**: `orderNumber` must be incremented by one for every supplier order
- **FR-007**: Only the fields completed in the edit form are actually saved to the object
- **FR-008**: Only inventory or shipping clerks can add, edit, or deactivate a `SupplierOrder`

## Key Entities
- **SupplierOrdersList**: Contains all of the Supplier Orders ever made
- **SupplierOrder**: Contains contact info for the supplier and order details
## Data Model Requirements
### `SupplierOrdersList` table
| Field | Type | Rules |
|-------|------|-------|
| `list` | SUPPLIER_ORDER LIST | Dynamically sized |

### `SupplierOrder` table
| Field | Type | Rules |
|-------|------|-------|
| `orderName` | STRING(50) | Required |
| `orderDate` | STRING(10) | Required |
| `orderNumber` | INTEGER PK | Auto-increment |
| `supplierNumber` | INTEGER | Required |
| `email` | STRING(50) | Required |
| `poNumber` | STRING(50) | Required |
| `order` | MERCHANDISE LIST | Required, dynamically sized |
| `totalQty` | INTEGER |  Required, calculate based on `order` |
| `totalCost` | INTEGER | Required, calculate based on `order` |
| `authorizer` | STRING(20) | Required |
| `active` | BOOLEAN | Default true |

## Acceptance Criteria

### US-4.1 — Add Orders
#### Scenario: Order Successfully Emailed
* **Given** an inventory/shipping clerk is logged in and authorized
* **When** the clerk fills out an order form with the correct information filled out
* **Then** the email is sent with the correct information on the order date
#### Scenario: System Catches Invalid Email
* **Given** an inventory/shipping clerk is logged in and authorized
* **When** the clerk sends an order form with an invalid email
* **Then** the system responds "Enter a valid email"
#### Scenario: Date Format Incorrect
* **Given** an inventory/shipping clerk is logged in and authorized
* **When** the clerk fills out a form to add a supplier order
* **And** the date is not entered in MM/DD/YYYY format
* **Then** a `SupplierOrder` is not created
* **And** the system responds "Enter dates in MM/DD/YYYY format"

### US-4.2 — Edit Orders
#### Scenario: Order Successfully Edited
* **Given** an inventory/shipping clerk is logged in and authorized
* **When** the clerk edits an order form
* **Then** the changes are saved
* **And** the system responds "Changes Saved to [orderName]"
#### Scenario: No Changes Allowed Past Order Date
* **Given** an inventory/shipping clerk is logged in and authorized
* **When** the clerk edits an order form
* **And** it is passed the order date
* **Then** the system responds "Order date passed, can no longer edit orders"
#### Scenario: Date Entered Incorrectly
* **Given** an inventory/shipping clerk is logged in and authorized
* **When** a clerk fills out a form to edit a supplier order
* **Then** a `SupplierOrder` is not saved
* **And** the system responds "Enter dates in MM/DD/YYYY format"

### US-4.3 — Deactivate Orders
#### Scenario: Order Successfully Deactivated
* **Given** an inventory/shipping clerk is logged in and authorized
* **When** the clerk selects and confirms a supplier order to be deactivated
* **Then** `active` is set to false and the order no longer appears on the SupplierOrder page

### US-4.4 — Automatically Order Inventory When Supply Is Low
#### Scenario: Restocking Order Sent
* **Given** a Product exists
* **When** a Product's `currentStock` is less than `minStock`
* **Then** an order is sent successfully
* **And** the quantity ordered is `Product.maxStock` - `Product.currentStock`

### US-4.5— Search Supplier Orders
#### Scenario: Only Relevant Search Results Appear
* **Given** an inventory clerk is logged in and authorized
* **When** the clerk searches for a supplier order by `orderDate`, `orderNumber`, `email`, and/or `authorizer`
* **Then** exact matches are first in the search results, followed by partial matches
* **And** there are no more than 20 search results



# Assumptions
- [Feature 3 — Suppliers Management](feature-3-suppliers-management.md) and [Feature 10 — Merchandise Management](feature-10-merchandise-management.md) need to be built before implementing this feature.
- Verifying that the supplier sent everything in the order is not supposed to be an option yet.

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
| **Create scope** | New `SupplierOrder` objects can only be created by a user whose `req.user.employee.role` equals `Inventory Clerk` or `Shipping Clerk` |
| **Cross-user access** | A resource that is not accessible by a `Inventory Clerk` or `Shipping Clerk` → `404` (not `403`) |
| **UI scope** | UI shows only data returned for the signed-in user |
| **Implementation** | Shared helper in `app/authorization/` — do not duplicate scope in every
controller |



## API Requirements
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/SupplierOrders/:id` | Yes | Retrieve all supplier orders matching search query |
| `PUT` | `/warehouse/SupplierOrders/:id` | Yes | Edit an existing supplier order |
| `POST` | `/warehouse/SupplierOrders/:id` | Yes | Create a supplier order |
**Create request body:**
```json
{
  "orderName": "Gatorade Order",
  "orderDate": "11/24/2025",
  "orderNumber": 24,
  "email": "gatorade@gmail.com",
  "poNumber": "SDFJ-2193",
  "productSku": "SDF-WER-389",
  "productSku": "DSH-UIE-134",
  "productSku": "AWI-RJG-142",
  "productSku": "DSH-OWR-390",
  "authorizer": "George"
}
```

Success response ( 200 / 201 ):
```json
{
  "orderName": "Gatorade Order",
  "orderDate": "11/24/2025",
  "orderNumber": 24,
  "email": "gatorade@gmail.com",
  "poNumber": "SDFJ-2193",
  "order": [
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
  "authorizer": "George",
  "active": true,
}
```

Error response: 
* 400 Bad Request (Incorrect Date Format):
  { "message": "Enter dates in MM/DD/YYYY format" }
* 400 Bad Request (Past Order Date):
  { "message": "Order date passed, can no longer edit orders" }
* 400 Bad Request (Empty Required Fields):
  { "message": "Required fields are not filled out by user" }

Not found / not owned: 404 (do not use 403 )


## Screen Requirements
### View: Supplier Orders List — route name `/app/SupplierOrders`
- **Heading / Purpose:** "Supplier Orders Overview" - displays all matching supplier orders.
- **Primary Action:** **Add New Supplier Order** `add` - opens the creation dialog/form
- **Fields & Controls:**
    - Search input with `aria-label="Search Supplier Orders"`
    - Table/Grid displaying `orderName`, `orderDate`, `supplierName`, and `totalCost`; `supplierName` is retrieved by referencing the database for a `Supplier` that matches `supplierNumber`
    - Item row actions: **Edit** (`aria-label="Edit Supplier Order"`), **Deactivate** (`aria-label="Deactivate Supplier Order"`)
- **Empty state:** "No Supplier Orders found. Click 'Add New Supplier Order' to get started."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load Supplier Orders. Please refresh." on network or server failure.
**App chrome:**
- Adds a link for "Supplier Orders" to the main menu


### View: Create/Edit Supplier Order - route `/app/SupplierOrders/[new|id]`
- **Heading / Purpose:** "Create/Edit Supplier Orders" - allows users to specify properties for a Supplier Order.
- **Primary action** **"Save Supplier Order"** `save` - validates inputs and submits `POST`/`PUT` payload.
- **Fields & Controls:**
    - Input field: `orderName` (required, text) with `aria-label="Order Name"`
    - Input field: `orderDate` (required, text) with `aria-label="Order Date"`
    - Input field: `supplierNumber` (required, text) with `aria-label="Supplier Number"`
    - Input field: `email` (required, text) with `aria-label="Email"
    - Input field: `poNumber` (required, text) with `aria-label="Po Number"`
    - Checkbox: `active` (optional, boolean, defaults to checked) with `aria-label="Active"`
    - Button: `addMerchandise` (appends a new blank row to `merchandise[]`) with `aria-label="Add Merchandise"`
    - Repeating group: `order[]` (required, minimum 1 item; dynamically added/removed)
        - Searchable dropdown (combobox): `order[].productSku` (required, queries `GET /warehouse/CommonItems?search={input}`, displays `[SKU] - [Product Name]`, stores `sku` in `Merchandise` object) with `aria-label="Product Search"`
        - Input field: `order[].cases` (required, integer, min 1) with `aria-label="Number of Cases"`
        - Input field: `order[].qtyPerCase` (required, integer, min 1) with `aria-label="Quantity Per Case"`
        - Input field: `order[].price` (required, decimal, min 0.01) with `aria-label="Unit Price"`
    - Button: `removeMerchandise` (removes this row from `order[]`) with `aria-label="Remove Merchandise Item"`
    - Input field: `authorizer` (required, text) with `aria-label="Authorizer"`
    - Secondary action: **"Cancel"** button - routes back to `/app/SupplierOrders`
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