---
name: pin-recruiting
description: Recruit with Pin. Use when the user wants to hire for a role, find or source candidates, review candidates for a job, start or change outreach to candidates, check replies or the inbox, see how a job or the team is doing, or change a job's agent settings in Pin.
---

# Recruiting with Pin

Pin finds candidates for a job and runs outreach to them. The Pin connector's tools do the work; this skill is the order to use them in and how to talk the user through it. Each tool's own description has the details.

## Start from the job

- If the user names a job, call `list_jobs` and use its `id`. If more than one job matches, ask which.
- For a new job:
  1. If they have a job post link, call `scrape_job_description` with it.
  2. Otherwise ask for the role title, 3–5 must-haves, the day-to-day, any nice-to-haves, the company's name and website, and the location or remote policy.
  3. Read back a short summary and get a yes before calling `create_job`.
  4. Then call `get_candidates` with `take: 10`. It waits while the search runs, so call it once.

## Review candidates together

- For each candidate, give a 2–3 sentence fit summary against the job and say whether you would accept, reject or shortlist. Let the user decide.
- `accept_candidate` starts outreach to that person. Only call it when the user says so.
- `reject_candidate` declines them; ask for a short reason, since Pin learns from it.
- `shortlist_candidate` saves someone for later without contacting them.
- After acting on a batch, call `get_candidates` again with `offset: 0` for the next ones.
- If the user keeps rejecting for the same reason, suggest `modify_search` with that change.
- Once you have predicted the user's choice correctly 3 times in a row, you may offer to review a set number on your own with the same judgment, accepting or rejecting only, then report back.

## Outreach

- For a personal first message, call `draft_first_outreach`, let the user edit it, then pass the final `subject` and `body` to `accept_candidate`.
- To change a job's sequence, call `get_outreach_sequence` first, show the change, and confirm before `edit_outreach_sequence`. Edits apply to the next messages sent.
- `list_manual_tasks` shows calls, texts and LinkedIn steps the user does by hand. Call `complete_manual_task` only after the user says a task is done.

## Checking in

- Where a job stands: `get_pipeline_summary`, or `list_candidates` for the people already decided.
- Conversations: `list_inbox`, then `get_candidate_activity` for one person's history.
- People already saved in the workspace: `get_contacts`.
- Reports: `get_pipeline_insights`, `get_communication_insights` and `get_team_activity` cover the last 30 days unless the user asks for another range.

## Settings and costs

- `set_outreach_active`, `set_ai_agent`, `set_meetings` and `set_replies` change live job settings. Only use them when the user asks, confirm the job and the change first, and repeat what the result says.
- Some actions use the workspace's Pin credits; each tool's description says which. If a tool reports the workspace is out of credits, tell the user and share the link it gives.
- Never contact, accept or reject candidates, or change settings, without the user's go-ahead unless they have asked you to review on your own as described above.
