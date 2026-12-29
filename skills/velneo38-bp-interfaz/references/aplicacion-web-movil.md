# Acciones, menús, marco, textos, CSS, Web, móvil e informes

Léelo al montar la navegación de una aplicación, cambiar su aspecto, traducirla, imprimir o ejecutarla en Web o móvil. Marcas como en SKILL.md.

## 1. Acciones

- **[LÍMITE]** «Disparar objetos» encadena objetos: la salida de uno es la entrada del siguiente. Búsqueda → rejilla encaja ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/accion)). La ficha se abre con el formulario de modificación de la rejilla, no añadiéndolo a la cadena.
- **[LÍMITE]** Se muestra el último objeto de la cadena, y uno sin salida la corta: no pongas nada detrás de un proceso que no devuelve lista. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/accion))
- Para que una opción de menú ejecute código del formulario, comando **«Disparar señal»** y conexión «Acción disparada» en ese formulario ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/conexion-de-evento)). Así la acción no sabe nada de la pantalla (vERP: acción VTA_FAC_G_LOC_CTT, manejador CTT_LOC de VTA_FAC_G).
- **[LÍMITE]** «Ventana: Cerrar» no puede cerrar la ventana desde la que se lanza ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/accion)).
- **[LÍMITE]** Los aceleradores no funcionan en un menú arbolado ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/accion)).
- **[BP]** Aceleradores: `Ctrl/Cmd + Letra`, y `Ctrl/Cmd + Shift + Letra` para la variante de la misma opción (`Ctrl+F` filtrar, `Ctrl+Shift+F` filtrar con formulario). En macOS no uses `Alt + Letra` con `&` en los textos. Evita `Ctrl+Alt+Letra`, que el sistema usa para caracteres, y las teclas de función ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/teclas-aceleradores)).
- Para activar u ocultar opciones por código: `Interfaz: habilitar acción`, `deshabilitar`, `mostrar` y `ocultar acción` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/acciones-comandos)). Ocultar una opción no es un permiso: compruébalo también en el objeto o el proceso.

## 2. Menús y toolbars

- **[LÍMITE]** Los menús en stock del menú principal actúan sobre las vistas, no sobre listas incrustadas en docks o toolbars ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/menu)). En un dock pon toolbar o botones propios.
- **[LÍMITE]** En las toolbars del marco, el tamaño de icono lo fija la última declarada ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/toolbar)). Usa el mismo en todas.
- **[LÍMITE]** El menú principal del marco muestra el icono **o** el nombre, nunca los dos: con icono, desaparece el texto. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/marco))
- **[LÍMITE]** En macOS el menú principal solo puede contener menús, no acciones sueltas, y las opciones repetidas no salen o salen desactivadas. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/menu))
- Los menús en stock marcados «(Obsoleto)» vienen de migrar la 37 y usan el filtro clásico. No los mezcles con los nuevos ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/menu)).
- **Inserción**: añade opciones o pestañas a un objeto heredado sin tocarlo; puede haber varias. **Reemplazo**: sustituye el objeto entero por otro del mismo tipo; exige que el original sea Personalizable y gana el nivel de herencia más alto ([inserción](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/insercion), [reemplazo](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/reemplazo)). Prefiere inserción: un reemplazo deja de recibir las mejoras del original.
- Contradicción: la [página de inserción](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/insercion) limita las acciones a menús; la [página de acción](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/accion) admite menús y toolbars. Pruébalo antes de diseñar con toolbars.

## 3. Marco

- **[LÍMITE]** Tiene que haber un marco `AUTOEXEC` para instanciar la aplicación ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/marco)).
- **[LÍMITE]** Formulario principal y docks: formularios **sin origen**, toolbars o cesta ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/marco)).
- **[LÍMITE]** `Set retorno proceso = NO` en Pre-Inicialización o Post-Inicializado del marco cierra la aplicación ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/marco)). vERP lo aprovecha: `PRE_INI` lanza un proceso y cierra si este devuelve `CRR_APL` (vERP: marco AUTOEXEC).
- **[LÍMITE]** Las variables locales del marco no se comparten entre manejadores ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/manejador-de-evento)). Usa variables globales en memoria.
- **[LÍMITE]** En el marco, un manejador no puede llamar a otro. El código común va en un proceso o una función. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos))
- Un dock tuyo con el mismo identificador que uno del `AUTOEXEC` heredado recibe los procesos que actuaban sobre aquel. Sirve para sustituirlo; por error, desconcierta. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/marco))
- Controlar el cierre de una vista: señal «Pre-vista cerrada» del marco, antes de cerrar, o «Vista cerrada», después. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/sub-objetos-de-vistas-de-datos/conexion-de-evento)) Cancelar el cierre de la aplicación: On close del marco. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos))
- **[LÍMITE]** La posición y la visibilidad inicial de un dock solo valen la primera vez; después manda lo guardado por usuario ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/marco)). Para forzarlo, `Interfaz: mostrar el dock` y `Interfaz: ocultar el dock` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/ventana-principal)).
- **[LÍMITE]** Los docks dan problemas en Linux con Wayland ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/marco)).
- Marco distinto por perfil: proceso `ON_INIT_CLIENT` con `Establecer marco` ([tutor](https://doc.velneo.com/velneo-vtutor/tutores-de-procesos-y-manejadores-de-evento-avanzados/tutor-de-cambio-de-marco)).
- **[vERP]** Manejadores del marco mínimos que llaman a un proceso: `AUTOEXEC_PRE_INI` y `AUTOEXEC_POS_INI`. Ahí se aplican menú, animación, título, formulario de inicio y, al final, el tema CSS. Lo que el usuario no espera va en segundo plano (vERP: marco AUTOEXEC, proceso AUTOEXEC_POS_INI).
- **[vERP]** Señales de desconexión y reconexión conectadas para avisar al usuario, y limpieza de temporales en On close (vERP: marco AUTOEXEC).

## 4. Textos, constantes e idiomas

- Los textos por idioma viven en Nombre, tooltips y constantes. El control «Nombre de campo» muestra el nombre del campo en el idioma en curso ([proyecto](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion-1), [nombre de campo](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/controles-de-visualizacion/nombre-de-campo)). Un literal dentro de una fórmula no se traduce nunca.
  - Mal: `"Se ha modificado el control"` escrito en el manejador (visto en vERP, no copiar: formulario ART_M, BTN_ACE_PRE).
  - Bien: `~AVI_CAM_CTL@MI_APP`.
- Mensaje con datos: constante con marcador y `replaceString( ~ERR_SUP_REG_PLU@MI_APP, "%1", PLU )` (vERP: formulario ENT_M, manejador BTN_SUP). Concatenar trozos impide traducir bien.
- **[LÍMITE]** En una constante leída por fórmula, `\n` no salta de línea: usa la etiqueta HTML ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/constante)).
- **[LÍMITE]** Los menús en stock solo vienen en español e inglés; los demás idiomas necesitan un fichero externo `.qm` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/menu)).

## 5. CSS, iconos y modo oscuro

- **[BP]** CSS antes que paletas y fuentes de proyecto: al copiar un objeto a otro proyecto, estas no se reasignan. `Interfaz: establecer paleta` podrá desaparecer ([proyecto](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion-1), [control](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/control)).
- `Interfaz: establecer hoja de estilo filescript` para hojas en fichero; `Interfaz: establecer hoja de estilo CSS` para fórmulas cortas. En fórmula, las comillas internas se escriben `\c` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/control)).
- **[LÍMITE]** Es CSS de Qt, no de navegador: los selectores son clases como `QPushButton`, `QLineEdit` o `VCMapRejillaTableView` ([lista de clases](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/control/ejemplo-de-css)). No hay flexbox ni grid: la colocación la hacen los layouts.
- **[LÍMITE]** Una CSS aplicada al marco no llega a los objetos disparados desde los manejadores del propio marco ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/control)).
- **[LÍMITE]** Una condición de estilo de rejilla gana a la CSS ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/rejilla/propiedades-de-columna)).
- **[BP]** Iconos propios de 64 o 96 px ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/imagenes)). Los de los menús en stock son gris `#808080` para que se lean en claro y en oscuro; usa el mismo tono ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/menu)).
- **Aspecto claro u oscuro**: el usuario lo elige en Ver/Personalizar/Aspecto. El estilo `windowsvista` no admite el oscuro ([doc](https://doc.velneo.com/velneo/funcionalidades-comunes/cambiar-el-aspecto)). La [página de menú](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/menu) limita el menú en stock Aspecto a macOS y la [de movilidad](https://doc.velneo.com/velneo-vclient/movilidad) dice que iOS desactiva el oscuro, mientras que la de aspecto los da por soportados: pruébalo en cada plataforma.
- No escribas colores fijos si quieres los dos modos. Deja los roles de paleta o define dos hojas.
  - Visto en vERP, no copiar: texto `#333333` y `#000000` fijo en el control (vERP: formulario ENT_M, NOM_COM; DOC_W_MEN, TXT_TIT). En fondo oscuro no se lee.
- **[vERP]** Dos temas por usuario, claro y oscuro, aplicados con una función al arrancar (vERP: proceso AUTOEXEC_POS_INI, función APL_TEM).

## 6. Velneo Web

| Tema | Qué pasa | Qué hacer |
|---|---|---|
| Acceso | Solo HTTPS y navegador con JSPI: Chrome o Edge 137, Safari 27, Firefox 153; se recomienda Chrome ([doc](https://doc.velneo.com/velneo/velneo-web/plataformas-y-navegadores-compatibles)) | Dilo en los requisitos |
| Carga de datos | Asíncrona; «Al inicializar» actúa como «Al mostrar la primera vez» ([doc](https://doc.velneo.com/velneo-vclient-web)) | No supongas listas llenas al abrir |
| Impresión | Siempre genera un PDF en otra pestaña; la vista previa muestra un botón «Previsualizar» ([doc](https://doc.velneo.com/velneo-vclient-web)) | No diseñes flujos que dependan de la impresora |
| URL externas | El visor HTML no puede cargarlas ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/controles-de-visualizacion/visor-html)) | `Abrir nueva pestaña en navegador Web` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/sistema/ejecucion-web)) |
| Peticiones HTTP | Sujetas a CORS ([doc](https://doc.velneo.com/velneo/velneo-web/cors-para-llamadas-xmlhttprequest)) | Hazlas en un proceso en tercer plano |
| Sistema | Sin TCP/IP, puerto serie, geoposición, audio ni registro ([doc](https://doc.velneo.com/velneo/velneo-web/acceso-a-recuros-del-sistema)) | Llévalo al servidor o deja la función solo en escritorio |
| Disco | Las sendas son las del entorno del navegador ([doc](https://doc.velneo.com/velneo/velneo-web/acceso-a-recuros-del-sistema)) | No escribas en `C:\` |
| `localStorage` | No puede pasar de 10 MB; se borran los ficheros más antiguos ([doc](https://doc.velneo.com/velneo-vclient-web)) | No guardes ahí nada que deba durar |
| Barra de título | Sigue el tema del sistema; no admite CSS ([doc](https://doc.velneo.com/velneo/velneo-web/interfaz)) | No la uses para tu marca |

- Contradicción: la página de [ejecución Web](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/sistema/ejecucion-web) dice que el visor HTML no es funcional en Web; la del [visor HTML](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/formulario/controles-de-visualizacion/visor-html), que sí con contenido propio servido desde la aplicación. La segunda es más detallada: contenido propio sí, URL externas no.
- `web.velneo.com` desaparecerá; usa la página `/login` del servicio HTTPS de vServer ([doc](https://doc.velneo.com/velneo-vclient-web)).
- **Accesibilidad**: hay que activarla con `appArgs=accessibility`. Los botones solo con icono salen sin nombre, y las rejillas, sin rol ([doc](https://doc.velneo.com/velneo-vclient-web)). Da texto a los botones importantes.
- vERP abre el documento en otra pestaña cuando corre en Web, desde On show (vERP: formulario COM_FAC_G_IA_FIC_DET, manejador ON_SHW). Funciona, pero On show se repite: controla que no abra dos.

## 7. Móvil

- Marco en modo SDI, layouts en todos los formularios y altos por defecto ([doc](https://doc.velneo.com/velneo-vclient/movilidad)).
- Botones de unos 9 mm, CSS en píxeles y sin ventanas emergentes ([doc](https://doc.velneo.com/velneo-vclient/movilidad)).
- **[LÍMITE]** No funcionan: drag and drop, Tecla pulsada, visor HTML y, en iOS, los informes ([doc](https://doc.velneo.com/velneo-vclient/movilidad)).
- Mantener pulsado equivale a doble click en rejillas ([doc](https://doc.velneo.com/velneo-vclient/movilidad)). No lo uses para borrar.
- **[BP]** Listas en QML mejor que rejillas anchas ([doc](https://doc.velneo.com/velneo-vclient/movilidad)).
- **[vERP]** Pantallas aparte para móvil, con sufijo `_MOV` y su propia carpeta, en vez de una para todo (vERP: acción ENT_M, formulario ENT_M_MEN_MOV).

## 8. Informes: cuál elegir

| Necesidad | Objeto |
|---|---|
| Listado fijo que solo cambia el programador | Informe ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/informe)) |
| Factura o documento que el cliente quiere retocar | Informe personalizable ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/informe-personalizable)) |
| Ver datos en pantalla, ordenar y filtrar | Rejilla, no un informe |

- **[LÍMITE]** Los dos se alimentan de una **lista**. Para imprimir una factura, carga la lista de sus líneas y lee la cabecera por el maestro; así lo hace vERP (vERP: formulario VTA_FAC_G, manejador IND_DEF_PRT).
- **[LÍMITE]** La presentación preliminar del informe necesita un controlador de impresora instalado ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/informe)).
- **[BP]** Fuentes escalables (TrueType) que existan en todos los sistemas; nunca la fuente del sistema ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/informe)).
- El personalizable es un XML. Guárdalo en un campo objeto texto de una tabla y pásalo como fórmula a los comandos `Informe personalizable: …`: todos los puestos ven la misma versión ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/informe-personalizable)). Si lo dejas en disco local, cada usuario tendrá la suya.
- Guarda la ficha antes de imprimir: el informe lee de disco, no del formulario ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/formularios-comandos)).
