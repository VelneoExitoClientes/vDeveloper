# Fechas, JSON y cadenas

## 1. Fecha, Hora y Tiempo

- Son tres tipos. `currentDate()` da Fecha, `currentTime()` da Hora y `currentDateTime()` da Tiempo. Asigna a cada campo la del suyo. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-tiempo)) vERP tiene un caso, con `currentTime()` en un campo Tiempo. (vERP: TABLA ART_M)
- **Sumar un número:** a una fecha le suma días; a una hora o un tiempo, segundos. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/operar-con-datos-de-tipo-fecha-hora-y-tiempo))

```
#FCH + 30             30 días después
#TIM + (2 * 3600)     2 horas después
```

- **Para meses y años usa las funciones.** `#FCH + 30` no es un mes: `addMonths(#FCH, 1)`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-fechas))
- **Primer y último día del mes:** `setDate(year(#FCH), month(#FCH), 1)` y `setDate(year(#FCH), month(#FCH), daysInMonth(#FCH))`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-fechas))
- **Una hora pasada a numérico son segundos:** 10:44:01 es 38641. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/conversion-automatica-de-datos))
- **`stringToNumber(currentDateTime())`** da la marca de tiempo UNIX en segundos. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-numericas))
- **Literales:** se admite la fecha ISO entre comillas, `"2010-12-31"`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/introduccion-de-datos-literales)) Si la fórmula puede leerse como texto, `setDate(2010, 12, 31)` no deja dudas.

### Formatos

| Código | Es | Origen |
|---|---|---|
| `d`, `dd`, `ddd`, `dddd` | Día: 1, 01, Lun, Lunes | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-de-campo)) |
| `M`, `MM`, `MMM`, `MMMM` | **Mes** | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-de-campo)) |
| `yy`, `yyyy` | Año | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-de-campo)) |
| `H`, `HH` | Hora 0-23 | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-de-campo)) |
| `h`, `hh` | Hora; 1-12 si hay AM/PM | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-de-campo)) |
| `m`, `mm` | **Minutos** | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-de-campo)) |
| `s`, `ss`, `zzz` | Segundos y milisegundos | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-de-campo)) |

- **Nunca uses `yy` para leer una fecha:** `stringToDate("02/10/10", "dd/MM/yy")` da 1910. Completa antes el siglo: ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-fechas))

```
stringToDate(((left(TXT, 6) + "20") + right(TXT, 2)), "dd/MM/yyyy")
```

- **Si el texto no casa con el formato, la fecha sale vacía, sin error.** Compruébalo con `dateIsValid(...)` tras cada conversión de datos externos. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-fechas))
- **`dayName` y `monthName` dependen del sistema** (`sep.` o `sept`). No compares ni guardes su resultado. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-fechas))

### Zonas horarias

- El tipo Tiempo se guarda en UTC y se muestra en hora local. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo))
- **Para una zona concreta, parte de UTC y nombra la zona.** Tiene en cuenta el horario de verano porque trabaja con la región. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-tiempo))

```
dateTimeToString(dateTimeToTimeZone(currentUTCDateTime(), "Europe/Madrid"), "yyyy-MM-ddTHH:mm:ss")
```
(vERP: TABLA VTA_FAC_G)

- **Evita `dateTimeToUTC` y `dateTimeToLocale`.** Los ejemplos de la doc no cuadran con su descripción: `dateTimeToUTC(TIEMPO, 1)` suma una hora, cuando pasar de UTC+1 a UTC debería restarla ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-tiempo)), mientras que `getSysTimeZone()` da 1 para España, con lo que `dateTimeToUTC(TIEMPO, getSysTimeZone())` iría en sentido contrario ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-sistema)). Si tienes que usarlas, prueba el signo antes.

### Leer una fecha ISO 8601

```
stringToDate(stringSection(ISO, "T", 0, 0, 0), "yyyy-MM-dd")
```
(vERP: TABLA VTA_FAC_G)

## 2. JSON

- **Se construye por acumulación,** partiendo de `""`: ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-json))

```
Set ( LIN, "" )
Set ( LIN, jsonAddToObject(LIN, "ref", #REF, "string") )
Set ( LIN, jsonAddToObject(LIN, "can", #CAN, "number") )
Set ( LINS, jsonAddToArray(LINS, LIN, "object") )
Set ( DOC, jsonAddToObject(DOC, "lineas", LINS, "array") )
```

- **Vacía la variable del elemento en cada vuelta del bucle.** `jsonAddToObject` conserva las claves que ya hay, así que arrastra las de la vuelta anterior. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-json))
- **Pon siempre el tipo.** Sin él todo es cadena, salvo que se reconozca un array o un objeto: `"can": "3"`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-json))
- **Usa `"string"`, no `"text"`.** Dos ejemplos de la doc usan `"text"`, que no figura entre los tipos. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-json))
- **No montes JSON concatenando textos.** Una comilla en un dato rompe el texto. Usa `jsonAddToObject` y `jsonAddToArray`, y comprueba con `jsonIsValid`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-json))
- **[LÍMITE] No puedes fijar el orden de las claves:** salen en orden alfabético. No firmes ni compares el texto contra uno de otro sistema. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-json))
- **[LÍMITE] Los números son `double`, 15-16 dígitos.** Un identificador largo o un importe enorme pierde precisión: envíalo como cadena. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-json))
- **[BP] Las fechas, con formato:** `jsonAddToObject(J, "fecha", dateToString(#FCH, "yyyy-MM-dd"), "string")`. Sin él depende de la configuración del equipo. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-json))

### Leer

- **Claves anidadas con `>` y posición entre corchetes,** no con puntos: ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-json))

```
Mal:   jsonGetValue(J, "facturas[0].lineas[2].cantidad")
Bien:  jsonGetValue(J, "facturas[0]>lineas[2]>cantidad")
```

- **Las claves distinguen mayúsculas** salvo que el tercer parámetro sea 0. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-json))
- **Valida lo que viene de fuera** antes de leer: `jsonIsValid(RES)`, y las claves obligatorias con `jsonKeyExists`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-json))
- **Falta la clave y viene vacía son casos distintos.** vERP los trata juntos: (vERP: PROCESO DATO_ASOCIADO_ENTIDADES_3P)

```
(jsonKeyExists(DATOS, "TLF") = 0) | (trimmedString(jsonGetValue(DATOS, "TLF")) = "")
```

- **Recorrer un array:** `jsonGetArrayLength(A)` para el tope y `jsonGetArrayItem(A, I)` desde 0. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-json))

## 3. Cadenas

- **Empieza por `""` si el primer dato puede ser numérico.** `(#EJE + "/") + #NUM` empieza por un número y `+` intenta sumar. Escribe `(("" + #EJE) + "/") + #NUM`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/conversion-automatica-de-datos))
- **Un número en texto lleva punto decimal** y no separador de miles: -26125.55. Para mostrarlo, `numberToString(#IMP, "L", 2)`; para una API, `"f"`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/conversion-automatica-de-datos)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-numericas))
- **Leer un importe español:** quita los puntos y cambia la coma. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-numericas))

```
stringToNumber(replaceString(removeString(TXT, "."), ",", "."))
```

- **`rightJustified` no recorta.** Si el texto ya es más largo, sale entero. Para un ancho fijo: `right(rightJustified(TXT, 6, "0"), 6)`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-cadenas))
- **`getPathBaseName` corta en el primer punto:** `com.velneo.vClient.txt` da `com`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-directorios))
- **Saltos de línea:** usa solo `\n`. Los comandos de exportar texto esperan `\n` y tratan `\r` como un carácter más. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/secuencias-de-escape-en-cadenas-de-caracteres))
- **Comillas dentro de una cadena:** `\"` o `\c`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/secuencias-de-escape-en-cadenas-de-caracteres))
- **Rutas:** `/` como separador, y mejor `homePath()` o `tempPath()` que una ruta absoluta. Excepción: parámetros de una dll o de un comando del sistema, que van como los pida ese sistema. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/composicion-de-sendas-en-formulas)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/secuencias-de-escape-en-cadenas-de-caracteres))

### Expresiones regulares

- **Dobla las barras:** `\d` se escribe `\\d`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-cadenas))
- `indexOfRegExp(TXT, "^\\d{5}$", 0, 0) = 0` valida un código postal: 0 es la posición, no "falso". Si no casa, da −1. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-cadenas))
- `getStringRegExp(TXT, "(\\d+)-(\\d+)", 0, 0, 2)` devuelve el segundo grupo; con 0, toda la coincidencia. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-cadenas))

### Vacíos

| Dato | Comprobación |
|---|---|
| Alfabético | `isEmpty(#NOM)` o `#NOM = ""` |
| Alfabético con posibles espacios | `isEmpty(trimmedString(TXT))` |
| Numérico o enlace a maestro numérico | `#CLT = 0` |
| Cualquier campo | `#CAMPO:isEmpty()` |

([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-cadenas)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-de-campo))
