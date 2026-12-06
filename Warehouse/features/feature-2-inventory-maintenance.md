# Feature: Inventory Maintenance
**Feature ID:** 2
**Branch pattern:** `feature/inventory_maintenance`
**Status:** Draft
**Created:** 2026-09-27
**Input:** Maintain inventory in the warehouse - add, update, deactivate, order more - with a list of products and items (which are the products currently in stock)
**Depends on:**: [Feature 1 - Common Inventory Items Management](feature-1-common-inventory-items.md) [Feature 11 - User Authentication And Verification](feature-11-user-authentication-and-verification.md) [Feature 14 - Barcode Scanning Maintenance](feature-14-barcode-scanning-maintenance.md)

## User Stories
### US-2.1: Add Items to Inventory
**As a** Inventory clerk
**I want to** be able to add products to the inventory list
**So that** we can know which items are in stock

**Priority:** P1
**Independent test:** Navigate on the UI to the page where you add items to inventory and add new items
**Acceptance scenarios:** see ### US-2.1 under Acceptance
Criteria

### US-2.2: Search for Items in Inventory
**As a** Inventory clerk
**I want to** be able to search for items in inventory
**So that** I can access their information

**Priority:** P2
**Independent test:** Search for an item based on an attribute and view its information
**Acceptance scenarios:** see ### US-2.2 under Acceptance
Criteria

### US-2.3: Edit Items in Inventory
**As a** Inventory clerk
**I want to** be able to edit items in inventory
**So that** the inventory data is up-to-date

**Priority:** P1
**Independent test:** Search for an item, edit its information
**Acceptance scenarios:** see ### US-2.2 under Acceptance
Criteria

### US-2.4: Deactivate Items in Inventory
**As a** Inventory clerk
**I want to** have the system automatically deactivate products from the inventory list when a product's in stock value equals zero
**So that** the inventory data only displays products in stock

**Priority:** P1
**Independent test:** Search for an item, change it's in stock number to zero, watch the item get removed from the inventory list
**Acceptance scenarios:** see ### US-2.3 under Acceptance
Criteria



## Requirements
### Functional Requirements
- **FR-001**: System MUST not have any duplicate serial numbers
- **FR-002**: A `Item` is created from the page where you view a `Product`
- **FR-002**: An Item MUST include an inventory slot, serial number, aisle number, and a reference to a Product object
- **FR-003**: When searching for an item, the options for attributes to search by MUST only include the SKU, UPC, serial number, or name. These are all found in the Product object "product"
- **FR-004**: When clicking on an item that shows up in the search, all of the item's attributes should be displayed
- **FR-005**: System MUST allow authorized employees to add, update, or deactivate the Inventory List
- **FR-006**: System MUST group all Items with the same Product together unless the serial number is specified in the search
- **FR-007**: When an Item is created, the Product attribute "inventoryCount" MUST be updated. This attribute must be Static so that every instance has the accurate inventoryCount
- **FR-008**: search results MUST appear before 10 seconds have passed from the search query
- **FR-007**: Only the fields completed in the edit form are actually saved to the object
- **FR-008**: Only active objects are displayed in the UI
- **FR-009**: Only inventory clerks and warehouse managers are allowed to add, edit, or deactivate an `Item`

## Key Entities
- **Item**: While a Product is a description of a possible inventory item, an Item represents an individual package. An Item will be created every time a product is received.
## Data Model Requirements
### `InventoryItems` table
| Field | Type | Rules |
|-------|------|-------|
| `items` | ITEM LIST |Required, mutable |

### `Item` table
| Field | Type | Rules |
|-------|------|-------|
| `inventorySlot` | STRING(50) |Required, unique |
| `aisleNumber` | INTEGER | Required |
| `serialNumber` | STRING(50) | Required, unique |
| `productId` | STRING(30) | Required, retrieved from the `Product.sku` the `Item` is created from |
| `id` | INTEGER PK | Auto-increment |
| `active` | BOOLEAN | Default true |

## Acceptance Criteria

### US-2.1 — Add Items to Inventory
#### Scenario: Item Successfully Added
* **Given** An inventory clerk or warehouse manager is authorized
* **And** a product exists
* **When** the clerk enters an item specifying the product, serial number, and inventory slot
* **Then** the inventory list updates correctly
#### Scenario: Clerk cannot add Item with existing Serial Number
* **Given** An inventory clerk or warehouse manager is authorized
* **When** the clerk enters an item specifying the product, serial number, and inventory slot
* **And** the serial number is already used
* **Then** the system throws 'DuplicateException'

### US-2.2 — Search for Items in Inventory
#### Scenario: Can Search for Items
* **Given** an inventory clerk or warehouse manager is authorized
* **And** the clerk searches for an item based on any of it's attributes except for `active`
* **When** the clerk presses the search button
* **Then** exact matches appear at the top, followed by partial matches
* **And** there are no more than 10 search results

### US-2.3 — Edit Items in Inventory
#### Scenario: Item Successfully Updated
* **Given** an inventory clerk or warehouse manager is authorized and an item exists
* **When** the clerk edits the item's information
* **Then** the inventory list shows the correct item information
#### Scenario: Clerk cannot change item to an in-use serial number
* **Given** the inventory clerk or warehouse manager is authorized and an item exists
* **When** the clerk edits the item's information, changing the serial number of the product
* **And** the serial number is already in use
* **Then** the system throws 'DuplicateException'

### US-2.4 — Deactivate Items in Inventory
#### Scenario: Clerk deactivates item
* **Given** an inventory clerk or warehouse manager is authorized and an item exists
* **When** the clerk deactivates an item
* **Then** `active` is changed to false
* **And** the item no longer appears on the items page



# Assumptions
- [Feature 11 — User Authentication and Verification](feature-11-user-authentication-and-verification.md) should already be built and a couple of accounts should be created for testing purposes.
- This feature will tie products to an inventory slot. However, this feature is not supposed to display a map of the products' locations in the warehouse.

## Edge Cases
- Empty required field → Return 400 Bad Request 
- Cross-user access → Return 404 Not Found
- Duplicate / invalid input → Return 400 Bad Request


## Data Ownership & Isolation
The user can access any object that their role is allowed to access. A role is allowed to access certain objects, but they can access any one of those objects (under their warehouse and company, of course).
| Rule | Requirement |
|------|-------------|
| **Read scope** | Filter query to only return data when `req.user.employee.role` equals `Inventory Clerk` or `Warehouse Manager` |
| **Write scope** | Allow update/delete only when `req.user.employee.role` equals `Inventory Clerk` |
| **Create scope** | New `Item` objects can only be created by a user whose `req.user.employee.role` equals `Inventory Clerk` |
| **Cross-user access** | A resource that is not accessible by a `Inventory Clerk`or `Warehouse Manager` → `404` (not `403`) |
| **UI scope** | UI shows only data returned for the signed-in user |
| **Implementation** | Shared helper in `app/authorization/` — do not duplicate scope in every
controller |



## API Requirements
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/inventory/:id` | Yes | Retrieve all items matching search query |
| `PUT` | `/warehouse/inventory/:id` | Yes | Edit an existing item |
| `POST` | `/warehouse/inventory/:id` | Yes | Create an item |
**Create request body:**
```json
{
  "inventorySlot": "A-18",
  "aisleNumber": 5,
  "serialNumber": "GWERG-23890",
}
```

Success response ( 200 / 201 ):
```json
{
  "productId": "ASF-1289",
  "aisleNumber": 5,
  "serialNumber": "GWERG-23890",
  "active": true,
  "id": 1,
  "userId": 5
}
```

Error response: 
* 400 Bad Request (Duplicate Entry):
  { "message": "Serial number already in use" }
* 400 Bad Request (Empty Required Fields):
  { "message": "Required fields are not filled out by user" }

Not found / not owned: 404 (do not use 403 )


## Screen Requirements
### View: Inventory Items List — route name `/app/CommonItems/InventoryItems`
- **Heading / Purpose:** "Inventory Items Overview" - displays all matching Items.
- **Primary Action:** **Add New Inventory Item** `add` - opens the creation dialog/form
- **Fields & Controls:**
    - Search input with `aria-label="Search Inventory Items"`
    - Table/Grid displaying `productName`, `inventorySlot`, `aisleNumber`, and `serialNumber`; `productName` being retrieved from the `Product` matching `productId`
    - Item row actions: **Edit** (`aria-label="Edit Inventory Item"`), **Deactivate** (`aria-label="Deactivate Inventory Item"`)
- **Empty state:** "No Inventory Items found. Click 'Add New Inventory Item' to get started."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load Inventory Items. Please refresh." on network or server failure.
**App chrome:**
- Does not add any links to this page on the MenuBar. This page is only meant for testing.


### View: Create/Edit Item - route `/app/InventoryItems/[new|id]`

- **Heading / Purpose:** "Create/Edit Inventory Items" - allows users to specify properties for an `Item`.
- **Primary action** **"Save Inventory Item"** `save` - validates inputs and submits `POST`/`PUT` payload.
- **Fields & Controls:**
    - Input field: `inventorySlot` (required, text) with `aria-label="Inventory Slot"`
    - Input field: `aisleNumber` (required, text) with `aria-label="Aisle Number"`
    - Input field: `serialNumber` (required, text) with `aria-label="Serial Number"`
    - Checkbox: `active` (optional, boolean, defaults to checked) with `aria-label="Active"`
    - Secondary action: **"Cancel"** button - routes back to `/app/InventoryItems`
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
* Even though an `Item` stores an `inventorySlot`, it should not be able to map out the items in a store. That is a problem solved by ([Feature 14](./feature-14-barcode-scanning-maintenance.md))