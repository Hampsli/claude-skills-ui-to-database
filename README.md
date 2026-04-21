# Claude Skills: UI to Database

Reverse-engineer UI screenshots into production-ready HU + SQL in minutes.

Cyber-human systems powered by Claude AI for rapid product documentation and database schema generation.

---

## What This Does

Transform visual designs into complete technical specifications:

```
Screenshot → UI Extractor → Multi-role Analysis
                               ↓
                         Delta JSON
                               ↓
                    Deltas Auditor → HU + RBAC + SQL
```

From UX mockups to deployment-ready code, automated.

---

## Skills Included

### Deltas Auditor v4+

Transform Delta JSON into Human Stories, RBAC policies, and PostgreSQL schemas.

- Input: Delta JSON + doc_original
- Output: Integration Points + RBAC Delta + Risk Assessment + SQL Script
- Time: 5-10 minutes per delta (vs. 2+ hours manual)
- Human-in-the-Loop: Structured questions for ambiguous specs

### UI Extractor v2.0

Multi-role UI analysis — Product Owner, Product Manager, UX Designer, Data Analyst.

- Input: Screenshot of UI/Form/Dashboard
- Output: Componentes + KPI + Accessibility + GA4 Events (by role)
- Time: 5-30 minutes (depends on level + role)
- Roles: PO/PM/Designer/Analyst with specialized outputs

---

## Quick Start

1. Copy SKILL.md content from each skill folder
2. Paste into Claude.ai chat
3. Load input (Delta JSON + screenshot)
4. Get output (HU/RBAC/SQL or UI audit)

**Total time:** 5-15 minutes per analysis.

---

## Time Savings

| Task | Manual | With Skills |
|------|--------|------------|
| UI Analysis | 30 min | 5 min |
| HU Writing | 2+ hours | 10 min |
| SQL Generation | 1 hour | 3 min |
| RBAC Definition | 30 min | 5 min |
| **Total** | **4+ hours** | **~25 min** |

---

## Use Case: MiCafeteria

```
Week 1: Design in Figma
  ↓
Week 2: Upload screenshot → UI Extractor (30 min)
        Identify components, KPI, accessibility issues
  ↓
Create Delta JSON (20 min)
  ↓
Load Delta → Deltas Auditor (10 min)
  ↓
Get HU + SQL (ready to implement)
  ↓
Week 3: Developers code + deploy
```

**3+ hours of documentation → 60 minutes with Claude Skills**

---

## Repository Structure

```
claude-skills-ui-to-database/
│
├── README.md (this file)
├── LICENSE (MIT)
├── .gitignore
│
├── skills/
│   ├── deltas-auditor/
│   │   ├── SKILL.md (executable gem)
│   │   ├── README.md (skill-specific guide)
│   │   ├── examples/
│   │   │   ├── delta-hu-050-ui-config.json
│   │   │   ├── delta-hu-051-camera.json
│   │   │   ├── delta-rf-adm-001-cierre-caja.json
│   │   │   └── output-example-hu-050.md
│   │   └── templates/
│   │       ├── delta-template.json
│   │       └── doc-original-template.md
│   │
│   └── ui-extractor/
│       ├── SKILL.md (executable gem)
│       ├── README.md (skill-specific guide)
│       ├── examples/
│       │   ├── example-login-po-quick.md
│       │   ├── example-checkout-designer-standard.md
│       │   └── example-payment-analyst-full.md
│       └── templates/
│           └── output-template-po-quick.md
│
└── docs/
    ├── GETTING-STARTED.md
    ├── CYBER-HUMAN-SYSTEMS.md
    ├── how-to-use-deltas-auditor.md
    ├── how-to-use-ui-extractor.md
    └── TROUBLESHOOTING.md
```

---

## Documentation

- **[Getting Started](./docs/GETTING-STARTED.md)** — First steps, installation
- **[Cyber-Human Systems](./docs/CYBER-HUMAN-SYSTEMS.md)** — Concept overview
- **[Deltas Auditor Guide](./docs/how-to-use-deltas-auditor.md)** — Detailed usage
- **[UI Extractor Guide](./docs/how-to-use-ui-extractor.md)** — Detailed usage
- **[Troubleshooting](./docs/TROUBLESHOOTING.md)** — Common issues

---

## How to Use

### Option 1: Claude.ai (Manual)

1. Visit https://claude.ai
2. Open skill folder (`skills/deltas-auditor/` or `skills/ui-extractor/`)
3. Copy content from `SKILL.md`
4. Paste into Claude chat
5. Load input (Delta JSON or screenshot)
6. Get output

### Option 2: Claude Desktop (Recommended)

Claude Desktop app supports loading skills directly from GitHub.

[Installation instructions coming soon]

---

## Features

### Deltas Auditor

- Reverse-engineer Delta JSON into Human Stories
- Generate RBAC mappings
- Classify risk by severity (LOW/MEDIUM/HIGH)
- Generate PostgreSQL DDL scripts
- Human-in-the-loop validation (ask_user_input_v0)
- Context persistence between turns
- Confidence levels for decisions

### UI Extractor

- Technical analysis (Components, Data, States, Access)
- Product Owner perspective (HU, KPI, Funnel, Abandonment)
- Product Manager perspective (Dependencies, Journey, Edge Cases)
- UX Designer perspective (WCAG, Design System, Responsive)
- Data Analyst perspective (GA4 Events, Metrics, KPIs)
- Level-based output (Quick/Standard/Full)
- Accessibility compliance checking (WCAG 2.1 AA)

---

## Contributing

Issues and pull requests welcome.

See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

---

## License

MIT License — Use freely.

---

## Roadmap

- [ ] Claude Desktop app integration
- [ ] Jira/Linear/Asana export
- [ ] Figma plugin
- [ ] Database migration scripts
- [ ] Component code generation (Shadcn/UI)
- [ ] Multi-language support (es/en/pt)

---

## Questions?

Open an issue or discussion in the repository.

---

**Built by:** Liliana (@liliana-dev)  
**Version:** 1.0.0  
**Last Updated:** 2024-01-15  
**Status:** Production Ready