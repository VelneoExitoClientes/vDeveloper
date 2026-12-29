# Tablas, campos y variables globales

## Índice

1. Tipos de tabla. 2. Reglas de diseño. 3. Tipos de campo. 4. Campo en disco o fórmula. 5. Contenido inicial. 6. Objetos. 7. Cambios sobre tablas con datos. 8. Variables globales.

## 1. Tipos de tabla

| Tipo | Cuándo | Lo que no puedes hacer |
|---|---|---|
| Maestro numérico | Caso general. ID numérico de 1 a 4 bytes (255 / 65.535 / 16,7 millones / 4.294 millones) y NAME ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla)) | Quedarte corto de bytes en el ID |
| Maestro arbolado | Jerarquías por código (cuentas, familias). ID alfabético; cada carácter abre una rama ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla)) ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos)) | ID autonumérico |
| Submaestro | Numeración propia dentro de cada maestro ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla)) | Usarlo en índices complejos o extenderlo ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/indice-complejo)) |
| Histórica | Registros sin código propio: movimientos, estadísticas, tabla intermedia ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla)) | Que otra tabla la enlace como maestra: no tiene ID ni NAME |
| Maestro de extensión | Añadir campos 1 a 1 a un maestro que no puedes tocar ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/cuando-usar-tablas-de-extension)) | Extender algo que no sea maestro numérico ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla)) |
| Estática | Lista fija que decide el programador ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla-estatica)) | Que el usuario añada ítems |

- **[LÍMITE] El tipo no se cambia una vez creada la tabla.** Equivocarse obliga a crear otra y migrar. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla))
- **[LÍMITE] ID y NAME son identificadores reservados.** No los uses para otra cosa en una histórica. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla))
- **[LÍMITE] No uses como identificador de tabla nombres reservados de Windows** (`CON`, `PRN`, `AUX`, `NUL`, `COM1`, `LPT1`...). El identificador es un nombre de fichero. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla))
- **Autonumérico:** pon el contenido inicial de ID en `Siguiente al último`. `Ninguno` obliga a dar el valor en ejecución y `Contador en variable` exige mantener tú una variable global. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo))
- **Arbolada: haz el ID lo más corto que permita la jerarquía.** Va dentro de cada índice y cada plural que la apunta. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla))
- **Histórica o maestra:** si dudas, maestra. La histórica encaja en acumulados con clave de varios campos a los que se llega por enlace indirecto. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos))
- **Submaestra: solo si la línea no existe sin su cabecera**, con código numérico y un solo nivel. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos)) Piénsalo dos veces si va a tener plurales. Apuntar a ella exige dos campos, maestro y submaestro, y todos los índices arrastran los dos. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos)) En vERP se ve el coste: `AUX_C` cuelga de `PGC_C` y los índices de los apuntes llevan PGC + AUX (vERP: TABLA APU_C).

### Estáticas

- **[LÍMITE] El identificador de cada ítem es un solo carácter:** dígito, letra de la A a la Z (con Ñ y Ç) o `_`. Son unos 39 ítems; los 256 que cita la ficha de tabla no se alcanzan con esos caracteres. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla-estatica))
- **[LÍMITE] Los ítems se definen en edición y el usuario no puede cambiarlos.** Si necesita añadir valores o campos propios, es un maestro. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla-estatica))
- Permite un dibujo por ítem, útil para mostrar estados en rejillas. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla-estatica))
- Compara con el identificador del ítem: `#EST = "P"`. En vERP los regímenes de IVA son ítems de una estática y las condiciones comparan `#REG_IVA_VTA = "G"`. (vERP: TABLA ESTÁTICA REG_IVA_M)

### Extensión

- **[BP] Úsala solo si no hay alternativa:** personalizar una solución heredada sin tocarla, o separar un bloque de campos pesado que usan pocos registros. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/cuando-usar-tablas-de-extension))
- El coste es real: por cada índice del padre se genera un índice complejo en la extensión. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla))
- Desde el padre se accede por el puntero `EXTENSION_<ID de la extensión>`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla))
- **[LÍMITE] Una tabla no puede tener dos extensiones con el mismo identificador**, aunque estén en proyectos distintos. Ponle un nombre propio de tu solución. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla))
- **[LÍMITE] Padre y extensión, los dos en disco o los dos en memoria.** ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla))
- **[BP] Como partición de una tabla grande**, compensa con cientos de miles de registros, menos del 20 % usando esos campos y un registro que crecería mucho (de 400 a 3.000 bytes, por ejemplo). ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos))
- **La ficha de extensión no se crea sola.** Dala de alta después del maestro y bórrala antes; si queda, el maestro no se puede borrar. ([doc](https://doc.velneo.com/velneo-vtutor/tutores-de-objetos-avanzados/tutor-de-tablas-de-extension-y-extensiones-de-ficha))
- Visto en vERP: la extensión de artículos está en una carpeta de objetos obsoletos. No la tomes como modelo. (vERP: TABLA ART_M_EXT)

### Memoria

- Son locales a quien las usa (cada vClient, o el vServer en 3P) y se pierden al cerrar. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/tablas-en-memoria-vs-tablas-en-disco))
- **[LÍMITE] Una tabla en disco no puede apuntar a un maestro en memoria, y no hay actualizaciones de disco a memoria.** ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/tablas-en-memoria-vs-tablas-en-disco)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/actualizacion))
- **[LÍMITE] Un proceso en 3P no ve los registros que cargó el cliente.** Son dos copias distintas. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/tablas-en-memoria-vs-tablas-en-disco))
- Úsalas para listados temporales y asistentes; no como caché de tablas en disco. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/tablas-en-memoria-vs-tablas-en-disco))
- **[LÍMITE]** Tamaño máximo de una tabla en memoria: 2 GB. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla))

## 2. Reglas de diseño

- **[BP] Registro pequeño y sin campos sin uso.** El registro viaja entero entre servidor y cliente. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos))
- **[BP] No dupliques datos que se leen por el enlace.** Mal: campo `ART_NOMBRE` en la línea. Bien: `#ART.NAME`. Excepción: lo que debe quedar fijado en un documento (precio, porcentaje de IVA, nombre fiscal del cliente). ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos)) (vERP: TABLA VTA_FAC_G)
- **[BP] El código externo (referencia, CIF, matrícula) es un campo más con su índice, no el ID.** Los códigos externos cambian, y cambiar un ID es caro. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos))
- **[BP] Tablas con la misma estructura: una sola con un campo tipo hacia una estática**, salvo volúmenes de millones de registros. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos))
- **[BP] Una base de datos, un responsable.** Otros pueden cambiarla, pero no sin que esa persona lo valide: evita campos que nadie se atreve a borrar e índices duplicados. Si eres una IA, propón el cambio de estructura y espera el visto bueno. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos))
- **[BP] Crea las tablas desde un esquema**, y un esquema por submódulo en vez de uno gigante: queda documentada la relación. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos))
- El número de tablas declaradas no frena la ejecución; cuentan las que están en uso. Solo con miles se alarga el reinicio de la instancia. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos))
- **`@module(Ventas)`** en los comentarios de la tabla la agrupa en ese módulo si usas el generador de interfaz de vDevelop. Sin ella va a «General». ([doc](https://doc.velneo.com/velneo-vdevelop/interfaz-de-velneo-vdevelop/menu-objetos))

## 3. Tipos de campo

| Tipo | Almacena | Úsalo para |
|---|---|---|
| Alfa 40 | Espacio, guion, dígitos y mayúsculas. 2 bytes = 3 caracteres | Códigos |
| Alfa 64 | Mayúsculas sin tilde y puntuación. 3 bytes = 4 caracteres | Referencias, CIF, teléfonos |
| Alfa 128 | Mayúsculas, minúsculas y tildes, **sin** `@ # _ < > \ [ ]`. 7 bytes = 8 caracteres | Nombres y descripciones |
| Alfa 256 | 1 byte = 1 carácter | Correos, URL, rutas, textos medianos |
| Alfa UTF-16 | 2 bytes por carácter | Alfabetos no occidentales |
| Alfa Latin1 | 1 byte = 1 carácter, ISO-8859-1 | Solo si un sistema externo exige esa codificación; también se puede convertir al exportar |

([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo)) ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/cuando-usar-cada-tipo-de-campo-alfa))

- **[LÍMITE] La longitud se da en bytes.** Un Alfa 128 de 35 bytes admite 40 caracteres, y un Alfa 40 de 8 bytes, 12. Si pones "40" pensando en caracteres, te equivocas de tamaño. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo))
- **[LÍMITE] Cada tipo solo admite los caracteres de su tabla.** `stringToAlpha128` y sus hermanas muestran cómo queda un texto al convertirlo. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-de-juegos-de-caracteres))
- **[LÍMITE] Alfa 40, 64 y 128 descartan los espacios iniciales y finales; Alfa 256 conserva los iniciales.** Sobre los finales, la ficha del campo dice las dos cosas: no cuentes con ellos. Importa en ficheros de ancho fijo y en claves. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo))
- **Alfa 256 y Latin1 son los más rápidos:** no comprimen. En procesos con millones de operaciones de texto pesa más que el espacio ahorrado. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/cuando-usar-cada-tipo-de-campo-alfa))
- **[BP] No pongas UTF-16 «por si acaso»:** ocupa el doble. Cambia el tipo cuando haga falta. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-campos))
- **[LÍMITE] El UTF-16 no se indexa por trozos ni palabras.** ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo))
- **Numérico:** hasta 10 bytes y 6 decimales garantizados. Marca el signo si puede haber negativos (abonos, regularizaciones). ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo)) En vERP los importes usan 6 bytes, 6 decimales y signo; la contabilidad, 2 decimales. (vERP: TABLA MOV_G) (vERP: TABLA APU_C)
- **[LÍMITE] Dividir por cero no lanza error:** da `Infinity`, y cero entre cero, `NaN`. Protege el divisor. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo))
- **Fecha, Hora y Tiempo son tipos distintos.** Tiempo es fecha + hora, se guarda en UTC, se muestra en hora local y cubre de 1970 a 2106. Una fecha de nacimiento va en Fecha, nunca en Tiempo. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo))
- La página de buenas prácticas describe Tiempo como un máximo de 24 horas ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-campos)); lo contradice la ficha del campo ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo)), que es la que encaja con el uso real.
- **Duraciones:** numérico en segundos si pueden superar 24 h. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-campos))

## 4. Campo en disco o fórmula

- **[BP] Campo fórmula** si el cálculo es barato, usa la propia ficha y se muestra en pocos sitios: ahorra espacio y nunca queda desfasado. Se calcula cada vez que se pide, donde se pide. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/base-de-datos-campos-formula-vs-campos-en-disco))
- **[BP] Campo en disco** si se muestra en rejillas intensivas, depende de una cadena de cálculos, se busca, se acumula o se ordena por él. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/base-de-datos-campos-formula-vs-campos-en-disco))
- **[LÍMITE] No se indexa un campo fórmula.** Por eso en vERP los booleanos que condicionan índices (es cliente, está pendiente) se guardan en disco. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/indice)) (vERP: TABLA PGC_C)
- **[LÍMITE] No dispara el recálculo de contenidos iniciales.** ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo))

```
Mal:  TOTAL_NETO  (fórmula)            = #BASE - #DTO
      CUOTA       (contenido inicial)  = percentage(#TOTAL_NETO, #POR_IVA)
      Si cambia #BASE, CUOTA conserva el valor viejo.
Bien: TOTAL_NETO  (en disco, contenido inicial) = #BASE - #DTO
      CUOTA       (contenido inicial)           = percentage(#TOTAL_NETO, #POR_IVA)
```

- **[BP] No leas el hermano contiguo desde un campo fórmula del que depende el siguiente registro.** Cada lectura tira de la anterior y se recorre la serie entera. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/base-de-datos-campos-formula-vs-campos-en-disco))
- Usos razonables en vERP: `#EXS - (#PDT_SRV + #PDT_UBI + #PDT_PRP)` (vERP: TABLA EXS_G) y `choose(#MOV_TIP = "V", -#CAN, #CAN)` (vERP: TABLA MOV_G).
- Visto en vERP, no copiar: campos fórmula con doce `choose` anidados que se evalúan enteros en cada lectura. (vERP: TABLA SAL_C)
- **Fórmula definida en ejecución** (la escribe el usuario): tipo Objeto fórmula y lectura con `#CAMPO:calcDynamicFormula()`; solo ve campos de la tabla en curso. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-de-campo))

## 5. Contenido inicial

- **[LÍMITE] Se evalúa en el alta y otra vez cuando cambia un campo del que depende.** El orden lo marcan las dependencias, no la posición de los campos. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo))
- **Consecuencia:** si el usuario corrige a mano el precio y luego cambia el artículo, `#ART.PVP` se vuelve a aplicar. Si eso no debe pasar, asigna el valor en el trigger Anterior solo cuando esté vacío. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo)) (vERP: TABLA APU_C)
- **[LÍMITE] No crees dependencias circulares** entre contenidos iniciales: provocan un cálculo recursivo. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo))
- **[BP] Pocas dependencias y fórmulas ligeras.** Con muchos campos encadenados cada pulsación recalcula en cascada. JavaScript y funciones pesadas, al trigger Anterior. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-campos))
- **[BP] Nada de variables globales en contenidos iniciales ni en campos fórmula.** Las de disco cuestan un viaje; las de memoria valen distinto en cliente y servidor. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-variables-globales))
- Se calcula donde se da el alta: un formulario lo hace en el cliente. No cuentes con que lo evalúa el servidor. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo))
- **Importaciones masivas:** `Modificar campo solamente` evita el recálculo en cada campo y `Calcula campos dependientes` lo lanza cuando lo decides. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/base-de-datos-optimizar-migraciones-de-datos))

Patrones de vERP:

| Para | Contenido inicial | Origen |
|---|---|---|
| Heredar de la cabecera | `#VTA_PED.EMP` | (vERP: TABLA VTA_PED_LIN_G) |
| Fijar el precio en la línea | `#ART.PVP` | (vERP: TABLA VTA_PED_LIN_G) |
| Numerar líneas | `#VTA_PED.LIN_ULT.NUM_LIN + 1` | (vERP: TABLA VTA_PED_LIN_G) |
| Quién y cuándo dio el alta | `currentDateTime()` en `ALT_TIM` | (vERP: TABLA VTA_FAC_G) |

- Los campos de modificación (`MOD_USR`, `MOD_TIM`) no se actualizan con el contenido inicial: vERP los reasigna en el trigger Anterior a modificación. (vERP: TABLA VTA_FAC_G)

## 6. Objetos (texto, dibujo, binario)

- Se guardan fuera del registro, en un contenedor, y en el registro queda una referencia de 8 bytes. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo))
- **[BP] Objeto texto para textos largos que la mayoría de fichas deja vacíos**, y para un JSON con campos personalizables. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-campos))
- **Cuentas para decidir:** un alfa de 100 bytes que solo rellena el 10 % de un millón de fichas ocupa 100 MB casi vacíos. Como objeto son 8 MB en la tabla más celdas de 512 bytes solo para las fichas rellenas. Orientación: objeto a partir de 100 bytes si la ocupación baja del 10 %. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-campos))
- **[LÍMITE] `Crear copia de ficha en memoria` no duplica el objeto:** original y copia apuntan al mismo, y cambiar uno cambia el otro. Limpia el campo objeto en la copia. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/fichas))
- Comprime y descomprime el cliente, salvo en 3º plano: los objetos grandes descargan al servidor. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-campos))
- **[BP] Muchos documentos o muy grandes: guarda el fichero fuera y su senda en un Alfa 256.** El máximo por objeto es de 512 MB. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo)) ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-campos))
- **[LÍMITE] Dibujo y binario no se indexan; texto y texto enriquecido, solo por trozos o palabras.** ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo))
- **[LÍMITE] El objeto binario no tiene control de edición:** solo se maneja en un proceso, con los comandos de importar y exportar binario. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo))
- **[LÍMITE] Cada alta o modificación consume una etiqueta del contenedor y no se recicla.** No reescribas un objeto en bucle ni le añadas texto en cada evento. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/conoce-los-limites)) (La ficha del campo da un máximo de 60.466.176 ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo)); la de límites, 2.176.782.335.)

## 7. Cambios sobre tablas con datos

- **Renombrar un campo:** `Traspaso de campo` con `Campo nuevo`, `Campo viejo` y la fórmula vacía. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/traspaso-de-campo))
- **Segundo renombrado:** no borres el nombre anterior; encadena, `AÑO,ANYO`. Así funciona venga de la versión que venga la instancia. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/traspaso-de-campo))
- **Campo nuevo en tabla con registros:** el contenido inicial solo se aplica a las altas. Para los registros que ya existen, usa un traspaso con `Fórmula`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/traspaso-de-campo)) En vERP: `EMP_DIV` toma `#EMP` y `MES_CIE` toma `12`. (vERP: TABLA EMP_M)
- **Convertir el valor viejo:** en la fórmula se lee con `sysInterchangeDat`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/traspaso-de-campo))
- **[LÍMITE] En esa fórmula no hay enlazadas, funciones, dll ni campos objeto:** las otras tablas pueden no estar cargadas. Si los necesitas, haz un proceso de migración. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/traspaso-de-campo))
- **Cambiar el ID de un maestro:** evítalo. Llega a los plurales por su índice no condicionado y sin lanzar triggers, actualizaciones ni contenidos iniciales. Si algo depende de ello, recorre los plurales en el trigger posterior a modificación del maestro. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo))
- **[LÍMITE] Hay un máximo de 65.535 tablas por instancia**, heredadas incluidas. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/conoce-los-limites))

## 8. Variables globales y constantes

| Persistencia | Quién la ve | Coste |
|---|---|---|
| Disco | Todos los usuarios y el servidor | Cada lectura en el cliente va al servidor |
| Memoria, en cliente | Solo ese vClient | Ninguno |
| Memoria, en servidor | Todo lo que se ejecuta en ese vServer, hasta reiniciarlo | Ninguno |

([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-variables-globales)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/variable))

- **[BP] Configuración compartida: tabla de un registro.** Se cachea y se refresca sola. Otra opción es copiar la variable de disco a una de memoria al arrancar, si no importa que quede desfasada. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-variables-globales))
- **No pases datos del cliente al servidor por una variable en memoria.** Usa parámetros o variables locales del proceso. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-variables-globales))
- **No pases parámetros entre procesos del servidor por una global:** la comparten todos los hilos. Es una deducción a partir de ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/variable)) y ([doc](https://doc.velneo.com/velneo-vserver/funcionalidades/multi-hilo)); vERP lo hace en su bloque de log. (vERP: TABLA ASI_C)
- vERP guarda en disco solo interruptores de configuración y usa memoria para el contexto de sesión. (vERP: VARIABLE LOG_TRN) (vERP: VARIABLE EMP_ID)
- **[BP] Textos traducibles dentro de fórmulas: constantes**, con prefijos `ERR_`, `MSG_`, `PRG_` y `TXT_`. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-variables-globales))
