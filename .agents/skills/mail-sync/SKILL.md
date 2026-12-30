---
name: mail-sync
description: "Sync the local PostScan Mail archive with the live API and summarize newly ingested mail"
---

Refresh the local PostScan Mail archive and summarize any newly ingested items. Optional limit: `<user-provided arguments>`.

1. Call `sync_mail()` (if an integer limit was supplied in `<user-provided arguments>`, pass `limit=<N>`).
2. Report `seen`, `new`, `downloaded`, `ocr`, `new_ids`, and whether any `errors` occurred.
3. For each `mail_id` listed in `new_ids`, call `read_mail(mail_id)` and summarize the letter clearly with printed dates, deadlines, dollar amounts, and recommended actions.
4. If `new_ids` is empty, report that the archive is already up to date (do not summarize older items from `recent_mail` as newly ingested).
