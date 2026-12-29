---
name: velneo38-bp-interfaz
description: Criterio técnico para diseñar y programar la interfaz en Velneo 38. Cubre formularios, controles, botones, señales y manejadores de evento, ciclo de apertura (Pre-Inicialización, Post-inicializado, On show), condiciones de visible y activo, validación y guardado, layouts, subformularios y vistas de datos, rejillas, búsquedas, lupas, acciones, menús, toolbars, marco AUTOEXEC, idiomas, CSS, modo oscuro, Velneo Web, móvil y elección de informe. Úsala antes de crear, modificar o revisar cualquier objeto visual de un proyecto de aplicación Velneo, al escribir un manejador de evento, al decidir qué objeto mostrar para una ficha o una lista, cuando un evento no se dispara, un control no se oculta o una rejilla va lenta, y antes de llevar una pantalla a Web o a móvil.
---

# Velneo 38: interfaz

Marcas: **[LÍMITE]** lo impone la plataforma · **[BP]** lo recomienda la documentación · **[vERP]** convención vista en vERP, síguela solo si el proyecto no tiene otra · **[EQUIPO]** regla fijada por el equipo que mantiene estas skills.

## 1. Cuándo usarla y qué leer

Lee este fichero siempre que toques un objeto visual. Después, solo lo que necesites:

| Vas a… | Lee |
|---|---|
| Hacer un formulario, conectar un evento, validar, guardar, colocar controles, incrustar una lista | [references/formularios-eventos.md](references/formularios-eventos.md) |
| Hacer una rejilla, otro visor de lista, una búsqueda, una lupa o un localizador | [references/listas-busquedas.md](references/listas-busquedas.md) |
| Hacer acciones, menús, toolbars, marco, textos por idioma, CSS, informes, o llevar la aplicación a Web o móvil | [references/aplicacion-web-movil.md](references/aplicacion-web-movil.md) |

Otras skills: comandos, planos y transacciones en `velneo38-bp-procesos`; fórmulas en `velneo38-bp-formulas`; índices en `velneo38-bp-datos`; código JavaScript en `velneo38-bp-javascript`; identificadores en `velneo38-bp-nomenclatura`; heredar y ampliar vERP en `velneo38-bp-verp`.

## 2. Reglas imprescindibles

1. **[LÍMITE] Encaja por entrada y salida.** Un formulario con tabla recibe y devuelve una ficha; una rejilla recibe y devuelve una lista. Un formulario sin tabla no tiene origen: solo trabaja con variables. Si no encajan, el objeto no se puede encadenar en una acción o una vista de datos ([formulario](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario), [rejilla](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/rejilla)).

2. **[LÍMITE] En Pre-Inicialización no toques la interfaz.** El objeto aún no está construido ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/conexion-de-evento)). Úsala para decidir si se abre y para preparar variables. `Set retorno proceso = NO` ahí cancela la creación del objeto ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/salidaretornos)).

3. **[EQUIPO] Mostrar, ocultar, habilitar o deshabilitar por manejador va en On show o en un evento posterior; nunca en Pre-Inicialización ni en Post-Inicializado.** En el On show, Velneo reevalúa primero las condiciones de visible y activo de todos los controles y *después* ejecuta el manejador conectado. Lo que hagas antes lo pisa esa reevaluación.
   - **Sin condición previa, usa un manejador.** Si el control ya tiene condición de visible o de activo, pregunta al usuario si la mantiene o pasa a manejador, y no dejes las dos.
   - Excepciones, porque el comando no funciona: activar botones y ocultar columnas de rejilla. Ahí, condición.
   - Matiz: el Post-Inicializado sigue siendo el sitio para cargar **variables locales** que luego lean las condiciones ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/formularios/condiciones-de-visible-y-activo)).
   - Visto en vERP, no copiar: `POS_INI` con decenas de `Interfaz: deshabilitar` (vERP: formulario VTA_FAC_G) o con `Interfaz: ocultar` del botón Eliminar (vERP: formulario ART_M). El modelo bueno es `ON_SHW` (vERP: formulario VTA_FAC_G_ASI_SCR).

4. **[LÍMITE] En On show no abras mensajes ni formularios.** La documentación prohíbe ahí los comandos que generan interfaz ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/conexion-de-evento)). Además se repite cada vez que el objeto vuelve a verse ([tutor de eventos](https://doc.velneo.com/velneo-vtutor/tutores-de-objetos-avanzados/tutor-de-eventos)): el código debe poder ejecutarse varias veces.

5. **[LÍMITE] Un botón no se deshabilita con `Interfaz: deshabilitar`.** El comando no es funcional con botones ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/control)). Usa su propiedad **Condición de activo** con una variable local.

6. **[BP] Condiciones de visible y activo simples y sin punteros.** Se evalúan con cada cambio, incluso con cada tecla. Un singular o un hermano en la condición puede pedir datos al servidor en cada una ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/formularios/condiciones-de-visible-y-activo)).

7. **[LÍMITE] `valueChanged` solo salta cuando el usuario escribe en el control.** No salta si el valor lo cambia un manejador, un proceso o localizar maestro ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/conexion-de-evento)). Para localizar o dar de alta un maestro desde el menú del control, la página de buenas prácticas dice que sí salta ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos)): pruébalo antes de depender de ello. Tras cambiar el valor por código, llama tú al manejador con `Interfaz: ejecutar manejador de evento`.

8. **[LÍMITE] Una sola conexión por control y señal.** Si hay varias, solo se ejecuta la primera. Conecta un manejador que lance a los demás ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/conexion-de-evento)).

9. **[LÍMITE] Dentro de un manejador no se disparan otras señales.** `Interfaz: establecer foco` no lanza Gana foco ni Pierde foco ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/conexion-de-evento)).

10. **[LÍMITE] Valida en «Previo a la ejecución» del botón Aceptar, no solo en Pierde foco.** `Set retorno proceso = NO` ahí anula el botón entero ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/conexion-de-evento)). El acelerador de un botón no mueve el foco, así que un Pierde foco puede no ejecutarse nunca ([botón](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/controles-de-entrada/boton)). Las reglas que protegen el dato van además en la tabla (`velneo38-bp-datos`): por otros caminos no se pasa por el formulario.

11. **[LÍMITE] `Interfaz: aceptar` es la última línea.** Guarda, cierra y termina el manejador; lo que siga no se ejecuta. No vale en formularios de baja ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/formularios-comandos)).

12. **[LÍMITE] `Interfaz: guardar ficha en alta o modificación`, una vez por manejador.** Después no vale ni repetirlo ni usar `Interfaz: aceptar` en ese manejador. Abre y cierra su propia transacción y no funciona con extensiones de ficha ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/formularios-comandos)).

13. **[BP] Vistas de datos en pestañas con modo de carga «Al mostrar la primera vez».** Con «Al iniciar» se cargan todas al abrir aunque nadie las mire ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/formularios/carga-de-subformularios-en-pestana-caja-o-pila)).

14. **[BP] En la rejilla, estilo Optimizado en las columnas que leen un singular de plural, un indirecto o un hermano contiguo.** Se resuelven en segundo plano y no frenan el pintado ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/carga-de-registros-en-objetos-de-lista/rejillas/rejillas-campos-punteros-a-singular)).

15. **[BP] No uses «Suma acumulada de toda la columna» con listas grandes.** Obliga a leer todos los registros ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/carga-de-registros-en-objetos-de-lista/rejillas/totales)). Usa «Fórmula acumulable 3er plano» ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/rejilla/propiedades-de-columna)).

16. **[BP] Filtra con índices de búsqueda, no con fórmulas sobre listas cargadas.** «Fórmula filtro» recorre los registros de uno en uno ([búsqueda](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/busqueda)). La lupa es para refinar lo que ya está en pantalla ([lupa](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/lupa)).

17. **[LÍMITE] `Mensaje` y `Pregunta` detienen el proceso y su transacción** hasta que el usuario responde. Para avisar sin bloquear, `Interfaz: notificación`, solo en primer o segundo plano ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/dialogos)).

18. **[BP] Diseña el formulario como si no hubiera layouts**: cuadrícula, orden de tabulación completo e identificadores propios; después añade los layouts ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/disena-los-formularios-como-si-no-existiesen-los-layouts)).

19. **[LÍMITE] Comprueba Web y móvil antes de elegir control.** En Web, el visor HTML no carga URL externas; en Android e iOS no funciona ([visor HTML](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/controles-de-visualizacion/visor-html)).

## 3. Tabla de decisión

| Si necesitas… | Usa | No uses |
|---|---|---|
| Editar una ficha | Formulario con la tabla asociada | Formulario sin origen con variables que copias a mano |
| Pantalla de filtros más resultados | Formulario sin origen con variables y vista de datos | Un formulario de la tabla |
| Listar registros | Rejilla | Rejilla avanzada «por si acaso» |
| Bandas, columnas fijas, subtotales por diseño | Rejilla avanzada | Varias rejillas en pestañas |
| Elegir un maestro con muchos registros | Edición alfabética con `#CAMPO.NAME`, índice y autocompletar | ComboBox: carga el maestro entero |
| Elegir entre pocas opciones fijas | ComboBox sobre tabla estática | Edición alfabética libre |
| Combo filtrado o que se recarga | ComboView en una vista de datos | ComboBox: solo carga al inicializar |
| Mostrar, ocultar o activar un control sin condición | Manejador en On show, y llamarlo de nuevo cuando cambie el dato | Pre-Inicialización o Post-Inicializado: el On show lo pisa |
| Lo mismo, si el control ya tiene condición | Pregunta: mantener la condición o pasar a manejador | Las dos reglas a la vez sobre el mismo control |
| Activar o desactivar un botón | Condición de activo que lee una variable local | `Interfaz: deshabilitar`, no funciona con botones |
| Condición que se mantiene y necesita lecturas o cálculos | Un manejador lo calcula una vez en una variable local; la condición solo la lee | Singulares, hermanos o funciones en la condición |
| Ocultar una columna de rejilla | Condición de visible de la columna | `Interfaz: ocultar`, no funciona con columnas |
| Refrescar una lista incrustada | `Interfaz: recalcular` | Cerrar y abrir el formulario |
| Leer lo seleccionado en una rejilla incrustada | `Interfaz: procesar ( LST, Seleccionadas )` | Variables globales para pasar el código |
| Refrescar un botón o un texto | Una variable local que lea su condición o contenido | `Interfaz: recalcular`: solo vistas de datos |
| Hacer algo antes de que actúe un botón | Señal «Previo a la ejecución» | Botón pulsado: ya no puedes cancelar |
| Botón que solo ejecuta tu código | Comando «Ejecutar manejador de evento» | Dejar el comando por defecto: el botón acepta |
| Página web externa en Web o móvil | `Abrir nueva pestaña en navegador Web` | Visor HTML |
| Avisar de que algo fue bien | `Interfaz: notificación` | `Mensaje` |
| Trabajo largo desde un formulario | Proceso en tercer plano | Bucle en el manejador, o segundo plano: desde una vista de datos se ejecuta en primero |
| Asistente por pasos | Pila de formularios con `Interfaz: activar subcontrol del contenedor de formularios` | Ocultar y mostrar cajas |
| Formulario más alto que la pantalla | Área de scroll con otro formulario de la misma tabla | Esperar que el formulario haga scroll |

Fuentes de la tabla: en las referencias, junto a cada regla.

## 4. Errores típicos de una IA

- **Pensar en el DOM.** Aquí no hay `onload`, burbujeo ni varios escuchadores por evento. Hay una conexión por señal, y un manejador en curso silencia a las demás señales.
- **Actualizar la pantalla a mitad de un manejador.** La interfaz no se refresca hasta que termina ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/manejador-de-evento)).
- **Llamar a un proceso en primer plano para «ordenar» el código.** Durante ese proceso sí entran otras señales y puede haber reentrada ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/manejador-de-evento)). Pon el código en otro manejador o en un proceso en tercer plano.
- **Escribir una condición con dos comparaciones sin paréntesis.** Las fórmulas van de izquierda a derecha, sin precedencia.
  - Mal: `#CLT & #FCH > 0 | BLQ`
  - Bien: `( ( #CLT > 0 ) & ( ! BLQ ) )`
- **Usar edición numérica para el código de un maestro.** Un maestro va con edición alfabética y contenido `#CLT.NAME`.
- **Poner el foco y creer que ya se validó.** Hay que llamar al manejador de validación de forma explícita.
- **Usar `Pedir formulario` para dar de alta.** No sirve para altas ni bajas ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/formularios-comandos)).
- **Confirmar con `Mensaje` dentro de un Pierde foco.** Provoca nuevas pérdidas de foco ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/conexion-de-evento)).
- **Leer `#CAMPO` en un manejador de rejilla sin ficha en curso.** Antes hay que usar `Leer ficha seleccionada` o, si se está editando la celda, `Interfaz: obtener la ficha en edición de la rejilla`.
- **Copiar vERP sin mirar.** Contiene atajos que la documentación desaconseja; están señalados en las referencias.

### Ejemplo: aceptar con validación

Mal: botón con comando Ejecutar manejador de evento y este código. Lo último no se ejecuta nunca.

```
Interfaz: aceptar
Mensaje ( "Guardado", Información )
```

Bien: botón con comando **Aceptar** y, en su señal «Previo a la ejecución», un manejador que decide.

```
If ( #CLT = 0 )
    Interfaz: notificación ( ~ERR_FALTA_CLT@MI_APP, .Por defecto, .Por defecto )
    Interfaz: establecer foco ( CLT )
    Set retorno proceso = NO
    Finalizar proceso
```

## 5. Lista de comprobación final

- [ ] Cada objeto encadenado recibe lo que devuelve el anterior (ficha, lista o nada).
- [ ] Pre-Inicialización: solo permisos, cancelación y variables. Post-Inicializado: variables y carga. On show o después: mostrar, ocultar, habilitar.
- [ ] Ningún control tiene a la vez condición y manejador que lo cambie, salvo decisión del usuario.
- [ ] El manejador de On show se puede ejecutar varias veces y no abre ventanas.
- [ ] Ninguna pareja control y señal tiene dos conexiones; ningún control une simple-click y doble-click.
- [ ] Todo botón tiene un comando elegido a propósito; se sabe cuál atrapa Intro y no hay aceleradores repetidos.
- [ ] Las validaciones están en «Previo a la ejecución» y las críticas también en la tabla.
- [ ] No hay nada detrás de `Interfaz: aceptar`, ni dos guardados en el mismo manejador.
- [ ] Condiciones de visible y activo cortas, con paréntesis completos y sin punteros lentos.
- [ ] Orden de tabulación revisado a mano, incluidos textos y layouts.
- [ ] Pestañas con listas: modo de carga elegido.
- [ ] Rejilla: columnas de punteros lentos Optimizadas, sin totales que lean toda la lista, sin campos objeto.
- [ ] Búsquedas por índice; `Ordenar lista` después si importa el orden.
- [ ] Textos en constantes o en Nombre, en todos los idiomas del proyecto.
- [ ] Si irá a Web o móvil: sin visor HTML externo, sin puerto serie ni TCP/IP, sin depender de Tecla pulsada ni de drag and drop.
- [ ] Probado como vista **y** como cuadro de diálogo: el foco inicial no se comporta igual.
