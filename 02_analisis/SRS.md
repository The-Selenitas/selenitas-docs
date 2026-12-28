# Software Requirements Specification (SRS) — Proyecto Arkad

`[FASE 2: ANÁLISIS DE REQUISITOS]`

| Campo | Valor |
| --- | --- |
| **Proyecto / Equipo** | Arkad / Selenitas (`The-Selenitas`) |
| **Estándar / Versión** | IEEE 830 adaptado a `selenitas-docs` · `v1.0.0` |
| **Plazo estimado** | 20 días *(no laborables: 24, 25, 30, 31 dic y 1 ene)* |
| **Referencias** | [README.md](../README.md) · [descripcion_proyecto.md](../01_planificacion/descripcion_proyecto.md) · [Product_backlog.md](../01_planificacion/Product_backlog.md) · [requisitos_funcionales.md](./requisitos_funcionales.md) · [requisitos_no_funcionales.md](./requisitos_no_funcionales.md) · [DoD.md](../01_planificacion/DoD.md) |

---

## 1. Introducción

### 1.1 Propósito
Definir de forma concisa y verificable el alcance, los requisitos funcionales, los requisitos no funcionales, la arquitectura de enrutamiento dual IA/Backend y los casos borde del **MVP de Arkad**, como entrada directa para la **Fase 3 (Diseño)**.

### 1.2 Alcance del Producto
**Arkad** es una plataforma web multi-tenant bajo modelo **SaaS (plan único)** para micro-PYMEs y comercios locales (tiendas de barrio, panaderías, cafeterías y licoreras). Centraliza la gestión de **sedes e inventario por sede, compras a proveedores, cuentas acreditadas (cupos aprobados), facturación/registro financiero y un Agente Operativo de IA**, bajo cumplimiento de la **Ley 1581 de 2012**.

Su valor se mide en **horas operativas ahorradas** frente al control manual en libreta y en la precisión de sus recomendaciones financieras/comerciales.

### 1.3 Exclusiones Explícitas del MVP (YAGNI)
- Portal web o rol de acceso para cliente final (`RF-15` / `PB-15`).
- Tienda/marketplace de motivos visuales avanzados (`RF-14` / `PB-14`).
- Lectura/ingreso de productos mediante código de barras (`daily_14_dic.md`).
- Integración real con pasarelas de pago en producción y contabilidad tributaria formal (PUC/NIIF/DIAN).

### 1.4 Actores del Sistema (RBAC)
- **Super Admin SaaS:** Administración global de Tenants, cupos de sedes, activación manual y gestión de la suscripción única SaaS.
- **Tenant Admin (Cuenta madre):** Dueño/administrador de la empresa; gestiona sedes e inventario por sede, motivo visual, compras, facturación/finanzas, cuentas acreditadas, creación de roles internos de empleados con permisos configurables, cumplimiento Ley 1581 (ARCO) y operación total del Agente IA.
- **Empleado / Cajero:** Operación diaria según permisos del rol interno asignado por el `Tenant Admin`; el Agente IA hereda estrictamente sus restricciones.

---

## 2. Descripción General y Orientación Arquitectónica (SOLID / DRY)

### 2.1 Stack Tecnológico y Entorno
- **Frontend:** Next.js (TypeScript `strict: true`).
- **Backend:** NestJS (TypeScript `strict: true`, **Layered Architecture** + **SOLID**).
- **Base de datos:** PostgreSQL (Amazon RDS/Aurora PostgreSQL en AWS + TypeORM, normalizada **3FN**, `synchronize: false`). Estrategia multi-tenant definida como **`schema-per-tenant`** (esquemas separados por Tenant en una sola BD), a formalizar en **`ADR-001` (Fase 3)** antes de codificar.
- **Infraestructura:** Despliegue en nube pública en **AWS**: **AWS Amplify Hosting** (frontend Next.js) + **AWS App Runner** (backend NestJS en contenedor Docker con HTTPS gestionado) + **Amazon RDS/Aurora PostgreSQL** (base de datos gestionada).

### 2.2 Arquitectura Híbrida de Doble Vía (Intent Routing — `RF-16` / `RNF-01`)
Para garantizar velocidad, bajo costo de tokens y cero errores matemáticos, el sistema separa el procesamiento en dos flujos que convergen en un **único módulo de lógica de negocio en el backend** (**SOLID: SRP/DIP + DRY**):

| Dimensión | Flujo A: Determinista (Reglas de Negocio) | Flujo B: IA (Lenguaje Natural y Análisis) |
| --- | --- | --- |
| **Disparador** | Formularios estructurados, acciones de UI o comandos predefinidos. | Texto libre, consultas ambiguas o solicitudes de análisis en lenguaje natural. |
| **Motor** | Backend NestJS directo (sin invocar al LLM). | LLM en la nube + *Function/Tool Calling* con anonimización previa de PII. |
| **Cálculos y Lógica** | Ejecutados 100% en funciones del backend. | **Prohibido en el LLM (`RNF-01`)**: el modelo invoca las mismas funciones del Flujo A y sintetiza la respuesta con confirmación previa (*Human-in-the-Loop*). |
| **Latencia / Costo** | Milisegundos / Cero tokens. | Segundos / Consumo controlado de tokens. |

### 2.3 Flujo Principal End-to-End (MVP)
1. **Onboarding SaaS:** Registro de empresa (Tenant), activación de prueba de 3 días o **plan único** (alertas de vencimiento de pago del servicio Arkad **`<= 3` días** antes y checkout simulado con link/QR externo) y selección de motivo visual.
2. **Configuración por Sede:** Creación de sedes (cupo default **`3` sedes**, inventario independiente por sede), productos (stock mínimo configurable y sobrestock **`10x`**), roles internos de empleados y clientes acreditados **vinculados a una sede específica** (no compartidos entre sedes, con autorización Ley 1581).
3. **Operación Transaccional:** Compras a proveedores, ventas (contado/crédito, con anulación por estado `ANULADA` y ocultamiento sin borrado físico) y abonos, con descuento automático de stock por sede y actualización de registro financiero.
4. **Operación y Resiliencia IA:** Consultas, acciones confirmadas y análisis de patrones mediante Flujo B, con **motor determinista de respaldo (`RF-12`)** si falla la API del LLM.

### 2.4 Restricciones y Dependencias
- **Ley 1581 de 2012:** Tenant = *Responsable*; Arkad = *Encargado*; autorización previa auditable y derechos ARCO operados por el `Tenant Admin` mediante anonimización de PII sin borrar historial financiero.
- **Restricción IA (`RNF-01`):** Toda operación matemática o evaluación lógica de negocio debe ejecutarse en el backend y nunca en el LLM.
- **Calendario:** 20 días de plazo estimado (sin actividad el 24, 25, 30, 31 de diciembre y 1 de enero).

---

## 3. Requisitos Específicos

### 3.1 Matriz Resumida de Requisitos Funcionales
Detalle completo en [requisitos_funcionales.md](./requisitos_funcionales.md) y trazabilidad de épicas en [Product_backlog.md](../01_planificacion/Product_backlog.md):

| ID | Módulo | Capacidad Principal | Prioridad |
| --- | --- | --- | --- |
| **RF-01** | Tenants, Sedes & Auth | Registro/activación de Tenant, aislamiento **`schema-per-tenant`** (`ADR-001`), gestión de **sedes** (cupo default **`3`**), login JWT y **roles internos configurables** por `Tenant Admin`. | Alta (MVP) |
| **RF-02** | Suscripción SaaS | Gestión de suscripción con **plan único**, prueba de 3 días, avisos de vencimiento de pago Arkad (**`<= 3` días**) y checkout simulado con link/QR externo. | Alta (MVP) |
| **RF-03** | Personalización | Selección de motivo visual predefinido por tipo de comercio. | Media (MVP) |
| **RF-04** | Ley 1581 (Privacidad) | Aviso de privacidad visible y registro auditable de autorización al crear cliente acreditado. | Alta (MVP) |
| **RF-05** | Ley 1581 (ARCO) | Flujo ARCO ejecutado por `Tenant Admin` (consulta, actualización y supresión por anonimización de PII sin borrar historial financiero). | Alta (MVP) |
| **RF-06** | Inventario por Sede | Gestión de productos por sede, compras a proveedores, descuento automático de stock ante ventas/fiados y alertas de mínimo configurable / sobrestock (**`10x`**). | Alta (MVP) |
| **RF-07** | Cuentas Acreditadas | Clientes acreditados **por sede específica** (no compartidos), cupos (alerta **`80%`**, bloqueo estricto **`100%`**, mora configurable **`>= 28/30/31` días**), cargos ligados a inventario de la sede, abonos con ingreso y vista "Cupos aprobados". | Alta (MVP) |
| **RF-08** | Facturación & Finanzas | Ventas (contado/crédito), anulación por ocultamiento sin borrado físico y compras; cálculo en backend de ingresos, egresos, CxC, CxP, margen y alertas de facturas vencidas. | Alta (MVP) |
| **RF-09** | Agente IA (Consultas) | Consultas operativas conectadas al usuario/tenant con anonimización de PII hacia el LLM. | Alta (MVP) |
| **RF-10** | Agente IA (Acciones) | Ejecución de acciones vía *Tool Calling* invocando funciones de negocio del backend, con confirmación humana previa. | Alta (MVP) |
| **RF-11** | Agente IA (Analítica) | Análisis de patrones (calculados en backend) para sugerir reabastecimiento, evitar sobrestock y alertar anomalías/márgenes negativos. | Media (MVP) |
| **RF-12** | Resiliencia IA | Motor determinista en backend (reglas/SQL) y operación 100% funcional por UI si cae el proveedor LLM. | Media (MVP) |
| **RF-16** | Agente IA (Enrutamiento) | Separación en Flujo A determinista directo al backend y Flujo B IA reservado únicamente para interpretación y generación de lenguaje natural. | Alta (MVP) |
| **RF-13** | Enabler Técnico | Layered Architecture + SOLID, BD 3FN, pruebas, despliegue Cloud público y Documentos Técnicos PDF (ES/EN). | Alta (MVP) |
| **RF-14 / RF-15** | Extensiones | Marketplace de estilos (`RF-14`: Post-MVP) y Portal Cliente / Código de barras (`RF-15` / `daily_14_dic`: Fuera de MVP). | Post-MVP / Fuera |

### 3.2 Reglas de Negocio Clave (No-CRUD)
1. **Integridad Inventario por Sede ↔ Cartera ↔ Registro Financiero:** Toda venta o cargo fiado valida y descuenta stock en la sede correspondiente; todo abono genera ingreso; toda compra impacta egresos o cuentas por pagar.
2. **Control de Cartera por Sede:** Cada cliente acreditado pertenece a una **sede específica** (sin compartirse entre sedes); los cargos generan alerta preventiva al **`80%`** del cupo, **bloqueo estricto al `100%`** y estado de mora configurable (**`>= 28`, `30` o `31` días**).
3. **Módulo Único + Confirmación Humana:** Ninguna mutación del Agente IA ocurre sin validación RBAC/`tenant_id`, ejecución en funciones del backend (`RNF-01`) y confirmación explícita del usuario.
4. **Inmutabilidad Financiera ante Supresión y Anulación (`RF-05`, `RF-08`):** La supresión ARCO anonimiza PII manteniendo intactos los montos históricos; las facturas anuladas (`ANULADA`) solo se ocultan de la operación normal sin borrado físico, revirtiendo stock y generando contra-movimiento.

### 3.3 Requisitos No Funcionales (Síntesis)
Detalle completo en [requisitos_no_funcionales.md](./requisitos_no_funcionales.md):

| Categoría | Compromiso Base del MVP |
| --- | --- |
| **Restricción IA (`RNF-01`)** | Prohibido que el LLM realice cálculos matemáticos o evaluaciones lógicas de negocio; toda operación se invoca y resuelve en funciones del backend. |
| **Seguridad y Multi-tenancy** | Contraseñas con bcrypt/argon2, JWT + RBAC estricto, HTTPS en producción y aislamiento verificado por tests entre Tenants y sedes. |
| **Gobernanza y Auditoría** | 100% de clientes acreditados con autorización Ley 1581, flujos ARCO operativos vía `Tenant Admin` y logs auditables de operaciones críticas. |
| **Tolerancia a Fallos** | Manejo global de excepciones HTTP, timeouts/reintentos hacia LLM y degradación elegante (100% operativo sin IA). |
| **Rendimiento y Tiempo Real** | Métricas preliminares (inventario ≤ 500 ms; transacciones ≤ 2 s; IA ≤ 3–8 s) sujetas a validación empírica en Fase 5; actualización en UI por refresco reactivo tras transacción HTTP (Flujo A), sin Supabase Realtime. |
| **Respaldo y Disponibilidad** | Backups/snapshots automáticos gestionados por Amazon RDS/Aurora (AWS) + scripts de migración/seed + exportación manual CSV/JSON por Tenant. |
| **Usabilidad y Calidad** | UI responsive (320px, 768px, 1440px), contraste ≥ 4.5:1, pruebas unitarias sobre lógica crítica, E2E del flujo principal y Code Review en PRs. |

### 3.4 Casos Borde (Edge Cases)
1. **Stock insuficiente por sede:** Intento de venta o cargo acreditado mayor al stock disponible en esa sede → rechazo sin alterar saldos.
2. **Exceso de cupo de crédito:** Cargo fiado que supera el **`100%`** del cupo del cliente → bloqueo estricto sin permitir la operación (alerta preventiva previa al **`80%`**).
3. **Supresión ARCO con historial activo:** Titular solicita supresión → anonimización de PII preservando saldos/facturas históricas.
4. **Fallo o timeout del proveedor LLM:** API externa caída → operación 100% funcional por Flujo A (UI) + alertas del motor determinista (`RF-12`).
5. **Acceso cruzado entre Tenants o Sedes:** Usuario intentando operar recursos de otro Tenant o sede no autorizada → rechazo inmediato (`403`/`404`) en backend.
6. **Vencimiento de prueba o suscripción:** Restricción de escritura permitiendo consulta/exportación y renovación sin pérdida de datos.

---

## 4. Criterio de Salida (Quality Gate Fase 2 → Fase 3)
- [ ] `SRS.md`, `requisitos_funcionales.md` y `requisitos_no_funcionales.md` consistentes entre sí (sin contradicción de planes, roles, sedes o IA).
- [ ] `RF-01`–`RF-16` y `RNF-01` aprobados por Product Owner y Scrum Master para pasar a diseño de arquitectura (`ADR-001`), modelo 3FN, contratos Swagger/OpenAPI y Mockups en **Fase 3**.
