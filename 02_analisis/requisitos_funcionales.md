# Requisitos Funcionales — Proyecto Arkad

`[FASE 2: ANÁLISIS DE REQUISITOS]`

> **Documento maestro asociado:** [SRS.md](./SRS.md) · **Backlog:** [Product_backlog.md](../01_planificacion/Product_backlog.md)

---

## Módulo 1: Tenants, Sedes, Autenticación y Personalización (`RF-01` a `RF-03`)

### `RF-01`: Registro de Tenant, Sedes y Roles Internos (RBAC)
- El sistema debe permitir registrar/activar una empresa (`Tenant`) y administrar **múltiples sedes** por empresa según el cupo configurado (por defecto **`3` sedes por Tenant**, ajustable por `Super Admin SaaS`).
- Aislamiento multi-tenant estricto en PostgreSQL mediante **`schema-per-tenant`** (esquemas separados por Tenant en una sola BD; detalles técnicos de `QueryRunner`/`search_path` y migraciones multi-esquema a formalizar en `ADR-001` en Fase 3).
- Login seguro con JWT que incluya contexto de Tenant y permisos activos.
- RBAC con tres niveles base:
  - **Super Admin SaaS:** Administración global de Tenants, cupos de sedes, activación manual y gestión de la suscripción única en el MVP.
  - **Tenant Admin (Cuenta madre):** Dueño/administrador; gestiona sedes, inventario por sede, motivo visual, compras, facturación/finanzas, cuentas acreditadas, creación de **roles internos configurables para empleados**, ejecución de ARCO (Ley 1581) y operación completa del Agente IA.
  - **Empleado / Cajero:** Operación diaria conforme a los permisos del rol interno asignado por el `Tenant Admin`; el Agente IA hereda estrictamente dichas restricciones.

### `RF-02`: Gestión de Suscripción SaaS (Plan Único)
- El sistema gestionará la suscripción bajo un **plan único** en el MVP (`daily_14_dic.md`), eliminando la segmentación en múltiples planes.
- Prueba gratuita de **3 días** al registrar un nuevo Tenant y avisos automáticos previos al vencimiento de pago del servicio Arkad (**`<= 3` días** antes).
- Flujo de checkout simulado en la aplicación que genera un enlace/QR externo hacia medios de pago (ej. Nequi, Bancolombia, PayPal).
- Activación y gestión manual temporal desde `Super Admin SaaS` en el MVP.

### `RF-03`: Personalización Visual por Motivo de Negocio
- El `Tenant Admin` debe poder seleccionar un motivo/estilo visual predefinido acorde al giro de su comercio (cafetería, panadería, licorería, tienda general).

---

## Módulo 2: Gobernanza de Datos y Ley 1581 de 2012 (`RF-04` a `RF-05`)

### `RF-04`: Aviso de Privacidad y Registro de Autorización
- Mostrar aviso de privacidad visible y accesible en los flujos de captura de datos personales.
- Al registrar un cliente acreditado, almacenar de forma obligatoria y auditable su autorización de tratamiento de datos (fecha, canal/origen, alcance de datos tratados y rol de *Responsable* del Tenant frente a *Encargado* de Arkad).

### `RF-05`: Flujo ARCO Operado por el `Tenant Admin`
- Dado que no existe portal para cliente final (`RF-15` fuera de MVP), el `Tenant Admin` ejecuta a solicitud del titular los derechos ARCO:
  - **Consulta y Actualización:** Consultar y rectificar datos personales registrados del titular.
  - **Supresión por Anonimización:** Anonimizar los datos personales identificables sin eliminar destructivamente las facturas ni los movimientos financieros históricos.
- Toda operación ARCO debe quedar registrada en auditoría independiente.

---

## Módulo 3: Inventario por Sede y Cuentas Acreditadas (`RF-06` a `RF-07`)

### `RF-06`: Gestión de Productos, Sedes y Compras
- Cada sede registrada por el Tenant mantiene su propio **manejo independiente de inventario** (`daily_14_dic.md`).
- Alta, consulta y edición de productos por sede, y registro de compras a proveedores con afectación automática en `RF-08`.
- **Descuento automático obligatorio** de stock en la sede correspondiente ante cualquier venta o cargo a cuenta acreditada (validando stock no negativo por sede).
- Alertas de **stock mínimo** (umbral configurable por producto/sede) y detección de **sobrestock** (`>= 10x` respecto al stock mínimo).

### `RF-07`: Gestión de Cuentas Acreditadas 
- Registro de clientes acreditados **vinculados a una sede específica** (`branch_id`, no compartidos entre sedes) dentro del esquema del Tenant.
- Asignación de **cupo/límite de crédito** configurable por cliente.
- Cálculo automático en backend de **saldo actual**, abonos y antigüedad de deuda.
- Alerta preventiva al alcanzar el **`80%`** del cupo aprobado, **bloqueo estricto al `100%`** (impide cargos que superen el cupo) y alerta de **mora** con umbral configurable entre **`>= 28`, `30` o `31` días**.
- Registro de cargos ligados al inventario de la sede (descuento de stock) y abonos (`0 < abono <= saldo_actual`) que generan ingreso automático en `RF-08`.
- Vista consolidada de cartera ("Cupos aprobados") por sede.

---

## Módulo 4: Facturación y Registro Financiero (`RF-08`)

### `RF-08`: Registro de Facturas y Movimientos Financieros
- Registrar **venta de contado** (impacto en inventario + ingreso), **venta a crédito/fiado** (cuenta acreditada + descuento de stock) y **compras/obligaciones con proveedores** (egreso o cuenta por pagar con alerta de vencimiento).
- **Anulación sin borrado físico (solo ocultamiento):** Las facturas confirmadas nunca se eliminan físicamente (`DELETE` prohibido); al anularse cambian a estado `ANULADA`, se ocultan de la vista operativa normal, devuelven el stock a la sede y registran el contra-movimiento financiero/cartera.
- Calcular automáticamente en backend: ingresos totales, egresos totales, cuentas por cobrar, cuentas por pagar y margen (+/-), junto con alertas de facturas vencidas.

---

## Módulo 5: Enrutamiento Dual y Agente Operativo de IA (`RF-09` a `RF-12`, `RF-16`)

### `RF-16`: Enrutamiento de Flujos (Intent Routing)
- El sistema debe separar el procesamiento de solicitudes en dos flujos independientes: un **flujo determinista (Flujo A)** directo hacia el backend para operaciones predefinidas y un **flujo de IA (Flujo B)** reservado únicamente para la interpretación y generación de lenguaje natural.
- Ambos flujos deben consumir el mismo módulo único de lógica de negocio en el backend (`SOLID`/`DRY`).

### `RF-09`: Agente de IA — Consultas Operativas
- Conectado a la cuenta autenticada (respetando Tenant, sede y RBAC) para responder consultas sobre stock, cartera, facturas vencidas y resumen financiero.
- **Anonimización de PII:** Antes de invocar al LLM externo, ocultar/eliminar datos personales identificables (nombres completos, cédulas, teléfonos, correos), enviando solo IDs internos, montos, productos y fechas.

### `RF-10`: Agente de IA — Acciones Transaccionales (*Human-in-the-Loop*)
- Ejecutar acciones operativas sobre inventario, cartera y registro financiero mediante *Tool Calling* invocando funciones del backend (nunca calculando en el LLM).
- Toda mutación requiere **confirmación humana previa** del usuario antes de persistirse.

### `RF-11`: Agente de IA — Análisis de Patrones
- Analizar patrones históricos calculados por el backend sobre ventas, compras, facturación y cartera para recomendar qué reabastecer, qué no pedir por sobrestock y alertar anomalías o márgenes negativos.

### `RF-12`: Motor de Resiliencia IA (Fallback Determinista)
- Respaldo determinista en backend basado en reglas/SQL que mantenga alertas activas y operación 100% funcional desde la interfaz tradicional si falla el proveedor LLM externo.

---

## Módulo 6: Enabler Técnico y Exclusiones (`RF-13` a `RF-15`)

- **`RF-13` (MVP):** Layered Architecture + SOLID en NestJS, PostgreSQL normalizado en 3FN, pruebas unitarias sobre lógica crítica, E2E del flujo principal, UI responsive, despliegue público en nube y Documentos Técnicos PDF en español e inglés.
- **`RF-14` (Post-MVP):** Marketplace para adquirir motivos visuales avanzados.
- **`RF-15` (Fuera de MVP):** Portal de consulta directa para cliente final (junto con el ingreso de productos por lector de código de barras, excluido en `daily_14_dic.md`).
