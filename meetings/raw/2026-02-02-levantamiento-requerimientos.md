# Requerimientos por Feature

## 1) Requerimientos Funcionales

**RF-01 — Carga de archivos sin límite de filas (al menos 100,000)**
- El sistema debe aceptar archivos de carga con ≥ 100,000 transacciones sin bloquear por "límite de registros".
- Si existe una regla actual de límite, debe eliminarse o reemplazarse por un control de capacidad configurable.

**RF-02 — Ingesta por lotes (batching)**
- El sistema debe procesar el archivo en lotes optimizados (batch size configurable) para evitar timeouts y saturación de BD/servicios. (Recomendación)
- Reducir probabilidad de timeouts y reintentos (requerimiento)

**RF-03 — Procesamiento asíncrono (Sugerencia)**
- La carga/registro debe ejecutarse de forma asíncrona (job en background) para no depender de una sesión web abierta.

**RF-04 — Idempotencia**
- Si el operador reintenta la carga (por error, corte, refresh), el sistema debe evitar duplicados usando un criterio de idempotencia (por ejemplo: hash del archivo + transaction_id, o transaction_id único por archivo).

**RF-05 — Manejo de errores por registro**
- El sistema debe permitir:
  - Modo "todo o nada" (si falla uno, falla el lote completo) o
  - Modo parcial (registros inválidos se rechazan y válidos se procesan)
- El modo debe definirse como regla del negocio. (Si no está definida, recomiendo "parcial con reporte de errores", porque 100k hace el "todo o nada" muy doloroso.)

**RF-06 — Reporte de resultados**
- Al finalizar, el sistema debe generar un resumen: total leídos, válidos, inválidos, procesados, duplicados, tiempo total, y link/descarga de "errores".

**RF-07 — Envío de SMS solo al 100%**
- El SMS (o notificación) debe enviarse solo al finalizar el registro completo del archivo (100%). (esto debería incrementar la velocidad de procesamiento)

**RF-08 — Estado del proceso**
- Debe existir un estado del job: Pendiente / En proceso / Completado / Completado con errores / Fallido / Cancelado.

**RF-09 — Reintentos controlados**
- El job debe soportar reintentos automáticos ante fallas transitorias (red/servicios), con límite de reintentos y backoff.

**RF-10 — Trazabilidad por transacción**
- Cada fila debe quedar asociada a: operador, fecha/hora de carga, origen (archivo), y estado de procesamiento.

## 2) Requerimientos No Funcionales (Performance / Capacidad)

**RNF-01 — Tiempo de procesamiento objetivo**
- Con infraestructura aprovisionada, el sistema debe finalizar 100,000 transacciones en < 60 minutos.

**RNF-02 — Capacidad de throughput**
- El sistema debe soportar >100,000 transacciones en < 1 hora de forma consistente.

**RNF-03 — Escalabilidad***
- Debe poder escalar horizontalmente (workers) y/o verticalmente, sin cambios funcionales.
- Validar si hay varias personas subiendo procesos simultáneamente

**RNF-04 — Uso eficiente de BD***
- Las escrituras deben ser optimizadas (bulk insert/upsert, transacciones por lote, índices adecuados) para evitar degradación severa.
- Validar technical feasibility

**RNF-05 — Resiliencia**
- El proceso debe tolerar fallas parciales sin corromper datos (consistencia y recuperación).

**RNF-06 — SLA de disponibilidad del job**
- El job debe poder ejecutarse aunque el front se caiga (no dependiente de UI).

## 3) Requerimientos de Validación de Datos (Archivo y Filas)

**RV-01 — Formato de archivo**
- Definir formatos aceptados (CSV/XLSX), encoding, separador, tamaño máximo en MB, y estructura esperada.

**RV-02 — Campos obligatorios por fila**
- Cédula, nombre, monto del bono, id_transacción deben ser obligatorios.

**RV-03 — Reglas de negocio por campo**
- Monto numérico, > 0, límites (si aplica).
- Cédula formato válido (11 números).
- id_transacción no vacío y con formato esperado. (como está compuesto el ID)

**RV-04 — Duplicados**
- Reglas explícitas:
  - Duplicado dentro del mismo archivo
  - Duplicado contra lo ya cargado en el sistema
- Acción: rechazar / actualizar / ignorar.

**RV-05 — Validación progresiva (infraestructura)**
- El sistema debe poder validar por lotes sin cargar todo en memoria (streaming).

## 4) Requerimientos de UX/Operación (para el operador)

**RX-01 — Feedback inmediato**
- Al subir el archivo, el sistema debe confirmar "archivo recibido" y crear un job con ID.

**RX-02 — Progreso**
- El operador debe ver progreso: % completado, filas procesadas / total, ETA aproximado (si se puede), y estado.

**RX-03 — Descarga de errores**
- Si hay errores, el operador debe poder descargar un archivo con las filas fallidas y motivo.

**RX-04 — Cancelación**
- El operador (o admin) debe poder cancelar el job si se detecta un archivo incorrecto.
- El sistema debe de borrar lo cargado parcialmente.

## 5) Requerimientos de Auditoría, Seguridad y Cumplimiento (Bonos del Gobierno)

**RAU-01 — Auditoría**
- Registrar: quién subió, cuándo, IP (si aplica), nombre del archivo, hash del archivo, resultados del job.

**RAU-02 — Control de acceso**
- Solo roles autorizados (operador de remesas / supervisor) pueden cargar y disparar generación masiva.

**RAU-03 — Protección de datos**
- Cifrado en tránsito y en reposo para archivos y datos sensibles (cédula/nombre).

## 6) Requerimientos de Observabilidad y Soporte (Clave para Performance)

**ROB-01 — Métricas**
- Tiempo total del job, tiempo por lote, throughput (tx/min), errores por tipo, uso de recursos.

**ROB-02 — Logs trazables**
- Logs con correlation id / job id para debugging
- Logs con identificación de usuario y tareas realizadas.

**ROB-03 — Alertas**
- Alertar si:
  - Job supera 60 min
  - Tasa de errores > X%
  - Worker caído
  - Cola acumulada

## Requerimientos de Negocio

- Cerrar campañas de bono luego de que pase la fecha
- Cuando voy a hacer el pago debo llevar cédula y código
- Debe de quedar una evidencia cuando el pago se efectúe
- Se responsabilizará al cajero o subagente si hay pago fraudulento
- Verificar que dice el SMS
- Verificar vista del cajero/subagente
- Verificar el proceso de cuándo y cómo se manda el SMS, si se manda luego de cargar el archivo o cuando la sucursal tiene el dinero disponible

## Explicaciones Extra

### RNF-03 — Escalabilidad (horizontal y/o vertical) "sin cambios funcionales"

**Qué significa**
- Que si mañana te piden procesar 200k o 500k transacciones, el sistema pueda aguantar aumentando capacidad (más recursos) sin tener que cambiar la lógica de negocio, pantallas o el flujo del usuario.
- Hay dos formas típicas:

**1) Escalar verticalmente (scale up)**
- Darle más potencia a lo mismo: más CPU, más RAM, mejor disco a la misma instancia/servidor/DB.
- Ejemplo: el worker actual tiene 2 vCPU y 4GB RAM → lo suben a 8 vCPU y 16GB RAM.
  - ✅ Ventaja: rápido de hacer.
  - ⚠️ Riesgo: tiene un techo (no puedes crecer infinito). Si el trabajo es muy pesado, igual te quedas corto.

**2) Escalar horizontalmente (scale out)**
- Poner más "workers" en paralelo.
- Ejemplo: en vez de 1 worker procesando lotes, tienes 10 workers que agarran trabajos de una cola y procesan cada uno un chunk del archivo.
  - ✅ Ventaja: escala mucho mejor (puedes sumar workers).
  - ⚠️ Implica que el diseño soporte concurrencia:
    - Los workers no deben pisarse (no procesar la misma fila dos veces).
    - Debe existir partición por lotes/chunks.
    - Debe haber idempotencia/locking para evitar duplicados.

**"Sin cambios funcionales"**
- Desde el punto de vista del usuario/operador:
  - Sigue subiendo el archivo igual.
  - Sigue viendo estados igual.
  - Sigue recibiendo el SMS al final.
  - Lo único que cambia es "cómo" lo procesa por dentro (infra/arquitectura), no el comportamiento de negocio.

**Cómo se valida (medible)**
- Con la misma carga (100k), si aumentas de 2 a 6 workers, el tiempo baja (idealmente casi proporcional, aunque nunca perfecto).
- Con picos de uso, el sistema no se cae ni se vuelve inusable.

### RNF-04 — Uso eficiente de BD (bulk insert/upsert, transacciones por lote, índices)

**Qué significa**
- Que el cuello de botella típico en cargas masivas no sea la base de datos por hacer:
  - Demasiados inserts uno por uno,
  - Demasiadas validaciones/queries repetidas,
  - Falta de índices o índices mal puestos.
- La meta es que la BD reciba menos "golpes" pero más inteligentes.

**1) Bulk insert (inserción masiva)**
- En vez de hacer:
  - 100,000 INSERT individuales,
  - haces: inserts por paquetes, por ejemplo de 1,000 o 5,000 filas por operación.
  - ✅ Resultado: mucho menos overhead (conexiones, commits, locks).
  - ⚠️ Tamaño del lote debe ser configurable porque:
    - Muy grande puede saturar memoria o bloquear,
    - Muy pequeño pierde la gracia.

**2) Upsert (insertar o actualizar)**
- Si puede existir un id_transacción repetido (reintentos, duplicados):
  - Upsert te permite "si existe, actualiza; si no existe, inserta".
  - ✅ Evitas fallas por constraint y reduces lógica extra.
  - ⚠️ Debe estar alineado a la regla de negocio: ¿se permite actualizar? ¿o se rechaza?

**3) Transacciones por lote**
- No hacer "una transacción enorme" para 100k (riesgosa y pesada), ni commits por fila (lentísimo).
- Se hace: una transacción por lote (ej. 1,000 filas), con commit/rollback por lote.
  - ✅ Balance entre consistencia y performance.
  - ⚠️ Define cómo se maneja un error dentro del lote (rechazar todo el lote o aislar fallidas).

**4) Índices adecuados**
- Los índices son como "atajos" para que la BD encuentre rápido cosas como:
  - id_transacción,
  - cédula,
  - job_id / batch_id,
  - combinaciones tipo (id_transacción, job_id) si aplica.
  - ✅ Aceleran validación de duplicados, consultas de estado, etc.
  - ⚠️ Ojo: demasiados índices también pueden hacer más lento insertar, porque cada insert actualiza índices. Entonces aquí hay equilibrio:
    - Índices mínimos necesarios para consultas críticas,
    - Y usar staging tables/estrategias si hace falta.

**Cómo se valida (medible)**
- Tiempo de escritura en BD por 100k registros.
- Número de operaciones a BD: idealmente no 100k queries sueltas.
- Métricas de lock/waits, CPU de BD, IOPS, etc.
- Que no se degrade "horrible" cuando pasas de 10k a 100k.

---

## Borrador Historias de Usuario - Remesas Internas

### Feature 1 — Mejoras en la velocidad de carga

#### Historia de Usuario 1.1: Aceptar archivos de hasta 100,000 filas

**Como** operador de remesas
**Quiero** que el sistema procese generación masiva de pagos especiales en lotes optimizados
**Para** reducir el tiempo total de generación de 2 semanas a ≤24 horas y soportar >100,000 transacciones en <1 hora.

**Criterios de Aceptación:**

Escenario: Procesamiento exitoso de 100k transacciones en menos de 1 hora
- Dado que existe un archivo de cargas con 100k transacciones, el sistema acepta el archivo como válido y no presenta error de límite.
- Dado que existe un archivo de cargas válidas con 100,000 transacciones y recursos de infraestructura aprovisionados, cuando el operador inicia la generación masiva, entonces el sistema finaliza la generación de las 100,000 transacciones en menos de 60 minutos.
- Dado que el usuario carga un archivo válido, el SMS solo se envía al finalizar el registro completo de las transacciones, 100%.
- Nota: Validar que el sistema no tiene la regla para que el archivo tenga un límite de transacciones.

#### Historia de usuario 1.2: Subir múltiples archivos y apilarlos en cola

**Como** operador
**Quiero** adjuntar varios archivos a la vez y que el sistema los coloque en una pila/cola
**Para** procesar varios sin intervención manual entre cargas.

**Criterios de Aceptación:**

Escenario: Múltiples archivos aceptados y encolados
- Dado que el operador selecciona 3 archivos válidos en la UI
- Cuando confirma la subida
- Entonces los 3 archivos aparecen en la cola con estado "Encolado" y orden de subida.

Escenario: Un archivo inválido entre varios
- Dado que 2 archivos son válidos y 1 tiene columnas faltantes
- Cuando se suben los 3
- Entonces los válidos se encolan y el inválido queda con estado "Rechazado" con motivo

### Feature 2 — Actualización individual y masiva de datos de clientes

#### Historia 2.1: Buscar cliente por cédula o nombre en pantalla de mantenimiento

**Como** usuario de mantenimiento
**Quiero** buscar un cliente por cédula o nombre y ver su ficha
**Para** editar sus datos con precisión

**Criterios de Aceptación:**

Escenario: Búsqueda por cédula o nombre devuelve cliente único
- Dado un valor de cédula válido
- Cuando el usuario realiza la búsqueda
- Entonces el sistema muestra la ficha del cliente y estado de última actualización.

Escenario: Búsqueda por cédula o nombre y no se encuentra
- Dado un valor de cédula o nombre inválido
- Cuando el usuario realiza la búsqueda
- Entonces el sistema muestra mensaje indicando "Cliente no encontrado".

#### Historia de Usuario 2.2: Actualizar individualmente cédula, nombre y teléfono desde la pantalla

**Como** analista de operaciones,
**Quiero** editar individualmente el nombre y teléfono de un beneficiario desde la pantalla de mantenimiento de la plataforma
**Para** corregir datos en la base de Remesas Internas y mejorar la efectividad de canje.

**Criterios de Aceptación (Gherkin):**

Escenario: Actualización individual exitosa
- Dado que el usuario está autenticado y con el rol adecuado, visualiza el detalle de cliente X,
- Cuando edita nombre y teléfono con formato válido y guarda,
- Entonces el sistema valida, actualiza el registro y guarda el registro.
- Cuando el usuario es actualizado, muestra un toast al usuario de completado satisfactoriamente.

Escenario: Formato de teléfono inválido
- Dado que el usuario intenta guardar un teléfono con formato inválido,
- Cuando envía la actualización,
- Entonces el sistema rechaza la actualización y muestra mensaje de error indicando el formato requerido.

Escenario: Actualización exitosa o fallida
- Dado que el usuario intentó actualizar un dato del cliente, se registra en un log de auditoría el usuario, hora, fecha y estatus de la operación.

#### Historia de Usuario 2.3: Carga masiva de actualizaciones

**Como** analista de operaciones
**Quiero** subir un archivo CSV para actualización masiva de nombre y teléfono con reporte de resultados
**Para** corregir masivamente la base de clientes y mejorar efectividad del canje.

**Criterios de aceptación (Gherkin):**

Escenario: Carga masiva exitosa con validaciones y resumen
- Dado un CSV con filas con identificador cliente, nombre y teléfono con formato correcto,
- Cuando se ejecuta la carga masiva desde la funcionalidad correspondiente,
- Entonces el sistema aplica las actualizaciones válidas, produce un reporte con filas aceptadas, filas rechazadas (y motivos) y mantiene auditoría por fila.

Escenario: CSV campo requerido faltante
- Dado un CSV le falta columna obligatoria,
- Cuando se intenta subir el archivo,
- Entonces el sistema rechaza la carga y devuelve errores específicos por tipo de fallo.

Escenario: Actualización exitosa o fallida
- Dado que el usuario intentó actualizar un dato del cliente, se registra en un log de auditoría el usuario, hora, fecha y estatus de la operación.

#### Historia 2.4: Historia de diseño UX del módulo de mantenimiento

**Como** product/UX,
**Quiero** un diseño de pantalla de mantenimiento que permita búsqueda, edición y carga masiva con componente progreso
**Para** entregar a desarrollo una especificación visual y de interacción para editar beneficiarios individuales o en lote.

**Criterios de Aceptación:**

Escenario: Entrega de mockups y flujo UX aprobados
- Dado requerimientos funcionales incluidos (buscar por cédula/nombre, editar, subir CSV, progreso)

### Feature 3 — Reenvío de SMS

#### Historia 3.1 — Módulo Web de Reenvío de SMS por bono activo (Front End)

**Como** operador autorizado de la plataforma web
**Quiero** un módulo en el aplicativo web donde pueda seleccionar un bono activo, ver el total de beneficiarios pendientes y ejecutar el reenvío de SMS solo a esos beneficiarios
**Para** incrementar la probabilidad de canje sin alterar datos ni reenviar a quienes ya cobraron

**Criterios de Aceptación:**

Escenario: Visualización de bonos activos
- Dado que el operador accede al módulo de reenvío de SMS
- Cuando el sistema carga la pantalla
- Entonces se muestra una lista desplegable con los bonos activos disponibles

Escenario: Consulta de beneficiarios pendientes
- Dado que el operador selecciona un bono activo
- Cuando el sistema consulta el backend
- Entonces se muestra el total de beneficiarios con estado pendiente (no cobrados)

Escenario: Ejecución de reenvío desde UI
- Dado que el bono seleccionado tiene beneficiarios pendientes
- Cuando el operador presiona el botón "Reenviar SMS a no cobrados" y confirma la acción
- Entonces el sistema envía la solicitud al backend y muestra un mensaje de proceso iniciado exitosamente

Escenario: Bono sin beneficiarios pendientes
- Dado que el bono seleccionado no tiene beneficiarios pendientes
- Cuando el operador intenta reenviar
- Entonces el sistema deshabilita el botón o muestra un mensaje informativo indicando que no hay beneficiarios pendientes

Escenario: Usuario sin permisos
- Dado que el usuario no tiene permiso de reenvío
- Cuando intenta acceder al módulo
- Entonces el sistema oculta la funcionalidad o muestra mensaje de acceso restringido

Escenario (No funcional — usabilidad)
- Dado que el operador ejecuta reenvíos masivos
- Cuando se inicia el proceso
- Entonces la UI muestra feedback inmediato (spinner, estado "procesando" o job_id)

#### Historia de Usuario 3.2 — Lógica de reenvío: consultar pendientes y reenviar (preservando IDs)

**Como** operador autorizado
**Quiero** pulsar un botón "Reenviar a no cobrados" para un bono activo, que consulte la base de datos para identificar sólo los beneficiarios que no han cobrado y proceder a reenviarles el SMS con el mismo contenido e ID original
**Para** recuperar canjes pendientes de forma eficiente sin duplicar ni alterar referencias

**Criterios de Aceptación:**

Escenario: Reenvío exitoso a beneficiarios no cobrados
- Dado que existe un bono activo seleccionado y la base contiene 1..N beneficiarios con transacciones pendientes (estado = PENDIENTE / NO COBRADO)
- Cuando el operador pulsa "Reenviar a no cobrados" y confirma la acción
- Entonces el sistema:
  - Consulta la base y obtiene la lista de beneficiarios cuya transacción está en estado pendiente,
  - Por cada beneficiario encola un envío al gateway SMS preservando el ID de canje y contenido original,
  - Registra cada intento en auditoría (usuario, timestamp, id_transacción, resultado) y devuelve un resumen con totales (reenviados, fallidos, no encontrados)

Escenario: No hay beneficiarios pendientes para el bono seleccionado
- Dado que el bono seleccionado no tiene beneficiarios pendientes (todas transacciones están marcadas como pagadas o canceladas)
- Cuando el operador pulsa "Reenviar a no cobrados"
- Entonces el sistema muestra mensaje informativo "No hay beneficiarios pendientes para este bono" y no realiza llamadas al gateway

Escenario: Fallo del proveedor SMS durante procesamiento
- Dado que la cola de reenvíos está procesando y el gateway reporta error de entrega / timeouts en N% de envíos
- Cuando ocurren errores temporales del proveedor
- Entonces el sistema:
  - Aplica política de reintentos con backoff (configurable),
  - Marca intentos fallidos en el reporte,
  - Genera alerta si la tasa de fallo supera umbral,
  - No marca la transacción como entregada hasta confirmación de entrega

### Feature 4 — Soporte para identificaciones extranjeras (pasaportes)

**Como** operador,
**Quiero** actualizar servicio de validación para tener en cuenta el tipo de documento: si es Pasaporte no imponer validación de 11 dígitos; si es Cédula sí,
**Para** permitir pasaportes sin romper validación del length de la cédula.

**Criterios de Aceptación:**

Escenario: Validación acepta pasaporte de longitud variable
- Dado un registro marcado como tipo "PASAPORTE" con valor alfanumérico válido
- Cuando se valida durante ingest o mantenimiento
- Entonces la regla de 11 dígitos no se aplica y el registro es considerado válido si cumple otras reglas (no vacío, caracteres permitidos)

Escenario: Registro tipo "CEDULA" con ≠11 dígitos falla
- Dado tipo "CEDULA" con 9 dígitos
- Cuando se valida
- Entonces se marca inválido por longitud

Escenario: Registro tipo "CEDULA" con = 11 dígitos
- Dato tipo "CEDULA" con 11 dígitos
- Cuando se valide
- Entonces permite la carga del registro como válido

### Feature 5 — Autenticación y trazabilidad con Entra ID

#### Historia de Usuario 5.1: Integración SSO con Entra ID (login con usuario de red + 2FA)

**Como** colaborador
**Quiero** iniciar sesión con mi usuario de red vía Entra ID y 2FA
**Para** tener credenciales individuales y cumplimiento de seguridad

**Criterios de Aceptación (Gherkin):**

Escenario: Inicio de sesión exitoso con credenciales Entra ID
- Dado que el colaborador tiene una cuenta Entra ID provisionada y permisos asignados,
- Cuando intenta iniciar sesión en la aplicación usando Entra ID,
- Entonces el sistema autentica, aplica roles y registra el usuario en el log de auditoría.

Escenario: Acceso denegado por falta de permisos
- Dado que el usuario está autenticado pero no tiene rol para la operación solicitada,
- Cuando intenta acceder a una función restringida,
- Entonces el sistema muestra "Acceso denegado" y registra el intento fallido en auditoría

#### HU 5.2 — Backoffice para asignar roles y matriz de accesos

**Como** admin
**Quiero** una UI para crear/editar roles y asignar permisos a usuarios
**Para** controlar quién puede consultar, cargar, editar, detener o revertir

**Criterios de Aceptación:**

Escenario: Asignar rol con permisos y efecto inmediato
- Dado un admin autenticado
- Cuando crea un rol y lo asigna a un usuario
- Entonces el usuario obtiene permisos y puede ejecutar acciones según rol.

Escenario: Revisión de matriz de accesos exportable
- Dado la necesidad de auditoría
- Cuando admin solicita matriz
- Entonces la matriz se exporta en CSV con usuario, roles y permisos asignados

### Feature 6 y 7— Resiliencia operativa y notificaciones de interrupciones

#### Historia de Usuario 6.1: Checkpointing y reanudación automática de cargas

**Como** operador
**Quiero** que el sistema detecte interrupciones en el procesamiento y reanude desde el último punto las cargas pendientes
**Para** reducir la pérdida de trabajo y tiempo de recuperación

**Criterios de Aceptación (Gherkin):**

Escenario: Recuperación automática tras corte breve
- Dado que una carga estaba en proceso y se presenta una interrupción breve del servicio,
- Cuando el servicio vuelve a estar operativo,
- Entonces el sistema reanuda las cargas pendientes desde el último checkpoint y notifica el estado de reanudación.

Escenario: Interrupción prolongada que requiere intervención manual
- Dado que la interrupción supera el umbral de recuperación automática,
- Cuando el sistema detecta que no puede reanudar automáticamente,
- Entonces se marca la carga como "en espera", se notifica a operaciones y se genera un reporte con causa posible.

Escenario: Interrupción prolongada y no duplicidad
- Dado que la interrupción es prolongada y requiere intervención manual (subir el archivo nuevamente), el sistema pueda validar las transacciones cargadas y evitar duplicados.

#### Historia de Usuario 7.1: Notificaciones de interrupciones

**Como** responsable de operaciones
**Quiero** recibir alertas (email) cuando el proceso principal se interrumpa o detenga
**Para** actuar rápidamente y minimizar impacto

**Criterios de Aceptación (Gherkin):**

Escenario: Alerta enviada al detectar detención de proceso
- Dado que el proceso de generación masiva se detiene inesperadamente,
- Cuando el monitor detecta la detención,
- Entonces el sistema envía notificaciones a los correos registrados con datos del incidente (ID de carga, usuarios afectados, timestamp)

### Feature 8 y 9— Monitoreo de progreso, control y detención de cargas

#### Historia de Usuario 8.1: Monitoreo de progreso

**Como** operador
**Quiero** ver un componente de monitoreo en línea del progreso de la carga con porcentaje completado y detalles por sub-lote
**Para** saber cuánto falta y detectar cuellos de botella

**Criterios de Aceptación (Gherkin):**

Escenario: Visualización de progreso durante la carga
- Dado que una carga masiva está en ejecución,
- Cuando el operador abre la vista de carga,
- Entonces el sistema muestra porcentaje actual de 0% a 100%, en proceso o completado.

Escenario: Información inconsistente por desconexión temporal de UI
- Dado que la UI pierde conexión temporalmente al servidor de monitoreo,
- Cuando la conexión se restablece,
- Entonces la UI resync con el estado actual y muestra el progreso correcto.

#### Historia de Usuario 9.1: Botón de detener carga con confirmación y detención segura

**Como** operador autorizado
**Quiero** detener una carga en curso (stop) de forma segura
**Para** evitar procesar data errónea enviada por el cliente

**Criterios de Aceptación (Gherkin):**

Escenario: Detención segura de carga en curso
- Dado que una carga está en procesamiento y el operador detecta datos erróneos masivos,
- Cuando el operador pulsa "Detener carga" y confirma la acción,
- Entonces el sistema detiene la aceptación de nuevos sub-lotes, completa transacciones en curso hasta punto de consistencia definido (checkpoint), marca la carga como "Detenida por usuario" y genera reporte con estado por fila.

Escenario: Intento de detener por usuario no autorizado
- Dado que el usuario no tiene permiso para detener cargas,
- Cuando intenta pulsar "Detener carga",
- Entonces el sistema bloquea la acción y registra el intento en auditoría.

Escenario: Reversión de carga con datos erróneos
- Dado que la data cargada antes de finalizar,
- Cuando el usuario pulsa el botón "Detener carga",
- Entonces el sistema hace el reverso de la carga realizada.

### Feature 10 — Módulo de reversión de pagos (Este feature está en investigación)

#### Historia 10.1: Interfaz de búsqueda de transacción para reversión

**Como** cajero/supervisor
**Quiero** buscar transacciones (por ID, cédula) y ver estado contable
**Para** identificar operaciones elegibles para reversión

**Criterios de Aceptación:**

Escenario: Búsqueda muestra transacción y estado contable
- Dado un ID válido
- Cuando se busca en la herramienta de reversión
- Entonces se muestra detalle de la transacción, contabilización y elegibilidad para reversión

Escenario: Transacción no encontrada → mensaje claro
- Dado ID inválido
- Cuando se busca
- Entonces devuelve "Transacción no encontrada"

#### Historia de Usuario 10.2: Reversar transacción con operación compensatoria y contabilidad

**Como** supervisor autorizado
**Quiero** ejecutar la reversión que cree la operación compensatoria y deje el bono disponible en la base de datos
**Para** permitir al usuario intentar nuevamente el cobro del bono.

**Criterios de Aceptación:**

Escenario: Reversión dentro de ventana horaria permitida
- Dado transacción marcada como pagada, pero con errores en la contabilidad, dentro de la ventana de reversión
- Cuando el supervisor solicita reversión y confirma motivo
- Entonces el sistema crea operación compensatoria, ajusta estados, actualiza contabilidad y marca bono como "disponible" para intentar nuevamente el pago.

Escenario: La transacción se pueda reversar dentro de la hora laborable permitida
- El usuario que pueda reversar la transacción tenga los privilegios.

#### HU 10.3 — Auditoría y trazabilidad de reversiones

**Como** auditor
**Quiero** ver quién revirtió, cuándo y motivo
**Para** tener evidencia y cumplir normas

**Criterios de Aceptación:**

Escenario: Registro completo tras reversión
- Dado una reversión ejecutada
- Cuando un auditor consulta el log
- Entonces ve usuario, timestamp, motivo, y ID de transacción original.
