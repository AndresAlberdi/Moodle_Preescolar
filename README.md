# SIS Preescolar

Plataforma de gestión escolar orientada a nivel preescolar (dirección, administración, maestras/os y padres), con acceso móvil, pagos en Bolivia, informes y seguimiento, integrada con ManejoQRSimple, NovuChat, seguridad y FinOps. Prioriza servicios *always-free* (OCI, GCP, software comunitario).

Cliente piloto: **CEAMI**.

## Decisión vigente

> **Núcleo: Gibbon** (SIS open source, GPL-3.0). **No se usa Moodle en la primera etapa**; Moodle queda como posible escalamiento en una etapa posterior. Ver [ADR-002](docs/arquitectura/ADR-002-nucleo-gibbon.md) (2026-12-13).

El nombre del repositorio (`Moodle_Preescolar`) es histórico y no refleja la decisión actual.

## Documentos

| ID | Documento | Estado |
|---|---|---|
| ADR-003 | [Arquitectura de la plataforma sobre Gibbon](docs/arquitectura/ADR-003-arquitectura-gibbon.md) | Propuesto (se confirma con la PoC-001) |
| PoC-001 | [Prueba de concepto de Gibbon (2 semanas)](docs/planes/PoC-001-gibbon-2-semanas.md) | Propuesto |
| ADR-002 | [Gibbon como núcleo de la plataforma](docs/arquitectura/ADR-002-nucleo-gibbon.md) | Aceptado |
| ANL-001 | [Comparativo de plataformas](docs/analisis/ANL-001-comparativo-plataformas.md) ([PDF](docs/analisis/ANL-001-comparativo-plataformas.pdf)) | Resuelto (sustenta ADR-002) |
| ADR-001 | [Implementación de Moodle al menor costo](docs/arquitectura/ADR-001-implementacion-menor-costo.md) | Superado por ADR-002 |
| Guía 01 | [Puesta en marcha CEAMI](docs/guias/01-puesta-en-marcha-ceami.md) | Vigencia parcial (Fases 0 y 1) |

## Próximos pasos

1. Revisar y aprobar el ADR-003 y la PoC-001; fijar fechas y participantes con CEAMI.
2. Ejecutar la PoC-001 y pasar el ADR-003 a Aceptado (o ajustarlo).
3. Guía 02: puesta en marcha de Gibbon para CEAMI.
