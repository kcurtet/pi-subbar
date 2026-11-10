# Ledger — plan: 002 quota tool

Spec: docs/specs/002-quota-tool/spec.md, aprobada en triage de #1 (2026-11-10). Issue: #1.

## Decisiones (spec/triage)
- Tool `quota` (registerTool, una vez al cargar): cache por defecto, `refresh?: boolean` → `refreshUsage(state, force)` (bypass TTL + dedup in-flight, nunca petición paralela).
- Veredicto = peor ventana de TOKENS (5h/7d) por umbrales del footer (`colorFor`); MCP mensual informativo (otro presupuesto, no lo consumen los turnos de coding).
- `wait_quota_restart` fuera de scope (bloqueante = anti-patrón en tool call; issue separada si falta tras uso real).
- No-zai: error explicativo sin churn de registro; degradación stale "stale 3m: HTTP 429"; nunca lanza ni vacío.

## Tareas
- [x] Builder (herdr quota-impl-2, TDD): lib.ts pura (quotaVerdict/verdictText/formatAge/quotaToolText) + glue index.ts + README + 11 tests → 9e44a9c (34/34).
- [x] Review 2 ejes (contexto fresco): Estándares 0 duras/4 judgement calls; Spec fiel, MERGE-worthy, flag typebox.
- [x] Fixes post-review → c4ac82c (34/34): DRY expired→0% vía windowPercent; comparator sin score; tipo window sin rama muerta; qUsage delega en usage(); typebox en peerDependencies.

## Rulings
- Ruling builder-check: mi caso límite original decía "refresh:true con dato <TTL devuelve cache" — FALSO sobre el código: `force=true` bypasea TTL y fetchea. Corregido a lo decidido en triage (fetch real + dedup). Coste de equivocarse: el agente jamía vería dato fresco tras 429.
- Ruling spec: MCP fuera del veredicto (decisión del mantenedor) — falso critical si el presupuesto MCP (externo al coding) se agota solo.
- Ruling review: no DRY-ear `windowSegments`/`subLine` preexistentes (footer//sub fuera de scope de la spec).

## Minors diferidos
- Regla expired→0% sigue duplicada en `windowSegments`/`subLine` (preexistente, footer intacto por scope).
- Smoke live de la tool en sesión pi interactiva con clave zai real (pendiente tras merge — /reload o reinstalar).

## Cierre
- Suite 34/34 en rama. Veredicto reviews: MERGE (Estándares sin duras tras fixes; Spec fiel).
