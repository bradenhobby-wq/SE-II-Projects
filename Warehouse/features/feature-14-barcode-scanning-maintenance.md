# Feature: Barcode Scanning Maintenance
**Feature ID:** 14
**Branch pattern:** `feature/14-barcode-scanning-maintenance`
**Status:** Draft
**Created:** 2026-10-13
**Input:** Allows the barcode scanner to scan the barcode and perform the correct action 
**Depends on:** [Feature 6 — Receiving Shipments Maintenance](feature-6-receiving-shipments-maintenance.md), [Feature 8 — Customer Orders Management](feature-8-customer-orders-management.md)

## User Stories
### US-14.1: Update Inventory When Scanning Items
**As a** warehouse worker
**I want to** have the system record the UPC of a product when I scan the product's barcode
**So that** inventory can be updated quickly

**Priority:** P1
**Independent test:** Scan 5 barcodes that contain data for received shipment items. Verify that the correct information is recorded.
**Acceptance scenarios:** see ### US-14.2 under Acceptance
Criteria


### US-14.2: Update Inventory Without Duplicates
**As a** warehouse worker
**I want to** be able to scan items multiple times without duplicate rows
**So that** orders can be created properly

**Priority:** P1
**Independent test:** Scan 5 barcodes that contain data for a shipped customer item. Scan each barcode 4 times and check that they were added correctly.
**Acceptance scenarios:** see ### US-14.3 under Acceptance
Criteria


### US-14.3: Update Customer Order When Shipment Arrived
**As a** warehouse worker
**I want to** scan items' barcodes to record which items were received by the customer
**So that** customer orders can easily be updated for products that didn't arrive

**Priority:** P1
**Independent test:** Scan 5 barcodes that contain data for a shipped customer item in a customer order that has 6 items (so that one item is missing). Verify that the `CustomerOrder` missing shipment variable is updated.
**Acceptance scenarios:** see ### US-14.4 under Acceptance
Criteria


## Requirements
### Functional Requirements
- **FR-001**: Items will only be scanned when a supplier order is received and when a customer order is delivered
- **FR-002**: The warehouse worker will manually start an order by clicking "Receive Shipment" or "Customer Order" delivered. They will have to manually enter the Supplier/Customer order number from a provided order sheet, but everything else will be scanned. When an item is scanned, it will be added to the `orders` list of a `BillOfLading` or used to mark items off of the `missingOrderLineItem` list of a `CustomerOrder`.
- **FR-003**: Scanning a barcode inputs the string into the current input field
- **FR-004**: If the scanned upc is already in orders[], increment `orders[].cases` by 1. Otherwise, create a new row
- **FR-005**: The order line item list `orders[]` is only saved to the `BillOfLading` or `CustomerOrder` when the "Save" button is clicked. It is saved to the `BillOfLading` matching the `poNumber` for the "Received Shipment" page. For the "Delivered Customer Order" page, it calls the function to mark delivered items off of `missingOrderLineItem`.

## Key Entities
- **BarCodeScanner**: Translates the barcode into an action to perform and the data to use.

## Acceptance Criteria


### US-14.1 — Update Inventory When Scanning Received Items
#### Scenario: Lookup Product Details via Scanned UPC
* **Given** a worker is on the Received Shipment or Delivered Customer Order form and a valid UPC exists
* **When** the worker scans a barcode into the upc input field
* **Then** the system fetches the matching UPC record and auto-populates qtyPerCase and unitPrice
#### Scenario: Invalid UPC Scanned
* **Given** a worker is on the Received Shipment or Delivered Customer Order form and a barcode is encoded with an unreccorded upc
* **When** the worker scans a barcode into the `upc input field
* **Then** the system displays <v-alert type="error"> with "UPC not found" and does not add a row to orders[]

### US-14.2 — Update Inventory When Scanning Shipped Items
#### Scenario: Increment Line Item Quantity on Duplicate Scan
* **Given** a UPC already exists in the current form's orders[] list with cases = 1
* **When** the worker scans the same barcode again
* **Then** orders[].cases increments to 2 instead of creating a duplicate row
#### Scenario: Barcode Format Incompatible With Action
* **Given** an encoded barcode exists
* **And** `actionId` is 2
* **When** the barcode is scanned by a connected barcode scanner
* **And** the system cannot parse the `result` string to record the shipped items due to poor formatting
* **Then** the system does not create a `CustomerOrder` object
* **And** the system responds "Invalid format for receiving shipments"

### US-14.3 — Update Customer Order When Shipment Arrived
#### Scenario: Barcode Successfully Updates Customer Order
* **Given** an encoded barcode exists
* **And** `actionId` is 3
* **When** the barcode is scanned by a connected barcode scanner
* **Then** the `CustomerOrder` object is updated with any missing order line item
* **And** the system responds "Missing items successfully recorded"
#### Scenario: Barcode Format Incompatible With Action
* **Given** an encoded barcode exists
* **And** `actionId` is 3
* **When** the barcode is scanned by a connected barcode scanner
* **And** the system cannot parse the `result` string to record the shipped items due to poor formatting
* **Then** the `CustomerOrder` object is not updated
* **And** the system responds "Invalid format for updating missing shipment"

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
| **Read scope for `/app/Driver`** | Filter query to only return data when `req.user.employee.role` equals `Driver` or `Warehouse Manager` |
| **Write scope for `/app/Driver`** | Allow update/delete only when `req.user.employee.role` equals `Driver` or `Warehouse Manager` |
| **Create scope for `/app/Driver`** | New orders can only be created by a user whose `req.user.employee.role` equals `Driver` or `Warehouse Manager` |
| **Read scope for `/app/WarehouseWorker`** | Filter query to only return data when `req.user.employee.role` equals `Warehouse Worker` or `Warehouse Manager` |
| **Write scope for `/app/WarehouseWorker`** | Allow update/delete only when `req.user.employee.role` equals `Warehouse Worker` or `Warehouse Manager` |
| **Create scope for `/app/WarehouseWorker`** | New orders can only be created by a user whose `req.user.employee.role` equals `Warehouse Worker` or `Warehouse Manager` |
| **Cross-user access** | A "Driver" tries to access /app/WarehouseWorker or a "Warehouse Worker" tries to access/app/Driver → `404` (not `403`) |
| **UI scope** | UI shows only data returned for the signed-in user |
| **Implementation** | Shared helper in `app/authorization/` — do not duplicate scope in every
controller |



## API Requirements
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/upc/:upc` |	Yes	| Retrieve upc, qtyPerCase, and unitPrice for a scanned barcode |
| `PUT` | `/warehouse/orders/ReceivedShipment/:poNumber` | Yes | Edit an existing received shipment |
| `POST` | `/warehouse/orders/ReceivedShipment/:poNumber` | Yes | Create a received shipment |

| `PUT` | `/warehouse/orders/DeliveredCustomerOrder/:poNumber` | Yes | Edit an existing delivery update|
| `POST` | `/warehouse/orders/DeliveredCustomerOrder/:poNumber` | Yes | Create a deliery update |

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
    - Table/Grid displaying `orderDate`, `id`;
    - Item row actions: **Edit** (`aria-label="Edit"`),
- **Empty state:** "No Orders found. Click 'Received Shipment' to get started."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load orders. Please refresh." on network or server failure.
**App chrome:**
- This is the only page a "Warehouse Worker" has access to. Similar, but different, pages exist for other roles, but this page is only accessible by a warehouse worker.

Note: The following page is what the `Employee.role == "Driver"` sees
### View: Order List — route name `/app/Driver`
- **Heading / Purpose:** "Orders" - displays all matching customer orders.
- **Secondary Action:** **Delivered Customer Order** `delivered` - opens the creation dialog/form
- **Fields & Controls:**
    - Table/Grid displaying `orderDate`, `id`;
    - Item row actions: **Edit** (`aria-label="Edit"`),
- **Empty state:** "No Orders found. Click `Delivered Customer Order` to get started."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load orders. Please refresh." on network or server failure.
**App chrome:**
- This is the only page a "Driver" has access to. Similar, but different, pages exist for other roles, but this page is only accessible by a warehouse worker.


### View: Create/Edit Received Shipment - route `/app/orders/ReceivedShipment/[new|id]`

- **Heading / Purpose:** "Received Shipment" - allows warehouse workers to specify properties for a received shipment, which will update `orders` for the matching `BillOfLading`.
- **Primary action** **"Save Received Shipment"** `save` - validates inputs and submits `POST`/`PUT` payload.
- **Fields & Controls:**
    - Input field: `poNumber` (required, text) with `aria-label="Enter Supplier Order Number"`
    - Repeating group: `orders[]` (required, minimum 1 item; dynamically added/removed)
        - Input field: `orders[].upc` (required, text, retrieved via barcode scan) with `aria-label="UPC"`
        - Input field: `orders[].cases` (initialized at 1, incremented by 1 each subsequent time an item with the matching UPC is scanned) with `aria-label="Number of Cases"`
        - Input field: `orders[].qtyPerCase` (required, integer, retrieved via barcode scan) with `aria-label="Quantity Per Case"`
        - Input field: `orders[].price` (required, decimal, retrieved via barcode scan) with `aria-label="Unit Price"`
    - Button: `removeOrderLineItem` (removes this row from `order[s]`) with `aria-label="Remove Item"`
    - Secondary action: **"Cancel"** button - routes back to `/app/orders`
- **Empty State:** N/A (blank form for creation and loaded form for editing)
- **Loading / error:**
    - Field error messages for invalid input; `v-alert type="error">` at top of page with message "Invalid input in [Field_Name]"
    - Error messages for empty input in required fields; `v-alert type="error">` at top of page with message "Must fill out [Field_Name]"

### View: Delivered Customer Order - route `/app/orders/DeliveredCustomerOrder/[new|id]`

- **Heading / Purpose:** "Delivered Customer Order" - allows warehouse workers to specify properties for a delivered customer order, which will mark delivered items off of `missingOrderLineItem` `CustomerOrder`.
- **Primary action** **"Save Changes"** `save` - validates inputs and submits `POST`/`PUT` payload.
- **Fields & Controls:**
    - Input field: `poNumber` (required, text) with `aria-label="Enter Customer Order Number"`
    - Repeating group: `orders[]` (required, minimum 1 item; dynamically added/removed)
        - Input field: `orders[].upc` (required, text, retrieved via barcode scan) with `aria-label="UPC"`
        - Input field: `orders[].cases` (initialized at 1, incremented by 1 each subsequent time an item with the matching UPC is scanned) with `aria-label="Number of Cases"`
        - Input field: `orders[].qtyPerCase` (required, integer, retrieved via barcode scan) with `aria-label="Quantity Per Case"`
        - Input field: `orders[].price` (required, decimal, retrieved via barcode scan) with `aria-label="Unit Price"`
    - Button: `removeOrderLineItem` (removes this row from `orders[]`) with `aria-label="Remove Item"`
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