# Feature: Warehouse Maintenance
**Feature ID:** 12
**Branch pattern:** `feature/warehouse-maintenance`
**Status:** Draft
**Created:** 2026-10-13
**Input:** Companies maintain their warehouses - add, update, deactivate
**Depends on:** [Feature 11 - User Authentication And Verification](feature-11-user-authentication-and-verification.md) [Feature 13 — Company Maintenance](feature-13-company-maintenance.md)

## User Stories

### US-12.1: Add Warehouse
**As a** Company Manager
**I want to** create warehouses
**So that** I can have inventory systems for all of my warehouses

**Priority:** P1
**Independent test:** A Company Manager creates a new `Warehouse`
**Acceptance scenarios:** see ### US-12.1 under Acceptance
Criteria

### US-12.2: Update Warehouse
**As a** Company Manager
**I want to** update information about a warehouse
**So that** the warehouse system is up to date

**Priority:** P1
**Independent test:** A Company Manager edits the information about a warehouse
**Acceptance scenarios:** see ### US-12.2 under Acceptance
Criteria

### US-12.3: Deactivate Warehouse
**As a** Company Manager
**I want to** deactivate warehouses from the database
**So that** out of use warehouses don't clutter up the screen

**Priority:** P1
**Independent test:** A Company Manager deactivates an existing warehouse
**Acceptance scenarios:** see ### US-12.3 under Acceptance
Criteria

## Requirements
### Functional Requirements
- **FR-001**: System MUST only allow a Company Manager to view all warehouses. Warehouse managers can edit their warehouse only.
- **FR-003**: Company Managers can only view and edit the warehouses under their company.
- **FR-004**: Only `address`, `capacity`, `name`, and `numOfAisles` are required to create a `Warehouse`.
- **FR-005**: `operatingHours` must describe what days and what hours the warehouse is open as well as any exceptions to those rules.
- **FR-006**: Only warehouse Warehouse Managers can edit a `Warehouse`. However, they can only view their warehouse.
- **FR-007**: Only the fields completed in the edit form are actually saved to the object
- **FR-008**: Only active objects are displayed in the UI
- **FR-009**: Each Employee will only be shown the information for its warehouse (as shown by its warehouse id). Each Customer can select products from whichever warehouse they want.


## Key Entities
- **Warehouse**: A warehouse that the company owns
## Data Model Requirements
### `Warehouse` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `address` | STRING(255) | Required; follows postal service format |
| `name` | STRING(50) | Required |
| `warehouseDescription` | STRING(500) | Optional; contains any descriptive info about the warehouse deemed necessary |
| `Warehouse ManagerName` | STRING(50) | Optional |
| `forkliftCount` | INTEGER | Optional |
| `capacity` | STRING(255) | Required; Describes how much/what kind of inventory the warehouse can hold |
| `numOfAisles` | INTEGER | Required |
| `operatingHours` | STRING(120) | Optional |
| `email` | STRING(120) | Optional |
| `phoneNumber` | STRING(50) | Optional |
| `active` | BOOLEAN | Default true |
| `companyId` | INTEGER | Required, refers to the company that owns the warehouse |

## Acceptance Criteria

### US-12.1 — Add Warehouse
#### Scenario: Warehouse Successfully Added
* **Given** a Company Manager has logged in and navigated to the warehouse page
* **When** they submit the form to add warehouse
* **And** they fill out the address, capacity, and number of aisles fields
* **Then** a warehouse object is created
* **And** the system responds "[Warehouse Name] warehouse successfully added"
#### Scenario: Not All Required Fields Filled Out
* **Given** a Company Manager has logged in and navigated to the warehouse page
* **When** they submit the form to add warehouse
* **And** they do NOT fill out the address, capacity, and number of aisles fields
* **Then** a warehouse object is NOT created
* **And** the system responds "Complete the following fields: [empty fields]"
#### Scenario: Cancel Button Clicked
* **Given** a Company Manager has logged in and navigated to the warehouse page
* **When** they are filling out the form to add a warehouse object
* **And** they click the cancel button
* **Then** the warehouse is NOT created
* **And** the UI returns to the previous screen

### US-12.2 — Update Warehouse
#### Scenario: Information Successfully Updated
* **Given** a Company Manager or Warehouse Manager has logged in and navigated to the warehouse page
* **When** they submit the form to edit a warehouse page
* **Then** the warehouse is updated
* **And** the system responds "[Warehouse Name] warehouse successfully updated"
#### Scenario: Cancel Button Clicked
* **Given** a Company Manager or Warehouse Manager has logged in and navigated to the warehouse page
* **When** they are filling out the form to edit a warehouse object
* **And** they click the cancel button
* **Then** the warehouse is NOT updated
* **And** the UI returns to the previous screen

### US-12.3 — Deactivate Warehouse
#### Scenario: Employee Sucessfully Deactivates Warehouse
* **Given** a Company Manager has logged in and navigated to the warehouse page
* **When** they confirm that they want to deactivate a warehouse object
* **Then** `Warehouse.active` is changed to false
* **And** the System responds "[Warehouse Name] warehouse successfully deactivated"


# Assumptions
- [Feature 11 — User Authentication & Verification](feature-11-user-authentication-and-verification.md) and [Feature 13 — Company Maintenance](feature-13-company-maintenance.md) must be built before implementing this feature.
- We are not implementing any analysis of the warehouse capacity in this feature. Forklift count, number of aisles, and operating hours can only be looked at as constants, not with any metrics.

## Edge Cases
- Empty required field → Return 400 Bad Request 
- Cross-user access → Return 404 Not Found
- Duplicate / invalid input → Return 400 Bad Request


## Data Ownership & Isolation
The user can access any object that their role is allowed to access. A role is allowed to access certain objects, but they can access any one of those objects (under their warehouse and company, of course).
| Rule | Requirement |
|------|-------------|
| **Read scope** | Filter query to only return data when `req.user.employee.role` equals `Company Manager` or `Warehouse Manager` |
| **Write scope** | Allow update/delete only when `req.user.employee.role` equals `Company Manager` or `Warehouse Manager` |
| **Create scope** | New `Warehouse` objects can only be created by a user whose `req.user.employee.role` equals `Company Manager` |
| **Cross-user access** | A resource that is not accessible by a `Company Manager` or `Warehouse Warehouse Manager` → `404` (not `403`) |
| **UI scope** | UI shows only data returned for the signed-in user |
| **Implementation** | Shared helper in `app/authorization/` — do not duplicate scope in every
controller |



## API Requirements
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/company/warehouse/:id` | Yes | Retrieve all warehouses matching search query |
| `PUT` | `/company/warehouse/:id` | Yes | Edit an existing warehouse |
| `POST` | `/company/warehouse/:id` | Yes | Create a warehouse |
**Create request body:**
```json
{
  "address": "Pickles Drive, Pennslyvania",
  "warehouseDescription": "George has a lot of pickles.",
  "Warehouse ManagerName": "George",
  "forkliftCount": 7,
  "capacity": "Can hold 523 pickle jars.",
  "numOfAisles": 123,
  "operatingHours": "Open at sometime on someday",
  "email": "idk@somewhere.com",
  "phoneNumber": "342-234-1209",
  "companyId": 4
}
```

Success response ( 200 / 201 ):
```json
{
  "address": "Pickles Drive, Pennslyvania",
  "warehouseDescription": "George has a lot of pickles.",
  "Warehouse ManagerName": "George",
  "forkliftCount": 7,
  "capacity": "Can hold 523 pickle jars.",
  "numOfAisles": 123,
  "operatingHours": "Open at sometime on someday",
  "email": "idk@somewhere.com",
  "phoneNumber": "342-234-1209",
  "companyId": 4
}
```

Error response: 
* 400 Bad Request (Empty Required Fields):
  { "message": "Required fields are not filled out by user" }

Not found / not owned: 404 (do not use 403 )


## Screen Requirements
### View: Warehouse List — route name `/app/warehouses`
- **Heading / Purpose:** "Warehouses Overview" - displays all matching Warehouses.
- **Primary Action:** **Add New Warehouse** `add` - opens the creation dialog/form
- **Fields & Controls:**
    - Search input with `aria-label="Search Warehouses"`
    - Table/Grid displaying `address`, `warehouseDescription`, `Warehouse ManagerName`, and `email`
    - Item row actions: **Edit** (`aria-label="Edit Warehouse"`), **Deactivate** (`aria-label="Deactivate Warehouse"`)
- **Empty state:** "No Warehouses found. Click 'Add New Warehouse' to get started."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load Warehouses. Please refresh." on network or server failure.
**App chrome:**
- Adds a link for "Warehouses" to the main menu. That page will be for monitoring Warehouses. Each warehouse has its own page as described in FR-008, but "Warehouses" will have the information for each of the warehouses on one page.


### View: Create/Edit Warehouse - route `/app/warehouses/[new|id]`

- **Heading / Purpose:** "Create/Edit Warehouse" - allows users to specify properties for a Warehouse.
- **Primary action** **"Save Warehouse"** `save` - validates inputs and submits `POST`/`PUT` payload.
- **Fields & Controls:**
    - Input field: `address` (required, text) with `aria-label="Warehouse Address"`
    - Input field: `warehouseDescription` (required, text) with `aria-label="Description"`
    - Input field: `Warehouse ManagerName` (required, text) with `aria-label="Warehouse Manager Name"`
    - Input field: `forkliftCount` (required, integer) with `aria-label="Number of Forklifts"`
    - Input field: `capacity` (required, text) with `aria-label="Capacity Description"`
    - Input field: `numOfAisles` (required, integer) with `aria-label="Number of Aisles"`
    - Input field: `operatingHours` (required, text) with `aria-label="Operating Hours"`
    - Input field: `email` (required, text) with `aria-label="Warehouse Email"`
    - Input field: `phoneNumber` (required, text) with `aria-label="Phone Number"`
    - Input field: `companyId` (required, text) with `aria-label="Company Id"`
    - Checkbox: `active` (optional, boolean, defaults to checked) with `aria-label="Active"`
    - Secondary action: **"Cancel"** button - routes back to `/app/warehouses`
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
* Analysis comparing the performance warehouse to warehouse is not meant to be implemented yet.