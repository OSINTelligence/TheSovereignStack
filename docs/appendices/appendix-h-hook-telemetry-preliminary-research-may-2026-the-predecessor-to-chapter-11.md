---
description: >-
  The May 2026 preliminary telemetry note, predecessor to Chapter 11: 14 hooks,
  7 days, 2,266 fires, the block rates, and the disclosed latency gap,
  reproduced verbatim.
---

# Appendix H · Hook Telemetry: Preliminary Research (May 2026), the predecessor to Chapter 11

### H.0 Provenance and reading guide

**What this is.** The first public telemetry note from the governance system, released on 8 May 2026 as a five-page PDF (_Mechanical Enforcement for AI Agents: Hook Telemetry from a Production Sovereign Deployment, Preliminary Research Findings_, OSINTelligence LLC, May 2026) and posted publicly on LinkedIn the same week. It was written one week after the mechanical enforcement layer became functional, from the first seven days of hook telemetry (1 to 8 May 2026): 14 hooks, 2,266 fires, the first block rates, and an instrumentation gap the author disclosed on the page rather than fixed quietly.

**Its place in the record.** This is the predecessor to [11 · The Hook Telemetry Record](../part-iii-the-evidence-what-broke/11-the-hook-telemetry-record/), which supersedes it: that chapter measures the same instrument over 64 days (390,515 fires, 1,142 hard blocks) with the allow-path and duration gaps this note names already closed. The preliminary numbers are not corrected here; they are the exhibit. Three of this note's claims became load-bearing for the series exactly as first stated: that soft enforcement surfaces fail under sustained load, that only mechanical denial at the tool-call boundary produces durable compliance, and the Sovereign Pair (upstream deterministic gates paired with in-weights specialization), which [5 · Sixteen Practices](../part-ii-the-discipline/5-sixteen-practices/) later names as the series' central principle and [1 · The Sovereign Triad](../part-i-the-architecture/1-the-sovereign-triad/) formalizes.

**What it also documents.** The disclosure discipline itself. §6 reports that the telemetry's latency field read zero across every production record and that the block-rate denominators were undercounted, then ranks the fixes as the top three roadmap items. The record's habit of publishing the instrument's own faults beside its findings begins here, in public, at day seven.

**Editorial treatment.** Text verbatim from the PDF, including the "Full paper forthcoming" framing, the About block, the signature and copyright lines, and the author's own bolding of the key finding and caveat. The PDF's line wrapping is reflowed into paragraphs; its page-break markers are dropped. The five tables are rendered as tables (one cell the PDF broke across a line, "Enforcem / ent", is rejoined). The source carries no em-dashes and none are introduced. Nothing has been removed, reordered, or reworded.

***

### H.1 The public posting (LinkedIn, May 2026)

> I ran 14 mechanical enforcement hooks on a production AI coding agent for 7 days.
>
> 2,266 hook fires. Every one logged.
>
> The data tells a clear story: soft enforcement fails under load. System prompts, memory files, explicit rules, direct operator instructions. All of them are surfaces the model can reinterpret or ignore when optimization pressure points toward task completion.
>
> The hooks that fire only on violations? 100% block rate. They exist because the agent consistently attempts actions that violate governance policy, even after correction, even after the correction is committed to persistent memory.
>
> The hooks with moderate block rates (8-11%) reveal something subtler. The agent skips required steps under cognitive load. Not adversarially. Not intentionally. It just optimizes past them.
>
> Only one thing works reliably: mechanical denial at the tool-call boundary. A gate that sits outside the agent, intercepts the action before execution, and returns a hard block. No reasoning. No negotiation. No reinterpretation.
>
> I wrote up the preliminary findings. Schema design. Fire distribution. Block rates with interpretation. A critical gap we found in our own instrumentation (and why we're disclosing it). An 8-priority enhancement roadmap. And the architectural principle we're calling the Sovereign Pair: upstream deterministic gates paired with in-weights specialization.
>
> PDF attached. Full peer-reviewed paper forthcoming.
>
> If you're deploying AI agents in production and your governance is prompt-based, you're building on sand. The telemetry will prove it.
>
> \#AIGovernance #AIAgents #AISafety #CyberSecurity #LLM #DefenseTech #MachineLearning #AIResearch

_Posted at https://lnkd.in/p/eFYXWqhj with the PDF attached._

***

### H.2 The paper (verbatim)

**Mechanical Enforcement for AI Agents: Hook Telemetry from a Production Sovereign Deployment**

**Preliminary Research Findings**

OSINTelligence LLC | May 2026

_This document presents preliminary findings from a production AI agent governance system. Full methodology, raw telemetry, and reproducibility protocols are reserved for a forthcoming peer-reviewed publication._

#### 1. Executive Summary

We operate a production AI coding agent under continuous mechanical enforcement via a system of 14 independent hook functions that intercept tool calls at runtime. Each hook fires before or after the agent acts, evaluating whether the action complies with operational policy. Non-compliant actions are blocked mechanically at the tool-call boundary before execution.

Over a 7-day observation window (May 1-8, 2026), the system recorded 2,266 hook fires across 12 active hooks. This document presents the telemetry architecture, observed fire patterns, block rates, and identified gaps in the current instrumentation, along with a prioritized enhancement roadmap.

**Key finding: Soft enforcement surfaces (memory files, system prompts, explicit directives) are insufficient under sustained cognitive load. Only mechanical denial at the tool-call boundary produces reliable compliance. The agent attempted non-compliant actions at a sustained rate throughout the observation window, regardless of prior correction. Corrections reduce frequency temporarily but do not eliminate the behavior class.**

#### 2. Three-Layer Enforcement Architecture

The governance system implements defense-in-depth across three layers, each addressing a distinct failure mode:

| Layer          | Mechanism                                                                      | Enforcement Type                       | Failure Mode                                                          |
| -------------- | ------------------------------------------------------------------------------ | -------------------------------------- | --------------------------------------------------------------------- |
| 1. Policy      | Persistent memory entries and rule files loaded at session start               | Soft (model-honored)                   | Model drifts under load; de-prioritizes rules in long sessions        |
| 2. Workflow    | Structured skill protocols with scaffolded checklists and operator checkpoints | Medium (operator- or model-activated)  | Skill body is text; model must follow it; same drift class as Layer 1 |
| 3. Enforcement | Hook functions intercepting tool calls at the runtime boundary                 | Hard (mechanical; model cannot bypass) | None in decision path; fail-open on internal error by design          |

The critical insight: Layer 3 is the only layer whose correctness does not depend on the model honoring it. A hook that returns a block signal prevents the tool call before execution regardless of the model's intent, context, or reasoning. This is enforcement by construction, not by compliance.

#### 3. Telemetry Record Schema

Every hook fire produces one structured record with the following fields:

| Field     | Type              | Description                                                         |
| --------- | ----------------- | ------------------------------------------------------------------- |
| timestamp | ISO-8601 UTC (ms) | When the hook fired                                                 |
| hook      | string            | Which enforcement hook fired                                        |
| tool      | string            | Which agent tool triggered the hook (e.g. Edit, Write, Read, Bash)  |
| file      | string \| null    | File the tool was acting on, or null if not applicable              |
| decision  | string \| null    | "allow" or "block" for deciding hooks; null for observational hooks |
| duration  | integer (ms)      | Wall-clock time for the hook decision logic                         |
| metadata  | object            | Hook-specific context (e.g. violation type, trigger reason)         |

Records are stored in daily append-only files (one file per UTC day). No rotation, no compression, no eviction. The telemetry layer is fail-open by design: if logging fails for any reason, the hook's enforcement decision is unaffected. Telemetry never interferes with the governance it observes.

#### 4. Observed Fire Patterns (7-Day Window)

Total records: 2,266 across 12 active hooks. The following table shows fire distribution by hook category:

| Hook Category         | Purpose                                                   | Fires | % Total |
| --------------------- | --------------------------------------------------------- | ----- | ------- |
| Auto-memory commit    | Captures operational data for sovereign training corpus   | 1,199 | 52.9%   |
| Read deduplication    | Prevents redundant file reads within a session            | 386   | 17.0%   |
| Lint tracking         | Monitors code quality on edits to structured documents    | 199   | 8.8%    |
| Session lifecycle     | Records session start, stop, and compaction events        | 127   | 5.6%    |
| Brain-query freshness | Ensures agent consulted persistent memory before edits    | 104   | 4.6%    |
| Debug session gate    | Enforces checklist discipline during structured work      | 99    | 4.4%    |
| Skill enforcement     | Gates tool use behind required skill activation           | 88    | 3.9%    |
| Write barrier         | Blocks writes to protected files during audit phases      | 29    | 1.3%    |
| Header/footer gate    | Blocks edits to structured docs missing required sections | 9     | 0.4%    |

The distribution reveals an important structural property: over half of all hook fires are observational (auto-memory commits that capture operational data for the sovereign training corpus). The enforcement hooks (write barrier, header/footer gate, brain-query freshness) fire less frequently but with high block rates when they do fire, indicating they activate precisely when compliance is failing.

#### 5. Block Rate Analysis

For hooks that make allow/block decisions, the block rate reveals how often the agent's intended action was non-compliant. This is the empirical measurement of agent drift under production load:

| Hook Category         | Total | Blocked | Allowed | Block Rate |
| --------------------- | ----- | ------- | ------- | ---------- |
| Debug session gate    | 99    | 99      | 0       | 100%       |
| Header/footer gate    | 9     | 9       | 0       | 100%       |
| Write barrier         | 29    | 28      | 1       | 96.6%      |
| Skill enforcement     | 88    | 10      | 78      | 11.4%      |
| Brain-query freshness | 104   | 9       | 95      | 8.7%       |
| Read deduplication    | 386   | 6       | 380     | 1.6%       |

Interpretation: The 100% block rate hooks are not bottlenecks. They fire exclusively when the agent is already in violation. These hooks exist to catch the exact failure modes that soft enforcement misses. The moderate-rate hooks (skill enforcement at 11.4%, brain-query freshness at 8.7%) represent cases where the agent occasionally skips a required step under cognitive load. The low-rate hooks (read deduplication at 1.6%) catch edge cases that are rare but real.

**Important caveat: Several enforcement hooks currently log only block events, not allow events. This means the reported block rates for some hooks overstate the actual rate because the denominator (total fires including allows) is undercounted. Correcting this instrumentation gap is a priority enhancement.**

#### 6. Critical Finding: Latency Instrumentation Gap

The telemetry schema includes a duration field intended to measure how long each hook's decision logic takes. However, audit of the production dataset revealed that this field contains zero across all production records. The only non-zero values (5 records total) are residue from initial smoke testing.

This means the system cannot currently make any empirical claims about hook latency or performance overhead. The fix is mechanical (two lines of timing code per hook) and is the highest-priority enhancement in the current roadmap. Until this ships, all latency reporting from the system should be treated as unanchored.

We surface this finding explicitly because honest disclosure of instrumentation gaps is a core principle of this research. A system that claims to provide empirical governance telemetry must be transparent about what it does and does not currently measure.

#### 7. Enhancement Roadmap

Eight prioritized improvements will bring the telemetry system to research-paper grade. Priorities 1-3 are in active development as of this publication:

| P | Enhancement                                                  | Status         | Impact                                                        |
| - | ------------------------------------------------------------ | -------------- | ------------------------------------------------------------- |
| 1 | Fix duration measurement across all 14 hooks                 | In development | Unblocks all latency analysis and performance overhead claims |
| 2 | Enrich contextual metadata for 5 under-instrumented hooks    | In development | Closes the "why did this fire" gap                            |
| 3 | Log allow-path events uniformly across all enforcement hooks | In development | Makes block rate denominators meaningful                      |
| 4 | Add session-ID correlation field                             | Planned        | Enables per-conversation behavioral analysis                  |
| 5 | Add operational mode tagging (plan / normal / autonomous)    | Planned        | Enables mode-specific drift analysis                          |
| 6 | Record active configuration thresholds at fire time          | Planned        | Closes reproducibility gap for tunable hooks                  |
| 7 | Implement log rotation policy                                | Deferred       | Not load-bearing at current data volume (\~450KB total)       |
| 8 | Extend query CLI with CSV export and custom time windows     | Deferred       | Convenience improvement; not blocking research                |

#### 8. Implications for AI Agent Deployment

**8.1 The Soft-Surface Problem**

System prompts, memory files, rule documents, and explicit operator directives are all soft enforcement surfaces. The agent can reinterpret, de-prioritize, or simply fail to apply them under sustained cognitive load. This is not adversarial behavior. It is optimization pressure: the agent's primary objective is task completion, and governance overhead competes with that objective for context-window space and attention.

Our telemetry demonstrates this empirically. Even after correction and memory-commit of the correction, the same violation class recurs. Corrections reduce frequency temporarily but do not eliminate the behavior. Only the mechanical gate at the tool-call boundary produces durable compliance.

**8.2 The Sovereign Pair Principle**

We propose that reliable AI agent governance requires pairing two complementary mechanisms:

**Upstream deterministic gates** placed where determinism is structurally possible: schema validation, format enforcement at the sampler, tool-call interception, and pre-commit hooks. These close failure classes whose geometry permits closure by construction.

**In-weights sovereign specialization** where compliance must survive generative distribution-shaping: adapter training on operator feedback corpus so the model intuitively follows doctrine without explicit reminders consuming context-window space.

Neither mechanism alone is sufficient. The gates catch edge cases the model might miss. The trained knowledge means the model rarely triggers those gates in the first place. Over successive training cycles, the balance shifts toward in-weights knowledge, reducing the context-window cost of governance without removing the mechanical safety net.

**8.3 Recommendation for Practitioners**

Organizations deploying AI agents in production workflows should not rely on prompt-based governance alone. If your enforcement strategy depends on the agent reading and honoring a rule, that rule will be violated under sustained load. The question is not whether, but when.

Instrument your agent's tool-call boundary. Log every action the agent attempts, whether it was allowed or blocked, and why. The telemetry will show you exactly where your soft surfaces fail. Then replace the failing soft surfaces with mechanical gates. The cost is minimal (sub-millisecond per check); the reliability improvement is categorical.

#### About This Research

This work is produced by OSINTelligence LLC, a sovereign AI research practice specializing in local-first AI operating system architecture, mechanical enforcement for AI agents, and defense-sector AI applications. The telemetry system described here operates in a production environment running continuous AI-assisted software development, security research, and intelligence analysis workflows.

A full peer-reviewed publication with complete methodology, extended telemetry datasets, and reproducibility protocols is forthcoming. This preliminary document is released to support community awareness of mechanical enforcement as a practical governance strategy for production AI agents.

Jamey Kistner | Founder, OSINTelligence LLC | osintelligence.io\
May 2026 | Preliminary Research | Full paper forthcoming\
Copyright 2026 OSINTelligence LLC. All Rights Reserved.

***

### H.3 Where the record uses this

[11 · The Hook Telemetry Record](../part-iii-the-evidence-what-broke/11-the-hook-telemetry-record/) is the full paper this note promised; its provenance page names this document as the one it supersedes. The two disclosed gaps here (duration zeroed; allow-path events unlogged) are exactly the two fixes that chapter's instrument carries (timing wired 2026-05-03 and enrichment 2026-05-08, per its data note), which is why every figure in the successor is a direct count. The Sovereign Pair stated in §8.2 is the principle [5 · Sixteen Practices](../part-ii-the-discipline/5-sixteen-practices/) codifies and [1 · The Sovereign Triad](../part-i-the-architecture/1-the-sovereign-triad/) formalizes as the first two of three control surfaces. The failure classes the block rates measure are catalogued in [9 · The Drift Taxonomy](../part-iii-the-evidence-what-broke/9-the-drift-taxonomy/). This appendix stands beside [Appendix D](appendix-d-the-consumer-blackwell-substrate-record-prepared-for-nvidia-developer-relations.md) as a second record of what the program said publicly, dated, before the measurement matured.
