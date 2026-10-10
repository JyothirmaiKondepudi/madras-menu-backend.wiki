# Schema

The database schema of the backend, as of migration `5bb8ebe4bd8d` (October 2026). Alembic owns every table; there is no Prisma schema in this database anymore.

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

Not shown, and independent of the tables above: the menu catalog (`menu_items`, `item_relationships`, `menu_item_embeddings`, `tax_categories`, `live_stations`, `price_tiers`), `permissions` / `role_permissions`, and `api_logs`.

## Rules the schema enforces

**Tenancy.** Every user and project belongs to one organization. A client belongs to one org, so a client of two catering companies has two accounts.

**Invoice relationships.** An invoice has three parents: project, subproject (optional) and client. On top of each one's own foreign key, two composite foreign keys keep them consistent:
- `invoices_assignee_project_member_fkey`: the billed client must be linked to the invoice's project in `user_projects`.
- `invoices_subproject_in_project_fkey`: the subproject must belong to the invoice's project. Skipped for project-level invoices.

**Deletes.** Foreign keys use `ON DELETE RESTRICT` unless the child is disposable (`user_projects`, `notifications` cascade; activity and logs set null). Invoices are soft-deleted.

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

### Writing migrations

- Autogenerate, then read the file before applying it. It doesn't detect enum value changes, and it can order constraints wrongly (a foreign key before the unique constraint it points at).
- Give composite constraints explicit names. The naming convention names a foreign key after its first column, which can clash with an existing one.
