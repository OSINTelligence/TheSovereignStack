# Evidence & seals

Every results chapter in the monograph traces to a record reproduced here. Most are pre-registered, sealed experiments: hypotheses hashed and dated before the run, verdicts reported against them in full. Four are not, and their pages say so: P4, P5 and P6 ran before the 2026-04-18 correction that created the canonical-prefix sealing discipline, and are reproduced as reports of record; the mRoPE investigation (P7.5 / P7.6) is a forensic evidence bundle.

Pointers to the sealed artifacts and hash manifests land here as they ship. The assembled monograph of record is deposited on Zenodo under the concept DOI [10.5281/zenodo.22316158](https://doi.org/10.5281/zenodo.22316158), which always resolves to the latest record.

_The sealing discipline itself is open source:_ [_the MethodSeal package_](../the-instrument-methodseal.md) _(skill, enforcement hook, sealing routine, and independent verifier) is free to download and use._

***

[**Verifying a Seal**](verifying-a-seal.md) · Start here: how a seal is made and how anyone can check one, the canonical-prefix self-hash, the sidecar, the freeze gate, and the deviation discipline, with a step-by-step check any reader can run.

**The records,** each reproduced in full, with its self-hash where it was sealed:

[**Pruned-122B Quality Gate (D7)**](pruned-122b-quality-gate-d7.md) · Behind [Chapter 17](../part-iv-the-evidence-what-worked/17-sovereign-big-model-compression/). A pruned 122B mixture-of-experts, pre-registered before the run, PASS on all three hypotheses.

[**35B Prune Experiment (P3, mismatch control)**](35b-prune-experiment-p3-mismatch-control.md) · Behind [Chapter 16](../part-iv-the-evidence-what-worked/16-sovereign-domain-pruning/). A pre-registered 35B expert-prune that returned a composite FAIL and became the mismatch control.

[**Matched-Corpus Compression Chain (D6)**](matched-corpus-compression-chain-d6.md) · Behind [Chapter 18](../part-iv-the-evidence-what-worked/18-corpus-sovereign-self-distillation/). The matched-corpus arm that answers the 35B mismatch control: the same chain with the sovereign corpus at every layer, a composite FAIL by reframe rather than by data.

[**Self-Distillation Pilot (P7)**](self-distillation-pilot-p7.md) · Behind [Chapter 18](../part-iv-the-evidence-what-worked/18-corpus-sovereign-self-distillation/). A thesis falsified on its primary gate that left a stronger survivor finding, and the run whose irreproducible hash created this record's reproduce-don't-recompute rule.

[**APEX Imatrix Calibration (P5)**](apex-imatrix-calibration-p5.md) · Behind [Chapter 15](../part-iv-the-evidence-what-worked/15-sovereign-imatrix-calibration/). Sovereign-imatrix quantization that made the 35B Architect smaller, faster, and quality-indistinguishable from its baseline, all four validation gates green.

[**IOC Classifier Micro-Agent (P4)**](ioc-classifier-micro-agent-p4.md) · Behind [Chapter 13](../part-iv-the-evidence-what-worked/13-sovereign-ioc-classifier/). The first sovereign in-weights micro-agent, a 0.8B LoRA IOC classifier that beat a prompted 2B baseline 100 percent to 22 percent on a held-out probe.

[**CTI-NER A/B (P6)**](cti-ner-a-b-p6.md) · Behind [Chapter 14](../part-iv-the-evidence-what-worked/14-sovereign-cti-ner/). A sovereign 0.8B CTI-NER LoRA that beat the 9B orchestrator 2.79x on relaxed entity-F1 at 11x smaller, trained with no external teacher.

[**Watcher L4 Cascade Classifier (cycle22)**](watcher-l4-cascade-classifier-cycle22.md) · Behind [Chapter 19](../part-iv-the-evidence-what-worked/19-watcher-kl-drift-floor/). A pre-registered sovereign 2B LoRA replacing a rule-fallback path, carried by an H1-H6 hypothesis battery.

[**Watcher Gen-2 Literal-Statement Classifier (cycle25)**](watcher-gen-2-literal-statement-classifier-cycle25.md) · Behind [Chapter 21](../part-iv-the-evidence-what-worked/21-the-watcher/). The pre-registered Watcher retrain that replaced class-ID output with a literal operator-voice infraction statement, tested on a labeled-negative specificity battery.

[**mRoPE Serving-Path RCA (P7.5 / P7.6)**](mrope-serving-path-rca-p7.5-p7.6.md) · Behind [Chapter 20](../part-iv-the-evidence-what-worked/20-mrope-serving-path-rca/). A Blackwell-CUDA hypothesis falsified by a Windows crash log, the real defect isolated to llama.cpp core and fixed by an upstream cherry-pick.

**Revision history**

* 2026-12-16 · The monograph of record is deposited on Zenodo, not OSF as this page said; the line now says so and links the concept DOI. The D6 and cycle25 entries now name the chapters they sit behind (18 and 21), as the other entries do.
* 2026-12-16 · The opening said every results chapter traces to pre-registered, sealed experiments, and the list promised a self-hash for each record. Four of the ten are not seals, as their own pages state: P4, P5 and P6 are reports of record from before the sealing discipline, and P7.5 / P7.6 is a forensic evidence bundle. The opening and the list's lead-in now say so.
