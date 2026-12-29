# Chuleta de funciones (firma exacta)

Escribe los nombres tal cual, con sus mayúsculas. Los parámetros entre corchetes son opcionales. El origen de cada bloque está en su título. Si una función no está aquí, búscala en el índice de ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar)) antes de usarla; si tampoco está allí, no existe.

## Básica ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-basicas))

| Firma | Notas |
|---|---|
| `choose(condición, datoSi, datoNo)` | Evalúa siempre los tres parámetros |

## Numéricas ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-numericas))

| Firma | Notas |
|---|---|
| `round(x, [decimales])` | Sin decimales, redondea a entero |
| `cut(x, [decimales])` | Trunca, no redondea. `cut(3.3057, 3)` = 3.305 |
| `net(importe, porcentaje)` | Importe **menos** el porcentaje. `net(100, 30)` = 70 |
| `percentage(importe, porcentaje)` | El porcentaje en sí. `percentage(100, 25)` = 25 |
| `abs(x)` | |
| `max(dato1, dato2)`, `min(dato1, dato2)` | Solo dos datos; anida para más |
| `bound(min, dato, max)` | Ajusta al rango. El dato va **en medio** |
| `numberToString(numero, formato, precisión)` | Formato `"f"` (punto, sin miles), `"L"` (configuración local) o `"C"` (contable) |
| `stringToNumber(cadena)` | Espera punto decimal y sin miles |
| `random()` | Entero de 0 a un máximo que depende del sistema; no admite rango |

## Cadenas ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-cadenas))

| Firma | Notas |
|---|---|
| `len(cadena)` | |
| `left(cadena, longitud)`, `right(cadena, longitud)` | |
| `mid(cadena, posición, [longitud])` | Posición desde 0. `mid("abcdefg", 2, 2)` = cd |
| `indexOfString(cadena, subcadena, posInicio, caseSensitive)` | Desde 0. −1 si no está |
| `countString(cadena, subcadena)` | Con subcadena vacía da un número inesperado: contrólalo antes |
| `replaceString(cadena, subcadenaPre, subcadenaPost)` | |
| `removeString(cadena, subcadena)` | |
| `removeCharsAt(cadena, posición, longitud)` | |
| `insertString(cadena, posición, subcadena)` | |
| `stringSection(cadena, separador, pos, seccionInclSepIni, seccionInclSepFin)` | Desde 0. `stringSection("uno\|dos\|3", "\|", 1, 0, 0)` = dos |
| `leftJustified(cadena, longitud, relleno)` | Rellena por la derecha |
| `rightJustified(cadena, longitud, relleno)` | Rellena por la izquierda (ceros) |
| `fillString(cadena, nRepeticiones)` | `fillString("*", 4)` = `****` |
| `leftWords(cadena, longitud)`, `rightWords(cadena, longitud)` | Cortan sin partir palabras; la longitud son caracteres |
| `trimmedString(cadena)` | Quita espacios de los extremos |
| `toUpper(cadena)`, `toLower(cadena)`, `titleStyle(cadena)` | |
| `removeAccents(cadena)`, `stripHtml(cadena)`, `reverseString(cadena)` | |
| `isEmpty(parámetro)` | Solo cadenas |
| `indexOfRegExp(cadena, expresionRegular, posIni, caseSensitive)` | |
| `getStringRegExp(cadena, expresionRegular, posIni, caseSensitive, numSubExpresion)` | Subexpresión 0 = coincidencia completa |
| `stringToBase64(cadena, codec)`, `base64ToString(cadenaBase64, codec)` | Indica el mismo códec en las dos |
| `stringToHex(cadena)` | |
| `stringCompress(cadena, [nivel])`, `stringUncompress(cadenaBase64)` | Trabajan en base 64 |

## Fechas ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-fechas))

| Firma | Notas |
|---|---|
| `currentDate()` | |
| `setDate(año, mes, día)` | |
| `day(fecha)`, `month(fecha)`, `year(fecha)`, `quarter(fecha)` | |
| `addDays(fecha, días)`, `addMonths(fecha, meses)`, `addYears(fecha, años)` | Negativos para restar |
| `daysTo(fechaDesde, fechaHasta)` | Negativo si hasta es anterior |
| `age(fecha)` | Años hasta hoy |
| `dayOfWeek(fecha)` | 1 = lunes, 7 = domingo |
| `dayOfYear(fecha)`, `weekOfYear(fecha)` | |
| `daysInMonth(fecha)`, `daysInYear(fecha)` | Reciben una fecha, no un número |
| `isLeapYear(año)` | Recibe el año, no una fecha |
| `dayName(dia, abreviatura)`, `monthName(mes, abreviatura)` | Reciben un número; abreviatura 0 o 1. El texto cambia según el sistema |
| `dateIsValid(fecha)` | |
| `dateToString(fecha, cadenaFormato)` | `"yyyy-MM-dd"` |
| `stringToDate(cadena, cadenaFormato)` | Con `yy` interpreta 19yy |

## Horas ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-horas))

| Firma | Notas |
|---|---|
| `currentTime()` | Devuelve Hora, no Tiempo |
| `setTime(hora, minuto, segundo)` | |
| `hour(hora)`, `minute(hora)`, `second(hora)`, `mSecond(hora)` | |
| `addSecondsToHour(hora, segundos)`, `addMSecondsToHour(hora, milisegundos)` | |
| `timeIsValid(hora)` | |
| `timeToString(hora, cadenaFormato)`, `stringToTime(cadena, cadenaFormato)` | `"HH:mm:ss"` |

## Tiempo (fecha + hora) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-tiempo))

| Firma | Notas |
|---|---|
| `currentDateTime()`, `currentUTCDateTime()` | |
| `setDateTime(fecha, hora)` | |
| `dateTimeToDate(tiempo)`, `dateTimeToTime(tiempo)` | |
| `addSecondsToDateTime(tiempo, segundos)`, `addMSecondsToDateTime(tiempo, milisegundos)` | |
| `addDaysToDateTime(tiempo, días)`, `addMonthsToDateTime(tiempo, meses)`, `addYearsToDateTime(tiempo, años)` | |
| `secondsTo(dateTimeDesde, dateTimeHasta)` | |
| `mSecondsTo(dateTimeDesde, dateTimeHasta)` | Máximo unos 24 días |
| `dateTimeIsValid(tiempo)` | |
| `dateTimeToString(fechaHora, cadenaFormato)`, `stringToDateTime(cadena, cadenaFormato)` | |
| `dateTimeToTimeZone(tiempoUTC, zonaHoraria)` | Entrada en UTC; zona `"Europe/Madrid"` |
| `dateTimeToUTC(tiempo, zonaHoraria)`, `dateTimeToLocale(tiempo, zonaHoraria)` | Zona en horas. Signo dudoso: véase `fechas-json-cadenas.md` |

## JSON ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-json))

| Firma | Notas |
|---|---|
| `jsonAddToObject(json, clave, valor, [tipo])` | Añade o reemplaza. Empieza con `""` |
| `jsonAddToArray(json, valor, [tipo])` | Empieza con `""` |
| `jsonGetValue(json, clave, [caseSensitive])` | Admite claves anidadas |
| `jsonKeyExists(json, clave, [caseSensitive])` | |
| `jsonGetArrayLength(json)`, `jsonGetArrayItem(json, posicion)` | Posición desde 0 |
| `jsonFindArrayItem(json, valor, [posicion])` | Devuelve la posición |
| `jsonDeleteKey(json, clave)`, `jsonDeleteArrayItem(json, posicion)` | |
| `jsonGetKeys(json)` | Claves separadas por comas |
| `jsonIsValid(json)`, `jsonIsObject(json)`, `jsonIsArray(json)` | |
| `jsonFormat(json, formato)` | 0 indentado, 1 compacto |

Tipos: `"string"`, `"number"`, `"bool"`, `"null"`, `"array"`, `"object"`.

## Funciones de campo: `#CAMPO:funcion()` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-de-campo))

| Firma | Notas |
|---|---|
| `#CAMPO:isModified()` | 1 si ha cambiado |
| `#CAMPO:isEmpty()` | Sirve también para numéricos: 0 cuenta como vacío |
| `#CAMPO:formatValue(subcadenaFormato)` | Según el tipo de campo |
| `#CAMPO:calcDynamicFormula()` | Solo campos objeto fórmula de la tabla en curso |
| `#CAMPO:getName("es-ES")`, `#CAMPO:getID()` | Nombre e identificador del campo, no su valor |
| `#CAMPO:decimales()`, `#CAMPO:getDiskLen()`, `#CAMPO:maxValue()`, `#CAMPO:minValue()` | `decimales` va en español |
| `#CAMPO:isAlpha()`, `isNumber()`, `isSigned()`, `isFormula()`, `isObject()`, `isRichText()`, `isImage()` | Tipo del campo |

## Ficha, API y sistema

| Firma | Notas | Origen |
|---|---|---|
| `registerExist()` | 1 si la ficha ya está grabada en disco: distingue alta de modificación | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-ficha-en-curso)) |
| `getExecutionLevel()`, `getExecutionComponent()` | Plano (1 a 4) y componente | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-api)) |
| `getCurrentInstanceId()`, `getMainInstanceId()`, `getCurrentInstanceName()` | | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-api)) |
| `getProjectName()`, `getProjectVersion()` | | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-api)) |
| `getCurrentObjectId()`, `getParentObjectId()`, `getMainObjectId()`, `getCurrentObjectTableId()` | | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-api)) |
| `getAppUserParam()` | Parámetro pasado a vClient con `/userParam` | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-api)) |
| `getSysPlatform()`, `getSysMachineName()` | | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-sistema)) |
| `getCurrentLanguageIsoCode()` | Idioma en uso, `es` | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-sistema)) |
| `getClientIP()`, `getServerIP()`, `getServerVRL()` | | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-cliente-servidor)) |

## Directorios ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-directorios))

| Firma | Notas |
|---|---|
| `homePath()`, `tempPath()`, `rootPath()`, `currentDir()`, `setCurrentDir(senda)` | Del equipo que ejecuta |
| `getPathFileName(senda)` | `fichero.ext` |
| `getPathBaseName(senda)` | `fichero`, hasta el **primer** punto |
| `getPathExt(senda)` | `ext`, sin punto |
| `getPathCompleteExt(senda)`, `getPathDir(senda)` | |

## Códigos, Internet y juegos de caracteres

| Firma | Notas | Origen |
|---|---|---|
| `hashMD5(cadena, [codec])`, `hashSHA1(cadena, [codec])` | | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-codigos)) |
| `hashSHA2(cadena, bits, [codec])`, `hashSHA3(cadena, bits, [codec])` | Por defecto usa ISO 8859-1: indica `"UTF-8"` si el otro sistema calcula así. SHA-2 admite 224, 256, 384 o 512 bits | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-codigos)) |
| `calcModule11Check(cadena)` | | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-codigos)) |
| `urlMake(esquema, dominio, senda, puerto, usuario, contraseña)` | Los seis, en ese orden | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-internet)) |
| `urlHost(url)`, `urlPath(url)`, `urlPort(url)`, `urlScheme(url)` | | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-internet)) |
| `checkNumSet(cadena)`, `checkAlphaSet(cadena)`, `checkAlphaNumSet(cadena)` | | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-juegos-de-caracteres)) |
| `checkOwnSet(cadena, charset)` | Contra tu propia lista de caracteres | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-juegos-de-caracteres)) |
| `stringToAlpha40(cadena)`, `stringToAlpha64(cadena)`, `stringToAlpha128(cadena)`, `stringToAlpha256(cadena)` | Útiles para comparar como lo hará un índice | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-juegos-de-caracteres)) |

## Científicas ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-cientificas))

`pow(base, potencia)`, `sqrt(x)`, `exp(x)`, `log(x)`, `log10(x)`, `factorial(x)`, `binaryAND(entero1, entero2)`, `binaryOR(entero1, entero2)`, `binaryXOR(entero1, entero2)`, `numberToStringHex(x)`, `stringHexToNumber(x)`, `numberToStringBin(x)`, `stringBinToNumber(x)`.

## Variables del sistema ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/variables-del-sistema))

Sin paréntesis ni prefijo.

| Variable | Valor |
|---|---|
| `sysUserName` | Usuario; `Server` en remotas, tareas y 4P |
| `sysIsAdministrator` | 1 o 0; no sirve en remotas |
| `sysListSize` | Elementos de la lista en curso |
| `sysListPos` | Posición en la lista |
| `sysInterchangeDat` | Valor del campo viejo, solo en traspasos de campo |
| `sysCacheClientPath` | Caché local del cliente |
| `sysPageCurrent`, `sysPageLast` | Solo en informes; no condiciones con ellas la visibilidad de una sección |
| `sysSerieValue`, `sysSerieTotal` | Solo en gráficos de tarta |

## Erratas de la documentación

Los ejemplos de la doc tienen nombres mal escritos. Usa siempre el del título:

| En un ejemplo aparece | El nombre es | Origen |
|---|---|---|
| `porcentaje(...)` | `percentage` | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-numericas)) |
| `daysOfWeek(...)` | `dayOfWeek` | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-fechas)) |
| `calcSHA2(...)` | `hashSHA2` | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-codigos)) |
| `countStrig`, `reversetString` | `countString`, `reverseString` | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-cadenas)) |
| `getConnectionStablishedLatency` | Título `getStablishedConnectionLatency`: comprueba en el editor cuál vale | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-cliente-servidor)) |

Tampoco te fíes de los resultados de `isLeapYear(2000)` = 0 ni de otros ejemplos de fechas que no cuadran con el calendario. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-fechas))
