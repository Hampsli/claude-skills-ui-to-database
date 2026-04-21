## Ejemplo 1: Login Form - Product Owner (Quick)

**Archivo:** `skills/ui-extractor/examples/example-login-po-quick.md`

```markdown
# UI Analysis: Login Form — Product Owner (Quick)

## Componentes

• Input: email | type="email", required, enabled
• Input: password | type="password", required, enabled
• Button: "Ingresar" | primary, enabled, type="submit"
• Link: "¿Olvidaste tu contraseña?" | secondary color, enabled
• Checkbox: "Recordarme en este dispositivo" | unchecked by default
• Text: error messages | color red, appears below inputs

## Datos Visibles

• Title: "Acceso a MiCafeteria" | h1 | branding
• Label: "Email" | form label
• Placeholder: "tu@email.com" | input hint
• Label: "Contraseña" | form label
• Placeholder: "Ingresa tu contraseña" | input hint

## Estados

• Input: normal (gray border) → focused (blue border) | on focus
• Input: normal → error (red border) | on validation error
• Button: enabled (blue) → disabled (gray) | while submitting
• Button: enabled (blue) → loading (spinner) | while submitting

## Controles de Acceso

• Ingresar: button | always visible | all users (unauthenticated)
• ¿Olvidaste?: link | always visible | all users

---

## User Stories

• HU-001 "User puede hacer login con email/password" | critical | Input+Button
• HU-002 "User puede resetear contraseña olvidada" | high | Link "¿Olvidaste?"
• HU-003 "User puede guardar credenciales para próximo login" | medium | Checkbox

## KPI Impact

• Email input: form_completion_rate | CRITICAL
• Button "Ingresar": login_conversion_rate | CRITICAL
• Link "¿Olvidaste?": password_reset_rate | medium

## Conversion Funnel

• Page stage: CONVERSION (authentication)
• Position: Step 1 of 1 (direct auth, no signup)
• Current conversion: 68%
• Risk elements:
  - 2 required fields might intimidate new users
  - Email validation may be too strict

## Abandonment Risks

• Email field: 12% drop | unclear requirement (is @micafeteria.com required?)
• Password field: 18% drop | strength requirement confusing (needs help text)
• Expected after optimization: 85%+
```

---

## Ejemplo 2: Checkout Form - UX Designer (Standard)

**Archivo:** `skills/ui-extractor/examples/example-checkout-designer-standard.md`

```markdown
# UI Analysis: Checkout Form — UX Designer (Standard)

## Componentes

• Section: order-summary | visible, sticky on mobile
• Input: card-number | type="text", maxlength="19", placeholder="1234 5678 9012 3456"
• Input: card-expiry | type="text", maxlength="5", placeholder="MM/YY"
• Input: card-cvv | type="text", maxlength="4", placeholder="CVC"
• Button: place-order | primary, enabled, type="submit"
• Alert: error-message | red background, appears on validation fail

## Datos Visibles

• Price: "$99.99" | total, bold, large
• Shipping fee: "$5.00" | secondary text
• Tax: "$8.50" | secondary text
• Subtotal: "$85.49" | secondary text

## Estados

• Card input: normal → focused (blue ring) → filled → error (red)
• Button: enabled (blue) → loading (spinner) → disabled (gray) during submission
• Error alert: hidden → visible (on validation fail)

## Controles de Acceso

• Place order: button | visible only if all required fields filled
• Edit order: link | always visible, appears in summary

---

## Accessibility (WCAG 2.1 AA)

Issues Found

• Card number input: no asterisk or "(required)" label | 1.3.1 Info+Relationship | HIGH
  Fix: Add "(required)" text or visual indicator

• Button focus: no visible focus ring | 2.4.7 Focus Visible | CRITICAL
  Fix: Add outline: 2px solid var(--focus-color) on :focus-visible

• Error messages: only color (red) to indicate error | 1.4.1 Use of Color | HIGH
  Fix: Add icon + accessible text description

• Form labels: not explicitly associated with inputs | 1.3.1 Info+Relationship | HIGH
  Fix: Use <label for="cardNumber"> or aria-label on inputs

• Placeholder text: insufficient contrast (3.2:1) | 1.4.3 Contrast (AA requires 4.5:1) | HIGH
  Fix: Use actual labels instead of placeholders, or increase color contrast

Passing Checks

✓ Button text is descriptive ("Place Order", not "Submit")
✓ Form has clear visual hierarchy
✓ Mobile layout is readable (no text overlap)

## Design System Compliance

Token Deviations

• Button color: hardcoded #2ecc71 | spec says var(--primary) | ISSUE: hardcoded hex
  Fix: Use CSS variable

• Input padding: 12px | spec says 16px | ISSUE: spacing cramped
  Impact: Touch targets too small on mobile

• Border radius: 4px | spec says 8px | ISSUE: inconsistent with other forms
  Fix: Update to 8px across all inputs

• Font size: 14px (spec: 16px for inputs) | ISSUE: too small for mobile
  Accessibility risk: hard to read on small screens

Compliant Elements

✓ Typography: heading (font-weight: 600), body (regular)
✓ Spacing: margins use 8px, 16px increments
✓ Colors: primary (#3498db) is correct

## Missing Interaction States

• Card input: error state | current: only red border | expected: red border + error icon + error text
• Button: loading state | current: no visual feedback | expected: disabled + spinner + "Processing..."
• Card input: success state | current: no indication | expected: checkmark icon when valid

## Responsive Design

Mobile (<480px)

• Card input: overflows text | width needs max-width: 100%
• Buttons: full width | OK, good for touch
• Summary: overlaps form on landscape | fix: use CSS grid for responsive layout

Tablet (768px)

• Card fields: should be inline (card + expiry + cvv) | currently stacked
• Summary: can be sidebar | currently full width above form

Desktop (1024px+)

• Layout: OK, summary on right, form on left
• Max width: none specified | should add max-width: 600px to form

## Dark Mode

Current Issues

• Placeholder text: color #999 on light background → #666 on dark background | ISSUE: disappears
  Fix: Use #aaa on dark mode

• Error text: color #c33 on light → #e77 on dark | ISSUE: too bright, hard on eyes
  Fix: Use #ff6b6b (less saturated red)

• Button background: #2ecc71 on light → too bright on dark | ISSUE: glowing effect
  Fix: Darken to #27ae60 or adjust opacity
```

---

## Ejemplo 3: Payment Form - Data Analyst (Full)

**Archivo:** `skills/ui-extractor/examples/example-payment-analyst-full.md`

```markdown
# UI Analysis: Payment Form — Data Analyst (Full)

## Componentes

• Input card: type="text", maxlength="19"
• Input expiry: type="text", maxlength="5"
• Input CVV: type="text", maxlength="4"
• Button place-order: primary, enabled
• Promo input: type="text"

## Datos Visibles

• Price: "$99.99" | total
• Promo field: "SUMMER20" | optional

## Estados

• Card input: normal → focused → error
• Button: enabled → loading → disabled

---

## KPI Impact

• Card field: payment_field_completion_rate | CRITICAL
• Place order button: checkout_conversion_rate | CRITICAL
• Promo code: promo_adoption_rate | medium

## Conversion Funnel

• Position: Step 3 of 3 (final)
• Current: 62%
• Risk: card field has high abandonment

---

## Events to Track (GA4 Format)

Payment Form Interactions

• Input card:
  - form_field_focused | {field: "card_number", step: "payment_v1"}
  - form_field_changed | {field: "card_number", chars_entered: N}
  - form_field_error | {field: "card_number", error_type: "invalid_format"}

• Input expiry:
  - form_field_focused | {field: "card_expiry", step: "payment_v1"}
  - form_field_changed | {field: "card_expiry", value: "MM/YY"}

• Input CVV:
  - form_field_focused | {field: "card_cvv", step: "payment_v1"}

• Input promo:
  - form_field_changed | {field: "promo_code", code: "SUMMER20"}
  - promo_applied | {promo_code: "SUMMER20", discount_percent: 10}

Form Submission

• Button place-order:
  - checkout_initiated | {cart_total: 99.99, promo_applied: true, payment_method: "card"}
  - payment_processing | {gateway: "stripe", amount: 99.99, currency: "USD"}

Error Handling

• Card error:
  - validation_error | {error_type: "card_declined", error_code: "insufficient_funds"}

• Timeout:
  - timeout_error | {timeout_seconds: 30, step: "payment_processing"}

Success

• Order placed:
  - checkout_completed | {order_id: "ORD-12345", total: 99.99, payment_method: "card"}
  - confirmation_shown | {order_id: "ORD-12345"}

---

## Form Abandonment Risks

Per-Field Analysis

| Field | Completion % | Error % | Abandon % | Cause |
|-------|-------------|---------|-----------|--------|
| Card | 72% | 2% | 26% | Security concerns? Too many fields? |
| Expiry | 70% | 8% | 22% | Confused about format (MM/YY)? |
| CVV | 68% | 12% | 20% | CVV location unclear? |
| Promo | 45% | 5% | 50% | Not required, lower priority |

Stage-Level Abandonment

• Checkout page load: 100% → 78% (22% drop at page entry)
  Cause: Page takes >3s to load?

• After filling card: 78% → 52% (26% drop after card completion)
  Cause: Security warnings? "Processing..." wait time?

• Final submission: 52% → 31% (21% drop after clicking place order)
  Cause: Payment declined? Timeout?

---

## Funnel Position

• Page: Checkout - Payment Step
• Position: Step 3 of 3 (final)
• Conversion (checkout start → order complete): 62%
• Industry benchmark: 45-50% (e-commerce), 55-65% (POS/enterprise)
• Status: Above average

---

## Per-Field Metrics (Baseline)

BASELINE (Current):

• card_field_completion: 72%
• card_field_error_rate: 2% (of completions)
• card_field_avg_time: 18 seconds
• promo_field_completion: 45%
• promo_adoption_rate: 15% (of applicable users)
• form_submission_success: 68% (of submissions)
• payment_processing_avg_time: 2.3s
• timeout_rate: 1.2% (>30s attempts)

TARGET (After optimization):

• card_field_completion: 90%+
• promo_adoption: 30%+
• form_submission_success: 85%+
• timeout_rate: 0.5%

---

## Key KPIs to Measure

Primary KPIs

checkout_conversion_rate
- Definition: (Orders completed) / (Users who reached checkout)
- Current: 62%
- Target: 75%+
- Window: Daily

payment_field_completion_rate
- Definition: (Users who filled card field) / (Users who started form)
- Current: 72%
- Target: 90%+
- Window: Daily

order_abandonment_rate
- Definition: (Started checkout) / (Completed)
- Current: 38%
- Target: 25%
- Window: Daily

Secondary KPIs

promo_adoption_rate
- Definition: (Orders with promo applied) / (Total orders)
- Current: 15%
- Target: 25%+

payment_error_rate
- Definition: (Payment declines + timeouts) / (Submission attempts)
- Current: 3.4%
- Target: <2%

form_completion_time
- Definition: Time from page load to order placed
- Current: ~120 seconds
- Target: <90 seconds
```

---

## Template Output PO (Quick)

**Archivo:** `skills/ui-extractor/templates/output-template-po-quick.md`

```markdown
# UI Extract Template: Product Owner (Quick)

---

## Componentes

• [TYPE]: [ATTRIBUTES] | [STATE]

## Datos Visibles

• [ELEMENT]: "[VALUE]" | [TYPE] | [PURPOSE]

## Estados

• [ELEMENT]: [CURRENT] → [ALT] | [TRIGGER]

## Controles de Acceso

• [ACTION]: [ELEMENT] | [PERMISSION] | [VISIBLE_FOR]

---

## User Stories & HU

• [HU-XXX] [Story name] | [priority] | [affected_element]

## KPI Impact

• [ELEMENTO]: [MÉTRICA] | [IMPACTO]

## Conversion Funnel

• Page stage: [STAGE]
• Position: Step N of M
• Current conversion: [%]
• Risk elements: [LIST]

## Abandonment Risks

• [ELEMENTO]: [DROP_%] | [LIKELY_CAUSE]

---

Generated by: UI Extractor v2.0 | Role: [ROLE] | Level: [Level]
Time: [~X minutes]
```

---

## Resumen: Ejemplos para GitHub

| Archivo | Rol | Tipo | Líneas |
|---------|-----|------|--------|
| `example-login-po-quick.md` | PO | Markdown | 75 |
| `example-checkout-designer-standard.md` | Designer | Markdown | 150 |
| `example-payment-analyst-full.md` | Analyst | Markdown | 200 |
| `output-template-po-quick.md` | PO | Template | 40 |

---