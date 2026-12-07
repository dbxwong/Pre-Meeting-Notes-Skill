# Pre-Meeting Notes Skill: v1 (draft for review)

A Claude prompt skill that prepares, reviews and sharpens investment attraction pre-meeting notes (PMNs), company engagement briefs, technical meeting preparation, partnership facilitation notes and executive talking points. It covers introductory or follow-up meetings with companies, investors, intermediaries, research institutions and government partners, including deep tech and embodied AI engagements. It supports authorised internal research and portable user-provided/public research modes, and it produces evidence-led, concise, decision-oriented notes with strict confidentiality and audience controls.

## What it adds

- A Planner step that selects the operating mode (internal EDB or portable) and the audience first, because the mode decides what may be searched and the audience decides what may be shown.
- A mandatory confidentiality gate that runs before research, during drafting and before delivery, and overrides completeness, citation and annex requirements. It never reveals co-confidential information, never launders protected facts by anonymising them, and keeps internal assessments separate from speakable talking points.
- A meeting mandate step that classifies the engagement (introductory, follow-up, investment project, technical deep dive, intermediary/investor, partnership facilitation, senior executive, incentive discussion, presentation/delegation) and adapts the approach to the class.
- A research and evidence step that verifies company facts against credible public sources, reconciles discrepancies explicitly, and tracks commercial status precisely, from discussion through repeat contract.
- An engagement strategy step built on BLUF, Minto Pyramid and MECE, working backwards from two to four outcomes to the questions and propositions needed, with a red-team check on the investment logic.
- A PMN template in email-ready Markdown, roughly 1–2 pages for a 30-minute meeting and 2–4 pages plus optional sanitised annexes for complex engagements.
- The same quality gate as the other prompt-library skills: AI-Slop-Mop v6, Veteran test, Heilmeier, and a bounded loop of max 3 iterations with named terminal states.

## Honest limit

The skill is authored from David's own EDB practice, supplied 7 December 2026. It has not yet been trialled on a real meeting, so whether the mandate, strategy and question checks change a real note is still untested. It also has no GitHub repository yet; the destination needs confirming before anything is pushed.

## Files

- `SKILL.md`: the full skill, in the same shape as Strategy-Paper-Reviewer-Skill v2 and Operator's Lens Skill v1, sharing the SWARM.md contract (Planner / Doer / Checker, loop max 3, named terminal states).

## Status

Draft, 7 December 2026, for David's review. Nothing has been pushed to GitHub. Suggested next step: David reviews the draft, then decides whether to trial the skill on a real meeting he is preparing, or push this draft as v1 with the open items stated.
