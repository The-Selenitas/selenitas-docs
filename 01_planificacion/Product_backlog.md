# Product Backlog — Proyecto Arkad

`[FASE 1: PLANIFICACIÓN]`

> **Visión de Producto:** Plataforma web SaaS para micro-PYMEs locales (tiendas de barrio, panaderías, cafeterías, licoreras) que elimina el control manual en libreta integrando sedes e inventario, compras, cuentas acreditadas (cupos aprobados), facturación/registro financiero y un **Agente de IA** bajo **Ley 1581 de 2012** y enrutamiento dual (`RF-16`, `RNF-01`).  
> **Documentos relacionados:** [descripcion_proyecto.md](./descripcion_proyecto.md) · [DoD.md](./DoD.md) · [workflow_estandares.md](./workflow_estandares.md) · [SRS.md](../02_analisis/SRS.md)  
> **Convención de trazabilidad Trello (`workflow_estandares.md`):** Las Épicas (`EP-01`..`EP-06`) agrupan los ítems `PB-xx`, desglosados en historias/habilitadores atómicos (`hu-xxx`, `en-xxx`) auditados bajo **INVEST** (Independiente, Negociable, Valioso, Estimable, Pequeño ≤ 5 pts para Sprints de 1 semana, Comprobable), con prioridad **MoSCoW** y estimación **Fibonacci**.

---

## 1. Product Backlog Priorizado por Módulos (`PB-01` – `PB-16`)

| ID | Épica | Módulo | Ítem de Backlog (Resumen) | Valor de Negocio | Prioridad |
| --- | --- | --- | --- | --- | --- |
| **PB-01** | `EP-01` | **Tenants, Sedes & RBAC** | Registro/activación de empresa (Tenant), aislamiento **`schema-per-tenant`** (`ADR-001`), gestión de **sedes** (cupo default **`3`**), login JWT y **roles internos configurables** (`Super Admin`, `Tenant Admin`, `Empleado/Cajero`). | Base multi-tenant y multi-sede segura. | **Must (MVP)** |
| **PB-02** | `EP-01` | **Suscripción SaaS (Plan Único)** | Gestión de suscripción bajo **plan único**, prueba gratuita de **3 días**, avisos previos de vencimiento de pago Arkad (**`<= 3` días**), checkout simulado que deriva a link/QR externo y activación manual por `Super Admin`. | Modelo SaaS monetizable sin pasarela real. | **Must (MVP)** |
| **PB-03** | `EP-01` | **Personalización** | Selección de motivo visual predefinido por tipo de comercio (tienda, panadería, cafetería, licorera) al configurar la empresa. | Experiencia adaptada al comercio (KISS). | **Should (MVP)** |
| **PB-04** | `EP-02` | **Gobernanza (Ley 1581)** | Aviso de privacidad visible y registro obligatorio y auditable de autorización de tratamiento de datos al crear un cliente acreditado. | Cumplimiento legal obligatorio. | **Must (MVP)** |
| **PB-05** | `EP-02` | **Gobernanza (Ley 1581)** | Flujo ARCO ejecutado por el `Tenant Admin` a solicitud del titular: consulta, actualización y supresión mediante anonimización de PII sin romper integridad financiera. | Protección de titulares sin portal externo. | **Should (MVP)** |
| **PB-06** | `EP-03` | **Inventario por Sede & Compras** | Gestión de productos por **sede**, compras a proveedores (impacto financiero en `PB-08`), descuento automático obligatorio de stock ante ventas/cargos, alertas de stock mínimo (**configurable**) y detección de sobrestock (**`3x`**). | Trazabilidad real y prevención de quiebres/sobrecompras. | **Must (MVP)** |
| **PB-07** | `EP-03` | **Cuentas Acreditadas** | Clientes acreditados **por sede específica**, cupo configurable (alerta **`80%`**, bloqueo **`100%`**), cargos ligados a inventario, abonos con ingreso automático en `PB-08`, alerta de mora (**`>= 28/30/31` días configurable**) y vista consolidada "Cupos aprobados". | Control de cartera y eliminación de la libreta. | **Must (MVP)** |
| **PB-08** | `EP-04` | **Facturación & Registro Financiero** | Facturas de venta (contado/crédito, anulación por ocultamiento sin borrado físico) y compras a proveedores; cálculo en backend de ingresos, egresos, cuentas por cobrar/pagar, margen (+/-) y alertas de facturas vencidas. | Núcleo transaccional y financiero real. | **Must (MVP)** |
| **PB-09** | `EP-05` | **Agente IA (Consultas & Routing)** | Enrutamiento dual (`RF-16`): Flujo A determinista directo al backend y Flujo B IA para consultas en lenguaje natural con anonimización previa de PII y cero cálculos en el LLM (`RNF-01`). | Ahorro directo de horas operativas y precisión matemática. | **Must (MVP)** |
| **PB-10** | `EP-05` | **Agente IA (Acciones)** | Ejecución de acciones sobre `PB-06`, `PB-07` y `PB-08` vía *Tool Calling* invocando el módulo único de lógica de negocio del backend, con confirmación previa (*Human-in-the-Loop*). | Diferencial **No-CRUD** seguro y trazable (SOLID/DRY). | **Must (MVP)** |
| **PB-11** | `EP-05` | **Agente IA (Analítica)** | Análisis de patrones históricos sobre `PB-06`–`PB-08` (cálculos ejecutados en backend) para sugerir reabastecimiento, evitar sobrestock y alertar anomalías o márgenes negativos. | Decisiones comerciales basadas en datos. | **Should (MVP)** |
| **PB-12** | `EP-05` | **Resiliencia IA** | Motor determinista de respaldo en backend (reglas/SQL) y operación 100% funcional desde UI tradicional si falla el proveedor LLM externo. | Continuidad operativa garantizada. | **Should (MVP)** |
| **PB-13** | `EP-06` | **Enabler Técnico** | Layered Architecture + SOLID en NestJS, BD 3FN, pruebas unitarias/E2E críticas, despliegue en nube pública en AWS (Amplify + App Runner + RDS PostgreSQL) y Documentos Técnicos PDF (ES/EN). | Cumplimiento obligatorio del Enunciado. | **Must (MVP)** |
| **PB-14** | `—` | **Extensión Estilos** | Tienda/marketplace de motivos visuales avanzados. | Monetización futura. | **Won't (Post-MVP)** |
| **PB-15** | `—` | **Portal Cliente** | Rol y portal web directo para consulta del cliente final. | Descartado explícitamente del MVP. | **Won't (Fuera MVP)** |
| **PB-16** | `—` | **Código de Barras** | Ingreso de inventario/ventas mediante lector de código de barras (`daily_14_dic.md`). | Descartado explícitamente del MVP. | **Won't (Fuera MVP)** |

---

## 2. Desglose de Épicas Refinadas bajo INVEST (`EP-01` – `EP-06`)

> **Resultado de auditoría INVEST:** Para caber en Sprints de **1 semana** (`S` = Pequeño ≤ 5 pts) y ser verificables (`T`), los ítems de 8 pts o compuestos (`en-002`, `en-003`, `hu-001`, `hu-002`, `hu-009`, `hu-011`, `hu-014`) se dividieron en ítems atómicos (`hu-017`–`hu-021`, `en-006`, `task-001`) con criterios de aceptación explícitos.

### `EP-01`: Core Multi-Tenant, Sedes, RBAC y Suscripción SaaS (`PB-01`, `PB-02`, `PB-03`)
| ID | Tipo | Historia / Habilitador (Formato INVEST) | Criterios de Aceptación Verificables (`T`) | MoSCoW | Fib | Estado |
| --- | --- | --- | --- | --- | --- | --- |
| `en-001` | Enabler | Inicializar repos (`frontend`/`backend`), `.nvmrc`, GitFlow y CI básico (lint, build, unit tests, Gitleaks). | Repos creados, `.nvmrc` fijado, GitFlow activo y pipeline verde en PR de prueba. | **Must** | **2** | Ready *(tras PR `selenitas-docs`)* |
| `task-001` | Task | Formalizar `ADR-001` con estrategia **`schema-per-tenant`** (esquemas separados por Tenant en PostgreSQL) y límites de capas base. | `ADR-001` firmado en `selenitas-docs` definiendo gestión de esquemas/`search_path` y migraciones multi-esquema. | **Must** | **2** | In Progress (`P1` — `schema-per-tenant` definido) |
| `en-002` | Enabler | Implementar capa base NestJS Layered, aislamiento `schema-per-tenant` (`ADR-001`) y migración inicial TypeORM (`synchronize: false`). | Esquema 3FN migrado en PostgreSQL dev (Docker local o Amazon RDS dev); prueba unitaria valida cero cruce entre esquemas de Tenants. | **Must** | **5** | Bloqueado por `task-001` |
| `hu-001` | Historia | Como `Super Admin SaaS`, quiero registrar/activar un nuevo Tenant con su cuenta madre (`Tenant Admin`) para habilitar su espacio aislado. | Creación de Tenant asigna cuenta madre y cupo de sedes (default `3`); rechaza duplicados (`409`). | **Must** | **3** | En refinamiento (`P2`) |
| `hu-017` | Historia | Como usuario de Arkad, quiero autenticarme con JWT y validación RBAC para operar únicamente los recursos permitidos de mi Tenant. | Login retorna JWT con rol/Tenant; rutas sin permiso responden `403` y sin token `401`. | **Must** | **3** | Ready tras `en-002` |
| `hu-002` | Historia | Como `Tenant Admin`, quiero crear y gestionar sedes de mi empresa respetando el cupo asignado para separar el inventario y clientes acreditados por punto. | Cupo default `3` sedes (ajustable por `Super Admin`); bloquea crear sedes sobre el cupo; aísla inventario y cartera por sede. | **Must** | **3** | Ready (**A3** definido) |
| `hu-018` | Historia | Como `Tenant Admin`, quiero crear roles internos y asignar permisos granulares a empleados para controlar su acceso operativo. | Rol creado restringe módulos en backend/UI; un empleado no accede a permisos no asignados. | **Must** | **3** | Pendiente matriz permisos (**A3**) |
| `hu-003` | Historia | Como `Tenant Admin`, quiero activar la prueba de 3 días o el **plan único** vía checkout simulado (link/QR externo) con avisos de vencimiento. | Estado cambia de `trial` (3 días) a `pendiente`/`activo` por `Super Admin`; muestra alerta de vencimiento de pago Arkad `<= 3` días antes. | **Must** | **5** | Pendiente regla post-vencimiento (**A6** pospuesto) |
| `hu-004` | Historia | Como `Tenant Admin`, quiero seleccionar un motivo visual predefinido (tienda, panadería, cafetería, licorera) para adaptar la interfaz a mi negocio. | Selección persiste en perfil del Tenant y aplica el tema visual en escritorio y móvil. | **Should** | **3** | Ready |

### `EP-02`: Gobernanza de Datos y Cumplimiento Ley 1581 de 2012 (`PB-04`, `PB-05`)
| ID | Tipo | Historia / Habilitador (Formato INVEST) | Criterios de Aceptación Verificables (`T`) | MoSCoW | Fib | Estado |
| --- | --- | --- | --- | --- | --- | --- |
| `hu-005` | Historia | Como `Tenant Admin`, quiero mostrar aviso de privacidad y registrar autorización auditable al crear un cliente acreditado para cumplir Ley 1581. | Impide guardar cliente sin checkbox/constancia; guarda fecha, canal y usuario operador. | **Must** | **3** | Pendiente detalle legal (**A6** pospuesto) |
| `hu-006` | Historia | Como `Tenant Admin`, quiero consultar, rectificar y suprimir (anonimizar PII) datos de un titular vía ARCO conservando el historial financiero. | Supresión reemplaza PII por alias anónimo, deja auditoría ARCO y mantiene intactas facturas/montos. | **Should** | **5** | Pendiente regla deuda activa (**A6** pospuesto) |

### `EP-03`: Inventario por Sede y Cuentas Acreditadas (`PB-06`, `PB-07`)
| ID | Tipo | Historia / Habilitador (Formato INVEST) | Criterios de Aceptación Verificables (`T`) | MoSCoW | Fib | Estado |
| --- | --- | --- | --- | --- | --- | --- |
| `hu-007` | Historia | Como `Tenant Admin`/`Empleado`, quiero gestionar productos e inventario por sede con alertas de stock mínimo y sobrestock para evitar quiebres. | CRUD por `branch_id`; alerta cuando `stock <= stock_minimo` (configurable) o supera sobrestock (`>= 10x stock_minimo`). | **Must** | **5** | Ready (**A4** definido) |
| `hu-008` | Historia | Como `Tenant Admin`, quiero registrar compras a proveedores que sumen stock a una sede y creen el egreso o cuenta por pagar en finanzas. | Compra confirmada incrementa stock de la sede exacta y genera egreso (contado) o CxP con fecha de vencimiento (crédito) en `PB-08`. | **Must** | **5** | Ready (**A4** definido) |
| `hu-009` | Historia | Como `Tenant Admin`/`Empleado`, quiero registrar clientes acreditados en una sede específica con cupo límite y ver la lista consolidada "Cupos aprobados". | Cliente ligado a `branch_id` (no compartido entre sedes); muestra saldo actual, % usado, alerta al `>= 80%` y mora configurable (`>= 28/30/31` días). | **Must** | **3** | Ready (**A3/A4** definidos) |
| `hu-019` | Historia | Como `Tenant Admin`/`Empleado`, quiero registrar cargos a una cuenta acreditada validando cupo y descontando stock de la sede para eliminar la libreta. | Bloqueo estricto al superar `100%` del cupo o stock insuficiente en la sede; descuenta inventario y suma deuda del cliente. | **Must** | **5** | Ready (**A4** definido) |
| `hu-010` | Historia | Como `Tenant Admin`/`Empleado`, quiero registrar abonos a cuentas acreditadas generando un ingreso financiero automático. | Valida `0 < abono <= saldo_actual`; actualiza saldo y crea movimiento de ingreso en `PB-08`. | **Must** | **5** | Ready (**A4** definido) |

### `EP-04`: Facturación y Registro Financiero (`PB-08`)
| ID | Tipo | Historia / Habilitador (Formato INVEST) | Criterios de Aceptación Verificables (`T`) | MoSCoW | Fib | Estado |
| --- | --- | --- | --- | --- | --- | --- |
| `hu-011` | Historia | Como `Tenant Admin`/`Empleado`, quiero registrar facturas de venta de contado descontando stock de la sede y sumando ingreso en backend. | Rechaza venta si no hay stock suficiente en la sede; genera comprobante e ingreso automático. | **Must** | **3** | Ready (**A4** definido) |
| `hu-020` | Historia | Como `Tenant Admin`/`Empleado`, quiero emitir facturas a crédito y anular facturas erróneas ocultándolas sin borrado físico y revirtiendo stock y saldos. | Venta crédito enlaza a `PB-07`; anulación marca `ANULADA` y oculta en vista operativa normal (sin `DELETE`), devuelve stock a la sede y crea contra-movimiento. | **Must** | **5** | Ready (**A4** definido) |
| `hu-012` | Historia | Como `Tenant Admin`, quiero visualizar ingresos, egresos, CxC, CxP, margen (+/-) y alertas de facturas vencidas calculados en backend. | Totales calculados 100% en backend (`RNF-01`) coinciden con pruebas unitarias sobre datos semilla; resalta facturas vencidas. | **Must** | **5** | Ready (**A4** definido) |

### `EP-05`: Enrutamiento Dual, Agente IA Operativo y Resiliencia (`PB-09`–`PB-12`, `RF-16`, `RNF-01`)
| ID | Tipo | Historia / Habilitador (Formato INVEST) | Criterios de Aceptación Verificables (`T`) | MoSCoW | Fib | Estado |
| --- | --- | --- | --- | --- | --- | --- |
| `en-003` | Enabler | Implementar módulo único de negocio (SOLID/DRY) y enrutador dual Flujo A (REST) vs. Flujo B (IA) sin cálculos en LLM (`RF-16`, `RNF-01`). | Flujo A nunca llama al LLM; Tools de Flujo B reutilizan los mismos services de negocio del backend. | **Must** | **5** | Pospuesto (**A5**) |
| `en-006` | Enabler | Implementar anonimizador/rehidratador de PII en memoria antes de enviar contexto al proveedor LLM externo (Ley 1581). | Payload saliente al LLM reemplaza nombres/cédulas/teléfonos por aliases; respuesta se rehidrata al usuario. | **Must** | **3** | Pospuesto (**A5**) |
| `hu-013` | Historia | Como `Tenant Admin`/`Empleado`, quiero consultar en lenguaje natural stock, cupos aprobados, facturas vencidas y resumen financiero según mi RBAC. | Responde con cifras reales calculadas en backend; bloquea consultas fuera del rol/Tenant. | **Must** | **5** | Pospuesto (**A5**) |
| `hu-014` | Historia | Como `Tenant Admin`/`Empleado`, quiero confirmar en pantalla las ventas/cargos propuestos por el Agente IA (*Human-in-the-Loop*) antes de persistirlos. | El Agente muestra tarjeta de pre-confirmación sin mutar BD; solo ejecuta tras clic de confirmación. | **Must** | **5** | Pospuesto (**A5**) |
| `hu-021` | Historia | Como `Tenant Admin`/`Empleado`, quiero registrar compras y abonos vía Agente IA con validación de backend y confirmación humana previa. | Invoca validaciones de `hu-008`/`hu-010` en backend; exige confirmación humana antes de guardar. | **Should** | **5** | Pospuesto (**A5**) |
| `hu-015` | Historia | Como `Tenant Admin`, quiero recibir recomendaciones de reabastecimiento, sobrestock y márgenes negativos calculadas por el backend y narradas por la IA. | Indicadores numéricos calculados 100% en SQL/TypeScript; IA solo genera la recomendación. | **Should** | **5** | Pospuesto (**A5**) |
| `hu-016` | Historia | Como usuario de Arkad, quiero operar al 100% por UI tradicional y ver alertas deterministas (`RF-12`) si la API externa de IA falla. | Simulando fallo/timeout del LLM, UI y endpoint determinista de alertas operan sin errores `500`. | **Should** | **5** | Pospuesto (**A5**) |

### `EP-06`: Calidad, Despliegue Cloud y Entregables Capstone (`PB-13`)
| ID | Tipo | Historia / Habilitador (Formato INVEST) | Criterios de Aceptación Verificables (`T`) | MoSCoW | Fib | Estado |
| --- | --- | --- | --- | --- | --- | --- |
| `en-004` | Enabler | Implementar pruebas unitarias de lógica crítica/aislamiento, suite E2E del flujo principal y validación responsive (320px/768px/1440px). | Suite unitaria y E2E en verde sin errores de consola; vistas probadas en 3 breakpoints. | **Must** | **5** | Transversal Sprints 2–3 |
| `en-005` | Enabler | Desplegar en nube pública en AWS (frontend Next.js en AWS Amplify Hosting + backend NestJS en AWS App Runner con contenedor Docker + PostgreSQL en Amazon RDS/Aurora), activar `semantic-release` y exportar Documentos Técnicos PDF (ES/EN). | URL pública HTTPS operativa 24/7, freeze `-2 h` cumplido y ambos PDFs generados. | **Must** | **5** | Cierre Sprint 3 |
