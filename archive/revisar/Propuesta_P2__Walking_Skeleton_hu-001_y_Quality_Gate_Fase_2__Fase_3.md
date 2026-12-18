# Propuesta P2 – Walking Skeleton (hu-001) y Quality Gate Fase 2 → Fase 3

Dec 16, 2026 · @Laura

## Resumen

Propongo que la `hu-001` (registro de empresa por el Super Admin) sea el Walking Skeleton del Sprint 1, con 3 criterios de aceptación, y que aprobemos juntos el Quality Gate de `SRS.md §4` una vez se corrijan 3 inconsistencias en la documentación.

**Lo que te pido, Sebastian:**

1. Revisar el alcance y los criterios de `hu-001` (secciones 2 y 3).
2. Corregir las 3 inconsistencias de la sección 4 en `selenitas-docs`.
3. Aprobar conmigo el Quality Gate, porque `SRS.md §4` exige la aprobación del PO **y** del SM (sección 5).

## Walking Skeleton: `hu-001`

Se confirma `EP-01` / `PB-01` (`hu-001`) como primer corte vertical: una sola historia sencilla que atraviesa frontend, backend, base de datos y despliegue.

**Historia:** Como `Super Admin SaaS`, quiero registrar un nuevo Tenant con su cuenta madre (`Tenant Admin`) para habilitar su espacio aislado.

**Flujo del esqueleto:**

1. El Super Admin llena el formulario “Registrar empresa” (Next.js).
2. El frontend envía `POST /api/tenants` al backend (NestJS).
3. El backend valida los datos y guarda la empresa y su Tenant Admin en PostgreSQL (Supabase).
4. La pantalla confirma “Empresa creada”.

**Dependencias (mismo Sprint 1):**

- El Super Admin inicial se crea con un *seed* junto con la primera migración TypeORM.
- Login mínimo del Super Admin (versión básica de `hu-017`), necesario para proteger el endpoint.
- `en-001` (repo compilando y CI básico) y `task-001` (`ADR-001`, P1).

**Fuera del Walking Skeleton:** sedes y cupo (`hu-002`), motivo visual (`hu-004`), cambios de estado de la suscripción y checkout (`hu-003`), roles configurables (`hu-018`) y autorregistro de empresas.

**Infraestructura mínima (Just-in-Time):** repo compilando, CI con lint, build y pruebas, Supabase de desarrollo con la primera migración y EC2 de la aplicación. La EC2 de IA, semantic-release y el resto quedan para sprints siguientes.

## Criterios de aceptación de `hu-001`

| # | Dado | Cuando | Entonces |
| --- | --- | --- | --- |
| 1 | Un Super Admin autenticado | Registra una empresa con nombre, NIT, correo y los datos de su Tenant Admin | Se guardan la empresa (estado `trial`) y su cuenta Tenant Admin, y la pantalla confirma la creación |
| 2 | Un NIT o correo ya registrado | Se intenta crear la empresa | Se rechaza con `409` y un mensaje claro, sin guardar la empresa ni el usuario |
| 3 | Un usuario que no es Super Admin | Intenta registrar una empresa | Se rechaza con `403` |

**Nota para el equipo técnico:** en el repo actual `POST /tenants` y `POST /auth/register` son públicos. El criterio 3 obliga a protegerlos.

## Quality Gate `SRS.md §4`: correcciones antes de aprobar

La primera casilla del gate exige que `SRS.md`, `requisitos_funcionales.md` y `requisitos_no_funcionales.md` sean consistentes entre sí. Encontré 3 puntos que lo impiden:

| # | Documento y sección | Dice hoy | Propuesta |
| --- | --- | --- | --- |
| 1 | `SRS.md` §2.1 y `requisitos_no_funcionales.md` (Despliegue y Rollback) | “1 EC2 de producción” | 2 EC2: una para la aplicación y otra para el servicio de IA, según lo acordado por el equipo |
| 2 | `Product_backlog.md` `hu-003` frente a `RF-02` | `hu-003` usa el estado `pendiente`, que `RF-02` no define | Definir en `RF-02` los estados de la suscripción (por ejemplo `trial`, `pendiente`, `activo`, `vencido`) y usar los mismos en `hu-003` |
| 3 | `Product_backlog.md` `hu-007` frente al repo base | El backlog usa `branch_id` y el repo usa `locations` / `maxLocations` para las sedes | Elegir un solo término en inglés para “sede” y usarlo en documentación y código |

## Registro de aprobación

Cuando las 3 correcciones estén aplicadas, marcamos juntos las casillas de `SRS.md §4`:

- [ ] `SRS.md`, `requisitos_funcionales.md` y `requisitos_no_funcionales.md` consistentes entre sí.
- [ ] `RF-01`–`RF-16` y `RNF-01` aprobados por Product Owner y Scrum Master.
- [ ] Alcance y criterios de aceptación de `hu-001` (Walking Skeleton) aprobados.

| Rol | Nombre | Fecha | Aprobado |
| --- | --- | --- | --- |
| Product Owner | Laura Neira |  |  |
| Scrum Master | Sebastián |  |  |

Con este gate aprobado y `task-001` (`ADR-001`) cerrado, el equipo pasa a Fase 3.
