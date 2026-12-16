# References & provenance

_Part of_ [_Chapter 8 · Sovereign Optimization Flywheel_](./)_. The short version:_ [_the quick version_](the-quick-version.md)_._

### References

**Systems + architecture:** Senge, P. M. (1990). _The Fifth Discipline._ Doubleday · Sterman, J. D. (2000). _Business Dynamics._ McGraw-Hill · Forrester, J. W. (1961). _Industrial Dynamics._ MIT Press · Hennessy, J. L., & Patterson, D. A. (2019). _Computer Architecture: A Quantitative Approach_ (6th ed.). Morgan Kaufmann.

**Scaling laws:** Kaplan, J., et al. (2020). "Scaling Laws for Neural Language Models." [arXiv:2001.08361](https://arxiv.org/abs/2001.08361) · Hoffmann, J., et al. (2022). "Training Compute-Optimal Large Language Models." [arXiv:2203.15556](https://arxiv.org/abs/2203.15556) (Chinchilla).

**MTP + speculative decoding:** Leviathan, Y., et al. (2023). "Fast Inference from Transformers via Speculative Decoding." _ICML 2023_ · Chen, C., et al. (2023). "Accelerating LLM Decoding with Speculative Sampling." [arXiv:2302.01318](https://arxiv.org/abs/2302.01318) · Gloeckle, F., et al. (2024). "Better & Faster LLMs via Multi-token Prediction." [arXiv:2404.19737](https://arxiv.org/abs/2404.19737) · Samragh, M., et al. (2025). "Your LLM Knows the Future: Uncovering Its Multi-Token Prediction Potential." [arXiv:2507.11851](https://arxiv.org/abs/2507.11851) (gated-LoRA MTP adaptation of pretrained models) · Mahajan, D., et al. (2025). "Beyond Multi-Token Prediction: Pretraining LLMs with Future Summaries." [arXiv:2510.14751](https://arxiv.org/abs/2510.14751); _ICLR 2026_ (the disconfirming bound on quality claims).

**KV compression:** Hooper, C., et al. (2024). "KVQuant." [arXiv:2401.18079](https://arxiv.org/abs/2401.18079) · Wu, H., & Tu, K. (2024). "Layer-Condensed KV Cache for Efficient Inference of Large Language Models." _ACL 2024_; [arXiv:2405.10637](https://arxiv.org/abs/2405.10637) · Liu, Y., et al. (2025). "KV Cache Compression for Inference Efficiency in LLMs: A Review." [arXiv:2508.06297](https://arxiv.org/abs/2508.06297) · TurboQuant (Zandieh, Daliri, Hadian & Mirrokni; _ICLR 2026_; [arXiv:2504.19874](https://arxiv.org/abs/2504.19874)) / PolarQuant (_AISTATS 2026_).

**Alignment + moats:** Bai, Y., et al. (2022). "Constitutional AI." [arXiv:2212.08073](https://arxiv.org/abs/2212.08073) · Greenblatt, R., et al. (2024). "Alignment Faking in Large Language Models." [arXiv:2412.14093](https://arxiv.org/abs/2412.14093) · a16z (2019). "The Empty Promise of Data Moats" · Argyris, C., & Schön, D. A. (1978). _Organizational Learning._ Addison-Wesley.

**In-series companions:** [_Sovereign In-Distribution Imatrix Calibration_](../../part-iv-the-evidence-what-worked/15-sovereign-imatrix-calibration/) (Chapter 15; L₁ sealed) · [_Sovereign Domain Pruning_](../../part-iv-the-evidence-what-worked/16-sovereign-domain-pruning/) (Chapter 16; L₃ sealed) · [_Sovereign CTI-NER_](../../part-iv-the-evidence-what-worked/14-sovereign-cti-ner/) + [_Corpus-Sovereign Self-Distillation_](../../part-iv-the-evidence-what-worked/18-corpus-sovereign-self-distillation/) (Chapter 18; the L₄ chain) · [_The Sovereign Triad_](../../part-i-the-architecture/1-the-sovereign-triad/) (Chapter 1; the Governor whose V2 verifies this loop) · [_Watcher KL-Drift Floor_](../../part-iv-the-evidence-what-worked/19-watcher-kl-drift-floor/) (Chapter 19; the Level-4 axis's classifier under training) · [_Sixteen Practices_](../5-sixteen-practices/) (Chapter 5, §5.34; the methodology-tier statement) · [_Stateless by Construction_](../../part-i-the-architecture/4-stateless-by-construction/) (Chapter 4; the context-discipline complement) · [_Sovereign Big-Model Compression_](../../part-iv-the-evidence-what-worked/17-sovereign-big-model-compression/) (Chapter 17; the L₁ and L₃ axes carried to 122B: a one-shot expert prune plus a sovereign-calibrated imatrix, cleared by a pre-registered served quality gate and now the deployed research brain).

### AI-assistance disclosure

Large language models were used as research tools in the preparation of this chapter: Claude Opus 4.7 (Anthropic); with a cross-platform peer-observation contribution from Claude Opus 4.7 (web instance). The model versions and roles named above keep the provenance of this chapter auditable. No AI system is listed as an author or credited as a contributor, in line with COPE and ICMJE guidance: an AI system cannot take responsibility for the work, cannot assert competing interests, and cannot enter a licence agreement. The author verified every claim in this chapter against the sealed artifacts and is solely accountable for it.

**Citation (preferred):** Kistner, J. (2026). _Sovereign Optimization Flywheel: A Multiplicative-Compound Five-Axis Architecture for Single-Operator AI Deployment on Consumer Hardware_ (v1.0.0). Chapter 8 in _The Sovereign Stack: Architecture, Discipline, and Evidence from One Desk_ (Record v1.1.0). Zenodo. [https://doi.org/10.5281/zenodo.22316161](https://doi.org/10.5281/zenodo.22316161). To cite all versions, use the concept DOI [10.5281/zenodo.22316158](https://doi.org/10.5281/zenodo.22316158), which always resolves to the latest record. Cited in-series by title.

**Funding and competing interests:** This record is independent and self-funded. The author's company, OSINTelligence LLC, develops and sells products built on the systems described here.

**License:** CC BY 4.0 (text). All referenced code artifacts are MIT licensed unless otherwise noted.

**Corresponding author:** Jamey Kistner, [jamey.kistner@osintelligence.io](mailto:jamey.kistner@osintelligence.io), OSINTelligence LLC (Columbus, OH).

***

_The Sovereign Stack · Sovereign Optimization Flywheel · Chapter 8 · Part II · v1.0.0 · License CC BY 4.0 · © Jamey Kistner, OSINTelligence LLC_
