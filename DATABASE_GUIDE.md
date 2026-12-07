# BEBOMS Database Guide

## 1. Database Overview

BEBOMS uses an Oracle relational database. Its data model supports multiple wholesale businesses (clients) within a shared database.

The development schema is `FBDEV`. Production uses `FINCHBERRY`.

Most client-owned business records contain a `CLIENT_ID` identifying the tenant to which the record belongs.

Oracle Virtual Private Database (VPD) and application logic provide client data isolation.

## 2. Core Business Tables

### Clients and Customers

| Table | Purpose |
|---|---|
| CLIENTS | Identifies the wholesale businesses using BEBOMS |
| CUSTOMERS | Stores each client's wholesale customers |
| CUSTOMER_CONTACT | Stores customer contact-management information |

Important relationships:

- `CUSTOMERS.CLIENT_ID` references `CLIENTS.CLIENT_ID`.
- `CUSTOMER_CONTACT.CUSTOMER_ID` references `CUSTOMERS.CUSTOMER_ID`.

### Orders and Order Items

| Table | Purpose |
|---|---|
| ORDERS | Stores order header information |
| ORDER_ITEMS | Stores the individual products and quantities associated with an order |
| MY_ORDER | Staging/selection table used during order processing |

Important relationships:

- `ORDERS.CUSTOMER_ID` references `CUSTOMERS.CUSTOMER_ID`.
- `ORDERS.CLIENT_ID` references `CLIENTS.CLIENT_ID`.
- `ORDER_ITEMS.ORDER_ID` references `ORDERS.ORDER_ID`.
- `ORDER_ITEMS.PRODUCT_ID` references `PRODUCTS.PRODUCT_ID`.
- `ORDER_ITEMS.CLIENT_ID` references `CLIENTS.CLIENT_ID`.

An order has one order header and can have multiple order items.

**Invoices:** There is no separate `INVOICES` table. Invoices are generated from `ORDERS` and their associated `ORDER_ITEMS` records.

### Products and Product Structure

| Table | Purpose |
|---|---|
| PRODUCTS | Stores product information |
| PRODUCT_ITEMS | Defines relationships between products and other products |
| PRODUCT_LINE | Defines product lines |
| CLIENT_CATEGORIES | Defines client-specific product categories |
| PRICING_TIERS | Stores pricing-tier information |

Important relationships:

- `PRODUCTS.CLIENT_ID` references `CLIENTS.CLIENT_ID`.
- `PRODUCT_ITEMS` links products to other products.
- `PRODUCTS.CLIENT_CATEGORY_ID` references `CLIENT_CATEGORIES.CLIENT_CATEGORY_ID`.
- `PRODUCTS.PRODUCT_LINE_ID` references `PRODUCT_LINE.PRODUCT_LINE_ID`.

### Materials and Purchasing

| Table | Purpose |
|---|---|
| MATERIALS | Stores raw-material information |
| PRODUCT_MATERIALS | Links products to the materials used to make them |
| VENDOR_MATERIALS | Associates materials with vendors and purchasing information |
| UOM | Stores units of measure |
| UOM_CONVERSION | Supports unit-of-measure conversions |
| PURCHASE_ORDER | Stores purchase-order headers |
| PO_ITEMS | Stores purchase-order line items |

Important relationships:

- `PRODUCT_MATERIALS` links `PRODUCTS` and `MATERIALS`.
- `VENDOR_MATERIALS.MATERIAL_ID` references `MATERIALS.MATERIAL_ID`.
- `VENDOR_MATERIALS.MANUFACTURER_ID` references `MANUFACTURER.MANUFACTURER_ID`.
- `VENDOR_MATERIALS.UOM_ID` references `UOM.UOM_ID`.
- `VENDOR_MATERIALS.CLIENT_ID` references `CLIENTS.CLIENT_ID`.
- `PO_ITEMS` references `VENDOR_MATERIALS`.

`MATERIALS.BASE_UOM_ID` identifies the material's base unit of measure. A foreign-key constraint for this column has not yet been confirmed.

### Vendors

The physical database table is named `MANUFACTURER`, but its business meaning is **VENDOR**.

Important terminology:

- Use "vendor" in business explanations, documentation, and user-facing descriptions.
- Preserve actual Oracle object and column names in SQL, PL/SQL, DDL, and metadata references.
- `MANUFACTURER_ID` represents a vendor identifier.
- Vendor records are not necessarily limited to companies that manufacture products.

`VENDOR_MATERIALS` associates vendors with the materials they supply.

`MANUF_PRODUCTS` is intended to be renamed `VENDOR_PRODUCTS`. Its structure is intentionally excluded from the current investigation.

## 3. Sales Representatives and Commissions

| Table | Purpose |
|---|---|
| SALES_REPS | Stores sales representative information |
| SALES_REP_GROUP | Stores sales representative groups |
| COMM_PAYMENTS | Stores commission payment information |
| PAYMENT_METHODS | Stores available payment methods |

Orders can reference sales representatives, sales representative groups, payment methods, and commission payments.

## 4. Important Database Views

BEBOMS uses views to present joined and calculated business information.

| View | Purpose |
|---|---|
| CUSTOMERS_VW | Customer information |
| ORDERS_VW | Order information |
| ORDER_ITEMS_VW | Order-item information |
| PRODUCTS_VW | Product information |
| CUSTOMER_CONTACT_VW | Customer contact information |
| COMM_ORDERS_VW | Commission and order reporting |
| PURCHASE_ORDERS_VW | Purchase-order reporting |
| PO_ITEMS_VW | Purchase-order item reporting |
| MATERIALS_SUMMARY | Materials summary |
| MATERIAL_COST_VW | Material costing |
| SUPPLY_CHAIN_ESTIMATE_VW | Supply-chain estimates and projections |
| PRODUCT_INVENTORY_HISTORY_VW | Product inventory history |
| ORDER_PRODUCTION_VW | Order production information |
| PRODUCT_PROFIT | Product profitability |
| REORDER_RATE | Product reorder information |
| SALES_REP_PRODUCTS_SOLD | Products sold by sales representative |

Other views may exist. Investigate the actual view definition when a task depends on its calculations or joins.

## 5. Important PL/SQL Packages

| Package | Known Purpose |
|---|---|
| ORDER_PKG | Order processing, reorders, backorders, order totals, commission statements, and invoice-related operations |
| SUPPLY_CHAIN_CALC_PKG | Supply-chain calculations, projections, purchase-order data, and inventory updates |
| INVENTORY_PKG | Inventory operations, including `UPDATE_INVENTORY` |
| FB_CTX_PKG | Resolves client identity and establishes or clears database session context |
| COMPONENT_AUTHORIZATION_PKG | Handles component-level authorization |
| SHIPHERO_GRAPHQL_API | ShipHero product and order integration |
| SHIPHERO_API | ShipHero vendor and product integration |

Package internals have not all been examined. Confirm the actual implementation before changing package behavior.

## 6. Database Investigation Guidelines

When investigating or modifying the database:

1. Use the actual database metadata to confirm columns, constraints, indexes, and relationships.
2. Do not assume that similarly named columns have identical business meanings.
3. Inspect view definitions when report calculations or joins matter.
4. Inspect package specifications and bodies when business logic matters.
5. Consider `CLIENT_ID` and tenant isolation when working with client-owned data.
6. Do not assume that foreign-key constraints enforce matching client ownership across related records.
7. Preserve existing Oracle object names unless a deliberate database change is approved.

### Read-only investigation

When database changes are not intended, use metadata inspection rather than SQL execution tools that may create audit entries.

Do not execute DDL or DML during a metadata-only investigation.

## 7. Documentation Status

This guide is an initial map of the confirmed database structure, not a complete schema reference.

Additional tables, columns, constraints, and business rules should be documented as they become relevant to actual development tasks.

## Confirmed Primary and Foreign Keys

The following constraints were verified directly against the FBDEV development schema using database metadata inspection.

### Verified Columns

#### CUSTOMER_CONTACT

| Column | Data Type |
|---|---|
| CUSTOMER_CONTACT_ID | `NUMBER(15,0)` |
| CLIENT_ID | `NUMBER(10,0)` |
| CUSTOMER_ID | `NUMBER(10,0)` |
| CREATE_DATE | `DATE` |
| CREATED_BY | `VARCHAR2(50 CHAR)` |
| UPDATE_DATE | `DATE` |
| UPDATED_BY | `VARCHAR2(50 CHAR)` |
| CONTACT_NAME | `VARCHAR2(20 CHAR)` |
| NOTES | `VARCHAR2(1000 CHAR)` |

#### SALES_REPS

| Column | Data Type |
|---|---|
| SALES_REP_ID | `NUMBER` |
| SALES_REP_GROUP_ID | `NUMBER` |
| CLIENT_ID | `NUMBER(10,0)` |
| FIRST_NAME | `VARCHAR2(20 CHAR)` |
| LAST_NAME | `VARCHAR2(20 CHAR)` |
| INVOICE_INITIALS | `VARCHAR2(10 CHAR)` |
| CREATE_DATE | `DATE` |
| CREATED_BY | `VARCHAR2(50 CHAR)` |
| UPDATE_DATE | `DATE` |
| UPDATED_BY | `VARCHAR2(50 CHAR)` |
| ADDRESS1 | `VARCHAR2(60 CHAR)` |
| ADDRESS2 | `VARCHAR2(60 CHAR)` |
| CITY | `VARCHAR2(30 CHAR)` |
| COUNTRY_CODE | `VARCHAR2(3 CHAR)` |
| DOB | `DATE` |
| EMAIL | `VARCHAR2(50 CHAR)` |
| NOTES | `VARCHAR2(500 CHAR)` |
| PHONE | `VARCHAR2(25 CHAR)` |
| STATE | `VARCHAR2(2 CHAR)` |
| ZIP | `VARCHAR2(20 CHAR)` |
| ACTIVE_IND | `VARCHAR2(1 CHAR)` |
| DEFAULT_SR_IND | `VARCHAR2(1 CHAR)` |

#### SALES_REP_GROUP

| Column | Data Type |
|---|---|
| SALES_REP_GROUP_ID | `NUMBER` |
| CLIENT_ID | `NUMBER(10,0)` |
| GROUP_NAME | `VARCHAR2(50 CHAR)` |
| COMMISSION_PCT | `NUMBER(5,2)` |
| ADDRESS1 | `VARCHAR2(60 CHAR)` |
| ADDRESS2 | `VARCHAR2(50 CHAR)` |
| CITY | `VARCHAR2(30 CHAR)` |
| STATE | `VARCHAR2(2 CHAR)` |
| ZIP | `VARCHAR2(20 CHAR)` |
| PHONE | `VARCHAR2(25 CHAR)` |
| EMAIL | `VARCHAR2(50 CHAR)` |
| CREATE_DATE | `DATE` |
| CREATED_BY | `VARCHAR2(50 CHAR)` |
| UPDATE_DATE | `DATE` |
| UPDATED_BY | `VARCHAR2(50 CHAR)` |
| COUNTRY_CODE | `VARCHAR2(3 CHAR)` |
| ACTIVE_IND | `VARCHAR2(1 CHAR)` |

### Primary Keys

| Table | Constraint | Column |
|---|---|---|
| CUSTOMERS | CUSTOMERS_PK | CUSTOMER_ID |
| CUSTOMER_CONTACT | CUST_CONTACT_PK | CUSTOMER_CONTACT_ID |
| ORDERS | ORDER_PK | ORDER_ID |
| ORDER_ITEMS | ORDER_ITEMS_PK | ORDER_ITEM_ID |
| PRODUCTS | PRODUCTS_PK | PRODUCT_ID |
| SALES_REPS | SALES_REPS_PK | SALES_REP_ID |
| SALES_REP_GROUP | SALES_REP_GROUP_PK | SALES_REP_GROUP_ID |

### Foreign Keys

Inbound references are listed under the child table that owns the foreign-key constraint, not the referenced table. `CUSTOMER_CONTACT` owns its references to `CLIENTS` and `CUSTOMERS`; `COMM_PAYMENTS` and `SRG_CONTACTS` own their references to `SALES_REP_GROUP`.

| Child Table | Constraint | Foreign Key | Referenced Table | Referenced Column |
|---|---|---|---|---|
| CUSTOMERS | CUST_CLIENT_FK | CLIENT_ID | CLIENTS | CLIENT_ID |
| CUSTOMERS | SALES_REP_ID_FK | SALES_REP_ID | SALES_REPS | SALES_REP_ID |
| CUSTOMERS | SALES_REP_GROUP_FK | SALES_REP_GROUP_ID | SALES_REP_GROUP | SALES_REP_GROUP_ID |
| CUSTOMER_CONTACT | SYS_C001560131 | CLIENT_ID | CLIENTS | CLIENT_ID |
| CUSTOMER_CONTACT | SYS_C001560132 | CUSTOMER_ID | CUSTOMERS | CUSTOMER_ID |
| ORDERS | CLIENT_ORDERS_FK | CLIENT_ID | CLIENTS | CLIENT_ID |
| ORDERS | ORDERS_CUSTOMER_FK | CUSTOMER_ID | CUSTOMERS | CUSTOMER_ID |
| ORDERS | ORDER_SALES_REP_FK | SALES_REP_ID | SALES_REPS | SALES_REP_ID |
| ORDERS | ORDER_SRG_FK | SALES_REP_GROUP_ID | SALES_REP_GROUP | SALES_REP_GROUP_ID |
| ORDERS | ORDER_PAYMENT_METHOD_FK | PAYMENT_METHOD_ID | PAYMENT_METHODS | PAYMENT_METHOD_ID |
| ORDERS | COMM_PAYMENT_FK | COMM_PAYMENT_ID | COMM_PAYMENTS | COMM_PAYMENT_ID |
| ORDER_ITEMS | OI_CLIENT_FK | CLIENT_ID | CLIENTS | CLIENT_ID |
| ORDER_ITEMS | ORDER_ITEMS_FK | ORDER_ID | ORDERS | ORDER_ID |
| ORDER_ITEMS | ORDER_ITEMS_PRODUCT_FK | PRODUCT_ID | PRODUCTS | PRODUCT_ID |
| COMM_PAYMENTS | CP_SALES_REP_FK | SALES_REP_GROUP_ID | SALES_REP_GROUP | SALES_REP_GROUP_ID |
| SALES_REPS | SREP_CLIENT_FK | CLIENT_ID | CLIENTS | CLIENT_ID |
| SALES_REPS | SREP_GROUP_FK | SALES_REP_GROUP_ID | SALES_REP_GROUP | SALES_REP_GROUP_ID |
| SALES_REP_GROUP | SALES_REP_CLIENT_FK | CLIENT_ID | CLIENTS | CLIENT_ID |
| SRG_CONTACTS | SRG_CONTACTS_FK | SALES_REP_GROUP_ID | SALES_REP_GROUP | SALES_REP_GROUP_ID |

`CLIENT_ID` foreign keys reference `CLIENTS`, but do not enforce matching tenant ownership across related business rows. Tenant isolation is handled by the application's VPD and security context.

### Confirmed Cardinality

- One CUSTOMER can have many ORDERS.
- Each ORDER belongs to a CUSTOMER.
- One ORDER can have many ORDER_ITEMS.
- Each ORDER_ITEM belongs to an ORDER.
- One PRODUCT can appear in many ORDER_ITEMS.
- Each ORDER_ITEM references a PRODUCT.

### Additional Constraint

`ORDER_ITEMS_UK` is a unique constraint on:

- ORDER_ID
- PRODUCT_ID
- DAMAGED_ITEM_IND

This permits the same product to appear as separate order-item records when the damaged-item indicator differs, while preventing duplicate combinations of those three values.

### Documentation Notes

- These constraints and relationships were verified in the FBDEV schema.
- Do not assume that foreign keys enforce matching CLIENT_ID values between related records. Tenant isolation is handled through the application's VPD and related security mechanisms.
- Invoices are generated from ORDERS and ORDER_ITEMS. There is no INVOICES table.