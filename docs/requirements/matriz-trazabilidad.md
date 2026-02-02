# Matriz de Trazabilidad de Requerimientos

## Resumen

Esta matriz muestra las relaciones entre los tres niveles de requerimientos:
- **Negocio (BRQ)**: Qué necesita el negocio y por qué
- **Técnico (TRQ)**: Cómo se implementa en el sistema
- **Infraestructura (IRQ)**: Con qué recursos se soporta

---

## Trazabilidad Completa

### BRQ-001: Capacidad de carga de archivos grandes

```
BRQ-001 (Carga 100k registros)
    ├── TRQ-001 (Motor de procesamiento por lotes)
    │       ├── IRQ-001 (Capacidad de workers)
    │       └── IRQ-002 (Optimización de BD)
    ├── TRQ-002 (Sistema de jobs asíncronos)
    │       ├── IRQ-001 (Capacidad de workers)
    │       └── IRQ-003 (Escalado horizontal)
    ├── TRQ-003 (Mecanismo de idempotencia)
    │       └── IRQ-002 (Optimización de BD)
    └── TRQ-004 (Pipeline de validación)
            └── IRQ-002 (Optimización de BD)
```

### BRQ-002: Visibilidad de procesamiento en tiempo real

```
BRQ-002 (Visibilidad de progreso)
    └── TRQ-002 (Sistema de jobs asíncronos)
            └── IRQ-004 (Monitoreo y alertas)
```

### BRQ-003: Manejo y recuperación de errores

```
BRQ-003 (Manejo de errores)
    ├── TRQ-001 (Motor de procesamiento por lotes)
    │       └── IRQ-002 (Optimización de BD)
    ├── TRQ-004 (Pipeline de validación)
    │       └── IRQ-002 (Optimización de BD)
    └── TRQ-008 (Checkpoint/reanudación)
            └── IRQ-005 (Tolerancia a fallos)
```

### BRQ-004: Gestión del ciclo de vida de campañas

```
BRQ-004 (Ciclo de vida campañas)
    └── TRQ-005 (Sistema de logging de auditoría)
            └── IRQ-004 (Monitoreo y alertas)
```

### BRQ-005: Mantenimiento de datos de clientes

```
BRQ-005 (Mantenimiento de clientes)
    ├── TRQ-004 (Pipeline de validación)
    │       └── IRQ-002 (Optimización de BD)
    └── TRQ-005 (Sistema de logging de auditoría)
            └── IRQ-004 (Monitoreo y alertas)
```

### BRQ-006: Capacidad de reenvío de SMS

```
BRQ-006 (Reenvío de SMS)
    └── TRQ-006 (Integración de SMS)
```

### BRQ-007: Soporte para documentos extranjeros

```
BRQ-007 (Soporte pasaportes)
    └── TRQ-004 (Pipeline de validación)
            └── IRQ-002 (Optimización de BD)
```

### BRQ-008: Autenticación SSO con Entra ID

```
BRQ-008 (SSO Entra ID)
    └── TRQ-007 (Integración Entra ID)
```

### BRQ-009: Resiliencia de procesos

```
BRQ-009 (Resiliencia)
    ├── TRQ-002 (Sistema de jobs asíncronos)
    │       └── IRQ-003 (Escalado horizontal)
    └── TRQ-008 (Checkpoint/reanudación)
            └── IRQ-005 (Tolerancia a fallos)
```

### BRQ-010: Reversión de pagos (En investigación)

```
BRQ-010 (Reversión de pagos) [INVESTIGATION]
    └── TRQ-005 (Sistema de logging de auditoría)
            └── IRQ-004 (Monitoreo y alertas)
```

---

## Tabla Resumen

| Negocio | Técnico | Infraestructura |
|---------|---------|-----------------|
| BRQ-001 | TRQ-001, TRQ-002, TRQ-003, TRQ-004 | IRQ-001, IRQ-002, IRQ-003 |
| BRQ-002 | TRQ-002 | IRQ-004 |
| BRQ-003 | TRQ-001, TRQ-004, TRQ-008 | IRQ-002, IRQ-005 |
| BRQ-004 | TRQ-005 | IRQ-004 |
| BRQ-005 | TRQ-004, TRQ-005 | IRQ-002, IRQ-004 |
| BRQ-006 | TRQ-006 | - |
| BRQ-007 | TRQ-004 | IRQ-002 |
| BRQ-008 | TRQ-007 | - |
| BRQ-009 | TRQ-002, TRQ-008 | IRQ-003, IRQ-005 |
| BRQ-010 | TRQ-005 | IRQ-004 |

---

## Dependencias entre Requerimientos Técnicos

| Técnico | Depende de |
|---------|------------|
| TRQ-001 | IRQ-001, IRQ-002, TRQ-004 |
| TRQ-002 | IRQ-001, IRQ-003, TRQ-001 |
| TRQ-003 | IRQ-002, TRQ-001 |
| TRQ-004 | IRQ-002, TRQ-001 |
| TRQ-005 | IRQ-004 |
| TRQ-006 | TRQ-002 |
| TRQ-007 | TRQ-005 |
| TRQ-008 | IRQ-005, TRQ-003, TRQ-001 |

---

## Cobertura de Requerimientos Originales

### Requerimientos Funcionales (RF)

| Original | Mapeado a |
|----------|-----------|
| RF-01 | BRQ-001 |
| RF-02 | TRQ-001 |
| RF-03 | TRQ-002 |
| RF-04 | TRQ-003 |
| RF-05 | BRQ-003, TRQ-001 |
| RF-06 | BRQ-003 |
| RF-07 | BRQ-001, TRQ-006 |
| RF-08 | BRQ-002, TRQ-002 |
| RF-09 | TRQ-002 |
| RF-10 | TRQ-005 |

### Requerimientos No Funcionales (RNF)

| Original | Mapeado a |
|----------|-----------|
| RNF-01 | IRQ-001 |
| RNF-02 | IRQ-001 |
| RNF-03 | IRQ-001, IRQ-003 |
| RNF-04 | IRQ-002 |
| RNF-05 | IRQ-005 |
| RNF-06 | IRQ-005, TRQ-002 |

### Requerimientos de Validación (RV)

| Original | Mapeado a |
|----------|-----------|
| RV-01 | TRQ-004 |
| RV-02 | TRQ-004 |
| RV-03 | TRQ-004, BRQ-007 |
| RV-04 | TRQ-003 |
| RV-05 | TRQ-004 |

### Requerimientos UX (RX)

| Original | Mapeado a |
|----------|-----------|
| RX-01 | BRQ-002 |
| RX-02 | BRQ-002 |
| RX-03 | BRQ-003 |
| RX-04 | BRQ-003 |

### Requerimientos de Auditoría (RAU)

| Original | Mapeado a |
|----------|-----------|
| RAU-01 | TRQ-005 |
| RAU-02 | TRQ-007, BRQ-008 |
| RAU-03 | TRQ-005 |

### Requerimientos de Observabilidad (ROB)

| Original | Mapeado a |
|----------|-----------|
| ROB-01 | IRQ-004 |
| ROB-02 | TRQ-005, IRQ-004 |
| ROB-03 | IRQ-004 |

### Features

| Feature | Mapeado a |
|---------|-----------|
| Feature 1 | BRQ-001 |
| Feature 2 | BRQ-005 |
| Feature 3 | BRQ-006 |
| Feature 4 | BRQ-007 |
| Feature 5 | BRQ-008 |
| Feature 6 | BRQ-009, TRQ-008 |
| Feature 7 | BRQ-009 |
| Feature 8 | BRQ-002 |
| Feature 9 | BRQ-003 |
| Feature 10 | BRQ-010 (investigation) |

---

## Estadísticas

- **Requerimientos de Negocio**: 10
- **Requerimientos Técnicos**: 8
- **Requerimientos de Infraestructura**: 5
- **Total**: 23 requerimientos estructurados

### Por Estado

- **draft**: 22
- **investigation**: 1 (BRQ-010)

---

## Uso de esta Matriz

1. **Para priorización**: Identificar qué requerimientos técnicos/infra son más reutilizados
2. **Para impacto**: Trazar qué se afecta si cambia un requerimiento
3. **Para testing**: Asegurar que cada requerimiento de negocio tiene cobertura técnica
4. **Para auditoría**: Demostrar que todos los requerimientos originales están cubiertos
