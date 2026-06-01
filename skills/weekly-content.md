---
name: weekly-content
description: Draft a week of content from one source asset
---
Usage: /weekly-content <video | transcript | voice-note path>

1. Pull the key ideas and quotes
2. Write 3 short-form scripts (hook + body, speech only)
3. Write 3 LinkedIn posts in my voice
4. Write 1 newsletter section
5. Suggest 3 thumbnail concepts
6. Write all drafts into the Trello "Ideas" list via MCP

Run on a schedule (cron) to draft your week automatically:
  0 8 * * 1 cd ~/agency && claude -p "/weekly-content ~/inbox/latest.mp4" >> ~/logs/content.log 2>&1
