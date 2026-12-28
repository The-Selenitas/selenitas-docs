# Descripción del Proyecto — Arkad

`[FASE 1: PLANIFICACIÓN]`

> **Proyecto:** Arkad | **Equipo:** Selenitas (`The-Selenitas`)  
> **Plazo estimado:** 20 días *(días no laborables: 24, 25, 30, 31 de diciembre y 1 de enero)*  
> **Documentos complementarios:** [Product_backlog.md](./Product_backlog.md) · [DoD.md](./DoD.md) · [workflow_estandares.md](./workflow_estandares.md) · [SRS.md](../02_analisis/SRS.md)

---

## 1. Resumen Ejecutivo y Propósito
**Arkad** es una plataforma web multi-tenant bajo modelo **Software as a Service (SaaS)** diseñada para micro-PYMEs y comercios locales (tiendas de barrio, panaderías, cafeterías, licoreras).

Su propósito es eliminar el control manual de libreta y hojas dispersas, centralizando la gestión de **sedes, inventario por sede, compras, cuentas acreditadas (deudores), facturación y registro financiero**, asistida por un **Asistente Operativo de Inteligencia Artificial** conectado a la cuenta del comercio y gobernada bajo la **Ley 1581 de 2012** (protección de datos personales en Colombia).

El valor central del sistema se mide en **horas operativas ahorradas** y **calidad de decisiones financieras y comerciales** basadas en datos reales.

---

## 2. Lógica de Negocio Diferencial (No-CRUD)
Arkad supera el enfoque CRUD tradicional mediante cuatro pilares integrados:

1. **Integración Estricta Facturación ↔ Inventario por Sede ↔ Cartera ↔ Registro Financiero:**
   - **PB-08** canaliza facturas de **venta de contado**, **venta a crédito/fiado** y **compras/obligaciones con proveedores**.
   - Toda venta o cargo a una cuenta acreditada (**PB-07**) **descuenta automáticamente del inventario de la sede** (**PB-06**).
   - Todo **abono** a una cuenta acreditada genera automáticamente su movimiento de ingreso en **PB-08**, y toda **compra** registra su afectación financiera (egreso o cuenta por pagar con alertas de vencimiento).
2. **Enrutamiento Dual y Agente Operativo de IA (`PB-09`–`PB-11`, `RF-16`, `RNF-01`):**
   - Separa peticiones en **Flujo A (determinista directo al backend)** para operaciones predefinidas y **Flujo B (IA)** exclusivamente para interpretación y generación de lenguaje natural.
   - **Prohibición estricta:** El LLM nunca realiza cálculos matemáticos ni evaluaciones lógicas de negocio; invoca funciones del **módulo único de lógica de negocio en el backend** (SOLID/DRY) con confirmación previa (*Human-in-the-Loop*).
   - Analiza patrones históricos para recomendar qué reabastecer, advertir sobrestock y alertar márgenes negativos o facturas vencidas.
3. **Modelo SaaS de Plan Único y Motivos Visuales (`PB-02`, `PB-03`):**
   - **Plan único** en el MVP, prueba gratuita de **3 días**, avisos de vencimiento de pago del servicio Arkad (**`<= 3` días** antes) y flujo de checkout simulado que deriva a enlace/QR externo.
   - Selección de motivos visuales predefinidos acordes al tipo de negocio.
4. **Multi-Sede y Roles Internos Configurables (`daily_14_dic.md`):**
   - Una empresa (Tenant) registra sus propias sedes (cupo default **`3` sedes**, ajustable por `Super Admin SaaS`) con manejo independiente de inventario **y clientes acreditados propios por sede** (no compartidos entre sedes), y crea roles internos con permisos configurables para sus empleados.

---

## 3. Actores y Control de Acceso (RBAC)

| Rol | Responsabilidad en el MVP |
| --- | --- |
| **Super Admin SaaS** | Administración global de Tenants, cupos de sede, activación manual y gestión de la suscripción SaaS. |
| **Tenant Admin** *(Cuenta madre)* | Dueño/administrador del comercio; gestiona sedes e inventario por sede, motivo visual, compras, facturación/finanzas, cuentas acreditadas, creación de roles internos de empleados, ejecución de derechos ARCO (Ley 1581) y operación total del Agente de IA. |
| **Empleado / Cajero** | Operación diaria según permisos internos asignados por el `Tenant Admin`; el Agente de IA hereda estrictamente sus restricciones de rol. |

> **Exclusiones explícitas del MVP:** Portal de consulta para el cliente final (**PB-15**), *marketplace* de motivos avanzados (**PB-14**), captura por lector de código de barras (`daily_14_dic.md`), pasarelas de pago reales en producción y contabilidad tributaria formal (PUC/NIIF/DIAN).

---

## 4. Arquitectura, Stack Tecnológico y Gobernanza de Datos

| Dimensión | Definición Oficial |
| --- | --- |
| **Frontend** | **Next.js** (TypeScript estricto, modularidad por componentes, responsiva y validación de formularios). |
| **Backend** | **NestJS** bajo **Layered Architecture** orientada a **SOLID** (`Controllers/DTOs` → `Services/Módulo Único de Negocio` → `Repositories/ORM` → `Infrastructure`), tipado estricto y manejo defensivo de errores. |
| **Base de Datos y Multi-Tenancy** | **PostgreSQL (Amazon RDS/Aurora PostgreSQL en AWS + TypeORM)** en mínimo **3FN** con `synchronize: false` y migraciones versionadas. Estrategia multi-tenant definida como **`schema-per-tenant`** (esquemas separados por Tenant en una sola BD), a formalizar en **`ADR-001` (Fase 3)** antes de codificar. |
| **Inteligencia Artificial y Resiliencia** | LLM en la nube con anonimización de PII antes del envío, *Tool Calling* sobre el módulo de negocio backend y **motor determinista de respaldo (`PB-12`)** si falla la API externa. |
| **Gobernanza y Ley 1581 de 2012** | Aviso de privacidad visible, registro auditable de autorización al crear clientes acreditados y flujo ARCO operado por el `Tenant Admin` mediante **anonimización de PII** para preservar la integridad financiera. |
| **Infraestructura** | Despliegue en nube pública en **AWS** (cumple el Enunciado: plataforma Cloud pública): **frontend Next.js en AWS Amplify Hosting + backend NestJS en AWS App Runner (contenedor Docker) + PostgreSQL en Amazon RDS/Aurora**, siguiendo el alcance depurado en [workflow_estandares.md](./workflow_estandares.md). |

---

## 5. Organización del Equipo y Entregables de Cierre
- **Equipo (6 Full-Stack):** Laura (PO/Back), Sebastian (SM/AI), Isaac (TL/Back/2do DevOps), Saeb (Back), Emanuel (Front), Santiago (QA/DevOps/Front).
- **Repositorios y Gestión:** Organización `The-Selenitas` (`frontend`, `backend`, `selenitas-docs`), Trello (tablero único) y Discord.
- **Calidad y Entregables:** Definidos en [DoD.md](./DoD.md), [workflow_estandares.md](./workflow_estandares.md) y el [Enunciado](../Enunciado_Proyecto_Integrador_Ruta_Avanzada_2026_C5_BQA.pdf) (freeze de código 2 h antes de sustentaciones, URL pública en nube, Mockups, Documentos Técnicos PDF en español e inglés por separado, Pitch Comercial en inglés y Pitch Técnico en español).
