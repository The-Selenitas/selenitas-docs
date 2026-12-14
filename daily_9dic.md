PRIMERA REUNIÓN DE SCRUM (KICK-OFF & ELICITACIÓN)

**Proyecto:** CRM SaaS Nombre aun no definido

**Fecha:** [09/12/2026]

**Duración sugerida:** 15 minutos

**Facilitador:** Scrum Master (Sebastian)

---

## 1. FICHA DE CONTROL Y PARTICIPANTES (6 INTEGRANTES)

*(Adaptado de la sección 1.3 Personal Involucrado – IEEE 830)*

| Rol en Scrum | Nombre del Integrante | Especialidad / Perfil Técnico | Responsabilidad en el CRM SaaS |
| --- | --- | --- | --- |
| **Product Owner (PO)** - **Backend developer** | Saeb | Negocio / Producto | Visión del CRM, priorización de Product Backlog, definición de planes SaaS. | 
| **Scrum Master (SM)** | Sebastian | Gestión Ágil | Facilitación, eliminación de bloqueos, métricas y cumplimiento del marco Scrum. |
| **Developer 1 (Tech Lead / Arquitecto)** | Isaac | Backend / Cloud | Arquitectura Multi-tenant, seguridad de datos, infraestructura nube. |
| **Developer 2** | Laura | Backend / APIs | Módulos core (Leads, Clientes, Ventas), integraciones y pasarelas de pago. |
| **Developer 3** | Emanuel | Frontend / UI-UX | Interfaz web responsiva, dashboards, experiencia de usuario intuitiva. |
| **Developer 4 (QA / DevOps)** | Santiago | Calidad y Despliegue | Pruebas automatizadas, CI/CD, disponibilidad 24/7 y monitoreo. |

---

## 2. CONTEXTO Y VISIÓN DEL PRODUCTO (CRM SaaS)

*(Adaptado de las secciones 1.1 Propósito, 1.2 Alcance y 2.1 Perspectiva del Producto)*

* **Propósito del Sistema:** Desarrollar una plataforma web bajo modelo Software as a Service (SaaS) para la gestión integral de relaciones con clientes (embudos de venta, contactos, seguimiento comercial y reportes).
* **Alcance Inicial (MVP):**
* [x ] Registro de empresas (Tenants) y gestión de suscripciones.
* [ x] Gestión de usuarios y roles por empresa.
* [x ] Módulo de prospectos (Leads), clientes y oportunidades de venta.
* [x ] Panel de reportes y métricas básicas.
inventario si
facturacion y gestion de finanzas si


* **Tipos de Usuarios / Perfiles:** *(Sección 2.3)*


* **Super Administrador (Plataforma SaaS):** Gestiona suscripciones, facturación de clientes SaaS y soporte global.
* **Administrador de Empresa (Tenant Admin):** Configura su espacio de trabajo, gestiona su equipo comercial y permisos.
* **Ejecutivo Comercial / "Vendedor":** Registra prospectos, actualiza etapas de venta y agenda seguimientos.



---

## 3. ELICITACIÓN DE RECURSOS Y RESTRICCIONES TÉCNICAS

*(Adaptado de las secciones 2.4 Restricciones, 2.5 Dependencias y 3.1 Interfaces)*

### A. Recursos Tecnológicos y Entornos

* **Infraestructura Cloud:** AWS
* **Stack Tecnológico Definido:**
* *Frontend:* [next.js]
* *Backend:* [Nest.js]
* *Base de Datos:* [Ej. PostgreSQL - SupaBase - TypeOrm – Definir estrategia Multi-tenant: BD compartida con esquema aislado o por ID de Tenant]


* **Herramientas de Gestión y Repositorio:**
* *Tablero Scrum:* Trello
* *Control de Versiones:* Git
* *Comunicación:* Discord



### B. Recursos Humanos y Capacidad del Equipo

* **Duración de los Sprints:** [1 semana]
* **Disponibilidad horaria del equipo:** [ 4 horas efectivas/día por desarrollador]
* **Restricciones / Dependencias externas:** [Ej. API de correo electrónico, pasarela de pagos Stripe/PayPal,
definida cumplimiento de leyes de protección de datos].



### * Definir el **Objetivo del Sprint 1 (Sprint Goal)**.
- definir reglas para commit, definir arquitectura del proyecto, Terminar la fase de analisis de requisitos
terminar el documento ERS, 
---

## 4. ELICITACIÓN INICIAL DE REQUISITOS (PRODUCT BACKLOG SEMILLA)

*(Adaptado de la sección 3.2 Requisitos Funcionales y 3.3 Requisitos No Funcionales)*

### Requisitos Funcionales Clave (Épicas Iniciales)

| ID | Módulo / Épica | Descripción de la Necesidad | Prioridad |
| --- | --- | --- | --- |
| **RF-01** | Autenticación y Multi-tenancy | Registro de organizaciones, inicio de sesión seguro y aislamiento de datos por empresa. | Alta |
| **RF-02** | Gestión de Contactos y Empresas | Crear, consultar, editar y clasificar clientes y prospectos. | Alta |
| **RF-03** | Pipeline de Ventas (Embudo) | Tablero visual para mover oportunidades entre etapas (Nuevo, Contactado, Propuesta, Cerrado). | Alta |
| **RF-04** | Gestión de Actividades | Registro de llamadas, correos, reuniones y tareas asociadas a un cliente. | Media |
| **RF-05** | Reportes y Analítica | Visualización de ventas cerradas, tasa de conversión y rendimiento por vendedor. | Media |
| **RF-06** | Suscripciones SaaS | Gestión de planes (Free, Pro, Enterprise) y límites de usuarios por plan. | Baja (Post-MVP) |

### Requisitos No Funcionales Críticos (Atributos de Calidad SaaS)

* **Seguridad:** Cifrado de contraseñas y datos sensibles, aislamiento estricto entre clientes (tenants) y control de acceso basado en roles (RBAC).
* **Disponibilidad:** Operación continua 24/7 con esquema de respaldo automático y tolerancia a fallos.
* **Rendimiento:** Consultas y actualizaciones simultáneas en tiempo real sin degradación del tiempo de respuesta.
* **Usabilidad e Interfaz:** Interfaz intuitiva, responsiva (accesible desde navegadores web modernos) y con guías de ayuda integradas.

---

---

# 🎯 ACCIONES A LLEVAR A CABO EN ESTA PRIMERA REUNIÓN

Para que la sesión sea productiva y el equipo salga listo para trabajar, ejecuta estas **6 acciones clave** en orden:

1. **Alinear la Visión del Producto (20 min) – *Lidera: Product Owner***
* Explicar el problema que resuelve el CRM SaaS, quién es el cliente ideal y cuál es el objetivo del **Producto Mínimo Viable (MVP)**.


2. **Validar Roles y Acuerdos de Trabajo / Working Agreements (15 min) – *Lidera: Scrum Master***
* Confirmar las responsabilidades de los 6 integrantes.
* Definir horarios de *Daily Scrum*, canales de comunicación, reglas de *Code Review* y la **Definición de Terminado (Definition of Done - DoD)**.


3. **Realizar la Elicitación de Recursos y Arquitectura Base (25 min) – *Lidera: Tech Lead / Developers***
* Confirmar qué herramientas, licencias, servidores o APIs de terceros se necesitan adquirir o configurar de inmediato.
* Definir cómo se manejará la arquitectura **multi-tenant** (clave en todo SaaS) para evitar retrabajos futuros.


4. **Co-crear las Épicas e Historias de Usuario Iniciales (30 min) – *Todo el equipo***
* Transformar los requisitos funcionales (RF-01 a RF-06) en historias de usuario en el tablero (Jira/Trello).
* Identificar riesgos técnicos o dependencias bloqueantes.


5. **Estimar y Priorizar el Primer Sprint (20 min) – *Todo el equipo***
* Aplicar *Planning Poker* sobre las historias de mayor prioridad (usualmente Autenticación, Registro de Tenant y CRUD básico de Contactos).
* Definir el **Objetivo del Sprint 1 (Sprint Goal)**.


6. **Asignar Tareas de Arranque / Sprint 0 (10 min) – *Lidera: Scrum Master***
* Configurar repositorios Git, entornos de desarrollo/pruebas, pipeline básico de despliegue y accesos a herramientas antes de escribir la primera línea de código funcional.