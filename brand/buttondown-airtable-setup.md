# Buttondown ⇄ Airtable sync setup

One-time setup for Liz. ~30 min. Do this before leaving for CA so Jamie + Courtney can start sending without your involvement.

## Prerequisites

- [ ] Buttondown account for Parents for Missouri Public Schools (sign up at buttondown.com, upgrade to Standard $9/mo to remove "Powered by Buttondown" footer)
- [ ] Zapier account (free tier handles up to 100 tasks/mo — enough for daily sync of new signups; upgrade later if needed)
- [ ] Airtable Personal Access Token for the Parents4MOPS base (Airtable → Account → Developer hub → tokens)

## Zap 1: Airtable → Buttondown (push new subscribers)

**Trigger:** Airtable "New Record" in Contacts table
- Base: `Parents for Missouri Public Schools`
- Table: `Contacts`
- Filter: `wants_amendment5_updates = true` AND `email` is not empty

**Action:** Buttondown "Create or Update Subscriber"
- Email address: `{{email}}`
- Notes: `Source: {{source}}` (so you can see where each sub came from)
- Tags: `parents4mops, from-airtable`
- Send a welcome email: No (we'll send manually for the first batch)

Test with a real contact, confirm they appear in Buttondown.

## Zap 2: Buttondown unsubscribe → Airtable (keep flag in sync)

**Trigger:** Buttondown "New Unsubscribe"

**Action:** Airtable "Update Record"
- Base: same
- Table: Contacts
- Record ID: search by email (`email = {{email}}`)
- Field to update: `wants_amendment5_updates` = `false`

This stops you from re-adding someone every time the first zap runs.

## Initial bulk import (one-time)

After both zaps are set up, you'll want to backfill existing subscribers. From Airtable:

1. Create a view called "Newsletter list" filtered to `wants_amendment5_updates = true`
2. Download as CSV
3. In Buttondown: Settings → Import → CSV upload
4. Tag the import as `initial-import` so you can tell them apart from organic signups

## Hand-off to Jamie + Courtney

Send them the brand kit page (parents4mopublicschools.org/brand/) and add them as Buttondown editors:

1. Buttondown → Settings → Team → Invite
2. Add Jamie's + Courtney's emails as Editor role
3. They can write, schedule, and send. They cannot delete subscribers or change billing.

## What to tell Jamie + Courtney they can/can't touch

| They CAN | They CANNOT |
|---|---|
| Write and send newsletters | Touch Airtable directly |
| Schedule sends | Edit website forms |
| Reply to subscriber emails in Buttondown | Modify worker/backend |
| Tag and segment subscribers in Buttondown | Manage billing |
| Pull engagement reports | Delete the account |

## What you'll want to check before leaving

- Zaps are enabled and have run successfully at least once with a real test contact
- Jamie + Courtney can log into Buttondown and see the editor UI
- The disclaimer text is in Buttondown's footer template (Settings → Subscribing → Footer)
- Custom domain DKIM/SPF set up for deliverability (Settings → Domains → add parents4mopublicschools.org)
