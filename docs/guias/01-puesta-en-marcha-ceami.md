# Guía 01: Puesta en marcha de la instancia piloto CEAMI

Referencia de decisiones: [ADR-001](../arquitectura/ADR-001-implementacion-menor-costo.md) (**superado**) y [ADR-002](../arquitectura/ADR-002-nucleo-gibbon.md).

> **⚠️ Vigencia parcial (2026-12-13).** El núcleo es **Gibbon**, no Moodle. Las **Fases 0 y 1** (cuentas, OCI, Cloudflare, red, instancia A1, endurecimiento) siguen aplicando. La **Fase 2** (plataforma Moodle) y las partes Moodle de las Fases 3 a 5 **no aplican**; se reemplazarán por una guía Gibbon una vez aprobada su arquitectura.

**Convenciones**
- 🔐 **Paso crítico / irreversible**: detenerse, verificar y confirmar antes de continuar.
- 👤 **Lo hace la persona titular** con la cuenta `ceami.bo@gmail.com` (Claude no puede iniciar sesión en ella).
- 🛠️ Lo puede ejecutar Andres o el equipo técnico (o Claude vía repositorio/CI).
- ✅ Punto de verificación: no avanzar si no se cumple.

---

## Fase 0 · Cuentas y decisiones previas

### 0.1 👤 Endurecer la cuenta Google `ceami.bo@gmail.com`
1. Activar **verificación en 2 pasos** (preferir llave de seguridad o app Authenticator, no SMS).
2. Registrar teléfono y correo de recuperación **institucionales** (no personales de un empleado).
3. Generar y guardar los **códigos de respaldo** en el gestor de contraseñas del colegio.
✅ `myaccount.google.com/security` muestra 2SV activa.

> Esta cuenta será el ancla de identidad de OCI, Cloudflare y respaldos: si se pierde, se pierde todo. Recomendado: gestor de contraseñas compartido (Bitwarden Organizations free o similar) entre dirección y Andres.

### 0.2 🔐 Decidir la región home de OCI (irreversible)
- Candidatas: **São Paulo (sa-saopaulo-1)**, **Santiago (sa-santiago-1)**, **Vinhedo (sa-vinhedo-1)**.
- Antes del alta, medir latencia desde la red del colegio:
  ```bash
  # Desde una PC del colegio (Linux/macOS); en Windows usar "ping" sin -c
  ping -c 20 objectstorage.sa-saopaulo-1.oraclecloud.com
  ping -c 20 objectstorage.sa-santiago-1.oraclecloud.com
  ping -c 20 objectstorage.sa-vinhedo-1.oraclecloud.com
  ```
- Criterio: menor latencia promedio; en empate, la región con mejor disponibilidad A1 reportada.
✅ Región elegida y anotada en este repositorio (`docs/arquitectura/registro-decisiones.md`).

### 0.3 🔐👤 Crear la cuenta OCI (Free Tier)
1. Ir a `https://signup.cloud.oracle.com` con `ceami.bo@gmail.com`.
2. Tipo de cuenta: **Company** si CEAMI tiene NIT (recomendado: titularidad institucional), con razón social y dirección reales.
3. Nombre de *tenancy* (Cloud Account Name): corto y definitivo, p. ej. `ceami`.
4. **Home region**: la elegida en 0.2 (🔐 no se puede cambiar).
5. Tarjeta: **crédito física** con compras internacionales habilitadas. No se aceptan prepago, virtuales ni débito con PIN. Avisar al banco que habrá una **retención temporal** (autorización que se libera en 3 a 5 días).
✅ Llega el correo "Your Oracle Cloud account is fully provisioned" y se puede entrar a la consola.

> Si la tarjeta es rechazada: probar otra tarjeta de crédito, verificar con el banco el límite de consumo en el exterior. No reintentar muchas veces seguidas (Oracle puede marcar la cuenta).

### 0.4 👤 Seguridad básica de la tenancy (primeros 30 minutos)
1. Activar **MFA** en el usuario administrador (Identity → Domains → Default → Users → *tu usuario* → Enable MFA).
2. Crear un **usuario administrador nominativo para Andres** (grupo `Administrators`) con su propio correo y MFA. No compartir la credencial de `ceami.bo`.
3. Crear compartimento `moodle-prod` (Identity → Compartments).
4. Crear **Budget**: Billing → Budgets → monto **USD 1**, alertas al 50 % y 100 % a `ceami.bo@gmail.com` y al correo de Andres.
✅ Andres puede iniciar sesión con su propio usuario y MFA.

### 0.5 👤 Cloudflare y dominio
1. Crear cuenta Cloudflare con `ceami.bo@gmail.com` (+ 2FA).
2. Dominio (decisión de negocio):
   - Opción A: `.com.bo` (≈ USD 63–69/año en revendedores; cotizar directo en nic.bo).
   - Opción B: `.com` registrado en Cloudflare Registrar (precio de costo, ≈ USD 10–12/año).
   - Opción C (piloto rápido): subdominio de un dominio existente de Andres.
3. Delegar DNS a Cloudflare (cambiar NS en el registrador).
✅ Zona en estado **Active** en Cloudflare.

### 0.6 🛠️ GitHub
- Repositorio `AndresAlberdi/Moodle_Preescolar` (ya creado). Las imágenes se publicarán en GHCR del mismo propietario.

---

## Fase 1 · Infraestructura OCI

> Se puede hacer por consola (abajo) o con Terraform (`infra/oci/`, se agregará en un PR posterior). Para el piloto, la consola es suficiente y más didáctica.

### 1.1 🛠️ Red (VCN)
1. Networking → **Start VCN Wizard** → *Create VCN with Internet Connectivity*, compartimento `moodle-prod`, CIDR `10.0.0.0/16`.
2. En la *Security List* de la subred pública: **eliminar** la regla de ingreso 22/tcp desde `0.0.0.0/0`. No abrir 80/443 (usaremos Cloudflare Tunnel, conexión saliente).
3. Dejar solo ICMP tipo 3/4 (path MTU).
✅ La subred no tiene reglas de ingreso TCP abiertas a Internet.

### 1.2 🔐🛠️ Instancia A1
1. Compute → Instances → Create:
   - Image: **Canonical Ubuntu 24.04 (aarch64)**.
   - Shape: **VM.Standard.A1.Flex**, **2 OCPU / 12 GB** (no exceder: es todo el cupo free).
   - Boot volume: **50 GB**.
   - SSH: subir la **llave pública** de Andres (ed25519).
2. Si aparece **"Out of host capacity"**: probar otro Availability Domain/Fault Domain, reintentar en otros horarios o usar el script de reintento con OCI CLI (`scripts/oci-retry-a1.sh`, se agregará). Upgrade a PAYG suele resolverlo (ver 1.6).
✅ Instancia en estado *Running*.

### 1.3 🛠️ Volumen de datos
1. Block Storage → Create Block Volume: **100 GB**, *Balanced*, mismo AD.
2. Attach a la instancia (paravirtualized), luego en la VM:
   ```bash
   lsblk                                   # identificar el disco (p. ej. /dev/sdb)
   sudo mkfs.ext4 -L moodle-data /dev/sdb
   sudo mkdir -p /srv/moodle
   echo 'LABEL=moodle-data /srv/moodle ext4 defaults,noatime,_netdev,nofail 0 2' | sudo tee -a /etc/fstab
   sudo mount -a && df -h /srv/moodle
   ```
✅ `/srv/moodle` montado con ~98 GB.

### 1.4 🛠️ Acceso administrativo
- Opción preferida: **OCI Bastion** (Identity & Security → Bastion) con sesiones SSH gestionadas de tiempo limitado.
- Alternativa: `cloudflared access ssh` sobre el mismo Tunnel (Zero Trust free hasta 50 usuarios, *verificar*).

### 1.5 🛠️ Endurecimiento del sistema
```bash
sudo apt update && sudo apt -y full-upgrade
sudo apt -y install unattended-upgrades fail2ban chrony
sudo dpkg-reconfigure -plow unattended-upgrades
sudo timedatectl set-timezone America/La_Paz
# Docker Engine oficial (arm64)
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker ubuntu
```
✅ `docker compose version` responde; zona horaria America/La_Paz.

### 1.6 🔐👤 Upgrade a Pay As You Go (recomendado, tras validar 1.2)
- Billing → Upgrade and Manage Payment → **Pay As You Go**.
- Los recursos Always Free siguen sin costo; solo se cobra el exceso. El *budget* de 0.4 avisa ante cualquier consumo.
- 🔐 Confirmar antes que **todos** los recursos creados son Always Free (etiqueta "Always Free" visible en consola).

---

## Fase 2 · Plataforma Moodle

### 2.1 🛠️ Imagen y Compose
Estructura (se agregará en un PR siguiente):
```
deploy/
  docker-compose.yml      # nginx, php-fpm (moodle), postgres:17, valkey, cloudflared, cron
  nginx/moodle.conf       # root /var/www/moodle/public; router; X-Accel; 100M
  php/moodle.ini          # max_input_vars=5000, upload_max_filesize=100M, opcache
  postgres/postgresql.conf
  .env.example            # sin secretos reales
docker/moodle/Dockerfile  # php:8.3-fpm + extensiones + Moodle 5.3 LTS + plugins fijados
```
- Secretos (DB, SMTP, token de Tunnel) en `/srv/moodle/.env` con permisos `600`, **nunca** en git.

### 2.2 🛠️ Cloudflare Tunnel y TLS
1. Cloudflare → Zero Trust → Networks → Tunnels → Create → copiar token.
2. *Public hostname*: `aula.<dominio>` → `http://nginx:80`.
3. SSL/TLS: modo **Full (strict)** no aplica con Tunnel (cifrado de extremo a Cloudflare); activar **Always Use HTTPS** y **HSTS** (tras validar).
4. En Moodle `config.php`: `$CFG->wwwroot = 'https://aula.<dominio>'; $CFG->sslproxy = true;` y `$CFG->reverseproxy` según pruebas.
✅ `https://aula.<dominio>` muestra el instalador de Moodle.

### 2.3 🔐🛠️ Instalación de Moodle
- Instalar por CLI (`admin/cli/install.php`) con idioma `es_mx` + paquete `es`, zona `America/La_Paz`.
- 🔐 Usuario admin con contraseña fuerte guardada en el gestor y **MFA** (`tool_mfa`) activado de inmediato.
- Cron: contenedor dedicado ejecutando `admin/cli/cron.php` cada minuto.
- Caché: Valkey para sesiones y MUC (application cache).

### 2.4 👤🛠️ Correo transaccional (OCI Email Delivery)
1. Email Delivery → **Email Domains** → agregar `<dominio>` → generar **DKIM** → publicar CNAME en Cloudflare.
2. Publicar **SPF** (`v=spf1 include:<valor indicado por OCI> ~all`) y **DMARC** (`p=none` al inicio).
3. **Approved Senders**: `no-reply@<dominio>`.
4. SMTP credentials (Identity → Users → Andres → SMTP Credentials) → cargar en Moodle (Site admin → Server → Email → Outgoing mail).
✅ Prueba desde Moodle (`admin/testoutgoingmailconf.php`) llega a Gmail sin ir a spam; headers muestran `dkim=pass`.

### 2.5 🛠️ Respaldos
- `restic` con repositorio en OCI Object Storage (API compatible S3; Customer Secret Key) y segundo repositorio en Google Drive de `ceami.bo` vía `rclone` (👤 autorizar OAuth una vez).
- Programación (systemd timers): diario 02:00, semanal domingo 03:00, retención 7/4/3.
- 🔐 **Clave de cifrado restic** guardada en el gestor de contraseñas **y** impresa en sobre cerrado en dirección.
✅ Restauración de prueba en un stack temporal funciona (registrar fecha).

### 2.6 🛠️ Monitoreo
- OCI Monitoring: alarmas CPU p95 < 20 % (5 días), disco > 80 %, instancia caída → notificación por correo.
- Uptime externo (Uptime Kuma en una VM E2.1.Micro free o servicio externo gratuito).

---

## Fase 3 · Configuración funcional

1. Idioma español, formato de fecha local, logo y colores de CEAMI (tema Boost).
2. **Rol Padre** (Parent): crear desde arquetipo vacío con capacidades `moodle/user:viewdetails`, `moodle/user:readuserposts`, `moodle/user:viewuseractivitiesreport`, `moodle/user:editprofile` en contexto de usuario; asignarlo a cada padre sobre el usuario del hijo.
3. Categorías: `Gestión 2027` → salas (Pre-kínder, Kínder, etc.).
4. Plantilla de curso por sala; actividades: diario fotográfico (Foro/Base de datos), tareas, **Asistencia** (`mod_attendance`), insignias.
5. Informes: Report builder (asistencia por sala, participación de familias, avance por competencias).
6. App móvil: Site admin → Mobile app → habilitar servicios web para móviles; comunicar a familias el uso de la app oficial "Moodle" con la URL del sitio.
7. **Pagos (piloto)**: instalar `paygw_bank`, crear *Payment account* "CEAMI", enrolamiento por pago en el curso de inscripción; publicar QR estático del banco y flujo de validación del comprobante por administración.

---

## Fase 4 · Piloto y salida en vivo
- Piloto: 1 sala + familias voluntarias durante 2–4 semanas; registrar incidencias en GitHub Issues.
- Criterios de salida: restauración probada, correo con DKIM ok, MFA de personal 100 %, presupuesto sin cargos, encuesta a padres ≥ 80 % satisfacción.
- 🔐 Firma de **consentimiento informado** de padres sobre tratamiento de datos e imágenes de menores antes de cargar fotos.

## Fase 5 · Integraciones (iterativo)
- NovuChat: avisos por WhatsApp (tareas, informes, asistencia) usando Web Services de Moodle con token de servicio de mínimo privilegio.
- ManejoQRSimple: plugin `paygw_qrsimple` (QR dinámico + webhook HMAC idempotente) y sincronización de estado de pensiones.
- FinOps: etiquetas, reporte mensual, tablero consolidado multi‑colegio.
