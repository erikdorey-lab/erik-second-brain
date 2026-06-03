# Active Tasks

Last updated: 2026-05-28

## How to read this file

Each task has:
- **Context** for why it matters
- **Effort** estimate (S = a session, M = a few days, L = a week+)
- **Blocked by** if it can't start until something else finishes

---

## CRM & Client Management

- [ ] Review and update Zoho contact records as needed (email sync now handles interaction logging automatically) `Effort: low, ongoing`

## AI Sales Analytics Tool (Essex Street Sales Insights)

**Context:** Erik built an AI-powered sales tool: Vercel + Supabase + Claude Sonnet 4.6. Takes distributor Excel data, allows natural language queries about customer buying trends, product sales, etc. Has been shown to leadership. Currently unreliable due to two core issues.

**Core problems identified (2026-05-28):**
1. No product master catalog: the AI doesn't know ESC's SKUs, names, aliases, or weights, so product queries are ambiguous (e.g. "Comté quarter wheel" doesn't resolve to a specific product)
2. No data normalization layer: distributor data comes in with different units (pounds vs. units), different name formats, different structures. No mapping step before data hits the query layer.

**Deadline:** ~2026-06-12 to show leadership meaningful progress.

**Specific failures from 2026-05-23 presentation (diagnostic):**
- Distributor data confusion: records not tagged by source; AI mixes up which accounts belong to which distributor
- Retrieval failure: only surfacing 2 customers from a distributor with many more; likely a retrieval/search architecture issue, not a data volume problem
- Real-time querying unreliable across the board

**Next steps (in priority order):**
- [ ] Fix distributor tagging: add a source/distributor field to all records in Supabase so data can't be confused across distributors `Effort: S-M` `HIGH PRIORITY -- addresses most visible failure`
- [ ] Investigate retrieval issue: why is only a fraction of records surfacing during queries (400+ entries but only 2 customers returned) `Effort: M`
- [ ] Build a product master catalog in Supabase: all SKUs, canonical names, aliases, weight per unit, type `Effort: M` `HIGH PRIORITY -- foundational fix`
- [ ] Add a normalization/mapping layer that maps incoming distributor data to known product records before storage `Effort: M` `Blocked by: product catalog`
- [ ] Tackle PDF-format distributor data (parked until above is solid) `Effort: L`

## Work Projects

- [x] Friday presentation (Supabase tool demo) `Completed: 2026-05-23`
  - Outcome: successfully deployed on Vercel before the presentation. Leadership impressed with architecture and UI.
  - Failures shown live: tool confused data between two distributors (mixed up accounts); only surfaced 2 customers from one distributor despite 400-500 entries in Supabase; real-time querying completely unreliable.
  - Leadership response: appreciated the progress, but tool is not useful yet. Erik committed to showing meaningful progress in ~2 weeks.
  - **Deadline: approximately 2026-06-12 to show leadership meaningful progress.**

## Upcoming Events & Prep

- [ ] **Tuesday 2026-06-02: Willamette Valley showcase lunch.** Meeting with organizer of a fall wine and cheese showcase. Erik has free presence at the event; will lead a cheese tasting and education class in exchange. Goal: confirm logistics, understand audience and event format, align on what Essex Street's presence looks like. `Effort: S (prep) + the meeting itself`
- [ ] **Fancy Food Show, NYC: end of June 2026.** Annual industry show. Need to identify who to meet, set up meetings in advance, and plan what Essex Street wants to accomplish. `Effort: M` `Start prep: now, 2-3 week window`

## Routine & Ongoing

- [ ] Schedule meeting with Mary Martin at Peterson Cheese: goals and priorities for coming quarters `Effort: S, just send the email`
- [ ] Confirm Lindsay's last name at Peterson `Effort: trivial`
- [ ] Confirm Ian's last name at Cowbell `Effort: trivial`
- [ ] Follow-up emails and customer care: backlog of routine emails that have been deferred. Pick 3 and send them. `Effort: S, just start`
- [ ] General account outreach `Effort: ongoing`

## System Setup

- [ ] Complete onboarding: share client portfolio details with the vault through conversation `Effort: S (spread over sessions)`
- [ ] Set up own GitHub repo for vault syncing `Effort: S`

## Completed

*(Completed tasks move here with dates)*
