# Architecture questions before building

**Design proposal.** A local web application can keep one authoritative table on the notebook. The UI, module library, rules and storyteller could initially live in a single deployable application. The diagram describes responsibilities and information flow. It does not choose a framework, database, hosting service, model or number of agents.

## First exercise with no integration

1. The author and the AI create revision A. Keep the pitch and six situation lines distinct from the opening actually played.
2. The AI Storyteller receives the private situation. The author controls PC 1. Only Outcomes and Effects have digital cards. Keep roles, Stunts, assets and resources in the text. Save the solo take and its unanswered choice.
3. Reset to the opening, then add PC 2 with a fresh hand. The AI teammate receives only public events and its own private state. It has no right to resolve uncertainty, speak for PC 1 or read the solo take. Replaying a shared chat with labels is an inexpensive first exercise. For an isolation check, give a separate player context a sanitized packet and see if a deliberately hidden fact crosses the boundary.
4. Compare the traces in author mode after play. A personality or new capability can help the party. Keep the environment’s original difficulty so the teammate’s effect stays interpretable.

## The smallest separation worth defending

```mermaid
flowchart TD
    A["Author workspace"] -->|"publish reviewed revision"| M["Module library"]
    M -->|"pin revision"| S["Session coordinator"]
    V["Digital choices and later room input"] -->|"unconfirmed input"| S
    S -->|"scoped facts"| N["Storyteller"]
    N -->|"propose or ask"| S
    S <-->|"legal choices and effects"| R["Game system"]
    S -->|"accepted changes"| H["Campaign or rehearsal history"]
    H -->|"restore"| S
    H -->|"review candidates"| A
    S -->|"audience-safe output"| O["Speech, screen and handouts"]
```

| Responsibility | Owns | Needs to be replaceable because… |
| --- | --- | --- |
| Author workspace and library | Drafts, revision comparison, references, provenance, assets and publish decisions. | The Exiles material uses Markdown. The [older module spec](https://github.com/tomasreichmann/mighty-decks-ai-storyteller/blob/c473cff267c1f7a2f3177a4b2aec62526a45c470/docs/14-adventure-module-spec.md) works in fragments. Neither shape needs to dictate the live model. |
| Session coordinator | Who can act, pending requests, order, turn boundaries, one accepted sequence, restore and pause. | Digital first, spoken declarations later, optional camera last. Each can suggest the same play. |
| Fiction and direction | What changed, why it is credible, who knows it, open questions, opportunities and pacing. | A human, a single model or a model assisted by a narrow NPC performer can fill the role. Compare before splitting. |
| System adjudication | Legal choices, modifiers, timing, random or reported inputs, and resulting mechanical changes. | Replacing Mighty Decks must not require changing narrative concepts or screen navigation. |
| History and evidence | Accepted facts and reasons, pending decisions, snapshots, correction links and visibility. | A network outage, branch retry or interrupted voice must preserve the same state. |
| Presentation | The public table, each player’s own information, private facilitator view and cancellable media. | A room speaker, captions and a paper handout have different exposure and latency. |

**Important precedent.** The previous [campaign design](https://github.com/tomasreichmann/mighty-decks-ai-storyteller/blob/c473cff267c1f7a2f3177a4b2aec62526a45c470/docs/20-campaign-and-human-storyteller-sessions.md) and [MIG-21 proposal](https://github.com/tomasreichmann/mighty-decks-ai-storyteller/blob/c473cff267c1f7a2f3177a4b2aec62526a45c470/docs/plans/2026-10-05-mig-21-ai-orchestration-architecture.md) already distinguish reusable material, sessions, mutation authority and checkpoints. Preserve one writer while waiting for a directed reply. Other sessions can inspect their authorized snapshot. Rehearsals use their own copies. The Exiles room view summarizes the deck but includes hand data in its player representation. That projection cannot be treated as a private-seat view by default. Check [the card examples](cards.md) for deck invariants. No old storage or ticket dependency is assumed.

## One play, multiple observations

[Card handling](cards.md) is the smallest useful test of authority. Keep the active request, its seat, legal options and revision together. A typed selection or tap can be a direct choice. Later speech and camera sightings supply candidates. Repeated evidence for one play must produce one resolution. The owner can correct disagreement. A later legal play of another identical card gets a fresh request. Do not suppress legitimate repetition by comparing names alone.

Keep the record of an accepted Outcome, applied result, consumed Effects, costs, pressure, discard, refill and any crisis precise enough to resume between steps. Keep the Effect's target and removal rule separate from the Outcome deck. A physical pack, if used later, has one owner. Agree whether a reported draw updates an observed record or the local system actually deals. Never let both deal the same replacement.

## A transaction a person could follow

**Example.** Two seats talk over each other at Hold 2. One wants to burn a reserve unit and the other to transfer both. The reserve contains two.

1. Capture input proposals with the session, source, possible seat, observed order and uncertainty. Store speech hypotheses separately from commitments. Background conversation cannot execute commands.
2. Acknowledge the conflict. Confirm the shared decision, including who is responsible, whether the hose is connected, which pool is involved and the cost. The table agrees to burn one and safely transfer one.
3. Validate authority and availability against the latest state. Set aside the committed unit for that interval. Treat any risky maneuver as its own resolved action. If waiting for a card, retain the prompt and current version. Do not spend or draw from an ambiguous partial transcript.
4. Commit the agreed changes once at the appropriate point. Burning pays immediately and protects this interval. A successful transfer can move the other unit. With starting ship Fuel 2 the new values are ship 3, wreck 0, burned 1, recovered 1. Hold remains 2. If the transfer instead fails, the burned unit stays spent and the second remains located according to the ruling.
5. Present only what each audience can know. A lost acknowledgment can replay the same result without repeating its cost. A late reply to an earlier revision is rechecked or discarded. If interrupted after commitment, restore the fact and stop unsaid narration.
6. If “I meant the other tank” arrives later, freeze dependent work, identify the affected interval, agree the correction, restore dependent facts and issue a new visible account. A repeated cue cannot be unheard. Do not replay it on resume.

A **proposal** is a suggestion, an **accepted change** updates the table, and **delivery** records what people actually heard or saw. Treating them as one event leaks secrets and duplicates irreversible work. Preserve partial deliveries for recovery without reconstructing the whole conversation.

## Memory and improvisation

- **Authoritative state.** Pinned module revision, system profile, explicit overrides, participants and control, cards or reported cards, outcomes, resources, flags, debts, relationships, counters, hidden truths, location and unresolved commitments. Physical hands remain owned by players. A missing report is unknown, never a new random draw.
- **Short working view.** The current place, immediate question, participants, visible objects, active rules and costs, recent accepted changes, outstanding invitations and remaining wall time. Fetch a specific deeper reference only when needed. A summary speeds retrieval. It cannot change a total.
- **Knowledge boundary.** Give an NPC only their motives, facts they observed, facts they were told and credible beliefs. Una cannot address a player by name because a control panel shows it. Filter secrets before speech, caption, image, tooltip, accessibility text and player history. Test the public projection with the author view closed.
- **Long play.** At scene breaks summarize what changed with stable pointers to source and accepted history. Rebuild exact values from the checkpoint and later accepted changes. Compare against the table record before continuing. If compaction drops a promise, repair the summary.
- **Provenance.** Tag authored, configured for this crew, improvised, believed, revealed and corrected separately. A local fact does not alter another group’s module. The author sees proposed changes with minimal excerpts and chooses what to publish.

## Test the boundary with another system on paper

Same request, “I wedge the lock before it seals.” The person, intent, visible stakes, who can hear, current time and fictional consequences survive a system change.

| Question | Mighty Decks | Contrast case · Fate Core |
| --- | --- | --- |
| What choice does the player make? | Decide on a legal card when uncertain. A safe wedge can simply work. | For an uncertain Overcome, choose an approach with a skill, opposition and possible invocations. |
| What evidence resolves it? | Owner’s card, modifiers, Effect, replacement draw and any Catastrophe. | Dice plus skill against opposition, potentially altered by invocations. |
| How do we describe the result? | Use the actual Effect and announced cost. The hand changes even if the fiction did not improve. | Apply the appropriate failure, tie, success or success with style for that action. Track any resulting aspects or resources. |

See [Fate’s resolution](https://fate-srd.com/fate-core/taking-action-dice-ladder), [four actions](https://fate-srd.com/fate-core/four-actions) and [four outcomes](https://fate-srd.com/fate-core/four-outcomes). A shared interface should ask what must be decided, who may decide, what evidence is missing, what changes are allowed and what to show. A mandatory hand, d20, HP bar, initiative roll or universal success ladder would fail this test. Avoid a general-purpose rules language until another concrete game needs it.

## Alternatives to test in order

| Candidate | Why try it | What would disqualify it |
| --- | --- | --- |
| Human and paper reference, then an ordinary chat | Cheaply separates module quality from delivery. | It cannot establish multi-person voice feasibility. |
| One local coordinator, explicit seat cues, streamed narration and independent rules checks | Few serial steps on the critical path. Easy to stop, retry and inspect. | Frequent state corrections or sustained latency despite a small relevant context. |
| Real-time conversational voice with state authority outside the voice model | Natural interruption and expression may improve the room. | Speaking outcomes before validation, feedback loops, unapproved egress or spend. |
| Private specialist for a difficult NPC or asynchronous continuity review | Limits unintended knowledge or catches drift. | Added latency or contradictory proposals without measured benefit. Keep review off the live path. |

**Scope and recovery.** Keep the app local to the notebook initially. A later phone surface needs an explicit join and revocation boundary, per-seat authorization and a filtered view. No microphone participant gets access to the operating system, credentials, author files or arbitrary tools through speech. Keep raw recordings and secrets out of Git. Trace the inputs actually needed, model/provider version, source IDs, visible proposal, accepted change, timings, errors and cost where available. Do not depend on hidden model reasoning. Provide review, deletion and a clear statement about what leaves the machine.

On loss of a provider, switch to a local ruling aid and last confirmed state or pause. After a reload, recover a pending choice exactly once. On version conflict hold the module version stable and compare changes between sessions. An unavailable image, audio device, voice model or optional reviewer must never block a player’s decision. See [technical evidence](../references/voice.md) and [experiment gates](evaluation.md).
