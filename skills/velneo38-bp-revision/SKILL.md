---
name: velneo38-bp-revision
description: Lista de comprobación técnica para revisar código y objetos Velneo antes de darlos por terminados. Reúne los fallos que rompen (fórmulas sin paréntesis, triggers, transacciones, planos, variables globales), los que degradan (rejillas, índices, viajes al servidor) y los que dificultan mantener (nombres, comentarios, código muerto), ordenados por gravedad y con la forma de detectarlos. Úsala al acabar cualquier cambio en una solución Velneo, al revisar el trabajo de otra persona o de otra IA y al auditar una solución que no conoces.
---

# Revisión técnica de código Velneo

Aquí está **qué** mirar. El **porqué** está en la skill de cada área; el proceso de revisión con el usuario, en `velneo38-revisar` si está instalada. En ese caso, anota los hallazgos en su `revision-<n>.md`, no en otro informe, y no repitas lo que ella ya comprueba: paréntesis, cambios de ID y alcance.

## Cómo revisar

1. Lee el cambio entero antes de opinar, incluido **quién usa** lo cambiado.
2. Pasa los tres niveles en orden. Un fallo del nivel 1 importa más que veinte del 3.
3. De cada hallazgo da objeto, instrucción, **qué pasará y con qué datos**, y la corrección. Si no puedes describir la consecuencia, es una opinión: márcala como tal o quítala.
4. En código existente, señala solo lo que toca el cambio. Lo demás va aparte y resumido.
5. Di qué no has podido comprobar.

## Nivel 1: rompe o da datos incorrectos

**Fórmulas** (`velneo38-bp-formulas`)
- [ ] Toda fórmula con más de un operador lleva paréntesis, también `&` y `|`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas))
- [ ] Solo operadores de Velneo: `=`, `!`, `&`, `|`. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/editores/asistente-de-formulas/operadores))
- [ ] Importes redondeados con los decimales que toca, y sin comparar decimales sin redondear.

**Ámbito**
- [ ] Dentro de cada recorrido, alta o lectura de ficha, `#CAMPO` se refiere a la ficha que se pretende. Los valores de fuera, en variables locales.
- [ ] `Modificar campo` no se aplica a una lista: necesita una ficha. ([doc](https://doc.velneo.com/velneo-vdevelop/interfaz-de-velneo-vdevelop/menu-ver))

**Tablas y triggers** (`velneo38-bp-datos`)
- [ ] Ningún trigger posterior modifica su propia ficha: el cambio no llega a disco. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/eventos-de-tabla-o-triggers))
- [ ] Los triggers no se llaman en bucle entre tablas.
- [ ] Las reglas obligatorias están en la tabla, no solo en el formulario.
- [ ] Cada enlace a maestro tiene su índice de acepta repetidas sin condición.
- [ ] Un índice complejo nuevo sobre datos existentes lleva su regeneración.
- [ ] No hay identificadores de tabla o campo cambiados sin aceptación y sin plan para los datos.
- [ ] Al borrar una cabecera, se borra lo propio y se libera lo ajeno.
- [ ] Un número correlativo tiene detrás un índice de clave única.

**Planos y transacciones** (`velneo38-bp-procesos`)
- [ ] Lo que corre en 3º o 4º plano no lee globales en memoria rellenadas en el cliente. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/arquitectura/las-variables-globales))
- [ ] Nada que corre en el servidor abre diálogos ni formularios.
- [ ] Lo que debe fallar junto está en la misma transacción. Las funciones pueden ir en transacción aparte: sin escrituras que deban deshacerse con el proceso. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/como-gestionar-las-transacciones))
- [ ] Ningún mensaje ni formulario espera al usuario con la transacción abierta.
- [ ] Un proceso partido en lotes se puede repetir sin duplicar.
- [ ] Se comprueba el resultado de altas y procesos remotos, y el error se comunica.
- [ ] En altas en bucle, `Crear nueva ficha en memoria` está dentro del bucle.
- [ ] El JavaScript que escribe abre su transacción y comprueba `isOK()`.

**Seguridad**
- [ ] Sin claves ni tokens en código, constantes o variables que lleguen al cliente.
- [ ] El permiso se comprueba donde se ejecuta la operación, no solo ocultando el botón.
- [ ] Los datos que llegan de fuera se validan antes de usarlos (`velneo38-bp-integraciones`).

## Nivel 2: funciona, pero irá mal

Detalle en `velneo38-bp-rendimiento`.

- [ ] Sin recorridos grandes en 1º plano.
- [ ] Para un solo registro, `Leer registro` o `Modificar registro`, no una lista.
- [ ] Sin contenidos iniciales encadenados, con funciones que leen registros o en JavaScript.
- [ ] Sin globales en disco dentro de bucles, fórmulas o columnas. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-variables-globales))
- [ ] Transacciones de miles de operaciones, no de millones ni de una. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/como-optimizar-transacciones-grandes))
- [ ] Cada búsqueda habitual tiene índice; ningún índice nuevo sin uso. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/indices-condicionados-vs-busquedas-complejas))
- [ ] Rejillas con Optimizado donde toca y sin «Suma acumulada de toda la columna». ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/carga-de-registros-en-objetos-de-lista/rejillas/totales))
- [ ] Pestañas con «al mostrar la primera vez». ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/formularios/carga-de-subformularios-en-pestana-caja-o-pila))
- [ ] Condiciones de visible y activo sencillas. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/formularios/condiciones-de-visible-y-activo))
- [ ] Sin ComboBox sobre maestros con muchos registros. ([doc](https://doc.velneo.com/velneo-vdevelop/interfaz-de-velneo-vdevelop/menu-ver))
- [ ] Sin mantenimiento de tablas lanzado con usuarios dentro o desde triggers. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/modo-mantenimiento))

## Nivel 3: costará mantenerlo

Detalle en `velneo38-bp-nomenclatura`.

- [ ] Nombres, sufijos y carpeta como los de su alrededor.
- [ ] Descripción rellena y propia, también en copias. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/documenta))
- [ ] `Rem` inicial; comentarios que explican el porqué; sin `Libre` activas de más. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/documenta))
- [ ] Textos al usuario en constantes. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-variables-globales))
- [ ] Sin variables, objetos, manejadores ni triggers vacíos o sin uso. ([doc](https://doc.velneo.com/velneo-vdevelop/interfaz-de-velneo-vdevelop/menu-ver))
- [ ] Sin código copiado que ya exista como función o proceso.
- [ ] Sin bloques enteros desactivados «por si acaso»: para eso está el control de versiones.
- [ ] JavaScript solo donde lo nativo no llega.

## Lo que detecta vDevelop solo

En el menú Ver, **Calidad de la solución** analiza sin modificar. ([doc](https://doc.velneo.com/velneo-vdevelop/interfaz-de-velneo-vdevelop/menu-ver)) Pídesela al usuario o búscalo a mano:

| Grupo | Encuentra |
|---|---|
| General | Variables locales sin usar, objetos no utilizados, menús sin acciones, índices complejos sin campo |
| Tubos | Asignaciones a campos que no existen |
| Formularios, acciones | Repetidos; acciones sin el objeto que necesitan |
| Manejadores | Sin usar, vacíos, desactivados al 100 %, repetidos, en JavaScript; dos conexiones al mismo control y señal |
| Procesos y funciones | Vacíos, repetidos, desactivados; modificar campo o ficha con origen lista |
| Optimización de sockets | Rejillas sin Optimizado, vistas que cargan al inicializar, ComboBox sobre maestros, transacciones y navegación en 1º plano |

**Dependencias** responde a «¿dónde se usa?», pero avisa de que puede no ver referencias indirectas dentro de procesos complejos. **Código muerto** tiene ese mismo riesgo: un «no usado» se investiga antes de borrarlo, sobre todo si lo hereda otra solución o se invoca por su nombre.

Un aviso no siempre es un fallo: un proceso en JavaScript o un ComboBox sobre un maestro de cinco registros pueden estar bien.

## Señales de que lo escribió una IA sin mirar la solución

- Funciones o comandos que no existen, con nombre verosímil.
- Objetos en inglés o en `camelCase` dentro de un proyecto que abrevia.
- Un proceso que suma lo que una actualización acumularía.
- Una lista cargada para leer un dato que está tras un puntero.
- JavaScript para algo que son tres comandos nativos.
- Comentarios que repiten la línea siguiente.
- Un «hecho y verificado» sin decir cómo se verificó.

## Cierre

Resume así, sin adornos:

```
Rompe:      n hallazgos (lista)
Degrada:    n hallazgos (lista)
Mantener:   n hallazgos (lista)
Comprobado: qué se ha ejecutado o leído
Sin comprobar: qué falta y por qué
```

Si no hay hallazgos en un nivel, dilo. No rellenes.
