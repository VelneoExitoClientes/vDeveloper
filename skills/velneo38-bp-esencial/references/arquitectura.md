# Arquitectura: componentes, proyectos, herencia e instancias

Léelo al crear una solución o un proyecto, al decidir dónde va un objeto, al tocar herencias o cuando un cambio «no se ve» en la aplicación.

## 1. Quién es quién

| Componente | Para qué |
|---|---|
| vServer | Servidor de aplicaciones: guarda proyectos y datos, y sirve instancias |
| vAdmin | Administra vServer: instancias, usuarios, tareas, mensajes |
| vDevelop | Editor. Trabaja con una solución a la vez |
| vClient | Ejecuta instancias de aplicación |
| vDataClient | Ejecuta instancias de datos, sin pasar por tu aplicación |
| vModApache | Sirve procesos por web; ver `velneo38-bp-integraciones` |

([doc](https://doc.velneo.com/velneo-vserver/que-es-velneo-vserver)) ([doc](https://doc.velneo.com/velneo-vdataclient/que-es-velneo-vdataclient)) ([doc](https://doc.velneo.com/velneo-vdevelop/soluciones-y-proyectos))

- **Consecuencia:** quien entra por vDataClient no pasa por tus formularios. Las reglas obligatorias van en la tabla.
- Cada componente tiene su propio proceso en memoria. Un vClient y el vServer no comparten variables aunque estén en la misma máquina.

## 2. Solución, proyecto, instancia

```
Solución  ->  proyectos  ->  instancias
(contenedor)  (lo que se programa)  (lo que se ejecuta)
```

- Los proyectos de datos y de aplicación se instancian por separado. Un mismo proyecto puede tener varias instancias: así se hace la multiempresa con datos separados. ([doc](https://doc.velneo.com/velneo-vadmin/gestion-de-aplicaciones/instancias))
- **[LÍMITE] Una aplicación necesita un marco `AUTOEXEC` para poder ejecutarse.** ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion/marco))
- **[LÍMITE] Para ejecutar con F5, la solución debe estar instanciada y la instancia tener Identificador.** ([doc](https://doc.velneo.com/velneo-vdevelop/interfaz-de-velneo-vdevelop/menu-soluciones)) El identificador solo admite mayúsculas, números y `_`. ([doc](https://doc.velneo.com/velneo-vadmin/gestion-de-aplicaciones/instancias))

### Qué va en cada proyecto

| Proyecto de datos | Proyecto de aplicación | Cualquiera de los dos |
|---|---|---|
| Tablas, tablas estáticas, índices complejos, variables globales | Formularios, rejillas y demás visores, acciones, menús, toolbars, marcos, informes, cestas, localizadores | Procesos, funciones, búsquedas, constantes, tubos, colas, consumos de servicio web |

([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion))

- **[CRITERIO] Un proceso o función que no toca la interfaz va en datos.** Así lo pueden usar los triggers, vDataClient y cualquier aplicación que herede.

### Alias

- **[LÍMITE] El alias no puede repetirse en todo el servidor**, no solo en la solución. Piénsalo si heredas soluciones de terceros. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-aplicacion-1))
- Rellénalo al crear el proyecto. El asistente añade `_dat` o `_app`. ([doc](https://doc.velneo.com/velneo-vdevelop/soluciones-y-proyectos))

## 3. Uno o varios proyectos

- **[BP] Por defecto, un único proyecto de datos** con carpetas por módulo. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-organizacion/proyectos))
- **[BP] Más de uno solo si:** ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-organizacion/proyectos))
  1. hay un núcleo estándar que no se toca, y lo propio de un cliente o sector va en otro que lo hereda;
  2. hay tablas comunes a varias empresas: una instancia común y un proyecto de empresa instanciado una vez por cada una.
- **[BP] En aplicación, divide si el proyecto crece tanto que guardar y probar en cloud se hace lento.** Solo viaja lo que cambia, y varios programadores trabajan sin pisarse. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/arquitectura/programa-en-cloud))

## 4. Herencia

- **[LÍMITE] Datos hereda solo de datos.** Aplicación hereda de datos y de aplicación. ([doc](https://doc.velneo.com/velneo-vdevelop/herencia))
- Es transitiva: si A hereda B y B hereda C, A ve C. No es recíproca: B no ve A. ([doc](https://doc.velneo.com/velneo-vdevelop/herencia))
- **[LÍMITE] Para heredar un proyecto de otra solución, esa solución debe ser Compartida**, y estar en el mismo servidor. ([doc](https://doc.velneo.com/velneo-vdevelop/herencia)) Actualizar la solución en otro servidor no cambia esa propiedad: hay que marcarla allí. ([doc](https://doc.velneo.com/velneo-vdevelop/soluciones-y-proyectos))
- **[LÍMITE] Una instancia de aplicación no hereda dos instancias del mismo proyecto de datos.** Si D llega por dos caminos (A hereda B y C, y los dos heredan D), todo trabaja contra una sola D, sin error. ([doc](https://doc.velneo.com/velneo-vdevelop/herencia))

```
Mal:  A -> B -> D          Bien:  A -> B -> C -> D
      A -> C -> D
      (instancias distintas de D: solo se usa una)
```

- Que el proyecto heredado muestre algo tuyo es **herencia inversa**: punto de inserción allí, subobjeto inserción aquí. Solo existe para formularios y acciones. ([doc](https://doc.velneo.com/velneo-vdevelop/herencia)) Detalle en `velneo38-bp-verp` y `velneo38-bp-interfaz`.

## 5. Instancias: lo que sorprende

- **[LÍMITE] Un cambio guardado no se ve hasta reiniciar la instancia.** Por defecto se reinicia con toda su herencia. ([doc](https://doc.velneo.com/velneo-vadmin/gestion-de-aplicaciones/instancias))
- **[LÍMITE] Mientras se reinicia, el servidor no atiende peticiones.** Y con usuarios dentro no se deja reiniciar. ([doc](https://doc.velneo.com/velneo-vadmin/gestion-de-aplicaciones/instancias))
- **El reinicio diferido expulsa a los usuarios y deshace sus transacciones en curso.** No lo propongas en horario de trabajo sin avisar. ([doc](https://doc.velneo.com/velneo-vadmin/gestion-de-aplicaciones/instancias))
- Reiniciar una solución reinicia todas sus instancias y puede pedir mucha memoria. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/conoce-los-limites))
- **Si cambian las herencias de datos, hay que resolverlas a mano** en vAdmin: la instancia aparece en rojo. Las de aplicación se resuelven solas. ([doc](https://doc.velneo.com/velneo-vadmin/gestion-de-aplicaciones/instancias))
- Detener la instancia de aplicación no detiene la de datos. Detener la de datos impide ejecutar la aplicación. ([doc](https://doc.velneo.com/velneo-vadmin/gestion-de-aplicaciones/instancias))
- **[LÍMITE] Dos proyectos de datos con una tabla del mismo identificador no pueden compartir directorio.** vAdmin lo impide. ([doc](https://doc.velneo.com/velneo-vadmin/gestion-de-aplicaciones/instancias)) Es la razón del sufijo de módulo en las tablas.
- **[LÍMITE] Una solución con algún proyecto instanciado no se borra, y no avisa:** parece que sí hasta que vuelves a conectar. ([doc](https://doc.velneo.com/velneo-vdevelop/soluciones-y-proyectos)) Borrar una solución se lleva sus proyectos: pide confirmación antes. ([doc](https://doc.velneo.com/velneo-vadmin/gestion-de-aplicaciones/soluciones))
- Los procesos especiales `ON_INIT_CLIENT`, `ON_INIT_SERVER` y `ON_CLOSE_SERVER` están en `velneo38-bp-procesos`.

## 6. Cómo se escribe una referencia

| Dónde | Forma | Ejemplo |
|---|---|---|
| Comandos de proceso | `OBJETO@alias` | `Cargar lista ( VTA_PED_G@miapp_dat, ID, , , , )` |
| Función en una fórmula | `fun:FUNCIÓN@proyecto.ext(...)` ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/funciones-de-proceso)) | `fun:DOC_TIP_ALT@vERP_2_app.app(#ID, #NAME)` |
| JavaScript | `"alias/OBJETO"` | `"miapp_dat/VTA_PED_G"` |

Al leer un proyecto por MCP el orden sale invertido y con el código del fichero. Eso y las formas para variables globales y constantes están en `velneo38-bp-formulas`.
