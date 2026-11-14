# Schema

The database schema of the backend, as of migration `feecf9d204b2` (November 2026). Alembic owns every table; there is no Prisma schema in this database anymore. The models in `models/` are the source of truth; `\d <table>` in `psql` shows any table's full details.

This is the **customer** database (`madras_menu_local`). The admin service has its own, separate database; see the `madras-menu-admin-backend` repo.

## At a glance

An arrow points from parent to child: "has many", through a foreign key on the child.

```mermaid
flowchart TB
    org["organizations<br/>one row per caterer (tenant)"]
    users["user_data<br/>vendors and clients"]
    projects["projects<br/>a booking"]
    orgcat["rate_card, equipment, live_stations<br/>the caterer's own price list"]
    pricing["pricing_models<br/>and their tiers, slots, rates,<br/>adjustments, additions, policy"]
    quotes["quotes<br/>quote_lines, quote_dishes"]
    up["user_projects<br/>who is on a project"]
    subs["subprojects<br/>the events"]
    extras["billing_info, account_activity"]
    inv["invoices<br/>per project or per event"]
    pay["invoice_line_items,<br/>billing_history"]
    notif["notifications<br/>per user"]

    org --> users
    org --> projects
    org --> orgcat
    org --> pricing
    users --> up
    projects --> up
    projects --> subs
    subs --> extras
    subs --> quotes
    pricing --> quotes
    projects --> inv
    subs --> inv
    inv --> pay
    inv --> notif
```

## All tables, by area

| Area | Tables | Notes |
|---|---|---|
| Tenant and people | `organizations`, `user_data`, `permissions`, `role_permissions` | The users table is `user_data`, not `users`. Roles (`vendor`, `client`, `platform_admin`) map to permissions through `role_permissions`. |
| Projects and events | `projects`, `user_projects`, `subprojects`, `billing_info`, `account_activity` | `user_projects` is a join table: its primary key is `(user_id, project_id)`. A subproject's event date is `subproject_date`. |
| Invoicing | `invoices`, `invoice_line_items`, `billing_history`, `invoice_number_counters`, `notifications` | `invoice_number_counters` hands out `INV-YYYY-NNNN` per organization per year. |
| Per-caterer catalog | `menu_items`, `menu_item_embeddings` (pgvector), `item_relationships`, `rate_card`, `equipment`, `live_stations` | Belong to an organization. Dish names are unique per caterer; `item_relationships` (the dish hierarchy) has composite foreign keys so a link can't join two caterers' dishes, and embeddings belong to their dish. `rate_card` replaced the old `price_tiers` table. Live station names are unique per caterer; a station records its meal times and may have no price yet. |
| Per-caterer pricing | `pricing_models`, `pricing_tiers`, `pricing_tier_courses`, `pricing_base_rates`, `pricing_adjustments`, `pricing_tier_additions`, `pricing_policies` | One pricing model per caterer per version; every other table belongs to a model. Composite foreign keys stop a row pointing at another caterer's or another version's rows. Data model only: no API or calculator yet. See [[Pricing-Model]]. |
| Quotes | `quotes`, `quote_lines`, `quote_dishes` | A price offered for a subproject, frozen: lines and dishes are copies, never recalculated. See [[Pricing-Model]]. |
| Shared | `tax_categories` | No organization column: one list for everyone. |
| Operations | `api_logs` | One row per API request (BE-24). |

22 tables in all, plus Alembic's `alembic_version`.

## Core tables

```mermaid
erDiagram
    organizations ||--o{ user_data : "employs"
    organizations ||--o{ projects : "owns"
    user_data |o--o{ projects : "vendor_on_project"
    projects ||--o{ user_projects : "members"
    user_data ||--o{ user_projects : "member of"
    projects ||--o{ subprojects : "events"
    projects ||--o{ invoices : "billed under"
    subprojects |o--o{ invoices : "optional event"
    user_projects ||--o{ invoices : "billed client must be a member"
    projects |o--o| invoices : "final_invoice_id"
    invoices ||--o{ billing_history : "payments, refunds"
    subprojects ||--o| billing_info : "billing summary"
    user_data ||--o{ notifications : "recipient"
    invoices |o--o{ notifications : "related"
    projects |o--o{ account_activity : "logged"
    invoices ||--o{ invoice_line_items : "lines"
    organizations ||--o{ invoice_number_counters : "INV numbering"
    organizations ||--o{ rate_card : "prices"
    organizations ||--o{ equipment : "rentals"

    organizations {
        uuid org_id PK
        varchar org_timezone
    }
    user_data {
        uuid user_id PK
        uuid user_org FK
        varchar role "vendor, client, platform_admin"
        varchar password_hash "null = invited, not joined"
        bool user_disabled
    }
    projects {
        uuid project_id PK
        uuid organization_id FK
        uuid vendor_on_project FK
        uuid final_invoice_id FK
        enum project_status
    }
    user_projects {
        uuid user_id PK
        uuid project_id PK
    }
    subprojects {
        uuid subproject_id PK
        uuid project_associated_to FK
        timestamptz subproject_date
    }
    invoices {
        uuid invoice_id PK
        uuid project_associated_to FK
        uuid subproject_id FK "nullable"
        uuid invoice_assigned_to FK
        enum invoice_status "Assigned, Accepted, Paid, Declined"
        numeric invoice_amount
        timestamptz due_date
        timestamptz invoice_deleted_at "soft delete"
    }
    billing_history {
        uuid id PK
        uuid invoice_id FK
        varchar event_type
        numeric amount
        timestamptz voided_at
    }
    billing_info {
        uuid subproject_id PK
        numeric total_invoiced
        numeric total_paid
        numeric balance_due
        enum status
        timestamptz next_due_date
    }
```

Not shown, and independent of the tables above: the dish catalog (`menu_items`, `item_relationships`, `menu_item_embeddings`), `tax_categories`, `permissions` / `role_permissions`, and `api_logs`.

## Rules the schema enforces

**Tenancy.** Every user and project belongs to one organization. A client belongs to one org, so a client of two catering companies has two accounts.

**Invoice relationships.** An invoice has three parents: project, subproject (optional) and client. On top of each one's own foreign key, two composite foreign keys keep them consistent:
- `invoices_assignee_project_member_fkey`: the billed client must be linked to the invoice's project in `user_projects`.
- `invoices_subproject_in_project_fkey`: the subproject must belong to the invoice's project. Skipped for project-level invoices.

**Deletes.** Foreign keys use `ON DELETE RESTRICT` unless the child is disposable (`user_projects`, `notifications` cascade; activity and logs set null). Invoices are soft-deleted. What happens to the children when a parent row is deleted:

| Deleting a… | Blocked by (RESTRICT) | Removed with it (CASCADE) | Link cleared (SET NULL) |
|---|---|---|---|
| organization | `user_data`, `projects`, `menu_items`, the `pricing_*` tables, `quotes` | `rate_card`, `equipment`, `live_stations`, `invoice_number_counters` | `api_logs` |
| project | `subprojects`, `invoices` | `user_projects` | `account_activity` |
| subproject | `billing_info`, `invoices`, `quotes` | | `account_activity` |
| invoice | `billing_history` | `notifications`, `invoice_line_items` | `projects.final_invoice_id`, `quotes.invoice_id` |
| user | `projects` (as vendor), `invoices` (billed to) | `user_projects`, `notifications` | `account_activity`, `api_logs` |

So an organization with any users or projects can't be deleted by accident; those have to go first.

**Invoice lifecycle** (`services/invoice_status.py`):

```
Assigned ──accept──▶ Accepted ──paid in full──▶ Paid
    └──reject──▶ Declined (final)      ◀──payment voided──┘
```

The status is never set directly; it changes only through accept/reject and payments. Accept and reject are idempotent.

**Billing.** Only `Accepted` and `Paid` invoices count. `billing_info` is a stored summary per subproject, recomputed from invoices and payments on every change, under a row lock. `overdue` is not stored: it's decided when read, from `next_due_date`. Payments can't exceed an invoice's remaining balance.

**Due dates.** Default to 7 days before the event; the vendor can change them; they move with the event when it's rescheduled, except on accepted or paid invoices.

## Setup

The local database runs in Docker on port `5433`.

```bash
docker compose up -d
```

Use the project's virtualenv (`env/`), not a global Python, and name the driver in the URL:

```bash
export DATABASE_URL=postgresql+psycopg2://postgres:postgres@localhost:5433/madras_menu_local
```

Apply migrations:

```bash
env/bin/python -m alembic upgrade head
```

Seed demo data, in this order (each refuses to run twice):

```bash
env/bin/python scripts/seed_dev.py --vendor-email <vendor email>
env/bin/python scripts/seed_tenant_demo.py
env/bin/python scripts/seed_billing_demo.py
```

Run the tests. They use a separate `madras_menu_test` database and build the schema from the models, not from migrations; run one test session at a time.

```bash
env/bin/python -m pytest -q
```

Start over with an empty database:

```bash
docker exec madras-postgres psql -U postgres -d madras_menu_local -c "DROP SCHEMA public CASCADE; CREATE SCHEMA public;"
```

then run the migrations again.

### Looking at the data

Postgres runs in the `madras-postgres` container. Open `psql` inside it:

```bash
docker exec -it madras-postgres psql -U postgres -d madras_menu_local
```

(Docker Desktop's Exec tab opens a shell, not the database: run `psql -U postgres -d madras_menu_local` there first.) Inside `psql`, backslash commands are psql's own and SQL statements end with `;`:

| Command | Shows |
|---|---|
| `\dt` | all tables |
| `\d organizations` | one table's columns, constraints and indexes |
| `\x` | toggles vertical output, for wide rows |
| `select org_id, org_name from organizations;` | rows |
| `select * from alembic_version;` | the migration the database is at |
| `\q` | quit |

A GUI such as TablePlus or DBeaver works too: host `localhost`, port `5433`, user `postgres`, database `madras_menu_local`.

### Writing migrations

- Autogenerate, then read the file before applying it. It doesn't detect enum value changes, and it can order constraints wrongly (a foreign key before the unique constraint it points at).
- Give composite constraints explicit names. The naming convention names a foreign key after its first column, which can clash with an existing one.
