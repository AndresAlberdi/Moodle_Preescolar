# ANL-001: Comparativo de plataformas para CEAMI (Moodle, Gibbon, esquema híbrido y alternativas)

| Campo | Valor |
|---|---|
| Estado | **Resuelto** (2026-12-13): se adopta Gibbon como núcleo, sin Moodle en la primera etapa. Ver [ADR-002](../arquitectura/ADR-002-nucleo-gibbon.md) |
| Fecha | 2026-12-11 |
| Cliente piloto | CEAMI (nivel inicial, Bolivia) |
| Relacionados | [ADR-001](../arquitectura/ADR-001-implementacion-menor-costo.md) (superado), [ADR-002](../arquitectura/ADR-002-nucleo-gibbon.md), ManejoQRSimple, NovuChat (n8n + Gemini), seguridad, FinOps |
| Estructura | **Parte 1**: informe técnico (para Andres). **Parte 2**: informe administrativo (para la dirección de CEAMI, se puede entregar por separado). |

---

# PARTE 1. Informe técnico

## 1.1 Resumen ejecutivo

**Conclusión:** para un preescolar, el núcleo de la plataforma debe ser un **sistema de gestión escolar (SIS)** y no un LMS. La opción con mejor equilibrio es **Gibbon v30 (GPL‑3.0) como núcleo administrativo y de comunicación con familias, más NovuChat (WhatsApp) como canal principal y ManejoQRSimple para cobros**, desplegado en la misma VM OCI A1 que define el ADR‑001. Moodle queda como **módulo opcional de fase 2**, solo si CEAMI decide ofrecer contenido estructurado (actividades para casa, capacitación de maestras).

Resultados de la matriz ponderada (§1.5, escala 0–100):

| Opción | Puntaje base | Escenario "costo primero" | Escenario "funcionalidad primero" |
|---|---|---|---|
| **B. Gibbon v30** | **76,5** | **78,5** | 75,5 |
| C. Híbrido Gibbon + Moodle | 76,5 | 74,5 | 77,5 |
| H. SaaS preescolar (Kinderpedia como referencia) | 69,0 | 61,0 | **80,0** |
| F. Frappe Education (ERPNext) | 67,5 | 68,0 | 63,5 |
| A. Moodle 5.3 solo (ADR‑001) | 67,0 | 67,5 | 62,5 |
| D. Google Classroom (Workspace for Education Fundamentals) | 63,5 | 65,0 | 64,0 |
| E. OpenEduCat Community (Odoo) | 62,0 | 63,5 | 58,0 |
| G. openSIS Community | 52,0 | 56,0 | 48,0 |

Lectura del resultado:
- **B y C empatan en el escenario base.** El híbrido solo gana cuando se da mucho peso a la funcionalidad de contenidos, y cuesta 58 % más en TCO a 3 años (§1.6). Por eso la recomendación es **B ahora, con la puerta abierta a C**.
- **El SaaS es el mejor producto "listo para usar"**, pero pierde por costo recurrente, falta de pagos bolivianos, datos de menores fuera de control propio y nula replicabilidad como producto propio. Con 3 o más colegios, B cuesta menos de dos tercios que un SaaS (§1.6.2).
- **Moodle solo (lo que propone el ADR‑001) es técnicamente sólido pero funcionalmente débil para preescolar**: no tiene gestión de cobros, la comunicación con padres es secundaria y la configuración del rol *Parent* es laboriosa.

**Decisión que se le pide a Andres:** aprobar una prueba de concepto (PoC) de 2 semanas de Gibbon y Moodle en paralelo, con criterios de aceptación medibles (§1.10), antes de modificar el ADR‑001.

## 1.2 Alcance, método y supuestos

- **Fuentes:** documentación oficial, repositorios de código y páginas de precios consultadas el 2026‑12‑11. Los datos de actividad de repositorios se obtuvieron con `git ls-remote` y `git log` sobre los repositorios públicos.
- **Escala supuesta:** 50–300 usuarios (dirección, administración, 8–15 maestras, padres), concurrencia pico menor a 60. Igual que el ADR‑001.
- **Infraestructura:** se reutiliza íntegramente el ADR‑001 (OCI Always Free A1 2 OCPU / 12 GB, Docker Compose, Cloudflare Tunnel, respaldos restic 3‑2‑1). Este análisis no repite esa parte; solo evalúa el encaje de cada aplicación sobre esa base.
- **Tarifa de ingeniería para TCO:** USD 20/hora (supuesto parametrizable; ajustar a la tarifa real del equipo).
- **Fuera de alcance:** costos de WhatsApp Business (dependen del proyecto NovuChat y son iguales para todas las opciones salvo el SaaS), dominio y facturación electrónica SIAT.

## 1.3 Requisitos de CEAMI reformulados como capacidades

| # | Capacidad | Usuario principal | Prioridad |
|---|---|---|---|
| R1 | Comunicación diaria escuela → familia (avisos, agenda, recordatorios) | Padres, maestras | Crítica |
| R2 | Portafolio/diario con fotos y videos por sala y por niño, con consentimiento | Padres, maestras | Crítica |
| R3 | Asistencia diaria y seguimiento (salud, alergias, quién recoge al niño) | Maestras, dirección | Crítica |
| R4 | Informe de desarrollo cualitativo por campos/áreas, exportable a PDF (libreta) | Maestras, dirección, padres | Crítica |
| R5 | Inscripciones, pensiones, estado de cuenta, cobro por QR (ManejoQRSimple) | Administración, padres | Crítica |
| R6 | Acceso móvil para padres sin fricción | Padres | Alta |
| R7 | Tablero de dirección (asistencia, morosidad, avance) | Dirección | Alta |
| R8 | Privacidad de menores: nada público, visibilidad por familia | Todos | Crítica |
| R9 | Contenido educativo estructurado (actividades para casa, capacitación docente) | Maestras, padres | Media/opcional |
| R10 | Replicable a otros colegios con costo marginal cercano a cero | Andres (negocio) | Alta |

Nota curricular: en Bolivia el nivel inicial (Educación Inicial en Familia Comunitaria Escolarizada, Ley 070) se evalúa de forma **cualitativa y descriptiva**. Hay que validar con la dirección el formato vigente de la libreta y su relación con el sistema oficial del Ministerio (SIE/RUDE). La plataforma **no reemplaza** ese sistema; solo debe facilitar la exportación de datos.

## 1.4 Opciones evaluadas (datos verificados)

### A. Moodle 5.3 LTS (línea base del ADR‑001)
- **Licencia y madurez:** GPL‑3.0, comunidad muy grande, LTS lanzada el 05‑oct‑2026; exige PHP ≥ 8.3 y PostgreSQL ≥ 17 (ver ADR‑001).
- **Fortalezas:** API REST completa (Web Services) y eventos; app oficial (plan Free: 50 dispositivos con push); competencias, rúbricas, insignias; `mod_attendance` activo (última versión `v2026111201`, nov‑2026); Report builder.
- **Debilidades para preescolar:** es un LMS centrado en el estudiante que navega cursos. El padre accede mediante el rol *Parent/Mentor* asignado en el contexto del usuario hijo, lo que obliga a tener una cuenta por niño aunque el niño nunca la use. No tiene gestión de pensiones ni estado de cuenta: el subsistema de pagos solo cubre matrícula en cursos. El portafolio se arma con Tareas o Base de datos, con experiencia pobre para el padre.

### B. Gibbon v30 (SIS open source)
- **Licencia y madurez:** GPL‑3.0, Gibbon Foundation (Hong Kong). Última estable **v30.0.03 (18‑nov‑2026)**; la rama v31 tiene commits del 09‑dic‑2026. Ciclo de versiones semestral (abril/noviembre). Equipo núcleo pequeño.
- **Requisitos:** PHP ≥ 8.0 (la rama v31 sube a ≥ 8.2), MySQL ≥ 8.0 o MariaDB equivalente, Apache o Nginx. Hardware sugerido para colegios pequeños: 2 CPU, 4–8 GB RAM, 50 GB de disco. **No soporta PostgreSQL.**
- **Módulos núcleo:** Admissions, Attendance, Behaviour, Calendar, Finance (facturas, cuotas, presupuestos), Formal Assessment, Individual Needs, Markbook, Messenger, Planner, Reports (redacción de informes con plantillas a PDF), Rubrics, Students (incluye datos médicos), Tracking, Data Updater (los padres actualizan sus datos).
- **Experiencia del padre:** dashboard por hijo, Planner de la sala (entradas con contenido multimedia), Markbook con comentarios y muestras de trabajo, solicitudes de cambio de datos. Se valida en la PoC la visibilidad de asistencia, informes publicados y facturas.
- **Debilidades:** **no tiene app móvil** (es web responsiva; el equipo descartó una app en 2021); **no expone una API REST** de propósito general; la única pasarela de pago incluida es **PayPal**; no tiene portafolio multimedia individual "tipo Seesaw".
- **Mitigación:** las tres debilidades se cubren con piezas que Andres ya tiene: WhatsApp vía NovuChat (móvil), un módulo Gibbon propio para QR de ManejoQRSimple (cobros) y un módulo propio de portafolio o integración por webhooks.

### C. Esquema híbrido: Gibbon (núcleo) + Moodle (contenidos)
- Gibbon como sistema de registro de personas, familias, asistencia, informes y cobros; Moodle solo para contenido estructurado. Autenticación única con OAuth2/OIDC (por ejemplo, Google de la cuenta del colegio en ambos) y sincronización de usuarios y cohortes Gibbon → Moodle por script (CSV o Web Services de Moodle).
- Costo: **dos aplicaciones, dos motores de base de datos** (MySQL/MariaDB y PostgreSQL), dos ciclos de actualización y dos lugares con datos de menores.

### D. Google Workspace for Education Fundamentals + Classroom
- **Gratis** para instituciones K‑12 "reconocidas por el gobierno y acreditadas", con sitio web activo y dominio propio. La guía de Google **no menciona explícitamente preescolar**: CEAMI debería demostrar su resolución ministerial o código RUE; la elegibilidad queda **por confirmar**.
- Excelente usabilidad para maestras y apps móviles maduras. Sin embargo, los padres **no participan en Classroom**: solo reciben resúmenes por correo (*guardian summaries*). No tiene asistencia, informes de desarrollo ni cobros nativos (habría que armarlos con Forms/Sheets).

### E. OpenEduCat Community (sobre Odoo)
- LGPL‑3, módulos publicados para Odoo 18/19. En Community el portal de padres es básico, la asistencia es manual y el **LMS, el portal completo de padres y el pago de pensiones por padres son de la edición Enterprise** (de pago). Contabilidad fuerte, pero requiere personalización importante y conocimiento de Odoo.

### F. Frappe Education (sobre ERPNext)
- GPL‑3.0, rama `version-16` activa (último commit 14‑oct‑2026). Fuerte en cuotas, calendarios de pago y API REST/webhooks nativos. Requiere ERPNext completo (MariaDB, Redis, Node, workers), lo que es pesado para 12 GB compartidos y excesivo para un preescolar. Experiencia de padres limitada al portal.

### G. openSIS Community
- GPL, versión CE 9.3 (feb‑2026). Está orientado a K‑12 de EE. UU. (gradebook, transcripts, horarios). La edición CE no incluye facturación. Encaje bajo con preescolar.

### H. SaaS de preescolar (referencia)
| Producto | Precio verificado | Observaciones |
|---|---|---|
| Kinderpedia | Starter €61/mes (10 personas del personal, 30 GB); Essentials €124/mes (libretas, pagos en línea, fichas médicas); Professionals €249/mes. Sin plan gratuito. | El mejor encaje funcional de la categoría; pasarelas europeas, no QR boliviano. |
| Brightwheel | Solo cotización a medida (Capterra). | Centrado en EE. UU. |
| Seesaw | Plan gratuito "Starter" limitado desde el 30‑jun‑2026: 1 clase por docente, 35 estudiantes, 5 archivos multimedia por publicación. Planes institucionales desde USD 2.500. | Excelente portafolio; no es un sistema administrativo. |

### Descartadas sin puntuar
- **Fedena (open source):** el repositorio público no tiene commits desde **jul‑2016**. Abandonado.
- **Desarrollo 100 % propio (PWA + backend):** tiene el mayor control, pero reconstruye lo que Gibbon ya resuelve (asistencia, informes, finanzas, roles). Solo se justifica si el producto multi‑colegio escala a decenas de clientes. Conviene reconsiderarlo en 12–18 meses con datos del piloto.

## 1.5 Matriz de criterios ponderados

Escala de 1 a 5 por criterio (5 = mejor). Puntaje = Σ(peso × nota) / 5, sobre 100.

| Criterio | Peso | A Moodle | B Gibbon | C Híbrido | D Classroom | E OpenEduCat | F Frappe | G openSIS | H SaaS |
|---|---|---|---|---|---|---|---|---|---|
| Ajuste funcional preescolar (R1–R4, R7) | 25 | 2,5 | 4 | 4,5 | 2,5 | 2,5 | 2,5 | 2 | 5 |
| Administración y cobros (R5) | 15 | 1,5 | 4 | 4 | 1 | 3,5 | 4 | 1,5 | 3 |
| Experiencia móvil de padres (R6) | 10 | 4 | 3 | 3,5 | 5 | 2 | 3 | 2 | 5 |
| Integrabilidad (API, eventos, SSO) | 10 | 5 | 2,5 | 4 | 3 | 4 | 5 | 2 | 2 |
| TCO a 3 años | 10 | 3,5 | 4,5 | 3 | 4,5 | 3 | 3 | 4 | 1 |
| Encaje OCI A1 (ARM, 12 GB compartidos) | 5 | 5 | 4 | 3,5 | 5 | 4 | 3 | 4 | 5 |
| Madurez y sostenibilidad del proyecto | 5 | 5 | 3,5 | 4 | 5 | 3 | 4 | 2,5 | 4 |
| Privacidad y control de datos de menores (R8) | 10 | 4 | 4 | 3,5 | 3 | 4 | 4 | 4 | 2 |
| Esfuerzo de implementación y operación | 5 | 2 | 4 | 2 | 5 | 2 | 2 | 3 | 5 |
| Replicabilidad como producto propio (R10) | 5 | 5 | 5 | 4,5 | 2 | 4 | 4 | 4 | 1 |
| **Total (0–100)** | **100** | **67,0** | **76,5** | **76,5** | **63,5** | **62,0** | **67,5** | **52,0** | **69,0** |

**Análisis de sensibilidad** (pesos alternativos, suma 100):
- *Costo primero:* funcional 20, TCO 20, móvil 5, resto igual. Resultado: B 78,5 > C 74,5 > F 68,0 > A 67,5.
- *Funcionalidad primero:* funcional 35, móvil 15, TCO 5, integración 5, replicabilidad 0. Resultado: H 80,0 > C 77,5 > B 75,5.

**Conclusión de robustez:** B o C quedan entre los dos primeros en los tres escenarios. Moodle solo nunca supera el tercer lugar.

Justificación de las notas más sensibles:
- *Gibbon integrabilidad 2,5:* no tiene API REST; la integración con NovuChat se hace con un módulo propio que emite webhooks (por ejemplo, al publicar un informe, registrar una inasistencia o emitir una factura) y con vistas SQL de solo lectura para n8n. Es viable, pero es desarrollo a cargo del equipo.
- *Gibbon móvil 3:* la web responsiva es usable, pero sin push. Se compensa porque el canal real hacia los padres es WhatsApp (NovuChat) con enlaces profundos a Gibbon.
- *Moodle administración 1,5:* `paygw_*` cubre la matrícula a cursos, no las pensiones recurrentes ni el estado de cuenta (ya reconocido en el ADR‑001, D7).

## 1.6 TCO a 3 años (un colegio)

Supuestos: USD 20/h; infraestructura según ADR‑001 (≈ USD 4/mes por dominio y varios); WhatsApp excluido.

| Opción | Horas iniciales | Detalle de horas iniciales | Operación (h/mes) | Licencias | **TCO 3 años (USD)** |
|---|---|---|---|---|---|
| A. Moodle solo | 220 | Despliegue 40, configuración preescolar (roles padre, portafolio, competencias, informes) 80, `paygw_qrsimple` 60, NovuChat 40 | 5 | 0 | **8.144** |
| **B. Gibbon** | 214 | Despliegue 24, configuración 40, módulo QR ManejoQRSimple en Finance 60, módulo de webhooks/NovuChat 50, portafolio por niño 40 | 4 | 0 | **7.304** |
| C. Híbrido | 318 | B + Moodle 40 + SSO y sincronización 24 + contenidos 40 | 7 | 0 | **11.544** |
| D. Classroom | 56 | Alta y configuración 16, asistencia e informes en Forms/Sheets 40 | 2 | 0 (si es elegible) | **2.560** (no cubre R3–R5) |
| H. SaaS (Kinderpedia Essentials ≈ USD 145/mes) | 16 | Configuración | 1 | 5.220 | **6.260** (sin QR boliviano) |

### 1.6.1 Lectura
Para **un solo colegio**, el SaaS cuesta lo mismo que construir. Classroom es el más barato, pero deja sin resolver la asistencia, los informes y los cobros, que son tres de los cinco requisitos críticos.

### 1.6.2 Escala multi‑colegio (lo que importa para el negocio)
Modelo: el desarrollo de B se paga una sola vez; cada colegio adicional suma 24 h de incorporación y USD 64/mes de operación (3 h + infraestructura). El SaaS suma USD 165/mes por colegio (licencia + 1 h de operación) y 16 h de configuración.

| Colegios | B. Gibbon (3 años) | H. SaaS (3 años) | Ahorro de B |
|---|---|---|---|
| 1 | 6.584 | 6.260 | −5 % |
| 3 | 12.152 | 18.780 | 35 % |
| 5 | 17.720 | 31.300 | 43 % |

El punto de equilibrio está entre el primer y el segundo colegio. Además, B genera un activo propio (módulos QR, webhooks y portafolio) que es reutilizable y comercializable.

## 1.7 Encaje con OCI A1 / ARM (sobre el ADR‑001)

| Aspecto | Gibbon | Moodle | Híbrido |
|---|---|---|---|
| Runtime | PHP 8.3‑FPM + Nginx (imágenes oficiales multi‑arch) | Igual (ADR‑001) | Ambos |
| Base de datos | **MariaDB 11.4 LTS** o MySQL 8.4 LTS (ver riesgo R‑G2) | PostgreSQL 17 | Dos motores |
| RAM estimada en estado estable | 1,5–2,5 GB (PHP‑FPM 8 workers + MariaDB 1 GB de buffer pool) | 5–6 GB (ADR‑001 §5.2) | 7–8,5 GB, entra en 12 GB con poco margen para un segundo colegio |
| Imagen Docker | No hay imagen oficial: se construye una propia `ghcr.io/andresalberdi/gibbon-ceami` (mismo patrón que la imagen Moodle del ADR‑001) | Imagen propia | Dos imágenes |
| Archivos multimedia | `uploads/` en block volume; videos largos enlazados (límite de 100 MB del plan Free de Cloudflare) | `moodledata` | Ambos |
| Riesgo de reclamación por inactividad | El uso de memoria es más bajo que con Moodle, así que puede acercarse al umbral de 20 %: se mantiene el *watchdog* del ADR‑001 (R2) | Bajo | Bajo |

Con Gibbon solo, **la misma VM puede alojar 3–4 colegios** (un stack por colegio), lo que refuerza la decisión D10 del ADR‑001 o permite revisarla: una tenancy por colegio da aislamiento legal; una tenancy multi‑stack da densidad. Esta decisión queda abierta para el ADR‑002.

## 1.8 Arquitectura propuesta (opción B, con C como evolución)

```mermaid
flowchart LR
  subgraph Familias
    P[Padres: WhatsApp + web móvil]
  end
  subgraph Personal
    M[Maestras] --- D[Dirección / Administración]
  end
  P -->|enlaces profundos| CF[Cloudflare Free + Tunnel]
  M & D --> CF
  subgraph OCI["OCI Always Free A1 (ADR-001)"]
    CF --> NGX[Nginx]
    NGX --> GIB[Gibbon v30<br/>PHP 8.3-FPM]
    GIB --> DB[(MariaDB 11.4)]
    GIB --> MODQR[Módulo propio<br/>Finance → QR]
    GIB --> MODWH[Módulo propio<br/>webhooks / eventos]
    GIB --> MODPF[Módulo propio<br/>portafolio por niño]
    MDL[Moodle 5.3<br/>fase 2 opcional]:::opt
  end
  MODQR <-->|API + webhook HMAC| QR[ManejoQRSimple]
  MODWH -->|eventos| N8N[NovuChat: n8n + Gemini]
  N8N -->|WhatsApp| P
  N8N -->|solo lectura| DB
  GIB -. SSO OIDC + sync usuarios .-> MDL
  classDef opt stroke-dasharray: 5 5
```

Contratos de integración:
| Flujo | Disparador | Mecanismo | Idempotencia y seguridad |
|---|---|---|---|
| Emisión de cobro | Factura "Issued" en Finance | El módulo QR llama a la API de ManejoQRSimple y guarda el `qr_id` en la factura | Clave `invoice_id`; reintento con *backoff* |
| Confirmación de pago | Webhook de ManejoQRSimple | Endpoint del módulo marca la factura como "Paid" | Firma HMAC, ventana de tiempo, `payment_id` único |
| Aviso a padres | Inasistencia, informe publicado, factura emitida o vencida, entrada nueva en el Planner | El módulo de webhooks envía a n8n, que usa una plantilla de WhatsApp | Token de servicio, cola de reintentos, nada de datos sensibles en el mensaje (solo un enlace autenticado) |
| Consultas del asistente IA | El padre pregunta por WhatsApp | n8n consulta vistas SQL de solo lectura filtradas por familia | Usuario de base de datos con permiso `SELECT` solo sobre vistas; verificación del número de teléfono contra la ficha familiar |

## 1.9 Riesgos

| ID | Riesgo | Prob. | Impacto | Mitigación |
|---|---|---|---|---|
| R‑G1 | Equipo núcleo de Gibbon pequeño (riesgo de *bus factor*) | Media | Alto | GPL‑3 y código PHP simple: se puede bifurcar. Mantener módulos propios desacoplados del núcleo y fijar la versión en la imagen. |
| R‑G2 | MySQL 8.0 llegó a fin de vida en abril de 2026 y Gibbon declara soporte "hasta MySQL 8.0" | Alta | Medio | Validar en la PoC con **MariaDB 11.4 LTS** (y MySQL 8.4 como alternativa) usando la suite de pruebas y el instalador de Gibbon. |
| R‑G3 | Sin API REST: las integraciones dependen de módulos propios | Alta | Medio | Diseñar el módulo de webhooks como pieza reutilizable para todos los colegios. Pruebas de contrato con n8n. |
| R‑G4 | Traducción al español incompleta o con regionalismos ajenos a Bolivia | Media | Bajo | Revisar las cadenas de i18n en la PoC; ajustar mediante el archivo de idioma local. |
| R‑G5 | Sin push nativo | Alta | Bajo | WhatsApp (NovuChat) como canal principal; en el futuro, una PWA con notificaciones web. |
| R‑M1 | Moodle sin pensiones ni estado de cuenta | Cierta | Alto | Solo aplica a A; en C lo resuelve Gibbon. |
| R‑C1 | Híbrido con doble superficie de datos de menores | Media | Alto | Moodle sin fotos de niños, solo contenido; SSO; matriz de acceso única. |
| R‑P1 | Fotos de menores filtradas o visibles a otras familias | Media | Crítico | Consentimiento por niño (campo en la ficha), visibilidad por familia, sin URLs públicas, archivos servidos solo con sesión, registro de accesos. |
| R‑P2 | Marco legal de datos personales en Bolivia en evolución | Media | Medio | Aplicar buenas prácticas tipo GDPR: consentimiento informado firmado, minimización, retención definida y derecho de supresión. Respaldarse en la CPE (art. 130, acción de protección de privacidad) y la Ley 548 (Código Niña, Niño y Adolescente). Hacer revisión legal antes de producción. |
| R‑D1 | Google rechaza la elegibilidad de un preescolar | Media | Medio | Solo afecta a D. |
| R‑S1 | Precios SaaS en EUR/USD y sin pagos bolivianos | Cierta | Alto | Solo afecta a H. |

## 1.10 Prueba de concepto propuesta (2 semanas)

**Entorno:** la VM A1 del ADR‑001 o, mientras no exista, Docker Compose en el ThinkPad. Gibbon (MariaDB 11.4) y Moodle 5.3 (PostgreSQL 17) se levantan en paralelo con datos ficticios de una sala.

**Escenarios con usuarios reales** (2 maestras, 1 administrativa, 1 directora, 5 padres), en el celular de cada uno:
1. Pasar asistencia de una sala de 20 niños en menos de 2 minutos.
2. Publicar una actividad del día con 5 fotos, visible solo para las familias de la sala.
3. Registrar una observación individual y generar el informe de desarrollo de un niño en PDF.
4. Emitir la pensión del mes y mostrar su estado al padre (el QR puede simularse con *mock*).
5. Que el padre, desde el celular, encuentre en menos de 1 minuto el informe y las fotos de su hijo.
6. Que la directora vea la asistencia del mes y la morosidad en un tablero.

**Criterios de aceptación:** tasa de éxito ≥ 80 % sin ayuda, satisfacción (SUS) ≥ 70, tiempo de configuración por sala ≤ 1 h, RAM en estado estable dentro del presupuesto de §1.7, y Gibbon funcionando sin errores sobre MariaDB 11.4.

**Resultado esperado:** actualizar el ADR‑001 (o emitir un ADR‑002) con la decisión de aplicación.

## 1.11 Fuentes (consultadas el 2026‑12‑11)
- Gibbon: [versiones](https://gibbonedu.org/versions/), [requisitos de sistema](https://docs.gibbonedu.org/reference/system-requirements), [guía para padres](https://docs.gibbonedu.org/parents), [repositorio](https://github.com/GibbonEdu/core) (tags `v30.0.03` 2026‑11‑18, `composer.json` de v31: PHP ^8.2), [foro: pagos en línea (PayPal)](https://ask.gibbonedu.org/t/online-fees-payment-option-in-gibbon/1117), [foro: app para padres](https://ask.gibbonedu.org/t/app-parents/3246).
- Moodle: ADR‑001 y sus fuentes; [mod_attendance](https://github.com/danmarsden/moodle-mod_attendance) (tag `v2026111201`).
- openSIS: [repositorio openSIS‑Classic](https://github.com/OS4ED/openSIS-Classic).
- OpenEduCat: [comparación de ediciones](https://openeducat.org/compare-editions/).
- Frappe Education: [repositorio](https://github.com/frappe/education) (rama `version-16`, licencia GPL‑3).
- Fedena: [repositorio](https://github.com/projectfedena/fedena) (último commit 2016‑07‑20).
- Google: [requisitos de Workspace for Education](https://knowledge.workspace.google.com/admin/getting-started/editions/qualifications-for-google-workspace-for-education).
- SaaS: [Kinderpedia (Capterra)](https://www.capterra.com/p/174857/KINDERPEDIA/pricing/), [Brightwheel (Capterra)](https://www.capterra.com/p/144060/brightwheel/pricing/), [Seesaw: cambios del plan gratuito](https://seesaw.com/pricing-packages/free-changes/).

---

# PARTE 2. Informe para la dirección de CEAMI

*Documento breve para la dirección y la administración. Sin términos técnicos.*

## ¿Qué necesitamos resolver?

En un preescolar, quienes más usan la plataforma no son los niños: son **los padres, las maestras y la dirección**. Por eso la herramienta debe hacer bien cinco cosas:

1. **Avisar a los padres** de lo que pasa cada día.
2. **Mostrar fotos y videos** de las actividades, solo a las familias de cada sala.
3. **Llevar la asistencia** y los datos importantes de cada niño (salud, quién lo recoge).
4. **Preparar los informes de desarrollo** (la libreta) de forma ordenada.
5. **Cobrar las pensiones con QR** y que cada familia vea su estado de cuenta.

## ¿Qué opciones revisamos?

| Opción | En pocas palabras | ¿Nos sirve? |
|---|---|---|
| **Gibbon** | Sistema de gestión escolar gratuito: asistencia, informes, cobros y comunicación con familias | **Sí, es la mejor opción** |
| Moodle | Plataforma de cursos en línea, pensada para alumnos que estudian por su cuenta | Solo como complemento, si más adelante queremos cursos o actividades para casa |
| Google Classroom | Gratis y fácil, pero los padres solo reciben resúmenes por correo, y no tiene cobros ni libretas | No alcanza |
| Programas pagados del extranjero (Kinderpedia, Brightwheel, Seesaw) | Muy buenos, pero cuestan entre 60 y 250 euros al mes, no cobran con QR boliviano y los datos de los niños quedan fuera de nuestro control | No recomendado |

## ¿Qué recomendamos?

**Usar Gibbon como plataforma principal de CEAMI**, con estas piezas:

- **WhatsApp** para avisar a los padres (asistencia, informes, pensiones, actividades del día). Es el medio que los padres ya leen. Cada aviso lleva un enlace seguro para ver el detalle.
- **Cobro de pensiones con QR**, conectado con los bancos bolivianos mediante ManejoQRSimple. El pago se registra solo.
- **Fotos y videos privados:** cada familia ve únicamente lo que corresponde a su hijo o a su sala, y **siempre con la autorización firmada de los padres**.
- **Libretas de desarrollo** con el formato que la dirección defina, descargables en PDF.

## ¿Cuánto cuesta?

- **Servidor:** prácticamente gratis. Usamos un servicio en la nube sin costo; el único gasto fijo es el dominio (la dirección web), de **1 a 6 dólares al mes**.
- **Sin licencias:** Gibbon es gratuito y de código abierto. No se paga por niño ni por usuario.
- **Comparación:** un programa pagado del extranjero costaría a CEAMI entre **850 y 3.500 dólares al año** (de 61 a 249 euros al mes), sin cobro con QR boliviano.

## ¿Qué necesitamos de CEAMI?

1. **Dos semanas de prueba** con 2 maestras, 1 persona de administración, la directora y 5 padres voluntarios, usando sus propios celulares.
2. **El formato actual de la libreta** de desarrollo y la lista de áreas que se evalúan.
3. **Un modelo de autorización** para el uso de fotos de los niños (lo preparamos juntos).
4. **El código RUE o la resolución ministerial** de CEAMI, por si se usan servicios educativos gratuitos que lo piden.

## Próximos pasos

| Paso | Qué pasa | Tiempo aproximado |
|---|---|---|
| 1 | Prueba con usuarios reales (Gibbon y Moodle en paralelo) | 2 semanas |
| 2 | Decisión final con los resultados | 1 reunión |
| 3 | Configuración de salas, maestras, familias y cobros | 3 a 4 semanas |
| 4 | Capacitación corta para maestras y padres | 1 semana |
| 5 | Inicio de uso, acompañado el primer mes | — |

**En resumen:** una plataforma pensada para familias y no para cursos en línea, con avisos por WhatsApp, cobros con QR, fotos privadas y libretas ordenadas, a un costo mínimo y con los datos de los niños bajo control de CEAMI.
