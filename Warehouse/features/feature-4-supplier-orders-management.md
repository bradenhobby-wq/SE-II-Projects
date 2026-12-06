# Feature: Supplier Order Management
**Feature ID:** 4
**Branch pattern:** `feature/supplier_orders_management`
**Status:** Draft
**Created:** 2026-10-06
**Input:** Maintain supplier orders - add, update, and deactivate orders. Also makes an order when stock gets low
**Depends on:** [Feature 10 —OrderLineItemManagement](feature-10-order line item-management.md) [Feature 11 - User Authentication And Verification](feature-11-user-authentication-and-verification.md)

## User Stories
### US-4.1: Add Orders
**As a** warehouse manager or shipping clerk
**I want to** add Supplier Orders to be ordered on the specified date
**So that** we can restock our inventory

**Priority:** P1
**Independent test:** As a warehouse manager or shipping clerk, send a Supplier Order to an office email and verify it sent correctly
**Acceptance scenarios:** see ### US-4.1 under Acceptance
Criteria

### US-4.2: Edit Orders
**As a** warehouse manager or shipping clerk
**I want to** edit supplier orders
**So that** incorrect entries can be corrected

**Priority:** P1
**Independent test:** Send a supplier order, edit information, and check to see if the supplier is notified of the changes
**Acceptance scenarios:** see ### US-4.2 under Acceptance
Criteria

### US-4.3: Deactivate Orders
**As a** warehouse manager or shipping clerk
**I want to** deactivate supplier orders
**So that** duplicate entries or cancelled orders are no longer recorded

**Priority:** P1
**Independent test:** Send a supplier order, deactivate the supplier order, check to see if the order is removed
**Acceptance scenarios:** see ### US-4.3 under Acceptance
Criteria

### US-4.4: Automatically Order Inventory When Supply Is Low
**As a** warehouse manager or shipping clerk
**I want to** have orders automatically sent out when a product's "currentStock" is less than "minStock"
**So that** products will consistently be stocked

**Priority:** P1
**Independent test:** Change a product's "currentStock" to less than "minStock", then ensure that an order was automatically sent out
**Acceptance scenarios:** see ### US-4.4 under Acceptance
Criteria

### US-4.5: Search Supplier Orders
**As a** Warehouse manager/shipping clerk
**I want to** be able to search supplier orders using either `SupplierOrder.date` or `SupplierOrder.supplierNumber`
**So that** I can easily access information about supplier orders

**Priority:** P2
**Independent test:** Warehouse manager/shipping clerk calls `SupplierOrders.search` with the info they want to search by; supplier orders with matching information is returned
**Acceptance scenarios:** see ### US-4.5 under Acceptance
Criteria

## Requirements
### Functional Requirements
- **FR-001**: `totalQty` and `totalCost` are calculated by querying for `SupplierOrderLineItems` with matching `SupplierOrderIds`
- **FR-002**: System MUST send an email within 5 minute of the order being sent
- **FR-003**: Supplier Orders MUST be sent on the specified order date at 12 am
- **FR-004**: US 4.4 triggers when `Product.currentStock` is less than `Product.minStock`
- **FR-005**: The Supplier Order orders `Product.maxStock` - `Product.currentStock` when it is automatically sent to replenish inventory
- **FR-006**: Supplier Orders MUST not allow attribute "order" to be edited past the order date
- **FR-007**: Add a Supplier Order to `SupplierOrdersList.list` every time a Supplier Order is created
- **FR-008**: All recorded dates must be in MM/DD/YYYY format.
- **FR-009**: `poNumber` must be incremented by one for every supplier order
- **FR-010**: Only the fields completed in the edit form are actually saved to the object
- **FR-011**: Only warehouse managers or shipping clerks can add, edit, or deactivate a `SupplierOrder`
- **FR-012**: When the user adds an item to the `order[]` list in Screen Requirements, a `SupplierOrderLineItem` is created with the specified attributes

## Key Entities
- **SupplierOrdersList**: Contains all of the Supplier Orders ever made
- **SupplierOrder**: Contains contact info for the supplier and order details
## Data Model Requirements

### `SupplierOrder` table
| Field | Type | Rules |
|-------|------|-------|
| `orderDate` | STRING(10) | Required |
| `poNumber` | INTEGER PK | Auto-increment |
| `supplierNumber` | INTEGER | Required |
| `email` | STRING(50) | Required |
| `totalQty` | INTEGER |  Required |
| `totalCost` | INTEGER | Required |
| `authorizer` | STRING(20) | Required |
| `active` | BOOLEAN | Default true |

## Acceptance Criteria

### US-4.1 — Add Orders
#### Scenario: Order Successfully Emailed
* **Given** a shipping clerk is logged in and authorized
* **When** the clerk fills out an order form with the correct information filled out
* **Then** the email is sent with the correct information on the order date
#### Scenario: System Catches Invalid Email
* **Given** a shipping clerk is logged in and authorized
* **When** the clerk sends an order form with an invalid email
* **Then** the system responds "Enter a valid email"
#### Scenario: Date Format Incorrect
* **Given** a shipping clerk is logged in and authorized
* **When** the clerk fills out a form to add a supplier order
* **And** the date is not entered in MM/DD/YYYY format
* **Then** a `SupplierOrder` is not created
* **And** the system responds "Enter dates in MM/DD/YYYY format"

### US-4.2 — Edit Orders
#### Scenario: Order Successfully Edited
* **Given** a shipping clerk is logged in and authorized
* **When** the clerk edits an order form
* **Then** the changes are saved
* **And** the system responds "Changes Saved to [`SupplierOrder.poNumber`]"
#### Scenario: No Changes Allowed Past Order Date
* **Given** a shipping clerk is logged in and authorized
* **When** the clerk edits an order form
* **And** it is past the order date
* **Then** the system responds "Order date passed, can no longer edit orders"
#### Scenario: Date Entered Incorrectly
* **Given** a shipping clerk is logged in and authorized
* **When** a clerk fills out a form to edit a supplier order
* **Then** a `SupplierOrder` is not saved
* **And** the system responds "Enter dates in MM/DD/YYYY format"

### US-4.3 — Deactivate Orders
#### Scenario: Order Successfully Deactivated
* **Given** a shipping clerk is logged in and authorized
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
* **When** the clerk searches for a supplier order by `orderDate`, `poNumber`, `email`, and/or `authorizer`
* **Then** exact matches are first in the search results, followed by partial matches
* **And** there are no more than 20 search results



# Assumptions
- [Feature 3 — Suppliers Management](feature-3-suppliers-management.md) and [Feature 10 —OrderLineItemManagement](feature-10-order line item-management.md) need to be built before implementing this feature.
- Verifying that the supplier sent everything in the order is not supposed to be an option yet.

## Edge Cases
- Empty required field → Return 400 Bad Request 
- Cross-user access → Return 404 Not Found
- Duplicate / invalid input → Return 400 Bad Request


## Data Ownership & Isolation
The user can access any object that their role is allowed to access. A role is allowed to access certain objects, but they can access any one of those objects (under their warehouse and company, of course).
| Rule | Requirement |
|------|-------------|
| **Read scope** | Filter query to only return data when `req.user.employee.role` equals `Warehouse Manager` or `Shipping Clerk` |
| **Write scope** | Allow update/delete only when `req.user.employee.role` equals `Warehouse Manager` or `Shipping Clerk` |
| **Create scope** | New `SupplierOrder` objects can only be created by a user whose `req.user.employee.role` equals `Warehouse Manager` or `Shipping Clerk` |
| **Cross-user access** | A resource that is not accessible by a `Warehouse Manager` or `Shipping Clerk` → `404` (not `403`) |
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
  "orderDate": "11/24/2025",
  "poNumber": 24,
  "email": "gatorade@gmail.com",
  "supplierNumber": "SDFJ-2193",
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
  "orderDate": "11/24/2025",
  "poNumber": 24,
  "email": "gatorade@gmail.com",
  "supplierNumber": "SDFJ-2193",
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
    - Table/Grid displaying `orderDate`, `supplierName`, and `totalCost`; `supplierName` is retrieved by referencing the database for a `Supplier` that matches `supplierNumber`
    - Item row actions: **Edit** (`aria-label="Edit Supplier Order"`), **Deactivate** (`aria-label="Deactivate Supplier Order"`)
- **Empty state:** "No Supplier Orders found. Click 'Add New Supplier Order' to get started."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load Supplier Orders. Please refresh." on network or server failure.
**App chrome:**
- Adds a link for "Supplier Orders" to the main menu


### View: Create/Edit Supplier Order - route `/app/SupplierOrders/[new|id]`
- **Heading / Purpose:** "Create/Edit Supplier Orders" - allows users to specify properties for a Supplier Order.
- **Primary action** **"Save Supplier Order"** `save` - validates inputs and submits `POST`/`PUT` payload.
- **Fields & Controls:**
    - Input field: `orderDate` (required, text) with `aria-label="Order Date"`
    - Input field: `supplierNumber` (required, text) with `aria-label="Supplier Number"`
    - Input field: `email` (required, text) with `aria-label="Email"
    - Input field: `supplierNumber` (required, text) with `aria-label="Po Number"`
    - Checkbox: `active` (optional, boolean, defaults to checked) with `aria-label="Active"`
    - Button: `addOrderLineItem` (appends a new blank row to `order line item[]`) with `aria-label="Add OrderLineItem"`
    - Repeating group: `order[]` (required, minimum 1 item; dynamically added/removed)
        - Searchable dropdown (combobox): `order[].productSku` (required, queries `GET /warehouse/CommonItems?search={input}`, displays `[SKU] - [Product Name]`, stores `sku` in `SupplierOrderOrderLineItem` object) with `aria-label="Product Search"`
        - Input field: `order[].cases` (required, integer, min 1) with `aria-label="Number of Cases"`
        - Input field: `order[].qtyPerCase` (required, integer, min 1) with `aria-label="Quantity Per Case"`
        - Input field: `order[].price` (required, decimal, min 0.01) with `aria-label="Unit Price"`
    - Button: `removeOrderLineItem` (removes this row from `order[]`) with `aria-label="Remove OrderLineItem"`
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