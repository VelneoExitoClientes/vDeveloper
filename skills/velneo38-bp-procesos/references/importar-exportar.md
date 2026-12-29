# Importar y exportar: JSON, CSV y ficheros de texto

Léela si el proceso lee o escribe datos en esos formatos. Esqueletos compuestos a partir de las reglas citadas, con identificadores ficticios. Firmas y trampas de parámetros en [comandos.md](comandos.md), apartados 5 y 12. Volúmenes grandes: receta de lotes en [recetas.md](recetas.md).

## 1. JSON

Exportar, origen lista:

```
Generar JSON desde lista ( ( "" + #ID:getID() ) + ( "," + #NAME:getID() ), JSON, OK, ERROR )
```

Importar:

```
Crear o modificar lista desde JSON ( JSON, Alta o modificación, ART_M@app_dat, REF, OK, ERROR )
    Set ( NUM, sysListSize )
If ( !OK )
    Set ( ERR, 1 )
    Set ( MSG, ERROR )
```

- El índice debe ser único y sus campos deben venir en el JSON. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/fichas))
- `Solo alta` ignora el ID recibido y puede sustituir a un tubo. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/listas))
- `ERROR` es un JSON con `velneo_errorCode` y `velneo_errorString`; no lo enseñes en bruto al usuario. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/fichas/enum-de-errores-de-json-csv))

## 2. CSV

```
Rem ( Exportar con punto decimal, para poder reimportar )
Generar fichero CSV desde lista ( SND, , 1, , ";", "K" )
```

```
Rem ( Importar. Atención al orden: tabla, índice, operación )
Crear o modificar lista desde CSV en disco ( SND, ART_M@app_dat, REF, Alta o modificación, PRM, RES )
    Libre
```

- `PRM` es un JSON con `id`, `fields`, `registerSeparator`, `fieldSeparator` y `numericFormat`. Si exportaste con `;`, hay que decirlo: el separador por defecto es la coma. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/listas))
- `RES` es un JSON: mira `velneo_errorCode` y `velneo_errorRegistersCount`, no `ok`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/listas))
- La senda es de la máquina donde corre el proceso. Un fichero del usuario se lee en 1º plano desde el cliente. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/sistema/comandos-de-sistema))

## 3. Ficheros de texto

Leer línea a línea:

```
Set ( OK_ABR, 0 )
Fichero: abrir ( fic, SND, Sólo lectura, OK_ABR, UTF-8 )
    Set ( OK_LIN, 1 )
    For ( I, 1, OK_LIN, 1 )
        Fichero: leer línea ( fic, LINEA, OK_LIN )
        If ( OK_LIN )
            Set ( REF, stringSection( LINEA, ";", 0, 0, 0 ) )
If ( !OK_ABR )
    Set ( ERR, 1 )
```

- La lectura va en el subproceso de abrir y el `For` se condiciona al ok de la lectura. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/sistema/ficheros))
- Separadores: `stringSection`; ancho fijo: `left`, `mid`, `right`. ([doc](https://doc.velneo.com/velneo-vtutor/tutores-de-procesos-y-manejadores-de-evento-avanzados/tutor-de-importacion-y-exportacion-de-ficheros-ascii))
- Escribir: compón todo el texto en una variable y usa una sola vez `Fichero: grabar fichero`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/sistema/ficheros))
- Formato de líneas propio: aquí. CSV o JSON estándar: los apartados 1 y 2.

## 4. Acercar el fichero al servidor

**[BP]** Una importación grande corre en 3º plano y lee un fichero que ya esté en el servidor. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/base-de-datos-optimizar-migraciones-de-datos))

| Situación | Cómo |
|---|---|
| Tienes acceso a la máquina | Copia directa a un directorio del servidor |
| Cloud | `SDV: subir fichero al servidor` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/comunicacion/sdv)) o SFTP |
| Entre equipos con programa propio | `Protocolo TCP: enviar fichero` y `Protocolo TCP: recibir fichero` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/comunicacion/protocolo-tcp)) |

- Para cargas de millones: borra los índices, también el ID, importa y regenera. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/base-de-datos-optimizar-migraciones-de-datos)) Solo en una carga inicial, sin usuarios y con copia de seguridad.
- `Modificar campo solamente` y `Calcula campos dependientes` calculan los contenidos iniciales una vez, al final. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/base-de-datos-optimizar-migraciones-de-datos))
