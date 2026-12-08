# BEBOMS Business Rules

## 1. General Principles

BEBOMS is designed to support wholesale business operations.

The application should remain practical, intuitive, and easy to use. Avoid adding unnecessary complexity or functionality that does not serve a clear business purpose.

Business data belongs to a specific BEBOMS client (tenant). Client data must remain isolated from other clients.

## 2. Customers

- Customers are associated with a BEBOMS client.
- A customer can have multiple orders.
- Customer records include company, contact, billing, shipping, payment, and sales-representative information.
- Customer contact-management information is maintained separately through `CUSTOMER_CONTACT`.
- Customer records may include notes, tags, contact preferences, and next-contact dates.

Do not assume that all customers have identical billing and shipping addresses.

## 3. Products

- Products belong to a BEBOMS client.
- Products may be organized by product line and client-specific product category.
- Products may have pricing-tier information.
- Products can be related to other products through `PRODUCT_ITEMS`.
- Products can be associated with raw materials through `PRODUCT_MATERIALS`.

Product structure and costing can affect inventory, purchasing, and order production.

## 4. Orders

- Orders belong to a customer and a BEBOMS client.
- An order consists of an order header in `ORDERS` and one or more associated records in `ORDER_ITEMS`.
- Order items identify the products and quantities included in an order.
- Orders may be associated with sales representatives, sales representative groups, payment methods, and commission payments.
- Order processing can involve inventory updates, production, reorders, and backorders.

The actual order-processing rules are implemented in application logic and database packages, particularly `ORDER_PKG`. Examine the relevant implementation before changing order behavior.

## 5. Invoices and Packing Slips

There is no separate `INVOICES` table.

- Invoices are generated from `ORDERS` and `ORDER_ITEMS`.
- The order header and its associated order items provide the underlying invoice information.
- Packing slips are also generated from order information.
- Invoice and packing-slip generation may use external document-generation functionality.

Do not introduce an assumed invoice-table relationship or treat invoices as independently stored order records.

## 6. Sales Representatives and Commissions

- Customers and orders may be associated with sales representatives.
- Sales representatives may belong to sales representative groups.
- Commission information is associated with orders and commission-payment records.
- Commission statements and commission totals are handled through database application logic, including `ORDER_PKG`.

Verify the actual commission calculation and payment rules before modifying them.

## 7. Vendors and Purchasing

In business terminology, use **vendor**, not manufacturer.

The physical Oracle table `MANUFACTURER` represents vendor records.

- Vendors may supply raw materials.
- `VENDOR_MATERIALS` associates a vendor with a material and contains vendor-specific purchasing information.
- Vendor-material information includes unit of measure, package quantity, list price, lead time, and other purchasing details.
- Purchase orders are stored in `PURCHASE_ORDER`.
- Purchase-order line items are stored in `PO_ITEMS`.

Do not assume that vendors are exclusively manufacturers.

## 8. Materials and Inventory

BEBOMS supports finished-goods inventory and raw-material inventory.

- Products can be composed of raw materials.
- `PRODUCT_MATERIALS` identifies the materials associated with products and includes quantity and unit-of-measure information.
- Materials have a base unit of measure (`MATERIALS.BASE_UOM_ID`).
- Vendor purchasing units and material base units may differ.
- Unit-of-measure conversions are supported through `UOM` and `UOM_CONVERSION`.

Inventory and supply-chain operations are implemented in database packages, including `INVENTORY_PKG` and `SUPPLY_CHAIN_CALC_PKG`.

Do not change inventory calculations, material consumption, or unit conversions without examining the relevant implementation.

The agreed Page 60 inventory update design, pending implementation, is documented in [INVENTORY_DESIGN.md](./INVENTORY_DESIGN.md).

## 9. External Integrations

### Syncware

Syncware provides marketplace integration for supported services, including:

- Faire
- MarketTime
- Shopify

Syncware communicates with BEBOMS through ORDS and supports the exchange of marketplace-related business data.

### ShipHero

ShipHero provides fulfillment integration.

Known integration responsibilities include:

- Creating and updating products.
- Creating and updating orders.
- Managing vendor-related information in ShipHero.
- Retrieving fulfillment information for orders.

BEBOMS periodically retrieves fulfillment status from ShipHero.

Do not assume that every BEBOMS client has ShipHero enabled or that every client shares the same integration configuration.

## 10. Client Modules and Features

BEBOMS supports optional modules and features. Available functionality depends on the client's configuration and permissions.

Known functionality includes:

- Basic wholesale business management.
- Sales representatives and commissions.
- Custom invoices and packing slips.
- Invoice email functionality.
- Customer contact management.
- Vendors and purchase orders.
- Inventory management.
- ShipHero integration.
- Replenishment and supply-chain functionality.

The actual availability of a feature is controlled by application configuration and authorization logic.

## 11. Rules for Future Development

Before changing business logic:

1. Identify the affected business process.
2. Identify the relevant APEX pages, database objects, and PL/SQL packages.
3. Examine existing implementation rather than assuming how the process works.
4. Consider tenant isolation and client-specific configuration.
5. Preserve existing behavior unless a change is explicitly requested.
6. Identify any effects on orders, invoices, inventory, commissions, purchasing, and integrations.
7. Clearly distinguish confirmed rules from assumptions requiring verification.

Do not introduce new business rules merely because they appear conventional in other wholesale applications.