# 002 — Tool `quota` para el agente

Spec para [issue #1](https://github.com/kcurtet/pi-subbar/issues/1). Estado: builder-check OK (2 preguntas resueltas: refresh=bypass TTL con dedup; mcp fuera del veredicto).

## Contexto

pi-subbar ya conoce la cuota del plan coding de Z.ai/GLM: fetchea
`/api/monitor/usage/quota/limit` cada 60s, cachea `ZaiUsage` (ventana 5h,
semanal, MCP mensual, resets) con TTL de 30s, dedup in-flight y refresh
forzado tras 429/5xx. Ese estado hoy solo llega al humano (footer + `/sub`).
El agente que consume la cuota no tiene acceso a él: descubre el límite al
chocar con un 429, a mitad de una tarea.

## User story

**Como** agente de código corriendo con un provider zai (zai-coding-cn, zai,
zai-anthropic), **quiero** una tool `quota` que devuelva el estado de mi cuota (plan,
ventanas 5h y 7d —la semanal puede no existir según plan/API— con % usado
y tiempo hasta reset, MCP mensual) junto
a un veredicto derivado, **para** decidir por mí mismo si paro o aflojo el
ritmo antes de chocar con el rate limit, sin esperar a que un humano me lo
diga.

## Requisitos

1. **Tool `quota`** registrada vía `pi.registerTool` en la extensión
   (namespace de la extensión en el nombre si procede, para evitar
   colisiones). Único parámetro: `refresh?: boolean`.
2. **Lectura de cache** por defecto: devuelve el `ZaiUsage` cacheado con su
   edad (sin fetch). Con `refresh: true` fuerza fetch reutilizando el dedup
   in-flight/TTL existente (`refreshUsage`), nunca un fetch paralelo extra.
3. **Salida textual** con: plan (si existe), una línea por ventana (5h,
   7d si existe, mcp si existe) con % usado y ↻tiempo-hasta-reset, edad del
   dato, y un **veredicto** derivado.
4. **Veredicto** = peor de las **ventanas de tokens** presentes (5h, 7d), con
   los umbrales del footer: `ok` (<75%), `caution` (75–89%, "aflojar
   ritmo"), `critical` (≥90%, "no empezar trabajo nuevo; reset en X"). La
   ventana MCP mensual es otro presupuesto (no lo consumen los turnos de
   coding): se muestra informativa y NO participa en el veredicto. Texto
   corto y explícito, pensado para que un modelo pequeño lo parsee sin
   ambigüedad.
5. **Degradación**: si el fetch está fallando, devolver último dato conocido
   + edad + error ("stale 3m: HTTP 429"). Sin cache y sin dato: devolver el
   error como texto. Nunca lanzar excepción al agente ni devolver vacío.
6. **Provider no-zai**: la tool sigue registrada; responde "provider activo X
   no es zai; quota no disponible" (error explicativo, sin churn de
   registro en `model_select`).
7. **Descubrimiento**: `promptSnippet` + una `promptGuidelines` que nombre
   `quota` explícitamente (p.ej. "Call quota when the user asks about GLM
   rate limits or before starting long multi-step work").

## No-objetivos

- `wait_quota_restart` o cualquier espera bloqueante: fuera. El veredicto ya
  reporta el reset; si falta, issue separada.
- Exponer cuota por streaming/middleware, cambiar el footer o `/sub`.
- Umbrales configurables.

## Criterios de aceptación (Given/When/Then)

- **G** sesión con provider zai y cache poblado **W** el agente llama `quota`
  **T** texto con plan, ventanas y veredicto correcto según umbrales
  (<75/75–89/≥90).
- **G** veredicto con ventanas asimétricas (5h al 40%, 7d al 95%) **T**
  veredicto `critical` (peor ventana de tokens gana).
- **G** ventana MCP mensual ≥90% pero tokens ok (5h 30%, 7d 50%) **T**
  veredicto `ok`; la línea mcp se muestra con su % informativo.
- **G** llamada con `refresh: true` mientras hay fetch in-flight **T**
  devuelve el resultado de ese fetch (dedup), sin segunda petición HTTP.
- **G** fetch fallando con cache previa **T** último dato + edad + error, con
  marca de stale.
- **G** provider no-zai **T** mensaje explicativo, la tool no desaparece del
  toolset.
- **G** respuesta de la API sin ventana semanal (caso visto en vivo: solo 5h
  + TIME_LIMIT) **T** la salida omite la 7d y el veredicto se calcula solo
  con las ventanas presentes.

## Casos límite

- Ventana expirada (`resetsAtMs <= now`): tratar como 0% como hace el footer.
- Cache vacía y provider zai aún sin primer fetch: devolver "fetching…" o
  forzar el primer fetch — a criterio del builder.
- `refresh: true`: mapea a `refreshUsage(state, true)` — bypass del TTL y nueva
  petición HTTP, pero SIEMPRE reutilizando el dedup in-flight (si hay un
  fetch en curso, se espera el suyo; nunca una segunda petición paralela).
  Con `refresh: false`/ausente aplica el TTL de 30s.

## Decisiones de implementación

- Reutilizar `state.usage`, `state.error`, `state.lastFetchAt` y
  `refreshUsage` de `index.ts`; la tool es una capa de lectura/formateo
  encima, no nueva infraestructura de fetch.
- Formato numérico reutilizado de `lib.ts` (`until`, `formatResetClock`,
  `barCells` si conviene): mantener una sola fuente de verdad de formato.
- El render de la llamada (custom renderer) queda a criterio del builder.

## Queda a criterio del builder

- Redacción exacta del bloque de salida (mientras cumpla requisito 3-4).
- Si el fetch inicial se fuerza ante cache vacía o se responde "fetching…".
- Tests: mismos `node --test` TS del repo; alcance mínimo = formateo y
  veredicto en `lib.ts` (lógica pura), tool como pegamento fino.

## Preguntas abiertas

- Ninguna (resueltas en triage 2026-11-10: nombre `quota`, cache+refresh,
  error explicativo no-zai, veredicto incluido, wait fuera de scope).
