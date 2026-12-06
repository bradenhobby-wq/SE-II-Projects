# Feature:OrderLineItemManagement
**Feature ID:** 10
**Branch pattern:** `feature/order line item-management`
**Status:** Draft
**Created:** 2026-10-12
**Input:** The warehouse system maintains order line item - add, update, delete. Only the warehouse system needs to do this. Any UI created in this feature is solely meant to test that the system can receive user input to maintain order line item.

## User Stories
### US-10.1: Add OrderLineItem
**As a** warehouse system
**I want to** add order line item object on the user's request
**So that** new order line item can be recorded

**Priority:** P1
**Independent test:** The system creates new order line item based on user input
**Acceptance scenarios:** see ### US-10.1 under Acceptance
Criteria

### US-10.2: Update OrderLineItem
**As a** warehouse system
**I want to** update the order line item attributes
**So that** the order line item is up to date

**Priority:** P1
**Independent test:** System edits existing order line item based on user input
**Acceptance scenarios:** see ### US-10.2 under Acceptance
Criteria

### US-10.3: Delete OrderLineItem
**As a** warehouse system
**I want to** delete order line item from the database
**So that** old order line item objects don't take up valuable memory

**Priority:** P1
**Independent test:** Delete existing order line item
**Acceptance scenarios:** see ### US-10.3 under Acceptance
Criteria

## Requirements
### Functional Requirements
- **FR-001**: System MUST receive the upc when creating `OrderLineItem.` This id will be used to retrieve the `UPC` and `Product` object
- **FR-002**: `price` and `totalPrice` must be stored rounded to two decimal places.
- **FR-003**: `totalQty` equals `cases` * `qtyPerCase`
- **FR-004**: `totalPrice` equals `price` * `totalQty`
- **FR-005**: Only the id for the product, `price`, `cases`, and `qtyPerCase` must be passed on to initialize `OrderLineItem.`
- **FR-006**: During the testing phase, only a `Warehouse Manager` is able to create order line item
- **FR-007**: The "order line item" page will be deleted immediately after testing
- **FR-008**: Only the fields completed in the edit form are actually saved to the object
- **FR-009**: The only difference between a `SupplierOrderLineItem` and a `CustomerOrderLineItem` is that a `SupplierOrder` references a `SupplierOrderLineItem` to retrieve its order list, while a `CustomerOrder` references a `CustomerOrderLineItem`. All other rules are followed.
- **FR-009**: Regarding the "Is a Supplier Order" checkbox in Screen Requirements, if it is checked by the user, a `CustomerOrderLineItem` is created. Otherwise, a `SupplierOrderLineItem` is created.

## Key Entities
- **SupplierOrderLineItem**: The simplest unit of a supplier order. It describes how many of a product is ordered at what cost.
- **CustomerOrderLineItem**: The simplest unit of a supplier order. It describes how many of a product is ordered at what cost.
- **BillOfLadingLineItem**: The simplest unit of a Bill of Lading. It describes how many of a product is ordered at what cost.
- **MissingSupplierOrderLineItem**: Same as the other line items, but this is a line item missing from the Supplier Order shipment. It still describes how many of a product is ordered at what cost.
- **MissingCustomerOrderLineItem**: Same as the other line items, but this is a line item missing from the Supplier Order shipment. It still describes how many of a product is ordered at what cost.
## Data Model Requirements
### `SupplierOrderLineItem` table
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
| `supplierOrderId` | INTEGER | Id of the SupplierOrder this object belongs to |


### `BillOfLadingLineItem` table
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
| `supplierOrderId` | INTEGER | Id of the SupplierOrder this object belongs to |


### `CustomerOrderLineItem` table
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
| `customerOrderId` | INTEGER | Id of the CustomerOrder this object belongs to |


### `MissingSupplierOrderLineItem` table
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
| `supplierOrderId` | INTEGER | Id of the SupplierOrder this object belongs to |


### `MissingCustomerOrderLineItem` table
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
| `customerOrderId` | INTEGER | Id of the CustomerOrder this object belongs to |

## Acceptance Criteria

### US-10.1 — Add OrderLineItem
#### Scenario:OrderLineItemSuccessfully Added
* **Given** a Warehouse Manager has logged in and navigated to the order line item page
* **When** they submit the form to add order line item
* **And** they fill out the  product id, price, number of cases, and quantity per case fields
* **Then** a order line item object is created
* **And** the system responds "[Product Name] order line item successfully added"
#### Scenario: Not All Required Fields Filled Out
* **Given** a Warehouse Manager has logged in and navigated to the order line item page
* **When** they submit the form to add order line item
* **And** they DID NOT fill out the  product id, price, number of cases, and quantity per case fields
* **Then** a order line item object is NOT created
* **And** the system responds "Complete the following fields: [empty fields]"
#### Scenario: Cancel Button Clicked
* **Given** a Warehouse Manager has logged in and navigated to the order line item page
* **When** they are filling out the form to add a order line item object
* **And** they click the cancel button
* **Then** the order line item is NOT created
* **And** the UI returns to the previous screen

### US-10.2 — Update OrderLineItem
#### Scenario: Information Successfully Updated
* **Given** a Warehouse Manager has logged in and navigated to the order line item page
* **When** they submit the form to edit a order line item page
* **Then** the order line item is updated
* **And** the system responds "[Product Name] order line item successfully updated"
#### Scenario: Cancel Button Clicked
* **Given** a Warehouse Manager has logged in and navigated to the order line item page
* **When** they are filling out the form to edit a order line item object
* **And** they click the cancel button
* **Then** the order line item is NOT updated
* **And** the UI returns to the previous screen

### US-10.3 — Deactivate OrderLineItem
#### Scenario:OrderLineItemSucessfully Deactivated
* **Given** a Warehouse Manager has logged in and navigated to the order line item page
* **When** they confirm that they want to deactivate a order line item object
* **Then** that order line item is deactivated from the database and `active` is changed to false
* **And** the System responds "[Product Name] order line item successfully deactivated"


# Assumptions
- [Feature 1 — Common Inventory Items Management](feature-1-common-inventory-items-management.md) and [Feature 11 — User Authentication & Verification](feature-11-user-authentication-and-verification.md) must be built before implementing this feature.
- The order line item items will not be able to actually do anything yet. The pages outlined in this feature will only be used for testing. The only thing created in this feature that is of real significance is the `OrderLineItem` class, which will be crucial for other features.

## Edge Cases
- Empty required field → Return 400 Bad Request 
- Cross-user access → Return 404 Not Found
- Duplicate / invalid input → Return 400 Bad Request


## Data Ownership & Isolation
The user can access any object that their role is allowed to access. A role is allowed to access certain objects, but they can access any one of those objects (under their warehouse and company, of course).
| Rule | Requirement |
|------|-------------|
| **Read scope** | Filter query to only return data when `req.user.employee.role` equals `Inventory Clerk` or `Warehouse Manager` |
| **Write scope** | Allow update/delete only when `req.user.employee.role` equals `Inventory Clerk` or `Warehouse Manager` |
| **Create scope** | New `OrderLineItem` objects can only be created by a user whose `req.user.employee.role` equals `Inventory Clerk` or `Warehouse Manager` |
| **Cross-user access** | A resource that is not accessible by a `Inventory Clerk` or `Warehouse Manager` → `404` (not `403`) |
| **UI scope** | UI shows only data returned for the signed-in user |
| **Implementation** | Shared helper in `app/authorization/` — do not duplicate scope in every
controller |



## API Requirements
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/temporary/SupplierOrderLineItem/:id` | Yes | Retrieve all supplier order line items matching search query |
| `PUT` | `/warehouse/temporary/SupplierOrderLineItem/:id` | Yes | Edit an existing supplier order line item |
| `POST` | `/warehouse/temporary/SupplierOrderLineItem/:id` | Yes | Create a supplier order line item |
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
### View:OrderLineItemList — route name `/app/OrderLineItems`
- **Heading / Purpose:** "Order Line Items Overview" - displays all matching [Supplier/Customer]OrderLineItems.
- **Primary Action:** **Add New OrderLineItem** `add` - opens the creation dialog/form
- **Fields & Controls:**
    - Search input with `aria-label="Search OrderLineItem"`
    - Table/Grid displaying `totalPrice`, `Product.name`, and `qtyPerCase` (Product being retrieved using `upc`)
    - Item row actions: **Edit** (`aria-label="Edit OrderLineItem"`), **Deactivate** (`aria-label="Deactivate OrderLineItem"`)
- **Empty state:** "NoOrderLineItemfound. Click 'Add New OrderLineItem' to get started."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load OrderLineItem. Please refresh." on network or server failure.
**App chrome:**
- Does not add any links to this page on the MenuBar. This page is only meant for testing.


### View: Create/EditOrderLineItem- route `/app/OrderLineItems/[new|id]`

- **Heading / Purpose:** "Create/Edit OrderLineItem" - allows users to specify properties for a OrderLineItem.
- **Primary action** **"Save OrderLineItem"** `save` - validates inputs and submits `POST`/`PUT` payload.
- **Fields & Controls:**
    - Searchable dropdown (combobox): `Product.sku` (required, queries `GET /warehouse/CommonItems?search={input}`, displays `[SKU] - [Product Name]`, stores `sku` in `OrderLineItem` object) with `aria-label="Product Search"`
    - Input field: `price` (required, double, minimum 0) with `aria-label="Price"`
    - Input field: `cases` (required, integer, minimum 1) with `aria-label="Number of Cases"`
    - Input field: `qtyPerCase` (required, integer, minimum 1) with `aria-label="Quantity Per Case"`
    - Input field: `supplierOrderId` (required, integer, hidden if `isSupplierOrderLineItem` isn't checked) with `aria-label="PO Number"`
    - Input field: `customerOrderId` (required, integer, hidden if `isSupplierOrderLineItem` isn't checked) with `aria-label="Customer Order Number"`
    - Checkbox: `isSupplierOrderLineItem` (optional, boolean, defaults to checked) with `aria-label="Is Supplier Order Line Item"`
    - Checkbox: `active` (optional, boolean, defaults to checked) with `aria-label="Active"`
    - Secondary action: **"Cancel"** button - routes back to `/app/OrderLineItems`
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
* Anything beyond creating `OrderLineItem` objects that are floating out there in memory without any current purpose is out of scope for this feature.