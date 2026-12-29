# Exponer datos y procesos de Velneo

Léelo cuando otro sistema, una web o un asistente de IA tenga que entrar en Velneo. Las reglas generales están en [SKILL.md](../SKILL.md).

## Índice

1. Qué ruta crear · 2. API REST de instancia · 3. Errores · 4. Diseñar un proceso publicable · 5. Perfil de seguridad · 6. CORS · 7. Procesos web y vModApache · 8. API de administración · 9. MCP · 10. API REST de vERP · 11. Infraestructura

## 1. Qué ruta crear

Se configuran en vAdmin, opción Web ([doc](https://doc.velneo.com/velneo-vadmin/web)).

| Tipo de ruta | Para | Requisito |
|---|---|---|
| Apirest instancia | Datos, procesos y búsquedas de una instancia | Licencia con servicio HTTPS |
| App | Procesos web que montan su propia respuesta | Licencia con servicio HTTPS |
| Apirest admin | Administrar el servidor | Velneo Cloud o licencia de suscripción |
| MCP | Asistentes de IA | Licencia con puestos de desarrollo |
| Health, Metrics | Monitorización | Licencia con servicio HTTPS |

Los cambios no se aplican hasta reiniciar el servidor HTTP desde vAdmin.

## 2. API REST de instancia

([doc](https://doc.velneo.com/velneo-vserver/api-rest-en-vserver/api-rest-de-instancia))

**Qué se publica lo deciden los objetos**: tablas, campos, índices y búsquedas no privados; procesos no privados **y con "Accesible web"**; las variables locales no privadas son los parámetros. Marca como privadas las variables internas del proceso: si no, el que llama puede rellenarlas y las recibe en la respuesta.

| Operación | Petición |
|---|---|
| Listar | `GET data/tables/{tabla}/records?limit=20&sort=-ALTA&fields=ID,NAME` |
| Filtrar | `filter[EDAD][gte]=18`. Operadores `eq ne gt gte lt lte between contains notContains empty notEmpty` |
| Leer | `GET data/tables/{tabla}/records/{code}`, o `?keyField=NIF` |
| Alta | `POST data/tables/{tabla}/records` con `{ "fields": { ... } }` |
| Alta masiva | `POST data/tables/{tabla}/records/bulk` con `{ "records": [ ... ] }` |
| Modificar | `PUT` o `PATCH .../records/{code}`. Cambia solo los campos enviados, **también con PUT** |
| Baja | `DELETE .../records/{code}` |
| Ejecutar proceso | `POST data/processes/{id}` con `{ "arguments": { ... } }` |
| Ejecutar búsqueda | `GET data/queries/{id}?VARIABLE=valor` |
| Especificación | `GET openapi.json` |

Lo que suele fallar:

- `limit` va de 1 a 500, 50 por defecto. Pagina mientras `hasMore` sea verdadero; no des por hecho que lo tienes todo.
- `{code}` numérico es el `_dir`, el número interno, **no tu ID**. Para tu clave usa `keyField` o una clave única. El `_dir` puede cambiar.
- `fieldsIgnored` trae los campos que no existen. Compruébalo en las pruebas y falla si no está vacío.
- El alta masiva admite 10.000 registros y no es transaccional: revisa `errors`, con el `index` de cada fallo. Para todo o nada, publica un proceso que haga el alta en una transacción.
- Los triggers se ejecutan y `record` devuelve cómo quedó la ficha: lee de ahí el autonumérico.
- Los argumentos del proceso van dentro de `arguments`, no sueltos. Si no, no llegan.
- La respuesta del proceso trae `variables`. Que `status` sea `success` solo dice que se ejecutó, no que el negocio fuera bien: devuelve tú una variable de resultado.
- **Dos formas de cuerpo en la doc**: una página muestra `{ "fields": {...} }` ([doc](https://doc.velneo.com/velneo-vserver/api-rest-en-vserver/api-rest-de-instancia)) y otra los campos sueltos ([doc](https://doc.velneo.com/velneo-vserver/api-rest-en-vserver)). Usa la primera, la de la página específica.
- Los objetos en binario viajan en base64, hasta 32 MB.

## 3. Errores que recibe quien llama

Formato *problem details*, con `status` y `detail` ([doc](https://doc.velneo.com/velneo-vserver/api-rest-en-vserver/api-rest-de-instancia)).

| Estado | Causa habitual |
|---|---|
| 400 | Parámetro u operador incorrecto, ningún campo existente, o un trigger ha rechazado el alta |
| 401 | Falta `Authorization: Bearer` o la credencial ha caducado |
| 403 | El perfil no permite el verbo o el campo (`forbiddenFields`), IP no autorizada o credencial de otra ruta |
| 404 | No existe la tabla o el registro, o no está publicado |
| 409 | Clave duplicada |
| 415 | Falta `Content-Type: application/json` |
| 503 | Instancia parada o pausada, ruta **sin ningún método de seguridad** o sin licencias libres |
| 504 | Tiempo máximo superado. **El proceso sigue** hasta terminar |

Para trabajos largos: publica un proceso que anote la petición, la mande a 4º plano y devuelva un número, y otro para consultar el estado.

## 4. Diseñar un proceso publicable

1. **Nómbralo por la operación** y publica una operación de negocio, no una puerta genérica del tipo "ejecuta lo que te mande".
2. **Variables de entrada y salida declaradas**; las internas, privadas.
3. **Valida al principio** y sal con un código si algo no cuadra: obligatorios, longitud, rango, que el registro exista y que pertenezca a quien llama.
4. **Transacción única**, y deshacer si falla cualquier paso (`velneo38-bp-procesos`).
5. **Idempotencia**: pide una referencia externa con índice de clave única. Si llega repetida, devuelve lo que ya se creó.
6. **Sin interfaz**: ni mensajes, ni formularios, ni `alert`. Corre en el servidor y nadie los ve.
7. **Devuelve un resultado explícito.** Por ejemplo `RES` (0 correcto), `MSG` legible y los datos creados. Sin rutas internas ni textos de error técnicos.

```
Set ( RES, 0 )
If ( len(REF_EXT) = 0 )
    Set ( RES, 1 )
    Set ( MSG, "Falta la referencia" )
    Finalizar proceso
If ( ( ( CAN < 0 ) | ( CAN = 0 ) ) | ( CAN > 9999 ) )
    Set ( RES, 2 )
    Set ( MSG, "Cantidad fuera de rango" )
    Finalizar proceso
```

**[CRITERIO] No ejecutes código recibido.** Ni `eval`, ni `new Function`, ni fórmulas construidas con parámetros.

**Lista blanca.** Si el proceso recibe el nombre de una tabla, un proceso o un campo, compáralo con una lista de permitidos antes de usarlo. Patrón correcto en vERP: rechaza el proceso si no está en la lista de seguridad de la clave (vERP: proceso V3).

## 5. Perfil de seguridad

([doc](https://doc.velneo.com/velneo-vadmin/web))

- **Un perfil por consumidor**, para poder revocarlo sin cortar a los demás. Admite dos API Keys: sirven para rotar sin parada (crear la segunda, cambiar el cliente, borrar la primera). Ponles caducidad.
- **Acceso restringido, no completo.** Marca tabla a tabla y campo a campo qué verbos se permiten, y qué procesos y búsquedas. DELETE casi nunca hace falta.
- **Usuario de la ruta** propio y con permisos mínimos: los procesos corren con él.
- **OAuth externo**: con JWKS verifica la firma en local. Rellena **Issuer** y **Audience**: si los dejas vacíos, no se validan. En modo introspección el Client Secret se guarda en claro.
- **IPs permitidas** en la ruta o en el perfil. Si las pones en los dos, han de cumplirse ambas. Detrás de un proxy, usa el tipo `X-Forwarded-For`; `127.0.0.1` no incluye `::1`.
- **Límite de peticiones** y **Tiempo máximo**: por defecto, sin límite. Fíjalos.
- **Nunca "Sin autenticación"** en una ruta con datos.

## 6. CORS

- CORS lo aplica el **navegador**. No protege la API de un programa, y entre servidores no interviene.
- En el servicio HTTPS se activa por perfil. Con **Orígenes CORS** vacío solo se admite el mismo origen ([doc](https://doc.velneo.com/velneo-vadmin/web)): escribe los dominios concretos.
- Una web pública no debe llevar la API Key en su JavaScript: cualquiera la lee. Pon un servidor intermedio.
- En sentido contrario, si la aplicación corre en Velneo Web y la llamada a un tercero falla por CORS, pásala a 3er plano ([doc](https://doc.velneo.com/velneo/velneo-web/cors-para-llamadas-xmlhttprequest)).

## 7. Procesos web y vModApache

Para mantener lo existente o migrarlo. Quedará obsoleto en futuras versiones ([doc](https://doc.velneo.com/velneo-verp/documentacion-del-apirest)).

- El proceso necesita **Accesible web**, o no se sirve ([doc](https://doc.velneo.com/velneo-vmodapache/nomenclatura-de-objetos-en-urls)).
- Los parámetros llegan a variables locales **alfabéticas** con el mismo identificador: conviértelos y valídalos ([doc](https://doc.velneo.com/velneo-vmodapache/nomenclatura-de-objetos-en-urls)).
- `VelneoMode SERVER` hace falta si los procesos usan la API de JavaScript ([doc](https://doc.velneo.com/velneo-vmodapache/instalacion-y-configuracion-vmodapache)).
- En un proceso **nativo** la petición se lee con variables locales especiales, alfabéticas, que declaras tú: ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/variable-local))

| Variable | Contiene |
|---|---|
| `REQUEST_INFO` | JSON con `uri`, `unparsedUri`, `pathInfo`, `method`, `body`, `headers`, `varsGET` |
| `REQUEST_INFO_BODY` | Cuerpo de la petición, si es texto |
| `REQUEST_INFO_BODY64` | El cuerpo en base64, si llega un binario |
| `REQUEST_INFO_VARSPOST` | JSON con las variables POST |
| `REQUEST_IP` | IP del cliente |
| `RESPONSE_STATUS` | La rellenas tú: `201`, `400`, `403`, `404`, `409`… Sin asignar, `200` |

JavaScript ([VRequest](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vrequest), [VResponse](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vresponse)):

| theRequest | theResponse |
|---|---|
| `method()`, `uri()`, `pathInfo()`, `unparsedUri()`, `ip()` | `setStatus(n)` |
| `header(nombre)`, `headerKeys()` | `setContentType(tipo)`, `setHeader(nombre, valor)` |
| `GET(clave)`, `GETkeys()` | `setBody(texto)` |
| `POST(clave)`, `POSTkeys()`: solo formularios `x-www-form-urlencoded` | `setRawBody(bytes)` |
| `body()`, `rawBody()`: aquí llega el JSON | |

```js
theResponse.setContentType("application/json; charset=utf-8");
var estado = 200;
var ret = {};
if (theRequest.method() !== "POST") {
    estado = 405; ret.error = "Usa POST";
} else {
    var ent = null;
    try { ent = JSON.parse(theRequest.body()); } catch (e) { ent = null; }
    if (!ent || typeof ent.ref !== "string" || ent.ref.length === 0 || ent.ref.length > 30) {
        estado = 400; ret.error = "Petición no válida";
    } else {
        // comprobar la credencial, hacer el trabajo y rellenar ret
    }
}
theResponse.setStatus(estado);
theResponse.setBody(JSON.stringify(ret));
```

- Devuelve el estado real. Visto en vERP, no copiar: por defecto responde 200 aunque haya error, y el código real es opcional por clave (vERP: proceso V3).
- Con un estado distinto de 200, Apache puede sustituir tu mensaje ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vresponse)).
- **Webhooks**: comprueba la firma del proveedor sobre el cuerpo **sin tocar** (`rawBody()`), guarda el aviso, responde 200 enseguida y procesa aparte. Trata los repetidos.
- Los campos objeto se piden por URL con tabla, índice y campo. La forma antigua sin identificador de campo ignora el estilo privado y está obsoleta ([doc](https://doc.velneo.com/velneo-vmodapache/nomenclatura-de-objetos-en-urls)).

## 8. API REST de administración

([doc](https://doc.velneo.com/velneo-vserver/api-rest-en-vserver/api-rest-de-administracion)) Usuarios, soluciones, instancias, tareas y servicio HTTPS. Para despliegue automatizado, no para datos.

- El virtual host nuevo trae `/api` con perfil público, limitada a operaciones de arranque. No desmarques "Solo operaciones de arranque" dejando ese perfil: abrirías la administración sin contraseña ([doc](https://doc.velneo.com/velneo-vadmin/web)).
- Un perfil con solo **GET** queda en lectura.

## 9. MCP

([doc](https://doc.velneo.com/velneo-vserver/servidor-mcp))

- Alcances: **Edición**, **Administración** y **Datos**. Marca los que hagan falta y ninguno más. "Acceso restringido" solo limita Datos: no recorta Edición ni Administración.
- La URL termina en barra: `https://servidor/mcp/`.
- No lo publiques sobre producción con Edición. Para experimentar, servidor de desarrollo.
- El MCP de vServer no es el MCP de vERP ([doc](https://doc.velneo.com/velneo-verp/mcp-de-verp)).

## 10. API REST de vERP

([doc](https://doc.velneo.com/velneo-verp/documentacion-del-apirest)) Forma parte de la plantilla. V1 está en retirada. V3 convive con la API nativa desde la 38 y se mantiene para quien ya la use. En una integración nueva, valora antes la API REST de instancia. Detalle en `velneo38-bp-verp`.

## 11. Infraestructura

([doc](https://doc.velneo.com/velneo-vserver/servicio-https))

- Proxy inverso delante, con el certificado y el filtrado. El servicio HTTPS solo habla **HTTP/1.1** y no comprime: el proxy puede hacerlo.
- Los cuerpos se gestionan en memoria: limita el tamaño (10 MiB por defecto) y no muevas ficheros enormes por aquí.
- Declara siempre `charset=utf-8`.
- El certificado debe ser *fullchain* ([doc](https://doc.velneo.com/velneo-vadmin/web)): sin los intermedios, el navegador puede funcionar y el programa que integra fallar.
- "Reservar licencia por sesión" consume una licencia por sesión; sin libres, 503 con `Retry-After` ([doc](https://doc.velneo.com/velneo-vadmin/web)).
