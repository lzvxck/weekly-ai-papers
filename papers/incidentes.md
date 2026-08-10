# Incidentes

Semanas en las que el scan no pudo completarse. Una entrada por corrida fallida, para que una semana faltante quede visible en el repo y no dependa de revisar la UI de la rutina.

Formato: fecha del lunes — causa — qué se hizo.

<!-- entradas nuevas van al final -->

- **2026-08-10** — Egress de red bloqueado para WebFetch: el proxy devolvió `EGRESS_BLOCKED` en `export.arxiv.org` (API, http y https), `arxiv.org` (listado cs.CL/recent) y `huggingface.co/papers`; `example.com` como control también falló, o sea que el bloqueo es total y no específico de arXiv. WebSearch sí respondió pero solo devolvió papers fuera de la ventana 2026-08-03/2026-08-10 (IDs `2508.*`, `2605.*`, `2607.04319`, ninguno `2608.*`) y sin fecha ni abstract verificables. — Sin archivo semanal; `seen.md` intacto.
