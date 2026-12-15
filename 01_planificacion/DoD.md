# Definition of Done (DoD) — Proyecto Arkad

`[FASE 1: PLANIFICACIÓN]`

> **Equipo:** Selenitas (`The-Selenitas`)  
> **Propósito:** Fuente única y oficial de criterios obligatorios que todo PBI - Producto Backlog Item - (`hu-xxx`, `en-xxx`, `task-xxx`, `bug-xxx`) debe cumplir para pasar a `Done` en Trello e integrarse en GitHub.

---

## 1. Calidad de Código, Arquitectura y Principios SOLID
- [ ] **Tipado estricto y limpieza:** TypeScript `strict: true`, cero `any` injustificados, cero `// TODO` o código muerto, validación explícita de entradas en fronteras (DTOs / esquemas).
- [ ] **Arquitectura y SOLID:**
  - **Backend (NestJS):** Respeta **Layered Architecture** (`Controller/DTO` → `Service/Módulo Único de Negocio` → `Repository/ORM` → `Infrastructure`) y principios **SOLID / DRY** (Flujo A determinista y Tools del Flujo B IA reutilizan exactamente las mismas funciones de negocio).
  - **Frontend (Next.js):** Componentes modulares, manejo de estado limpio, validaciones de formulario y consumo desacoplado de la API.
- [ ] **Regla estricta de IA (`RNF-01`):** Ningún cálculo matemático ni evaluación de regla de negocio se delega al LLM; todo cálculo ocurre en el backend.
- [ ] **Manejo defensivo de errores:** Sin `catch` vacíos; respuestas HTTP consistentes y logs estructurados sin exponer secretos ni PII.
- [ ] **Desbloqueo ágil:** Cualquier bloqueo técnico que impida avanzar se reporta inmediatamente en Discord / siguiente Daily para decisión colectiva.

---

## 2. Seguridad Multi-Tenant, RBAC y Ley 1581 de 2012
- [ ] **Aislamiento Multi-Tenant y por Sede:** Toda consulta, endpoint y migración valida estrictamente el contexto del Tenant (según `ADR-001`) y la sede autorizada sin fugas de datos.
- [ ] **RBAC estricto:** Permisos de `Super Admin SaaS`, `Tenant Admin` y roles internos de `Empleado / Cajero` validados en backend (incluidas las herramientas invocadas por el Agente IA).
- [ ] **Ley 1581 de 2012 (cuando aplique):**
  - Aviso de privacidad y registro auditable de autorización al crear cliente acreditado.
  - Minimización/anonimización de PII antes de enviar contexto a un LLM externo.
  - Flujos ARCO ejecutados por `Tenant Admin` preservando integridad financiera (anonimización en lugar de borrado destructivo).

---

## 3. Pruebas y Validación Funcional
- [ ] **Pruebas unitarias:** Cobertura obligatoria sobre lógica de negocio modificada (inventario por sede, cuentas acreditadas, cálculos financieros, límites/permisos, aislamiento multi-tenant y enrutamiento dual).
- [ ] **Validación funcional e integración:** Flujo principal probado sin errores en consola del navegador ni logs de error en servidor; pruebas E2E completas ejecutadas sobre el flujo crítico antes de liberar `release/*` a `main`.
- [ ] **Responsive UI:** Vistas nuevas o modificadas verificadas en móvil y escritorio sin bloqueos visuales.

---

## 4. Control de Versiones (GitHub) y Trazabilidad (Trello)
- [ ] **Flujo de ramas (`workflow_estandares.md`):**
  - `backend` y `frontend`: **GitFlow** (`main` producción, `develop` integración, `feature/<id>-<desc>`, `fix/<id>-<desc>`, `release/<semver>`, `release-fix/<desc>`, `hotfix/<desc>`).
  - `selenitas-docs`: **GitHub Flow** (`main` permanente + ramas `docs/`, `contract/`, `adr/`).
  - Prohibido commit/push directo a `main` o `develop`; **solo commits en rama propia** y permiso mediante **Pull Request** para integrar a otra rama.
- [ ] **Commits y Merges:** Conventional Commits en inglés con scope e ID (`<type>(<scope>): <description> [<id>]`); **solo Merge Commit** en PRs (sin squash/rebase) para preservar autoría individual trazable.
- [ ] **Aprobaciones de PR:** Mínimo **1 aprobación** de par distinta al autor en `develop` / `selenitas-docs`, y **2 aprobaciones** para `main` (al menos 1 entre SM, TL o QA/DevOps + 1 par distinto al autor, sin límite máximo de iteraciones de revisión).
- [ ] **Trazabilidad Trello:** Tarjeta actualizada con enlace al(los) PR(s) fusionados antes de mover a `Done`.
- [ ] **Freeze oficial:** Último commit mínimo **2 horas antes** del inicio general de sustentaciones.

---

## 5. Uso Responsable y Verificable de IA

- [ ] **Registro de IA:** Si la historia utilizó apoyo de herramientas de IA, queda documentada la herramienta utilizada y la validación humana realizada sobre el resultado.
- [ ] **Dominio del autor:** El integrante responsable comprende al 100% el código entregado y está en capacidad de explicarlo, modificarlo y sustentarlo individualmente.

---

## 6. Documentación Viva y Entorno (Revisión Pre-Merge)

- [ ] Si la historia introduce nuevas variables de entorno, migraciones de esquema por Tenant, contratos de API o reglas relevantes, se actualizan en el mismo PR el archivo `.env.example`, los scripts/migraciones correspondientes y las notas técnicas (`README` / Documento Técnico ES-EN).
- [ ] **Condición de Merge:** Toda actualización documental requerida **debe ser revisada antes de aprobar el Merge** del Pull Request.
