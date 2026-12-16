# References & provenance

_Part of_ [_Chapter 13 · Sovereign IOC Classifier_](./)_. The short version:_ [_the quick version_](the-quick-version.md)_._

### References

**PEFT + tooling:** Hu, E. J., et al. (2021). "LoRA: Low-Rank Adaptation of Large Language Models." [arXiv:2106.09685](https://arxiv.org/abs/2106.09685) · Dettmers, T., et al. (2023). "QLoRA: Efficient Finetuning of Quantized LLMs." _NeurIPS 2023_; [arXiv:2305.14314](https://arxiv.org/abs/2305.14314) · Zhou, C., et al. (2023). "LIMA: Less Is More for Alignment." [arXiv:2305.11206](https://arxiv.org/abs/2305.11206) · Wolf, T., et al. (2020). "Transformers." [arXiv:1910.03771](https://arxiv.org/abs/1910.03771) · Lhoest, Q., et al. (2021). "Datasets." [arXiv:2109.02846](https://arxiv.org/abs/2109.02846) · Unsloth AI (2024–2026). FastModel · Loshchilov, I., & Hutter, F. (2017). AdamW ([arXiv:1711.05101](https://arxiv.org/abs/1711.05101)) + SGDR cosine schedule ([arXiv:1608.03983](https://arxiv.org/abs/1608.03983)).

**SLMs:** Abdin, M., et al. (2024). "Phi-3 Technical Report." [arXiv:2404.14219](https://arxiv.org/abs/2404.14219) · Jiang, A. Q., et al. (2023). "Mistral 7B." [arXiv:2310.06825](https://arxiv.org/abs/2310.06825) · Gemma Team (2024). [arXiv:2403.08295](https://arxiv.org/abs/2403.08295) · Touvron, H., et al. (2023). "Llama 2." [arXiv:2307.09288](https://arxiv.org/abs/2307.09288) · Alibaba Qwen Team (2025). Qwen 3.5 technical-report family.

**Constrained decoding:** Willard, B. T., & Louf, R. (2023). [arXiv:2307.09702](https://arxiv.org/abs/2307.09702) · Beurer-Kellner, L., Fischer, M., & Vechev, M. (2024). "Guiding LLMs The Right Way." _ICML 2024_; [arXiv:2403.06988](https://arxiv.org/abs/2403.06988) · Geng, X., et al. (2025). "JSONSchemaBench." [arXiv:2501.10868](https://arxiv.org/abs/2501.10868) · Dong, Y., et al. (2024). "XGrammar." [arXiv:2411.15100](https://arxiv.org/abs/2411.15100) · guidance-ai (2025). llguidance · llama.cpp GBNF + JSON-schema grammars, and the server's router-mode + adapter hot-load documentation.

**Format-tax (disconfirming lane):** Schall, M., & de Melo, G. (2025). "The Hidden Cost of Structure: How Constrained Decoding Affects Language Model Performance." _RANLP 2025_, 1074–1084 · Lee, I. Y., D’Antoni, L., & Berg-Kirkpatrick, T. (2026). "The Format Tax." [arXiv:2604.03616](https://arxiv.org/abs/2604.03616) · Shin, S., et al. (2025). "Lost in Space: Optimizing Tokens for Grammar-Constrained Decoding." [arXiv:2502.14969](https://arxiv.org/abs/2502.14969).

**Instruction tuning + alignment:** Wei, J., et al. (2022). FLAN. _ICLR 2022_; [arXiv:2109.01652](https://arxiv.org/abs/2109.01652) · Ouyang, L., et al. (2022). InstructGPT. [arXiv:2203.02155](https://arxiv.org/abs/2203.02155) · Bai, Y., et al. (2022). "Constitutional AI." [arXiv:2212.08073](https://arxiv.org/abs/2212.08073).

**CTI + NER (light anchoring):** Devlin, J., et al. (2019). "BERT." _NAACL 2019_ · Strom, B. E., et al. (2018). _MITRE ATT\&CK: Design and Philosophy._ MITRE · OASIS Open (2021). _STIX 2.1._

**Method norms:** Munafò, M. R., et al. (2017). "A manifesto for reproducible science." [_Nat. Hum. Behav._ 1:0021](https://doi.org/10.1038/s41562-016-0021) · Nosek, B. A., et al. (2018). "The preregistration revolution." _PNAS_ 115(11) · Wilson, E. B. (1927). _JASA_ 22(158):209–212 · ODNI (2015). _ICD-203: Analytic Standards._

**Self-distillation context:** Zhang, R., et al. (2026). "Embarrassingly Simple Self-Distillation Improves Code Generation" (Apple SSD). [arXiv:2604.01193](https://arxiv.org/abs/2604.01193) · Kim, J., et al. (2026). "Why Does Self-Distillation (Sometimes) Degrade the Reasoning Capability of LLMs?" [arXiv:2603.24472](https://arxiv.org/abs/2603.24472).

**In-series companions:** [_Sixteen Practices_](../../part-ii-the-discipline/5-sixteen-practices/) (Chapter 5; the Pair, the moat, the evidence ladder) · [_Corpus-Sovereign Self-Distillation_](../18-corpus-sovereign-self-distillation/) (Chapter 18; the 9B calibration-retention sibling) · [_Sovereign CTI-NER_](../14-sovereign-cti-ner/) (Chapter 14; the successor specialist) · [_The Sovereign Triad_](../../part-i-the-architecture/1-the-sovereign-triad/) (Chapter 1; the Pair's first half at architecture register) · [_Sovereign Optimization Flywheel_](../../part-ii-the-discipline/8-sovereign-optimization-flywheel/) (Chapter 8; this paper is L₄'s first cycle datum) · [_Sovereign Sustainability_](../../part-v-the-frontier/22-sovereign-sustainability/) (Chapter 22; the 219-hour envelope) · the sealed P4 spec/recipe/results chain (in the source repository).

**Evidence & seal.** The capability probe behind this chapter, its final report reproduced verbatim with the training manifest, the 100%-vs-22% A/B, and the live-fire check, is in the record's evidence section: [IOC Classifier Micro-Agent (P4)](../../evidence-and-seals/ioc-classifier-micro-agent-p4.md). (Report-class capability probe, Admiralty B2: it pre-dates the canonical-prefix sealing discipline, so it carries a validated report rather than a self-hash, and states its own small-N scope, as noted on the page.)

### AI-assistance disclosure

Large language models were used as research tools in the preparation of this chapter: Claude Opus 4.6 (capability-probe seal, 2026-04-11); Claude Opus 4.7 (peer-review promotion, 2026-05-12). The model versions and roles named above keep the provenance of this chapter auditable. No AI system is listed as an author or credited as a contributor, in line with COPE and ICMJE guidance: an AI system cannot take responsibility for the work, cannot assert competing interests, and cannot enter a licence agreement. The author verified every claim in this chapter against the sealed artifacts and is solely accountable for it.

**Citation (preferred):** Kistner, J. (2026). _Sovereign IOC Classifier: A Capability-Probe Demonstration of the First In-Weights Micro-Agent on Consumer-Hardware LoRA Substrate_ (v2.1.0; capability-probe seal, Admiralty B2; July 2026 System Update appended). Chapter 13 in _The Sovereign Stack: Architecture, Discipline, and Evidence from One Desk_ (Record v1.1.0). Zenodo. [https://doi.org/10.5281/zenodo.22316161](https://doi.org/10.5281/zenodo.22316161). To cite all versions, use the concept DOI [10.5281/zenodo.22316158](https://doi.org/10.5281/zenodo.22316158), which always resolves to the latest record. Cited in-series by title.

**Data and artifact availability:** The evidence record is [IOC Classifier Micro-Agent (P4)](../../evidence-and-seals/ioc-classifier-micro-agent-p4.md). The adapter is published on Hugging Face as [OSINTelligence/sovereign-ioc-classifier-v1](https://huggingface.co/OSINTelligence/sovereign-ioc-classifier-v1), under the Apache 2.0 license; its weight files are byte-identical to the sealed artifacts. The training corpus is the author's and is not published.

**Funding and competing interests:** This record is independent and self-funded. The author's company, OSINTelligence LLC, develops and sells products built on the systems described here.

**License:** CC BY 4.0 (text). All referenced code artifacts are MIT licensed unless otherwise noted.

**Corresponding author:** Jamey Kistner, [jamey.kistner@osintelligence.io](mailto:jamey.kistner@osintelligence.io), OSINTelligence LLC (Columbus, OH).

***

_The Sovereign Stack · Sovereign IOC Classifier · Chapter 13 · Part IV · v2.1.0 · License CC BY 4.0 · © Jamey Kistner, OSINTelligence LLC_
