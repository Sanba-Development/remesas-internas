---
id: MTG-2026-02-12
title: "Revisión de Movimientos Contables - Equipo de Contabilidad"
date: 2026-02-12
time: "PM - ~52 min duración"
attendees:
  - name: "Francia Odalis Mejia Polanco"
    role: "Scrum Master / PM"
    organization: "BanReservas - TI"
  - name: "Jonathan Emil Sanchez Casado"
    role: "Líder de Producto/Proyecto"
    organization: "BanReservas - TI"
  - name: "Hector Ivan Martinez Leonor"
    role: "Arquitectura"
    organization: "BanReservas - TI"
  - name: "Richard Elias Encarnacion Rosario"
    role: "Líder Técnico"
    organization: "BanReservas - TI"
  - name: "Gabriella Alejandra Bairan Brito"
    role: "Analista de Negocio"
    organization: "BanReservas - TI"
  - name: "Evangeline Milagros Federo Tavera"
    role: "Equipo de Desarrollo"
    organization: "BanReservas - TI"
  - name: "Robert (apellido no capturado)"
    role: "Product Owner"
    organization: "BanReservas - TI"
  - name: "Danilda Josie Custodio Bodden"
    role: "Equipo de Contabilidad"
    organization: "BanReservas - Contabilidad"
  - name: "Huascar Nazarqin Ureña Hurtado"
    role: "Equipo de Contabilidad"
    organization: "BanReservas - Contabilidad"
author: gabriella
shareable: true
sensitivity: internal
tags: [contabilidad, movimientos-contables, eficiencia, procesamiento-archivo, simplificacion]
---

# Reunión: Revisión de Movimientos Contables con Equipo de Contabilidad

## Asistentes

| Nombre | Rol | Organización |
|--------|-----|--------------|
| Francia Odalis Mejia Polanco | Scrum Master / PM | BanReservas - TI |
| Jonathan Emil Sanchez Casado | Líder de Producto/Proyecto | BanReservas - TI |
| Hector Ivan Martinez Leonor | Arquitectura | BanReservas - TI |
| Richard Elias Encarnacion Rosario | Líder Técnico | BanReservas - TI |
| Gabriella Alejandra Bairan Brito | Analista de Negocio | BanReservas - TI |
| Evangeline Milagros Federo Tavera | Equipo de Desarrollo | BanReservas - TI |
| Robert (apellido no capturado) | Product Owner | BanReservas - TI |
| Danilda Josie Custodio Bodden | Equipo de Contabilidad | BanReservas - Contabilidad |
| Huascar Nazarqin Ureña Hurtado | Equipo de Contabilidad | BanReservas - Contabilidad |

## Agenda

1. Revisión del flujo de movimientos contables al cargar archivos de remesas
2. Análisis de la propuesta de simplificación enviada por Danilda y Huascar
3. Determinar si se puede simplificar el proceso a una sola transacción
4. Definición de próximos pasos para historias de usuario relacionadas

## Contexto

El equipo de contabilidad (Danilda y Huascar) había enviado previamente por correo electrónico documentación sobre el flujo actual de movimientos contables, incluyendo un diagrama de flujo preparado por Huascar. El objetivo de esta reunión era revisar dicha documentación para comprender mejor el proceso y definir cómo eficientizarlo.

## Notas

### Tema 1: Actualizaciones previas a la reunión

- **Robert** (no presente al inicio, se unió más tarde) informó a través de Evangeline que:
  - Colocó las tareas de **archivo duplicado** dentro de la historia de **procesamiento de archivo**
  - Creó una tarea para la **mejora del endpoint (fin)**

### Tema 2: Revisión del flujo de movimientos contables

- **Jonathan** solicitó presentar el correo enviado por Danilda y Huascar, comenzando por el flujo que preparó Huascar
- El objetivo principal: **entender el flujo de movimientos contables que se realizan cuando se carga un archivo de remesas**
- La meta del equipo técnico: **eficientizar ese proceso**

> **⚠️ NOTA IMPORTANTE: La transcripción tiene un vacío de aproximadamente 47 minutos (del minuto ~2 al minuto ~49). El contenido detallado de la discusión técnica sobre el flujo contable no fue capturado en el transcript. Se recomienda solicitar notas complementarias a los participantes.**

### Tema 3: Conclusiones y cierre (capturado)

- **Hector** confirmó que el punto fundamental de la reunión quedó resuelto:
  > *"Uno de los puntos fundamentales que era entender lo de si podíamos simplificarlo a una transacción, quedó claro y podemos hacerlo"* — Hector Ivan Martinez Leonor
- Se acordó que este entendimiento servirá para las próximas historias relacionadas con el **reporte**
- Danilda y Huascar crearon una **solución que funciona para todos con un reporte**

### Tema 4: Próximos pasos acordados

- **Documentar** el proceso discutido (Francia, Gabriella, Huascar)
- Hacer una sesión de **refinamiento** con el equipo de desarrollo y arquitectura
- Mostrar un **demo** al equipo técnico
- Incluir a **Hector** (Arquitectura) y **Richard** (Líder Técnico) en las próximas sesiones de refinamiento

### Tema 5: Roles y responsabilidades clarificados

- **Jonathan**: Cabeza en todo lo relacionado al producto/proyecto
- **Robert**: Product Owner, responsable de la visión del producto
- **Equipo de Contabilidad** (Danilda, Huascar): Proveedores de información del dominio de negocio
- **Hector**: Puente entre el entendimiento funcional y la transmisión técnica al equipo de desarrollo

## Decisiones Tomadas

| # | Decisión | Contexto | Responsable |
|---|----------|----------|-------------|
| 1 | **Se puede simplificar el proceso de movimientos contables a una sola transacción** | El equipo evaluó el flujo actual y confirmó la viabilidad de reducir múltiples transacciones contables a una sola al cargar el archivo | Jonathan / Hector / Equipo de Contabilidad |
| 2 | Documentar el proceso antes de pasar al refinamiento técnico | Se necesita documentación clara para que desarrollo y arquitectura puedan trabajar | Francia / Gabriella |
| 3 | Incluir a Hector y Richard en las sesiones de refinamiento | Para garantizar la transmisión técnica adecuada | Francia |

## Action Items

| # | Acción | Responsable | Fecha Límite | Estado |
|---|--------|-------------|--------------|--------|
| 1 | Documentar el flujo de movimientos contables discutido en la reunión | Francia, Gabriella, Huascar | Por definir | Abierto |
| 2 | Programar sesión de refinamiento con equipo de desarrollo y arquitectura | Francia | Por definir | Abierto |
| 3 | Preparar demo del flujo/solución para el equipo técnico | Danilda, Huascar | Por definir | Abierto |
| 4 | Refinar las próximas historias de usuario relacionadas con el reporte | Jonathan, Robert (PO) | Por definir | Abierto |
| 5 | Incorporar la simplificación a una transacción en el diseño técnico | Hector, Richard | Por definir | Abierto |
| 6 | Completar las tareas de archivo duplicado dentro de la historia de procesamiento | Robert | Por definir | En progreso |
| 7 | Completar la tarea de mejora del endpoint | Robert | Por definir | En progreso |

## Preguntas / Parking Lot

- [ ] **¿Cuáles son los movimientos contables específicos que se realizan actualmente al cargar un archivo?** (No capturado en transcript — solicitar a Danilda/Huascar)
- [ ] **¿Cuál es el detalle de la solución con el reporte propuesta por Danilda y Huascar?** (No capturado en transcript)
- [ ] **¿Qué impacto tiene la simplificación a una transacción en los reportes existentes de contabilidad?**
- [ ] **¿Hay implicaciones regulatorias al cambiar la estructura de las transacciones contables?**
- [ ] **¿Cuál es el correo/documento que envió Danilda y Huascar que fue revisado en la reunión?** (Solicitar como insumo para documentación)

## Seguimiento Requerido

- **Próxima reunión**: Sesión de refinamiento con desarrollo y arquitectura (por programar)
- **Documentos a compartir**: Documentación del flujo de movimientos contables (por crear)
- **Items por clarificar**: Contenido de los ~47 minutos no capturados en la transcripción

## Items Extraídos

### Requerimientos Identificados

- **Simplificación de movimientos contables**: Reducir múltiples transacciones contables a una sola transacción al procesar el archivo de remesas (relacionado a eficientización del proceso actual)
- **Mejora de endpoint**: Tarea creada por Robert (detalles por confirmar)
- **Manejo de archivos duplicados**: Tareas integradas en la historia de procesamiento de archivo

### Historias de Usuario Identificadas

- Historia relacionada con la **simplificación del proceso contable a una transacción**
- Historias futuras relacionadas con el **reporte** (mencionadas por Hector como próximas)

### Preocupaciones de Seguridad

- La simplificación de transacciones contables debe mantener la trazabilidad y auditabilidad requerida por regulaciones bancarias
- Cambios en el flujo contable deben ser revisados por el equipo de cumplimiento/auditoría
