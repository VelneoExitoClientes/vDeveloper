---
name: velneo38-bp-datos
description: Criterio técnico para diseñar y tocar la base de datos de una solución Velneo 38 - tipos de tabla, campos (tipo alfa, disco o fórmula, contenido inicial), enlaces y plurales, índices, índices complejos, actualizaciones, triggers, tablas estáticas, de extensión y en memoria, variables globales, traspaso de campo y tablas de log. Úsala antes de crear o modificar cualquier tabla, campo, índice, enlace, actualización o trigger, y al decidir dónde se guarda o se calcula un dato. Está pensada para quien viene de SQL u otro ORM, donde muchas costumbres fallan en Velneo.
---

# Datos en Velneo 38

Marcas: **[LÍMITE]** la plataforma lo impone o falla. **[BP]** lo recomienda la documentación. **[vERP]** convención observada en vERP; síguela solo si el proyecto no tiene otra.

## Qué leer

- Crear tabla, elegir tipo de tabla o de campo, contenido inicial, renombrar un campo, variables globales: `references/tablas-y-campos.md`.
- Enlaces, plurales, índices, índices complejos, borrado e integridad: `references/indices-y-enlaces.md`.
- Totales, stock, saldos, código en eventos de tabla, transacciones: `references/actualizaciones-y-triggers.md`.
- Traducir un requisito a tablas, o copiar un patrón ya probado (cabecera/líneas, acumuladores, log): `references/modelado-y-patrones-verp.md`.
- La sintaxis de las fórmulas de campos, condiciones y resoluciones está en `velneo38-bp-formulas`; los comandos de proceso, en `velneo38-bp-procesos`; los identificadores, en `velneo38-bp-nomenclatura`.

## Reglas imprescindibles

1. **[LÍMITE] Decide bien el tipo de tabla: no se puede cambiar después.** Maestro para lo que tiene código propio; histórica solo si nunca será apuntada por otra tabla. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla))
2. **[LÍMITE] No renombres una tabla instanciada.** El identificador es el nombre del fichero en disco: con otro nombre se crea una tabla nueva y vacía. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla))
3. **[LÍMITE] No renombres un campo con datos sin crear un `Traspaso de campo`.** Sin él, el contenido no pasa al campo nuevo. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/traspaso-de-campo))
4. **[LÍMITE] Todo campo enlazado a maestro necesita un índice que empiece por él, de acepta repetidas y sin condición.** Es lo que crea el plural y permite propagar un cambio de ID. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/enlace))
5. **[BP] Un total, contador, stock o saldo se hace con una `Actualización`, no con código en triggers.** Defines solo el alta y el motor resuelve modificación, baja y cambio de condición. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-actualizaciones))
6. **[BP] Una sola actualización por enlace, con todos sus componentes dentro.** Varias actualizaciones escriben varias veces el mismo registro. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-actualizaciones))
7. **[LÍMITE] Los campos de la ficha solo se cambian en el trigger Anterior.** En el interno o el posterior no se graban, aunque en memoria parezca que sí. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger))
8. **[LÍMITE] `Set retorno proceso = NO` en un trigger anula esa operación, no la transacción.** Lo que ya escribiste en otras tablas se queda. Valida primero y no hagas operaciones de disco en el Anterior. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger))
9. **[LÍMITE] No toques desde un trigger un registro que ya modifica una actualización de la misma tabla.** ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger))
10. **[LÍMITE] Los triggers se ejecutan en el servidor.** Nada de mensajes, formularios ni preguntas. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger))
11. **[LÍMITE] El contenido inicial no es un `DEFAULT`.** Es una fórmula viva: al cambiar un campo del que depende, se vuelve a calcular y pisa lo que hubiera. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo))
12. **[LÍMITE] Un campo fórmula no se puede indexar ni provoca el recálculo de los contenidos iniciales que lo usan.** Si vas a buscar por él o encadenar cálculos, guárdalo en disco. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/indice))
13. **[LÍMITE] Condición y partes de un índice: solo campos en disco de la propia tabla.** Con campos de una enlazada, el índice no se entera de los cambios. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/indice))
14. **[BP] La longitud de un alfabético son bytes, y el tipo decide qué caracteres caben.** Correos y URL van en Alfa 256: el Alfa 128 no tiene `@` ni `_`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo)) ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/cuando-usar-cada-tipo-de-campo-alfa))
15. **[LÍMITE] No hay `ON DELETE CASCADE`.** La plataforma impide borrar un maestro con plurales; decide si lo prohíbes con un aviso o borras tú antes las líneas. ([doc](https://doc.velneo.com/velneo-vserver/funcionalidades/integridad-referencial))
16. **[LÍMITE] En altas desde proceso el sistema solo comprueba el ID duplicado, no el resto de claves únicas.** En los triggers Anterior de alta y de modificación usa `¿Ya existe en alguno de sus índices de clave única?` y cancela. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/campos-grupo-de-comandos))
17. **[BP] Una variable global en disco leída desde el cliente es un viaje al servidor en cada lectura.** Para configuración, usa una tabla de un registro. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-variables-globales))
18. **[LÍMITE] Una variable global en memoria del cliente no existe en el servidor.** Un trigger o un proceso en 3P lee la suya, no la del usuario. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-variables-globales))
19. **[LÍMITE] Un índice complejo recién creado está vacío en las instancias con datos.** Hay que regenerarlo. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/indice-complejo))

## Si necesitas X, usa Y y no Z

| Necesitas | Usa | No uses |
|---|---|---|
| Entidad con código (clientes, artículos) | Maestro numérico, ID autonumérico ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla)) | Histórica: nadie podrá apuntarla |
| Jerarquía por código (plan de cuentas) | Arbolada ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla)) | Campo padre y recursividad |
| Acumulado por combinación de claves | Histórica con índice único e `Indirecto real` ([doc](https://doc.velneo.com/velneo-vdevelop/analisis-de-bases-de-datos-para-aplicaciones-de-velneo/existencias-por-almacen-y-precios-por-cliente)) | Recorrer movimientos y sumar |
| Leer un precio por combinación de claves | `Indirecto virtual` ([doc](https://doc.velneo.com/velneo-vdevelop/analisis-de-bases-de-datos-para-aplicaciones-de-velneo/existencias-por-almacen-y-precios-por-cliente)) | Buscarlo con un proceso |
| Muchos a muchos | Tabla intermedia con dos enlaces ([doc](https://doc.velneo.com/velneo-vdevelop/analisis-de-bases-de-datos-para-aplicaciones-de-velneo/repartos-de-obras-de-teatro)) | Lista de códigos en un texto |
| Conjunto corto y fijo (estados, tipos) | Tabla estática ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla-estatica)) | Maestro en disco o literales sueltos |
| Total en la cabecera | Actualización `Acumulado` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/actualizacion)) | Trigger que relee las líneas |
| Último o primer registro de un plural | `Singular de plural` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/enlace)) | Cargar la lista y ordenarla |
| Registro anterior o siguiente | `Hermano contiguo` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/enlace)) | Restar 1 al ID |
| Buscar texto dentro de varios campos | Un índice de palabras o trozos con todos ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/indices-de-trozos-y-palabras)) | `LIKE` o recorrer y filtrar |
| Buscar por campos de una enlazada | Índice complejo ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/indice-complejo)) | Condicionar un índice normal |
| Nombre del maestro en las líneas | Leerlo por el enlace, `#ART.NAME` ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos)) | Copiarlo a un campo |
| Dato que debe quedar como estaba (precio, IVA) | Campo en disco con contenido inicial (vERP: TABLA VTA_PED_LIN_G) | Campo fórmula o leer el maestro |
| Valor calculado que se busca o acumula mucho | Campo en disco ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/base-de-datos-campos-formula-vs-campos-en-disco)) | Campo fórmula |
| Texto largo poco ocupado, JSON variable | Objeto texto ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-campos)) | Alfa 256 enorme en el registro |
| Ampliar una tabla heredada que no puedes tocar | Tabla de extensión ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/cuando-usar-tablas-de-extension)) | Extensión como costumbre |
| Datos temporales de un usuario | Tabla en memoria ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/tablas-en-memoria-vs-tablas-en-disco)) | Tabla en disco con campo usuario |

## Errores típicos de una IA

- **Añadir un índice por consulta, como en SQL.** Si existe `ART + EMP + ALM`, ya puedes buscar por `ART` y por `ART + EMP`: se usa la parte izquierda. Otro índice solo se justifica con una condición distinta. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-indices))
- **Declarar la clave foránea y dar por hecha la relación.** Sin índice no hay plural, y sin plural no hay líneas que cargar. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/plural))
- **Crear el plural a mano.** Es automático: no se crea, modifica ni borra. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/plural))
- **Recalcular el total en el trigger posterior de las líneas.** Duplica lo que hace la actualización y choca con la regla 9. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-actualizaciones))
- **Fiarse de la clave única como de un `UNIQUE` de SQL.** Un formulario la comprueba; un proceso, solo el ID (regla 16). ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/campos-grupo-de-comandos))
- **Escribir la "resta" de la baja.** El motor ya la hace; si la programas tú, restas dos veces. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/actualizacion))
- **Confiar en `Absoluto` cuando se borra.** La baja no recupera el valor anterior. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-actualizaciones))
- **Creer que en 3P el trigger Anterior a modificación solo salta si hay cambios.** Se dispara en todas las fichas recorridas en lectura/escritura. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger))
- **Usar `Disparar objeto` desde un trigger para cambiar la ficha.** El proceso recibe otra ficha; usa `Ejecutar proceso`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger))
- **Usar tipo Hora para guardar una duración.** Para acumular más de 24 h, usa un numérico con los segundos. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-campos))
- **Mostrar en pantalla un campo de enlace indirecto.** Su valor interno no es legible; muestra un campo del registro enlazado. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/enlace))
- **Cambiar el ID de un maestro y esperar que salten los triggers de las líneas.** Se propaga por el índice, sin triggers, actualizaciones ni contenidos iniciales. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo))
- **Guardar una tabla en memoria como caché para ir más rápido.** Sirven para aislar datos por usuario, no para acelerar. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/tablas-en-memoria-vs-tablas-en-disco))

## Contradicciones conocidas

- La doc prohíbe funciones de proceso en contenidos iniciales y campos fórmula ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo)), pero la página de buenas prácticas solo pide evitar las largas o complejas ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-campos)). vERP las usa en campos de auditoría (vERP: TABLA VTA_FAC_G). Criterio prudente: evítalas; si el proyecto ya las usa, solo cortas y sin escribir en disco.
- La doc dice que el plural se llama maestra + `_` + índice ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/plural)). En vERP es **tabla plural** + `_` + índice, por ejemplo `MOV_G_VTA_FAC` (vERP: TABLA ART_M). Comprueba el nombre en el proyecto.
- La doc pide no hacer operaciones de disco en el trigger Anterior ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger)); vERP crea ahí los acumuladores que faltan (vERP: TABLA MOV_G). Riesgo y criterio en `references/actualizaciones-y-triggers.md`.

## Comprobación final

- [ ] El tipo de tabla es definitivo y ninguna histórica tendrá que ser apuntada.
- [ ] Cada enlace a maestro tiene su índice de acepta repetidas, sin condición y con el campo en primer lugar.
- [ ] Los enlaces indirectos usan un índice de clave única y todas sus partes tendrán valor.
- [ ] No hay índices con la misma parte izquierda y la misma condición, ni índices de palabras o trozos sin uso.
- [ ] Ninguna parte ni condición de índice normal usa campos fórmula o de otra tabla.
- [ ] Las tablas con claves únicas que se rellenan por proceso comprueban la duplicidad en el trigger Anterior.
- [ ] Los totales van por actualización, una por enlace, y ningún trigger toca los mismos registros.
- [ ] Las actualizaciones `Absoluto` tienen resuelta la baja.
- [ ] Los triggers no tienen interfaz, no están vacíos y solo el Anterior modifica la ficha.
- [ ] Los contenidos iniciales no pisan datos que el usuario puede cambiar a mano, y no dependen de campos fórmula ni de variables globales.
- [ ] Los campos renombrados o nuevos con datos previos tienen `Traspaso de campo`.
- [ ] Los índices complejos nuevos tienen prevista su regeneración.
