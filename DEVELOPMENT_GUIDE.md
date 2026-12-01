# BEBOMS Development Guide

## 1. Development Environment

BEBOMS development uses two computers:

- XPS-8940: Primary development computer running VS Code, GitHub Copilot, and Oracle SQL Developer tools.
- XPS-15-7590: Used for ChatGPT and other supporting work.

The local BEBOMS Git repository is stored in OneDrive:

`C:\Users\albra\OneDrive\BEBOMS`

The repository is connected to:

`https://github.com/albrana/BEBOMS`

OneDrive provides cloud backup and synchronization. GitHub provides source control and version history. These serve different purposes.

## 2. Oracle Environments

| Environment | ORDS Path | Schema |
|---|---|---|
| Development | bebomsdev | FBDEV |
| Production | beboms | FINCHBERRY |

All development and testing should use FBDEV.

Never make database changes directly in production unless explicitly requested and approved.

Production credentials must never be placed in this repository or supplied to AI assistants.

## 3. Database Development

Database changes are normally made using Oracle SQL Developer against the FBDEV schema.

The established deployment process is:

1. Make and test changes in FBDEV.
2. Use SQL Developer Schema Diff to compare FBDEV with FINCHBERRY.
3. Select the objects to compare.
4. Review the differences.
5. Apply the intended changes to production.

For small changes, compare only the affected objects.

For significant changes, compare all relevant schema objects.

Do not replace this process with a different deployment strategy unless explicitly requested.

## 4. APEX Development

The application is developed using Oracle APEX.

When modifying APEX functionality:

- Understand the existing page, region, item, process, dynamic action, and authorization structure.
- Examine relevant application-export definitions before making changes.
- Identify associated database tables, views, and PL/SQL packages.
- Preserve existing functionality unless a change is requested.
- Consider the impact on other application pages and business processes.
- Test changes in the development environment before production deployment.

Do not assume that similarly named APEX components perform identical functions.

## 5. SQLcl MCP and Database Access

VS Code uses the Oracle SQL Developer for VSCode extension and SQLcl MCP Server to access Oracle database metadata and perform approved database operations.

The saved development connection is:

`Revion_FBDEV_Apex5`

The development schema is `FBDEV`.

Important considerations:

- Verify the active database connection and schema before database work.
- Do not use production credentials.
- For metadata-only investigations, prefer read-only metadata commands such as SQLcl `INFO` and generated DDL.
- Be aware that the SQLcl MCP Run SQL tool automatically records execution activity in `DBTOOLS$MCP_LOG`.
- Avoid Run SQL when the task specifically requires no database execution or audit-log changes.
- Never execute DDL or DML unless the task explicitly requires it and has been approved.

## 6. APEX Application Exports

APEX application exports are useful for understanding application structure and implementation.

The current investigated export was:

`f203(5).sql`

It is an export of application 203, "Sales Tracking System - Universal," from APEX 26.1.6.

It contains 70 application pages plus global page 0.

Application 203 must not be confused with production application 212.

Use application exports to investigate relevant pages and shared components. There is no requirement to examine every page when working on an unrelated feature.

## 7. Git and GitHub

The local repository is connected to GitHub.

Use Git to track intentional project changes.

Typical workflow:

1. Make or edit project files.
2. Review changes.
3. Commit meaningful changes.
4. Push commits to GitHub.

Do not commit credentials, passwords, access tokens, connection files containing secrets, or production configuration.

Do not overwrite existing repository files without reviewing their contents.

## 8. Copilot Development Practices

Copilot should assist with understanding and maintaining BEBOMS, not make assumptions about how it works.

Before proposing code changes:

1. Identify the specific requirement.
2. Locate the relevant APEX page or database object.
3. Examine the existing implementation.
4. Identify dependencies and possible side effects.
5. Explain the proposed change when it affects business logic, security, or database structure.

When working with Copilot:

- Prefer focused investigations over broad requests to analyze the entire application.
- Investigate one feature or a small group of related objects at a time.
- Do not invent table relationships, column names, or business rules.
- Distinguish confirmed facts from assumptions.
- Preserve existing application behavior unless instructed otherwise.
- Ask before making significant or potentially destructive changes.

## 9. Change Safety

Unless explicitly authorized:

- Do not modify production data or database objects.
- Do not execute DDL or DML.
- Do not delete existing application functionality.
- Do not change security or tenant-isolation logic.
- Do not change established deployment procedures.
- Do not introduce new integrations or dependencies unnecessarily.

When a task requires a change, identify what will be modified and why.

## 10. Development Priorities

BEBOMS should remain a straightforward, maintainable wholesale business-management application.

Prioritize:

- Reliability.
- Data integrity.
- Tenant isolation.
- Ease of use.
- Maintainability.
- Reuse of existing database and application functionality.

Avoid unnecessary complexity and changes that do not directly support a business requirement.