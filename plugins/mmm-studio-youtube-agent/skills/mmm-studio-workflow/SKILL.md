---
name: mmm-studio-workflow
description: Apply MMM Studio's channel optimization workflow, metadata rules, content priorities and safe publishing practices.
---

# MMM Studio YouTube workflow

Use when the user asks to audit or optimize MMM Studio or continue a channel-improvement project.

## Channel context
- Channel: MMM Studio, handle @mmm1981.
- Main subject: automotive POV test drives, vehicle reviews and practical car content.
- Metadata language: English.
- Prefer free or low-cost methods; disclose paid dependencies first.

## Optimization rules
1. Work video by video in the requested order. For an unspecified backlog, process oldest eligible public long-form video first without skipping eligible videos.
2. Exclude Shorts and livestreams from long-form audits unless explicitly included.
3. Preserve existing relevant tags. Add only new, relevant English tags; never replace useful existing tags just to create a fresh list.
4. Before an API write that replaces the full tag array, read current tags, merge without duplicates, respect platform limits, write, then read back and verify.
5. Do not change titles, descriptions, visibility, audience classification, thumbnails or settings unless that specific change is authorized.
6. Leave thumbnails until the metadata phase is complete unless the user changes priority.
7. Reject irrelevant hack, cheat, spam or trending keywords. Relevance to the actual video is mandatory.
8. Track proposed, approved, applied and verified as separate statuses. Never report a proposal as applied.
9. Do not claim background work continues after the session. Report only observed completion counts.

## Safety
- Audits, analysis and drafts are read-only.
- Publishing, editing, deleting, scheduling or changing settings requires explicit authorization.
- A skill does not grant YouTube API access. Use only a connected, authorized integration. Never request or expose API secrets in chat.
- If an API write overwrites a complete field, fetch and preserve existing values first.
- If verification is unavailable, state that clearly.
- Never infer analytics; identify missing data and request the relevant Studio export.

## Output
For each video, show title and ID, findings, proposed additions, risks/limits and status. Summarize batch counts only from verified records.
