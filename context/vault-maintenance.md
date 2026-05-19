# Vault Maintenance

Rules for keeping this vault clean and useful. Agents follow these automatically; Erik can reference them if editing files directly.

## File hygiene

- **One concept per file.** If a file grows past ~100 lines, consider splitting.
- **Use wiki-links** (`[[filename]]`) when referencing other vault files.
- **Check before creating.** Before making a new file, verify one doesn't already exist for that topic or client.
- **No orphans.** Every new file should be linked from at least one other file.
- **Date everything.** Daily notes, decisions, and interaction logs include dates.
- **No em-dashes.** Use commas, semicolons, periods, or restructure instead.

## Naming conventions

- **Daily notes:** `daily/YYYY/MM/YYYY-MM-DD.md`
- **Client files:** `clients/account-name.md` or `clients/contact-name.md` (lowercase, hyphens)
- **Decisions:** `intelligence/decisions/YYYY-MM-DD-topic.md`

## Client files

- One file per account or key contact (use judgment; if Erik interacts with one person at a store, that person IS the account)
- Use `clients/_template.md` as the starting point
- Interaction history is append-only (newest at top within the Interactions section)
- Always note the date of each interaction

## CRM queue

- `crm/zoho-update-queue.md` is the staging area
- Entries are marked as synced once Erik confirms they're in Zoho
- Periodically clean out synced entries (weekly or when the file gets long)

## Structural changes

If an agent creates a new folder or significantly reorganizes files, note it in the daily log so Erik knows what changed.
