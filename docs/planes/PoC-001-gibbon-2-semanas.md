# PoC-001: Prueba de concepto de Gibbon para CEAMI (2 semanas)

| Campo | Valor |
|---|---|
| Estado | **Propuesto** (pendiente de fecha de inicio y de confirmación de participantes de CEAMI) |
| Fecha | 2026-12-14 |
| Objetivo | Validar con usuarios reales de CEAMI que Gibbon cubre los requisitos críticos de un preescolar y que la arquitectura del [ADR-003](../arquitectura/ADR-003-arquitectura-gibbon.md) funciona antes de aprobarla |
| Base | ANL-001 §1.10, reducido a **solo Gibbon** según [ADR-002](../arquitectura/ADR-002-nucleo-gibbon.md) |
| Responsable técnico | Andres (con apoyo de Claude para imagen, Compose, *mock* y scripts) |

**Convenciones** (las mismas de la guía 01)
- 🔐 **Punto de control:** detenerse, verificar y confirmar antes de continuar.
- 👤 Lo hace una persona de CEAMI o Andres con sus cuentas.
- 🛠️ Lo puede ejecutar Andres o Claude.
- ✅ Verificación: no avanzar si no se cumple.

---

## 1. Alcance

**Dentro:** instalación de Gibbon con la pila del ADR-003, configuración de **una sala ficticia de 20 niños** con datos inventados, uso real por el equipo de CEAMI desde sus celulares, *mock* de ManejoQRSimple, prototipo mínimo del módulo `Eventos` con un flujo de n8n de prueba, y mediciones técnicas.

**Fuera:** datos reales de niños (**prohibido en la PoC**), integración real con bancos, desarrollo completo de los módulos `QR Cobros` y `Portafolio`, y la creación de la tenancy OCI de producción (si ya existe, se usa para la prueba ARM; si no, no bloquea la PoC).

## 2. Entorno

| Elemento | Semana 1 | Semana 2 |
|---|---|---|
| Ejecución | ThinkPad de Andres, Docker Compose (amd64) | Igual; si la VM A1 de CEAMI ya existe, réplica en ARM para la medición de memoria (C6) |
| Acceso de usuarios | Cloudflare Tunnel temporal con subdominio de prueba y **Cloudflare Access** (lista de correos invitados) | Igual |
| Base de datos | MariaDB 11.4 LTS | Ensayo adicional con MySQL 8.4 solo si C7 falla |
| Datos | Ficticios, generados por script | Igual |

## 3. Participantes

| Rol | Cantidad | Responsabilidad |
|---|---|---|
| Maestras | 2 | Asistencia, actividad del día, observaciones, informe |
| Administrativa | 1 | Emisión de pensiones, seguimiento de cobros |
| Directora | 1 | Tableros, aprobación de informes |
| Padres/madres voluntarios | 5 | Consulta desde el celular |
| Andres | 1 | Facilitación, medición y registro |

🔐 **Antes de iniciar:** confirmar los nombres de los participantes con la dirección de CEAMI y obtener su aceptación para participar en una prueba con datos ficticios.

---

## 4. Cronograma

### Semana 1: montaje y configuración

| Día | Actividad | Tipo | Entregable / verificación |
|---|---|---|---|
| 1 | Construir la imagen `sis-preescolar-gibbon` (PHP-FPM 8.3 + *Install Bundle* v30) y `compose.yaml` con Nginx, MariaDB 11.4 y Valkey | 🛠️ | ✅ `docker compose up` sin errores; página del instalador visible en `localhost` |
| 1 | 🔐 Ejecutar el instalador de Gibbon **sin datos demo**; anotar cada advertencia del verificador de requisitos | 🛠️ | ✅ Instalación completa; captura de la pantalla de requisitos |
| 2 | Configuración base: año escolar, períodos, idioma español, zona horaria `America/La_Paz`, moneda BOB, roles | 🛠️ | ✅ Lista de parámetros configurados |
| 2 | Script de datos ficticios: 1 sala, 20 niños, 25 familias/tutores, 2 maestras | 🛠️ | ✅ Datos cargados; ningún dato real |
| 3 | Configurar Attendance, Planner, Markbook, Reports (plantilla de informe de desarrollo), Finance (cuota mensual) | 🛠️ | ✅ Cada módulo con un caso de prueba exitoso |
| 3 | *Mock* de ManejoQRSimple (servicio pequeño que emite un QR de prueba y envía el webhook firmado) | 🛠️ | ✅ Emisión y confirmación simuladas de punta a punta |
| 4 | Prototipo de `Eventos` (*outbox* + *worker*) y flujo n8n de prueba que envía el aviso de inasistencia a un número de prueba | 🛠️ | ✅ Mensaje recibido con enlace autenticado y sin datos sensibles |
| 4 | Revisión de seguridad: acceso a fotos por URL directa (C8), roles, cuentas de padres | 🛠️ | ✅ Hallazgos registrados |
| 5 | Tunnel + Access, alta de usuarios de prueba, guía de una página para cada rol | 🛠️ 👤 | 🔐 **Punto de control con Andres:** decidir si la PoC pasa a la semana 2 o se corrige algo |

### Semana 2: uso real y medición

| Día | Actividad | Tipo |
|---|---|---|
| 6 | Sesión de inducción de 30 minutos con el personal (presencial o videollamada) | 👤 |
| 6–9 | Ejecución de los escenarios E1–E6 (§5) por cada participante en su celular, sin ayuda; Andres observa y mide | 👤 |
| 9 | Cuestionario SUS (10 preguntas) a cada participante | 👤 |
| 10 | Consolidación de resultados, informe PoC y propuesta de ajuste del ADR-003 | 🛠️ |
| 10 | 🔐 **Decisión de Andres:** aprobar el ADR-003, ajustarlo o reabrir la evaluación | 👤 |

---

## 5. Escenarios de prueba

| ID | Escenario | Quién | Medición |
|---|---|---|---|
| E1 | Pasar asistencia de una sala de 20 niños | Maestra | Tiempo (meta < 2 min), éxito sin ayuda |
| E2 | Publicar la actividad del día con 5 fotos, visible solo para las familias de la sala | Maestra | Éxito; verificar que otra familia **no** la ve |
| E3 | Registrar una observación individual y generar el informe de desarrollo en PDF | Maestra | Éxito, tiempo, calidad del PDF según la directora |
| E4 | Emitir la pensión del mes y ver el estado del pago (QR simulado) | Administrativa + padre | Éxito de punta a punta con el *mock* |
| E5 | Encontrar el informe y las fotos del propio hijo desde el celular | Padre | Tiempo (meta < 1 min), éxito sin ayuda |
| E6 | Consultar asistencia del mes y morosidad en un tablero | Directora | Éxito; identificar lo que falta |

## 6. Criterios de aceptación

| ID | Criterio | Meta | Si no se cumple |
|---|---|---|---|
| C1 | Tasa de éxito sin ayuda en E1–E6 | ≥ 80 % | Analizar si es capacitación, configuración o falta de función |
| C2 | Satisfacción SUS promedio | ≥ 70 | Revisar las peores respuestas y ajustar la configuración |
| C3 | Planner + Markbook cubren la necesidad de portafolio sin desarrollo | Sí / No | Si es "No", se confirma el módulo `Portafolio` (40 h) |
| C4 | Tiempo de configuración por sala nueva | ≤ 1 h | Crear plantilla o script de alta de sala |
| C5 | Flujo de aviso por WhatsApp de punta a punta con el prototipo `Eventos` | Funciona y sin datos sensibles | Revisar el diseño del *outbox* antes del desarrollo |
| C6 | Memoria residente del stack en estado estable | ≤ 4,5 GB (ADR-003 §4.3) | Ajustar `pm.max_children` y el buffer pool; recalcular densidad |
| C7 | Gibbon sin errores sobre MariaDB 11.4 (instalador, uso de E1–E6, registro de errores de PHP vacío de errores de SQL) | Sí | Repetir con MySQL 8.4 LTS y ajustar D3 del ADR-003 |
| C8 | Las fotos de niños **no** son accesibles sin sesión ni por otra familia | Sí | Bloqueante: controlador autenticado antes de producción |
| C9 | Traducción al español comprensible para el personal | Sin cadenas críticas en inglés | Ajustar el archivo de idioma local |

**Regla de decisión:** la PoC es **exitosa** si se cumplen C1, C2, C7 y C8 y no hay ningún criterio que bloquee producción sin solución identificada.

## 7. Riesgos de la PoC

| Riesgo | Mitigación |
|---|---|
| Poca disponibilidad del personal de CEAMI en fechas de cierre de gestión | Acordar fechas con la dirección; escenarios de 20 minutos por persona |
| Uso accidental de datos reales | Datos ficticios por script; instrucción explícita en la inducción |
| El ThinkPad apagado corta el acceso remoto | Horarios de prueba acordados; o usar la VM A1 si ya existe |
| Exposición del entorno de prueba | Cloudflare Access con lista de invitados; se elimina el Tunnel al terminar |

## 8. Entregables

1. Repositorio con `Dockerfile`, `compose.yaml`, *mock* de ManejoQRSimple, prototipo de `Eventos` y script de datos ficticios.
2. **Informe PoC-001** con resultados por escenario y criterio, mediciones y hallazgos.
3. ADR-003 actualizado a **Aceptado** o con los ajustes necesarios.
4. Insumos para la Guía 02 (puesta en marcha de Gibbon para CEAMI).
