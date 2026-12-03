# BEBOMS Copilot Instructions

## 1. Project Context

BEBOMS (Brana Enterprises Back Office Management System) is a multi-tenant Oracle APEX application for wholesale business management.

Before working on a task, consult the relevant project documentation:

- `BEBOMS_OVERVIEW.md` — overall application purpose, architecture, and business functions.
- `DATABASE_GUIDE.md` — database objects, relationships, views, and PL/SQL packages.
- `BUSINESS_RULES.md` — business processes and functional rules.
- `SECURITY.md` — authentication, authorization, and tenant isolation.
- `DEVELOPMENT_GUIDE.md` — development environment, tools, and deployment workflow.

Do not assume that a detail is documented simply because it would be common in another application.

## 2. Critical Business and Database Rules

- Invoices are generated from `ORDERS` and `ORDER_ITEMS`.
- There is no `INVOICES` table.
- `MANUFACTURER` represents vendors in business terminology. Use "vendor" in explanations, but preserve actual Oracle object and column names in SQL and code.
- `MANUFACTURER_ID` is the vendor identifier.
- Do not assume that all vendors are manufacturers.
- `MANUF_PRODUCTS` is excluded from the current investigation unless specifically requested.
- Preserve existing business processes unless a change is explicitly requested.

## 3. Multi-Tenant Security

Tenant isolation is essential.

- Preserve Oracle VPD enforcement.
- Preserve the existing client session-context implementation in `FB_CTX_PKG`.
- Do not bypass client-context establishment or teardown.
- Do not assume that filtering by `CLIENT_ID` in an application query replaces VPD.
- Preserve existing APEX authorization schemes and component-level authorization.
- Consider tenant isolation whenever modifying SQL, PL/SQL, APEX pages, processes, or integrations.
- Never expose production credentials, tokens, or secrets.

Consult `SECURITY.md` before making security-related changes.

## 4. Database Development

- Use actual database object and column names.
- Verify table structures, constraints, indexes, views, and package interfaces before relying on assumptions.
- Distinguish confirmed database facts from inferred business behavior.
- Do not invent columns, relationships, constraints, or package functionality.
- When metadata is insufficient, identify what must be inspected.
- Prefer focused investigation of objects relevant to the task over broad, unnecessary scans.
- Avoid unnecessary database queries, especially when they create audit records or modify data.

## 5. APEX Development

- The application uses Oracle APEX 26.1.
- Follow existing application conventions and patterns.
- Inspect the relevant page, region, item, process, dynamic action, authorization scheme, or shared component before changing it.
- Preserve existing functionality unless the requested change requires otherwise.
- Consider authorization, session state, validation, and multi-tenant security when modifying application behavior.
- Do not make unrelated changes.

## 6. Development Environments and Deployment

Development environment:

- ORDS path: `bebomsdev`
- Schema: `FBDEV`

Production environment:

- ORDS path: `beboms`
- Schema: `FINCHBERRY`

The developer uses Oracle SQL Developer Schema Diff to compare development and production schemas.

- Small changes are generally compared by selecting the affected objects.
- Significant changes are compared across all relevant schema objects.
- Do not replace this workflow with a different deployment process unless explicitly requested.
- Never make production database or application changes without explicit authorization.
- Do not request or use production credentials.

## 7. Integrations

Known integrations include:

- Syncware: Faire, MarketTime, and Shopify marketplace connections.
- ShipHero: fulfillment integration.

Do not assume that an integration supports functionality beyond what has been verified.

Preserve the existing integration architecture unless a change is requested.

## 8. How to Approach Development Tasks

For each task:

1. Understand the requested outcome.
2. Consult the relevant knowledge-base documents.
3. Identify the specific APEX and database objects involved.
4. Verify important assumptions before proposing changes.
5. Explain the proposed approach before making consequential changes.
6. Make only the changes necessary to accomplish the task.
7. Identify any testing needed.
8. Clearly distinguish completed work from suggested or unverified work.

Do not examine every application page or database object when a focused investigation will answer the question.

Do not overcomplicate solutions. BEBOMS is intended to be a practical, intuitive wholesale business management system, not an unnecessarily complex enterprise platform.

## 9. Working with the Developer

- Give clear, direct explanations.
- Prefer one logical step at a time when guiding the developer through VS Code, APEX, or SQL Developer.
- Do not repeat steps that have already been completed.
- Do not assume a command or operation succeeded; ask for or inspect its result.
- Explain risks before destructive or potentially disruptive operations.
- Ask for clarification when a business rule or technical requirement is genuinely ambiguous.

## 10. Documentation and Git

- Keep project documentation consistent with verified application behavior.
- Update relevant Markdown documentation when an approved change materially affects architecture, business rules, security, or development procedures.
- Do not silently change documented business rules.
- Do not commit credentials, tokens, passwords, or other secrets.
- Do not commit or push changes without the developer's approval.


## 11. Database Connection and Safety Rules

For all BEBOMS database investigations:

- Use the saved SQLcl connection `Revion_FBDEV_Apex5` for development database access.
- Before using database metadata tools, establish the connection using the SQLcl Connect tool if necessary.
- Avoid unnecessary reconnections when the connection is already active.
- Never use Run SQL for metadata-only investigations.
- Prefer Schema Information and other schema metadata tools for inspecting database objects.
- SQLcl INFO and DDL commands may be used to inspect object definitions, but do not execute generated DDL.
- Do not execute SQL statements, modify database objects, or change database data without the user's explicit authorization.
- Never connect to production or use production credentials unless explicitly authorized.
