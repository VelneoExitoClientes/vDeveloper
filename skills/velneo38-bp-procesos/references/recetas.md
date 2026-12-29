# Recetas de procesos nativos

Esqueletos para adaptar, no para pegar. Son composiciones hechas a partir de las reglas citadas; los identificadores (`PED_G`, `app_dat`…) son ficticios. Comprueba cada firma en [comandos.md](comandos.md).

Índice: 1 alta · 2 crear si no existe · 3 modificar un registro · 4 recorrer · 5 modificar en recorrido · 6 llamador y calculador · 7 formulario que pide datos · 8 lotes · 9 cesta · 10 copiar cabecera y líneas · 11 borrado · 12 buscar en servidor · 13 función · 14 progreso · 15 diferir al 4º plano. JSON, CSV y ficheros: [importar-exportar.md](importar-exportar.md)

## 1. Alta y devolver la ficha

Origen ninguno, destino ficha de `PED_G`. Parámetros: variables `CLT` y `FCH`.

```
Rem ( Alta de pedido. Entrada: CLT obligatorio, FCH opcional )
If ( CLT = 0 )
    Set ( ERR, 1 )
    Set ( MSG, "Falta el cliente" )
    Finalizar proceso
Crear nueva ficha en memoria ( ped, PED_G@app_dat )
    Modificar campo ( CLT, CLT )
    If ( !isEmpty( FCH ) )
        Modificar campo ( FCH, FCH )
Set ( PED, 0 )
Alta de ficha ( ped )
    Set ( PED, #ID )
    Añadir ficha a la salida
If ( PED = 0 )
    Set ( ERR, 1 )
    Set ( MSG, "No se ha podido grabar el pedido" )
```

- `PED = 0` detecta el alta fallida, porque entonces no se entra en el subproceso. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/fichas))
- Asigna solo lo que llega: así actúan los contenidos iniciales (vERP: Proceso VTA_ALB_G_NUE).
- Asigna antes los campos de los que dependen otros: `Modificar campo` recalcula los dependientes. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/campos-grupo-de-comandos))

## 2. Crear si no existe

```
Set ( ART, 0 )
Leer registro ( ART_M@app_dat, REF, Igual, REF, , )
    Set ( ART, #ID )
If ( ART = 0 )
    Crear nueva ficha en memoria ( art, ART_M@app_dat )
        Modificar campo ( REF, REF )
    Alta de ficha ( art )
        Set ( ART, #ID )
```

- `REF` debe ser índice de clave única. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/busquedas))
- Usa `ART` después del `If`, no en un `Else`: en vERP hay un proceso que crea el cliente y no lo asigna por hacerlo en el `Else`, no copiar (vERP: Proceso VTA_PED_G_IA_GEN).
- Dos usuarios a la vez pueden pasar ambos la comprobación. Refuerza con un trigger anterior al alta que use `¿Ya existe en alguno de sus índices de clave única?` y `Set retorno proceso = NO`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/campos-grupo-de-comandos)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/salidaretornos))

## 3. Modificar un solo registro

```
Set ( OK, 0 )
Modificar registro ( PED_G@app_dat, ID, Igual, PED, , )
    Modificar campo ( EST, "C" )
    Set ( OK, 1 )
If ( !OK )
    Set ( ERR, 1 )
    Set ( MSG, "Pedido inexistente o bloqueado" )
    Finalizar proceso
```

Si ya estás en una ficha y quieres tocar su maestro, `Modificar ficha de maestro ( CLT )`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/fichas)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/busquedas))

Si hay un formulario editando esa ficha, el proceso usa bloqueo duro y el formulario blando; ver bloqueos en [planos-y-transacciones.md](planos-y-transacciones.md).

## 4. Recorrer sin modificar

```
Cargar lista ( PED_G@app_dat, CLT_FCH, CLT, , , )
    If ( sysListSize = 0 )
        Set ( MSG, "El cliente no tiene pedidos" )
    Else
        Recorrer lista solo lectura
            If ( #EST ! "A" )
                Set ( NUM, NUM + 1 )
```

- El `If` interior hace de `continue`. Para salir, `Finalizar bucle`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/controles-de-flujo))
- Solo un total: `Calcular fórmula sobre lista ( #TOT, Suma, 3º plano, TOT )`, sin recorrer. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/listas))

## 5. Modificar en recorrido

```
Cargar lista ( PED_G@app_dat, EST, "P", , , )
    Filtrar lista ( #FCH < FCH_LIM, )
    Recorrer lista lectura/escritura
        Modificar campo ( EST, "C" )
```

- Filtra antes: en 3º plano, cada ficha recorrida se bloquea y dispara el trigger anterior a la modificación aunque no la cambies. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger))
- Para escribir en **otra** tabla, recorre en solo lectura y usa `Modificar ficha de maestro` o `Modificar registro` dentro. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/fichas))

## 6. Llamador y calculador

Llamador `PED_FAC`, origen lista de `PED_G`, 1º plano:

```
Rem ( Facturar los pedidos seleccionados )
If ( sysListSize = 0 )
    Mensaje ( ~MSG_SIN_SEL@app_dat, Exclamación, , )
    Finalizar proceso
Pregunta ( ~PRG_FAC@app_dat, OK, )
If ( !OK )
    Finalizar proceso
Crear manejador de objeto ( pro, Proceso PED_FAC_3P@app_dat, , )
Añadir lista al objeto ( pro )
Set variable local del objeto ( pro, EMP, $EMP_ID@app_dat )
Disparar objeto ( pro, 3º plano: servidor (síncrono), OK )
    Libre
If ( !OK )
    Mensaje ( ~ERR_PRO@app_dat, Stop, , )
    Finalizar proceso
Get variable local de objeto ( pro, ERR, ERR )
Get variable local de objeto ( pro, MSG, MSG )
If ( ERR )
    Mensaje ( MSG, Stop, , )
Else
    Mensaje ( ~MSG_FAC_OK@app_dat, Información, , )
```

Calculador `PED_FAC_3P`, origen lista de `PED_G`, 3º plano, privado. Variables `EMP` de entrada; `ERR` y `MSG` de salida:

```
Rem ( Validar todo antes de escribir )
Set ( ERR, 0 )
Set ( MSG, "" )
Recorrer lista solo lectura
    If ( ( #EST ! "P" ) | ( #EMP ! EMP ) )
        Set ( ERR, 1 )
        Set ( MSG, "Pedido no facturable: " + #ID )
        Finalizar bucle
If ( ERR )
    Finalizar proceso
Rem ( A partir de aquí, todo o nada )
Forzar transacción
Recorrer lista lectura/escritura
    Modificar campo ( EST, "F" )
```

Por qué así:
- La interacción queda fuera de la transacción. ([doc](https://doc.velneo.com/velneo-vserver/funcionalidades/sistema-transaccional))
- La variable global se pasa como variable porque no viaja al servidor. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/pasar-informacion-del-cliente-al-servidor))
- El calculador devuelve `ERR` y `MSG`, no `Set retorno proceso = NO`, que en 3º perdería las variables. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/objeto-grupo-de-comandos))
- `OK` y `ERR` dicen cosas distintas: si se disparó, y si salió bien.
- Mismo reparto en vERP (vERP: Proceso ASI_C_DUP y ASI_C_DUP_3P).

## 7. Formulario que pide los datos

```
Crear manejador de objeto ( frm, Formulario PED_PAR@app_app, Diálogo, "Facturar" )
Set variable local del objeto ( frm, FCH, currentDate() )
Disparar objeto ( frm, No aplicable, OK )
    Libre
If ( !OK )
    Finalizar proceso
Get variable local de objeto ( frm, FCH, FCH )
```

- Solo en modo `Diálogo` se espera y se pueden leer variables. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/objeto-grupo-de-comandos))
- Antes de cualquier escritura; si no, el formulario se abre con bloqueo duro. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/como-gestionar-las-transacciones))
- Mejor un formulario que varios `Pedir dato` seguidos. (vERP: Proceso ASI_C_DUP, Proceso VTA_FAC_G_ABO)

## 8. Lotes

Origen lista. El proceso **no** escribe nada antes:

```
Set ( NUM_ERR, 0 )
Multipartir lista por nº de registros ( 1000 )
    Crear manejador de objeto ( pro, Proceso PED_CIE_3P@app_dat, , )
    Añadir lista al objeto ( pro )
    Disparar objeto ( pro, 3º plano: servidor (síncrono), OK )
        Libre
    If ( !OK )
        Set ( NUM_ERR, NUM_ERR + 1 )
    Else
        Get variable local de objeto ( pro, ERR, ERR )
        If ( ERR )
            Set ( NUM_ERR, NUM_ERR + 1 )
```

- Cada trozo es una transacción; si el llamador ya tuviera una, sería una sola. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/como-gestionar-las-transacciones))
- 1000 es orientativo: cuenta operaciones, no registros (cada alta con sus actualizaciones suma). ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/como-optimizar-transacciones-grandes))
- Lánzalo en 2º plano para no bloquear al usuario, o en 4º si no hace falta respuesta. (vERP: Proceso VTA_FAC_G_PRE_FAC_TO_FAC_ENV_VFT_2P)
- El calculador debe saltarse lo ya procesado, para poder relanzar tras un fallo parcial.
- Importación masiva: valora quitar índices y regenerarlos al final. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/base-de-datos-optimizar-migraciones-de-datos))

## 9. Cesta: unir listas sin repetir

```
Cesta: crear cesta local ( PED_G@app_dat, .ped )
Cargar lista ( PED_G@app_dat, EST, "P", , , )
    Cesta: agregar lista a la cesta ( .ped )
Cargar lista ( PED_G@app_dat, EST, "R", , , )
    Cesta: agregar lista a la cesta ( .ped )
Cesta: procesar ( .ped )
    Añadir lista a la salida
```

- Es la forma de sacar una lista de su subproceso. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/cestas))
- Convertir una ficha en lista de uno: agregar la ficha y procesar la cesta. Útil para informes. ([doc](https://doc.velneo.com/velneo-vtutor/tutores-de-objetos-basicos/tutor-de-cestas-de-la-compra))
- Excluir: `Cesta: quitar lista de la cesta`. Intersección: `Cesta: cruzar lista de la cesta`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/cestas))
- Recoger fichas recién creadas en un bucle: `Cesta: agregar ficha a la cesta` dentro de `Alta de ficha` (vERP: Proceso APU_C_GEN_VTO_COB).

## 10. Copiar cabecera y líneas

Origen ficha de `PED_G`:

```
Rem ( Duplicar el pedido con sus líneas )
Forzar transacción
Set ( PED_NUE, 0 )
Tubo de ficha ( PED_G_DUP@app_dat )
    Set ( PED_NUE, #ID )
    Añadir ficha a la salida
If ( PED_NUE = 0 )
    Finalizar proceso
Crear manejador de objeto ( tub, Tubo de lista PED_LIN_DUP@app_dat, , )
Set variable local del objeto ( tub, PED, PED_NUE )
Cargar plurales ( PED_LIN )
    Añadir lista al objeto ( tub )
Disparar objeto ( tub, 1º plano: local (síncrono), )
    Libre
```

- `Cargar plurales` va al nivel del pedido **original**. Dentro del tubo de ficha, los plurales serían los del nuevo, vacíos. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/tubos))
- El tubo `PED_LIN_DUP` lleva una variable `PED` con un capilar al campo cabecera de la línea. Evita `Tubo de lista inducido`, que en 3º plano no actualiza el maestro. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/tubos))
- El tubo de ficha entra en el subproceso siempre, haya creado o no registro: por eso se comprueba el ID. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/tubos))
- No copies campos de estado, numeración ni auditoría: deja que actúen los contenidos iniciales. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/tubo-de-ficha))
- Con campos objeto usa tubo, no `Crear copia de ficha en memoria`: la copia comparte el objeto con el original. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/fichas))
- Combina tubo de ficha por manejador y cesta para listas (vERP: Proceso PLF_W_DUP_LIN).

## 11. Borrado seguro

Origen ficha de `PED_G`:

```
Rem ( Validar )
If ( #EST = "F" )
    Set ( ERR, 1 )
    Set ( MSG, "Pedido facturado: no se puede eliminar" )
    Finalizar proceso
Set ( PED, #ID )
Forzar transacción
Cargar plurales ( PED_LIN )
    Recorrer lista eliminando fichas
        Libre
Eliminar registro ( PED_G@app_dat, ID, Igual, PED, , )
    Libre
Set ( OK, 1 )
Leer registro ( PED_G@app_dat, ID, Igual, PED, , )
    Set ( OK, 0 )
If ( !OK )
    Deshacer transacción
    Set ( ERR, 1 )
    Set ( MSG, "No se ha podido eliminar el pedido" )
    Finalizar proceso
```

- Primero las líneas. Velneo no deja que el usuario borre un maestro con plurales ([doc](https://doc.velneo.com/velneo-vserver/funcionalidades/integridad-referencial)); la página no aclara si un proceso se comporta igual, así que no dejes huérfanos y comprueba el resultado.
- `Recorrer lista eliminando fichas` descuenta acumulados; «sin desactualizar» no, y además sigue lanzando los triggers de baja. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/listas))
- La comprobación final es prudencia de esta receta: un trigger de baja puede haber cancelado el borrado. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/salidaretornos))
- Pide confirmación en el llamador, nunca aquí. ([doc](https://doc.velneo.com/velneo-vserver/funcionalidades/sistema-transaccional))

## 12. Búsqueda en servidor

```
Crear manejador de objeto ( bus, Búsqueda PED_G_PDT@app_dat, , )
Set variable local del objeto ( bus, FCH_DES, FCH_DES )
Set variable local del objeto ( bus, FCH_HAS, FCH_HAS )
Disparar objeto ( bus, 3º plano: servidor (síncrono), OK )
    If ( sysListSize > 0 )
        Ordenar lista ( FCH )
        Añadir lista a la salida
```

- **[BP]** Compensa con varios componentes que se cruzan. Con uno solo, el 3º plano no aporta. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/base-de-datos-busquedas-en-el-servidor-cuando-y-como))
- **[LÍMITE]** Con varios componentes el orden no está garantizado: `Ordenar lista`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/busqueda))
- **[LÍMITE]** En «Entre límites», rellena siempre el inicial y el final. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/busqueda))
- (vERP: Proceso AMO_C_CON_ENT_FCH)

## 13. Función

```
Rem ( ART_PRE: precio de un artículo )
Rem ( Parámetro 1. ART: ID del artículo )
Rem ( Retorno: precio, o -1 si no existe )
Set ( RES, -1 )
Leer registro ( ART_M@app_dat, ID, Igual, ART, , )
    Set ( RES, #PRE )
Set dato de retorno ( RES )
```

- Un único `Set dato de retorno` al final, con valor de fallo inicial (vERP: Función AUX_ALT).
- Guardas para parámetros vacíos al principio (vERP: Función EXS_LOT).
- Que solo lea: la transacción de una función es terreno contradictorio en la documentación. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/funcion)) ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/como-gestionar-las-transacciones))
- Llamada: `fun:ART_PRE@proyecto.dat( #ART )`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/funcion))

## 14. Progreso

```
Cambiar título de la transacción ( "Cierre de pedidos" )
Set ( TOT, sysListSize )
Set ( HEC, 0 )
Recorrer lista lectura/escritura
    Modificar campo ( EST, "C" )
    Set ( HEC, HEC + 1 )
    Cambiar porcentaje realizado del proceso ( round( ( ( 100 * HEC ) / TOT ), 0 ) )
```

El título, antes de la primera escritura. Hay barra en 1º (barra de estado), 2º (panel) y 4º plano (panel de asíncronos). ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/basicos/transacciones-comandos))

## 15. Diferir al 4º plano

```
Pregunta ( ~PRG_REC@app_dat, OK, )
If ( !OK )
    Finalizar proceso
Crear manejador de objeto ( pro, Proceso SAL_REC_4P@app_dat, , )
Añadir lista al objeto ( pro )
Set variable local del objeto ( pro, EMP, $EMP_ID@app_dat )
Disparar objeto ( pro, 4º plano: servidor (asíncrono), )
    Libre
Mensaje ( ~MSG_REC_LAN@app_dat, Información, 10, )
```

- No hay retorno: no leas variables después. El calculador debe dejar rastro en una tabla (hecho, fallo, motivo). ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/objeto-grupo-de-comandos))
- La cola es secuencial: un proceso largo retrasa a los demás. ([doc](https://doc.velneo.com/velneo-vserver/funcionalidades/colas-de-procesos-en-4o-plano))
- (vERP: Proceso AUX_C_CAL_SAL_APU)
