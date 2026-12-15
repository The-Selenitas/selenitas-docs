# Product Backlog — Proyecto Arkad

`[FASE 1: PLANIFICACIÓN]`

> **Visión de Producto:** Plataforma web SaaS para micro-PYMEs locales que elimina el control manual en libreta integrando sedes e inventario, compras, cuentas acreditadas (fiados), facturación/registro financiero y un **Agente de IA** bajo **Ley 1581 de 2012** y enrutamiento dual (`RF-16`, `RNF-01`).  
> **Documentos relacionados:** [descripcion_proyecto.md](./descripcion_proyecto.md) · [DoD.md](./DoD.md) · [workflow_estandares.md](./workflow_estandares.md) · [SRS.md](../02_analisis/SRS.md)  
> **Convención de trazabilidad Trello (`workflow_estandares.md §03`):** Los ítems `PB-xx` actúan como **Épicas/Módulos**, desglosados en Trello con IDs minúsculos `hu-xxx`, `en-xxx`, `task-xxx` y `bug-xxx`.

---

## Product Backlog Priorizado

| ID | Épica / Módulo | Ítem de Backlog (Resumen) | Valor de Negocio | Prioridad |
| --- | --- | --- | --- | --- |
| **PB-01** | **Tenants, Sedes & RBAC** | Registro/activación de empresa (Tenant), aislamiento multi-tenant (según `ADR-001`), gestión de **sedes**, login JWT y creación de **roles internos configurables** (`Super Admin`, `Tenant Admin`, `Empleado/Cajero`). | Base multi-tenant y multi-sede segura. | **Alta (MVP)** |
| **PB-02** | **Suscripción SaaS (Plan Único)** | Gestión de suscripción bajo **plan único**, prueba gratuita de **3 días**, avisos previos al vencimiento, checkout simulado que deriva a link/QR externo y activación manual por `Super Admin`. | Modelo SaaS monetizable sin complejidad de pasarela real. | **Alta (MVP)** |
| **PB-03** | **Personalización** | Selección de motivo visual predefinido por tipo de comercio al configurar la empresa. | Experiencia adaptada al comercio (KISS). | **Media (MVP)** |
| **PB-04** | **Gobernanza (Ley 1581)** | Aviso de privacidad visible y registro obligatorio y auditable de autorización de tratamiento de datos al crear un cliente acreditado. | Cumplimiento legal obligatorio. | **Alta (MVP)** |
| **PB-05** | **Gobernanza (Ley 1581)** | Flujo ARCO ejecutado por el `Tenant Admin` a solicitud del titular: consulta, actualización y supresión mediante anonimización de PII sin romper integridad financiera. | Protección de titulares sin portal externo. | **Alta (MVP)** |
| **PB-06** | **Inventario por Sede & Compras** | Gestión de productos por **sede**, compras a proveedores (impacto financiero en `PB-08`), descuento automático obligatorio de stock ante ventas/fiados, alertas de stock mínimo y detección de sobrestock. | Trazabilidad real y prevención de quiebres/sobrecompras. | **Alta (MVP)** |
| **PB-07** | **Cuentas Acreditadas (Fiados)** | Clientes acreditados, cupo configurable, cargos ligados a inventario, abonos con ingreso automático en `PB-08`, alertas por umbral de cupo/mora y vista consolidada "Cupos aprobados". | Control de cartera y eliminación de la libreta. | **Alta (MVP)** |
| **PB-08** | **Facturación & Registro Financiero** | Facturas de venta (contado/crédito) y compras a proveedores; cálculo en backend de ingresos, egresos, cuentas por cobrar/pagar, margen (+/-) y alertas de facturas vencidas. | Núcleo transaccional y financiero real. | **Alta (MVP)** |
| **PB-09** | **Agente IA (Consultas & Routing)** | Enrutamiento dual (`RF-16`): Flujo A determinista directo al backend y Flujo B IA para consultas en lenguaje natural con anonimización previa de PII y cero cálculos en el LLM (`RNF-01`). | Ahorro directo de horas operativas y precisión matemática. | **Alta (MVP)** |
| **PB-10** | **Agente IA (Acciones)** | Ejecución de acciones sobre `PB-06`, `PB-07` y `PB-08` vía *Tool Calling* invocando el módulo único de lógica de negocio del backend, con confirmación previa (*Human-in-the-Loop*). | Diferencial **No-CRUD** seguro y trazable (SOLID/DRY). | **Alta (MVP)** |
| **PB-11** | **Agente IA (Analítica)** | Análisis de patrones históricos sobre `PB-06`–`PB-08` (cálculos ejecutados en backend) para sugerir reabastecimiento, evitar sobrestock y alertar anomalías o márgenes negativos. | Decisiones comerciales basadas en datos. | **Media (MVP)** |
| **PB-12** | **Resiliencia IA** | Motor determinista de respaldo en backend (reglas/SQL) y operación 100% funcional desde UI tradicional si falla el proveedor LLM externo. | Continuidad operativa garantizada. | **Media (MVP)** |
| **PB-13** | **Enabler Técnico** | Layered Architecture + SOLID en NestJS, BD 3FN, pruebas unitarias/E2E críticas, despliegue en nube pública (EC2 + Supabase) y Documentos Técnicos PDF (ES/EN). | Cumplimiento obligatorio del Enunciado. | **Alta (MVP)** |
| **PB-14** | **Extensión Estilos** | Tienda/marketplace de motivos visuales avanzados. | Monetización futura. | **Post-MVP** |
| **PB-15** | **Portal Cliente** | Rol y portal web directo para consulta del cliente final. | Descartado explícitamente del MVP. | **Fuera de MVP** |
| **PB-16** | **Código de Barras** | Ingreso de inventario/ventas mediante lector de código de barras (`daily_14_dic.md`). | Descartado explícitamente del MVP. | **Fuera de MVP** |
