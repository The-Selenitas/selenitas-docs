# 🚀 Kick-off & Daily Scrum #1 — CRM SaaS para Comercios Locales

> **Enfoque Scrum Master:** Cero burocracia documental. Esta plantilla es una herramienta de **ejecución, desbloqueo y entrega de código real** (MVP funcional de extremo a extremo).

## 📋 Datos de la Sesión

* **Producto:** CRM SaaS Operativo (Panaderías, Licoreras, Tiendas de barrio/PYMEs).

* **Propósito del MVP:** Ahorrar tiempo operativo a empleados y administradores mediante lógica de negocio real (más allá de un CRUD básico).

* **Fecha:** Miércoles, 9 de diciembre de 2026

* **Timebox:** 15 min (Daily corta) / 45–60 min (Alineación profunda de tarde: `2:30 PM – 3:45 PM`).

* **Herramienta de Seguimiento & Repo:** GitLab (Issues, Merge Requests y tablero Kanban).

* **Estado del Entorno (Hoy):**

  * *Mañana:* Cierre de taller Snowflake + elicitación de recursos del trabajo actual.

  * *Tarde:* Definición de roles, enfoque del MVP, práctica Python (HackerRank) y Webhooks.

## 🎯 1. Definición de Roles y Propiedad Técnica (Solo Sesión #1)

*En la reunión profunda de la tarde (`2:30 PM`), cada integrante asume propiedad directa sobre un flujo entregable (no solo "tareas sueltas"):*

| Integrante | Rol / Enfoque Técnico | Responsabilidad en el MVP | Evidencia en GitLab | 
| ----- | ----- | ----- | ----- | 
| `@dev1` | **Scrum Master / Backend & Webhooks** | Desbloqueo, arquitectura core, lógica de negocio e integraciones (Webhooks). | Commits + MR aprobados | 
| `@dev2` | **Frontend & UX Operativa** | Flujo rápido para empleados/admin (cero fricción en caja/mostrador). | Commits + MR aprobados | 
| `@dev3` | **Datos, Reglas de Negocio & QA** | Modelado, validaciones, pruebas de flujo E2E y despliegue. | Commits + MR aprobados | 

## 🧠 2. Alineación del MVP (Calidad > Cantidad)

*Para cumplir los criterios de evaluación, hoy cerramos **un solo flujo de extremo a extremo** con lógica de negocio clara (ej. alerta inteligente de reposición + fidelización automática de clientes frecuentes o cierre de turno automatizado).*

* **Problema concreto a resolver en el negocio:** `[Ej: Pérdida de tiempo en cuadre de inventario/fiados y falta de seguimiento a clientes recurrentes]`

* **Lógica de negocio diferencial (No-CRUD):** `[Ej: Cálculo automático de rotación, alertas por Webhook al llegar a stock crítico o segmentación automática de clientes]`

* **Criterio de Terminado (DoD) para cada Issue:**

  * \[ \] Código funcionando en rama `feature/nombre-issue`.

  * \[ \] Sin errores en consola ni fallos de validación.

  * \[ \] Merge Request (MR) revisado y fusionado a `develop`/`main`.

  * \[ \] Uso de IA verificado y comprendido por el autor.

## ⚡ 3. Formato de Daily Scrum (15 Minutos Máximo — Ejecución Diaria)

*Estilo **GitLab Community Edition**: orientado a Issues activos, Merge Requests pendientes y desbloqueos inmediatos.*

### 🔄 Ronda Rápida por Integrante

*(Copiar este bloque por cada miembro del equipo)*

#### 👤 `@usuario`

1. **¿Qué entregué ayer / desde el último corte?** *(Enlazar Issue o MR de GitLab)*

   * Ej: `#12` Configuración base del repositorio y modelo inicial.

2. **¿Qué voy a implementar hoy para acercar el MVP?**

   * Ej: `#15` Endpoint de webhook para notificación de stock bajo / cierre de caja.

3. **¿Tengo algún bloqueo técnico o de definición?**

   * Ej: *Ninguno* / *Necesito definir los campos exactos de elicitación antes de las 1:30 PM.*

## 🚧 4. Tablero de Bloqueos e Impedimentos (Acción Inmediata)

*El Scrum Master resuelve o asigna dueño antes de cerrar la llamada:*

| ID / Issue | Bloqueo Detectado | Impacto en el MVP | Responsable | Hora Límite Resolución | 
| ----- | ----- | ----- | ----- | ----- | 
| `#01` | Falta recuperar datos de elicitación de recursos antes de cerrar proyecto actual | Alto (define entidades base) | `@dev1` | Hoy `1:30 PM` | 
| `#02` | Definir roles exactos y alcance único del MVP | Crítico (evita retrabajo) | Todo el equipo | Hoy `3:45 PM` | 

## 🤖 5. Bitácora Breve de Uso Responsable de IA (Requisito Obligatorio)

*Registro ligero para sustentar el uso verificable de IA sin frenar el desarrollo:*

* **Herramienta usada hoy:** `[Ej: Gemini / Copilot]`

* **Para qué se usó:** `[Ej: Generar estructura base de payload para Webhook / optimizar consulta]`

* **Validación humana realizada:** `[Ej: Probado localmente con datos reales y ajustado manejo de errores HTTP]`