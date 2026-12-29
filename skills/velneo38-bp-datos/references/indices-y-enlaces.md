# Índices, enlaces y plurales

## Índice

1. Enlaces. 2. Plurales e integridad. 3. Tipos de índice. 4. Partes y condición. 5. Cuántos índices. 6. Texto. 7. Índices complejos. 8. Lo visto en vERP.

## 1. Enlaces

| Enlace | Qué resuelve | En disco | Admite actualizaciones |
|---|---|---|---|
| Maestro | Campo que guarda el ID de otra tabla | Sí | Sí |
| Estática | Campo que guarda el ítem | Sí | No aplica |
| Indirecto real | Registro localizado por un índice único | Sí | Sí |
| Indirecto virtual | Igual, calculado al leer | No | **No** |
| Singular de plural por posición | La ficha n de un plural | No | Sin confirmar |
| Singular de plural por índice | Primera, última, igual o cercana en un índice | No | Sin confirmar |
| Hermano contiguo | Anterior o siguiente en un índice | No | Sin confirmar |

([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/enlace)) ([doc](https://doc.velneo.com/velneo-vdevelop/analisis-de-bases-de-datos-para-aplicaciones-de-velneo/existencias-por-almacen-y-precios-por-cliente))

La ficha de la actualización dice que el campo enlazado puede ser de cualquier tipo ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/actualizacion)), y la del enlace, que un indirecto virtual no dispara actualizaciones ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/enlace)). Si vas a actualizar, usa maestro o indirecto real.

### Maestro

- **[LÍMITE] Crea a la vez el índice de acepta repetidas sin condición, con el campo en primer lugar.** Desde el esquema o el selector de maestro se crea solo; si añades o copias el campo a mano, no ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-indices)). Sin él no hay plural y un cambio de ID del maestro no llega a esta tabla. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/enlace))
- Si necesitas uno condicionado (solo pendientes), añádelo aparte y conserva el otro. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/enlace)) vERP lo hace así con el almacén y sus pendientes. (vERP: TABLA VTA_PED_LIN_G)

### Indirectos

- **[LÍMITE] El índice de la tabla enlazada debe ser de clave única.** Con repetidas no hay un registro que elegir. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/enlace))
- **[LÍMITE] Si una sola parte queda vacía, no hay enlace.** ([doc](https://doc.velneo.com/velneo-vdevelop/analisis-de-bases-de-datos-para-aplicaciones-de-velneo/existencias-por-almacen-y-precios-por-cliente))
- **[BP] Resuelve cada parte con campos de la propia ficha, no de una enlazada.** ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/enlace)) El ejemplo oficial de existencias toma el almacén del albarán ([doc](https://doc.velneo.com/velneo-vdevelop/analisis-de-bases-de-datos-para-aplicaciones-de-velneo/existencias-por-almacen-y-precios-por-cliente)): es una contradicción de la doc. Lo prudente es copiar el dato a la línea con contenido inicial y resolver con él.

```
EXS  Indirecto real a EXS_G por el índice único ALM_ART_EMP
     Resolución:  #ALM   #ART   #EMP      (los tres son campos de la línea)
```
(vERP: TABLA MOV_G)

- **Virtual si solo lees; real si actualizas o quieres conservar a qué registro apuntabas.** ([doc](https://doc.velneo.com/velneo-vdevelop/analisis-de-bases-de-datos-para-aplicaciones-de-velneo/existencias-por-almacen-y-precios-por-cliente))
- **[LÍMITE] No indexes ni muestres el campo indirecto:** guarda un valor interno ilegible. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/enlace))
- **[BP] Cuidado con los punteros virtuales en rejillas y en condiciones de activo o visible:** se piden al servidor cada vez. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo))

### Singular de plural

- **Por posición:** `1` es la primera ficha y `sysListSize`, la última. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/enlace)) vERP numera líneas con él: `#VTA_FAC.MOV_ULT.VTA_FAC_NUM_LIN + 1`. (vERP: TABLA MOV_G)
- **Por índice:** modos Igual, Igual o mayor, Igual o menor, Mayor, Menor, Primero y Último. El enlace pide un índice de clave única. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/enlace))
- **"El último hasta..."**: `Igual o menor` y un valor tope en la parte variable. En vERP se resuelve con `999999999999` o `"23:59:59"`. El tope debe ser mayor que cualquier valor real. (vERP: TABLA EMP_M)
- Sirve para "último pedido del cliente" sin guardar nada ni preocuparse de las bajas. ([doc](https://doc.velneo.com/velneo-vdevelop/analisis-de-bases-de-datos-para-aplicaciones-de-velneo/ultimos-pedidos-de-un-proveedor))

### Hermano contiguo

- Pide un índice de clave única y el número de `Partes comunes` que no pueden cambiar. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/enlace))
- Ejemplo: movimiento anterior del mismo artículo, empresa y almacén, con el índice `ART_EMP_ALM` y 3 partes comunes. Con 2, saltaría a otro almacén. (vERP: TABLA MOV_G)

## 2. Plurales e integridad

- **[LÍMITE] No se crean a mano.** Hay uno por cada índice de la otra tabla cuya primera parte sea el campo enlazado. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/plural))
- Cada plural hereda el orden y la condición de su índice: elige el que ya venga ordenado y filtrado como necesitas. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/plural)) ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/indices-condicionados-vs-busquedas-complejas))
- **[LÍMITE] Un maestro con plurales no se borra.** ([doc](https://doc.velneo.com/velneo-vserver/funcionalidades/integridad-referencial))
- Para borrar en cascada hay que programarlo antes de la baja. vERP lo hace en el trigger Anterior a baja de facturas y asientos, borrando líneas y soltando punteros con `Modificar campo`. (vERP: TABLA VTA_FAC_G) (vERP: TABLA ASI_C) Ojo: si después anulas la baja, lo borrado no vuelve. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger)) Valida todo antes de borrar nada.
- vERP combina esto con una baja lógica (`OFF`, `OFF_USR`, `OFF_TIM`) en maestros que ya tienen historia. (vERP: TABLA ART_M)

## 3. Tipos de índice

| Tipo | Úsalo para |
|---|---|
| Clave única | Unicidad real y también orden estable |
| Acepta repetidas | Enlaces a maestro |
| Palabras | Buscar por palabras completas o por su inicio |
| Trozos | Buscar por fragmentos dentro de la palabra |
| Múltiples claves | Varios campos del mismo tipo que se buscan como uno |

([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/indice))

- **[BP] Para ordenar, usa clave única con el ID como última parte**, por ejemplo `ART + FCH + ID`. Orden garantizado y más rápido que con repetidas, que añade 4 bytes por entrada. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-indices)) (vERP: TABLA MOV_G)
- **[LÍMITE] La clave única no se comprueba igual en todas partes.** Un formulario revisa todos los índices únicos; un alta desde proceso, solo el ID. Comprueba tú el resto en los triggers Anterior de alta y de modificación: ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/campos-grupo-de-comandos))

```
¿Ya existe en alguno de sus índices de clave única? ( EXISTE, INDICES )
If ( EXISTE )
    Set retorno proceso = NO
    Finalizar proceso
```

- La página de integridad referencial afirma que Velneo evita por sí solo cualquier duplicado en un índice único ([doc](https://doc.velneo.com/velneo-vserver/funcionalidades/integridad-referencial)). Contradice lo anterior; la comprobación explícita vale en los dos casos.
- **Únicos opcionales** (código de barras, usuario web): condición que excluya los vacíos, como `!isEmpty(#USR_WEB)`. Sin ella, el segundo vacío choca con el primero. (vERP: TABLA ENT_M) (vERP: TABLA ART_M)
- **Múltiples claves:** los campos deben tener el mismo tipo y longitud, y los vacíos no se indexan. Caso típico: autor 1 a 4 de un libro. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/indice)) ([doc](https://doc.velneo.com/velneo-vdevelop/analisis-de-bases-de-datos-para-aplicaciones-de-velneo/libros-y-autores))

## 4. Partes y condición

- Cada parte puede ser campo completo, porción de campo o fórmula. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/indice))
- **[LÍMITE] No indexes campos fórmula ni de tablas enlazadas.** Para eso está el índice complejo. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/indice))
- **[LÍMITE] La condición solo admite campos de la propia tabla.** Si depende de `#CLT.OFF`, el índice no se rehace cuando cambia el cliente. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/indice))
- **[BP] No concatenes varios campos en una parte fórmula:** pon varias partes. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/indice))
- **[BP] Para ordenar por nombre basta una porción** convertida a Alfa 40 o Alfa 64: 12 bytes en Alfa 40 son 18 caracteres. Índice más pequeño y sin distinguir tildes ni mayúsculas. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-indices)) (vERP: TABLA ENT_M)
- **[LÍMITE] Al convertir una porción, la longitud debe ser múltiplo del bloque del tipo final:** 7 en Alfa 128, 3 en Alfa 64, 2 en Alfa 40. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/indice))
- **[BP] Porción en los alfabéticos de más de 50 caracteres**, salvo que la clave deba ser única. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-indices))
- **[LÍMITE] Un índice de acepta repetidas no pasa de 4.084 bytes.** ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/indice))

### Condicionado

- **[BP] Bueno para un subconjunto pequeño que se lee mucho** (pendientes, activos). Indexar cuesta hasta un 30 % más, pero la lectura es directa. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/indices-condicionados-vs-busquedas-complejas))
- **[BP] Malo para usos anuales o para crear uno por cada estado.** Mejor el campo estado como primera parte. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-indices))

```
Mal:  PDT con #EST = "P",  SRV con #EST = "S",  CNC con #EST = "C" ...
Bien: EST_FCH con partes EST + FCH + ID
```

## 5. Cuántos índices

- **[BP] Aprovecha la parte izquierda.** `ART + EMP + ALM` sirve para `ART` y `ART + EMP`. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-indices))
- **Pero comprueba la regla del maestro:** si `ART` es un enlace, uno de los que empiezan por él debe ser de acepta repetidas y sin condición. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/enlace))
- **[BP] Más de 200 índices en una tabla indica que hay que replantearla.** ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos))
- **[BP] Borra los de palabras y trozos que añade el asistente si nadie los usa.** Son los más caros de mantener. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-indices))
- **[BP] Nómbralos por sus partes** (`ART_EMP_ALM`) y mantenlos en orden alfabético. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-indices))

## 6. Texto

- **[BP] Un solo índice con todos los campos por los que se busca**, no uno por campo. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/indices-de-trozos-y-palabras))
- **[BP] Los trozos son los más costosos; con muchos registros, prefiere palabras:** "Amortiguador" genera 1 entrada por palabras y 10 por trozos. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/indices-de-trozos-y-palabras))
- **[LÍMITE] Los trozos exigen al menos 3 caracteres** y convierten a Alfa 40, así que la puntuación no cuenta. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/indice))
- **[BP] Cuidado al indexar objetos texto:** su longitud es libre, el índice puede ser gigantesco y las altas se vuelven lentas. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-indices))
- **[LÍMITE] Las palabras se indexan por sus 9 primeros caracteres.** No distingue finales de palabras largas. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/indice))
- **Lista negra** en los índices de palabras: excluye términos sin valor, como «de» o «S.L.». ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/indice))

## 7. Índices complejos

Indexan datos de varias tablas, por ejemplo facturas por nombre, teléfono o CIF del proveedor.

- **Tabla asociada:** la más baja, la que tiene los registros que cambian. **Tabla para búsquedas:** la que devuelve el índice. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/indice-complejo))
- Si son distintas, `Resolución dir` indica el campo puntero que lleva de una a otra. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/indice-complejo))
- **[LÍMITE] Solo tablas en disco y sin submaestras.** ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/indice-complejo))
- **[LÍMITE] Cada puntero usado necesita su índice no condicionado en su tabla:** así se localizan las fichas afectadas cuando cambia el maestro. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/indice-complejo))
- **[LÍMITE] No se genera al instalarlo sobre datos existentes.** Regenéralo con vDataClient o, desde código, con `regenComplexIndex(szIdRefIdxComplejo, bProgressDialog)` de la API. Inclúyelo en la instalación: si no, la búsqueda no devuelve los registros antiguos. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/indice-complejo))
- Se usa con `Cargar lista de índice complejo` o en una búsqueda. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/indice-complejo))
- Se puede crear sobre tablas heredadas sin tocarlas. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/indice-complejo))

| En vERP | Configuración |
|---|---|
| `COM_FAC_PRV_NOM` | Asociada y búsquedas `COM_FAC_G`; trozos de `#PRV.NAME`, `#PRV.TLF`, `#PRV.CIF`, `#NUM_FAC_PRV` y `#OBS` (vERP: ÍNDICE COMPLEJO COM_FAC_PRV_NOM) |
| `ENT_CTT_M` | Asociada `CTT_M`, búsquedas `ENT_M`, `Resolución dir` `#ENT`, palabras de `#VAL` (vERP: ÍNDICE COMPLEJO ENT_CTT_M) |

## 8. Visto en vERP, no copiar

- Un juego completo de índices (ID, nombre, palabras, trozos) condicionado por cada rol: más de 60 en una tabla. La doc lo acepta con pocos tipos ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos)), pero cada uno encarece todas las altas; crea solo los que se usen. (vERP: TABLA ENT_M) (vERP: TABLA PGC_C)
- Índices que repiten la parte izquierda de otro, como `ALM` junto a `ALM_EMP`. (vERP: TABLA EXS_G)
- Índice sobre un booleano condicionado por ese mismo booleano: todas las entradas valen lo mismo. (vERP: TABLA ART_M)
- Acepta repetidas con el ID al final: ya es único por definición, así que debería ser clave única. (vERP: TABLA ASI_C)
- Clave única sobre una referencia sin excluir las vacías. (vERP: TABLA ART_M)
