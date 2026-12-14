---
description: >-
  What sealed means, how the evidence tiers work, how versions are tracked, and
  what this record does and does not claim.
---

# How to read this record

The epistemic contract runs through every chapter of this record. This page collects it in one place, so a reader who wants to grade the work knows exactly what standard it holds itself to, and where to look when checking.

**Falsification first**

Claims in this record are registered as tests before they are believed. A hypothesis is written down with the condition that would kill it, the measurement is run, and the outcome is reported whichever way it lands. The chapters state their falsifiers in their own text: the pre-registered gates of the Part IV experiments, the four falsification predicates of [Chapter 23](part-v-the-frontier/23-built-portable/), the six pre-registered hypotheses of [Chapter 24](part-v-the-frontier/24-the-weaver-paradigm/), each carrying the observation that would prove it wrong.

The record keeps its failures. [Chapter 14](part-iv-the-evidence-what-worked/14-sovereign-cti-ner/) reports a falsified primary hypothesis in full and builds the paper around what the falsification revealed. [Chapter 16](part-iv-the-evidence-what-worked/16-sovereign-domain-pruning/)'s appendix reports two FAILs beside one PASS. [Chapter 21](part-iv-the-evidence-what-worked/21-the-watcher/) reports a six-round honest negative and the architectural redirect it forced. Part III exists because the failure record is placed at the centre of the book deliberately: a reader who has seen the failures reported honestly has reason to believe the results.

**The sealing discipline**

Experiments are sealed before they are run. The design, the gates, and the predictions are fixed and hashed ahead of measurement, so the hypothesis cannot quietly move to meet the result. [Chapter 19](part-iv-the-evidence-what-worked/19-watcher-kl-drift-floor/) prints its pre-registration hash in its front matter; the Part IV chapters name their seal dates; sealed evidence (seal records, pre-registrations, receipts) is never edited afterward. Until December 2026 the chapter text kept its own history by appending: the System Update sections that close many chapters are dated additions at a marked position below the text as sealed. Since then the chapter text is versioned in public instead: every change is a reviewed pull request in the record's [repository](https://github.com/OSINTelligence/TheSovereignStack), made under its [editorial and corrections policy](https://github.com/OSINTelligence/TheSovereignStack/blob/main/EDITORIAL_POLICY.md), and the text as deposited is preserved in each Zenodo version. A change to a claim or a number is never silent: the page carries a dated entry saying what changed and why.

**The provenance model**

Every chapter page carries its source version in its footer. A version ledger governs what publishes: nothing below v1.0.0 goes live. The keystone argument itself was held unpublished at v0.1.0 until it cleared the same gate, because the gate applies to the author's own favorite first. Receipts are printed rather than summarized: telemetry counts, commit anchors, brain-entry identifiers, and filesystem paths appear as they are, and the appendices reproduce raw operational artifacts verbatim, marked as exhibits with their editorial treatment declared. Where an artifact is quoted evidence, it keeps its original punctuation and paths; the authored chapters follow the house voice.

**Registers, declared per chapter**

Not every chapter claims the same kind of truth, and each one says which kind it claims in its own opening: field record, evidence-backed result, living document, or design-tier scaffold. Where a chapter is aspiration, it is tagged as aspiration per claim. Chapter 24 carries a full evidence matrix (26 ground-truth, 4 corrected, 7 aspirational rows) and treats the tagging discipline itself as the contribution. Horizons are gates, not commitments.

* **Field record.** Practice and events from the running system, documented as they happened, with their receipts. It records what was done and observed under real load rather than testing a hypothesis set up in advance. Chapters 5, 6, 9, 10, 11, 12 and 22.
* **Evidence-backed result.** A claim measured on the running system and traceable to its receipts: a pre-registered, sealed experiment, or production telemetry counted rather than estimated. Chapters 1, 4, 8 and 13 to 20.
* **Living document.** A description of a system that is still growing, updated in place; its version line tells you which state of the system you are reading. Chapters 7, 21, 25 and 26, and the interlude; Chapter 17 is also marked living.
* **Design-tier scaffold.** A specification of something designed but not yet built or measured. Its claims are design and are tagged as such, and its horizons are gates rather than commitments. Chapters 2, 3, 23 and 24.

**AI assistance, disclosed**

Large language models were used as research tools throughout this work, and each chapter's references child discloses the models and roles involved, by version where recorded, with the gaps stated rather than invented. No AI system is credited as an author. The author verified every claim against the sealed artifacts and is solely accountable for the record.

**Data and artifacts, and what is withheld**

Published: the evidence records behind the Part IV chapters, on this site under [Evidence & seals](evidence-and-seals/); the three trained models evaluated in Chapters 13, 14 and 17, on [Hugging Face](https://huggingface.co/OSINTelligence), each traceable to its sealed artifact by SHA-256; [MethodSeal](the-instrument-methodseal.md), the record's experiment-discipline instrument, on [GitHub](https://github.com/OSINTelligence/MethodSeal); and the record's own source, every page and its history, in its [repository](https://github.com/OSINTelligence/TheSovereignStack). Not published: the author's own corpora, and the production system's source code, configuration and recipes. The chapters describe that system at the level of mechanism and function by design, as [Chapter 25](part-vi-the-synthesis/25-the-system-schematic/) states in its opening.

**Funding and competing interests**

This record is independent and self-funded. The author's company, OSINTelligence LLC, develops and sells products built on the systems described here.

**What the record does not claim**

This is a single-operator record from a single substrate. Its remediations are existence proofs, not population studies, and each chapter's limitations section says so in its own terms. The claim is narrower and harder: that every number here can be traced to a receipt, that every experiment could have failed and some did, and that the discipline which produced the record is documented well enough to be checked, ported, and broken by someone else.

That is the reading contract. The record stands on it.

**Revision history**

* 2026-12-14 · The sealing discipline now describes how chapter text has been versioned since December 2026 (reviewed pull requests under the editorial and corrections policy), in place of the earlier append-only description; the treatment of sealed evidence is unchanged. The four registers are now defined, with the chapters that carry each.
* 2026-12-14 · Added the record-wide data and artifact availability statement (what is published, and what is withheld and why) and the funding and competing-interests statement.

***

_The Sovereign Stack · CC BY 4.0 · Jamey Kistner / OSINTelligence LLC_
