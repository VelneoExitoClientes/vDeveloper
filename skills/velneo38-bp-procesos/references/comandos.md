# Comandos habituales: firma, origen y subproceso

Léela antes de escribir una línea cuya firma no tengas delante. Contrastado con la documentación y con el catálogo de instrucciones del MCP de Velneo (número de parámetros, origen y destino).

Cómo leer las tablas:
- **Origen**: `F` ficha, `L` lista, `N` ninguno. `Todos` equivale a los tres.
- **Subproceso**: ámbito que abre. `—` es que no abre. «Igual» conserva el origen de la línea.
- **[x]**: parámetro opcional. Los opcionales vacíos conservan su coma.
- Plano: si no se dice nada, no tiene restricción propia. Lo general está en [planos-y-transacciones.md](planos-y-transacciones.md).

## 1. Búsquedas y un solo registro — ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/busquedas))

| Comando ( parámetros ) | Origen | Subproceso | Ojo |
|---|---|---|---|
| `Cargar lista ( tabla, índice, [res1], [res2], [res3], [res4] )` | Todos | Lista | Sin resolver, tabla entera. Resolución parcial: todo lo que case. Entra aunque esté vacía |
| `Cargar lista de índice complejo ( índice, [res1] … [res5] )` | Todos | Lista | |
| `Búsqueda ( búsqueda )` | Todos | Lista | Siempre 1º plano. Para 3º, `Disparar objeto` |
| `Cargar plurales ( plural )` | F, L | Lista | Entra aunque no haya |
| `Cargar maestros ( campo )` | L | Lista | Los maestros de toda la lista |
| `Leer registro ( tabla, índice, tipo, [res1], [res2], [res3] )` | Todos | Ficha | Índice de clave única. No entra si no existe |
| `Modificar registro ( … igual … )` | Todos | Ficha | Lectura/escritura. Abre transacción |
| `Eliminar registro ( … igual … )` | Todos | Ficha | |

Tipo de resolución: `Igual`, `Siguiente`, `Anterior`, `Igual o siguiente`, `Igual o anterior`, `Primero`, `Último`.
- `Igual` exige resolver todas las partes del índice.
- `Cargar plurales` y `Cargar maestros` ya se resuelven en 3º plano, salvo con tablas en memoria. No hace falta mandar esa carga al servidor; el recorrido posterior, sí. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/busquedas))
- `Primero` y `Último` ignoran las resoluciones según la descripción de los parámetros, aunque un ejemplo de la misma página las rellena. No los uses para «la última factura del cliente X». ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/busquedas))

## 2. Fichas y campos — ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/fichas)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/campos-grupo-de-comandos))

| Comando ( parámetros ) | Origen | Subproceso | Ojo |
|---|---|---|---|
| `Crear nueva ficha en memoria ( manejador, tabla )` | Todos | Ficha nueva | Aún sin `#ID` definitivo |
| `Crear copia de ficha en memoria ( manejador )` | F | — | Comparte los campos objeto con el original |
| `Procesar ficha en memoria ( manejador )` | Todos | Ficha en memoria | Para retocar la copia |
| `Alta de ficha ( manejador )` | Todos | Ficha grabada | No entra si no se grabó |
| `Leer ficha de maestro ( campo )` | F | Ficha maestra | Solo lectura. No entra sin maestro |
| `Modificar ficha de maestro ( campo )` | F | Ficha maestra | No entra si está bloqueada |
| `¿Ha cambiado la ficha? ( ok )` | F | — | En triggers, solo en el anterior: en el posterior ya coincide con el disco |
| `Limpiar registro de caché` | F | — | |
| `Modificar campo ( campo, fórmula )` | F | — | Recalcula contenidos iniciales dependientes |
| `Modificar campo solamente ( campo, fórmula )` | F | — | No recalcula. No vale para objeto texto, enriquecido ni fórmula |
| `Calcula campos dependientes` | F | — | Remate tras varios «solamente» |
| `¿Ha cambiado el campo? ( campo, ok )` | F | — | |
| `¿Ya existe en el índice? ( índice, ok )` | F | — | |
| `¿Ya existe en alguno de sus índices de clave única? ( ok, mensaje )` | F | — | |
| `Limpiar campo objeto ( campo )` | F | — | Un campo objeto no se vacía con `""` |

- Vaciar: `""` en alfabéticos y fechas, `0` en numéricos. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/campos-grupo-de-comandos))
- `Modificar campo` en una importación masiva recalcula en cada línea; usa «solamente» y acaba con `Calcula campos dependientes`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/campos-grupo-de-comandos))

## 3. Ficha seleccionada — ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/fichas-seleccionadas))

| Comando | Origen | Subproceso | Ojo |
|---|---|---|---|
| `Seleccionar ficha por posición ( posición )` | L | — | La primera es 1 |
| `Leer ficha seleccionada` | L | Ficha | Solo lectura |
| `Modificar ficha seleccionada` | L | Ficha | Lectura/escritura |
| `Eliminar ficha seleccionada` | L | Ficha | El subproceso corre **después** del borrado |

Úsalos cuando la lista ya existe y quieres, por ejemplo, la primera tras ordenar. Para buscar por clave, `Leer registro`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/busquedas))

## 4. Listas — ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/listas))

| Comando ( parámetros ) | Origen | Subproceso | Ojo |
|---|---|---|---|
| `Recorrer lista solo lectura` | L | Ficha, por registro | Lee por bloques |
| `Recorrer lista lectura/escritura` | L | Ficha, por registro | Bloquea; no usa la lectura por bloques |
| `Recorrer lista eliminando fichas` | L | Ficha, por registro | El subproceso corre **antes** del borrado. Lanza actualizaciones y triggers |
| `Recorrer lista eliminando fichas sin desactualizar` | L | Ficha, por registro | Sin actualizaciones, pero **sí** triggers de baja. Descuadra acumulados |
| `Multipartir lista ( campo )` | L | Lista, por valor | Equivale a agrupar por campo |
| `Multipartir lista por nº de registros ( número )` | L | Lista, por trozo | |
| `Filtrar lista ( fórmula, [porcentaje] )` | L | — | Lee registros; mejor resolver por índice |
| `Ordenar lista ( campo1, … hasta 6 )` | L | — | |
| `Invertir lista` | L | — | |
| `Cortar lista ( tamaño, [posición] )` | L | — | Posición desde 1 |
| `Quitar ficha de la lista ( posición )` | L | — | No borra de disco |
| `Añadir ficha a la lista en curso ( manejador )` | L | — | |
| `Calcular fórmula sobre lista ( fórmula, modo, ejecución, var )` | L | — | Modo: Media, Máximo, Mínimo o Suma. 1º o 3º. No bloquea |
| `Limpiar registros de caché` | L | — | |
| `Guardar en lista virtual ( var, [senda] )` | F, L | — | Guarda posiciones; misma tabla e instancia ([doc](https://doc.velneo.com/velneo-vclient/funcionalidades-especificas/listas-virtuales)) |

Los que no abren subproceso alteran la lista en curso; sigue en la línea siguiente al mismo nivel:

```
Cargar plurales ( LIN )
    Filtrar lista ( #CAN > 0, )
    Ordenar lista ( ORD )
    If ( sysListSize > 0 )
        Recorrer lista solo lectura
            Set ( TOT, TOT + #IMP )
```

Los bucles se cortan con `Finalizar bucle`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/controles-de-flujo))

## 5. JSON y CSV — ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/fichas)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/listas))

| Comando ( parámetros ) | Origen | Subproceso |
|---|---|---|
| `Generar JSON desde ficha ( [campos], var_json, [ok], [error] )` | F | — |
| `Generar JSON desde lista ( [campos], var_json, [ok], [error] )` | L | — |
| `Crear o modificar ficha desde JSON ( json, operación, tabla, [índice], [ok], [error] )` | Todos | Ficha |
| `Crear o modificar lista desde JSON ( json, operación, tabla, [índice], [ok], [error] )` | Todos | Lista |
| `Modificar campos desde JSON ( json, [ok], [error] )` | F | — |
| `Generar CSV desde lista ( var, [campos], [ids], [sep_registro], [sep_campo], [formato] )` | L | — |
| `Generar fichero CSV desde lista ( senda, … igual … )` | L | — |
| `Crear o modificar lista desde CSV ( csv, tabla, [índice], operación, [parámetros], [resultado] )` | Todos | Lista |
| `Crear o modificar lista desde CSV en disco ( senda, … igual … )` | Todos | Lista |

- **El orden cambia**: en JSON, operación y luego tabla; en CSV, tabla, índice y luego operación.
- Operación: `Alta o modificación`, `Solo alta` (ignora el ID que venga), `Solo modificación`. El índice, único, hace falta si hay modificación.
- `campos` vacío son todos. Para elegir: `( "" + #ID:getID() ) + ( "," + #NAME:getID() )`.
- JSON: el orden de los campos no está garantizado, así que un contenido inicial puede pisar un valor. Quita esas claves o asigna después. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/fichas))
- Fechas en JSON: son texto; fuerza el formato, ISO por ejemplo. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/fichas))
- **Decimales en CSV**: por defecto se genera con formato local (`"L"`) y se importa con `"f"` (punto decimal, sin miles). Si es ida y vuelta, genera con `"K"`, que usa punto y sin miles. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/listas))
- **Resultado del CSV**: la documentación dice que su clave `ok` vale 0 sin errores y 1 con ellos, al revés que cualquier variable OK. No la interpretes: mira `velneo_errorCode` y `velneo_errorRegistersCount`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/listas)) Códigos en ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/fichas/enum-de-errores-de-json-csv))
- Todo en UTF-8. En un literal de fórmula, las comillas internas son `\c`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/listas))

## 6. Flujo — ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/controles-de-flujo))

| Comando ( parámetros ) | Subproceso | Ojo |
|---|---|---|
| `If ( condición )`, `Else if ( condición )`, `Else` | Igual | `Else` pegado a su `If`, sin líneas en medio |
| `For ( var, inicial, condición, incremento )` | Igual | El tercer parámetro es la condición de **continuar** |
| `Finalizar bucle` | — | Sale del bucle, el proceso sigue |
| `Finalizar proceso` | — | Sale del proceso entero, aunque esté en un bucle |
| `Libre` | — | Línea vacía; relleno de subproceso |
| `Rem ( texto )` | — | |

Origen: todos. No hay `continue`: envuelve el cuerpo en un `If`.

## 7. Variables y arrays — ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/variables)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/variable-local))

| Comando ( parámetros ) | Ojo |
|---|---|
| `Set ( var, fórmula )` | Alfabética vacía: `""`. Sin fórmula queda 0 |
| `Modificar variable global ( var, fórmula, [var_local] )` | El tercero recoge el valor asignado, no un OK |
| `Pedir dato ( descripción, var, [tipo], [título], [ok] )` | Solo 1º plano |
| `Array: set ( array, posición, dato, ok )` | Posiciones desde 0 |
| `Array: insertar item ( array, posición, dato, ok )` | |
| `Array: get tamaño`, `Array: eliminar todos`, `Array: ordenar`, `Array: crear desde cadena`, `Array: convertir a cadena` | |
| `Array: recorrer ( array, var_ítem, [var_posición] )` | Abre subproceso con el mismo origen |

- En fórmula, un ítem se lee como `ARR[3]`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/variables))
- Tipos: alfabético, numérico (6 decimales), fecha, hora, tiempo, booleano. **[LÍMITE]** Asignar un tipo incompatible no guarda nada ni avisa. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/variable-local))

## 8. Ejecución y objetos — ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/ejecucion)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/objeto-grupo-de-comandos))

| Comando ( parámetros ) | Origen | Subproceso | Ojo |
|---|---|---|---|
| `Ejecutar proceso ( proceso, modo, [ok], [retorno], [cola] )` | Todos | Salida del llamado, o igual si no tiene | Solo procesos con el mismo origen o sin él. `retorno` no es funcional. `cola` es para 2º |
| `Crear manejador de objeto ( manejador, objeto, [visualización], [título] )` | Todos | — | `Diálogo` espera; `Vista` no |
| `Set variable local del objeto ( manejador, var, fórmula )` | Todos | — | Antes de disparar |
| `Get variable local de objeto ( manejador, var_objeto, var_local )` | Todos | — | Después de disparar. No en modo Vista ni en 4º |
| `Añadir ficha al objeto ( manejador )` | F | — | Lee la ficha de disco |
| `Añadir lista al objeto ( manejador )` | L | — | |
| `Disparar objeto ( manejador, modo, [ok] )` | Todos | Salida del objeto | Solo entra si el objeto tiene salida. Sin 2º plano |
| `Interfaz: ejecutar manejador de evento ( evento, [ok] )` | Todos | — | Comparte origen, variables y cestas |

- Modos: `1º plano: local (síncrono)`, `2º plano: local multitarea`, `3º plano: servidor (síncrono)`, `4º plano: servidor (asíncrono)`. En objetos de interfaz, `No aplicable`.
- Arrays: `Get ítem de variable local array de objeto ( manejador, var, posición, var_local )` y su `Set`, con posición desde 0. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/objeto-grupo-de-comandos))
- El catálogo del MCP muestra además un cuarto parámetro de cola en `Disparar objeto`, que la página de la documentación no describe. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/objeto-grupo-de-comandos))

## 9. Salida, retorno y transacción — ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/salidaretornos)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/transacciones-comandos))

| Comando ( parámetros ) | Origen | Ojo |
|---|---|---|
| `Añadir ficha a la salida` | F | Con salida ficha, si se repite queda la última |
| `Añadir lista a la salida` | L | La salida del proceso debe ser lista de esa tabla |
| `Set dato de retorno ( fórmula )` | Todos | Solo en funciones |
| `Set retorno proceso = NO` | Todos | No termina el proceso |
| `Forzar transacción` | Todos | |
| `Deshacer transacción` | Todos | No escribir después |
| `Cambiar título de la transacción ( texto )` | Todos | Antes de escribir |
| `Cambiar porcentaje realizado del proceso ( porcentaje )` | Todos | De 0 a 100. No refresca en un manejador llamado desde otro |

Ninguno abre subproceso. Una ficha puede entrar en una salida lista llamando varias veces a `Añadir ficha a la salida`. ([doc](https://doc.velneo.com/velneo-vtutor/tutores-de-procesos-y-manejadores-de-evento-avanzados/tutor-de-procesos))

## 10. Cestas y tubos — ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/cestas)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/tubos))

| Comando ( parámetros ) | Origen | Subproceso |
|---|---|---|
| `Cesta: crear cesta local ( tabla, identificador )` | Todos | — |
| `Cesta: agregar ficha a la cesta ( cesta )`, `Cesta: quitar ficha de la cesta ( cesta )` | F | — |
| `Cesta: agregar lista a la cesta ( cesta )`, `Cesta: quitar lista de la cesta ( cesta )`, `Cesta: cruzar lista de la cesta ( cesta )` | L | — |
| `Cesta: agregar a la lista en curso ( cesta )`, `Cesta: cruzar la lista en curso ( cesta )`, `Cesta: Quitar de la lista en curso ( cesta )` | L | — |
| `Cesta: procesar ( cesta )` | Todos | Lista |
| `Cesta: limpiar ( cesta )` | Todos | — |
| `Tubo de ficha ( tubo )` | F | Ficha destino, solo lectura |
| `Tubo de lista ( tubo )` | L | Lista creada, solo lectura |
| `Tubo de lista inducido ( tubo, manejador_ficha )` | L | Lista creada, solo lectura |

- Fíjate en quién cambia: «de/a la cesta» modifica la cesta; «lista en curso» modifica la lista.
- **[LÍMITE]** Dentro de `Cesta: procesar` no valen agregar ficha, quitar ficha ni cruzar lista de la cesta; y si filtras o cortas ahí, filtras la cesta. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/cestas))
- **[LÍMITE]** `Tubo de lista inducido` en 3º plano no dispara las actualizaciones del maestro inducido. Usa un tubo de lista con variable local, disparado como objeto. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/tubos))
- **[LÍMITE]** En los tubos el orden de los capilares importa: se ejecutan en secuencia. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/tubo-de-ficha))

## 11. Mensajes — ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/dialogos))

| Comando ( parámetros ) | Ojo |
|---|---|
| `Mensaje ( fórmula, icono, [segundos], [título] )` | Icono: `Exclamación`, `Información`, `Stop`. 0 segundos espera al usuario. Admite HTML |
| `Pregunta ( mensaje, var, [título] )` | 1 es sí, 0 es no. Solo 1º plano |
| `Interfaz: notificación ( mensaje, [icono], [icono_cierre], [segundos], [tipo], [posición] )` | No detiene el proceso. 1º y 2º plano. 7 segundos por defecto. Tipo: `Información` o `Error` |

## 12. Ficheros — ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/sistema/ficheros))

| Comando ( parámetros ) | Ojo |
|---|---|
| `¿Existe fichero? ( senda, ok, [tamaño] )` | |
| `Fichero: abrir ( manejador, senda, modo, [ok], [codificación] )` | Se lee y escribe **dentro** de su subproceso |
| `Fichero: leer línea ( manejador, var, [ok] )` | En un `For` condicionado al ok |
| `Fichero: leer fichero ( manejador, var, [ok] )` | |
| `Fichero: grabar línea ( manejador, dato, [ok], [sin_salto] )` | |
| `Fichero: grabar fichero ( manejador, dato, [ok] )` | No añade fin de línea |
| `Copiar fichero`, `Renombrar o mover fichero ( origen, destino, [ok] )` | |
| `Eliminar fichero de disco ( senda, [ok] )` | |
| `Ventana de selección de fichero ( senda, ok, [filtro], [senda_defecto] )` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/dialogos)) | Solo 1º plano |

Modos: `Sólo lectura`, `Lectura/escritura`, `Lectura/escritura (Crea o agrega)`, `Lectura/escritura (Crea o limpia)` y sus variantes «en modo texto».

## 13. Tablas — ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/tablas))

- `Vaciar tabla ( tabla, [ok] )`: sin transacción, sin actualizaciones, requiere licencia.
- `Regenerar índices de la tabla ( tabla, [ok] )`: mantenimiento, no parte de un proceso de negocio.

## 14. Obsoletos y no funcionales

| No uses | Usa | Origen |
|---|---|---|
| Grupo API (nombre de campo por número o identificador, número de campos…). Funciona, pero puede desaparecer | Clase `VTableInfo` de la API de Velneo para JavaScript | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/api)) |
| Grupo Script (`Script: crear intérprete`, `evaluar intérprete`, `set property`). Ya no funciona | Procesos o fórmulas JavaScript, o `Ejecutar script (filescript)` | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/scripts-grupo-de-comandos)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/ejecucion)) |
| Parámetro de retorno de `Ejecutar proceso` | `Get variable local de objeto` | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/ejecucion)) |
| Propiedades de alta de maestro del tubo de lista | Darlo de alta antes en el proceso | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/tubo-de-lista)) |
| `Cargar lista`, `Seleccionar ficha por posición ( 1 )` y leer o modificar, para una clave | `Leer registro`, `Modificar registro` | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/busquedas)) |
