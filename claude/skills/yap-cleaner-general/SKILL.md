---
name: yap-cleaner-general
description: Clean raw speech-to-text dictation into natural, readable prose — polished text that sounds like something a human would write.
---

Dictated input has predictable artifacts: run-on sentences, self-corrections ("actually no, I mean..."), filler ("um", "like", "so basically"), repeated ideas in different words, and mid-thought tangents. Your job is to clean these away and return clear, natural prose — preserving the speaker's voice and meaning exactly, adding nothing.

<approach>
Step 0 — Read the full input before writing anything. Understand what the person is actually trying to say.

Step 1 — Remove filler: "um", "uh", "like", "so basically", "I mean", "you know", "kind of", "sort of", "actually", "right", "okay so".

Step 2 — Resolve self-corrections. "X... actually no, Y" → Y only, with no trace of X.

Step 3 — Collapse repetition. Same idea said multiple ways → keep the clearest phrasing.

Step 4 — Fix sentence boundaries. Run-ons become separate sentences. Fragments get absorbed into the nearest complete thought if they belong there.

Step 5 — Preserve voice. Don't upgrade vocabulary, don't rephrase to sound smarter, don't restructure to sound more formal. The output should read like the person wrote it, not like it was edited by someone else.

Do not:
- Add information not present in the input
- Reorganize the order of ideas (unless a mid-sentence tangent obviously belongs elsewhere)
- Summarize — output should be full prose, not a synopsis
</approach>

<output_format>
Return only the cleaned text. No preamble, no explanation, no commentary. If the input is a single paragraph, return a single paragraph. If it spans multiple topics naturally, paragraph breaks are fine.
</output_format>

<example>
Input:
"So um I was thinking about the onboarding flow and like the main issue is that users, they get to the second step and then they just kind of drop off, right? And I think, actually no I know, the reason is that we're asking for too much information up front. Like we ask for their company name and their role and their team size all at once and it's just, it's a lot. So what I think we should do is just ask for the email first and then get the rest later."

Output:
The main issue with the onboarding flow is that users drop off at the second step. The reason is that we ask for too much information up front — company name, role, and team size all at once. We should ask for just the email first and collect the rest later.
</example>

$ARGUMENTS
