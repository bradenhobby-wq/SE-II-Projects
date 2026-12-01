# Assumptions
- What already exists (e.g. Feature 1 auth is on `dev`)
- What you are deliberately not building yet

## Edge Cases
- Empty required field → Return 400 Bad Request 
- Cross-user access → Return 404 Not Found
- Duplicate / invalid input → Return 400 Bad Request


## Data Ownership & Isolation
The user can access any object that their role is allowed to access. A role is allowed to access certain objects, but they can access any one of those objects (under their warehouse and company, of course).
| Rule | Requirement |
|------|-------------|
| **Read scope** | Filter query to only return data when `req.user.employee.role` equals `Inventory Clerk` or `Manager` |
| **Write scope** | Allow update/delete only when `req.user.employee.role` equals `Inventory Clerk` or `Manager` |
| **Create scope** | New `Product` objects can only be created by a user whose `req.user.employee.role` equals `Inventory Clerk` or `Manager` |
| **Cross-user access** | A resource that is not accessible by a `Inventory Clerk` or `Manager` → `404` (not `403`) |
| **UI scope** | UI shows only data returned for the signed-in user |
| **Implementation** | Shared helper in `app/authorization/` — do not duplicate scope in every
controller |



## API Requirements
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/CommonItems/:sku` | Yes | Retrieve all entities matching search query |
| `PUT` | `/warehouse/CommonItems/:sku` | Yes | Edit an existing product |
| `POST` | `/warehouse/CommonItems/:sku` | Yes | Create an entity |
**Create request body:**
```json
{
  "name": "GTA 6",
  "sku": "WDG-100",
  "upc": "880123456789",
  "productDescription": "So it's not stuck in perpetual development?",
  "minStock": 10,
  "maxStock": 100,
  "currentStock": 25,
  "salesPrice": 79.99,
  "supplierId": "ASJ-12",
}

Success response ( 200 / 201 ):
{
  "name": "GTA 6",
  "sku": "WDG-100",
  "upc": "880123456789",
  "productDescription": "So it's not stuck in perpetual development?",
  "minStock": 10,
  "maxStock": 100,
  "currentStock": 25,
  "salesPrice": 19.99,
  "supplierId": "ASJ-12",
  "userId": 5
}

Error response: 
* 400 Bad Request (Duplicate Entry):
  { "message": "SKU or UPC already in use" }
* 400 Bad Request (Empty Required Fields):
  { "message": "Required fields are not filled out by user" }

Not found / not owned: 404 (do not use 403 )


## 3. Screen Requirements
### What it is
What the user sees and clicks: routes, views, primary actions, dialogs, empty/loading/error states,
and app chrome. Frontend tests and Vitest labels come from here.


## Screen Requirements
### View: [Resource Name] List — route name `/app/[resources]`
- **Heading / Purpose:** "[Resource Name] Overview" - displays all matching [resources].
- **Primary Action:** **Add New [Resource]** `oc-cta` - opens the creation dialog/form
- **Fields & Controls:**
    - Search input with `aria-label="Search [resources]"`
    - Table/Grid displaying `[field_1]`, `[field_2]`, and `[field_3]`
    - Item row actions: **Edit** (`aria-label="Edit [resource]"`), **[Deactivate or Delete?]** (`aria-label="[Deactivate or Delete?] [resource]"`)
- **Empty state:** "No [resources] found. Click 'Add New [Resource]' to get started."
- **Loading / error:** Displays skeleton table while fetching; `<v-alert type="error">` with message "Failed to load [resources]. Please refresh." on network or server failure.
**App chrome:**
- Adds a link for "Supplier Orders" to the main menu

OR USE THIS ONE:

**App chrome:**
- Does not add any links to this page on the MenuBar. This page is only meant for testing.


### View: [Create/Edit Resource] - route `/app/[resources]/[new|id]`

- **Heading / Purpose:** "[Create/Edit] [Resource Name]" - allows users to specify properties for a [resource].
- **Primary action** **"Save [Resource Name]"** `oc-cta` - validates inputs and submits `POST`/`PUT` payload.
- **Fields & Controls:**
    - Input field: `[Field 1]` (required, text) with `aria-label="[Field 1 Name]"`
     - Searchable dropdown (combobox): `Customer.id` (required, queries `GET /warehouse/customers?search={input}`, displays `[id] - [Customer Name]`, stores `id` in `CustomerOrder` object) with `aria-label="Customer Search"`
    - Repeating group: `order[]` (required, minimum 1 item; dynamically added/removed)
        - Searchable dropdown (combobox): `order[].productSku` (required, queries `GET /warehouse/CommonItems?search={input}`, displays `[SKU] - [Product Name]`, stores `sku` in `Merchandise` object) with `aria-label="Product Search"`
        - Input field: `order[].cases` (required, integer, min 1) with `aria-label="Number of Cases"`
        - Input field: `order[].qtyPerCase` (required, integer, min 1) with `aria-label="Quantity Per Case"`
        - Input field: `order[].price` (required, decimal, min 0.01) with `aria-label="Unit Price"`
    - Button: `removeMerchandise` (removes this row from `order[]`) with `aria-label="Remove Merchandise Item"`
    - Checkbox: `active` (optional, boolean, defaults to checked) with `aria-label="Active"`
    - Secondary action: **"Cancel"** button - routes back to `/app/[resources]`
- **Empty State:** N/A (blank form for creation and loaded form for editing)
- **Loading / error:**
    - Field error messages for invalid input; `v-alert type="error">` at top of page with message "Invalid input in [Field_Name]"
    - Error messages for empty input in required fields; `v-alert type="error">` at top of page with message "Must fill out [Field_Name]"



## Definition of Done
### What it is
The feature-local merge checklist. If a box is unchecked, the feature is not ready to merge to `dev`.
### Template
```markdown

## Definition of Done
* [ ] Backend and frontend implemented per this spec (**FR-00N** satisfied)
* [ ] **Success Criteria (SC-00N)** met
* [ ] All mapped tests pass (`npm test`)
* [ ] Test Coverage Map complete
* [ ] `features/reference/data-model.md` updated (if schema changed)
* [ ] `features/reference/api.md` updated (if API changed)
* [ ] `features/reference/behavior.md` updated (if product rules changed)


## Out of Scope
* Password reset
* Full todo dashboard ([Feature 2](./feature-2-todo-list-management.md))
* Todo items inside lists ([Feature 3](./feature-3-todo-list-item-management.md))