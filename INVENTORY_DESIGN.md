# BEBOMS — Page 60 Inventory Update Design

**Status: Agreed — Pending Implementation**

This design records decisions agreed in principle. Implementation has not been authorized, and the proposed database and APEX changes below are not yet implemented.

## Purpose and scope

Page 60, Quick Inventory Update, will record completed manufacturing and finished-product inventory corrections. Users may update multiple products in its existing Interactive Grid and save them together with the built-in Save button.

The design covers three Page 60 inventory operations, record-level validation, finished-product inventory history, and raw-material consumption for manufacturing. The existing native Interactive Grid DML process will be retained. Page 34 Update Inventory sales-fulfillment processing and existing product inventory history functionality must be preserved.

## Agreed business rules

Each product row may perform exactly one operation:

| Field | Operation | Behavior |
|---|---|---|
| `QTY_ON_HAND` | Direct Correction | Sets finished-product inventory to the entered absolute quantity. |
| `ADD_TO_INVENTORY` | Manufacturing | Adds the manufactured quantity to finished-product inventory and consumes recipe materials. |
| `INVENTORY_CORRECTION` | Correction Adjustment | Adds or subtracts the entered quantity from finished-product inventory without consuming materials. |

### Direct Correction

- The quantity must be a whole number and cannot be negative.
- It does not consume raw materials.
- This operation applies to Page 60 and Page 6 (Product Details).

### Manufacturing

- `ADD_TO_INVENTORY` must be a positive whole number; zero and negative values are rejected.
- It records products that have already been manufactured, increases finished-product inventory, and consumes raw materials according to `PRODUCT_MATERIALS`.

### Correction Adjustment

- `INVENTORY_CORRECTION` must be a nonzero whole number and may be positive or negative.
- The resulting finished-product inventory cannot be negative.
- It does not consume raw materials.

## Agreed validation behavior

Page 60 will validate each submitted product row independently. Errors should be associated with the relevant Interactive Grid column so users can identify and correct the affected row inline.

The record-level validation will retrieve the current `PRODUCTS.QTY_ON_HAND` by `PRODUCT_ID`, compare it with submitted `QTY_ON_HAND`, identify the attempted operation, reject rows attempting more than one operation, and reject operations that would leave finished-product inventory below zero.

For conflicting operations, the error text will be:

> Invalid Inventory Update - You can change only 1 value per row

Separate validations, where appropriate, will enforce that `QTY_ON_HAND` is numeric, whole, and nonnegative; `ADD_TO_INVENTORY` is numeric, whole, positive, and nonzero; and `INVENTORY_CORRECTION` is numeric, whole, nonzero, and cannot reduce finished-product inventory below zero.

## Proposed technical implementation

These are planned implementation details, not existing behavior.

### Page 60 validation

Add an APEX Function Body (returning Error Text) validation associated with the Page 60 Interactive Grid. It will evaluate rows independently and associate each error with the appropriate grid column to provide row-specific inline feedback. The exact Function Body implementation and error association remain to be designed.

### Finished-product trigger and history

`PRODUCTS_BIU` will remain responsible for enforcing inventory changes and recording finished-product inventory history. It is planned to identify transaction types as follows:

| Inventory change | `TRANSACTION_TYPE` |
|---|---|
| Positive `ADD_TO_INVENTORY` | Manufacturing |
| `INVENTORY_CORRECTION` | Correction Adjustment |
| Direct `QTY_ON_HAND` change | Direct Correction |

`PRODUCT_INVENTORY_HISTORY` is planned to gain `TRANSACTION_TYPE` and `QUANTITY_CHANGED`. `QUANTITY_CHANGED` will be the signed difference `NEW_QTY_ON_HAND - OLD_QTY_ON_HAND`. A history row will be created only when inventory actually changes. Existing audit information will be retained: `PRODUCT_ID`, `CLIENT_ID`, `OLD_QTY_ON_HAND`, `NEW_QTY_ON_HAND`, `UPDATE_DATE`, and `UPDATED_BY`.

### Raw-material consumption for Manufacturing

Manufacturing is recorded after production is complete. For positive `ADD_TO_INVENTORY`, the planned process will:

1. Increase finished-product inventory.
2. Retrieve the product recipe from `PRODUCT_MATERIALS`.
3. Calculate material quantities consumed for the manufactured quantity.
4. Convert recipe quantities to each material's base unit.
5. Deduct required quantities from `MATERIALS.QTY_ON_HAND_BASE`.
6. Maintain `MATERIALS.QTY_ON_HAND` in its normal inventory UOM.
7. Record material inventory transactions for audit purposes.

Insufficient recorded raw-material inventory will not prevent manufacturing from being recorded. Material balances may become negative so clients can reconcile inventory discrepancies later. Direct Corrections and Correction Adjustments do not consume raw materials.

## Transaction integrity

Finished-product inventory updates, material consumption, and associated history records must be part of the same database transaction. If any part of a manufacturing transaction fails, all changes must roll back together. No internal `COMMIT` will be introduced into the new manufacturing routine.

## Existing functionality to preserve

- Page 60's built-in Interactive Grid Save button.
- The existing native Interactive Grid DML process.
- Existing row locking and lost-update protection.
- Page 34 Update Inventory sales-fulfillment processing.
- Existing product inventory history functionality, extended rather than replaced.

## Outstanding technical design decisions

Before implementation, the following remain to be settled:

1. Exact Function Body validation implementation and error association.
2. `INVENTORY_CORRECTION` column datatype, default, and constraints.
3. Exact `PRODUCTS_BIU` trigger processing sequence.
4. Material inventory transaction history table design.
5. Recipe UOM-to-base-UOM conversion and rounding rules.
6. Page 74 PO receiving updates to both material inventory quantities.
7. Atomic transaction behavior with the existing native Interactive Grid DML process.

No application or database changes have been made as part of this design.
