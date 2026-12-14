# Requisitos No Funcionales - Proyecto Arkad

## Visión General
Este documento define los requisitos no funcionales (RNF) para el proyecto Arkad, una plataforma SaaS multi-tenant para micro-PYMEs. Los RNF han sido "aterrizados" a métricas honestas y verificables que pueden demostrarse en el Pitch Técnico.

---

## 1. Respaldo y Recuperación (Backup)

| Atributo | Texto anterior (riesgoso) | Métrica honesta propuesta para Arkad | Estado |
|----------|-------------------------|--------------------------------------|---------|
| **Respaldo** | "Esquema de respaldo automático 24/7" | Backups automáticos gestionados por el proveedor de BD (Supabase/RDS) + script reproducible de migración/seed y exportación manual de reporte/datos del Tenant en CSV/JSON. | Por definir |
| **Tiempo de recuperación** | No especificado | Tiempo máximo de 4 horas para recuperación ante fallo crítico de BD, probado mediante restauración de backup en entorno de staging. | Por definir |

---

## 2. Tolerancia a Fallos

| Atributo | Texto anterior (riesgoso) | Métrica honesta propuesta para Arkad | Estado |
|----------|-------------------------|--------------------------------------|---------|
| **Tolerancia a fallos** | "Tolerancia a fallos 24/7" | Manejo global de excepciones HTTP (sin caídas del servidor por errores de entrada), timeouts y reintentos en llamadas a la API de IA, y degradación elegante (el POS/cuentas funciona aunque caiga la IA). | Por definir |
| **Degradación controlada** | No especificado | Si la API de IA falla, el sistema sigue operativa al 100% con funcionalidad tradicional (ventas, inventario, cuentas fiadas) con indicador visual de "IA no disponible". | Por definir |

---

## 3. Tiempo Real

| Atributo | Texto anterior (riesgoso) | Métrica honesta propuesta para Arkad | Estado |
|----------|-------------------------|--------------------------------------|---------|
| **Tiempo real** | "Actualizaciones simultáneas en tiempo real" | **Opción A:** Supabase Realtime / WebSockets para actualizar dashboard/stock al instante (máximo 5 segundos de latencia).<br>**Opción B:** Actualización reactiva en cliente tras cada transacción (refresh de lista después de guardar registro).<br>*(Definir hoy: Opción A o B)* | Por definir |
| **Latencia de transacción** | No especificado | Tiempo máximo de 2 segundos para completar una operación de venta/financiera desde el Frontend hasta la persistencia en BD. | Por definir |

---

## 4. Seguridad y Gobernanza

| Atributo | Texto anterior (riesgoso) | Métrica honesta propuesta para Arkad | Estado |
|----------|-------------------------|--------------------------------------|---------|
| **Cifrado** | "Cifrado y aislamiento estricto" | Contraseñas hasheadas con bcrypt/argon2, JWT con firma HMAC-256, HTTPS obligatorio en producción, aislamiento por `tenant_id` probado con tests de aislamiento, y trazabilidad de autorización Ley 1581. | Por definir |
| **Gobernanza de datos** | No especificado | 100% de clientes acreditados tienen registro de autorización de tratamiento de datos en el sistema; flujos ARCO completos (consulta/actualización/supresión) probados en entorno de testing. | Por definir |

---

## 5. Rendimiento y Escalabilidad

| Atributo | Texto anterior (riesgoso) | Métrica honesta propuesta para Arkad | Estado |
|----------|-------------------------|--------------------------------------|---------|
| **Latencia de consulta** | "Consultas simultáneas en tiempo real sin degradación" | Tiempo máximo de 500ms para consultas de listado de productos/inventario con un tenant único.<br>Tiempo máximo de 2s para consultas complejas de resumen financiero. | Por definir |
| **Concurrentidad** | No especificado | Soportar hasta 50 usuarios concurrentes por tenant con tiempo de respuesta dentro de los límites definidos. | Por definir |

---

## 6. Usabilidad e Interfaz

| Atributo | Texto anterior (riesgoso) | Métrica honesta propuesta para Arkad | Estado |
|----------|-------------------------|--------------------------------------|---------|
| **Responsive** | "Interfaz intuitiva, responsiva" | UI verificada en 3 tamaños de breakpoint: móvil (320px), tablet (768px), escritorio (1440px). Sin desbordamientos, bloques de usabilidad o elementos fuera de vista en ninguno de los breakpoints. | Por definir |
| **Accesibilidad básica** | No especificado | Contraste mínimo 4.5:1 para texto normal, tamaño de fuente configurable, navegación por teclado disponible en todas las vistas. | Por definir |

---

## 7. Disponibilidad

| Atributo | Texto anterior (riesgoso) | Métrica honesta propuesta para Arkad | Estado |
|----------|-------------------------|--------------------------------------|---------|
| **Disponibilidad** | "Operación continua 24/7" | 99.5% de disponibilidad mensual calculada como: (tiempo total - tiempo de inactividad planificada/imprevista) / tiempo total. Monitoreo activo de endpoints y alertas de caída. | Por definir |
| **Horas de operación** | No especificado | Sistema disponible lunes a viernes 8:00-20:00 y sábados 9:00-14:00 (horas de operación comercial). Períodos de mantenimiento dominicales previo aviso. | Por definir |

---

## 8. Performance de IA

| Atributo | Texto anterior (riesgoso) | Métrica honesta propuesta para Arkad | Estado |
|----------|-------------------------|--------------------------------------|---------|
| **Latencia de respuesta IA** | No especificado | Tiempo máximo de 3 segundos para respuesta del Agente de IA a consultas simples (stock, deudas).<br>Tiempo máximo de 8 segundos para análisis analítico complejo. | Por definir |
| **Cobertura de fallback** | No especificado | 100% de acciones críticas funcionales sin IA (modo determinista). Porcentaje de cobertura de casos de prueba para fallback: mínimo 80%. | Por definir |

---

## 9. Cumplimiento Legal

| Atributo | Texto anterior (riesgoso) | Métrica honesta propuesta para Arkad | Estado |
|----------|-------------------------|--------------------------------------|---------|
| **Ley 1581 de 2012** | No especificado | 100% de flujos ARCO implementados y probados. <br>100% de clientes acreditados tienen registro de autorización de tratamiento.<br>Aviso de privacidad visible en todas las vistas donde se capturan datos personales. | Por definir |
| **Auditoría** | No especificado | Cada operación crítica (venta, abono, consulta de datos, solicitud ARCO) queda registrada en log auditoría con timestamp, usuario (rol/tenant) y operación realizada. Logs retener mínimo 1 año. | Por definir |

---

## 10. Calidad de Código

| Atributo | Métrica honesta propuesta para Arkad | Estado |
|----------|--------------------------------------|---------|
| **Cobertura de pruebas unitarias** | Mínimo 80% de cobertura sobre lógica de negocio (cálculos de inventario, cuentas acreditadas, facturación, márgenes, aislamiento multi-tenant). | Por definir |
| **Pruebas E2E** | Flujo principal de historia (venta completa: registrar venta → descuento stock → facturación → actualización cuenta fiada) probado E2E sin errores en consola ni logs servidor. | Por definir |
| **Code Review** | Todos los PRs tienen mínimo 1 y máximo 5 revisiones de pares antes de merge. Zero tipos `any` inseguros. Código sin `// TODO` pendientes. | Por definir |

---

## 11. Multi-Tenancy

| Atributo | Métrica honesta propuesta para Arkad | Estado |
|----------|--------------------------------------|---------|
| **Aislamiento de datos** | 100% de endpoints y consultas verificados con filtro `tenant_id`. Tests de integración que demuestran fuga de datos nula entre esquemas de tenants diferentes. | Por definir |
| **Rendimiento por tenant** | Tiempo de consulta sin degradación notable al agregar hasta 10 tenants adicionales (misma BD compartida). | Por definir |

---

## 12. Despliegue y Operaciones

| Atributo | Métrica honesta propuesta para Arkad | Estado |
|----------|--------------------------------------|---------|
| **Tiempo de despliegue** | Despliegue completo (Frontend + Backend + BD) en entorno de producción en menos de 4 horas. | Por definir |
| **Rollback inmediato** | Script de rollback probado que retorna a versión anterior en máximo 30 minutos ante fallo crítico después de deploy. | Por definir |

---

*Notas:*
- Los estados "Por definir" indican decisiones pendientes que deben votarse en el equipo durante la Fase 1 (Planificación) y Fase 2 (Análisis de Requisitos).
- Las métricas marcadas como "Por definir" serán definidas en el Daily de resolución de incongruencias (jueves 10 de dic) y cerradas en el Daily de cierre de semana (viernes 11 de dic).
- Este documento debe revisarse y actualizarse antes de iniciar la Fase 3 (Diseño) para asegurar que todas las métricas estén aprobadas por el equipo.