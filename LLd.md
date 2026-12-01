# Low-Level Design

## 1. Scope

This document describes the current repository's support-information implementation.

## 2. Repository Files

| File | Purpose |
| --- | --- |
| `README.md` | Names the project as Campus Help Desk. |
| `support.md` | Stores the contact route and support availability. |
| `script.js` | Reserved JavaScript entry point; currently empty. |
| `.gitignore` | Excludes `.env` and log files. |

## 3. Support Data Format

`support.md` uses a simple line-based key/value format:

```text
Contact page: /contact
Days: Monday
Opens at: 09:00
```

### Fields

| Field | Value | Meaning |
| --- | --- | --- |
| `Contact page` | `/contact` | Relative route for the campus support contact page. |
| `Days` | `Monday` | Day on which the help desk is open. |
| `Opens at` | `09:00` | Local opening time in 24-hour format. |

## 4. Validation Rules

- `Contact page` must be a relative route beginning with `/`.
- `Days` must be a valid day name or a comma-separated list of day names.
- `Opens at` must use the `HH:MM` 24-hour format.
- The support details should remain human-readable and not include secrets.

## 5. Update Procedure

1. Edit `support.md`.
2. Preserve the existing `Field: value` format.
3. Validate the route and time format.
4. Review the rendered or displayed support information.
5. Commit the change after verifying the result.

## 6. Current Behavior

The repository contains no executable logic. `script.js` does not currently parse or serve `support.md`; it is a placeholder for future application behavior.

## 7. Error and Missing-Data Handling

Until a dynamic reader is implemented, missing or incorrect support fields must be detected through manual review or a future validation script. A future implementation should:

- Return a clear configuration error for malformed fields.
- Use no guessed fallback values.
- Avoid publishing partial availability information when required fields are missing.

