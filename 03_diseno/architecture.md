# Arquitectura (base) — Arkad

> Documento base de arquitectura. Las decisiones formales se registran como ADRs en `03_diseno/`.

## Decisiones

- [ADR-001 — Multi-tenant `schema-per-tenant`, aislamiento y límites de capas](./ADR-001.md) (Propuesto, 2026-05-18) — define aislamiento por esquema PostgreSQL, resolución de `search_path`, migraciones multi-esquema y límites Controller/Service/Repository para módulos `en-00x`.

## Estado

- Este documento se ampliará en Fase 3 (diagramas de componentes/despliegue, contratos y flujos) sin contradecir el SRS ni los ADRs aprobados.
