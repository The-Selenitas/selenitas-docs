# Configuración del Backend (`selenitas-back`) — Cambios, Decisiones y Variables de Entorno

- **Trazabilidad:** Enabler `en-002` (`EP-01` / `PB-01`) — configuración base y endurecimiento (*hardening*) del backend.
- **Repositorio de código:** [`The-Selenitas/Selenitas`](https://github.com/The-Selenitas/Selenitas) (monorepo; el backend vive en `selenitas-back/`). Base GitFlow objetivo: `develop`.
- **Repositorio de documentación:** [`The-Selenitas/selenitas-docs`](https://github.com/The-Selenitas/selenitas-docs) (GitHub Flow sobre `main`).
- **Documentos relacionados:** `01_planificacion/workflow_estandares.md`, `03_diseno/ADR-001.md` *(PR #3 abierto)*, `03_diseno/contratos_api.md` *(PR #5 abierto)*.
- **Alcance de este documento:** explicar **qué** se cambió en la configuración del backend, **por qué** se hizo, cuáles son las **variables de entorno necesarias** para que la aplicación funcione y **cómo integrarlo** sin pisar otros PRs. No redefine reglas de negocio ni el modelo de dominio.

---

## 1. Estado de la pila de PRs y orden obligatorio de merge

`develop` está protegido y aún no ha recibido los merges de `EP-01`. Para evitar que los PRs se pisen entre sí o dupliquen commits al integrarse, cada rama nueva nació de la punta de la anterior (*stacked PRs*) y su PR apunta como `base` a la rama previa. Al aceptar en orden con **Merge Commit** (sin squash ni rebase), GitHub retargetea automáticamente el siguiente PR a `develop`.

| Orden | PR | Rama (`head`) | Base actual | Contenido principal |
| --- | --- | --- | --- | --- |
| 1 | [#2](https://github.com/The-Selenitas/Selenitas/pull/2) | `chore/ep-01-repos-ci-backend-fix-develop` | `develop` | CI (`ci.yml`), `.nvmrc` Node 24 y correcciones iniciales de build de `EP-01` en backend y frontend. |
| 2 | [#3](https://github.com/The-Selenitas/Selenitas/pull/3) | `feature/hu-017-jwt-rbac-tenant` | `develop` | `hu-017`: JWT access/refresh, `JwtAuthGuard`, `JwtStrategy`, `RolesGuard` (RBAC), `TenantInterceptor`, filtro global de errores y endpoints `/auth/*`. *(Ya incorpora los commits de #2; si #3 entra primero, #2 queda redundante).* |
| 3 | [#5](https://github.com/The-Selenitas/Selenitas/pull/5) | `feature/hu-002-branches-quota` | `feature/hu-017-jwt-rbac-tenant` | `hu-002`: `BranchEntity`, CRUD de sedes, cupo default 3, sede principal única, soft delete y errores de cupo/conflicto. |
| 4 | [#6](https://github.com/The-Selenitas/Selenitas/pull/6) | `feature/hu-004-business-type-theme` | `feature/hu-002-branches-quota` | `hu-004`: `businessType`, temas visuales por tipo de negocio y derivación de `visualTheme`. |
| 5 | [#7](https://github.com/The-Selenitas/Selenitas/pull/7) | `feature/hu-001-tenant-registration` | `feature/hu-004-business-type-theme` | `hu-001`: `POST /api/v1/auth/register-tenant` atómico (Tenant + `TENANT_ADMIN`), `slug` único, trial 3 días y JWT con `tenantSchema`. |
| 6 | [#8](https://github.com/The-Selenitas/Selenitas/pull/8) | `feature/en-002-backend-base` | `feature/hu-001-tenant-registration` | `en-002` (base): migración inicial versionada `tenants/users/branches`, `data-source.ts` y scripts `migration:run/revert/show`, `TenantSchemaContext` (`SET LOCAL search_path`), `GET /api/v1/health` y `docker-compose.yml` (PostgreSQL 16). |
| **7** | **[#9](https://github.com/The-Selenitas/Selenitas/pull/9)** | **`feature/en-002-backend-config-hardening`** | **`feature/en-002-backend-base`** | **`en-002` (configuración):** validación fail-fast de entorno, CORS/puerto desde `ConfigService`, TypeORM unificado, metadata de entidades corregida, Swagger/OpenAPI exportable, e2e sin BD en CI, fix de build incremental, README/.env.example alineados a AWS (Amplify + App Runner + RDS). |

### Documentación en `selenitas-docs` (independiente de la pila de código)

- PR [#3](https://github.com/The-Selenitas/selenitas-docs/pull/3): `ADR-001` (multi-tenancy `schema-per-tenant` y capas; alineado a PostgreSQL en AWS RDS/Aurora).
- PR [#5](https://github.com/The-Selenitas/selenitas-docs/pull/5): `task-004` `contratos_api.md` (contratos API Swagger Code-First).
- PR [#6](https://github.com/The-Selenitas/selenitas-docs/pull/6): este documento (`03_diseno/configuracion_backend.md`, rama `docs/en-002-backend-config` → `main`).
- PR [#7](https://github.com/The-Selenitas/selenitas-docs/pull/7): migración de infraestructura documental de `EC2 + Supabase` a **AWS Amplify Hosting + AWS App Runner + Amazon RDS/Aurora PostgreSQL** (rama `docs/infra-aws-amplify-rds` → `main`), sobre `workflow_estandares.md`, `descripcion_proyecto.md`, `Product_backlog.md`, `SRS.md` y `requisitos_no_funcionales.md`.

Los PRs #3, #5, #6 y #7 tocan **conjuntos de archivos totalmente disjuntos**, por lo que pueden mergearse a `main` en **cualquier orden** sin pisarse (GitHub Flow de `selenitas-docs`: solo Merge Commit, 1 aprobación distinta del autor).
- PR #4 de `selenitas-docs` y PR #4 / #1 antiguos cerrados sin merge: **no aceptar**.

### Reglas de integración para quien revise (Sebastián / SM)

1. **Nunca aceptar fuera de orden** (`#2 → #3 → #5 → #6 → #7 → #8 → #9`). Aceptar `#9` antes que `#8` mezclaría en `develop` commits de tareas aún no revisadas.
2. **Solo Merge Commit.** Deshabilitar squash/rebase para conservar la autoría de los commits individuales (`workflow_estandares.md` §2).
3. **CI en PRs apilados:** `ci.yml` originalmente tenía `pull_request.branches: [main, develop]`, lo que impedía que GitHub Actions corriera en PRs cuya base es otra rama `feature/*`. El PR #9 amplía ese filtro a `[main, develop, 'feature/**', 'chore/**', 'fix/**']`, de modo que el propio #9 y las futuras ramas apiladas ya ejecutan los **4 checks**:
   - `build-and-test` (backend: `lint` → `build` → `test` → **`test:e2e`**);
   - `lint-and-typecheck` (frontend);
   - `Gitleaks`;
   - `npm audit`.
4. **Protección de rama:** `develop` exige 1 aprobación de alguien distinto del autor. Dejar los PRs **abiertos** hasta contar con revisión.

---

## 2. Cambios realizados en la configuración del backend y por qué se hicieron

Todos los cambios de código de este apartado están en el **PR #9** (`feature/en-002-backend-config-hardening`).

### 2.1 Validación de variables de entorno al arrancar (*fail-fast*)
- **Archivos:** `src/config/env.validation.ts` (nuevo), `src/config/config.module.ts`, `src/config/configuration.ts`, `src/config/env.validation.spec.ts` (nuevo).
- **Problema:** `ConfigModule.forRoot` no tenía `validate`. Una variable mal escrita (`PORT=abc`, `BCRYPT_SALT_ROUNDS=99`, duración JWT inválida) o ausente en producción solo fallaba tarde, de forma silenciosa o dejando secretos débiles activos. Además, `TYPEORM_SYNCHRONIZE=true` permitía que TypeORM alterara el esquema fuera de las migraciones.
- **Solución:**
  - Esquema declarativo `EnvironmentVariables` con `class-validator` y `class-transformer` conectado a `validate: validateEnv` de `ConfigModule` (sin añadir dependencia `joi`, reutilizando librerías ya instaladas). `cache: true` en `ConfigModule` para no releer/parsear `process.env` en cada `get`.
  - Los booleanos se normalizan a `'true'`/`'false'` y los enteros se validan como números, devolviendo al contenedor un `Record` de strings coherente con `process.env` y preservando variables extra del entorno.
  - En producción (`ignoreEnvFile: true`, para no depender de un `.env` accidentalmente subido) `JWT_SECRET`, `JWT_REFRESH_SECRET`, `DATABASE_PASSWORD` (o `DATABASE_URL`) y `CORS_ORIGIN` se exigen con reglas estrictas.
- **Por qué importa:** cualquier despliegue mal configurado aborta en el segundo 0 con un mensaje claro de qué variable corregir, en lugar de fallar en la primera petición de un cliente.

### 2.2 `synchronize: false` blindado (cero cambios de esquema fuera de migraciones)
- **Archivos:** `env.validation.ts`, `configuration.ts`, `typeorm.config.ts`, `data-source.ts`.
- **Problema:** antes `synchronize` dependía de la variable `TYPEORM_SYNCHRONIZE` (bastaba un `true` en un `.env` para que TypeORM intentara sincronizar tablas en caliente) y las opciones de `DatabaseModule` y `data-source.ts` estaban duplicadas con valores distintos de `migrationsRun`.
- **Solución:** `validateEnv` **rechaza** `TYPEORM_SYNCHRONIZE=true` en todos los entornos (`@Equals(false)`), y tanto `configuration()` como `buildTypeOrmOptions()` fijan `synchronize: false` en código. La CLI (`createAppDataSourceOptions()`) fuerza además `migrationsRun: false` para que las migraciones solo corran de forma explícita (`npm run migration:run`).
- **Por qué importa:** cumple ADR-001 §3 y evita corrupción de esquemas en producción (`public` o esquemas `tenant_<hex>`).

### 2.3 Secretos JWT sin valores de respaldo inseguros
- **Archivos:** `src/common/guards/jwt.strategy.ts`, `src/common/guards/rbac.spec.ts`, `env.validation.ts`.
- **Problema:** `JwtStrategy` tenía el fallback `'default-secret-change-in-production'`. Si `ConfigService` devolvía `undefined`, cualquiera podía firmar un token válido con ese texto público.
- **Solución:**
  - `JwtStrategy` exige `configService.get<string>('jwt.secret')` de al menos 32 caracteres o lanza error en el arranque.
  - En `development`/`test` existen defaults locales explícitos (`DEV_JWT_SECRET` / `DEV_JWT_REFRESH_SECRET`, exportados desde `env.validation.ts`) solo para no frenar al desarrollador local.
  - En `production` esos defaults y los placeholders de `.env.example` están en una lista negra (`INSECURE_JWT_SECRETS`): `JWT_SECRET` y `JWT_REFRESH_SECRET` son obligatorios, miden ≥32 caracteres y deben ser **distintos entre sí**.
- **Por qué importa:** elimina la posibilidad de falsificación de tokens por secreto conocido y hace que un despliegue olvidado en producción sea imposible de arrancar.

### 2.4 Puerto, CORS, host y ciclo de vida HTTP desde `ConfigService`
- **Archivos:** `src/main.ts`, `src/config/app-setup.ts` (nuevo), `configuration.ts`.
- **Problema:** `main.ts` leía `process.env.PORT ?? 3000` directamente (colisiona con Next.js en `:3000` en desarrollo local), llamaba `app.enableCors()` sin origen restringido (`*`), no registraba `enableShutdownHooks` y no capturaba errores del `bootstrap` (un fallo dejaba promesas rechazadas sin log limpio).
- **Solución:**
  - Puerto por defecto **`3001`** (`configService.get<number>('port')`, que lee `process.env.PORT` con prioridad), escuchando en **`0.0.0.0`** (imprescindible para contenedores Docker y para **AWS App Runner**, que recibe el tráfico HTTPS público y lo reenvía al puerto del contenedor).
  - `CORS_ORIGIN` admite uno o varios orígenes separados por coma (`http://localhost:3000,https://app.dominio.com`). Si es `*`, se envía `origin: '*'` con `credentials: false` (requisito del estándar CORS para credenciales); en producción `*` está prohibido por validación.
  - `app.enableShutdownHooks()` solo en `main.ts` (cierre ordenado de conexiones TypeORM/Observe ante `SIGTERM`/`SIGINT` en despliegues; no se activa en tests para no cerrar procesos de Vitest).
  - `bootstrap()` envuelto en `try/catch` con `Logger` y `process.exit(1)`.
- **Por qué importa:** el mismo código sirve para local (`:3001` sin chocar con Next.js `:3000`), Docker y **AWS App Runner** (donde la plataforma inyecta `PORT` —por defecto `8080`— y espera al contenedor escuchando en `0.0.0.0`) solo cambiando variables de entorno, sin Nginx ni EC2 que administrar.

### 2.5 Configuración HTTP y Swagger compartida entre runtime, tests y exportador
- **Archivo:** `src/config/app-setup.ts` (`configureHttpApp`, `buildSwaggerConfig`, constantes `API_GLOBAL_PREFIX`, `SWAGGER_UI_PATH`, `SWAGGER_JSON_PATH`, `SWAGGER_YAML_PATH`, `SWAGGER_BEARER_SCHEME`).
- **Problema:** el setup de Express vivía solo dentro de `main.ts`. Los tests e2e tenían que duplicarlo (y estaban desactualizados), y `main.ts` no registraba el prefijo global ni `ValidationPipe` (aunque `AppModule` y `contratos_api.md` asumen `/api/v1` y DTOs validados). Además, los controladores usan `@ApiBearerAuth()` (que por defecto busca el esquema llamado `bearer`).
- **Solución:** una sola función `configureHttpApp(app)` aplica:
  - `app.setGlobalPrefix('api/v1')` (las rutas reales quedan `/api/v1/health`, `/api/v1/auth/login`, etc.);
  - `ValidationPipe` global con `whitelist: true`, `forbidNonWhitelisted: true` y `transform: true`;
  - CORS desde `ConfigService`;
  - Swagger UI en **`/api/docs`**, JSON en **`/api/docs-json`** y YAML en **`/api/docs-yaml`** (rutas fuera del prefijo global para que las URLs de documentación sean fijas), esquema `bearer` HTTP JWT que coincide exactamente con `@ApiBearerAuth()`, `persistAuthorization: true` y bandera `SWAGGER_ENABLED` (permite ocultar docs en producción si se decide).
  - El filtro de errores **no** se duplica en `app-setup.ts` porque `HttpExceptionFilter` ya está registrado globalmente vía `APP_FILTER` en `AppModule` (registrarlo dos veces duplicaría transformaciones).
- **Por qué importa:** los tests e2e prueban exactamente la misma app que arranca en producción (contrato DRY) y el esquema OpenAPI incluye autenticación Bearer funcional en Swagger UI.

### 2.6 TypeORM unificado entre NestJS y CLI, y listas explícitas de entidades/migraciones
- **Archivos:** `src/database/typeorm.config.ts`, `src/database/data-source.ts`, `src/database/database.module.ts`.
- **Problema:**
  - Las opciones estaban duplicadas entre `typeorm.config.ts` y `data-source.ts` (una leía `typeorm.migrationsRun` y la otra no, lo que podía hacer que el runtime intentara correr migraciones al arrancar mientras la CLI no, o viceversa).
  - Se usaban globs (`dist/**/*.entity.js` o similar) que fallan en Windows (separadores `\`), en Node ESM o al correr Vitest sobre `src/*.ts` sin compilar `dist`.
  - No se soportaba `DATABASE_URL` ni SSL para conexiones a PostgreSQL gestionado en la nube (Amazon RDS / Aurora PostgreSQL).
- **Solución:**
  - Función pura `buildTypeOrmOptions(config)` reutilizada por `typeormConfig(configService)` (runtime NestJS) y `createAppDataSourceOptions()` (CLI TypeORM).
  - Arrays exportados **`APP_ENTITIES`** (`TenantEntity`, `UserEntity`, `BranchEntity`) y **`APP_MIGRATIONS`** (`InitialArkadSchema1766700000000`) por referencia de clase. **Regla para el equipo:** al crear una entidad o migración nueva hay que añadirla a estos arrays.
  - Soporte opcional de `DATABASE_URL` (cadena `postgresql://...` que tiene prioridad sobre `host/port/username/password/database`) y `DATABASE_SSL` (`true` activa SSL/TLS para Amazon RDS/Aurora PostgreSQL).
- **Por qué importa:** `AppDataSource` (migraciones) y la app Nest siempre ven las mismas entidades, migraciones y conexión; funciona igual en Windows, Linux y CI.

### 2.7 Corrección de metadata TypeORM de las entidades existentes
- **Archivos:** `src/database/base.entity.ts`, `src/modules/tenants/entities/tenant.entity.ts`, `src/modules/branches/entities/branch.entity.ts`, `src/modules/auth/entities/user.entity.ts`, `src/database/typeorm.config.spec.ts`.
- **Problemas detectados al inspeccionar `DataSource.buildMetadatas()` real:**
  1. **`BaseEntity` abstracta tenía decorador `@Entity()`:** TypeORM la registraba como una tabla física llamada `base_entity` (¡inexistente en la migración inicial!) y copiaba una columna `tenant_id` heredada en entidades. Además sus columnas `created_at`/`updated_at` usaban `timestamp` sin zona horaria, mientras la migración `1766700000000-InitialArkadSchema.ts` creó `timestamptz` (`timestamp with time zone`).
  2. **`TenantEntity.locations` estaba roto:** estaba declarado como `@OneToMany(() => TenantEntity, (tenant) => tenant.id)` (relación inversa apuntando a `id` en lugar de a una propiedad de relación; inversa `undefined` en metadata, error de TypeORM en consultas). Ningún servicio usaba `locations`.
  3. **`UserEntity` y `BranchEntity`:** la columna FK `tenant_id` existía en la migración con constraints con nombre (`FK_users_tenant` y `FK_branches_tenant`). TypeORM necesita mapear la relación a esa misma columna sin duplicarla y con el mismo nombre de constraint para no generar diferencias espurias ni errores de DDL.
- **Solución:**
  - `BaseEntity` queda como clase abstracta **sin** `@Entity()`, con `tenantId` (`tenant_id`, `uuid`, nullable), `createdAt`/`updatedAt`/`deletedAt` como `timestamp with time zone`. Ahora `buildMetadatas()` produce exactamente las tablas `['branches', 'tenants', 'users']`.
  - Eliminada la propiedad rota `locations` de `TenantEntity`. Si más adelante se necesita una relación real, se declarará como `@OneToMany(() => BranchEntity, (b) => b.tenant)`.
  - `UserEntity.tenant` y `BranchEntity.tenant` usan `@ManyToOne(() => TenantEntity)` + `@JoinColumn({ name: 'tenant_id', foreignKeyConstraintName: 'FK_users_tenant' | 'FK_branches_tenant' })` sin redeclarar una segunda columna `tenant_id` en `BranchEntity` (TypeORM reutiliza la columna heredada de `BaseEntity`).
- **Por qué importa:** el esquema generado por migraciones y el modelo en memoria de TypeORM coinciden; `schema:log`/`migration:generate` no intentará crear una tabla fantasma `base_entity` ni constraints duplicadas.

### 2.8 `TenantSchemaContext` disponible por inyección de dependencias
- **Archivo:** `src/database/database.module.ts`.
- **Problema:** `TenantSchemaContext` (creado en `en-002` base para ejecutar `SET LOCAL search_path` validando el esquema `tenant_<16 hex>` de forma fail-closed) era `@Injectable()` pero **no estaba registrado en `providers` de ningún módulo**. Cualquier compañero que intentara inyectarlo en un servicio recibiría un error de resolución de dependencias de Nest (`UnknownDependenciesException`).
- **Solución:** añadido a `providers` y `exports` de `DatabaseModule` (que es `@Global()`), junto a la exportación de `TypeOrmModule`.
- **Por qué importa:** habilita que las tareas de dominio de los compañeros usen aislamiento por esquema según ADR-001 sin tener que modificar `DatabaseModule` ni pelearse con merge conflicts.

### 2.9 Pruebas e2e reales sin PostgreSQL y su inclusión en CI
- **Archivos:** `test/utils/test-app.ts` (nuevo), `test/app.e2e-spec.ts` (reescrito), `.github/workflows/ci.yml`.
- **Problema:** `npm run test:e2e` era la plantilla por defecto de Nest (`GET /` esperando `'Hello World!'`), intentaba abrir conexión TCP real a PostgreSQL (timeout de 10 s) y fallaba en `afterEach` con `app` `undefined`. Además, el job `backend` de CI **no ejecutaba `test:e2e`**, por lo que nadie detectaba la rotura.
- **Solución:**
  - `createTestApp()` en `test/utils/test-app.ts` levanta `AppModule` completo con `Test.createTestingModule({ imports: [AppModule] }).overrideProvider(DataSource).useValue(stub)`. El stub implementa `isInitialized: false` (para que `TypeOrmCoreModule` no llame a `destroy()` sobre una conexión inexistente), `entityMetadatas: []`, `getRepository()` (devuelve repositorios mock con `vi.fn()` cacheados por entidad) y `query` (`vi.fn()` que responde `[{ '?column?': 1 }]` para `SELECT 1` de `/health`). También guarda y restaura `process.env` al cerrar cada contexto.
  - `test/app.e2e-spec.ts` verifica **10 contratos HTTP reales** con Supertest:
    1. `GET /api/v1/health` → 200 `{ status: 'ok', database: 'up' }` cuando la BD responde.
    2. `GET /api/v1/health` → 503 con `HttpExceptionFilter` cuando `query` rechaza (`ECONNREFUSED`).
    3. `GET /health` (sin prefijo) → 404 `RESOURCE_NOT_FOUND` (confirma `/api/v1`).
    4. `GET /api/v1/auth/me` sin token → 401 `UNAUTHORIZED` con formato `{ statusCode, error, message, code, path, timestamp }`.
    5. `POST /api/v1/auth/login` con DTO inválido → 400 `VALIDATION_ERROR` con `details`.
    6. `POST /api/v1/auth/login` con campos extra (`isSuperAdmin`) → 400 por `forbidNonWhitelisted`.
    7. `POST /api/v1/auth/login` con credenciales que no existen en el mock → 401 `INVALID_CREDENTIALS` (prueba propagación de códigos del dominio).
    8. Cabecera CORS `Access-Control-Allow-Origin: http://localhost:3000` para el origen configurado.
    9. `GET /api/docs-json` expone OpenAPI con paths `/api/v1/...` y `components.securitySchemes.bearer`.
    10. `SWAGGER_ENABLED=false` desactiva `/api/docs-json` (404).
  - Añadido el paso `E2E tests` (`npm run test:e2e`) al job `backend` de `.github/workflows/ci.yml`. No se necesita servicio PostgreSQL en GitHub Actions.
- **Por qué importa:** cualquier compañero puede correr toda la suite en su portátil o en CI sin Docker ni una base de datos remota (RDS), y los errores de contrato HTTP/validación/RBAC quedan bloqueados automáticamente en cada PR.

### 2.10 Build incremental confiable y `start:prod` compatible con ESM
- **Archivos:** `tsconfig.build.json`, `package.json`.
- **Problemas:**
  - `tsconfig.json` activa `incremental: true`. `nest build` borra la carpeta `dist/` antes de compilar, pero el archivo de caché `tsconfig.build.tsbuildinfo` quedaba en la raíz de `selenitas-back` (fuera de `dist`). En la segunda compilación consecutiva, TypeScript veía el `tsbuildinfo` intacto, creía que los `.js` seguían en `dist/` y **no emitía ningún archivo**, dejando `dist/` vacío o incompleto (rompiendo `start:prod`, las migraciones sobre `dist` y el exportador OpenAPI).
  - `start:prod` ejecutaba `node dist/main` sin extensión; en un proyecto ESM (`"type": "module"`), Node **no** resuelve extensiones omitidas (`ERR_MODULE_NOT_FOUND`).
- **Solución:**
  - `tsconfig.build.json` define `"tsBuildInfoFile": "./dist/tsconfig.tsbuildinfo"`. Al limpiarse `dist/`, también se limpia el `tsbuildinfo` y la compilación siempre emite todos los archivos. (Se verificó corriendo `npm run build` dos veces seguidas y comprobando `dist/main.js` y `dist/database/data-source.js`.)
  - `start:prod` corregido a `"node dist/main.js"`.
  - Añadido script `migration:generate` (`npm run build && npm run typeorm -- migration:generate -d dist/database/data-source.js`).
- **Por qué importa:** elimina fallos "fantasmas" de compilación incremental que hacen perder horas al equipo y hace que `npm run start:prod` funcione tras `npm run build`.

### 2.11 Exportación OpenAPI Code-First hacia `selenitas-docs`
- **Archivos:** `scripts/export-openapi.mjs` (nuevo), `package.json` (`openapi:export`), `.gitignore` (`openapi.generated.json`).
- **Problema:** `contratos_api.md` y `workflow_estandares.md` §3 exigen generar el contrato OpenAPI **Code-First** desde los decoradores y exportarlo a `selenitas-docs` para consumo del frontend, sin mantener un YAML/JSON escrito a mano. Para generarlo no debería hacer falta tener una base de datos encendida.
- **Solución:** `npm run openapi:export [-- <ruta-destino>]` ejecuta `npm run build` y luego `node scripts/export-openapi.mjs`. El script levanta `AppModule` desde `dist` con un `DataSource` simulado (igual que los tests e2e, sin abrir servidor TCP ni conectar a PostgreSQL), construye el documento con `SwaggerModule.createDocument(app, buildSwaggerConfig())` y lo escribe formateado en la ruta indicada.
  - Ruta por defecto si no se pasa argumento: `../../../selenitas-docs/03_diseno/openapi.generated.json` relativo a `selenitas-back/scripts` (es decir, `selenitas-docs` clonado junto a la carpeta raíz del monorepo).
  - En `selenitas-back`, `openapi.generated.json` está en `.gitignore` porque el artefacto versionado vive en `selenitas-docs` (DRY).

### 2.12 Variables de entorno de ejemplo y documentación de arranque alineadas a AWS
- **Archivos:** `.env.example`, `README.md` de `selenitas-back` (y comentarios en `main.ts` y `configuration.ts`, literales de ejemplo en specs de configuración).
- **Problema:** `.env.example` usaba `PORT=3000`, no incluía las nuevas variables (`DATABASE_URL`, `DATABASE_SSL`, `SWAGGER_ENABLED`) y `README.md` era el texto boilerplate de NestJS. Además, la documentación y comentarios mencionaban una topología antigua (`EC2 + Nginx + Supabase`) que ya no es la plataforma de despliegue.
- **Solución:** `.env.example` documenta cada grupo con valores seguros para desarrollo local (los placeholders de JWT se rechazan automáticamente si alguien intenta desplegarlos con `NODE_ENV=production`) y el `README.md` explica arranque, migraciones, tests sin BD, estructura de capas, reglas de seguridad/tenant, convenciones Git, exportación OpenAPI y la **topología AWS objetivo (Amplify + App Runner + RDS/Aurora)**.

### 2.13 Despliegue en AWS Amplify + AWS App Runner + Amazon RDS/Aurora (reemplaza EC2 + Supabase)
- **Decisión de arquitectura de despliegue:**
  - **Frontend Next.js (`selenitas-front`):** **AWS Amplify Hosting** conectado al monorepo (directorio raíz de app `selenitas-front`), con HTTPS y dominio gestionados (`*.amplifyapp.com` o dominio propio).
  - **Backend NestJS (`selenitas-back`):** **AWS App Runner** ejecutando un contenedor Docker (publicado en Amazon ECR o construido desde fuente), escuchando en `0.0.0.0` sobre el `PORT` que inyecta App Runner y con health check HTTP en `GET /api/v1/health`.
  - **Base de datos:** **Amazon RDS / Aurora PostgreSQL** (reemplaza Supabase) en subredes privadas, con `synchronize: false`, migraciones explícitas y backups/snapshots automáticos de AWS.
- **Por qué App Runner para NestJS y no todo dentro de Amplify:** AWS Amplify Hosting está diseñado para aplicaciones web (Next.js SSR/estático) y **no ejecuta un servidor HTTP de Node de larga duración** como `app.listen` de NestJS. App Runner sí ejecuta contenedores HTTP persistentes con TLS público gestionado, escalado y rollback de revisión sin gestionar instancias EC2 ni Nginx. Además, el Enunciado (pág. 15) exige despliegue en **plataforma Cloud pública (como AWS, Azure o Vercel) con URL pública**, no específicamente EC2 ni Supabase: esta combinación cumple el requisito estando 100 % en AWS.
- **Por qué PostgreSQL en RDS/Aurora:** se sale de Supabase como proveedor de BD (y de Supabase Realtime). RDS/Aurora mantiene PostgreSQL estándar compatible con TypeORM (`pg`), sin cambios de driver ni de queries, con backups gestionados.
- **Puntos críticos a configurar en AWS (detalle de ejecución para `task-011` / `en-005`):**
  1. **VPC Connector en App Runner:** para que el servicio llegue a RDS en red privada, adjuntar un *VPC Connector* de App Runner a las subredes/VPC de RDS. En el Security Group de RDS abrir `5432` únicamente desde el Security Group del VPC Connector (nunca `0.0.0.0/0`).
  2. **Empaquetado Docker:** definir `Dockerfile` multi-stage de producción para `selenitas-back` (`npm ci --legacy-peer-deps` → `npm run build` → `npm run start:prod`, que corre `node dist/main.js`) y subir la imagen a Amazon ECR (hoy el repo no tiene `Dockerfile`; se documenta aquí para que no se asuma que existe).
  3. **Puerto:** App Runner inyecta `PORT` (por defecto `8080`) en el entorno del contenedor; `configuration.ts` ya prioriza `process.env.PORT` sobre `3001`, así que basta con que el puerto configurado en el servicio App Runner coincida con ese `PORT` (no fijar `PORT=3001` en App Runner salvo que también se cambie el puerto del servicio).
  4. **Variables y secretos en App Runner:** definir `NODE_ENV=production`, `DATABASE_URL`, `DATABASE_SSL=true`, `CORS_ORIGIN` (dominio exacto HTTPS de Amplify), `JWT_SECRET` y `JWT_REFRESH_SECRET` (recomendado referenciarlos desde **AWS Secrets Manager** en la configuración del servicio) y mantener `TYPEORM_SYNCHRONIZE=false` y `TYPEORM_MIGRATIONS_RUN=false`. En producción `ignoreEnvFile=true` ignora `.env`: todo entra por el entorno del servicio.
  5. **Migraciones controladas:** ejecutar `npm run migration:run` desde un paso de pipeline o entorno con acceso de red a RDS (permitido en Security Group) **antes** de dirigir tráfico a la nueva versión; no activar migraciones automáticas al arranque de múltiples instancias.
  6. **Frontend → Backend (Amplify → App Runner):** configurar en Amplify la variable pública de URL de la API del frontend (convención propuesta `NEXT_PUBLIC_API_URL=https://<subdominio>.<region>.awsapprunner.com/api/v1`, a consumir por `selenitas-front` en `task-007`/`P6`; hoy el frontend está en scaffold inicial y aún no la lee). El backend no se sirve bajo `/api` del mismo dominio de Amplify (eso era Nginx en EC2); ahora son **dos dominios HTTPS distintos** comunicados por CORS (`CORS_ORIGIN` en backend con el dominio exacto de Amplify).
  7. **Actualización en UI:** al retirar Supabase ya no existe Supabase Realtime; la estrategia documentada es **actualización reactiva tras transacción HTTP (Flujo A)** en cliente (`requisitos_no_funcionales.md`, PR docs #7).
  8. **Rollback:** en App Runner, redesplegar la revisión/imagen anterior; en Amplify, *Redeploy* del build anterior; en BD, migraciones `down` solo si son seguras tras snapshot previo.

### 2.14 Qué NO se tocó a propósito (para no mezclar alcances)
- **Modelo multi-tenant transitorio:** las entidades y la migración `1766700000000` siguen trabajando con `tenant_id` compartido mientras `ADR-001` (`schema-per-tenant`, PR docs #3) termina su revisión/aprobación. La infraestructura para el esquema por tenant (`TenantSchemaContext`, validación `deriveTenantSchema`/`quoteTenantSchema` y `tenantSchema` en JWT) ya quedó lista y exportada para la migración de dominio correspondiente.
- **Lógica de negocio de módulos ya entregados:** `TenantsService`, `BranchesService` y `AuthService` no se refactorizaron en este PR para mantener el diff pequeño y sin conflictos con la pila (#2–#8). Solo se corrigieron decoradores de metadata de sus entidades y el `ApiProperty` de Swagger.
- **Dependencias:** no se añadió ningún paquete nuevo (`package-lock.json` sin cambios) ni se hizo `npm audit fix --force`.
- **Actas `daily/*` y `Enunciado_Proyecto_Integrador_...pdf`:** no se reescriben actas históricas ni el PDF oficial del curso (este último ya exige nube pública tipo AWS/Azure/Vercel y no Supabase/EC2 específicamente).

---

## 3. Variables de entorno necesarias para que la aplicación funcione

La validación ocurre en `src/config/env.validation.ts` antes de crear cualquier módulo de Nest. La configuración resultante se consume desde `ConfigService` en `src/config/configuration.ts`.

**Convención de obligatoriedad en la tabla:**
- **Dev:** qué debe cumplirse en `development`/`test` (casi todo tiene default para que `npm run start:dev` funcione al clonar, salvo PostgreSQL para persistir datos reales).
- **Prod:** reglas extra cuando `NODE_ENV=production`. Si se incumplen, el proceso **termina con código de salida `1`** y lista todos los errores por consola (fail-fast).

| Variable | Default | Dev | Reglas y obligatoriedad en Producción (`NODE_ENV=production`) |
| --- | --- | --- | --- |
| `NODE_ENV` | `development` | `development`, `test` o `production` | En producción fijar `NODE_ENV=production` en el entorno del sistema/Docker (no en `.env`: en producción `ignoreEnvFile=true` ignora `.env`). En App Runner definirla en *Environment variables* del servicio. |
| `PORT` | `3001` | Entero `1..65535` | Igual. En local `3001` evita chocar con Next.js (`:3000`). En AWS App Runner la plataforma inyecta `PORT` (por defecto `8080`): dejar que App Runner lo inyecte y configurar ese mismo puerto en el servicio. |
| `DATABASE_HOST` | `localhost` | String no vacío | Se ignora si `DATABASE_URL` está definida (TypeORM `url` tiene prioridad). |
| `DATABASE_PORT` | `5432` | Entero `1..65535` | Se ignora si `DATABASE_URL` está definida. |
| `DATABASE_USERNAME` | `postgres` | String no vacío | Se ignora si `DATABASE_URL` está definida. `docker-compose.yml` también la lee para crear el contenedor local. |
| `DATABASE_PASSWORD` | `postgres` | String | **Obligatoria en producción** (no puede ser vacía) salvo que se provea `DATABASE_URL`. `docker-compose.yml` también la usa. |
| `DATABASE_DATABASE` | `arkad` | String no vacío | Se ignora si `DATABASE_URL` está definida. `docker-compose.yml` también la usa. |
| `DATABASE_URL` | _(vacía)_ | Opcional. Si tiene valor debe empezar por `postgres://` o `postgresql://` | Alternativa completa de conexión (recomendada para Amazon RDS/Aurora PostgreSQL, ej. `postgresql://<usuario>:<clave>@<instancia>.<id>.<region>.rds.amazonaws.com:5432/postgres`). Una cadena vacía `""` se trata como no definida. |
| `DATABASE_SSL` | `false` | Booleano (`true`/`false`) | Poner `true` para conectar con TLS a Amazon RDS/Aurora PostgreSQL. |
| `TYPEORM_SYNCHRONIZE` | `false` | **Debe ser `false`** | **Debe ser `false` siempre.** Cualquier valor distinto de `false` (`true`, `yes`, etc.) aborta el arranque en cualquier entorno. |
| `TYPEORM_MIGRATIONS_RUN` | `false` | Booleano | Booleano. Si es `true`, la app ejecuta migraciones pendientes al arrancar. Recomendado mantener `false` y migrar con paso explícito (`npm run migration:run`). |
| `TYPEORM_LOGGING` | `false` | Booleano | Booleano. `true` imprime SQL en logs (útil solo para depurar; evitar en prod por ruido/datos sensibles). |
| `JWT_SECRET` | Valor dev local (`DEV_JWT_SECRET`) | Mínimo **32 caracteres** | **Obligatoria explícita en producción**: ≥32 chars, no puede estar en la lista negra de defaults/placeholders. Firma los *access tokens*. |
| `JWT_EXPIRES_IN` | `7d` | Duración `<número><s\|m\|h\|d>` o segundos enteros (ej. `15m`, `1h`, `7d`, `3600`) | Igual formato. (Para endurecer seguridad en prod se recomienda `15m` u `1h`, ajustable sin cambiar código). |
| `JWT_REFRESH_SECRET` | Valor dev local (`DEV_JWT_REFRESH_SECRET`) | Mínimo **32 caracteres** | **Obligatoria explícita en producción**: ≥32 chars, no placeholder, **distinta de `JWT_SECRET`**. Firma los *refresh tokens*. |
| `JWT_REFRESH_EXPIRES_IN` | `30d` | Duración `<número><s\|m\|h\|d>` o segundos enteros | Igual formato. |
| `BCRYPT_SALT_ROUNDS` | `12` | Entero entre `4` y `14` | Igual. Para tests se usa `4` para velocidad; en producción mantener `12`. |
| `CORS_ORIGIN` | `http://localhost:3000` | Orígenes separados por coma o `*` | **Prohibido `*`** en producción. Debe listar explícitamente el dominio HTTPS del frontend en AWS Amplify (ej. `https://main.<app-id>.amplifyapp.com` o su dominio propio, sin barra final). |
| `SWAGGER_ENABLED` | `true` | Booleano (`true`/`false`) | Booleano. Controla Swagger UI (`/api/docs`) y sus JSON/YAML. No afecta a las rutas `/api/v1/*`. |
| `LLM_PROVIDER_URL` | _(vacía)_ | Opcional | Opcional (integración LLM `EP-05`, aún en refinamiento `[P10]`). Si está vacía el sistema usa su respaldo determinista. |
| `LLM_API_KEY` | _(vacía)_ | Opcional | Opcional. Secreto del proveedor LLM (no incluir nunca en el repo). |
| `OBSERVE_APP_KEY` | _(vacía)_ | Opcional | Opcional (telemetría `@nestjs/observe`). Con valores vacíos o placeholders de scaffold (`YOUR_APP_KEY`) queda en no-op. |
| `OBSERVE_APP_SECRET` | _(vacía)_ | Opcional | Opcional. Se genera con `npx @nestjs/observe link` (escribe en `.env` local). |

### Generar secretos JWT seguros (Linux/macOS/Windows con Node)

```bash
# Genera dos claves hexadecimales independientes de 64 caracteres (32 bytes) o más
node -e "const c=require('node:crypto'); console.log('JWT_SECRET='+c.randomBytes(48).toString('hex')); console.log('JWT_REFRESH_SECRET='+c.randomBytes(48).toString('hex'));"
```

---

## 4. Ejemplos completos de `.env` listos para usar

### 4.1 Desarrollo local con PostgreSQL en Docker (recomendado para trabajar)

Crear `selenitas-back/.env` copiando desde `.env.example` y dejar estos valores (coinciden con `docker-compose.yml`):

```dotenv
NODE_ENV=development
PORT=3001

DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_USERNAME=postgres
DATABASE_PASSWORD=postgres
DATABASE_DATABASE=arkad
DATABASE_URL=
DATABASE_SSL=false

TYPEORM_MIGRATIONS_RUN=false
TYPEORM_SYNCHRONIZE=false
TYPEORM_LOGGING=false

JWT_SECRET=dev-only-access-secret-change-me-0123456789
JWT_EXPIRES_IN=7d
JWT_REFRESH_SECRET=dev-only-refresh-secret-change-me-9876543210
JWT_REFRESH_EXPIRES_IN=30d

BCRYPT_SALT_ROUNDS=12
CORS_ORIGIN=http://localhost:3000
SWAGGER_ENABLED=true

LLM_PROVIDER_URL=
LLM_API_KEY=
OBSERVE_APP_KEY=
OBSERVE_APP_SECRET=
```

Pasos (desde `selenitas-back/`):

```bash
cp .env.example .env        # Windows PowerShell: Copy-Item .env.example .env
docker compose up -d        # levanta postgres:16-alpine en localhost:5432
npm ci --legacy-peer-deps
npm run migration:run       # aplica InitialArkadSchema1766700000000
npm run start:dev           # API en http://localhost:3001/api/v1
```

### 4.2 Desarrollo / staging conectado a PostgreSQL en Amazon RDS (AWS)

Útil para probar contra una instancia RDS de desarrollo (para el trabajo diario local se recomienda 4.1 con PostgreSQL en Docker):

```dotenv
NODE_ENV=development
PORT=3001

# Endpoint de Amazon RDS/Aurora PostgreSQL (puerto estándar 5432)
DATABASE_URL=postgresql://<usuario>:<password>@<instancia-rds>.<id>.<region>.rds.amazonaws.com:5432/postgres
DATABASE_SSL=true
# Los campos DATABASE_HOST/PORT/USERNAME/DATABASE quedan sin efecto cuando DATABASE_URL tiene valor.

TYPEORM_SYNCHRONIZE=false
TYPEORM_MIGRATIONS_RUN=false
TYPEORM_LOGGING=false

JWT_SECRET=<pegar aqui salida de crypto randomBytes(48) nº 1>
JWT_EXPIRES_IN=7d
JWT_REFRESH_SECRET=<pegar aqui salida de crypto randomBytes(48) nº 2, distinta>
JWT_REFRESH_EXPIRES_IN=30d

BCRYPT_SALT_ROUNDS=12
CORS_ORIGIN=http://localhost:3000
SWAGGER_ENABLED=true
```

> **Nota sobre migraciones con RDS:** los scripts `migration:run`, `migration:revert` y `migration:show` compilan antes de correr y leen `.env` automáticamente (`node --env-file-if-exists=.env ...`), por lo que toman `DATABASE_URL` y `DATABASE_SSL` de tu `.env` sin pasos extra. Para ejecutarlos contra un RDS en subred privada, la máquina o paso de CI que los corre debe tener acceso de red permitido por el Security Group de RDS.

### 4.3 Producción en AWS (App Runner para backend + Amplify para frontend + RDS/Aurora)

En producción **no** se lee `.env` (`ignoreEnvFile: true`): las variables se configuran en **App Runner → Configuration → Environment variables** del servicio de backend, referenciando **AWS Secrets Manager** para los valores sensibles (`DATABASE_URL` o `DATABASE_PASSWORD`, `JWT_SECRET`, `JWT_REFRESH_SECRET`).

Variables en el **servicio de backend en AWS App Runner** (sin fijar `PORT` manualmente, o alineado con el puerto del servicio):

```bash
NODE_ENV=production
# PORT lo inyecta App Runner automáticamente (por defecto 8080). La app escucha en 0.0.0.0:$PORT.
DATABASE_URL=postgresql://<usuario>:<clave>@<instancia-rds>.<id>.<region>.rds.amazonaws.com:5432/postgres
DATABASE_SSL=true
JWT_SECRET=<64+ caracteres aleatorios, NO placeholder, desde Secrets Manager>
JWT_REFRESH_SECRET=<64+ caracteres aleatorios, DIFERENTE a JWT_SECRET, desde Secrets Manager>
CORS_ORIGIN=https://<app-id>.amplifyapp.com
# Si además tienes dominio propio en Amplify, separa por coma:
# CORS_ORIGIN=https://app.tudominio.com,https://<app-id>.amplifyapp.com
SWAGGER_ENABLED=true          # o false si se quiere ocultar Swagger publicamente
BCRYPT_SALT_ROUNDS=12
TYPEORM_SYNCHRONIZE=false     # cualquier otro valor aborta el arranque
TYPEORM_MIGRATIONS_RUN=false  # aplicar migraciones en paso explícito previo, no al arrancar cada instancia
```

Configuración complementaria en los tres servicios AWS:

| Servicio AWS | Configuración clave |
| --- | --- |
| **App Runner** (`selenitas-back`) | Imagen Docker desde ECR (o fuente), puerto del servicio = `PORT` inyectado, health check HTTP `GET /api/v1/health` (espera `200`; responde `503` si pierde conexión a BD), *VPC Connector* hacia la VPC/subredes de RDS, egress al puerto `5432`. |
| **Amazon RDS / Aurora PostgreSQL** | PostgreSQL 16, subredes privadas, Security Group permitiendo `5432` solo desde el Security Group del VPC Connector de App Runner, snapshots/backups automáticos activados. |
| **AWS Amplify Hosting** (`selenitas-front`) | App desde repo GitHub monorepo con app root `selenitas-front`, variables de entorno de Amplify para URL de API (propuesta `NEXT_PUBLIC_API_URL=https://<id>.<region>.awsapprunner.com/api/v1`, sin barra final — a consumir en `task-007`/`P6`), HTTPS habilitado. |

Pasos de despliegue / arranque compilado equivalente (verificado en local con `dist/`):

1. Compilar y ejecutar migraciones de forma explícita desde un entorno con acceso a RDS: `npm ci --legacy-peer-deps && npm run build && npm run migration:run`.
2. Desplegar la nueva revisión en App Runner (arranca con `npm run start:prod` → `node dist/main.js` dentro del contenedor).
3. Verificar `GET https://<servicio>.<region>.awsapprunner.com/api/v1/health` → `200` y hacer login desde el dominio de Amplify (sin errores CORS).

Comportamiento verificado real en local compilando `dist/`:
- Ejecutar `NODE_ENV=production node dist/main.js` sin secretos → **exit code 1** con el detalle `Configuración de entorno inválida: JWT_SECRET..., JWT_REFRESH_SECRET..., DATABASE_PASSWORD...`.
- Ejecutar con `TYPEORM_SYNCHRONIZE=true` → **exit code 1** indicando que `TYPEORM_SYNCHRONIZE` debe ser `false`.

---

## 5. Verificación local y resultados obtenidos

Desde `selenitas-back/` sobre la rama `feature/en-002-backend-config-hardening`:

| Comando | Resultado verificado |
| --- | --- |
| `npm run lint` | Pasa (0 errores; solo 1 warning preexistente de `no-misused-spread` en `tenants.service.ts:81`). |
| `npm run build` (ejecutado 2 veces seguidas) | Pasa y emite siempre `dist/main.js` y `dist/database/data-source.js` (fix de `tsBuildInfoFile`). |
| `npm test` | **10 archivos, 67 tests pasados** (incluye nuevos specs `env.validation.spec.ts` y `typeorm.config.spec.ts`). |
| `npm run test:e2e` | **1 archivo, 10 tests e2e pasados** sin PostgreSQL instalado ni Docker corriendo. |
| `npm audit --audit-level=critical` | Exit code `0` (0 vulnerabilidades críticas; quedan solo las transitivas high/moderate ya existentes en toolchain webpack/nest-cli, sin `fix --force`). |
| `AppDataSource.buildMetadatas()` sobre `dist` compilado | Tablas registradas exactamente: `['branches', 'tenants', 'users']` (sin `base_entity` espuria), relaciones `tenant` válidas hacia `TenantEntity` y FKs `FK_users_tenant` / `FK_branches_tenant`. |
| `npm run openapi:export -- <ruta>` | Genera JSON OpenAPI válido con paths `/api/v1/*` y `securitySchemes.bearer` sin levantar BD. |
| GitHub Actions CI en PR #9 | **4/4 checks en verde** (`build-and-test` incluyendo unit + e2e, `lint-and-typecheck`, `Gitleaks` y `npm audit`). Nota: Gitleaks detectó inicialmente un falso positivo `generic-api-key` en la contraseña literal de un test e2e (`password: 'ClaveSegura123'`); se sustituyó por un literal corto de prueba (`'mala'`) y Gitleaks pasó a verde sin relajar reglas ni añadir allowlists. |

---

## 6. Guía rápida para compañeros que empiecen tareas de backend

1. **Desde qué rama salir mientras la pila no esté mergeada:**
   - `develop` todavía no contiene `hu-017` (JWT/RBAC), `hu-001` (registro tenant), `hu-002` (sedes), `hu-004` (temas) ni `en-002` (migraciones/config).
   - Hasta que la pila llegue a `develop`, las ramas nuevas de dominio deben basarse en la punta estable de la pila indicada en la tarjeta **`[P11]`** de Trello (tras mergearse la pila en orden, volver a crear las ramas desde `origin/develop` actualizado).
   - Nomenclatura obligatoria (`workflow_estandares.md`): `feature/<id>-<desc>` o `fix/<id>-<desc>`, y commits Conventional Commits en inglés: `<type>(<scope>): <imperative description> [<id>]`.
2. **Al crear una entidad o migración nueva:**
   - Añadir la clase de entidad a `APP_ENTITIES` y la clase de migración a `APP_MIGRATIONS` en `src/database/typeorm.config.ts`. Sin ese paso, ni Nest ni la CLI de migraciones la cargarán.
   - Extender de `BaseEntity` (abstracta, sin `@Entity()`) y usar columnas `timestamp with time zone` para auditorías.
   - Nunca activar `synchronize` ni editar manualmente la base de datos: todo cambio de esquema va en una migración reversible (`up`/`down`).
3. **Aislamiento por tenant y seguridad:**
   - Los guards JWT y RBAC son globales: todo endpoint nuevo queda protegido por defecto. Usar `@Public()` solo para endpoints explícitamente públicos (login, registro, health) y `@Roles(...)` para permisos por rol.
   - Sacar `tenantId` y `tenantSchema` del JWT (`@CurrentUser()`), nunca del body/query del cliente. Validar siempre formato `tenant_<16 hex>` con las utilidades de `src/database/tenant-schema.util.ts` antes de cualquier `search_path` (inyectando `TenantSchemaContext`, ya provisto globalmente).
4. **Tests para tus endpoints:**
   - Unitarios junto al módulo (`*.spec.ts`, Vitest con `vi.fn()`, sin `jest`).
   - HTTP e2e en `test/` usando `createTestApp()` de `test/utils/test-app.ts` para no depender de PostgreSQL: puedes sobrescribir el retorno de `ctx.dataSource.getRepository(...)` o `ctx.dataSource.query` con `mockResolvedValueOnce`/`mockRejectedValueOnce` para simular escenarios.
5. **Contratos API y errores:**
   - Decorar controllers y DTOs con `@ApiTags`, `@ApiOperation`, `@ApiResponse` y `@ApiProperty`/`@ApiPropertyOptional` (y `@ApiBearerAuth()` en endpoints protegidos, que ya usa el esquema `bearer` configurado).
   - Lanzar excepciones HTTP de Nest con `code: ErrorCodes.<CODIGO>` (catálogo de `contratos_api.md`); `HttpExceptionFilter` ya devuelve el sobre estándar.
   - Tras agregar/cambiar endpoints, exportar el contrato actualizado:
     ```bash
     npm run openapi:export -- ../../selenitas-docs/03_diseno/openapi.generated.json
     ```
     y subir ese `openapi.generated.json` en una rama `contract/<id>-...` de `selenitas-docs` con su propio PR.
