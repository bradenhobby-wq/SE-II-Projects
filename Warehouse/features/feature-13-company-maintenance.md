# Feature: Company Maintenance
**Feature ID:** 13
**Branch pattern:** `feature/company-maintenance`
**Status:** Draft
**Created:** 2026-10-13
**Input:** Company Managers maintain their company and subsidirary companies - add, update, deactivate
**Depends on:** [Feature 11 - User Authentication And Verification](feature-11-user-authentication-and-verification.md)

## User Stories

### US-13.1: Add Company
**As a** Company Manager
**I want to** create companies
**So that** any companies we acquire can be merged into our inventory system

**Priority:** P1
**Independent test:** A Company Manager creates a new `Company`
**Acceptance scenarios:** see ### US-13.1 under Acceptance
Criteria

### US-13.2: Update Company
**As a** company
**I want to** update information about a company
**So that** the company information is up to date

**Priority:** P1
**Independent test:** A Company Manager edits the information about a company
**Acceptance scenarios:** see ### US-13.2 under Acceptance
Criteria

### US-13.3: Deactivate Company
**As a** company
**I want to** deactivate companies from the database
**So that** formerly active companies don't clutter up the screen

**Priority:** P1
**Independent test:** A Company Manager deactivates an existing company
**Acceptance scenarios:** see ### US-13.3 under Acceptance
Criteria

## Requirements
### Functional Requirements
- **FR-001**: System MUST only allow a Company Manager to view their own company
- **FR-002**: Only `address`, `parentCompanyId`, `companyName`, and `hasParentCompany` are required to create a `Company`.
- **FR-003**: `operatingHours` must describe what days and what hours the company is open as well as any exceptions to those rules.
- **FR-004**: If `hasParentCompany` is true, `parentCompanyId` is required upon creation
- **FR-005**: Only a `companyWarehouse Manager` can edit a `Company` or see the "Company" page on the menu bar
- **FR-007**: Only the fields completed in the edit form are actually saved to the object
- **FR-008**: Only active objects are displayed in the UI
- **FR-009**: Only warehouses the company owns show up in the search feature when adding warehouses

## Key Entities
- **Company**: A company that owns warehouses. Can be a subsidiary or parent company
## Data Model Requirements
### `Company` table
| Field | Type | Rules |
|-------|------|-------|
| `companyId` | INTEGER PK | Auto-increment |
| `address` | STRING(255) | Required; follows postal service format |
| `companyDescription` | STRING(500) | Optional; contains any descriptive info about the company deemed necessary |
| `businessHours` | STRING(120) | Optional |
| `email` | STRING(120) | Optional |
| `website` | STRING(100) | Optional |
| `companyName` | STRING(100) | Required |
| `parentCompanyId` | INTEGER | Required if `hasParentCompany` is true |
| `hasParentCompany` | BOOLEAN | Required; Default false |
| `active` | BOOLEAN | Default true |
| `warehouses` | INTEGER LIST | List of warehouse ids |

## Acceptance Criteria

### US-13.1 — Add Company
#### Scenario: Company Successfully Added
* **Given** a Company Manager has logged in and navigated to the company page
* **When** they submit the form to add company
* **And** they fill out the address, companyName, and parent company fields
* **Then** a company object is created with the correct data saved
* **And** the system responds "[Company Name] company successfully added"
#### Scenario: Not All Required Fields Filled Out
* **Given** a Company Manager has logged in and navigated to the company page
* **When** they submit the form to add company
* **And** they do NOT fill out the address, companyName, and parent company fields
* **Then** a company object is NOT created
* **And** the system responds "Complete the following fields: [empty fields]"
#### Scenario: Cancel Button Clicked
* **Given** a Company Manager has logged in and navigated to the company page
* **When** they are filling out the form to add a company object
* **And** they click the cancel button
* **Then** the company is NOT created
* **And** the UI returns to the previous screen

### US-13.2 — Update Company
#### Scenario: Information Successfully Updated
* **Given** a Company Manager has logged in and navigated to the company page
* **When** they submit the form to edit a company page
* **Then** variables are updated from the fields the Warehouse Manager has filled out
* **And** the system responds "[Company Name] company successfully updated"
#### Scenario: Existing Warehouses Shown
* **Given** a Company Manager has logged in and navigated to the company page
* **When** they fill out the form to edit a company page
* **And** they are click the button to add a warehouse
* **Then** they are shown a list of active warehouses (in their company, of course) that they can choose from
#### Scenario: Warehouse Ready To Be Added
* **Given** a Company Manager has navigated to the company page
* **And** clicked the button to add a warehouse
* **When** they click one of the warehouses
* **Then** that warehouse appears on the searchbar as one of the warehouses to add
#### Scenario: Warehouse Addition Cancelled
* **Given** a Company Manager has logged in
* **And** clicked on a warehouse while filling out an edit form
* **When** they click one of the cancel button on the warehouse widget
* **Then** that warehouse is removed from the searchbar "waiting to be added" list
#### Scenario: Cancel Button Clicked
* **Given** a Company Manager has logged in and navigated to the company page
* **When** they are filling out the form to edit a company object
* **And** they click the cancel button to exit out of the edit form
* **Then** the company is NOT updated
* **And** the UI returns to the previous screen

### US-13.3 — Deactivate Company
#### Scenario: Employee Sucessfully Deactivated
* **Given** a Company Manager has logged in and navigated to the company page
* **When** they confirm that they want to deactivate a company object
* **Then** `Company.active` is changed to false
* **And** the System responds "[Company Name] company successfully deactivated"


# Assumptions
- [Feature 11 — User Authentication & Verification](feature-11-user-authentication-and-verification.md) must be built before implementing this feature.
- [Feature 12 — Warehouse Maintenance](feature-12-warehouse-maintenance.md) does not have to be built before implementing this feature. Since all the `warehouses` list contains is ids, we can put fake ids in there for testing.

## Edge Cases
- Empty required field → Return 400 Bad Request 
- Cross-user access → Return 404 Not Found
- Duplicate / invalid input → Return 400 Bad Request


## Data Ownership & Isolation
The user can access any object that their role is allowed to access. A role is allowed to access certain objects, but they can access any one of those objects (under their warehouse and company, of course).
| Rule | Requirement |
|------|-------------|
| **Read scope** | Filter query to only return data when `req.user.employee.role` equals `Company Manager` |
| **Write scope** | Allow update/delete only when `req.user.employee.role` equals `Company Manager` |
| **Create scope** | New `Company` objects can only be created by a user whose `req.user.employee.role` equals `Company Manager` |
| **Cross-user access** | A resource that is not accessible by a `Company Manager` → `404` (not `403`) |
| **UI scope** | UI shows only data returned for the signed-in user |
| **Implementation** | Shared helper in `app/authorization/` — do not duplicate scope in every
controller |



## API Requirements
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/company/:companyId` | Yes | Retrieve all companies matching search query |
| `PUT` | `/company/:companyId` | Yes | Edit an existing companies |
| `POST` | `/company/:companyId` | Yes | Create a company |
**Create request body:**
```json
{
  "address": "Somewhere I'm sure",
  "companyDescription": "Make money, pay workers",
  "businessHours": "Monday-Friday, 8 am to 6 pm",
  "email": "realcompany@gmail.com",
  "website": "realcompany.com",
  "companyName": "Real Company, totally",
  "parentCompanyId": null,
  "hasParentCompany": false,
  "warehouses": [1, 2, 3, 4]
}
```

Success response ( 200 / 201 ):
```json
{
  "address": "Somewhere I'm sure",
  "companyDescription": "Make money, pay workers",
  "businessHours": "Monday-Friday, 8 am to 6 pm",
  "email": "realcompany@gmail.com",
  "website": "realcompany.com",
  "companyName": "Real Company, totally",
  "parentCompanyId": null,
  "hasParentCompany": false,
  "warehouses": [1, 2, 3, 4]
}
```

Error response:
* 400 Bad Request (Empty Required Fields):
  { "message": "Required fields are not filled out by user" }

Not found / not owned: 404 (do not use 403 )


## Screen Requirements
### View: Company List — route name `/app/companies`
- **Heading / Purpose:** "Company Overview" - displays all matching Companies.
- **Primary Action:** **Add New Company** `add` - opens the creation dialog/form
- **Fields & Controls:**
    - Search input with `aria-label="Search Companies"`
    - Table/Grid displaying `address`, `companyDescription`, `email`
    - Item row actions: **Edit** (`aria-label="Edit Company"`), **Deactivate** (`aria-label="Deactivate Company"`)
- **Empty state:** "No Companies found. Click 'Add New Companies' to get started."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load Companies. Please refresh." on network or server failure.
**App chrome:**
- Adds a link for "Companies" to the main menu


### View: Create/Edit Company - route `/app/companies/[new|id]`

- **Heading / Purpose:** "Create/Edit Company" - allows users to specify properties for a Company.
- **Primary action** **"Save Company"** `save` - validates inputs and submits `POST`/`PUT` payload.
- **Fields & Controls:**
    - Input field: `address` (required, text) with `aria-label="Address"`
    - Input field: `companyDescription` (required, text) with `aria-label="Company Description"`
    - Input field: `businessHours` (required, text) with `aria-label="Business Hours"`
    - Input field: `email` (required, text) with `aria-label="Email"`
    - Input field: `website` (required, text) with `aria-label="Website"`
    - Input field: `companyName` (required, text) with `aria-label="Company Name"`
    - Checkbox: `hasParentCompany` (optional, boolean, defaults to checked) with `aria-label="Has Parent Company"`
    - Input field: `parentCompanyId` (required, text, only displays if `hasParentCompany` box is checked) with `aria-label="Parent CompanyId"`
    - Repeating group: `warehouses[]` (required, minimum 1 item; dynamically added/removed)
        - Searchable dropdown (combobox): `warehouses[].id` (required, queries `GET /company/warehouse?search={input}`, displays `[ID] - [Warehouse Name]`, stores `id` in `Company` object) with `aria-label="Warehouse Search"`
    - Button: `removeWarehouse` (removes the Warehouse id from the `warehouses` list)
    - Checkbox: `active` (optional, boolean, defaults to checked) with `aria-label="Active"`
    - Secondary action: **"Cancel"** button - routes back to `/app/companies`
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
* The warehouse IDs will essentially be a dead link until the Warehouse Maintenance feature will be built.
* Analysis of the total and individual performance of individual warehouses is out of scope for this feature.