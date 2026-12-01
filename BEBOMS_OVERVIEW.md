# BEBOMS — Brana Enterprises Back Office Management System

## Purpose

BEBOMS is a multi-tenant, web-based wholesale business management system built with Oracle APEX and Oracle Database.

It provides wholesale businesses with an integrated system for managing customers, products, orders, invoices, sales representatives, commissions, purchasing, inventory, and related business operations.

BEBOMS is designed to be practical and easy to use rather than an overly complicated, all-purpose enterprise system.

## Business Model

BEBOMS is intended to be offered as a SaaS application to multiple wholesale businesses (clients).

Each client operates within the shared application and database infrastructure. Client data is isolated using Oracle Virtual Private Database (VPD) and application-level security.

The application is hosted by Revion.

## Technology

- Oracle APEX for the web application.
- Oracle Database for application data and business logic.
- Oracle REST Data Services (ORDS) for REST API access.
- Oracle PL/SQL packages, procedures, functions, views, and triggers for database operations.
- External integrations include Syncware and ShipHero.

## Major Business Functions

- Customer management
- Product catalog and product configuration
- Order entry and order management
- Invoice and packing slip generation
- Sales representative and commission management
- Vendor management
- Purchase orders and purchasing
- Finished-goods and raw-material inventory
- Supply chain planning and projections
- Reporting and business analysis

Available functions depend on the client's enabled modules and permissions.

## Core Business Relationships

- A customer can have multiple orders.
- An order belongs to a customer.
- An order can contain multiple order items.
- Each order item identifies a product and its ordered quantity and other order-specific details.
- Products can be composed of other products and/or raw materials.
- Products and materials can be associated with vendors.

### Invoices

There is no separate INVOICES table.

Invoices are generated from the ORDERS and ORDER_ITEMS records. The order header and its associated order items provide the information used to generate the invoice.

## Multi-Tenant Architecture

- CLIENTS identifies the wholesale businesses using BEBOMS.
- Business records are associated with a CLIENT_ID.
- Oracle VPD provides tenant-level data isolation.
- Application authentication and authorization determine what users can access and do.
- Database session context is established through FB_CTX_PKG.

## Development Environments

Two Oracle environments are used:

| Environment | ORDS Path | Schema |
|---|---|---|
| Development | bebomsdev | FBDEV |
| Production | beboms | FINCHBERRY |

Development and testing take place in FBDEV. Production uses FINCHBERRY.

Production credentials must never be included in project documentation, source control, or AI prompts.

## Development and Deployment Workflow

1. Make database changes in the FBDEV development schema using SQL Developer.
2. Make and test APEX application changes in the development environment.
3. Use SQL Developer Schema Diff to compare FBDEV with FINCHBERRY.
4. Select the appropriate database objects for comparison. Small changes generally require comparing only affected objects; significant changes may require comparing all objects.
5. Review and apply the intended changes to production.
6. Install the tested APEX application in production when ready.

Do not replace this established workflow with a different deployment process unless explicitly requested.

## Documentation Principles

This repository will serve as the persistent knowledge base for BEBOMS development.

Documentation should distinguish between:

- **Confirmed facts:** Established by database metadata, application exports, or explicit business rules.
- **Business interpretations:** Explanations of how the application is intended to work.
- **Unverified assumptions:** Items that require further investigation.

Do not invent database relationships, business rules, or application behavior. Investigate relevant objects and code when a development task requires additional understanding.