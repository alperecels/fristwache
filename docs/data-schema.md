# Data schema

There are two kinds of data. Templates ship with the app and describe the rules. Entries are what the user types in, and they live in the browser's localStorage.

Dates are stored as `YYYY-MM-DD` strings, without time or time zone. Dates that can be worked out from a rule are never stored; they are calculated each time the app opens, so a corrected template also fixes old entries.

## Template

| Field | Type | Notes |
|---|---|---|
| `id` | string | Stable, e.g. `aufenthaltstitel`. Never changes once released. |
| `kind` | `expiry`, `recurring` or `contract` | Decides which fields an entry needs. |
| `audience` | `all` or `residence` | `residence` templates can be hidden by people who do not hold a residence permit. |
| `nameKey` | string | Key in the locale files. |
| `rule` | object | Depends on `kind`, see below. |
| `sources` | list of `{ title, url }` | Official pages the rule is based on. |
| `checkedOn` | date | When the sources were last checked. |

Rules by kind:

- `expiry`: no rule. The date comes from the document.
- `recurring`: either `{ everyMonths }` counted from the last time it was done (TÜV / HU), or `{ yearly: "MM-DD", yearOffset }` for a fixed date (Steuererklärung).
- `contract`: `{ noticeMonths }`. The entry holds the start date and minimum term.

## Entry

| Field | Type | Notes |
|---|---|---|
| `id` | string | From `crypto.randomUUID()`. |
| `templateId` | string | |
| `label` | string | Optional, e.g. the provider's name. |
| `date` | date | Meaning depends on kind: expiry date, last time done, or contract start. |
| `minimumTermMonths` | number | Only for `contract`. |
| `dueOverride` | date | Optional. Replaces the calculated date when the rule does not fit. |
| `remindDaysBefore` | number | |
| `archived` | boolean | |
| `createdAt`, `updatedAt` | date | |

## Storage

Everything is kept under one localStorage key, `fristwache`:

    {
      "schemaVersion": 1,
      "settings": { "language": "de", "hideResidence": false },
      "entries": []
    }

The JSON export uses the same format, so an exported file can be imported again. `schemaVersion` goes up whenever the format changes, and the app converts older data on load.
