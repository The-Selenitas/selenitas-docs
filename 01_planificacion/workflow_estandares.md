# Estándares de Flujo de Trabajo e Ingeniería — Proyecto Arkad

`[FASE 1: PLANIFICACIÓN]`

> **Organización:** `The-Selenitas` | **Equipo:** Selenitas | **Versión:** `v1.0.0` *(purificada de `Workflow v0.1.0` según acuerdos de `daily_14_dic.md`)*  
> **Principios rectores:** KISS, YAGNI, DRY y SOLID aplicados desde Planificación y Análisis para reducir riesgo técnico en un plazo de **20 días** *(días no laborables: 24, 25, 30, 31 de diciembre y 1 de enero)*.

---

## 1. Organización, Repositorios y Roles

- **Repositorios en GitHub:** `frontend` (Next.js / TypeScript), `backend` (NestJS / TypeScript / TypeORM / PostgreSQL en Amazon RDS/Aurora) y `selenitas-docs` (`project-docs`).
  - *Nota GitHub Free:* Para que funcionen `Rulesets` y protección de ramas en organización gratuita, los repositorios deben ser **públicos** (con cero secretos y `Gitleaks` activo) o contar con plan Education/Team verificado.
- **Gestión y Comunicación:** **Trello** (tablero único: `Backlog → Ready → In Progress → Code Review → QA/Testing → Done`) + **Discord**.
- **Trazabilidad de PBIs (IDs minúsculos):** Épicas `PB-xx` desglosadas en `hu-xxx` (historia), `en-xxx` (habilitador), `task-xxx` (técnica/investigación) y `bug-xxx` (defecto).
- **Equipo (6 Full-Stack flexibles):**
  - **Laura:** Product Owner (PO) / Backend
  - **Sebastian:** Scrum Master / Especialista IA
  - **Isaac:** Tech Lead / Backend / **2do responsable DevOps**
  - **Saeb:** Backend
  - **Emanuel:** Frontend
  - **Santiago:** QA / DevOps / Frontend
  - *Regla de equipo:* Sin autoaprobación de PRs; bloqueos comunicados de inmediato sin esperar al siguiente Daily.

---

## 2. GitFlow, Commits y Pull Requests

- **Estrategia de ramas:**
  - `backend` y `frontend` (**GitFlow**): `main` (producción), `develop` (integración), `feature/<id>-<desc>` y `fix/<id>-<desc>` (desde/hacia `develop`), `release/<semver>` y `release-fix/<desc>` (estabilización hacia `main` y `develop`), `hotfix/<desc>` (desde `main` hacia `main` y `develop`).
  - `selenitas-docs` (**GitHub Flow**): `main` permanente + ramas temporales `docs/`, `contract/`, `adr/`.
  - **Regla de oro (`daily_14_dic.md`):** Cada integrante solo hace commit en su rama de trabajo; para integrar a otra rama debe solicitar permiso mediante **Pull Request**.
- **Conventional Commits (inglés):** `<type>(<scope>): <imperative description> [<id>]` (ej. `feat(credit): validate client limit [hu-007]`). Tipos: `feat`, `fix`, `refactor`, `docs`, `test`, `style`, `perf`, `build`, `ci`, `chore`, `revert`.
- **Estrategia de Merge:** **Solo Merge Commit** (deshabilitar *squash* y *rebase* y no exigir historial lineal) para preservar los commits individuales trazables exigidos por el [Enunciado](../Enunciado_Proyecto_Integrador_Ruta_Avanzada_2026_C5_BQA.pdf).
- **Aprobaciones en PR:** `develop` y `selenitas-docs`: **1 aprobación** distinta del autor. `main`: **2 aprobaciones** (al menos 1 entre SM, TL o QA/DevOps + 1 par distinto del autor), sin límite máximo de revisiones.
- **Freeze de entregas:** Último commit mínimo **2 horas antes** del inicio del cronograma de sustentaciones.

---

## 3. Estándares de Diseño e Implementación (SOLID, DRY, KISS, YAGNI)

- **Arquitectura Backend (`NestJS`):** **Layered Architecture** (`Controllers/DTOs` → `Services/Módulo Único de Negocio` → `Repositories/ORM` → `Infrastructure`).
- **Orientación SOLID desde Diseño:**
  - **SRP / DRY en Lógica Dual (`RF-16`, `RNF-01`):** Un **único módulo de lógica de negocio** en el backend atiende tanto el **Flujo A (determinista REST)** como el **Flujo B (Tools del Agente IA)**. El LLM tiene prohibido calcular o evaluar reglas de negocio.
  - **DIP / SoC:** Servicios desacoplados de adaptadores externos (proveedor LLM, almacenamiento/BD) para permitir pruebas unitarias limpias y activar el **motor determinista de respaldo (`PB-12`)** si falla la API de IA.
- **Contratos API (DRY):** **Code-First** con `@nestjs/swagger` y DTOs validados (`class-validator`), exportando el esquema OpenAPI hacia `selenitas-docs` para consumo del Frontend (sin mantener un `openapi.yaml` manual paralelo que se desincronice).
- **Estándares de Código:** TypeScript `strict: true`, cero `any`, inglés en código/endpoints/schemas, español en UI y mensajes al usuario; Prettier + ESLint + Husky (`lint-staged` + `commitlint`). Fijar versión de Node LTS en `.nvmrc` y usar `npm ci` en CI.

---

## 4. Calidad, CI/CD, Infraestructura y Seguridad (Alcance Depurado)

Siguiendo la regla **YAGNI** acordada en [daily_14_dic.md](../daily/daily_14_dic.md), se conservan únicamente las prácticas de alto valor y se **eliminan por sobreingeniería**: `Testcontainers`, `k6`, `Trivy`, `Prism`, `OIDC` y el `2do EC2 (staging)`.

- **Pruebas obligatorias (sin sobreingeniería):**
  - **Backend (Jest + Supertest):** Pruebas unitarias sobre lógica financiera, inventario por sede, cartera, aislamiento multi-tenant/sede y enrutamiento dual IA.
  - **Frontend (Vitest / Testing Library):** Pruebas sobre componentes/flujos críticos y validación responsive (móvil/escritorio).
  - **E2E (Playwright o flujo integrado):** Validación de los flujos críticos de negocio antes de promover `release/*` a `main`.
- **CI/CD Core (GitHub Actions):**
  - **CI en PRs (`ci.yml`):** `commitlint`, `ESLint`, `Prettier`, `typecheck`, `build`, pruebas unitarias, `Gitleaks` y `npm audit`.
  - **Versionado (`semantic-release`):** Se **conserva** exclusivamente en `main` para generar tags `vMAJOR.MINOR.PATCH` y notas de release automáticas.
- **Despliegue e Infraestructura (AWS — cumple Enunciado: plataforma Cloud pública AWS con URL HTTPS pública):**
  - **Frontend (`selenitas-front`, Next.js):** despliegue en **AWS Amplify Hosting** conectado a GitHub (build del subdirectorio `selenitas-front` del monorepo; ramas `develop` y `main` según entorno), con HTTPS y dominio gestionados por Amplify (`*.amplifyapp.com` o dominio propio).
  - **Backend (`selenitas-back`, NestJS):** despliegue en **AWS App Runner** como contenedor Docker (imagen en Amazon ECR o despliegue desde fuente), escuchando en `0.0.0.0` sobre el `PORT` inyectado por la plataforma y health check HTTP en `GET /api/v1/health`. Amplify Hosting aloja aplicaciones web (Next.js), no procesos de servidor NestJS persistentes (`app.listen`), por eso el backend corre en App Runner (sin EC2 ni Nginx manual que administrar).
  - **Base de datos:** **Amazon RDS / Aurora PostgreSQL** con migraciones TypeORM (`synchronize: false`, ejecución explícita de `npm run migration:run` y backups/snapshots automáticos gestionados por AWS). App Runner se conecta a RDS en red privada mediante **VPC Connector** y Security Groups que permitan el puerto `5432` únicamente desde App Runner.
  - **Configuración y CORS:** variables de entorno en App Runner (secretos en AWS Secrets Manager o variables protegidas del servicio) y en Amplify; `CORS_ORIGIN` del backend restringido al dominio HTTPS de Amplify (prohibido `*` en producción) y URL pública HTTPS de App Runner configurada en el frontend como base de la API. Detalle de variables en `03_diseno/configuracion_backend.md`.
  - **Actualización en UI y rollback:** actualización reactiva en cliente tras transacción HTTP (Flujo A), sin Supabase Realtime ni WebSockets adicionales (YAGNI). Rollback mediante *Redeploy* de la revisión/imagen anterior en App Runner y de la versión anterior en Amplify, con migraciones reversibles y snapshot previo de RDS.
  - *Nota de cambio de infraestructura:* se reemplaza la decisión inicial (`1 EC2 + Supabase`) por **AWS Amplify + AWS App Runner + Amazon RDS/Aurora PostgreSQL**, manteniendo AWS como nube pública exigida por el Enunciado. Las actas `daily/*` no se reescriben: conservan el registro histórico de la decisión anterior.
- **Seguridad y Ley 1581 de 2012:**
  - Sin secretos en Git; `.env.example` versionado y validación de entorno al iniciar NestJS (`@nestjs/config`).
  - Minimización/anonimización de PII antes de invocar al LLM externo; trazabilidad auditable de autorización y flujos ARCO ejecutados por el `Tenant Admin`.

---

## 5. Criterio de Salida de Fase 1 y Documentación Viva

- **Criterio de Salida (Fase 1 → Fase 2):** Alcance MVP acotado (plan único, sedes, roles internos, exclusiones claras), `Product_backlog.md` priorizado, `DoD.md` unificada y este flujo CI/CD depurado sin herramientas descartadas.
- **Fuente Única Markdown → PDF Final:** Toda documentación se edita en Markdown dentro de `selenitas-docs` con rutas relativas; únicamente para el cierre del Proyecto Integrador se exportan desde aquí los **2 PDFs separados (Español e Inglés)** requeridos por el Enunciado.
