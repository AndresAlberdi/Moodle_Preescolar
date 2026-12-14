# ADR-003: Arquitectura de la plataforma SIS Preescolar sobre Gibbon

| Campo | Valor |
|---|---|
| Estado | **Propuesto** (pendiente de aprobación de Andres; se confirma o ajusta con los resultados de la [PoC-001](../planes/PoC-001-gibbon-2-semanas.md)) |
| Fecha | 2026-12-14 |
| Alcance | Primera instancia, cliente piloto CEAMI (titular de cuentas: `ceami.bo@gmail.com`) y patrón replicable para otros colegios |
| Depende de | [ADR-002](ADR-002-nucleo-gibbon.md) (Gibbon como núcleo, aceptado) |
| Reutiliza | De [ADR-001](ADR-001-implementacion-menor-costo.md) (superado): infraestructura OCI, borde Cloudflare, correo, respaldos y FinOps |
| Relacionados | ManejoQRSimple, NovuChat (n8n + Gemini + WhatsApp), seguridad, FinOps |

---

## 1. Resumen ejecutivo

**Propuesta:** desplegar **Gibbon** (rama estable v30, con plan de paso a v31) en **una VM OCI Always Free Ampere A1 (2 OCPU / 12 GB, Ubuntu 24.04 arm64)**, empaquetado en **Docker Compose** con imagen propia multi-arquitectura (**Nginx + PHP-FPM 8.3 + MariaDB 11.4 LTS + Valkey**), publicado únicamente a través de **Cloudflare Free + Tunnel** (sin puertos web abiertos), con correo por **OCI Email Delivery**, respaldos 3-2-1 cifrados con **restic** y tres **módulos Gibbon propios** que cubren las brechas del producto:

| Módulo propio | Cubre la brecha | Integra con |
|---|---|---|
| `QR Cobros` (Finance → QR) | Gibbon solo trae PayPal | **ManejoQRSimple** (QR interoperable de bancos bolivianos) |
| `Eventos` (webhooks salientes) | Gibbon no tiene API REST | **NovuChat** (n8n + Gemini + WhatsApp) |
| `Portafolio` (por niño) | No hay portafolio multimedia individual | Planner y Reports de Gibbon |

**Costo de infraestructura del piloto:** igual que el ADR-001, **USD 1 a 6/mes** (solo el dominio). WhatsApp se costea en el proyecto NovuChat.

**Capacidad:** Gibbon consume del orden de 1,5 a 2,5 GB en estado estable (ANL-001 §1.7), por lo que la misma VM admite **3 a 4 colegios** con un stack por colegio. La decisión de tenencia multi-colegio queda abierta (§9, D11).

---

## 2. Requisitos que la arquitectura debe cumplir

| ID | Requisito | Origen |
|---|---|---|
| RQ1 | Personas, familias y fichas de niños (incluye datos médicos y autorizaciones de retiro) | Dirección / administración |
| RQ2 | Asistencia diaria por sala en menos de 2 minutos desde el celular | Maestras |
| RQ3 | Registro de observaciones e informes de desarrollo cualitativos en PDF | Maestras / dirección |
| RQ4 | Comunicación con padres: actividad del día con fotos, avisos, informes | Padres |
| RQ5 | Pensiones e inscripciones con cobro por QR boliviano y estado de cuenta | Administración |
| RQ6 | Tableros para dirección: asistencia, morosidad, avance | Dirección |
| RQ7 | Acceso móvil (sin app nativa: web responsiva + WhatsApp) | Todos |
| RQ8 | Protección de datos de menores (consentimiento, mínimo privilegio, trazabilidad) | Legal / reputacional |
| RQ9 | Costo de infraestructura cercano a cero; patrón replicable a otros colegios | Negocio |

---

## 3. Verificaciones técnicas que sustentan la propuesta

| Dato | Valor verificado | Fuente |
|---|---|---|
| Requisitos de Gibbon (docs v30) | PHP ≥ 8.0 con `gettext`, `mbstring`, `curl`, `zip`, `xml`, `gd`, `intl`; MySQL ≥ 8.0 (MariaDB equivalente como alternativa); Apache o Nginx con *rewrite*; colación `utf8mb3_general_ci`; 2 CPU, 4–8 GB y 50 GB para colegios pequeños | [Gibbon: System Requirements](https://docs.gibbonedu.org/reference/system-requirements) (consultado 2026-12-14) |
| Instalación recomendada | *Install Bundle* de los releases (incluye `vendor/`); la instalación con Composer desde el repositorio no se recomienda en producción; no instalar datos demo en producción | [Gibbon: Installing Gibbon](https://docs.gibbonedu.org/administrators/getting-started/installing-gibbon) |
| Rama v31 | Requerirá PHP ≥ 8.2 | ANL-001 §1.4 B |
| MariaDB LTS | 10.11 (soporte hasta 02-2028), **11.4 (hasta 05-2029)**, 11.8 (hasta 06-2028), 12.3 (hasta 06-2029) | [endoflife.date/mariadb](https://endoflife.date/mariadb) |
| MySQL 8.0 | Fin de vida en abril de 2026 | ANL-001 R-G2 |
| OCI Always Free A1 | 2 OCPU / 12 GB desde el 15-06-2026; 200 GB de block volume; 10 TB de egreso; Email Delivery 3.000/mes | ADR-001 §3.1 |

**Elección de base de datos:** **MariaDB 11.4 LTS**. Es la LTS con soporte comunitario más largo entre las maduras (hasta mayo de 2029) y tiene imágenes oficiales arm64. MySQL 8.4 LTS queda como alternativa si la PoC detecta incompatibilidades. Gibbon declara MySQL como referencia y MariaDB como "equivalente", por lo que la compatibilidad **se valida en la PoC** (criterio C7) antes de aprobar este ADR.

**Elección de PHP:** **8.3**. Cumple con v30 (≥ 8.0) y con v31 (≥ 8.2), lo que evita reconstruir la imagen al migrar de versión.

---

## 4. Arquitectura objetivo

### 4.1 Diagrama de despliegue

```mermaid
flowchart LR
  subgraph Usuarios
    P[Padres: web móvil + WhatsApp]
    M[Maestras]
    D[Dirección / Administración]
  end
  P & M & D -->|HTTPS| CF[Cloudflare Free<br/>DNS + TLS + WAF + Access]
  CF -->|Tunnel saliente| CFD

  subgraph OCI["OCI Always Free (tenancy ceami.bo) - VM A1 2 OCPU / 12 GB, Ubuntu 24.04 arm64"]
    CFD[cloudflared] --> NGX[Nginx]
    NGX --> PHP[PHP-FPM 8.3<br/>Gibbon v30 + módulos propios]
    PHP --> DB[(MariaDB 11.4 LTS)]
    PHP --> VK[(Valkey: sesiones)]
    CRON[Scheduler: tareas CLI de Gibbon<br/>+ worker de eventos]
    BK[restic + mariadb-dump]
    BV[(Block Volume: uploads + datos DB)]
  end
  PHP --- BV
  DB --- BV
  BK --> OS[(OCI Object Storage)]
  BK -.copia cifrada semanal.-> GD[(Google Drive ceami.bo)]
  PHP --> ED[OCI Email Delivery]
  PHP <-->|API + webhook HMAC| QR[ManejoQRSimple]
  CRON -->|eventos firmados| N8N[NovuChat: n8n + Gemini]
  N8N -->|WhatsApp| P
  N8N -->|SELECT sobre vistas| DB
```

### 4.2 Componentes

| Componente | Decisión | Detalle |
|---|---|---|
| Sistema operativo | Ubuntu 24.04 LTS arm64 | Imagen de plataforma OCI; actualizaciones de seguridad automáticas (`unattended-upgrades`) |
| Orquestación | Docker Compose v2 | Un archivo `compose.yaml` por colegio; variables en `.env` fuera del repositorio |
| Imagen de aplicación | `ghcr.io/andresalberdi/sis-preescolar-gibbon:<versión-gibbon>-<rev>` | Construida en GitHub Actions con `buildx` para `linux/arm64` y `linux/amd64` (el amd64 sirve para el ThinkPad). Contiene el *Install Bundle* oficial verificado por suma de control y los módulos propios |
| Web | Nginx (imagen oficial) | Solo escucha en la red interna de Docker; `client_max_body_size 95m` (bajo el límite de 100 MB de Cloudflare Free) |
| PHP | PHP-FPM 8.3 | Extensiones requeridas + `pdo_mysql`, `opcache`, `redis`; `display_errors=Off`; `pm = dynamic`, `pm.max_children = 10` |
| Base de datos | MariaDB 11.4 LTS | `innodb_buffer_pool_size = 1G`; colación de la base según el instalador de Gibbon (`utf8mb3_general_ci`); usuario de aplicación sin privilegios globales |
| Sesiones / caché | Valkey 8 | Sesiones PHP fuera del disco; 128 MB |
| Tareas programadas | Contenedor `scheduler` (cron) | Ejecuta las tareas CLI de Gibbon (notificaciones, mensajería, procesos programados; inventario exacto a confirmar en la PoC) y el *worker* del módulo `Eventos` |
| Borde | Cloudflare Free + Tunnel | Sin puertos 80/443 abiertos en la VCN; **Cloudflare Access** (Zero Trust Free, hasta 50 usuarios) delante de cualquier consola técnica que se publique, por ejemplo un administrador de base de datos |
| Correo | OCI Email Delivery | SPF, DKIM y DMARC en el dominio; Brevo Free como respaldo |
| Almacenamiento | Block volume de 100 GB | `uploads/` de Gibbon y datos de MariaDB separados del disco de arranque |

### 4.3 Dimensionamiento de memoria (VM de 12 GB, un colegio)

| Componente | Asignación |
|---|---|
| SO + cloudflared + agentes OCI | 1,0 GB |
| MariaDB (buffer pool 1 GB + overhead) | 1,5 GB |
| PHP-FPM (10 × ~100 MB) + OPcache 128 MB | 1,2 GB |
| Nginx + Valkey + scheduler | 0,4 GB |
| **Subtotal residente** | **≈ 4,1 GB (34 %)** |
| Caché de páginas del SO / margen para más colegios | ≈ 7,9 GB |

El uso residente de memoria supera el 20 %, por lo que no se cumple el criterio de inactividad de OCI (debe darse CPU, red **y** memoria por debajo del 20 % durante 7 días). Aun así se mantiene el *watchdog* y la alarma de Monitoring del ADR-001 (R2), porque en vacaciones escolares la CPU y la red caen.

### 4.4 Estructura del repositorio de despliegue

```
sis-preescolar/
├── docker/
│   ├── gibbon/Dockerfile          # PHP-FPM 8.3 + bundle Gibbon + módulos
│   ├── nginx/default.conf
│   └── mariadb/conf.d/gibbon.cnf
├── modules/                       # módulos Gibbon propios (GPL-3)
│   ├── QRCobros/
│   ├── Eventos/
│   └── Portafolio/
├── deploy/
│   ├── compose.yaml
│   ├── .env.example
│   └── colegios/ceami.env.example
├── ops/                           # respaldo, restauración, watchdog
└── docs/
```

---

## 5. Módulos propios e integraciones

Los módulos siguen el formato de módulos de Gibbon (`manifest.php`, tablas propias con prefijo, permisos por rol) y **no modifican el núcleo**, para poder actualizar Gibbon sin bifurcarlo (mitiga R-G1). Se publican bajo GPL-3.0, la misma licencia de Gibbon.

### 5.1 `QR Cobros` (Finance → ManejoQRSimple)

| Flujo | Disparador | Mecanismo | Controles |
|---|---|---|---|
| Emisión | Factura de Finance pasa a *Issued* | El módulo llama a la API de ManejoQRSimple, guarda `qr_id`, monto, vencimiento e imagen del QR asociada a la factura | Idempotencia por `invoice_id`; reintentos con *backoff* exponencial; el monto se toma de Gibbon, nunca del cliente |
| Visualización | El padre abre la factura | Se muestra el QR y el estado | Solo la familia titular de la factura |
| Confirmación | Webhook de ManejoQRSimple | Endpoint del módulo marca la factura como *Paid* y registra el pago | Firma HMAC-SHA256, ventana de tiempo de 5 min, `payment_id` único, comparación de monto, registro de auditoría |
| Conciliación | Diaria (scheduler) | Consulta a ManejoQRSimple los pagos del día y compara | Reporte de diferencias a administración |

El contrato de la API de ManejoQRSimple se documenta en ese proyecto; aquí solo se consume. **Para la PoC se usa un *mock*** con el mismo contrato.

### 5.2 `Eventos` (webhooks salientes hacia NovuChat)

- Gibbon no expone API REST, así que el módulo registra eventos de dominio en una tabla de salida (*outbox*) dentro de la misma transacción del cambio, y el *worker* del scheduler los entrega a n8n.
- Eventos iniciales: `asistencia.ausente`, `planner.entrada_publicada`, `informe.publicado`, `factura.emitida`, `factura.vencida`, `factura.pagada`.
- Carga útil mínima: tipo de evento, identificadores opacos y un **enlace autenticado** a Gibbon. **Nunca** se envían nombres de niños, fotos ni datos médicos en el mensaje de WhatsApp.
- Seguridad: firma HMAC por colegio, reintentos con *backoff* y cola de mensajes fallidos (*dead letter*) visible para administración.

### 5.3 Consultas del asistente IA (NovuChat)

- n8n consulta **vistas SQL de solo lectura** filtradas por familia (`v_familia_asistencia`, `v_familia_facturas`, `v_familia_informes`), con un usuario de MariaDB que solo tiene `SELECT` sobre esas vistas.
- La conexión viaja por la red privada (n8n en la misma VCN o por Cloudflare Tunnel con Access *service token*); MariaDB nunca se expone a Internet.
- Antes de responder, n8n valida que el número de WhatsApp coincida con un tutor registrado en la ficha familiar.

### 5.4 `Portafolio` (por niño)

- Evidencias (fotos, videos cortos, observaciones) asociadas a un niño y a campos de desarrollo del currículo de nivel inicial; se pueden incorporar a los informes de Reports.
- Visibilidad estricta: solo la familia del niño y el personal asignado a la sala. Las fotos grupales se publican en el Planner de la sala, no en el portafolio individual.
- Se prioriza **después** de la PoC: primero se valida si Planner + Markbook cubren la necesidad sin desarrollo (criterio C3 de la PoC).

---

## 6. Seguridad y protección de datos de menores

| Control | Implementación |
|---|---|
| Superficie expuesta | Solo Cloudflare Tunnel; VCN sin ingreso público excepto SSH por OCI Bastion |
| Autenticación | Contraseñas fuertes y política de bloqueo de Gibbon; acceso con Google (OAuth) de la cuenta del colegio para el personal, **a validar en la PoC**; MFA para cuentas de dirección y administración |
| Autorización | Roles de Gibbon con mínimo privilegio; revisión trimestral de permisos |
| Archivos | `uploads/` sin listado de directorios; verificación de si Gibbon sirve archivos con control de sesión o por URL directa (**riesgo R-P1, criterio C8 de la PoC**); si son URLs directas, Nginx con `internal` + controlador autenticado en el módulo Portafolio |
| Consentimiento | Campo de consentimiento de imagen por niño; el módulo `Eventos` y el Portafolio lo respetan |
| Cifrado | TLS en el borde y en el Tunnel; respaldos cifrados con restic; secretos en `.env` con permisos 600 y copia en OCI Vault |
| Trazabilidad | Registro de accesos de Gibbon + logs de Nginx enviados a OCI Logging (gratuito hasta 10 GB/mes) |
| Endurecimiento | CIS básico en Ubuntu, `fail2ban` para SSH, OCI Vulnerability Scanning, imagen escaneada con Trivy en CI |
| Marco legal | Consentimiento informado firmado por los tutores, minimización, retención definida y derecho de supresión (CPE art. 130, Ley 548). Revisión legal antes de producción |

---

## 7. Operación

| Tema | Decisión |
|---|---|
| Respaldos | Diario: `mariadb-dump --single-transaction` + `uploads/` con restic a Object Storage (retención 7 diarios, 4 semanales, 6 mensuales). Semanal: copia cifrada a Google Drive de `ceami.bo` |
| Restauración | Prueba trimestral en un stack temporal; RTO 4 h, RPO 24 h |
| Actualizaciones | Gibbon publica dos versiones por año (abril y noviembre). Se actualiza en un stack de *staging* en la misma VM con una copia de la base, y luego en producción. Imagen etiquetada por versión para poder volver atrás |
| Monitoreo | OCI Monitoring (CPU, memoria, disco), chequeo HTTP externo gratuito, alerta de respaldo fallido por correo/WhatsApp |
| FinOps | OCI Budgets con alerta a USD 1, etiquetas `cliente=<colegio>`, reporte mensual consolidado |
| Contingencia | Si OCI reduce de nuevo el Always Free o cierra la cuenta: runbook de migración en menos de 4 h a un VPS ARM de pago (ADR-001 R1) |

---

## 8. Costos estimados (USD/mes, un colegio)

| Concepto | Piloto | Contingencia (sin OCI free) |
|---|---|---|
| Cómputo, almacenamiento, egreso, correo, respaldos | 0 (Always Free) | 5–9 |
| Borde (Cloudflare Free) | 0 | 0 |
| Dominio | 1–6 | 1–6 |
| WhatsApp (NovuChat) | Según el proyecto NovuChat | Igual |
| **Total infraestructura** | **≈ 1–6** | **≈ 6–15** |

Esfuerzo de construcción estimado (ANL-001 §1.6, opción B): **214 h iniciales** (despliegue 24, configuración 40, `QR Cobros` 60, `Eventos` + NovuChat 50, `Portafolio` 40) y 4 h/mes de operación.

---

## 9. Decisiones

| ID | Decisión |
|---|---|
| D1 | OCI Always Free A1 2 OCPU / 12 GB, Ubuntu 24.04 arm64, región *home* cercana a Bolivia (se mantiene del ADR-001) |
| D2 | Gibbon v30 estable desde el *Install Bundle* oficial; paso a v31 tras validarlo en *staging* |
| D3 | PHP-FPM 8.3 + Nginx + **MariaDB 11.4 LTS** + Valkey, en Docker Compose con imagen propia multi-arquitectura en GHCR |
| D4 | Cloudflare Free + Tunnel; sin puertos web abiertos |
| D5 | OCI Email Delivery como canal principal de correo y Brevo Free como respaldo |
| D6 | Respaldos 3-2-1 con restic y prueba de restauración trimestral |
| D7 | Cobros: módulo propio `QR Cobros` sobre Finance, integrado con ManejoQRSimple (Gibbon es el sistema de registro de facturas; ManejoQRSimple, el de pagos) |
| D8 | Comunicación con padres: WhatsApp vía NovuChat mediante el módulo `Eventos` (patrón *outbox*); sin datos sensibles en los mensajes |
| D9 | Asistente IA de NovuChat con acceso de solo lectura a vistas SQL filtradas por familia |
| D10 | Módulos propios sin modificar el núcleo de Gibbon, bajo GPL-3.0 |
| D11 | **Abierta:** tenencia multi-colegio. Opción A: una tenancy OCI por colegio, titular el colegio (aislamiento legal, recomendado para el piloto). Opción B: una tenancy del operador con un stack por colegio (densidad 3–4 colegios por VM). Se decide al incorporar el segundo colegio |
| D12 | Moodle fuera de alcance; si se activa la etapa de escalamiento, se integra por SSO (OIDC) y sincronización Gibbon → Moodle (ANL-001 opción C) |

---

## 10. Riesgos

| ID | Riesgo | Prob. | Impacto | Mitigación |
|---|---|---|---|---|
| R-G1 | Equipo núcleo de Gibbon pequeño | Media | Alto | Módulos desacoplados, versión fijada en la imagen, posibilidad de bifurcar (GPL-3) |
| R-G2 | Incompatibilidad con MariaDB 11.4 | Media | Medio | Criterio C7 de la PoC; alternativa MySQL 8.4 LTS |
| R-G3 | Integraciones dependen de módulos propios | Alta | Medio | Patrón *outbox*, pruebas de contrato con n8n y con el *mock* de ManejoQRSimple |
| R-G4 | Traducción al español incompleta | Media | Bajo | Revisión en la PoC; ajustes en el archivo de idioma local |
| R-G5 | Sin push nativo | Alta | Bajo | WhatsApp como canal principal; PWA a futuro |
| R-P1 | Fotos de menores accesibles por URL directa | Media | Crítico | Criterio C8 de la PoC; controlador autenticado si hace falta |
| R-O1 | Reclamación por inactividad de OCI | Baja | Alto | Memoria residente > 20 %, *watchdog*, upgrade a PAYG con presupuesto |
| R-O2 | "Out of host capacity" al crear la A1 | Alta en algunas regiones | Medio | Reintentos con OCI CLI; PoC en el ThinkPad mientras tanto |
| R-O3 | Restricciones de tarjetas bolivianas en el alta de OCI | Media | Bloqueante | Tarjeta de crédito física con consumo internacional habilitado (guía 01, Fase 0) |

---

## 11. Siguientes pasos

1. Ejecutar la [PoC-001](../planes/PoC-001-gibbon-2-semanas.md) y registrar resultados.
2. Pasar este ADR a **Aceptado** (o ajustarlo) con la evidencia de la PoC.
3. Redactar la **Guía 02: puesta en marcha de Gibbon para CEAMI**, reutilizando las Fases 0 y 1 de la guía 01.
4. Especificar el contrato de API entre `QR Cobros` y ManejoQRSimple con el equipo de ese proyecto.
