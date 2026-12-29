---
name: velneo38-bp-formulas
description: Criterio técnico para escribir fórmulas en Velneo 38 sin errores - evaluación de izquierda a derecha sin precedencia, operadores que existen y que no, conversión automática de tipos, literales y escapes, referencias a campos, enlaces, variables, constantes y funciones, variables del sistema, choose, fechas y zonas horarias, JSON, cadenas, redondeo de importes y coste. Incluye una chuleta de funciones con su firma exacta. Úsala antes de escribir o revisar cualquier fórmula de Velneo (contenido inicial, campo fórmula, condición, resolución de enlace o índice, parámetro de un comando de proceso o If), y siempre que vengas de JavaScript, SQL, C# o Excel.
---

# Fórmulas de Velneo 38

Marcas: **[LÍMITE]** la plataforma lo impone o falla. **[BP]** lo recomienda la documentación. **[vERP]** convención observada en vERP; síguela solo si el proyecto no tiene otra.

## Qué leer

- Nombre y firma exactos de una función: `references/chuleta-funciones.md`. **Consúltala siempre: no escribas una función de memoria.**
- Fechas, horas, zonas horarias, JSON, cadenas y expresiones regulares con sus trampas: `references/fechas-json-cadenas.md`.
- Fórmulas reales de importes, IVA, numeración y estados: `references/patrones-verp.md`.
- Dónde debe vivir el cálculo (campo en disco, campo fórmula, actualización): `velneo38-bp-datos`. Comandos de proceso: `velneo38-bp-procesos`. Fórmulas JavaScript: `velneo38-bp-javascript`.

## Reglas imprescindibles

1. **[LÍMITE] No hay precedencia: se evalúa de izquierda a derecha.** `2 + 3 * 4` da 20. Pon paréntesis en toda fórmula con más de un operador, incluidos `&`, `|` y las comparaciones. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas))

```
Mal:   #CAN * #PRE - #DTO * #CAN              se lee ((#CAN * #PRE) - #DTO) * #CAN
Bien:  (#CAN * #PRE) - (#DTO * #CAN)

Mal:   #EST = "P" | #EST = "Q"                se lee ((#EST = "P") | #EST) = "Q"
Bien:  (#EST = "P") | (#EST = "Q")
```

2. **[LÍMITE] Los operadores son `+ - * / % = ! > < & |` y ninguno más.** No existen `==`, `!=`, `<>`, `<=`, `>=`, `&&`, `||`, `and`, `or` ni `? :`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/operadores))
3. **[LÍMITE] "Distinto de" es `!` entre dos valores:** `#EST ! "C"`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/operadores)) Delante de un valor, niega: `! #CAMPO`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-cadenas))
4. **"Mayor o igual" se escribe** `(#A > #B) | (#A = #B)`, o como hace vERP, `!(#A < #B)`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/operadores)) (vERP: TABLA MOV_G)
5. **[LÍMITE] `+` suma o concatena según el primer operando.** Si el primero es número, suma. Para concatenar, empieza por `""`: `(("" + #NUM) + "/") + #ANYO`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/conversion-automatica-de-datos))
6. **[LÍMITE] `choose(condición, datoSi, datoNo)` evalúa siempre los tres parámetros.** No protege de una función costosa ni de una que escribe. Para eso, usa `If` en un proceso. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-basicas))
7. **[LÍMITE] No hay función `if` en la lista de funciones.** El condicional es `choose`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar))
8. **[LÍMITE] `isEmpty(...)` es de cadenas: no la uses con números.** Con un numérico, `#CAN = 0` o la función de campo `#CAN:isEmpty()`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-cadenas)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-de-campo))
9. **[LÍMITE] Las funciones de campo distinguen mayúsculas:** `#NOM:isModified()`, no `:IsModified()`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-de-campo))
10. **[BP] Convierte de forma explícita las fechas y los números que van a texto.** La conversión automática de una fecha da `12-Dic-1998`, y la de un número, punto decimal. Usa `dateToString` y `numberToString`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/conversion-automatica-de-datos))
11. **[LÍMITE] Los decimales literales van con punto y sin separador de miles:** `1.21`. La coma separa parámetros. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/introduccion-de-datos-literales))
12. **[LÍMITE] Dividir por cero da `Infinity` o `NaN`, no un error.** Se guarda o se arrastra sin avisar; asegura el divisor. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo))
13. **[vERP] Redondea cada importe al calcularlo**, con `round(x, decimales)` y los decimales de la empresa, y suma lo redondeado. (vERP: TABLA VTA_FAC_G)
14. **[LÍMITE] Las funciones JSON devuelven un JSON nuevo.** Si no lo asignas, no has cambiado nada: `Set ( J, jsonAddToObject(J, "id", #ID, "number") )`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-json))
15. **[BP] No llames a funciones de proceso en contenidos iniciales ni campos fórmula.** La doc lo prohíbe en una página ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo)) y lo matiza en otra ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-campos)). Si el proyecto ya lo hace, que sean cortas y no escriban.
16. **[LÍMITE] El verificador (F9) solo mira la sintaxis.** Que verifique no significa que calcule lo que quieres: comprueba el resultado con datos. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/verificador-de-formulas))

## Cómo se referencia cada cosa

| Elemento | Escritura en el editor | Origen |
|---|---|---|
| Campo de la ficha en curso | `#NAME` | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/campos)) |
| Campo de un enlace | `#CLT.NAME`, `#VTA_FAC.CLT.CIF` | (vERP: TABLA VTA_FAC_G) |
| Función de campo | `#NAME:isModified()` | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-de-campo)) |
| Variable local | `TOTAL`, sin prefijo; array `LISTA[0]` | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/variables-locales)) |
| Variable global | `$TAX_RATE_2@vManagement.dat`; array con `[3]` al final | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/variables-globales)) |
| Constante | `~COUNTRY@vManagement.app` | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/constantes)) |
| Función de proceso | `fun:DOC_TIP_ALT@vERP_2_app.app(#ID, #NAME)` | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-de-proceso)) |
| Función remota | `rfc:idFuncion(dominioIP, idInstancia, usuario, contraseña, parámetros)` | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-remotas)) |
| Función de dll | `dll:LIB.FUNC@proyecto.app(...)`, solo en 1P y 2P | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-de-dll)) |
| Variable del sistema | `sysListSize`, sin prefijo ni paréntesis | ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/variables-del-sistema)) |

- **El orden proyecto-objeto cambia según dónde escribas.** En el editor es `OBJETO@proyecto`. En el JSON que se lee por el MCP aparece al revés y con el código del fichero: `$4ek4uta3.vcd@EMP_ID`, `fun:4ek4uta3.vcd@USR_ID(sysUserName)`. (vERP: TABLA EMP_DIV) (vERP: TABLA VTA_FAC_G) Copia la forma de una fórmula que ya exista en ese mismo medio.
- **[LÍMITE] Una variable local no puede llamarse como una variable del sistema.** ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/variables-del-sistema)) Las locales no distinguen mayúsculas. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/variables-locales))
- **Dentro de un recorrido, `#` es la ficha recorrida.** Guarda antes en una variable local lo que necesites de la ficha original. (vERP: TABLA ENT_M)

## Dónde se evalúa

| Expresión | Ojo con |
|---|---|
| `sysUserName` | Vale `Server` en funciones remotas, tareas y 4P ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/variables-del-sistema)) |
| `sysIsAdministrator` | No funciona en funciones remotas ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/variables-del-sistema)) |
| `$VAR` en memoria | Cliente y servidor tienen valores distintos ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-variables-globales)) |
| `$VAR` en disco | Desde el cliente, un viaje al servidor en cada lectura ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-variables-globales)) |
| `homePath()`, `tempPath()`, `currentDir()` | Son del equipo que ejecuta: en 3P, del servidor ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-directorios)) |
| `getServerVRL()` | Solo en el cliente ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-cliente-servidor)) |
| `currentDate()`, `currentDateTime()` | La doc no dice qué reloj usa. Si el dato es legal o se compara entre usuarios, asígnalo en un trigger, que siempre es servidor ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger)) |

`getExecutionLevel()` devuelve el plano y `getExecutionComponent()` el componente (`cliente`, `servidor`...). ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-api))

## Si necesitas X, usa Y y no Z

| Necesitas | Usa | No uses |
|---|---|---|
| Condicional en fórmula | `choose(c, a, b)` | `if`, `iif`, `? :` |
| Varios casos | `choose` anidados, o tabla estática | `switch`, `case` |
| Quitar un descuento | `net(importe, porcentaje)` | `importe * 1 - dto / 100` |
| Calcular la cuota de IVA | `percentage(importe, porcentaje)` | `importe * iva / 100` sin paréntesis |
| Subcadena | `mid(cadena, posición, longitud)`, base 0 | `substr`, `substring` |
| Trozo entre separadores | `stringSection(cadena, sep, pos, 0, 0)` | `split` |
| Rellenar con ceros | `rightJustified(#NUM, 6, "0")` | `padStart`, `lpad` |
| Quitar espacios | `trimmedString(cadena)` | `trim` |
| Reemplazar | `replaceString(cadena, antes, después)` | `replace` |
| Buscar posición | `indexOfString(cadena, sub, 0, 1)`, −1 si no está | `indexOf`, `instr` |
| Días entre fechas | `daysTo(desde, hasta)` | `datediff` |
| Fecha y hora actuales | `currentDate()`, `currentDateTime()` | `now`, `getdate`, `sysCurrentDate` |
| Saber si cambió un campo | `#CAMPO:isModified()` | Comparar con una copia |
| Nº de elementos de la lista | `sysListSize` | `count`, `length` |
| Fecha para una API | `dateToString(#FCH, "yyyy-MM-dd")` | Concatenar la fecha |

Firmas y orígenes en `references/chuleta-funciones.md`.

## Errores típicos de una IA

- **Confiar en la precedencia de JavaScript.** Solo la tienen las fórmulas JavaScript, que empiezan por `/*JAVASCRIPT*/`. No mezcles los dos lenguajes en una fórmula. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-remotas))
- **Usar `choose` para evitar una división por cero creyendo que cortocircuita.** El resultado elegido es correcto, pero las dos ramas se calculan. Vale para `choose(#B = 0, 0, (#A / #B))`; no vale si la rama tiene efectos. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-basicas))
- **Inventar funciones.** Si no está en la chuleta ni en la lista oficial, no la escribas. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar))
- **Comillas simples para cadenas.** Van dobles; dentro, `\"`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/secuencias-de-escape-en-cadenas-de-caracteres))
- **Rutas con `\`.** Es carácter de escape: usa `/`, y Velneo lo adapta al sistema. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/composicion-de-sendas-en-formulas))
- **Expresiones regulares con una sola barra.** Es `"\\d{4}"`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-cadenas))
- **Confundir `mm` y `MM`.** Minutos y mes. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-de-campo))
- **Usar funciones de cadena contando desde 1.** `mid` e `indexOfString` empiezan en 0. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-cadenas))
- **Escribir `#CAMPO` cuando es una variable local.** Las locales van sin `#`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/variables-locales))
- **Pasar textos traducibles como literales.** Van en constantes. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-variables-globales))

## Comprobación final

- [ ] Toda fórmula con más de un operador tiene paréntesis completos.
- [ ] No hay operadores ni funciones de otro lenguaje.
- [ ] Cada función está escrita como en la chuleta, con sus parámetros en orden.
- [ ] Las concatenaciones que empiezan por un número llevan `""` delante.
- [ ] Las fechas, horas y números que van a texto, fichero o API llevan formato explícito.
- [ ] Los divisores están protegidos y los importes, redondeados.
- [ ] Ninguna rama de `choose` escribe ni llama a algo costoso.
- [ ] Los vacíos numéricos se comparan con 0, no con `isEmpty(...)`.
- [ ] La fórmula da lo mismo en cliente y servidor, o se sabe dónde se ejecuta.
- [ ] Se ha probado con datos reales, incluidos vacíos, ceros y negativos.
