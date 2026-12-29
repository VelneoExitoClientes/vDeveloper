---
name: velneo38-bp-verp
description: Patrones de programación de vERP, el ERP de referencia de Velneo, y cómo ampliarlo sin tocarlo. Cubre herencia, puntos de inserción, tablas de extensión, personalización de objetos, permisos con PRM_USR, arranque AUTOEXEC, multiempresa, numeración de documentos, estadísticas, baja lógica y auditoría. Úsala al trabajar en una solución que hereda de vERP, al personalizar vERP para un cliente o un sector, o cuando busques un ejemplo real y probado de cómo resolver en Velneo un documento con líneas, un maestro o un proceso de gestión.
---

# vERP: aprender de él y ampliarlo

vERP_2 tiene unos 7.500 objetos en dos proyectos: datos (`vERP_2_dat`) y aplicación (`vERP_2_app`). Sirve para dos cosas distintas:

- **Como base** de la que hereda la solución del cliente → primera parte.
- **Como ejemplo** de cómo se resuelve algo en Velneo → segunda parte y [references/patrones.md](references/patrones.md), con código real.

Lo observado corresponde a la versión 37.0 de vERP_2. Comprueba siempre en la versión instalada.

## Primera parte: ampliar vERP sin modificarlo

### Reglas imprescindibles

1. **[BP] No toques los proyectos de vERP: hereda.** Crea una solución con tu aplicación y, si hace falta, tus datos. Así actualizas vERP sin perder tu trabajo. ([doc](https://doc.velneo.com/velneo-verp/manual-del-programador))
2. **[BP] Alias en tus proyectos, siempre.** Sin él no funciona la personalización de objetos. ([doc](https://doc.velneo.com/velneo-verp/manual-del-programador))
3. **[LÍMITE] Se hereda hacia un solo lado.** Tu proyecto ve los objetos de vERP; vERP no ve los tuyos, y dos proyectos hermanos no se ven entre sí. ([doc](https://doc.velneo.com/velneo-vdevelop/herencia)) Para que vERP muestre algo tuyo hace falta un punto de inserción.
4. **[LÍMITE] Una instancia de aplicación no puede heredar dos instancias del mismo proyecto de datos.** Con herencias en rombo, todo acaba trabajando contra una sola. ([doc](https://doc.velneo.com/velneo-vdevelop/herencia))
5. **[BP] Si copias el marco `AUTOEXEC`, conserva las llamadas a los procesos de arranque.** Cargan las variables y la configuración de las que depende todo. Para cambiar la imagen se copian juntos `AUTOEXEC`, `APP_ICO` e `INI_ERP`. ([doc](https://doc.velneo.com/velneo-verp/manual-del-programador))

### Qué mecanismo usar

| Quieres… | Usa… | No… |
|---|---|---|
| Añadir campos a una tabla de vERP | Tabla de extensión en tu proyecto de datos | Añadir el campo a la tabla de vERP |
| Añadir una opción a una toolbar o menú | Acción tuya con subobjeto inserción sobre `…_INS` o `…_INS_TAB` | Editar la toolbar |
| Añadir, ocultar o sustituir una pestaña, control o columna | Personalización de objetos (`PRS_OBJ_W`) | Copiar el formulario entero |
| Cambiar por completo un formulario que no está en una pestaña | Objeto nuevo tuyo y sustitución por personalización | Modificar el original |
| Mostrar una pestaña según un campo del registro | Pre-inicializado de tu subformulario con `Set retorno proceso = NO` | Una condición en el formulario de vERP |
| Restringir una opción a ciertos usuarios | Etiqueta en el diccionario de permisos y `PRM_USR` | Comparar el nombre del usuario |
| Cambiar colores o estilo | Registros CSS (`CSS_W`) | Estilos fijos control a control |
| Un informe nuevo | Definición de informes (`INF_DEF_W`), un proceso y una acción con inserción | Modificar el informe estándar |

([doc](https://doc.velneo.com/velneo-verp/manual-del-programador))

### Puntos de inserción

Cada toolbar de vERP termina con dos acciones vacías con el estilo «Punto de inserción»: `VTA_FAC_G_INS`, sin origen, y `VTA_FAC_G_INS_TAB`, con origen en la tabla (vERP: toolbar VTA_FAC_G_MEN). Los menús de documento tienen además los suyos, por ejemplo `VTA_PRE_G_OPC_INS_FIN`.

**[LÍMITE]** Tu acción debe tener **el mismo origen** que el punto elegido. Si actúa sobre la ficha o la selección, `_INS_TAB`; si no, `_INS`. ([doc](https://doc.velneo.com/velneo-verp/manual-del-programador))

**[BP]** Si tu propia aplicación va a ser heredada, pon esos dos puntos en todas tus toolbars y menús. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-organizacion/proyectos-proyecto-de-aplicacion-1-marco-modulos-submodulos-y-nivel-funcional))

### Tablas de extensión

- **[LÍMITE]** Solo sobre maestro normal con clave numérica. El manual de vERP admite también el arbolado, pero la ficha de tabla dice que no está soportado: no lo uses. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla)) Nunca sobre submaestro ni histórico, aunque el editor lo permita. ([doc](https://doc.velneo.com/velneo-verp/manual-del-programador)) Por tanto, las líneas y documentos de tipo histórico no se amplían así.
- En el formulario hay dos montajes y cada uno pide unos valores en alta, baja y modificación de la ficha principal: con origen en la tabla de vERP, 10/5/10; con origen en tu extensión, 11/4/11. Con otros valores los registros se crean o borran mal. ([doc](https://doc.velneo.com/velneo-verp/manual-del-programador))
- Si necesitas menú de botón en los punteros de la extensión, usa el segundo montaje: la documentación reconoce que en el primero no funciona. ([doc](https://doc.velneo.com/velneo-verp/manual-del-programador))

## Segunda parte: patrones que merece la pena copiar

Resumen; el código está en [references/patrones.md](references/patrones.md).

| Problema | Cómo lo resuelve vERP | Dónde mirar |
|---|---|---|
| Permisos | Etiquetas por excepción asignadas a grupos | función `PRM_USR` |
| Arranque | Manejadores mínimos que delegan en procesos; un viaje al servidor | `AUTOEXEC`, `AUTOEXEC_PRE_INI` |
| Multiempresa con divisiones | Empresa arbolada y búsqueda entre límites hasta `ZZZZZZ` | tabla `EMP_M` |
| Valores por defecto en cascada | `choose()` de cliente a división a empresa | `VTA_FAC_G`, campo `SER` |
| Cambio de tipos de IVA | Porcentaje actual, anterior y fecha de cambio; el documento guarda el suyo | `VTA_FAC_G`, campo `POR_IVA_GEN` |
| Numeración al facturar | Función llamada desde el trigger cuando el documento pasa a definitivo | `SIG_NUM_DOC` |
| Estadísticas mensuales | Actualización condicionada por mes, con el registro asegurado antes | `VTA_FAC_G`, `EST_CMR_ALT` |
| Cabecera que cambia y líneas que la copian | Trigger posterior con variables `_CHG` | `VTA_FAC_G`, trigger M3 |
| Registro que ya no puede cambiar | Trigger anterior con `:isModified()` y `Set retorno proceso = NO` | `VTA_FAC_G`, trigger M1 |
| Baja lógica | `OFF`, `OFF_TIM`, `OFF_USR` e índices condicionados a `#OFF = 0` | casi todas las tablas |

## Visto en vERP, no copiar

vERP lleva muchos años de desarrollo y tiene restos. No los tomes como norma:

- Procesos con variables que no se usan: `VTA_FAC_G_ABO` declara 22 y su código no emplea ninguna.
- Bloques repetidos: el trigger M1 de `VTA_FAC_G` calcula dos veces la misma cadena QR.
- Condiciones con varios `|` sin agrupar. Funcionan mientras solo haya `|`; con un `&` cambian de sentido.
- Objetos sin descripción: 957 acciones, 290 formularios, 190 procesos y 89 tablas.
- Unas setenta tablas sin sufijo de módulo.
- Objetos marcados como «Deprecated» que siguen en uso, como `FAC_T` y `FAC_LIN_T`.
- Claves de servicios externos copiadas a variables globales del cliente. En código nuevo, las credenciales se quedan en el servidor: ver `velneo38-bp-integraciones`.

## Errores típicos de una IA

- Modificar un objeto de vERP «porque es una línea»: se pierde en la siguiente actualización.
- Copiar un formulario completo para añadir un campo.
- Crear una tabla de extensión sobre un histórico.
- Crear una tabla propia con sufijo `_G`, `_C`, `_M`, `_T` o `_W` y chocar con una futura de vERP.
- Inventar tablas o campos «que un ERP debería tener». Compruébalo en la solución: `ENT_M` guarda clientes, proveedores y comerciales; no hay tabla de clientes.
- Definir un permiso en positivo (`puede.ver.paises`) y obligar a configurarlo a todos los grupos.

## Comprobación final

- [ ] No he modificado ningún objeto de los proyectos de vERP.
- [ ] El mecanismo elegido es el más ligero de la tabla que sirve.
- [ ] Los puntos de inserción tienen el mismo origen que mi acción.
- [ ] Mis tablas y globales llevan un sufijo que vERP no usa.
- [ ] Mis permisos nuevos están en el diccionario y definidos por excepción.
- [ ] Probado entrando con mi aplicación, no con la de vERP.
