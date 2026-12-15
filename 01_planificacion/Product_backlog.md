# Product Backlog — Proyecto Arkad

`[FASE 1: PLANIFICACIÓN]`

> **Visión de Producto:** Plataforma web SaaS para micro-PYMEs locales (tiendas de barrio, panaderías, cafeterías, licoreras) que elimina el control manual en libreta integrando sedes e inventario, compras, cuentas acreditadas (cupos aprobados), facturación/registro financiero y un **Agente de IA** bajo **Ley 1581 de 2012** y enrutamiento dual (`RF-16`, `RNF-01`).  
> **Documentos relacionados:** [descripcion_proyecto.md](./descripcion_proyecto.md) · [DoD.md](./DoD.md) · [workflow_estandares.md](./workflow_estandares.md) · [SRS.md](../02_analisis/SRS.md)  
> **Convención de trazabilidad Trello (`workflow_estandares.md`):** Las Épicas (`EP-01`..`EP-06`) agrupan los ítems `PB-xx`, desglosados en Trello con IDs minúsculos `hu-xxx`, `en-xxx`, `task-xxx` y `bug-xxx`, prioridad **MoSCoW** y estimación **Fibonacci**.

---

## 1. Product Backlog Priorizado por Módulos (`PB-01` – `PB-16`)

| ID | Épica | Módulo | Ítem de Backlog (Resumen) | Valor de Negocio | Prioridad |
| --- | --- | --- | --- | --- | --- |
| **PB-01** | `EP-01` | **Tenants, Sedes & RBAC** | Registro/activación de empresa (Tenant), aislamiento multi-tenant (`ADR-001`), gestión de **sedes**, login JWT y **roles internos configurables** (`Super Admin`, `Tenant Admin`, `Empleado/Cajero`). | Base multi-tenant y multi-sede segura. | **Must (MVP)** |
| **PB-02** | `EP-01` | **Suscripción SaaS (Plan Único)** | Gestión de suscripción bajo **plan único**, prueba gratuita de **3 días**, avisos previos al vencimiento, checkout simulado que deriva a link/QR externo y activación manual por `Super Admin`. | Modelo SaaS monetizable sin pasarela real. | **Must (MVP)** |
| **PB-03** | `EP-01` | **Personalización** | Selección de motivo visual predefinido por tipo de comercio (tienda, panadería, cafetería, licorera) al configurar la empresa. | Experiencia adaptada al comercio (KISS). | **Should (MVP)** |
| **PB-04** | `EP-02` | **Gobernanza (Ley 1581)** | Aviso de privacidad visible y registro obligatorio y auditable de autorización de tratamiento de datos al crear un cliente acreditado. | Cumplimiento legal obligatorio. | **Must (MVP)** |
| **PB-05** | `EP-02` | **Gobernanza (Ley 1581)** | Flujo ARCO ejecutado por el `Tenant Admin` a solicitud del titular: consulta, actualización y supresión mediante anonimización de PII sin romper integridad financiera. | Protección de titulares sin portal externo. | **Should (MVP)** |
| **PB-06** | `EP-03` | **Inventario por Sede & Compras** | Gestión de productos por **sede**, compras a proveedores (impacto financiero en `PB-08`), descuento automático obligatorio de stock ante ventas/cargos, alertas de stock mínimo y detección de sobrestock. | Trazabilidad real y prevención de quiebres/sobrecompras. | **Must (MVP)** |
| **PB-07** | `EP-03` | **Cuentas Acreditadas** | Clientes acreditados, cupo configurable, cargos ligados a inventario, abonos con ingreso automático en `PB-08`, alertas por umbral de cupo/mora y vista consolidada "Cupos aprobados". | Control de cartera y eliminación de la libreta. | **Must (MVP)** |
| **PB-08** | `EP-04` | **Facturación & Registro Financiero** | Facturas de venta (contado/crédito) y compras a proveedores; cálculo en backend de ingresos, egresos, cuentas por cobrar/pagar, margen (+/-) y alertas de facturas vencidas. | Núcleo transaccional y financiero real. | **Must (MVP)** |
| **PB-09** | `EP-05` | **Agente IA (Consultas & Routing)** | Enrutamiento dual (`RF-16`): Flujo A determinista directo al backend y Flujo B IA para consultas en lenguaje natural con anonimización previa de PII y cero cálculos en el LLM (`RNF-01`). | Ahorro directo de horas operativas y precisión matemática. | **Must (MVP)** |
| **PB-10** | `EP-05` | **Agente IA (Acciones)** | Ejecución de acciones sobre `PB-06`, `PB-07` y `PB-08` vía *Tool Calling* invocando el módulo único de lógica de negocio del backend, con confirmación previa (*Human-in-the-Loop*). | Diferencial **No-CRUD** seguro y trazable (SOLID/DRY). | **Must (MVP)** |
| **PB-11** | `EP-05` | **Agente IA (Analítica)** | Análisis de patrones históricos sobre `PB-06`–`PB-08` (cálculos ejecutados en backend) para sugerir reabastecimiento, evitar sobrestock y alertar anomalías o márgenes negativos. | Decisiones comerciales basadas en datos. | **Should (MVP)** |
| **PB-12** | `EP-05` | **Resiliencia IA** | Motor determinista de respaldo en backend (reglas/SQL) y operación 100% funcional desde UI tradicional si falla el proveedor LLM externo. | Continuidad operativa garantizada. | **Should (MVP)** |
| **PB-13** | `EP-06` | **Enabler Técnico** | Layered Architecture + SOLID en NestJS, BD 3FN, pruebas unitarias/E2E críticas, despliegue en nube pública (EC2 + Supabase) y Documentos Técnicos PDF (ES/EN). | Cumplimiento obligatorio del Enunciado. | **Must (MVP)** |
| **PB-14** | `—` | **Extensión Estilos** | Tienda/marketplace de motivos visuales avanzados. | Monetización futura. | **Won't (Post-MVP)** |
| **PB-15** | `—` | **Portal Cliente** | Rol y portal web directo para consulta del cliente final. | Descartado explícitamente del MVP. | **Won't (Fuera MVP)** |
| **PB-16** | `—` | **Código de Barras** | Ingreso de inventario/ventas mediante lector de código de barras (`daily_14_dic.md`). | Descartado explícitamente del MVP. | **Won't (Fuera MVP)** |

---

## 2. Desglose de Épicas para Sprint Planning (`EP-01` – `EP-06`)

### `EP-01`: Core Multi-Tenant, Sedes, RBAC y Suscripción SaaS (`PB-01`, `PB-02`, `PB-03`)
| ID Trello | Tipo | Historia / Habilitador | MoSCoW | Fibonacci | Estado de Refinamiento |
| --- | --- | --- | --- | --- | --- |
| `en-001` | Enabler | Inicializar repos (`frontend`/`backend`), `.nvmrc`, GitFlow y CI básico (lint, build, tests, Gitleaks). | **Must** | **2** | Listo para Sprint 1 *(tras PR `selenitas-docs`)* |
| `en-002` | Enabler | Implementar estrategia multi-tenant (`ADR-001`) y migraciones base TypeORM (`synchronize: false`). | **Must** | **8** | Pendiente de cierre **A3** (`ADR-001`) |
| `hu-001` | Historia | Como `Super Admin`/`Tenant Admin`, quiero registrar/activar una empresa e iniciar sesión JWT con RBAC base. | **Must** | **5** | Pendiente de **A3** |
| `hu-002` | Historia | Como `Tenant Admin`, quiero gestionar mis sedes (según cupo) y crear roles internos con permisos para empleados. | **Must** | **5** | Pendiente de reglas de cupo en **A3** |
| `hu-003` | Historia | Como `Tenant Admin`, quiero activar la prueba de 3 días o suscripción única mediante checkout simulado (link/QR externo) con avisos de vencimiento. | **Must** | **5** | Pendiente de reglas de vencimiento (**A6**) |
| `hu-004` | Historia | Como `Tenant Admin`, quiero seleccionar el motivo visual predefinido de mi negocio (tienda, panadería, cafetería, licorera). | **Should** | **3** | Listo para Sprint Planning |

### `EP-02`: Gobernanza de Datos y Cumplimiento Ley 1581 de 2012 (`PB-04`, `PB-05`)
| ID Trello | Tipo | Historia / Habilitador | MoSCoW | Fibonacci | Estado de Refinamiento |
| --- | --- | --- | --- | --- | --- |
| `hu-005` | Historia | Como `Tenant Admin`, quiero mostrar aviso de privacidad y registrar autorización auditable al dar de alta un cliente acreditado. | **Must** | **3** | Pendiente de detalles legales en **A6** |
| `hu-006` | Historia | Como `Tenant Admin`, quiero ejecutar solicitudes ARCO (consulta, rectificación y anonimización de PII sin borrar historial financiero). | **Should** | **5** | Pendiente de regla de deuda activa en **A6** |

### `EP-03`: Inventario por Sede y Cuentas Acreditadas (`PB-06`, `PB-07`)
| ID Trello | Tipo | Historia / Habilitador | MoSCoW | Fibonacci | Estado de Refinamiento |
| --- | --- | --- | --- | --- | --- |
| `hu-007` | Historia | Como `Tenant Admin`/`Empleado`, quiero gestionar productos e inventario por sede con alertas de stock mínimo y sobrestock. | **Must** | **5** | Pendiente de reglas de umbral en **A4** |
| `hu-008` | Historia | Como `Tenant Admin`, quiero registrar compras a proveedores que sumen stock a la sede e impacten el registro financiero. | **Must** | **5** | Pendiente de criterios en **A4** |
| `hu-009` | Historia | Como `Tenant Admin`/`Empleado`, quiero gestionar clientes acreditados con cupo límite, cargos con descuento de stock y vista "Cupos aprobados". | **Must** | **8** | Pendiente de reglas mora/cupo en **A4** |
| `hu-010` | Historia | Como `Tenant Admin`/`Empleado`, quiero registrar abonos a cuentas acreditadas generando ingreso financiero automático. | **Must** | **5** | Pendiente de casos borde en **A4** |

### `EP-04`: Facturación y Registro Financiero (`PB-08`)
| ID Trello | Tipo | Historia / Habilitador | MoSCoW | Fibonacci | Estado de Refinamiento |
| --- | --- | --- | --- | --- | --- |
| `hu-011` | Historia | Como `Tenant Admin`/`Empleado`, quiero registrar facturas de venta (contado/crédito) descontando inventario por sede automáticamente. | **Must** | **8** | Pendiente de reglas de anulación en **A4** |
| `hu-012` | Historia | Como `Tenant Admin`, quiero visualizar ingresos, egresos, cuentas por cobrar/pagar, margen (+/-) y alertas de facturas vencidas calculadas en backend. | **Must** | **5** | Pendiente de fórmulas/criterios en **A4** |

### `EP-05`: Enrutamiento Dual, Agente IA Operativo y Resiliencia (`PB-09`–`PB-12`, `RF-16`, `RNF-01`) (OJO FALTA REVISION EXHAUSTIVA POR PARTE DE Scrum Master)
| ID Trello | Tipo | Historia / Habilitador | MoSCoW | Fibonacci | Estado de Refinamiento |
| --- | --- | --- | --- | --- | --- |
| `en-003` | Enabler | Implementar enrutador dual (`RF-16`), módulo único de negocio (SOLID/DRY) y anonimizador de PII para LLM (`RNF-01`). | **Must** | **8** | Pendiente de catálogo Tools/LLM en **A5** |
| `hu-013` | Historia | Como `Tenant Admin`/`Empleado`, quiero consultar en lenguaje natural stock, cupos aprobados, facturas vencidas y resumen financiero según mi RBAC. | **Must** | **5** | Pendiente de **A5** |
| `hu-014` | Historia | Como `Tenant Admin`/`Empleado`, quiero ejecutar acciones vía *Tool Calling* con confirmación previa (*Human-in-the-Loop*) usando funciones del backend. | **Must** | **8** | Pendiente de **A5** |
| `hu-015` | Historia | Como `Tenant Admin`, quiero obtener recomendaciones de reabastecimiento, sobrestock y anomalías basadas en patrones calculados por el backend. | **Should** | **5** | Pendiente de **A5** |
| `hu-016` | Historia | Como usuario del sistema, quiero operar al 100% por UI tradicional y recibir alertas del motor determinista si falla la API externa de IA. | **Should** | **5** | Pendiente de **A5** |

### `EP-06`: Calidad, Despliegue Cloud y Entregables Capstone (`PB-13`)
| ID Trello | Tipo | Historia / Habilitador | MoSCoW | Fibonacci | Estado de Refinamiento |
| --- | --- | --- | --- | --- | --- |
| `en-004` | Enabler | Implementar pruebas unitarias de lógica crítica/aislamiento, suite E2E del flujo principal y validación responsive (320px/768px/1440px). | **Must** | **5** | Transversal en Sprints 2–3 |
| `en-005` | Enabler | Desplegar en nube pública (1 EC2 Docker + Nginx TLS + Supabase), activar `semantic-release` y generar Documentos Técnicos PDF (ES/EN). | **Must** | **5** | Cierre en nube pública + freeze `-2 h` |
