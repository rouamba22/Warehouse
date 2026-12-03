# Feature: Company and Warehouse

**Feature ID:** 9
**Kind:** Record-keeping
**Branch pattern:** `feature/9-company-warehouse`
**Status:** Draft
**Created:** 2026-12-02
**Input:** The warehouse belongs to one company. Stock is stored in bins inside that one warehouse. Workers scan those bin codes when they put stock away or pick an order.
**Depends on:** [Feature 1 — Staff Login and Access](feature-1-staff-login-access.md)
**Related:** [ADR-0005](../docs/adr/0005-client-server.md), [Company screen](../docs/ui/company.svg), [Bin list](../docs/ui/bins.svg)

This feature answers the review note that company and warehouse management were missing. There is one company and one warehouse.

---

## User Stories

### US-9.1: Manager keeps the company and warehouse record

**As a** Manager
**I want to** store the company name and the warehouse name and address
**So that** shipping and the Bill of Lading name the right place

**Priority:** P1

**Acceptance scenarios:** see ### US-9.1 under Gherkin AC

### US-9.2: Manager keeps the bin list

**As a** Manager
**I want to** add a bin such as `A-12` and turn a bin off
**So that** put away and picking can only use real bins

**Priority:** P1

**Acceptance scenarios:** see ### US-9.2 under Gherkin AC

### US-9.3: A Warehouse Worker can read bins but not edit them

**As a** Warehouse Worker
**I want to** scan a bin that the system already knows
**So that** I put stock in a real location

**Priority:** P1

**Acceptance scenarios:** see ### US-9.3 under Gherkin AC

---

## Requirements

- **FR-001**: The system MUST store exactly one company and exactly one warehouse.
- **FR-002**: Only a Manager MUST be able to edit the company name, warehouse name, and warehouse address.
- **FR-003**: A bin MUST have a unique code, such as `A-12`, and MUST belong to the one warehouse.
- **FR-004**: Only a Manager MUST be able to add a bin or mark a bin inactive.
- **FR-005**: A Warehouse Worker MUST be able to read active bins and MUST NOT be able to add or edit them.
- **FR-006**: Office Staff and Drivers MUST NOT open company or bin maintenance.
- **FR-007**: Put away and directed picking MUST reject a bin code that is missing or inactive with `Scan an active bin.`

---

## Assumptions

- The class system never adds a second company or a second warehouse.
- Bin codes are typed or scanned. They are not GPS coordinates.
- An inactive bin stays in history. New put away and picking cannot use it.

## Edge Cases

- A second company or warehouse is rejected with `This system has one company and one warehouse.`
- A duplicate bin code shows `That bin is already in use.`
- A missing field shows `Please fill in all required fields.`
- An inactive bin scan shows `Scan an active bin.`

## Success Criteria

- **SC-001**: A Manager can save company `North Warehouse Co.` and warehouse `Main Warehouse`.
- **SC-002**: A Manager can add bin `A-12` and see it on the bin list.
- **SC-003**: A Warehouse Worker can read `A-12` and cannot add a bin.

---

## Key Entities

- **Company**: the one business that owns the warehouse
- **Warehouse**: the one building where stock is stored
- **Bin**: a location inside that warehouse, identified by a code

---

## Initial Data Model

### `companies` table

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment. Only one row. |
| `name` | STRING(100) | Required |
| `phone` | STRING(30) | Optional |

### `warehouses` table

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment. Only one row. |
| `companyId` | INTEGER FK | Required, references `companies.id` |
| `name` | STRING(100) | Required |
| `address` | STRING(255) | Required |

### `bins` table

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `warehouseId` | INTEGER FK | Required, references `warehouses.id` |
| `code` | STRING(30) | Required, unique (example: `A-12`) |
| `aisle` | STRING(20) | Required |
| `isActive` | BOOLEAN | Required, default `true` |

### Associations

- The company has one warehouse.
- The warehouse has many bins.
- An item's `binLocation` matches a bin `code`.

---

## Gherkin AC

### US-9.1 — Manager keeps the company and warehouse record

#### Scenario: Manager saves the company and warehouse
* **Given** I am logged in as a Manager
* **When** I save company `North Warehouse Co.` and warehouse `Main Warehouse` at `100 Main Street`
* **Then** that company and warehouse are stored
* **And** there is still only one of each

### US-9.2 — Manager keeps the bin list

#### Scenario: Manager adds a bin
* **Given** I am logged in as a Manager
* **When** I add bin `A-12` in aisle `A`
* **Then** bin `A-12` appears on the bin list

#### Scenario: Duplicate bin code
* **Given** bin `A-12` already exists
* **When** I add another bin `A-12`
* **Then** the system blocks it and shows `That bin is already in use.`

### US-9.3 — A Warehouse Worker can read bins but not edit them

#### Scenario: Worker tries to add a bin
* **Given** I am logged in as a Warehouse Worker
* **When** I try to add a bin
* **Then** the system blocks it and shows `You do not have permission to perform this action.`

---

## Data Ownership

Company, warehouse, and bins are shared reference data. Only the Manager changes them.

| Action | Who |
|--------|-----|
| Edit company and warehouse | Manager |
| Add or deactivate a bin | Manager |
| Read active bins | Manager, Warehouse Worker |
| Open these screens | Not Office Staff, not Driver |

A wrong role gets `403` and `You do not have permission to perform this action.`

## API Requirements

Base path: `/warehouse`. Auth: Bearer token. Errors: `{ "message": "..." }`.

| Method | Path | Auth | Success | Errors |
|--------|------|------|---------|--------|
| GET | `/warehouse/company` | Yes | `200` the one company and its warehouse | `403` |
| PUT | `/warehouse/company` | Yes | `200` updated company and warehouse | `400` `Please fill in all required fields.` · `403` |
| GET | `/warehouse/bins` | Yes | `200` array of active bins | `403` |
| POST | `/warehouse/bins` | Yes | `201` bin | `400` `That bin is already in use.` or `Please fill in all required fields.` · `403` |
| PATCH | `/warehouse/bins/:id/deactivate` | Yes | `200` bin with `isActive: false` | `403` · `404` `Scan an active bin.` |

## Screen Requirements

| Screen | Route | Who | Picture |
|--------|-------|-----|---------|
| Company and warehouse | `/company` | Manager | [company.svg](../docs/ui/company.svg) |
| Bin list | `/bins` | Manager | [bins.svg](../docs/ui/bins.svg) |

The bin list is the selection screen. Choosing a row opens that bin.

- Company labels: **Company name**, **Phone**, **Warehouse name**, **Address**, button **Save**.
- Bin labels: **Bin**, **Aisle**, button **Add bin**, button **Deactivate**.
- Empty bin list: `No bins yet.`
- Loading: `Loading...`

The scanner screen used by put away and picking is [scanner.svg](../docs/ui/scanner.svg). It reads a bin code, then an item number. It does not edit the bin list.

## Definition of Done

*   [ ] Backend and frontend implemented per this spec (**FR-001** through **FR-007**)
*   [ ] **Success Criteria (SC-001** through **SC-003)** met
*   [ ] Only one company row and one warehouse row can be stored
*   [ ] Inactive bins cannot be used by put away or picking
*   [ ] `features/reference/data-model.md`, `api.md`, and `behavior.md` updated

## Out of Scope

*   A second company or a second warehouse
*   Bin capacity, zone maps, and GPS
*   The scan flow itself ([Feature 5](feature-5-supplier-ordering-receiving.md) and [Feature 6](feature-6-customer-order-management.md))
