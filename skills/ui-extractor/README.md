# UI Extractor v2.0

Multi-role UI analysis for Product Owners, Product Managers, UX Designers, and Data Analysts.

---

## Quick Start

1. Copy `SKILL.md` content
2. Paste into Claude.ai
3. Upload UI screenshot
4. Specify role + level
5. Get multi-role analysis

**Time:** 5-30 minutes (depends on level)

---

## What It Does

Analyze UI screenshots for different stakeholder perspectives:

```
Screenshot
    ↓
  ALWAYS:
    • Components (technical)
    • Data visible (fields, labels)
    • States (interactions)
    • Access controls (permissions)
    ↓
  THEN BY ROLE:
    • PO: HU + KPI + Funnel + Abandonment
    • PM: Dependencies + Journey + Edge Cases
    • Designer: WCAG + Design System + Responsive
    • Analyst: GA4 Events + Metrics + KPIs
```

---

## Roles & Outputs

### Product Owner (PO)

Business perspective:

- **User Stories:** HU mapping with priority
- **KPI Impact:** Which elements affect conversion
- **Conversion Funnel:** Stage, position, current %, risks
- **Abandonment Risks:** Why users drop off, targets

Example output:

```
## User Stories

• HU-001 "User puede hacer login" | critical | Input+Button

## KPI Impact

• Email input: form_completion_rate | CRITICAL
• Button "Ingresar": login_conversion_rate | CRITICAL

## Conversion Funnel

• Stage: CONVERSION
• Current: 68%
• Risks: 2 required fields might intimidate
```

---

### Product Manager (PM)

Feature perspective:

- **Dependencies:** What other systems are needed
- **User Journey:** Happy path, error path, incomplete path
- **Related Flows:** Part of what, precedes what, triggers what
- **Edge Cases:** Special scenarios that need attention

Example output:

```
## Feature Dependencies

• "Send email": email service API | blocking
• "Verify": backend service | blocking
• "Remember me": session mgmt | non-blocking

## User Journey

• Happy: Email → Password → Success → Dashboard
• Error: Invalid → Show error → Auto-focus → Retry
```

---

### UX Designer

Design perspective:

- **Accessibility (WCAG 2.1 AA):** Issues by criterion
- **Design System Compliance:** Token deviations
- **Missing Interaction States:** Needed but not present
- **Responsive Design:** Mobile/tablet/desktop breakpoints
- **Dark Mode:** Color contrast issues

Example output:

```
## Accessibility (WCAG 2.1 AA)

• Input "Email": no asterisk | 1.3.1 | HIGH
• Button "Ingresar": no focus ring | 2.4.7 | CRITICAL
• Placeholder: insufficient contrast | 1.4.3 | HIGH

## Design System

• Button color: #2ecc71 | should use var(--primary) | hardcoded
• Input padding: 12px | spec says 16px | cramped
```

---

### Data Analyst

Analytics perspective:

- **Events to Track:** GA4 format event definitions
- **Form Abandonment Risks:** Per-field drop rates
- **Funnel Position:** Current vs. industry benchmark
- **Per-Field Metrics:** Completion %, error %, skip %
- **Key KPIs:** Definitions and targets

Example output:

```
## Events to Track (GA4)

• Input email: form_field_focused | {field: "email", step: 1}
• Button: form_submitted | {form_id: "login", errors: 0}
• Alert: validation_error | {error_type: "invalid_email"}

## Per-Field Metrics

• Email: 88% completion | 12% errors | 0% skip
• Password: 82% completion | 18% errors | 0% skip

## Key KPIs

• form_completion_rate = (submitted) / (entered page)
• field_error_rate = (validation errors) / (submissions)
```

---

## Levels

### Quick (5 min)

Technical sections only:
- Componentes
- Datos Visibles
- Estados
- Controles de Acceso

**For:** Code review, developer implementation

---

### Standard (12 min)

Technical + one role:
- All technical
- HU/KPI (PO) OR
- Dependencies (PM) OR
- Accessibility (Designer) OR
- Events (Analyst)

**For:** Pre-launch review, feature planning

---

### Full (30 min)

Technical + all roles:
- All technical
- All PO outputs
- All PM outputs
- All Designer outputs
- All Analyst outputs

**For:** Comprehensive audit, strategy session

---

## Input Format

### Screenshot Requirements

- Full UI visible
- Clean background (no distractions)
- Readable text
- Good contrast
- Format: PNG, JPG, WebP

### Role Specification

Mention explicitly or infer:

- "Rol: product_owner"
- "Soy UX designer"
- "Data analyst perspective"
- "product_manager"

If not specified, defaults to standard PO analysis.

### Level Specification

Mention explicitly:

- "Nivel: quick"
- "Nivel: standard"
- "Nivel: full"

If not specified, defaults to standard.

---

## Output Format

All outputs follow consistent structure:

```
## [Section Name]

• [ELEMENTO]: [ANALYSIS] | [IMPACT/SEVERITY]
```

Example:

```
## Componentes

• Input: email | type="email", required, enabled
• Button: "Ingresar" | primary, enabled
• Link: "¿Olvidaste?" | secondary color

## Accessibility (WCAG 2.1 AA)

• Input "Email": no label | 1.3.1 | HIGH
```

---

## Examples

See `examples/` folder:

- `example-login-po-quick.md` — Login form, PO, quick (5 min)
- `example-checkout-designer-standard.md` — Checkout, Designer, standard (12 min)
- `example-payment-analyst-full.md` — Payment, Analyst, full (30 min)

---

## Best Practices

1. **Clear Screenshots**
   - Entire form/UI visible
   - Readable text
   - Good lighting
   - No overlaps

2. **Specify Role**
   - "PO needs KPI analysis"
   - "Designer audit for accessibility"
   - "Analyst event tracking setup"

3. **Choose Appropriate Level**
   - Quick = fast review
   - Standard = pre-launch
   - Full = comprehensive audit

4. **Review Findings**
   - CRITICAL = fix before launch
   - HIGH = fix soon
   - MEDIUM = consider for next sprint

---

## Role Auto-Detection

If role not specified, skill infers from keywords:

| Keywords | Role |
|----------|------|
| conversion, KPI, abandonment, funnel | Product Owner |
| dependencies, roadmap, flow, journey | Product Manager |
| accessibility, WCAG, design system | UX Designer |
| tracking, events, GA4, metrics | Data Analyst |

---

## Common Workflows

### Workflow A: Pre-Launch Review

```
1. Take screenshot of final UI
2. Specify: "Rol: all, Nivel: full"
3. Get comprehensive audit
4. Fix CRITICAL + HIGH issues
5. Launch
```

Time: 30 minutes

---

### Workflow B: Accessibility Audit

```
1. Upload screenshot
2. Specify: "UX designer, accessibility focus"
3. Get WCAG analysis
4. Plan improvements
```

Time: 15 minutes

---

### Workflow C: Analytics Setup

```
1. Upload checkout form
2. Specify: "Data analyst, evento tracking"
3. Get GA4 event definitions
4. Implement in code
```

Time: 20 minutes

---

## FAQ

**Q: Can I analyze multiple screenshots?**

A: Yes, one at a time. Load skill once, analyze each screenshot sequentially.

---

**Q: What's the difference between levels?**

A: Quick = technical only. Standard = technical + one role. Full = technical + all roles.

---

**Q: How do I implement GA4 events?**

A: Events output in GA4 format. See `example-payment-analyst-full.md` for implementation pattern.

---

**Q: What if screenshot quality is poor?**

A: Skill indicates "unclear" elements. Re-upload clearer screenshot for accurate analysis.

---

**Q: Can I combine roles?**

A: Yes. "Analiza para todos los roles" gives all perspectives in one output.

---

## Architecture Notes

Skill uses:
- **ask_user_input_v0** for role/level selection
- **Multi-role templates** for specialized outputs
- **WCAG 2.1 AA** for accessibility checks
- **GA4 format** for event tracking

---

## Limits & Constraints

- **Screenshot size:** < 10MB
- **Output length:** Varies by level (5-30 min, 100-300 lines)
- **Roles:** 4 (PO/PM/Designer/Analyst)
- **Levels:** 3 (Quick/Standard/Full)

---

## Integration with Other Skills

Works with **Deltas Auditor v4+**:

```
UI Screenshot → UI Extractor → findings (HU/accessibility/events)
                                  ↓
                            Create Delta JSON
                                  ↓
                           Deltas Auditor → Integration Points + SQL
```

---

## Support

- **Templates:** `templates/`
- **Examples:** `examples/`
- **Guide:** [Getting Started](../../docs/GETTING-STARTED.md)
- **Issues:** GitHub issues
- **Questions:** GitHub discussions

---

**Ready to use?**

1. Copy `SKILL.md`
2. Prepare screenshot
3. Paste into Claude
4. Upload screenshot + specify role/level
5. Get analysis in 5-30 minutes

See [Getting Started](../../docs/GETTING-STARTED.md) for detailed instructions.