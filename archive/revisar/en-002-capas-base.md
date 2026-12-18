# ADR-0001: Aislamiento de datos multi-tenant mediante un schema por tenant

- **Fecha:** 2026-12-16
- **Estado:** Aceptado
- **Autores:** [Tu nombre / Equipo de arquitectura]
- **Relacionado con:** [Módulo de onboarding de empresas / ERS-Seguridad]

## Contexto
Estamos desarrollando un software SaaS de gestión de finanzas y facturación utilizando **PostgreSQL** como motor de base de datos y **TypeORM** como ORM. Al manejar información contable, fiscal y financiera sensible de múltiples empresas (tenants), necesitamos garantizar un aislamiento estricto de los datos para evitar fugas de información entre clientes, facilitar auditorías, cumplir con normativas de privacidad y simplificar posibles respaldos o restauraciones individuales sin afectar al resto de usuarios.

## Opciones consideradas
1. **Tablas compartidas con columna `tenant_id` (Shared Database, Shared Schema):**
   - *Pros:* Muy bajo costo de infraestructura, migraciones de TypeORM sencillas (se aplican una sola vez en `public`) y escalabilidad sencilla en cantidad de tenants.
   - *Contras:* Alto riesgo de fuga de datos si se omite el filtro `WHERE tenant_id = ?` en alguna consulta (a menos que se configure Row-Level Security estricto); difícil restaurar o exportar los datos de un solo cliente.

2. **Un schema por tenant en PostgreSQL (Shared Database, Separate Schemas):**
   - *Pros:* Aislamiento lógico fuerte a nivel de motor sin multiplicar el costo de instancias; consultas más limpias y seguras al aislar por schema; facilidad para hacer backups (`pg_dump -n`), restauraciones o migraciones de un cliente específico.
   - *Contras:* TypeORM no gestiona migraciones multi-schema de forma nativa (requiere iterar sobre los schemas); el manejo de conexiones en TypeORM exige cuidado para evitar fugas de contexto entre peticiones concurrentes.

3. **Una base de datos independiente por tenant (Database per Tenant):**
   - *Pros:* Máximo nivel de aislamiento físico y rendimiento dedicado por cliente.
   - *Contras:* Costos de infraestructura elevados en etapas tempranas y alta carga operativa de mantenimiento.

## Decisión
Elegimos la **Opción 2: Un schema por tenant en PostgreSQL** usando **TypeORM**.

Para un sistema financiero y de facturación, la seguridad y el aislamiento de los datos priman sobre la simplicidad de las migraciones. Mantendremos un schema global (`public`) para la gestión maestra (registro de tenants, suscripciones, usuarios globales) y crearemos un schema dedicado (`tenant_<id>`) para los datos operativos y contables de cada empresa.

## Consecuencias
### Positivas
- Se reduce drásticamente el riesgo de mezclar datos financieros entre empresas por errores en los repositorios o QueryBuilders de TypeORM.
- Se simplifican las exportaciones y respaldos individuales mediante herramientas nativas de PostgreSQL (`pg_dump --schema=tenant_xyz`).
- Mantiene costos de infraestructura controlados sobre una única instancia de PostgreSQL.

### Negativas / Riesgos
- **Migraciones personalizadas en TypeORM:** Los comandos estándar (`typeorm migration:run`) solo apuntan a un schema a la vez; debemos construir un *runner* que lea todos los tenants activos en `public` y ejecute las migraciones pendientes iterando por cada schema.
- **Riesgo de contaminación de conexión (Connection Pooling):** Si se usa `SET search_path` sobre una conexión compartida del pool y no se reinicia o aísla dentro de una transacción (`SET LOCAL search_path`), una petición podría leer datos del tenant anterior.
- **Gestión de conexiones / DataSources:** Mantener múltiples instancias de `DataSource` en caché (una por tenant) puede agotar rápidamente el límite `max_connections` de PostgreSQL si no se configura un límite o estrategia LRU.

### Seguimiento / Mitigación
- **Aislamiento de consultas:** Ejecutar las operaciones del tenant encapsuladas en un `QueryRunner` con transacción explícita usando `SET LOCAL search_path TO "tenant_xyz", public;` (PostgreSQL revierte automáticamente `SET LOCAL` al hacer `COMMIT` o `ROLLBACK`), evitando mantener pools separados por tenant.
- **Automatización de Onboarding y Migraciones:** Implementar un servicio dedicado en el backend que ejecute `CREATE SCHEMA IF NOT EXISTS` y corra las migraciones iniciales de TypeORM al registrar una nueva empresa, además de un script CI/CD que actualice todos los schemas existentes en cada despliegue.
- **Pruebas de integración:** Incluir tests automatizados con peticiones concurrentes de dos tenants distintos para validar que no exista cruce de contexto en el pool de conexiones.

### Reglas y Cupos de sedes

**Contexto:** Cada empresa (Tenant) puede tener múltiples sedes (sucursales) para gestionar inventario, compras y cuentas acreditadas de forma independiente. El modelo actual establece un **plan único SaaS** con cupo configurable de sedes por empresa.

---

#### 1. Configuración Inicial de Cupos de Sedes
- **Cupo default:** 3 sedes por Tenant en el plan **MVP**.
- **Administración:** El cupo de sedes es gestionado por el **Super Admin SaaS** durante el onboarding inicial.
- **Asignación al Tenant Admin:** Al crear el Tenant, el Super Admin asigna el cupo de sedes disponible al nuevo Tenant Admin (cuenta madre).
- **Límite duro:** No se permite crear sedes beyond el cupo asignado sin actualizar el plan de suscripción.

#### 2. Flujo de Creación de Sedes
- **Solicitud:** El `Tenant Admin` solicita la creación de una nueva sede mediante la API `/sedes`.
- **Validación en Backend:**
  1. Se verifica que el Tenant tiene cupo disponible (`sedes_activas < cupo_asignado`).
  2. Se genera el schema/aislamiento correspondiente para la nueva sede (o se usa el schema compartido con `sede_id`).
  3. Se crea el registro en la tabla `sedes` con `tenant_id` y `status: activo`.
- **Respuesta:** Si hay cupo, la sede se crea con `cupo_clientes: 3` por defecto. Si no hay cupo, se retorna error `409` con mensaje "Cupo de sedes agotado".
- **Comportamiento:** Cada sede tiene **inventario independiente** (stock propio) pero comparte la base de datos y la suscripción del Tenant.

#### 3. Asignación de Sedes por Cliente (Default 3 por Cliente)
- Cada **cliente acreditado** puede asociarse a **hasta 3 sedes** inicialmente en el plan MVP.
- **Lógica de validación:**
  - Al crear un nuevo cliente acreditado (`RF-07`), se registran hasta 3 `sede_id` vinculados al cliente.
  - El sistema permite que un mismo cliente tenga operaciones (cargos/abonos) en hasta 3 sedes distintas del mismo Tenant, para facilitar compras en múltiples puntos de la empresa.
  - **Límite suave:** Si se intenta asociar una 4ª sede al cliente, se sugiere migrar o actualizar el modelo de asociación (Post-MVP).
  - **Validación de pertenencia:** Se asegura de que todas las sedes asociadas al cliente pertenezcan al mismo `tenant_id`.
- **Visualización:** El `Tenant Admin` y el propio cliente pueden consultar qué sedes están asociadas al perfil del cliente: "Sede 1, Sede 2, Sede 3".

**Nota:** Este diseño distingue de "cupo de clientes por sede" (límite de cuántos clientes tiene cada sede). Aquí el enfoque es en la **flexibilidad del cliente** para operar en múltiples sedes, el cual es común en cadenas pequeñas con pocos puntos de venta donde el mismo cliente frecuenta diferentes ubicaciones.

#### 4. Reglas de Gestión de Sedes por Rol
| Rol | Permisos sobre Sedes |
|-----|----------------------|
| **Super Admin SaaS** | - Ver todos los Tenants y sus sedes<br>- Asignar/modificar cupo de sedes por Tenant<br>- Dar de baja sedes inactivas<br>- Cambiar plan de suscripción (afecta cupo total) |
| **Empresa** | - Crear sedes (hasta agotar cupo asignado)<br>- Editar datos de la sede (nombre, dirección, horarios)<br>- Dar de baja su propia sede<br>- Ver inventario y cartera por sede<br>- Crear roles internos de empleados por sede<br>- Gestionar cupo de clientes por sede (solo vista/consulta en MVP) |
| **Empleado** | - Operación autorizada sobre la sede asignada en su perfil<br>- Consultar stock y facturas de su sede<br>- **No** puede crear ni eliminar sedes<br>- **No** tiene permisos sobre otras sedes del mismo Tenant |

#### 5. Inventario y Datos Independientes por Sede
- **Stock:** Cada sede mantiene su propio contador de stock (`stock_actual` por producto por sede).
- **Aislamiento de inventario:** El stock de cada sede es **100% independiente**; no hay transferencias automáticas ni inventario compartido entre sedes en el plan MVP.
- **Regla de visibilidad entre sedes:**
  - **Lectura permitida:** Todas las sedes pueden consultar/visualizar la lista de productos y sus niveles de stock en otras sedes del mismo Tenant a través de la vista consolidada.
  - **Modificación prohibida:** Nadie puede realizar operaciones de entrada/salida de stock en otra sede distinta a la propia (sin flujo de transferencia oficial Post-MVP).
  - **Propósito:** Facilita al cliente y al empleado verificar si un producto está disponible en otra sede antes de desplazarse, pero garantiza el control estricto de inventario por sede.
- **Excepción técnica (fallback determinista):** Si la API de IA falla, el sistema permite al Super Admin/o autorizado mover stock entre sedes mediante comando manual en dashboard, pero esto genera un registro de auditoría independiente y no modifica la "fuente oficial" de cada sede hasta que sea aprobado.
- **Compras y Ventas:** Toda venta o cargo a cuenta acreditada descontará stock de la **sede específica** relacionada con la transacción.
- **Reportes:** El Tenant Admin ve reportes agregados de todas sus sedes y reportes individuales por sede. Los reportes incluyen una columna "Disponible en otras sedes" que muestra el stock total del producto en todas las sedes del Tenant.

#### 6. Roles Internos por Sede (Configurables)
- El `Tenant Admin` puede crear roles internos configurables por sede (ej. "Jefe de Sedé", "Cajero", "Almacenista").
- Los permisos de estos roles se definen en la tabla `role_sede` y heredan restricciones del `tenant_id`.
- **MVP:** Roles básicos por defecto (sin personalización profunda por sede en la primera versión).

#### 7. Comportamiento ante Límite de Sedes o Clientes
| Escenario | Acción del Sistema |
|-----------|-------------------|
| Intentar crear sede cuando ya se alcanzó el cupo total del Tenant | Bloqueo con error `409 "Cupo de sedes agotado"` |
| Intentar crear cliente acreditado cuando la sede ya tiene 3 clientes | Bloqueo con error `409 "Cupo de clientes por sede agotado"` |
| Sedes inactivas por > 90 días | El Super Admin puede archivarlas (no liberan cupo automático) |
| Actualizar plan de suscripción | El cupo de sedes/cliente se ajusta según el nuevo plan (Básico/Pro/Ultra) |

#### 8. Migración y Datos Históricos
- Sedes ya existentes antes de esta ADR se marcan como "migración pendiente" y heredan cupo default de 3 clientes.
- Script de onboarding: cuenta sedes existentes por Tenant y ajusta el registro en `public.sedules` si es necesario.
- No se borran datos históricos de sedes al aplicar estas reglas.