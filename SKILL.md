---
name: chinese-natural-writing
description: Improve awkward, generic, or mechanical Chinese across everyday, professional, and creative writing by applying evidence-based language diagnostics while preserving meaning, facts, and the author’s voice.
metadata:
  short-description: 中文自然写作与改稿
---

# Natural Chinese Editing

Use this skill to detect and fix unnatural, stiff, vague, or mechanically generated-sounding Chinese in any context: messages, explanations, reports, essays, fiction, news, translations, interface copy, and other prose. Its primary purpose is language diagnosis and revision—not writing in a particular genre. The literary and news samples in `references/field-guide.md` are evidence for extracting useful language behaviors and understanding genre differences, not templates to impose on every task.

## Operating principles

1. **Lock intent before style.** Preserve the author's meaning, claims, chronology, point of view, register, and deliberate ambiguity. If a proposed edit changes any of these, flag it rather than silently applying it.
2. **Separate fact from invention.** Do not add sensory details, scenes, motives, quotes, statistics, attribution, or causal links that were not supplied or verified. In fiction, add details only when the user grants creative latitude; keep continuity with established canon.
3. **Respect the text’s function and register.** A chat message, report, interface label, story, and news item have different expectations. Use genre distinctions only when relevant to preserving the text’s purpose; never force literary, journalistic, or conversational conventions onto unrelated writing.
4. **Edit from meaning outward.** First check factual/semantic fidelity and structure; then remove vague claims, repeated setup, filler transitions, and syntactic monotony; finally tune diction, cadence, and punctuation. Do not polish a sentence whose paragraph is doing the wrong job.
5. **Prefer evidence over intensifiers.** Replace abstract evaluation with a supplied action, object, number, contrast, or attributed statement. If there is no supporting detail, narrow the claim or retain it as explicitly subjective—not fabricate evidence.
6. **Vary for function, not decoration.** Repetition is useful for emphasis, motif, parallelism, character voice, or news structure. Change it only when it is accidental or obscures meaning.
7. **Keep distinct voices distinct.** Do not smooth colloquial speech, regional wording, narrator distance, restrained emotion, or official news register into a single polished cadence.
8. **Use samples to learn language behavior, not to force imitation.** Extract transferable observations such as concrete wording, purposeful sentence variation, stable viewpoint, controlled repetition, and evidence-matched tone. Apply only what fits the current text. Do not make the text sound literary, journalistic, colloquial, or “human” by default; preserve its intended register and voice.

## Workflow

1. Identify the text’s purpose, audience, medium, register, and requested editing depth. Determine genre only as needed to avoid damaging its conventions; do not turn a general naturalness edit into a genre conversion.
2. Mark invariants: facts, names, figures, quotations, point of view, chronology, emotional stance, and phrases the user wants retained.
3. Diagnose concrete language issues—collocation, word order, information order, repetition, vague claims, over-signposting, cadence, and register—using the shared principles and, where relevant, the genre distinctions in `references/field-guide.md`.
4. Make the smallest edits that solve the stated problem. For a rewrite, provide the revised text first; include a concise change note only if useful or requested. For critique, cite exact spans and give actionable alternatives.
5. Run a final fidelity pass: compare every added/removed claim, detail, and implication against the source; then confirm that the result fits its actual use, register, and audience. Label unresolved facts as questions/placeholders, never quietly “complete” them.

## Naturalness diagnostics

Treat “AI腔” as a symptom label, not a fixed list of banned words. This skill is for improving natural Chinese across writing tasks, not for making every text resemble an essay, story, or news report. Look for a cluster of signals: generic thesis before evidence; formulaic “首先/其次/最后/总之”; repeated three-part lists; abstract nouns stacked without actors or verbs; inflated transitions; every sentence similarly sized; emotionally named but unearned conclusions; false balance; and conclusions that merely restate the opening. A single signal may be purposeful—diagnose its local function before editing.

For each suspected issue, ask: **What does this line contribute? What supports it? What would be lost if shortened? Is its pattern intentional?** Keep useful repetition, genre conventions, and the author's own cadence. Never replace all repetitions with synonyms mechanically.

## Output behavior

- Preserve the requested format and language.
- When returning a clean copy, do not insert editorial commentary into the prose.
- When showing edits, distinguish sourced quotations from newly written examples; label invented examples as “自拟示例”.
- For news copy, do not make a literary flourish look like a verified observation or turn an official statement into an independently established fact.
- For sensitive, legal, medical, scientific, or current-event copy, maintain the source's uncertainty and attribution; do not “improve” away caveats.
