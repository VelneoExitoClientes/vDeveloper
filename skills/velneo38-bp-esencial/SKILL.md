---
name: velneo38-bp-esencial
description: Punto de partida para programar en Velneo 38 sin equivocarse. Explica cómo piensa la plataforma (fichas y listas, origen y destino, cliente y servidor, transacciones, fórmulas) y dice qué skill velneo38-bp leer según la tarea. Úsala SIEMPRE antes de escribir, modificar, explicar o revisar cualquier objeto o código de una solución Velneo (tablas, campos, procesos, funciones, fórmulas, formularios, rejillas, JavaScript, informes, API), aunque la petición parezca pequeña.
---

# Velneo: lo esencial antes de escribir código

Velneo no es SQL, ni JavaScript web, ni C#. Casi todos los errores de una IA vienen de aplicar ideas de esos mundos. Lee esto primero y después solo las skills que pida la tarea.

Marcas que usan todas las skills `velneo38-bp-*`:

- **[LÍMITE]** la plataforma lo impone: si no lo respetas, falla o da un resultado incorrecto.
- **[BP]** lo recomienda la documentación oficial.
- **[vERP]** convención observada en vERP. Síguela solo si el proyecto no tiene otra propia.
- **[EQUIPO]** regla del equipo que mantiene estas skills; la documentación no la recoge.
- **[CRITERIO]** norma general de programación o seguridad, no una frase de la documentación de Velneo.

Si chocan, manda este orden: normas del cliente o del proyecto → lo que ya hace el proyecto → **[EQUIPO]** → **[BP]** → **[CRITERIO]** → **[vERP]**. Un **[LÍMITE]** nunca se negocia.

## Si está instalado vDeveloper

Sus skills (`velneo38-asistente`, `velneo38-disenar`, `velneo38-programar`…) dirigen el trabajo; estas solo dan el criterio técnico.

- No programes sin el plan aprobado que exige su flujo, aunque aquí esté clara la solución.
- Las normas del cliente están en `.velneo-agente/normas-cliente.md`. Después mandan las reglas de oro de su `CLAUDE.md`, y luego estas skills.
- Una regla de aquí no sustituye la consulta a la documentación: abre la página enlazada y anótala en `documentacion.md`.

## Qué leer según la tarea

| Vas a… | Lee |
|---|---|
| Crear o cambiar tablas, campos, índices, enlaces, actualizaciones, triggers | `velneo38-bp-datos` |
| Escribir una fórmula, condición, contenido inicial o concatenación | `velneo38-bp-formulas` |
| Escribir un proceso, función, manejador o búsqueda con comandos nativos | `velneo38-bp-procesos` |
| Escribir JavaScript dentro de Velneo | `velneo38-bp-javascript` |
| Tocar formularios, rejillas, menús, acciones, marco o informes | `velneo38-bp-interfaz` |
| Conectar con el exterior: API REST, HTTP, JSON, ficheros, correo, web | `velneo38-bp-integraciones` |
| Poner nombre a algo, ubicarlo en una carpeta o comentar código | `velneo38-bp-nomenclatura` |
| Algo va lento, mueve muchos registros o corre en cloud | `velneo38-bp-rendimiento` |
| Trabajar sobre vERP o heredar de él, o buscar un patrón ya resuelto | `velneo38-bp-verp` |
| Crear una solución o un proyecto, decidir dónde va un objeto, tocar herencias o instancias | [references/arquitectura.md](references/arquitectura.md) |
| Dar por terminado un cambio, propio o ajeno | `velneo38-bp-revision` |

Para casi cualquier cambio real: esta, la del área y `velneo38-bp-nomenclatura`; al acabar, `velneo38-bp-revision`.

## Orden para diseñar algo nuevo

Decide en este orden; cada paso condiciona el siguiente. **[CRITERIO]**

1. ¿Proyecto de datos o de aplicación? ¿En qué carpeta de módulo?
2. Tablas: tipo, campos, enlaces, índices (primero el de cada enlace a maestro) y actualizaciones antes que triggers.
3. Lógica: ¿en qué plano corre?, ¿proceso o función?, ¿una transacción o por lotes?, ¿quién pregunta y quién escribe?
4. Interfaz: objetos encadenados por origen y destino, manejadores cortos, vistas de datos con carga diferida.
5. Nombres, carpetas y comentarios.

Si te piden **explicar** en vez de programar: definición con el término exacto de Velneo, un ejemplo corto, la trampa habitual y el enlace a la documentación.

## El modelo mental en diez ideas

1. **Todo son fichas y listas.** Una lista contiene posiciones de registros, no sus datos; los datos viajan cuando se recorre. No existe un `SELECT` que traiga columnas: se carga una lista por un índice y se recorre. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/arquitectura/listas-de-registros)) ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/arquitectura/arquitectura-lista-de-resultados-de-una-busqueda))

2. **Cada objeto tiene origen y destino: ninguno, ficha o lista.** Eso decide desde dónde se puede invocar y qué significa `#CAMPO` dentro. Antes de escribir, fija el origen, el destino y la tabla de cada uno. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/identificadores))

3. **`#CAMPO` es la ficha del ámbito actual, no una variable.** Dentro de un recorrido es la ficha recorrida; dentro de una ficha nueva en memoria es la nueva. Si necesitas un valor de fuera, guárdalo antes en una variable local. (vERP: tabla VTA_FAC_G, trigger M3)

   ```
   // Mal: dentro del recorrido #FCH es la fecha de la línea; se asigna a sí misma
   Cargar plurales ( MOV_G_VTA_FAC )
       Recorrer lista lectura/escritura
           Modificar campo ( FCH, #FCH )

   // Bien
   Set ( FCH, #FCH )
   Cargar plurales ( MOV_G_VTA_FAC )
       Recorrer lista lectura/escritura
           Modificar campo ( FCH, FCH )
   ```

4. **Se busca por índice.** Si la consulta no tiene índice que la resuelva, el primer paso es decidir índice (quizá condicionado) o búsqueda, no filtrar la tabla entera. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/indices-condicionados-vs-busquedas-complejas))

5. **Los enlaces hacen el trabajo del JOIN.** `#CLT.NOM_FIS` lee el campo del maestro apuntado y se puede encadenar (`#EMP.ENT.CIF`). No cargues una lista para obtener un dato que ya está al otro lado de un puntero. (vERP: tabla VTA_FAC_G)

6. **Los totales no se recalculan en un proceso: se acumulan.** Para eso están las actualizaciones de la tabla, que reaccionan solas al alta, la modificación y la baja. Un proceso que suma líneas en un botón es el síntoma clásico de no conocer la plataforma. (vERP: tabla VTA_FAC_G, actualización EST_CMR)

7. **Las fórmulas se evalúan de izquierda a derecha, sin precedencia.** **[LÍMITE]** `2 + 3 * 4` da 20. Parentiza siempre, también en condiciones con `&` y `|`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas)) Los operadores son `=` (igual), `!` (distinto), `&` (y), `|` (o); no hay `==`, `!=`, `&&` ni `||`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/operadores))

8. **Hay dos máquinas: cliente y servidor.** 1º y 2º plano corren en el cliente; 3º y 4º en el servidor. Cada viaje cuesta latencia. Una variable global en memoria **no viaja** entre ambas: lo que el servidor necesite se le pasa explícitamente. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/procesos-1-2-y-3-plano-cuando-usar-cada-uno)) ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/arquitectura/las-variables-globales))

9. **Las transacciones las abre la plataforma.** Los procesos llamados se integran en la transacción abierta del que los llama; las funciones pueden ir en una transacción aparte, y la documentación se contradice sobre cuándo, así que no escribas en ellas nada que deba deshacerse con el proceso. Decide qué debe fallar junto antes de repartir el trabajo entre objetos. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/como-gestionar-las-transacciones))

10. **Lo que debe ocurrir siempre va en la tabla, no en el formulario.** Una regla puesta solo en la interfaz se salta desde un proceso, una API o vDataClient. vERP lo aplica: los controles críticos de la factura están en los triggers, y los comentarios dicen que es para cubrir vDataClient. (vERP: tabla VTA_FAC_G, triggers M1 y B1)

## Dónde poner cada lógica

| Necesitas… | Ponlo en… | No en… |
|---|---|---|
| Un valor propuesto que depende de otros campos | Contenido inicial del campo | Un manejador de cada formulario |
| Un valor que se calcula al leer y no se guarda | Campo fórmula | Un campo en disco que alguien debe refrescar |
| Totales y contadores en el maestro | Actualización | Un proceso que recorre las líneas |
| Validar o completar un registro venga de donde venga | Trigger anterior (alta, modificación, baja) | El botón Aceptar |
| Propagar un cambio ya grabado a otras tablas | Trigger posterior | Cada proceso que modifica |
| Un cálculo reutilizable con un único valor de retorno | Función | Copiar la fórmula en varios sitios |
| Una operación de usuario sobre una ficha o lista | Proceso lanzado por una acción | Código dentro del botón |
| Reaccionar a algo que pasa en pantalla | Manejador de evento | Un trigger |

El detalle y las excepciones están en `velneo38-bp-datos` y `velneo38-bp-procesos`.

## Antes de escribir

1. **Mira cómo lo hace ya la solución.** Busca un objeto parecido y sigue su patrón, sus nombres y su carpeta. Duplicar una función que existe es peor que tardar un minuto en buscarla.
2. **Comprueba los nombres exactos** de tablas, campos, índices, comandos y funciones con el MCP o la documentación. Velneo tiene cientos de comandos con nombres propios: si no lo has visto escrito, no lo inventes. Con el MCP de Velneo conectado: `velneoDocs` busca y lee la documentación, `velneoRef` da comandos, funciones y clases, y `refObject`, tipos y propiedades de objetos. Prefiere las páginas sin número de versión en la URL. Si dos páginas se contradicen, dilo.
3. **Nativo por defecto.** Usa JavaScript cuando lo nativo no llegue o el usuario lo pida. Criterio en `velneo38-bp-javascript`.
4. **Averigua a quién afecta.** Consulta dónde se usa el objeto antes de cambiarlo. **Nunca cambies un identificador** sin aceptación expresa: en una tabla los datos no migran solos.
5. **Escribe la versión pequeña.** El menor cambio que resuelve lo pedido, sin objetos «por si acaso».

## Errores típicos de una IA

| Lo que se escribe | Por qué falla | Lo correcto |
|---|---|---|
| `#A = 1 & #B = 2` | Se evalúa `((#A = 1) & #B) = 2` | `( #A = 1 ) & ( #B = 2 )` |
| `if (x == null)` en una fórmula | Ese operador no existe | `isEmpty( X )` si es texto; `X = 0` si es número; `#CAMPO:isEmpty()` con cualquier campo |
| Leer en 3º plano una global en memoria que rellenó el cliente | El servidor tiene su propia copia | Pasarla con los comandos de objeto |
| Modificar el campo de la propia ficha en un trigger posterior | Cambia en memoria, no en disco ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/eventos-de-tabla-o-triggers)) | Hacerlo en el trigger anterior |
| Buscar «el evento onLoad» | Hay tres momentos: pre-inicializado, post-inicializado y On show | Ver `velneo38-bp-interfaz` |
| Textos de error escritos dentro de fórmulas | No se pueden traducir ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-variables-globales)) | Constantes `ERR_`, `MSG_`, `PRG_`, `TXT_` |
| Dar por bueno el cambio porque la herramienta respondió bien | La instancia sigue con la versión anterior hasta recargarla | Reiniciar y probar en la aplicación |

## Comprobación final

- [ ] Sé qué origen y destino tiene cada objeto que he tocado.
- [ ] Ninguna fórmula con más de un operador va sin paréntesis.
- [ ] Cada nombre de comando, función y campo lo he visto escrito, no lo he supuesto.
- [ ] La lógica obligatoria está en la tabla, no solo en la pantalla.
- [ ] He pasado `velneo38-bp-revision`.
