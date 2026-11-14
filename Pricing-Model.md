# Pricing model

How caterers' prices are stored, and how a quote keeps the price that was
offered. This is the data model and validated inputs only: there are no
pricing endpoints and no quote calculator yet (see **Follow-on work**).
Subscription plans (what caterers pay us) live in the admin service, not here.

## The idea: one framework, a pricing method per caterer

Caterers don't all price the same way. Madras prices a tiered package per
guest; another caterer may price per tray, per hour, or as a flat package. So
the model doesn't force one structure on everyone:

```mermaid
flowchart TB
    pm["pricing_models<br/>one row per caterer per version<br/>method + version + status"]
    subgraph tiered["tiered_per_guest settings (Madras's method)"]
        tiers["pricing_tiers"] --> courses["pricing_tier_courses"]
        tiers --> additions["pricing_tier_additions"]
        rates["pricing_base_rates"]
        adj["pricing_adjustments"]
        policy["pricing_policies"]
    end
    pm --> tiered
    stations[("live_stations<br/>caterer's add-on catalog")]
    quote["quotes<br/>quote_lines · quote_dishes"]
    pm --> quote
    tiered -. "calculator (not built)" .-> quote
    stations -. "add-ons" .-> quote
```

- **A pricing method** is a calculator in code plus its own settings tables.
  Today there is one, `tiered_per_guest`. A caterer whose pricing works the
  same way as Madras's uses it with their own tier names and rates: that's
  data, no code. A caterer who prices in a genuinely different way gets a new
  method, added when a real caterer needs it.
- **Every method produces the same output**: a quote with frozen lines. So
  invoices, the client portal and reports never need to know how a caterer
  prices.
- **No per-caterer tables.** All caterers share these tables; every row has an
  `org_id`. Composite foreign keys stop a row pointing at another caterer's or
  another version's rows, even through direct SQL. Ownership doesn't filter
  reads by itself: endpoints must scope every query to the caller's
  organization, including lookups by id. Input schemas never accept an
  organization id from the caller.

## Versions

`pricing_models` has one row per caterer per version: `method`, `version`
(1, 2, ...), `status` (`draft`, `published`, `retired`), a name and notes.

- A caterer has at most one **published** version; quotes are priced with it.
- Changes go into a new **draft** version, which is published when ready; the
  old one becomes `retired`. Only drafts should be edited (the endpoints must
  enforce this; the database doesn't).
- Every settings row carries `pricing_model_id`. Deleting a draft removes its
  settings with it. A version that a quote used can't be deleted.

## `tiered_per_guest` settings

| Table | Holds |
| --- | --- |
| `pricing_tiers` | The caterer's tiers: name, display order, which one is the base. Names (ignoring case), positions and the one active base tier are unique per version. |
| `pricing_tier_courses` | A tier's **course slots**: how many dishes of each course it includes (`dish_count`), and which dish classes its base price covers (`included_price_weights`). |
| `pricing_base_rates` | Base package price per guest and a minimum charge, with conditions. `inclusions` is display text for proposals; the slots above are the rules. |
| `pricing_tier_additions` | Explicit extras a higher tier adds to the base package, per guest or per event. |
| `pricing_adjustments` | Conditional surcharges, optionally limited to one tier and to either one dish (`menu_item_id`) or one dish class (`price_weight`), never both. |
| `pricing_policies` | One per version: currency, service charge %, gratuity %, tax mode, rounding increment, default deposit %, how many days a quote is valid. |

### The dishes change, the slots don't

A tier is not a fixed list of dishes. It is a set of slots, for example
Elegant = 2 starters, 3 mains, 1 rice, 1 bread, 1 dessert, each slot covering
`light` and `standard` dishes. Each event's menu fills those slots with
whatever dishes suit it:

- The base rate pays for the slots, so which dishes fill them doesn't change
  the price.
- A dish whose class the slot doesn't cover (a `premium` main in Elegant) adds
  the surcharge configured for that class: an adjustment with
  `price_weight = 'premium'`, optionally for that tier only.
- `course` uses the same values as `menu_items.course`, and the classes are
  `menu_items.price_weight` (`light`, `standard`, `premium`).

This is also what the menu engine needs to fill a menu for a tier.

### Conditions and amounts

Base rates, additions and adjustments support:

- Optional event type, service style, and diet category, using the existing
  choice lists. NULL means "any"; every condition given must match.
- Inclusive minimum/maximum guest counts (minimum defaults to 1; no maximum
  means unbounded).
- A required effective-from date and an optional, exclusive effective-until.
- A three-letter uppercase currency code. There is no currency conversion.

Amounts are `Numeric(12, 2)` and can't be negative; a zero amount is an extra
included at no charge. Additions and adjustments are per `guest` or per
`event`. The model accepts no formulas, SQL or expressions. Leave event type
empty to share a rate across events; add per-event rates only where the
business really prices differently.

### Tax

`pricing_policies.tax_mode`:

| Mode | Meaning |
| --- | --- |
| `per_dish_category` (default) | each dish's `tax_categories` rate, as the old app did |
| `flat_rate` | `flat_tax_percent` on the whole quote (required in this mode, and only in it) |
| `none` | no tax on the quote |

## Live stations

`live_stations` is each caterer's add-on catalog: name, cuisine (`region`),
`veg_nonveg` (`veg`, `nonveg`, `both`), `meal_periods` (`breakfast`, `lunch`,
`dinner`; empty means not specified), price per guest, minimum guests,
equipment needed, description, active. Names are unique per caterer ignoring
case. Any pricing method can add a station to a quote; the quote copies its
price.

The price may be empty, so a caterer's list can be loaded before it is
priced. A station with no price can't be added to a quote (the quote
endpoints must refuse it).

Load a caterer's list from CSV (safe to re-run: an existing name is updated,
not duplicated; any invalid row stops the whole import and is reported):

```bash
DATABASE_URL=postgresql+psycopg2://postgres:postgres@localhost:5433/madras_menu_local \
  env/bin/python scripts/import_live_stations.py --org-id <org uuid> --csv stations.csv --dry-run
```

Columns: `name`, `region`, `veg_nonveg` (required); `price_per_person`,
`meals` (separated by `;` or `|`), `min_guests`, `description`,
`equipment_needed` (separated by `;` or `|`), `active` (optional). Header names are matched ignoring case and punctuation,
so `Veg/Nonveg` and `Price Per Person` work.

## Quotes

| Table | Holds |
| --- | --- |
| `quotes` | One offer for one subproject: pricing version and tier, guest count, status, valid-until date, discount %, and the totals (subtotal, discount, service charge, gratuity, tax, total, per guest). `invoice_id` records the invoice made from it. |
| `quote_lines` | The frozen price breakdown, in order: `kind` (base, tier_addition, dish_surcharge, adjustment, live_station, rate_card, equipment, service_charge, gratuity, tax, discount, custom), unit, quantity, unit price, line total, and the rate it came from (`source_table`, `source_id`, for auditing; no foreign key). |
| `quote_dishes` | The dishes on the quoted menu, with course, name, class and surcharge as they were then. The name is copied, so the quote reads correctly if the dish is later renamed or removed. |

- **Quotes never recalculate.** Editing a rate, a station or a dish never
  changes a quote already given.
- **Status:** `draft` → `sent` → `accepted` / `declined` / `expired`, or
  `superseded` by a newer quote. `sent` and `accepted` require their
  timestamps.
- Only a `discount` line is negative. Lines and dishes are deleted with their
  quote. A subproject with quotes can't be deleted.
- Accepting a quote doesn't create an invoice by itself (not decided yet; see
  below).

## Madras onboarding

Create a `tiered_per_guest` pricing model for the Madras organization only,
with these tiers:

| name | position | isBase |
| --- | --- | --- |
| Elegant | 0 | true |
| Premium | 1 | false |
| Luxury Premium | 2 | false |

All tiers start from the applicable base rate; position is display order, not
inheritance. Premium and Luxury Premium each list their own additions: if both
include an extra starter, record it for both. Don't also configure the same
extra as an adjustment, or it would be charged twice.

No prices, slots or policy are seeded: Madras's rates haven't been supplied,
and no migration guesses which organization is Madras.

## Migrations

| Revision | Does |
| --- | --- |
| `a7b83c91d204` | creates `pricing_tiers`, `pricing_base_rates`, `pricing_adjustments`, `pricing_tier_additions` |
| `bad71e322a9c` | adds `pricing_models` and links those four tables to it; adds `pricing_tier_courses`, `pricing_policies`, `pricing_adjustments.price_weight`; makes `live_stations` caterer-owned; adds `quotes`, `quote_lines`, `quote_dishes` |
| `552b37e24963` | adds `live_stations.meal_periods`; lets `live_stations.price_per_person` be empty. Its downgrade stops if any station has no price |

`bad71e322a9c` stops with a clear error if the pricing tables or
`live_stations` already have rows, since those rows have no pricing model or
organization to assign. Its downgrade has the same rule.

The old `price_tiers` table no longer exists: migration `45b406b85355` (the
rate card, BE-07) dropped it.

## Follow-on work

1. Endpoints, organization-scoped, with permissions, to manage pricing
   versions (draft, publish), their settings, and live stations.
2. The `tiered_per_guest` calculator: deterministic matching (exactly one
   applicable base rate; missing or ambiguous matches need review), surcharges
   for uncovered dish classes, stacking and rounding order, then policy
   (service charge, gratuity, tax).
3. Quote endpoints: create from a subproject and a menu, send, accept,
   supersede, expire, and make an invoice from an accepted quote.
4. Open decisions: are premium dishes covered in higher tiers (a data choice
   per slot); is a service charge or gratuity normal; should accepting a quote
   create the invoice automatically; quote-level discount versus the invoice's
   adjustment percentage.
5. `pricing_adjustments.menu_item_id` and `quote_dishes.menu_item_id` don't
   yet check that the dish belongs to the same caterer (dishes are per
   caterer since migration `feecf9d204b2`); add composite foreign keys.
6. Madras's 44 live stations are loaded without prices; set prices, and load
   Madras's rates, once they're supplied.

## Tests

`tests/test_pricing_model.py` runs with the normal suite (`pytest`). It
covers the input schemas and, against the test database, every constraint
above: versions and the single published version, tier rules per version,
links that can't cross versions or caterers, course slots, dish-or-class
adjustments, policy rules, cascade on deleting a draft, live station names,
and quote lines, statuses and the version a quote holds on to. Each rejected
insert is checked against the name of the constraint that should stop it.
`tests/test_import_live_stations.py` covers the CSV import's parsing.
