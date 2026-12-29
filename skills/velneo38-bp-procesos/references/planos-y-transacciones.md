# Planos, transacciones, bloqueos y triggers

Léela si el proceso escribe en disco, se lanza fuera del 1º plano o llama a otros procesos o funciones.

## 1. Planos

| Plano | Dónde corre | ¿Espera el llamador? | Para qué |
|---|---|---|---|
| 1º local | Donde ya esté el llamador: cliente o servidor | Sí | Interfaz, validación, proceso corto |
| 2º local multitarea | Otro hilo del cliente | No | Que el usuario siga trabajando |
| 3º servidor | Servidor | Sí | Cálculo y escritura con muchos registros |
| 4º servidor | Cola secuencial del servidor | No | Tareas largas o diferidas |
| 5º agente | Máquina del servidor, fuera de vServer | No | Lo que vServer no sabe hacer, como PDF |

Origen de la tabla: ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso)) ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/procesos-1-2-y-3-plano-cuando-usar-cada-uno))

- **[LÍMITE] «1º plano: local» no significa «en el cliente».** Llamado desde un proceso en 3º, corre en el servidor. Un 1º plano dentro de un 3º es lo correcto para subrutinas. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/ejecucion)) (vERP: Proceso VTA_FAC_G_CON)
- **[LÍMITE]** Funciones y manejadores de evento corren siempre en 1º. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/funcion))
- **[LÍMITE]** El 2º plano no existe en el servidor (triggers, 3º, tareas programadas, vModApache en modo server) ni en procesos JavaScript, ni se puede lanzar desde 5º. Desde el servidor, lo asíncrono es 4º. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso))
- **[LÍMITE]** Desde un manejador de una vista de datos, un 2º plano se ejecuta en realidad en 1º. No cuentes con que libere la pantalla. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso))
- **[LÍMITE]** El 5º plano solo se lanza desde un proceso en 4º y requiere la funcionalidad activada en el servidor. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso))
- **[LÍMITE]** En 5º plano no hay comandos SDV, compactación de tablas ni protocolo TCP. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso))
- **[LÍMITE]** `Disparar objeto` no admite 2º plano; `Ejecutar proceso` sí. En 3º, `Disparar objeto` solo acepta procesos y búsquedas; en 4º, solo procesos. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/objeto-grupo-de-comandos))
- **[BP]** En 1º y 2º, los datos de los registros viajan entre cliente y servidor. Muchos registros: 3º. Pero todo lo que mandas a 3º carga el servidor, que es compartido. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso)) ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/procesos-1-2-y-3-plano-cuando-usar-cada-uno))
- **[LÍMITE]** En 3º y 4º se aplica la configuración regional del servidor, no la del usuario. Formatea fechas y números de forma explícita. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso))
- `getExecutionLevel()` devuelve el plano actual. Sirve para notificar solo si hay cliente (vERP: Proceso VTA_PED_G_IA_GEN). ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-api))

### Qué comando vale en cada plano

| Comando o grupo | Dónde vale | Si te equivocas | Origen |
|---|---|---|---|
| `Pregunta`, `Pedir dato`, formularios, localizadores, ventanas de selección | Solo 1º con cliente | Se ignora | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/dialogos)) |
| `Mensaje` | 1º: ventana. 2º: barra de estado. 3º: panel de mensajes de vAdmin | El usuario no lo ve | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso)) |
| `Interfaz: notificación` | 1º y 2º | No aparece | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/dialogos)) |
| Resto de comandos `Interfaz: …` | Solo manejadores de evento | No disponible | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/control)) |
| Imprimir o exportar informes | No en 3º, 4º ni triggers; para PDF en servidor, 5º | No se generan | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/listas)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso)) |
| `Compactar tabla` | No en 1º ni 2º | No hace nada | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/tablas)) |
| `Ejecutar documento` | No en 3º; usa `Ejecutar comando del sistema` | No se abre | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/sistema/comandos-de-sistema)) |
| Ficheros, portapapeles, ejecución de aplicaciones | En la máquina del plano | Lees `C:\` del servidor, no la del usuario | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/sistema/comandos-de-sistema)) |

### Duración y paradas: la documentación se contradice

- **Instrucción larga en 3º plano.** La página de proceso habla de más de 2 minutos ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso)); las de ejecución y objeto, de más de 10 ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/ejecucion)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/objeto-grupo-de-comandos)). En ambos casos el proceso se desengancha y se deshace. Actúa como si el límite fuese 2 minutos *por instrucción*. El límite no es del proceso completo.
- **Cola de 4º plano al parar el servidor.** Dos páginas dicen que lo pendiente se elimina ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso)) ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/procesos-1-2-y-3-plano-cuando-usar-cada-uno)); otras dos, que se guarda y se relanza ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/cola)) ([doc](https://doc.velneo.com/velneo-vserver/funcionalidades/colas-de-procesos-en-4o-plano)). Diseña el proceso para que perderlo o repetirlo no haga daño: marca en la tabla qué está pendiente y qué está hecho.

## 2. Transacciones

- **[LÍMITE] Son automáticas.** Empieza con el primer comando que escribe en disco y acaba al terminar el proceso que la abrió. No hay BEGIN ni COMMIT. ([doc](https://doc.velneo.com/velneo-vserver/funcionalidades/sistema-transaccional)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/transacciones-comandos))
- **[LÍMITE]** `Cambiar título de la transacción` solo tiene efecto en vAdmin si va antes de la primera escritura. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/transacciones-comandos))

| Situación | Resultado | Origen |
|---|---|---|
| Llamador sin escrituras que llama a A, B y C | Tres transacciones; si falla B, A queda grabado | ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/como-gestionar-las-transacciones)) |
| Llamador que ya escribió, o con `Forzar transacción` | Una sola para todo | ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/como-gestionar-las-transacciones)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/transacciones-comandos)) |
| `Disparar objeto` | Hereda la transacción si la hay; si no, crea una | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/objeto-grupo-de-comandos)) |
| B hace `Deshacer transacción`, llamador sin transacción | Se deshace B; C se ejecuta | ([doc](https://doc.velneo.com/velneo-vserver/funcionalidades/sistema-transaccional)) |
| B se deshace por un bloqueo | Se cancela también el principal; C no se ejecuta | ([doc](https://doc.velneo.com/velneo-vserver/funcionalidades/sistema-transaccional)) |
| Función llamada desde un proceso | Ver contradicción | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/funcion)) ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/como-gestionar-las-transacciones)) |

- **Contradicción sobre funciones.** La página de función dice que su transacción es *siempre* independiente ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/funcion)). La de buenas prácticas dice que solo lo es en 1º plano y que en 3º se integra en la del proceso ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/como-gestionar-las-transacciones)). Consecuencia: no pongas en una función escrituras que deban deshacerse con el proceso; usa un proceso.
- **[BP] Usa `Forzar transacción` detrás de las validaciones**, no como primera línea por costumbre: así el camino de error no abre nada. (vERP: Proceso VTA_FAC_G_CON) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/transacciones-comandos))
- **[LÍMITE] No interactúes con el usuario con la transacción abierta.** El servidor deshace las desatendidas y, mientras, los registros siguen bloqueados. ([doc](https://doc.velneo.com/velneo-vserver/funcionalidades/sistema-transaccional))
- **[LÍMITE]** Un formulario abierto desde un proceso con transacción se abre con bloqueo duro. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/como-gestionar-las-transacciones))
- **[LÍMITE]** Tablas en memoria: en 1º y 2º no transaccionan; en 3º y 4º sí. ([doc](https://doc.velneo.com/velneo-vserver/funcionalidades/sistema-transaccional))
- **[LÍMITE]** `Vaciar tabla` no transacciona, no puede ir con una transacción iniciada y no lanza actualizaciones. No es un DELETE. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/tablas))

### Deshacer bien

```
Rem ( Calculador en 3º plano. Sale con ERR y MSG )
Set ( ERR, 0 )
Set ( MSG, "" )
Forzar transacción
Crear manejador de objeto ( pro_fac, Proceso FAC_ALT@app_dat )
Disparar objeto ( pro_fac, 1º plano: local (síncrono), OK )
    Libre
Get variable local de objeto ( pro_fac, ERR, ERR )
Get variable local de objeto ( pro_fac, MSG, MSG )
If ( ( !OK ) | ERR )
    Deshacer transacción
    Set ( ERR, 1 )
    Finalizar proceso
```

- El llamado va en 1º porque ya estamos en el servidor.
- Tras `Deshacer transacción` no hay más escrituras. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/transacciones-comandos))
- Se devuelve `ERR` y no `Set retorno proceso = NO`, porque en 3º se perderían las variables. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/objeto-grupo-de-comandos))
- En los procesos de vERP revisados se usa `Forzar transacción`, pero no apareció ningún `Deshacer transacción`: allí se valida antes de escribir (vERP: Proceso VTA_FAC_G_CON).

### Trocear

- **[BP]** Varios miles de operaciones por transacción. Ejemplo oficial: 1.000.000 de operaciones en 50 transacciones de 20.000. Ni una gigante (memoria y `.trn` crecen) ni un millón de una sola operación. Cuenta también el tamaño del registro. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/como-optimizar-transacciones-grandes))
- **[LÍMITE]** Solo sirve si el llamador no tiene transacción; si la tiene, todos los trozos la heredan. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/como-gestionar-las-transacciones))
- A cambio pierdes el todo o nada: el proceso debe poder relanzarse sin duplicar lo ya hecho.

## 3. Bloqueos

- **[LÍMITE]** Un formulario usa bloqueo blando: varios usuarios editan y se fusiona por campo; si coinciden en el mismo campo, se graba el primero que guarda y el segundo recibe un error. Un proceso usa bloqueo duro: otros pueden leer, no escribir. ([doc](https://doc.velneo.com/velneo-vserver/funcionalidades/sistema-de-bloqueos)) ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/bloqueo-blando-vs-bloqueo-duro))
  - Contradicción: una página de buenas prácticas dice que con bloqueo duro no se abre «ni siquiera en modo lectura» ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/como-gestionar-las-transacciones)); la del sistema de bloqueos, que sí se puede leer ([doc](https://doc.velneo.com/velneo-vserver/funcionalidades/sistema-de-bloqueos)).
- **[LÍMITE]** Si dos procesos se esperan mutuamente, el servidor deshace uno y lo reintenta. Un proceso puede ejecutarse más de una vez: no metas en él efectos externos (envíos, ficheros) antes de terminar las escrituras. ([doc](https://doc.velneo.com/velneo-vserver/funcionalidades/sistema-transaccional))
- **[LÍMITE]** El bloqueo dura hasta el fin de la transacción, no hasta salir del subproceso. Lee y calcula antes; escribe al final. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/como-gestionar-las-transacciones))
- `Modificar ficha de maestro` y `Modificar registro` no entran en el subproceso si no pueden abrir la ficha. Detéctalo con una variable. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/fichas)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/busquedas))

## 4. Triggers

- **[LÍMITE]** Modifica campos de la propia ficha solo en el evento **anterior**. En el interno o posterior no se graban. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger))
- **[LÍMITE]** Nada de interacción: corren en el servidor, con la ficha bloqueada. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso))
- **[LÍMITE]** Desde un trigger, `Ejecutar proceso` trabaja sobre la misma ficha en memoria. Con `Disparar objeto` no: no lo uses si el proceso debe cambiar campos de esa ficha. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger))
- **[LÍMITE]** `Set retorno proceso = NO` en un trigger anterior cancela el alta, la modificación o la baja, pero no deshace otras escrituras hechas en él. No escribas en otras tablas en el evento anterior. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger))
- **[LÍMITE]** En 1º plano, el trigger anterior a la modificación solo corre si la ficha cambió; en 3º corre para toda ficha abierta en lectura/escritura. Otro motivo para no recorrer así sin modificar. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger))
- **[BP]** No dejes eventos vacíos. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/eventos-de-tabla-o-triggers))

## 5. Procesos especiales

- **[LÍMITE]** `ON_INIT_SERVER` y `ON_CLOSE_SERVER` no deben escribir en la base de datos: en el primero aún no hay control de transacciones y en el segundo la instancia ya está detenida. Tampoco admiten interfaz. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso))
- **[LÍMITE]** Reiniciar la aplicación ejecuta su `ON_INIT_SERVER`, pero no el del proyecto de datos heredado. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso))
- `ON_INIT_CLIENT` corre en vClient antes de crear el marco: es el sitio de `Establecer marco`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso))
- Los `ON_CLOSE_SERVER` de datos corren antes que los de aplicación. Detener solo la aplicación no lanza el de datos. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso))
- Los tres se reconocen por el identificador exacto; los dos de servidor, sin origen ni destino. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso))
- `Set retorno proceso = NO` en la pre o post inicialización del marco cierra la aplicación. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/salidaretornos))

## 6. Parámetros entre planos

- **[LÍMITE]** Las variables globales de memoria no viajan entre cliente y servidor. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/pasar-informacion-del-cliente-al-servidor))
- Llamada con parámetros: `Crear manejador de objeto`, `Set variable local del objeto`, `Añadir ficha al objeto` o `Añadir lista al objeto`, `Disparar objeto`, `Get variable local de objeto`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/objeto-grupo-de-comandos))
- **[LÍMITE]** `Ejecutar proceso` con origen ficha: si el llamado corre en 3º y modifica campos de esa ficha, al volver el cambio no se conserva. Si el llamado debe completar la ficha en curso, 1º plano. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/campos-grupo-de-comandos))
- Al volver de `Ejecutar proceso`, el llamador sabe qué registros cambiaron y los quita de su caché: la siguiente lectura trae lo último. No programes refrescos para eso. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/ejecucion))
- Función: hasta 10 parámetros; si hacen falta más, un JSON. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/funcion)) Documenta cada parámetro con `Rem` al inicio (vERP: Función AUX_ALT) y dale una descripción de una o dos palabras: es la ayuda que sale al escribir la llamada ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos)).
- **Función o proceso.** Función: se llama en una línea desde una fórmula, sin origen, o en remoto desde otro servidor. Proceso: origen o salida de ficha o lista, otro plano, parámetros opcionales en cualquier orden, varios valores de retorno. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos))
- **[LÍMITE] Función remota:** estilo «Ejecutable en remoto». Si una instrucción pasa de 10 minutos se desengancha y se deshace; llamada con la librería dll, no puede durar más de 30. No la uses, si escribe, en el contenido inicial de un campo fórmula. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/funcion))
