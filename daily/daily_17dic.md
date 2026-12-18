# Daily Scrum — Jueves 17 de Diciembre de 2026

> **Proyecto:** Arkad | **Equipo:** Selenitas (`The-Selenitas`)  
> **Tablero:** https://trello.com/b/RFF9n4qq/arkad  
> **Hito:** **Inicio formal de la Fase 3 (Diseño)**.

---

## 1. Inicio de Fase 3, Hoja de Ruta Técnica y Backlog (`selenitas-docs`)

- **Commit inicial del día (`c2ef0ac`):** Consolidación en `main`/`docs` de las reglas de negocio `A3` (base) y `A4` en `01_planificacion/descripcion_proyecto.md`, `01_planificacion/Product_backlog.md`, `02_analisis/SRS.md` y `02_analisis/requisitos_funcionales.md`.
- **Hoja de Ruta Técnica de Fase 3 (Diseño):** Aprobada bajo enfoque iterativo (*Just-in-Time*), KISS y YAGNI (6 objetivos SDLC).
- **Desglose atómico e integración al Backlog:** Creación de **`task-002` a `task-013`** en Trello (respetando `ADR-001` en `[P1]`/`task-001` sin duplicarlo), especificación de rutas exactas de repositorios/archivos en tarjetas y checklists, e integración en la **Sección 3** de `01_planificacion/Product_backlog.md` *(pendiente de commit, incluyendo corrección de sobrestock `3x` → `10x` en `PB-06`)*.

---

## 2. Resolución de Conflictos (Las 2 tarjetas en `Code Review`)

Se identificaron discrepancias entre la documentación actual de Planificación/Análisis y las decisiones requeridas para Diseño. Para resolverlas antes de consolidar entregables, se pasaron **2 tarjetas a `Code Review`** en Trello:
1. **`[P1]` — Cerrar `ADR-001` (Multi-tenant) y capas base para `en-002` (`PB-01`):** Revisión a cargo de **Isac Álvarez** (Tech Lead); se liberó a Emanuel de `[P1]` para enfocarse en los *Mockups* MVP.
2. **`[P2]` — Confirmar `hu-001` (Walking Skeleton) y Quality Gate Fase 2 → Fase 3:** Asignada a **Laura Neira** (PO) en `Code Review` para validar alcance mínimo y alineación documental contra `02_analisis/SRS.md §4`.

---

## 3. Asignación de Tareas Activas (`In Progress` en Trello)

- **Santiago Taylor (QA/DevOps):** `[P3]` (*Ejecutar `en-001`: CI básico y Supabase dev*).
- **Isac Álvarez (TL / 2do DevOps):** `[PB-13 | en-001]` (*Inicializar repos `frontend`/`backend`, `.nvmrc`, GitFlow y CI básico*) + revisión de `[P1]` en `Code Review`.
- **Saeb (Backend):** `[Fase 3 | task-002]` (*Diseñar DER 3FN núcleo Multi-Tenant, Sedes y RBAC base*).
- **Emanuel Manotas (Frontend):** `[Fase 3 | task-006]` (*Diseñar Mockups de flujo crítico MVP `320px`/`768px`/`1440px`*).
- **Sebastián (SM / IA):** `[P7]` (*Definir interfaz enrutador dual `RF-16` y módulo único de negocio `RNF-01`*).
- **Laura Neira (PO):** `[P2]` en `Code Review` (*Walking Skeleton y Quality Gate Fase 2 → Fase 3*).

*(Nota operativa: el servidor MCP de Trello bloqueó `add_member` en `trelloWriteCard` por validación de esquema, por lo que las asignaciones de miembros en tarjetas se ejecutaron directamente en Trello web).*

---

## 4. Decisiones de Diseño Visual (UI / Branding)

- **Paleta de colores:** Definida de forma **definitiva** en la sesión de hoy *(pendiente documentar los tokens finales dentro de `03_diseno/arquitectura_frontend.md` / `mockups_mvp.md`)*.
- **Logo:** Se adopta un **logo interino** sujeto a cambios posteriores, evitando bloquear el avance de *Mockups* y estructura visual del MVP.

---

## 5. Comunicación del MVP, Flujo en Trello y Deuda de Plantillas

- **Entendimiento del MVP:** **No hubo cambios** en el alcance funcional del MVP; la sesión se orientó a unificar el entendimiento del equipo sobre lo ya definido.
- **Ajuste del flujo en Trello:** Se ajustó el flujo operativo del tablero (rutas exactas de archivos en tarjetas/checklists, tareas atómicas de Fase 3, uso de `Code Review` para destrabar conflictos documentales).
- **Acción pendiente detectada:** **Falta formalizar una plantilla estándar para las HU (`hu-xxx`), Épicas (`EP-xx`), Tasks (`task-xxx`) y PBIs (`PB-xx`)**, ya que actualmente falta información pertinente en las tarjetas para asegurar su correcto entendimiento por todo el equipo.

---

## 6. Feedback entre Fase de Planificación y Fase de Diseño

- El paso de Planificación/Análisis a Diseño evidenció que la falta de una plantilla uniforme en Trello dificulta la lectura rápida de contexto, dependencias y criterios por parte del equipo, generando los conflictos llevados hoy a `Code Review`.
- **Mejora inmediata:** Estandarizar las plantillas de tarjetas (HU, Épica, Task, PBI) y mantener sincronía estricta entre cada decisión de Diseño y `selenitas-docs` antes de abrir código en Fase 4.