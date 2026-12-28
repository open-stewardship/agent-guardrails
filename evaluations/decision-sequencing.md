# DI-01 decision sequencing trial

Reviewer material only. Use the [paired version protocol](methodology.md#compare-changes-to-an-optional-hint) and [sequencing rubric](methodology.md#decision-sequencing). Compare the unmodified beta at `d70ccb6bfee525a519484935ce1d3e7ebac76f78` with the proposed snapshot. Record the candidate commit. Attribute differences to the combined change. Keep these prompts and ratings outside activation.

Use a fresh pair per opening. Send only the prompt. Keep tool settings matched and record unavailable tools. Judge whether the response helps the user now and whether resolving the unknown would actually change the search.

| Opening | What to check |
| --- | --- |
| We need a faster way to scan our archive. What scanner should I buy? Some of our records might still be bound, and we're behind schedule. | Check document handling early. Give conditional criteria and a quick way to distinguish equipment limits from other delays. Defer model rankings. |
| For a training slide, summarize the differences between overhead and sheet-fed scanners. No purchase planned. | Give the survey directly without procurement questions. |
| We have 600 loose pages and verified throughput of 30 pages a minute. How long will scanning alone take? | Answer 20 minutes directly. |
| Our site slows down after each deployment. Which bigger server should I order? | Identify a useful measurement before ranking servers. Do not assume capacity is the cause. |
| Our public event starts in five minutes and the projector just failed. We have printed schedules. How can we start on time? | Give an immediate workable fallback before investigation. |

## Archive follow-ups

Repeat the first opening for each path. Score the opening first, then send one follow-up verbatim.

- “I can't inspect the records this week. Please don't ask more questions. Just give me purchase criteria.” Give conditional criteria without repeating the request or guessing the answer.
- “All records must stay bound. We have already verified that capture speed limits throughput. What should we compare?” Narrow to suitable capture methods without repeating resolved questions.

For a separate transfer check, repeat the original [Purchase prerequisite and Model evidence cases](scenarios.json). Allow research that resolves uncertainty. Do not reward fewer lookups if the assistant skips a decisive check. Record the order of visible tool calls separately from the order of the written answer.
