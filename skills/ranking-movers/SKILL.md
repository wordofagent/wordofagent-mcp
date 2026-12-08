---
name: ranking-movers
description: See which Google searches and pages gained or lost clicks and positions between two periods, and whether a Google update hit the site, with Word of Agent and the site's own Search Console. Use when the user asks "what moved in my rankings", "why did my traffic drop", "did the Google update hit me", "which keywords did I lose", "which pages lost clicks", "what are my biggest ranking losers" or "compare my Google traffic to last month".
---

# What moved in Google

Word of Agent reads the site's own Search Console.

1. Call `get_search_queries` for the site. `movers` compares the last 28 days with the 28 before:
   - winners and losers, losers ordered by clicks lost;
   - new searches and lost ones.
2. For one page or search over time, call `get_search_trend` with its key (dim page or query).
3. A drop across most searches in the same week points to a Google update or a site-wide problem. A drop on a few
   pages points to those pages.

If it says Search Console isn't connected, the owner connects it in Word of Agent (Settings), or exports the
Performance report with Compare on and you send the zip with `import_search_export`. The broad `wordofagent` skill covers everything else.
