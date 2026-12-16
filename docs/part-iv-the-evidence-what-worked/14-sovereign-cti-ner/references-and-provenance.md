# References & provenance

_Part of_ [_Chapter 14 · Sovereign CTI-NER_](./)_. The short version:_ [_the quick version_](the-quick-version.md)_._

### References

Aghaei, E., Jain, S., Arun, P., & Sambamoorthy, A. (2025). "SecureBERT 2.0: Advanced Language Model for Cybersecurity Intelligence." [arXiv:2510.00240](https://arxiv.org/abs/2510.00240) (Cisco AI; ModernBERT-based). Apache-2.0; current encoder-class CTI NER baseline.

Alam, M. T., Bhusal, D., Park, Y., & Rastogi, N. (2022). "CyNER: A Python Library for Cybersecurity Named Entity Recognition." [arXiv:2204.05754](https://arxiv.org/abs/2204.05754). MIT-licensed corpus and library.

Alibaba Cloud Model Studio. "Enforce Structured JSON Output with Qwen Models." [https://www.alibabacloud.com/help/en/model-studio/qwen-structured-output](https://www.alibabacloud.com/help/en/model-studio/qwen-structured-output) (accessed 2026-04-14).

Deka, P., Rajapaksha, S., Rani, R., Almutairi, A., & Karafili, E. (2024). "AttackER: Towards Enhancing Cyber-Attack Attribution with a Named Entity Recognition Dataset." _WISE 2024._ CC BY 4.0.

Ech-Chammakhy, M., et al. (2025). "CyberNER: A Harmonized STIX 2.1-Aligned Corpus for Cyber Threat Intelligence Named Entity Recognition." [arXiv:2510.26499](https://arxiv.org/abs/2510.26499). Reference taxonomy; artifact itself unlicensed.

Gerganov, G., and the ggml-org contributors. _llama.cpp._ [https://github.com/ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp). MIT. This work pins tag b7992 (commit 612db6188) with three sovereign patches (commit 822047a0a) resolving upstream issue #20093 and cherry-picking PR #19928.

ggml-org contributors. _llama.cpp tools/server README_ (n\_predict, truncated, json\_schema parameters); _pydantic\_models\_to\_grammar.py_; Issue #20345 (grammar enforcement with thinking enabled). All accessed 2026-04-14.

Kistner, J. (2026). [_Sovereign In-Distribution Imatrix Calibration Achieves 16× Tighter KL Divergence Than Generic-Corpus Quantization on a 35B-A3B MoE Model_](../15-sovereign-imatrix-calibration/) (Chapter 15). OSINTelligence LLC. The companion paper; cited in-series by title.

Kistner, J. (2026). "Content-level failures (non-crash class) analysis." OSINTelligence deep-debug technical note; distinguishes content-class from crash-class failures with community corroboration.

LM Studio contributors. Bug #1773: response\_format json\_schema applied to reasoning stream on Qwen 3.5. [https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/1773](https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/1773) (accessed 2026-04-14).

OASIS Cyber Threat Intelligence Technical Committee (2021). _STIX Version 2.1 OASIS Standard._ [https://docs.oasis-open.org/cti/stix/v2.1/os/stix-v2.1-os.html](https://docs.oasis-open.org/cti/stix/v2.1/os/stix-v2.1-os.html)

Ollama contributors. Issue #14570: qwen3 tool call parser returns 500 when model output is truncated. [https://github.com/ollama/ollama/issues/14570](https://github.com/ollama/ollama/issues/14570) (accessed 2026-04-14).

Qwen Team (2025). _Qwen3 Technical Report._ Alibaba Group. Qwen 3.5 model family used throughout this work.

Wang, X., Liu, X., Ao, S., et al. (2022). "APTNER: A Specific Dataset for NER Missions in Cyber Threat Intelligence Field." _IEEE CSCWD 2022._ Default copyright; cited as reference taxonomy, not redistributed.

Willison, S. (2023). "Using llama-cpp-python grammars to generate JSON." [til.simonwillison.net/llms/llama-cpp-python-grammars](https://til.simonwillison.net/llms/llama-cpp-python-grammars) (accessed 2026-04-14).

### Author Contributions

**Jamey Kistner** is the sole author: system architecture, sovereign deployment, MITRE ATT\&CK ingestion pipeline, operator corpus curation, validation and acceptance gating, and final editorial control. Large language models were used as research tools in support of the work (methodology research, schema derivation, training-recipe specification, silver-labeling protocol design, validation-harness authoring, and draft composition under operator review); their role is detailed in the AI-assistance disclosure below.

### Reproducibility Statement

All artifacts are archived under the paper's directory in the sovereign repository: training code, corpus-construction scripts, silver-labeling pipeline, merged GGUF adapter, serving preset, validation harness, and the public-corpus license audit. Given access to the published MITRE ATT\&CK STIX 2.1 bundle (January 2024 release or later), the Qwen3.5-0.8B-Base safetensors checkpoint, Unsloth 2026.4.4, and a Threat Watch-class RSS-intel archive of comparable scale, every result in this paper is reproducible on a single RTX 5070-class GPU in a bounded overnight window (training 3.6 h wall-clock; silver labeling \~7 min; full A/B harness \~3 h). The patched llama.cpp serving binary is rebuildable from upstream b7992 + the three archived patches.

**Evidence & seal.** The A1 harness record behind this chapter, its A/B report reproduced verbatim with the per-class F1 table, the serving-binary SHA, and the zero-crash-in-2,004-rows receipt, is in the record's evidence section: [CTI-NER A/B (P6)](../../evidence-and-seals/cti-ner-a-b-p6.md). (Report-class harness record: it pre-dates the canonical-prefix sealing discipline, so it carries a validated report rather than a self-hash, as stated on the page.)

### AI-assistance disclosure

Large language models were used as research tools in the preparation of this chapter: Claude Opus 4.6 (Anthropic). The model versions and roles named above keep the provenance of this chapter auditable. No AI system is listed as an author or credited as a contributor, in line with COPE and ICMJE guidance: an AI system cannot take responsibility for the work, cannot assert competing interests, and cannot enter a licence agreement. The author verified every claim in this chapter against the sealed artifacts and is solely accountable for it.

**Citation (preferred):** Kistner, J. (2026). _Sovereign In-Distribution Cyber Threat Intelligence Named Entity Recognition: An 0.8B LoRA Trained Without External Teacher Models_ (v1.0.0). Chapter 14 in _The Sovereign Stack: Architecture, Discipline, and Evidence from One Desk_ (Record v1.1.0). Zenodo. [https://doi.org/10.5281/zenodo.22316161](https://doi.org/10.5281/zenodo.22316161). To cite all versions, use the concept DOI [10.5281/zenodo.22316158](https://doi.org/10.5281/zenodo.22316158), which always resolves to the latest record. Cited in-series by title.

**Data and artifact availability:** The evidence record is [CTI-NER A/B (P6)](../../evidence-and-seals/cti-ner-a-b-p6.md). The adapter is published on Hugging Face as [OSINTelligence/sovereign-cti-ner-v1](https://huggingface.co/OSINTelligence/sovereign-cti-ner-v1), under the Apache 2.0 license; its weight files are byte-identical to the sealed artifacts. The author's own corpus tiers are not published; the public corpora used are cited above.

**Funding and competing interests:** This record is independent and self-funded. The author's company, OSINTelligence LLC, develops and sells products built on the systems described here.

**License:** CC BY 4.0 (text). All referenced code artifacts are MIT licensed unless otherwise noted.

**Corresponding author:** Jamey Kistner, [jamey.kistner@osintelligence.io](mailto:jamey.kistner@osintelligence.io), OSINTelligence LLC (Columbus, OH).

***

_The Sovereign Stack · Sovereign CTI-NER · Chapter 14 · Part IV · v1.0.0 · License CC BY 4.0 · © Jamey Kistner, OSINTelligence LLC_
