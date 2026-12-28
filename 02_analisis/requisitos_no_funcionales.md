# Requisitos No Funcionales — Proyecto Arkad

`[FASE 2: ANÁLISIS DE REQUISITOS]`

> **Documento maestro asociado:** [SRS.md](./SRS.md) · **Estándar de calidad:** [DoD.md](../01_planificacion/DoD.md)  
> **Nota de madurez:** Las métricas numéricas marcadas como **`Baseline preliminar`** reflejan estimaciones de diseño que se validarán empíricamente durante las pruebas de Fase 5 antes de publicarse en el Pitch Técnico.

---

## 1. Restricción de Procesamiento en IA (`RNF-01`)

| Atributo | Especificación | Estado |
| --- | --- | --- |
| **`RNF-01` — Delegación Matemática y Lógica** | El componente de inteligencia artificial (LLM) tiene estrictamente prohibido realizar cálculos matemáticos o evaluaciones lógicas de negocio; cualquier operación de esta índole identificada en el flujo de IA debe invocarse y resolverse mediante las funciones del backend. | **Aprobado (Obligatorio)** |

---

## 2. Seguridad, Multi-Tenancy y Gobernanza (Ley 1581 de 2012)

| Atributo | Métrica / Control Verificable | Estado |
| --- | --- | --- |
| **Aislamiento Multi-tenant y por Sede** | 100% de endpoints y consultas validados por contexto de Tenant (`ADR-001`) y sede autorizada; pruebas automatizadas que verifiquen cero fuga de datos entre Tenants. | **Aprobado (Obligatorio)** |
| **Cifrado y Acceso (RBAC)** | Contraseñas hasheadas con `bcrypt`/`argon2`, JWT firmado, HTTPS en producción y validación estricta de roles internos en backend (incluidas tools del Agente IA). | **Aprobado (Obligatorio)** |
| **Ley 1581 de 2012 y Auditoría** | Aviso de privacidad visible, 100% de clientes acreditados con autorización auditable, flujos ARCO operados por `Tenant Admin` (anonimización no destructiva) y logs de operaciones críticas sin PII expuesta. | **Aprobado (Obligatorio)** |

---

## 3. Resiliencia, Tolerancia a Fallos y Respaldos

| Atributo | Métrica / Control Verificable | Estado |
| --- | --- | --- |
| **Degradación Elegante sin IA** | Manejo global de excepciones HTTP, timeouts/reintentos hacia la API LLM y operación del 100% de los flujos críticos desde la UI tradicional cuando el LLM falle (`RF-12`). | **Aprobado (Obligatorio)** |
| **Respaldos y Recuperación** | Backups/snapshots automáticos gestionados por Amazon RDS/Aurora (AWS) + scripts reproducibles de migraciones TypeORM (`synchronize: false`) y seed + exportación manual de datos del Tenant en CSV/JSON. | **Aprobado (Obligatorio)** |
| **Tiempo de recuperación (RTO)** | Restauración probada de respaldo en entorno controlado antes del cierre de entregas. | **Baseline preliminar** |

---

## 4. Rendimiento y Tiempo Real

| Atributo | Métrica / Control Verificable | Estado |
| --- | --- | --- |
| **Actualización en UI** | Actualización reactiva en cliente tras transacción HTTP (Flujo A): invalidación/refetch de datos de dashboard/stock tras cada mutación exitosa. Se descarta Supabase Realtime al migrar la infraestructura a AWS (Amplify + App Runner + RDS), sin añadir WebSockets por YAGNI. | **Definido en migración AWS (validar alcance E2E en `task-013` / `P8`)** |
| **Latencia Flujo A (Determinista)** | Consultas de inventario ≤ 500 ms; transacciones de venta/compra/abono ≤ 2 s en condiciones normales de red. | **Baseline preliminar (validar en Fase 5)** |
| **Latencia Flujo B (IA)** | Consultas simples ≤ 3 s; análisis de patrones ≤ 8 s (dependiente del proveedor LLM externo). | **Baseline preliminar (validar en Fase 5)** |

---

## 5. Usabilidad, Calidad de Código y Operaciones

| Atributo | Métrica / Control Verificable | Estado |
| --- | --- | --- |
| **Responsive y Accesibilidad** | Vistas verificadas en móvil (320px), tablet (768px) y escritorio (1440px) sin desbordamientos, con contraste mínimo ≥ 4.5:1 y navegación básica por teclado. | **Aprobado (Obligatorio)** |
| **Calidad de Código y Pruebas** | TypeScript `strict: true` sin `any`, arquitectura Layered + SOLID/DRY, cobertura unitaria obligatoria sobre lógica crítica de negocio, pruebas E2E sobre flujo principal y Code Review en PRs según [DoD.md](../01_planificacion/DoD.md). | **Aprobado (Obligatorio)** |
| **Despliegue y Rollback** | Despliegue en nube pública en AWS (frontend en AWS Amplify Hosting + backend NestJS en AWS App Runner + PostgreSQL en Amazon RDS/Aurora) y procedimiento documentado de rollback ante fallo en producción (*Redeploy* de revisión/imagen anterior en App Runner y de build anterior en Amplify, con migraciones reversibles y snapshot previo de RDS). | **Aprobado (Obligatorio)** |
