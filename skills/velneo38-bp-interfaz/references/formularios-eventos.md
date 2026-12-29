# Formularios, controles y eventos

Léelo antes de crear un formulario, conectar una señal, validar, guardar o colocar controles. Marcas: [LÍMITE], [BP], [vERP], [EQUIPO] como en SKILL.md.

## 1. Ciclo de apertura

| Momento | Qué hay | Haz | No hagas |
|---|---|---|---|
| **Pre-Inicialización** | El objeto no existe todavía | Permisos, cancelar con `Set retorno proceso = NO`, preparar variables locales | Comandos que afecten a la interfaz del objeto |
| **Post-Inicializado** | Objeto construido; salta una vez al abrir | Cargar variables, lanzar la carga inicial, fijar el foco | Mostrar, ocultar, habilitar o deshabilitar |
| **On show** | El objeto se hace visible; puede repetirse | Mostrar, ocultar, habilitar, deshabilitar | Mensajes, formularios, cálculos caros |
| **On hide** | Ya está oculto | Tareas ajenas al objeto oculto | Actuar sobre él o sus subobjetos |
| **On close** | A punto de cerrarse | Cancelar el cierre con `Set retorno proceso = NO` | Confiar en ella en multivista en modo árbol: no funciona |

Origen: [conexión de evento](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/conexion-de-evento), [salida y retornos](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/salidaretornos), [tutor de eventos](https://doc.velneo.com/velneo-vtutor/tutores-de-objetos-avanzados/tutor-de-eventos). La fila de mostrar y ocultar es la regla del equipo que sigue.

- **[LÍMITE]** Pre-Inicialización y Post-Inicializado solo se atrapan desde el propio objeto: el formulario padre no puede conectarse a las de un subformulario ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/conexion-de-evento)).
- **[LÍMITE]** En un bloc de formularios saltan al abrir el bloc, no al cambiar de registro ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/conexion-de-evento)). Si cargas datos de la ficha en Post-Inicializado, al pasar a la siguiente verás los de la primera. Usa «Item: cambio de seleccionado».

### Mostrar y ocultar: por qué en On show **[EQUIPO]**

En el On show, Velneo reevalúa las condiciones de visible y activo de todos los controles y, **después**, ejecuta el manejador conectado a esa señal. Un `Interfaz: ocultar` lanzado antes queda pisado por esa reevaluación. La documentación no describe este orden; sí confirma que en Pre-Inicialización no vale ningún comando de interfaz ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/conexion-de-evento)).

Mal, en Post-Inicializado:

```
If ( #ASI = 0 )
    Interfaz: ocultar ( BTN_DES_CON )
```

Bien, en On show:

```
If ( #ASI = 0 )
    Interfaz: mostrar ( BTN_CON )
    Interfaz: ocultar ( BTN_DES_CON )
Else
    Interfaz: ocultar ( BTN_CON )
    Interfaz: mostrar ( BTN_DES_CON )
```

- Escribe las dos ramas. On show se repite y debe dejar siempre el estado correcto.
- Tras una acción que cambie el estado, vuelve a llamar al manejador: `Interfaz: ejecutar manejador de evento ( ON_SHW )` (vERP: formulario VTA_FAC_G_ASI_SCR, manejador BTN_CON).
- Visto en vERP, no copiar: deshabilitar decenas de controles en `POS_INI` (vERP: formulario VTA_FAC_G), incluido un botón, con el que además el comando no funciona. O `Interfaz: mostrar` en `POS_INI` (vERP: formulario ENT_M).
- Alternativa con condición, solo si el usuario la prefiere o el control es un botón: una variable local `BLQ` calculada en Post-Inicializado y la condición de activo `! BLQ` en cada control (vERP: formulario VTA_FAC_G, controles CMR, CTT, FPG, SER, ALM).

### Patrón de apertura de vERP **[vERP]**

`PRE_INI` comprueba el permiso y cancela; `POS_INI` prepara y termina con un script de personalización (vERP: formularios VTA_FAC_G, ENT_M, ART_M, SAL_C_SCR):

```
Rem ( Control de permisos )
Set ( ETQ_PRM, "MI_TABLA.editarNo" )
If ( fun:PRM_USR@MI_DAT( ETQ_PRM ) = "1" )
    Mensaje ( ~MSG_FRM_NO_AUT@MI_DAT, Información )
    Set retorno proceso = NO
    Finalizar proceso
```

- El mensaje es una ventana aparte, no toca el formulario que se está creando. Pero en subformularios vERP cancela **sin** mensaje (vERP: formulario VTA_FAC_G_ASI_SCR): si no, saldría un aviso por pestaña.
- Si una condición necesita un cálculo pesado, se resuelve una vez en `PRE_INI` y se guarda en variable local (vERP: formulario SAL_C_SCR, variable MES_TXT_CIE).
- Ocultar un formulario no protege los datos: los permisos se comprueban también donde se escriben.

## 2. Señales: cuál elegir

| Quieres… | Señal | Trampa |
|---|---|---|
| Reaccionar mientras se escribe | `valueChanged` | Salta en cada pulsación. Activa el estilo «Retardo señal valueChanged» si lanzas búsquedas |
| Validar al salir del campo | Pierde foco | No salta con el acelerador de un botón. Sin mensajes ni formularios |
| Preparar algo antes de editar | Gana foco | En rejilla editable salta por celda |
| Validar antes de guardar | Previo a la ejecución, en el botón | No existe en botones que despliegan un menú |
| Hacer algo tras guardar | Posterior a la ejecución, en el botón | No salta si el manejador del botón usa `Interfaz: aceptar` |
| Responder a una opción de menú | Acción disparada | La acción debe tener comando «Disparar señal» y se atrapa en el objeto que la emite |
| Sincronizar con una lista | Lista cambiada | Salta al acabar la carga completa; tipo en `EVENT_PARAMS[1]` |
| Detectar cambio de fila | Item: cambio de seleccionado | Usa `Leer ficha seleccionada` |
| Guardar antes de cambiar de fila | Item: pre cambio de seleccionado | Solo en formularios con origen |
| Teclas especiales | Tecla pulsada o Tecla soltada | No funciona en Android ni iOS |
| Refresco periódico | Timer | Refresca controles y puede comerse el espacio final mientras se escribe |

Origen: [conexión de evento](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/conexion-de-evento), [variables locales especiales](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/variables-locales-especiales), [movilidad](https://doc.velneo.com/velneo-vclient/movilidad).

- En vERP y en las herramientas de edición, `valueChanged` aparece como «Value changed», y «Edición pre-aceptada» como «Pre-Edición aceptada» (vERP: rejilla CTT_M_EML). «Contents changed» está obsoleta ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/conexion-de-evento)).
- **[LÍMITE]** En Android, `valueChanged` no salta hasta tabular o aceptar ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/conexion-de-evento)). No bases en ella una búsqueda sin botón.
- **[LÍMITE]** No pongas simple-click y doble-click en el mismo control: el doble click dispara también el simple ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/conexion-de-evento)).
- **[BP]** «Ratón: botón soltado» mejor que «botón pulsado»: el usuario aún puede arrepentirse moviendo el ratón fuera. En botones, «Botón pulsado». ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos))
- `EVENT_SENDER_COL`, alfabética, dice en qué columna estás en una rejilla editable. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/variable-local))
- `EVENT_PARAMS` es una variable local que declaras tú: alfabética, array, una dimensión. `EVENT_SENDER_ID` dice qué botón se pulsó cuando varios comparten manejador ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/variables-locales-especiales)).
- Patrón de cuadro de búsqueda: `valueChanged` lanza la búsqueda, y Tecla soltada la fuerza con Intro (16777220 y 16777221) y pasa el foco a la lista con flecha abajo (16777237) (vERP: formulario DOC_W_MEN, manejador TXT_BUS_KEY).

### Orden de un botón **[LÍMITE]**

Tecla o ratón pulsado → soltado → **Previo a la ejecución** → Botón pulsado → comando del botón → **Posterior a la ejecución** ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/conexion-de-evento)). Un `Set retorno proceso = NO` en el previo anula todo lo que viene detrás.

### Dentro del manejador

- **[LÍMITE]** Mientras se ejecuta no saltan otras señales. `Interfaz: establecer foco` no lanza Gana ni Pierde foco. Si ese código hace falta, llámalo ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/conexion-de-evento)).
- **[LÍMITE]** `Interfaz: ejecutar manejador de evento` solo lanza manejadores del propio objeto, no de sus subobjetos ni del marco. Devuelve 0 en su variable booleana si el llamado hizo `Set retorno proceso = NO` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/ejecucion)). Úsalo para reaprovechar validaciones:

```
Interfaz: ejecutar manejador de evento ( BTN_ACE_PRE, OK )
If ( ! OK )
    Set retorno proceso = NO
    Finalizar proceso
```

  (vERP: formulario VTA_FAC_G, manejador GAN_FOC_POR_DTO)
- **[LÍMITE]** La pantalla no se refresca hasta que el manejador acaba ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/manejador-de-evento)). Un «Procesando…» puesto al principio no se verá.
- **[LÍMITE]** En las vistas de datos no hay multitarea: un proceso en segundo plano disparado desde un manejador se ejecuta en primero ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/manejador-de-evento)). Para no cargar al cliente, tercer plano. vERP sí los lanza en segundo desde formularios (vERP: formulario VTA_FAC_G, manejador IA_AUD); no des por hecho que el usuario pueda seguir trabajando.
- **[LÍMITE]** Todos los manejadores encadenados comparten una sola transacción ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/manejador-de-evento)).
- **[BP]** Manejadores cortos, cada uno con una tarea: verificar, escribir, cambiar la interfaz. Comparten origen, variables locales y cestas locales con los que llaman, así que partirlos no cuesta. Una cesta local dura hasta que acaba el manejador principal ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/cestas)). ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos))
- **[LÍMITE]** Un proceso en primer plano llamado desde un manejador sí deja pasar señales. El usuario puede volver a pulsar ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/manejador-de-evento)).
- **[LÍMITE]** Las variables locales de formularios y listas viven lo que vive la instancia. En el marco son locales a cada manejador ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/manejador-de-evento)). Pon a cero las que uses como indicadores al empezar:
  - Mal: `If ( ERR )` sin inicializar; un error antiguo sigue bloqueando.
  - Bien: `Set ( ERR, 0 )` en la primera línea (vERP: formulario VTA_FAC_G, manejador BTN_ACE_PRE).

## 3. Condiciones de visible y activo

- **[EQUIPO]** Para un control nuevo, mejor un manejador en On show. Estas reglas valen para las condiciones que ya existen y para lo que el manejador no puede hacer: botones y columnas.
- **[BP]** Se evalúan con cada cambio en el formulario. Fórmulas cortas, sin singulares ni hermanos; lleva esos valores a variables locales ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/formularios/condiciones-de-visible-y-activo)).
- **[LÍMITE]** Las condiciones de visible de las pestañas solo se evalúan al inicializar ([separador](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/contenedores/separador-de-formularios)). Para cambiarlas en caliente usa los comandos de subcontrol ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/control)).
- **[LÍMITE]** `Interfaz: deshabilitar` no funciona en botones y `Interfaz: ocultar` no funciona en columnas de rejilla ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/control)). Ojo: el ejemplo de `Interfaz: deshabilitar` de esa misma página usa un botón. Hazle caso al comentario, no al ejemplo.
- Condiciones habituales **[vERP]**: `registerExist()` para el botón Eliminar, que así no sale en altas (vERP: formulario ENT_M, control BTN_SUP). Un separador entero inactivo hasta tener la cabecera completa (vERP: formulario VTA_FAC_G, control SEP).
- Visto en vERP, no copiar: `#EMP.NO_STK = 0` en la condición de visible (vERP: formulario VTA_FAC_G, control ALM). Es un puntero leído en cada evaluación.

## 4. Botones

- **[LÍMITE]** Un botón sin comando elegido acepta el formulario (guía `automatismos` del servidor MCP de Velneo). Si solo debe lanzar tu código, pon «Ejecutar manejador de evento» ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/controles-de-entrada/boton)).
- **[LÍMITE]** Intro pulsa el botón por defecto; si no marcas ninguno, el que tenga comando Aceptar. Si marcas varios, atrapa Intro el último en el orden de tabulación. Dos aceleradores iguales en el mismo contexto se anulan: no se dispara ninguno ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/controles-de-entrada/boton)).
- **[vERP]** `BTN_AVA_CTL` hace que Intro avance de campo en vez de aceptar. Es un botón plano, por defecto, con comando «Mover foco al control siguiente» y visible solo si el usuario lo tiene configurado así: `$USR_TEC_INT_ACE@MI_DAT = 0` (vERP: formularios VTA_FAC_G, ENT_M y sus subformularios). Va también en cada subformulario. Ojo: si convive con un `BTN_ACE` también marcado por defecto (vERP: formulario ENT_M), decide el orden de tabulación.
- **[vERP]** `BTN_ACE` con F12, `BTN_CNC` y `BTN_SUP` con Ctrl+E y a la izquierda, separados por un espaciador (vERP: formulario ENT_M). La documentación aconseja evitar las teclas de función en menús de contexto porque el sistema ya usa muchas ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/teclas-aceleradores)).
- «Aceptar sin cerrar» solo sirve en altas y en modal. «Deshacer», solo con bloqueo duro ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/controles-de-entrada/boton)).
- «Ejecutar proceso» en un botón admite procesos sin origen o con origen ficha de la tabla del formulario ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/controles-de-entrada/boton)).

## 5. Guardar, cancelar y bloquear

- **[LÍMITE]** `Interfaz: aceptar` termina el manejador y no vale en bajas ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/formularios-comandos)).
- **[LÍMITE]** `Interfaz: guardar ficha en alta o modificación`: una vez por manejador, transacción propia, incompatible con extensiones de ficha ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/formularios-comandos)). Úsalo antes de imprimir o de lanzar un proceso en el servidor: el servidor solo ve lo que está en disco.
- Visto en vERP, no copiar: guardar dos veces en el mismo manejador (vERP: formulario VTA_FAC_G_ASI_SCR, manejador BTN_VRF_ASI); guardar y luego `Interfaz: aceptar` (vERP: formulario VTA_FAC_G, manejador FAC_ENV_VFT).
- `Pedir formulario` no sirve para altas ni bajas ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/formularios-comandos)).
- **Bloqueo blando** (por defecto): si dos usuarios cambian campos distintos, los cambios se funden; si es el mismo campo, **se graba el primero que guarda y el segundo recibe un error: sus cambios no se escriben** ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/bloqueo-blando-vs-bloqueo-duro)). Las páginas de formulario y formulario QML dicen que gana el último: es una errata. **Bloqueo duro**: abre transacción y bloquea la ficha hasta cerrar ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario)). Solo para fichas donde fundir cambios sea un error.
- **[LÍMITE]** No uses un formulario con bloqueo duro como dock: cerrar un dock lo oculta, no lo cierra, y la ficha sigue bloqueada ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario)).
- **[LÍMITE]** Con bloqueo blando, cada línea que se da de alta desde el formulario es una transacción propia. Cancelar la cabecera no borra las líneas ya grabadas. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/como-gestionar-las-transacciones))
- **[LÍMITE]** Con estilo Optimizado la ficha se carga en segundo plano. Guardar antes de que acabe da «Datos pendientes de cargar» ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario)).
- **[LÍMITE]** Un formulario lanzado desde un proceso, o desde otro cuadro de diálogo, es siempre cuadro de diálogo ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario)).
- **Vista única** evita pestañas repetidas: si el formulario ya está abierto, con el mismo registro si lo tiene, lo activa en vez de abrir otro. Solo en modo vista. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario))
- Para impedir que se cierre un formulario, On close y `Set retorno proceso = NO`: funciona en vista y en cuadro de diálogo. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/conexion-de-evento)) La página de buenas prácticas aún dice que On close solo existe en el marco, y propone quitar el botón de cerrar y poner un «Cancelar» propio. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos)) Vale la primera, que es la ficha de la señal.
- **Avisar de varios errores a la vez [vERP]**: el previo del Aceptar encadena notificaciones, pone el foco en el primer control con error, marca `ERR` y solo al final hace `Set retorno proceso = NO` (vERP: formulario VTA_FAC_G, manejador BTN_ACE_PRE). El usuario lo corrige todo de una vez.
- **Alta de un plural con el maestro sin grabar [LÍMITE]**: si el alta sale de una vista de datos de plural, Velneo rellena el maestro y, si está en alta, lo graba antes ([doc](https://doc.velneo.com/velneo-vclient/funcionalidades-especificas/formularios-induccion-automatica-del-maestro-en-altas-de-registros-de-tablas-plurales)). No inventes un guardado previo.
- **Extensiones de ficha**: editan otra ficha en el mismo formulario. Para dar de alta un maestro nuevo, pon antes el puntero a 0 ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/fichas-de-extension)).

## 6. Controles de edición

- **Maestro**: edición alfabética con `#CLT.NAME`. La edición numérica no es para maestros ni fórmulas ([numérica](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/controles-de-edicion/edicion-numerica)). Autocompletar necesita un índice; el subindexador acota la búsqueda (por ejemplo, solo clientes); las máscaras no valen en enlazados ([alfabética](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/controles-de-edicion/edicion-alfabetica)).
- **[vERP]** El control de maestro lleva índice de nombre condicionado como subindexador (`NOM_ES_CLT`), rejilla ligera como vista de lista y menú a la derecha con localizar, nuevo y editar (vERP: formulario VTA_FAC_G, control CLT, menú VTA_FAC_G_BTN_CLT).
- **[BP]** La rejilla de «Vista de datos de lista» no debe tener formularios asociados: al abrirlos, el foco no vuelve al control ([alfabética](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/controles-de-edicion/edicion-alfabetica)).
- **«Modo de validar enlazado»** decide si se puede salir del campo con un texto que no existe: no validar, validar permitiendo vacío o validar sin permitir vacío ([doc](https://doc.velneo.com/velneo-vclient/funcionalidades-especificas/edicion-de-campos-enlazados-a-maestro)). Con «No validar», comprueba tú el puntero al aceptar.
- **ComboBox**: carga todos los registros y solo al inicializar. Contenido `#CAMPO.NAME` si es maestra de datos, `#CAMPO` si es estática ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/controles-de-entrada/combobox)).
- **ComboView**: va en vista de datos, se filtra y se recalcula. Necesita un icono, aunque sea nulo, porque fija el alto de cada elemento ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/comboview)).
- **Edición numérica**: muestra 18 caracteres como máximo ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/controles-de-edicion/edicion-numerica)). El número de decimales puede ser una fórmula: `$DEC_RED@MI_DAT` (vERP: formulario VTA_FAC_G, control BAS_TOT).
- **Etiquetas**: control «Nombre de campo» si el texto es el del campo ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/controles-de-visualizacion/nombre-de-campo)). «Texto estático» para lo demás.
- **Visor HTML**: motor Chromium; no emite foco, ratón ni tecla; el HTML directo debe pesar menos de 512 KB; no funciona en Android ni iOS ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/controles-de-visualizacion/visor-html)).
- **Tree widget**: solo se maneja con JavaScript ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/tree-widget)).

## 7. Layouts y tabulación

- **[BP]** Primero alinea en la cuadrícula, numera el orden de tabulación completo y pon identificadores; luego, layouts ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/disena-los-formularios-como-si-no-existiesen-los-layouts)). Un formulario ordenado sigue siendo editable si hay que quitar un layout.
- **[LÍMITE]** «Ordenar los controles para la tabulación» ordena por X y después por Y, es decir, por columnas ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario)). En una ficha de dos columnas salta mal. Repásalo a mano.
- Anida horizontal, vertical y grid. Los controles ocultos ceden su espacio. Los espaciadores no funcionan dentro de un grid ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/layout)). En vERP usan un texto estático vacío de ancho fijo como separador en el grid (vERP: formulario VTA_FAC_G, control TXT_ESP_1).
- Ancho y alto en layout: «Fijo» para códigos, fechas y botones; «Proporcional» para nombres y listas; «Por defecto» para el resto ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/layout)).
- **[vERP]** Esqueleto de una ficha: layout vertical, márgenes de 24 y estas franjas: `LAY_TIT` (título, código, ayuda), `LAY_CAB` (grid de cabecera), `LAY_DET` (separador o vista de datos), `LAY_TOT` (totales) y `LAY_PIE` (botones). Espaciado 12 y margen superior 24 entre franjas (vERP: formularios VTA_FAC_G, ENT_M).
- **[vERP]** Identificadores: el control de un campo se llama como el campo (`FCH`, `CLT`) y su etiqueta `TXT_` más el campo. Los prefijos que pone vDevelop al arrastrar son otros (`ALF_`, `NUM_`, `FCH_`…) ([tabla](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario)). Elige uno de los dos criterios y no los mezcles; detalle en `velneo38-bp-nomenclatura`.
- **[vERP]** El «Título opcional» es una función que recorta la longitud: nombre del objeto más nombre del registro. `getCurrentObjectName()` evita escribir el nombre a mano (vERP: formularios ENT_M, ART_M).

## 8. Subformularios y vistas de datos

- **[LÍMITE]** Una vista de datos encadena objetos como una tubería y el último debe poder mostrarse. Ejemplo: proceso ficha a lista y rejilla ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/contenedores/vista-de-datos)). En vERP: `VTA_FAC_G_TO_MOV` → rejilla `MOV_G_VTA_FAC` (vERP: formulario VTA_FAC_G_DET, control LIN).
- **Modo de carga** ([control](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/contenedores/vista-de-datos), [buena práctica](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/formularios/carga-de-subformularios-en-pestana-caja-o-pila)):

| Modo | Cuándo |
|---|---|
| Al iniciar | Solo si se ve nada más abrir o un manejador la usa desde el principio |
| Al mostrar la primera vez | Varias pestañas con listas que no cambian desde fuera |
| Siempre que se muestra (por defecto) | Otra pestaña o proceso cambia esos registros |

- **[LÍMITE]** En Web, «Al inicializar» se comporta como «Al mostrar la primera vez», y la carga es asíncrona ([doc](https://doc.velneo.com/velneo-vclient-web)). No cuentes con la lista rellena en Post-Inicializado.
- Refresca con `Interfaz: recalcular`; solo vale para vistas de datos ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/vista-de-datos-comandos)).
- Lee o cambia su contenido con `Interfaz: procesar`; pasa valores con `Interfaz: set variable local de vista de datos` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/vista-de-datos-comandos)).
- Para llegar a un control anidado se escribe la ruta: `SEP.IMP.SCR.BAS_GEN` es pestaña, subcontrol, scroll y control (vERP: formulario VTA_FAC_G, manejador POS_INI). Cambiar el identificador de un contenedor rompe esas rutas.
- **Pila de formularios**: solo cambia con `Interfaz: activar subcontrol del contenedor de formularios` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/contenedores/pila-de-formularios)). vERP la usa para alternar datos básicos y completos (vERP: formulario ENT_M, control PILA_PRIN).
- **[LÍMITE]** El formulario no tiene scroll: mete el contenido en otro formulario de la misma tabla dentro de un área de scroll ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/contenedores/area-de-scroll)). vERP lo nombra con sufijo `_SCR` (vERP: formularios SAL_C_SCR, VTA_FAC_G_ASI_SCR).
- **[LÍMITE]** Área de scroll, layout, espaciador y vista de datos no emiten señales propias en el formulario. Los eventos de una lista se programan **en la rejilla**. Dato de la guía `automatismos` del servidor MCP de Velneo; no está en la documentación web.
- **Punto de inserción [vERP]**: un separador termina en un subformulario de inserción para que otros módulos añadan pestañas (vERP: formulario VTA_FAC_G, subcontrol INS). Los formularios solo se insertan en un separador de formularios ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/insercion)).
