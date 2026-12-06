# Feature: Supplier Reliability Grading
**Feature ID:** 17
**Branch pattern:** `design-draft`
**Status:** Draft
**Created:** 2026-11-01
**Input:** Calculates and displays metrics to grade the reliability of suppliers.
**Depends on:** [Feature 6 — Receiving Shipments Maintenance](feature-6-receiving-shipments-maintenance.md)

## User Stories
### US-17.1: Search For Supplier's Consistency Metrics
**As a** Warehouse Manager
**I want to** be able to see how consistently suppliers have been delivering shipments
**So that** I can check the reliability of suppliers

**Priority:** P1
**Independent test:** Navigate to the "Supplier Consistency" page, search for a supplier
**Acceptance scenarios:** see ### US-17.1 under Acceptance
Criteria


### US-17.2: Sort Suppliers Based On Consistency Metrics
**As a** Warehouse Manager
**I want to** be able to sort suppliers based on their consistency
**So that** I can compare the reliability of suppliers

**Priority:** P1
**Independent test:** Navigate to the "Supplier Consistency" page, search for a supplier's industry, sort the search results based on the consistency metrics
**Acceptance scenarios:** see ### US-17.2 under Acceptance
Criteria

## Requirements
### Functional Requirements
- **FR-001**: ONLY "Warehouse Managers" and "Company Managers" are ALLOWED to access the "Supplier Consistency" page
- **FR-002**: `SupplierConsistency` objects are generated automatically by sorting through the suppliers `receivedOrderHistory`
- **FR-003**: `missingQuantity` is calculated by looking at the Received Order History for that `Supplier`
- **FR-004**: `missingCost` is calculated by looking at the Received Order History for that `Supplier`
- **FR-005**: `totalQuantity` is calculated by looking at the Supplier Order History for that `Supplier`
- **FR-006**: `totalCost` is calculated by looking at the Supplier Order History for that `Supplier`
- **FR-007**: The search results should show four stats for each item: quantity of missing shipments, cost of missing shipments, percent of missing quantity (`missingQuantity`/`totalQuantity`), and percent of missing cost (`missingCost`/`totalCost`)
- **FR-008**: The `industry` attribute describes the industry a company works in (like Agriculture, Gaming, e.t.c.). If a company is in multiple industries, include those industries in the attribute with commas in between industry names
- **FR-009**: When searching for suppliers, use the established search mechanism in Feature 3 - Suppliers Management
- **FR-010**: When a `ReceivedOrder` is created, check the timestamp. If there is a `SupplierConsistency` object for that year, update that object. If not, create a new `SupplierConsistency` object for that year.

## Key Entities
- **SupplierConsistency**: Contains data to show how consistently the Supplier fulfills their orders.
## Data Model Requirements
### `SupplierConsistency` table
| Field | Type | Rules |
|-------|------|-------|
| `missingQuantity` | INTEGER | Generated automatically from `ReceivedOrder` |
| `missingCost` | DOUBLE | Generated automatically from `ReceivedOrder` |
| `totalQuantity` | INTEGER | Generated automatically from `SupplierOrder` |
| `totalCost` | DOUBLE | Generated automatically from `SupplierOrder` |
| `supplierNumber` | INTEGER PK | Retrieved from `ReceivedOrder`, holds the id of the supplier these stats are for |
| `year` | STRING(30) | Required, generated from timestamp of first creation |


## Acceptance Criteria

### US-17.1 — Search For Supplier's Consistency Metrics
#### Scenario: Search Results Relevant
* **Given** a Warehouse Manager has navigated to the "Supplier Reliability Grading" page
* **When** the Warehouse Manager searches for a supplier and provides a timespan
* **Then** exact matches for that supplier appear at the top, followed by partial matches
* **And** there are no more than 20 search results
#### Scenario: Correct Daily Supplier Reliability Grading Metrics Shown
* **Given** a Warehouse Manager has navigated to the "Supplier Reliability Grading" page
* **When** the Warehouse Manager searches for a supplier and provides a timespan
* **Then** the items that appear show all four "Supplier Reliability Grading" stats
#### Scenario: Name Or Timeframe Not Provided
* **Given** a Warehouse Manager has navigated to the "Supplier Reliability Grading" page
* **When** they search for a supplier but do not provide a timespan or supplier name
* **Then** the System responds "Must specify the timeframe and supplier name"


### US-17.2 — Sort Suppliers Based On Consistency Metrics
#### Scenario: Search Results Sorted By Missing Quantity In Ascending Order
* **Given** a Warehouse Manager has searched for a supplier on the "Supplier Reliability Grading" page
* **When** they click the button to sort by "Missing Quantity" in ascending order
* **Then** the search results are sorted by missing quantity from least to greatest
#### Scenario: Search Results Sorted By Missing Quantity In Descending Order
* **Given** a Warehouse Manager has searched for a supplier on the "Supplier Reliability Grading" page
* **When** they click the button to sort by "Missing Quantity" in descending order
* **Then** the search results are sorted by missing quantity from greatest to least
#### Scenario: Search Results Sorted By Missing Cost In Ascending Order
* **Given** a Warehouse Manager has searched for a supplier on the "Supplier Reliability Grading" page
* **When** they click the button to sort by "Missing Cost" in ascending order
* **Then** the search results are sorted by missing cost from least to greatest
#### Scenario: Search Results Sorted By Missing Cost In Descending Order
* **Given** a Warehouse Manager has searched for a supplier on the "Supplier Reliability Grading" page
* **When** they click the button to sort by "Missing Cost" in descending order
* **Then** the search results are sorted by missing cost from greatest to least
#### Scenario: Search Results Sorted By Missing Quantity Percentage In Ascending Order
* **Given** a Warehouse Manager has searched for a supplier on the "Supplier Reliability Grading" page
* **When** they click the button to sort by "Missing Quantity Percentage" in ascending order
* **Then** the search results are sorted by missing quantity percentage from least to greatest
#### Scenario: Search Results Sorted By Missing Quantity Percentage In Descending Order
* **Given** a Warehouse Manager has searched for a supplier on the "Supplier Reliability Grading" page
* **When** they click the button to sort by "Missing Quantity Percentage" in descending order
* **Then** the search results are sorted by missing quantity percentage from greatest to least
#### Scenario: Search Results Sorted By Missing Cost Percentage In Ascending Order
* **Given** a Warehouse Manager has searched for a supplier on the "Supplier Reliability Grading" page
* **When** they click the button to sort by "Missing Cost Percentage" in ascending order
* **Then** the search results are sorted by missing cost percentage from least to greatest
#### Scenario: Search Results Sorted By Missing Cost Percentage In Descending Order
* **Given** a Warehouse Manager has searched for a supplier on the "Supplier Reliability Grading" page
* **When** they click the button to sort by "Missing Cost Percentage" in descending order
* **Then** the search results are sorted by missing cost percentage from greatest to least

# Assumptions
- [Feature 6 — Receiving Shipments Maintenance](feature-6-receiving-shipments-maintenance.md) and [Feature 11 — User Authentication and Verification](feature-11-user-authentication-and-verification.md) must already be built.
- Supplier comparison by month will not be built yet. It will be built if necessary later on.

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
| `GET` | `/warehouse/SupplierGrading/:id` | Yes | Retrieve all supplier grading stats matching search query |
| `PUT` | `/warehouse/SupplierGrading/:id` | Yes | Edit an existing supplier grading statistic |
| `POST` | `/warehouse/SupplierGrading/:id` | Yes | Create a supplier grading statistic for a new supplier |
**Create request body:**
```json
{
  "missingQuantity": 20,
  "missingCost": 5.26,
  "totalQuantity": 439,
  "totalCost": 327.46,
  "year": "2025"
}
```

Success response ( 200 / 201 ):
```json
{
  "missingQuantity": 20,
  "missingCost": 5.26,
  "totalQuantity": 439,
  "totalCost": 327.46,
  "year": "2025"
}
```

Error response: 
* 400 Bad Request (Duplicate Entry):
  { "message": "Supplier Number already in use for that year" }
* 400 Bad Request (Invalid Data Format):
  { "message": "Invalid data. Pass data in the correct format" }

Not found / not owned: 404 (do not use 403 )


## Screen Requirements
### View: Supplier Delivery Consistency — route name `/app/SupplierDeliveryConsistency`

NOTE: `Supplier` is retrieved using `SupplierConsistency.supplierNumber`

- **Heading / Purpose:** "Supplier Consistency Overview" - displays all matching `SupplierConsistency` objects.
- **Fields & Controls:**
    - Search input with `aria-label="Search Suppliers"`
    - Timeframe controls: startYear and endYear (required, text) with aria-label="Start Year" and aria-label="End Year"
    - Sort selector (dropdown): sortBy (optional, select from missingQuantity, missingCost, missingQuantityPercentage or missingCostPercentage) with aria-label="Sort By" 
    - Sort direction toggle: sortDirection (optional, asc or desc, defaults to desc) with aria-label="Sort Direction"
    - Table/Grid displaying `Supplier.name`, `Supplier.industry`, `missingQuantity`, `missingCost`, `missingQuantityPercentage` and `missingCostPercentage`
- **Empty state:** "No Suppliers found. Add new Suppliers on the Suppliers page."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load suppliers. Please refresh." on network or server failure.
**App chrome:**
- Adds a link for "Suppliers' Delivery Consistency" to the main menu



## Definition of Done
* [ ] Backend and frontend implemented per this spec (**FR-00N** satisfied)
* [ ] **Success Criteria (SC-00N)** met
* [ ] All mapped tests pass (`npm test`)
* [ ] Test Coverage Map complete
* [ ] `features/reference/data-model.md` updated (if schema changed)
* [ ] `features/reference/api.md` updated (if API changed)
* [ ] `features/reference/behavior.md` updated (if product rules changed)


## Out of Scope
* The statistics used to measure Supplier consistency are going to remain basic. Do not add any statistics not explicitly mentioned in this feature.