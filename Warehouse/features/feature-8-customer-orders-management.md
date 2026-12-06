# Feature: Customer Orders Management
**Feature ID:** 8
**Branch pattern:** `feature/customer-orders-management`
**Status:** Draft
**Created:** 2026-10-08
**Input:** Add, update, deactivate customer orders. Also assists in shipment to customers
**Depends on:** [Feature 7 — Customers Management](feature-7-customers-management.md) [Feature 11 - User Authentication And Verification](feature-11-user-authentication-and-verification.md)

## User Stories
### US-8.1: Customer Sends Order
**As a** customer
**I want to** order products from the warehouse
**So that** I can keep my inventory stocked

**Priority:** P1
**Independent test:** Send an order request to the warehouse, verify the data is intact
**Acceptance scenarios:** see ### US-8.1 under Acceptance
Criteria

### US-8.2: Map Out Shipping Routes
**As a** driver
**I want to** be able to see the adresses of the customers I need to visit
**So that** I can quickly deliver the products

**Priority:** P1
**Independent test:** Create multiple customer orders, have the driver view the route
**Acceptance scenarios:** see ### US-8.2 under Acceptance
Criteria

### US-8.3: Confirm Shipment Arrived
**As a** driver
**I want to** record any items that were supposed to be shipped but weren't
**So that** the customer only pays for what they received

**Priority:** P1
**Independent test:** Create customer orders, have the customer record any missing items
**Acceptance scenarios:** see ### US-8.3 under Acceptance
Criteria

### US-8.4: Search Customer Orders
**As a** shipping clerk
**I want to** search past customer orders
**So that** I can easily access past records

**Priority:** P2
**Independent test:** Create a large number of customer orders, search for specific orders
**Acceptance scenarios:** see ### US-8.4 under Acceptance
Criteria

### US-8.5: Deactivate Customer Orders
**As a** shipping clerk
**I want to** be able to deactivate customer orders
**So that** cancelled customer orders are removed

**Priority:** P1
**Independent test:** Shipping clerk calls `CustomerOrders.deactivate` with the customer order they want to deactivate; deactivated Customer Order no longer appears on the "Customer Orders" page
**Acceptance scenarios:** see ### US-8.5 under Acceptance
Criteria

## Requirements
### Functional Requirements
- **FR-001**: `totalQty` and `totalCost` are calculated by querying for `CustomerOrderLineItems` with matching `customerOrderIds`
- **FR-002**: Only shipping clerks can search customer orders
- **FR-003**: Only drivers can view the route
- **FR-004**: The system MUST calculate the route by calculating the shortest trip between the current location and the available stops. It recalculates this at every stop
- **FR-005**: The route MUST be displayed in order from first stop to last stop
- **FR-006**: Only the order, order date, and customer (verified via account) is required to create a `CustomerOrder` object
- **FR-007**: `fullShipmentDelivered` must change to false if missing shipment is recorded
- **FR-008**: When the driver reports missing shipments, the UI should add more fields as the driver reports missing items, allowing the driver to report as many missing items as needed
- **FR-009**: A `customerOrder` can only be searched by the `deliveryDate`, but it be a range of days
- **FR-010**: The driver scans `CustomerOrderLineItem` as they deliver the customer order, which is stored in a temporary array `orders`. The `CustomerOrderLineItems` for the `CustomerOrder` is retrieved using `CustomerOrderLineItem.customerOrderId`. If the inputted `CustomerOrderLineItem` object (`input`) has a matching `CustomerOrderLineItem` object in the `missingOrderLineItem` list (`pendingDelivery`) based on the UPC. Perform`pendingDelivery.cases` -= `input.cases`. If `pendingDelivery` is <= 0 after the operation, do not add the object as a `MissingCustomerOrderLineItem`. Otherwise, add the object as a `MissingCustomerOrderLineItem` with `cases` = `pendingDelivery.cases` -= `input.cases`.
- **FR-011**: The missing shipment (items not delivered) for a customer order will be retrieved by querying `MissingCustomerOrderLineItem` for objects with matching `customerOrderID`.
- **FR-012**: `companyId` is automatically assigned based on the `companyId` of the employee who sent the customer the invite.
- **FR-013**: `orderDelivered` indicates whether the route is finished and the full order is delivered. There can be missing shipment, it just indicates that the driver has completed the shipment.
- **FR-014**: When the route is generated, the user must enter the driver, which changes the attribute `CustomerOrder.driver`
- **FR-009**: When the user adds an item to the `order[]` list in Screen Requirements, a `CustomerOrderLineItem` is created with the specified attributes

## Key Entities
- **Customer Route**: Displays the route the driver will use to deliver the shipment
- **Customer Order**: Contains information about the customer and order details
## Data Model Requirements
### `CustomerRoute` table
| Field | Type | Rules |
|-------|------|-------|
| `addresses` | STRING LIST | Default null |
| `route` | STRING(500) | Default "" |
| `driver` | STRING(50) | Default "" |

### `CustomerOrder` table
| Field | Type | Rules |
|-------|------|-------|
| `orderDate` | STRING(20) | Required |
| `customerId` | CUSTOMER | Required |
| `totalQty` | INTEGER | Default 0; based on `CustomerOrderLineItem` objects queried |
| `totalCost` | DOUBLE | Default 0; rounded to two decimal places; based on `CustomerOrderLineItem` objects queried |
| `authorizer` | STRING(20) |
| `deliveryDate` | STRING(20) |
| `driver` | STRING(50) | Default "" |
| `fullShipmentDelivered` | BOOLEAN | Default true |
| `orderDelivered` | BOOLEAN | Default false |
| `totalQtyMissing` | INTEGER | Default 0; based on `CustomerOrderLineItem` objects queried |
| `totalCostMissing` | DOUBLE | Default 0; rounded to two decimal places; based on `CustomerOrderLineItem` objects queried |
| `companyId` | INTEGER | Required, automatically generated based off of current session |
| `id` | INTEGER PK | Auto-increment |
| `active` | BOOLEAN | Default false |


## Acceptance Criteria

### US-8.1 — Customer Sends Order
#### Scenario: Customer Order Sent
* **Given** a customer has logged in and navigated to the customer order page
* **When** the customer fills out all of the required fields and clicks submit
* **Then** the order is sent to the warehouse
#### Scenario: Customer Doesn't Fill Out Required Fields
* **Given** a customer has logged in and navigated to the customer order page
* **And** the cutomer has started to fill out an order form
* **When** the customer does NOT fill out all of the required fields and clicks submit
* **Then** the system tells the user to fill out the fields
* **And** a `CustomerOrder` is not created
#### Scenario: Cancel Button Clicked
* **Given** a customer has logged in and navigated to the customer order page
* **When** the customer clicks the "Cancel" button
* **Then** the UI returns to the previous page

### US-8.2 — Map Out Shipping Routes
#### Scenario: Route Mapped Out
* **Given** a driver has logged in and navigated to the shipping route page
* **When** they fill out all of the customer orders that are being delivered and click "Create Route"
* **Then** the addresses are sorted into the order the driver should visit them
#### Scenario: Address Doesn't Exist
* **Given** a driver has logged in and navigated to the shipping route page
* **When** they fill out all of the addresses and click "Create Route"
* **And** one of the addresses does not exist
* **Then** the system should return an error and notify the driver which address does not exist
#### Scenario: Cancel Button Clicked
* **Given** a driver has logged in and navigated to the shipping route page
* **When** the driver clicks the "Cancel" button
* **Then** the UI returns to the previous page


### US-8.3 — Confirm Shipment Arrived
#### Scenario: Driver Verifies Shipment
* **Given** a driver has logged in and navigated to the customer order page
* **When** the driver clicks on the current customer order
* **And** the driver fills out the "Missing Shipment" field and clicks "Save"
* **Then** the missing shipments are saved to `CustomerOrder` 
* **And** the system tells the driver that the results are saved
#### Scenario: Driver Doesn't Fill Out Required Fields
* **Given** a driver has logged in and navigated to the missing shipment page
* **When** the driver does NOT fill out all of the required fields and clicks submit
* **Then** the system tells the driver to fill out the fields
#### Scenario: Cancel Button Clicked
* **Given** a driver has logged in and navigated to the missing shipment page
* **When** the driver clicks the "Cancel" button
* **Then** the UI returns to the previous page

### US-8.4 — Search Customer Orders
#### Scenario: Search Results Appear
* **Given** a shipping clerk has logged in and navigated to the customer orders page 
* **When** the clerk searches for a customer order by date
* **Then** the orders in that timespan appear at the top of the search results
#### Scenario: No Orders On That Date
* **Given** a shipping clerk has logged in and navigated to the customer orders page 
* **When** the clerk searches for a customer order by `orderDate`, `authorizer`,`deliveryDate`, and/or `fullShipmentDelivered`
* **Then** exact matches appear first in the search results followed by partial matches
* **And** there are no more than 20 search results

### US-8.5 — Deactivate Customer Orders
#### Scenario: Customer Order Successfully Deactivated
* **Given** a shipping clerk is logged in and authorized
* **When** the clerk selects a Customer Order and presses the "Deactivate" button
* **Then** the System responds "Customer Order [`CustomerOrder.id`] is deactivated"
* **And** `active` is set to false and the customer order no longer appears on the customer order page

# Assumptions
- [Feature 7 — Customers Management](feature-7-customers-management.md) must be built before implementing this feature.
- Analysis on the reliability of our shipping is not supposed to be built with this feature. Automatically recording which products were shipped by scanning barcodes is also not supposed to be implemented yet.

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
| **Create scope** | New `CustomerOrder` objects can only be created by a user whose `req.user.employee.role` equals `Shipping Clerk` or `Warehouse Manager` |
| **Cross-user access** | A resource that is not accessible by a `Shipping Clerk` or `Warehouse Manager` → `404` (not `403`) |
| **UI scope** | UI shows only data returned for the signed-in user |
| **Implementation** | Shared helper in `app/authorization/` — do not duplicate scope in every
controller |



## API Requirements
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/CustomerOrders/:id` | Yes | Retrieve all Customer Orders matching search query |
| `PUT` | `/warehouse/CustomerOrders/:id` | Yes | Edit an existing Customer Order |
| `POST` | `/warehouse/CustomerOrders/:id` | Yes | Create a Customer Order |
**Create request body:**
```json
{
  "orderDate": "10/25/2024",
  "customerId": 3,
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
  ],
  "authorizer": "George",
  "deliveryDate": "11/01/2024",
  "missingShipment": [
    {
      "sku": "SDF-WER-389", 
      "quantityPerCase": 50,
      "numOfCases": 1,
      "unitPrice": 12.99
    },
    {
      "sku": "AWI-RJG-142",
      "quantityPerCase": 36,
      "numOfCases": 2,
      "unitPrice": 7.59
    },
  ],
  "id": 12
}
```

Success response ( 200 / 201 ):
```json
{
  "orderDate": "10/25/2024",
  "customerId": 3,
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
  ],
  "totalyQty": 1260,
  "totalCost": 13895.4,
  "authorizer": "George",
  "deliveryDate": "11/01/2024",
  "missingShipment": [
    {
      "sku": "SDF-WER-389", 
      "quantityPerCase": 50,
      "numOfCases": 1,
      "unitPrice": 12.99
    },
    {
      "sku": "AWI-RJG-142",
      "quantityPerCase": 36,
      "numOfCases": 2,
      "unitPrice": 7.59
    },
  ],
  "totalQtyMissing": 122,
  "totalCostMissing": 1195.98,
  "id": 12
}
```

Error response:
* 400 Bad Request (Empty Required Fields):
  { "message": "Required fields are not filled out by user" }

Not found / not owned: 404 (do not use 403 )


## Screen Requirements
### View: Customer Orders List — route name `/app/CustomerOrders`
- **Heading / Purpose:** "Customer Orders Overview" - displays all matching Customer Orders.
- **Primary Action:** **Add New Customer Order** `add` - opens the creation dialog/form
- **Fields & Controls:**
    - Search input with `aria-label="Search Customer Orders"`
    - Table/Grid displaying `orderDate`, `totalQty`, `totalCost`, `authorizer`, `totalQtyMissing`, and `totalCostMissing`
    - Item row actions: **Edit** (`aria-label="Edit Customer Order"`), **Deactivate** (`aria-label="Deactivate Customer Order"`)
- **Empty state:** "No Customer Orders found. Click 'Add New Customer Order' to get started."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load Customer Orders. Please refresh." on network or server failure.
**App chrome:**
- Adds a link for "Customer Orders" to the main menu


### View: Create/Edit Customer Orders - route `/app/CustomerOrders/[new|id]`

- **Heading / Purpose:** "[Create/Edit] Customer Order" - allows users to specify properties for a Customer Order.
- **Primary action** **"Save Customer Orders"** `save` - validates inputs and submits `POST`/`PUT` payload.
- **Fields & Controls:**
    - Input field: `orderDate` (required, text) with `aria-label="Order Date"`
    - Searchable dropdown (combobox): `Customer.id` (required, queries `GET /warehouse/customers?search={input}`, displays `[id] - [Customer Name]`, stores `id` in `CustomerOrder` object) with `aria-label="Customer Search"`
    - Repeating group: `order[]` (required, minimum 1 item; dynamically added/removed)
        - Searchable dropdown (combobox): `order[].productSku` (required, queries `GET /warehouse/CommonItems?search={input}`, displays `[SKU] - [Product Name]`, stores `sku` in `OrderLineItem` object) with `aria-label="Product Search"`
        - Input field: `order[].cases` (required, integer, min 1) with `aria-label="Number of Cases"`
        - Input field: `order[].qtyPerCase` (required, integer, min 1) with `aria-label="Quantity Per Case"`
        - Input field: `order[].price` (required, decimal, min 0.01) with `aria-label="Unit Price"`
    - Button: `removeOrderLineItem` (removes this row from `order[]`) with `aria-label="RemoveOrderLineItemItem"`
    - Input field: `authorizer` (required, text) with `aria-label="Authorizer"`
    - Input field: `deliveryDate` (required, text) with `aria-label="Delivery Date"`
    - Checkbox: `active` (optional, boolean, defaults to checked) with `aria-label="Active"`
    - Secondary action: **"Cancel"** button - routes back to `/app/CustomerOrders`
- **Empty State:** N/A (blank form for creation and loaded form for editing)
- **Loading / error:**
    - Field error messages for invalid input; `v-alert type="error">` at top of page with message "Invalid input in [Field_Name]"
    - Error messages for empty input in required fields; `v-alert type="error">` at top of page with message "Must fill out [Field_Name]"

### View: Delivery Routes — route name `/app/DeliveryRoutes`
- **Heading / Purpose:** "Customer Delivery Route" - displays all matching Customer Orders.
- **Primary Action:** **Generate quickest route** `generate` - displays the quickest route by listing the addresses sequentially, with the first address to visit at the beginning
- **Fields & Controls:**
    - Searchable dropdown (combobox): `stops[].id` (required, queries `GET /warehouse/CustomerOrders?search={input}`, displays `Customer Order [`CustomerOrder.id`] stores `getCustomer(CustomerOrder.customerId).getAddress()` in `Customer Route` object) with `aria-label="Customer Order Search"`
    - Input field: `driver` (required, text) with `aria-label="Driver"`
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load stops. Please refresh." on network or server failure.
**App chrome:**
- Adds a link for "Customer Delivery Route" to the main menu

## Definition of Done
* [ ] Backend and frontend implemented per this spec (**FR-00N** satisfied)
* [ ] **Success Criteria (SC-00N)** met
* [ ] All mapped tests pass (`npm test`)
* [ ] Test Coverage Map complete
* [ ] `features/reference/data-model.md` updated (if schema changed)
* [ ] `features/reference/api.md` updated (if API changed)
* [ ] `features/reference/behavior.md` updated (if product rules changed)


## Out of Scope
* Scanning the delivered items with a barcode scanner ([Feature 14](./feature-14-barcode-scanning-maintenance.md))
* Analyzing the customer delivery consistency ([Feature 18](./feature-18-customer-deliver-tracking.md))
* Displaying the generated routes on a screen is not necessary for this feature. Just have it print out the correct order to the console for now