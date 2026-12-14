# Descripción Formal del Proyecto — Arkad

`[FASE 1: PLANIFICACIÓN]`

> **Proyecto:** Arkad | **Equipo:** Los Arkadianos *(provisional)*  
> **Marco:** Proyecto Integrador de Ruta Avanzada (*CodeUp Riwi: Beyond Limits*)  
> **Documentos complementarios:** [Product_backlog.md](file:///C:/Users/SEBAS/Desktop/01_Workspaces/integrador/Product_backlog.md) | [planes_suscripcion.md](file:///C:/Users/SEBAS/Desktop/01_Workspaces/integrador/planes_suscripcion.md) | [DoD.md](file:///C:/Users/SEBAS/Desktop/01_Workspaces/integrador/DoD.md) | [rules.md](file:///C:/Users/SEBAS/Desktop/01_Workspaces/integrador/rules.md)

---

## 1. Resumen Ejecutivo y Propósito
**Arkad** es una plataforma web multi-tenant bajo modelo **Software as a Service (SaaS)** diseñada para micro-PYMEs y comercios locales (tiendas de barrio, panaderías, cafeterías, licoreras y estaderos).

Su propósito es eliminar el control manual en libreta y hojas dispersas, centralizando en una única operación contable y comercial la gestión de **inventario, compras, cuentas acreditadas (fiados), facturación y finanzas**, asistida por un **Agente Operativo de Inteligencia Artificial** conectado a la cuenta del comercio y gobernada bajo la **Ley 1581 de 2012** (protección de datos personales en Colombia).

El valor central del sistema se mide en **horas operativas ahorradas** y **calidad de decisiones financieras/comerciales** basadas en datos reales.

---

## 2. Lógica de Negocio Diferencial (No-CRUD)
Arkad supera el enfoque CRUD tradicional mediante un ciclo integrado de operación, contabilidad y asistencia inteligente:

1. **Integración Estricta Facturación ↔ Inventario ↔ Cartera ↔ Contabilidad:**
   - **PB-08 (Facturación y Finanzas)** canaliza facturas de **venta de contado**, **venta a crédito/fiado** y **compras/obligaciones con proveedores**.
   - Toda venta o cargo a una cuenta acreditada (**PB-07**) **descuenta automáticamente del inventario** (**PB-06**) para garantizar trazabilidad real de existencias.
   - Todo **abono** a una cuenta acreditada genera automáticamente su movimiento financiero de ingreso en **PB-08**, y toda **compra** registra su impacto contable correspondiente (egreso o cuenta por pagar con alertas de vencimiento).
2. **Agente Operativo y Analítico de IA (`PB-09`, `PB-10`, `PB-11`):**
   - Opera de manera transversal sobre **PB-06, PB-07 y PB-08** conectado a la cuenta autenticada del usuario.
   - Ejecuta acciones transaccionales mediante *Tool Calling* con confirmación previa (*Human-in-the-Loop*), responde consultas delicadas del negocio y analiza patrones históricos de ventas, compras, facturación y cartera para recomendar qué reabastecer, advertir sobrestock y alertar márgenes negativos o facturas vencidas.
3. **Modelo SaaS con Personalización por Motivo de Negocio (`PB-02`, `PB-03`):**
   - Suscripción en 3 niveles (**Básico 40%**, **Pro 70%**, **Ultra 100%**), prueba gratuita de **3 días**, permanencia mínima de **3 meses**, alertas desde **15 días antes** del vencimiento y flujo de checkout simulado en la app que deriva a enlace/QR externo (Nequi, Bancolombia, PayPal, etc.).
   - Selección de estilos/motivos visuales predefinidos acordes al giro del negocio (cafetería, panadería, licorera, etc.).

---

## 3. Actores y Control de Acceso (RBAC)

| Rol | Responsabilidad en el MVP |
| --- | --- |
| **Super Admin SaaS** | Administración global de Tenants, activación manual y gestión temporal de suscripciones SaaS. |
| **Tenant Admin** | Dueño/administrador del comercio; personaliza el motivo visual, gestiona inventario, compras, facturación, finanzas, cuentas acreditadas, empleados, cumplimiento de privacidad y opera el Agente de IA. |
| **Empleado / Cajero** | Operación diaria autorizada según permisos; el Agente de IA hereda estrictamente las restricciones de su rol. |

> **Exclusiones explícitas del MVP:** No habrá rol ni portal de consulta para el cliente final (**PB-15**). El *marketplace* para comprar nuevos motivos visuales avanzados queda para Post-MVP (**PB-14**).

---

## 4. Arquitectura, Stack Tecnológico y Gobernanza de Datos

| Dimensión | Definición Oficial |
| --- | --- |
| **Frontend** | **Next.js** (arquitectura modular por capas, responsiva, validaciones de formularios y manejo de estados). |
| **Backend** | **NestJS** bajo **Layered Architecture** obligatoria (Presentación/DTOs → Lógica de Negocio/Servicios → Acceso a Datos/Repositorios → Infraestructura), tipado estricto y manejo defensivo de errores. |
| **Base de Datos y Multi-Tenancy** | **PostgreSQL (Supabase + TypeORM)** normalizado mínimo hasta **3FN**. Aislamiento mediante **esquemas separados por Tenant** dentro de una sola base de datos compartida (el Frontend nunca accede ni referencia esquemas directamente). |
| **Inteligencia Artificial y Resiliencia** | Modelo LLM en la nube con **ocultamiento/anonimización de PII** antes del envío, permisos RBAC en herramientas del Agente y **motor determinista de respaldo en backend** (**PB-12**) para mantener alertas y operación continua si falla el proveedor LLM. |
| **Gobernanza y Ley 1581 de 2012** | Aviso de privacidad visible, registro auditable de autorización al crear clientes acreditados y flujo ARCO (consulta, actualización y supresión mediante **anonimización de PII** para conservar integridad contable). |
| **Infraestructura** | Despliegue en **nube pública** (cuentas y proveedor Cloud exacto a formalizar antes de Fase 4). |

---

## 5. Marco Metodológico y Estándares de Entrega (SDLC + Scrum)
- **Equipo:** 6 desarrolladores Full-Stack con distribución flexible (3 enfoque Front, 2 enfoque Back, 1 Scrum Master / AI Specialist), ~4 h/día en **Sprints de 1 semana** dentro de un calendario de **3 semanas** ([Enunciado](file:///C:/Users/SEBAS/Desktop/01_Workspaces/integrador/Enunciado_Proyecto_Integrador_Ruta_Avanzada_2026_C5_BQA.pdf)).
- **Herramientas únicas:** **Trello** (tablero Scrum), **GitHub** (repositorio único) y **Discord** (comunicación).
- **Calidad y Pruebas ([DoD.md](file:///C:/Users/SEBAS/Desktop/01_Workspaces/integrador/DoD.md)):** Pruebas unitarias completas sobre lógica de negocio, verificación E2E sin errores en consola, pruebas responsive de UI, revisión de documentación antes del Merge, PRs con 1 a 5 revisiones de pares y bitácora verificable de IA.
- **Entregables de cierre:** Repositorio GitHub (con último commit mínimo 2 horas antes de sustentaciones), aplicación desplegada en URL pública, Mockups/Prototipos, Documentos Técnicos PDF en español e inglés por separado, Pitch Comercial (100% inglés, máx. 10 min) y Pitch Técnico (español, máx. 20 min).

---

## 6. Pendientes Menores Antes de Código (Fase 4)
1. Definir la **estrategia oficial de ramas Git** en [DoD.md](file:///C:/Users/SEBAS/Desktop/01_Workspaces/integrador/DoD.md).
2. Revisar y ratificar los topes numéricos del plan **Ultra** en [planes_suscripcion.md](file:///C:/Users/SEBAS/Desktop/01_Workspaces/integrador/planes_suscripcion.md).
3. Formalizar métricas honestas de RNF (respaldo, tolerancia a fallos, tiempo real) y cuentas Cloud en Fase 2/3.
