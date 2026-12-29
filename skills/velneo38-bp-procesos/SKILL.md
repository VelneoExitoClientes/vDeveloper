---
name: velneo38-bp-procesos
description: Criterio técnico para escribir y revisar procesos, funciones y manejadores de evento nativos en Velneo 38. Cubre el ámbito de cada línea (ninguno, ficha o lista) y los subprocesos, la elección entre proceso, función, manejador, búsqueda y tubo, los planos de ejecución de 1º a 5º, transacciones y bloqueos, altas, modificaciones, borrados, recorridos, cestas, lotes, importación y exportación, paso de parámetros y retornos, mensajes y errores, comandos obsoletos y depuración. Úsala antes de crear o tocar comandos de proceso, y siempre que haya que decidir dónde se ejecuta algo, cómo se agrupa en una transacción o por qué un subproceso no se ejecuta. No cubre JavaScript ni el detalle de fórmulas.
---

# Procesos, funciones y manejadores en Velneo 38

## 1. Cuándo usarla y qué leer

Léela antes de escribir comandos de proceso. Las referencias, solo cuando toque:

- [references/comandos.md](references/comandos.md): nombre exacto, parámetros en orden, origen admitido y subproceso de cada comando habitual. Léela **siempre que vayas a escribir una línea y no tengas delante su firma**.
- [references/planos-y-transacciones.md](references/planos-y-transacciones.md): qué vale en cada plano, quién hereda la transacción, bloqueos, triggers. Léela si el proceso escribe en disco, se lanza en 2º a 5º plano o llama a otros.
- [references/recetas.md](references/recetas.md): esqueletos de alta, modificación, recorrido, llamador y calculador, lotes, cesta, copia de cabecera y líneas, borrado, búsqueda en servidor y función.
- [references/importar-exportar.md](references/importar-exportar.md): JSON, CSV y ficheros de texto. Léela si entran o salen datos en esos formatos.

Otras skills del conjunto: `velneo38-bp-esencial` (modelo mental), `-nomenclatura`, `-datos` (tablas, índices, actualizaciones), `-formulas`, `-javascript`, `-interfaz` (eventos y formularios), `-integraciones`, `-rendimiento`, `-verp`, `-revision`.

Marcas: **[LÍMITE]** lo impone la plataforma; **[BP]** lo recomienda la documentación; **[vERP]** convención vista en vERP, síguela solo si el proyecto no tiene otra.
Notación: un comando por línea y sangría para el subproceso. `#CAMPO` es un campo del registro del ámbito; una variable local va sin prefijo.

## 2. Reglas imprescindibles

### Ámbito

1. **[LÍMITE] Antes de cada línea, identifica su origen: ninguno, ficha de T o lista de T.** Lo fija la línea padre (o el proceso, en el primer nivel) y de él dependen los comandos disponibles. `Modificar campo` no existe sobre una lista, ni `Filtrar lista` sobre una ficha. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso))
2. **[LÍMITE] El resultado de un comando solo existe dentro de su subproceso.** `Cargar lista` no «devuelve» nada a la línea siguiente del mismo nivel. Si lo necesitas fuera, guárdalo en variables, en una cesta o en la salida. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/busquedas)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/cestas))
3. **[LÍMITE] Dentro de otro ámbito, `#CAMPO` cambia de dueño.** En el subproceso de `Crear nueva ficha en memoria`, `#ID` es el de la ficha nueva. Guarda antes en variables lo que necesites del origen. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/fichas)) (vERP: Proceso APU_C_GEN_VTO_COB)
4. **[LÍMITE] Hay subprocesos que se ejecutan sin registros y otros que no.** `Cargar lista`, `Cargar plurales` y `Búsqueda` entran aunque salgan vacíos: comprueba `sysListSize`. `Leer registro`, `Modificar registro` y los recorridos no entran si no hay ficha: detecta el «no encontrado» con una variable puesta a 0 antes y a 1 dentro. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/busquedas)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/listas))
5. **[LÍMITE] `Cargar lista` sin resolver ninguna parte del índice carga la tabla entera.** Una resolución que llega vacía por error no da cero registros. Valida antes la variable. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/busquedas))

### Elección y diseño

6. **[BP] Un solo registro: `Leer registro`, `Modificar registro` o `Eliminar registro`.** Sustituyen a cargar lista, seleccionar por posición y leer; ese patrón antiguo sigue en ejemplos de la documentación y en vERP, no lo copies. Exigen índice de clave única. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/busquedas))
7. **[BP] Separa llamador y calculador.** El llamador (1º plano) pregunta, valida y muestra; el calculador (3º plano) escribe y no habla con el usuario. Así no viajan registros por la red ni queda una transacción esperando a una persona. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/procesos-1-2-y-3-plano-cuando-usar-cada-uno)) (vERP: Proceso ASI_C_DUP y su ASI_C_DUP_3P)
8. **[BP] Validaciones primero y salida temprana.** Comprueba todo antes de la primera escritura y termina con `Finalizar proceso`: si no has escrito, no hay nada que deshacer. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos)) (vERP: Proceso VTA_FAC_G_CON)
   - **[BP] Un proceso, una función.** Uno principal llama a otros cortos. Sin pasarse: una cadena A → B → C1, C2… cuesta más de seguir que un proceso largo. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos))
   - **[BP] Pocos niveles de sangría.** A partir del cuarto, hay que leerlo entero para saber cuándo se ejecuta una línea. Saca niveles a una función o a un proceso; «Complejidad de objetos», en vDevelop, señala los peores. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos))
9. **[LÍMITE] Nada de interfaz fuera del 1º plano.** El comando se ignora sin error, así que el proceso «funciona» pero no pregunta. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso))

### Escritura

10. **[LÍMITE] `Modificar campo` solo llega a disco si la ficha está abierta en lectura/escritura.** Valen `Modificar registro`, `Modificar ficha de maestro`, `Modificar ficha seleccionada`, `Recorrer lista lectura/escritura` y la ficha en memoria que luego se da de alta. Dentro de `Leer registro`, `Recorrer lista solo lectura` o un tubo, el cambio se pierde. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/campos-grupo-de-comandos)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/tubos))
    - La página de transacciones trae un ejemplo con `Modificar campo` dentro de un recorrido de solo lectura. Contradice a la de listas: no lo copies. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/transacciones-comandos)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/listas))
11. **[BP] Recorre en solo lectura salvo que vayas a modificar esas mismas fichas.** Solo lectura las lee por bloques en el servidor ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/listas)); lectura/escritura las bloquea ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/bloqueo-blando-vs-bloqueo-duro)), y en 3º plano bloquea todas, cambien o no ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger)).
12. **[LÍMITE] El alta son dos líneas al mismo nivel con el mismo manejador:** `Crear nueva ficha en memoria` y, después, `Alta de ficha`. El subproceso de la segunda es la ficha ya grabada; si no se grabó, no se ejecuta. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/fichas))
13. **[BP] En altas en bucle, `Crear nueva ficha en memoria` va dentro del bucle.** Fuera, en 3º plano solo el primer registro dispara las actualizaciones. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/fichas))
14. **[LÍMITE] Un alta por proceso solo protege la clave ID, no los demás índices únicos.** Comprueba con `¿Ya existe en alguno de sus índices de clave única?` en el trigger anterior al alta. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/campos-grupo-de-comandos)) La página de integridad referencial afirma, sin distinguir, que los índices únicos se protegen solos ([doc](https://doc.velneo.com/velneo-vserver/funcionalidades/integridad-referencial)); quédate con la regla específica y comprueba.

### Transacciones y retorno

15. **[LÍMITE] La transacción empieza sola con la primera escritura y la heredan los procesos llamados.** Si el llamador no ha escrito, cada llamado tiene la suya. Para que sea todo o nada, `Forzar transacción` en el llamador. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/como-gestionar-las-transacciones)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/transacciones-comandos))
16. **[LÍMITE] `Deshacer transacción` deshace todo, incluido lo del llamador, y la cierra.** Después no escribas en disco: `Set retorno proceso = NO` y termina. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/transacciones-comandos))
17. **[LÍMITE] Comprueba el OK del llamado al mismo nivel, nunca dentro del subproceso de `Ejecutar proceso`.** Si el llamado hizo `Set retorno proceso = NO`, ese subproceso no se ejecuta y tu control de error tampoco. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/ejecucion)) El ejemplo de `Deshacer transacción` lo pone dentro: no lo copies. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/transacciones-comandos))
18. **[LÍMITE] En 3º plano, `Set retorno proceso = NO` impide recuperar cualquier variable del llamado.** Si quieres el mensaje de error, devuelve `ERR` y `MSG` y no uses ese comando. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/objeto-grupo-de-comandos))
    - Conflicto con la regla 16: si deshaces y además necesitas explicar el motivo, prioriza no volver a escribir, devuelve `ERR`/`MSG` y termina. La documentación solo *recomienda* el retorno NO tras deshacer.
19. **[LÍMITE] `Set retorno proceso = NO` no sale del proceso.** El retorno se entrega al terminar; añade `Finalizar proceso`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/salidaretornos)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/controles-de-flujo))
20. **[BP] Trocea lo masivo** con `Multipartir lista por nº de registros` y un proceso en 3º plano por trozo, sin transacción abierta en el llamador. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/como-optimizar-transacciones-grandes))

## 3. Tabla de decisión

| Si necesitas | Usa | No uses | Origen |
|---|---|---|---|
| Un valor calculado dentro de una fórmula | Función | Proceso | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/funcion)) |
| Recibir o devolver ficha o lista, elegir plano, muchos parámetros | Proceso | Función (solo 1º plano, 10 parámetros, sin origen) | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/funcion)) |
| Reaccionar a un control del formulario | Manejador de evento, que llame a un proceso si hay lógica | Toda la lógica en el manejador | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso)) ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos)) |
| Seleccionar por varios índices | Objeto búsqueda | `Cargar lista` y `Filtrar lista` sobre muchos registros | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/busqueda)) ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/base-de-datos-busquedas-en-el-servidor-cuando-y-como)) |
| Búsqueda de varios componentes desde el cliente | `Disparar objeto` en 3º plano | Comando `Búsqueda`, siempre en 1º | ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/base-de-datos-busquedas-en-el-servidor-cuando-y-como)) |
| Leer o tocar un registro por clave | `Leer registro`, `Modificar registro` | `Cargar lista` y `Seleccionar ficha por posición` | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/busquedas)) |
| Ir de línea a cabecera | `Leer ficha de maestro`, o el puntero en la fórmula | `Leer registro` por el ID | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/fichas)) |
| Ir de cabecera a líneas | `Cargar plurales` | `Cargar lista` de la tabla de líneas | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/busquedas)) |
| Total, máximo o media de una lista | `Calcular fórmula sobre lista` | Recorrer acumulando | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/listas)) |
| Llamar sin parámetros con el mismo origen | `Ejecutar proceso` | Manejador de objeto | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/ejecucion)) |
| Pasar o recoger variables | `Crear manejador de objeto` y `Disparar objeto` | Parámetro de retorno de `Ejecutar proceso` (no funcional), variables globales | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/ejecucion)) ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/pasar-informacion-del-cliente-al-servidor)) |
| Que el usuario siga trabajando | `Ejecutar proceso` en 2º plano desde el cliente | 2º plano desde el servidor (no existe; usa 4º) | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso)) |
| Tarea larga del servidor sin espera | 4º plano | 3º plano muy largo | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/ejecucion)) |
| PDF en el servidor | 4º plano que lanza un 5º | Informe en 3º o 4º | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/listas)) |
| Convertir documentos (pedido en albarán) | Tubo de ficha y tubo de lista | Copiar campo a campo sin motivo | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/tubo-de-ficha)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/tubo-de-lista)) |
| Juntar registros de varios pasos sin repetir | Cesta local | Tabla temporal, cadena de IDs | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/cestas)) |
| Importar JSON o CSV | `Crear o modificar lista desde JSON` o `desde CSV` | Leer línea a línea y partir cadenas | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/listas)) |
| Vaciar una tabla entera en mantenimiento | `Vaciar tabla` | `Vaciar tabla` dentro de una transacción (no se puede) | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/tablas)) |

## 4. Errores típicos de una IA

- **Tratar `Cargar lista` como un SELECT asignado.** No hay variable de tipo lista; hay subproceso.
  ```
  Mal                                         Bien
  Cargar lista ( CLT@dat, ID, , , , )         Cargar lista ( CLT@dat, ID, , , , )
      Libre                                       Recorrer lista solo lectura
  Recorrer lista solo lectura                         Set ( TOT, TOT + #SAL )
  ```
- **Esperar que `Filtrar lista` abra subproceso.** Altera la lista en curso; se sigue en la línea siguiente, al mismo nivel. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/listas))
- **Escribir `Else` con una línea en medio.** Debe ir justo detrás del `If`, al mismo nivel. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/controles-de-flujo))
- **Usar `==`, `!=`, `&&`, `||`.** Son `=`, `!`, `&` y `|`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/operadores)) Sin precedencia: paréntesis en toda fórmula con más de un operador; detalle en `velneo38-bp-formulas`.
- **Contar listas desde 0.** Las listas empiezan en 1 y los arrays en 0. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/fichas-seleccionadas)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/variables))
- **Dejar un `Mensaje` o `Pregunta` tras la primera escritura.** Paraliza el proceso con la transacción y los bloqueos abiertos. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/dialogos))
- **Añadir al manejador una ficha recién creada en memoria.** `Añadir ficha al objeto` lee de disco: da el alta antes. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/objeto-grupo-de-comandos))
- **Leer variables de un formulario abierto en modo Vista.** El proceso no espera; usa Diálogo. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/objeto-grupo-de-comandos))
- **Repetir el nombre de un manejador en el mismo proceso.** El sistema no sabe a cuál te refieres. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/objeto-grupo-de-comandos)) Visto en vERP, no copiar (vERP: Proceso EJE_C_CAL_EST_EJE_3P).
- **Suponer que las variables globales del cliente llegan al 3º plano.** No viajan: pásalas como variables del objeto. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/pasar-informacion-del-cliente-al-servidor)) (vERP: Proceso VTA_FAC_G_PRE_FAC_TO_FAC_ENV_VFT_2P)
- **Lanzar 2º plano desde un trigger, una tarea o un 3º plano.** No existe allí; usa 4º. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso))
- **Usar un proceso para refrescar pantalla recorriendo en lectura/escritura.** Bloquea sin necesidad; visto en vERP, no copiar (vERP: Proceso VTA_FAC_G_PRE_FAC_TO_FAC_ENV_VFT_2P). Hay `Limpiar registros de caché`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/listas))
- **Recurrir a JavaScript o a los comandos API y Script por costumbre.** Los de Script ya no funcionan y los de API están obsoletos. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/scripts-grupo-de-comandos)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/api))
- **Inventar nombres de comandos.** Si no está en `comandos.md`, búscalo en el índice oficial. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/indice-de-comandos-de-instruccion-de-proceso))

## 5. Convenciones de vERP

- **[vERP]** Primera línea `Rem` con el propósito y un `Rem` por bloque (vERP: Proceso VTA_FAC_G_CON).
- **[vERP]** Variables de control `OK`, `ERR`, `MSG`, `RES`; parámetros con el mismo identificador que el campo que rellenan (vERP: Proceso VTA_ALB_G_NUE).
- **[vERP]** Manejadores `bus` (búsqueda), `pro` (proceso), `frm_X` (formulario), `tub` (tubo); cestas locales con punto inicial, `.cesta` (vERP: Proceso AMO_C_CON_ENT_FCH, Proceso PLF_W_DUP_LIN).
- **[vERP]** Sufijo `_2P`, `_3P` o `_4P` si el proceso está pensado para ese plano, y propiedad Privado en los auxiliares (vERP: Proceso EJE_C_CAL_EST_EJE_3P).
- **[vERP]** Textos en constantes del proyecto (`~…`), no literales en el proceso (vERP: Proceso VTA_FAC_G_ABO).

## 6. Depuración

- **[LÍMITE] El depurador solo entra en 1º plano desde vClient.** No en 2º, 3º ni triggers de disco. Para depurar un calculador, lánzalo temporalmente en 1º; las funciones necesitan su propio punto de interrupción. ([doc](https://doc.velneo.com/velneo-vdevelop/depuracion/depuracion-de-procesos-de-velneo))
- **[LÍMITE]** `Mensaje` en 3º plano no aparece al usuario: va al panel de mensajes de vAdmin. Sirve como traza. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso))
- Para tiempos, el perfilador mide todos los planos. ([doc](https://doc.velneo.com/velneo-vdevelop/depuracion/perfilador-jerarquico-para-vclient-y-vserver))
- Quita los puntos de interrupción al acabar; en vERP hay olvidados, no copiar (vERP: Proceso USR_M_TO_API_AUT_DIS_3P).

## 7. Lista de comprobación final

- [ ] Cada línea es válida para su origen y cada subproceso vacío lleva `Libre`.
- [ ] Origen y destino declarados en el proceso, y la salida se rellena con `Añadir ficha a la salida` o `Añadir lista a la salida`.
- [ ] Ninguna carga queda sin resolver por accidente; se comprueba `sysListSize` o el «no encontrado».
- [ ] Validaciones e interacción antes de la primera escritura.
- [ ] Sé dónde empieza la transacción, quién la hereda y qué pasa si falla cada llamado.
- [ ] El OK de cada llamada se mira al mismo nivel y se actúa.
- [ ] En 3º y 4º plano no hay interfaz, ni variables globales del cliente, ni rutas del cliente.
- [ ] Los recorridos de lectura/escritura modifican de verdad cada ficha.
- [ ] Lotes de miles de operaciones, no una transacción gigante ni una por registro.
- [ ] Fórmulas con paréntesis completos.
- [ ] Sin comandos obsoletos, manejadores repetidos ni puntos de interrupción.
