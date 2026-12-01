# Feature: Barcode Scanning Maintenance
**Feature ID:** 14
**Branch pattern:** `feature/14-barcode-scanning-maintenance`
**Status:** Draft
**Created:** 2026-10-13
**Input:** Allows the barcode scanner to scan the barcode and perform the correct action 
**Depends on:** [Feature 6 — Receiving Shipments Maintenance](feature-6-receiving-shipments-maintenance.md), [Feature 8 — Customer Orders Management](feature-8-customer-orders-management.md)

## User Stories
### US-14.1: Scan Barcode
**As a** warehouse worker
**I want to** the system to receive the correct information when I scan barcodes
**So that** recording shipments is easier

**Priority:** P1
**Independent test:** Scan a barcode and verify that the correct information was stored in the `BarCodeScanner`. The `BarCodeScanner` actually performing the action is irrelevant for this story.
**Acceptance scenarios:** see ### US-14.1 under Acceptance
Criteria


### US-14.2: Update Inventory When Scanning Received Items
**As a** warehouse worker
**I want to** have the inventory system updated when I scan products received from a supplier
**So that** inventory can be updated quickly

**Priority:** P1
**Independent test:** Scan 5 barcodes that contain data for received shipment items. Verify that the `BillOfLading`, `SupplierOrder`, and `ReceivedOrder` were created correctly
**Acceptance scenarios:** see ### US-14.2 under Acceptance
Criteria


### US-14.3: Update Inventory When Scanning Shipped Items
**As a** warehouse worker
**I want to** have the inventory system updated when I scan products being shipped to a customer
**So that** inventory can be updated quickly

**Priority:** P1
**Independent test:** Scan 5 barcodes that contain data for a shipped customer item. Verify that the `CustomerOrder` object was created correctly.
**Acceptance scenarios:** see ### US-14.3 under Acceptance
Criteria


### US-14.4: Update Customer Order When Shipment Arrived
**As a** warehouse worker
**I want to** scan items' barcodes to record which items were received by the customer
**So that** customer orders can easily be updated for products that didn't arrive

**Priority:** P1
**Independent test:** Scan 5 barcodes that contain data for a shipped customer item in a customer order that has 6 items (so that one item is missing). Verify that the `CustomerOrder` missing shipment variable is updated.
**Acceptance scenarios:** see ### US-14.4 under Acceptance
Criteria

### US-14.5: Update Inventory When Scanning Items
**As the** warehouse worker
**I want to** update inventory when I scan an item when its received/shipped out
**So that** the inventory data is automatically updated when the inventory is received

**Priority:** P2
**Independent test:** Scan items for shipment and receiving. Make sure that the inventory is properly increased for receiving and propery decreased for shipment
**Acceptance scenarios:** see ### US-14.5 under Acceptance
Criteria


## Requirements
### Functional Requirements
- **FR-001**: Items will only be scanned when a supplier order is received and when a customer order is delivered
- **FR-002**: The warehouse worker will manually start an order by clicking "Receive Shipment" or "Customer Order" delivered. They will have to manually enter the Supplier/Customer order number from a provided order sheet, but everything else will be scanned. When an item is scanned, it will be added to the `orders` list of a `BillOfLading` or used to mark items off of the `missingMerchandise` list of a `CustomerOrder`.
- **FR-003**: Values for `upc` and `connected` are required to create a `BarCodeScanner`.
- **FR-004**: The barcode scan retrieves the upc code. The actual `UPC` object is retrieved using the upc code (since it's a primary key). The input fields are populated in by retrieving the `upc`, `qtyPerCase`, and `unitPrice` attributes from the `UPC` object.
- **FR-005**: Each time an item is scanned, the program checks if that `UPC` is already in the `orders[]` list (in Screen Requirements). If it is, then `orders[].cases` is incremented by one. If it isn't, it creates a new Merchandise object.
- **FR-006**: The merchandise list `orders[]` is only saved to the `BillOfLading` or `CustomerOrder` when the "Save" button is clicked. It is saved to the `BillOfLading` matching the `orderNumber` for the "Received Shipment" page. For the "Delivered Customer Order" page, it calls the function to mark delivered items off of `missingMerchandise`.

## Key Entities
- **BarCodeScanner**: Translates the barcode into an action to perform and the data to use.
## Data Model Requirements
### `BarCodeScanner` table
| Field | Type | Rules |
|-------|------|-------|
| `upc` | UPC | Required |
| `connected` | BOOLEAN | Required; default false |

## Acceptance Criteria

### US-14.1 — Scan Barcode
#### Scenario: Barcode Information Received In Proper Order
* **Given** an encoded barcode exists
* **And** a barcode scanner is connected to the system
* **When** the barcode is scanned
* **Then** a `BarCodeScanner` is created with the correct data
* **And** there was a clear separator between `actionId` and `request` in the barcode data
#### Scenario: Barcode Format Missing Separator
* **Given** an encoded barcode exists
* **And** a barcode scanner is connected to the system
* **When** the barcode is scanned
* **Then** a `BarCodeScanner` is created with the correct data
* **And** the system was not able to differentiate what is `actionId` and what is `request` in the barcode data

### US-14.2 — Update Inventory When Scanning Received Items
#### Scenario: Barcode Successfully Records Received Items
* **Given** an encoded barcode exists
* **And** `actionId` is 1
* **When** the barcode is scanned by a connected barcode scanner
* **Then** the received items are recorded into a `ReceivedOrder` object
* **And** the system responds "Items successfully received"
#### Scenario: Barcode Format Incompatible With Action
* **Given** an encoded barcode exists
* **And** `actionId` is 1
* **When** the barcode is scanned by a connected barcode scanner
* **And** the system cannot parse the `result` string to record the received items due to poor formatting
* **Then** the system does not create a `ReceivedOrder` object
* **And** the system responds "Invalid format for barcode data"

### US-14.3 — Update Inventory When Scanning Shipped Items
#### Scenario: Barcode Successfully Records Shipped Items
* **Given** an encoded barcode exists
* **And** `actionId` is 2
* **When** the barcode is scanned by a connected barcode scanner
* **Then** the shipped items are recorded into a `CustomerOrder` object
* **And** the system responds "Shipped items successfully recorded"
#### Scenario: Barcode Format Incompatible With Action
* **Given** an encoded barcode exists
* **And** `actionId` is 2
* **When** the barcode is scanned by a connected barcode scanner
* **And** the system cannot parse the `result` string to record the shipped items due to poor formatting
* **Then** the system does not create a `CustomerOrder` object
* **And** the system responds "Invalid format for receiving shipments"

### US-14.4 — Update Customer Order When Shipment Arrived
#### Scenario: Barcode Successfully Updates Customer Order
* **Given** an encoded barcode exists
* **And** `actionId` is 3
* **When** the barcode is scanned by a connected barcode scanner
* **Then** the `CustomerOrder` object is updated with any missing merchandise
* **And** the system responds "Missing items successfully recorded"
#### Scenario: Barcode Format Incompatible With Action
* **Given** an encoded barcode exists
* **And** `actionId` is 3
* **When** the barcode is scanned by a connected barcode scanner
* **And** the system cannot parse the `result` string to record the shipped items due to poor formatting
* **Then** the `CustomerOrder` object is not updated
* **And** the system responds "Invalid format for updating missing shipment"

### US-14.5 — Update Inventory When Scanning Items
#### Scenario: Warehouse worker scans received item into inventory slot
* **Given** a warehouse worker is authorized and an item exists
* **When** the worker scans the item being received
* **Then** an item is created with the inventory count of its Product class is incremented by one
* **And** the inventory slot is determined by the system and a serial number is generated
#### Scenario: Warehouse worker scans shipped item out
* **Given** a warehouse worker is authorized and an item exists
* **When** the worker scans the item being shipped
* **Then** the item is deactivated and the inventory count of its Product class is decremented by one
* **And** the inventory slot is determined by the system and a serial number is generated

# Assumptions
- [Feature 5 — Bills Of Lading Maintenance](feature-5-bills-of-lading-maintenance.md) and [Feature 8 — Customer Orders Management](feature-8-customer-orders-management.md) should already be built.
- Although products that are recieved and delivered can be automatically recorded, analysis on the performance of different products should not be automated yet.

## Edge Cases
- Empty required field → Return 400 Bad Request 
- Cross-user access → Return 404 Not Found
- Duplicate / invalid input → Return 400 Bad Request


## Data Ownership & Isolation
The user can access any object that their role is allowed to access. A role is allowed to access certain objects, but they can access any one of those objects (under their warehouse and company, of course).
| Rule | Requirement |
|------|-------------|
| **Read scope** | Filter query to only return data when `req.user.employee.role` equals `Warehouse Worker` or `Manager` |
| **Write scope** | Allow update/delete only when `req.user.employee.role` equals `Warehouse Worker` or `Manager` |
| **Create scope** | New orders can only be created by a user whose `req.user.employee.role` equals `Warehouse Worker` or `Manager` |
| **Cross-user access** | A resource that is not accessible by a `Warehouse Worker` or `Manager` → `404` (not `403`) |
| **UI scope** | UI shows only data returned for the signed-in user |
| **Implementation** | Shared helper in `app/authorization/` — do not duplicate scope in every
controller |



## API Requirements
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `PUT` | `/warehouse/orders/ReceivedShipment/:orderNumber` | Yes | Edit an existing received shipment |
| `POST` | `/warehouse/orders/ReceivedShipment/:orderNumber` | Yes | Create a received shipment |

| `PUT` | `/warehouse/orders/DeliveredCustomerOrder/:orderNumber` | Yes | Edit an existing delivery update|
| `POST` | `/warehouse/orders/DeliveredCustomerOrder/:orderNumber` | Yes | Create a deliery update |

**Create request body:**
```json
{
  "billOfLadingNumber": 4,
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
}
```

Success response ( 200 / 201 ):
```json
{
  "id": 3,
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
}
```

Error response: 
* 400 Bad Request (Empty Required Fields):
  { "message": "Required fields are not filled out by user" }

Not found / not owned: 404 (do not use 403 )


## Screen Requirements

Note: The following page is what the `Employee.role == "Warehouse Worker"` sees

### View: Order List — route name `/app/WarehouseWorker`
- **Heading / Purpose:** "Orders Overview" - displays all matching supplier orders.
- **Primary Action:** **Received Shipment** `received` - opens the creation dialog/form
- **Fields & Controls:**
    - Table/Grid displaying `orderName`, `orderDate`, `id`;
    - Item row actions: **Edit** (`aria-label="Edit"`),
- **Empty state:** "No Orders found. Click 'Received Shipment' to get started."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load orders. Please refresh." on network or server failure.
**App chrome:**
- This is the only page a "Warehouse Worker" has access to. Similar, but different, pages exist for other roles, but this page is only accessible by a warehouse worker.

Note: The following page is what the `Employee.role == "Driver"` sees
### View: Order List — route name `/app/Driver`
- **Heading / Purpose:** "Orders Overview" - displays all matching customer orders.
- **Secondary Action:** **Delivered Customer Order** `delivered` - opens the creation dialog/form
- **Fields & Controls:**
    - Table/Grid displaying `orderName`, `orderDate`, `id`;
    - Item row actions: **Edit** (`aria-label="Edit"`),
- **Empty state:** "No Orders found. Click `Delivered Customer Order` to get started."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load orders. Please refresh." on network or server failure.
**App chrome:**
- This is the only page a "Driver" has access to. Similar, but different, pages exist for other roles, but this page is only accessible by a warehouse worker.


### View: Create/Edit Received Shipment - route `/app/orders/ReceivedShipment/[new|id]`

- **Heading / Purpose:** "Received Shipment" - allows warehouse workers to specify properties for a received shipment, which will update `orders` for the matching `BillOfLading`.
- **Primary action** **"Save Received Shipment"** `save` - validates inputs and submits `POST`/`PUT` payload.
- **Fields & Controls:**
    - Input field: `orderNumber` (required, text) with `aria-label="Enter Supplier Order Number"`
    - Repeating group: `orders[]` (required, minimum 1 item; dynamically added/removed)
        - Input field: `orders[].upc` (required, text, retrieved via barcode scan) with `aria-label="UPC"`
        - Input field: `orders[].cases` (initialized at 1, incremented by 1 each subsequent time an item with the matching UPC is scanned) with `aria-label="Number of Cases"`
        - Input field: `orders[].qtyPerCase` (required, integer, retrieved via barcode scan) with `aria-label="Quantity Per Case"`
        - Input field: `orders[].price` (required, decimal, retrieved via barcode scan) with `aria-label="Unit Price"`
    - Button: `removeMerchandise` (removes this row from `order[s]`) with `aria-label="Remove Item"`
    - Secondary action: **"Cancel"** button - routes back to `/app/orders`
- **Empty State:** N/A (blank form for creation and loaded form for editing)
- **Loading / error:**
    - Field error messages for invalid input; `v-alert type="error">` at top of page with message "Invalid input in [Field_Name]"
    - Error messages for empty input in required fields; `v-alert type="error">` at top of page with message "Must fill out [Field_Name]"

### View: Delivered Customer Order - route `/app/orders/DeliveredCustomerOrder/[new|id]`

- **Heading / Purpose:** "Delivered Customer Order" - allows warehouse workers to specify properties for a delivered customer order, which will mark delivered items off of `missingMerchandise` `CustomerOrder`.
- **Primary action** **"Save Changes"** `save` - validates inputs and submits `POST`/`PUT` payload.
- **Fields & Controls:**
    - Input field: `orderNumber` (required, text) with `aria-label="Enter Customer Order Number"`
    - Repeating group: `orders[]` (required, minimum 1 item; dynamically added/removed)
        - Input field: `orders[].upc` (required, text, retrieved via barcode scan) with `aria-label="UPC"`
        - Input field: `orders[].cases` (initialized at 1, incremented by 1 each subsequent time an item with the matching UPC is scanned) with `aria-label="Number of Cases"`
        - Input field: `orders[].qtyPerCase` (required, integer, retrieved via barcode scan) with `aria-label="Quantity Per Case"`
        - Input field: `orders[].price` (required, decimal, retrieved via barcode scan) with `aria-label="Unit Price"`
    - Button: `removeMerchandise` (removes this row from `orders[]`) with `aria-label="Remove Item"`
    - Checkbox: `orderDelivered` (optional, boolean, defaults to unchecked) with `aria-label="Order Delivery Complete"`
    - Secondary action: **"Cancel"** button - routes back to `/app/orders`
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
* This feature deals with processing the information when it is received from a barcode scanner. Connecting the barcode information and processing it is a different problem.