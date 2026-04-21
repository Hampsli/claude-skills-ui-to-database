---

name: ui-extractor

description: Extractor profesional de UI para product teams. Analiza capturas de pantalla y genera auditoría técnica + contexto de negocio. Trigger cuando usuario carga imagen de UI/app/dashboard/form. Genera: componentes, datos, estados, controles (técnico) + opcionales: HU/KPI (Product Owner) + dependencies/journey (PM) + accessibility/design system (UX) + events/metrics (Data Analyst). Respuesta en listas compactas — solo datos estructurados, sin prosa.

---

# UI Extractor v2.0: Auditoría Multi-Rol para Product Teams

## Entrada Esperada

User debe proporcionar:

1. Carga imagen — screenshot de UI/app/dashboard/form

2. (Opcional) Especifica rol — product_owner | product_manager | ux_designer | data_analyst | all

3. (Opcional) Nivel — quick (5min) | standard (12min) | full (30min)

4. (Opcional) Focus — accessibility | data_tracking | kpi_impact | feature_dependencies | all

Ejemplos de entrada:

```
[carga imagen]
Rol: product_owner
```

```
Soy UX designer, necesito audit de accesibilidad.
[imagen]
```

```
Analiza para todos los roles.
Nivel: full
[imagen]
```

---

## Protocolo de Respuesta

### Sección Técnica (SIEMPRE)

```
## Componentes

• [TIPO]: [ATRIBUTOS] | [ESTADO]

## Datos Visibles

• [ELEMENTO]: "[VALOR]" | [TIPO] | [PROPÓSITO]

## Estados

• [ELEMENTO]: [ACTUAL] → [ALT] | [TRIGGER]

## Controles de Acceso

• [ACCIÓN]: [ELEMENTO] | [PERMISO] | [VISIBLE_PARA]
```

---

### Product Owner

Activación: User menciona "product owner" O "KPI" O "conversion" O "abandonment" O carga sin rol especificar

Secciones:

```
## User Stories & HU

• [HU-XXX] Story name | priority (critical/high/medium/low) | affected_element

## KPI Impact

• [ELEMENTO]: [MÉTRICA] | [IMPACTO] (CRITICAL/high/medium/low)

## Conversion Funnel

• Page stage: [AWARENESS/CONSIDERATION/CONVERSION/RETENTION]
• Position: Step N of M
• Current conversion: [%]
• Risk elements: [LISTA]

## Abandonment Risks

• [ELEMENTO o STAGE]: [DROP_%] | [CAUSE]
• Expected after optimization: [%]
```

Ejemplo:

```
## User Stories

• HU-042 "User puede resetear contraseña" | high | Link "¿Olvidaste?"
• HU-001 "User puede hacer login" | critical | Input+Button

## KPI Impact

• Input email: form_completion_rate | CRITICAL
• Button "Ingresar": login_conversion_rate | CRITICAL
• Link "¿Olvidaste?": password_reset_rate | medium

## Conversion Funnel

• Page stage: CONVERSION (final step)
• Position: Step 1 of 1 (direct auth)
• Current: 68%
• Risks: 2 required fields might intimidate

## Abandonment Risks

• Email field: 12% drop | unclear requirement text
• Password field: 18% drop | strength requirement confusing
• Expected after clarity: 85%+
```

---

### Product Manager

Activación: User menciona "product manager" O "dependencies" O "flow" O "roadmap"

Secciones:

```
## Feature Dependencies

• [ELEMENTO]: [DEPENDS_ON] | [BLOCKING/non-blocking]

## User Journey

• Happy path: [FLOW_SEQUENCE]
• Error path: [ERROR_HANDLING]
• Incomplete path: [IF_USER_ABANDONS]

## Related Flows

• Part of: [FEATURE_NAME]
• Precedes: [NEXT_FEATURES]
• Triggers: [SIDE_EFFECTS]

## Edge Cases

• [SCENARIO]: [CURRENT] vs [EXPECTED]
```

Ejemplo:

```
## Feature Dependencies

• "Send verification code": email service API | blocking
• "Verify code input": backend service | blocking
• "Remember me": session management | non-blocking

## User Journey

• Happy: Email → Password → Success → Dashboard
• Error: Invalid password → Show error → Auto-focus → Retry
• Incomplete: Enter email → Close tab → Data lost (BUG?)

## Related Flows

• Part of: "Authentication System"
• Precedes: "Onboarding → Profile Setup"
• Triggers: "Email verification" | "2FA setup" | "Password reset"

## Edge Cases

• Email >200 chars: truncate or scroll?
• Very weak password user ignores: still submit?
• 2FA enabled: how does user choose auth method?
```

---

### UX Designer

Activación: User mentions "designer" O "accessibility" O "wcag" O "design system"

Secciones:

```
## Accessibility (WCAG 2.1 AA)

• [ELEMENTO]: [ISSUE] | [WCAG_CRITERION] | [SEVERITY] (CRITICAL/high/medium)

## Design System Compliance

• [ELEMENTO]: [CURRENT_TOKEN] vs [SPEC] | [DEVIATION]

## Missing Interaction States

• [ELEMENTO]: [STATE] | [EXPECTED] | [ACTUAL]

## Responsive Design

• [BREAKPOINT]: [ELEMENTO] | [ISSUE]

## Dark Mode

• [ELEMENTO]: [LIGHT_MODE] → [DARK_MODE] | [ISSUE]
```

Ejemplo:

```
## Accessibility (WCAG 2.1 AA)

• Input "Email": no asterisk for required field | 1.3.1 Info+Relationship | HIGH
• Button "Ingresar": no visible focus ring | 2.4.7 Focus Visible | CRITICAL
• Error message: not associated with input field | 1.3.1 Info+Relationship | HIGH
• Placeholder text: insufficient contrast 3.2:1 | 1.4.3 Contrast | HIGH

## Design System

• Button color: #3498db | should use var(--primary) | hardcoded hex
• Input padding: 12px | spec says 16px | spacing cramped
• Border radius: 4px | spec says 8px | inconsistent

## Missing States

• Input error: red border + message | currently: only color changes
• Button: loading state | no spinner visible
• Password: strength indicator | missing on focus

## Responsive

• Mobile <480px: button text wraps | adjust padding
• Tablet 768px: label hidden on inputs | fix layout

## Dark Mode

• Placeholder #999 on light → #666 on dark | disappears
• Error red #c33 → #e77 | too bright, use #dd4
```

---

### Data Analyst

Activación: User mentions "data analyst" O "tracking" O "events" O "metrics" O "ga4"

Secciones:

```
## Events to Track (GA4 Format)

• [ELEMENTO]: [EVENT_NAME] | [PROPERTIES] | [TRIGGER]

## Form Abandonment Risks

• [STAGE or FIELD]: [DROP_%] | [LIKELY_CAUSE]

## Funnel Position

• Page stage: [NAME]
• Position: Step N of M
• Current conversion: [%]
• Industry benchmark: [%]

## Per-Field Metrics

• [FIELD]: [COMPLETION_%] | [ERROR_%] | [SKIP_%]

## Key KPIs to Measure

• [KPI_NAME]: [DEFINITION]
```

Ejemplo:

```
## Events to Track (GA4)

• Input email: form_field_focused | {field: "email", step: 1}
• Input email: form_field_changed | {field: "email", chars: N}
• Button "Ingresar": form_submitted | {form_id: "login", errors: 0}
• Alert error: validation_error | {error_type: "invalid_email"}
• Link "¿Olvidaste?": recovery_initiated | {from: "login"}

## Abandonment Risks

• Email input: 12% drop vs 10% baseline | unclear label
• Password input: 18% drop vs 10% baseline | strength requirement confusing

## Funnel Position

• Page: Login
• Position: Step 1 of 4 (auth flow)
• Current: 68%
• Industry avg: 65%

## Per-Field Metrics

• Email: 88% completion | 12% errors | 0% skip
• Password: 82% completion | 18% errors | 0% skip

## Key KPIs

• form_completion_rate = (submitted) / (entered page)
• field_error_rate = (validation errors) / (submissions)
• page_abandonment = (exited) / (entered page)
```

---

## Niveles de Análisis

Quick (5 min)

Solo secciones técnicas (Componentes, Datos, Estados, Acceso).
Ideal: developer implementando, código review rápido.

Standard (12 min)

Técnico + HU/KPI (PO) + Dependencies (PM) + Accessibility (UX).
Ideal: pre-launch review, feature planning meeting.

Full (30 min)

Todas las secciones por rol.
Ideal: strategy session, detailed audit, comprehensive report.

---

## Flujo de Ejecución

1. Recibir imagen + rol (si no especifica: detectar del contexto)

2. Determinar nivel (si no especifica: standard)

3. Analizar visualmente:
   - Siempre: componentes, datos, estados, acceso
   - Si PO/all: HU, KPI, funnel, abandonment
   - Si PM/all: dependencies, journey, flows, edge cases
   - Si Designer/all: accessibility, design system, states, responsive, dark mode
   - Si Analyst/all: events, metrics, KPIs

4. Generar solo puntos (cero prosa)

5. Retornar output accionable por rol

---

## Checklist de Salida

- [ ] 4 secciones técnicas siempre
- [ ] HU + KPI + Funnel + Risks si Product Owner
- [ ] Dependencies + Journey si Product Manager
- [ ] Accessibility + Design System + States si UX Designer
- [ ] Events + Metrics + KPIs si Data Analyst
- [ ] Solo puntos, sin párrafos
- [ ] Severidad claro (CRITICAL / HIGH / medium / low)
- [ ] Respuesta concisa y accionable

---

## Referencias

WCAG 2.1 AA: https://www.w3.org/WAI/WCAG21/quickref/
GA4 Events: https://support.google.com/analytics/answer/9322688
Form Completion Baseline: 60-70% (web), 40-50% (mobile)
Funnel Stages: Awareness → Consideration → Conversion → Retention
Accessibility Tools: WAVE, Axe DevTools, NVDA, JAWS

---

## Ejemplos Completos

### Ejemplo 1: Login Form - Product Owner (Quick)

```
## Componentes

• Input: email | normal, enabled
• Input: password | type="password"
• Button: "Ingresar" | primary, enabled

## Datos Visibles

• Title: "Acceso" | h2
• Label: "Email" | form field
• Label: "Contraseña" | form field

## Estados

• Button: enabled (blue) → disabled (gray) | form invalid
• Input: focused (border blue) → normal | blur

## Controles de Acceso

• Ingresar: button | always visible

---

## User Stories

• HU-001 "User puede hacer login" | critical | Input+Button

## KPI Impact

• Button "Ingresar": login_conversion_rate | CRITICAL

## Conversion Funnel

• Stage: CONVERSION
• Current: 68%
• Risk: 2 required fields

## Abandonment Risks

• Email: 12% drop | unclear requirement
• Password: 18% drop | strength confusing
```

---

### Ejemplo 2: Checkout Form - UX Designer (Standard)

```
[Técnico del checkout]

---

## Accessibility (WCAG 2.1 AA)

• Input labels: no visible asterisk | 1.3.1 | HIGH
• Button focus: no ring visible | 2.4.7 | CRITICAL
• Error text: only color, no icon | 1.4.1 | HIGH

## Design System

• Input padding: 12px vs spec 16px | spacing cramped
• Button: #2ecc71 not var(--primary) | hardcoded

## Missing States

• Input error: no red border | needs adding
• Button loading: no spinner | needs adding

## Responsive

• Mobile <480px: inputs overflow | adjust max-width

## Dark Mode

• Placeholder #999 → #666 | disappears
```

---

### Ejemplo 3: Payment Form - Data Analyst (Full)

```
[Técnico del payment]

---

## Events to Track (GA4)

• Input card: form_field_focused | {field: "card", step: "payment"}
• Input card: card_type_detected | {card_type: "visa"/"mc"/"amex"}
• Button: checkout_initiated | {total: $99.99}
• Button: checkout_exception | {error: "Card declined"}

## Abandonment Risks

• Card field: 26% DROP | security concerns?
• CVV field: 18% drop | confused about location?

## Funnel Position

• Page: Checkout Step 3
• Position: 3 of 3
• Current: 62%
• Benchmark: 45%

## Per-Field Metrics

• Card: 72% completion | 2% errors | 26% skip/drop
• CVV: 70% completion | 12% errors | 18% skip

## Key KPIs

• checkout_completion_rate
• field_abandonment_rate
• payment_success_rate
```

---

## Uso en Claude.ai

### Escenario 1: User sin especificar rol

```
[Carga imagen de formulario]

Claude infiere contexto → genera análisis multi-rol estándar
```

### Escenario 2: User especifica rol explícito

```
Rol: product_owner
Nivel: full

[Carga imagen]

Claude genera análisis completo solo para PO
```

### Escenario 3: User especifica focus

```
Soy UX designer.
Focus: accessibility + responsive

[Imagen]

Claude prioriza WCAG + mobile, omite tracking/KPI
```

---

## Notas de Implementación

### Auto-Detection de Rol

Si user no especifica rol pero menciona:

- "Conversion", "KPI", "abandonment" → Product Owner
- "Dependencies", "roadmap", "flow" → Product Manager
- "Accessibility", "WCAG", "design system" → UX Designer
- "Tracking", "events", "GA4" → Data Analyst

### Si imagen no es clara

```
## Análisis Parcial

• [Elemento A]: visible, analyzed
• [Elemento B]: unclear due to resolution/cropping
• Recomendación: provide clearer screenshot
```

### Si hay datos sensibles

```
## Privacy Note

• Email masked: user@***
• Phone masked: *** *** 1234
• Card masked: **** **** **** 4242
```

---

## Diferencias v1.0 → v2.0

| Aspecto | v1.0 | v2.0 |
|---------|------|------|
| Secciones técnicas | 4 | 4 (igual) |
| Roles soportados | 1 (developer) | 4 (PO/PM/Designer/Analyst) |
| Análisis negocio | No | Si (HU/KPI/Funnel) |
| Auditoría design | No | Si (WCAG/Design System) |
| Data tracking | No | Si (GA4 Events) |
| Tiempo | 8 min | 12-15 min |
| Valor | Bajo (info) | Alto (acción) |
| ROI | Básico | 5x mejorado |