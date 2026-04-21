# Deltas Auditor v4+

Transform Delta JSON into production-ready HU, RBAC, Risk Assessment, and PostgreSQL SQL.

---

## Quick Start

1. Copy `SKILL.md` content
2. Paste into Claude.ai
3. Upload Delta JSON + doc_original
4. Get: Integration Points + RBAC + Risk + SQL

**Time:** 5-10 minutes per delta

---

## What It Does

```
Input:
├─ Delta JSON (feature specification)
└─ doc_original (current documentation)

Process:
├─ Detect ambiguities → ask clarifications
├─ Map to existing HU/RF
├─ Classify risks
└─ Generate PostgreSQL

Output:
├─ Integration Points (HU mapping)
├─ RBAC Delta (permission changes)
├─ Risk Assessment (severity classification)
└─ SQL Script (PostgreSQL DDL)
```

---

## Input Format

### Delta JSON

Specify feature changes:

```json
{
  "id": "delta-HU-050",
  "name": "Feature name",
  "type": "INSERT|UPDATE|UPDATE [EXISTING+]",
  "base_feature": "RF-XXX or HU-XXX",
  "module": "POS-Frontend, Admin-Finance, etc.",
  "description": "What this does",
  "priority": "critical|high|medium|low",
  "rules": [
    {
      "feature": "feature_name",
      "rule": "Business rule description"
    }
  ]
}
```

See `templates/delta-template.json` for full template.

### doc_original

Current documentation reference:

```markdown
# Current Features

## RF-ADM-006: Settings

- Language selection
- Timezone config
- ...

## HU-047: Change Language

- Default: browser language
- Fallback: es_MX
- ...
```

See `templates/doc-original-template.md` for full template.

---

## Output Format

### 1. Integration Points

Maps delta changes to existing HU/RF:

```
RF-ADM-006 -> UPDATE [EXISTING+] -> Configuración del sistema
Base: Configuración de Perfil, Fiscal, Pagos y Horarios (v1.3)
Delta: Introducción de preferencias de visualización
Reglas de Negocio:
- Modo oscuro sincronizado con dispositivo por defecto
- Persistencia de la elección de artículos
```

**Actions:**
- `INSERT` — New HU/RF
- `UPDATE` — Existing HU/RF with changes
- `UPDATE [EXISTING+]` — Existing feature + new restrictions

---

### 2. RBAC Delta

Permission and role changes:

```
administradora +- manage_app_config -> HU-050/051 nueva configuración
all_roles +- view_change_language -> HU-047 accesibilidad básica
```

Format: `[ROL] +/- [PERMISO] -> [MOTIVO]`

---

### 3. Risk Assessment

Classify changes by severity:

| Severity | Meaning | Action |
|----------|---------|--------|
| LOW | New fields, indices, UI changes | Proceed |
| MEDIUM | New permisos, hardware access | Test before deploy |
| HIGH | Scope changes, breaking changes | Validate + review |

---

### 4. SQL Script

PostgreSQL DDL ready to execute:

```sql
ALTER TABLE tenants 
ADD COLUMN ui_config JSONB DEFAULT '{...}'::jsonb;

CREATE TABLE telemetry_settings_events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  ...
);

CREATE INDEX idx_telemetry ON telemetry_settings_events(...);
```

Includes validation queries:

```sql
SELECT COUNT(*) FROM tenants WHERE ui_config IS NULL; -- Debe ser 0
```

---

## Human-in-the-Loop

When delta has ambiguities, Claude asks clarification questions:

```
Pregunta 1: Dimensiones de la cuadrícula?
  o Fixed 3x3
  o Fixed 4x4
  o Responsive

Pregunta 2: Layout 'Lista' incluye imágenes?
  o Sí, imágenes de producto
  o No, solo texto
```

**Respond with button clicks** (structured, not free text).

Claude remembers context across turns — no need to repeat.

---

## Examples

See `examples/` folder:

- `delta-hu-050-ui-config.json` — UI preferences (simple)
- `delta-hu-051-camera.json` — Camera permissions (medium)
- `delta-rf-adm-001-cierre-caja.json` — Cash closures (complex)
- `output-example-hu-050.md` — Real output

---

## Relevance Matrix

Skill uses smart inclusion rules:

- **Include:** Feature exists in doc_original + delta modifies it
- **Include:** Feature exists + delta adds new restrictions (mark as [EXISTING+])
- **Omit:** Feature exists + delta doesn't touch it
- **Omit:** Only documentation without functional changes

Example:

```
Doc says: "RF-GEN-002 supports multiidioma"
Delta says: "Guardar preferencia en localStorage"
→ Include as UPDATE [EXISTING+] (new persistence requirement)
```

---

## Best Practices

1. **Detailed Delta JSON**
   - Include all rules
   - Clarify scope (tenant/user/device)
   - Mention dependencies

2. **Complete doc_original**
   - Reference existing features
   - Show current RBAC
   - Include constraints

3. **Answer Questions**
   - Use provided options
   - Be specific
   - Avoid "maybe"

4. **Review Outputs**
   - Check Integration Points for correctness
   - Validate RBAC changes
   - Test SQL before deploy

---

## Common Patterns

### Pattern 1: New Feature (INSERT)

```json
{
  "type": "INSERT",
  "name": "Feature name",
  "rules": [...]
}
```

→ Creates new HU/RF with all details

---

### Pattern 2: Modify Existing (UPDATE)

```json
{
  "type": "UPDATE",
  "base_feature": "HU-042",
  "rules": [{"rule": "timeout: 15s → 30s"}]
}
```

→ Updates HU-042 with change

---

### Pattern 3: Add to Existing (UPDATE [EXISTING+])

```json
{
  "type": "UPDATE [EXISTING+]",
  "base_feature": "RF-ADM-006",
  "description": "Add dark mode to existing settings"
}
```

→ RF-ADM-006 exists, but delta adds new restriction

---

## FAQ

**Q: What if delta is ambiguous?**

A: Skill asks clarification questions. Answer with provided options. Context persists across turns.

---

**Q: Can I use this for existing features?**

A: Yes. Use `UPDATE [EXISTING+]` if delta modifies or adds to existing HU/RF.

---

**Q: How do I validate the SQL?**

A: SQL includes validation queries. Run them before deploy. Check schema against generated DDL.

---

**Q: What if I need multiple deltas?**

A: Load skill once, process each delta sequentially. Context resets between deltas.

---

**Q: Can I modify the output?**

A: Yes. SQL/HU are starting points. Adjust as needed for your schema/business rules.

---

## Architecture Notes

Skill uses:
- **ask_user_input_v0** for structured questions (not text input)
- **Relevance Matrix** to avoid duplication
- **Risk Severity** classification (LOW/MEDIUM/HIGH)
- **PostgreSQL** DDL (not ORM-agnostic)

---

## Limits & Constraints

- **Max delta complexity:** 50+ rules (may require multiple passes)
- **Max output:** ~2 pages (HU/RBAC/Risk/SQL combined)
- **Multitenancy:** Required in generated SQL (JSONB tenant_id)
- **Auditable:** Includes created_by/updated_at fields

---

## Integration with Other Skills

Works with **UI Extractor v2.0**:

```
UI Screenshot → UI Extractor → findings
                                  ↓
                            Create Delta JSON
                                  ↓
                           Deltas Auditor → HU + SQL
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
2. Prepare Delta JSON + doc_original
3. Paste into Claude
4. Upload files
5. Get HU + SQL in 10 minutes

See [Getting Started](../../docs/GETTING-STARTED.md) for detailed instructions.