---
layout: default
title: Inicio
---

# Remesas Internas - Base de Conocimiento

Documentación de requerimientos para el sistema de procesamiento masivo de remesas internas de BanReservas.

---

## Estado Actual

| Categoría | Cantidad | Estado |
|-----------|----------|--------|
| Requerimientos de Negocio | 10 | Draft |
| Requerimientos Técnicos | 8 | Draft |
| Requerimientos de Infraestructura | 5 | Draft |
| **Total** | **23** | - |

---

## Requerimientos de Negocio (BRQ)

Definen **qué** necesita el negocio y **por qué**.

| ID | Título |
|----|--------|
| [BRQ-001](requirements/business/BRQ-001.md) | Capacidad de carga de archivos grandes |
| [BRQ-002](requirements/business/BRQ-002.md) | Visibilidad de procesamiento en tiempo real |
| [BRQ-003](requirements/business/BRQ-003.md) | Manejo y recuperación de errores |
| [BRQ-004](requirements/business/BRQ-004.md) | Gestión del ciclo de vida de campañas |
| [BRQ-005](requirements/business/BRQ-005.md) | Mantenimiento de datos de clientes |
| [BRQ-006](requirements/business/BRQ-006.md) | Capacidad de reenvío de SMS |
| [BRQ-007](requirements/business/BRQ-007.md) | Soporte para documentos extranjeros |
| [BRQ-008](requirements/business/BRQ-008.md) | Autenticación SSO con Entra ID |
| [BRQ-009](requirements/business/BRQ-009.md) | Resiliencia de procesos |
| [BRQ-010](requirements/business/BRQ-010.md) | Reversión de pagos (En investigación) |

---

## Requerimientos Técnicos (TRQ)

Definen **cómo** se implementa en el sistema.

| ID | Título |
|----|--------|
| [TRQ-001](requirements/technical/TRQ-001.md) | Motor de procesamiento por lotes |
| [TRQ-002](requirements/technical/TRQ-002.md) | Sistema de jobs asíncronos |
| [TRQ-003](requirements/technical/TRQ-003.md) | Mecanismo de idempotencia |
| [TRQ-004](requirements/technical/TRQ-004.md) | Pipeline de validación |
| [TRQ-005](requirements/technical/TRQ-005.md) | Sistema de logging de auditoría |
| [TRQ-006](requirements/technical/TRQ-006.md) | Integración de SMS |
| [TRQ-007](requirements/technical/TRQ-007.md) | Integración Entra ID |
| [TRQ-008](requirements/technical/TRQ-008.md) | Checkpoint y reanudación |

---

## Requerimientos de Infraestructura (IRQ)

Definen **con qué** recursos se soporta el sistema.

| ID | Título |
|----|--------|
| [IRQ-001](requirements/infrastructure/IRQ-001.md) | Capacidad de workers |
| [IRQ-002](requirements/infrastructure/IRQ-002.md) | Optimización de base de datos |
| [IRQ-003](requirements/infrastructure/IRQ-003.md) | Escalado horizontal |
| [IRQ-004](requirements/infrastructure/IRQ-004.md) | Monitoreo y alertas |
| [IRQ-005](requirements/infrastructure/IRQ-005.md) | Tolerancia a fallos |

---

## Documentación Adicional

- [Matriz de Trazabilidad](requirements/matriz-trazabilidad.md) - Relaciones entre requerimientos

---

## Próximos Pasos

1. Revisión de seguridad de requerimientos
2. Validación con cliente
3. Extracción de User Stories (Fase 2)
4. Priorización de implementación

---

*Última actualización: Febrero 2026*
