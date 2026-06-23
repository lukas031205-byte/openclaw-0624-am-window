# 0624-AM Key Findings (Domain direct fetch)

## MacAgentBench (2606.22557) — 🔥 T1
- **Title**: Benchmarking AI Agents on Real-World macOS Desktop
- **Best config**: Claude Opus 4.6 on **OpenClaw**, **73.7% Pass@1**
- **Key quote**: "this advantage is primarily driven by the **skill library** rather than by framework design"
- 676 tasks, 25 applications, ~60% GUI+CLI
- External validation: skill library is the moat
- GitHub: JetAstra/MacAgentBench (43⭐)

## Malicious Agent Skills (2606.23416) — 🔥 T1 Security
- **Title**: Detecting Malicious Agent Skills in the Wild using Attention
- **Problem**: Skill marketplaces are a new supply-chain attack surface for agentic systems
- **Solution**: Locate-and-Judge — lightweight locator (attention-based span scoring) + judge
- **Results**: Order-of-magnitude cost reduction vs direct LLM scanning
- **Live finding**: Dozens of malicious skills found, including some evading SkillSpector and Cisco
- **Subject**: cs.CR (Cryptography and Security)
- **Note**: Paper-only, no GitHub yet

## SkillOpt Stars
- Last known: 8864⭐ (0623 16:08 CST)
- GitHub: yoheinakajima/skillopt
- Status: Verification pending (GitHub API failed)
