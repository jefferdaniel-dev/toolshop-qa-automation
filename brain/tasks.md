# Backlog

Estados: `pending` · `in_progress` · `blocked` · `done`
Responsable: **usuario** (requiere tu cuenta, instalación con admin o datos privados) · **agente** (vía `/hiruzen`).

**Siguiente: ninguna.** T6 en pausa por decisión del usuario (2026-11-19). Orden acordado: T15 → T16 → T17 → T5 → T18 → T6.

## Fase 0 — Preparación del entorno
Cada herramienta se instala justo antes de la fase que la usa.

| Id | Qué | Responsable | Se necesita en | Estado |
|---|---|---|---|---|
| P1 | `.env` con `BASE_URL=https://practicesoftwaretesting.com` (ver D12) y `TEST_USER_EMAIL`/`TEST_USER_PASSWORD` | usuario | Fase 1 | `done` |
| P2 | Python (se usa el 3.15 instalado, ver D7) + Chromium de Playwright | — | Fase 1 | `done` |
| P3 | Repo en GitHub (público): https://github.com/jefferdaniel-dev/toolshop-qa-automation | agente con `gh`, previa confirmación | Fase 3 | `done` |
| P4 | Cuenta Supabase + conector Supabase en Claude | usuario | Fase 4 | `pending` |
| P5 | Cuenta Vercel/v0 + conectores Vercel y v0 en Claude | usuario | Fase 5 | `pending` |
| P6 | Docker Desktop (requiere admin y WSL2) | usuario | Fase 2 | `pending` |
| P7 | API key gratuita de Grok en `.env` (sin valor real en `.env.example`) | usuario | Fase 6 | `pending` |

Ya disponible: Git, Node/npm, GitHub CLI con sesión iniciada (scopes `repo`, `workflow`).

## Fase 1 — MVP tests (local)

Sitio principal: Toolshop (`BASE_URL`). Smoke secundario: reuse.cl (`REUSE_URL`), ver D12.
Las tareas T2–T4 y T6 parten de una grabación de codegen del usuario en `recordings/<id>.py` (ver D8). Grabaciones T2, T3 y T4 listas (T4 grabó login; se reemplaza por compra como invitado, D14).

Tareas T1, T2, T3, T4, T5, T7, T8, T9, T10, T11, T12, T13, T14, T15, T16, T17, T18: `done`; el detalle está en `brain/archivo/tareas-fase1.md`.

### T6 · Smoke de reuse.cl — `blocked` (en pausa por decisión del usuario, 2026-11-19)
Criterio de aceptación:
- Escenario con tag `@smoke_reuse`: abrir la home de `REUSE_URL` y buscar un término genérico muestra al menos un resultado.
- Sin carrito ni checkout. Excluido por defecto; solo corre a demanda (`-m smoke_reuse` o equivalente).
- `REUSE_URL` documentada en `.env.example` sin valor.

## Fases siguientes (se detallan al cerrar la anterior)
Orden acordado con el usuario (2026-11-19). Meta: un sistema todo en uno para lanzar pruebas desde la web y recibir el resultado explicado de forma amigable.
- Fase 2: Docker — imagen reproducible para correr las pruebas local igual que en CI.
- Fase 3: GitHub Actions — CI en push/PR + ejecución a demanda (`workflow_dispatch`), reporte como artefacto, revisando que no publique capturas sensibles.
- Fase 4: Supabase — tabla de corridas; el workflow guarda resultados; autenticación y login.
- Fase 5: Front en Vercel (Next.js) — diseño con Claude Design (D5), lanzar una prueba con pasos simples, dispara el workflow, historial, experiencia de espera (D6).
- Fase 6: Agente con LangGraph — usa la API gratuita de Grok para lanzar la prueba e interpretar el resultado.
- Fase 7: Evals — medir a cada agente del flujo con casos y resultados esperados.
- Fase 8: Skills y mejora cíclica — convertir partes del flujo en skills y volver a correr los evals para mejorarlos.
- Fase 9: Demo propia de ecommerce — tienda pequeña para practicar sin riesgo sobre un sitio real.
