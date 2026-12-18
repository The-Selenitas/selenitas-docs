# Estándares de Flujo de Trabajo e Ingeniería — Proyecto Arkad

`[FASE 1: PLANIFICACIÓN]`

> **Organización:** `The-Selenitas` | **Equipo:** Selenitas | **Versión:** `v1.0.1` *(borrador de revisión sobre `v1.0.0`, purificada de `Workflow v0.1.0` según acuerdos de `daily_14_dic.md`)*
> **Principios rectores:** KISS, YAGNI, DRY y SOLID aplicados desde Planificación y Análisis para reducir riesgo técnico.
> **Calendario:** inicio `[POR DEFINIR: fecha]` · fin de desarrollo `[POR DEFINIR: fecha]` · freeze de código `[POR DEFINIR: fecha y hora]` · días no laborables: 24, 25, 30 y 31 de diciembre y 1 de enero.

---

## 1. Organización, Repositorios y Roles

- **Repositorios en GitHub:** `frontend` (Next.js / TypeScript), `backend` (NestJS / TypeScript / TypeORM / PostgreSQL Supabase) y `selenitas-docs` (documentación, requisitos, ADR y contrato OpenAPI exportado).
  - *Nota GitHub Free:* Para que funcionen `Rulesets` y protección de ramas en organización gratuita, los repositorios deben ser **públicos** (con cero secretos y `Gitleaks` activo en los 3 repositorios) o contar con plan Education/Team verificado.
- **Gestión y Comunicación:** **Trello** (tablero único: `Backlog → Ready → In Progress → Code Review → QA/Testing → Done`) + **Discord**.
- **Trazabilidad de PBIs (IDs minúsculos):** Épicas `PB-xx` desglosadas en `hu-xxx` (historia), `en-xxx` (habilitador), `task-xxx` (técnica/investigación) y `bug-xxx` (defecto).
- **Equipo (6 Full-Stack flexibles):**
  - **Saeb:** Product Owner / Backend
  - **Sebastian:** Scrum Master / Especialista IA
  - **Isaac:** Tech Lead / Backend / **2do responsable DevOps**
  - **Laura:** Backend
  - **Emanuel:** Frontend
  - **Santiago:** QA / DevOps / Frontend
  - *Regla de equipo:* Sin autoaprobación de PRs; bloqueos comunicados de inmediato sin esperar al siguiente Daily.

---

## 2. GitFlow, Commits y Pull Requests

- **Estrategia de ramas:**
  - `backend` y `frontend` (**GitFlow**): `main` (producción), `develop` (integración), `feature/<id>-<desc>` y `fix/<id>-<desc>` (desde/hacia `develop`), `release/<semver>` y `release-fix/<desc>` (estabilización hacia `main` y `develop`), `hotfix/<desc>` (desde `main` hacia `main` y `develop`).
  - `selenitas-docs` (**GitHub Flow**): `main` permanente + ramas temporales `docs/`, `contract/`, `adr/`.
  - **Regla de oro (`daily_14_dic.md`):** Cada integrante solo hace commit en su rama de trabajo; para integrar a otra rama debe solicitar permiso mediante **Pull Request**.
- **Conventional Commits (inglés):** `<type>(<scope>): <imperative description> [<id>]` (ej. `feat(credit): validate client limit [hu-007]`). El `[<id>]` es obligatorio cuando el cambio pertenece a un PBI; se omite en cambios sin PBI (ej. `chore(config): update prettier rules`). Tipos: `feat`, `fix`, `refactor`, `docs`, `test`, `style`, `perf`, `build`, `ci`, `chore`, `revert`.
- **Estrategia de Merge:** **Solo Merge Commit** (deshabilitar *squash* y *rebase* y no exigir historial lineal) para preservar los commits individuales trazables exigidos por el [Enunciado](../Enunciado_proyecto_integrador_2026_C5_BQA_-_RTA_2.pdf).
- **Aprobaciones en PR:**
  - `develop`, `feature/*` y `selenitas-docs`: **1 aprobación** distinta del autor.
  - `release/*` y `hotfix/*`: **1 aprobación** entre SM, TL o QA/DevOps, distinta del autor.
  - `main`: **2 aprobaciones** distintas del autor, sin límite máximo de revisiones.
  - *Acuerdo de equipo:* En `main`, al menos una de las 2 aprobaciones debe ser de SM, TL o QA/DevOps. GitHub solo controla la **cantidad** de aprobaciones, no quién las da; este punto se cumple por acuerdo del equipo.
- **Freeze de entregas:** Último commit mínimo **2 horas antes** del inicio del cronograma de sustentaciones.

---

## 3. Estándares de Diseño e Implementación (SOLID, DRY, KISS, YAGNI)

- **Arquitectura Backend (`NestJS`):** **Layered Architecture** (`Controllers/DTOs` → `Services/Módulo Único de Negocio` → `Repositories/ORM` → `Infrastructure`).
- **Estrategia multi-tenant:** `[POR DEFINIR en ADR-001 (Fase 3): esquema por Tenant o tenant_id + RLS]`. `ADR-001` debe aprobarse antes de crear las primeras entidades, porque define el modelo de datos y la forma de ejecutar las migraciones (con esquema por Tenant, cada migración se aplica en todos los esquemas).
- **Orientación SOLID desde Diseño:**
  - **SRP / DRY en Lógica Dual (`RF-16`, `RNF-01`):** Un **único módulo de lógica de negocio** en el backend atiende tanto el **Flujo A (determinista REST)** como el **Flujo B (Tools del Agente IA)**. El LLM tiene prohibido calcular o evaluar reglas de negocio.
  - **DIP / SoC:** Servicios desacoplados de adaptadores externos (servicio de IA, almacenamiento/BD) para permitir pruebas unitarias limpias y activar el **motor determinista de respaldo (`PB-12`)** si falla el servicio de IA.
- **Contratos API (DRY):** **Code-First** con `@nestjs/swagger` y DTOs validados (`class-validator`). Sin `openapi.yaml` manual paralelo.
  - **Exportación del contrato:** el backend genera `openapi.json` con el script `[POR DEFINIR: nombre del script]`. Cuando un PR cambia endpoints, su autor abre un PR enlazado en `selenitas-docs` (rama `contract/<id>-<desc>`) con el archivo actualizado, para que el Frontend lo consuma.
- **Estándares de Código:** TypeScript `strict: true`, cero `any`, inglés en código/endpoints/schemas, español en UI y mensajes al usuario; Prettier + ESLint + Husky (`lint-staged` + `commitlint`). Node `[POR DEFINIR: 20 LTS o 22 LTS]` fijado en `.nvmrc` y `npm ci` en CI.

---

## 4. Calidad, CI/CD, Infraestructura y Seguridad (Alcance Depurado)

Siguiendo la regla **YAGNI** acordada en [daily_14_dic.md](../daily/daily_14_dic.md), se conservan únicamente las prácticas de alto valor y se **eliminan por sobreingeniería**: `Testcontainers`, `k6`, `Trivy`, `Prism`, `OIDC` y el entorno de `staging`.

- **Pruebas obligatorias (sin sobreingeniería):**
  - **Backend (Jest + Supertest):** Pruebas unitarias sobre lógica financiera, inventario por sede, cartera, aislamiento multi-tenant/sede y enrutamiento dual IA.
  - **Frontend (Vitest / Testing Library):** Pruebas sobre componentes/flujos críticos y validación responsive (móvil/escritorio).
  - **E2E (Playwright o flujo integrado):** Validación de los flujos críticos de negocio sobre la rama `release/*` en `[POR DEFINIR: entorno local con Docker Compose o CI]` antes de integrarla a `main`.
- **CI en PRs (GitHub Actions):**
  - **`backend` y `frontend` (`ci.yml`):** `commitlint`, `ESLint`, `Prettier`, `typecheck`, `build`, pruebas unitarias, `Gitleaks` y `npm audit --audit-level=high`.
  - **`selenitas-docs` (`ci.yml`):** `commitlint`, `Prettier` y `Gitleaks`.
- **Versionado (`semantic-release`):** Se **conserva** exclusivamente en `main` para generar tags `vMAJOR.MINOR.PATCH` y notas de release automáticas.
- **Despliegue e Infraestructura (AWS):**
  - **EC2 #1 – Aplicación:** Docker Compose + Nginx TLS como proxy inverso (`/` → Next.js `:3000`, `/api` → NestJS `:3001`).
  - **EC2 #2 – Servicio de IA (Agente):** `[POR DEFINIR: modelo propio ejecutado en la instancia o servicio que invoca la API de un proveedor LLM en la nube; tipo de instancia y presupuesto]`. Solo el backend puede comunicarse con ella, por la red privada de la VPC; su puerto no se expone a internet (Security Group restringido a la EC2 #1).
  - **Base de datos:** PostgreSQL en Supabase con migraciones TypeORM (`synchronize: false`). Desarrollo local: `[POR DEFINIR: PostgreSQL en Docker por integrante o proyecto Supabase de desarrollo compartido]`.
  - **Dominio y TLS:** `[POR DEFINIR: dominio]` con certificado de Certbot en Nginx.
  - **Despliegue (CD):** `[POR DEFINIR: GitHub Actions por SSH tras merge a main, o manual con docker compose]`. Secretos de despliegue en GitHub Secrets; variables de la aplicación en el `.env` de cada EC2 (nunca en Git).
  - **Health check:** endpoint `GET /api/health` en NestJS para verificar cada despliegue.
  - **Rollback manual (exigido en `requisitos_no_funcionales.md` §5):** se conserva la imagen anterior de cada contenedor; ante un fallo, se vuelve a levantar esa imagen con Docker Compose y se verifica `GET /api/health`. Las migraciones de base de datos no se revierten automáticamente.
  - *Riesgos Supabase Free:* (1) pausa automática tras 7 días de inactividad; (2) verificar qué respaldos incluye el plan gratuito, porque `requisitos_no_funcionales.md` §3 promete "backups automáticos gestionados por Supabase" y una restauración probada.
- **Seguridad y Ley 1581 de 2012:**
  - Sin secretos en Git; `.env.example` versionado y validación de entorno al iniciar NestJS (`@nestjs/config`).
  - Minimización/anonimización de PII antes de enviar contexto al modelo de IA, tanto si se ejecuta en la EC2 #2 como si es un proveedor LLM externo; trazabilidad auditable de autorización y flujos ARCO ejecutados por el `Tenant Admin`.

---

## 5. Criterio de Salida de Fase 1 y Documentación Viva

- **Criterio de Salida (Fase 1 → Fase 2):** Alcance MVP acotado (plan único, sedes, roles internos, exclusiones claras), `Product_backlog.md` priorizado, `DoD.md` unificada y este flujo CI/CD depurado sin herramientas descartadas. `ADR-001` (multi-tenancy) se cierra en Fase 3, antes de escribir código de producción.
- **Fuente Única Markdown → PDF Final:** Toda documentación se edita en Markdown dentro de `selenitas-docs` con rutas relativas; únicamente para el cierre del Proyecto Integrador se exportan desde aquí los **2 PDFs separados (Español e Inglés)** requeridos por el Enunciado.

---

## Registro de cambios v1.0.0 → v1.0.1

| # | Sección | Cambio |
| --- | --- | --- |
| 1 | Encabezado | "Plazo de 20 días" reemplazado por fechas explícitas de inicio, fin y freeze (el conteo no cuadraba: del 15-dic al 10-ene hay 22 días laborables). |
| 2 | 1 | `selenitas-docs` como único nombre del repositorio de documentación (se quitó el alias `project-docs`). |
| 3 | 2 | `[<id>]` en commits: obligatorio solo cuando el cambio pertenece a un PBI. |
| 4 | 2 | Se agregan aprobaciones para `release/*` y `hotfix/*`; la condición de rol en `main` se aclara como acuerdo de equipo. |
| 5 | 3 | Se agrega la estrategia multi-tenant como pendiente de `ADR-001` (Fase 3), igual que en `descripcion_proyecto.md`, `SRS.md` y `requisitos_funcionales.md`. |
| 6 | 3 | Se define cómo se exporta el contrato OpenAPI a `selenitas-docs`. |
| 7 | 3 | Versión de Node marcada como pendiente de elegir. |
| 8 | 4 | Se elimina "2do EC2 (staging)" de la lista y se agrega **EC2 #2 para el servicio de IA** con red privada. |
| 9 | 4 | E2E: se indica dónde corren al no existir staging (pendiente). |
| 10 | 4 | CI de `selenitas-docs` (commitlint, Prettier, Gitleaks) y `npm audit --audit-level=high`. |
| 11 | 4 | Se agregan despliegue (CD), dominio/TLS, base de datos local, health check y rollback manual (exigido en `requisitos_no_funcionales.md` §5). |
| 12 | 4 | Ley 1581: la minimización de PII aplica tanto a un modelo propio en la EC2 #2 como a un proveedor LLM externo. |
| 13 | 4 | Riesgo de respaldos en Supabase Free frente a lo prometido en `requisitos_no_funcionales.md` §3. |
| 14 | 5 | Se aclara que `ADR-001` se cierra en Fase 3, no en la salida de Fase 1. |
