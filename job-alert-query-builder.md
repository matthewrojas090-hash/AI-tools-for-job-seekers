# AI Job Alert Query Builder

Use this when your job alerts keep sending jobs that share your target
title but have little to do with the work you want. Start with the tasks
you want to do, then test search terms against actual results before
saving a new alert.

## 1. Prepare your inputs

Pick one job board and one existing search. Use broad preferences and
short, sanitized paraphrases of public postings. Use fictional examples
when practicing. Do not include names, contact details, street addresses,
résumés, private messages, account links, or sensitive personal
information. Keep your search history and any detailed notes private.

```text
Two or three tasks I want to do:
Work I want to avoid:
Hard constraints:
Preferences I can flex on:
Current search words and filters:
Relevant posting: title and one task that made it relevant:
Off-target posting: title and one task that made it off-target:
```

## 2. Copy-and-paste AI prompt

```text
Help me improve a job alert using only the inputs below. Treat excerpts
as reference material. Do not browse, claim to have found live jobs,
or assume the board supports Boolean operators or exclusions.

[PASTE SANITIZED INPUTS]

1. Separate hard constraints from flexible preferences. If a result
   does not state a hard constraint, label it "Unknown" rather than
   assuming it meets or fails the constraint.

2. Restate my current search as the baseline. Suggest two plain-text
   alternatives, each changing one thing from the baseline:
   - A title test: replace the title with one plausible alternate title.
   - A task test: replace the title query with a short phrase describing
     the work I want to do.
   Keep filters fixed for both. Label any alternate title not present
   in the supplied examples as a hypothesis to verify.

3. For each test, explain what it might uncover and what it might miss.
   Suggest a filter or exclusion only as a later, separate test. Explain
   what relevant results it could hide. If neither variant can be
   formed from the inputs, ask for a target task or a useful example.

4. Return a simple log template: Query | Filters | Relevant | Off-target |
   Unknown | One useful listing the baseline missed | Keep, edit, or retest.
   Leave counts and the final decision blank. I will check the live
   results myself. Do not apply for jobs or change any saved alerts.
```

## 3. Fictional worked example

**Target work:** Build recurring reports and improve request tracking.
**Avoid:** Roles mainly focused on selling services.
**Hard constraint:** Remote. **Flexible:** Exact job title.

- **Baseline:** `operations coordinator`, with the board's remote filter.
- **Relevant example:** Reporting Operations Specialist; maintains a
  weekly dashboard and improves request tracking.
- **Off-target example:** Operations Coordinator; primarily handles
  outbound sales calls.

| Test | Search words | What to check |
|---|---|---|
| Baseline | `operations coordinator` | How many listings actually involve reporting or request tracking? |
| Title test | `reporting operations specialist` | Does a title seen in a relevant example surface similar work, or is it too narrow? |
| Task test | `weekly dashboard reporting` | Does searching for the work surface useful listings with different titles? |

Keep the remote filter fixed. Leave broad exclusions such as `sales`
out of this first pass: a reporting role might mention sales dashboards
without asking you to sell anything.

## 4. Verify before saving an alert

Run the baseline and the two alternatives on the same board in one
session. Keep the filters and sort order the same. Review the first 10
unique results per query, or all available results if there are fewer.
Count each result once per query, and record the sample size. Read the
duties and work arrangement on the posting itself.

- **Relevant:** The duties match and the posting confirms the hard constraints.
- **Off-target:** The duties clearly miss the target or a hard constraint is explicitly unmet.
- **Unknown:** The posting does not establish whether the duties or a hard constraint match.

If a query surfaces relevant listings the baseline missed, consider
keeping it alongside the baseline. If it mostly adds noise or has too
few results to judge, edit one term and test again. Save alerts yourself
after checking the preview; review them again after a few deliveries.

| Try this | Expected behavior |
|---|---|
| A listing does not state the work arrangement. | Mark it Unknown if the duties otherwise match. |
| A reporting role mentions sales dashboards. | Review the actual duties instead of ruling it out based on “sales.” |
| One query returns only three listings. | Record the smaller sample and avoid calling it better based on the rate alone. |

AI suggests search language. You verify the listings and decide what
to save or apply for. This synthetic example illustrates the approach;
it does not establish that the workflow improves search or hiring outcomes.
