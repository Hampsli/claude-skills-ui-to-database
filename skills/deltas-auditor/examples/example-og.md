## Ejemplo 1: HU-050 UI Config

**Archivo:** `skills/deltas-auditor/examples/delta-hu-050-ui-config.json`

```json
{
  "id": "delta-HU-050-2024-01-15",
  "name": "Configurar comportamiento visual de la app",
  "type": "INSERT",
  "base_feature": "RF-ADM-006 Configuración del sistema",
  "module": "POS-Frontend",
  "description": "Preferencias de visualización (Modo oscuro, Layout de artículos)",
  "priority": "high",
  "timeline": "Sprint Q1-2024",
  "rules": [
    {
      "feature": "dark_mode",
      "rule": "Opción de Modo oscuro con Sync with device",
      "persistence": "localStorage",
      "default": "system",
      "scope": "user"
    },
    {
      "feature": "items_layout",
      "rule": "Distribución de artículos: Cuadrícula o Lista",
      "persistence": "localStorage",
      "default": "grid",
      "scope": "user"
    }
  ],
  "notes": "Ambigüedades sobre dimensiones y scope — requiere clarificación antes de SQL"
}
```

---

## Ejemplo 2: HU-051 Camera Barcode

**Archivo:** `skills/deltas-auditor/examples/delta-hu-051-camera.json`

```json
{
  "id": "delta-HU-051-2024-01-15",
  "name": "Activar escaneo de códigos de barra vía cámara",
  "type": "INSERT",
  "base_feature": "RF-ADM-006 Configuración del sistema",
  "module": "POS-Hardware",
  "description": "Permitir uso de cámara integrada para escaneo de artículos en POS",
  "priority": "high",
  "timeline": "Sprint Q1-2024",
  "rules": [
    {
      "feature": "camera_barcode_enabled",
      "rule": "Control mediante switch toggle en Configuración General",
      "control_type": "toggle",
      "state_initial": "off",
      "admin_only": true
    },
    {
      "feature": "camera_permissions",
      "rule": "Requiere permisos de hardware en el dispositivo (Android/iOS)",
      "trigger": "on_first_use",
      "platforms": ["android", "ios"]
    },
    {
      "feature": "camera_scope",
      "rule": "Controlado centralmente por admin — aplica a todas las terminales del tenant",
      "persistence": "database",
      "scope": "tenant"
    }
  ],
  "dependencies": [
    {
      "system": "camera-api",
      "type": "blocking",
      "platform": ["android", "ios"]
    }
  ]
}
```

---

## Ejemplo 3: RF-ADM-001 Cierre de Caja

**Archivo:** `skills/deltas-auditor/examples/delta-rf-adm-001-cierre-caja.json`

```json
{
  "id": "delta-RF-ADM-001-2024-01-15",
  "name": "9.4 Cierre de caja y reportes",
  "type": "INSERT",
  "base_feature": "Inventario avanzado",
  "module": "Admin-Finance",
  "description": "Módulo completo de cierre de caja. Consolida ventas por período/turno, compara dinero en sistema vs. físico, genera reportes exportables. Auditoría completa requerida.",
  "priority": "critical",
  "timeline": "Sprint Q1-2024",
  "rules": [
    {
      "feature": "cash_closure_crud",
      "rule": "CRUD completo de cierres de caja por día, período, turno",
      "operations": ["create", "read", "update", "close"],
      "by_role": "administradora"
    },
    {
      "feature": "cash_comparison",
      "rule": "Compara dinero en sistema vs dinero físico contado",
      "system_total": "SUM(sales_transactions.amount)",
      "physical_total": "user_input",
      "variance_calculated": "physical - system",
      "variance_threshold": "5%"
    },
    {
      "feature": "reporting",
      "rule": "Reportes por período, producto, cajera y terminal (Exportable CSV/PDF)",
      "formats": ["csv", "pdf"],
      "dimensions": ["period", "product", "cashier", "terminal"],
      "data_source": "cash_closures + cash_closure_line_items"
    },
    {
      "feature": "audit_trail",
      "rule": "Historial completo de cambios — quién cierra, cuándo, varianzas detectadas",
      "fields": ["created_by", "updated_by", "created_at", "updated_at", "status_changes"],
      "immutable": true
    },
    {
      "feature": "access_control",
      "rule": "Acceso exclusivo para Administradoras (no cashier, no manager)",
      "roles_allowed": ["administradora"],
      "roles_denied": ["cashier", "manager", "viewer"]
    }
  ],
  "tables_required": [
    {
      "name": "cash_closures",
      "purpose": "Header de cada cierre",
      "multitenancy": true,
      "partition_strategy": "by tenant_id + closure_date"
    },
    {
      "name": "cash_closure_line_items",
      "purpose": "Detalle de ventas agrupadas en cierre",
      "multitenancy": true,
      "relations": ["cash_closures", "sales_transactions", "products", "users"]
    },
    {
      "name": "cash_closure_audit_log",
      "purpose": "Auditoría inmutable de cambios",
      "multitenancy": true,
      "retention_policy": "7 years (regulatory)"
    }
  ],
  "dependencies": [
    {
      "module": "sales_transactions",
      "type": "blocking",
      "reason": "Necesita datos de ventas para consolidar"
    },
    {
      "module": "users",
      "type": "blocking",
      "reason": "FK a cashier_id + admin closing"
    },
    {
      "module": "products",
      "type": "non-blocking",
      "reason": "Para reportes por producto (opcional)"
    },
    {
      "module": "terminals",
      "type": "non-blocking",
      "reason": "Para reportes por terminal (opcional)"
    }
  ],
  "rbac_changes": [
    {
      "role": "administradora",
      "permissions_new": [
        "create_cash_closure",
        "view_cash_closure_report",
        "modify_closure_variance",
        "export_closure_reports"
      ]
    },
    {
      "role": "cashier",
      "permissions_revoked": [
        "create_cash_closure",
        "view_other_cashier_closures"
      ]
    }
  ],
  "regulatory_requirements": [
    {
      "framework": "GDPR",
      "requirement": "Datos financieros personales de usuarios (cashier) — cifrados + audit trail"
    },
    {
      "framework": "Fiscal",
      "requirement": "Dinero en sistema ≡ dinero físico (compliance)",
      "retention": "7 años"
    }
  ],
  "notes": "Muy complejo — requiere múltiples sesiones de Claude. Debe clarificarse: On DELETE behavior para cascades, data retention policy, variance tolerance."
}
```

---

## Ejemplo 4: Output Generado (HU-050)

**Archivo:** `skills/deltas-auditor/examples/output-example-hu-050.md`

```markdown
# Output: Deltas Auditor v4+ — HU-050 UI Config

Entrada Recibida

Delta JSON: delta-hu-050-ui-config.json
doc_original: MiCafeteria-HistoriasUsuario-v1 (RF-ADM-006)
Validación: Completada (3 preguntas)

---

## 1. Integration Points

### RF-ADM-006 -> UPDATE [EXISTING+] -> Configuración del sistema (UI/UX)

Base: Configuración de Perfil, Fiscal, Pagos y Horarios (v1.3)

Delta: Preferencias de visualización + control de hardware

Reglas de Negocio:
- Modo oscuro sincronizado con dispositivo por defecto
- Distribución de artículos: Cuadrícula (responsive) o Lista (texto)
- Cámara controlada por admin desde BD (aplica a todas las terminales del tenant)

---

### HU-050 -> INSERT -> Configurar comportamiento visual de la app

Descripción: Centralizar ajustes estéticos que optimizan UX en diferentes dispositivos.

Reglas de Negocio:
- Opción "Modo oscuro" con Sync with device (por defecto)
- Opción "Distribución artículos": Cuadrícula (responsive) o Lista (texto solamente)
- Preferencias persistidas en localStorage
- Aplica a: POS solamente

---

### HU-051 -> INSERT -> Activar escaneo de códigos de barra vía cámara

Descripción: Permitir usar cámara del dispositivo para escanear artículos en POS.

Reglas de Negocio:
- Control via switch toggle en Configuración General
- Requiere permisos de hardware (Android/iOS)
- Estado inicial: Off
- Solicitar permiso en primer uso
- Controlado por admin — Scope: por tenant (BD)

---

## 2. RBAC Delta

administradora +- manage_app_config -> HU-050/051 nueva configuración UI
all_roles +- change_language -> HU-047 accesibilidad básica

---

## 3. Risk Assessment

| CAMBIO | SEVERIDAD | IMPACTO | ACCIÓN |
|--------|-----------|---------|--------|
| Mode Oscuro (localStorage) | LOW | UX preferencia | N/A |
| Distribución artículos (responsive grid) | LOW | UX layout | Responsive testing |
| Toggle Cámara (Hardware Access) | MEDIUM | Permisos dispositivo | Validar flujo de solicitud |
| camera_barcode_enabled en BD | MEDIUM | Control centralizado | Sincronizar en todas las terminales |

---

## 4. SQL Script

```sql
ALTER TABLE tenants 
ADD COLUMN ui_config JSONB DEFAULT '{
  "dark_mode": "system",
  "items_layout": "responsive_grid",
  "camera_barcode_enabled": false,
  "locale": "es_MX"
}'::jsonb;

ALTER TABLE user_preferences
ADD COLUMN dark_mode VARCHAR(20) DEFAULT 'system',
ADD COLUMN items_layout VARCHAR(20) DEFAULT 'responsive_grid';

CREATE TABLE telemetry_settings_events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id),
  event_name VARCHAR(50) NOT NULL,
  properties JSONB,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_telemetry_settings_events ON telemetry_settings_events(tenant_id, event_name);

-- Validación
SELECT COUNT(*) FROM tenants WHERE ui_config IS NULL; -- Debe ser 0
```

---

Validación completada. SQL listo para deploy.
```

---

## Template Delta

**Archivo:** `skills/deltas-auditor/templates/delta-template.json`

```json
{
  "id": "delta-HU-XXX-YYYY-MM-DD",
  "name": "[Feature name]",
  "type": "INSERT|UPDATE|UPDATE [EXISTING+]",
  "base_feature": "[RF-XXX or HU-XXX existing]",
  "module": "[Module name: POS-Frontend, Admin-Finance, etc.]",
  "description": "[What this feature does, 1-2 sentences]",
  "priority": "critical|high|medium|low",
  "timeline": "[Sprint/Month]",
  "rules": [
    {
      "feature": "[feature_name]",
      "rule": "[Business rule description]",
      "additional_fields": "[if needed]"
    }
  ],
  "dependencies": [
    {
      "system": "[module or api]",
      "type": "blocking|non-blocking",
      "reason": "[why it's a dependency]"
    }
  ],
  "rbac_changes": [
    {
      "role": "[role_name]",
      "permissions_new": ["perm1", "perm2"],
      "permissions_revoked": []
    }
  ],
  "notes": "[Any ambiguities, clarifications needed, or special considerations]"
}
```

---

## Template doc_original

**Archivo:** `skills/deltas-auditor/templates/doc-original-template.md`

```markdown
# MiCafeteria: Historias de Usuario v1

## RF-ADM-006: Configuración del Sistema

Status

- Perfil: Implementado (v1.3)
- Fiscal: Implementado (v1.3)
- Pagos: Implementado (v1.3)
- Horarios: Implementado (v1.3)
- UI/UX: Pendiente v1.4

Descripción

Módulo centralizado de configuración de parámetros del sistema para administradoras.

Features Actuales

1. Configuración de Perfil de Empresa
2. Configuración Fiscal (RUC, facturas)
3. Métodos de Pago aceptados
4. Horarios de Funcionamiento

Próximos (v1.4)

- HU-050: Configuración visual (modo oscuro, layout)
- HU-051: Escaneo de códigos por cámara

---

## HU-047: Cambiar Idioma de la App

Status

Implementado

Descripción

Usuario puede cambiar idioma de interfaz entre español, inglés, portugués.

Reglas de Negocio

- Default: Idioma del navegador
- Fallback: es_MX
- Sincronización: Cross-tenant compatible
- Persistencia: localStorage + BD (user_preferences)

---

# Notas Generales

- Multitenancy requerido en todas las nuevas features
- Auditoría obligatoria para cambios administrativos
- WCAG 2.1 AA compliance requerido
- Mobile-first design (responsive)
```

---

## Resumen: Ejemplos Incluidos

| Archivo | Tipo | Líneas | Propósito |
|---------|------|--------|-----------|
| `delta-hu-050-ui-config.json` | JSON | 35 | Ejemplo simple (INSERT) |
| `delta-hu-051-camera.json` | JSON | 50 | Ejemplo con hardware |
| `delta-rf-adm-001-cierre-caja.json` | JSON | 120 | Ejemplo complejo (multi-tabla, RBAC, auditoría) |
| `output-example-hu-050.md` | Markdown | 110 | Output real generado |
| `delta-template.json` | JSON | 30 | Template para nuevos deltas |
| `doc-original-template.md` | Markdown | 50 | Template para doc_original |