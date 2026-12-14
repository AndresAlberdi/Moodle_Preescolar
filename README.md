# SIS Preescolar

Plataforma de gestión escolar orientada a nivel preescolar (dirección, administración, maestras/os y padres), con acceso móvil, pagos en Bolivia, informes y seguimiento, integrada con ManejoQRSimple, NovuChat, seguridad y FinOps. Prioriza servicios *always-free* (OCI, GCP, software comunitario).

Cliente piloto: **CEAMI**.

## Decisión vigente

> **Núcleo: Gibbon** (SIS open source, GPL-3.0). **No se usa Moodle en la primera etapa**; Moodle queda como posible escalamiento en una etapa posterior. Ver [ADR-002](docs/arquitectura/ADR-002-nucleo-gibbon.md) (2026-12-13).

El nombre del repositorio (`Moodle_Preescolar`) es histórico y no refleja la decisión actual.

## Documentos

| ID | Documento | Estado |
|---|---|---|
| ADR-002 | [Gibbon como núcleo de la plataforma](docs/arquitectura/ADR-002-nucleo-gibbon.md) | Aceptado |
| ANL-001 | [Comparativo de plataformas](docs/analisis/ANL-001-comparativo-plataformas.md) ([PDF](docs/analisis/ANL-001-comparativo-plataformas.pdf)) | Resuelto (sustenta ADR-002) |
| ADR-001 | [Implementación de Moodle al menor costo](docs/arquitectura/ADR-001-implementacion-menor-costo.md) | Superado por ADR-002 |
| Guía 01 | [Puesta en marcha CEAMI](docs/guias/01-puesta-en-marcha-ceami.md) | Vigencia parcial (Fases 0 y 1) |

## Próximos pasos

1. Arquitectura Gibbon detallada (ADR-003).
2. Prueba de concepto de Gibbon (2 semanas).
3. Guía 02: puesta en marcha de Gibbon para CEAMI.
