# Definition of Done (DoD) — Proyecto Arkad

`[FASE 1: PLANIFICACIÓN]`

> **Equipo:** Los Arkadianos *(provisional)*  
> **Propósito:** Criterios obligatorios de calidad, seguridad, pruebas y trazabilidad que toda Historia de Usuario, Enabler o Bug debe cumplir para considerarse **Terminada (`Done`)** en Trello y lista para fusionarse en GitHub.

---

## 1. Calidad de Código y Arquitectura

- [ ] **Tipado estricto y limpieza (`rules.md`):** Cero tipos `any` inseguros, cero `// TODO` o código incompleto, y validación explícita de entradas en las fronteras del sistema (DTOs / esquemas de validación).
  - *Regla de desbloqueo ágil:* Si un integrante encuentra un bloqueo técnico que impida cumplir temporalmente con un estándar sin frenar al resto, **no debe detener la implementación silenciosamente**; debe comunicarlo obligatoriamente en el siguiente **Daily Scrum** para que el equipo decida el paso viable a seguir.
- [ ] **Arquitectura obligatoria en Backend y Frontend:**
  - **Backend (NestJS):** Toda historia respeta estrictamente la **Layered Architecture** (`Controller/DTO` → `Service/Lógica de Negocio` → `Repository/ORM` → `Infraestructura/Integraciones`).
  - **Frontend (Next.js):** Toda historia respeta la separación modular de componentes, manejo de estados, validaciones de formulario y consumo desacoplado de APIs.
- [ ] **Manejo defensivo de errores:** Prohibido silenciar excepciones (`catch` vacíos); respuestas HTTP coherentes y logs estructurados sin exponer datos sensibles.

---

## 2. Seguridad Multi-Tenant y Gobernanza de Datos (Ley 1581 de 2012)

- [ ] **Aislamiento Multi-Tenant por esquema (Backend):** Todo endpoint, consulta y migración en PostgreSQL (Supabase + TypeORM) verifica que opera estrictamente dentro del **esquema del Tenant autenticado**, sin fugas de datos ni cruces entre esquemas. *(El Frontend nunca referencia ni manipula esquemas directamente).*
- [ ] **RBAC estricto:** Los permisos de `Super Admin SaaS`, `Tenant Admin` y `Empleado / Cajero` están validados en Backend (incluyendo las herramientas ejecutadas por el Agente de IA).
- [ ] **Cumplimiento Ley 1581 de 2012 (cuando aplique):**
  - Aviso de privacidad y registro de autorización previa verificados al tratar datos personales de clientes.
  - Minimización y anonimización de PII aplicada antes de enviar contexto a modelos LLM externos.
  - Preservación de integridad contable en flujos de supresión (anonimización en lugar de borrado destructivo de facturas/movimientos).

---

## 3. Pruebas y Validación Funcional

- [ ] **Pruebas unitarias completas (no mínimas):** Cobertura unitaria sólida sobre la lógica de negocio involucrada (cálculos de inventario, cuentas acreditadas/fiados, facturación/contabilidad, márgenes, límites de planes y aislamiento multi-tenant).
- [ ] **Validación End-to-End (E2E):** Flujo principal de la historia probado de extremo a extremo (Frontend + Backend + BD) sin errores en consola del navegador ni en los logs del servidor.
- [ ] **Prueba Responsive (UI):** Toda vista nueva o modificada verificada visualmente en tamaños **móvil** y **escritorio** sin desbordamientos ni bloqueos de usabilidad.

---

## 4. Control de Versiones (GitHub) y Tablero (Trello)

- [ ] **Flujo de ramas (Git Workflow):** `[PENDIENTE POR DEFINIR — completar antes de iniciar implementación en Fase 4]`.
- [ ] **Pull Requests y Code Review:**
  - Todo cambio entra mediante **Pull Request** en GitHub (prohibido push directo a la rama principal).
  - Cuenta con **mínimo 1 aprobación** y **máximo 5 revisiones/PRs** de pares según la criticidad del cambio.
  - La integración no rompe la compilación, las pruebas existentes ni el despliegue en la nube.
- [ ] **Trazabilidad en Trello:** El enlace del Pull Request fusionado queda adjunto en la tarjeta de Trello antes de moverla a `Done`.
- [ ] **Cierre oficial de entregas (Enunciado):** Respetar el congelamiento de commits mínimo **2 horas antes** del inicio del cronograma general de sustentaciones.

---

## 5. Uso Responsable y Verificable de IA

- [ ] **Registro de IA:** Si la historia utilizó apoyo de herramientas de IA, queda documentada la herramienta utilizada y la validación humana realizada sobre el resultado.
- [ ] **Dominio del autor:** El integrante responsable comprende al 100% el código entregado y está en capacidad de explicarlo, modificarlo y sustentarlo individualmente.

---

## 6. Documentación Viva y Entorno (Revisión Pre-Merge)

- [ ] Si la historia introduce nuevas variables de entorno, migraciones de esquema por Tenant, contratos de API o reglas relevantes, se actualizan en el mismo PR el archivo `.env.example`, los scripts/migraciones correspondientes y las notas técnicas (`README` / Documento Técnico ES-EN).
- [ ] **Condición de Merge:** Toda actualización documental requerida **debe ser revisada antes de aprobar el Merge** del Pull Request.
