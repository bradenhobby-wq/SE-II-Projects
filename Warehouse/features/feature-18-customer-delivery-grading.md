# Feature: Customer Delivery Grading
**Feature ID:** 18
**Branch pattern:** `design-draft`
**Status:** Draft
**Created:** 2026-11-01
**Input:** Calculates and displays metrics to grade the reliability of our shipping products to customers.
**Depends on:** [Feature 8 — Customer Orders Management](feature-8-customer-orders-management.md)

## User Stories
### US-18.1: Search For Customer Delivery Consistency Metrics
**As a** Warehouse Manager
**I want to** be able to see consistency metrics when delivering to specific customers/drivers
**So that** I can check the consistency of our shipping

**Priority:** P1
**Independent test:** Navigate to the "Customer Delivery Grading" page, search by customer name
**Acceptance scenarios:** see ### US-18.1 under Acceptance
Criteria


### US-18.2: Sort Search Results Based On Consistency Metrics
**As a** Warehouse Manager
**I want to** be able to sort the search results based on the consistency metrics
**So that** I can check the consistency of our deliveries side-by-side

**Priority:** P1
**Independent test:** Navigate to the "Customer Delivery Grading" page, search by driver name
**Acceptance scenarios:** see ### US-18.2 under Acceptance
Criteria

## Requirements
### Functional Requirements
- **FR-001**: ONLY "Warehouse Managers" and "Company Managers" are ALLOWED to access the "Customer Delivery Grading" page
- **FR-002**: Each customer and driver will have their own `DeliveryGrading` object. When a CustomerOrder's `orderDelivered` variable is toggled to "true," add to the `DeliveryGrading` object for that customer and that driver (creating a new `DeliveryGrading` object if one doesn't exist).
- **FR-003**: `missingQuantity` is calculated by iterating through the `missingShipment` array
- **FR-004**: `missingCost` is calculated by iterating through the `missingShipment` array
- **FR-005**: `totalQuantity` is the sum of the `totalQty` attributes in the Customer Order for that customer/driver
- **FR-006**: `totalCost` is the sum of the `totalCost` attributes in the Customer Order for that customer/driver
- **FR-007**: The search results should show four stats for each item: quantity of missing shipments, cost of missing shipments, percent of missing quantity (`missingQuantity`/`totalQuantity`), and percent of missing cost (`missingCost`/`totalCost`)
- **FR-008**: The customer name and/or driver name can be provided in the search results. If they are provided, `customerName` and/or `driverName` will be equal to the provided search criteria. Otherwise, `customerName` or `driverName` will be null
- **FR-009**: At least one of `customerName` or `driverName` must be provided in the search.



## Key Entities
- **DeliveryGrading**: Contains data to show how reliable the warehouse shipping is.
## Data Model Requirements
### `DeliveryGrading` table
| Field | Type | Rules |
|-------|------|-------|
| `customerName` | STRING(50) | Optional search criteria |
| `driverName` | STRING(50) | Optional search criteria |
| `date` | STRING(30) | Generated automatically from `CustomerOrder` |
| `missingQuantity` | INTEGER | Generated automatically from `CustomerOrder` |
| `missingCost` | DOUBLE | Generated automatically from `CustomerOrder` |
| `totalQuantity` | INTEGER | Generated automatically from `CustomerOrder` |
| `totalCost` | DOUBLE | Generated automatically from `CustomerOrder` |
| `id` | INTEGER PK | Auto-increment |

## Acceptance Criteria

### US-18.1 — Search For Customer Delivery Consistency Metrics
#### Scenario: Search Results Relevant
* **Given** a Warehouse Manager has navigated to the "Customer Delivery Grading" page
* **When** the Warehouse Manager searches for a customer and provides a timespan and driver/customer name
* **Then** delivery consistency metrics with matching names appear at the top, followed by partial matches
* **And** there are no more than 10 search results
#### Scenario: Correct Daily Customer Delivery Grading Metrics Shown
* **Given** a Warehouse Manager has navigated to the "Customer Delivery Grading" page
* **When** the Warehouse Manager searches for a customer and provides a timespan
* **Then** the items that appear show all four "Customer Delivery Grading" stats
#### Scenario: Timespan Not Provided
* **Given** a Warehouse Manager has navigated to the "Customer Delivery Grading" page
* **When** they search for a customer but do not provide a timespan
* **Then** the System responds "Must specify the timeframe"
#### Scenario: Neither Customer Nor Driver Name Provided
* **Given** a Warehouse Manager has navigated to the "Customer Delivery Grading" page
* **When** they search for a customer but do not provide a customer name or driver name
* **Then** the System responds "Must specify a customer name or driver name"


### US-18.2 — Sort Search Results Based On Consistency Metrics
#### Scenario: Search Results Sorted By Missing Quantity In Ascending Order
* **Given** a Warehouse Manager has searched for a customer/driver on the "Customer Delivery Grading" page
* **When** they click the button to sort by "Missing Quantity" in ascending order
* **Then** the search results are sorted by missing quantity from least to greatest
#### Scenario: Search Results Sorted By Missing Quantity In Descending Order
* **Given** a Warehouse Manager has searched for a customer/driver on the "Customer Delivery Grading" page
* **When** they click the button to sort by "Missing Quantity" in descending order
* **Then** the search results are sorted by missing quantity from greatest to least
#### Scenario: Search Results Sorted By Missing Cost In Ascending Order
* **Given** a Warehouse Manager has searched for a customer/driver on the "Customer Delivery Grading" page
* **When** they click the button to sort by "Missing Cost" in ascending order
* **Then** the search results are sorted by missing cost from least to greatest
#### Scenario: Search Results Sorted By Missing Cost In Descending Order
* **Given** a Warehouse Manager has searched for a customer/driver on the "Customer Delivery Grading" page
* **When** they click the button to sort by "Missing Cost" in descending order
* **Then** the search results are sorted by missing cost from greatest to least
#### Scenario: Search Results Sorted By Missing Quantity Percentage In Ascending Order
* **Given** a Warehouse Manager has searched for a customer/driver on the "Customer Delivery Grading" page
* **When** they click the button to sort by "Missing Quantity Percentage" in ascending order
* **Then** the search results are sorted by missing quantity percentage from least to greatest
#### Scenario: Search Results Sorted By Missing Quantity Percentage In Descending Order
* **Given** a Warehouse Manager has searched for a customer/driver on the "Customer Delivery Grading" page
* **When** they click the button to sort by "Missing Quantity Percentage" in descending order
* **Then** the search results are sorted by missing quantity percentage from greatest to least
#### Scenario: Search Results Sorted By Missing Cost Percentage In Ascending Order
* **Given** a Warehouse Manager has searched for a customer/driver on the "Customer Delivery Grading" page
* **When** they click the button to sort by "Missing Cost Percentage" in ascending order
* **Then** the search results are sorted by missing cost percentage from least to greatest
#### Scenario: Search Results Sorted By Missing Cost Percentage In Descending Order
* **Given** a Warehouse Manager has searched for a customer/driver on the "Customer Delivery Grading" page
* **When** they click the button to sort by "Missing Cost Percentage" in descending order
* **Then** the search results are sorted by missing cost percentage from greatest to least

# Assumptions
- [Feature 8 — Customer Orders Management](feature-8-customer-orders-management.md) and [Feature 11 — User Authentication and Verification](feature-11-user-authentication-and-verification.md) must already be built.
- Dynamic graphs or visual representations of the data is not the purpose of this feature. Customer delivery grading just includes statistics displayed in a row for each item.

## Edge Cases
- Empty required field → Return 400 Bad Request 
- Cross-user access → Return 404 Not Found
- Duplicate / invalid input → Return 400 Bad Request


## Data Ownership & Isolation
The user can access any object that their role is allowed to access. A role is allowed to access certain objects, but they can access any one of those objects (under their warehouse and company, of course).
| Rule | Requirement |
|------|-------------|
| **Read scope** | Filter query to only return data when `req.user.employee.role` equals `Company Manager` or `Warehouse Manager` |
| **Cross-user access** | A resource that is not accessible by a `Company Manager` or `Warehouse Manager` → `404` (not `403`) |
| **UI scope** | UI shows only data returned for the signed-in user |
| **Implementation** | Shared helper in `app/authorization/` — do not duplicate scope in every
controller |



## API Requirements
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/CustomerDeliveryGrading/:id` | Yes | Retrieve all customer delivery statistics matching search query |
| `PUT` | `/warehouse/CustomerDeliveryGrading/:id` | Yes | Edit existing customer delivery statistics |
| `POST` | `/warehouse/CustomerDeliveryGrading/:id` | Yes | Create a customer delivery grading object |
**Create request body:**
```json
{
  "missingQuantity": 38,
  "missingCost": 38.43,
  "totalQuantity": 4299,
  "totalCost": 4702.64
}
```

Success response ( 200 / 201 ):
```json
{
  "customerName": "George",
  "driverName": "Also George",
  "missingQuantity": 38,
  "missingCost": 38.43,
  "totalQuantity": 4299,
  "totalCost": 4702.64
}
```

Error response: 
* 400 Bad Request (Duplicate Entry):
  { "message": "Driver/customer name is taken for that date." }
* 400 Bad Request (Invalid Data):
  { "message": "Data cannot be parsed. Send in a valid format." }

Not found / not owned: 404 (do not use 403 )


## Screen Requirements
### View: Customer Delivery Grading — route name `/app/CustomerDeliveryGrading`
- **Heading / Purpose:** "Delivery Metrics Overview" - displays all matching `DeliveryGrading` objects.
- **Fields & Controls:**
    - Search input with `aria-label="Search Delivery Metrics"`
    - Timeframe controls: startDate and endDate (required, date) with aria-label="Start Date" and aria-label="End Date"
    - Sort selector (dropdown): sortBy (optional, select from missingQuantity, missingCost, missingQuantityPercentage, or missingCostPercentage) with aria-label="Sort By" 
    - Sort direction toggle: sortDirection (optional, asc or desc, defaults to desc) with aria-label="Sort Direction"
    - Table/Grid displaying `customerName`, `driverName`, `missingQuantity`, `missingCost`, `missingQuantityPercentage`, and `missingCostPercentage`
- **Empty state:** "No Delivery Grading metrics found. Add new Customer Orders on the Customer Orders page."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load delivery metrics. Please refresh." on network or server failure.
**App chrome:**
- Adds a link for "Customer Delivery Grading" to the main menu



## Definition of Done
* [ ] Backend and frontend implemented per this spec (**FR-00N** satisfied)
* [ ] **Success Criteria (SC-00N)** met
* [ ] All mapped tests pass (`npm test`)
* [ ] Test Coverage Map complete
* [ ] `features/reference/data-model.md` updated (if schema changed)
* [ ] `features/reference/api.md` updated (if API changed)
* [ ] `features/reference/behavior.md` updated (if product rules changed)


## Out of Scope
* Advanced statistics (anything at least as complicated as standard deviation) are beyond the scope of this feature.