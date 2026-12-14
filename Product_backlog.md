### PRODUCT BACKLOG

`[FASE 1: PLANIFICACIÓN]`

### Visión de Producto (Arkad)
Plataforma web SaaS para micro-PYMEs locales (tiendas, panaderías, cafeterías, licoreras, estaderos) que elimina el control manual en libreta integrando inventario, compras, cuentas acreditadas (fiados), facturación/finanzas y un **Agente de IA** que analiza patrones y ejecuta operaciones con cumplimiento de **Ley 1581 de 2012**.

> **Documentos relacionados:** [descripcion_proyecto.md](file:///C:/Users/SEBAS/Desktop/01_Workspaces/integrador/descripcion_proyecto.md) | [planes_suscripcion.md](file:///C:/Users/SEBAS/Desktop/01_Workspaces/integrador/planes_suscripcion.md) | [DoD.md](file:///C:/Users/SEBAS/Desktop/01_Workspaces/integrador/DoD.md)

---

### Product Backlog Priorizado

| ID | Épica / Módulo | Ítem de Backlog (Historia resumida) | Valor de Negocio | Prioridad |
| --- | --- | --- | --- | --- |
| **PB-01** | **Tenants & Auth** | Registro/activación de empresa (Tenant), creación automática de esquema aislado en PostgreSQL y login con JWT + RBAC (`Super Admin`, `Tenant Admin`, `Empleado/Cajero`). | Base multi-tenant segura. | **Alta (MVP)** |
| **PB-02** | **Tenants & Suscripciones** | Gestión de suscripción SaaS con 3 planes (`Básico`, `Pro`, `Ultra`), prueba gratuita de 3 días, suscripción mínima de 3 meses, avisos desde 15 días antes del vencimiento, flujo de checkout simulado en la app que deriva a link/QR de pago externo (Nequi, Bancolombia, PayPal, etc.) y administración manual temporal desde `Super Admin`. *(Ver [planes_suscripcion.md](file:///C:/Users/SEBAS/Desktop/01_Workspaces/integrador/planes_suscripcion.md)).* | Modelo SaaS monetizable y operable desde el MVP. | **Alta (MVP)** |
| **PB-03** | **Personalización** | Selección de motivo/estilo visual predefinido por tipo de negocio (ej. cafetería, tienda, licorera) al configurar la empresa según límites del plan. | Experiencia adaptada al comercio. | **Media (MVP)** |
| **PB-04** | **Gobernanza (Ley 1581)** | Aviso de privacidad visible + registro obligatorio y auditable de autorización de tratamiento de datos al crear un cliente acreditado. | Cumplimiento legal obligatorio. | **Alta (MVP)** |
| **PB-05** | **Gobernanza (Ley 1581)** | Flujo ARCO: consulta, actualización y supresión (mediante anonimización de PII sin romper integridad contable). | Protección de titulares y auditoría. | **Alta (MVP)** |
| **PB-06** | **Inventario & Compras** | Gestión de productos, registro de compras a proveedores (con afectación contable en **PB-08**), descuento automático obligatorio de stock ante ventas/fiados, control de stock mínimo y detección de sobrestock. | Trazabilidad real y prevención de quiebres/sobrecompras. | **Alta (MVP)** |
| **PB-07** | **Cuentas Acreditadas** | Gestión de clientes acreditados (fiados), asignación de cupo/límite, cargos ligados a inventario (descuento obligatorio de stock), registro de abonos (con ingreso automático a **PB-08**) y control de mora ("quién debe"). | Control de cartera y trazabilidad sin libreta. | **Alta (MVP)** |
| **PB-08** | **Facturación & Finanzas** | Registro de facturas de venta de contado, venta a crédito/fiado y facturas/compras de proveedores; cálculo contable de ingresos, egresos, cuentas por pagar/cobrar, margen (+/-) y alertas de facturas vencidas. | Núcleo transaccional de ventas, compras y contabilidad real. | **Alta (MVP)** |
| **PB-09** | **Agente de IA (Consultas)** | Chat conectado a la cuenta del negocio (con anonimización de PII antes del LLM) para consultar deudas, stock bajo, facturas vencidas y finanzas sobre **PB-06, PB-07 y PB-08**. | Ahorro directo de horas operativas. | **Alta (MVP)** |
| **PB-10** | **Agente de IA (Acciones)** | Ejecución de acciones operativas sobre **PB-06, PB-07 y PB-08** vía Tool Calling con confirmación previa del usuario (registrar ventas, compras, abonos, créditos o movimientos contables). | Diferencial real **No-CRUD**. | **Alta (MVP)** |
| **PB-11** | **Agente de IA (Analítica)** | Análisis de patrones históricos sobre **PB-06, PB-07 y PB-08** (ventas, compras, facturación y cartera) para recomendar qué reabastecer, qué no pedir y alertar anomalías o pérdidas. | Toma de decisiones rápida basada en datos. | **Media (MVP)** |
| **PB-12** | **Resiliencia IA** | Motor determinista de respaldo en backend (alertas por SQL/código) si la API del modelo en la nube falla. | Continuidad operativa. | **Media (MVP)** |
| **PB-13** | **Enabler Técnico** | Arquitectura Layered en NestJS, BD normalizada (3FN), pruebas unitarias completas/E2E/aislamiento/responsive, despliegue Cloud público y Documentos Técnicos (ES/EN). | Requisitos obligatorios del Enunciado. | **Alta (MVP)** |
| **PB-14** | **Extensión Estilos** | Tienda/marketplace para que el administrador compre nuevos motivos o personalizaciones avanzadas. | Monetización futura. | **Baja (Post-MVP)** |
| **PB-15** | **Portal Cliente** | Rol y vista de consulta directa para que el cliente final revise su propia cuenta acreditada. | Descartado del MVP actual. | **Fuera de MVP** |

---

### Definiciones Cerradas de Product Owner (Listo para Fase 2)

1. **Origen de ventas, salidas de inventario y contabilidad (`PB-06`, `PB-07`, `PB-08`, `PB-10`, `PB-11`):**
   - **PB-08** opera como módulo de registro de facturas (venta de contado, venta a crédito/fiado y compra/obligaciones con proveedores).
   - Toda venta o fiado (**PB-07 / PB-08**) **descuenta stock obligatoriamente** de **PB-06** para garantizar trazabilidad.
   - Todo abono a cuenta acreditada (**PB-07**) genera automáticamente su **movimiento contable de ingreso** en **PB-08**, y toda compra (**PB-06**) registra la afectación financiera correspondiente en **PB-08**.
   - El **Agente de IA** consulta, analiza y ejecuta acciones de forma integrada sobre **PB-06, PB-07 y PB-08**.
2. **Alcance del pago y suscripciones SaaS (`PB-02`):**
   - Flujo de checkout **simulado directamente en la plataforma**; al aprobarse/confirmarse la solicitud, genera un **link o código QR externo** hacia la pasarela/medio bancario elegido (Nequi, Bancolombia, PayPal, etc.).
   - 3 planes definidos (**Básico 40%**, **Pro 70%**, **Ultra 100%** — ver [planes_suscripcion.md](file:///C:/Users/SEBAS/Desktop/01_Workspaces/integrador/planes_suscripcion.md)), prueba gratuita de **3 días**, suscripción mínima de **3 meses** y alertas automáticas desde **15 días antes** del vencimiento.
   - La gestión manual/activación de Tenants y suscripciones recae temporalmente en el **`Super Admin`** en el MVP.

> **Único pendiente operativo antes de programar (Fase 4):** Revisar y aprobar los valores numéricos base del plan **Ultra** en [planes_suscripcion.md](file:///C:/Users/SEBAS/Desktop/01_Workspaces/integrador/planes_suscripcion.md) y definir el **flujo de ramas Git** en [DoD.md](file:///C:/Users/SEBAS/Desktop/01_Workspaces/integrador/DoD.md).
