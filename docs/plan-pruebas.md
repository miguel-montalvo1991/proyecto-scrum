# Plan de pruebas — HU-018 y HU-019

## 1. Propósito

Definir un banco de pruebas revisable para el registro de préstamos y su consulta administrativa. Se busca verificar reglas funcionales, permisos, persistencia, consistencia de disponibilidad, filtros, accesibilidad básica y tratamiento de errores.

## 2. Alcance

### Incluido

- HU-018: creación de préstamos para sí mismo por un usuario y para usuarios activos por soporte o administración; validación de beneficiario y equipo al confirmar; exclusión mutua sobre un equipo; límite de creación; filtrado local; fecha registrada y ocupación persistente.
- HU-019: consulta de préstamos activos, vencidos y devueltos; identificación de beneficiario y dispositivo; contadores por estado; filtros combinables; conservación de filtros en URL; autorización; estados sin resultados y errores.
- Verificación de uso por teclado, etiquetas/identificación de controles, presentación en computador y móvil, y formato local de fecha cuando los controles y el ambiente estén disponibles.

### Fuera del alcance de esta entrega

- Ejecución contra la aplicación, pruebas de carga, auditoría de seguridad especializada y comprobación visual con capturas: el repositorio recibido está vacío y no contiene aplicación, entorno ni plantillas del curso.
- HU-018 no especifica filtros por atributos concretos del dispositivo ni ordenamiento; se prueba únicamente el filtro local disponible en la interfaz una vez se confirme su campo.

## 3. Referencias y trazabilidad

Las historias suministradas por el usuario son la fuente normativa. Los criterios se identifican como `CA-HU-018-01` a `CA-HU-018-07` y `CA-HU-019-01` a `CA-HU-019-06`. El sufijo del caso usa `CP-018-##` o `CP-019-##`.

| Historia / criterio | Casos |
|---|---|
| HU-018 CA-01 Solicitud propia | CP-018-01, CP-018-02 |
| HU-018 CA-02 Asignación soporte/administración | CP-018-03, CP-018-04 |
| HU-018 CA-03 Equipo ocupado, inexistente o conflicto | CP-018-05, CP-018-06, CP-018-07 |
| HU-018 CA-04 Beneficiario no permitido | CP-018-08, CP-018-09, CP-018-10 |
| HU-018 CA-05 Sesión inválida | CP-018-11 |
| HU-018 CA-06 Filtro local | CP-018-12 |
| HU-018 CA-07 Límite de creación | CP-018-13 |
| HU-018 RNF-002/003/004/005/007 y restricciones 28–30 | CP-018-02, CP-018-05–11, CP-018-13–15 |
| HU-019 CA-01 Consulta autorizada | CP-019-01, CP-019-02 |
| HU-019 CA-02 Aplicación de filtros | CP-019-03–07 |
| HU-019 CA-03 Conservación de consulta | CP-019-08–10 |
| HU-019 CA-04 Acceso no permitido | CP-019-11, CP-019-12 |
| HU-019 CA-05 Consulta vacía | CP-019-13 |
| HU-019 CA-06 Filtro inválido/fallo | CP-019-14, CP-019-15 |
| HU-019 RNF-002/003/004/005/007 y restricciones 24–26 | CP-019-01–15 |

## 4. Enfoque y técnicas

- Pruebas funcionales de caja negra basadas en criterios de aceptación.
- Particiones de equivalencia: usuario propio/ajeno, activo/inactivo, disponible/ocupado/inexistente, autorizado/no autorizado, filtro con/sin coincidencias.
- Análisis de valores límite: décima y undécima creación dentro de una ventana de minuto; valores de filtro vacíos, válidos e inválidos.
- Transiciones de estado: dispositivo disponible → ocupado; préstamo activo → vencido/devuelto (estos últimos estados se cubren en consulta con datos preparados, pues su generación pertenece a otros flujos).
- Pruebas de concurrencia controlada para impedir dos préstamos vigentes del mismo dispositivo.
- Pruebas de navegación/URL, teclado y adaptación a tamaños de pantalla.

## 5. Datos y ambiente requeridos

Preparar un ambiente de pruebas aislado con persistencia habilitada, reloj controlable o marcas de tiempo observables, y cuentas con roles usuario, soporte y administrador. Datos mínimos:

- Usuarios U-OWN activo, U-ACT activo, U-INACT inactivo y una identidad inexistente.
- Dispositivos D-AVAILABLE disponible, D-TAKEN ocupado, D-OTHER de otro tipo y un identificador inexistente.
- Préstamos representativos activos, vencidos y devueltos, con usuarios y dispositivos distinguibles.
- Para pruebas de límite, cuenta autorizada y al menos once dispositivos disponibles (o reinicio controlado del almacenamiento entre intentos); para concurrencia, dos sesiones autorizadas que intenten tomar el mismo equipo.

Los identificadores anteriores son datos lógicos; el equipo debe sustituirlos por los valores reales del ambiente sin usar información personal real.

## 6. Criterios de entrada y salida

**Entrada:** historias y criterios aprobados; aplicación accesible; ambiente identificado; cuentas y datos preparados; versión/build registrada.

**Salida:** todos los casos ejecutados o marcados bloqueados con causa; resultados y evidencias asociados; defectos registrados con pasos reproducibles; sin defectos bloqueantes abiertos para los criterios de alta prioridad.

## 7. Riesgos y preguntas pendientes

| ID | Riesgo / pregunta | Impacto | Acción |
|---|---|---|---|
| R-01 | El repositorio no incluye aplicación, plantillas ni guía 6/7. | No se puede ejecutar ni adaptar el formato institucional. | Incorporar las plantillas oficiales al repositorio cuando estén disponibles. |
| R-02 | HU-018 nombra RN-003/RN-004 como reglas, pero no aporta su texto; HU-019 cita RF-027/RF-029 sin definición. | La expectativa exacta de negocio puede estar incompleta. | Contrastar con catálogo oficial de reglas y requisitos antes de aprobar casos. |
| R-03 | La interfaz/servicio no está disponible para confirmar nombres de filtros, mensajes, códigos HTTP ni formato del selector. | Algunos pasos y oráculos requieren ajuste. | Completar datos de implementación al recibir la aplicación. |
| R-04 | La HU-018 indica fecha y hora local en RNF-007, pero no fija zona horaria. | Riesgo de diferencias entre cliente y servidor. | Confirmar zona del producto y verificar conservación del instante. |
| R-05 | Límite de 10 por minuto no especifica ventana fija/deslizante ni clave de limitación. | El caso de frontera podría variar según diseño. | Confirmar algoritmo y alcance del límite; conservar el caso como comportamiento requerido. |

## 8. Registro de ejecución

Por cada caso, registrar: versión, ambiente, fecha/hora y zona, ejecutor, estado (`Pendiente`, `Aprobado`, `Fallido`, `Bloqueado`), evidencia, defecto asociado y observaciones. Esta entrega deja todos los casos en `Pendiente`.
