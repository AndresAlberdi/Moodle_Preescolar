# ADR-001: Implementación de Moodle Preescolar al menor costo

| Campo | Valor |
|---|---|
| Estado | **Superado** por [ADR-002](ADR-002-nucleo-gibbon.md) el 2026-12-13 (la aplicación núcleo pasa a ser Gibbon; Moodle queda para una etapa posterior) |
| Fecha | 2026-12-11 |
| Alcance | Primera instancia, cliente piloto CEAMI (titular de cuentas: `ceami.bo@gmail.com`) |
| Relacionados | ManejoQRSimple, NovuChat (n8n + Gemini), seguridad, FinOps |

---

> **⚠️ Documento superado (2026-12-13).** Por decisión de Andres, la plataforma **no** se implementa sobre Moodle: el núcleo es **Gibbon** ([ADR-002](ADR-002-nucleo-gibbon.md)). Este ADR se conserva como antecedente. Siguen siendo referencia válida, sujeta a revalidación en la arquitectura Gibbon: §3 (free tiers verificados), la elección de OCI Always Free A1, Cloudflare Free + Tunnel, OCI Email Delivery y la estrategia de respaldos. Lo específico de Moodle (PHP 8.3 + PostgreSQL 17 para Moodle, `paygw_bank`/`paygw_qrsimple`, Moodle App) aplica solo si se activa la etapa de escalamiento a Moodle.

## 1. Resumen ejecutivo

**Decisión recomendada:** desplegar **Moodle 5.3 LTS** en **una VM Oracle Cloud (OCI) Always Free Ampere A1 (2 OCPU / 12 GB)**, en la región *home* más cercana a Bolivia, con **Docker Compose** (Nginx + PHP‑FPM 8.3 + PostgreSQL 17 + Valkey/Redis), **Cloudflare Free** como borde (DNS, TLS, CDN, WAF básico, sin puertos SSH expuestos), **OCI Email Delivery** (3.000 correos/mes gratis) para correo transaccional, respaldos en **OCI Object Storage + copia externa** y la **app oficial Moodle** para móviles.

Los pagos bolivianos **no se resuelven con un plugin existente**: se propone el subsistema de pagos de Moodle con `paygw_bank` (comprobante manual) para el piloto y, en una segunda fase, un plugin propio `paygw_qrsimple` que delegue en **ManejoQRSimple**. Las mensualidades (pensiones) se gestionan fuera de Moodle (ManejoQRSimple) y Moodle solo refleja el estado.

**Costo estimado del piloto:** **USD 0 a 6/mes** (el único costo inevitable es el dominio). Ver §6.

> **Cambio importante verificado (jun‑2026):** Oracle **redujo a la mitad** el Always Free de Ampere A1: de 4 OCPU / 24 GB a **2 OCPU / 12 GB** (1.500 OCPU‑h y 9.000 GB‑h por mes), vigente desde el 15‑jun‑2026 y sin anuncio formal. Toda la planificación de este documento usa el límite nuevo. Fuentes: [OCI Always Free Resources](https://docs.oracle.com/en-us/iaas/Content/FreeTier/resourceref.htm), [InfoQ, jul‑2026](https://infoq.com/news/2026/07/oracle-cloud-free-tier-limits/).

---

## 2. Contexto y requisitos

### 2.1 Usuarios y uso esperado (piloto)
- Roles: dirección, administración, maestras/os, **padres/tutores** (los niños de preescolar normalmente **no** inician sesión; los padres consultan avance mediante el rol *Parent/Mentor*).
- Escala estimada piloto: 50–300 usuarios registrados, concurrencia pico < 60 (entrega de informes, inicio de gestión).
- Contenido: fotos, videos cortos, fichas, actividades, informes trimestrales cualitativos, asistencia.
- Acceso móvil prioritario (padres): app Moodle + web responsiva.

### 2.2 Requisitos técnicos de Moodle (verificados)

| Versión | Lanzamiento | PHP | PostgreSQL | MariaDB | MySQL | Notas |
|---|---|---|---|---|---|---|
| 5.1 | 06‑oct‑2025 | ≥ 8.2 | ≥ 15 | ≥ 10.11 | ≥ 8.4 | Fuera de soporte de bugs |
| **5.3 (LTS)** | **05‑oct‑2026** | **≥ 8.3** (8.4 ok) | **≥ 17** | ≥ 11.4 | ≥ 8.4 | **Recomendada** |

Desde 5.1 el *document root* debe apuntar a `/public`; se requieren `sodium` y `max_input_vars ≥ 5000`. Oracle Database ya no está soportado (descarta Autonomous DB). Fuentes: [Moodle 5.1](https://moodledev.io/general/releases/5.1), [Moodle 5.3](https://moodledev.io/general/releases/5.3).

> Implicación: Ubuntu 24.04 trae PHP 8.3 (ok) pero PostgreSQL 16 (insuficiente). Hay que usar el repositorio PGDG o contenedores. Esto pesa a favor de contenedores (§4.2).

### 2.3 Restricciones del negocio
- Priorizar **always‑free**; costo marginal por colegio adicional cercano a cero.
- Titularidad de las cuentas a nombre del cliente (`ceami.bo@gmail.com`).
- Integración con ManejoQRSimple (cobros QR), NovuChat (WhatsApp / IA), seguridad y FinOps.

---

## 3. Free tiers vigentes (verificados al 2026‑12‑11)

### 3.1 Oracle Cloud (OCI) Always Free — home region
| Recurso | Límite |
|---|---|
| Ampere A1 Flex | **2 OCPU / 12 GB RAM** (1.500 OCPU‑h + 9.000 GB‑h/mes) |
| AMD E2.1.Micro | 2 VMs de 1/8 OCPU, 1 GB RAM c/u |
| Block Volume | **200 GB** total (boot + datos); 5 backups de volumen |
| Object Storage | 20 GB (cuenta solo‑free) / 10+10+10 GB por tier (cuenta pagada); 50.000 requests/mes |
| Egreso | **10 TB/mes** |
| Load Balancer | 1 flexible 10 Mbps |
| MySQL HeatWave | 1 sistema standalone, 50 GB + 50 GB backup |
| Email Delivery | **3.000 correos/mes** |
| Reclamación por inactividad | En 7 días: CPU p95 < 20 %, red < 20 % **y** memoria < 20 % (A1) |

Fuente: [docs.oracle.com – Always Free Resources](https://docs.oracle.com/en-us/iaas/Content/FreeTier/resourceref.htm), [OCI Free Tier FAQ](https://www.oracle.com/uk/cloud/free/faq/).

### 3.2 Google Cloud Free Tier
| Recurso | Límite |
|---|---|
| Compute | 1 `e2-micro` (≈2 vCPU compartidas *burst*, **1 GB RAM**) solo en us‑west1/us‑central1/us‑east1 |
| Disco | 30 GB‑mes estándar |
| Egreso de VM | **1 GB/mes** |
| Cloud Storage | 5 GB‑mes (regiones US) |
| Cloud SQL | Sin free tier (solo prueba de 30 días) |

Fuente: [Google Cloud – Free cloud features](https://docs.cloud.google.com/free/docs/free-cloud-features.md.txt).

### 3.3 Otros servicios relevantes
| Servicio | Free | Uso propuesto |
|---|---|---|
| Moodle App (plan Free) | **50 dispositivos activos con push**, sin branding | App móvil de padres/maestros ([Moodle app plans](https://docs.moodle.org/en/Moodle_app_plans)) |
| Cloudflare Free | DNS, proxy/CDN, TLS, WAF básico, Tunnel | Borde |
| Brevo Free | 300/día (~9.000/mes), sello "Sent with Brevo" | Correo de respaldo ([hackceleration](https://hackceleration.com/labs/free/transactional-email)) |
| Google Drive de `ceami.bo` | 15 GB (compartidos con Gmail) | Copia externa de respaldos cifrados |

---

## 4. Alternativas evaluadas

### 4.1 Proveedor / hosting

| Criterio | **OCI Always Free A1** | GCP e2-micro free | VPS económico (Hetzner CAX11 u otro) | MoodleCloud (SaaS) |
|---|---|---|---|---|
| CPU/RAM | 2 OCPU / 12 GB | 2 vCPU burst / 1 GB | 2 vCPU / 4 GB | Gestionado |
| ¿Corre Moodle 5.3 + PG17 con holgura? | **Sí** | **No** (1 GB es insuficiente para PHP‑FPM + PG + caché) | Sí, justo | Sí |
| Egreso | 10 TB | 1 GB (inviable con fotos/video) | 20 TB aprox. | Incluido |
| Latencia desde Bolivia | Baja (Santiago / São Paulo) | Alta (EE.UU.) | Alta (Europa/EE.UU.) | Variable |
| Costo mensual | **USD 0** | 0 (pero no sirve) | ~USD 5–8 *(verificar)* | Desde decenas USD/mes, límites de usuarios *(verificar)* |
| Control (plugins propios de pago/integraciones) | Total | Total | Total | **Limitado** (no admite plugins arbitrarios) |
| Riesgos | Capacidad A1 escasa, reclamación, cambios unilaterales (ya ocurrió) | — | Costo fijo | Lock‑in, sin plugin de pagos Bolivia |

**Decisión:** OCI A1 como primario. GCP se usa **para lo que sí aporta gratis**: Gemini/NovuChat y, opcionalmente, almacenamiento externo de respaldos. Un VPS económico queda como **plan de contingencia** documentado (§8, R1).

### 4.2 Contenedores vs. instalación nativa

| Criterio | **Docker Compose** | Nativa (apt) |
|---|---|---|
| PHP 8.3 + PostgreSQL 17 en Ubuntu 24.04 ARM | Imágenes oficiales `php`, `postgres:17`, `nginx`, `valkey` (todas multi‑arch arm64) | Requiere repo PGDG; PHP del sistema |
| Varios colegios en la misma VM | Un *stack* por colegio (red, DB y volumen aislados) | Vhosts y pools FPM compartidos, más frágil |
| Actualizaciones / rollback | Por tag de imagen; reversible | apt + backups; menos trazable |
| Portabilidad a otro proveedor (contingencia R1) | `docker compose up` en cualquier VM | Reinstalación manual |
| Overhead | Despreciable con 12 GB | Mínimo |
| Imagen Moodle oficial | **No existe** para producción; Bitnami dejó de ser gratuito en 2025 → **imagen propia** en GHCR | N/A |

**Decisión:** Docker Compose con imagen propia `ghcr.io/andresalberdi/moodle-preescolar` (PHP 8.3‑FPM + extensiones Moodle + código Moodle 5.3 + plugins fijados por versión). Kubernetes (OKE) se descarta: agrega complejidad sin beneficio a esta escala.

### 4.3 Base de datos

| Opción | Pros | Contras | Decisión |
|---|---|---|---|
| **PostgreSQL 17 en la misma VM** | Motor preferido por Moodle, rendimiento, portabilidad, sin latencia de red | Backups a cargo nuestro | **Elegida** |
| MySQL HeatWave Always Free (gestionado) | Backups gestionados, libera RAM de la VM | 1 sola instancia por tenancy (no escala a varios colegios), lock‑in OCI; confirmar que la versión sea ≥ 8.4 | Alternativa si se quiere DB gestionada |
| Autonomous DB | Gratis | **Oracle DB no soportado por Moodle 5.x** | Descartada |

### 4.4 Almacenamiento y respaldos
- **Boot volume 50 GB** + **Block volume 100 GB** para `moodledata` y datos de PostgreSQL. Reserva de 50 GB dentro de los 200 GB para crecimiento o un segundo colegio.
- **Respaldos (regla 3‑2‑1):**
  1. Diario: `pg_dump` + `moodledata` incremental (restic) → **OCI Object Storage** (retención 7 diarios / 4 semanales / 3 mensuales, dentro de 20 GB).
  2. Semanal: copia restic **cifrada** → Google Drive de `ceami.bo` vía rclone (o Cloudflare R2, verificar free tier).
  3. Mensual: backup de bloque OCI (máx. 5 en free).
- **Prueba de restauración trimestral** obligatoria (sin restauración probada no hay respaldo).

### 4.5 Correo transaccional
| Opción | Límite | Decisión |
|---|---|---|
| **OCI Email Delivery** | 3.000/mes, requiere SPF + DKIM | **Primario** |
| Brevo Free | 300/día | Respaldo / picos |
| Gmail SMTP de `ceami.bo` | ~500/día, app passwords, riesgo de bloqueo | **No usar** |

Mitigación de volumen: en Moodle activar *digest* de foros por defecto y canalizar avisos operativos por **WhatsApp vía NovuChat** (§5.3).

### 4.6 Borde: TLS, dominio, CDN
- **Cloudflare Free** delante del sitio: TLS *Full (strict)* con certificado de origen Cloudflare (15 años), caché de estáticos (`/theme/`, `/lib/`, `pluginfile.php` con cuidado), WAF básico, reglas de rate limit.
- **Cloudflare Tunnel** (`cloudflared`) en lugar de abrir 80/443: la VM **no expone puertos HTTP** a Internet; SSH solo vía **OCI Bastion** o IP fija.
- Restricción conocida: en el plan Free el cuerpo de una petición está limitado a **100 MB** → fijar en Moodle `maxbytes = 100 MB`; videos grandes van a YouTube/Drive no listado y se enlazan.
- **Dominio:** `.com.bo` cuesta ~USD 63–69/año en revendedores ([OVHcloud](https://www.ovhcloud.com/es/domains/tld/combo/)); conviene cotizar directo en [NIC.bo](https://nic.bo). Alternativa económica: `.com` (~USD 10–12/año) o un subdominio de un dominio que Andres ya tenga (`ceami.<dominio>`). `edu.bo` exige acreditación institucional.

### 4.7 Región home de OCI (decisión irreversible)
La región home **no se puede cambiar** y los recursos Always Free solo existen allí. Candidatas: **sa‑saopaulo‑1**, **sa‑santiago‑1**, **sa‑vinhedo‑1**. Recomendación: la que muestre **capacidad A1 disponible** al momento del alta; por cercanía a Bolivia ambas (Santiago y São Paulo) ofrecen latencias del orden de 40–80 ms *(estimado, medir con `ping`/`mtr` desde la red del colegio)*.

---

## 5. Arquitectura objetivo

### 5.1 Diagrama

```mermaid
flowchart LR
  subgraph Usuarios
    P[Padres - App Moodle / navegador]
    M[Maestras]
    D[Dirección / Administración]
  end
  P & M & D -->|HTTPS| CF[Cloudflare Free<br/>DNS + TLS + CDN + WAF]
  CF -->|Tunnel saliente| CFD

  subgraph OCI["OCI Always Free - home region (tenancy ceami.bo)"]
    subgraph VM["VM A1 Flex 2 OCPU / 12 GB - Ubuntu 24.04 arm64"]
      CFD[cloudflared] --> NGX[Nginx]
      NGX --> PHP[PHP-FPM 8.3<br/>Moodle 5.3 LTS]
      PHP --> PG[(PostgreSQL 17)]
      PHP --> VK[(Valkey: sesiones + MUC)]
      CRON[Moodle cron + adhoc tasks]
      BK[restic / pg_dump]
    end
    BV[(Block Volume 100 GB<br/>moodledata + pgdata)]
    OS[(Object Storage<br/>respaldos)]
    ED[Email Delivery<br/>3.000/mes]
    MON[Monitoring + Budgets + Bastion]
  end
  VM --- BV
  BK --> OS
  BK -.cifrado semanal.-> GD[(Google Drive ceami.bo)]
  PHP --> ED
  PHP <-->|Web services REST + webhooks| QR[ManejoQRSimple<br/>QR bancos Bolivia]
  PHP <-->|Eventos / WS| NC[NovuChat<br/>n8n + Gemini + WhatsApp]
  P -.push.-> MAPP[Moodle App Free<br/>50 dispositivos push]
```

### 5.2 Dimensionamiento de memoria (12 GB)
| Componente | Asignación |
|---|---|
| SO + cloudflared + agentes | 1,0 GB |
| PostgreSQL 17 (`shared_buffers` 2 GB, `effective_cache_size` 6 GB) | 2,5 GB residentes |
| PHP‑FPM (`pm.max_children` 16 × ~128 MB) | 2,0 GB |
| OPcache (256 MB) + Valkey (512 MB) | 0,8 GB |
| Cache de páginas del SO | resto (~5 GB) |

Uso de memoria residente previsto > 40 %, lo que **por sí solo evita** el criterio de inactividad (memoria < 20 %) de OCI. Aun así se agrega un *watchdog* (§8, R2).

### 5.3 Integraciones
| Integración | Mecanismo | Fase |
|---|---|---|
| **Pagos de inscripción / cursos** (subsistema de pagos Moodle) | Piloto: `paygw_bank` (transferencia/QR estático + comprobante + aprobación) | 1 |
| | Plugin propio `paygw_qrsimple`: genera QR dinámico vía API de ManejoQRSimple, confirma por webhook firmado (HMAC) e idempotente | 2 |
| **Mensualidades/pensiones** | Fuera de Moodle (ManejoQRSimple es el sistema de registro). Moodle solo consume estado (campo de perfil o *cohort* "al día") vía web service | 2 |
| **NovuChat (WhatsApp + Gemini)** | n8n consume Moodle Web Services (token de servicio con capacidades mínimas) y eventos (*observers* / plugin `local_webhooks`) para avisos a padres: tareas, informes publicados, asistencia. **Sustituye/complementa el push** y evita el límite de 50 dispositivos | 2 |
| **Seguridad** | Cloudflare WAF, Tunnel, MFA nativo de Moodle (`tool_mfa`) para personal, OCI Vulnerability Scanning, Bastion, CIS hardening de Ubuntu | 1 |
| **FinOps** | OCI Budgets (alerta a USD 1), etiquetas `cliente=ceami`, reporte mensual de consumo; panel consolidado multi‑cliente en fase 3 | 1 |

### 5.4 Configuración funcional clave para preescolar
- Rol **Parent/Mentor** (asignado en el contexto del usuario del niño) para que el padre vea calificaciones, insignias, asistencia y retroalimentación del hijo.
- `mod_attendance` (asistencia), **Insignias** y **Competencias** para logros por campos de saber, **Report builder** (core) para informes de dirección.
- Categorías por gestión/sala; cohortes por familia; plantilla de curso estándar por sala.
- Tema Boost personalizado (colores CEAMI) y textos en español Bolivia.

---

## 6. Costos estimados (USD/mes)

| Concepto | Piloto (≤ 50 dispositivos app) | Crecimiento (≤ 300 usuarios, > 50 dispositivos) | Contingencia (sin OCI free) |
|---|---|---|---|
| Cómputo + almacenamiento + egreso | 0 (Always Free) | 0 | ~5–8 (VPS ARM 4 GB) *(verificar)* |
| Base de datos | 0 (en VM) | 0 | 0 |
| Respaldos | 0 (Object Storage free + Drive) | 0 | ~1 |
| Correo | 0 (OCI 3.000/mes) | 0 (+ Brevo) | 0 |
| Borde (Cloudflare) | 0 | 0 | 0 |
| Dominio | ~1 (`.com`) a ~6 (`.com.bo`) | igual | igual |
| Moodle App | 0 (Free) | 0 si avisos van por WhatsApp; si no, plan Pro *(cotizar en el Apps Portal)* | igual |
| WhatsApp (NovuChat) | según proyecto NovuChat | según conversaciones | — |
| **Total** | **≈ USD 1–6** | **≈ USD 1–6 + WhatsApp** | **≈ USD 7–15** |

Nota PAYG: actualizar la cuenta a *Pay As You Go* no cobra recursos Always Free; solo se factura lo que exceda los límites. Con presupuestos y cuotas (*quotas/compartments*) el costo real esperado sigue siendo 0.

---

## 7. Decisiones

1. **D1** – OCI Always Free A1 2 OCPU / 12 GB, una VM, región home cercana a Bolivia (elegir según disponibilidad A1 al registrarse).
2. **D2** – Moodle **5.3 LTS** en **Docker Compose** con imagen propia en GHCR.
3. **D3** – PostgreSQL 17 + Valkey en la misma VM; `moodledata` y `pgdata` en block volume separado del boot.
4. **D4** – Cloudflare Free con Tunnel; sin puertos web abiertos en OCI.
5. **D5** – OCI Email Delivery primario, Brevo de respaldo.
6. **D6** – Respaldos 3‑2‑1 con restic (Object Storage + Google Drive cifrado) y prueba de restauración trimestral.
7. **D7** – Pagos: `paygw_bank` en piloto; `paygw_qrsimple` (ManejoQRSimple) en fase 2; pensiones fuera de Moodle.
8. **D8** – Notificaciones a padres principalmente por WhatsApp (NovuChat); app Moodle Free como canal secundario.
9. **D9** – **Upgrade a PAYG** de la tenancy (con presupuesto de USD 1 y alertas) una vez estable, para reducir riesgo de reclamación y mejorar disponibilidad de capacidad A1.
10. **D10** – Modelo multi‑cliente: **una tenancy OCI por colegio**, titular el colegio (replica el patrón CEAMI). Costo marginal ≈ 0 y aislamiento contractual/legal de datos de menores.

---

## 8. Riesgos y mitigaciones

| # | Riesgo | Prob. | Impacto | Mitigación |
|---|---|---|---|---|
| R1 | Oracle vuelve a reducir el Always Free o termina la cuenta | Media (ya ocurrió en 2026) | Alto | Todo en Compose + respaldos externos ⇒ **runbook de migración < 4 h** a VPS de pago; probarlo una vez al año |
| R2 | Reclamación por inactividad (vacaciones escolares) | Baja (memoria > 20 %) | Alto | Memoria residente > 20 % por diseño; alarma de Monitoring si CPU p95 < 20 % 5 días; PAYG (D9) |
| R3 | "Out of host capacity" al crear la A1 | Alta en algunas regiones | Medio | Reintentar en otros AD/horarios, script de reintento con OCI CLI, o PAYG |
| R4 | Tarjeta boliviana rechazada en la verificación (restricciones de consumo en USD, tarjetas prepago/virtuales no aceptadas) | Media | Bloqueante | Usar tarjeta de crédito física con consumo internacional habilitado; avisar al banco del *hold* temporal |
| R5 | Límite 50 dispositivos push (App Free) | Alta al crecer | Medio | WhatsApp vía NovuChat (D8); presupuesto de plan Pro solo si el cliente lo exige |
| R6 | Límite 100 MB por petición en Cloudflare Free | Media | Bajo | `maxbytes` 100 MB; videos en plataforma externa |
| R7 | Pérdida de datos | Baja | Crítico | 3‑2‑1, cifrado, restauración probada, `pg_dump` + WAL opcional |
| R8 | Datos personales de menores | — | Alto (reputacional/legal) | Consentimiento informado de padres, mínima recolección, roles mínimos, MFA para personal, cifrado de respaldos, política de retención; revisar normativa boliviana vigente con asesoría legal |
| R9 | Monocultivo de una sola VM (sin HA) | Media | Medio | RTO objetivo 4 h / RPO 24 h aceptables para preescolar; documentarlo en el SLA con el cliente |
| R10 | Plugins de terceros sin soporte para 5.3 | Media | Medio | Fijar versiones; probar en *staging* (segundo stack en la misma VM) antes de actualizar |

---

## 9. Plan de puesta en marcha

Detalle operativo e interactivo en [`docs/guias/01-puesta-en-marcha-ceami.md`](../guias/01-puesta-en-marcha-ceami.md).

| Fase | Entregable | Duración estimada |
|---|---|---|
| 0. Cuentas y decisiones | Tenancy OCI de CEAMI, Cloudflare, dominio, GitHub | 1–2 días |
| 1. Infraestructura | VCN, VM A1, block volume, Bastion, budgets | 1 día |
| 2. Plataforma | Imagen Moodle 5.3, Compose, Tunnel, TLS, correo, cron, respaldos | 2–3 días |
| 3. Configuración funcional | Roles (Parent), categorías, plantilla de curso, asistencia, informes, app | 3–5 días |
| 4. Piloto | 1 sala + familias voluntarias, `paygw_bank` | 2–4 semanas |
| 5. Integraciones | NovuChat (WhatsApp), `paygw_qrsimple`, FinOps | iterativo |
