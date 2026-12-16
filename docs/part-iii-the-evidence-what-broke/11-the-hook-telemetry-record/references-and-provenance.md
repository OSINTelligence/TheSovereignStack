# References & provenance

_Part of_ [_Chapter 11 · The Hook Telemetry Record_](./)_. The short version:_ [_the quick version_](the-quick-version.md)_._

### References & provenance

**Companion papers (this series):** [_The Sovereign Triad: An Architectural Ethics for Self-Improving AI Systems_](../../part-i-the-architecture/1-the-sovereign-triad/) (Chapter 1; the FC-1/FC-2/FC-3 allocation this record's blocks substantiate) · [_Stateless by Construction_](../../part-i-the-architecture/4-stateless-by-construction/) (Chapter 4; the on-disk-state and grounding-gate discipline the hooks enforce) · [_The Drift Taxonomy_](../9-the-drift-taxonomy/) (Chapter 9; the failure classes the gates were built to catch) · [_The Public Case Record_](../12-the-public-case-record/) (Chapter 12; the external-evidence counterpart, the same claim measured on other organizations' systems).

**Data:** 66 daily JSONL files, `~/.claude/hook-state/telemetry/`, 2026-05-11 → 2026-07-15 (64 with data). Instrument: the log\_fire() helper in `_telemetry.py` (wired 2026-05-03; session-id and observational-mode enrichment 2026-05-08). Aggregated verbatim; every figure in this report is a direct count, none estimated.

**Supersedes:** _Hook Telemetry: Preliminary Research_ (OSINTelligence LLC, 2026-05-08), which described the instrument at wiring time before a data window existed. Reproduced verbatim as [Appendix H](../../appendices/appendix-h-hook-telemetry-preliminary-research-may-2026-the-predecessor-to-chapter-11.md).

### AI-assistance disclosure

Claude (Anthropic) was used as a research tool in the preparation of this chapter, assisting with drafting, structuring and successive revision. The specific model versions were not recorded at the time of authorship and so are not named here. No AI system is listed as an author or credited as a contributor, in line with COPE and ICMJE guidance: an AI system cannot take responsibility for the work, cannot assert competing interests, and cannot enter a licence agreement. The author verified every claim in this chapter against the sealed artifacts and is solely accountable for it.

**Citation (preferred):** Kistner, J. (2026). _The Hook Telemetry Record: Sixty-Four Days of Deterministic AI Governance in Production_ (v1.0.0). Chapter 11 in _The Sovereign Stack: Architecture, Discipline, and Evidence from One Desk_ (Record v1.1.0). Zenodo. [https://doi.org/10.5281/zenodo.22316161](https://doi.org/10.5281/zenodo.22316161). To cite all versions, use the concept DOI [10.5281/zenodo.22316158](https://doi.org/10.5281/zenodo.22316158), which always resolves to the latest record.

**Funding and competing interests:** This record is independent and self-funded. The author's company, OSINTelligence LLC, develops and sells products built on the systems described here.

**License:** CC BY 4.0 (text). All referenced code artifacts are MIT licensed unless otherwise noted.

**Corresponding author:** Jamey Kistner, [jamey.kistner@osintelligence.io](mailto:jamey.kistner@osintelligence.io), OSINTelligence LLC (Columbus, OH).

***

_The Sovereign Stack · The Hook Telemetry Record · Chapter 11 · Part III · v1.0.0 · License CC BY 4.0 · © Jamey Kistner, OSINTelligence LLC_
