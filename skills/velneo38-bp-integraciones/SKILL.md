---
name: velneo38-bp-integraciones
description: Criterio técnico para conectar aplicaciones Velneo 38 con el exterior, en los dos sentidos. Cubre cómo elegir entre API REST de instancia, API REST de administración, objeto Consumo servicio Web, XMLHttpRequest, vModApache, TCP, bases de datos externas y MCP; autenticación y dónde guardar secretos, JSON, timeouts, códigos de error y estados HTTP, plano de ejecución, ficheros en cliente, servidor y web, HTTPS, CORS, certificados y cómo exponer procesos con seguridad. Úsala siempre que haya que llamar a una API, publicar datos o procesos de Velneo, recibir un webhook, descargar o enviar ficheros por HTTP, usar tokens, OAuth o JWT, integrar un ERP, una tienda, un banco, la AEAT o un servicio de IA, o averiguar por qué falla una llamada, aunque el usuario no diga "integración".
---

# Integraciones en Velneo 38

Marcas: **[LÍMITE]** lo impone la plataforma. **[BP]** lo recomienda la documentación. **[CRITERIO]** norma general de seguridad de esta skill, no una frase de la doc de Velneo. **[vERP]** convención de vERP, solo si tu proyecto no tiene otra.

## 1. Cuándo usarla y qué leer

- Velneo **llama** a un servicio ajeno: lee [references/consumir-servicios.md](references/consumir-servicios.md).
- Un sistema ajeno **llama** a Velneo: lee [references/exponer-apis.md](references/exponer-apis.md).
- Solo hay que decidir la vía, o revisar algo hecho: basta con esta página.
- Firmas de VRegister, VProcess o ficheros: `velneo38-bp-javascript`. Planos y transacciones: `velneo38-bp-procesos`. API propia de vERP: `velneo38-bp-verp`.

## 2. Reglas imprescindibles

### Elegir

1. **[BP] Para dar acceso a datos, empieza por la API REST de instancia.** Es nueva en la 38: publica tablas, procesos y búsquedas sin programar, con permisos por campo y OpenAPI ([doc](https://doc.velneo.com/velneo-vserver/api-rest-en-vserver/api-rest-de-instancia)). Escribir un proceso que lea la petición y monte el JSON es rehacer lo que ya existe.
2. **[BP] No empieces nada nuevo sobre vModApache.** La documentación avisa de que quedará obsoleto y recomienda el servicio HTTPS de vServer ([doc](https://doc.velneo.com/velneo-verp/documentacion-del-apirest)). Lo que ya funciona allí puede seguir hasta que se migre.
3. **[BP] Para llamar fuera, usa el objeto Consumo servicio Web** si el flujo es petición y respuesta. Es nativo y visible en el proyecto ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/consumo-servicio-web)). XMLHttpRequest queda para lo que el objeto no cubra: envío `multipart`, cabeceras de respuesta sueltas, lógica compleja con JSON.
4. **[LÍMITE] La API REST de administración no da acceso a datos.** Sirve para usuarios, instancias y despliegue ([doc](https://doc.velneo.com/velneo-vserver/api-rest-en-vserver/api-rest-de-administracion)).

### Secretos

5. **[CRITERIO] Ninguna clave, token o contraseña en el código**, ni en un script, una fórmula, una constante, un objeto Consumo servicio Web o un comentario. Todo eso viaja con el proyecto: copias, versiones y cualquiera que lo abra en vDevelop. Tampoco en la URL, que acaba en los logs.
6. **La documentación revisada no ofrece un almacén de secretos para la aplicación.** Lo practicable es una tabla de configuración en disco, con el campo privado y formulario restringido, leída **en el servidor** justo antes de la llamada. El estilo privado impide que la API REST de instancia lo publique ([doc](https://doc.velneo.com/velneo-vserver/api-rest-en-vserver/api-rest-de-instancia)). No lo cifra: quien acceda a los datos lo lee.
7. **[CRITERIO] Guarda los secretos en campos de una tabla de configuración**, por empresa o general, y que el proceso los pase a variables locales del objeto. No los vuelques a variables globales al arrancar: quedan en la memoria de cada cliente.
8. **[CRITERIO] Que el secreto no salga por la puerta de atrás.** No lo metas en el mismo JSON que se envía, se muestra, se copia al portapapeles o se guarda en un log.

### Llamar

9. **[LÍMITE] Fija siempre el timeout.** Por defecto son **30 minutos**, tanto en el objeto ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/consumo-servicio-web)) como en XMLHttpRequest ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/xmlhttprequest)), y va en milisegundos. Sin fijarlo, un servicio caído deja la pantalla o la cola parada media hora. Visto en vERP, no copiar: servicios sin Timeout (vERP: consumos VERI_FACTU, IA_AUD, MJT_ENV_EML, TAR_ACT_CHG_DIV_SRV).
10. **[LÍMITE] Comprueba dos cosas distintas: error de red y estado HTTP.** Un corte da `errorCode` distinto de 0 y ningún estado útil; un rechazo del servidor da un estado 4xx o 5xx. Éxito es `errorCode` 0 **y** estado 2xx. Los ejemplos de la doc comparan solo con 200 ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/xmlhttprequest)): acepta también 201, 202 y 204 si el servicio los usa.
11. **[LÍMITE] Ejecuta las llamadas en el servidor (3er o 4º plano)** si hay secretos, si la aplicación corre en web o si la llamada es lenta. En web el navegador puede bloquearla por CORS, y la propia doc propone el 3er plano ([doc](https://doc.velneo.com/velneo/velneo-web/cors-para-llamadas-xmlhttprequest)). En 3º y 4º, con XMLHttpRequest asíncrono, es **obligatorio** `waitForRequestComplete()` ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/xmlhttprequest)).
12. **[CRITERIO] No llames a un servicio externo dentro de una transacción ni desde un trigger.** Mantienes registros bloqueados mientras esperas a un tercero, y si luego se deshace la transacción, la llamada ya está hecha. Graba primero, llama después, y anota el resultado en otra transacción (`velneo38-bp-procesos`).
13. **[CRITERIO] No desactives la validación del certificado.** Ni "Ignorar errores TLS/SSL" ni `XMLHttpRequest.VerifyNone`. Si el certificado falla, se arregla el certificado. En web, además, esa propiedad no tiene efecto ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/consumo-servicio-web)).

### Datos

14. **[LÍMITE] No montes JSON concatenando.** Una comilla o un salto de línea en un nombre lo rompe. En nativo usa `jsonAddToObject` y `jsonAddToArray` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-json)); en JavaScript, `JSON.stringify`. Visto en vERP, no copiar: concatenar y sustituir comillas (vERP: proceso IA_AUD).
15. **[LÍMITE] En JSON las fechas son texto y los números, double.** Fuerza tú el formato de la fecha, porque el automático depende de la configuración regional de la máquina ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-json)). Las claves salen en orden alfabético: no firmes ni compares el texto esperando el orden en que las añadiste.

### Publicar

16. **[LÍMITE] Permitir un proceso es confiar en todo lo que hace por dentro.** Corre con el usuario de la ruta y puede tocar tablas que el perfil no permite ([doc](https://doc.velneo.com/velneo-vserver/api-rest-en-vserver/api-rest-de-instancia)). Revísalo antes de marcar "Accesible web".
17. **[CRITERIO] No te fíes de nada que venga de fuera.** Valida tipo, longitud, rango y pertenencia: que el pedido 123 exista no significa que sea de quien lo pide. Recalcula precios y totales en el servidor.
18. **[BP] No publiques el puerto de vServer en internet sin proxy inverso delante** ([doc](https://doc.velneo.com/velneo-vserver/servicio-https)).

## 3. Si necesitas X, usa Y y no Z

| Necesito | Usa | No uses |
|---|---|---|
| Que otro sistema lea o grabe tablas | API REST de instancia | Un proceso web a medida |
| Publicar una operación de negocio | Proceso "Accesible web" + API REST de instancia | Dar escritura directa sobre varias tablas |
| Responder HTML o un formato propio | Ruta tipo App | API REST de instancia (solo JSON) |
| Desplegar, crear usuarios, CI/CD | API REST de administración | La de instancia |
| Conectar un asistente de IA al servidor | Ruta tipo MCP con el alcance mínimo | Dar alcance Administración "por si acaso" |
| Llamar a una API JSON | Objeto Consumo servicio Web en 3er plano | XMLHttpRequest en 1er plano |
| Subir un fichero `multipart/form-data` | XMLHttpRequest con FormData | Montar los separadores a mano |
| Descargar un fichero sin autenticación | `Get fichero de URL` | Script |
| Descargar con cabeceras | Consumo servicio Web con respuesta binaria y senda | Pasar el binario por una variable de texto |
| Leer una base de datos ajena | Comandos `BD:` o VSqlDatabase | Exportar e importar ficheros |
| Protocolo propio con una máquina | `Protocolo TCP`, fuera de web | TCP para algo que ya habla HTTP |
| Firmar o leer un JWT | `theApp.jwtEncode` / `theApp.jwtDecode` | Montarlo con base64 y hash |
| Leer un valor de un JSON en nativo | `jsonGetValue(json, "a>b[0]>c")` | Buscar texto con funciones de cadena |
| Avisar cuando algo cambie | Proceso en 4º plano tras grabar | Llamada dentro del trigger |

Orígenes: [API de instancia](https://doc.velneo.com/velneo-vserver/api-rest-en-vserver/api-rest-de-instancia), [de administración](https://doc.velneo.com/velneo-vserver/api-rest-en-vserver/api-rest-de-administracion), [MCP](https://doc.velneo.com/velneo-vserver/servidor-mcp), [rutas de vAdmin](https://doc.velneo.com/velneo-vadmin/web), [consumo](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/consumo-servicio-web), [XMLHttpRequest](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/xmlhttprequest), [Internet](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/comunicacion/internet), [BD externas](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/bases-de-datos-externas), [TCP](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/comunicacion/protocolo-tcp), [JSON](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-json), [VApp](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/vapp).

**Ojo al nombre**: hay tres API REST distintas. La de instancia y la de administración son de vServer; la de vERP forma parte de la plantilla y se configura dentro de la aplicación ([doc](https://doc.velneo.com/velneo-vserver/api-rest-en-vserver/api-rest-de-instancia)).

## 4. Dónde ocurre cada cosa

| Plano | Máquina que llama y que guarda el fichero |
|---|---|
| 1º y 2º | El cliente. En web, el navegador del usuario |
| 3º y 4º | El servidor |

- `C:\datos\x.pdf` es otro fichero según el plano. La carpeta necesita permiso para el usuario (1º y 2º) o para el servicio de vServer (3º y 4º) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/comunicacion/internet)).
- Un servicio TCP se inicia y se termina desde la misma máquina ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/comunicacion/protocolo-tcp)).
- En Velneo Web no están disponibles el protocolo TCP ni el puerto serie ([doc](https://doc.velneo.com/velneo/velneo-web/acceso-a-recuros-del-sistema)); tampoco la librería externa, y el acceso a ficheros del usuario tiene limitaciones ([doc](https://doc.velneo.com/velneo/notas-de-la-version)). Lleva ese trabajo al servidor.

## 5. Errores típicos de una IA

- Usar `fetch`, `axios` o `async/await`: no existen en el motor de Velneo.
- Olvidar `importClass("XMLHttpRequest")`: no falla, pero usas otra clase, sin `waitForRequestComplete` ni `errorCode` ([doc](https://doc.velneo.com/velneo-vdevelop/scripts/lenguajes/javascript/clases/xmlhttprequest)).
- Dar por buena la llamada porque no salió ningún mensaje. Sin comprobar `errorCode` y `status`, nadie se entera.
- Rellenar Body **y** añadir parámetros en el objeto: los parámetros desactivan Body ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/consumo-servicio-web)).
- Enviar JSON sin la cabecera `Content-Type`: con Body propio la pones tú ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/consumo-servicio-web)).
- Leer `RESPONSE_TEXT` como JSON sin mirar antes `STATUS`: los errores suelen venir en HTML.
- Consultar en bucle hasta que "termine" sin tope ni pausa. Pon máximo de intentos y espera. Visto en vERP, no copiar (vERP: proceso IA_AUD).
- Reintentar un POST que dio timeout. Quizá se procesó: usa clave de idempotencia o consulta antes. En la API de instancia, un 504 no detiene el proceso ([doc](https://doc.velneo.com/velneo-vserver/api-rest-en-vserver/api-rest-de-instancia)).
- Guardar `_dir` en el otro sistema. Puede cambiar; guarda la clave primaria ([doc](https://doc.velneo.com/velneo-vserver/api-rest-en-vserver/api-rest-de-instancia)).
- Mandar un campo mal escrito a la API de instancia y no mirar `fieldsIgnored`: responde 201 y el dato se pierde ([doc](https://doc.velneo.com/velneo-vserver/api-rest-en-vserver/api-rest-de-instancia)).
- Creer que el alta masiva es todo o nada: cada registro va por su cuenta ([doc](https://doc.velneo.com/velneo-vserver/api-rest-en-vserver/api-rest-de-instancia)).
- Devolver siempre 200 con el error en el cuerpo. El que llama cree que todo fue bien.
- Poner `Access-Control-Allow-Origin: *` por costumbre en algo que lleva credenciales.

## 6. Lista de comprobación final

- [ ] La vía elegida es la más sencilla de la tabla que cubre el caso.
- [ ] Ningún secreto en código, constantes, URL, JSON de datos, logs ni portapapeles.
- [ ] La llamada va en el servidor si hay secretos, web o lentitud.
- [ ] Timeout fijado, en milisegundos.
- [ ] Se comprueban error de red, estado HTTP y JSON válido, por separado, y el usuario o un log se entera.
- [ ] JSON generado con funciones; fechas y decimales con formato explícito.
- [ ] Ninguna llamada externa dentro de una transacción o un trigger.
- [ ] Los reintentos tienen tope y no duplican operaciones.
- [ ] TLS validado; ningún "ignorar errores".
- [ ] Al publicar: perfil restringido, solo los campos y verbos necesarios, CORS con orígenes concretos, límite de peticiones y proxy inverso.
- [ ] Los procesos publicados validan sus parámetros y a quién pertenece el dato.
