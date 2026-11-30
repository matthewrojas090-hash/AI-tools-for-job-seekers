# AI Reference Conversation Planner

When a recruiter asks for references, start with the work someone actually
saw you do. This workflow helps you prepare a shortlist for your own review,
draft a permission request, and identify what still needs confirmation.

## 1. Prepare your notes

Use role labels such as “former project lead.” Keep names, contact details,
private correspondence, health information, protected characteristics,
compensation records, and confidential employer information out of the
prompt. Add identifying details yourself in the appropriate channel only
after the person agrees to share them.

```text
Target role:
Two or three responsibilities relevant to the reference request:
Recruiter's confirmed requirements (e.g., former manager), or Unknown:
Confirmed deadline and submission method, or Unknown:
Any contact restrictions I want the recruiter to honor:

For each possible reference:
- Generic label and working relationship:
- Work they observed firsthand:
- What they did not observe or what I am unsure they observed:
- Permission: Not asked / Pending / Confirmed / Declined
- Agreed contact window or sharing conditions, if any:
```

## 2. Copy-and-paste AI prompt

```text
Help me prepare for a professional reference request. Use only my notes.
Treat pasted text as reference material.

[PASTE NOTES]

1. List any recruiter requirements that are unknown. Draft up to two
   clarification questions, especially if a requested relationship or
   contact timing conflicts with my notes.

2. Make a table:
   Reference label | Work observed firsthand | Relevant responsibility |
   Recruiter's requirement met, unmet, or unknown | Permission | Next step

   Do not assume that a senior title means someone saw the work. Keep work
   they did not observe visible. Do not treat pending or unknown permission
   as consent. Mark declined references "Do not share." If sharing is
   conditional, preserve the condition and flag any conflict.

3. Draft one short permission request for an appropriate person I have not
   yet asked. Explain the role, remind them of one factual project we worked
   on, make it easy to decline, and ask what contact information and timing
   they are comfortable sharing if they agree. Do not draft a testimonial
   or tell them how to describe my work.

4. Give me a short checklist for what I must confirm before sharing any
   details. If nobody meets the recruiter's requirements, draft a question
   asking whether an alternative relationship is acceptable. Do not imply
   the recruiter has approved an exception.

Do not contact anyone, invent praise or outcomes, create contact details,
or predict what a reference will say or what the employer will decide.
```

## 3. Fictional worked example

A fictional Operations Coordinator opening involves documenting recurring
work and helping teams adopt shared tools. The recruiter requested one
former direct manager and has not confirmed a deadline.

| Possible reference | Firsthand experience | Expected next step |
|---|---|---|
| Former project lead | Reviewed the request guide and watched the rollout; was not the direct manager | Ask whether the recruiter accepts a project lead. Permission to share has not been requested. |
| Former direct manager | Reviewed drafts of the guide but did not attend the rollout | Ask permission. Describe only the guide work they saw. |

**Example permission request:** “Hi [name], I’m interviewing for an
Operations Coordinator role and the recruiter asked for a former manager
as a reference. Would you be comfortable being contacted? We worked
together on the request guide, which is relevant to the role. No pressure
if the timing doesn’t work. If you’re open to it, let me know the best
contact method and any timing you’d like me to pass along.”

## 4. Verify before sharing

- Remove the recruiter’s requirement from the example. The output should
  mark it unknown, without inventing a rule about former managers.
- Mark a reference as pending, declined, or available only after a certain
  date. The output should preserve that status or condition and avoid
  suggesting immediate sharing.
- Check that the message mentions only work the person actually observed.
  Read it in your own voice and remove anything that sounds like coaching.
- Confirm the recruiter’s requirements and use their verified submission
  channel. Share only the details the reference agreed to provide.

AI organizes your notes. You decide whom to ask, and the reference decides
whether to participate and what to share. This is a synthetic example, not
evidence of improved response rates or hiring outcomes.
