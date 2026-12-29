# Patrones de vERP con código

Leídos en vERP_2 (versión 37.0). `//` indica línea desactivada. El código está resumido: abre el objeto indicado para verlo entero.

## 1. Permisos por excepción

Función `PRM_USR`, en datos, ejecutable en remoto. Recibe una etiqueta y devuelve `"1"` si algún grupo del usuario la tiene, `"0"` si no, o el valor que sigue a la etiqueta si es paramétrica. ([doc](https://doc.velneo.com/velneo-verp/manual-del-programador))

```
If ( fun:4ek4uta3.vcd@PRM_USR( "verp.com_fac.cfr.no" ) = "1" )
```
(vERP: proceso COM_FAC_G_LST_CFR)

- La etiqueta describe la **excepción** (`….no`). Lo normal no se configura; solo se anota quién no puede.
- El resultado es texto: compara con `"1"` y `"0"`, no con 1 y 0.
- En las etiquetas con valor, el manual muestra el valor solo (`430,431`), pero la función de la 37.0 lo devuelve entre ángulos (`<430,431>`). Comprueba el formato antes de trocearlo.
- En formularios se comprueba en el pre-inicializado.
- Por dentro mira dónde se ejecuta con `getExecutionComponent()`: en el cliente lee una global en memoria; en el servidor, la tabla de usuarios, porque esa global no viaja.
- Ocultar la acción no basta si el proceso puede lanzarse desde otro sitio: comprueba también dentro.

## 2. Arranque

Marco `AUTOEXEC` con cinco conexiones: `PRE_INI`, `POS_INI`, `ON_CLO`, `DES` (desconexión) y `REC` (reconexión). Los manejadores solo delegan en un proceso, que así se puede heredar, probar y leer.

El proceso `AUTOEXEC_PRE_INI`:

1. Lee de una global un JSON que ya ha preparado el servidor con sesión, usuario, empresa y configuración.
2. Si hay que cerrar, pone `CRR_APL` a 1 y termina. El manejador lee esa variable y hace `Set retorno proceso = NO`.
3. Rellena las globales en memoria del cliente.
4. Si el usuario tiene más de una empresa, la pregunta.
5. Oculta acciones según configuración y permisos.

Lo que se aprende: **un viaje, no cincuenta**, y las globales en memoria se escriben al arrancar y luego se leen.

## 3. Pasar datos a un proceso y recoger el resultado

```
Crear manejador de objeto ( OBT_DSC_VFT, proceso VFT_OBT_DSC, No aplicable )
Añadir ficha al objeto ( OBT_DSC_VFT )
Disparar objeto ( OBT_DSC_VFT, 3º plano: Servidor (síncrono) )
    Libre
Get variable local de objeto ( OBT_DSC_VFT, DSC, DSC_VFT )
```
(vERP: tabla VTA_FAC_G, trigger M1)

Es la forma de cruzar datos con el servidor, porque las globales en memoria no viajan. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/pasar-informacion-del-cliente-al-servidor))

## 4. Valores por defecto en cascada

Contenido inicial del campo `SER` (vERP: tabla VTA_FAC_G):

```
choose( #CLT.SER_VTA, #CLT.SER_VTA,
  choose( #EMP_DIV.SER_VTA, #EMP_DIV.SER_VTA, #EMP.SER_VTA ) )
```

De lo particular a lo general: cliente, división, empresa. El usuario puede cambiarlo y no hay código en ningún formulario.

## 5. Importes de un documento

```
BAS_GEN_DTO = round( net( #BAS_GEN, #POR_DTO ), #EMP.DEC_IMP ) + #POT
IVA_GEN     = round( percentage( #BAS_GEN_DTO, #POR_IVA_GEN ), #EMP.DEC_IMP )
POR_IVA_GEN = choose( #FCH < #EMP.FCH_CHG_IVA, #EMP.POR_IVA_GEN_ANT, #EMP.POR_IVA_GEN )
```
(vERP: tabla VTA_FAC_G)

- Campos numéricos con signo y seis decimales; el redondeo se hace en la fórmula con los decimales de la empresa.
- `net()` y `percentage()` en vez de escribir la operación a mano.
- El porcentaje se **guarda en el documento**. Leerlo siempre del maestro cambiaría facturas antiguas al cambiar el tipo.

## 6. Numerar al hacer definitivo

El `ID` es interno y automático. El número legal es otro campo y se asigna en el trigger anterior al alta o a la modificación, solo si aún no tiene y el documento ya es factura:

```
If ( ( #NUM_DOC = 0 ) & ( #FAC = "1" ) & ( #SER ) & ( #SER.NO_FAC = 0 ) )
    Modificar campo ( NUM_DOC, fun:4ek4uta3.vcd@SIG_NUM_DOC( #SER_CNT, "V", "F" ) )
```
(vERP: tabla VTA_FAC_G, triggers A1 y M1)

La función calcula el siguiente a partir del último documento de esa serie. Un índice de **clave única**, `SER_CNT_NUM`, por serie y número y condicionado a los documentos definitivos, hace de red si dos usuarios coinciden. Los borradores no gastan números.

## 7. Acumular estadísticas

1. En el trigger anterior al alta se asegura que existe el registro acumulador con una función que lo crea si falta (`EST_CMR_ALT`).
2. La tabla tiene una actualización hacia ese registro con doce componentes, uno por mes: campo `IMP_01`, condición `#MES = 1`, fórmula `#BAS_TOT_DTO`, modo Acumular.

La plataforma suma, resta y corrige sola. Sin el paso 1 el puntero no encuentra registro donde acumular.

La función de alta sirve de modelo de «crear si no existe»:

```
Cargar lista ( EST_CMR_G, CMR_EJE_EMP, CMR, EJE, EMP )
    If ( !sysListSize )
        Crear nueva ficha en memoria ( ficha_EST_CMR, EST_CMR_G )
            Modificar campo ( EMP, EMP )
            Modificar campo ( EJE, EJE )
            Modificar campo ( CMR, CMR )
        Alta de ficha ( ficha_EST_CMR )
            Libre
```
(vERP: función EST_CMR_ALT)

Para buscar por clave única, `Leer registro` es hoy más directo que `Cargar lista`: ver las recetas de `velneo38-bp-procesos`.

## 8. Impedir cambios en un registro cerrado

```
If ( ( #VFT_VFT = 1 ) & ( #FAC:isModified() = 1 ) & ( #FAC = "0" ) )
    Set retorno proceso = NO
    Finalizar proceso
```
(vERP: tabla VTA_FAC_G, trigger M1)

Está en el trigger y no en el formulario para que valga también desde vDataClient, un proceso o una API. El usuario necesita además un aviso claro en el formulario.

## 9. Borrar una cabecera

El trigger anterior a la baja de `VTA_FAC_G` sigue siempre el mismo orden:

1. Si no se puede borrar, `Set retorno proceso = NO` y fin.
2. **Liberar** lo que existía antes: a los albaranes y a sus líneas se les pone el puntero a 0.
3. **Eliminar** lo que solo existía por la factura: sus líneas propias y sus vencimientos.

El fallo típico es borrar todas las líneas y llevarse las que venían de un albarán.

Visto en vERP, no copiar tal cual: escribe en otras tablas desde el trigger **anterior**. La documentación avisa de que, si después algo cancela la operación, esas escrituras no se deshacen. Copia el orden, pero valida todo antes de la primera escritura. Detalle en `velneo38-bp-procesos`.

## 10. Conservar un valor que el contenido inicial recalcularía

Al modificar un campo se recalculan los contenidos iniciales que dependen de él, y puede perderse lo que el usuario había escrito. vERP lo guarda antes y lo repone después:

```
Set ( REG_IVA_VTA, #REG_IVA_VTA )
Modificar campo ( SER_VTA, SER )
Modificar campo ( REG_IVA_VTA, REG_IVA_VTA )
```
(vERP: tabla VTA_FAC_G, trigger M3)

## 11. Índices por estado

Sobre los mismos campos, un índice por cada pregunta habitual (vERP: tabla VTA_FAC_G):

| Índice | Condición |
|---|---|
| `CLT_FAC` | `( #FAC = "1" ) & ( #OFF = 0 )` |
| `CLT_PRE_FAC` | `( #FAC = "0" ) & ( #OFF = 0 )` |
| `EMP_DIV_PDT_CON` | `( #OFF = 0 ) & ( #CONT = "0" )` |

`VTA_FAC_G` tiene 27 índices porque es la tabla central del ERP. En una tabla corriente, tantos serían un error: cada uno encarece las escrituras.

## 12. Validar antes de operar

Esquema de `VTA_FAC_G_ABO` (vERP: proceso): cada impedimento es un bloque que avisa con una constante y termina; el trabajo va al final, sin anidar.

```
If ( #TOT_FAC < 0 )
    Mensaje ( ~ERR_ABO_FAC_ABO@MI_APP, Stop, 60 )
    Finalizar proceso
// Libre
If ( #FAC = "0" )
    Mensaje ( ~ERR_PRE_FAC_ABO@MI_APP, Stop, 60 )
    Finalizar proceso
```
