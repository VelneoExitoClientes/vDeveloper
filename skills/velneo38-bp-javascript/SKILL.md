---
name: velneo38-bp-javascript
description: Criterio técnico para escribir JavaScript en Velneo 38 sin inventarse la API. Cubre cuándo usar JavaScript y cuándo nativo, motor y sintaxis admitida, objetos globales por plano (theRoot, theApp, theRegisterIn, theMainWindow), referencias alias/ID, altas, bajas, modificaciones y lecturas con VRegister, listas VRegisterList, transacciones y control de errores, importClass e include, VQuery, VProcess y VDataViewDialog, ficheros, errores que no avisan y métodos que no existen. Úsala siempre que haya que escribir, revisar, corregir o explicar un script, una fórmula JavaScript, un manejador de evento JavaScript o un fichero .js de una solución Velneo, aunque el usuario solo diga "hazme un script" o "por qué no graba". Incluye firmas exactas y recetas completas.
---

# JavaScript en Velneo 38

Marcas: **[LÍMITE]** lo impone la plataforma. **[BP]** lo recomienda la documentación. **[CRITERIO]** norma general de programación de esta skill, no una frase de la doc. **[vERP]** convención de vERP, solo si tu proyecto no tiene otra. "MCP" indica la guía de procesos JavaScript del propio servidor MCP de Velneo (`howtoObjects`, tarea `processesJS`).

## 1. Cuándo usarla y qué leer

- Vas a escribir o revisar un script: lee esta página entera.
- Necesitas un método de una clase: comprueba su firma en [references/firmas-api.md](references/firmas-api.md). Si no está allí ni en la documentación de la clase, **no existe**: no lo escribas.
- Vas a escribir un script completo: parte de una receta de [references/recetas.md](references/recetas.md).
- Llamadas HTTP, API REST, JSON con terceros, secretos: `velneo38-bp-integraciones`.
- Proceso nativo, planos y transacciones en general: `velneo38-bp-procesos`. Fórmulas nativas: `velneo38-bp-formulas`. Rendimiento: `velneo38-bp-rendimiento`.

## 2. Reglas imprescindibles

### Decidir el lenguaje

1. **[BP] Proceso nativo por defecto.** JavaScript solo si el usuario lo pide o si en nativo no se puede o queda desproporcionado (MCP). El nativo se depura en vDevelop y sus referencias a tablas y campos son objetos del proyecto; en un script son cadenas de texto que nadie comprueba.
2. **[vERP] Donde vERP sí usa JavaScript**: recorrer campos de una tabla sin conocerlos de antemano (vERP: proceso REG_TO_REG_JSN), responder peticiones web (vERP: proceso V3), manejar JWT (vERP: proceso JWT_PRO) y expresiones regulares sobre texto (vERP: proceso VFT_PAR_XML_FAULT_JS).
3. **[BP] No uses JavaScript en el contenido inicial de los campos.** Cada fórmula JavaScript arranca un motor. Si necesitas calcular varios campos, lanza un solo proceso JavaScript con origen ficha en los eventos de tabla anterior al alta y anterior a la modificación ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-campos)).

### Motor y sintaxis

4. **[LÍMITE] No es un navegador ni Node.** No hay `document`, `window`, `fetch`, `localStorage`, `require` ni `import` de módulos. La doc excluye expresamente DOM y BOM ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript)). El código se reutiliza con `#include`.
5. **Versión de ECMAScript, con contradicción en la doc**: una página dice EcmaScript 7 ([doc](https://doc.velneo.com/velneo-vdevelop/scripts)) y otra ECMA-262 versión 6 ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript)). Quédate en ES6: `let`, `const`, funciones flecha, plantillas y `Array.map` están en uso en vERP (vERP: procesos VFT_PAR_XML_FAULT_JS y V3). Evita lo posterior: `?.`, `??`, `async/await`, `Object.entries`, propagación de objetos `{...o}`, `Array.flat`, `replaceAll`. No hay constancia de que funcionen.
6. **[LÍMITE] No conviertas textos ISO con `Date`.** El motor de procesos no admite interpretar `YYYY-MM-DD` ni `YYYY-MM-DDTHH:mm:ssZ` ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript)). Trocea la cadena.

   ```js
   // MAL: fecha no válida o distinta
   var f = new Date("2026-03-01");
   // BIEN
   var p = "2026-03-01".split("-");
   var f = new Date(Number(p[0]), Number(p[1]) - 1, Number(p[2]));
   ```

7. **[LÍMITE] Los números son double (15-16 dígitos)**, con menos precisión que los numéricos de Velneo ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript)). No acumules importes en JavaScript si puedes usar una actualización o un total de Velneo; si no hay otra, redondea a los decimales del campo antes de grabar.

### Nombres y referencias

8. **[LÍMITE] Los objetos se citan por `"alias/ID"`**: alias del proyecto, barra e identificador, por ejemplo `"velneo_verp_2_dat/ART_M"` ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript)). Con solo `"ART_M"` el script no encuentra la tabla. Dentro de la tabla, campos, índices y plurales van con su ID simple: `readRegister("ID", ...)`.
9. **[LÍMITE] Comprueba cada ID contra el esquema real** antes de escribirlo. `setField` devuelve `void` ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vregister)): un campo mal escrito no te da ningún valor que comprobar. Si el nombre llega de fuera, valida con `tableInfo()`: el campo existe si `tab.fieldId(tab.findField(id)) === id` ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vtableinfo)).

### Clases

10. **[LÍMITE] `importClass("Clase")` antes de usar** VQuery, VProcess, VFinder, VFile, VTextFile, VDir, VImage, VXmlReader, VXmlWriter, VSqlDatabase, VSettings, XMLHttpRequest o FormData ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases)). VRegister y VRegisterList se usan sin importar. Caso traicionero: sin `importClass("XMLHttpRequest")` no falla, usas otro XMLHttpRequest distinto, el del motor ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/xmlhttprequest)).
11. **[LÍMITE] `#include` va al principio del fichero, cada uno en su línea y sin código antes** ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript)). Equivale a copiar y pegar: las variables del fichero incluido comparten ámbito con las tuyas. No funciona en fórmulas. Usa la macro `(CurrentProject)`:

    ```js
    #include "(CurrentProject)/js/comun/fechas.js"
    ```

### Datos

12. **[LÍMITE] Escribir exige transacción, y la cierra quien la abre.** `beginTrans` devuelve `false` si ya hay una en curso. Si confirmas o deshaces una transacción ajena, cierras el trabajo del proceso que te llamó. En un evento de tabla no hagas commit nunca: la transacción es del trigger ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vroot)).

    ```js
    var nuevaTrans = false;
    if (!theRoot.existTrans()) { nuevaTrans = theRoot.beginTrans("Alta de cliente"); }
    // ... altas y modificaciones ...
    if (nuevaTrans) { if (ok) { theRoot.commitTrans(); } else { theRoot.rollbackTrans(); } }
    ```

    Si dejas una transacción abierta, se confirma sola al acabar el proceso ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vroot)). Por eso, tras un error, no basta con salir: hay que llamar a `rollbackTrans()`.
13. **[LÍMITE] Comprueba el resultado de cada operación de disco.** `addRegister`, `modifyRegister`, `deleteRegister` y `readRegister` avisan del fallo devolviendo `false`; el motivo está en `errorNumber()` y `errorMessage()` ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vregister)). Si no miras el retorno, el script sigue como si hubiera grabado. Visto en vERP, no copiar: una importación que no comprueba `addRegister()` y siempre informa de éxito (vERP: proceso IMP_CSV).
14. **[LÍMITE] Guarda una copia de lo que devuelven `readAt` y `loadPlurals`.** Son referencias internas que la siguiente llamada destruye ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vregisterlist)). Copia con `copyFrom` o `append` a un objeto tuyo si lo necesitas después.
15. **`load` devuelve `true` aunque no encuentre nada**; `false` solo significa error ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vregisterlist)). Comprueba también `size()`. Los índices empiezan en 0.
16. **[BP] Filtra en el servidor.** Usa un índice con `load` o una búsqueda con `VQuery`, no `load(índice, [])` seguido de un `if`: la lista vacía de partes carga la tabla entera ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vregisterlist)).

### Dónde se ejecuta

17. **[LÍMITE] `theMainWindow` solo existe en procesos de primer plano, manejadores y QML** ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/objetos)). `alert`, `confirm` y `prompt` abren diálogos ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/funciones-globales)): no los pongas en código que pueda correr en el servidor. Consulta `theRoot.executionLevel()` (1 a 4) si el script sirve para ambos ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vroot)).
18. **[LÍMITE] Los errores de script pasan desapercibidos.** En primer plano salen en la barra de estado; en tercer y cuarto plano, en el panel de mensajes de vAdmin ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript)). El usuario no ve nada, así que devuelve el resultado en variables locales (`OK`, `ERR`) y que decida el llamador.
19. **Un proceso devuelve valores por sus variables locales**: `theRoot.setVar("RET", valor)`, con el identificador entre comillas y la variable declarada en el proceso. `return` no devuelve nada al llamador (patrón general; vERP: procesos UID, CAL_LOT).
20. **[CRITERIO] Ningún `catch` vacío.** Junto con la regla 18, el fallo deja de existir para todos.

## 3. Si necesitas X, usa Y y no Z

| Necesito | Usa | No uses |
|---|---|---|
| Un registro por clave única | `readRegister(indice, [valores], VRegister.SearchThis)` | `load` y `readAt(0)` |
| El primero o el último | `VRegister.SearchFirst` / `SearchLast` | Cargar todo y ordenar |
| Varios registros por índice | `VRegisterList.load(indice, [partes])` | Recorrer la tabla |
| Filtro complejo | `VQuery` sobre un objeto búsqueda | Filtrar en un bucle |
| Dato del maestro | `reg.fieldToString("CLT.NAME")` (ID compuesto) | Un segundo `readRegister` |
| Líneas de un documento | `cabecera.loadPlurals("ID_PLURAL")` | `load` de todas las líneas |
| Modificar bloqueando | `readLockingAt(i)` / `readLockingMaster(campo)` | `readAt` y grabar a ciegas |
| Llamar a un proceso con parámetros | `VProcess` + `setVar` + `exec(modo)` | `runProcess` (no pasa variables) |
| Pedir datos al usuario | `VDataViewDialog` con un formulario | Varios `prompt` |
| Ficha a JSON | `reg.toJSON([ids])`, propiedad `.json` | Concatenar cadenas |
| JSON a fichas | `theRoot.registerFromJSON(...)` | Bucle de `setField` sin validar |
| Variable global | `theApp.globalVarToString("alias/VAR")` | `theApp.varGlobalToString` (no figura en la API) |
| Constante | `theApp.constant("alias/ID")` | Repetir el texto en el código |
| Asignar a un campo de fecha | Cadena `AAAA-MM-DD` | Formato local `dd/mm/aaaa` |
| Saber si estoy en web | `theApp.sysInfo().getPlatform() === VSysInfo.PlatformWASM` | `navigator.userAgent` |
| Esperar | `theApp.wait(ms)` | `setTimeout` (no figura en la documentación) |

Orígenes: [VRegister](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vregister), [VRegisterList](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vregisterlist), [VRoot](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vroot), [VApp](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vapp), [VProcess](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vprocess), [VDataViewDialog](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vdataviewdialog).

## 4. Errores típicos de una IA

- **Inventar métodos con nombre razonable.** No existen `reg.save()`, `reg.add()`, `lista.at(i)`, `lista.get(i)`, `lista.field()`, `lista.loadAll()`, `prepareNew()`, `loadTable()`, ni clases `Map`, `Table`, `Dictionary` o `Record` de Velneo (MCP). Aquí `Map` sería el de JavaScript, no una clase con datos de Velneo.
- **Copiar los ejemplos de la propia documentación sin mirar el índice.** Algunos usan nombres que no figuran en el índice de su clase; tienes la lista en [firmas-api.md](references/firmas-api.md).
- **Escribir `lista.length` o `lista[i]`.** Es `lista.size()` y `lista.readAt(i)`.
- **Leer el primer registro con `readAt(1)`.** Es `readAt(0)`.
- **Grabar una ficha con `addRegister()` después de haberla leído.** Leída se graba con `modifyRegister()`; nueva, con `addRegister()`.
- **Reutilizar el mismo VRegister en un bucle de altas.** Crea uno por alta, como hace vERP (vERP: procesos V3 e IMP_CSV).
- **Confundir `theRegister` con `theRegisterIn`.** `theRegister` es de fórmulas; en un proceso la ficha de entrada es `theRegisterIn` y la de salida `theRegisterOut` ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/objetos)).
- **Montar JSON a mano.** Usa `JSON.stringify`. Visto en vERP, no copiar: el log transaccional concatena comillas simples y etiquetas de sustitución, y el resultado no es JSON válido (vERP: proceso VTO_PAG_C_LOG_TRN).
- **Insertar datos del usuario en una fórmula con `calcFormulaVelneo`.** Unas comillas en el dato rompen la fórmula o la cambian. Pasa el valor por una variable local y cítala en la fórmula.
- **Ejecutar texto con `eval` o `new Function`.** Quien pueda escribir ese texto ejecuta lo que quiera con los permisos del proceso.
- **Usar `Math.random()` para claves, tokens o códigos únicos.** Es predecible y puede repetirse. Para lotes o identificadores, respáldalo con un índice de clave única.
- **Olvidar `var`, `let` o `const`.** Con `#include`, una global accidental pisa las de otro fichero.
- **Recurrir a comandos retirados.** El grupo "Script: crear intérprete / evaluar" ya no funciona ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/scripts-grupo-de-comandos)) y los comandos APIVEL están obsoletos en favor de VTableInfo ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/api)).

### Contradicciones conocidas de la documentación

- **Transacción con tablas en memoria.** VRoot dice que no se debe generar ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vroot)); VRegister y VRegisterList dicen que hace falta para que la escritura se refleje ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vregister), [doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vregisterlist)). Aplica lo segundo, que es más concreto y habla de estas funciones, y comprueba que el dato queda grabado.
- **Motor JavaScript.** La página de ejecución lo da por activo por defecto ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/ejecucion)); la de VMainWindow habla de activarlo con una clave beta para una función concreta ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vmainwindow)).

## 5. Lista de comprobación final

- [ ] ¿De verdad hacía falta JavaScript?
- [ ] Cada método aparece en `firmas-api.md` o en la página de su clase.
- [ ] Cada tabla, campo, índice, plural y variable existe en el proyecto; las referencias a objetos llevan alias.
- [ ] `importClass` de todas las clases usadas e `#include` al principio.
- [ ] Toda escritura tiene transacción, resultado comprobado y `rollbackTrans()` si falla.
- [ ] Solo se confirma o deshace la transacción abierta aquí; en triggers, ninguna.
- [ ] Las listas se comprueban con `load(...)` y `size()`.
- [ ] No se guarda una referencia de `readAt` o `loadPlurals` sin copiarla.
- [ ] Sin diálogos ni `theMainWindow` si puede correr en 3er o 4º plano.
- [ ] El resultado y el error vuelven en variables locales declaradas.
- [ ] Sin `eval`, sin fórmulas montadas con datos del usuario, sin secretos en el código.
