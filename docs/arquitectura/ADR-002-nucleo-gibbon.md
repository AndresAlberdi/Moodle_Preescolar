# ADR-002: Gibbon como núcleo de la plataforma SIS Preescolar

| Campo | Valor |
|---|---|
| Estado | **Aceptado** (decisión de Andres, 2026-12-13) |
| Fecha | 2026-12-13 |
| Alcance | Plataforma SIS Preescolar; primera instancia: cliente piloto CEAMI |
| Reemplaza | [ADR-001](ADR-001-implementacion-menor-costo.md) en lo referido a la aplicación núcleo (Moodle) |
| Sustento | [ANL-001](../analisis/ANL-001-comparativo-plataformas.md): comparativo de 8 opciones con matriz ponderada y TCO a 3 años |

---

## 1. Decisión

1. La aplicación núcleo de la plataforma es **Gibbon** (SIS open source, GPL-3.0; versión estable de referencia al 2026-12-11: v30.0.03).
2. **No se implementa Moodle en la primera etapa.** Moodle queda registrado como **posible escalamiento en una etapa posterior** (esquema híbrido Gibbon + Moodle, opción C del ANL-001), y solo si CEAMI u otro colegio requiere contenido estructurado (actividades para casa, capacitación docente).
3. Se mantiene la prioridad por opciones **always-free** (OCI Always Free, GCP, software comunitario).

## 2. Motivos (resumen del ANL-001)

- Un preescolar necesita un **sistema de gestión escolar (SIS)** antes que un LMS: asistencia, fichas de niños y familias, informes de desarrollo, comunicación con padres y cobros.
- Gibbon obtuvo el mayor puntaje en el escenario base (76,5/100) y en el escenario "costo primero" (78,5/100). Moodle solo obtuvo 67,0.
- Moodle no gestiona pensiones ni estado de cuenta, y su rol *Parent* es laborioso de configurar.
- El esquema híbrido empata en puntaje base, pero cuesta 58 % más en TCO a 3 años y duplica la superficie de datos de menores. Por eso se difiere.

## 3. Consecuencias

### 3.1 Brechas conocidas de Gibbon y cómo se cubren
| Brecha | Cobertura prevista |
|---|---|
| Sin app móvil (solo web responsiva) | WhatsApp vía **NovuChat** como canal principal hacia padres; PWA a futuro |
| Sin API REST de propósito general | Módulo Gibbon propio de **webhooks/eventos** reutilizable entre colegios |
| Solo PayPal como pasarela | Módulo Gibbon propio **Finance → QR** integrado con **ManejoQRSimple** |
| Sin portafolio multimedia por niño | Módulo propio o integración, a definir en la arquitectura |

### 3.2 Impacto sobre documentos previos
- **ADR-001:** queda *superado*. Se conservan como referencia, sujetos a revalidación: free tiers verificados (OCI A1 reducido a 2 OCPU / 12 GB desde jun-2026), OCI + Cloudflare Free + Tunnel, OCI Email Delivery y respaldos.
- **Guía 01:** vigentes las Fases 0 y 1 (cuentas e infraestructura OCI). La Fase 2 (Moodle) no aplica.
- **Motor de base de datos:** Gibbon **no soporta PostgreSQL**; requiere MySQL ≥ 8.0 o MariaDB. Se debe validar **MariaDB 11.4 LTS** (o MySQL 8.4), porque MySQL 8.0 llegó a fin de vida en abril de 2026 (riesgo R-G2 del ANL-001).

### 3.3 Riesgos que se aceptan
R-G1 (equipo núcleo pequeño), R-G3 (integraciones vía módulos propios), R-G4 (traducción al español) y R-G5 (sin push nativo), con las mitigaciones del ANL-001 §1.9.

## 4. Pendiente (no forma parte de este ADR)

- **[ADR-003](ADR-003-arquitectura-gibbon.md) / arquitectura Gibbon detallada** (propuesto 2026-12-14): despliegue en OCI A1, versión de PHP y MariaDB, módulos propios (QR, webhooks, portafolio), integración con ManejoQRSimple, NovuChat, seguridad y FinOps, respaldos y monitoreo.
- **[PoC-001](../planes/PoC-001-gibbon-2-semanas.md): prueba de concepto de Gibbon** (2 semanas, escenarios y criterios del ANL-001 §1.10, ahora solo con Gibbon).
- **Guía 02:** puesta en marcha de Gibbon para CEAMI.
