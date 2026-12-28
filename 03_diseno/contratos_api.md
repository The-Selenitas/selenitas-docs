# Contratos API — Swagger Code-First y DTOs (Walking Skeleton)

| Campo | Valor |
| --- | --- |
| **Estado** | Propuesto (pendiente aprobación por PR) |
| **Fecha** | 2026-12-23 |
| **Proyecto** | Arkad / Selenitas (`The-Selenitas`) |
| **Responsable** | Saeb (Backend) — apoyo: Isaac (TL) |
| **Revisión** | Isaac (TL), Emanuel (Front), Laura (PO) |
| **Trazabilidad** | `P5` · `hu-001` · `hu-002` · `hu-017` · `task-004` · `en-002` |
| **Depende de** | `ADR-001` (`03_diseno/ADR-001.md`) · `task-002` (`03_diseno/modelo_datos_3fn.md`) |
| **Implementa en** | repo `backend` (NestJS + TypeORM + PostgreSQL en AWS RDS/Aurora) |

## 1. Objetivo

Definir la convención de contratos REST y los DTOs iniciales del Walking Skeleton (`auth`, `tenants`, `branches`) para implementación Code-First en NestJS (`@nestjs/swagger` + `class-validator`), evitando un `openapi.yaml` manual paralelo (DRY, ver `01_planificacion/workflow_estandares.md`).

## 2. Convenciones

- **Base URL:** `/api/v1` (prefijo global). JSON UTF-8.
- **Naming:** endpoints en inglés, plural para recursos (`/tenants`, `/branches`). Campos JSON en `camelCase`.
- **Auth:** `Authorization: Bearer <accessToken>` (JWT). Endpoints públicos marcados con `@Public()`.
- **Multi-tenant:** `tenantId`/`tenantSchema` se resuelven desde JWT/contexto server-side (ADR-001). El cliente **no** envía `tenantId` para aislamiento.
- **IDs:** UUID v4.
- **Fechas:** ISO 8601 (`timestamptz`).
- **Validación:** DTOs con `class-validator` + `ValidationPipe({ whitelist: true, forbidNonWhitelisted: true, transform: true })`.
- **Swagger:** decoradores `@ApiTags`, `@ApiOperation`, `@ApiBearerAuth`, `@ApiOkResponse`/`@ApiCreatedResponse`/`@Api*Response` por endpoint. Exportar spec OpenAPI generado a `selenitas-docs/03_diseno/openapi.generated.json` (artefacto generado, no fuente manual).

## 3. Estructura estándar de error

```json
{
  "statusCode": 409,
  "error": "Conflict",
  "message": "Tenant slug already exists.",
  "code": "TENANT_SLUG_CONFLICT",
  "path": "/api/v1/tenants",
  "timestamp": "2026-12-23T00:00:00.000Z"
}
```

Reglas:
- `message`: legible (UI puede mostrar fallback i18n por `code`).
- `code`: estable, en `UPPER_SNAKE_CASE`, para manejo en frontend/tests.
- Errores de validación (`400`) incluyen `details` con campos.

```json
{
  "statusCode": 400,
  "error": "Bad Request",
  "message": "Validation failed.",
  "code": "VALIDATION_ERROR",
  "details": [
    { "field": "email", "constraints": ["email must be an email"] }
  ],
  "path": "/api/v1/auth/register-tenant",
  "timestamp": "2026-12-23T00:00:00.000Z"
}
```

## 4. Catálogo de errores HTTP

| HTTP | code | Cuándo |
| --- | --- | --- |
| 400 | `VALIDATION_ERROR` | DTO inválido / payload mal formado. |
| 401 | `UNAUTHORIZED` | Sin token, token inválido/expirado. |
| 401 | `INVALID_CREDENTIALS` | Login con credenciales inválidas. |
| 403 | `FORBIDDEN` | JWT válido pero sin permiso RBAC o tenant/sede no autorizada. |
| 403 | `SUBSCRIPTION_BLOCKED` | Suscripción expirada/cancelada bloquea mutación operativa (regla hu-003/A6). |
| 404 | `RESOURCE_NOT_FOUND` | Recurso no existe dentro del contexto tenant. |
| 409 | `TENANT_SLUG_CONFLICT` | Slug de tenant ya existe. |
| 409 | `TENANT_EMAIL_CONFLICT` | Email de owner/admin ya registrado (según política). |
| 409 | `BRANCH_LIMIT_REACHED` | Se excede `max_branches` del tenant. |
| 409 | `BRANCH_CODE_CONFLICT` | Código de sede duplicado en tenant. |
| 409 | `BRANCH_NAME_CONFLICT` | Nombre de sede duplicado en tenant. |
| 422 | `BUSINESS_RULE_VIOLATION` | Regla de negocio válida de dominio (no de formato). |
| 429 | `RATE_LIMITED` | Límite de intentos (login/acciones sensibles). |
| 500 | `INTERNAL_ERROR` | Error no controlado (sin filtrar detalles sensibles). |

## 5. JWT (hu-001 / hu-017)

### 5.1 Access token claims

```json
{
  "sub": "user-uuid",
  "email": "owner@empresa.com",
  "role": "TENANT_ADMIN",
  "tenantId": "tenant-uuid",
  "tenantSchema": "tenant_01f8a9b2c3d4e5f6",
  "branchId": "branch-uuid",
  "permissions": ["branches:read", "branches:create"],
  "type": "access",
  "iat": 1766534400,
  "exp": 1767139200
}
```

Notas:
- `tenantSchema` solo se usa server-side para resolver contexto (no confiar para autorización sin validar contra `public.tenants`).
- `permissions` opcional en JWT; la autorización final se valida server-side (RBAC).
- `Super Admin` (plataforma) usa claims sin `tenantId/tenantSchema` o con contexto explícito de plataforma (definición final en S-04).

### 5.2 Refresh token

- Claims mínimos: `sub`, `tenantId`, `type=refresh`, `jti`.
- Rotación/revocación: definir en implementación `en-002/hu-017` (fuera de este contrato mínimo).

## 6. Endpoints Walking Skeleton

### 6.1 Auth

| Método | Ruta | Auth | Rol | Descripción |
| --- | --- | --- | --- | --- |
| POST | `/api/v1/auth/register-tenant` | Público | - | Registra tenant + cuenta madre + suscripción trial (hu-001). |
| POST | `/api/v1/auth/login` | Público | - | Autentica usuario y retorna JWT (hu-017). |
| POST | `/api/v1/auth/refresh` | Refresh token | - | Renueva access token. |
| GET | `/api/v1/auth/me` | Bearer | autenticado | Perfil/contexto del usuario autenticado. |

### 6.2 Tenants

| Método | Ruta | Auth | Rol | Descripción |
| --- | --- | --- | --- | --- |
| GET | `/api/v1/tenants/me` | Bearer | TENANT_ADMIN/EMPLOYEE | Datos del tenant actual. |
| PATCH | `/api/v1/tenants/me` | Bearer | TENANT_ADMIN | Actualiza perfil/tema del tenant. |
| GET | `/api/v1/tenants` | Bearer | SUPER_ADMIN | Lista tenants (plataforma). |
| PATCH | `/api/v1/tenants/:id/status` | Bearer | SUPER_ADMIN | Activa/suspende tenant. |

### 6.3 Branches

| Método | Ruta | Auth | Rol | Descripción |
| --- | --- | --- | --- | --- |
| POST | `/api/v1/branches` | Bearer | TENANT_ADMIN | Crea sede (valida cupo). |
| GET | `/api/v1/branches` | Bearer | TENANT_ADMIN/EMPLOYEE | Lista sedes del tenant. |
| GET | `/api/v1/branches/:id` | Bearer | TENANT_ADMIN/EMPLOYEE | Detalle de sede. |
| PATCH | `/api/v1/branches/:id` | Bearer | TENANT_ADMIN | Actualiza sede. |
| DELETE | `/api/v1/branches/:id` | Bearer | TENANT_ADMIN | Soft delete sede (si no es principal/según regla). |

## 7. DTOs

### 7.1 Auth DTOs

#### `RegisterTenantRequestDto` (POST `/auth/register-tenant`)
```ts
{
  tenantName: string;      // required, 2..120
  slug: string;            // required, 3..64, ^[a-z0-9]+(?:-[a-z0-9]+)*$
  businessType?: 'GENERAL_STORE' | 'BAKERY' | 'CAFE' | 'LIQUOR_STORE'; // default GENERAL_STORE
  ownerName: string;       // required, 2..150
  ownerEmail: string;      // required, email
  password: string;        // required, min 8, strong policy
  nit?: string;            // optional, max 30
  phone?: string;          // optional, max 30
}
```

#### `RegisterTenantResponseDto` (201)
```ts
{
  tenant: {
    id: string;            // uuid
    name: string;
    slug: string;
    schemaName: string;    // tenant_xxx (server-generated, immutable)
    businessType: string;
    status: 'PENDING' | 'ACTIVE' | 'SUSPENDED' | 'CANCELLED';
    maxBranches: number;   // default 3
  };
  subscription: {
    id: string;
    planCode: 'SINGLE_PLAN';
    status: 'TRIAL' | 'PENDING_PAYMENT' | 'ACTIVE' | 'EXPIRED' | 'CANCELLED';
    trialStartsAt: string; // ISO date-time
    trialEndsAt: string;   // ISO date-time (+3 days)
  };
  adminUser: {
    id: string;
    email: string;
    fullName: string;
    role: 'TENANT_ADMIN';
  };
  accessToken: string;
  refreshToken: string;
}
```

#### `LoginRequestDto` (POST `/auth/login`)
```ts
{
  email: string;           // required, email
  password: string;        // required
  tenantSlug?: string;     // optional; required if email resolves to multiple tenants (S-03)
}
```

#### `LoginResponseDto` (200)
```ts
{
  accessToken: string;
  refreshToken: string;
  user: {
    id: string;
    email: string;
    fullName: string;
    role: 'SUPER_ADMIN' | 'TENANT_ADMIN' | 'EMPLOYEE';
    tenantId: string | null;
    branchId: string | null;
    permissions: string[];
  };
}
```

#### `RefreshTokenRequestDto`
```ts
{ refreshToken: string; }
```

#### `AuthMeResponseDto` (GET `/auth/me`)
```ts
{
  id: string;
  email: string;
  fullName: string;
  role: string;
  tenantId: string | null;
  tenant: { id: string; name: string; slug: string; status: string } | null;
  branchId: string | null;
  permissions: string[];
}
```

### 7.2 Tenant DTOs

#### `TenantResponseDto`
```ts
{
  id: string;
  name: string;
  slug: string;
  businessType: 'GENERAL_STORE' | 'BAKERY' | 'CAFE' | 'LIQUOR_STORE';
  status: 'PENDING' | 'ACTIVE' | 'SUSPENDED' | 'CANCELLED';
  maxBranches: number;
  ownerName: string;
  ownerEmail: string;
  nit?: string | null;
  phone?: string | null;
  theme?: string;
  createdAt: string;
  updatedAt: string;
}
```

#### `UpdateTenantDto` (PATCH `/tenants/me`)
```ts
{
  name?: string;           // 2..120
  businessType?: 'GENERAL_STORE' | 'BAKERY' | 'CAFE' | 'LIQUOR_STORE';
  nit?: string;
  phone?: string;
  theme?: string;
}
```

#### `UpdateTenantStatusDto` (PATCH `/tenants/:id/status`, SUPER_ADMIN)
```ts
{
  status: 'PENDING' | 'ACTIVE' | 'SUSPENDED' | 'CANCELLED';
  reason?: string;
}
```

### 7.3 Branch DTOs

#### `CreateBranchDto` (POST `/branches`)
```ts
{
  code: string;            // required, 2..32, ^[A-Z0-9_-]+$
  name: string;            // required, 2..120
  address?: string;        // max 255
  phone?: string;          // max 30
  isMain?: boolean;        // default false
}
```

#### `UpdateBranchDto` (PATCH `/branches/:id`)
```ts
{
  name?: string;
  address?: string | null;
  phone?: string | null;
  isActive?: boolean;
  isMain?: boolean;
}
```

#### `BranchResponseDto`
```ts
{
  id: string;
  code: string;
  name: string;
  address?: string | null;
  phone?: string | null;
  isMain: boolean;
  isActive: boolean;
  createdAt: string;
  updatedAt: string;
}
```

#### `BranchListResponseDto`
```ts
{
  items: BranchResponseDto[];
  meta: { total: number; maxBranches: number; used: number; remaining: number; };
}
```

## 8. Reglas de negocio reflejadas en contrato

- `POST /auth/register-tenant`: crea tenant en `public.tenants`, subscription `TRIAL` (+3 días), schema tenant, sede principal y usuario `TENANT_ADMIN` (transacción/provisionamiento). Conflictos `409`.
- `POST /branches`: rechaza con `409 BRANCH_LIMIT_REACHED` cuando `used >= tenant.maxBranches`.
- `maxBranches` default `3` (ADR-001 / SRS / task-002).
- Aislamiento: toda operación de `branches` se ejecuta en schema del tenant resuelto por JWT; no se acepta `tenantId` del cliente.
- Borrado de sede: soft delete (`deleted_at`/`is_active`), no físico.

## 9. Mapeo DTO -> modelo (task-002 / ADR-001)

| DTO/endpoint | Tabla(s) |
| --- | --- |
| `RegisterTenantRequestDto` | `public.tenants`, `public.subscriptions`, tenant schema `users`, `roles`, `branches`, `user_branches` |
| `LoginRequestDto/ResponseDto` | tenant schema `users`, `roles`, `role_permissions`, `user_branches` (+ `public.tenants` para resolución S-03) |
| `TenantResponseDto` | `public.tenants` |
| `CreateBranchDto/BranchResponseDto` | tenant schema `branches` (+ `public.tenants.max_branches`) |

## 10. Criterios de aceptación (task-004)

- [x] Convención REST en inglés `/api/v1/...` y catálogo de errores HTTP (`400/401/403/404/409/422/429/500`).
- [x] Estructura JWT documentada (tenant, sede, permisos, rol).
- [x] Regla de exportación OpenAPI Code-First desde backend (`@nestjs/swagger`) a `selenitas-docs/03_diseno/openapi.generated.json`.
- [x] DTOs iniciales para `auth`, `tenants`, `branches`.
- [x] Alineado con ADR-001 (schema-per-tenant, aislamiento server-side) y task-002 (3FN).

## 11. Pendientes para implementación (en-002 / P5)

- Confirmar S-03 (login por `tenantSlug`/subdominio/email lookup global).
- Confirmar S-04 (modelo `platform_admins` / Super Admin).
- Definir política refresh-token (rotación/revocación/blacklist).
- Generar `openapi.generated.json` desde backend cuando exista `SwaggerModule`.
- Agregar pruebas de contrato (Supertest + validación de schema).
