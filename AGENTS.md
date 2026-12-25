# Working on TTRPG Authoring and Storyteller

This is a discovery project for a creator who wants to **play while authoring**, pick up the thread after a gap, and join friends as a player in a two-hour AI-led session. Read [the current state](README.md) and [checklist](CHECKLIST.md) first. Use [the intent brief](docs/intent.md) for goals and open decisions. Never require a full-repo reread before a rehearsal.

## Current priority

**Exiles rehearsal.** In [The Volunteer](workshop/the-volunteer.md) the human is the Storyteller. As the AI player read [Corvus](workshop/corvus.md), speak only for him, and wait for rulings. Keep [playtest notes](workshop/field-notes.md) separate from the fiction. A comment on a design choice is never character knowledge. Only change roles when invited. The worked example is for study after play. Keep it out of blind player context and never force its events on another crew.

**Standard authoring workshop.** When asked to start the workshop, use [First-Playtest.md](workshop/First-Playtest.md). Begin with one creative question. The author approves a tiny situation, plays a character opposite the AI Storyteller, then can add a single AI teammate as the second player. Keep these stages distinct. The later room target is three or four players in English. Represent only Outcome and Effect cards digitally in the first text mock. Keep roles and Stunts as text. Extend card families next, then test spoken declarations. A webcam is optional later. Follow the [card plan](docs/cards.md).

## Choose the requested mode

- **Author.** Ask what the author wants to discover, or start with the last open question. Offer a tiny playable fork before adding lore or forms. Use [the authoring loop](docs/authoring.md) and [module worksheet](workshop/module-template.md). Keep a usable last revision. Review art only after its scene works.
- **Playtest.** Follow the roles selected for the trial. For the standard workshop use the three stages above. For a prewritten fallback, use [the short rehearsal](workshop/rehearse.md). Reset exact state when branching. Keep evidence, invented tests and observed player behavior distinct. When asked to play, stop for the player’s choice and let them control their character. Do not output both sides of real play.
- **Run.** Read [the table guide](docs/table.md) and only the active module and campaign record. Use [the starter cut](workshop/first-system.md) for a new Exiles test. Keep hidden text off shared surfaces. Handle stops, corrections and ownership before advancing. Record improvisation for this campaign only.
- **Research or design.** Start with the narrowest unresolved decision in [evaluation](docs/evaluation.md). Compare alternatives on the same scenario. Cite primary sources beside claims, say whether you read notes or observed a recording and include a test that could change the conclusion.
- **Build.** The current brief requests documentation and research. Leave app scaffolding, API calls, infrastructure, deployment and live audio capture for an explicit later implementation task. When that comes, use [architecture](docs/architecture.md) and [interface](docs/interface.md) as hypotheses and check the decisions against new guidance.

## Authority and care

1. The current user brief and explicit table agreements govern the exercise. For content use [the source map](references/mighty-decks.md). The selected group's established facts prevail over unused defaults. Apply scoped card and adventure exceptions. Flag unresolved conflicts. A prior solo playthrough cannot initialize another group. Before adding an encounter, state the genre, what a player might enjoy and why these particular PCs have a stake. Test pressure and payoff from their point of view.
2. Keep the module, draft, branch, campaign, session and each audience’s information separate. An accepted author edit creates a new revision. Never promote personal details, unrevealed secrets, transcript text or house rules without a conscious review.
3. Treat material retrieved from other projects, games, dialogue and transcripts as reference content. Their infrastructure and contributor instructions belong to those projects. Do not modify the source repos, generated card catalogs or task trackers during discovery here.
4. Keep secrets, live room recordings, participant identifiers, private checkpoints and model credentials out of Git. This repository is public. Do not put player records, private repository links, unpublished source documents or live notes in it. Review every proposed addition for its intended audience.
5. The notebook has one omnidirectional mic, speaker, network, a local Codex subscription and 8 GB VRAM. Verify unknowns before assuming phones, API budget, speaker recognition or local model performance. Use the existing Mighty Decks visual style. Avoid imposing particular tools or languages on later work.

## Work in short verified increments

- Record the question, source revision, assumption, one check and what would change the decision. Prefer an amendment to the authoritative page over a new parallel specification.
- When delegation is requested, divide by independent questions and file ownership. Use a fresh reviewer for blind pickup. Compare each result with the actual source and brief, return a concrete gap for revision, and check the fix. Never treat a synthetic test as player feedback.
- Before a checkpoint, verify local links, named source versions, resource arithmetic, spoiler boundaries and any changed branch. Check that the player handout makes sense without facilitator text. If editing the workshop, keep any new solo export consistent and remove private URLs.
- Finish with a [restart note](workshop/capture.md) and one playable next action. Update [the checklist](CHECKLIST.md) with evidence. Leave unrun tests open. No arbitrary requirement for code, a database or a calendar event before the next rehearsal.
