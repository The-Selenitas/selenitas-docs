# Modelo de Datos 3FN — Núcleo Multi-Tenant, Sedes y RBAC Base

| Campo | Valor |
| --- | --- |
| **Estado** | Propuesto (pendiente aprobación por PR) |
| **Fecha** | 2026-12-22 |
| **Proyecto** | Arkad / Selenitas (`The-Selenitas`) |
| **Responsable** | Saeb (Backend) — apoyo: Isaac (TL) |
| **Revisión** | Isaac (TL), Laura (PO) |
| **Trazabilidad** | `EP-01` / `PB-01` / `PB-02` · `hu-001` · `hu-002` · `hu-017` · `hu-018` · `task-002` · `en-002` |
| **Dependencia** | `task-001` / `ADR-001` (`03_diseno/ADR-001.md`, PR #3) |
| **Implementación** | repo `backend` (NestJS + TypeORM + PostgreSQL/Supabase), `synchronize: false` |

## 1. Objetivo y alcance

Definir el **DER mínimo normalizado (3FN)** para la migración inicial TypeORM del núcleo SaaS, coherente con `ADR-001` (`schema-per-tenant`):

- **Esquema `public` (control plane):** `tenants`, `subscriptions` (plan único, prueba 3 días, alerta de vencimiento `<= 3` días).
- **Esquema por Tenant (`tenant_<id>`):** `branches` (cupo default 3), `users`, `roles`, `role_permissions`, `user_branches` (RBAC base / asignación por sede).

Fuera de alcance de esta versión (se amplía en `task-003`): inventario, compras, cartera/abonos, facturas, ARCO/auditoría transaccional.

## 2. Decisiones de diseño (alineadas con ADR-001)

- **Aislamiento físico:** `schema-per-tenant`. No hay `tenant_id` en tablas operativas del esquema tenant; el aislamiento lo da el esquema.
- **Sin FKs físicas `public` ↔ `tenant_*`:** la relación se valida en dominio/servicio y por provisionamiento transaccional.
- **PKs:** UUID (`gen_random_uuid()` / `uuid_generate_v4()` según extensión disponible). Se asume `pgcrypto` o `uuid-ossp` habilitada en Supabase.
- **Timestamps:** `created_at`, `updated_at` (`timestamptz`, default `NOW()`), `deleted_at` para borrado lógico donde aplica.
- **Naming:** `snake_case`, tablas en plural, constraints `pk_`, `fk_`, `uq_`, `chk_`, `idx_`.
- **`synchronize: false`:** toda creación/cambio via migraciones TypeORM versionadas.
- **3FN:** sin atributos multivaluados, sin dependencias parciales (PKs simples UUID) y sin dependencias transitivas; catálogos/estados se restringen por `CHECK`/enum controlado y relaciones explícitas.

## 3. Diagrama Entidad-Relación (Mermaid)

```mermaid
erDiagram
    %% =========================
    %% PUBLIC SCHEMA (CONTROL)
    %% =========================
    TENANTS ||--o{ SUBSCRIPTIONS : "has"

    TENANTS {
        uuid id PK
        varchar name
        varchar slug UK
        varchar schema_name UK
        varchar business_type
        varchar status
        int max_branches
        varchar owner_name
        varchar owner_email
        varchar nit
        varchar phone
        timestamptz activated_at
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }

    SUBSCRIPTIONS {
        uuid id PK
        uuid tenant_id FK
        varchar plan_code
        varchar status
        timestamptz trial_starts_at
        timestamptz trial_ends_at
        timestamptz current_period_starts_at
        timestamptz current_period_ends_at
        varchar checkout_reference
        timestamptz activated_at
        timestamptz cancelled_at
        timestamptz created_at
        timestamptz updated_at
    }

    %% =========================
    %% TENANT SCHEMA (PER TENANT)
    %% =========================
    ROLES ||--o{ ROLE_PERMISSIONS : "grants"
    ROLES ||--o{ USERS : "assigns"
    USERS ||--o{ USER_BRANCHES : "assigned_to"
    BRANCHES ||--o{ USER_BRANCHES : "has"

    BRANCHES {
        uuid id PK
        varchar code UK
        varchar name UK
        varchar address
        varchar phone
        boolean is_main
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }

    ROLES {
        uuid id PK
        varchar code UK
        varchar name UK
        text description
        boolean is_system
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }

    ROLE_PERMISSIONS {
        uuid id PK
        uuid role_id FK
        varchar permission_code
        timestamptz created_at
    }

    USERS {
        uuid id PK
        uuid role_id FK
        varchar email UK
        varchar full_name
        varchar password_hash
        boolean is_active
        timestamptz last_login_at
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }

    USER_BRANCHES {
        uuid id PK
        uuid user_id FK
        uuid branch_id FK
        boolean is_default
        timestamptz assigned_at
    }
```

> Nota: `TENANTS`/`SUBSCRIPTIONS` viven en `public`. El bloque tenant se replica por cada `tenant_<id>`. No existe FK física entre `public.tenants` y objetos tenant; el vínculo es lógico por `tenants.schema_name` + contexto resuelto por backend.

## 4. Esquema `public` (control plane)

### 4.1 `public.tenants`

Empresa/Tenant SaaS. Fuente de verdad para activación, cupo de sedes y nombre de esquema físico.

| Columna | Tipo | Nulo | Default | Restricciones / Regla |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | NO | `gen_random_uuid()` | `pk_tenants` |
| `name` | `varchar(120)` | NO | - | nombre comercial; `chk_tenants_name_len` (`length(trim(name)) >= 2`) |
| `slug` | `varchar(64)` | NO | - | `uq_tenants_slug`; formato `^[a-z0-9]+(?:-[a-z0-9]+)*$` |
| `schema_name` | `varchar(63)` | NO | - | `uq_tenants_schema_name`; inmutable; formato `^tenant_[a-z0-9_]{3,48}$` |
| `business_type` | `varchar(32)` | NO | `'GENERAL_STORE'` | `chk_tenants_business_type` (`GENERAL_STORE`,`BAKERY`,`CAFE`,`LIQUOR_STORE`) |
| `status` | `varchar(24)` | NO | `'PENDING'` | `chk_tenants_status` (`PENDING`,`ACTIVE`,`SUSPENDED`,`CANCELLED`) |
| `max_branches` | `integer` | NO | `3` | `chk_tenants_max_branches` (`>=1 AND <=50`); cupo default 3 |
| `owner_name` | `varchar(150)` | NO | - | cuenta madre (Tenant Admin) referencia de onboarding |
| `owner_email` | `varchar(150)` | NO | - | email de contacto/onboarding; único operativo por política de app (validar en servicio; índice opcional parcial) |
| `nit` | `varchar(30)` | SI | `NULL` | opcional MVP |
| `phone` | `varchar(30)` | SI | `NULL` | opcional |
| `activated_at` | `timestamptz` | SI | `NULL` | se setea al activar |
| `created_at` | `timestamptz` | NO | `now()` | auditoría |
| `updated_at` | `timestamptz` | NO | `now()` | auditoría |
| `deleted_at` | `timestamptz` | SI | `NULL` | soft delete |

Índices: `uq_tenants_slug`, `uq_tenants_schema_name`, `idx_tenants_status` (`status`) WHERE `deleted_at IS NULL`.

### 4.2 `public.subscriptions`

Suscripción de plan único por Tenant. Soporta prueba 3 días y alerta de vencimiento.

| Columna | Tipo | Nulo | Default | Restricciones / Regla |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | NO | `gen_random_uuid()` | `pk_subscriptions` |
| `tenant_id` | `uuid` | NO | - | `fk_subscriptions_tenant` -> `public.tenants(id)` ON DELETE RESTRICT |
| `plan_code` | `varchar(32)` | NO | `'SINGLE_PLAN'` | `chk_subscriptions_plan_code` = `SINGLE_PLAN` |
| `status` | `varchar(24)` | NO | `'TRIAL'` | `chk_subscriptions_status` (`TRIAL`,`PENDING_PAYMENT`,`ACTIVE`,`EXPIRED`,`CANCELLED`) |
| `trial_starts_at` | `timestamptz` | NO | `now()` | inicio trial |
| `trial_ends_at` | `timestamptz` | NO | `now() + interval '3 days'` | fin trial; `chk_subscriptions_trial_dates` (`trial_ends_at > trial_starts_at`) |
| `current_period_starts_at` | `timestamptz` | SI | `NULL` | periodo pago activo |
| `current_period_ends_at` | `timestamptz` | SI | `NULL` | vencimiento periodo pago |
| `checkout_reference` | `varchar(120)` | SI | `NULL` | ref. link/QR externo (simulado MVP) |
| `activated_at` | `timestamptz` | SI | `NULL` | activación manual/confirmada por Super Admin |
| `cancelled_at` | `timestamptz` | SI | `NULL` | cancelación |
| `created_at` | `timestamptz` | NO | `now()` | auditoría |
| `updated_at` | `timestamptz` | NO | `now()` | auditoría |

Índices/restricciones:
- `idx_subscriptions_tenant_id` (`tenant_id`).
- `idx_subscriptions_status_ends` (`status`, `trial_ends_at`, `current_period_ends_at`) para consulta de alertas.
- Regla de negocio (servicio): máximo una suscripción activa/trial vigente por tenant (validar en transacción; opcional índice parcial único por estado vigente).

**Alerta de vencimiento (<= 3 días):** campo derivado en consulta, no persistido.

```sql
-- Ejemplo de consulta (control plane)
SELECT
  s.id,
  s.tenant_id,
  s.status,
  COALESCE(s.current_period_ends_at, s.trial_ends_at) AS effective_ends_at,
  (COALESCE(s.current_period_ends_at, s.trial_ends_at) <= (now() + interval '3 days')
   AND COALESCE(s.current_period_ends_at, s.trial_ends_at) > now()) AS is_expiring_soon
FROM public.subscriptions s
WHERE s.status IN ('TRIAL', 'ACTIVE');
```

## 5. Esquema por Tenant (`tenant_<id>`)

> Las tablas siguientes se crean dentro de cada esquema tenant. Nombres mostrados sin prefijo de esquema; en migración se ejecutan con `search_path` al tenant.

### 5.1 `branches`

Sedes operativas del Tenant.

| Columna | Tipo | Nulo | Default | Restricciones / Regla |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | NO | `gen_random_uuid()` | `pk_branches` |
| `code` | `varchar(32)` | NO | - | `uq_branches_code`; código corto estable |
| `name` | `varchar(120)` | NO | - | `uq_branches_name_active` (recomendado parcial por `deleted_at IS NULL`) |
| `address` | `varchar(255)` | SI | `NULL` | - |
| `phone` | `varchar(30)` | SI | `NULL` | - |
| `is_main` | `boolean` | NO | `false` | solo una sede principal por tenant (índice parcial único `uq_branches_main`) |
| `is_active` | `boolean` | NO | `true` | operación habilitada |
| `created_at` | `timestamptz` | NO | `now()` | - |
| `updated_at` | `timestamptz` | NO | `now()` | - |
| `deleted_at` | `timestamptz` | SI | `NULL` | soft delete |

Regla de cupo: al crear sede, servicio valida `COUNT(*) active branches < public.tenants.max_branches` (default 3) en transacción.

### 5.2 `roles`

Roles RBAC configurables por Tenant (base interna).

| Columna | Tipo | Nulo | Default | Restricciones / Regla |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | NO | `gen_random_uuid()` | `pk_roles` |
| `code` | `varchar(50)` | NO | - | `uq_roles_code` (`TENANT_ADMIN`, `EMPLOYEE_CASHIER`, etc.) |
| `name` | `varchar(80)` | NO | - | nombre visible |
| `description` | `text` | SI | `NULL` | - |
| `is_system` | `boolean` | NO | `false` | roles base no eliminables |
| `is_active` | `boolean` | NO | `true` | - |
| `created_at` | `timestamptz` | NO | `now()` | - |
| `updated_at` | `timestamptz` | NO | `now()` | - |
| `deleted_at` | `timestamptz` | SI | `NULL` | soft delete |

Semilla mínima (idempotente): `TENANT_ADMIN` (sistema), `EMPLOYEE_CASHIER` (sistema/base).

### 5.3 `role_permissions`

Permisos granulares por rol (normaliza relación rol-permiso, evita campos multivaluados).

| Columna | Tipo | Nulo | Default | Restricciones / Regla |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | NO | `gen_random_uuid()` | `pk_role_permissions` |
| `role_id` | `uuid` | NO | - | `fk_role_permissions_role` -> `roles(id)` ON DELETE CASCADE |
| `permission_code` | `varchar(64)` | NO | - | formato `resource:action` (ej. `inventory:read`) |
| `created_at` | `timestamptz` | NO | `now()` | - |

Restricciones: `uq_role_permissions_role_permission` (`role_id`, `permission_code`).

### 5.4 `users`

Usuarios del Tenant (cuenta madre y empleados). Credenciales locales para MVP.

| Columna | Tipo | Nulo | Default | Restricciones / Regla |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | NO | `gen_random_uuid()` | `pk_users` |
| `role_id` | `uuid` | NO | - | `fk_users_role` -> `roles(id)` ON DELETE RESTRICT |
| `email` | `varchar(150)` | NO | - | `uq_users_email` (case-insensitive por índice funcional recomendado) |
| `full_name` | `varchar(150)` | NO | - | - |
| `password_hash` | `varchar(255)` | NO | - | hash bcrypt/argon2; nunca texto plano |
| `is_active` | `boolean` | NO | `true` | - |
| `last_login_at` | `timestamptz` | SI | `NULL` | - |
| `created_at` | `timestamptz` | NO | `now()` | - |
| `updated_at` | `timestamptz` | NO | `now()` | - |
| `deleted_at` | `timestamptz` | SI | `NULL` | soft delete |

Índices: `uq_users_email_active` (`lower(email)`) WHERE `deleted_at IS NULL`.

### 5.5 `user_branches`

Asignación N:M usuario-sede (un usuario puede operar en una o varias sedes; una sede tiene varios usuarios).

| Columna | Tipo | Nulo | Default | Restricciones / Regla |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | NO | `gen_random_uuid()` | `pk_user_branches` |
| `user_id` | `uuid` | NO | - | `fk_user_branches_user` -> `users(id)` ON DELETE CASCADE |
| `branch_id` | `uuid` | NO | - | `fk_user_branches_branch` -> `branches(id)` ON DELETE RESTRICT |
| `is_default` | `boolean` | NO | `false` | sede por defecto del usuario |
| `assigned_at` | `timestamptz` | NO | `now()` | - |

Restricciones: `uq_user_branches_user_branch` (`user_id`, `branch_id`); índice parcial único recomendado para un solo default por usuario (`user_id`) WHERE `is_default = true`.

## 6. Justificación de normalización (3FN)

- **1FN:** todos los atributos son atómicos; no hay listas de permisos/branches embebidas en `users` o `roles` (se normalizan en `role_permissions` y `user_branches`).
- **2FN:** todas las tablas usan PK simple UUID; no hay dependencias parciales.
- **3FN:** no hay dependencias transitivas persistidas. Ejemplos: datos del tenant no se duplican en subscriptions (solo `tenant_id`); nombre de rol no se duplica en users (solo `role_id`); estado de vencimiento/alerta se deriva de fechas (`trial_ends_at/current_period_ends_at`) y no se almacena como bandera calculada.
- **Borrado lógico:** `deleted_at` preserva trazabilidad/referencias históricas, coherente con requisitos de auditoría.

## 7. Reglas de integridad y negocio (para `en-002`)

- `tenants.schema_name` inmutable, único y validado por formato.
- `subscriptions`: una vigente por tenant (TRIAL/PENDING_PAYMENT/ACTIVE) validada en transacción.
- Trial: `trial_ends_at = trial_starts_at + interval '3 days'`.
- Alerta vencimiento: `effective_ends_at <= now() + interval '3 days'` y `> now()`.
- `branches`: no superar `public.tenants.max_branches` (default 3).
- `users.email` único dentro del tenant (case-insensitive).
- `roles.code`/`branches.code` únicos dentro del tenant.
- Provisionamiento tenant (transacción): crear tenant + subscription(TRIAL) en `public`, crear schema, ejecutar migraciones tenant, sembrar roles base + sede principal + usuario Tenant Admin + asignación `user_branches`.

## 8. Mapeo a TypeORM (migración inicial)

Migraciones (orden):
1. `public` `1710000000000-init-public-schema.ts`: extensiones necesarias (`pgcrypto`), tablas `tenants`, `subscriptions`, índices/checks.
2. `tenant` template runner: crea `schema tenant_<id>` y ejecuta DDL tenant (`branches`, `roles`, `role_permissions`, `users`, `user_branches`) con `SET LOCAL search_path` al schema tenant.

Entidades sugeridas (backend):
- `src/database/entities/public/tenant.entity.ts`
- `src/database/entities/public/subscription.entity.ts`
- `src/database/entities/tenant/branch.entity.ts`
- `src/database/entities/tenant/role.entity.ts`
- `src/database/entities/tenant/role-permission.entity.ts`
- `src/database/entities/tenant/user.entity.ts`
- `src/database/entities/tenant/user-branch.entity.ts`

Config TypeORM:
- `synchronize: false`
- `migrationsRun: false` (ejecución controlada por CLI/job)
- migraciones separadas por contexto (`public` / `tenant`).

## 9. Supuestos abiertos (heredados de ADR-001 / a confirmar)

- **S-03:** mecanismo de resolución de tenant en login (`tenant_slug`, email lookup global, o subdominio).
- **S-04:** modelado de `platform_admins` (Super Admin SaaS) en `public`.
- **S-05:** política de pooling Supabase (session vs transaction) y compatibilidad con `SET LOCAL`.
- **A3/A6:** matriz fina de permisos (hu-018) y regla post-vencimiento (hu-003) pueden agregar columnas/catálogos en migraciones futuras, sin romper este núcleo.

## 10. Criterio de salida (task-002)

- [x] DER Mermaid incluye `public.tenants/subscriptions` y `tenant.branches/users/roles/role_permissions/user_branches`.
- [x] Modelo mínimo en 3FN, sin campos derivados persistidos.
- [x] Alineado con `ADR-001` (schema-per-tenant, search_path por transacción, sin FKs cross-schema).
- [x] Listo para implementación de migración inicial TypeORM en `en-002`.
