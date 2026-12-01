# Feature: Common Inventory Items Management
**Feature ID:** 1
**Branch pattern:** `feature/common_inventory_items_management`
**Status:** Draft
**Created:** 2026-10-01
**Input:** Maintain items that are commonly purchased for inventory - includes identifying attributes like identifaction codes, price, and product descriptions
**Depends on:** [Feature 11 — User Authentication and Verification](feature-11-user-authentication-and-verification.md)

## User Stories
### US-1.1: Add Common Inventory Items
**As a** inventory clerk
**I want to** easily add information about inventory items that we commonly purchase
**So that** ordering new inventory is simpler

**Priority:** P1
**Independent test:** Clerk calls `Product.add`with all required variables; Clerk calls `CommonItems.add` with the created product, product appears in `CommonItems.list`
**Acceptance scenarios:** see ### US-1.1 under Acceptance
Criteria

### US-1.2: Edit Common Inventory Items
**As a** inventory clerk
**I want to** easily edit information about inventory items that we frequently purchase
**So that** inventory orders use up-to-date information

**Priority:** P1
**Independent test:** Clerk calls `Product.edit` with the variables they want to change; edits appear in `CommonItems.list`
**Acceptance scenarios:** see ### US-1.2 under Acceptance
Criteria

### US-1.3: Deactivate Common Inventory Items
**As a** inventory clerk
**I want to** deactivate inventory items that we no longer purchase from the list
**So that** the common inventory list isn't too cluttered

**Priority:** P1
**Independent test:** Clerk calls `Product.delete` with the product they want to deactivate; product no longer appears in `CommonItems.list`
**Acceptance scenarios:** see ### US-1.3 under Acceptance
Criteria

### US-1.4: Search Products By Name or UPC
**As a** inventory clerk or shipping clerk
**I want to** be able to easily find the information of a certain product
**So that** I can access product information when I need to

**Priority:** P2
**Independent test:** Clerk calls `CommonItems.search` with a name; products in `CommonItems.list` with a matching (or similar) name show up
**Acceptance scenarios:** see ### US-1.4 under Acceptance
Criteria

## Requirements
### Functional Requirements
- **FR-001**: ONLY inventory clerks CAN ACCESS all of the CommonItems functions
- **FR-002**: The sku and upc MUST be unique on every instance
- **FR-003**: minStock MUST be less than maxStock
- **FR-004**: salesPrice MUST be rounded to two decimal places when displayed
- **FR-005**: search results MUST appear before 10 seconds have passed from the search query
- **FR-006**: Only the fields completed in the edit form are actually saved to the object
- **FR-007**: Only active `Product` and `CommonItems` are displayed in the UI
- **FR-008**: To edit the active variable, the employee must click a checkbox to turn it off. A textfield would risk invalid input and would be unnecessary
- **FR-009**: Each product must have at least one UPC, but it could have multiple UPCs to refer to different quantities of the product in one case, which also might have different unit prices.

## Key Entities
- **CommonItems**: Contains a list of Products. Is meant to provide quick access to products commonly purchased
- **Product**: Description of an item that the warehouse might purchase.
## Data Model Requirements
### `Product` table
| Field | Type | Rules |
|-------|------|-------|
| `minStock` |INTEGER | Required |
| `maxStock` |INTEGER | Required |
| `currentStock` |INTEGER | Required |
| `sku` | STRING(30) PK | Required, unique |
| `upcs` | STRING(30) LIST | Required, minimum 1 |
| `name` | STRING(30) | Required; unique |
| `productDescription` | STRING(100) | Required |
| `salesPrice` | DOUBLE | Required |
| `supplierNumber` | STRING(30) | Optional |
| `active` | BOOLEAN | Default true |

### `UPC` table
| Field | Type | Rules |
|-------|------|-------|
| `sku` | STRING(30) | Required |
| `upc` | STRING(30) PK | Required, unique |
| `qtyPerCase` | INTEGER | Required |
| `unitPrice` | DOUBLE | Required |
| `totalPrice` | DOUBLE | Equals `qtyPerCase` * `unitPrice` |

### `CommonItems` table
| Field | Type | Rules |
|-------|------|-------|
| `products` | PRODUCT LIST | Required |
| `productCount` | INTEGER | Auto-increment with additions to `products` |


## Acceptance Criteria

### US-1.1 — Add Common Inventory Items
#### Scenario: Product Successfully Added
* **Given** An inventory clerk is logged in and authorized
* **When** they submit a request to add a `Product` to `CommonItems` with all of the required fields filled in
* **Then** the system responds "Product successfully added"
* **And** the product's information is saved to `CommonItems`
#### Scenario: System Doesn't Allow Duplicate SKUs or UPCs
* **Given** An inventory clerk is logged in and authorized
* **When** they try to add a `Product` with a SKU or UPC that is already in use
* **Then** the system does not allow the `Product` to be created
* **And** the system responds "SKU or UPC already in use"

### US-1.2 — Edit Common Inventory Items
#### Scenario: Edits on Item Saved
* **Given** An inventory clerk is logged in and authorized
* **When** they save changes to a `Product`
* **Then** the changes are saved on the `CommonItems` page
* **And** the system responds "Product successfully saved"
#### Scenario: System Doesn't Allow Duplicate SKUs or UPCs
* **Given** An inventory clerk is logged in and authorized
* **When** they try to edit a `Product` to a SKU or UPC that is already in use
* **Then** the system does not allow the `Product` to be changed
* **And** the system responds "SKU or UPC already in use"

### US-1.3 — Deactivate Common Inventory Items
#### Scenario: Item Successfully Deactivated
* **Given** An inventory clerk is logged in and authorized
* **When** they deactivate a `Product`
* **Then** `active` is changed to false
* **And** the `Product` no longer appears on the `CommonItems` page

### US-1.4 — Search Products By Name or UPC
#### Scenario: Relevant Search Results appear
* **Given** an inventory clerk or shipping clerk is logged in and authorized
* **When** they search for a `Product` by any of its attributes except for `primarySupplier` or `active`
* **Then** exact matches appear first, followed by partial matches
* **And** there are at max 20 search results

# Assumptions
- [Feature 11 — User Authentication and Verification](feature-11-user-authentication-and-verification.md) should already be built and a couple of accounts should be created for testing purposes.
- The point of this feature is just to create products that can easily be searched and modified. No analysis, sales, or shipping can be done to these products yet.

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
| **Create scope** | New `Product` objects can only be created by a user whose `req.user.employee.role` equals `Inventory Clerk` or `Manager` |
| **Cross-user access** | A resource that is not accessible by a `Inventory Clerk` or `Manager` → `404` (not `403`) |
| **UI scope** | UI shows only data returned for the signed-in user |
| **Implementation** | Shared helper in `app/authorization/` — do not duplicate scope in every
controller |



## API Requirements
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/CommonItems/:sku` | Yes | Retrieve all products matching search query |
| `PUT` | `/warehouse/CommonItems/:sku` | Yes | Edit an existing product |
| `POST` | `/warehouse/CommonItems/:sku` | Yes | Create a product |
**Create request body:**
```json
{
  "name": "GTA 6",
  "sku": "WDG-100",
  "upc": "880123456789",
  "productDescription": "So it's not stuck in perpetual development?",
  "minStock": 10,
  "maxStock": 100,
  "currentStock": 25,
  "salesPrice": 79.99,
  "supplierNumber": "ASJ-12",
}
```

Success response ( 200 / 201 ):

```json
{
  "name": "GTA 6",
  "sku": "WDG-100",
  "upc": "880123456789",
  "productDescription": "So it's not stuck in perpetual development?",
  "minStock": 10,
  "maxStock": 100,
  "currentStock": 25,
  "salesPrice": 19.99,
  "supplierNumber": "ASJ-12",
  "active": false,
  "userId": 5
}
```

Error response: 
* 400 Bad Request (Duplicate Entry):
  { "message": "SKU or UPC already in use" }
* 400 Bad Request (Empty Required Fields):
  { "message": "Required fields are not filled out by user" }

Not found / not owned: 404 (do not use 403 )


## Screen Requirements
### View: Common Items List — route name `/app/CommonItems`
- **Heading / Purpose:** "Common Items Overview" - displays all matching Products.
- **Primary Action:** **Add New Common Item** `add` - opens the creation dialog/form
- **Fields & Controls:**
    - Search input with `aria-label="Search Common Items"`
    - Table/Grid displaying `name`, `productDescription`, `salesPrice`, and `currentStock`
    - Item row actions: **Edit** (`aria-label="Edit Common Item"`), **Deactivate** (`aria-label="Deactivate Common Item"`)
- **Empty state:** "No Common Items found. Click 'Add New Common Item' to get started."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load Common Items. Please refresh." on network or server failure.
**App chrome:**
- Adds a link for "Common Items" to the main menu


### View: Create/Edit Item - route `/app/CommonItems/[new|sku]`

- **Heading / Purpose:** "Create/Edit Common Items" - allows users to specify properties for a `Product`.
- **Primary action** **"Save Common Items"** `save` - validates inputs and submits `POST`/`PUT` payload.
- **Fields & Controls:**
    - Input field: `minStock` (required, integer, minimum 1) with `aria-label="Minimum Stock"`
    - Input field: `maxStock` (required, integer, minimum 1) with `aria-label="Maximum Stock"`
    - Input field: `currentStock` (required, integer, minimum 0) with `aria-label="Current Stock"`
    - Input field: `sku` (required, text) with `aria-label="SKU"`
    - Repeating group: `upcs[]` (required, minimum 1 item; dynamically added/removed; `sku` for each `UPC` = `sku` entered in `sku` input field)
        - Input field: `upcs[].upc` (required, text) with `aria-label="UPC"`
        - Input field: `upcs[].qtyPerCase` (required, integer, min 1) with `aria-label="Quantity Per Case"`
        - Input field: `upcs[].price` (required, decimal, min 0.01) with `aria-label="Unit Price"`
    - Button: `removeUpc` (removes this row from `upcs[]`) with `aria-label="Remove UPC"`
    - Input field: `name` (required, text) with `aria-label="Name"`
    - Input field: `productDescription` (required, text) with `aria-label="Product Description"`
    - Input field: `salesPrice` (required, double, minimum 0) with `aria-label="Sale Price"`
    - Input field: `supplierNumber` (optional, text) with `aria-label="Supplier Number"`
    - Checkbox: `active` (optional, boolean, defaults to checked) with `aria-label="Active"`
    - Secondary action: **"Cancel"** button - routes back to `/app/CommonItems`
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
* Supplier class shouldn't exist, so `supplierNumber` will not link to anything yet
* The products are not assigned to a warehouse or given an inventory slot yet.