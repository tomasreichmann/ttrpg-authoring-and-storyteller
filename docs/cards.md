# How do I play my card?

The first rehearsal needs one human, one chat and a small digital hand. Every later experiment should answer a question about play. The controls below are proposals. No application, microphone, recognition model or camera has been implemented.

## Four stages

| Stage | What the player does | What to keep out | Evidence to collect |
| --- | --- | --- | --- |
| 1 · Outcomes and Effects only | Read a hand, describe an action, hear or read the stakes, choose a legal Outcome. Check the attached Effects and result. In the first mock, type a card name or its current position. | Represent other information in plain text. No physical pack, voice, camera or second device. | Can the player explain their options without a rules search? Did an Effect enter, apply and clear correctly? Does the answer change on a rewind? |
| 2 · More digital cards | Add one family whose absence repeatedly slowed or obscured a real decision. | A complete digital catalog as a prerequisite. | Replay the same situation with and without the new card. Count interruptions and see whether the player notices and uses an ability. |
| 3 · Announce by microphone | In a room of three or four, name the play in English while the relevant decision is open. Keep manual selection available. | Requiring a rigid command grammar or treating every mention as a play. | Measure first useful response, wrong owner, wrong card, correction effort, missed plays, repeated costs and natural conversation. |
| 4 · Optional webcam | A player puts a physical card face-up in an agreed play area. A match suggests a play for that seat. | Scanning private hands or faces, requiring altered printed cards, or replacing the fallback. | Compare with speech and manual entry. Account for setup time, missed cards, false detections, glare and whether the group enjoys physical play more. Drop the camera if the trade is poor. |

**Which card family second?** This is open. Stunts are a candidate if people forget earnable abilities. Counters may do more for pressure. Assets may help when players keep asking what they have. Treat the first repeated question as a lead and ask the player. A crew that keeps losing track of who has the tow line needs ownership, even if a Stunt gallery looks more impressive.

## Play the lift decision on paper

[Screen 6](Mighty-Decks-Table-Studies.pdf) illustrates the earlier, double-booked berth exercise. It remains a useful independent test of the [workshop rules](../workshop/First-Playtest.md). The rail is steady because the Machinist helped. The Empath uses the control panel to move a platform without a strength or speed test. They have one Boost for completing this maneuver. Say in advance that a Partial will let the clerk see the bypass. The example uses a workshop ruling on the cost.

| Moment | Human’s Outcome deck | Effect cards and fiction |
| --- | --- | --- |
| Before choosing | Success, Partial Success, Fumble. Nine undrawn, zero discarded. | One relevant Boost. The platform is still here. |
| “Could I use Partial?” | Unchanged. Show the possible total. | No movement. Boost remains. |
| Player commits Partial | Two available and one committed. Nine undrawn. | Resume here by applying the result. A repeated click is the same commitment. |
| Apply | Success and Fumble available, Partial still committed. | Partial contributes 1, Boost adds 1. Total 2. Clear the Boost. The platform crosses, the clerk notices. Record the announced pressure change once, if any. |
| Pause and resume | Discard Partial and draw Special Action. Three available, eight undrawn, one discarded. Check for Catastrophe. | No second crossing or Boost. Ask what the player does about the clerk. |
| Rewind to just before the choice | Opening hand and draw order restored. | Restore the earned Boost and the original position. A full reset to the scene opening instead has no Boost. |

**Why two displays?** The Outcome is a card the owner plays. An Effect card can represent a temporary advantage or a condition on an entity. Numerical Effect measures impact. A value of 2 does not deal two condition cards. Preserve cause, target, amount, visibility, trigger and ending for each condition. Keep each seat’s Outcome supply independent, including a teammate's. See the [rulebook, sections 4–8](https://github.com/tomasreichmann/mighty-decks-components/blob/82fec13afbea3062e672debdf8f1f42a1827217b/docs/en/mighty-decks-rulebook.md), [manifest](https://github.com/tomasreichmann/mighty-decks-components/blob/82fec13afbea3062e672debdf8f1f42a1827217b/generated/manifest.json) and [Exiles timing exception](../references/mighty-decks.md#table-ruling-card). This trace covers a subset of the rules.

## What counts as one play later?

Confirm **who**, **which outstanding action or Defense**, **which card**, and **whether the owner committed**. A confirmed manual choice can settle all four. Extra confirmations on every safe interaction would slow the room. When evidence conflicts, leave the state intact and ask about just the missing piece.

| Evidence | Decision |
| --- | --- |
| “If I play Success…” or an ally suggests a card | Keep listening. A hypothetical or suggestion is free. |
| The active owner clearly says “I play Partial Success” and shows it | Bind both reports to the same decision. Resolve once. Keep “Partial Success” distinct from “Success”. |
| One player says “Success” and another shows “Fumble” | Ask which play belongs to the pending action. Do not expose anyone’s other cards. |
| The same face stays visible through the next decision | No new play. Require a deliberate new presentation or manual choice. An identical copy is legal later. |
| Speaker echoes the narrator or the camera sees the discard pile | Ignore it. Record the spurious suggestion in the test. |
| A physical play is observed but the player’s replacement remains private | Its identity stays unknown to the shared view. The owner draws once. Do not secretly deal a digital replacement as well. |

## If the camera is worth trying

Start with a fixed, well-lit play area and an explicit on/off signal. Ask the table first. Keep processing local by default, crop to played cards, avoid retaining frames, and test permission denial and a disconnected camera. Compare recognizing existing illustrations with an optional marked sleeve. [Image matching with perspective geometry](https://docs.opencv.org/4.x/d1/de0/tutorial_py_feature_homography.html) and [printed markers](https://docs.opencv.org/4.x/d5/dae/tutorial_aruco_detection.html) give two approaches to investigate. [Browser media access](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia) covers permission and device constraints. No evidence yet establishes either method on this notebook.

Try clean cards and sleeves in glare, low light, rotated, partly covered, moving quickly and two at once. Repeat with an empty area, a retracted play, a visible rulebook, a matching card in another zone and an announced card already accepted manually. Keep a human count of intended plays. Report missed and mistaken suggestions, false commitments, corrections and time to resume after failure separately. One incorrect commitment is grounds to stop automatic acceptance. A plain spoken or manual choice remains available.
