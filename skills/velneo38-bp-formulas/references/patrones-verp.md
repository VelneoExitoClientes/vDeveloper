# Fórmulas reales de vERP

Todas son **[vERP]**. Se han añadido los paréntesis que faltaban; el cálculo es el mismo. Los identificadores son de vERP: tradúcelos a los de tu proyecto.

## 1. Importes de línea

| Para | Fórmula | Origen |
|---|---|---|
| Precio con dos descuentos en cascada | `net(net(#PRE, #POR_DTO), #POR_DTO_2)` | (vERP: TABLA VTA_PED_LIN_G) |
| Importe | `round((#CAN_PED * #PRE_NET), #EMP.DEC_IMP)` | (vERP: TABLA VTA_PED_LIN_G) |
| Base a partir del precio con IVA | `round((#IMP_PVP / (1 + (#POR_IVA / 100))), #EMP.DEC_IMP)` | (vERP: TABLA FAC_LIN_T) |

- Dos descuentos del 10 % en cascada no son un 20 %: `net(100, 20)` da 80 y `net(net(100, 10), 10)` da 81. Pregunta cuál quiere el negocio. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-numericas))

## 2. Importes de documento

```
Base con descuento:  round(net(#BAS_GEN, #POR_DTO), #EMP.DEC_IMP)
Cuota de IVA:        round(percentage(#BAS_GEN_DTO, #POR_IVA_GEN), #EMP.DEC_IMP)
```
(vERP: TABLA VTA_FAC_G)

- Una base y una cuota **por tipo de IVA**; el total suma valores ya redondeados. (vERP: TABLA VTA_FAC_G)
- No copiar: `TOT_FAC` redondea con `2` fijo y el resto con `#EMP.DEC_IMP`. Con una empresa de otros decimales, no cuadra. (vERP: TABLA VTA_FAC_G) (vERP: TABLA COM_FAC_G)

## 3. Elegir un valor

**Por fecha de vigencia:** (vERP: TABLA VTA_FAC_G)

```
choose(#FCH < #EMP.FCH_CHG_IVA, #EMP.POR_IVA_GEN_ANT, #EMP.POR_IVA_GEN)
```

**El primero que tenga valor** (cliente, división, empresa): (vERP: TABLA VTA_FAC_G)

```
choose(#CLT.SER_VTA, #CLT.SER_VTA, choose(#EMP_DIV.SER_VTA, #EMP_DIV.SER_VTA, #EMP.SER_VTA))
```

- Un enlace numérico distinto de 0 vale como condición cierta. (vERP: TABLA VTA_FAC_G)

**Estado hacia una estática:** (vERP: TABLA VTA_PED_LIN_G)

```
choose(#CNC, "C", choose(#SRV, "S", choose(#CAN_PDT < #CAN_PED, "Q", "P")))
```

- El orden importa: primero lo que manda, cancelado. (vERP: TABLA VTA_PED_LIN_G)
- No copiar: doce `choose` anidados en un campo fórmula para elegir el mes. Se evalúan todos en cada lectura. (vERP: TABLA SAL_C)

## 4. Signo y cantidades

- Cantidad firmada para el stock: `choose(#MOV_TIP = "V", -#CAN, #CAN)`. (vERP: TABLA MOV_G)
- Disponible: `#EXS - (#PDT_SRV + #PDT_UBI + #PDT_PRP)`. (vERP: TABLA EXS_G)

## 5. Numeración y textos

**Siguiente línea:** `#VTA_PED.LIN_ULT.NUM_LIN + 1`, con `LIN_ULT` como singular de plural. Cuenta con que, sin líneas todavía, el enlace vacío vale 0. (vERP: TABLA VTA_PED_LIN_G)

**Número visible de factura:** (vERP: TABLA VTA_FAC_G)

```
((("" + #SER.CLV) + "/") + right(#EJE, 2)) + ("-" + rightJustified(#NUM_DOC, 6, "0"))
```

- El `""` inicial obliga a concatenar aunque la clave de serie sea numérica. Si dentro hay una suma, enciérrala: `"Línea " + (#NUM + 1)`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/conversion-automatica-de-datos))
- **Formato configurable por el usuario:** campo objeto fórmula en la empresa, leído con `#EMP.NUM_VTA_FAC:calcDynamicFormula()`. (vERP: TABLA VTA_FAC_G) La doc dice que solo funciona con campos de la tabla en curso, no de enlazadas ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-de-campo)): compruébalo antes de copiarlo.

**Descripción editable o la del artículo, en una línea:** (vERP: TABLA MOV_G)

```
choose(isEmpty(#DSC), #ART.NAME, replaceString(#DSC, "\n", " "))
```

## 6. Condiciones

| Para | Fórmula | Origen |
|---|---|---|
| Pendiente (índice condicionado) | `!#SRV` | (vERP: TABLA VTA_PED_LIN_G) |
| Activo | `!#OFF` | (vERP: TABLA ART_M) |
| No vacío | `!isEmpty(#USR_WEB)` | (vERP: TABLA ENT_M) |
| Fecha no anterior | `!(#FCH < #ART_PRV.FCH)` | (vERP: TABLA MOV_G) |
| Dos condiciones | `(#TIP_ASI = "N") & (#MES = 1)` | (vERP: TABLA APU_C) |

- No copiar: `#MOV_TIP="V" & #VTA_FAC`. Da lo esperado por el orden de izquierda a derecha, pero basta con añadir algo delante para romperlo. Escribe `(#MOV_TIP = "V") & (#VTA_FAC ! 0)`. (vERP: TABLA MOV_G)

## 7. Forzar un recálculo

El contenido inicial solo se recalcula si cambia un campo **que aparece** en la fórmula. vERP añade términos neutros para crear esa dependencia: (vERP: TABLA APU_C) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo))

```
choose(#TIP_ASI = "A", #DEB, ((#ANT_FCH_CON.DEB_ACU + #DEB) + (#HAB - #HAB)))
```

- Parece un error y es fácil que alguien lo borre: coméntalo en el campo o asigna el valor en el trigger Anterior. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger))

## 8. Divisiones

No copiar: `(#DES_IMP * 100) / (#GAS_PRE + #ING_PRE)` sin proteger el divisor. (vERP: TABLA PRE_DES_C)

```
choose((#GAS_PRE + #ING_PRE) = 0, 0, ((#DES_IMP * 100) / (#GAS_PRE + #ING_PRE)))
```

`choose` calcula las dos ramas, pero la división por cero no lanza error y su resultado se descarta. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/campo)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-basicas))

## 9. Auditoría

- `ALT_TIM`: `currentDateTime()`. `ALT_USR`: `fun:4ek4uta3.vcd@USR_ID(sysUserName)`. (vERP: TABLA VTA_FAC_G)
- Usuario de baja: `choose(#OFF, fun:4ek4uta3.vcd@USR_ID(sysUserName), 0)`. Ojo: la función se ejecuta aunque `#OFF` sea 0. Mejor asignarlo en el trigger Anterior, dentro de un `If`. (vERP: TABLA ART_M) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-estandar/funciones-basicas))
