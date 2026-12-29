# EBRO | WebPicking + P2L + AGV Simulator (UC1614)

Simulador de reunión para explorar la integración de WebPicking, Pick-to-Light (P2L) y AGV Fleet Manager. No es una aplicación productiva ni una especificación aprobada. Funciona offline, sin servidores, instalaciones, librerías externas ni conexiones con sistemas reales.

## Principio de funcionamiento (sin mapa en GIMM-WP)

GIMM no mantiene un mapa del circuito ni del recorrido del AGV. En cada TAG solo cruza el **VIN** asociado al AGV con la **IdPosicion** actual:

- Si hay listas pendientes de ese VIN configuradas en ese TAG, las carga para picking (de una en una; si varias comparten TAG, en el orden de la tabla de listas de Configuración), espera la confirmación y autoriza el avance.
- Si no las hay, da la señal de continuar directamente.
- Una lista completada no se repite en otro TAG. Una lista pendiente de un TAG que el AGV ya pasó, o una lista sin ningún TAG, **no bloquea** el avance: simplemente no se carga. Al salir se anota de forma informativa en el registro.

Este principio se aplica a todos los escenarios. Las únicas paradas son las que dependen de datos que GIMM necesita para decidir: AGV sin VIN, sin comunicación con el Fleet Manager y, solo si se elige esa regla, una lista en varios TAG sin TAG activo (OI-01).

## Inicio rápido

1. Abrir `index.html` directamente en Microsoft Edge o Google Chrome.
2. En **Simulación**, elegir un escenario y pulsar **Cargar**. La selección por sí sola no cambia el escenario. La vista principal (circuito, AGV seleccionado, controles y registro) cabe en una pantalla; **Operaciones** e **Incidencias** están debajo.
3. Pulsar ▶ para ejecutar automáticamente, ⏭ para avanzar un paso, ⏸ para detener el reloj y ↻ para reiniciar. Cada paso representa un segundo simulado, no una duración real. Pulsar un AGV del circuito o de la lista **AGVs** (a la derecha) lo selecciona y muestra su VIN, posición, lista y estado. El botón del sol/luna de la cabecera cambia entre modo oscuro y luminoso; se recuerda en el navegador.
4. Cuando un AGV llegue a una lista, pulsar **Confirmar** en el panel del AGV seleccionado o en **Operaciones**. También puede confirmar todas las operaciones activas con el botón de Operaciones. La ejecución automática espera al operario: no confirma por sí sola.
5. Consultar el motivo de parada y el estado de cada lista en **Operaciones y decisiones**; la pestaña **Eventos** muestra los GET, POST y decisiones internos y el registro de la pantalla principal muestra los últimos cuatro.
6. Usar **Introducir incidencia** para ensayar pérdida de comunicación, reintento, duplicado, interrupción o pérdida de VIN. Para recuperar la comunicación, pulsar **Restablecer comunicación**. Para recuperar un VIN simulado, seleccionar el AGV y la incidencia correspondiente.

**Reiniciar escenario** vuelve a la instantánea del momento en que se cargó o importó la base del escenario; descarta los cambios posteriores, incluidas ediciones de la secuencia, configuración, eventos y puntos abiertos. Exporte antes si necesita conservarlos. Cargar otro escenario también sustituye el estado actual. La exportación JSON conserva tanto el estado actual como la instantánea de reinicio.

## Edición

### Secuencia

Añadir y editar vehículos en **Producción**. El orden de las filas pendientes determina la asignación del siguiente VIN; el campo «Secuencia» es el número enviado de manera simulada y **no ordena automáticamente** las filas. Las filas ya asignadas o completadas no se editan ni reordenan. Los VIN deben ser únicos.

- **Listas aplicables**: nombres exactos separados por comas. Se asignan explícitamente al VIN y no se infieren del nombre ni del modelo.
- **TAG activo**: opcional, por ejemplo `SPSA_T2=4`; separe varias elecciones por comas. Si se indica, la lista solo se carga en ese TAG. Si una lista está en varios TAG y no se indica, se aplica la **regla de zona** de Configuración: por defecto se carga en el primer TAG configurado que alcance el AGV, con advertencia OI-01 en el registro; con la regla «Bloquear y avisar» el AGV se detiene. Puede modificarse también en un VIN ya asignado a un AGV; si estaba bloqueado, se reevalúa. Es una hipótesis de demostración, no define la solución real.
- Las ediciones se confirman al salir del campo. Si el valor es inválido, se rechaza el cambio.

Para ver el efecto en el escenario de zonas alternas, cargue «Zonas de picking alternas»: el primer VIN no indica TAG activo (se carga en el TAG 1 con advertencia) y el segundo indica el TAG 4.

### Configuración

La pestaña **Configuración** se maneja **por pantallas** (formularios). Modifique los datos y pulse **Validar y aplicar**:

- **General**: nº de AGV (1 a 12), regla de zona para listas en varios TAG sin TAG activo (OI-01), y modelos.
- **Posiciones del circuito**: tabla en orden de recorrido (la primera es la entrada y la última la salida) con IdPosicion (TAG), IdAGVCircuitosComponentes. Se pueden añadir, reordenar y borrar. Al renombrar un TAG se actualizan las listas que lo usan.
- **Listas y asociación a posiciones**: matriz lista × TAG con casillas. Una lista puede estar en varios TAG y varias listas pueden compartir TAG. Incluye materiales con formato `PN x cantidad; PN x cantidad` y botones ↑ ↓ para el orden de las listas: el orden entre listas lo marca el recorrido del circuito; la tabla solo decide cuál se carga antes cuando varias comparten TAG (hipótesis, BR03 del UC habla de «secuencia configurada» sin detallarla). No hay dependencias entre listas: el circuito es filoguiado y fijo. El nombre de una lista usada en la secuencia no se puede editar ni borrar.
- **Avisos de configuración**: lista sin TAG y lista en varios TAG (OI-01). No impiden aplicar.
- **Avanzado: editar como JSON**: mismo contenido en JSON (`zoneRule`: `first` o `block`; `positions`; `lists`). Si edita el JSON, Validar y aplicar usa ese JSON en lugar de los formularios.

La secuencia `SPSA_T2` → `SPSAB_T2` del contexto no se configura: resulta de que están en TAG distintos del circuito fijo (ejemplo del contexto: TAG 1 y TAG 4). El editor valida identificadores, referencias y la coherencia con la secuencia.

**Cambios con AGV en el circuito:** se permiten cambios de listas, TAG de las listas, materiales, modelos y regla de zona; se usan en la siguiente evaluación de TAG y reevalúan los AGV bloqueados. No se permiten cambios de posiciones, componentes ni nº de AGV mientras haya AGV dentro. Los cambios aplicados no actualizan la instantánea de reinicio; expórtelos si necesita conservarlos.

### Guardar y compartir

- **Guardar en navegador** guarda el estado y la base en almacenamiento local del navegador actual. Se intenta recuperar al volver a abrir. La disponibilidad y persistencia de almacenamiento para archivos locales depende de la configuración del navegador; no se garantiza entre equipos, perfiles o limpiezas de datos.
- **Exportar JSON** descarga la configuración, secuencia, operaciones, AGV, eventos, incidencias y base de reinicio. **Importar JSON** valida la estructura y reanuda el escenario importado en pausa. Utilice solo archivos de confianza y conserve copias externas.
- **Validación** permite añadir, editar y eliminar puntos abiertos. **Exportar CSV** descarga el registro con UTF-8 y separador `;`. La exportación neutraliza prefijos habituales de fórmulas de hoja de cálculo; puede añadirse un apóstrofo protector.

## Documentación contrastada

Se ha leído el texto de `Context/Context.md`, del documento UC1614 v4 y de los objetos de texto de las cuatro diapositivas de kitting. La presentación describe dos zonas, lotes S400/S700/J5 y un objetivo de ≤ 3 minutos por sección; no se simulan tiempos de ciclo. El documento UC incluye imágenes incrustadas y la presentación contiene diagramas: **no se han interpretado visualmente esas imágenes ni verificado la disposición gráfica de los diagramas**. No se dispone por ello de un plano físico validado; el circuito mostrado es inventado. Ningún número de TAG/componente, asignación, material, cantidad, VIN o secuencia del simulador debe considerarse dato productivo.

El UC v4, a diferencia del ejemplo de una única posición por lista de Context, establece explícitamente relaciones de uno o varios TAG por lista y varias listas por TAG (BR01). También define identificación por VIN y TAG (BR02), secuencia configurada (BR03), no repetir operaciones completadas (BR04), autorización tras completar las operaciones exigibles en la posición (BR05) y circuito previsto fijo sin selección dinámica de rutas por GIMM (BR06). El circuito fijo sigue sujeto a confirmación en OI-01.

## Hipótesis y decisiones pendientes

- **OI-01 · Zona activa:** EBRO debe confirmar cómo se determina por lote cuando una lista está asociada a varios TAG. Sin TAG activo indicado, el simulador carga la lista en el primer TAG configurado que alcanza el AGV (puede ser la zona equivocada) y registra una advertencia; opcionalmente se detiene. Ninguna de las dos opciones está definida en el UC.
- **IdPosicion ↔ componente:** Synersight debe confirmar el significado y correspondencia estables. El simulador impone una relación uno a uno por simplicidad, no porque esté acordada.
- **Asignación y recuperación VIN:** se asigna el siguiente VIN de la tabla al entrar y se conserva hasta la salida. Ante VIN ausente se bloquea; restablecerlo manualmente es una recuperación ilustrativa.
- **Cambio de configuración en circuito:** se aplica en la siguiente evaluación de TAG, sin versionado. Faltan reglas sobre qué ocurre con un picking ya cargado o con listas ya completadas si se reasigna su TAG.
- **Principio de funcionamiento (sin mapa en GIMM-WP):** decisión solo con VIN + TAG actual (ver arriba). Una lista que nunca se ejecutó no se detecta ni se recupera; que deba alertarse o recuperarse es una decisión pendiente.
- **Ocupación y tráfico:** GIMM no sabe cuál es el siguiente TAG ni si está libre: lo gestiona el Fleet Manager y el filoguiado. Tras autorizar, el simulador retiene el AGV si otro ocupa el siguiente punto y lo indica como retención del Fleet Manager; es solo una simplificación para dibujar varios AGV sin solaparse.
- **Reintento (estado 3):** tras `MfcVehicleActivityTimeout` GIMM envía el reintento (estado 3) y el Fleet Manager devuelve el estado 1, como en el UC v4; GIMM reevalúa lo pendiente en ese TAG sin repetir lo completado.
- **Salida y reutilización:** el UC indica que la asociación se rompe tras finalizar el picking y avanzar a producción. La liberación y reutilización automática en el siguiente paso son una hipótesis; no se simula el resto del recorrido real.
- **Interrupción:** el operario puede confirmar la operación interrumpida para simular una recuperación; faltan reglas para picking parcial, cancelaciones y reconciliación.
- **Timeout, duplicados y reintentos:** el timeout se introduce manualmente; se representa el ciclo 3 → 1 descrito en UC y se vuelve a evaluar el picking, sin repetir completados. El límite `MaxRetryAttempts`, el intervalo y `MfcVehicleActivityTimeout` no se temporizan; la supresión de duplicados es una hipótesis. No se modelan el fallo de POST con respuesta ambigua ni garantías transaccionales.
- **REST:** el UC describe autenticación Basic, respuestas y `ReferenciaLibre` con VIN, modelo y secuencia. Hay ejemplos POST con `Estado` y `IdEstado` que requieren aclaración. Los mensajes mostrados son ilustrativos, no prueban el contrato. No se usan credenciales, IP reales ni red. Se simulan éxito y caída global, no todos los códigos de error HTTP ni sus políticas específicas.
- **Materiales:** se confirman listas completas, no unidades individuales; no se modelan XML, inventario, controladora real, tiempos de ciclo, seguridad física ni concurrencia del hardware PTL. No son pruebas de integración o seguridad.

## Escenarios comprobados

Se ha ejecutado una batería temporal en **Microsoft Edge en modo headless**, abriendo archivos locales, con 37 verificaciones en la última ejecución (36 correctas; la restante falló solo por un formato de la propia prueba, «87.5%» frente a «87.50%», y el orden del circuito se comprobó correcto), incluida la vista principal en 1366×768 y el panel del AGV seleccionado: los 16 escenarios precargados terminan (o se recuperan) sin bloqueos fuera de los esperados; orden y TAG de carga en `single`, `shared`, `sequential`, `empty`, `completed`, `missed` y `zones`; OI-01 con ambas reglas de zona y recuperación editando el TAG activo; lista sin TAG (no bloquea); orden entre listas de un mismo TAG con los botones ↑ ↓; configuración por pantallas (casillas de TAG, alta de posición y lista, materiales, renombrado de TAG, nº de AGV, JSON avanzado); cambio de TAG de una lista con un AGV en circuito y rechazo de cambios estructurales; importación de estados antiguos y con rechazo de estado corrupto. Las pruebas confirman la lógica simulada, no el protocolo ni el comportamiento de sistemas reales. Google Chrome no se ha probado en este entorno; la aplicación utiliza APIs estándar de navegadores modernos.