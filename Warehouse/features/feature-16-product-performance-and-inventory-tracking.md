# Feature: Product Performance and Inventory Tracking
**Feature ID:** 16
**Branch pattern:** `design-draft`
**Status:** Draft
**Created:** 2026-11-01
**Input:** View products' financial performance over time to identify which products are the most popular.
**Depends on:** [Feature 3 — Suppliers Management](feature-3-suppliers-management.md) [Feature 8 — Customer Orders Management](feature-8-customer-orders-management.md)

## User Stories
### US-16.1: Search For Items Sales Performance Within A Timeframe
**As a** employee with the "Warehouse Manager" or "Company Manager" role
**I want to** be able to search for an item's sales performance within a timeframe
**So that** I can check how well an item is selling

**Priority:** P1
**Independent test:** Search for an item on the "Sales Performance" page and validate the results
**Acceptance scenarios:** see ### US-16.1 under Acceptance
Criteria


### US-16.2: Sort Items Sales Performance Within A Timeframe
**As a** employee with the "Warehouse Manager" or "Company Manager" role
**I want to** sort item search results based on sales performance within a timeframe
**So that** I can compare comparable products

**Priority:** P1
**Independent test:** Search for an item on the "Sales Performance" page and sort the results
**Acceptance scenarios:** see ### US-16.2 under Acceptance
Criteria

## Requirements
### Functional Requirements
- **FR-001**: System MUST only allow employees with the role "Warehouse Manager" or "Company Manager" to view Sales Performance
- **FR-002**: "Sales Performance" can mean 1) Revenue from the product 2) Number of days with less than 50% of the min stock in stock 3) Number of days with less than 25% of the min stock in stock
- **FR-003**: The search results must be sortable by any of the above three criteria
- **FR-004**: Each of the sales performance criteria must be sortable either from greatest to least or least to greatest
- **FR-005**: `ProductDailyRevenue` represents one day of product being sold. Each day at 00:00:01 am, a new `ProductDailyRevenue` object will be created for each `Product` with `dateSold` being the current date
- **FR-006**: When a product is purchased, it will increase the corresponding `ProductDailyRevenue.revenue` by the dollar amount spent on that purchase
- **FR-007**: At the end of each day (11:59:59 pm), the system will check if each product's `currentStock` is 50% less than its `minStock`. If it is less, `underHalfStock` is set to true
- **FR-008**: At the end of each day (11:59:59 pm), the system will check if each product's `currentStock` is 75% less than its `minStock`. If it is less, `underQuarterStock` is set to true
- **FR-009**: When searching for an item, the name of the item and the timespan must be provided
- **FR-010**: Searching for an item uses the same search function as established in Feature 1 - Common Inventory Items management
- **FR-011**: The statistics listed for that timespan are cumulative. They are calculated for adding together the numbers for each `ProductPerformance` object in the timespan.

## Key Entities
- **Product Performance**: Meant to represent a product's performance that day.

## Data Model Requirements
### `ProductPerformance` table
| Field | Type | Rules |
|-------|------|-------|
| `sku` | STRING(30) PK | Required |
| `revenue` | DOUBLE | Default 0.0 |
| `dateSold` | LOCALDATE PK | Initialized to the current date when the object is created; doesn't have to be the LocalDate class (especially if it isn't Java), but it has to be a similar class |
| `underHalfStock` | BOOLEAN | Default false |
| `underQuarterStock` | BOOLEAN | Default false |

## Acceptance Criteria

### US-16.1 — Search For An Item's Sales Performance Within A Timeframe
#### Scenario: Search Results Relevant
* **Given** a Warehouse Manager has navigated to the "Sales Performance" page
* **When** the Warehouse Manager searches for an item by name within a certain timespan
* **Then** exact matches for that product name appear at the top, followed by partial matches
* **And** there are no more than 20 search results
#### Scenario: Correct Daily Sales Performance Metrics Shown
* **Given** a Warehouse Manager has navigated to the "Sales Performance" page
* **When** the Warehouse Manager searches for an item by name within a certain timespan
* **Then** the items that appear show all three "Sales Performance" stats
#### Scenario: Name Or Timeframe Not Provided
* **Given** a Warehouse Manager has navigated to the "Sales Performance" page
* **When** they search for an item by name but do not provide a timespan
* **Then** the System responds "Must specify the timeframe"

### US-16.2 — Sort Items Sales Performance Within A Timeframe
#### Scenario: Search Results Sorted By Revenue In Ascending Order
* **Given** a Warehouse Manager has searched for an item on the "Sales Performance" page
* **When** they click the button to sort by "Revenue" in ascending order
* **Then** the search results are sorted by revenue from least to greatest
#### Scenario: Search Results Sorted By Revenue In Descending Order
* **Given** a Warehouse Manager has searched for an item on the "Sales Performance" page
* **When** they click the button to sort by "Revenue" in descending order
* **Then** the search results are sorted by revenue from greatest to least
#### Scenario: Search Results Sorted By Days Under Half Stock In Ascending Order
* **Given** a Warehouse Manager has searched for an item on the "Sales Performance" page
* **When** they click the button to sort by "Days under half stock" in ascending order
* **Then** the search results are sorted by days under half stock from least to greatest
#### Scenario: Search Results Sorted By Days Under Half Stock In Descending Order
* **Given** a Warehouse Manager has searched for an item on the "Sales Performance" page
* **When** they click the button to sort by "Days under half stock" in descending order
* **Then** the search results are sorted by days under half stock from greatest to least
#### Scenario: Search Results Sorted By Days Under Quarter Stock In Ascending Order
* **Given** a Warehouse Manager has searched for an item on the "Sales Performance" page
* **When** they click the button to sort by "Days under quarter stock" in ascending order
* **Then** the search results are sorted by days under quarter stock from least to greatest
#### Scenario: Search Results Sorted By Days Under Quarter Stock In Descending Order
* **Given** a Warehouse Manager has searched for an item on the "Sales Performance" page
* **When** they click the button to sort by "Days under quarter stock" in descending order
* **Then** the search results are sorted by days under quarter stock from greatest to least

# Assumptions
- [Feature 2 — Inventory Maintenance](feature-2-inventory-maintenance.md), [Feature 8 — Customer Orders Management](feature-8-customer-orders-management.md), and [Feature 11 — User Authentication and Verification](feature-11-user-authentication-and-verification.md) must already be built.
- Dynamic graphs or visual representations of the data is not the purpose of this feature. Performance analysis just includes statistics displayed in a row for each item.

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
| `GET` | `/warehouse/ProductPerformance/:[sku/dateSold]` | Yes | Retrieve all perfomance objects matching search query |
| `PUT` | `/warehouse/ProductPerformance/:[sku/dateSold]` | Yes | Edit existing performance objects |
| `POST` | `/warehouse/ProductPerformance/:[sku/dateSold]` | Yes | Create a perfomance object |
**Create request body:**
```json
{
  "sku": "DAF-MEF-1289",
  "revenue": 120.57,
  "dateSold": "1/12/2023",
  "underHalfStock": true,
  "underQuarterStock": false
}
```

Success response ( 200 / 201 ):
```json
{
  "sku": "DAF-MEF-1289",
  "revenue": 120.57,
  "dateSold": "1/12/2023",
  "underHalfStock": true,
  "underQuarterStock": false
}
```

Error response: 
* 400 Bad Request (Duplicate Entry):
  { "message": "Date for that product is taken." }
* 400 Bad Request (Invalid Data):
  { "message": "Data cannot be parsed. Send in a valid format." }

Not found / not owned: 404 (do not use 403 )


## Screen Requirements
### View: Product Performance — route name `/app/ProductPerformance`

NOTE: `Product` is retrieved using `ProductPerformance.sku`

- **Heading / Purpose:** "Product Performance Overview" - displays all matching `ProductPerformance` objects.
- **Fields & Controls:**
    - Search input with `aria-label="Search Products"`
    - Timeframe controls: startDate and endDate (required, date) with aria-label="Start Date" and aria-label="End Date"
    - Sort selector (dropdown): sortBy (optional, select from revenue, underHalfStock, or underQuarterStock) with aria-label="Sort By" 
    - Sort direction toggle: sortDirection (optional, asc or desc, defaults to desc) with aria-label="Sort Direction"
    - Table/Grid displaying `Product.name`, `Product.productDescription`, `revenue`, `underHalfStock` and `underQuarterStock`
- **Empty state:** "No products found. Add new Products on the Products page."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load products. Please refresh." on network or server failure.
**App chrome:**
- Adds a link for "Product Performance" to the main menu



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