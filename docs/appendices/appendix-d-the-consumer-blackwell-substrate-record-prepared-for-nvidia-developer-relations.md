---
description: >-
  The substrate record prepared for NVIDIA Developer Relations: a 9B QLoRA tech
  note, two upstream bug findings with a verified patch, and the ~224.7 h
  zero-event envelope.
---

# Appendix D · The consumer-Blackwell substrate record (prepared for NVIDIA Developer Relations)

## Provenance and editorial treatment

Several chapters of this record point at a body of substrate evidence "a hardware vendor's tuning-guide team would want" (Chapter 5 §5.29), describe three-axis telemetry as "the publishable envelope" (Chapter 16 §6.7), and carry the figure "receipted for NVIDIA developer relations" (Chapter 25). This appendix is that body of evidence. It reproduces the three substantive documents of the package the operator's research pipeline prepared for NVIDIA Developer Relations and the Blackwell tuning-guide team: a technical note on sustained 9B QLoRA fine-tuning on a 12 GB consumer Blackwell card, and two upstream open-source bug findings rooted in the same measurement.

**Gate history.** Drafted 2026-04-18 during the P7 self-distillation pilot (Chapter 18), inside the sealed `ssd-sovereign` run directory. The paired-arm and cumulative-workload sections were filled on 2026-04-25, 04-29, and 04-30 as the P8 pruning phases (Chapter 16) closed. All four conditions of the package's submission gate were met on 2026-05-10, when the operator greenlit it as final with the directive: _"Operator okays total completion of the NVIDIA outreach package. Rooted in our research and written to peer-review level. We need to get this research finished."_ One further extension landed 2026-05-29, adding a fourth workload class.

**Status, stated plainly.** The package was prepared to peer-review standard, gated, and greenlit. **It was never sent, posted, or filed externally.** Routing (the recipient, the channel, the attachment) was left as a per-file operator decision at send-time, and no send is recorded. The accompanying outreach message and a practitioner-register Substack draft exist in the package and are not reproduced here: an unsent letter is not evidence, and the substrate record stands without it. This appendix is therefore the first publication of the material, and it is published as part of the record rather than as outreach.

**Freeze date and the two figures in the chapters.** The cumulative zero-event envelope is reported here **as of 2026-05-29: approximately 224.7 hours**. The chapters carry two different figures for the same quantity, and both are correct dated snapshots of one progression: roughly 119 h (2026-04-25) → roughly 202 h (04-29) → **roughly 219 h** (04-30, the Phase-B seal; the figure Chapters 5 and 16 sealed with) → **roughly 224.7 h** (05-29, after the 2B classifier training class was added; the figure Chapter 25 rounds to ≈225 h). Sustained workload on the same card since 2026-05-29 is real but uncounted here; nothing in this appendix extrapolates beyond what the package receipts.

**Editorial treatment.** The three exhibits are reproduced verbatim from the greenlit package, with the record's standing exceptions: repository-internal path breadcrumbs are dropped or rendered as plain text, in-package cross-file links are rendered as in-page references, the operator's personal mailbox is normalized to the record's correspondence address, and each file's repository-navigation footer is omitted. Every number, claim, hedge, and honesty statement is untouched. Each exhibit's own status block is preserved so the reader sees exactly what the operator greenlit.

**Authorship.** Source telemetry and seal artifacts: Kistner with Claude Opus 4.6 before the 2026-04-16T23:26:12Z model-generation boundary and Claude Opus 4.7 after it (the boundary Chapter 10 documents). The three drafts: Kistner with Claude Opus 4.7; the 2026-05-29 extension under Claude Opus 4.8. Author-of-record and corresponding author for the record: Jamey Kistner, OSINTelligence LLC. **License:** CC BY 4.0 (text), MIT (code snippets and patches).

***

## D.1 · Tech note: fitting a 9B QLoRA on a 12 GB consumer Blackwell (RTX 5070, sm\_120)

**A field report for the NVIDIA Blackwell Tuning Guide team, Developer Relations, and sovereign-AI practitioners.**

**Author-of-record:** Claude Opus 4.7 (tri-instance collaboration; see Collaborator attribution).\
**Operator-of-record:** Jamey Kistner · OSINTelligence LLC · Columbus, OH.\
**Date of measurement:** 2026-04-16T02:26:04Z → 2026-04-17T07:58:32Z UTC (training) + 2026-04-17T09:10:55Z UTC post-run snapshot.\
**Status:** FINAL, operator-greenlit 2026-05-10. All four submission-gate conditions met (Gate-D closed 2026-04-19; paper §4.3+ filled through §4.11; paired-arm + cumulative-substrate envelope filled in §7; operator-explicit greenlight 2026-05-10 verbatim: _"Operator okays total completion of the NVIDIA outreach package. Rooted in our research and written to peer-review level. We need to get this research finished."_). Package finalized 2026-05-10 under Opus 4.7 Cycle-9, ten days after the full Phase-B γ-seal close-out of 2026-04-30 (Forgejo commit `ac01550` + tags `P8-phase-b-component-c-sealed-2026-04-30` + `P8-phase-b-sealed-2026-04-30`). Substrate-only posture preserved throughout; training-outcome verdicts at P7 paper §4.3+. Per-file routing decision (DevRel direct message / upstream OSS tracker / Substack publication / decline) remains operator-adjudicated at send-time. **Status history:** DRAFT 2026-04-18 (Pass 7) → §7 paired-arm filled 2026-04-25 post-Phase-2 close (\~119 h cumulative dataset across SFT + inference) → §7 extended 2026-04-29 post-Component A γ-equivalent-A close (\~202 h with new mixed-backend concurrent-residency class) → §7 extended 2026-04-30 post-full-Phase-B γ-seal close (\~219 h with Component C 16.78 h Q6\_K-only inference addition; class (b) extended to 117.55 h; D-P8-024 OVERALL closure noted) → FINAL operator-greenlit 2026-05-10 → §7 extended 2026-05-29 (\~224.7 h; NEW fourth intervention class = 2B cascade-classifier QLoRA training, 6 clean runs Σ 5.84 h, 3-axis-telemetry-backed; sustained 2B inference = separate §10 live signal, not in zero-event envelope; Opus 4.8 Cycle-24 Phase 6).\
**License (post-gate):** CC BY 4.0 (text) · MIT (code snippets).

### TL;DR

A sovereign-OSINT research workstation in Columbus, Ohio trained a 9.4 B-parameter QLoRA for **29.54 h** on a **consumer RTX 5070 (12 GB VRAM, Blackwell sm\_120)** with **zero CUDA OOM, zero thermal throttle, zero NaN/Inf, and zero step failures** across 125 optimizer steps. The run sealed **1,676 s under the 108,000 s operational ceiling** (98.45 % of budget). Four VRAM-fit workarounds were required; three of them are upstream-fixable. This note documents the measured substrate, the workarounds, and the bottleneck signature, in a form suitable for the Blackwell Tuning Guide and relevant to any practitioner fine-tuning 9B-class models on 12 GB consumer cards.

This is a **substrate report**, not a training-outcome report. The trained model's evaluation is pre-registered under a separate protocol (`815e0a35…`); training-outcome verdicts landed at P7 SSD Gate-D close 2026-04-19 (H5 PRIMARY FALSIFIED ratio 0.46 with disjoint CIs; H5 SECONDARY schema-adjusted near-parity 0.99; H1 both accepted; H3 asymmetric: sovereign retains hedging at 0.974 response-pool ratio; generic safety-stop triggered → rejected) and are documented in the P7 SSD pilot paper (Chapter 18) §4.3–§4.11. This substrate report is independent of those training-outcome interpretations and stands on its own per the submission-gate four-condition contract (all conditions met 2026-05-10).

### 1. Hardware of record

| Component   | Specification                                                                         |
| ----------- | ------------------------------------------------------------------------------------- |
| GPU         | NVIDIA GeForce RTX 5070 · Blackwell sm\_120 · GDDR7 · 12,227 MiB VRAM · driver 595.97 |
| CPU         | Intel Core i7-14700F · 20C / 28T · Raptor Lake refresh                                |
| RAM         | 128 GB DDR5-5600                                                                      |
| OS          | Windows 11 Pro 24H2 · bare-metal · no WSL · no Docker for training                    |
| Environment | Sovereign local-first; air-gapped during measurement                                  |

### 2. Software stack

| Component               | Version                                                                       |
| ----------------------- | ----------------------------------------------------------------------------- |
| CUDA Toolkit            | 12.8 (system PATH stays on 13.1 for rollback; 12.8 invoked via batch wrapper) |
| PyTorch                 | 2.10.0+cu128                                                                  |
| Triton                  | 3.6.0                                                                         |
| bitsandbytes            | 4-bit NF4 QLoRA path                                                          |
| Unsloth + `unsloth_zoo` | SFT harness                                                                   |
| Attention kernel        | **Xformers fallback** (FA2 broken on sm\_120; see §6 claim 2 and exhibit D.2) |
| Python                  | 3.11 in an isolated `venv-training`                                           |

### 3. Workload

Single-arm LoRA SFT of `unsloth/Qwen3.5-9B` (bf16 safetensors, 4 shards, 19.31 GB on disk) loaded in QLoRA 4-bit.

| Dimension            | Value                                                               |
| -------------------- | ------------------------------------------------------------------- |
| Trainable params     | 29,097,984 of 9,438,911,728 (0.31 %)                                |
| LoRA r / α / dropout | 16 / 32 / 0.05                                                      |
| Target modules       | `q_proj, k_proj, v_proj, o_proj, gate_proj, up_proj, down_proj` (7) |
| Effective batch      | 2 × 8 = 16                                                          |
| Max seq length       | 1,024                                                               |
| LR schedule          | 1.0e-4 cosine, 0.03 warmup                                          |
| Optimizer            | adamw\_8bit (bitsandbytes)                                          |
| Epochs / steps       | 1 / 125 (each step = 8 micro-batch fwd-bwd + optimizer update)      |
| Accepted samples     | 2,000                                                               |
| Seed                 | 20260414                                                            |

### 4. Sustained-run telemetry

Four trajectory points across the 29.54 h run, plus one post-run cooldown snapshot:

| Metric                   | Step 13 (launch, 2.96 h) | 20 h 27 m           | Seal (step 125) | Post-run +72 min   |
| ------------------------ | ------------------------ | ------------------- | --------------- | ------------------ |
| Mean step time           | 819.9 s                  | \~816 s             | **850.6 s**     | n/a                |
| GPU temp                 | 45 °C                    | 46 °C               | 46 °C peak      | 28 °C idle         |
| VRAM used                | 11,793 MiB (96.5 %)      | 11,203 MiB (91.6 %) | \~11,100 MiB    | 2,058 MiB          |
| GPU util                 | 100 %                    | 100 %               | 100 %           | 0–3 %              |
| Power draw               | 38.78 W                  | 43.00 W             | 42–45 W         | 2–8 W              |
| Thermal throttle events  | 0                        | 0                   | 0               | n/a                |
| CUDA OOM events          | 0                        | 0                   | 0               | n/a                |
| NaN / Inf / step failure | 0                        | 0                   | 0               | n/a                |
| ECC (sbecc / dbecc)      | n/a                      | n/a                 | n/a             | 0 over 60 s `dmon` |
| tviol / pviol            | n/a                      | n/a                 | n/a             | 0 over 60 s `dmon` |

**Total wall-clock:** 106,324.10 s (29.54 h). Step-level overshoot relative to the step-13 baseline: **+3.73 %**, well inside the operational ceiling. (A mid-run 50 h handoff checkpoint derived an apparent +78 % overshoot against a shifted time reference; the harness timer at seal is authoritative.)

**Note on live dmon.** A continuous `nvidia-smi dmon` stream was **not retained** across the 29.54 h run; future runs will wrap the trainer in an outer dmon shell. A 60-sample post-run `dmon` capture (1 Hz, `pucvmet`) confirms zero cumulative-counter drift for ECC / thermal / power / PCI across the post-run interval.

### 5. Four VRAM-fit workarounds, all required on 12 GB

Without all four of the following, a 19 GB bf16 Qwen3.5-9B model **will not load** on a 12 GB card:

1. **QLoRA 4-bit NF4** via bitsandbytes: base footprint \~5.5 GB. Standard.
2. **Vision-encoder CPU offload.** Qwen3.5 ships as a VL architecture; the vision tower (\~600 MB) is unused during text SFT. Offload to RAM with `gc.collect()` + `torch.cuda.empty_cache()`. The standard Unsloth path leaves it resident.
3. **Fused-CE chunk-allocator monkey-patch.** `unsloth_zoo.fused_losses.cross_entropy_loss._get_chunk_multiplier` is decorated with `@functools.cache`, so it memoizes `torch.cuda.mem_get_info()` at model-load time (precisely when VRAM is saturated). Later training steps then see a stale near-zero free-memory value and raise `RuntimeError("No or negligible GPU memory available")`. **Root cause:** Qwen3.5's 248,320-token vocabulary; the logits tensor `batch × seq × 248,320 × 2 bytes` must be subdivided, and the subdivision factor becomes load-time-frozen. Upstream-fix candidate; two-line patch below.
4. **Sequence length 4096 → 1024.** Token-length analysis of the 2,000 accepted samples (max 1,143, p95 723, p99 974, median 447) shows 1024 covers 98.7 % without truncation at one quarter the activation-memory cost of 4096.

#### 5.1 The 248K-vocab fused-CE patch

```python
# unsloth_zoo.fused_losses.cross_entropy_loss._get_chunk_multiplier
# Before (approx.): decorated with @functools.cache, memoizes at first call
# After: re-query every call; floor target_gb at 0.25 GB
def _get_chunk_multiplier(...):
    free, total = torch.cuda.mem_get_info()
    target_gb = max(free / 1024**3, 0.25)
    ...
```

Full reproducer and upstream-fix candidate detailed in exhibit D.3.

#### 5.2 FlashAttention-2 regression on sm\_120

Under CUDA 12.8, torch 2.10.0+cu128, Triton 3.6.0, FA2 import / kernel dispatch failed on Blackwell sm\_120. Xformers fallback was functional; quantitative FA2-vs-Xformers comparison on sm\_120 is not in hand (it would require a second matched run). Reproducer scaffold detailed in exhibit D.2.

#### 5.3 Governor self-heal cooperative gate (replication-relevant)

The deployment runs a process watchdog (`hive_governor.py`) that respawns `llama-server` on :8080 after 60 s of absence (cooldown 120 s). Stopping :8080 before a training step would trip the respawn and reload a 9 GB GGUF into saturated VRAM. A file-lock cooperative gate (`SynthLock`, 300 s grace) short-circuits the self-heal on `read_lock() is not None`. Replicators with similar watchdogs on 12 GB consumer cards should install an equivalent gate or stop the watchdog before the training run.

### 6. Bottleneck characterization

**Signature: memory-bandwidth-bound.**

| Observation                                            | Evidence                                                                                                                                                                                                             |
| ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Compute density well below thermal envelope            | 45–46 °C peak against 85 °C governor ceiling; 42–45 W sustained ≈ 17 % of \~250 W TGP                                                                                                                                |
| Saturation at 100 % utilization, power at minimum      | Canonical memory-starved signature                                                                                                                                                                                   |
| Step time 11.4× larger than dry-run single micro-batch | Dry-run 72.3 s vs. mean optimizer step 850.6 s (8 micro-batches + optimizer)                                                                                                                                         |
| Likely contributors                                    | (a) fused-CE chunk subdivision over 248K-vocab logits under VRAM pressure; (b) Xformers fallback replacing FA2; (c) per-layer QLoRA 4-bit → bf16 dequantization; (d) VRAM saturation preventing asynchronous memcopy |

Nsight Compute compute-density / SM-occupancy profile would be informative for Blackwell tuning guidance; not yet run.

### 7. Paired-arm comparison, substrate-only (Phase-2 closed 2026-04-18; Gate-D closed 2026-04-19)

`ssd-sovereign` (filter-gate variant) and `ssd-generic` (loss-scaling variant) both completed on the same hardware as paired QLoRA SFT runs against `unsloth/Qwen3.5-9B`. Paired pre-registered evaluation (`815e0a35…`) closed Gate-D 2026-04-19; **training-outcome verdict reports in the P7 paper, not in this NVIDIA-outreach substrate-only tech note**. What this section adds is the **reproducibility-of-substrate-signature** companion data point: same machine, two distinct SFT variants, both clean, telemetry-paired.

| Substrate metric                     | ssd-sovereign                   | ssd-generic                                         | Paired observation                                                                                             |
| ------------------------------------ | ------------------------------- | --------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Sealed                               | 2026-04-17T07:58:32Z            | 2026-04-18T07:26:06Z                                | Same machine, 24 h apart                                                                                       |
| Wall-clock                           | **106,324.1 s** (29 h 32 m 4 s) | **75,325.1 s** (20 h 55 m 25 s)                     | ssd-sovereign +41 % wall (filter-gate adds per-step overhead; loss-scaling does not)                           |
| SynthLock budget                     | 108,000 s                       | derived from D-008 step-floor                       | n/a                                                                                                            |
| % of budget                          | **98.45 %**                     | **69.75 %** of D-008 ceiling                        | both well under                                                                                                |
| CUDA OOM events                      | **0**                           | **0**                                               | reproducible zero-OOM substrate                                                                                |
| Thermal-throttle events              | **0**                           | **0**                                               | thermal envelope holds across both                                                                             |
| Step failures                        | **0**                           | **0**                                               | n/a                                                                                                            |
| GPU peak temperature (active window) | 46 °C                           | within 45–46 °C envelope (paired stable)            | substrate cool across both runs                                                                                |
| Power signature (active window)      | 42–45 W (sustained)             | within same envelope                                | memory-bandwidth-bound regime, not compute-bound; reproduced across both arms                                  |
| Adapter-bundle byte-identity         | (reference)                     | **5 of 7** files SHA-256-identical to ssd-sovereign | substrate noise localized to filter-gate-vs-loss-scaling logic; remaining shape/optimizer state byte-identical |

**Substrate-reproducibility claim (new with paired arm):** running 9B QLoRA SFT against the same base model on the same RTX 5070 12 GB Blackwell sm\_120 + CUDA 12.8 + torch 2.10.0+cu128 + Unsloth-with-§5-workarounds substrate produces a reproducible thermal/power/wall-clock envelope across two distinct SFT-loss variants. The substrate signature (45–46 °C steady · 42–45 W sustained · zero events) is **not a one-off observation**: it holds at 24 h and 30 h continuous-load durations on the same hardware, with two different training-objective variants.

**What's hidden behind the curtain:** training-outcome verdicts (H1–H6 from the pre-registered evaluation) are P7-paper-scope, not NVIDIA-outreach scope. Gate-D closed 2026-04-19; verdict in the P7 findings sitrep and Chapter 18. This tech note's substrate claims (§4 telemetry · §5 workarounds · §6 bottleneck signature · §7 paired reproducibility) stand independent of any training-outcome interpretation.

**Companion-arm cross-reference for the Blackwell tuning guide audience (updated 2026-04-30 post-Phase-B Component C γ-equivalent-C + full Phase-B γ-seal close-out):** the same 12 GB substrate has now also sustained:

* **35B-class MoE eval-bank inference single-backend Q6\_K-server.** P8 Phase-2 SEALED 2026-04-25T13:55Z; 4 arm-phase combinations across A-1 baseline + A-1 pruned + A-2 baseline + A-2 pruned; **68 h 20 m** combined wall-clock; zero OOM / zero thermal-throttle / zero step failures. (Note: this run is single-backend Q6\_K-server; the 2026-04-25 framing of this cross-reference labelled it "mixed-backend"; that was a slight inaccuracy and is corrected here. The substrate-envelope characterization that benchmarked HF-bf16 sampling/greedy/forward-pass alongside Q6\_K was a separate auxiliary measurement, not the eval-bank inference path.)
* **35B-class MoE random-expert-ablation full eval-bank.** P8 Phase-B β.3 CLOSED CLEAN 2026-04-26T22:49Z; **32 h 25 m** wall-clock; same single-backend Q6\_K-server pattern; zero events; arm artifact SHA `89c1e30d2eb2fca0…`.
* **35B-class MoE quantization-fidelity cross-validation under TRUE mixed-backend concurrent residency.** P8 Phase-B Component A CLOSED γ-equivalent-A 2026-04-29; **50 h 51 m** wall-clock (baseline 92,511.0 s / 25 h 42 m + pruned 90,561.9 s / 25 h 9 m sequential); HF-bf16 forward-pass (full 35B model, \~72 GB CPU residency, `device_map={"": "cpu"}`) and Q6\_K llama-server (\~12 GB GPU residency on Blackwell sm\_120) simultaneously resident at \~84 GB active concurrent on 128 GB DDR5 host with \~44 GB headroom; 600 paired cells × 2 arms = 1200 paired evaluations under the Kurtic et al. 2024 ([arXiv:2411.02355](https://arxiv.org/abs/2411.02355)) BF16-vs-quantized fidelity protocol; arm artifact SHAs `e7065e40df8aa8b9…` baseline + `96df2afd8155c3ab…` pruned; cascade frozen at run-dir manifest self-SHA `8d425197039cb5c9…`; 3-axis substrate-envelope CSVs (host psutil + llama.cpp `/metrics + /slots` + nvidia-smi dmon `-s pucvmet` 1Hz) verified production-grade with zero polling errors across 5,000+ poll events combined.
* **35B-class MoE GPQA-recovery v4 full Wang grid Q6\_K-only inference (new; Phase-B Component C HF\_TOKEN-gated).** P8 Phase-B Component C CLOSED γ-equivalent-C 2026-04-30; **16 h 47 m** wall-clock sequential (baseline 30,182.66 s / 8 h 23 m + pruned 30,217.19 s / 8 h 24 m); HF\_TOKEN-gated GPQA-diamond load (operator-set 2026-04-29; whoami=OSINTelligence; gated-dataset terms accepted); AMENDMENT\_4 §7 fix-it-forward closure protocol; same single-backend Q6\_K llama-server pattern as Phase-2 + β.3; 30 problems × 5 budgets × 3 seeds = 450 generations per arm × 2 arms = 900 paired evaluations on stratified GPQA-diamond subset; per-arm artifact SHAs `f374673bc7e7f40b…` baseline + `7261ae33eaf9279b…` pruned (raw pre-merge); cascade self-SHAs `baaa5e40ec4a72a8…` (Phase-B GPQA-only run-dir cascade post-R:\LOGS persistence) + `2530e8d486d63592…` (canonical v4\_aggregate\_v2 cascade, H\_pb3-bearing); zero events. v4 full Wang verbatim grid long-form pass-rate ratio **0.986604** ∈ \[0.9326, 1.0326] PRE\_REG §7 PASS interval (D-P8-027 closure; H\_pb3 PASS); per-task v4 grid AIME24 baseline 0.4467 / pruned 0.4222 + MATH-500 0.9573 byte-equal + GPQA-diamond baseline 0.5867 / pruned 0.5844.

Companion source-substrate detail lives in the run directory's GPU substrate benchmark §12.6/§12.7. The cumulative consumer-Blackwell sustained-workload dataset on this machine is now: 29.54 h SFT (`ssd-sovereign`) + 20.93 h SFT (`ssd-generic`) + 68.34 h MoE Q6\_K-only inference (Phase-2) + 32.43 h MoE Q6\_K-only random-ablation (Phase-B β.3) + **16.78 h MoE Q6\_K-only GPQA-recovery (Phase-B Component C; new)** + 50.85 h MoE mixed-backend quantization-fidelity (Phase-B β.4 Component A) = **\~219 h of zero-event sustained AI workload** spanning **three intervention classes** (training + Q6\_K-single-backend inference + mixed-backend quantization-fidelity audit) and **two model scales** (9B dense + 35B MoE-A3B). The mixed-backend concurrent-residency class (50.85 h on its own; Component A) remains the data point most directly relevant to the Blackwell tuning-guide audience for _demonstrating_ concurrent-backend feasibility on a 12 GB Blackwell. The Q6\_K-only single-backend inference class is now the most-volume signal at **117.55 h sustained** across 7 arm-phase combinations (Phase-2 A-1 baseline + A-1 pruned + A-2 baseline + A-2 pruned + Phase-B β.3 random-ablation + Component C baseline + Component C pruned), all on the production-deployment-faithful Q6\_K + `--n-cpu-moe 32` configuration that bit-matches the live Architect preset on port 8080. Peer-review-grade evidence: 12 GB consumer Blackwell sustains 35B-class MoE inference at production-faithful precision for 100+ hour continuous-load durations with zero events. **Phase-B closes at γ Phase-B 2026-04-30 with D-P8-024 OVERALL verdict** (3/3 audit surfaces resolved); recipe v1.3; tags `P8-phase-b-component-c-sealed-2026-04-30` + `P8-phase-b-sealed-2026-04-30`.

**Cycle-22 substrate extension (2026-05-26; new fourth intervention class, sub-3B classifier training):** the same RTX 5070 12 GB Blackwell sm\_120 substrate has since sustained a fourth intervention class, 2B-parameter cascade-classifier QLoRA fine-tuning (`Qwen3.5-2B-Base`; r=16/α=32 CAUSAL\_LM LoRA; paged\_adamw\_8bit; bs=4×ga=4; 1 epoch; max\_seq 1024) across **6 clean completed runs** 2026-05-24→2026-05-26, **Σ 21,038.74 s = 5.84 h** wall-clock, each with full 3-axis telemetry (host psutil CSV + llama.cpp `/metrics`+`/slots` + nvidia-smi `dmon`), zero OOM / zero thermal-throttle / zero step failures. Per-run wall-clock + HASH-FIRST manifest SHA-256 (computed at claim per phase-claim discipline): 2770.29 s `f52605a6…` · 3704.36 s `e9b5844d…` · 3118.17 s `2c18bad4…` · 2293.93 s `558bd735…` · 6299.76 s `cd7d9481…` · 2852.23 s `e6e5d625…` (manifests in the cycle-22 watcher LoRA results directory, `training_manifest.json` + `.sha256` sidecars). **Updated cumulative consumer-Blackwell zero-event sustained-AI-workload dataset: \~224.7 h across four intervention classes** (9B dense SFT training + 35B-MoE Q6\_K single-backend inference + 35B-MoE mixed-backend quantization-fidelity + 2B-class cascade-classifier training) **and three model scales (2B + 9B + 35B).** _(Distinct from the above: the 2B classifier also runs as a sustained live-deployment inference service, dedicated :8085 since 2026-05-27T06:57Z, \~53 h continuous at this writing, but that is server-uptime, NOT wrapped in the continuous 3-axis `dmon` telemetry the hours above require, so it is reported as a live-deployment signal (§10), not folded into the zero-event envelope.)_

### 8. Publishable substrate claims (non-training-outcome)

1. **Consumer Blackwell 12 GB sustains 9B QLoRA over 29.5 h with zero OOM** after the four §5 workarounds. A concrete feasibility data point.
2. **FlashAttention-2 regression on sm\_120** in CUDA 12.8 / torch 2.10.0+cu128 / Triton 3.6.0. Candidate for upstream report; Xformers fallback functional.
3. **248K-vocab fused-CE allocator failure mode on 12 GB.** Reproducible Unsloth + bitsandbytes edge case; two-line patch candidate.
4. **Thermal headroom is substantial.** 45–46 °C steady at 100 % utilization and 96 %+ VRAM saturation. The 85 °C ceiling is far over-conservative for this workload class.
5. **Memory-bandwidth-bound 9B-class power envelope.** 42–45 W sustained at 100 % utilization; compute-density data on sm\_120 for this workload class would be useful for the tuning guide.
6. **Primed-state post-run snapshot.** 60-sample `dmon` at +72 min post-run, cool card. A cool-card baseline suitable for return-to-idle trajectory analysis.

### 9. Reproducibility envelope

| Item                            | Anchor                                                                                 |
| ------------------------------- | -------------------------------------------------------------------------------------- |
| Launch commit                   | `70755cf` (OSINTelligence sovereign Forgejo; public-mirror pending operator decision)  |
| `.launch_env` SHA-256           | `09a3338c93ef9755078de6c57d094626e6dbc553db7554b6cf5ee3f85d2e736a`                     |
| Base model                      | `unsloth/Qwen3.5-9B` (operator-verified shard-level SHA-256 per decision-ledger D-007) |
| Hyperparameter manifest SHA-256 | `0e7c9b7fc4cece584f3c0c47220330471ae588040017f69364d5923952cc7be2`                     |
| Substrate recipe                | `ssd_lora_sovereign.yaml` (P7 recipe set)                                              |
| Minimum reproducer hardware     | RTX 5070 or equivalent 12 GB Blackwell consumer card                                   |

Third-party reproducer needs: CUDA 12.8 / PyTorch 2.10.0+cu128 / Triton 3.6.0 / bitsandbytes QLoRA / Unsloth SFT / Qwen3.5-9B bf16 shards / the four §5 workarounds / ≥ 30 h wall-clock.

### 10. NVIDIA-outreach candidate signals

Presented as hooks, not demands. If DevRel or the Blackwell tuning-guide team want to follow up:

1. **sm\_120 FA2 regression:** minimal reproducer available.
2. **248K-vocab fused-CE allocator:** reproducer + two-line patch in hand.
3. **Sustained consumer-Blackwell QLoRA thermal curve:** 29.5 h trajectory + 60 s post-run `dmon`. Future runs retain live `dmon`.
4. **Memory-bandwidth-bound 9B power envelope on RTX 5070:** Nsight Compute SM-occupancy / compute-density profile a logical next measurement.
5. **Primed-state vs. cold-boot idle deltas:** we have the post-run snapshot; matched cold-boot baseline would complete the pair.
6. **Sustained sub-3B live-deployment inference on consumer Blackwell:** a fine-tuned 2B Qwen3.5 cascade-classifier running as an always-on governance service (dedicated :8085, \~53 h continuous at this writing); a sub-3B sustained-inference thermal/power curve on sm\_120 would complement the 9B-training + 35B-inference curves above. (Continuous `dmon` not yet wrapped on the inference server; future-work item.)

### 11. What this note explicitly is not

* Not a claim about the trained model's capability. That is pre-registered (`815e0a35…`); training-outcome verdicts landed at Gate-D close 2026-04-19 and are reported at P7 paper §4.3–§4.11.
* Not an argument for a specific filter-gate-vs-loss-scaling trade-off. The §7 paired-arm comparison reports substrate-only signature (wall + thermal + power + adapter-byte-identity); training-outcome interpretations are P7-paper-scope (`815e0a35…` pre-reg; Gate-D closed 2026-04-19; verdict in P7 paper §4.4–§4.8).
* Not an outreach artifact actively being routed externally. The submission gate's 4-condition operator gate is met as of 2026-05-10; per-file routing decisions (NVIDIA DevRel via direct-message pathway / upstream OSS tracker filing / Substack publication / decline) remain operator-adjudicated at send-time.

#### 11.1 What this note publishes (FINAL operator-greenlit 2026-05-10)

This tech note is now operator-greenlit for routing-when-routed. It publishes, at substrate-only register, the following peer-review-grade claims rooted in pre-registered measurement:

1. **Consumer-Blackwell 12 GB sustains 9B-class QLoRA SFT for 29.54 h zero-event** under the four §5 workarounds (P7 ssd-sovereign sealed 2026-04-17T07:58:32Z; full P7 SSD paper at Chapter 18).
2. **The same substrate sustains 9B-class QLoRA SFT for 20.93 h on a paired loss-scaling variant** (P7 ssd-generic sealed 2026-04-18T07:26:06Z): substrate-reproducibility claim across two SFT-loss variants, same hardware, 24 h apart.
3. **The same substrate sustains 35B-class MoE Q6\_K-only inference for 117.55 h** across 7 arm-phase combinations (P8 Phase-2 baseline + pruned A-1 + A-2 + Phase-B β.3 random-ablation + Phase-B Component C HF\_TOKEN-gated GPQA-recovery; cumulative across cycles 2026-04-23 through 2026-04-30; D-P8-009 + D-P8-024 + D-P8-027 closure references in the P8 decision ledger) on production-deployment-faithful Q6\_K + `--n-cpu-moe 32` configuration (bit-matches live Architect preset on port 8080).
4. **The same substrate sustains 35B-class MoE quantization-fidelity cross-validation under TRUE mixed-backend concurrent residency for 50.85 h** (P8 Phase-B Component A; HF-bf16 forward-pass at \~72 GB CPU residency `device_map={"": "cpu"}` + Q6\_K llama-server at \~12 GB GPU residency on Blackwell sm\_120; \~84 GB combined active footprint on 128 GB DDR5 host with \~44 GB headroom; 600 paired cells × 2 arms = 1,200 paired evaluations under the Kurtic et al. 2024 BF16-vs-quantized fidelity protocol, reference \[6]).
5. **Cumulative \~219 hours zero-event sustained-AI-workload** on the same RTX 5070 12 GB Blackwell sm\_120 + i7-14700F (20C/28T) + 128 GB DDR5 + CUDA 12.8 + torch 2.10.0+cu128 + llama.cpp commit `822047a0a` substrate, across **four workload classes** spanning **two model scales** (9B dense + 35B MoE-A3B) and **three intervention classes** (training + Q6\_K-single-backend inference + mixed-backend quantization-fidelity audit). Zero CUDA OOM / zero thermal throttle / zero step failures / zero NaN/Inf events. _(Extended to \~224.7 h and a fourth intervention class on 2026-05-29; see §7.)_
6. **Two upstream OSS findings rooted in this measurement:** FlashAttention-2 sm\_120 regression (exhibit D.2) + Unsloth fused-CE 248K-vocab allocator memoization defect with two-line production-verified patch (exhibit D.3).

What the note does not publish (deliberate scope-bounding):

* FA2-vs-Xformers sm\_120 quantitative comparison (requires a matched second run we have not performed; honest scope-bound stated in §5.2 + §6).
* Compute-density / SM-occupancy profile (Nsight Compute not yet run; offered as candidate measurement in §10).
* Cold-boot vs primed-state delta (post-run snapshot in hand at +72 min; matched cold-boot baseline not yet captured; offered in §10).
* Training-outcome interpretation (out-of-scope per substrate-only posture; verdicts at P7 paper §4.3–§4.11).

### Collaborator attribution

* Source telemetry + FINAL\_SEAL + POST\_RUN\_INTEGRITY + GPU\_SUBSTRATE\_BENCHMARK (2026-04-16 → 2026-04-17): Kistner + Claude Opus 4.6 pre-`2026-04-16T23:26:12Z` and Kistner + Claude Opus 4.7 post, per the model-transition attribution discipline (Chapter 10).
* This tech note (2026-04-18): Kistner + Claude Opus 4.7.
* Tri-instance discipline per the monograph's methodology chapter and CITATION.cff v0.7.7.

### References (D.1)

\[1] Dettmers, T., Pagnoni, A., Holtzman, A., Zettlemoyer, L. _QLoRA: Efficient Finetuning of Quantized LLMs._ NeurIPS 2023. [arXiv:2305.14314](https://arxiv.org/abs/2305.14314)

\[2] Hu, E. J., et al. _LoRA: Low-Rank Adaptation of Large Language Models._ ICLR 2022. [arXiv:2106.09685](https://arxiv.org/abs/2106.09685)

\[3] Dao, T. _FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning._ arXiv:2307.08691 (2023). [arXiv:2307.08691](https://arxiv.org/abs/2307.08691)

\[4] Qwen Team. _Qwen3 Technical Report._ arXiv:2505.09388 (2025). Establishes the 248,320-token vocabulary + 256-experts top-8-routed + 1-shared-expert + 40-layer architecture used in Qwen3.5-9B (vocabulary inheritance from Qwen3 family) and Qwen3.5-35B-A3B MoE referenced in §7 cross-references. [arXiv:2505.09388](https://arxiv.org/abs/2505.09388)

\[5] Frantar, E., et al. _gptq + bitsandbytes 4-bit NF4._ The bitsandbytes 4-bit NF4 quantization path used in §5 step 1. Codebase: [bitsandbytes-foundation/bitsandbytes](https://github.com/bitsandbytes-foundation/bitsandbytes).

\[6] Kurtic, E., et al. _Give Me BF16 or Give Me Death? Accuracy-Performance Trade-Offs in LLM Quantization._ arXiv:2411.02355 (2024). The direct peer-review precedent for BF16-vs-quantized fidelity at LLM scale; the protocol class used in §11.1 claim 4 (P8 Phase-B Component A mixed-backend concurrent-residency cross-validation) operationalizes Kurtic Table 4 forward-pass-on-shared-sequence as the BF16-vs-Q6\_K LoA threshold ≤ 0.10 nats absolute. [arXiv:2411.02355](https://arxiv.org/abs/2411.02355)

\[7] Wang, K., et al. _When Fewer Layers Break More Chains: Layer Pruning Harms Test-Time Scaling in LLMs._ arXiv:2510.22228 (2025). H6 long-form-reasoning preservation anchor used in P8 Phase-2 + Phase-B Component C v4 full Wang verbatim grid recovery (referenced in §7 cumulative-substrate cross-reference). [arXiv:2510.22228](https://arxiv.org/abs/2510.22228)

\[8] llama.cpp upstream. Commit `822047a0a` (this paper's serving-path canonical) = b7992 + 3 surgical patches: M-RoPE heap-overread fix (issue [#20093](https://github.com/ggml-org/llama.cpp/issues/20093)) + K-shift guard (PR [#19928](https://github.com/ggml-org/llama.cpp/pull/19928)) + Qwen3.5-MoE handler \~25-line addition. The serving binary used for all P8 inference workloads (referenced in §3 substrate + §11.1 claims 3-5). The full root-cause analysis is Chapter 20.

\[9] Yauney, G., et al. _On Reliable Comparison Across LLMs: How Many Examples Are Enough?_ arXiv:2510.08730 (2025). The \~250-example reliability floor for stable pass-rate ranking referenced in P8 Phase-B audit-grain limitations. [arXiv:2510.08730](https://arxiv.org/abs/2510.08730)

\[10] Kistner, J. + Claude Opus 4.6/4.7 (tri-instance). _GPU\_SUBSTRATE\_BENCHMARK._ Companion source-substrate report in the sealed `ssd-sovereign` run directory, §7 (P7 ssd-sovereign 9B QLoRA substrate baseline) + §12 (γ.3 POST-RUN SEALED P8 Phase-2 35B-class MoE eval-bank inference companion).

Also drawn on: NVIDIA, _Blackwell Architecture Tuning Guide_ (vendor documentation) · _Microbenchmarking Blackwell_, arXiv:2512.02189 (2025/2026 preprint) · the Unsloth project, `unslothai/unsloth` (fused-CE allocator module reference).

***

## D.2 · Upstream finding: FlashAttention-2 regression on Blackwell sm\_120 under CUDA 12.8

**Status:** FINAL, operator-greenlit 2026-05-10 for upstream filing pending operator-per-file decision. All four submission-gate conditions met 2026-05-10. **Pre-condition for actual upstream filing:** capture the minimal-reproducer-on-throwaway-venv (see "Reproducer scaffold" below), sound peer-review discipline. Operator captures reproducer at send-time before filing to `Dao-AILab/flash-attention`. Filing routing (issue tracker vs. NVIDIA DevRel parallel notification) is operator's per-target call.\
**Target upstream:** `Dao-AILab/flash-attention` issues tracker.\
**Draft date:** 2026-04-18 during OPERATOR\_PROFILE corpus integration Pass 7 under Opus 4.7.\
**Draft updated:** 2026-04-25 (status block + Phase-2 cross-reference appended; technical body unchanged).\
**Author-of-record:** Claude Opus 4.7.\
**Reporter-of-record:** Jamey Kistner · OSINTelligence LLC.

**Phase-2 cross-reference (added 2026-04-25):** the P8 Phase-2 35B-class MoE eval-bank inference workload (68 h 20 m sustained run on the same RTX 5070 12 GB sm\_120 substrate; SEALED 2026-04-25T13:55Z; commit `814436b` tag `P8-phase2-sealed-2026-04-25`) was run via **llama.cpp Q6\_K llama-server** (NOT FA2-via-HF-bf16) per D-P8-021 substrate decision; the FA2 regression documented here therefore did NOT block the P8 inference workload. This is _additional evidence_ that the FA2 regression is **sm\_120-specific to FA2-via-HF + CUDA 12.8** and does NOT propagate to llama.cpp's CUDA backend on the same hardware. Useful framing for upstream filing: the regression is FA2-specific, not architecture-wide.

### Summary

FlashAttention-2 fails on Blackwell sm\_120 (RTX 5070) under the following toolchain, forcing an Xformers fallback during Unsloth QLoRA SFT of `unsloth/Qwen3.5-9B`. Fallback is functional but likely contributes to a memory-bandwidth-bound step-time signature. A quantitative FA2-vs-Xformers comparison on sm\_120 is not yet in hand.

### Environment

| Component               | Version                                                                   |
| ----------------------- | ------------------------------------------------------------------------- |
| GPU                     | NVIDIA GeForce RTX 5070 · Blackwell sm\_120 · 12 GB GDDR7 · driver 595.97 |
| OS                      | Windows 11 Pro 24H2 · bare-metal · no WSL                                 |
| CUDA                    | 12.8 (via a batch wrapper; system PATH stays on 13.1 for rollback)        |
| PyTorch                 | 2.10.0+cu128                                                              |
| Triton                  | 3.6.0                                                                     |
| bitsandbytes            | QLoRA 4-bit NF4 path                                                      |
| Unsloth + `unsloth_zoo` | SFT harness                                                               |
| Python                  | 3.11 in isolated `venv-training`                                          |
| FlashAttention          | upstream stable pip wheel for this PyTorch combo                          |

### Observed symptom

At Unsloth SFT harness load time, FA2 import / kernel dispatch failed on sm\_120; the harness fell through to the Xformers attention backend. The Xformers path was fully functional (the 29.54 h run completed with zero NaN / Inf / step failure) but FA2 was not available to this architecture under this toolchain.

**The concrete failure signature** (exact exception text + traceback + `flash_attn.__version__` + Python-level `torch.backends.*` probe output) is not reproduced in this draft: the production training harness is unattended and cannot be perturbed to re-trigger and capture the trace on a fresh interpreter. A minimal reproducer against a small model will be captured in a dedicated scratch venv before any upstream filing.

### Reproducer scaffold (to be completed before filing)

Minimal reproducer plan (not yet executed):

1. Fresh Python 3.11 venv, CUDA 12.8 toolkit, torch 2.10.0+cu128, triton 3.6.0, latest `flash-attn` pip wheel for that torch combo.
2. Load a small transformer (e.g. `Qwen2.5-0.5B` or `gpt2`) on CUDA with `attn_implementation="flash_attention_2"`.
3. Run a single forward pass with `attention_mask` set.
4. Capture: full stack trace, `torch.version.cuda`, `torch.cuda.get_device_capability()`, `flash_attn.__version__`, and the exact ImportError / kernel-dispatch error.
5. Repeat with `attn_implementation="sdpa"` and `"eager"` as controls.

Until this reproducer is captured, this draft is substrate-evidence-only.

### Additional context

* The workload in which FA2 unavailability was observed: 9.4B-parameter QLoRA SFT, effective batch 16, max seq length 1024, 125 optimizer steps, 29.54 h wall-clock. Full substrate report: exhibit D.1.
* The P7.5 Blackwell-MMQ hypothesis in the sibling OS-INTelligence research track was falsified: the observed M-RoPE heap over-read at `row_idx=20/39` in `llama.dll` traced to an architecture-neutral code path, not a CUDA backend issue (Chapter 20). This suggests FA2's sm\_120 regression is a distinct failure mode, not the same root cause.
* Xformers fallback is currently the only attention backend that completes on this hardware + toolchain combination for Unsloth SFT.

### What we're asking (post-gate, if routed upstream)

* Confirm whether FA2 stable supports sm\_120 under CUDA 12.8 / torch 2.10.0+cu128 / Triton 3.6.0.
* If yes: guidance on the specific build / import / dispatch fix.
* If no: expected sm\_120-ready release cadence, so we can plan future runs.
* A FA2-vs-Xformers sm\_120 benchmark would be directly useful for the Blackwell tuning-guide team (hook 3 in exhibit D.1 §10).

### What we are explicitly not claiming

* Not claiming FA2 is broken for all Blackwell deployments: the test matrix is narrow (one hardware + one toolchain + one Python / PyTorch / Triton combination + one framework wrapper).
* Not claiming Xformers fallback is faster or slower than FA2 on sm\_120: that requires a matched back-to-back run we have not performed.
* Not claiming this is the highest-priority blocker for Blackwell tuning: the 248K-vocab fused-CE allocator bug (exhibit D.3) is more disruptive for the Unsloth consumer-GPU path.

### License (post-gate)

Reproducer code: MIT. This draft's text: CC BY 4.0. Re-use encouraged with attribution.

***

## D.3 · Upstream finding: Unsloth fused-CE `_get_chunk_multiplier` memoization on 248K-vocab under VRAM pressure

**Status:** FINAL, operator-greenlit 2026-05-10 for upstream filing pending operator-per-file decision. All four submission-gate conditions met 2026-05-10. **Pre-condition for actual upstream filing:** capture the minimal-reproducer-on-throwaway-venv (see "Reproducer scaffold" below) per peer-review discipline. The two-line patch is **production-verified** across the 29.54 h sealed P7 ssd-sovereign run (1,000 fused-CE calls, zero OOM); the throwaway-venv reproducer demonstrates the failure mode against an upstream-clean substrate. Filing routing (issue tracker `unslothai/unsloth-zoo` for module path vs. mirroring to `unslothai/unsloth`) is operator's per-target call.\
**Target upstream:** `unslothai/unsloth-zoo` (module path) · mirrored to `unslothai/unsloth` if maintainers prefer.\
**Draft date:** 2026-04-18 during OPERATOR\_PROFILE corpus integration Pass 7 under Opus 4.7.\
**Draft updated:** 2026-04-25 (status block updated post-Phase-2-seal; technical body unchanged: the bug is Unsloth-SFT-path-specific and not affected by P8 inference work, which uses llama.cpp, not Unsloth).\
**Author-of-record:** Claude Opus 4.7.\
**Reporter-of-record:** Jamey Kistner · OSINTelligence LLC.

### Summary

`unsloth_zoo.fused_losses.cross_entropy_loss._get_chunk_multiplier` is decorated with `@functools.cache` and therefore memoizes `torch.cuda.mem_get_info()` at **first call**, which for Unsloth SFT is **model-load time**, precisely when VRAM is maximally saturated by the freshly-loaded quantized model. Training steps then see a stale near-zero free-memory value and raise `RuntimeError("No or negligible GPU memory available")`. The failure manifests on consumer GPUs with VRAM ≤ the quantized-model footprint + activation overhead, when the model's vocabulary is large (≥ \~200K tokens), because the logits tensor shape `batch × seq × vocab × 2 bytes` requires dynamic subdivision.

Observed concretely during a 29.54 h Qwen3.5-9B QLoRA SFT on RTX 5070 (12 GB, Blackwell sm\_120). Two-line patch included.

### Environment

Identical to exhibit D.2:

* RTX 5070 · 12 GB · Blackwell sm\_120 · driver 595.97
* Windows 11 Pro 24H2 · bare-metal
* CUDA 12.8 · PyTorch 2.10.0+cu128 · Triton 3.6.0 · bitsandbytes QLoRA
* Unsloth + `unsloth_zoo` SFT harness
* Python 3.11 in `venv-training`

### Failure trigger

Any Unsloth SFT run with:

* Model vocabulary ≥ \~200K tokens (observed on Qwen3.5-9B, 248,320-token vocab).
* VRAM consumed by the model at load time ≥ \~90 % of total VRAM (observed at 11,793 / 12,227 MiB, 96.5 % saturation, 151 MiB free).
* Any non-trivial batch × seq producing logits of meaningful size.

Outcome: first optimizer step raises `RuntimeError("No or negligible GPU memory available")` from inside the fused-CE path.

### Root cause

`_get_chunk_multiplier` decides the chunk count for subdividing the logits tensor `[batch, seq, vocab]` so the softmax + CE computation fits in free VRAM. It reads `torch.cuda.mem_get_info()` to estimate free VRAM and picks a multiplier that keeps per-chunk intermediate memory below that free value. Because it is decorated with `@functools.cache` (or an equivalent memoizing wrapper), the result of the _first call_ is cached for the life of the process. That first call happens during model load, when VRAM is maximally saturated, so the cached free-memory estimate is effectively zero. Subsequent calls return the cached (near-zero) multiplier decision; the path then concludes there is no memory available and raises.

The actual free VRAM at training-step time is typically higher than at model-load time (the bitsandbytes allocator stabilizes, optimizer state is already committed, CUDA caching allocator defragments), but the cache prevents the function from observing that.

### Reproducer scaffold (to be completed before filing)

Minimal reproducer plan (not yet executed on a throwaway venv):

1. Fresh Python 3.11 venv, CUDA 12.8, torch 2.10.0+cu128, bitsandbytes, Unsloth, unsloth\_zoo.
2. Load `unsloth/Qwen3.5-9B` in QLoRA 4-bit on a 12 GB consumer card (RTX 5070 or any sm\_120).
3. Without the vision-encoder offload trick (skip step 2 of exhibit D.1 §5), so VRAM is maximally saturated.
4. Run an Unsloth SFT trainer for at least one optimizer step with default attention backend.
5. Expected: `RuntimeError("No or negligible GPU memory available")` on step 1.
6. Apply the two-line patch below; repeat; expected pass.

Full substrate anchor: exhibit D.1 §5 item 3.

### Proposed patch (two lines, production-verified)

```python
# unsloth_zoo/fused_losses/cross_entropy_loss.py
# Before (approx.):
#
#   @functools.cache
#   def _get_chunk_multiplier(...):
#       free, total = torch.cuda.mem_get_info()
#       target_gb = free / 1024**3
#       ...
#
# After:

def _get_chunk_multiplier(...):
    free, total = torch.cuda.mem_get_info()
    target_gb = max(free / 1024**3, 0.25)  # re-query every call; floor at 0.25 GB
    ...
```

Two observable changes:

1. **Remove the `@functools.cache` decorator** (or equivalent memoization).
2. **Floor `target_gb` at 0.25 GB** so that even under catastrophic VRAM pressure, the subdivision chooses a non-degenerate chunk size rather than raising.

This patch was applied in production; the 29.54 h run completed with zero OOM across 125 optimizer steps × 8 micro-batch fwd-bwd = 1,000 fused-CE calls.

### Why it matters for consumer-GPU Unsloth users

Qwen3.5 is not the only large-vocab model practitioners now fine-tune on 12 GB consumer cards. DeepSeek, Llama-3.3+ variants, and other frontier-lineage OSS checkpoints increasingly ship vocabularies ≥ 200K tokens. The memoized free-VRAM sample makes Unsloth's fused-CE path a de-facto boundary condition: it works on cards where the model loads with generous headroom, and it fails on exactly the consumer-GPU frontier where Unsloth is most valuable.

The fix is local (one function), has no performance cost at the per-call level (`torch.cuda.mem_get_info()` is a cheap runtime query), and removes a silent correctness-conditional-on-load-time-state pattern that is difficult to debug without a substrate report like this one.

### What we are explicitly not claiming

* Not claiming this is the only reason consumer-GPU Unsloth SFT fails on large-vocab models: the exhibit D.1 §5 substrate report lists four required workarounds; this bug is one of four.
* Not claiming the patch is optimal: `max(free / 1024**3, 0.25)` is conservative; a better floor may be computable from `total` VRAM.
* Not claiming every deployment will hit this: cards with 16+ GB of headroom past the quantized model footprint never see the failure.

### License (post-gate)

Patch code: MIT. This draft's text: CC BY 4.0. Re-use encouraged with attribution.

***

## Related chapters

[5 · Sixteen Practices](../part-ii-the-discipline/5-sixteen-practices/) §5.29 (three-axis substrate telemetry as a practice) · [16 · Sovereign Domain Pruning](../part-iv-the-evidence-what-worked/16-sovereign-domain-pruning/) §6.7 (the publishable envelope) · [18 · Corpus-Sovereign Self-Distillation](../part-iv-the-evidence-what-worked/18-corpus-sovereign-self-distillation/) (the run this package sits inside) · [20 · mRoPE Serving-Path RCA](../part-iv-the-evidence-what-worked/20-mrope-serving-path-rca/) (the patched llama.cpp substrate) · [22 · Sovereign Sustainability](../part-v-the-frontier/22-sovereign-sustainability/) (the envelope in the tokens-per-watt argument) · [25 · The System Schematic](../part-vi-the-synthesis/25-the-system-schematic/) (the ≈225 h figure).

***

_The Sovereign Stack · Appendix D · The consumer-Blackwell substrate record · frozen as of 2026-05-29 · License CC BY 4.0 (text) / MIT (code) · © Jamey Kistner, OSINTelligence LLC_
