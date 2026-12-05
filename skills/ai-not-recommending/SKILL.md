---
name: ai-not-recommending
description: Find out why ChatGPT, Claude, Gemini or other AI assistants don't recommend or mention a website or business, and what to fix first, with Word of Agent. Use when the user asks "why doesn't ChatGPT recommend my site", "why doesn't AI mention my business", "ChatGPT recommends my competitors, not me", "how do I get recommended by ChatGPT", "my business isn't showing up in AI answers" or "is my site visible to AI assistants".
---

# Why AI assistants don't recommend the site

Word of Agent measures this; don't guess or test it by hand.

1. Call `get_waiting` for the site: everything waiting, most costly first, and who does each item.
2. If the site has no audit yet, or the last one is old, call `audit_site`. Then work through the findings from fail
   to info. Each finding has its own diagnose steps, fix and verify command. Open one in full with `get_finding`.
3. Whether assistants name the business, and who they name instead, comes from the AI round:
   `get_first_result`, then `get_playbook ai-round` to run one.

No Word of Agent connection yet? The user signs up at wordofagent.app and connects https://app.wordofagent.app/mcp.
The broad `wordofagent` skill covers everything else.
