# Listas: rejillas, otros visores, búsquedas, lupas y localizadores

Léelo antes de crear o tocar un objeto que muestre o busque registros. Marcas como en SKILL.md. Los índices que hacen falta están en `velneo38-bp-datos`; la caché y los planos, en `velneo38-bp-rendimiento`.

## 1. Qué objeto de lista elegir

| Necesidad | Objeto | Límite que importa |
|---|---|---|
| Tabla normal, ordenar, totales, editar en celda | Rejilla | En la 38 ya ofrece agrupación, subtotales y filtros desde su panel de configuración ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/rejilla)) |
| Bandas, columnas fijas, agrupamientos fijados por el programador | Rejilla avanzada ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/rejilla-avanzada)) | Otras propiedades y comandos; no es una rejilla «mejor» |
| Fichas en mosaico | Casillero ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/casillero)) | Se carga solo al inicio; no pongas en él gráficos ni visor HTML con URL |
| Jerarquía de una tabla arbolada | Árbol ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/arbol-visor-de-tablas)) | Con estilo Optimizado carga por niveles |
| Lista más detalle sincronizados | Multivista ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/multivista)) | En modo árbol solo pinta ID y NAME, y On close no funciona |
| Lista desplegable filtrada | ComboView ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/comboview)) | Va en una vista de datos |
| Varias vistas de la misma lista | Alternador ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/alternador-de-lista)) | Hasta 10 objetos |
| Repasar fichas una a una | Bloc de formularios ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/bloc-de-formularios)) | Los eventos de apertura no saltan al cambiar de ficha |
| Acumular registros elegidos | Cesta ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/cesta)) | En memoria y por sesión; necesita rejilla |
| Lista muy visual en móvil | Lista QML ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/lista-qml)) | Se programa en QML: exige `theListView`, `theListModel` y la señal `selectionChanged` |
| Cifras | Gráfico ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/grafico)) | Entrada lista: llévale los datos ya agregados |

- **[vERP]** Maestro y detalle: multivista con la rejilla, el formulario y un «Proceso sincronizador» que pasa de la fila a la ficha (vERP: multivista ENT_M).

## 2. Rejilla

### Columnas

- **[BP]** Estilo Optimizado en la columna para singular de plural, indirecto y hermano contiguo. Los punteros a maestro ya se piden en segundo plano ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/carga-de-registros-en-objetos-de-lista/rejillas/rejillas-campos-punteros-a-singular)).
- **[BP]** Sin columnas de campos objeto (imágenes, textos largos) en la rejilla de uso diario ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/carga-de-registros-en-objetos-de-lista/rejillas/campos-de-tipo-objeto)). Haz otra para verlos.
- **[LÍMITE]** Una columna con fórmula compuesta se ordena como texto: 10 sale antes que 9. Fija «Ordenar como» a Numérico, Fecha… ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/rejilla/propiedades-de-columna)).
- **[LÍMITE]** «Número de decimales» trunca, no redondea. Redondea en la fórmula ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/rejilla/propiedades-de-columna)).
- Icono de una enlazada a tabla estática: escribe `#ESTADO.ICON` a mano ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/rejilla/propiedades-de-columna)).
- Una sola columna con ancho «Máximo disponible»: el nombre. El resto, «Interactivo» (vERP: rejilla VTA_FAC_G, columna CLT_ENT).
- **[LÍMITE]** Para ocultar una columna, condición de visible; `Interfaz: ocultar` no sirve ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/control)). vERP lee la configuración en `PRE_INI`, la guarda en una variable y la condición lee la variable (vERP: rejilla VTA_FAC_G, columna EMP_DIV).

### Condiciones de estilo

- **[LÍMITE]** Si se cumplen varias, gana la de más arriba, y prevalece sobre la CSS. Para cambiar solo el texto, pon el fondo con alfa 0 ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/rejilla/propiedades-de-columna)).
- Son fórmulas por celda: aplícales las mismas precauciones que a las condiciones de visible.
- **[BP]** La rejilla se recalcula constantemente, incluso al pasar el ratón: ninguna condición debe leer registros. Los permisos, en una variable global en memoria, no leyendo su tabla. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/carga-de-registros-en-objetos-de-lista/rejillas/condiciones-de-activo-visible-y-color-en-columna))
- **[BP]** Muchos colores distintos: en vez de una fórmula por color, un campo que apunte a una tabla estática y muestre su dibujo. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/carga-de-registros-en-objetos-de-lista/rejillas/condiciones-de-activo-visible-y-color-en-columna))
- Visto en vERP, no copiar: condición `#ID = #ENT.DIR_PRI_ID`, que lee el maestro en cada celda, en vez del campo propio `#PRN` que usan las columnas vecinas (vERP: rejilla CTT_M_EML).

### Totales del pie

| Tipo de contenido | Úsalo |
|---|---|
| Fórmula acumulable 3er plano | Por defecto para sumas. Calcula en el servidor. No puede usar variables locales |
| Fórmula absoluta numérica | Contadores (`sysListSize`) o totales ya calculados en variables globales |
| Fórmula acumulable | Listas cortas, o si necesitas variables locales |
| Suma acumulada de toda la columna | Solo listas cortas |

Origen: [propiedades de columna](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/rejilla/propiedades-de-columna), [totales](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/carga-de-registros-en-objetos-de-lista/rejillas/totales).

- La precarga llega a unos 65.000 registros. Una suma de toda la columna obliga a pasar de ahí y leerlos todos ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/carga-de-registros-en-objetos-de-lista/rejillas/totales)).
- La página de totales propone calcularlos con un proceso en segundo plano que llama a otro en tercero y deja el resultado en variables globales en memoria. Choca con la [página de manejadores](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/manejador-de-evento), según la cual en una vista de datos el segundo plano se ejecuta en primero. «Fórmula acumulable 3er plano» cubre el caso simple sin programar nada.
- El total calculado queda en la variable local `ID_COLUMNA_FOOTER` (el identificador de la columna más `_FOOTER`) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/rejilla/propiedades-de-columna)).
- **[vERP]** Pie de 48 px, contador `sysListSize` en la columna del número e importes con acumulable en tercer plano (vERP: rejilla VTA_FAC_G).

### Edición en celda

- **[LÍMITE]** «Editable» se activa en la rejilla **y** en cada columna ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/rejilla)).
- **[LÍMITE]** Valida en «Edición pre-aceptada»: ahí `Set retorno proceso = NO` impide guardar. En «Edición aceptada» o «cancelada» ya no hay ficha en edición ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/conexion-de-evento)).
- **[LÍMITE]** Los campos de la fila en edición se leen y cambian dentro de `Interfaz: obtener la ficha en edición de la rejilla` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/vista-de-datos-comandos)):

```
Interfaz: obtener la ficha en edición de la rejilla
    If ( #VAL:isEmpty() )
        Interfaz: notificación ( ~ERR_VAL@MI_APP, .Por defecto, .Por defecto )
        Set retorno proceso = NO
        Finalizar proceso
```

- **[LÍMITE]** No bases la validación en Pierde foco: con Intro la ficha se graba sin que salte ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/conexion-de-evento)).
- Valores iniciales de una fila nueva, en «Edición iniciada» (vERP: rejilla CTT_M_EML, manejador EDT_INI). Mejor aún en el contenido inicial del campo si vale para todas las altas.
- Visto en vERP, no copiar: `Mensaje` en Edición pre-aceptada y en Pierde foco (vERP: rejilla CTT_M_EML). Mover el foco mientras se guarda provoca más pérdidas de foco.

### Comportamiento y menús

- Las propiedades «Permitir…» son fórmulas: vacía o distinta de 0 permite. Solo frenan al usuario en la interfaz; una configuración ya guardada se sigue aplicando ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/rejilla)).
- Agrupar y filtrar por columna exige permitirlo en la rejilla **y** en la columna ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/rejilla)).
- **Multiselección:** «Activada» pierde lo marcado al moverse con el teclado; «Avanzada» lo conserva. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/rejilla))
- «Simple-click dispara» abre la ficha con un solo clic. No lo combines con edición en celda ni multiselección sin probarlo. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/rejilla))
- **[BP]** El menú en stock «Lista extendida» es solo para supervisores: modifica campos, incluso privados, y exporta ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/menu)).
- Marca Privado en rejillas auxiliares: «Generar vista con otro visor» ofrece todos los objetos de lista públicos de la tabla ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/accion)).
- **[vERP]** Menú de contexto personalizado y único para todas las listas: alta, modificación, baja, filtros, ordenar, copiar, vistas y cestas (vERP: menú LST; lo usa la rejilla VTA_FAC_G).
- Visto en vERP, no copiar en proyectos nuevos: ese menú conserva «Filtros (Obsoleto)» y desactiva «Permitir filtros avanzados». No mezcles los filtros obsoletos con los nuevos: comparten acelerador ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/menu)).
- Alto 0 en cabecera y cuerpo es automático y es lo recomendado en móvil ([doc](https://doc.velneo.com/velneo-vclient/movilidad)).

### Leer la selección

```
Interfaz: procesar ( LST, Seleccionadas )
    If ( sysListSize )
        Recorrer lista solo lectura
            Set ( EML_TO, ( EML_TO + #VAL ) + "," )
```

Desde la propia rejilla, el control se deja vacío (vERP: rejilla CTT_M_EML, manejador EML). Comprueba siempre `sysListSize`: puede no haber nada seleccionado.

## 3. Búsquedas

- **[LÍMITE]** Una búsqueda resuelve índices y devuelve una lista. Cada componente se mezcla con lo anterior: Cruzar (y), Añadir (o), Quitar (menos), y puede llevar condición de activo ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/busqueda)). No es un `WHERE` libre: sin índice no hay componente.
- **[LÍMITE]** «Entre límites» necesita los dos límites resueltos ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/busqueda)). Si el usuario deja uno vacío, da un valor extremo o desactiva el componente.
- **[LÍMITE]** «Parte izquierda de la clave» solo usa las partes resueltas. Ojo al crearla en vDevelop: **entrar a editar una parte ya la deja resuelta**, aunque no escribas nada, y buscará ceros o vacíos. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/busqueda))
- En una acción no hay dónde poner `Ordenar lista`: intercala entre la búsqueda y la rejilla un proceso de lista a lista que ordene. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/busqueda))
- **[LÍMITE]** Tras cruzar no hay orden garantizado. Añade `Ordenar lista` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/busqueda)).
- **[LÍMITE]** Los parámetros viajan por variables locales con el **mismo identificador y tipo** en el formulario y en la búsqueda ([tutor](https://doc.velneo.com/velneo-vtutor/tutores-de-objetos-basicos/tutor-de-busquedas)). Si no coinciden, la búsqueda recibe vacío y no avisa.
- **[BP]** «Fórmula filtro» no sustituye a un índice: filtra registro a registro ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/busqueda)).

### ¿En el servidor?

- **[BP]** Con un solo componente, déjala en primer plano: el servidor resuelve igual y es más sencillo ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/base-de-datos-busquedas-en-el-servidor-cuando-y-como)).
- Con varios componentes, lánzala con el modo `3º plano: Búsqueda servidor (síncrono)`: las listas intermedias no viajan al cliente. El modo sale en un ejemplo de la [página de ficheros](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/sistema/ficheros) y es el que usa vERP (vERP: formularios DOC_W_MEN, ENT_M_MEN).
- Aviso: el apartado «Varios componentes» de la página de búsquedas en el servidor tiene hoy un texto que no corresponde (habla de importar datos y quitar índices), y la [página de Disparar objeto](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/objeto-grupo-de-comandos) no lista ese modo.

### Pantalla de búsqueda completa **[vERP]**

Formulario sin origen, `TXT_BUS`, filtros plegables y una vista de datos `LST` que arranca con un proceso que devuelve lista vacía (vERP: formulario DOC_W_MEN, manejador BUS):

```
Cesta: crear cesta local ( MI_TABLA@MI_DAT, .cesta )
Crear manejador de objeto ( bus, Búsqueda DOC_W@MI_APP )
Set variable local del objeto ( bus, TXT_BUS, TXT_BUS )
Disparar objeto ( bus, 3º plano: Búsqueda servidor (síncrono) )
    Cesta: agregar lista a la cesta ( .cesta )
Interfaz: procesar ( LST, Todas )
    Cortar lista ( 0 )
    Cesta: agregar a la lista en curso ( .cesta )
```

Comandos de cesta: [doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/base-de-datos/cestas).

- La cesta permite unir varias búsquedas sin duplicar registros en pantalla y sin recargar el formulario.
- Alternativa corta con una sola búsqueda: vista de datos búsqueda → rejilla y, al cambiar un filtro, `Interfaz: recalcular ( LST )` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/vista-de-datos-comandos)).
- Un único texto que busca por palabras, trozos y tablas relacionadas: componentes con mezcla Añadir y condición `! isEmpty(TXT_BUS)`, y otro de todo el fichero activo solo cuando está vacío (vERP: búsqueda ENT_M).
- Los filtros de tipo van después, como componentes Cruzar sobre índices condicionados (`ID_ES_CLT`, `ID_ES_PRV`), activos según su casilla (vERP: búsqueda ENT_M).
- Precio: cruzar con «Todo el fichero» de un índice condicionado grande trae muchos identificadores. Mide antes de copiarlo a tablas de movimientos.

## 4. Lupa

- **[LÍMITE]** Filtra una lista ya cargada, con fórmula **o** con proceso lista a lista, no con ambos. El resultado del proceso se cruza con la lista. Corre en primer o tercer plano ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/lupa)).
- Lupa: refinar lo que se ve. Búsqueda: traer solo lo necesario. Cargar una tabla entera para pasarle una lupa es leerla dos veces.
- Las variables locales también deben coincidir en identificador y tipo ([tutor](https://doc.velneo.com/velneo-vtutor/tutores-de-objetos-avanzados/tutor-de-lupas)).

## 5. Localizador

- **[LÍMITE]** No tiene entrada y devuelve una ficha; se usa para elegir un registro ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/localizador)).
- **[LÍMITE]** Los índices de palabras o de trozos no admiten subindexación en el localizador ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/localizador)).
- **[LÍMITE]** Las partes comunes de la subindexación se resuelven con constantes o variables, no con campos. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/localizador))
- Para elegir de una lista ya cargada, `Seleccionar ficha de la lista` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/localizadores)). vERP lo muestra solo si hay más de una: con una, la toma directamente; con ninguna, avisa (vERP: formulario VTA_FAC_G, manejador BTN_NOT).

## 6. Arrastrar y soltar

- El drop se programa con un proceso de origen lista; la ficha destino se lee como «Ficha drop» ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/drop)). No cuentes con él en móvil ([doc](https://doc.velneo.com/velneo-vclient/movilidad)): ofrece siempre un botón que haga lo mismo.
