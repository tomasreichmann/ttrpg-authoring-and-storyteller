# Notebook feasibility and response budget

Checked against the sources below on 25 December 2026. **No notebook benchmark was run.** The 8 GB figure describes graphics memory only. We do not yet know GPU vendor, OS, drivers, room geometry, microphone processing, network conditions, available voices or accepted operating cost.

## Where the local Codex subscription fits

[App Server](https://developers.openai.com/codex/app-server/) documents an integration surface for streamed agent events, conversations, approvals and authentication. [Authentication](https://developers.openai.com/codex/auth/) distinguishes a ChatGPT sign-in from an API key and discusses programmatic use. [Pricing](https://developers.openai.com/codex/pricing/) distinguishes plan allowances and separate API-key billing.

- **First use.** An author can use their existing interactive environment to draft, compare and rehearse a scene. A future personal, user-operated integration is a candidate to evaluate against the then-current supported authentication, permissions, quotas, serving terms and behavior.
- **Open question.** A local client alone establishes neither offline inference nor a latency guarantee. Do not budget speech APIs, unattended sessions or service to other users as included. No raw sign-in token in the browser or a shared game. No live access to arbitrary agent tools.
- **Decision.** Ask what can leave the room and what a two-hour session may cost before selecting a remote service. Compare per-session usage, interrupted turns, retries, concurrent quotas and any separately billed transcription, speech, model, image or storage calls. With no approved budget, conduct a paper trial and measure locally available capabilities only.

## One microphone is several different problems

| Problem | Evidence and design consequence |
| --- | --- |
| Capture | [MDN microphone access](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia) requires a secure context and permission. Test permission denial, revoked devices and actual input levels. A voice-only start must have a keyboard equivalent. |
| Speaker feedback | [Echo cancellation constraints](https://developer.mozilla.org/en-US/docs/Web/API/MediaTrackConstraints/echoCancellation) describe a requested track behavior. Test the actual speaker, fan noise and reverberation. Try narration with pickup reduced and a physical interrupt, then full interruption. A looped-back line must never count as a player. |
| End of speech | [Voice activity detection](https://developers.openai.com/api/docs/guides/realtime-vad/) describes silence-based and semantic approaches on supported models. Neither answers whether the speaker is talking to the Storyteller. Measure interruptions mid-thought, especially proper names, false starts and English card names in a three- or four-person room. |
| Who spoke | [pyannote.audio](https://github.com/pyannote/pyannote-audio) addresses speaker diarization. Speaker clusters, named identity and authority over a PC are three separate problems. Compare spoken names and seat taps first. Never spend a card on a tentative cluster match. |
| What was said | [whisper.cpp](https://github.com/ggml-org/whisper.cpp) and [faster-whisper](https://github.com/SYSTRAN/faster-whisper) are local candidates. The latter reports 2,926 MB VRAM for an int8 large-v2 GPU benchmark on a particular RTX 3070 Ti using a 13-minute file. That figure describes that benchmark. It cannot predict streaming delay, concurrent model fit or accuracy across the room. |
| Voice delivery | [Browser voices](https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesis/getVoices) and [cancellation](https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesis/cancel) permit a device-specific trial. Confirm language, actual local processing, speech start time and audible stop. [Hosted speech](https://developers.openai.com/api/docs/guides/text-to-speech/) and [realtime conversation](https://developers.openai.com/api/docs/guides/realtime-conversations/) are separate candidates if approved. Tell everyone when speech is synthetic. Always show captions. |
| Model changes | [Speech-to-text documentation](https://developers.openai.com/api/docs/guides/speech-to-text/) separates transcription and speaker labeling and documents model restrictions. Check availability again at the time of a spike. Keep a plain text seat-confirmed path independent of model-specific support. |

## Hypothesis for a 5-second start

From the **end of the human request** to the first relevant output on the agreed channel. For voice, use actual audible output and record captions separately. Use a human observer’s end mark, independent of the recognizer. These allocations still need measurement.

| Serial allowance | Seconds | If it slips |
| --- | ---: | --- |
| Detect floor handoff | 0.6 | Use a seat tap or a clear verbal handoff. Preserve natural pauses. |
| Finalize relevant words and attribution | 0.8 | Clarify genuine ambiguity. Leave side conversation alone. |
| Retrieve active facts and validate the immediate response | 0.3 | Use the scoped local scene card. Avoid searching the whole module each turn. |
| Produce the first safe clause | 1.6 | If the answer is known locally, deliver it. Never fabricate a stall or narrate unconfirmed success. |
| Render caption and begin speech | 0.7 | Present readable text immediately when audio is unavailable. Time both channels. |
| Variability allowance | 1.0 | Record an honest miss when the room has no useful response by five seconds. |
| **Total** | **5.0** | **Measure the complete path. Component percentiles cannot be added to prove a total percentile.** |

**A grounded fallback.** Asked “Can we reach her without suits?”, the local card can answer “The gallery and helm still have air.” Asked about a novel plan without enough evidence, only ask a clarifying question if one is needed. A mere “checking” indicator is a useful status cue and a timing miss. Never mask a slow answer with narration unrelated to the request.

**Resource test.** Begin with one speech recognizer plus existing device speech and preloaded art. Measure cold and warm microphone-to-caption latency, GPU memory high-water mark, CPU and throttling over time. Add a remote narrator only after consent. Try a local narrator separately, then together if memory permits. Reserve headroom for the browser, graphics driver, long context and speaker processing. Keep art generation, module revision, summary review and expensive analysis off the response path.

**Consent trial.** Before listening, show input device, what is sent, who processes it, what is kept and how to stop. Offer a no-audio path. For a test with no retention, use human event marks, aggregate delays and redacted state changes. A local speaker cannot make private narration confidential. Provider retention requires separate verification.
