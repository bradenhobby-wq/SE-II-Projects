# Feature: Customer Self-service Ordering
**Feature ID:** 15
**Branch pattern:** `design-draft`
**Status:** Draft
**Created:** 2026-10-31
**Input:** Establish a way for customers to order from the warehouse with a list of products they can choose from
**Depends on:** [Feature 2 — Inventory Maintenance](feature-2-inventory-maintenance.md) [Feature 8 — Customer Orders Management](feature-8-customer-orders-management.md) [Feature 11 — User Authentication and Verification](feature-11-user-authentication-and-verification.md)

## User Stories
### US-15.1: Search Item Catalogue By Name
**As a** customer
**I want to** search the items catalogue by product name when making an order
**So that** I can make informed purchases easier

**Priority:** P1
**Independent test:** Have a customer search for items when making an order.
**Acceptance scenarios:** see ### US-15.1 under Acceptance
Criteria

### US-15.2: Pick Items to Order
**As a** customer
**I want to** be able to add items to my cart
**So that** I can purchase the items I need

**Priority:** P1
**Independent test:** Have a customer add items to their cart
**Acceptance scenarios:** see ### US-15.2 under Acceptance
Criteria

### US-15.3: Purchase Items
**As a** customer
**I want to** be able to purchase items in my cart
**So that** the items I need can get shipped to me

**Priority:** P1
**Independent test:** Have a customer check out the items in their cart
**Acceptance scenarios:** see ### US-15.3 under Acceptance
Criteria

## Requirements
### Functional Requirements
- **FR-001**: The form MUST show the quantity, price, and product description of an available item
- **FR-002**: Only in-stock items appear on the form
- **FR-003**: The form does not let you order more items than are in stock
- **FR-004**: The form decreases `Product.currentStock` by the amount ordered
- **FR-005**: `availableItems` contains all of the products in `CommonItems` with a `currentStock` > 0. `allItems` is just retrieved from `CommonItems`.
- **FR-006**: When the customer checks out, a CustomerOrder is created with the `orderDate`, `orderName`, `customer`, `order`, and `authorizer` attributes set
- **FR-007**: In the created CustomerOrder, `orderDate` is set as the date at the time of the order
- **FR-008**: In the created CustomerOrder, `customer` is set as the customer that checked out
- **FR-009**: In the created CustomerOrder, `authorizer` is set as as "Automated Transaction" 
- **FR-010**: In the created CustomerOrder, `orderName` is passed as "Online Order by [Customer name] on [Order Date]"
- **FR-011**: In the created CustomerOrder, `order` is set with one `Merchandise` object per line of the order
- **FR-012**: Each line of the order in the shopping cart will have the product name, quantity ordered, and total price of the items
- **FR-013**: Each item shown in the search results will show its price, product description, and number in stock
- **FR-014**: When a customer puts even a single item in their shopping cart, a customerOrder is created, with its id stored as `orderId` in `CustomerUser` and `finishingOrder` in `CustomerUser` being set to true.
- **FR-015**: When a customer adds a product to their shopping cart, a `Merchandise` object is created whose `cases` attributes is set to 1 and whose `qtyPerCase` attribute is set to the value in the input field `quantity`.

## Key Entities
- **Available Items**: Only contains the items that are in stock.
- **All Items**: Contains all common items, in stock or not.
## Data Model Requirements
### `availableItems` table
| Field | Type | Rules |
|-------|------|-------|
| `products` | PRODUCT LIST | Required, auto-generated from `allItems` based on which Products have `active` set to true |

### `allItems` table
| Field | Type | Rules |
|-------|------|-------|
| `products` | PRODUCT LIST | Required, retrieved from `CommonItems` |

## Acceptance Criteria

### US-15.1 — Search Item Catalogue By Name
#### Scenario: Item Catalogue Search Results Relevant
* **Given** a customer is on the order page
* **When** the customer searches for an item based on its name
* **Then** exact matches appear at the top, followed by partial matches
* **And** there are no more than 20 search results
#### Scenario: Only Available Items Shown
* **Given** a customer is on the order page
* **And** the customer clicks the "Only show available items" button
* **When** the customer searches for an item based on its name
* **Then** only items in stock are shown
* **And** exact matches appear at the top, followed by partial matches
* **And** there are no more than 20 search results

### US-15.2 — Pick Items to Order
#### Scenario: Items Successfully Added To Cart
* **Given** a customer has searched for an item
* **When** they click the "Add" button next to an item name
* **Then** the item is added to their shopping cart
#### Scenario: Items Successfully Removed From Cart
* **Given** a customer has added an item to their shopping cart
* **And** they have navigated to the "Shopping Cart" page
* **When** they click the "Remove from cart" button next to an item
* **Then** the item is removed from their shopping cart list

### US-15.3 — Purchase Items
#### Scenario: Customer Successfully Checks Out
* **Given** a customer has filled out their shopping cart
* **And** they have navigated to the checkout menu, providing an address and valid payment method
* **When** they click the "Checkout" button
* **Then** the System responds "Order successful"
* **And** a CustomerOrder is created and emailed to the customer's email address
#### Scenario: Order Cancelled
* **Given** a customer has filled out their shopping cart
* **And** they have navigated to the checkout menu, providing an address and valid payment method
* **When** they click the "Cancel" button
* **Then** the System responds "Order cancelled"
* **And** the System returns to the "Items Catalogue" page

# Assumptions
- [Feature 2 — Inventory Maintenance](feature-2-inventory-maintenance.md), [Feature 8 — Customer Orders Management](feature-8-customer-orders-management.md), and [Feature 11 — User Authentication and Verification](feature-11-user-authentication-and-verification.md) must already be built.
- We are not building a secure payment system. Just put a payment button on the UI that does nothing for now. Considering the amount of regulation and liability around an online payment system, we will leave that task for another day. Just make sure that everything else in the payment system works. It charges them the correct amounts and goes through the correct screens but doesn't have a secure payment method yet.

## Edge Cases
- Empty required field → Return 400 Bad Request 
- Cross-user access → Return 404 Not Found
- Duplicate / invalid input → Return 400 Bad Request


## Data Ownership & Isolation
The user can access any object that their role is allowed to access. A role is allowed to access certain objects, but they can access any one of those objects (under their warehouse and company, of course).
| Rule | Requirement |
|------|-------------|
| **Read scope** | Filter query to only return data when the user is a `CustomerUser` |
| **Write scope** | Allow update/delete only when the user is a `CustomerUser` |
| **Create scope** | New Customer Order forms can only be created when the user is a `CustomerUser` |
| **Cross-user access** | A resource that is not accessible by a `CustomerUser` → `404` (not `403`) |
| **UI scope** | UI shows only data returned for the signed-in user |
| **Implementation** | Shared helper in `app/authorization/` — do not duplicate scope in every
controller |



## API Requirements

NOTE: Since this is an analysis page, it does not actually hold the data we need. So, when the customer searches for products, we query the page that does hold the products (/warehouse/CommonItems). When the customer creates a new order, we notify the page that stores the orders (/warehouse/CustomerOrders). The CustomerId is retrieved from `CustomerUser.customer.id` and the orderDate is retrieved from `CustomerUser.currentTime`

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/CommonItems/:name` | Yes | Retrieve all products matching search query |
| `PUT` | `/warehouse/CustomerOrders/:orderId` | Yes | Edit the customer's current order, orderId is retrieved from `CustomerUser.orderId` |
| `POST` | `/warehouse/CustomerOrders/:orderId` | Yes | Create a new customer order, orderId is saved into `CustomerUser.orderId` |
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
  "id": 12
}
```

Error response:
* 400 Bad Request (Empty Required Fields):
  { "message": "Required fields are not filled out by user" }

Not found / not owned: 404 (do not use 403 )


## Screen Requirements
### View: Available Product List — route name `/app/CustomerOrdering`
- **Heading / Purpose:** "Available Products Overview" - displays all matching available products.
- **Primary Action:** **View Shopping Cart** `view` - goes to their shopping Cart
- **Fields & Controls:**
    - Search input with `aria-label="Search Products"`
    - Table/Grid displaying `name`, `productDescription`, and `salesPrice`
    - Item row actions:
        - Input field: `quantity` (required, integer, min 1, defaults to 1) with `aria-label="Quantity"`
        - Button: **Add To Shopping Cart** (`aria-label="Add to shopping cart"`) - adds the specified `quantity` of the row's product to the shopping cart
- **Empty state:** "No products found. Search by different criteria."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load products. Please refresh." on network or server failure.
**App chrome:**
- This page is the only page the customer will have access to, so there is no need to add it to the main menu.


### View: View Shopping Cart - route `/app/CustomerOrdering/ShoppingCart`

- **Heading / Purpose:** "View Shopping Cart" - allows customers to view their shopping cart before checking out.
- **Primary action** **"Proceed to Checkout"** `checkout` - navigates to the checkout page.
- **Fields & Controls:**
    - Display field: `totalPrice` (read-only, test, calculated by adding up the prices of each of the `Merchandise` objects in `order[]`, displays as "Total Price: [totalPrice]")
    - Read-only list: `order[]` (`CustomerOrder.order` retrieved using the CustomerOrderId of the `CustomerUser`. `Product` is retrieved for each `Merchandise` object using `Merchandise.upc`)
        - Display field: `order[].price` (read-only, text; displays `Unit Price: [value]`)
        - Display field: `Product.name` (read-only, text, displays `[value]`)
        - Display field: `Product.productDescription` (read-only, text, displays `[value]`)
        - Display field: `order[].totalPrice` (read-only, text, displays `Total Price: [value])
    - Button: `removeMerchandise` (removes this row from `order[]`) with `aria-label="Remove from Shopping Cart"`
    - Secondary action: **"Cancel"** button - routes back to `/app/CustomerOrdering`
- **Empty State:** "No items in Shopping Cart. Add items to checkout."

### View: Checkout - route `/app/CustomerOrdering/checkout`

- **Heading / Purpose:** "Finalize Order" - allows customers to checkout, completing their order.
- **Primary action** **"Checkout"** `checkout` - navigates to the payment successful page.
- **Fields & Controls:**
    - Display field: `totalPrice` (read-only, text, calculated by adding up the prices of each of the `Merchandise` objects in `order[]`, displays as "Total Price: [totalPrice]")
    - Read-only list: `order[]` (`CustomerOrder.order` retrieved using the CustomerOrderId of the `CustomerUser`. `Product` is retrieved for each `Merchandise` object using `Merchandise.upc`)
        - Display field: `order[].price` (read-only, text; displays `Unit Price: [value]`)
        - Display field: `order[].quantity` (read-only, text; displays `Quantity: [value]`)
        - Display field: `Product.name` (read-only, text, displays `[value]`)
        - Display field: `Product.productDescription` (read-only, text, displays `[value]`)
        - Display field: `order[].totalPrice` (read-only, text, displays `Total Price: [value])
    - Secondary action: **"Add Payment Method"** button - currently doesn't do anything, payment authorization will be implemented in future projects
    - Secondary action: **"Cancel"** button - routes back to `/app/CustomerOrdering`
    - Secondary action: **"View Shopping Cart"** button - routes back to `/app/CustomerOrdering/ShoppingCart`
- **Empty State:** "No items in Shopping Cart. Add items to checkout."


### View: Payment Successful - route `/app/CustomerOrdering/SuccessfulPayment`

- **Heading / Purpose:** "Payment Successful!" - tells the customer that their payment worked and their order has been received
- **Primary action** **"Start a New Order"** `start` - navigates to the available products overview page.
- **Fields & Controls:**
    - Display field: `message` (read-only, text, displays as "Payment successful. Your order has been received and will be delivered to you promptly.")



## Definition of Done
* [ ] Backend and frontend implemented per this spec (**FR-00N** satisfied)
* [ ] **Success Criteria (SC-00N)** met
* [ ] All mapped tests pass (`npm test`)
* [ ] Test Coverage Map complete
* [ ] `features/reference/data-model.md` updated (if schema changed)
* [ ] `features/reference/api.md` updated (if API changed)
* [ ] `features/reference/behavior.md` updated (if product rules changed)


## Out of Scope
* Not supposed to verify payments. Customer Ordering will not be functional until a feature is written for that.
* Not supposed to show Sales Tax compliance.