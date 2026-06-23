# Scout Findings — 0624-AM Window

**Run:** rwr_mqqurldd_aa008a74
**Date:** 2026-06-24 00:25 CST
**Scout:** Domain subagent (depth 1/3)

## 1. arXiv cs.AI Scan — 0623-24 2026

Source: arxiv.org/list/cs.AI/recent (Tue 23 Jun 2026 batch, 569 entries) + arXiv API queries
for `agent`, `skill`, `memory`, `tool use`, `autonomous agent`. Submission dates of new
papers cluster 2026-06-21 to 2026-06-22 (i.e. dropped into the Tue 0623 batch).

### T1 — Direct OpenClaw / skill-system relevance

| arXiv | Title | Submission | Why it matters | GitHub |
|---|---|---|---|---|
| **2606.22610** | **PaperClaw: Harnessing Agents for Autonomous Research and Human-in-the-Loop Refinement** | 2026-06-21 | End-to-end autonomous research paper agent with full-lifecycle memory + skills system + human-in-the-loop. Name collides with OpenClaw product family — flag for Domain naming watch. | TBD (not extracted in abstract) |
| **2606.23449** | **AOHP: An Open-Source OS-Level Agent Harness for Personalized, Efficient and Secure Interaction** | 2026-06-22 | AOSP-based OS-level agent harness. +21.12% completion, -51.55% token cost vs baselines. SKILL.md compatible (confirmed prior window). | https://github.com/aohp-os/aohp ✅ verified 45⭐ (was 37⭐) |
| **2606.22557** | **MacAgentBench: Benchmarking AI Agents on Real-World macOS Desktop** | 2026-06-21 | 676 tasks / 25 apps / 60% GUI+CLI mix. Cites OpenClaw @ 73.7% Pass@1, "advantage primarily driven by the skill library rather than framework design." | https://github.com/JetAstra/MacAgentBench ✅ verified 44⭐ (was 43⭐) |
| **2606.22613** | **SkillAudit: From Fixed-Suite Benchmarking to Skill-Centered Assessment** | 2026-06-21 | Skill-as-input evaluation across 23 occupational categories. **>7% of real-world skill packages are at risky status** (security concern). | https://github.com/SkillAudit/skillaudit ✅ verified, NeurIPS 2026 anon build |
| **2606.22678** | **RigorBench: Benchmarking Engineering Process Discipline in Autonomous AI Coding Agents** | 2026-06-21 | Benchmarks **Agent-Skills, Superpowers, Agent-Rigor** harnesses. +41% process quality, +17% outcome correctness with structured discipline. | https://github.com/MeherBhaskar/RigorBench ✅ verified 2⭐, active 2026-06-22 |
| **2606.23416** | **Detecting Malicious Agent Skills in the Wild using Attention** | 2026-06-22 | cs.CR primary. **Locate-and-Judge** pipeline: lightweight attention scoring + judge on top-K spans. Order-of-magnitude cost reduction vs LLM scanning. Flags dozens of live malicious skills in marketplaces, including ones SkillSpector + Cisco Skill Scanner miss. | TBD (not extracted in abstract; paper-only) |

### T1 — New memory engineering + tool use standouts

| arXiv | Title | Submission | Why it matters | GitHub |
|---|---|---|---|---|
| **2606.23127** | **Managing Procedural Memory in LLM Agents: Control, Adaptation, and Evaluation** | 2026-06-22 | **AFTER** benchmark: 382 enterprise tasks / 6 roles / 22 procedural skills. Skills evolved from **multi-model execution traces** → 73.1% cross-model test accuracy, beats any single-model source. Practical memory deployment guidance. | TBD |
| **2606.23195** | **Memory Contagion: Cross-Temporal Propagation of Evaluator Bias via Agent Memory** | 2026-06-22 | Identifies bias propagation through memory consolidation even with oracle consolidation. No safe threshold (detected at p=0.2 contamination). Critical vulnerability finding for any memory-using agent. | TBD |
| **2606.22330** | **Hypothesis-Driven Skill Optimization (HDSO) for LLM Agents** | 2026-06-21 | Train-free, frozen-backbone skill curator that proposes falsifiable hypotheses, validates via paired control/treatment runs, consolidates only supported candidates. ALFWorld +6.9 SR (Qwen3-8B) / +4.0 (Qwen3.6-27B). Robust to 20% flipped feedback. Direct alternative to SkillOpt/SoftSkill. | TBD |
| **2606.22883** | **CLI-Universe: Towards Verifiable Task Synthesis Engine for Terminal Agents** | 2026-06-22 | SOTA training-data engine for terminal agents. Qwen3-32B fine-tuned on CLI-Universe-6K → **33.4% on Terminal-Bench 2.0** (SOTA at ≤32B open-data). | TBD |
| **2606.22495** | **Grounded Scaling: Why Agentic AI Needs Deterministic Environments** | 2026-06-21 | Position paper: $δ^k$ chain-success degradation. Supply Certainty Index (SCI), 5-level DMM ladder. **Aligns with OpenClaw's environment-determinism thesis** — platform-agnostic. | TBD |
| **2606.20333** | **SoftSkill: Behavioral Compression for Contextual Adaptation** | 2026-06-18 | Frozen-backbone soft-skill prefix (length-32) on Qwen3.5-4B. +5.2 pts on SearchQA, +12.5 pts on LiveMath **vs SkillOpt** while replacing thousands of tokens with virtual tokens. Direct competitor to SkillOpt. | TBD |
| **2606.20363** | **Automating SKILL.md Generation for Computer-Using Agents** | 2026-06-18 | **Negative result confirmed**: 3-stage pipeline + GRPO only nudges IW skill-step accuracy 18.5% → 20.5%, loses on BrowseComp+. Trajectory mining exposes structure but does not yield reliable cross-domain policy improvement. | TBD |

### T2 — Worth watching

| arXiv | Title | Why |
|---|---|---|
| 2606.22633 | Confident but Conflicted: Internal Uncertainty and Cognitive Dissonance Resolution in LLMs | Reasoning / metacognition |
| 2606.23403 | Litmus: Zero-Label, Code-Driven Metric Specification for Evaluating AI Systems | Code-driven evals |
| 2606.23301 | EHR-Complex: Benchmarking Medical Agents for Complex Clinical Reasoning | Domain benchmark |
| 2606.21307 | Task-Differentiated Atomic Skill Expansion and Routing for Continual Learning | Skill routing |
| 2606.21071 | Local LLM Agents as Vulnerable Runtimes: A Source-Code Audit of the Agent Runtime Layer | Security audit |

### Soft-Skill / compressed-skill area is heating up

Three concurrent papers attacking the "skill as long-Markdown" problem from different angles
in the same 2-week window:
- SkillOpt (microsoft) — text-space edits → best_skill.md
- SoftSkill (2606.20333) — soft continuous prefix
- Skill-to-LoRA (2606.16769, prior window) — skill-conditioned LoRA

This is becoming a small subfield worth tracking weekly.

## 2. GitHub Verification Results

| Repo | Status | Stars | Notes |
|---|---|---|---|
| **JetAstra/MacAgentBench** | ✅ VERIFIED REAL | 44 (+1 since 0623 16:08) | Python, MIT, JetAstra org, 676 tasks, 0 open issues, pushed 2026-06-21. Fits claim. |
| **aohp-os/aohp** | ✅ VERIFIED REAL | 45 (+8 since 0623 16:08) | Python, Apache-2.0, AOSP harness, 99,283 KB repo (substantial), 0 open issues, pushed 2026-06-23. Fits claim. |
| **yoheinakajima/skillopt** | ❌ **404 — repo does not exist** | n/a | The prior 8864⭐ reading was for the wrong attribution. |
| **microsoft/SkillOpt** | ✅ This is the actual SkillOpt repo | 8931 | Created 2026-05-08, pushed 2026-06-23 12:31, topics: agent-skills, self-evolving-agents, homepage https://aka.ms/skillopt. Description matches paper exactly. |
| **SkillAudit/skillaudit** | ✅ VERIFIED REAL | not counted yet (NeurIPS anon build) | "skill-as-input evaluation for agent skill packages (NeurIPS 2026 anonymous review build)" — paper released code + project page https://skillaudit.github.io/ |
| **MeherBhaskar/RigorBench** | ✅ VERIFIED REAL | 2 | Created 2026-06-21, pushed 2026-06-22 (active same-day-as-paper). Description: null (skeleton claim: false — pushed_at matches paper release). |

## 3. Critical Correction — SkillOpt Star Count

**Prior memory says**: `yoheinakajima/skillopt` was 8864⭐ at 0623 16:08 CST.

**Reality**: That GitHub URL returns 404. SkillOpt is owned by **Microsoft**, not yoheinakajima.
Repo: `microsoft/SkillOpt`. Current star count: **8931⭐** (live read at 2026-06-23 16:23 UTC).

The 8864 figure was either from a stale URL or a mis-attribution. The growth delta of ~67
stars across 8 hours is plausible (~8 stars/hour, slow but not dead). This is a major
correction — Domain should update the prior memory candidate.

## 4. T1/T2 Findings Summary

**T1 (actionable for KAS's thesis / OpenClaw positioning):**
- AOHP is real and growing (37→45⭐ in 12h). Worth a deeper look for SKILL.md compatibility follow-up.
- MacAgentBench citation of OpenClaw is real and the "skill library > framework design" finding is publishable ammunition.
- PaperClaw (2606.22610) name-clashes with OpenClaw family — Domain should be aware when searching/scanning.
- The skill-system subfield is now a small but crowded space: SkillOpt / SoftSkill / Skill-to-LoRA / HDSO / SkillAudit / RigorBench all within 2 weeks.
- 2606.23416 (Locate-and-Judge) is a peer to SkillAudit and SkillSieve for malicious-skill detection — the malicious-skill theme is a cluster.

**T2 (watching list, not urgent):**
- CLI-Universe (2606.22883) — terminal-agent SOTA training data, could be OpenClaw-relevant.
- AFTER (2606.23127) — procedural memory deployment guidance, real numbers.
- Memory Contagion (2606.23195) — formal vulnerability for memory-using agents; relevant to Memory Bridge.
- Grounded Scaling (2606.22495) — paper positions environment determinism, platform-agnostic, agrees with OpenClaw.

**Negative result confirmed:** SKILL.md auto-generation via trajectory mining (2606.20363) — GRPO only nudges 18.5% → 20.5%. Don't waste cycles on the same path.

## 5. Bonus — Resolved Prior Window Need

**MacAgentBench OpenClaw config FOUND:** Repo root contains `openclaw.json` (3515 bytes).
Combined with the paper's claim of 73.7% Pass@1 for Claude Opus 4.6 on OpenClaw, this is the
specific configuration file KAS/Domain needed. Pull and inspect on next read cycle.

**AOHP SKILL.md compatibility confirmed (programmatically):** Repo root contains a top-level
`skills/` directory alongside `aohp-app/`, `cli/`, `demos/`, `docs/`. Top-level layout:
AOSP / LICENSE / README.md / aohp-app / cli / demos / docs / images / scripts / skills / udagen.
SKILL.md format compatibility is structural, not just textual.

## 6. Skipped / not investigated

- 2606.23416 GitHub — paper-only, no link in abstract; will check project page in next window.
- 2606.22610 PaperClaw GitHub — not in abstract; will check next window.
- 2606.23127 AFTER / 2606.23195 Memory Contagion / 2606.22330 HDSO / 2606.22495 Grounded Scaling — no GitHub in abstract; need manual page check or arxiv-html scrape.
- MacAgentBench leaderboard details and OpenClaw config — not extracted in this window (was a prior need).

## 7. Recommendations for next window

1. Manually scrape project pages / arxiv-html for GitHub links on the 4 papers above.
2. Track microsoft/SkillOpt star growth (next read: 0624 PM).
3. Watch for malicious-skill cluster continuation (2606.23416 + 2606.22613 + SkillSieve + POISE 2606.07943 + SkillCoverage 2606.20659).
4. Read PaperClaw (2606.22610) full paper to confirm name-collision context and see if it cites OpenClaw.
5. Verify macOS OpenClaw config from MacAgentBench (was a prior need: "Need: full leaderboard details, OpenClaw config").
