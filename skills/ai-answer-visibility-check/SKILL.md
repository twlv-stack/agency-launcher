---
name: ai-answer-visibility-check
description: >-
  Use monthly (or on request) to check whether a business is named or cited in
  AI assistant answers (ChatGPT, Gemini, Perplexity, Google AI features,
  Copilot) for its money questions, and what sources those answers lean on.
---
# AI answer visibility check

1. **Questions:** 5-10 real buyer questions per client ("who does <service> near <town>", "best <service> company in <town>", price and how-to questions). Keep the same set month to month; add, don't swap.
2. **Capture:** use the approved capture method (a paid answer-capture API inside the daily cap, or manual runs in logged-out sessions). Record the date, engine, location and full answer. Never from a signed-in client account.
3. **Score** per question and engine: named (yes or no), position in the list, cited URL (theirs or a third party), sentiment. Headline: named in X of Y answers.
4. **Sources:** list the third-party pages the answers cite (directories, review sites, local news, lists). These become the citation gap list for SEO & AEO.
5. **Compare** to last month. One plain owner line: "AI assistants named you in 4 of 20 answers this month, up from 2." Never invent a number; these counts aren't rankings or traffic.
6. Save `clients/<slug>/reports/ai-visibility/<YYYY-MM>.md`. Feed the line to `monthly-client-report`.
Answers change run to run; treat single results as noisy and look at trends.
