---
name: what-to-write-next
description: Decide which page to write or improve next on a website so Google ranks it and AI assistants cite it, from Word of Agent's measured content plan. Use when the user asks "what should I write next", "what blog post should I write", "which page should I create", "content ideas for my site", "what pages am I missing" or "which page should I improve to rank".
---

# What to write next

Word of Agent's content plan comes from measurements: customer questions no assistant answers with the business,
searches close to page one, and pages that never started to rank.

1. Call `get_content_plan` for the site. Take the first brief that isn't written. A brief with `page` improves that
   page; one without is a new page. A brief with `hold` waits.
2. Before writing, read `get_playbook content`. Check the draft with `check_page_draft` and send it with
   `propose_pages`: the owner approves pages before they go live.

The broad `wordofagent` skill covers everything else.
