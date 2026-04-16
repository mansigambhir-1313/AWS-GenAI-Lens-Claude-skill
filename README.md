# AWS Well-Architected — Generative AI Lens (Claude Code Skill)

A Claude Code skill built from the complete **AWS Well-Architected Generative AI Lens** (261-page official AWS PDF). Claude auto-invokes this skill whenever you ask about designing, reviewing, or operating generative AI workloads on AWS — covering Responsible AI, foundation model lifecycle, agentic AI patterns, Bedrock/SageMaker architecture, and the reference multi-tenant GenAI platform.

---

## What's inside

- `SKILL.md` — the skill definition Claude reads (structured index + "when to use" + key patterns)
- `references/aws-genai-lens.md` — the full 261-page Gen AI Lens as a single navigable markdown document (~580 KB)
- `references/index.md` — table of contents

### Topics covered

- **Responsible AI principles** — Fairness, Explainability, Privacy & Security, Safety, Controllability, Veracity & Robustness, Governance, Transparency
- **Generative AI Lifecycle stages** — Scoping, Model Selection, Customization, Development, Deployment, Continuous Improvement
- **Six pillars applied to GenAI** — Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability (with GenAI-specific guidance per pillar)
- **Workload patterns** — LLM-augmented workflows, autonomous agents, hybrids
- **Reference scenarios** — multi-tenant GenAI platform, autonomous call center, generative BI, code transformation, knowledge-worker co-pilots (RAG), GenAI-assisted incident response
- **Amazon Bedrock** — guardrails, knowledge bases, agents, model invocation logging, tagging, usage reporting
- **Data architecture for GenAI** — data strategy, integration, metadata criticality, RAG/fine-tuning source-of-truth management

---

## Install (one-time, per teammate)

**Prerequisite:** [Claude Code](https://docs.claude.com/claude-code) installed.

```bash
cd ~/.claude/skills
git clone https://github.com/mansigambhir-1313/AWS-GenAI-Lens-Claude-skill.git aws-lens-genai
```

Restart Claude Code. The skill auto-loads.

### Verify

```
# In Claude Code, ask:
"Review this architecture against the AWS Gen AI Lens — am I applying Responsible AI?"
```

Claude should cite principles, lifecycle stages, and Bedrock-specific guidance from the lens.

---

## Day-to-day usage

Claude auto-invokes this skill for GenAI architecture questions. Example prompts:

- **Architecture review** — *"Review this Bedrock multi-tenant design against the Gen AI Lens."*
- **Responsible AI** — *"Which Responsible AI principles am I missing from my agent's design?"*
- **Model selection** — *"Help me pick between Claude Sonnet / Llama / Titan for this workload per the Lens's model selection guidance."*
- **Guardrails** — *"What Bedrock guardrails should I configure for a customer-facing chatbot? Cite the Lens."*
- **Cost & quota** — *"How does the Lens recommend handling per-tenant cost attribution and quota isolation?"*
- **RAG architecture** — *"Our RAG pipeline has consistency issues across sources — what's the Lens's data-strategy guidance?"*
- **Pillar trade-offs** — *"Balance reliability and cost for a bursty agentic-AI workload per the Lens."*
- **Reference scenarios** — *"Walk me through the multi-tenant GenAI platform reference scenario from the Lens."*

Skip this skill for non-GenAI or pure-infra questions — pair it with the main [AWS Well-Architected skill](https://github.com/mansigambhir-1313/Well-Architected-Claude-skill-) for broader architecture review.

---

## Keeping it fresh

AWS refreshes the Gen AI Lens periodically. To update:

```bash
# maintainer, occasionally
curl -sSL "https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/generative-ai-lens.pdf" \
  -o /tmp/aws-genai-lens.pdf
skill-seekers create /tmp/aws-genai-lens.pdf --name aws-lens-genai -p comprehensive
# then copy SKILL.md + references/ here, commit, push
```

Teammates: `git pull` in their `~/.claude/skills/aws-lens-genai/`.

---

## For team leads — governance tips

1. **Pair with the main WA skill** — use this Lens for GenAI-specific questions and the main [Well-Architected-Claude-skill](https://github.com/mansigambhir-1313/Well-Architected-Claude-skill-) for general architecture.
2. **Cite best-practice IDs in RFCs** — the Lens uses standard IDs that reviewers can look up.
3. **Gate GenAI design reviews** — require that any new GenAI workload design be reviewed by Claude against this Lens before architecture sign-off.
4. **Build internal case studies** — when Claude flags a gap during review, capture it in your internal patterns doc.

---

## How this skill was built

Using [Skill Seekers](https://skillseekersweb.com/) end-to-end:

1. `curl` — fetched the complete 261-page Gen AI Lens PDF from `docs.aws.amazon.com`
2. `skill-seekers create <pdf> -p comprehensive` — PDF parsing + synthesis + local Claude Code enhancement (LOCAL mode, no API key needed)
3. `skill-seekers package --target claude` — ZIP for the Claude Skills format
4. `skill-seekers install-agent --agent claude` — install-ready skill directory

No hand-edited `SKILL.md`. Fully reproducible.

---

## License & credits

- Source content © Amazon Web Services, licensed under AWS's documentation terms. This skill indexes and references AWS's public Generative AI Lens documentation; it does not republish the PDF verbatim beyond fair use for on-device reference.
- Skill tooling: [Skill Seekers](https://github.com/yusufkaraaslan/Skill_Seekers)
- Maintainer: [@mansigambhir-1313](https://github.com/mansigambhir-1313)
