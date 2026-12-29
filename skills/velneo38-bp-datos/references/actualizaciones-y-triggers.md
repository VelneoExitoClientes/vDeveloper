# Actualizaciones y triggers

## Índice

1. Cuál usar. 2. Actualizaciones. 3. Orden de ejecución. 4. Qué se puede en cada trigger. 5. Reglas de triggers. 6. Propagar a plurales. 7. Acumulador que aún no existe. 8. Bloqueos y transacciones.

## 1. Cuál usar

Antes de escribir código en un evento de tabla, comprueba si sale con una actualización condicionada. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-actualizaciones))

| Caso | Solución |
|---|---|
| Sumar, contar o llevar stock en un registro enlazado | Actualización `Acumulado` |
| Copiar el último valor a un maestro | Actualización `Absoluto` y la baja resuelta aparte, o un singular de plural |
| Validar e impedir la operación | Trigger Anterior |
| Rellenar campos de la propia ficha | Contenido inicial; si no llega, trigger Anterior |
| Cambiar muchos registros plurales | Trigger Posterior |
| Avisar al usuario | No es un trigger: va en la interfaz |

([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-actualizaciones)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger))

## 2. Actualizaciones

- **[LÍMITE] Se define solo la acción del alta.** En una modificación el motor aplica la diferencia y en una baja, la inversa. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/actualizacion))
- **La condición también es reversible:** si deja de cumplirse, se resta lo sumado. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-actualizaciones))
- **Modos.** `Acumulado`: numérico, o fecha (suma días) y hora o tiempo (suman segundos). `Absoluto`: sustituye el valor. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/actualizacion)) En el JSON del proyecto aparecen como `Acumular` y `Valor absoluto`. (vERP: TABLA VTA_PED_LIN_G)
- **Solo se dispara si cambia un campo que interviene en su condición o su fórmula.** Si depende de un dato externo, ese cambio pasará inadvertido. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/actualizacion))
- **Variables locales de tabla en la condición:** dales valor en el trigger Anterior o Interno. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/actualizacion))
- **[LÍMITE] No crees ciclos** (A actualiza B, B a C y C a A). ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-actualizaciones))
- **[LÍMITE] No actualizan tablas en memoria desde tablas en disco.** ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/actualizacion))
- **[LÍMITE] Un trigger no puede modificar el registro que acaba de tocar una actualización de la misma tabla.** Si el maestro necesita algo más, ponlo como otro componente de la actualización o en un trigger del propio maestro. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger))

Una actualización con varios componentes hacia la cabecera:

```
Campo enlazado: VTA_PED
  Componente     Condición               Modo        Fórmula
  NUM_LIN                                Acumulado   1
  BAS_GEN        #REG_IVA_VTA = "G"      Acumulado   #IMP
  BAS_RED        #REG_IVA_VTA = "R"      Acumulado   #IMP
```
El esquema sale de (vERP: TABLA VTA_PED_LIN_G); los identificadores de los destinos son ilustrativos.

- **Stock con signo:** calcula la cantidad firmada en un campo, `choose(#MOV_TIP = "V", -#CAN, #CAN)`, y acumula ese campo. Una sola actualización sirve para compras y ventas. (vERP: TABLA MOV_G)
- **Estado de la cabecera sin código:** acumula líneas totales y líneas servidas, y compara ambos campos en el maestro. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-actualizaciones))

### `Absoluto` y las bajas

- **[LÍMITE] Al borrar el registro que puso el último valor, el destino no vuelve al anterior.** ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-actualizaciones))
- Soluciones: un trigger posterior a baja que busque el nuevo último, o sustituir el campo por un `Singular de plural`. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-actualizaciones)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/enlace))
- Condiciona por fecha para que un documento antiguo no pise uno reciente. vERP lo hace con el último precio de compra: `!(#FCH < #ART_PRV.FCH)`. (vERP: TABLA MOV_G)

## 3. Orden de ejecución

```
Trigger Anterior  ->  grabación en disco  ->  Trigger Interno  ->  actualizaciones  ->  Trigger Posterior
```
([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger))

En el Interno los totales de los maestros aún son los viejos; en el Posterior ya están al día. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger))

## 4. Qué se puede en cada trigger

| | Anterior | Interno | Posterior |
|---|---|---|---|
| Modificar campos de la ficha | Sí | **No se graba** | **No se graba** |
| Impedir la operación | Sí, es su sitio | `Set retorno proceso` actúa, pero es tarde | Igual |
| Preparar variables para actualizaciones | Sí | Sí | No, ya han pasado |
| Leer totales actualizados | No | No | Sí |
| Escribir en otras tablas | Desaconsejado: no se deshace | Posible | Es su sitio |
| Interfaz | No | No | No |

([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/actualizacion))

## 5. Reglas de triggers
- **[LÍMITE] `¿Ha cambiado la ficha?` va en el trigger anterior.** En el posterior la ficha ya está en disco y siempre dirá que no ha cambiado. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/fichas))

- **[LÍMITE] No modifiques la ficha en el Interno ni el Posterior.** Al depurar verás el valor cambiado en memoria y creerás que funciona, pero no se graba y el cliente se refresca mal. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger)) ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/eventos-de-tabla-o-triggers))
- **Valida y sal antes de tocar nada:**

```
Rem ( Trigger Anterior a alta )
If ( #CLT = 0 )
    Set retorno proceso = NO
    Finalizar proceso
Rem ( A partir de aquí, la ficha es válida )
If ( #NUM_DOC = 0 )
    Modificar campo ( NUM_DOC, ... )
```
Patrón de (vERP: TABLA VTA_FAC_G). `Set retorno proceso` no corta la ejecución por sí solo en el patrón de vERP: siempre va seguido de `Finalizar proceso`.

- **[LÍMITE] El `NO` no deshace otras escrituras.** Un contador consumido o un registro creado antes se quedan. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger))
- **Anterior a modificación, según el plano.** En 1P solo llega si la ficha cambió; en 3P se ejecuta para todas las recorridas en lectura/escritura. No uses "ha saltado el trigger" como "ha cambiado algo": pregunta por el campo. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger))
- **Interno y Posterior a modificación solo saltan si hubo cambio real.** ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger))
- **Pregunta por el cambio concreto** con `#CAMPO:isModified()` o el comando `¿Ha cambiado el campo?`, para no trabajar de más. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-de-campo)) (vERP: TABLA ASI_C)
- **[LÍMITE] Para cambiar la ficha desde un proceso, lánzalo con `Ejecutar proceso`.** Con `Disparar objeto` recibe otra ficha y los cambios se pierden. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger))
- **[LÍMITE] La ficha sigue bloqueada mientras dura el trigger.** Nada de llamadas HTTP ni recorridos enormes. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger))
- **[BP] Borra los triggers que se queden vacíos:** se evalúan igual en cada operación. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/eventos-de-tabla-o-triggers))
- vERP los nombra A, B o M (alta, baja, modificación) con 1 o 3 (anterior, posterior), y no usa los internos. **[vERP]** (vERP: TABLA MOV_G)

## 6. Propagar un cambio a los plurales

Dentro de `Recorrer lista`, `#` es la ficha recorrida, no la del trigger. Guarda antes el valor en una variable local.

```
Rem ( Trigger Posterior a modificación )
If ( #NOM_COM:isModified() )
    Set ( NOM_COM, #NOM_COM )
    Cargar plurales ( ... )
        Recorrer lista lectura/escritura
            Modificar campo ( ENT_REL_NAME, NOM_COM )
```

- Bien: así está en el trigger M3 de entidades. Mal, no copiar: el A3 de la misma tabla usa `#NOM_COM` dentro del recorrido y lee el campo de la ficha plural. (vERP: TABLA ENT_M)
- Antes de propagar, pregúntate si el dato debe estar copiado: leerlo por el enlace evita todo esto. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos))
- **Recálculos en cadena** (saldo arrastrado): cada ficha modificada vuelve a disparar sus triggers. vERP corta la cadena con un campo booleano que el Anterior pasa a variable local y pone a cero. (vERP: TABLA APU_C)

## 7. El acumulador que aún no existe

Una actualización modifica un registro enlazado: si no existe la fila de existencias de ese artículo y almacén, no hay dónde acumular. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/actualizacion))

vERP lo resuelve con una función en el trigger Anterior de alta y de modificación: (vERP: TABLA MOV_G) (vERP: FUNCIÓN EXS_ALT)

```
Cargar lista ( EXS_G, ALM_ART_EMP, ALM, ART, EMP )
    If ( ! sysListSize )
        Crear nueva ficha en memoria ( exs, EXS_G )
            Modificar campo ( ALM, ALM )
            Modificar campo ( ART, ART )
            Modificar campo ( EMP, EMP )
        Alta de ficha ( exs )
            Libre
```

- Va en el Anterior porque el enlace debe resolverse antes de las actualizaciones, aunque la doc desaconseja escribir ahí ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger)).
- Criterio: hazlo **después** de todas las validaciones. Si aun así se anula el alta, solo queda un acumulador a cero, que es inocuo. No extiendas la excepción a otras escrituras. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/trigger))

## 8. Bloqueos y transacciones

- Las transacciones las abre el sistema al modificar datos desde procesos nativos; no hay `BEGIN` ni `COMMIT` que escribir. En JavaScript sí hay que iniciarlas. ([doc](https://doc.velneo.com/velneo-vserver/funcionalidades/sistema-transaccional))
- **Formulario: bloqueo blando.** Dos usuarios editan la misma ficha; si tocan campos distintos se funden, y si tocan el mismo se graba el primero que guarda y el segundo recibe un error. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/bloqueo-blando-vs-bloqueo-duro))
- **Procesos y actualizaciones: bloqueo duro.** El motor reintenta y resuelve los abrazos de la muerte, pero transacciones largas sobre un mismo maestro (todas las líneas hacia una fila de totales) hacen cola. ([doc](https://doc.velneo.com/velneo-vserver/funcionalidades/sistema-de-bloqueos))
- **No escribas en una función nada que deba deshacerse con el proceso.** Una página dice que su transacción es siempre independiente; otra, que en 3P se integra en la del proceso (detalle en `velneo38-bp-procesos`). ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/funcion))
- **Importaciones masivas:** en 3P, sin índices, y regenerándolos al final. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/base-de-datos-optimizar-migraciones-de-datos))
- **El cliente puede ver datos desfasados unos segundos:** el refresco terciario tarda entre 10 y 20 s. ([doc](https://doc.velneo.com/velneo-vserver/funcionalidades/refrescos-terciarios))
