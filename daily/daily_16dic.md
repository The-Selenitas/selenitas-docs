# Daily Scrum — Miércoles 16 de Diciembre de 2026

> **Proyecto:** Arkad | **Equipo:** Selenitas (`The-Selenitas`)  
> **Tablero:** https://trello.com/b/RFF9n4qq/arkad  
> **Foco del día:** Ajuste oficial de roles, auditoría INVEST del Backlog, montaje del tablero en Trello y cierre de refinamientos `A3` (base) y `A4`.

---

## 1. Cambios realizados en la documentación (`selenitas-docs`)

- **Cambio oficial de roles (commit `ccbae9e`):**
  - **Laura** asume como **Product Owner (PO) / Backend**.
  - **Saeb** pasa a **Backend Developer**.
  - Actualizado en `README.md`, `01_planificacion/descripcion_proyecto.md`, `01_planificacion/workflow_estandares.md` y `01_planificacion/Product_backlog.md`.
- **Auditoría y refinamiento INVEST (`01_planificacion/Product_backlog.md`):**
  - Desglose de ítems compuestos o de 8 pts (`en-002`, `en-003`, `hu-001`, `hu-002`, `hu-009`, `hu-011`, `hu-014`) en historias y habilitadores atómicos (`hu-017`–`hu-021`, `en-006`, `task-001`) de máximo 5 pts Fibonacci para Sprints de 1 semana, con prioridad **MoSCoW** y criterios verificables.
- **Refinamientos cerrados (`A3` base y `A4`) y volcados a documentación (`01_planificacion/descripcion_proyecto.md`, `01_planificacion/Product_backlog.md`, `02_analisis/SRS.md`, `02_analisis/requisitos_funcionales.md`):**
  - **`A3` (Multi-tenancy y sedes):** Se mantiene la estrategia **`schema-per-tenant`** para `ADR-001`; cupo por defecto de **`3` sedes** por Tenant (ajustable por `Super Admin SaaS`); los clientes acreditados **no se comparten entre sedes** y cada cliente pertenece a una sede específica (`branch_id`).
  - **`A4` (Reglas transaccionales y servicio Arkad):**
    - `stock_minimo` **configurable** por producto/sede y `sobrestock` = **`10x`**.
    - Cuentas acreditadas: alerta preventiva al **`80%`** del cupo, **bloqueo estricto al `100%`** y umbral de **mora configurable** entre **`>= 28`, `30` o `31` días**.
    - Anulación de facturas (`hu-020`): sin borrado físico (`DELETE` prohibido), **solo ocultamiento** (estado `ANULADA`), devolución de stock a la sede y contra-movimiento financiero.
    - Alerta de vencimiento de pago del servicio Arkad (`RF-02` / `hu-003`): **`<= 3` días** antes del vencimiento.
- **Refinamientos pospuestos en Fase 2:** `A5` (`EP-05`: proveedor LLM, Tools, `Zero-PII`, fallback `RF-12`), `A6` (regla post-vencimiento del trial de 3 días y supresión ARCO con deuda activa), `A7` (actualización UI REST vs. Realtime) y matriz granular de permisos (`hu-018`).

---

## 2. Acciones realizadas en el tablero de Trello

- **Estructura base del tablero:** Creación de listas (`Backlog`, `Ready`, `In Progress`, `Code Review`, `QA/Testing`, `Done`) y etiquetas (`backend`, `frontend`, `devops`, `Requiere Refinamiento`, `ia`, `docs / PO`, `qa`, `bug`).
- **Montaje del Plan de Acción (`[P1]`–`[P9]`) y Backlog INVEST:**
  - Actualización de responsables en `[P2]`, `[P9]` (**Laura**) y `[P5]` (**Saeb**).
  - Carga de las **28 tarjetas atómicas** del Backlog (`[PB-xx | en-001..en-006]`, `[PB-01 | task-001]`, `[PB-xx | hu-001..hu-021]`).
  - Separación de `[P4]` y creación de **`[P10]`** en `Backlog` para el refinamiento técnico de `EP-05`; `[P4]` completada, asignada a Sebastián y movida a `Done`; `[P5]` movida a `Ready`.
- **Sincronización tras cierre de `A3` (base) y `A4`:**
  - `[P9]` movida a `Done` y marcada como completada.
  - `[P1]` actualizada en `In Progress` con `schema-per-tenant`, `3` sedes y clientes por sede (checklist #1 y #3 completados).
  - Actualización de criterios y retiro de etiqueta `Requiere Refinamiento` en `task-001`, `hu-002`, `hu-007`–`hu-012`, `hu-019`–`hu-020`.