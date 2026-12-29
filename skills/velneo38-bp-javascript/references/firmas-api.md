# Firmas exactas de las clases más usadas

Léelo cuando vayas a escribir una llamada y no estés seguro del nombre, el orden de los parámetros o lo que devuelve. Los nombres distinguen mayúsculas y minúsculas. Lo que no esté aquí, búscalo en la [relación de clases](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases) antes de usarlo.

## Índice

1. Objetos globales · 2. VRegister · 3. VRegisterList · 4. VRoot · 5. VQuery, VFinder, VProcess, VDataViewDialog · 6. VApp · 7. VTableInfo · 8. Ficheros · 9. VByteArray · 10. Otras clases · 11. Nombres que no debes copiar

## 1. Objetos globales

([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/objetos))

| Objeto | Clase | Dónde existe |
|---|---|---|
| `theApp` | VApp | Siempre, también en fórmulas |
| `theRoot` | VRoot | Procesos y manejadores |
| `theRegisterIn` / `theRegisterOut` | VRegister | Origen / destino ficha |
| `theRegisterListIn` / `theRegisterListOut` | VRegisterList | Origen / destino lista |
| `theRegister` | VRegister (solo lectura) | Fórmulas JavaScript |
| `theMainWindow` | VMainWindow | Procesos de 1er plano, manejadores y QML |
| `theRequest` / `theResponse` | VRequest / VResponse | Procesos servidos por vModApache |

## 2. VRegister

([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vregister)) Se crea con `new VRegister(theRoot)`.

| Firma | Devuelve | Nota |
|---|---|---|
| `setTable(idRefTabla, contenidosIniciales)` | Boolean | Obligatorio antes de nada. Segundo parámetro `true` por defecto |
| `tableInfo()` | VTableInfo | |
| `fieldToString(id)`, `fieldToInt`, `fieldToDouble`, `fieldToBool`, `fieldToDate`, `fieldToDateTime`, `fieldToTime` | según tipo | `id` puede ser compuesto (`"CLT.NAME"`) o número de campo desde 0 |
| `oldFieldToString(id)` y equivalentes | según tipo | Valor antes del cambio. Solo ID simple. El de cadena no vale para campos objeto |
| `setField(id, valor)` | **void** | Solo ID simple o número. Fechas `AAAA-MM-DD`, tiempo `AAAA-MM-DDThh:mm:ss`, hora `hh:mm:ss` |
| `fieldToByteArray(id)`, `fieldToImage(id)` | VByteArray, VImage | Campos objeto |
| `setFieldByteArray(id, ba)`, `setFieldImage(id, img)` | void | Campos objeto |
| `exist()` | Boolean | `true` si la ficha está leída de disco |
| `isFieldEmpty(id)`, `isFieldModified(id)`, `isModified()` | Boolean | |
| `addRegister()`, `modifyRegister()`, `deleteRegister()` | Boolean | Necesitan transacción |
| `isOK()`, `errorNumber()`, `errorMessage()` | Boolean, Number, String | De la última operación de disco |
| `readRegister(idIndice, [partes], modo)` | Boolean | Modos abajo |
| `readFirstRegister(idIndice)`, `readLastRegister`, `readNextRegister`, `readPrevRegister` | Boolean | |
| `loadPlurals(idPlural)` | VRegisterList | Referencia interna: la siguiente llamada la destruye |
| `readMaster(idCampo)`, `readLockingMaster(idCampo)` | VRegister | El segundo, para modificarlo |
| `readRegisterExtension(idRef)`, `addRegisterExtension(idRef)` | VRegister | `null` si no existe |
| `deleteRegisterExtension(idRef)` | Boolean | |
| `copyFrom(registro)` | Boolean | Copia la ficha a un objeto propio |
| `runProcess(idRefProceso)` | Boolean | Sin variables. Para pasarlas, VProcess |
| `calcFormulaVelneo(formula)` | Variant | Fórmula nativa con la ficha como contexto |
| `toJSON([ids])` | Objeto `{ok, json, errors}` | `[]` significa todos los campos |
| `fromJSON(texto)` | Objeto `{ok, errors}` | Rellena la ficha; no graba |

**Modos de `readRegister`**: `VRegister.SearchThis`, `SearchNext`, `SearchPrev`, `SearchThisOrNext`, `SearchThisOrPrev`, `SearchFirst`, `SearchLast`. Los tres que incluyen "This" solo valen con índices de clave única.

**`errorNumber()`**: 0 sin error, 1 desconocido, 2 transacción desconocida, 3 alta, 4 baja, 5 modificación, 6 lectura, 7 lectura con bloqueo, 8 dir nulo, 9 índice fuera de rango, 10 registro no inicializado.

`fieldToTime` devuelve un objeto propio de Velneo, no un valor de JavaScript: para JSON o texto usa `fieldToString`.

## 3. VRegisterList

([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vregisterlist)) Se crea con `new VRegisterList(theRoot)`.

| Firma | Devuelve | Nota |
|---|---|---|
| `setTable(idRefTabla)` | void | |
| `load(idIndice, [partes])` | Boolean | `true` aunque no haya registros. `[]` carga todo |
| `size()` | Number | |
| `readAt(n)` | VRegister | Desde 0. Referencia interna que la siguiente llamada destruye |
| `readLockingAt(n)` | VRegister | Igual, con bloqueo, para modificar |
| `append(registro)` / `append(lista)` | void | |
| `remove(registro)` / `remove(lista)` / `removeAt(n)` | void | Quita de la lista, no borra de disco |
| `clear()`, `cross(lista)`, `invert()` | void | |
| `sort(id)` / `sort([ids])` | void | |
| `multiSplit(idCampo)` | Array de VRegisterList | Agrupa por valor |
| `loadMasters(idCampo)`, `loadPlurals(idPlural)` | VRegisterList | Se resuelven en 3er plano; en memoria, en primero |
| `runProcess(idRefProceso)` | Boolean | |
| `toJSON([ids])` | Objeto `{ok, json, errors}` | |
| `toCSV([ids], cabecera, sepRegistro, sepValor, formatoNumero)` | String | Formato `"L"` o `"C"` |
| `toCSVfile(fichero, [ids], cabecera, sepRegistro, sepValor, formatoNumero)` | | |

## 4. VRoot

([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vroot)) No se crea: es `theRoot`.

| Firma | Devuelve | Nota |
|---|---|---|
| `varToString(id)`, `varToInt`, `varToDouble`, `varToBool`, `varToDate`, `varToDateTime`, `varToTime` | según tipo | Variables locales del objeto |
| `setVar(id, valor)` | void | |
| `setVar(id, indice, valor)`, `varToString(id, indice)` | void, String | Variable local de tipo array. El índice va en medio al asignar |
| `existTrans()` | Boolean | |
| `beginTrans(titulo)` | Boolean | `false` si ya hay una |
| `commitTrans()`, `rollbackTrans()` | Boolean | Solo si la abriste tú |
| `executionLevel()` | Number | 1, 2, 3 o 4 |
| `inputType()`, `outputType()` | Number | `VObjectInfo.IONone`, `IORecord`, `IOList` |
| `objectInfo()` | VObjectInfo | Datos del objeto en ejecución |
| `dataView()` | | Vista de datos, en manejadores |
| `runProcess(idRefProceso)` | Boolean | |
| `initProgressBar()`, `setProgress(0-100)`, `setTitle(texto)`, `endProgressBar()` | void | |
| `clientEntertainer()` | void | Regla de los 10 minutos, abajo |
| `userName()`, `isAdministrator()`, `clientCachePath()` | String, Boolean, String | |
| `listPos()`, `listSize()` | Number | |
| `calcFormulaVelneo(formula)`, `verifyFormulaVelneo(formula)` | Variant, `{ok, error}` | |
| `registerFromJSON(json, tipo, idRefTabla, idIndice)` | `{ok, errors, register, registerList}` | Tipos `VRoot.ImportTypeCreateModify`, `ImportTypeOnlyCreate`, `ImportTypeOnlyModify`. Índice de clave única |

**[LÍMITE] Procesos largos en el servidor.** Si el cliente espera a un proceso de 3er plano y una operación pasa de 10 minutos sin dar señales, se desengancha. En bucles largos llama a `theRoot.clientEntertainer()` a intervalos de entre 1 y 10 minutos, no en cada vuelta ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vroot)).

## 5. Ejecutar otros objetos

Todas requieren `importClass`, salvo VDataViewDialog.

| Clase | Firmas |
|---|---|
| **VQuery** ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vquery)) | `new VQuery(theRoot)`, `setQuery("alias/ID")`, `setVar(id, valor)`, `exec()` → Boolean, `result()` → VRegisterList |
| **VFinder** ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vfinder)) | `new VFinder(theRoot)`, `setFinder("alias/ID")`, `exec()` → Boolean, `result()` → VRegister |
| **VProcess** ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vprocess)) | `new VProcess(theRoot)`, `setProcess("alias/ID")`, `setRegisterIn(reg)`, `setRegisterListIn(lista)`, `setVar(id, valor)`, `exec(modo, idRefCola)` → Boolean, `result()` → VRegister, VRegisterList o `null`, `varToString(id)` y equivalentes |
| **VDataViewDialog** ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vdataviewdialog)) | `new VDataViewDialog(theRoot)`, `setDataView(VObjectInfo.TypeForm, "alias/ID")`, `setRegister(reg)`, `setRegisterList(lista)`, `setVar(id, valor)`, `exec()` → Boolean, `varToString(id)` |

**Modos de `VProcess.exec`**

| Constante | Dónde corre | ¿Espera? |
|---|---|---|
| `VProcess.RunInThisThread` | Mismo hilo (por defecto) | Sí |
| `VProcess.RunInNewThread` | 2º plano. Único que usa la cola | No |
| `VProcess.RunInServer` | 3er plano | Sí |
| `VProcess.RunInServerAsync` | 4º plano | No |
| `VProcess.RunInServerAgent` | 5º plano. Solo desde un proceso en 4º | No |

Si no espera, no leas `result()` ni sus variables a continuación: todavía no hay nada.

## 6. VApp

([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vapp)) No se crea: es `theApp`.

| Para | Firma |
|---|---|
| Variables globales | `globalVarToString("alias/VAR")`, `globalVarToInt`, `globalVarToBool`, `globalVarToDouble`..., `setGlobalVar("alias/VAR", valor)` |
| Constantes | `constant("alias/ID")` |
| Ficheros | `existsFile(ruta)`, `copyFile`, `removeFile`, `renameFile` |
| Carpetas | `tempPath()`, `homePath()`, `clientCachePath()` |
| Entorno | `userName()`, `sysMachineName()`, `sysInfo()`, `executionComponent()` |
| Espera | `wait(ms)`; `processEvents()` solo en 1er plano |
| Aviso no bloqueante | `notify(...)`, solo con interfaz |
| Proyecto | `mainProjectInfo()`; en 4º plano devuelve el proyecto del proceso |
| JWT | `jwtEncode(objeto, clave, algoritmo)`, `jwtDecode(token, clave)` |

Peligrosas: `emptyTable` vacía una tabla sin transacción, así que no hay vuelta atrás.

## 7. VTableInfo

([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vtableinfo)) Se obtiene con `registro.tableInfo()` o `lista.tableInfo()`.

`id()`, `idRef()`, `name()`, `isInMemory()`, `type()`, `fieldCount()`, `fieldId(n)`, `fieldName(n)`, `fieldType(n)`, `fieldObjectType(n)`, `fieldDecimals(n)`, `findField(id)`, `indexCount()`, `indexId(n)`, `indexType(n)`, `findIndex(id)`, `pluralCount()`, `pluralId(n)`, `findPlural(id)`.

## 8. Ficheros

| Clase | Firmas |
|---|---|
| **VFile** ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vfile)) | `new VFile(ruta)`, `open(modo)` → Boolean, `readAll()` → VByteArray, `write(ba)`, `exists()`, `remove()`, `close()` |
| **VTextFile** ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vtextfile)) | `new VTextFile(ruta)`, `setCodec("UTF-8")`, `open(modo)` → Boolean, `readAll()` → String, `readLine()` → String, `atEnd()`, `write(texto)`, `close()` |
| **VDir** ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vdir)) | `new VDir()`, `cd(ruta)`, `mkpath(ruta)`, `load(...)`, `count()`, `entryAt(i)` → VFileInfo: `filePath()`, `fileName()`, `baseName()` (sin extensión) |

- Modos: `VFile.OpenModeReadOnly`, `VFile.OpenModeWriteOnly`, `VFile.OpenModeTruncate`, combinables con `|`. Las constantes son de VFile: con VTextFile importa las dos clases.
- **[LÍMITE]** Llama a `setCodec("UTF-8")` antes de escribir. Sin él se usa la codificación del sistema y las tildes dependen de la máquina ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vtextfile)).
- `VDir.rmpath` borra el árbol entero.
- La ruta es la de la máquina donde corre el script: el cliente en 1er y 2º plano, el servidor en 3º y 4º.

## 9. VByteArray

([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vbytearray)) 

| Firma | Devuelve |
|---|---|
| `new VByteArray()` | |
| `setText(texto)`, `clear()`, `setArrayBuffer(ab)` | void |
| `length` | Number. Es propiedad, sin paréntesis |
| `append(ba)`, `fromBase64(ba)`, `toBase64()`, `toHex()` | **VByteArray**, no String |
| `toUtf8String()`, `toLatin1String()` | String |
| `arrayBuffer()` | ArrayBuffer |

Para obtener el texto en base64 encadena `ba.toBase64().toLatin1String()`. Para descodificarlo, mete el texto en un VByteArray con `setText` y pásalo a `fromBase64`.

## 10. Otras clases

- **VSqlDatabase** ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vsqldatabase)): `configure`, `open`, `executeSQL`, `nextRegister`, `getColumn`, `getLastError`, `close`. `numRows` no es fiable en SELECT.
- **VSettings** ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vsettings)): `new VSettings(organizacion, rama)`, `value(clave, defecto)`, `setValue(clave, valor)`. En Windows escribe en el registro del usuario, así que no es sitio para secretos.
- **XMLHttpRequest, FormData, VRequest, VResponse**: `velneo38-bp-integraciones`.
- **[LÍMITE] En QML** no se puede usar `new` con las clases de Velneo ni hay VDataViewDialog, VDir, VFile, VImage, VQuery, VTextFile o VXmlWriter; XMLHttpRequest se llama `VXMLHttpRequest` ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases), [doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/xmlhttprequest)).

## 11. Nombres que no debes copiar

Aparecen en ejemplos de la documentación, pero no en el índice de funciones de su clase. Usa la columna derecha.

| Escrito en un ejemplo | Usa |
|---|---|
| `theRegisterListIn.sizeList()`, `lista.listSize()` | `size()` |
| `registro.modify()` | `modifyRegister()` |
| `theApp.varGlobalToString(...)` | `globalVarToString(...)` |
| `theMainWindow.setWindowTitle(...)` | `setTitle(...)` |
| `toJson`, `registerFromJson` | `toJSON`, `registerFromJSON` |
| `currentDate()` como si fuera de JavaScript | `new Date()`, o `calcFormulaVelneo("currentDate()")` |
| `lista.readAt(1)` como primera ficha | `readAt(0)` |
| `theRoot.setVar(RETORNO, ...)` | `theRoot.setVar("RETORNO", ...)` |
| `setVarLocal` en el texto de VDataViewDialog | `setVar` |

Páginas afectadas: [VRegister](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vregister), [VRegisterList](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vregisterlist), [VRoot](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vroot), [VApp, ejemplos](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vapp/vapp-ejemplos), [VDataViewDialog](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vdataviewdialog).

`deleteRegisterWhithoutDeupdating()` sí existe y se escribe así, con la errata incluida. Borra sin deshacer las actualizaciones, de modo que descuadra acumulados: no la uses salvo reparación de datos.
