# HU-019 — Consultar el panel de préstamos

## Ficha de análisis

| Campo | Detalle |
|---|---|
| Actor | Personal de soporte o administrador |
| Prioridad | Alta |
| Requisito / reglas | RF-019; sin regla de negocio específica |
| Dependencias | RF-002, RF-018, RF-027, RF-029, RNF-002 |
| Objetivo | Supervisar préstamos activos, vencidos y devueltos mediante una consulta filtrable y recuperable. |
| Invariante | La consulta es de solo lectura y compartir URL no concede autorización. |

## Elementos verificables

1. Sesión y rol permitidos antes de consultar datos.
2. Identificación inequívoca de beneficiario y dispositivo en cada registro.
3. Inclusión de préstamos activos, vencidos y devueltos y contadores coherentes.
4. Filtros por estado, usuario, dispositivo, correo parcial y tipo de dispositivo; combinación de filtros.
5. Persistencia de filtros en dirección al recargar, abrir enlace y volver atrás.
6. Diferenciación entre resultado vacío y fallo/filtro inválido.
7. Consulta no modifica préstamos; teclado, computador/móvil y fechas localizadas.

## Escenarios

| Escenario | Tipo | Criterio | Resultado esperado |
|---|---|---|---|
| E19-01 Soporte abre panel con registros de estados diversos | Principal | CA-01 | Lista identificable y contadores por estado. |
| E19-02 Administrador abre panel | Principal | CA-01 | Mismos datos autorizados. |
| E19-03 Filtrar por estado | Funcional | CA-02 | Solo registros del estado elegido. |
| E19-04 Filtrar por usuario | Funcional | CA-02 | Coincidencias del usuario elegido. |
| E19-05 Filtrar por dispositivo | Funcional | CA-02 | Coincidencias del dispositivo elegido. |
| E19-06 Filtrar por correo parcial | Funcional | CA-02 | Coincidencias que contienen el fragmento. |
| E19-07 Filtrar por tipo de dispositivo | Funcional | CA-02 | Coincidencias del tipo seleccionado. |
| E19-08 Combinar filtros | Funcional | CA-02 | Intersección de condiciones aplicadas. |
| E19-09 Recargar con filtros | Navegación | CA-03 | URL y controles recuperan los mismos filtros/resultados. |
| E19-10 Abrir enlace y Atrás | Navegación | CA-03 | Se restaura consulta; autorización se vuelve a verificar. |
| E19-11 Sin sesión | Seguridad | CA-04 | No se entregan datos; ingreso solicitado o acceso denegado. |
| E19-12 Rol usuario | Seguridad | CA-04 | Sin datos ni operación restringida. |
| E19-13 Filtros válidos sin coincidencias | Negativo funcional | CA-05 | Estado vacío claro, no error. |
| E19-14 Filtro inválido | Negativo | CA-06 | Error explícito, sin datos falsos. |
| E19-15 Servicio falla | Resiliencia | CA-06 | Error visible, no se presenta como vacío ni inventa registros. |
| E19-16 Consulta de solo lectura y calidad | Calidad | Restricciones/RNF | Registros no cambian; formato y accesibilidad adecuados. |

## Casos de prueba

Estado inicial de todos los casos: `Pendiente`.

### CP-019-01 — Consulta autorizada por soporte

- **Cubre:** CA-HU-019-01, restricciones 24–25.
- **Precondiciones:** soporte autenticado; existen préstamos activos, vencidos y devueltos.
- **Pasos:** abrir panel; inspeccionar filas, identificadores, estados y contadores.
- **Esperado:** se muestran estados indicados; usuario y dispositivo son identificables; contadores corresponden a los registros según definición del producto.

### CP-019-02 — Consulta autorizada por administrador

- **Cubre:** CA-HU-019-01.
- **Precondiciones:** administrador autenticado; mismos datos de referencia.
- **Pasos:** abrir panel y contrastar filas y contadores.
- **Esperado:** administrador consulta la información permitida con beneficiario, dispositivo y contadores identificables.

### CP-019-03 — Filtro por estado

- **Cubre:** CA-HU-019-02.
- **Precondiciones:** registros de los tres estados.
- **Pasos:** aplicar por separado activo, vencido y devuelto.
- **Esperado:** cada consulta solo incluye los registros del estado seleccionado; los controles reflejan el filtro.

### CP-019-04 — Filtro por usuario

- **Cubre:** CA-HU-019-02.
- **Precondiciones:** préstamos de al menos dos usuarios.
- **Pasos:** seleccionar U-ACT como usuario.
- **Esperado:** todas las filas corresponden a U-ACT y se excluyen las demás.

### CP-019-05 — Filtro por dispositivo

- **Cubre:** CA-HU-019-02.
- **Precondiciones:** préstamos asociados a distintos dispositivos.
- **Pasos:** seleccionar un dispositivo concreto.
- **Esperado:** solo aparecen préstamos de ese dispositivo.

### CP-019-06 — Filtro por correo parcial

- **Cubre:** CA-HU-019-02.
- **Precondiciones:** datos de prueba con correos distinguibles y autorizados.
- **Pasos:** ingresar un fragmento que aparece en algunos correos; repetir con fragmento sin coincidencia.
- **Esperado:** primera consulta incluye coincidencias parciales; segunda no incluye registros ajenos. No se requiere coincidencia exacta.

### CP-019-07 — Filtro por tipo y combinación de filtros

- **Cubre:** CA-HU-019-02.
- **Precondiciones:** datos con varios tipos, usuarios y estados.
- **Pasos:** filtrar por tipo; luego combinar tipo + estado + correo parcial (y dispositivo/usuario donde la interfaz permita seleccionarlos conjuntamente).
- **Esperado:** solo aparecen registros que satisfacen todas las condiciones activas; ningún filtro se descarta silenciosamente.

### CP-019-08 — Recargar conserva filtros

- **Cubre:** CA-HU-019-03.
- **Precondiciones:** sesión autorizada.
- **Pasos:** aplicar dos filtros; copiar URL; recargar página.
- **Esperado:** dirección, controles y resultados corresponden a los mismos filtros.

### CP-019-09 — Abrir enlace filtrado

- **Cubre:** CA-HU-019-03 y restricción 26.
- **Precondiciones:** enlace con filtros generado por usuario autorizado.
- **Pasos:** abrir el enlace en nueva pestaña con sesión permitida; repetir sin sesión o con rol usuario.
- **Esperado:** sesión permitida recupera consulta; compartir enlace no concede autorización y no expone datos a otros roles.

### CP-019-10 — Navegación Atrás restaura consulta

- **Cubre:** CA-HU-019-03.
- **Precondiciones:** panel habilita navegación de historial.
- **Pasos:** aplicar filtros A; cambiar a filtros B; usar Atrás.
- **Esperado:** URL, controles y resultados vuelven a filtros A, sujetos a autorización vigente.

### CP-019-11 — Acceso sin sesión

- **Cubre:** CA-HU-019-04, RNF-002.
- **Precondiciones:** sesión ausente/expirada.
- **Pasos:** abrir URL del panel; intentar solicitar directamente el recurso de datos.
- **Esperado:** no se muestran datos ni se ejecuta consulta protegida; se solicita inicio de sesión o se deniega.

### CP-019-12 — Acceso con rol usuario

- **Cubre:** CA-HU-019-04, restricción 26.
- **Precondiciones:** sesión vigente con rol usuario.
- **Pasos:** abrir enlace directo del panel y probar acceso al endpoint asociado.
- **Esperado:** acceso denegado; no hay datos de préstamos administrativos.

### CP-019-13 — Consulta válida sin resultados

- **Cubre:** CA-HU-019-05.
- **Precondiciones:** filtro válido que no coincide con ningún préstamo.
- **Pasos:** aplicar filtro.
- **Esperado:** mensaje/estado vacío claro y controlado; no se presenta como fallo ni aparecen registros ficticios.

### CP-019-14 — Filtro inválido

- **Cubre:** CA-HU-019-06.
- **Precondiciones:** soporte/admin autenticado; posibilidad de enviar un valor de filtro fuera del dominio permitido.
- **Pasos:** aplicar o construir URL con filtro inválido.
- **Esperado:** error correspondiente; no se sustituye por lista vacía ni por datos inventados.

### CP-019-15 — Fallo de consulta

- **Cubre:** CA-HU-019-06.
- **Precondiciones:** mecanismo de fallo controlado del servicio.
- **Pasos:** provocar timeout/error del backend al consultar.
- **Esperado:** el panel comunica el fallo; no presenta el fallo como cero resultados ni muestra información ficticia.

### CP-019-16 — Solo lectura, accesibilidad, adaptación y fechas

- **Cubre:** restricciones 24–25, RNF-003/004/005/007.
- **Precondiciones:** registros de referencia; computador y viewport móvil; acceso a auditoría/BD de pruebas.
- **Pasos:** capturar estado antes; consultar y filtrar; usar solo teclado y revisar identificación de controles; comparar en móvil; verificar fechas y estado persistido.
- **Esperado:** la consulta no cambia préstamo ni disponibilidad; controles se operan por teclado y se identifican; listado/contadores utilizables en ambos tamaños; fechas en español/hora local y coherentes con instantes guardados.
