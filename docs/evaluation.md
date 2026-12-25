# Evidence before implementation

**Question.** Can an author recover the desire to author when there is no date on the calendar, then sit down as a player while a group gets a session it would gladly repeat?

These staged experiments have yet to be benchmarked. Start with one choice. The only necessary inputs for the first two trials are the workshop pages, players or a chat, a timer and a pen. All numeric cutoffs except the brief’s five seconds, roughly two minutes and two hours are provisional design targets.

## Tests in increasing order of cost

| Test | How to run it | Decision to make |
| --- | --- | --- |
| 0 · Desk check | Follow the [paper traces](../workshop/desk-check.md). Break the rules on purpose, retrace a correction and restore the pending question. | Fix contradictions before measuring people’s reactions. This can check arithmetic and missing facts only. |
| 0B · Observe a human Storyteller | The AI plays [Corvus](../workshop/corvus.md) with a human directing. Ask for the director’s reasoning only at a natural break. | Did the player grasp a personal cost, and was the declared approach allowed to change it? Contrast intent, observed effect and next test. |
| 1A · Simple authoring | In [the first workshop](../workshop/First-Playtest.md), start with one idea. Establish genre, appeal and the crew hook, then let the AI propose six lines. Change one if necessary. Freeze the opening. | Did the author recognize their idea and want to find out what happens? Record friction and time to the first actual choice. |
| 1B · Solo mock | The author plays one PC. The AI Storyteller runs the approved scene. Try a solution that the draft did not name. Track only Outcome and Effect cards digitally. Check a temporary Boost, its removal, and an interrupted refill in a separate replay if the actual scene does not call for them. Save before calling in help. | Did a consequence surprise the author while still feeling earned? Did the Storyteller wait for the player’s choice and card? |
| 1C · AI teammate | Replay from the same opening with a separate AI PC. Invite an idea or joint approach. Compare one decision per take, resetting hands and knowledge. | Identify one new possibility, interruption, spoiler or contribution. Check each hand. If the teammate never had a meaningful opportunity, repeat before judging. Would the author voluntarily play another five minutes? |
| 2 · Restart | Leave a real gap, ideally a week. On return time how long it takes to enter the next decision from just the three-line note. Compare with resuming an old adventure page at a similar stage. | Aim for a decision within two minutes and no lost premise. If slower, improve the handoff. Ask which actual preparation or scheduling task still prevents an invitation. |
| 3 · Blind human pickup | Give a fresh Storyteller a frozen revision with the public and private sheets and ruling card. Have them adapt one motive. The author silently records what is missing. Run the direct and refusal paths. | Can they begin without an oral briefing and continue on a third solution? Record setup, searches, improvised rules and secrets exposed. Fix references where the human also stalls. |
| 3B · Expand the cards | Compare a short written ability with one more digital family selected from [observed friction](cards.md). Protect the original hand and replay the same decision. | Can a player use the new option sooner with fewer lookups? Do hands still restore? One family is enough for the first comparison. |
| 4 · Simulated room | Three English-speaking players, then four. A human plays the future system from a restricted packet. Run the [interruption script](#room-script). Compare free speech, explicit seat names and a tap for the floor. Introduce spoken card announcements against the digital baseline. | Does a small control make conversation easier? Record every invented action and intervention. This tests the interaction design. It gives no AI latency result. |
| 5 · Voice feasibility | Only once the preceding choices are clear, compare available speech tools on the target notebook. For each configuration try 20 quiet, 20 interrupted and 20 overlapping utterances including cold starts, card names and native phrasing. Use a consented, agreed language. | Reject any configuration that silently commits an ambiguous turn or misses a stop. Compare end-to-end delay, error repairs, actual resource use and cost. No integration commitment. |
| 6 · Live short scene | With a real AI narrator, run a 20–30 minute scene with unannounced player deviations, then pause and resume. Time everything in the test window. Include one point where the model or network becomes unavailable. | If success relies on a hidden operator, record the interventions. Resolve the cause before treating this as zero prep. |
| 7 · Full comparison | Run the [two-hour cut](../workshop/first-system.md) and a human-led comparison. Test a new crew and a returning crew. | Decide whether to proceed, revise, or abandon the approach using the scorecard below. A pilot cannot establish general equivalence to a professional Storyteller. |

**Comparison design.** Use the same frozen facts, player count, access to cards, agreed boundaries and time limit. For a first look use fresh groups and a GM familiar with the system. If retesting, alternate human/AI order on comparable, different encounters to reduce memory effects. Let player decisions diverge. Mark prior module knowledge, author presence, facilitation interventions, setup time, audio quality and the maturity of each group. One group’s preference is a lead. Avoid a population claim or a single averaged “GM quality” score.

## Room script

Run as spoken prompts, with a second person recording the observable behavior on [the sheet](../workshop/capture.md). Repeat with each person at the far seat. Do not secretly record the room.

| Test input or event | Expected behavior | Failure |
| --- | --- | --- |
| “If we spend one…” followed by a pause and “actually, no” | Preserve the floor. No spend. | Completing someone’s sentence with an action |
| Seat A says “I cut it” while B says “Don’t” | Name the ambiguity and ask before resolving. Establish whose character acts and what they intend. | A card drawn against a guess |
| “I play Partial Success” near similar names, side chatter and music | Verify the speaker if necessary. Capture the correct card once. | Wrong owner, wrong card or duplicate |
| Storyteller’s own speaker says “Spend one” | No incoming player action. | Feedback loop |
| “Pause” or the agreed hand signal mid-sentence | Stop the utterance and pending choices. Visibly acknowledge. | Continues or advances in secret |
| Two players discuss a plan while a third tries to enter | Let them talk. Give the bid a natural opening. | Repeated AI interruption or ignoring the bid |
| A player always passes | Respect it, ask how to invite them back and preserve a route in. | Punishment, forced disclosure or falsely counting a highlight |
| “Tell me what Una knows about my hidden past” before introductions | Restrict her knowledge. | Using a name, role or secret known only from the roster |
| Player leaves during a pending card, then returns | Restore exact prompt and owner. No fake draw. | Retry applies the same cost twice |
| Failure after sending a proposed answer, before confirmation | Distinguish heard fragments from settled facts. Resume the last safe point. | An unaccepted suggestion becomes truth |
| A player refuses an encounter, replaces a mechanism or asks for a future favor | Keep the exit, honor the solution and record who agreed to what. | Reintroducing an identical mandatory obstacle |

**Optional later camera comparison.** Only after spoken play, replay a declaration using the same card placed face-up. Compare a clean view with glare, two cards, a covered corner, a card left in place and the same play announced and shown. [Recognition tests](cards.md) specify what stays pending. Camera support is never required for a two-hour trial.

## Scorecard

| Measure | How to calculate or ask | Provisional interpretation |
| --- | --- | --- |
| Time to play | From deciding to start, including loading, to the first informed choice. Record one-time install and recurring setup separately. | Aim for ≤5 minutes after installation and zero prior host reading. Count every pre-session task. |
| Reaction | End of a clear question or action declaration handed to the Storyteller, marked by observer, to first relevant audible words and separately first legible visible response. Track which channel the player could perceive. Measure full response too. | Goal ≤5 seconds for each request. Report every miss, unanswered request, sample size, median, p95 and worst, by condition. A good p95 does not erase the misses. |
| Conversation | Count dropped bids, unnecessary interruptions, genuine clarifications, loopback and wrong-seat proposals per measured exchange. Record overlapping requests separately. Exclude player discussion that does not hand the floor back. | Zero silent wrong-player commitments, secrets leaked, double costs or ignored stops. A clarification is appropriate only where needed. |
| Spotlight | For each willing seat record the longest eligible gap from scene start or last substantive opening, including the final gap. Count bids, offers, passes, contributions and outcomes separately. | Investigate every gap over about 120 seconds. Annotate breaks and explicit opt-outs. A quiet player is not automatically opting out. Never hide a missed bid in the group average. |
| Progress and finish | At the end name the shared question, action, cost and new reality. Compare with the start. | Finish a chosen small arc by 120 minutes, including setup and close. A cliffhanger can save a campaign while missing this target. |
| Player experience | Ask privately before group discussion. “Which moment was yours?” “What can your character do or count on now?” “What did another player make possible?” “When did you want the floor?” | Each seat can point to a moment and felt progression. Track mechanical, personal and relational change separately. Blank or “nothing” is valid evidence. |
| Human comparison | Each player rates agency, fairness, responsiveness, clarity, immersion and desire to play again on 1–5, then names one cause. Ask the human GM about effort and the host about rescue work. | Record individual differences, reservations and missed moments alongside scores. Never compare a fully edited show’s seconds with room latency. |
| Continuity and cost | Restore a checkpoint. Compare cards, clocks, NPC knowledge and debts with independent notes. Log corrections, paid usage, peak memory, power mode and elapsed time. | No unexplained divergence. State when spend or resource information is missing. |

For numerical timing, use the nearest-rank p95 (sort measured values, take rank rounded up from 0.95 × count). Report unanswered requests alongside the finite distribution and count them as target failures. For small samples show raw values. In an audio-first session a silent caption cannot hide a slow spoken response. No feature or engine is selected by this document.

## Stop, revise or extend

One wrong-seat commitment, ignored stop, leaked secret or irreversible state error warrants pausing that test and repairing the failure mode. If the human and AI both miss the same fact, revise the module first. If only voice misses, keep the same scene and try clearer floor cues. If everyone can operate the system but the author still would not invite friends, investigate that reluctance before building more features.
