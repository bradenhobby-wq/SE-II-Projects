# Feature: Receiving Shipments Maintenance
**Feature ID:** 6
**Branch pattern:** `feature/receiving_shipments_maintenance`
**Status:** Draft
**Created:** 2026-10-07
**Input:** Maintains the receiving of shipments - both verifying that the right items were received and putting those items away
**Depends on:** [Feature 4 — supplier order maintenance](feature-4-supplier-order-maintenance.md) [Feature 5 — bill of lading maintenance](feature-5-bill-of-lading-maintenance.md) [Feature 10 —OrderLineItemManagement](feature-10-order line item-management.md) [Feature 11 - User Authentication And Verification](feature-11-user-authentication-and-verification.md)

## User Stories
### US-6.1: Add Received Orders
**As a** shipping clerk or warehouse manager
**I want to** add a `ReceivedOrder`
**So that** I can keep our shipping log updated

**Priority:** P1
**Independent test:** Make a `ReceivedOrder` using a matching bill of lading and supplier order
**Acceptance scenarios:** see ### US-6.1 under Acceptance
Criteria

### US-6.2: Verify Shipment
**As a** shipping clerk or warehouse manager
**I want to** verify that the bill of lading matches the supplier order
**So that** we know if we received everything we ordered

**Priority:** P1
**Independent test:** Use the GUI to compare the BillOfLading with its matching SupplierOrder
**Acceptance scenarios:** see ### US-6.2 under Acceptance
Criteria

### US-6.3: Show Route For Putting Up Inventory
**As a** warehouse worker
**I want to** see an organized display of the locations of the items I am putting up
**So that** I can quickly navigate the warehouse when putting items away

**Priority:** P1
**Independent test:** Enter a bill of lading, click the button to see the optimized route, check that the route goes to the right place
**Acceptance scenarios:** see ### US-6.3 under Acceptance
Criteria

### US-6.4: See Missing Items
**As a** shipping clerk or warehouse manager
**I want to** see which items were missing from the shipment, if any
**So that** I can check the reliability of suppliers

**Priority:** P1
**Independent test:** Make a `ReceivedOrder` using a matching bill of lading and supplier order, request `ReceivedOrder.missingShipment`
**Acceptance scenarios:** see ### US-6.4 under Acceptance
Criteria

### US-6.5: Edit Received Orders
**As a** shipping clerk
**I want to** edit a `ReceivedOrder`
**So that** I can fix any mistakes that were made

**Priority:** P1
**Independent test:** Make a `ReceivedOrder` using a matching bill of lading and supplier order, edit the newly created `ReceivedOrder` and save changes
**Acceptance scenarios:** see ### US-6.5 under Acceptance
Criteria


## Requirements
### Functional Requirements
- **FR-001**: System MUST verify that each item in `BillOfLading.orders` matches the item in `SupplierOrder.order`. Any items that do not match will be stored in `SupplierOrderStatus.missingShipment
- **FR-002**: The optimized route must be generated on creation of the `ReceivedOrder` object. The shipping clerk must click on a button to see the optimized route
- **FR-003**: `optimizedRoute` will contain a list of aisle numbers row by row with the names of items on each row
- **FR-004**: The optimized route must show the aisles closest to the receiving door first. As the user scrolls down, they see the furthest aisles
- **FR-005**: Only aisles that are being stocked with items from the shipment show up on the optimized route
- **FR-006**: Verify that `BillOfLading.poNumber` matches `SupplierOrder.poNumber` when calling `ReceivedOrder.compare` 
- **FR-007**: `receivingDoor`, `order`, and `bill` are required to create a `ReceivedOrder`
- **FR-008**: Only shipping clerks and warehouse managers can edit, deactivate, or search received orders
- **FR-009**: When displaying the missing items, at least the unit cost, quantity, total cost, and name must be displayed for each item
- **FR-010**: Only the fields completed in the edit form are actually saved to the object
- **FR-011**: Only active objects are displayed in the UI
- **FR-012**: When a `ReceivedOrder` is created, it is added to the `receivedOrderHistory` list in the matching `Supplier`, i.e. the `Supplier` in the `SupplierOrder` form used to create the `ReceivedOrder`
- **FR-013**: `missingShipment` is created by comparing the `SupplierOrder` and `BillOfLading` matching the stored IDs. The iteration process is described in FR-014.
- **FR-014**: The `totalQty` of the order line item in the matching Bill of Lading Order Line Item (retrieved using `BillOfLadingLineItem.supplierOrderId`) is subtracted from the `totalQty` of the matching order line item (retrieved using `SupplierOrderLineItem.supplierOrderId`). If the result is <= 0, the `MissingSupplierOrderLineItem` object is not created

## Key Entities
- **ReceivedOrder**: Used to verify that all items were received on shipment and to assist warehouse worker is putting up the received shipment
## Data Model Requirements
### `ReceivedOrder` table
| Field | Type | Rules |
|-------|------|-------|
| `supplierOrderNumber` | INTEGER | Required |
| `billOfLadingNumber` | INTEGER | Required |
| `receivingDoor` | STRING(20) | Required |
| `fullShipmentReceived` | BOOLEAN | Default true |
| `optimizedRoute` | STRING LIST | See FR-002 through FR-005 |
| `id` | INTEGER PK | Auto-increment |

## Acceptance Criteria
### US-6.1 — Add Received Orders
#### Scenario: Correct Forms Entered
* **Given** a user has filled out the form to create a `ReceivedOrder`
* **And** the `BillOfLading` and `SupplierOrder` are for the same order
* **When** the user clicks the create button
* **Then** a `ReceivedOrder` is created
#### Scenario: Forms That Don't Match Entered
* **Given** a user has filled out the form to create a `ReceivedOrder`
* **And** the `BillOfLading` and `SupplierOrder` are NOT for the same order
* **When** the user clicks the create button
* **Then** an error is thrown
#### Scenario: User Exits The Form
* **Given** a user is filling out the form to create a `ReceivedOrder`
* **When** the user clicks the cancel button
* **Then** the GUI returns to the previous screen

### US-6.2 — Verify Shipment
#### Scenario: No Missing Shipment
* **Given** a `ReceivedOrder` object has been created with a matching `BillOfLading` and `SupplierOrder`
* **And** all ordered items were shipped
* **When** the user clicks the button to view the missing shipment
* **Then** the display says that there was no missing shipment
#### Scenario: Missing Shipment Shown
* **Given** a `ReceivedOrder` object has been created with a matching `BillOfLading` and `SupplierOrder`
* **And** not all ordered items were shipped
* **When** the user clicks the button to view the missing shipment

### US-6.3 — Show Route For Putting Up Inventory
#### Scenario: Correct Route Shown Upon Request
* **Given** a warehouse worker is logged in
* **When** the worker clicks the button to show the route
* **Then** a "map" of aisles with items to stock is displayed

### US-6.4 — See Missing Items
#### Scenario: Missing Items Shown
* **Given** a shipping clerk is logged in
* **And** a `ReceivedOrder` has been created
* **And** the shipment did NOT arrive with all of the ordered items
* **When** the clerk clicks the "See Items Missing From The Shipment" button
* **Then** the UI displays all of the missing items
#### Scenario: No Missing Items
* **Given** a shipping clerk is logged in
* **And** a `ReceivedOrder` has been created
* **And** the shipment did arrive with all of the ordered items
* **When** the clerk clicks the "See Items Missing From The Shipment" button
* **Then** the system tells the user that no items were missing from the shipment

### US-6.5 — Edit Received Orders
#### Scenario: Edit Successfully Saved
* **Given** a shipping clerk is logged in
* **And** a `ReceivedOrder` object exists
* **When** the clerk edits the object and clicks "Save"
* **Then** the changes are saved to the object
* **And** the UI returns to the previous screen
#### Scenario: User Cancels Edit
* **Given** a shipping clerk is logged in
* **And** a `ReceivedOrder` object exists
* **When** the clerk starts to edit the object but clicks "Cancel"
* **Then** the changes are not saved to the object
* **And** the UI returns to the previous screen


# Assumptions
- [Feature 4 — Supplier Orders Management](feature-4-supplier-orders-management.md) and [Feature 5 — Bills Of Lading Mainteance](feature-5-bills-of-lading-maintenance.md) need to be built before implementing this feature.
- Analysis on the received orders is not supposed to be built yet.

## Edge Cases
- Empty required field → Return 400 Bad Request 
- Cross-user access → Return 404 Not Found
- Duplicate / invalid input → Return 400 Bad Request


## Data Ownership & Isolation
The user can access any object that their role is allowed to access. A role is allowed to access certain objects, but they can access any one of those objects (under their warehouse and company, of course).
| Rule | Requirement |
|------|-------------|
| **Read scope** | Filter query to only return data when `req.user.employee.role` equals `Shipping Clerk` or `Warehouse Manager` |
| **Write scope** | Allow update/delete only when `req.user.employee.role` equals `Shipping Clerk` or `Warehouse Manager` |
| **Create scope** | New `Recieved Order` objects can only be created by a user whose `req.user.employee.role` equals `Shipping Clerk` or `Warehouse Manager` |
| **Cross-user access** | A resource that is not accessible by a `Shipping Clerk` → `404` (not `403`) |
| **UI scope** | UI shows only data returned for the signed-in user |
| **Implementation** | Shared helper in `app/authorization/` — do not duplicate scope in every
controller |



## API Requirements
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/ReceivedOrders/:id` | Yes | Retrieve all Received Orders matching search query |
| `PUT` | `/warehouse/ReceivedOrders/:id` | Yes | Edit an existing Received Order |
| `POST` | `/warehouse/ReceivedOrders/:id` | Yes | Create a Received Order |
**Create request body:**
```json
{
  "supplierOrderNumber": 5,
  "billOfLadingNumber": 5,
  "receivingDoor": "West"
}
```

Success response ( 200 / 201 ):
```json
{
  "supplierOrderNumber": 5,
  "billOfLadingNumber": 5,
  "receivingDoor": "West",
  "fullShipmentReceived": true,
  "id": 5,
}
```

Error response: 
* 400 Bad Request (No Matching SupplierOrder ID):
  { "message": "No Supplier Order with that ID" }
* 400 Bad Request (No Matching Bill of Lading ID):
  { "message": "No Bill of Lading with that ID" }
* 400 Bad Request (Empty Required Fields):
  { "message": "Required fields are not filled out by user" }

Not found / not owned: 404 (do not use 403 )


## Screen Requirements
### View: Received Orders List — route name `/app/ReceivedOrders`
- **Heading / Purpose:** "Received Orders Overview" - displays all matching Received Orders.
- **Primary Action:** **Add New Received Order** `add` - opens the creation dialog/form
- **Fields & Controls:**
    - Search input with `aria-label="Search Received Orders"`
    - Table/Grid displaying `fullShipmentRecieved`, `SupplierOrder.name` (`SupplierOrder` retrieved using `supplierOrderNumber`, `Supplier` retrieved using `supplierNumber`), `BillOfLading.ordername` (retrieved using `billOfLadingNumber`), and `missingShipment.totalPrice`
    - Item row actions: **Edit** (`aria-label="Edit Received Order"`),
- **Empty state:** "No Received Orders found. Click 'Add New Received Order' to get started."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load Received Orders. Please refresh." on network or server failure.
**App chrome:**
- Adds a link for "Received Orders" to the main menu


### View: Create/Edit Received Order - route `/app/ReceivedOrders/[new|id]`

- **Heading / Purpose:** "Create/Edit Received Order" - allows users to specify properties for a Received Order.
- **Primary action** **"Save Received Order"** `save` - validates inputs and submits `POST`/`PUT` payload.
- **Fields & Controls:**
    - Input field: `poNumber` (required, text) with `aria-label="PO Number"`
    - Input field: `receivingDoor` (required, text) with `aria-label="Receiving Door"`
    - Checkbox: `active` (optional, boolean, defaults to checked) with `aria-label="Active"`
    - Secondary action: **"Cancel"** button - routes back to `/app/ReceivedOrders`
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
* Displaying the optimized route on the worker's device/laptop/tablet. We just need to get the route generated as a string displayed on the console (using System.out.println or something) for now.
* Analysis on supplier shipping consistency ([Feature 17](./feature-17-supplier-reliability-grading.md))