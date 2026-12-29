# Consumir servicios ajenos desde Velneo

Léelo cuando Velneo tenga que llamar a una API, descargar o subir ficheros, o conectar con otra base de datos. Las reglas de secretos, timeout y plano están en [SKILL.md](../SKILL.md).

## Índice

1. Objeto Consumo servicio Web · 2. Proceso nativo completo · 3. XMLHttpRequest · 4. JSON en nativo · 5. Tokens y OAuth · 6. Certificados y TLS · 7. HTTP/2 · 8. Ficheros · 9. Códigos de error · 10. Bases de datos externas · 11. TCP · 12. Aislar y registrar

## 1. Objeto Consumo servicio Web

([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/consumo-servicio-web))

| Propiedad | Qué poner |
|---|---|
| Url, Método | Son **fórmulas**: un literal va entre comillas, `"POST"` |
| Body | Fórmula o variable local con el cuerpo. Se ignora si hay parámetros |
| Timeout | Milisegundos. Sin valor, 30 minutos |
| Asíncrono | Vacío o falso: espera la respuesta. Verdadero: la recoge "Proceso respuesta completa" o "parcial", que han de ser nativos |
| Es respuesta binaria, Senda para guardar respuesta binaria | Para descargas |
| Certificado cliente, Contraseña certificado cliente | Contenido del certificado o su senda, uno de los dos |

**Parámetros o Body, no ambos.** Con GET los parámetros se añaden a la URL; con POST se envían como `application/x-www-form-urlencoded`. Para JSON o XML: sin parámetros, Body propio y cabecera `Content-Type` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/consumo-servicio-web)).

**Variables que rellena Velneo**

| Variable | Contenido |
|---|---|
| `ERROR` | Número de error de red. 0 es correcto. El texto de la doc habla de "mensaje", pero llega el número |
| `STATUS` | Estado HTTP |
| `STATUS_TEXT` | Texto del estado |
| `RESPONSE_TEXT` | Cuerpo de la respuesta |
| `RESPONSE_INFO` | Toda la información de la respuesta en JSON |
| `RESPONSE_64`, `REQUEST_BODY`, `REQUEST_BODY64` | Solo si las declaras tú |

**[vERP] Patrón del objeto**: variables locales para todo lo que cambia (`URL`, `METODO`, `BODY`, `AUT`) y propiedades que solo citan esas variables; así un objeto sirve para todas las operaciones del mismo proveedor (vERP: consumo IA_AUD). Las URL base van en constantes. Declara `ERROR` y `STATUS` como numéricas para compararlas sin comillas (vERP: consumo MJT_ENV_EML). Añade Timeout, que a esos objetos les falta.

## 2. Proceso nativo completo

Proceso que se ejecuta en 3er plano. Variables locales: `TOK`, `BODY`, `RES` (alfabéticas), `ERR_RED`, `STA` (numéricas), `OK` (booleana), `MSG` y `REF` (alfabéticas), `IMP` (numérica). El objeto `API_PRV` tiene Url `URL`, Método `METODO`, Body `BODY`, Timeout `20000` y cabeceras `Content-Type` y `Authorization` (esta con valor `AUT`).

```
Set ( OK, 0 )
Leer registro ( CFG_W@miapp_dat, ID, Igual (resuelvo todas las partes), 1, , )
    Set ( TOK, #API_TOK )
Set ( BODY, jsonAddToObject("{}", "referencia", REF, "string") )
Set ( BODY, jsonAddToObject(BODY, "importe", IMP, "number") )
Crear manejador de objeto ( WS, Consumo servicio Web API_PRV@miapp_app )
Set variable local del objeto ( WS, URL, ~URL_BASE@miapp_app + "/pagos" )
Set variable local del objeto ( WS, METODO, "POST" )
Set variable local del objeto ( WS, AUT, "Bearer " + TOK )
Set variable local del objeto ( WS, BODY, BODY )
Disparar objeto ( WS, No aplicable, )
Get variable local de objeto ( WS, ERROR, ERR_RED )
Get variable local de objeto ( WS, STATUS, STA )
Get variable local de objeto ( WS, RESPONSE_TEXT, RES )
If ( ERR_RED ! 0 )
    Set ( MSG, "Sin conexión con el proveedor. Error " + numberToString(ERR_RED, "f", 0) )
Else
    If ( (STA < 200) | (STA > 299) )
        Set ( MSG, "El proveedor ha rechazado la petición. Estado " + numberToString(STA, "f", 0) )
    Else
        If ( jsonIsValid(RES) )
            Set ( OK, 1 )
        Else
            Set ( MSG, "Respuesta no válida del proveedor" )
```

- El objeto se dispara en la máquina donde ya corre el proceso: lanza el proceso en 3er plano y la llamada saldrá del servidor. "No aplicable" es lo que usa vERP con estos objetos (vERP: proceso VTA_FAC_G_ENV_VFT).
- El Timeout, la URL y las cabeceras son propiedades del objeto, no parámetros del comando.
- **[LÍMITE] Un manejador, un objeto.** No repitas el nombre del manejador para otro objeto en el mismo proceso: el sistema no sabe a cuál te refieres ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/objeto-grupo-de-comandos)). Visto en vERP, no copiar: crear `csw_ia_aud` varias veces en un proceso (vERP: proceso IA_AUD).
- **[LÍMITE]** Un proceso en 3er plano con una instrucción de más de 10 minutos (otra página dice 2; ver `velneo38-bp-procesos`) se desengancha de quien lo llamó ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/objeto-grupo-de-comandos)). Otra razón para el timeout.
- Patrón más corto y real: vERP, proceso VTA_FAC_G_ENV_VFT, que devuelve respuesta, estado y error a su llamador.

## 3. XMLHttpRequest

([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/xmlhttprequest))

```js
importClass("XMLHttpRequest");

function llamar(metodo, url, token, datos) {
    var xhr = new XMLHttpRequest();
    xhr.open(metodo, url, true);
    xhr.timeout = 20000;                                   // milisegundos
    xhr.setRequestHeader("Accept", "application/json");
    if (token !== "") { xhr.setRequestHeader("Authorization", "Bearer " + token); }
    if (datos !== null) {
        xhr.setRequestHeader("Content-Type", "application/json; charset=utf-8");
        xhr.send(JSON.stringify(datos));
    } else {
        xhr.send();
    }
    xhr.waitForRequestComplete();                          // obligatorio en 3er y 4º plano

    var r = { ok: false, estado: xhr.status, datos: null, error: "" };
    if (xhr.errorCode !== 0) {
        r.error = "Error de red " + xhr.errorCode;
    } else if (xhr.status < 200 || xhr.status > 299) {
        r.error = "HTTP " + xhr.status + ": " + String(xhr.responseText).substring(0, 500);
    } else if (xhr.status === 204 || xhr.responseText === "") {
        r.ok = true;
    } else {
        try { r.datos = JSON.parse(xhr.responseText); r.ok = true; }
        catch (e) { r.error = "Respuesta que no es JSON"; }
    }
    return r;
}

var res = llamar("POST", theRoot.varToString("URL"), theRoot.varToString("TOK"),
                 { referencia: theRoot.varToString("REF") });
theRoot.setVar("OK", res.ok);
theRoot.setVar("ERR", res.error);
if (res.ok && res.datos) { theRoot.setVar("ID_EXT", String(res.datos.id)); }
```

- `setRequestHeader` va después de `open` y antes de `send`. Si repites una cabecera, los valores **se mezclan**, no se sustituyen.
- `send` admite texto (UTF-8), VByteArray o FormData.
- `responseType` a `"arraybuffer"` deja un VByteArray en `response`: úsalo con binarios. `responseText` los estropea.
- Alternativa solo en primer plano: `while (xhr.readyState != 4) { xhr.processEvents(); }`, que mantiene viva la interfaz.
- Basic: `"Basic " + ba.toBase64().toLatin1String()`, donde `ba` es un VByteArray con `usuario:clave`. `toBase64()` devuelve un VByteArray, no un texto.
- Subir un fichero:

  ```js
  importClass("XMLHttpRequest");
  importClass("FormData");
  importClass("VFile");
  var form = new FormData();
  form.append("tipo", "factura");
  form.append("fichero", new VFile(theRoot.varToString("SENDA")));
  xhr.send(form);
  ```

  ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/formdata))
- El comando `Ejecutar script (filescript)` no admite `new XMLHttpRequest` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/ejecucion)): usa un proceso JavaScript.

## 4. JSON en nativo

([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-json))

| Para | Función |
|---|---|
| Leer | `jsonGetValue(json, clave, [caseSensitive])`. Anida con `>`: `"facturas[0]>cliente"` |
| Comprobar | `jsonIsValid(json)`, `jsonIsArray(json)`, `jsonIsObject(json)`, `jsonKeyExists(json, clave)` |
| Arrays | `jsonGetArrayLength(json)`, `jsonGetArrayItem(json, posicion)` desde 0, `jsonFindArrayItem(json, valor, [posicion])` |
| Construir | `jsonAddToObject(json, clave, valor, [tipo])`, `jsonAddToArray(json, valor, [tipo])` |
| Borrar | `jsonDeleteKey(json, clave)`, `jsonDeleteArrayItem(json, posicion)` |
| Otros | `jsonGetKeys(json)`, `jsonFormat(json, formato)` |

- Indica siempre el tipo (`"string"`, `"number"`, `"bool"`, `"array"`, `"object"`, `"null"`). Los ejemplos de la doc usan también `"text"`, que no figura en su lista de tipos: evítalo.
- Clave que falta y clave vacía no son lo mismo: distínguelas con `jsonKeyExists`.
- El tercer parámetro de `jsonGetValue` es distinguir mayúsculas, no el tipo. Visto en vERP, no copiar: pasarle `"object"` (vERP: proceso IA_AUD).
- Muchas lecturas del mismo JSON grande van mejor en un proceso JavaScript con un solo `JSON.parse`.

## 5. Tokens y OAuth

- **[vERP]** Un objeto de configuración por proveedor con identificador de cliente, secreto, token de acceso y de refresco.
- **[CRITERIO]** Guarda también cuándo caduca el token y renuévalo antes; no esperes al 401. Si llega un 401, renueva una vez y repite una vez, no en bucle.
- **[CRITERIO]** En OAuth por navegador, genera un `state` imprevisible y compruébalo al volver.
- Codifica cada valor que metas en una URL (`encodeURIComponent` en JavaScript).
- **JWT**: `theApp.jwtEncode(objeto, clave, algoritmo)` y `theApp.jwtDecode(token, clave)` ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vapp)). Al decodificar comprueba **las tres cosas**: `isValid`, que no haya caducado (`hasExpired`) y que `alg` sea el algoritmo que esperas. `payload` llega como texto: haz `JSON.parse`. Devolver el resultado sin comprobar obliga a que lo haga cada llamador.

## 6. Certificados y TLS

- Objeto Consumo servicio Web: certificado en formato **p12**. La senda no funciona en macOS; usa allí el contenido ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/consumo-servicio-web)).
- XMLHttpRequest: `setClientCertificate(certificado, clave, [contraseña])` con contenido **PEM** ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/xmlhttprequest)). Son formatos distintos: el mismo fichero no vale para las dos vías.
- **[CRITERIO]** El certificado y su clave se leen de la configuración y se pasan como variables; nunca van escritos en el objeto.
- Clave privada fuera del cliente: ejecuta en 3er plano.

## 7. HTTP/2

HTTP/2 es el protocolo por defecto. Si un servicio antiguo falla sin explicación, puede ser eso. Además la documentación describe la vulnerabilidad CVE-2024-39936 y recomienda desactivarlo con servidores no conocidos, mediante la clave beta que indica la página ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/xmlhttprequest)). La clave se activa por máquina: en el cliente para 1er plano y en el servidor para 3º y 4º.

## 8. Ficheros

- `Get fichero de URL ( url, senda, OK )` descarga sin cabeceras propias. Comprueba `OK` y que la carpeta exista y tenga permisos ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/comunicacion/internet)).
- Con autenticación: objeto con "Es respuesta binaria" y senda de destino. Sin senda, la respuesta llega en base64 ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/consumo-servicio-web)).
- Un 404 también puede guardarse como fichero: mira el estado antes de dar el fichero por bueno.
- No uses como senda un nombre recibido del exterior; genera tú el nombre y guarda el original en un campo.

## 9. Códigos de error

`ERROR` y `errorCode` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/consumo-servicio-web/codigos-de-error-de-consumo-servicio-web)):

| Código | Significado | Qué hacer |
|---|---|---|
| 0 | Correcto | Mirar el estado HTTP |
| 1, 2 | Rechazada, cerrada por el servidor | Reintentar más tarde |
| 3 | Host no encontrado | Revisar URL o DNS |
| 4 | Timeout | No repetir un POST sin comprobar |
| 5 | Cancelada con `abort()` o `close()` | Revisar quién la cancela |
| 6 | Fallo SSL | Revisar certificado y fecha del equipo |
| 7 | Error de red | Reintentar más tarde |
| 201, 202, 203, 204 | Acceso denegado, operación no permitida, no encontrado, credenciales incorrectas | No reintentar: corregir |
| 301, 302 | Protocolo desconocido u operación no válida | Revisar el `https://` de la URL |
| 99, 299, 399 | Desconocido de red, de contenido, de protocolo | Registrar y revisar |

Con 401, 403, 404 o 422 no reintentes. Con 429 o 503 espera, respetando `Retry-After` si viene ([estados HTTP](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/consumo-servicio-web/codigos-de-estados-http)).

## 10. Bases de datos externas

([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/bases-de-datos-externas))

- Comandos `BD: crear manejador`, `BD: conectar`, `BD: SQL`, `BD: recorrer lista`. **Todo en el mismo proceso**: el manejador no se comparte entre hilos.
- Drivers de 64 bits instalados en la máquina que ejecuta: en 3er plano, el servidor.
- En JavaScript, `VSqlDatabase` ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vsqldatabase)). Comprueba `executeSQL` y `getLastError`; no te fíes de `numRows` en un SELECT.
- No concatenes en el SQL valores escritos por el usuario: valida antes tipo y formato, y convierte los numéricos a número.

## 11. TCP

([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/comunicacion/protocolo-tcp)) Solo para protocolos propios (básculas, autómatas). El servicio vive en la máquina que ejecuta el proceso que lo inicia, y hay que terminarlo desde el mismo sitio. No hay cifrado ni autenticación propios en los comandos: úsalo en red de confianza. En Velneo Web no está disponible ([doc](https://doc.velneo.com/velneo/velneo-web/acceso-a-recuros-del-sistema)).

## 12. Aislar y registrar

- **[vERP]** Un proceso por operación del proveedor, con variables de entrada y salida, y el código común en un fichero que se incluye con `#include` (vERP: procesos FIR_SIG_CRE_SIG, G_DRI_LNK, GOO_CLO_GET_ACC_TOK). El resto de la aplicación no sabe de URL ni de cabeceras.
- **[CRITERIO]** Registra fecha, operación, estado, duración y referencia. Nunca la cabecera `Authorization`, y recorta los cuerpos con datos personales.
- **[CRITERIO]** Para envíos que no se pueden perder: tabla de pendientes con estado e intentos, y un proceso programado que los envía. Así la caída del proveedor no bloquea al usuario.
