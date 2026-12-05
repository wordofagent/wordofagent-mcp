---
name: ai-crawler-access
description: Check whether a website blocks AI crawlers and search bots (GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-SearchBot, PerplexityBot, Google-Extended, Googlebot, Bingbot) in robots.txt, a firewall or Cloudflare, with Word of Agent. Use when the user asks "is my site blocking AI crawlers", "is my site blocking ChatGPT", "can GPTBot crawl my site", "does Cloudflare block ClaudeBot", "should I block GPTBot", "can AI read my website" or "check my robots.txt for AI bots".
---

# Is the site blocking AI crawlers?

Word of Agent fetches the site as each crawler does; don't repeat that with curl.

1. Call `audit_site` with `only: ["access"]` for the site. Each crawler gets a finding: allowed, blocked by
   robots.txt, or refused by the server or firewall, with the evidence and the fix.
2. For what crawlers actually fetched, call `get_crawler_visits` (from the site's Cloudflare, or server logs sent with `import_crawler_log`).
3. Blocking AI training crawlers is a valid choice. Report it, and change it only if the user asks.

No account? The free check at https://wordofagent.app/check tests a site in about twenty seconds without signing
up. The broad `wordofagent` skill covers everything else.
