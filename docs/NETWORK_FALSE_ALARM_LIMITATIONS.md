# Why normal network activity can trigger warnings

Updated 29 November 2026. Applies to the currently shipped network models in app code 53. This is a documented limitation, not a repaired release. The app remains an experimental warning system and is not validated for dependable everyday intrusion warnings.

## Measured training-data bias

The frozen training cache contains 4,963,458 rows. For the specific pattern of one packet in each direction, zero payload bytes, one SYN, one RST and one ACK flag, the audit found:

| Training label | Matching rows |
|---|---:|
| Benign | 53,750 |
| Port Scan | 221,054 |
| Bot | 2,106 |
| Other attack families | 0 |
| Total | 276,910 |

80.59% of this subgroup is attack-labelled. Under the actual training loss class weights, attack-labelled rows contribute 86.22% of its weighted loss mass. Neither percentage is a probability that a real reset is an attack. All attack-labelled reset rows in this audit come from the Friday corpus. The phone-added training cohort contains zero examples of this exact reset pattern.

There is therefore no simple overall shortage of Benign rows. The problem is limited representative phone-normal coverage around a common failure pattern, together with source/campaign correlations. These measurements support shortcut learning as an explanation; they do not prove every matching connection is misclassified or that all dataset labels are correct.

## Different packet sequences can become identical model inputs

The model sees 32 aggregate flow values and 115 context/protocol values. A diagnostic using the actual extractor constructed two cases with identical endpoints/timing and no preceding history:

| Observed packet sequence | Interpretation |
|---|---|
| Remote SYN (flags 2), then phone RST+ACK (flags 20) | A rejected incoming attempt. |
| Remote SYN+ACK (flags 18), then phone RST (flags 4) | A possible tail of a phone-initiated connection whose initial outgoing SYN was not captured. |

Both produced **exactly the same 147 model inputs**. Aggregate flag counts lose the distinction between these sequences. A larger classifier cannot distinguish identical vectors. Extra representative training can improve the decision boundary, but cannot recover discarded information.

The active [TsanetFlowCollector](../android/core/src/main/kotlin/nids/core/TsanetFeatures.kt) emits endpoint order from the first observed packet. [AlignedTsanetCollector](../android/core/src/main/kotlin/nids/core/AlignedTsanet.kt) uses that collector. First observed sender is not always the original initiator. The separate FlowTracker implementation has additional direction handling; changing that unused path would not repair this one.

This counterexample establishes a contract limitation. It does not prove the original packet sequence behind any particular saved Chrome warning, because the numeric records cannot reconstruct it.

## Warning routing can amplify the problem

The binary gate and diagnosis are separate. A positive gate is retained even when diagnosis favours Benign or cannot establish a family. That policy preserves some attack warnings but also retains false alarms. Llama explains the result; it does not independently verify that an attack occurred.

A model score, a Port Scan/Bot label, or a count of temporary ports is not proof of malicious intent. Host-wide history does not by itself establish a scan by a particular peer. Short reset exchanges may be normal retries, connection cleanup or unsolicited attempts. Normal phone use does not establish that every incoming LAN connection is benign, either. App/service ownership and initiator claims must remain uncertain when the evidence is insufficient.

## What the checks establish

- Offline replay reproduced all 268 saved native binary decisions, with maximum gate-score difference about 9.12e-6. The failure is not simply an inability to execute the model or duplicated notifications.
- The six examined Chrome inputs had no standardized feature exceeding an absolute z-score of five. Gross numeric outliers were not evident for that small cohort; this is not proof that every feature/capture is correct.
- Replacing feature blocks with training means changed scores in sensitivity probes. Those constructed inputs are not real traffic and do not establish a causal attribution for individual warnings.
- Counts above are aggregate training statistics and software checks, not a measured population false-positive rate, attacks-per-day estimate or independent real-world accuracy result.

## Required repair and claim limits

Collect diverse labelled normal retries/resets/reconnects and matched attack controls, with whole-session/device/day holdouts. Unknown-owner background must remain unlabelled rather than being declared safe because no test was scheduled. Audit label provenance and class/source weighting before another refinement.

Handshake/initial-SYN direction, establishment and capture-start ambiguity may need explicit representation. Any such change must be versioned and consistently re-extracted for training and phone inference; revised feature meanings must not be silently fed into the old weights. The overall capture -> binary gate -> diagnosis -> local explanation design can remain.

With the unchanged feature contract, the system cannot guarantee separation of genuinely indistinguishable cases. Do not advertise zero false positives, treat a higher cutoff or application/port whitelist as a demonstrated repair, or equate fewer notifications with improved model accuracy. A candidate needs separate normal-use testing and classwise attack regression checks before deployment.

This documentation update changes no model, threshold, app configuration or alert policy. Raw phone logs, addresses, payloads, private numeric inputs and experimental retraining artifacts are not published.
