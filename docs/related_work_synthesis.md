# Related-work synthesis — what 5 recent papers say about our M4b problem

**Date**: 2026-05-13
**Triggered by**: M4b reward symmetry calibration stuck on `frac_reward_zero_std > 0.8`
**Method**: 5 parallel agent reads of the works the user flagged

## Big picture

4 of 5 papers converge on a single diagnosis: **the failure is in batch
organization, not in the reward formula**. With K=4 rollouts of one
`(prompt, kind)` sample, the reward distribution within a group is
near-degenerate, so GRPO advantages collapse to ≈ 0. Iterating on
per-component reward weights (M4a/M4b) cannot fix this.

The 5th paper (Beyond Accuracy) is **eval-side**: it argues NFR/PSR alone
miss "is the image being used at all", complementing rather than
replacing intra-image counterfactuals.

## Papers indexed

| short | arXiv | what it gives us |
|---|---|---|
| **DeFacto** | 2509.20912 | asymmetric penalty `γ_corr > γ_guess` on CF variant (creates variance inside path_cf rollouts) |
| **SCM-GRPO / GCPO** | 2508.05428 | SCM-over-rollouts → coupled multiplicative gate Υᵢ on advantage; also "paired reward" `r_path -= r_orig`, `r_ctrl += r_orig` for asymmetry |
| **CE-PO** | 2509.23095 | architectural pattern: `triplet_id` column → super-group of (3 kinds × K=4) = 12 siblings; r_coh as **new reward channel** with 4 discrete levels (0/1/2/3 correct) |
| **CSR / FRIT** (adjacent) | 2509.01544 / 2509.13334 | KL(π(a\|orig) ‖ π(a\|ctrl_cf)) + hinge(margin − JSD(π(a\|orig), π(a\|path_cf))) as auxiliary loss |
| **Beyond Accuracy / Visual Alignment** | 2603.03437 + MICCAI 2025 (DeCoCT) | input-ablation invariance: VRS / BD / IS metrics; logit-arithmetic `logits(real) − α·logits(blank)` for shortcut detection |

## Five proposals, mapped to our LOCKED constraints

| ID | Proposal | Sources | Targets | LOCKED-OK? |
|---|---|---|---|---|
| **A** | Triplet-grouped super-batch (3 kind × K=4 = 12 sibling) | CE-PO, GCPO, DeFacto | within-group sibling diversity → advantage no longer zero-std | yes (K=4 is per-prompt rollouts, not batch size) |
| **B** | Triplet-joint coherence reward `r_coh` (4 levels, new channel) | CE-PO, DeFacto | binary {0,1} → 4-level distribution, higher entropy | yes (new component, not a reweighting) |
| **C** | Asymmetric `γ_corr:γ_guess = 2:1` on path_cf | DeFacto | variance inside path_cf rollouts | yes (asymmetry inside `r_path`, doesn't move outer weight) |
| **D** | Continuous teacher-forced `p(yes\|·)` reward base | CE-PO | binary reward oscillation under mixed loss | yes (reward shape is free) |
| **E** | Paired reward: `r_path -= r_orig`, `r_ctrl += r_orig` | GCPO | direct break of path/ctrl symmetry | yes (needs `case_id` column → A provides it) |
| **F** | Blank / shuffled image eval (VRS, BD, IS) | Beyond Accuracy | NFR/PSR can't see whether the image is used at all (70% acc + 0.2 PSR ⇒ likely high BD) | yes (eval-only) |

## Sanity check (gates the spend)

Before investing in A/B (which requires a real TRL collator + reward
callable rewrite), run a single zero-cost diagnostic:

> **Random 100 case_ids × K=4 rollouts, measure
> `disagreement(orig vs path_cf)` per case.**

Decision rule:

| outcome | meaning | recommended next action |
|---|---|---|
| **< 10%** | policy can't tell path_cf from orig at all | SFT cold-start is too weak; reward shape can't rescue this. Stop M4b/M4c, fix SFT. |
| **10-30%** | grey zone | run P2 (asymmetric γ) + P3 (continuous base) first; A/B if those don't unstick |
| **> 30%** | reward design problem | A + B is the correct invest; M4b smoke result is irrelevant |

## Recommended phasing

```
M4c (proposed)
├─ Sanity disagreement scan          (1-2 h CPU+GPU, no training)
│
├─ If > 30%  → P0+P1 prototype
│     P0  data collator: triplet_id + super-group (3 × K=4 = 12)   [A]
│     P1  r_coh reward channel: 4 discrete levels                  [B]
│
├─ If 10-30% → cheap reward tweaks first
│     P2  γ_corr:γ_guess = 2:1 inside r_path                       [C]
│     P3  reward base → continuous p(yes|·)                        [D]
│
├─ If < 10%  → STOP, return to SFT
│
M4d (independent eval line, can start any time)
│     P5  Add VRS / BD / IS to eval harness                        [F]
```

## What this means for M4b in flight

- 6 smoke runs of M4b Phase 4 will most likely all fail the gate **for
  the same reason** (zero-std collapse), independent of which reward
  candidate is plugged in. The smokes are still worth running as
  negative-result evidence for the paper, but the **conclusion from
  M4b is now structural, not parametric**.
- M4b Phase 6 (gate + recommendation) becomes:
  *"M4b confirmed reward-formula iteration has hit a ceiling. The
  recommended next step is the M4c architecture upgrade (super-batch +
  triplet-joint reward), gated on the sanity-disagreement diagnostic."*
- M4b Phase 7 (notes, ledger, viewer) absorbs this synthesis.

## References

- DeFacto: https://arxiv.org/abs/2509.20912
- GCPO: https://arxiv.org/abs/2508.05428
- CE-PO: https://arxiv.org/abs/2509.23095
- CSR: https://arxiv.org/abs/2509.01544
- FRIT: https://arxiv.org/abs/2509.13334
- Beyond Accuracy: https://arxiv.org/abs/2603.03437
- DeCoCT (MICCAI 2025): https://papers.miccai.org/miccai-2025/0283-Paper2827.html
- causalrl reference code: https://github.com/XiangqiWang77/causalrl
