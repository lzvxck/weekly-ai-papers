# Incidentes

Semanas en las que el scan no pudo completarse. Una entrada por corrida fallida, para que una semana faltante quede visible en el repo y no dependa de revisar la UI de la rutina.

Formato: fecha del lunes — causa — qué se hizo.

<!-- entradas nuevas van al final -->

- **2026-08-10** — Egress de red bloqueado para WebFetch: el proxy devolvió `EGRESS_BLOCKED` en `export.arxiv.org` (API, http y https), `arxiv.org` (listado cs.CL/recent) y `huggingface.co/papers`; `example.com` como control también falló, o sea que el bloqueo es total y no específico de arXiv. WebSearch sí respondió pero solo devolvió papers fuera de la ventana 2026-08-03/2026-08-10 (IDs `2508.*`, `2605.*`, `2607.04319`, ninguno `2608.*`) y sin fecha ni abstract verificables. — Sin archivo semanal; `seen.md` intacto.
- **2026-08-24** — Egress de red bloqueado para WebFetch: el proxy devolvió `EGRESS_BLOCKED` en `export.arxiv.org` (API, http y https), `arxiv.org` (`/list/cs.CL/recent` y `/abs/<id>`), `huggingface.co/papers`, `www.alphaxiv.org` y `api.semanticscholar.org`; `example.com` como control también falló, o sea bloqueo total y no específico de arXiv. Confirmado desde la sesión principal con `curl`: el proxy está `enabled` y sin allowlist selectiva (`selective: false`, `recentRelayFailures: []`), pero todo CONNECT saliente devuelve `403` — `export.arxiv.org`, `huggingface.co` y `example.com` fallan los tres con `curl: (56) CONNECT tunnel failed, response 403`. WebSearch respondió pero devolvió casi todo fuera de la ventana 2026-08-17/2026-08-24 (IDs `2509.*`, `2603.*`, `2604.*`, `2605.*`, `2606.*`; los pocos `2608.*` eran de principios de mes como `2608.08650` del 09-08, o de otras áreas como `2608.16337`/`2608.16091`), y sin poder abrir ningún abstract no había forma de confirmar fecha de submission ni contenido. — Sin archivo semanal; `seen.md` intacto.
