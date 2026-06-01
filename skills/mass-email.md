---
name: mass-email
description: Research and personalise a cold email opener for every lead in a CSV
---
Usage: /mass-email <path-to-leads.csv>

CSV columns expected: name, company, role, website, signal.
For each row:
- Read the website / signal for ONE real, specific detail
- Write a 1-line personalised opener referencing it
- Write a tailored value angle for [your offer]
Write results back to new columns: opener, angle.
Voice: follow CLAUDE.md rules. One real detail per lead, never invent specifics.
Output the updated CSV ready for Smartlead.
For 500+ leads, run one sub-agent per 50 rows in parallel using Sonnet.
