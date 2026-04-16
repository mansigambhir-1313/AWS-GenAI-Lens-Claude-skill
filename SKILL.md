---
name: aws-lens-genai
description: Use when designing, reviewing, or improving generative AI workloads on AWS — covers the AWS Well-Architected Generative AI Lens, including Responsible AI, the GenAI lifecycle, data architecture, agentic AI patterns, Amazon Bedrock usage, and multi-tenant platform reference scenarios.
---

# AWS Well-Architected Generative AI Lens Skill

This skill is built from the **AWS Well-Architected Framework — Generative AI Lens** (Copyright © 2026 Amazon Web Services, Inc.), a 261-page official AWS guidance document for architects, ML engineers, and platform teams building production-grade generative AI workloads on AWS.

The Generative AI Lens extends the six-pillar AWS Well-Architected Framework (Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability) with principles, lifecycle stages, and reference architectures specific to foundation-model-based systems.

---

## 💡 When to Use This Skill

Use this skill when you need to:

- **Design a new GenAI workload on AWS** — foundation model selection, customization strategy, deployment topology, or end-to-end lifecycle decisions.
- **Review an existing GenAI system against AWS best practices** — applying Well-Architected pillars to a Bedrock/SageMaker/agentic workload.
- **Apply Responsible AI principles** — Fairness, Explainability, Privacy & Security, Safety, Controllability, Veracity & Robustness, Governance, Transparency.
- **Choose between workload patterns** — LLM-augmented workflows vs. autonomous agents vs. hybrids.
- **Build one of the canonical reference scenarios**, such as:
  - Multi-tenant generative AI platform (with gateway, per-tenant cost/quota controls)
  - Autonomous call center
  - Generative business intelligence
  - Code transformation with generative AI
  - SMB/DB knowledge-worker co-pilot (RAG over structured + unstructured data)
  - Generative-AI-assisted incident response
- **Plan data architecture for GenAI** — data strategy, integration, metadata criticality, and RAG/fine-tuning source-of-truth management.
- **Configure Amazon Bedrock features** — guardrails, knowledge bases, agents, model invocation logging, tagging, and usage reporting.
- **Optimize cost** — balance committed capacity (Provisioned Throughput) for development vs. On-Demand / Spot for bursty workloads; set up tenant-level usage reporting.
- **Establish evaluation & observability** — user feedback loops, functional performance metrics, and minimum performance thresholds for model task suites.

### Trigger phrases

"Well-Architected review for our Bedrock app", "How should I structure a multi-tenant LLM gateway on AWS?", "What does AWS recommend for agentic AI?", "Responsible AI checklist for generative AI", "RAG data architecture on AWS", "Cost controls for Bedrock".

---

## 🧭 Key Concepts

### The Generative AI Lifecycle (6 stages)

Drawn directly from the source PDF (pages 12–16):

1. **Scoping** — define the business problem, success criteria, and use-case fit for GenAI vs. traditional ML/rules.
2. **Model selection** — evaluate foundation models on capability, latency, cost, licensing, and region availability.
3. **Model customization** — prompt engineering → RAG → fine-tuning → continued pre-training (choose the least-invasive option that meets accuracy goals).
4. **Development and integration** — application code, tool use, orchestration, guardrails.
5. **Deployment** — environment strategy, quotas, provisioned vs. on-demand throughput, rollout.
6. **Continuous improvement** — feedback collection, evaluation, drift detection, retraining triggers.

### Responsible AI — 8 dimensions

The Lens frames Responsible AI as "aligning innovation with your mission" across:

| Dimension | What it covers |
|---|---|
| **Fairness** | Bias detection across demographic and contextual slices |
| **Explainability** | Ability to surface *why* a model produced an output |
| **Privacy & Security** | Data minimization, tenant isolation, PII handling |
| **Safety** | Preventing harmful or dangerous outputs |
| **Controllability** | Human-in-the-loop and override mechanisms |
| **Veracity & Robustness** | Factual accuracy and resilience to adversarial input |
| **Governance** | Policy, approvals, model/data lineage |
| **Transparency** | Disclosing AI use to end users |

### Agentic AI spectrum

The Lens defines three patterns (pages 21–24):

- **LLM-augmented workflows** — deterministic orchestration; the LLM fills discrete steps.
- **Autonomous agents** — the model plans and executes multi-step tasks using tools/APIs, reasoning over user requests and gathering information to complete them.
- **Hybrids** — deterministic skeleton with autonomous sub-tasks; the most common production choice.

### Data architecture pillars

- **Strategic imperatives** — treat data as the product; GenAI quality is data quality.
- **Implementation framework** — ingestion, indexing, retrieval, governance.
- **Key success factors** — metadata criticality, freshness, access control, evaluation datasets.

---

## ⚡ Quick Reference — Architecture Decisions

### Workload pattern selection

```
Deterministic steps, occasional LLM call        → LLM-augmented workflow
Multi-step reasoning, tool use, open-ended goal → Autonomous agent
Mix of both with guardrails on autonomy         → Hybrid (recommended default)
```

### Customization ladder (least → most invasive)

```
Prompt engineering  →  RAG  →  Fine-tuning  →  Continued pre-training
```

Stop at the first tier that meets your accuracy, latency, and cost targets.

### Throughput strategy

> "Use cost-effective committed capacity while development tasks use On-Demand or Spot Instances when appropriate. Use the usage reporting feature to provide [per-tenant visibility]." — *AWS GenAI Lens*

- **Production baseline** → Provisioned Throughput (committed capacity)
- **Development / spiky** → On-Demand
- **Batch / non-urgent** → Spot-style or batch inference

### Access control

> "This layered approach to access control reduces the [blast radius]... required for its specific function." — *AWS GenAI Lens*

Apply **least privilege per function**: the model, the agent tools, the retrieval layer, and the user session should each hold only the permissions they need.

---

## 📝 Code Examples

> **Source note:** The PDF's 578 extracted code blocks are largely text fragments (TOC entries, sentences split across lines) misdetected as code by the scraper. The authoritative, low-noise snippets are reproduced below. Treat anything under the raw per-language tallies in `references/` as OCR artifacts, not executable code.

### 1. Amazon Bedrock Guardrail configuration tag (JSON)

*From official docs — Quality 9.6/10. This controls tag-based guardrail routing on Bedrock.*

```json
{
  "amazon-bedrock-guardrailConfig": {
    "tagSuffix": "xyz"
  }
}
```

Use this object inside a Bedrock request tag or configuration profile to associate a request with a specific guardrail variant identified by `tagSuffix`.

### 2. Agentic AI pattern (conceptual, from Lens text)

*Source: PDF page ~21 — description of Bedrock Agents reasoning flow.*

```
Agent uses the reasoning of foundation models, APIs, and data
to break down user requests, gather relevant information,
and efficiently complete tasks.
```

Map this to Amazon Bedrock Agents: **FM (reason) → Action Groups (APIs) → Knowledge Bases (data) → response**.

### 3. Throughput cost pattern

*Source: PDF, cost-optimization section.*

```
Production workloads → Provisioned Throughput (committed capacity, predictable $/token)
Dev / experiments    → On-Demand (pay-per-use)
Batch pipelines      → Batch / Spot where supported
+ Enable Bedrock usage reporting per tenant/project tag
```

### 4. Observability loop (conceptual)

*Source: PDF, continuous-improvement section.*

```
Collect: user interactions, explicit user feedback, functional performance metrics
Aggregate: by tenant, by model, by task
Act on:   drift, regressions, cost anomalies, safety incidents
```

### 5. Evaluation gate before release

*Source: paraphrased from PDF evaluation guidance.*

```
Each model task requires:
  1. Well-understood minimum performance thresholds
  2. Clear requirements per task
  3. A suite of remediation actions when thresholds are breached
```

### 6. Layered access control (conceptual)

*Source: PDF security section.*

```
IAM role per: caller app, agent executor, tool (action group), retrieval index
Each role:    minimum permissions required for its specific function
Isolation:    per-tenant KMS keys, per-tenant S3 prefixes, per-tenant Bedrock tags
```

> ⚠️ **About the other "code" examples in the source PDF:** The scraper classified many prose fragments as `elixir`, `lua`, or `unknown` code (e.g., TOC dot-leader lines like `user feedback ......... 86`). These are **not code** — they are page-number references and sentence fragments. Ignore them as implementation examples.

---

## 🏛️ Reference Scenarios (from the Lens)

The PDF walks through six end-to-end scenarios. Use these as blueprints:

### 1. Multi-tenant generative AI platform (pages 25–38)
- **Gateway** in front of Bedrock for auth, rate limiting, routing, logging
- **Per-tenant isolation** via IAM, tags, KMS, quota
- **Cost controls** via committed capacity + usage reporting
- Includes best practices, trade-offs, security/compliance, validation/testing

### 2. Autonomous call center (pages 39–44)
- Real-time voice → transcription → LLM reasoning → action/tool calls → TTS
- Strong emphasis on safety, fallback to human agent, call recording/compliance

### 3. Generative business intelligence (pages 44–47)
- Natural-language → SQL → visualization
- Reference architecture over data warehouses with governed metadata

### 4. Code transformation with generative AI (pages 48–51)
- Legacy language → modern language migration
- Validation pipeline is mandatory; LLM output is untrusted until tests pass

### 5. SMB/DB knowledge-worker co-pilot (pages 51–66)
- **Most detailed data-architecture section** in the document
- Covers data strategy, integration approaches, data & metadata criticality
- RAG over semi-structured enterprise data

### 6. Generative-AI-assisted incident response (pages 67+)
- Summarization, correlation, and runbook-suggestion during on-call events
- Strict guardrails against autonomous remediation without approval

---

## 🗺️ Navigation — Reference Files

| File | Source type | Confidence | Contents |
|---|---|---|---|
| `references/aws-genai-lens.md` | PDF (official AWS doc) | Medium | Full 261-page extraction of the Generative AI Lens, page-by-page with section headers and embedded code-fragment markers. Use this for authoritative quotes and deep dives. |
| `references/index.md` | PDF index | Medium | Short navigational index with category, page count, and aggregate statistics. Use for quick orientation. |

**How to navigate `references/aws-genai-lens.md`:**
- Search for pillar names (`Fairness`, `Controllability`, etc.) to jump to Responsible AI sections.
- Search for scenario names (`Multi-tenant`, `Autonomous call center`, `knowledge worker`, `incident response`) for reference architectures.
- Search for `Table of Contents` (page 3) to get the full outline with page numbers.

---

## 🧑‍💻 Working with This Skill

### For beginners
1. Start with the Lens's **Definitions** and **Design principles** sections (pages 4–7).
2. Read the **Generative AI lifecycle** overview (pages 12–16) — it frames every later decision.
3. Skim the **Responsible AI** dimensions; these are *mandatory* checkpoints, not optional.

### For intermediate users (building a workload)
1. Pick the closest **reference scenario** from the six above and read its full sub-section.
2. Apply the **customization ladder** — start with prompting, only escalate if metrics demand it.
3. Stand up **usage reporting + evaluation + guardrails** from day one; retrofitting these is painful.

### For advanced users (reviewing a workload)
1. Run a **Well-Architected review** using the six pillars *plus* the GenAI-specific additions:
   - Op Ex: model/data lineage, prompt versioning, evaluation CI
   - Security: prompt injection, PII leakage, tenant isolation, guardrails
   - Reliability: provider fallback, quota headroom, caching
   - Performance: latency budgets per tool call, streaming, batch where applicable
   - Cost: provisioned vs. on-demand mix, per-tenant chargeback
   - Sustainability: model-size right-sizing, caching to avoid redundant inference
2. Cross-check **agentic AI** choices: is autonomy justified, or would an LLM-augmented workflow be safer and cheaper?
3. Audit **access control layering** end-to-end (user → app → agent → tool → data).

---

## 📊 Source Synthesis & Confidence

**This skill combines knowledge from one primary source:**

- **AWS Well-Architected Generative AI Lens PDF** (261 pages, © 2026 AWS) — the authoritative public AWS guidance. Confidence: **High** for conceptual guidance and architecture recommendations; **Medium** for extracted code fragments because the PDF-to-markdown pipeline mis-classified prose as code (see caveat below).

### Known discrepancies & caveats

1. **Code-block noise**: The source reports 578 "code blocks" and 12 "programming languages" (elixir, lua, julia, swift, csharp, tsx, etc.). The Lens is **not** a code-heavy document — it is architectural guidance. The majority of these detections are:
   - Sentences split across PDF lines
   - Table-of-contents dot leaders (`user feedback ......... 86`)
   - Page headers/footers
   Only the **JSON guardrail example** above is confidently extractable as real code from the PDF. Treat any language tag other than `json` with skepticism when sourced from this skill.

2. **Language mismatch**: Counts of `elixir: 157`, `lua: 4`, `julia: 3`, `swift: 3`, `csharp: 1`, `tsx: 1` are **false positives** from the extractor's language classifier. The Generative AI Lens does not teach Elixir, Lua, Julia, Swift, C#, or TSX. Expect real, production-ready code examples to come from companion AWS resources (Bedrock SDKs in Python/TypeScript/Java), **not** from this PDF extract.

3. **For working code samples**: Consult the official AWS SDK documentation (boto3 `bedrock-runtime`, `@aws-sdk/client-bedrock-runtime`) and the AWS Samples GitHub organization. The Lens teaches *what to build*; the SDKs teach *how to code it*.

### Source-priority rule when consulting this skill

1. Architecture & principle questions → trust the **PDF text** extracted in `references/aws-genai-lens.md`.
2. Specific API shapes, parameters, request/response JSON → **verify against current AWS SDK docs** (the PDF can lag the API surface).
3. Ignore "code examples" under misclassified languages — they are extraction artifacts.

---

## 📚 Related AWS Well-Architected Lenses

The Generative AI Lens sits alongside other Lenses (Machine Learning, Data Analytics, SaaS, Serverless, IoT). If the workload spans domains — e.g., a multi-tenant SaaS GenAI product — review the **SaaS Lens** and **Security pillar** in parallel.

---

**Source:** AWS Well-Architected Framework — Generative AI Lens (© 2026 Amazon Web Services, Inc.). 261 pages. Extracted and synthesized via Skill Seeker.
