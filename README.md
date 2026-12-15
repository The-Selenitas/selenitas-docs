# Selenitas Docs — Proyecto Arkad

Repositorio central de documentación viva (`project-docs`) para la organización **The-Selenitas**. Estructura los entregables por fases del **Ciclo de Vida de Desarrollo de Software (SDLC)** con criterios de salida claros y sin burocracia innecesaria (**KISS / DRY / YAGNI**).

- **Organización GitHub:** `The-Selenitas` (`frontend`, `backend`, `selenitas-docs`)
- **Equipo (6 Full-Stack):** Saeb (PO/Back), Sebastian (SM/AI), Isaac (TL/Back/2do DevOps), Laura (Back), Emanuel (Front), Santiago (QA/DevOps/Front)
- **Plazo estimado:** 20 días *(días no laborables: 24, 25, 30, 31 de diciembre y 1 de enero)*
- **Tablero y comunicación:** Trello + Discord

---

## Mapa de Entregables por Fase del SDLC

| Fase SDLC | Carpeta / Archivo | Contenido y Responsabilidad | Criterio de Salida (Quality Gate) |
| --- | --- | --- | --- |
| **Gobernanza Base** | [rules.md](./rules.md) · [Enunciado](./Enunciado_Proyecto_Integrador_Ruta_Avanzada_2026_C5_BQA.pdf) | Reglas SDLC de 7 fases, principios SOLID/DRY/KISS/YAGNI, flujo Git y normativa del Proyecto Integrador. | Alineado con el workflow vigente sin contradicciones. |
| **Fase 1: Planificación** | [01_planificacion/descripcion_proyecto.md](./01_planificacion/descripcion_proyecto.md)<br>[01_planificacion/Product_backlog.md](./01_planificacion/Product_backlog.md)<br>[01_planificacion/DoD.md](./01_planificacion/DoD.md)<br>[01_planificacion/workflow_estandares.md](./01_planificacion/workflow_estandares.md) | Visión, alcance MVP, roles, backlog priorizado, DoD única y flujo Git/CI/CD depurado (sin sobreingeniería). | Alcance MVP cerrado, backlog priorizado, DoD y flujo Git/CI aprobados por el equipo. |
| **Fase 2: Análisis** | [02_analisis/SRS.md](./02_analisis/SRS.md)<br>[02_analisis/requisitos_funcionales.md](./02_analisis/requisitos_funcionales.md)<br>[02_analisis/requisitos_no_funcionales.md](./02_analisis/requisitos_no_funcionales.md) | Especificación IEEE 830, matriz `RF-01`–`RF-16`, `RNF-01`, arquitectura de enrutamiento dual IA/Backend, reglas No-CRUD y casos borde. | Requisitos trazables sin contradicciones, casos borde cubiertos y métricas preliminares identificadas para validar en Fase 5. |
| **Fase 3: Diseño** *(Siguiente)* | *(Pendiente al aprobar Fase 2)* | `ADR-001` (multi-tenancy definitivo), modelo 3FN, arquitectura modular SOLID en NestJS/Next.js, contratos Swagger/OpenAPI y Mockups. | Blueprint técnico y contratos aprobados antes de escribir código de producción. |
| **Evidencia Scrum** | [daily/](./daily/) · [archive/](./archive/) | Actas de reuniones diarias (`9`, `10`, `14 dic`) y respaldos históricos superados. | Trazabilidad histórica conservada sin contaminar documentos activos. |
