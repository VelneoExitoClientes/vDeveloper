# Modelado y patrones de vERP

## Índice

1. De requisito a tablas. 2. Cabecera y líneas. 3. Acumuladores. 4. Contabilidad y saldos. 5. Impuestos y foto fija. 6. Auditoría y baja lógica. 7. Numeración. 8. Tablas de log. 9. No copiar.

Los patrones **[vERP]** valen como punto de partida si el proyecto no tiene ya el suyo.

## 1. De requisito a tablas

| Requisito | Modelo | Origen |
|---|---|---|
| Una obra tiene actores y un actor, obras | Tabla intermedia con dos enlaces y sus dos índices. Histórica; maestra si alguien tendrá que apuntarla | ([doc](https://doc.velneo.com/velneo-vdevelop/analisis-de-bases-de-datos-para-aplicaciones-de-velneo/repartos-de-obras-de-teatro)) |
| Hasta 4 autores por libro | Cuatro enlaces y un índice de múltiples claves | ([doc](https://doc.velneo.com/velneo-vdevelop/analisis-de-bases-de-datos-para-aplicaciones-de-velneo/libros-y-autores)) |
| Existencias por artículo y almacén | Histórica con índice único, `Indirecto real` desde la línea y actualización | ([doc](https://doc.velneo.com/velneo-vdevelop/analisis-de-bases-de-datos-para-aplicaciones-de-velneo/existencias-por-almacen-y-precios-por-cliente)) |
| Precio por artículo y cliente | Histórica con índice único e `Indirecto virtual` | ([doc](https://doc.velneo.com/velneo-vdevelop/analisis-de-bases-de-datos-para-aplicaciones-de-velneo/existencias-por-almacen-y-precios-por-cliente)) |
| Último pedido de un proveedor | `Singular de plural` por índice con la fecha | ([doc](https://doc.velneo.com/velneo-vdevelop/analisis-de-bases-de-datos-para-aplicaciones-de-velneo/ultimos-pedidos-de-un-proveedor)) |
| Ir a la factura anterior o siguiente | `Hermano contiguo` | ([doc](https://doc.velneo.com/velneo-vdevelop/analisis-de-bases-de-datos-para-aplicaciones-de-velneo/navegacion-por-facturas)) |
| Total de un tique por tipo de IVA | Actualizaciones condicionadas | ([doc](https://doc.velneo.com/velneo-vdevelop/analisis-de-bases-de-datos-para-aplicaciones-de-velneo/generacion-de-tickets-para-un-quiosco)) |

- **Antes de crear una tabla de unión, mira si el plural es finito y corto.** Con pocos valores fijos, los enlaces en la ficha y un índice de múltiples claves ahorran una tabla. ([doc](https://doc.velneo.com/velneo-vdevelop/analisis-de-bases-de-datos-para-aplicaciones-de-velneo/libros-y-autores))
- **No confundas un acumulado con un dato.** El stock sale de los movimientos: la tabla de existencias se rellena por actualización, nunca desde un formulario. ([doc](https://doc.velneo.com/velneo-vdevelop/analisis-de-bases-de-datos-para-aplicaciones-de-velneo/existencias-por-almacen-y-precios-por-cliente))

## 2. Cabecera y líneas

**[vERP]** `VTA_PED` y `VTA_PED_LIN_G`: (vERP: TABLA VTA_PED_LIN_G)

| Pieza | Cómo |
|---|---|
| Datos heredados | Contenido inicial `#VTA_PED.EMP`, `#VTA_PED.FCH`: quedan en la línea para indexar y resolver indirectos |
| Número de línea | `#VTA_PED.LIN_ULT.NUM_LIN + 1`, con `LIN_ULT` como singular de plural del pedido |
| Precio | `#ART.PVP` copiado en la línea |
| Importe | `round((#CAN_PED * #PRE_NET), #EMP.DEC_IMP)` |
| Estado | Campo en disco calculado y enlazado a una estática |
| Totales | Una actualización a la cabecera con un componente por total |

- La línea lleva la empresa y la fecha aunque estén en la cabecera porque los índices no admiten campos de otra tabla. Es una duplicación justificada, no un descuido. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/indice))
- Consecuencia: si cambia la fecha de la cabecera hay que propagarla a las líneas en el trigger posterior. (vERP: TABLA ASI_C)

## 3. Acumuladores

**[vERP]** Existencias `EXS_G`: (vERP: TABLA EXS_G) (vERP: TABLA MOV_G)

```
EXS_G   histórica; índice de clave única ALM_ART_EMP
MOV_G   EXS      Indirecto real a EXS_G, resuelto con #ALM, #ART, #EMP
        CAN_EXS  fórmula  choose(#MOV_TIP = "V", -#CAN, #CAN)
        Actualización por EXS
          condición  #NO_INV = 0
          modo       Acumulado
          fórmula    #CAN_EXS
```

- Al cambiar el artículo o el almacén de un movimiento, el motor resta en la fila vieja y suma en la nueva: es la inversa automática de la actualización (deducción). ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/actualizacion))
- La fila de existencias debe existir antes: véase `actualizaciones-y-triggers.md`, apartado 7.
- Las disponibilidades se calculan en campos fórmula sobre los acumulados, `#EXS - (#PDT_SRV + #PDT_UBI + #PDT_PRP)`, y no se guardan. (vERP: TABLA EXS_G)

## 4. Contabilidad y saldos

- El asiento acumula `SUM_DEB` y `SUM_HAB` desde sus apuntes por actualización; con ellos se comprueba el cuadre sin recorrer nada. (vERP: TABLA ASI_C) (vERP: TABLA APU_C)
- Los saldos por cuenta y año guardan un campo por mes, con componentes condicionados `(#TIP_ASI = "N") & (#MES = 1)`. Lectura directa del balance a cambio de muchos componentes. (vERP: TABLA SAL_C)
- El saldo arrastrado lee el apunte anterior por un `Hermano contiguo` y se recalcula en el trigger posterior si se inserta algo en medio. Es caro: úsalo solo si el usuario necesita ver el saldo línea a línea. (vERP: TABLA APU_C)
- El plan de cuentas usa el propio código como ID, Alfa 40 de 8 bytes, y el nivel sale de `len(#ID)`. (vERP: TABLA PGC_C)

## 5. Impuestos y foto fija

- **Guarda en el documento lo que no debe cambiar después:** porcentajes de IVA, nombre fiscal y CIF del cliente. Leerlos por el enlace cambiaría facturas ya emitidas. (vERP: TABLA VTA_FAC_G)
- **Tipo vigente según la fecha**, en el contenido inicial de la factura: (vERP: TABLA VTA_FAC_G)

```
choose(#FCH < #EMP.FCH_CHG_IVA, #EMP.POR_IVA_GEN_ANT, #EMP.POR_IVA_GEN)
```

- **Redondea cada base y cada cuota, y suma lo ya redondeado.** Si redondeas solo el total, no cuadra con el desglose. (vERP: TABLA VTA_FAC_G) Fórmulas en `velneo38-bp-formulas`.
- El número de decimales sale de la empresa, `#EMP.DEC_IMP`, no de una constante. (vERP: TABLA VTA_FAC_G)

## 6. Auditoría y baja lógica

| Campo | Contenido | Dónde se asigna |
|---|---|---|
| `ALT_USR`, `ALT_TIM` | Usuario y `currentDateTime()` | Contenido inicial |
| `MOD_USR`, `MOD_TIM` | Lo mismo | Trigger Anterior a modificación |
| `OFF`, `OFF_USR`, `OFF_TIM` | Baja lógica | Booleano del usuario; los otros dependen de él |

(vERP: TABLA VTA_FAC_G) (vERP: TABLA ART_M)

- `sysUserName` vale `Server` en funciones remotas, tareas y procesos en 4P: si quieres saber quién lo pidió, pásalo como dato. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/variables-del-sistema))
- La baja lógica se acompaña de índices de activos con condición `!#OFF`. (vERP: TABLA ART_M)
- vERP obtiene el usuario con una función que busca por nombre en cada alta. Funciona, pero añade una lectura por registro en cargas masivas. (vERP: FUNCIÓN USR_ID)

## 7. Numeración

- **[vERP]** Se asigna en el trigger Anterior solo si viene a cero, `#NUM_DOC = 0`, tomando el último del contador más uno. (vERP: TABLA VTA_FAC_G) (vERP: FUNCIÓN SIG_NUM_DOC)
- "Último más uno" no reserva el número: dos altas simultáneas pueden leer el mismo último. Protégelo con un índice de clave única por serie, ejercicio y número, y con la comprobación de duplicidad, porque en procesos no se hace sola. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/campos-grupo-de-comandos)) (El riesgo de concurrencia es una deducción, no está probado.)
- El número visible se compone en un campo aparte y se deja el correlativo como numérico, para ordenar y buscar el último. (vERP: TABLA VTA_FAC_G)

## 8. Tablas de log

- **Un registro por evento**, con tabla, clave, operación, usuario y tiempo: reescribir un objeto en cada cambio gasta etiquetas del contenedor. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/conoce-los-limites))
- Solo se inserta desde código, no por formulario. (vERP: TABLA LOG_TRN_W)
- Índice de clave única `TAB + CLV + ID` para ver la historia de una ficha en orden. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-indices))
- Escribe el log en el trigger **Posterior**: en el Anterior quedaría registrado aunque se cancele la operación. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger))
- Pon un interruptor de configuración que se lea en el servidor. vERP usa la variable en disco `LOG_TRN`. (vERP: VARIABLE LOG_TRN)
- Si guardas valores, usa un objeto texto con JSON válido, hecho con `jsonAddToObject`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-json))

Visto en vERP, no copiar: (vERP: TABLA LOG_TRN_W) (vERP: PROCESO ASI_C_LOG_TRN)

- Un único registro por ficha al que se añade texto en cada cambio. El objeto crece sin fin y cada modificación consume una etiqueta del contenedor. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/conoce-los-limites))
- Texto con forma de JSON pero con comillas simples: no lo entiende ningún analizador.
- Parámetros pasados por variables globales en memoria del servidor, compartidas entre hilos.

## 9. Visto en vERP, no copiar

- `TOT_FAC` redondea con un `2` fijo mientras el resto usa `#EMP.DEC_IMP`. (vERP: TABLA VTA_FAC_G)
- `currentTime()` asignado a un campo de tipo Tiempo; corresponde `currentDateTime()`. (vERP: TABLA ART_M)
- Enlace indirecto resuelto con más partes de las que tiene el índice. (vERP: TABLA ENT_M)
- Contenido inicial con `$...@EMP_ID`, variable en memoria: en un alta desde 3P toma el valor del servidor. Asigna el campo de forma explícita. (vERP: TABLA EMP_DIV) ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-variables-globales))
- Campos fórmula vacíos con identificador `TIPO____` para separar grupos: para eso están los comentarios y el orden. (vERP: TABLA ART_M)
- Porcentaje calculado sin proteger el divisor. (vERP: TABLA PRE_DES_C)
