# Requisitos Funcionales - Proyecto Arkad

## Visión General
Sistema SaaS multi-tenant para micro-PYMEs (tiendas de barrio, panaderías, cafeterías, licoreras, estaderos) que integra inventario, compras, cuentas acreditadas (fiados), facturación/finanzas y un Agente de IA operativo. El sistema debe cumplir con la Ley 1581 de 2012 (protección de datos personales en Colombia).

---

## Módulo 1: Tenants y Autenticación (RF-01 a RF-03)

### RF-01: Registro y Activación de Tenant
- El sistema debe permitir el registro/activación de una empresa (Tenant) nueva.
- Al crear un Tenant, el sistema debe generar automáticamente un esquema aislado en PostgreSQL.
- Login seguro con JWT (JSON Web Token) que incluya el `tenant_id` en el payload.
- RBAC (Control de Acceso Basado en Roles) con tres roles definidos:
  - **Super Admin SaaS**: Administración global de Tenants, activación manual y gestión temporal de suscripciones.
  - **Tenant Admin**: Dueño/administrador del comercio; personaliza motivo visual, gestiona inventario, compras, facturación, finanzas, cuentas acreditadas, empleados y opera el Agente de IA.
  - **Empleado / Cajero**: Operación diaria autorizada según permisos; el Agente de IA hereda estrictamente las restricciones de su rol.

### RF-02: Gestión de Suscripciones SaaS
- El sistema debe gestionar suscripciones SaaS con 3 planes definidos:
  - **Básico**: 40% de funcionalidad
  - **Pro**: 70% de funcionalidad
  - **Ultra**: 100% de funcionalidad
- Prueba gratuita de **3 días** disponible al registrarse.
- Suscripción mínima de **3 meses** requerida.
- Avisos automáticos desde **15 días antes** del vencimiento de la suscripción.
- Flujo de checkout simulado en la aplicación que deriva a enlace/QR externo para pago (Nequi, Bancolombia, PayPal, etc.).
- Administración manual temporal de suscripciones desde el rol **Super Admin** en el MVP.

### RF-03: Personalización Visual por Motivo de Negocio
- El sistema debe permitir seleccionar motivo/estilo visual predefinido por tipo de negocio al configurar la empresa.
- Motivos predefinidos acordes a: cafetería, panadería, licorería, tienda general, etc.
- Los límites de estilos disponibles dependen del plan de suscripción (Básico, Pro, Ultra).

---

## Módulo 2: Gobernanza y Ley 1581 de 2012 (RF-04 a RF-05)

### RF-04: Aviso de Privacidad y Registro de Autorización
- El sistema debe mostrar un aviso de privacidad visible y accesible en todo momento.
- Al crear un cliente acreditado (cliente con cuenta fiado), el sistema debe registrar obligatoriamente y de forma auditable la autorización de tratamiento de datos.
- El registro de autorización debe incluir: fecha, canal/origen de la autorización, datos personales tratados y rol del negocio (Responsable) vs. Arkad (Encargado).

### RF-05: Flujo ARCO (Actualización, Consulta, Supresión con Anonimización)
- El sistema debe implementar el flujo completo de derechos del titular de datos (ARCO):
  - **Consulta**: El cliente puede consultar sus datos personales que se encuentran en el sistema.
  - **Actualización**: El cliente puede actualizar sus datos personales (mediante anonimización/actualización registrada).
  - **Supresión/Anonimización**: El cliente puede solicitar supresión de datos personales, pero **no se debe borrar destructivamente** la integridad contable de ventas/históricas. En su lugar, los datos personales deben anonimizarse preservando el identificador contable.
- Todo flujo ARCO debe quedar registrado en un auditoría independiente.

---

## Módulo 3: Inventario y Compras (RF-06 a RF-07)

### RF-06: Gestión de Productos e Inventario
- El sistema debe permitir la gestión completa de productos (alta, consulta, edición).
- Registro de compras a proveedores con afectación contable automática en el módulo de finanzas.
- **Descuento automático y obligatorio** de stock ante cualquier venta o cargo a cuenta acreditada (fiado) para garantizar trazabilidad real de existencias.
- Control de **stock mínimo** por producto; sistema debe generar alertas cuando un producto reaches el stock mínimo (por agotarse).
- Detección de **sobrestock**: sistema debe alertar cuando los niveles de stock sean excesivos.

### RF-07: Gestión de Cuentas Acreditadas (Fiados)
- El sistema debe gestionar clientes con cuentas acreditadas (fiados), incluyendo:
  - Asignación de **cupo/límite de crédito** configurable por el negocio por cliente.
  - Cálculo automático de **saldo actual**, abonos, antigüedad de deuda.
  - Alertas cuando un cliente alcanza un umbral de crédito (ej. >80% del cupo) o entra en **mora**.
  - Registro de **cargos** ligados automáticamente al inventario (descuento obligatorio de stock).
  - Registro de **abonos** a cuentas acreditadas, los cuales generan automáticamente un movimiento financiero de ingreso en el módulo de facturación.
  - Control de **"quién debe"**: vista consolidada de todas las deudas y sus respectivos edades.

---

## Módulo 4: Facturación y Finanzas (RF-08 a RF-09)

### RF-08: Registro de Facturas y Operaciones Contables
- El sistema debe registrar los siguientes tipos de facturas/operaciones:
  - **Venta de contado**: Registro inmediato con afectación de inventario y ingreso financiero.
  - **Venta a crédito/fiado**: Registro ligado a cuenta acreditada con descuento automático de stock.
  - **Compras/obligaciones con proveedores**: Registro con afectación de egreso o cuentas por pagar, incluyendo alertas de vencimiento.
- El sistema debe calcular automáticamente:
  - **Ingresos** totales.
  - **Egresos** totales.
  - **Cuentas por cobrar** (venta a crédito).
  - **Cuentas por pagar** (compras a proveedores).
  - **Margen** (diferencia entre ingresos y egresos).
- Alertas automáticas de **facturas vencidas** (sobrepasadas las fechas de pago).

### RF-09: Agente de IA - Consultas Operativas
- El Agente de IA debe estar conectado a la cuenta autenticada del usuario y responder consultas del negocio.
- El agente debe poder consultar sobre:
  - Niveles de stock actual y alertas de stock bajo.
  - Deudas y cartera de clientes acreditados.
  - Estado de facturas (vencidas, pagadas, pendientes).
  - Resumen financiero del día/semana/mes.
- **Anonimización de PII**: Antes de enviar cualquier información a la API del LLM, el sistema debe eliminar/ocultar datos personales identificables (nombres completos, cédulas, teléfonos, correos electrónicos). Solo se pueden enviar IDs internos, montos, productos y fechas.

---

## Módulo 5: Agente de IA - Acciones Transaccionales (RF-10 a RF-12)

### RF-10: Agente de IA - Acciones con Confirmación Humana (Human-in-the-Loop)
- El Agente de IA debe poder ejecutar acciones operativas transaccionales sobre los módulos PB-06, PB-07 y PB-08.
- Todas las acciones del agente requieren **confirmación previa del usuario** (firma humana) antes de ejecutarse.
- Acciones permitidas del agente:
  - Registrar una venta (contado o a crédito/fiado).
  - Registrar una compra a proveedor.
  - Registrar un abono a cuenta acreditada.
  - Registrar un movimiento contable.
  - Ajustes de inventario autorizados.

### RF-11: Agente de IA - Análisis Analítico
- El Agente de IA debe analizar patrones históricos sobre ventas, compras, facturación y cartera.
- El agente debe recomendar:
  - **Qué reabastecer** (productos con movimiento bajo pero alta rotación potencial).
  - **Qué no pedir** (productos con sobrestock o rotación lenta).
  - Alertar **anomalías** (ventas inusuales, márgenes negativos, facturas con pagos atípicos).
- El análisis debe basarse en datos reales del sistema (PB-06, PB-07, PB-08).

### RF-12: Motor de Resiliencia IA (Fallback Determinista)
- El sistema debe incluir un motor determinista de respaldo en backend que mantenga alertas y operación continua si falla el proveedor de LLM en la nube.
- El fallback debe basarse en reglas SQL/código determinadas (no depende de APIs externas).
- Todas las acciones críticas deben funcionar **100% desde la interfaz tradicional** aunque la API de IA falle o no responda.

---

## Módulo 6: Enabler Técnico y Arquitectura (RF-13)

### RF-13: Requisitos Técnicos Obligatorios
- **Arquitectura Layered en NestJS**: Estructura obligatoria de capas:
  - Presentación (Controllers/DTOs)
  - Lógica de Negocio (Services/Use Cases)
  - Acceso a Datos (Repositories/ORM)
  - Infraestructura/Integraciones (IA, Supabase)
- **Base de datos normalizada** hasta 3FN (Tercera Forma Normal).
- **Aislamiento multi-tenant** mediante esquemas separados por Tenant dentro de una sola base de datos compartida.
- El Frontend nunca debe acceder ni referencia esquemas directamente; todo el aislamiento debe ocurrir en Backend.
- **Pruebas unitarias completas** sobre la lógica de negocio:
  - Cálculos de inventario.
  - Cálculos de cuentas acreditadas/fiados.
  - Cálculos de facturación/contabilidad.
  - Cálculo de márgenes y límites de planes.
  - Aislamiento multi-tenant.
- **Pruebas E2E** sin errores en consola del navegador ni en logs del servidor.
- **Pruebas responsive** de UI en tamaños móvil y escritorio.
- **Despliegue en nube pública** (proveedor a definir: AWS, Vercel + Supabase, etc.).
- **Documentos técnicos** en español e inglés por separado.

---

## Módulo 7: Post-MVP y Extensiones (RF-14 a RF-15)

### RF-14: Tienda de Estilos/Personalizaciones Avanzadas
- (Post-MVP) Mercado/marketplace para que el administrador compre nuevos motivos o personalizaciones avanzadas.
- No forma parte del MVP actual y queda descartado para la fase actual.

### RF-15: Portal de Consulta para Cliente Final
- (Fuera de MVP) Rol y vista de consulta directa para que el cliente final revise su propia cuenta acreditada.
- Descartado del MVP actual por exclusión explícita.

---

## Definiciones de Prioridad
- **Alta (MVP)**: RF-01 a RF-12. Estos son los requisitos críticos para el lanzamiento del MVP.
- **Media (MVP)**: RF-03 (personalización visual básica), RF-11 (análisis analítico básico), RF-12 (motor de fallback).
- **Baja (Post-MVP)**: RF-14 (marketplace de estilos), RF-15 (portal cliente final).
- **Fuera de MVP**: RF-15 (con explícitamente descartado).

---
*Documento generado basado en: descripcion_proyecto.md, Product_backlog.md, DoD.md, rules.md, daily_14_dic.md y Enunciado_Proyecto_Integrador_Ruta_Avanzada_2026_C5_BQA*