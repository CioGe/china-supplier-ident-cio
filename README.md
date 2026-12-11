# china-supplier-ident-cio

An **agent-agnostic skill package** for **identifying and preliminarily screening Chinese industrial suppliers** for cross-border sourcing. It turns a supplier name and a target market into a single, source-traceable HTML report covering company identity, export capability, target-market compliance, capacity, quality evidence, a weighted admission score, and hard gate decisions.

This is a pre-screening tool, not a factory audit, a certificate-authenticity check, or a purchasing decision engine.

## Why this skill exists

Most supplier-discovery tools are built for domestic buyers. Cross-border sourcing has a different failure mode: a supplier may look excellent on a Chinese B2B platform yet fail at EU/US customs, be unable to issue the right documents, hold certifications under the wrong entity, or be unable to work under an intermediary commission model. This skill is built around those cross-border failure modes, using the evaluation framework previously developed in the Sourcing / CioBuy project.

## Core design rule: three separate language layers

| Layer | Language | Rule |
| --- | --- | --- |
| Conversation and answer | **User's language** | Always reply in the language the user speaks. Questions, confirmations, and the final summary follow the user. |
| Primary research | **Chinese** | The targets are suppliers located in China. Search with Chinese company names, Chinese product terms, and Chinese certification terms against Chinese sources (Qichacha, Tianyancha, Credit China, court records, CNINFO, 1688, Alibaba.com, Made-in-China, Chinese trade media). Never switch to a foreign language just because the user writes in one — that systematically loses the most valuable information. |
| Secondary research | English / local languages | Only for overseas sources (EU Safety Gate, CPSC, NHTSA, FCC ID, UL, overseas platform sites, foreign trade media) to supplement compliance alerts, certificate status, and benchmarks. It never replaces the Chinese primary search. |
| Deliverable | **User's language** | The verified findings are translated into the user's language for the report. Facts, figures, certificate numbers, and source titles stay in their original form. |

## What it evaluates

**Six product categories:** automotive parts and aftermarket components; machining and metal/plastic structures; industrial automation and robotics; electronic components and electrical parts; industrial tools, consumables and MRO; power, motors and energy-storage systems. Each category carries HS chapters, industrial clusters, and EU/UK/US compliance checklists.

**Ten research dimensions:** company registration; export and trading capability; compliance and certifications; products and capacity; quality systems; R&D and IP; pricing and cost structure; delivery and flexibility; communication and business cooperation; risk signals.

**Eight-dimension admission score** (inherited from the Sourcing / CioBuy framework): price 20, export capability 15, delivery & MOQ 15, certifications 10, responsiveness 15, commission cooperation 15, samples 5, subjective rating 5. Normalized total, graded A (≥85) / B (≥75) / C (≥62) / D (≥50) / E. Dimension-level evidence is always shown.

**Five-factor comparison model** for multi-supplier selection: landed cost 40, lead time 20, quality & compliance 20, service 10, risk 10 — applied only after gates pass.

**Seven hard gates (G1–G7):** entity authenticity, export capability, target-market certifications, supply-chain compliance (UFLPA, sanctions, conflict minerals), IP, quality/safety bottom line, and commission / anti-bypass cooperation. Gate failure blocks ranking; a high score never overrides a failed gate.

**Dual scorecard discipline:** pre-cooperation suppliers receive only an admission score. Performance scores (OTD, first-pass yield, complaint/return rate) are used only when real transaction data exists; missing OTD stays NULL, never 0.

**Quality evidence benchmark:** because no single complaint database exists for industrial exports, four source families are cross-checked — EU Safety Gate / CPSC / NHTSA / SAMR recalls, certificate-body databases, platform reviews, and publicly available objective quality data. Platform reviews and alert counts are never presented as failure rates.

## Output

A single-file, dependency-free HTML report (white, print-friendly, ≤860px, CSS-only charts) plus a short summary in the same language. **17 report languages** are supported: Simplified Chinese, English, German, Italian, Dutch, Swedish, Spanish, French, Korean, Japanese, Arabic (with RTL layout), Russian, Portuguese (European), Thai, Vietnamese, Malay, and Traditional Chinese.

Report file name: `跨境供应商评估_<supplier>_<YYYYMMDD>.html`.

## Repository layout

```
china-supplier-ident-cio/
├── SKILL.md                          # main instructions and workflow
├── README.md                         # this file
└── references/
    ├── category-taxonomy.md          # 6 categories, HS chapters, EU/UK/US compliance
    ├── scoring-model.md              # score rules, grades, comparison model, gates
    ├── search-playbook.md            # Chinese-primary search sites, templates, evidence mapping
    ├── doc-discovery.md              # local intro-document discovery and parsing (PowerShell + POSIX)
    ├── agent-compat.md               # cross-agent tool mapping, capability fallbacks, shell notes
    ├── multilingual-glossary.md      # 17-language mapping, search roots, badge terms
    └── report-template*.html         # 17 single-file HTML report templates
```

## Agent compatibility

The package uses only the widely supported `SKILL.md` + YAML frontmatter + `references/` structure. It requires four generic capabilities from the host agent:

1. Read local Markdown / HTML files from the package directory.
2. Web search and page fetching (tool names differ by agent).
3. Local file read/write (for intro-document discovery and HTML report output).
4. Ask the user one question at a time.

No proprietary tool names, slash commands, UI panels, or vendor-specific frontmatter fields are used. See `references/agent-compat.md` for the tool-name mapping across common agents (Claude, OpenAI Codex, Cursor, Gemini CLI, WorkBuddy, and generic agents), capability degradation paths, and shell-platform notes.

## Installation

The folder is self-contained. Install it according to your agent's skill-loading convention:

- **Claude Code / Claude skills:** copy the folder into `~/.claude/skills/` (user scope) or `<project>/.claude/skills/` (project scope), then reload the session.
- **WorkBuddy:** copy into `~/.workbuddy/skills/` (user) or `<project>/.workbuddy/skills/` (project), then restart.
- **Other agents:** place the folder wherever the agent loads skills, or add `SKILL.md` to the agent's instruction / context path. If the agent has no skill loader, paste `SKILL.md` into the system prompt and make `references/` available as readable files.

Unzip `china-supplier-ident-cio.zip` first if you downloaded the release archive. No runtime dependencies, API keys, or network service accounts are required.

## Example prompts

The skill activates on requests such as:

- "Evaluate this supplier: Ningbo XX Precision Machinery, exporting CNC parts to Germany."
- "查一下这家供应商能不能做 CE 和 UL，出口过哪些欧美客户。"
- "Bewerten Sie diesen chinesischen Lieferanten für den EU-Markt."
- "Verify the claims in this supplier's introduction deck."

You will be asked one question at a time (supplier name, category, target market, application, your role, export history, volume, focus). Introductory documents found locally are parsed and verified claim by claim — they are never uploaded.

## Data and compliance discipline

- Public information plus explicitly user-provided information only. No unsourced numbers or conclusions.
- Not-found items are written as "not found"; nothing is invented or extrapolated.
- No login, paywall bypass, or anti-bot circumvention.
- Supplier self-claims require a second independent source; otherwise marked "supplier self-declared only".
- Introductory documents are analyzed locally only and never transmitted.
- Policies, duties, and certification requirements carry an access date and are flagged for re-verification before ordering.

## Disclaimer

Reports produced by this skill are preliminary screening based on public and user-provided information. They are not purchase decisions, site audits, or certificate-authenticity verifications. Public alerts, recalls, and platform reviews are not equivalent to product failure rates.

## Author

Part of the Cio toolchain — built for cross-border sourcing workflows that connect Chinese suppliers with overseas buyers.
