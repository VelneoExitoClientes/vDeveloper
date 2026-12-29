# Recetas completas de JavaScript

Léelo cuando vayas a escribir un script entero. Sustituye alias, tablas, campos e índices por los reales y comprueba que existen: los de aquí (`miapp_dat`, `CLT_M`, `NAME`...) son de ejemplo. Firmas en [firmas-api.md](firmas-api.md).

Convención de todas las recetas: el proceso declara las variables locales `OK` (booleano) y `ERR` (alfabético), y el llamador las lee. Así el fallo no se queda en un panel que nadie mira ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript)).

## Índice

1. Alta con transacción · 2. Leer por clave y modificar · 3. Alta de cabecera y líneas · 4. Recorrer una lista y modificar · 5. Baja · 6. Búsqueda con parámetros · 7. Llamar a un proceso · 8. Formulario de petición de datos · 9. Agrupar y acumular · 10. JSON a fichas y al revés · 11. Escribir un fichero · 12. Leer un CSV · 13. Recorrer campos sin conocerlos · 14. Fórmula JavaScript

## 1. Alta con transacción

```js
// Entrada: NOM, NIF. Salida: ID_ALT, OK, ERR
var nuevaTrans = false;
var ok = false;
var err = "";

if (!theRoot.existTrans()) {
    nuevaTrans = theRoot.beginTrans("Alta de cliente");
}

if (theRoot.existTrans()) {
    var clt = new VRegister(theRoot);
    clt.setTable("miapp_dat/CLT_M");      // aplica los contenidos iniciales
    clt.setField("NAME", theRoot.varToString("NOM"));
    clt.setField("NIF", theRoot.varToString("NIF"));
    ok = clt.addRegister();
    if (ok) {
        theRoot.setVar("ID_ALT", clt.fieldToInt("ID"));
    } else {
        err = clt.errorNumber() + " - " + clt.errorMessage();
    }
    if (nuevaTrans) {
        if (ok) { ok = theRoot.commitTrans(); } else { theRoot.rollbackTrans(); }
    }
} else {
    err = "No se ha podido abrir la transacción";
}

theRoot.setVar("OK", ok);
theRoot.setVar("ERR", err);
```

Los campos se asignan entre `setTable` y `addRegister`. Si la transacción era del llamador, el script informa y es él quien decide deshacer ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vroot)). Visto en vERP, no copiar: `commitTrans()` o `rollbackTrans()` también cuando la transacción ya existía (vERP: proceso V3); eso cierra el trabajo de otro.

## 2. Leer por clave única y modificar

```js
var clt = new VRegister(theRoot);
clt.setTable("miapp_dat/CLT_M");
if (clt.readRegister("ID", [theRoot.varToInt("ID_CLT")], VRegister.SearchThis)) {
    clt.setField("NAME", theRoot.varToString("NOM"));
    ok = clt.modifyRegister();            // dentro de la transacción de la receta 1
    if (!ok) { err = clt.errorMessage(); }
} else {
    err = "No existe el cliente";
}
```

El primer parámetro es el ID del **índice**, no el del campo, aunque a menudo se llamen igual. El array lleva un valor por parte del índice y en su orden ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vregister)). Índice de dos partes: `readRegister("TAB_CLV", [tabla, clave], VRegister.SearchThis)` (vERP: proceso VTO_PAG_C_LOG_TRN).

## 3. Cabecera y líneas en la misma transacción

```js
var lineas = JSON.parse(theRoot.varToString("JSN_LIN"));  // [{ "art": 5, "can": 2 }, ...]

var ped = new VRegister(theRoot);
ped.setTable("miapp_dat/PED_G");
ped.setField("CLT", theRoot.varToInt("ID_CLT"));
ok = ped.addRegister();
if (!ok) { err = ped.errorMessage(); }

for (var i = 0; ok && i < lineas.length; i++) {
    var lin = new VRegister(theRoot);     // uno nuevo por línea
    lin.setTable("miapp_dat/PED_LIN_G");
    lin.setField("PED", ped.fieldToInt("ID"));
    lin.setField("ART", lineas[i].art);
    lin.setField("CAN", lineas[i].can);
    ok = lin.addRegister();
    if (!ok) { err = "Línea " + (i + 1) + ": " + lin.errorMessage(); }
}
// aquí el cierre de transacción de la receta 1
```

Enlaza la línea con el código de la cabecera después de darla de alta. No calcules totales aquí si la tabla ya los lleva por actualizaciones: se sumarían dos veces (`velneo38-bp-datos`).

## 4. Recorrer una lista y modificar

```js
var lista = new VRegisterList(theRoot);
lista.setTable("miapp_dat/TAR_M");
if (!lista.load("EST", ["P"])) {
    err = "Error al cargar la lista";
} else {
    ok = true;
    for (var i = 0; ok && i < lista.size(); i++) {
        var tar = lista.readLockingAt(i); // para modificar; para leer, readAt(i)
        if (tar) {
            tar.setField("EST", "C");
            ok = tar.modifyRegister();
            if (!ok) { err = tar.errorMessage(); }
        } else {
            ok = false;
            err = "Registro bloqueado o borrado";
        }
    }
}
```

`load` da `true` con cero registros, y `tar` deja de ser válido en la vuelta siguiente ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vregisterlist)). Si vas a comparar dos registros, copia el primero:

```js
var anterior = new VRegister(theRoot);
anterior.setTable("miapp_dat/TAR_M");
anterior.copyFrom(lista.readAt(0));
```

En listas muy grandes, una transacción única bloquea a los demás: trocea (`velneo38-bp-rendimiento`).

## 5. Baja

```js
if (clt.readRegister("ID", [theRoot.varToInt("ID_CLT")], VRegister.SearchThis)) {
    ok = clt.deleteRegister();
    if (!ok) { err = clt.errorMessage(); } // p. ej. tiene registros plurales
}
```

`lista.remove(registro)` y `lista.removeAt(n)` solo lo quitan de la lista en memoria ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vregisterlist)).

## 6. Búsqueda con parámetros

```js
importClass("VQuery");

var bus = new VQuery(theRoot);
bus.setQuery("miapp_dat/CLT_BUS");
bus.setVar("NOM", theRoot.varToString("NOM"));  // variables locales de la búsqueda
if (bus.exec()) {
    var res = bus.result();
    for (var i = 0; i < res.size(); i++) {
        var reg = res.readAt(i);
        // ...
    }
} else {
    err = "La búsqueda no se ha ejecutado";
}
```

([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vquery)) Si el proceso tiene salida lista, devuelve el resultado con `theRegisterListOut.append(res)`.

## 7. Llamar a otro proceso

```js
importClass("VProcess");

var pro = new VProcess(theRoot);
pro.setProcess("miapp_dat/CAL_RIE");
pro.setRegisterIn(theRegisterIn);          // solo si su origen es ficha
pro.setVar("FCH", "2026-12-31");
if (pro.exec(VProcess.RunInServer)) {      // espera al resultado
    theRoot.setVar("RIE", pro.varToDouble("RIE"));
} else {
    err = "No se ha ejecutado CAL_RIE";
}
```

([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vprocess)) Con entrada lista es `setRegisterListIn(lista)`. Los modos que no esperan (`RunInNewThread`, `RunInServerAsync`, `RunInServerAgent`) no permiten leer resultados a continuación. Ejemplo real corto: vERP, proceso FAC_EMI_C_EXT_SII (que no comprueba el retorno de `exec`; tú sí).

Las variables globales en memoria del cliente no viajan al servidor: pásalas con `setVar` ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/arquitectura/las-variables-globales)).

## 8. Pedir datos con un formulario

```js
// Solo con interfaz: 1er plano o manejador de evento
var dlg = new VDataViewDialog(theRoot);
dlg.setDataView(VObjectInfo.TypeForm, "miapp_app/PED_FCH");
dlg.setVar("FCH_DSD", "2026-01-01");
if (dlg.exec()) {                          // true si el usuario acepta
    var desde = dlg.varToString("FCH_DSD");
}
```

([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vdataviewdialog)) Para editar una ficha, `dlg.setRegister(reg)`; tras aceptar, `reg` queda actualizado.

## 9. Agrupar y acumular

```js
var porCliente = {};
for (var i = 0; i < theRegisterListIn.size(); i++) {
    var reg = theRegisterListIn.readAt(i);
    var clt = reg.fieldToInt("CLT");
    porCliente[clt] = (porCliente[clt] || 0) + reg.fieldToDouble("IMP");
}
for (var clave in porCliente) {
    var total = Math.round(porCliente[clave] * 100) / 100;
    // ...
}
```

Una sola pasada con un objeto `{}` en vez de una carga por cliente (MCP: `howtoObjects`, tarea `processesJS`).

## 10. JSON

```js
// Ficha a JSON
var r = theRegisterIn.toJSON(["ID", "NAME"]);   // [] = todos los campos
if (r.ok) { theRoot.setVar("JSN", r.json); }

// Lista a JSON: igual, con lista.toJSON([...])

// JSON a fichas: crea o modifica según el índice de clave única
var res = theRoot.registerFromJSON(theRoot.varToString("JSN"),
    VRoot.ImportTypeCreateModify, "miapp_dat/CLT_M", "ID");
if (!res.ok) { err = JSON.stringify(res.errors); }
```

([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vregister), [doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vroot)) Protege siempre la lectura de JSON ajeno:

```js
var datos = null;
try { datos = JSON.parse(texto); } catch (e) { err = "JSON no válido: " + e; }
```

Pide solo los campos que necesitas. `[]` incluye también los que no deberían salir.

## 11. Escribir un fichero de texto

```js
importClass("VFile");
importClass("VTextFile");

var f = new VTextFile(theRoot.varToString("SENDA"));
f.setCodec("UTF-8");                       // antes de escribir
if (f.open(VFile.OpenModeWriteOnly | VFile.OpenModeTruncate)) {
    f.write("Código;Nombre\r\n");
    f.close();
    ok = true;
} else {
    err = "No se puede escribir el fichero";
}
```

([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vtextfile)) Sin `OpenModeTruncate` pueden quedar restos del contenido anterior.

## 12. Leer un CSV

```js
importClass("VFile");
importClass("VTextFile");

var info = new VRegister(theRoot);
info.setTable("miapp_dat/CLT_M");
var tab = info.tableInfo();

var f = new VTextFile(theRoot.varToString("SENDA"));
f.setCodec("UTF-8");
if (f.open(VFile.OpenModeReadOnly)) {
    ok = true;
    var campos = f.readLine().trim().split(";");
    for (var c = 0; ok && c < campos.length; c++) {
        if (tab.fieldId(tab.findField(campos[c])) !== campos[c]) { ok = false; err = "Campo inexistente: " + campos[c]; }
    }
    var n = 1;
    while (ok && !f.atEnd()) {
        n++;
        var linea = f.readLine().trim();
        if (linea === "") { continue; }
        var val = linea.split(";");
        var reg = new VRegister(theRoot);
        reg.setTable("miapp_dat/CLT_M");
        for (var k = 0; k < campos.length && k < val.length; k++) { reg.setField(campos[k], val[k]); }
        ok = reg.addRegister();
        if (!ok) { err = "Línea " + n + ": " + reg.errorMessage(); }
    }
    f.close();
} else {
    err = "No se puede leer el fichero";
}
// aquí el cierre de transacción de la receta 1
```

Basada en vERP, proceso IMP_CSV, con lo que le falta: validar los campos, comprobar cada alta y poder deshacer. `split` no entiende valores entrecomillados que contengan el separador; para eso usa `theRoot.registerFromCSVFile(...)` y comprueba antes sus parámetros ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vroot)). La doc no dice qué devuelve `findField` si el campo no existe ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vtableinfo)); por eso se compara el ID de vuelta. `trim()` se come también el separador final si es un tabulador.

## 13. Recorrer campos sin conocerlos

```js
var tab = theRegisterIn.tableInfo();
var cambios = {};
for (var i = 0; i < tab.fieldCount(); i++) {
    if (theRegisterIn.isFieldModified(i)) {
        var id = tab.fieldId(i);
        cambios[id] = { antes: theRegisterIn.oldFieldToString(i), ahora: theRegisterIn.fieldToString(i) };
    }
}
theRoot.setVar("JSN", JSON.stringify(cambios));
```

([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vtableinfo)) `oldFieldToString` no sirve con campos objeto: sáltalos ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vregister)). Patrón de vERP para el registro de cambios (vERP: proceso VTO_PAG_C_LOG_TRN), aquí con `JSON.stringify`.

## 14. Fórmula JavaScript

```js
/*JAVASCRIPT*/ theRegister.fieldToString("NAME").toUpperCase()
```

En una fórmula solo hay `theRegister`, en lectura, y `theApp`; no hay `#include` ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript)). Así aparece marcada en las propiedades de los objetos (vERP: función GET_ONE_AUTH_URL). Si se puede escribir en nativo, hazlo en nativo: evitas arrancar el motor ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-campos)).
