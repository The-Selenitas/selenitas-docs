ARKAD / SELENITAS

# Software Development Workflow & Engineering  · v0.1.0 Propuesta para ratificación colectiva \| 

## 45 apartados · 7 bloques · 11 ajustes de auditoría consolidados

Documento en español con terminología técnica original. Las políticas aquí descritas son propuestas de trabajo aprobadas durante la preparación del manual, no evidencia de implementación ni ratificación por todos los integrantes.  
Uso: consulta, planificación, revisión y posterior modularización en project-docs.

# Índice y lectura del manual

I. Organización y planificación — 01–06  
II. Git y estándares de desarrollo — 07–19  
III. Quality Assurance — 20–24  
IV. DevOps e infraestructura — 25–33  
V. Seguridad — 34–37  
VI. Documentación y trazabilidad — 38–41  
VII. Referencia y plantillas — 42–45

# Registro de decisiones pendientes y consolidación de auditoría

Convención normativa: “debe” indica una política propuesta para ratificación; “se recomienda” indica una guía; “pendiente” indica una decisión no cerrada. Los ejemplos son ilustrativos y deben validarse antes de ejecutar. Los identificadores de PBI son siempre minúsculos.

# I / Organización y planificación

## 01 Propósito y alcance

Estandarizar el SDLC de Arkad, SaaS de contabilidad, inventario y facturación para micro y pequeñas empresas. Favorecer calidad, seguridad, mantenibilidad, trazabilidad, colaboración y automatización sin burocracia innecesaria. Aplica a los seis integrantes y los tres repositorios.  
El manual es documentación viva: cambios mediante PR y acuerdo colectivo. La arquitectura y las reglas de negocio se validan con el equipo y el cliente; el backlog preliminar no sustituye la elicitación de requisitos.

## 02 Estrategia de repositorios

Una organización GitHub con frontend (Next.js/TypeScript), backend (NestJS/TypeScript, TypeORM y PostgreSQL Supabase) y project-docs (documentación, contratos, ADR, Skills y manifiestos). Pipelines ejecutables en sus respectivos repositorios. Trello gestiona el trabajo; Discord facilita comunicación. No duplicar Trello con GitHub Projects ni Issues salvo necesidad justificada.  
GitFlow para aplicaciones; GitHub Flow para documentación. La arquitectura por capas es preliminar; multi-tenancy y schemas siguen en debate.

## 03 Gestión de Trello

Un tablero: Backlog → Ready → In Progress → Code Review → QA/Testing → Done. Etiquetas frontend, backend, devops, qa, docs y bug. PBI con responsable, prioridad, estimación, dependencias, criterios verificables y enlaces.  
Tipos: hu-001 (historia funcional), en-001 (habilitador), task-001 (tarea técnica o investigación), bug-001 (defecto), inc-001 (incidente, acceso restringido). Numeración independiente, mínimo tres dígitos, no reutilizar IDs. Las tareas pequeñas pueden agruparse en checklists. No existe categoría Spike independiente.  
DevOps y QA consumen capacidad real; estimar sus habilitadores y tareas en los Sprints. QA transversal forma parte de cada PBI aplicable. Incorporar el periodo adicional de trabajo acordado del

## 18 de diciembre al 4 de enero a la planificación con SM; fechas de entrega y capacidad deben

ratificarse.

## 04 Definition of Ready (DoR)

Antes de Ready: 1\) objetivo claramente definido; 2\) alcance delimitado; 3\) criterios de aceptación; 4\) reglas de negocio; 5\) dependencias identificadas; 6\) ausencia de bloqueos; 7\) contrato API; 8\) diseño UI; 9\) impacto en datos; 10\) roles y permisos; 11\) requisitos no funcionales; 12\) decisiones arquitectónicas necesarias resueltas; 13\) escenarios QA identificados; 14\) responsable, estimación y prioridad.  
Aplicar según naturaleza del PBI; justificar N/A cuando corresponda. Una tarea de CI no necesita diseño UI, pero sí criterios verificables y dependencias claras.

## 05 Architecture Decision Records (ADR)

Registrar contexto, alternativas, decisión, justificación y consecuencias. Evaluar necesidad de ADR cuando cambie arquitectura, tecnología significativa, patrón, seguridad, escalabilidad, integridad, varios módulos/repositorios o una decisión costosa de revertir. No depende del tamaño de la HU.  
En Trello indicar ADR: N/A, enlace existente o nuevo requerido. Resolver antes de Ready si condiciona implementación; reevaluar si surge durante desarrollo. Un ADR no sustituye la trazabilidad del PBI.

## 06 Roles y responsabilidades

PO Saeb: visión, backlog, requisitos y aceptación. SM Sebastian: Scrum, coordinación e impedimentos; especialista IA. TL Isaac: orientación técnica, backend y arquitectura. Laura: backend. Emanuel: frontend. Santiago: QA, DevOps y frontend. Confirmar distribución final con el equipo, incluida la identidad del segundo responsable DevOps.  
DevOps: infraestructura, CI/CD, artefactos, observabilidad y recuperación. QA: estrategia, escenarios, gates, defectos y retesting. Frontend: UX/UI, accesibilidad, integración y pruebas. Backend: negocio, API, persistencia, seguridad y pruebas. Especialista IA: integración y validación de comportamiento. Todos desarrollan; roles no exclusivos, decisiones colectivas, no autoaprobación y bloqueos comunicados inmediatamente.

# II / Git y estándares de desarrollo

## 07 GitFlow

main: producción; develop: integración. feature/\* desde develop hacia develop; fix/\* ordinaria igual. release/\* desde develop hacia main y develop; fix/\* de estabilización desde release hacia esa release. hotfix/\* desde main hacia main y develop; incorporar a release activa si afecta. No añadir funcionalidades durante estabilización. Eliminar ramas temporales tras completar integraciones.  
project-docs: main permanente, ramas temporales y PR. No requiere develop. Los mantenedores principales propuestos son SM, TL y QA/DevOps; todos pueden contribuir.

## 08 GitHub Rulesets

Protecciones production-protection (main), integration-protection (develop), release-protection (release/\*), documentation-protection (main de docs) y protección de tags v\*. Exigir PR, checks requeridos, resolución de conversaciones, descartar aprobaciones obsoletas y bloquear force push. Impedir eliminación de ramas permanentes; permitir eliminación de release integrada. Exigir rama actualizada en main/develop/release; no inicialmente en docs.  
Aprobaciones: develop y docs main, una persona distinta del autor; release, una entre SM/TL/QA; main de aplicaciones, dos personas distintas entre SM/TL/QA. Rulesets controla cantidad; roles autorizados son acuerdo obligatorio de equipo, sin check personalizado inicial. Sin bypass humano habitual. No exigir inicialmente firmas, historial lineal ni CODEOWNERS.  
Tags v\*: creación reservada a semantic-release; modificación/eliminación prohibidas. Separar reglas de creación y mutación para limitar bypass de automatización. Verificar plan GitHub y capacidades de repos privados antes de afirmar enforcement. Checks: ver 22 y 25\.

## 09 Branch Naming

Minúsculas, inglés, kebab-case, ID cuando aplique. Ejemplos: feature/hu-001-user-authentication; fix/bug-003-stock-validation; release/1.2.0; hotfix/invoice-calculation. Docs: docs/update-workflow, contract/hu-001-authentication, adr/001-multi-tenant-strategy, skills/update-testing-guidelines. Mantener tipo/acción-descripción.

## 10 Conventional Commits

Formato: type(scope): description \[id\]. Scope obligatorio, inglés, encabezado en minúscula, máximo 72 caracteres, imperativo, sin punto final; un cambio lógico. ID cuando aplique. Tipos feat, fix, refactor, docs, test, style, perf, build, ci, chore, revert. Scopes ampliables: auth, users, inventory, billing, api, db, migrations, docker, aws, pipeline, deploy, adr, workflow, skills, config, deps, security.  
Ejemplo: ci(pipeline): configure gitleaks \[en-002\]. Breaking changes usan la sintaxis convencional (\! o footer BREAKING CHANGE). Excluir mensajes automáticos de merge de Commitlint; validar commits ordinarios y títulos PR. Dependabot deberá respetar la convención o adaptar su PR.

## 11 Flujo diario

PBI Ready → In Progress; actualizar base, crear rama, implementar respetando contrato y estándares, commits lógicos, sincronización regular mediante merge, push diario, comprobaciones locales y PR. Draft PR permitido mientras In Progress. Al solicitar revisión: Code Review; correcciones vuelven a In Progress cuando corresponda; integración → QA/Testing → Done según DoD. Docs usa main como base. No esperar Daily para bloqueos.  
git fetch origin git switch develop git pull \--ff-only origin develop git switch \-c feature/hu-001-authentication \# Desde la rama de trabajo, sincronizar: git fetch origin git merge origin/develop

## 12 Git Hooks y validación local

Husky pre-commit ejecuta lint-staged sobre archivos staged: ESLint y Prettier según tipo de archivo. commit-msg ejecuta Commitlint. Docs: Husky, lint-staged, Prettier y Commitlint. Configuraciones versionadas. No \--no-verify para evadir controles. CI repite verificaciones completas; build y pruebas extensas en CI. No pre-push inicial.

## 13 Estándares de código

Propuesta a ratificar: camelCase variables, funciones y métodos; PascalCase clases, interfaces, tipos y componentes; UPPER\_SNAKE\_CASE constantes globales/env; kebab-case directorios y archivos (invoice.service.ts, invoice-table.tsx, use-invoices.ts). Hooks useInvoices; respetar page.tsx y convenciones framework. Nombres descriptivos, verbos para funciones, is/has para booleanos. Idioma del código pendiente; commits y ramas en inglés.  
ESLint recomendado por framework más no-explicit-any, no-unused-vars, no-debugger, no-floating-promises, no-misused-promises, consistent-type-imports, eqeqeq, prefer-const. Cero errores/advertencias para integrar; excepciones justificadas. Prettier compatible con ESLint mediante eslint-config-prettier.  
TypeScript strict:true; evitar any, @ts-ignore y casts injustificados; unknown cuando proceda, inferencia, genéricos, manejo null/undefined y validación runtime de entradas. SRP, DRY, KISS, YAGNI, separación de responsabilidades, errores no ignorados, comentarios sobre el porqué, eliminar código muerto. No imponer límites arbitrarios de líneas.  
{"semi": true, "singleQuote": true, "tabWidth": 2, "useTabs": false, "trailingComma": "all", "printWidth": 100, "arrowParens": "always", "endOfLine": "lf"}

## 14 Gestión de dependencias

npm en ambos repos; package-lock.json versionado; npm ci en CI/CD; .nvmrc con versión Node acordada (pendiente). Distinguir dependencies/devDependencies, justificar nuevas dependencias, evitar redundantes o abandonadas, revisar vulnerabilidades, actualizar mediante PR. No versionar node\_modules ni usar npm audit fix \--force indiscriminadamente. npm install, npm ci, npm install \-D, npm uninstall, npm audit, npm outdated.

## 15 Contract First y OpenAPI

Fuente oficial project-docs/contracts/openapi.yaml. Definir parámetros, body, respuestas, códigos, schemas y auth antes de implementar; revisar conjuntamente frontend/backend/QA y aprobar PR. Incluir RBAC, errores de negocio, límites de suscripción y contexto tenant derivado por backend. Cambios comunicados y trazables.  
Swagger UI para consulta interactiva; Spectral para lint de contrato; openapi-typescript para tipos frontend generados, no editados manualmente; Prism para mock si endpoint real no está disponible y proxy de validación cuando sea útil. Mock no prueba persistencia, negocio, seguridad ni integración real.  
Ejemplo local con repos vecinos: npm install \-D @stoplight/prism-cli; script mock: prism mock ../project-docs/contracts/openapi.yaml. Frontend 3000, backend 3001 (propuesto), mock 4010\. NEXT\_PUBLIC\_API\_URL local; en despliegue navegador usa /api y Nginx. Ver 34 y 41\.

## 16 Pull Requests

Todo cambio protegido mediante PR. Un alcance específico, ID PBI cuando aplique, título Conventional Commits, base actualizada según regla, checks verdes, conversaciones resueltas, aprobaciones de 08\. No autoaprobación ni máximo de revisores. Aproximadamente 400 líneas efectivas como guía, excepciones justificadas. Draft PR no se integra. Plantilla obligatoria .github/pull\_request\_template.md en tres repos adaptada al contexto (44).

## 17 Code Review

Revisar aceptación, arquitectura, calidad, seguridad (entradas, RBAC, tenant), contrato, pruebas, rendimiento, documentación y trazabilidad. blocking: corregir; suggestion: mejora no bloqueante; question: aclarar. Resolver conversaciones antes de merge. Revisor comprende cambios, prueba local si necesario, responde constructivamente y preferiblemente el mismo día. No sustituye QA. Docs: exactitud, coherencia, impacto y trazabilidad.

## 18 Merge Strategy

Solo Merge Commit en tres repositorios; deshabilitar squash/rebase merge e historial lineal obligatorio. Preservar commits, autoría y trazabilidad. No reescribir ramas protegidas. Eliminar ramas temporales después de integraciones necesarias. Mensajes automáticos de merge exceptuados de Commitlint (10).

## 19 Conflictos

Prevenir mediante sincronización frecuente, coordinación de archivos compartidos, cambios pequeños y comunicación de contratos/config. Autor resuelve con colaboradores; TL apoya conflictos complejos; QA valida regresión. Comprender ambos cambios, no aceptar current/incoming indiscriminadamente. Reejecutar checks y renovar aprobaciones. No resolver directamente en ramas protegidas ni forzar push.  
git fetch origin git merge origin/develop \# o base correspondiente git status \# resolver archivos manualmente git add \<archivos\> git commit git push \# si el merge sigue en curso y debe cancelarse: git merge \--abort

# III / Quality Assurance

## 20 Estrategia de pruebas

Testing Pyramid, Shift Left, automatización, pruebas continuas, regresión, enfoque basado en riesgo e independencia de validación. Riesgo crítico: aislamiento tenant, auth/RBAC, transacciones financieras, integridad inventario, acciones IA. Alto: cartera, compras, suscripciones, privacidad y recuperación. Normal: presentación y personalización.  
Calidad compartida: developers escriben pruebas, QA diseña escenarios, valida, reporta y retestea. Versionar pruebas con código, datos sintéticos, no pruebas destructivas en producción, no modificar pruebas únicamente para pasar.

## 21 Tipos de pruebas y responsabilidades

Backend: Jest unitarias, Supertest API, Testcontainers PostgreSQL integración aislada. Frontend: Vitest unitarias y React Testing Library componentes; integración según aplique. Contract testing con OpenAPI/Prism complementario. Playwright E2E; k6 performance, load y stress. DevOps smoke/health; QA y PO aceptación. Seguridad compartida.  
Local: pruebas relevantes. PR: unitarias, componentes, integración backend obligatoria, frontend según aplique, API/contrato según alcance. Staging: E2E, regresión, aceptación, seguridad y rendimiento según riesgo. Production: smoke, health y monitorización.  
Objetivos de cobertura de líneas backend 80%, frontend 70%, inicialmente no bloqueantes hasta baseline. 100% de escenarios críticos identificados probados, no 100% de cobertura de código. Regresión por bug cuando viable; conservar evidencia reproducible.

## 22 Quality Gates

Gate 1 Integración: checks CI, revisión y conversaciones resueltas. Gate 2 Candidato: imagen SHA/digest, Trivy y despliegue Staging. Gate 3 QA: E2E/regresión/seguridad/aceptación/rendimiento aplicables, sin defectos bloqueantes. Gate 4 Production: dos aprobaciones autorizadas, CI y evidencia QA del artefacto exacto. Gate 5 Post-deployment: health/smoke/monitor y recuperación si falla.  
No evadir controles obligatorios. Registrar evidencia y automatizar cuando viable. Un PR integrado no equivale a PBI Done; Done no equivale a Production. Los gates de release son independientes del DoD. Umbrales de seguridad en 35; rendimiento pendiente de medición.

## 23 Reporte y gestión de bugs

Trello fuente oficial; Discord \#bug-reports propuesto para avisos, no duplicar registro. Severidad S1 crítica (fuga tenant), S2 alta (error financiero), S3 media (filtro), S4 baja (UI). Prioridad independiente P1 inmediata, P2 Sprint, P3 planificada, P4 backlog.  
Reported → Triaged → In Progress → Code Review → QA/Retesting → Closed; reabrir si falla. No implica nuevas columnas Trello. QA reproduce, clasifica, documenta, retestea y cierra; PO prioriza con equipo; TL evalúa; dev corrige; DevOps despliega. S1/S2 pendientes bloquean release. Si QA desarrolla la corrección, otra persona valida. Plantilla 44; no datos sensibles.

## 24 Definition of Done

Verificar según PBI: 1 aceptación; 2 reglas de negocio; 3 NFR; 4 estándares código; 5 arquitectura/ADR; 6 alcance completo; 7 convenciones Git; 8 PR integrado; 9 CI/gates aplicables; 10 pruebas implementadas; 11 pruebas pasan; 12 escenarios funcionales validados; 13 sin defectos críticos/altos pendientes aplicables; 14 evidencia QA; 15 validación entradas; 16 RBAC/tenant; 17 sin secretos/datos sensibles; 18 OpenAPI actualizado; 19 documentación técnica; 20 trazabilidad y declaración IA con revisión humana.  
QA verifica, PO acepta cuando corresponda. N/A justificado; incumplimiento obligatorio impide Done. PBI técnico tiene criterios verificables propios. No exigir despliegue Production para cerrar PBI integrado y validado.

# IV / DevOps e infraestructura

## 25 Continuous Integration

GitHub Actions independiente: ci.yml en tres repos; cd-staging.yml, cd-production.yml y release.yml en aplicaciones. PR a develop/release/main y push protegido; docs main; workflow\_dispatch según necesidad. Checkout, Node, npm ci, jobs paralelos, cache dependencias, concurrency para cancelar ejecuciones obsoletas del mismo PR, timeouts, artefactos de reportes incluso en fallo.  
Checks aplicaciones: Commitlint, ESLint, Prettier, type checking, build, unit tests, Gitleaks, npm audit; integración backend obligatoria, frontend según aplique. Docs: Commitlint, Prettier, Spectral/OpenAPI y Gitleaks. Validar títulos PR. No continue-on-error en controles obligatorios. GitHub-hosted runners, acciones externas fijadas a SHA completo, mínimos permisos, no secretos en logs. Verificar límites de plan.

## 26 Continuous Deployment

Artifact Promotion: crear release manualmente, construir y publicar imagen candidata SHA/digest, escanear, activar Staging manualmente, validar QA, PR main con aprobaciones y evidencia, verificar equivalencia del contenido integrado con candidato, ejecutar semantic-release y asociar SemVer si corresponde, desplegar mismo digest sin reconstruir. No depender exclusivamente de que se genere versión. Hotfix sigue validación acelerada sin omitir gates.  
GitHub Environments Staging (develop, release/\*, hotfix/\*) y Production (main); secretos separados, historial y concurrency por entorno. Staging bajo demanda; producción automática tras autorización. Sin aprobación manual adicional de entorno inicialmente. Verificar compatibilidad front/back y registrar manifiesto. Health/smoke posteriores. Recuperación según 33\. No despliegues locales a producción.

## 27 Gestión de entornos

Development local; Staging AWS bajo demanda; Production AWS continuo durante entrega. DB y credenciales aisladas; datos sintéticos no productivos, datos reales solo producción. Paridad de versiones/dependencias, no necesariamente capacidad. Docker; CI efímero no constituye cuarto entorno permanente. Debug local/controlado staging/restringido prod. .env.example versionado; .env.local/test/staging/production no versionados si contienen secretos.  
Staging restringido, EC2 detenido cuando no se use (EBS y otros recursos pueden seguir facturando). No load/stress en prod ni editar código manualmente. Objetivo tentativo de producción alrededor del 4 de enero o semana previa, sujeto a planificación. Freeze de código según entrega, referencia 2 h antes de defensa y ensayo previo; ratificar calendario.

## 28 SemVer y Release Management

Versiones independientes frontend/backend vMAJOR.MINOR.PATCH; fix/perf patch, feat minor, breaking major; docs/test/chore/ci sin bump por defecto. semantic-release solo main, commit-analyzer, release-notes-generator y github; no publicar npm. Tags inmutables y notas automáticas, no versionar manualmente.  
Release Manifest central en project-docs/releases/release-001.yaml: ID, fecha, versiones, SHA completos, digests, migraciones, evidencia QA y despliegue. No tercer SemVer sincronizado. Si no hay bump, registrar artefacto desplegado sin inventar versión. Ver 26\.

## 29 Docker y registro

GHCR, Dockerfiles multi-stage independientes, .dockerignore, runtime no root, healthchecks, versiones base explícitas, Docker Compose, Buildx y Trivy. Publicación con GITHUB\_TOKEN de permisos mínimos; EC2 token de lectura si paquete privado. Etiquetas SHA y SemVer; despliegue por digest, no latest. Mantener imágenes productivas durante proyecto; limpieza manual de candidatos descartados. Verificar cuotas y condiciones GHCR.  
Ejemplo: ghcr.io/\<organizacion\>/backend@sha256:\<digest\>. Mismo artefacto en staging/prod.

## 30 Arquitectura AWS

VPC, EC2, EBS gp3 (20–30 GiB orientativo), Security Groups, IAM, CloudWatch, AWS Budgets, Nginx, Certbot, Docker Compose, GHCR y GitHub Actions. Dos EC2 independientes: Staging y Production; cada uno aloja frontend/backend, Nginx TLS reverse proxy. Supabase PostgreSQL separado por entorno; no RDS. Puertos contenedores no públicos. Route 53 opcional, Systems Manager recomendado a evaluar. No ECS/Kubernetes/LB/NAT/Auto Scaling iniciales.  
Una cuenta AWS compartida con identidades individuales, no root compartido, MFA, mínimo privilegio, CloudTrail, OIDC. Console preferida por familiaridad; Terraform pendiente de evaluación conjunta, no bloquear proyecto por IaC. IAM Identity Center vs IAM Users pendiente.

## 31 Migraciones de base de datos

TypeORM migrations, synchronize:false en todos los entornos; versionar backend, revisar PR, probar local/CI, backup y migración Staging, QA, backup y migración Production, deploy y smoke. No modificar schema compartido manualmente en Dashboard ni editar migraciones ya aplicadas. Backend crea/prueba, TL revisa, QA valida integridad, DevOps automatiza. Scripts migration:create/generate/run/revert/show adaptados al proyecto.  
Evitar ejecuciones simultáneas, priorizar compatibilidad con versión anterior, evaluar Expand and Contract y verificar backups/restauración disponibles en Supabase. No rollback automático DB. Estrategia definitiva de migración/rollback provisional; schema y multi-tenancy pendientes (Shared Schema tenant\_id, Schema-per-Tenant, Database-per-Tenant).

## 32 Observabilidad y Health Checks

CloudWatch y CloudWatch Agent, NestJS Logger y Terminus, Docker Healthcheck, SNS email. Backend /health/live proceso, /health/ready DB; frontend /health. Monitor CPU, RAM, disco, red, errores HTTP, latencia, disponibilidad, conectividad y errores DB, presupuesto. Logs estructurados JSON preferidos, request IDs, niveles debug/info/warn/error, sin datos sensibles. Retención inicial 7 días, alarmas persistentes/saturación, umbrales tras pruebas. No Prometheus/Grafana/ELK/OpenTelemetry inicialmente.

## 33 Rollback — propuesta pendiente

Restaurar último digest estable no corrige causa raíz ni revierte DB. Propuesta: registrar artefacto estable, conservar imágenes, recopilar logs, health/smoke y notificar automáticamente; rollback manual mediante workflow\_dispatch tras diagnóstico. Evaluar automatización solo tras validar procedimiento manual y causas recuperables. Distinguir fallo de aplicación de infraestructura, puertos, disco, RAM, DB o red; no asumir que rollback resuelve todo.  
No mutar tags, git reset ni force push; no rollback automático DB. Validar recuperación, registrar incidente y aplicar hotfix si procede. Estudiar Docker Compose pull/up con digest anterior y  
compatibilidad migraciones. No constituye estrategia definitiva hasta ratificación.

# V / Seguridad

## 34 Secretos y variables de entorno

Local .env; CI GitHub Actions Secrets; Staging/Production Environment Secrets separados. AWS OIDC → STS → IAM role temporal, trust policy restringida, id-token: write y contents: read cuando corresponda. Sin claves AWS permanentes en Actions. .env.example sin valores sensibles; .gitignore/.dockerignore; no secretos en logs, PR, Discord, Trello ni imágenes. Inyección runtime y validación startup con @nestjs/config/Joi. Rotar/revocar inmediatamente ante exposición. Secrets Manager/SSM opcionales.  
Nginx / hacia Next :3000 y /api hacia Nest :3001 (puertos propuestos); navegador usa ruta relativa, mismo origen por entorno, evita fijar NEXT\_PUBLIC\_API\_URL diferente en build. Server-side puede necesitar URL interna runtime. CORS no es autenticación; local con puertos distintos requiere configuración. TLS y puertos internos no públicos.

## 35 Vulnerability Scanning

Gitleaks en CI de tres repos; npm audit en CI aplicaciones; Trivy imagen Docker antes de Staging; Dependabot alertas y actualizaciones continuas. Critical bloquea; High bloquea salvo excepción aprobada por TL, QA y DevOps, con justificación, mitigación, fecha de revisión y PBI. Medium evaluar/planificar; Low priorizar. Distinguir falsos positivos de hallazgos reales. Conservar reportes, no desactivar escáneres ni npm audit fix \--force indiscriminado.  
Dependabot ordinario hacia develop; seguridad no urgente trasladar a develop, urgente producción mediante hotfix. No auto-merge que evada GitFlow. Configuración de redirección pendiente. DevOps configura, QA verifica, dev corrige, TL evalúa. Umbrales aprobados como propuesta y sujetos a validación práctica. No SonarQube/Snyk/ZAP iniciales.  
trivy image \--severity CRITICAL,HIGH \--exit-code 1 \<imagen\>  
Ejemplo de bloqueo estricto; las excepciones High aprobadas requieren un mecanismo de exclusión específico y auditable, no desactivar el escaneo completo.

## 36 Gestión de accesos y permisos

Least Privilege, Zero Root, identidades individuales, MFA, auditabilidad y separación de responsabilidades. GitHub owners administran organización; DevOps configura repos/pipelines; developers escriben ramas/PR; QA revisa y valida; Actions permisos por workflow. Roles acumulables, sin bypass habitual.  
AWS root solo operaciones excepcionales, DevOps identidades individuales delimitadas, Actions roles OIDC separados por entorno, otros acceso justificado. Supabase backend acceso autorizado, DevOps conectividad/credenciales, QA datos de prueba, frontend sin acceso directo a prod por defecto. Revocar accesos innecesarios, revisar permisos, restringir SSH. Pendientes owners, IAM policies, permisos Supabase, Identity Center vs IAM Users, SSH vs Session Manager.

## 37 Incidentes de seguridad

Detectar/reportar inmediatamente → contener → analizar alcance/causa → remediar → recuperar/validar → post-mortem. Credencial expuesta: revocar/rotar; acceso AWS indebido: restringir identidad e investigar CloudTrail; fuga tenant: contener funcionalidad e investigar; imagen comprometida: bloquear promoción; dependencia comprometida: aislar/actualizar/sustituir.  
Todos reportan; DevOps contiene/recupera, QA valida de forma segura, dev corrige, TL evalúa impacto, SM coordina, PO evalúa negocio. Preservar evidencia, acceso restringido inc-001, no datos sensibles en canales, evaluar obligaciones legales (incluida protección de datos personales), validar antes de cierre. No esperar Daily.

# VI / Documentación y trazabilidad

## 38 Estructura documental

project-docs es fuente central de requisitos, arquitectura, ADR, contratos, estándares, QA, DevOps, Skills, progreso y releases. Trello fuente de planificación; GitHub código y releases; Discord comunicación; manifiestos despliegues. Markdown principal, diagramación libre (Mermaid, Draw.io, PlantUML u otra): legible, accesible, actualizable, versionada, conservar fuente cuando viable. PR GitHub Flow; no archivos vacíos obligatorios ni duplicación innecesaria.  
Distribución modular propuesta tras ratificación: workflow, qa, devops, security, reference, templates. No mantener PDF y Markdown como fuentes independientes.  
project-docs/ requirements/ (functional, non-functional, user-stories/) architecture/ (diagrams/, data-model/, adr/) contracts/openapi.yaml workflow/ (branching, commits, pull-requests, DoR, DoD) qa/ (testing-strategy, test-plans/, test-reports/) devops/ (infrastructure, ci-cd, rollback, security) skills/ progress/sprints/ releases/ scripts/ README.md

## 39 Documentación y trazabilidad de PBI

IDs globales minúsculos hu/en/task/bug/inc \+ guion \+ mínimo tres dígitos; únicos, consecutivos por categoría, no reutilizar. Trello → rama → commits → PR → validación/evidencia → Done. Ejemplo en-002, feature/en-002-ci-setup, ci(pipeline): configure gitleaks \[en-002\].  
Un PBI puede abarcar varios repos y PR; enlazar todos, ADR y contrato si aplica. Incidentes restringidos. No exigir Markdown independiente por tarea pequeña. Investigaciones como task, sin Spike. Misma convención en plantillas, Discord y documentación.

## 40 Agent Skills e inteligencia artificial

Fuente única project-docs/skills, consumo selectivo por repos mediante script; copias derivadas no se editan directamente. Agent agnostic, libertad de herramientas, PR para cambios. Skills iniciales propuestas: coding-standards, git-workflow, frontend-development, backend-development, api-contracts, testing, security, devops, documentation. Cada carpeta SKILL.md y referencias/scripts si necesarios; crear progresivamente sin duplicar políticas.  
Validación humana obligatoria, autor comprende y explica código, declarar uso relevante IA en PR, no secretos/PII, mismos tests y gates, no evadir protecciones, decisiones arquitectónicas humanas. Adaptar descubrimiento a agentes elegidos. No confundir uso IA en desarrollo con funcionalidad IA del producto.

## 41 Sincronización entre repositorios

Directorio local arkad/ con frontend/, backend/, project-docs/. Scripts propuestos sync-skills.sh y sync-contracts.sh en docs/scripts; registrar SHA origen, consumo reproducible, no tomar última versión indiscriminadamente en CI. No Git Submodules inicialmente.  
Contrato actualizado y aprobado en docs → frontend genera tipos/consume y backend implementa → QA valida integración → DoD. Mismo PBI, PR relacionados, comunicar impacto, no editar derivados, validar compatibilidad antes de prod, manifiesto de versiones. Pipelines/versiones independientes, evitar ciclos. Pendientes implementación scripts, sincronización CI y coordinación despliegues simultáneos.

# VII / Referencia y plantillas

## 42 Referencia Git

Ejemplos de uso desde repositorio correcto. Verificar estado antes de modificar. No ejecutar comandos destructivos indiscriminadamente. Los tags de release los crea la automatización.  
git config \--local user.name "Nombre Apellido" git config \--local user.email "correo-verificado" git config \--get user.name git config \--get user.email git clone \<url\> git status git branch \-a git switch develop git pull \--ff-only origin develop git switch \-c feature/hu-001-authentication git fetch origin git merge origin/develop git diff git diff \--staged git add \<archivo\> git commit \-m "feat(auth): implement login \[hu-001\]" git push \-u origin feature/hu-001-authentication git log \--oneline \--graph \--all git stash push \-m "trabajo temporal" git stash list git stash apply git restore \--staged \<archivo\> git revert \<sha\> git merge \--abort git tag \--list  
restore sin \--staged puede descartar cambios locales; revisar diff antes. revert crea un commit inverso y debe pasar PR. stash apply conserva el stash; eliminarlo solo tras comprobar recuperación. merge \--abort solo durante merge activo. Para borrar rama integrada: git branch \-d \<rama\>; no forzar borrado. En docs sustituir develop por main.

## 43 Troubleshooting

Push rechazado: revisar rama/remoto, fetch y merge base; no force push. Conflicto: 19\. Commit rechazado: leer salida hook, corregir formato o archivos, volver a stage. Autoría incorrecta: revisar config local y git log; corregir commit no publicado con amend \--reset-author solo tras configurar identidad; historial publicado requiere coordinación, no reescritura unilateral.  
CI fallido: identificar job/log, reproducir local, corregir y push. Docker build: revisar contexto, lockfile, base, dependencias y logs. Deploy/health: docker compose ps, logs, recursos, conectividad, readiness y configuración; no exponer secretos. Migración fallida: detener promoción, preservar evidencia, evaluar backup/compatibilidad; no revertir automáticamente. Vulnerabilidad: 35; secreto: 37\. Recursos obsoletos: sincronizar desde SHA acordado. Rollback: 33, pendiente.  
docker compose ps docker compose logs \--tail=100 backend df \-h free \-m curl \-f https\://\<host\>/api/health/ready

## 44 Plantillas y checklists

Plantillas propuestas, adaptar al PBI. Campos no aplicables se justifican; no crear documentos innecesarios. Mantener identificadores minúsculos y evidencia sin datos sensibles.  
User Story / Enabler / Technical Task ID, título, objetivo/valor, alcance, criterios de aceptación verificables, reglas/NFR si aplican, dependencias, ADR/contrato, responsable, prioridad, estimación, escenarios QA, enlaces y evidencia. HU: Como \[rol\], quiero \[capacidad\], para \[valor\]. Enabler: capacidad habilitada y resultado verificable. Task: actividad y resultado.  
Pull Request Descripción (qué y por qué); ID y enlace Trello; PR relacionados; tipo (feat/fix/refactor/docs/test/infra); checklist aceptación, estándares, checks locales, pruebas, OpenAPI/docs, sin secretos/PII; instrucciones de prueba; evidencia; impacto DB/deps/env/breaking; IA utilizada, propósito y validación humana; observaciones.  
Code Review Funcionalidad, arquitectura, calidad, seguridad, contrato, pruebas, rendimiento, documentación, trazabilidad. Comentarios blocking/suggestion/question. Verificar aprobaciones autorizadas y conversaciones resueltas.  
ADR ID, título, fecha, estado, contexto, alternativas, decisión, justificación, consecuencias, PBI y enlaces.  
Bug Report bug-001, título, PBI, reportante, responsable, severidad S1–S4, prioridad P1–P4, entorno, versión/SHA, descripción, pasos, esperado/actual, evidencia, información técnica, PR y retest.  
Test Case / Test Report ID de prueba, PBI, objetivo, precondiciones, datos sintéticos, pasos, esperado, actual, resultado, entorno/SHA, evidencia, ejecutor y fecha. Reporte: alcance, casos ejecutados/pasados/fallidos, defectos, riesgos y conclusión.  
DoR / DoD / Quality Gates Usar criterios de 04, 24 y 22 respectivamente; marcar cumplido/no cumplido/N/A justificado, responsable, fecha y evidencia. No duplicar las políticas en cada plantilla.  
Deployment Checklist Candidato/digest, contrato y compatibilidad, escaneo, Staging y QA, aprobaciones, equivalencia main, versión si aplica, backup/migración, promoción, health/smoke, manifiesto y notificación.  
Rollback Checklist — propuesta Incidente, diagnóstico, último digest estable, compatibilidad DB, autorización, logs, restauración manual controlada, health/smoke, evidencia y seguimiento. No rollback DB automático.  
Security Incident / Post-mortem inc-001, acceso restringido, detección, alcance, impacto, contención, evidencias, causa, remediación, recuperación validada, obligaciones legales a evaluar, responsables y acciones preventivas.  
Release Manifest — ejemplo ilustrativo release\_id: release-001 deployed\_at: "\<ISO-8601\>" frontend: version: "\<semver\>" source\_sha: "\<full-sha\>" digest: "sha256:\<digest\>" backend: version: "\<semver\>" source\_sha: "\<full-sha\>" digest: "sha256:\<digest\>" contract\_sha: "\<project-docs-sha\>" migrations: \[\] qa\_evidence: "\<restricted-link-if-needed\>" deployment: "\<workflow-run-url\>"

## 45 Glosario técnico

PBI: elemento del Product Backlog. Enabler: habilitador técnico. DoR: condiciones de preparación. DoD: condiciones de finalización. ADR: registro de decisión arquitectónica. GitFlow: estrategia de ramas. Rulesets: restricciones de GitHub. Merge Commit: integración que conserva historial. SHA: identificador de commit. Quality Gate: condiciones para avanzar. Coverage: proporción de código ejercitado por pruebas. Shift Left: validar temprano. Regression Testing: verificar que cambios no rompan comportamiento previo.  
CI: integración continua. CD: entrega/despliegue continuo. Artifact Promotion: promover mismo artefacto validado. Release Candidate: candidato a publicación. Rollback: restaurar versión anterior. SemVer: versionado semántico. Digest: identificador de contenido de imagen. OIDC: identidad federada. IAM: gestión de identidades y permisos. MFA: autenticación multifactor. Least Privilege: mínimo privilegio. CVE: identificador de vulnerabilidad conocida. RBAC: acceso por roles.  
Contract First: definir contrato antes de implementación. Multi-tenancy: aislamiento de múltiples clientes. Reverse Proxy: intermediario de tráfico. VPC: red virtual. EC2: instancia de cómputo. EBS: almacenamiento de bloques. GHCR: registro de contenedores GitHub. Agent Skills: instrucciones reutilizables para agentes. Human Validation: revisión humana de resultados IA.  
Registro de decisiones y auditoría Pendientes de ratificación o implementación  
• Multi-tenancy, schemas y arquitectura definitiva; idioma del código y estándares con equipo.  
• Provisionamiento Console vs Terraform; IAM Identity Center vs IAM Users; SSH vs Session Manager; owners y permisos granulares GitHub/AWS/Supabase.  
• Rollback y migraciones: estrategia definitiva, backups/restauración Supabase, compatibilidad y ejecución controlada.  
• Versión Node, plan GitHub y protecciones disponibles, cuotas GHCR, umbrales rendimiento/seguridad y baseline coverage.  
• Scripts de sincronización, SHA origen en CI, coordinación front/backend y despliegues simultáneos; configuración Dependabot.  
• Calendario, capacidad, responsables definitivos, freeze y ratificación colectiva del manual.  
Once ajustes consolidados 01\. Semantic-release posterior al merge; mismo digest, verificar equivalencia, no depender del bump.  
02\. Fix desde release y propagación de hotfix a release activa cuando aplique.  
03\. Staging admite hotfix/\* con gates obligatorios.  
04\. Dependabot ordinario develop, seguridad según urgencia.  
05\. Merge automático exceptuado de Commitlint; títulos PR validados.  
06\. Aprobaciones por roles como acuerdo de equipo, no check personalizado.  
07\. Migraciones compatibles, ejecución no simultánea, backups y no rollback DB automático; provisional.  
08\. Separar integración PR, DoD y release.  
09\. Registrar SHA de recursos sincronizados.  
10\. Excepciones High aprobadas por TL/QA/DevOps con mitigación y revisión.  
11\. Implementación progresiva según capacidad y dependencias.  
Implementación progresiva Inicial: repositorios, GitFlow, Rulesets, hooks, Trello, CI básico. Desarrollo: OpenAPI, Skills, pruebas, escáneres, Docker/GHCR. Estabilización: Staging, CD, E2E, regresión, rendimiento, observabilidad. Production: promoción, semantic-release, migraciones, smoke y recuperación. Fases orientativas, no sustituyen Sprints ni permiten omitir controles necesarios antes de un despliegue.  
Reutilización y mantenimiento Separar estándares generales, perfil tecnológico y perfil Arkad. Tras ratificación, modularizar en siete documentos Markdown versionados como fuente única; exportar PDF de consulta. v1.0.0 documental tras aprobación colectiva, independiente de versiones de software. Cambios posteriores por PR. Este manual no acredita configuraciones probadas ni cumplimiento legal por sí mismo.  
