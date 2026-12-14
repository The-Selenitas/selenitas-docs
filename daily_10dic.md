# 📋 Guía de Daily & Alineación Crítica — Proyecto Arkad (Jueves 10 de Dic, 2026)

> **Facilitador:** Sebastian (Scrum Master & AI Specialist)  
> **Meta del Daily de Hoy:** Resolver todas las incongruencias detectadas entre los borradores iniciales y cerrar las decisiones bloqueantes **antes de que termine la Semana 1 (mañana viernes 11 de dic)**.  
> **Regla de Oro del Enunciado:** *"Un MVP bien construido y sustentado es preferible a una solución extensa, incompleta o difícil de explicar."*

---

## 🧭 0. Datos Administrativos a Cerrar Hoy (5 min)

- [ ] **Nombre oficial del grupo:**  
- [ ] **Verificación de reglas del Enunciado (6 integrantes):**
  - [x] Mínimo 5 / máximo 6 integrantes (6 confirmados).
  - [x] Máximo 4 de la misma ruta/clan (confirmado).
  - [x] Cero relaciones afectivas dentro del equipo (confirmado).
  - [ ] Confirmar que los 6 pertenecen a la **misma jornada**.
- [ ] **Fuentes únicas de trabajo (unificadas):**
  - **Tablero Scrum:** Trello (descartar menciones a GitLab Boards).
  - **Repositorio:** GitHub (descartar menciones a GitLab).
  - **Comunicación:** Discord.
  - **Equipo flexible (6 Full-Stack):** 3 enfoque Front, 2 enfoque Back, 1 enfoque AI/SM (todos con commits trazables en GitHub y conocimiento completo de la solución).

---

## ⚠️ 1. Matriz de Incongruencias a Resolver Hoy

| # | Incongruencia detectada | Qué decía el borrador (`scrum_1.md` / `plantilla`) | Qué definió el SM ahora | Decisión exacta a cerrar hoy en el Daily |
| --- | --- | --- | --- | --- |
| **1** | **Identidad y Dominio del Producto** | `scrum_1.md` describe un CRM B2B corporativo (leads, embudo, ejecutivos de venta). | Nicho real: **tiendas de barrio, panaderías, licoreras, estaderos, pequeños negocios**. | Redefinir Arkad como **Plataforma SaaS Operativa y de Cuentas Acreditadas (Fiados) + Inventario + Ventas + Asistente IA para PYMEs locales**. |
| **2** | **Alcance del MVP vs. Tiempo** | `scrum_1.md` mezcla CRM + Suscripciones + Inventario + Facturación/Finanzas; se espera >80% del MVP. | Se busca incluir dashboard personalizable por empresa, inventario, compras, pagos, cuentas de clientes y asistente IA. | Acotar el **flujo E2E obligatorio** (lo que sí o sí funciona desplegado) vs. lo que queda como extensión si sobra tiempo. **No prometer ERP/Facturación electrónica DIAN.** |
| **3** | **Super Admin y Suscripciones** | `scrum_1.md` marca `[x]` en suscripciones y Super Admin, pero RF-06 dice *Post-MVP*. | Entra **Dashboard personalizable para cada empresa** en el MVP. | Confirmar si **Super Admin / planes SaaS salen del MVP** (onboarding directo de empresa + `Tenant Admin` + `Empleado` + vista de `Cliente`). |
| **4** | **Lógica de Negocio Real (No-CRUD)** | Los RF actuales parecen CRUD básicos con estados. | Pendiente por definir adecuadamente. | Elegir hoy 2–3 reglas de negocio reales (ver **Sección 2**). |
| **5** | **IA + Ley 1581 de 2012 + Offline** | Sin definición de IA ni de Ley 1581 en `scrum_1.md`; `important.md` exige Ley 1581 y privacidad. | Asistente IA conectado a la cuenta del admin; viabilidad pendiente por Ley 1581 y dependencia de red. | Acordar arquitectura de **Tool Calling + minimización de PII + fallback sin IA** (ver **Sección 3**). |
| **6** | **Multi-tenancy y Arquitectura Backend** | `scrum_1.md` las deja abiertas; Enunciado obliga Clean, Hexagonal o Layered y BD en 3FN. | El SM necesita definirlas hoy con los 2 Backends y los 3 Fronts. | Votar hoy entre las opciones técnicas recomendadas (ver **Sección 4**). |
| **7** | **RNF de Plantilla Irrealistas** | Promete "24/7 con tolerancia a fallos, respaldo automático y tiempo real" sin definir cómo. | El SM pide aterrizarlos a métricas honestas y verificables. | Definir métricas reales y demostrables (ver **Sección 5**). |
| **8** | **Cierre de Semana 1 (Mañana Viernes)** | El Sprint 1 tenía solo documentación y reglas. | Semana 1 termina **mañana viernes 11 de dic**; falta DoD y flujo de ramas. | Definir cronograma de cierre de hoy jueves y mañana viernes (ver **Sección 6**). |

---

## ⚙️ 2. Definición de Lógica de Negocio Real (No-CRUD) — A Decidir Hoy

Para cumplir con la regla del Enunciado (*"No podrá limitarse exclusivamente a operaciones CRUD básicas"*) y demostrar **ahorro de horas de trabajo** (`important.md`):

- [ ] **Regla 1 — Motor de Cuentas Acreditadas (Fiados / Cartera):**
  - Límite de crédito por cliente configurable por el negocio.
  - Cálculo automático de saldo actual, abonos, antigüedad de deuda y alerta cuando un cliente alcanza el umbral (ej. >80% del cupo) o entra en mora.
  - Vista/consulta segura para que el **cliente final** revise su cuenta acreditada y movimientos (sin poder editarlos).
- [ ] **Regla 2 — Inventario + Ventas/Pagos Integrados:**
  - Al registrar una venta (contado o acreditada), el sistema descuenta automáticamente del inventario, valida stock disponible (evita stock negativo) y recalcula utilidad/caja del día.
  - Alerta automática de stock mínimo (productos por agotarse).
- [ ] **Regla 3 — Indicador de Valor / Ahorro Operativo:**
  - Registro o cálculo claro de cuántas operaciones/consultas resolvió el Asistente IA o el cuadre automático frente a procesos manuales en libreta.

> **Pregunta para el equipo:** *¿Estas 3 reglas cubren el núcleo real de Arkad o ajustamos alguna para que el flujo sea 100% demostrable en 2 semanas?*

---

## 🤖 3. Viabilidad de IA, Privacidad y Ley 1581 de 2012 — A Decidir Hoy

### Tensión a resolver
Si el Asistente IA usa una API externa en la nube (OpenAI / Gemini / Groq / etc.), enviar nombres reales, cédulas o teléfonos de clientes a terceros **sin control** choca con la **Ley 1581 de 2012** y si la API falla, el negocio no puede quedar paralizado.

### Propuesta técnica para aprobar en el Daily
1. **Patrón de Privacidad (Zero-PII al LLM):**
   - El Asistente IA usa **Function / Tool Calling** sobre servicios internos del Backend autenticados por `tenant_id` y rol del usuario.
   - Siempre que sea posible, enviar al modelo **IDs internos, montos, productos y fechas** (no cédulas, teléfonos ni correos); la aplicación resuelve los datos completos de forma local antes de mostrarlos en pantalla.
   - Si el usuario escribe un nombre en el prompt, documentar explícitamente el aviso de tratamiento y política de privacidad en la autorización del Tenant.
2. **Cumplimiento Ley 1581 de 2012 (Mínimo Viable Demostrable):**
   - **Roles claros:** El negocio (Tenant) es el *Responsable* del tratamiento; Arkad es el *Encargado*.
   - **Autorización previa:** Registro obligatorio de aceptación de tratamiento de datos (fecha, canal/origen) al dar de alta a un cliente con cuenta acreditada.
   - **Derechos ARCO (Consulta, Actualización, Supresión):** Flujo funcional para que un cliente consulte/rectifique sus datos y pueda solicitar **supresión/anonimización** (anonimizar datos personales conservando integridad contable de ventas históricas).
3. **Resiliencia / Fallback si falla la IA:**
   - Un modelo local pesado no es viable en el despliegue cloud estándar de este proyecto; por tanto, **todas las acciones críticas** (registrar venta, abono, compra, inventario, consultar cuenta) **deben funcionar 100% desde la interfaz tradicional aunque la API de IA falle o no responda**.

- [ ] **Decisión hoy:** ¿Qué proveedor/modelo de API IA usaremos (considerando costo, latencia y límites de capa gratuita) y quién configura la API key y el módulo de Tool Calling?

---

## 🏗️ 4. Decisiones Técnicas Pendientes ("No lo sé") — Votar Hoy

### A. Estrategia Multi-tenant (PostgreSQL / Supabase)
| Opción | Cómo funciona | Ventaja en 3 semanas | Riesgo |
| --- | --- | --- | --- |
| **1. BD compartida + `tenant_id` + RLS / Guard (RECOMENDADA)** | Todas las tablas multi-tenant llevan `tenant_id` obligatorio; se valida en guard/middleware de NestJS + políticas RLS en PostgreSQL. | Rápida de migrar, fácil de mantener en 3FN, un solo despliegue. | Si se omite filtro o RLS en una consulta manual, podría haber fuga de datos. *(Mitigación: pruebas de aislamiento obligatorias).* |
| **2. Esquema por Tenant** | Cada empresa tiene su propio schema en Postgres. | Aislamiento lógico fuerte. | Complejidad alta en migraciones dinámicas con TypeORM/Prisma en 2 semanas. |

- [ ] **Votación del equipo:** ¿Confirmamos **Opción 1 (BD compartida + `tenant_id` + validación estricta en servicio/RLS)**?

### B. Arquitectura Backend Obligatoria (Requisito del Enunciado)
El Enunciado exige elegir una de estas tres en NestJS:
1. **Layered Architecture (Arquitectura en Capas) — RECOMENDADA para 3 semanas:**
   - Capas claras: *Presentación (Controllers/DTOs)* → *Lógica de Negocio (Services/Use Cases)* → *Acceso a Datos (Repositories/ORM)* → *Infraestructura/Integraciones (IA, Supabase)*.
   - **Por qué conviene:** Todos los 6 integrantes (incluyendo Front y AI) la entienden rápido y la pueden defender en la evaluación individual sin boilerplate excesivo.
2. **Hexagonal (Ports & Adapters) o Clean Architecture:**
   - **Por qué elegirla solo si los 2 Backends ya la dominan:** Excelente desacoplamiento de dominio e infraestructura, pero duplica interfaces/mappers si el equipo no tiene experiencia previa.

- [ ] **Votación del equipo:** ¿Elegimos **Layered Architecture** o **Hexagonal / Clean Architecture**?

### C. Plataforma de Despliegue (Cloud Pública)
- [ ] Confirmar si el equipo tiene cuenta **AWS** activa y dominio/experiencia para desplegar Next.js + NestJS en <1 día la próxima semana, o si combinan **Vercel (Frontend Next.js) + AWS/Render/Railway (Backend NestJS) + Supabase (PostgreSQL)** para eliminar bloqueos de infraestructura.

---

## 📊 5. Aterrizaje de Requisitos No Funcionales (Métricas Honestas)

Reemplazar frases genéricas de plantilla por compromisos **que sí puedan probar y demostrar en el Pitch Técnico**:

| Atributo | Texto anterior (riesgoso) | Métrica honesta propuesta para Arkad (verificar hoy) |
| --- | --- | --- |
| **Respaldo** | "Esquema de respaldo automático 24/7" | Backups automáticos gestionados por el proveedor de BD (Supabase/RDS) + script reproducible de migración/seed y exportación manual de reporte/datos del Tenant en CSV/JSON. |
| **Tolerancia a fallos** | "Tolerancia a fallos 24/7" | Manejo global de excepciones HTTP (sin caídas del servidor por errores de entrada), timeouts y reintentos en llamadas a la API de IA, y degradación elegante (el POS/cuentas funciona aunque caiga la IA). |
| **Tiempo real** | "Actualizaciones simultáneas en tiempo real" | Definir hoy: **Opción A:** Supabase Realtime / WebSockets para actualizar dashboard/stock al instante; **Opción B:** Actualización reactiva en cliente tras cada transacción (sin prometer WebSockets si no se implementan). |
| **Seguridad y Gobernanza** | "Cifrado y aislamiento estricto" | Contraseñas hasheadas (bcrypt/argon2), JWT + RBAC, HTTPS en producción, aislamiento por `tenant_id` probado con tests, y trazabilidad de autorización Ley 1581. |

---

## 🔀 6. Flujo Git, DoD y Meta de Cierre de Semana 1 (Hoy Jueves -> Mañana Viernes)

### Flujo de Ramas a Aprobar (alineado a `rules.md` + Enunciado)
- Rama principal estable: `main` (protegida, prohibido push directo).
- Opcional si prefieren GitFlow clásico: `develop` como integración y `main` solo para producción desplegada. *(Decidir hoy: Trunk-Based desde `main` o `develop` + `main`).*
- Ramas cortas por tarea: `feat/<nombre>`, `fix/<nombre>`, `docs/<nombre>`, `test/<nombre>`, `chore/<nombre>`.
- **Conventional Commits obligatorios:** `<tipo>(<alcance>): <descripción imperativa>` (ej. `feat(credit): calcular saldo y limite de cuenta acreditada`).
- **Pull Requests:** Todo cambio entra por PR con mínimo **1 aprobación de par** antes de fusionar.
- **Regla crítica de entrega:** Último commit mínimo **2 horas antes** de iniciar las sustentaciones (-20 pts si se incumple).

### Definition of Done (DoD) Propuesta para Cada Tarjeta de Trello
- [ ] Código implementado con tipado estricto (sin `any` ni `// TODO`).
- [ ] Validación de entradas y manejo explícito de errores.
- [ ] Aislamiento multi-tenant (`tenant_id`) verificado en endpoints/consultas afectadas.
- [ ] Pruebas unitarias o validación funcional E2E ejecutada sin errores en consola.
- [ ] Pull Request revisado y fusionado en GitHub.
- [ ] Uso de IA registrado en la bitácora y comprendido 100% por el autor.

### Plan de Choque: Hoy Jueves 10 -> Cierre de Semana 1 (Mañana Viernes 11)
1. **Hoy Jueves (después del Daily):**
   - Cerrar **Fase 1 (Planificación)**: aprobar alcance exacto de Arkad, reglas, DoD y flujo de ramas.
   - Ejecutar **Fase 2 (Análisis de Requisitos)**: redactar RF, RNF honestos, reglas Ley 1581, Historias de Usuario en Trello y criterios de aceptación.
2. **Mañana Viernes (Cierre de Semana 1):**
   - Ejecutar **Fase 3 (Diseño)**: aprobar Arquitectura Backend, Modelo de Datos 3FN (incluyendo tablas de `tenant`, `clientes/cuentas`, `productos/inventario`, `ventas/pagos`, `consentimientos_1581`), contratos de API y **Mockups en Figma/Miro/Draw.io**.
   - **Sprint 0 listo:** Repo GitHub creado, ramas protegidas, proyecto base Next.js + NestJS inicializado y conectado a BD de desarrollo para arrancar Semana 2 escribiendo código funcional desde el lunes a primera hora.
