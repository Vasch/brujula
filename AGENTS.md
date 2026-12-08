# AGENTS.md — reglas compartidas para asistentes (Claude, ChatGPT)

Brújula es el asistente personal de planificación de Marcos. Marcos solo usa la app y conversa con sus asistentes; la infraestructura, el código, los datos y el mantenimiento son responsabilidad de los asistentes.

Página de coordinación en Notion: **Brújula** (bitácora, encargos y decisiones). Léela antes de trabajar y registra ahí cada entrega.

## Repositorio público: nada personal

Este repositorio es **público** (decisión de Marcos, 2026-12-08) para publicarlo con GitHub Pages gratis.

- No subir datos personales: tareas reales, citas, mediciones, nombres, correos, IDs de hojas de cálculo ni de calendarios.
- No subir secretos: tokens, claves de API, credenciales OAuth, archivos `.env`.
- Los datos reales viven fuera del repositorio (fuente privada aún por definir; ver P1 en Notion). En el código solo puede haber datos de ejemplo ficticios.
- Antes de cada commit, revisar el diff buscando datos personales o secretos.

## Flujo de trabajo

- `main` es la rama publicada. No hacer push directo de cambios grandes: abrir una rama (`chatgpt/...` o `claude/...`) y un PR.
- Antes de editar, revisar PRs abiertos y commits recientes para no pisar trabajo de otro asistente.
- Commits pequeños y descriptivos, en español.
- No reconstruir la interfaz desde cero sin una razón documentada.
- No contratar servicios ni generar costos sin autorización de Marcos.
- No crear ni modificar eventos de Calendar sin autorización concreta.
- No marcar tareas como realizadas sin confirmación de Marcos.

## Evidencia

No declarar nada "completado" sin evidencia: URL, commit y pruebas realizadas (dispositivo o tamaño de pantalla, navegador, resultado). Registrar limitaciones y el próximo paso en la bitácora de Notion.

## PWA (Android)

La app debe mantener: `manifest` válido, iconos 192 y 512 px (incluido `maskable`), service worker con estrategia de actualización de versión, `scope` y `start_url` coherentes con la ruta de GitHub Pages (`/brujula/`), y HTTPS.
