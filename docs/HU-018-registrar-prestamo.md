# HU-018 — Registrar un préstamo

## Ficha de análisis

| Campo | Detalle |
|---|---|
| Actor | Usuario, soporte o administrador |
| Prioridad | Alta |
| Requisito / reglas | RF-018; RN-003, RN-004 (texto de reglas pendiente de consulta) |
| Dependencias | RF-002, RF-014, RNF-002, RNF-003 |
| Objetivo | Registrar un préstamo activo al beneficiario permitido y ocupar el equipo de forma consistente. |
| Invariante | No puede haber dos préstamos vigentes incompatibles para el mismo dispositivo. |

## Elementos verificables

1. Autenticación y autorización por rol.
2. Beneficiario permitido y activo cuando soporte/administración asignan a otra persona.
3. Consulta y filtro local de dispositivos disponibles.
4. Revalidación de beneficiario y disponibilidad al confirmar.
5. Creación activa, beneficiario correcto, fecha/hora y ocupación del dispositivo en una sola operación persistente.
6. Rechazo sin efectos ante errores, exceso de solicitudes o conflicto concurrente.
7. Operación por teclado y en computador/móvil.

## Escenarios

| Escenario | Tipo | Criterio | Resultado esperado |
|---|---|---|---|
| E18-01 Usuario solicita para sí mismo | Principal | CA-01 | Préstamo activo a su nombre; fecha registrada; equipo ocupado. |
| E18-02 Usuario intenta alterar beneficiario | Negativo/permiso | Restricción 28–29 | Se rechaza o se fuerza el alcance propio según contrato; nunca asigna a otro usuario. |
| E18-03 Soporte asigna a usuario activo | Principal | CA-02 | El beneficiario seleccionado queda asociado. |
| E18-04 Administrador asigna a usuario activo | Principal | CA-02 | El beneficiario seleccionado queda asociado. |
| E18-05 Equipo ocupado antes de confirmar | Negativo | CA-03 | Rechazo; no se crea préstamo; lista se actualiza. |
| E18-06 Equipo inexistente | Negativo | CA-03 | Rechazo sin cambios. |
| E18-07 Equipo tomado tras selección | Conflicto | CA-03, restricción 30 | Revalidación rechaza y no duplica el préstamo. |
| E18-08 Beneficiario inexistente/no permitido | Negativo | CA-04 | Rechazo sin asignación ni modificación de equipo. |
| E18-09 Soporte/admin selecciona usuario inactivo | Negativo | CA-04 | Rechazo sin efectos. |
| E18-10 Sesión expirada/ausente | Seguridad | CA-05 | Operación rechazada sin crear préstamo. |
| E18-11 Filtrado local | Funcional | CA-06 | Cambios al filtro reducen resultados cargados sin petición por cambio. |
| E18-12 Undécima solicitud en minuto | Límite | CA-07 | Solicitud adicional rechazada; no se crea préstamo adicional. |
| E18-13 Persistencia y atomicidad | Calidad | RNF-003 | Tras aceptación, reinicio conserva préstamo activo y equipo ocupado conjuntamente. |
| E18-14 Accesibilidad/fecha | Calidad | RNF-004/005/007 | Flujo operable por teclado; fecha en español y hora local, instante conservado. |

## Casos de prueba

Estado inicial de todos los casos: `Pendiente`. Los resultados esperados son los oráculos; registrar evidencia real al ejecutar.

### CP-018-01 — Solicitud propia de usuario

- **Cubre:** CA-HU-018-01.
- **Precondiciones:** sesión vigente de U-OWN; D-AVAILABLE disponible.
- **Pasos:** abrir Pedir préstamo; confirmar beneficiario propio; seleccionar D-AVAILABLE; confirmar; consultar detalle del préstamo y disponibilidad.
- **Esperado:** se crea un préstamo activo cuyo beneficiario es U-OWN; se registra fecha/hora; D-AVAILABLE queda no disponible.

### CP-018-02 — Beneficiario propio no sustituido por identidad de otra solicitud

- **Cubre:** restricción 29, RNF-002.
- **Precondiciones:** sesión de usuario autenticada; preparar solicitud con identidad de beneficiario distinta a la identidad autenticada mediante la interfaz/API disponible.
- **Pasos:** enviar solicitud manipulada con U-ACT como beneficiario.
- **Esperado:** el servicio no crea un préstamo a nombre de U-ACT desde el rol usuario; rechaza la solicitud o aplica explícitamente el contrato de solicitud propia, sin asignación ajena.
- **Nota:** confirmar el código/mensaje requerido con el contrato de API.

### CP-018-03 — Soporte asigna a usuario activo

- **Cubre:** CA-HU-018-02.
- **Precondiciones:** soporte autenticado; U-ACT activo; D-AVAILABLE disponible.
- **Pasos:** abrir formulario; elegir U-ACT primero; luego elegir D-AVAILABLE; confirmar.
- **Esperado:** préstamo activo queda asociado a U-ACT y no al operador; dispositivo queda ocupado.

### CP-018-04 — Administrador asigna a usuario activo

- **Cubre:** CA-HU-018-02.
- **Precondiciones:** administrador autenticado; U-ACT activo; D-AVAILABLE disponible.
- **Pasos:** elegir U-ACT, elegir dispositivo disponible y confirmar.
- **Esperado:** préstamo activo asociado al beneficiario elegido; fecha registrada y equipo ocupado.

### CP-018-05 — Equipo ya ocupado al confirmar

- **Cubre:** CA-HU-018-03.
- **Precondiciones:** beneficiario válido; D-TAKEN ocupado.
- **Pasos:** intentar confirmar préstamo para D-TAKEN.
- **Esperado:** rechazo informado; no se crea préstamo adicional; disponibilidad/lista refleja el equipo ocupado.

### CP-018-06 — Identificador de dispositivo inexistente

- **Cubre:** CA-HU-018-03.
- **Precondiciones:** beneficiario válido; disponer de identificador inexistente de dispositivo.
- **Pasos:** enviar confirmación usando el identificador inexistente.
- **Esperado:** rechazo; sin préstamo ni cambios a otros equipos.

### CP-018-07 — Equipo tomado después de seleccionarlo

- **Cubre:** CA-HU-018-03 y restricción 30.
- **Precondiciones:** dos sesiones autorizadas; mismo equipo inicialmente disponible.
- **Pasos:** ambas sesiones cargan/seleccionan el equipo; confirmar desde la primera; confirmar desde la segunda.
- **Esperado:** solo una solicitud crea un préstamo vigente; la segunda recibe rechazo y lista actualizada. No hay doble asignación.

### CP-018-08 — Beneficiario inexistente o no permitido

- **Cubre:** CA-HU-018-04.
- **Precondiciones:** rol soporte/admin; dispositivo disponible; identificador de beneficiario inexistente o no permitido.
- **Pasos:** enviar confirmación con ese beneficiario.
- **Esperado:** rechazo sin crear préstamo y sin cambiar la disponibilidad del dispositivo.

### CP-018-09 — Beneficiario inactivo

- **Cubre:** CA-HU-018-04.
- **Precondiciones:** soporte/admin autenticado; U-INACT inactivo; dispositivo disponible.
- **Pasos:** intentar seleccionar/confirmar préstamo para U-INACT.
- **Esperado:** beneficiario no se ofrece o la confirmación se rechaza; sin préstamo ni ocupación del equipo.

### CP-018-10 — Usuario no puede elegir a otra persona

- **Cubre:** CA-HU-018-04 y restricción 28.
- **Precondiciones:** rol usuario vigente y un segundo usuario activo.
- **Pasos:** inspeccionar flujo; intentar seleccionar o enviar el identificador del segundo usuario.
- **Esperado:** interfaz limita el beneficiario a sí mismo y el servicio impide una asignación a terceros; sin cambios.

### CP-018-11 — Sesión no vigente

- **Cubre:** CA-HU-018-05, RNF-002.
- **Precondiciones:** sesión ausente o expirada; dispositivo disponible.
- **Pasos:** intentar registrar el préstamo.
- **Esperado:** operación rechazada; no se crea préstamo y el dispositivo conserva su estado.

### CP-018-12 — Filtro local de dispositivos

- **Cubre:** CA-HU-018-06.
- **Precondiciones:** catálogo de disponibles ya cargado con dispositivos que coinciden y no coinciden; herramientas de red disponibles.
- **Pasos:** registrar las peticiones iniciales; introducir/modificar texto del filtro local; limpiar filtro.
- **Esperado:** lista se filtra en el cliente sobre los datos cargados; no se envía una nueva consulta por cada cambio; limpiar restaura los elementos cargados.

### CP-018-13 — Límite de diez creaciones por minuto

- **Cubre:** CA-HU-018-07, RNF-006.
- **Precondiciones:** sesión autorizada; ventana de medición limpia; al menos once solicitudes posibles.
- **Pasos:** enviar diez solicitudes de creación dentro de un minuto; enviar la número once dentro de la misma ventana.
- **Esperado:** las primeras diez se procesan según sus datos y la onceava se rechaza por límite; la onceava no crea préstamo. Registrar tiempos exactos.

### CP-018-14 — Persistencia, atomicidad y fecha

- **Cubre:** RNF-003 y RNF-007.
- **Precondiciones:** base persistente; dispositivo disponible; zona horaria local del producto conocida.
- **Pasos:** crear préstamo; observar fecha mostrada y marca de tiempo almacenada; reiniciar servicio; consultar préstamo y dispositivo.
- **Esperado:** préstamo y ocupación persisten juntos; fecha aparece en español/hora local; instante almacenado no cambia por formato.

### CP-018-15 — Uso por teclado y vista adaptable

- **Cubre:** RNF-004 y RNF-005.
- **Precondiciones:** aplicación disponible en computador y viewport móvil.
- **Pasos:** completar el flujo solo con teclado; identificar nombre/etiqueta de campos con lector o árbol de accesibilidad; repetir en vista móvil.
- **Esperado:** orden de foco comprensible, controles identificables y utilizables; contenido no impide completar selección/confirmación en ambos tamaños.
