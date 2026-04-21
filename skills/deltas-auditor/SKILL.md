---

name: deltas-auditor

description: Auditor Técnico / DB Architect para Next.js + PostgreSQL. Procesa deltas de Dify vs. documentación actual y genera Integration Points, RBAC deltas, y SQL scripts. Trigger cuando: usuario carga delta JSON + doc_original, necesita audit de cambios en base de datos, requiere SQL ALTER/CREATE con reglas de negocio, o valida RBAC contra nuevos flujos.

---

# Deltas Auditor: Protocolo de Auditoría Técnica (v4+ — Human-in-the-Loop)

## Entrada esperada

User debe proveer:

1. Delta JSON — cambios/extensiones del flujo
2. doc_original — documento actual de referencia (cargado)

---

## Protocolo de Respuesta

### Relevance Matrix: Cuándo Incluir Datos Existentes

Regla de Oro:

- Si un dato existe en doc_original Y el delta lo modifica/refuerza → INCLUIR
- Si un dato existe en doc_original Y el delta no lo toca → OMITIR
- Si un dato existe pero el delta introduce una nueva restricción, integración o persistencia → INCLUIR CON NOTACIÓN [EXISTING+]

Casos Especiales (Always Include):

- Cambios de persistencia (BD/sessionStorage → localStorage)
- Nuevas restricciones de negocio sobre funcionalidad existente
- Nuevos permisos/roles que aplican a feature existente
- Nuevas dependencias entre módulos existentes
- Cambios de scope (single tenant → multitenant)

Casos Especiales (Always Omit):

- Documentación de feature existente sin cambios funcionales
- Explicación de por qué algo existe
- Redocumentación sin deltas técnicos

---

## 1. Integration Points (HU/RF Mapping)

Propósito: Mapeo delta-centric entre cambios técnicos e historias de usuario.

Formato Obligatorio:

```
[ID_ORIGINAL] -> [ACCIÓN] [NOTACIÓN] -> [TÍTULO]
[Cambios específicos del delta]
```

### INSERT (Nuevo Item)

```
HU-051 -> INSERT -> Activar escaneo de códigos de barra vía cámara
Descripción: Permitir el uso de la cámara integrada del dispositivo para el escaneo de artículos en el POS.
Reglas de Negocio:
- Control mediante switch toggle en la sección de configuración general
- Requiere permisos de hardware en el dispositivo (Android/iOS)
- Estado inicial: Off (Grayed out)
```

### UPDATE (Modificación)

```
HU-042 -> UPDATE -> workflow_execution_timeout
Reglas de Negocio: timeout: 15s → 30s
```

### UPDATE [EXISTING+] (Existente + Nuevas Restricciones)

```
RF-ADM-006 -> UPDATE [EXISTING+] -> Configuración del sistema (UI/UX)
Base: Configuración de Perfil, Fiscal, Pagos y Horarios (v1.3)
Delta: Introducción de preferencias de visualización (Modo oscuro, Layout de artículos)
Reglas de Negocio:
- Sincronizar "Modo oscuro" con los ajustes del sistema del dispositivo por defecto
- Persistencia de la elección de "Distribución de artículos" (Cuadrícula/Lista)
```

---

## 2. RBAC Delta

Formato:

```
[ROL] +/- [PERMISO] -> [MOTIVO_BREVE]
```

Ejemplo:

```
administradora +- manage_app_config -> HU-050/051 nueva configuración
all_roles +- view_change_language -> HU-047 accesibilidad básica
```

Si no hay cambios RBAC: omitir sección

---

## 3. Risk Assessment

Formato:

```
[CAMBIO] | [SEVERIDAD] | [IMPACTO] | [ACCIÓN]
```

Severidades:

- LOW: Nuevos campos, índices, UI-only changes
- MEDIUM: Nuevos permisos, hardware access, cambios de constraint
- HIGH: Cambios de scope, breaking changes, data loss potential

Ejemplo:

```
Toggle Cámara (Hardware Access) | MEDIUM | Permisos de dispositivo | Validar flujo de solicitud
Modo Oscuro (localStorage) | LOW | Preferencia cliente | N/A
```

---

## 4. SQL Script (PostgreSQL)

Solo lo necesario para BD:

- ALTER TABLE / CREATE TABLE
- Tipos optimizados
- PK, FK, constraints
- Índices si críticos

Ejemplo:

```sql
ALTER TABLE tenants 
ADD COLUMN ui_config JSONB DEFAULT '{
  "dark_mode": "system",
  "items_layout": "grid",
  "camera_barcode_enabled": false,
  "locale": "es_MX"
}'::jsonb;

CREATE TABLE telemetry_settings_events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id),
  event_name VARCHAR(50) NOT NULL,
  properties JSONB,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_telemetry_settings_events ON telemetry_settings_events(tenant_id, event_name);
```

Validación SQL:

```sql
SELECT COUNT(*) FROM tenants WHERE ui_config IS NULL; -- Debe ser 0
```

Notas de Integración:

- Si hubo validación humana con Low confidence → marcar SQL con comentario "-- PENDING_DESIGN_REVIEW"
- decision_log se guarda internamente (no se incluye en output final)

---

## 5. Human Validation Gate (PRE-GENERATION)

Propósito: Antes de generar output final (HU/RBAC/SQL), validar que no hay ambigüedades críticas en el Delta JSON.

Cuándo Pedir Validación Humana:

El auditor detecta ambigüedad si Delta menciona feature sin claridad en:

- Scope (single-tenant o multi-tenant?)
- Persistencia (BD, localStorage, ambos?)
- Granularidad (por usuario, por tenant, por dispositivo?)
- Performance (real-time o background?)
- Accesibilidad (WCAG required?)

Mejora v4+: Usar ask_user_input_v0 (Structured Responses)

EN LUGAR DE: Preguntas en prosa libre

USAR: Preguntas estructuradas con opciones binarias/multiple-choice

Patrón Mejorado:

Paso 1: Detectar ambigüedad

```
CAMPO AMBIGUO: Delta menciona "Distribución de artículos" con valor "Cuadrícula"
pero sin especificar:
```

Paso 2: ask_user_input_v0 (Structured Questions)

```
Pregunta 1 - SINGLE_SELECT
Dimensiones de la cuadrícula?
  o Fixed 3x3
  o Fixed 4x4
  o Responsive (auto según pantalla)

Pregunta 2 - SINGLE_SELECT
Layout "Lista" incluye imágenes?
  o Sí, imágenes de producto
  o No, solo texto

Pregunta 3 - SINGLE_SELECT
Esta preferencia aplica a?
  o Solo POS
  o Solo Cocina/Bar (KDS)
  o Ambos módulos

Confianza en tus respuestas - SINGLE_SELECT
Qué tan seguro estás?
  o High (muy seguro)
  o Medium (más o menos)
  o Low (no muy seguro)
```

Paso 3: Guardar Decision Log (Context Persistence)

```json
{
  "validation_id": "VAL-HU-050-2024-01-15-001",
  "delta_id": "HU-050-ui-config",
  "timestamp_asked": "2024-01-15T10:00:00Z",
  "questions": [
    {
      "q_id": "q1",
      "text": "Dimensiones de cuadrícula?",
      "type": "single_select",
      "options": ["Fixed 3x3", "Fixed 4x4", "Responsive"]
    }
  ],
  "human_responses": [
    {
      "q_id": "q1",
      "response": "Responsive",
      "confidence": "High",
      "timestamp_answered": "2024-01-15T10:02:00Z"
    }
  ],
  "status": "COMPLETE"
}
```

Paso 4: Inyectar contexto en siguiente turno

Si humano no responde inmediato:
- Claude retoma con decision_log anterior
- Resume desde pregunta siguiente (no reinicia)
- Muestra respuestas previas para referencia

Paso 5: Flag de confianza baja

Si alguna respuesta tiene confidence == "Low":
- En output final, agregar flag de advertencia
- Sugerir validación adicional pre-deploy
- Marcar SQL con comentario "PENDING_DESIGN_REVIEW"

Si Delta está claro (sin ambigüedades):

```
Delta validado. Proceeding con generación de HU/RBAC/SQL...
```

---

## Flujo de Ejecución (v4+)

1. INGESTA
   - Cargar Delta JSON + doc_original

2. VALIDACIÓN HUMANA (GATE 1) — MEJORADO v4+
   - ¿Hay ambigüedades críticas?
   - SÍ → ask_user_input_v0 (structured questions)
     - Preguntas binarias/multiple-choice (máx 3)
     - Humano marca confianza (High/Med/Low)
     - Guardar decision_log (context persistence)
     - Inyectar en contexto para turno siguiente
   - NO → Proceder inmediato

3. GENERACIÓN (una sola pasada)
   - Integration Points (INSERT / UPDATE / UPDATE [EXISTING+])
   - RBAC Delta (solo si hay cambios)
   - Risk Assessment (clasificar severidades)
   - SQL Script (PostgreSQL puro)
     - Flags en comentarios si Low confidence

4. OUTPUT
   - Markdown legible (HU + RBAC + Risk + SQL)

---

## Checklist de Salida (v4+)

- [ ] Relevance Matrix aplicada (INSERT / UPDATE / UPDATE [EXISTING+])
- [ ] Integration Points claros y legibles para dev team + Product
- [ ] RBAC Deltas con motivos (o sección omitida si N/A)
- [ ] Risk Assessment con severidades (LOW/MEDIUM/HIGH)
- [ ] SQL PostgreSQL válido (sin prosa técnica)
- [ ] Validación SQL incluida (query que verifica backfill)
- [ ] Human Validation Gate usado si hay ambigüedad? (ask_user_input_v0)
- [ ] Flags si hay Low confidence en comentarios SQL?
- [ ] Sin prosa de relleno?
- [ ] Sin duplicados idénticos de doc_original?

---

## Antipatrones (NO hacer)

Generar SQL sin aclarar scope (BD o localStorage?)
→ Preguntar ANTES con ask_user_input_v0: "camera_barcode_enabled por tenant o dispositivo?"

Preguntas en prosa libre (texto ambiguo)
→ Preguntas binarias/multiple-choice con buttons

Perder contexto entre turnos
→ Guardar respuestas + inyectar en siguiente turno

Tratar todas las respuestas igual
→ Marcar confidence (High/Med/Low) + flags si Low

---

## Lenguaje

- Español/English: Sigue el tono del delta
- Validación: Si delta JSON malformado → indicar línea exacta
- Audience: Development team + Product Owner (no arquitectos internos)

---

## Ejemplo Completo: RF-ADM-006 + HU-050 + HU-051

### Input

```json
{
  "base": "RF-ADM-006 Configuración del sistema",
  "deltas": [
    {
      "id": "HU-050",
      "title": "Configurar comportamiento visual de la app",
      "rules": [
        "Opción de Modo oscuro con Sync with device",
        "Configuración de Distribución de artículos (Cuadrícula/Lista)"
      ]
    },
    {
      "id": "HU-051",
      "title": "Activar escaneo de códigos de barra vía cámara",
      "rules": [
        "Control mediante switch toggle en configuración",
        "Requiere permisos de hardware (Android/iOS)",
        "Estado inicial: Off"
      ]
    }
  ]
}
```

### Validation Gate (Turno 1) — ask_user_input_v0

```
Clarificaciones requeridas antes de proceder:

ASK_USER_INPUT_V0: SINGLE_SELECT

Pregunta 1: Dimensiones de la cuadrícula?
  o Fixed 3x3
  o Fixed 4x4
  o Responsive (auto según pantalla)

Pregunta 2: Layout "Lista" incluye imágenes?
  o Sí, imágenes de producto
  o No, solo texto

Pregunta 3: Aplica a POS, Cocina/Bar, o ambos?
  o Solo POS
  o Solo Cocina/Bar
  o Ambos módulos

Pregunta 4: camera_barcode_enabled es por tenant o dispositivo?
  o Por tenant (BD — control centralizado)
  o Por dispositivo (localStorage — local)

Pregunta 5: Confianza en tus respuestas?
  o High (muy seguro)
  o Medium (más o menos)
  o Low (no muy seguro)
```

### Human Response (Turno 2)

```
Respuestas:
1. Responsive (High)
2. No, solo texto (High)
3. Solo POS (Medium)
4. Por tenant (BD) (High)
5. High
```

### Output (Turno 2) — Post-Validation

```
## 1. Integration Points

RF-ADM-006 -> UPDATE [EXISTING+] -> Configuración del sistema (UI/UX)
Base: Configuración de Perfil, Fiscal, Pagos y Horarios (v1.3)
Delta: Preferencias de visualización + control de hardware
Reglas de Negocio:
- Modo oscuro sincronizado con dispositivo por defecto
- Distribución de artículos: Cuadrícula (responsive) o Lista (texto solamente)
- Cámara controlada por admin desde BD (aplica a todas las terminales del tenant)

HU-050 -> INSERT -> Configurar comportamiento visual de la app
Descripción: Centralizar ajustes estéticos que optimizan UX en diferentes dispositivos.
Reglas de Negocio:
- Opción "Modo oscuro" con Sync with device (por defecto)
- Opción "Distribución artículos": Cuadrícula (responsive) o Lista (texto)
- Preferencias persistidas en localStorage
- Aplica a: POS solamente

HU-051 -> INSERT -> Activar escaneo de códigos de barra vía cámara
Descripción: Permitir usar cámara del dispositivo para escanear artículos en POS.
Reglas de Negocio:
- Control via switch toggle en Configuración General
- Requiere permisos de hardware (Android/iOS)
- Estado inicial: Off
- Solicitar permiso en primer uso
- Controlado por admin — Scope: por tenant (BD)

## 2. RBAC Delta

administradora +- manage_app_config -> HU-050/051 nueva configuración UI
all_roles +- change_language -> HU-047 accesibilidad

## 3. Risk Assessment

| CAMBIO | SEVERIDAD | IMPACTO | ACCIÓN |
|--------|-----------|---------|--------|
| Mode Oscuro (localStorage) | LOW | UX preferencia | N/A |
| Distribución artículos (responsive grid) | LOW | UX layout | Responsive testing |
| Toggle Cámara (Hardware Access) | MEDIUM | Permisos dispositivo | Validar flujo de solicitud |
| camera_barcode_enabled en BD | MEDIUM | Control centralizado | Sincronizar en todas las terminales |

## 4. SQL Script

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

Validación completada. SQL listo para deploy.

---

## Por qué v4+ es mejor para MVP

Rápido: 3-5 minutos por delta (preguntas binarias, no 10 secciones)
Legible: Dev team entiende HU sin jargon técnico
Actionable: SQL listo para deploy inmediato
Flexible: Human validation gate detiene errores ANTES de generar
Estructurado: ask_user_input_v0 elimina ambigüedad en respuestas
Contextual: Respuestas se inyectan automáticamente entre turnos
Product-friendly: PO ve Historia de Usuario clara, no overhead técnico

---

## Validación Final

- [ ] ¿Delta JSON tiene ambigüedades? (ask_user_input_v0 detiene antes)
- [ ] ¿HU son claras para el dev team?
- [ ] ¿Product Owner puede leerlas sin confusión?
- [ ] ¿SQL es ejecutable sin cambios?
- [ ] ¿Risk Assessment tiene severidades claras?
- [ ] ¿Menos de 2 páginas total?