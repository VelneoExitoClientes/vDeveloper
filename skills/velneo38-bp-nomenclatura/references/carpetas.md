# Organización en carpetas

Fuentes: criterio general ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-organizacion/organizacion-de-carpetas)), proyecto de datos ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-organizacion/proyecto-de-datos-1-carpetas-esquemas-tablas-e-indices-complejos)), proyecto de aplicación ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-organizacion/proyectos-proyecto-de-aplicacion-1-marco-modulos-submodulos-y-nivel-funcional)).

**[BP]** Se organiza por funcionalidad, no por tipo de objeto, y con la misma estructura en datos y aplicación. Así un módulo se copia a otro proyecto con un solo copiar y pegar.

## Proyecto de datos

Un nivel por módulo (y submódulo si hay muchos objetos). Dentro, por este orden:

1. Esquemas
2. Tablas
3. Tablas estáticas
4. Índices complejos
5. Variables globales
6. Objetos de ejecución: procesos, funciones, búsquedas, tubos

Al mismo nivel que los módulos:

- **Maestros**: los comunes a varios módulos.
- **Recursos**: lo genérico. Las constantes van en subcarpetas por uso (errores, mensajes, preguntas, textos).

vERP usa en datos: Configuración, Contabilidad, CRM, Ecosistema, Gestión, TPV, IA, Maestros, Recursos.

## Proyecto de aplicación

1. **Marco**, la primera si hay `AUTOEXEC`: arranque, barra de menú, docks, formulario principal, menú general.
2. Un nivel por módulo → submódulo → **una carpeta por tabla**.
3. Las líneas de detalle cuelgan de la carpeta de su cabecera.

vERP usa en aplicación: Marco, Configuración, Contabilidad, Gestión, Móvil, Maestros, Recursos.

## El semáforo: dentro de cada tabla

Tres carpetas. Dentro, por tipo en este orden y cada tipo por orden alfabético.

**Roja, interfaz**

1. Menú
2. Formularios principales de edición
3. Subformularios, en el orden de las pestañas
4. Formularios específicos
5. Formularios QML
6. Alternadores de lista
7. Multivistas
8. Rejillas, y después rejillas avanzadas
9. Árboles, casilleros, ComboViews, ListViews, ViewFlows, listas QML
10. Gráficos, informes y esquemas con objetos visuales

**Amarilla, ejecución**

1. Búsquedas, localizadores, lupas, cestas
2. Procesos, funciones
3. Tubos de ficha, tubos de lista
4. Colas, impresoras lógicas
5. Protocolos TCP/IP, dispositivos serie, librerías externas, ficheros adjuntos

**Verde, acciones**

1. Acción que ejecuta el menú
2. Menús de botón: una subcarpeta por menú, con el menú y sus acciones
3. Toolbars: toolbar, menú, sus acciones y sus puntos de inserción

No todas las tablas necesitan las tres. Las subcarpetas de más se crean cuando un tipo tiene muchos objetos, no antes.

## Dos documentos oficiales no coinciden del todo

El manual del programador de vERP ([doc](https://doc.velneo.com/velneo-verp/manual-del-programador)) describe otra variante: en datos, primero por tipo de objeto y luego por módulo; en aplicación, interfaz en púrpura. Las guías de organización citadas arriba proponen módulo primero y rojo, y vERP_2 hoy está por módulos. Para un proyecto nuevo, sigue las guías de organización.

## Iconos de carpeta

**[BP]** El mismo icono para lo mismo en todos los proyectos: se reconoce el contenido sin leer.

| Icono | En datos ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-organizacion/proyecto-de-datos-1-carpetas-esquemas-tablas-e-indices-complejos)) | En aplicación ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-organizacion/proyectos-proyecto-de-aplicacion-1-marco-modulos-submodulos-y-nivel-funcional)) |
|---|---|---|
| Objetos 1 | Tablas | Módulos, y cada tabla dentro de ellos |
| Objetos 3 | Variables globales; carpeta Maestros | Tablas maestras comunes |
| Objetos 4 | Esquemas | |
| Objetos 5 | Índices complejos | Tablas de configuración |
| Objetos 8 | Constantes | |
| Objetos 9 | Tablas estáticas | |
| Recursos | Carpeta Recursos | |
| Marco | | Carpeta Marco |
| Interfaz, General, Acciones y Menús | General: procesos, funciones, búsquedas, tubos | Roja, amarilla y verde del semáforo |
