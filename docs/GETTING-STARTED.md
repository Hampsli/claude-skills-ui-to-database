# Getting Started with Claude Skills: UI to Database

## Prerequisites

- Claude.ai account OR Claude Desktop app
- Delta JSON (for Deltas Auditor) OR UI screenshot (for UI Extractor)
- 5-30 minutes per analysis

---

## Installation

### In Claude.ai (Web)

1. **Open Claude.ai**
   - Navigate to https://claude.ai
   - Start a new chat

2. **Load Skill**
   - Go to `skills/deltas-auditor/SKILL.md` or `skills/ui-extractor/SKILL.md`
   - Copy entire content
   - Paste into Claude chat
   - Chat confirms: "Skill loaded"

3. **Use Skill**
   - Upload Delta JSON or screenshot
   - Specify role/level if needed
   - Wait for analysis

4. **Get Output**
   - Markdown + code blocks
   - Copy to your project

---

### In Claude Desktop (Recommended)

[Instructions for Claude Desktop integration coming soon]

---

## First Time Setup

### Deltas Auditor First Run

1. **Prepare inputs:**
   - Delta JSON file (or create from template in `skills/deltas-auditor/templates/delta-template.json`)
   - doc_original file (reference documentation)

2. **Load skill**
   - Paste `SKILL.md` content into Claude

3. **Upload files**
   - Drag Delta JSON into chat
   - Drag doc_original into chat

4. **Run skill**
   - Type: "Process these files"
   - Claude detects inputs and executes

5. **Get output**
   - HU/RBAC/Risk/SQL
   - Copy to your project

---

### UI Extractor First Run

1. **Prepare inputs:**
   - Screenshot of UI/form/dashboard
   - Role (product_owner | product_manager | ux_designer | data_analyst | all)
   - Level (quick | standard | full)

2. **Load skill**
   - Paste `SKILL.md` content into Claude

3. **Upload screenshot**
   - Drag image into chat

4. **Specify role and level**
   - Type: "Rol: product_owner, Nivel: quick"
   - Or: "Analiza para todos los roles, nivel full"

5. **Get output**
   - Multi-role analysis
   - Copy sections relevant to your role

---

## Usage Patterns

### Pattern 1: Single Delta

```
User: [Paste SKILL.md]
User: [Upload delta.json + doc_original.md]
Claude: [Asks clarification questions if ambiguous]
User: [Responds to questions]
Claude: [Returns HU/RBAC/SQL]
User: [Copies to project]
```

**Time:** 10-15 minutes

---

### Pattern 2: Screenshot Analysis

```
User: [Paste SKILL.md]
User: [Upload screenshot]
User: "Rol: UX designer, Nivel: standard"
Claude: [Returns accessibility + design system audit]
User: [Extracts findings]
```

**Time:** 10-15 minutes

---

### Pattern 3: Batch Processing

```
User: [Paste SKILL.md]
User: [Upload delta-1.json]
Claude: [Returns output 1]
User: [Save output 1, continue]
User: [Upload delta-2.json]
Claude: [Returns output 2]
...
```

**Time:** 5-10 minutes per delta after first setup

---

## Common Workflows

### Workflow A: Design → Documentation → Code

```
1. Designer: Create UI in Figma
   ↓
2. Product: Upload screenshot → UI Extractor
   ↓
3. Engineering: Review analysis, create Delta JSON
   ↓
4. Product: Load Delta → Deltas Auditor
   ↓
5. Engineering: Get HU/SQL, start coding
   ↓
6. Deploy
```

**Total time:** 1-2 hours (vs. 4-6 hours manual)

---

### Workflow B: MVP Documentation

```
1. Sketch feature (paper/whiteboard)
   ↓
2. Write Delta JSON (20 min)
   ↓
3. Load Delta → Deltas Auditor (10 min)
   ↓
4. Get HU/SQL (ready to code)
```

**Total time:** 30 minutes

---

### Workflow C: Audit Existing UI

```
1. Screenshot current UI
   ↓
2. Upload → UI Extractor (all roles, full)
   ↓
3. Get accessibility + KPI + analytics audit
   ↓
4. Plan improvements
```

**Total time:** 20 minutes

---

## Example: Your First Delta Auditor Run

### Step 1: Prepare Delta JSON

Create `my-delta.json`:

```json
{
  "id": "delta-HU-050",
  "name": "Dark mode support",
  "type": "INSERT",
  "base_feature": "RF-ADM-006",
  "module": "Frontend",
  "description": "Add dark mode toggle to settings",
  "priority": "high",
  "rules": [
    {
      "feature": "dark_mode",
      "rule": "Toggle dark/light mode in settings",
      "persistence": "localStorage"
    }
  ]
}
```

### Step 2: Prepare doc_original.md

Create `doc-original.md`:

```markdown
# Current Features (v1)

## RF-ADM-006: Settings

- Language selection
- Theme selection (partial)
- Timezone config
```

### Step 3: Load Skill

1. Copy `skills/deltas-auditor/SKILL.md`
2. Paste into Claude.ai chat
3. Wait for confirmation

### Step 4: Upload Files

1. Drag `my-delta.json` into chat
2. Drag `doc-original.md` into chat

### Step 5: Request Analysis

Type: "Process these files"

Claude will:
1. Detect ambiguities (if any) → ask clarifying questions
2. Generate HU + RBAC + Risk + SQL
3. Return complete output in 1-2 minutes

### Step 6: Review Output

You'll get:

```
## 1. Integration Points

HU-050 -> INSERT -> Dark mode support
...

## 2. RBAC Delta

admin +- manage_theme_settings -> HU-050 new feature

## 3. Risk Assessment

| CAMBIO | SEVERIDAD | IMPACTO | ACCIÓN |
...

## 4. SQL Script

ALTER TABLE users ADD COLUMN dark_mode VARCHAR(20)...
```

### Step 7: Use Output

Copy sections to:
- HU document (section 1)
- RBAC policy file (section 2)
- Migration script (section 4)

**Total time for first run: ~15 minutes**

---

## Example: Your First UI Extractor Run

### Step 1: Take Screenshot

Capture a login form:
- Full UI visible
- Clean background
- Readable text

### Step 2: Load Skill

1. Copy `skills/ui-extractor/SKILL.md`
2. Paste into Claude.ai chat

### Step 3: Upload Screenshot

Drag image into chat

### Step 4: Request Analysis

Type: "Rol: product_owner, Nivel: quick"

Claude will analyze and return:

```
## Componentes

• Input: email | required, enabled
• Button: Login | primary, enabled

## KPI Impact

• Email input: form_completion_rate | CRITICAL

## Conversion Funnel

• Current: 68%
• Risk: Required fields
```

### Step 5: Use Output

- Review KPI findings
- Check abandonment risks
- Plan optimizations

**Total time for first run: ~8 minutes**

---

## Tips & Best Practices

### For Deltas Auditor

1. **Be specific in Delta JSON**
   - Include all business rules
   - Clarify scope (single-tenant vs. multi-tenant)
   - Mention dependencies

2. **Provide complete doc_original**
   - Reference existing features
   - Show current RBAC
   - Include data structure notes

3. **Answer clarification questions**
   - Use buttons/multiple-choice
   - Be decisive (avoid "maybe")
   - Reference requirements

4. **Review Risk Assessment**
   - HIGH severity = test before deploy
   - MEDIUM = validate logic
   - LOW = proceed

---

### For UI Extractor

1. **Take clear screenshots**
   - Entire form visible
   - Readable text
   - Good contrast

2. **Specify role**
   - PO = business metrics
   - PM = flows + dependencies
   - Designer = accessibility
   - Analyst = tracking events

3. **Choose appropriate level**
   - Quick = developer review (5 min)
   - Standard = pre-launch check (12 min)
   - Full = comprehensive audit (30 min)

4. **Review accessibility findings**
   - CRITICAL = fix before launch
   - HIGH = fix soon
   - MEDIUM = consider for next sprint

---

## Troubleshooting

### Issue: Claude says "I don't recognize this skill"

**Solution:** 
- Make sure you copied the ENTIRE SKILL.md content
- Paste fresh copy if needed
- Reload page if using web

### Issue: Upload fails

**Solution:**
- File size < 10MB
- Format: JSON or PNG/JPG for images
- Try drag-and-drop instead of browse

### Issue: Output looks incomplete

**Solution:**
- Skill may have detected ambiguities
- Answer the clarification questions
- If Risk Assessment shows gaps, provide more context

### Issue: SQL syntax error

**Solution:**
- Copy SQL into PostgreSQL client
- Check for missing fields in your schema
- If error persists, report in GitHub issues

---

## Next Steps

1. **Complete first run** (choose Deltas Auditor or UI Extractor)
2. **Review output** carefully
3. **Check examples** in `skills/[skill]/examples/`
4. **Read detailed guides:**
   - [Deltas Auditor Guide](./how-to-use-deltas-auditor.md)
   - [UI Extractor Guide](./how-to-use-ui-extractor.md)
5. **Join community** — open issues, discussions, PRs

---

## Support

- **Documentation:** See `/docs` folder
- **Examples:** See `skills/[skill]/examples/`
- **Issues:** GitHub issues
- **Discussions:** GitHub discussions
- **Email:** liliana@dev

---

**Ready to get started? Choose one:**

1. [Use Deltas Auditor](../skills/deltas-auditor/SKILL.md)
2. [Use UI Extractor](../skills/ui-extractor/SKILL.md)

**Time to first output: 5-15 minutes.**