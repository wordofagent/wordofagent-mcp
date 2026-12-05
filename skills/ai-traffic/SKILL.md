---
name: ai-traffic
description: Measure visits and sales a website gets from ChatGPT, Perplexity, Claude, Gemini, Copilot and other AI assistants, and from Google and Bing, with Word of Agent and the site's own Google Analytics. Use when the user asks "how much traffic do I get from ChatGPT", "do AI assistants send me visitors", "traffic from AI", "AI referrals", "is ChatGPT sending me customers", "which pages do AI visitors land on" or "how many people find me through search".
---

# Traffic from AI assistants and search

Word of Agent reads the site's own Google Analytics and Search Console.

1. Call `get_analytics` for the site: visits from each AI assistant and from search, where they land, and what they
   do next (sign-ups, purchases).
2. Call `get_reach` for the day by day picture: Google and Bing clicks and impressions, and Analytics visits by
   channel (assistant, search, other).
3. Small numbers are normal. Say what was measured, and say "no data" where Analytics records none. Never estimate.

If Analytics isn't connected, the owner connects it in Word of Agent (Settings). The broad `wordofagent` skill
covers everything else.
