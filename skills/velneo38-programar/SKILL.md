---
name: velneo38-programar
description: Programa en una solución Velneo 38 a través del MCP de vServer — la única vía autorizada para crear o modificar objetos (tablas, campos, procesos, funciones, formularios…). Descubre en el momento las herramientas que ofrece el MCP, ejecuta solo los pasos del plan aprobado y registra cada cambio. Úsala cuando haya un plan APROBADO y toque implementarlo, o cuando el usuario diga "programa", "implementa", "aplica el plan".
---

# Programar por el MCP de vServer

## Condiciones previas (compruébalas siempre)

1. Existe `.velneo-agente/peticiones/<ID>/plan.md` con estado **APROBADO**. Si no, vuelve a `velneo38-disenar`.
2. El MCP de vServer responde. Si no, ve a `velneo38-entorno`.
3. Trabajas contra la solución de **desarrollo** de `config.json`. Si es producción (`entorno.es_produccion: true`), pide confirmación expresa antes del primer cambio.
4. Si `config.json → repositorio.habilitado` es true, en `peticion.md` consta que al empezar la petición se comprobó el repositorio y qué decidió el usuario (Fase 1 de `velneo38-asistente`). Si no consta, vuelve a ese paso antes de programar.

## 1. Descubrir las herramientas del MCP (siempre dinámico)

Las herramientas del MCP de vServer pueden cambiar entre versiones y configuraciones. **No supongas nombres.**

- Lista las herramientas que ofrece en este momento el servidor MCP de vServer (el nombre del servidor está en `config.json → vserver.mcp.nombre_servidor_mcp`).
- Compara la lista con `.velneo-agente/mcp-herramientas.md` y actualízalo si hay cambios (nombre, para qué sirve, parámetros, si es de lectura o de escritura).
- Para cada paso del plan, elige la herramienta adecuada leyendo su descripción y sus parámetros.

## 2. Ejecutar el plan, paso a paso

Para cada paso del plan técnico:

1. **Lee antes de escribir**: consulta el estado actual del objeto que vas a tocar.
   **Consulta la documentación oficial** (`velneo38-documentacion`) de cada comando, función, propiedad o tipo de objeto que vayas a usar en este paso, si no lo has consultado ya en esta sesión. No escribas nada de memoria.
   Si está instalada, lee antes la skill `velneo38-bp-*` del área del paso (tabla de `CLAUDE.md`).
2. **Aplica el cambio** con la herramienta del MCP. Sigue la nomenclatura de `normas-cliente.md` y del `mapa-aplicacion.md`.
3. **Verifica**: vuelve a leer el objeto y confirma que quedó como se esperaba.
4. **Registra** en `registro-cambios.md`:

```markdown
| # Paso | Fecha/hora | Proyecto | Objeto | Acción (crear/modificar/borrar) | Qué se hizo | Herramienta MCP |
```

Reglas:
- No toques objetos que no estén en el plan. Si hace falta, para y pregunta (puede requerir replanificar).
- **Borrar** un objeto requiere confirmación expresa, aunque esté en el plan.
- **Cambiar el ID** de cualquier objeto requiere aceptación expresa del programador (ver apartado 3).
- Si una herramienta devuelve error: lee el mensaje, consulta `velneo38-documentacion`, corrige y reintenta **una vez**. Si sigue fallando, informa al usuario con el error exacto.
- **Fórmulas siempre agrupadas con paréntesis**: Velneo no aplica precedencia de operadores y calcula de izquierda a derecha (`2 + 3 * 4` da 20). Toda fórmula con más de un operador se escribe con cada operación agrupada: `2 + (3 * 4)`, `(#A = 1) & (#B = 2)`. Vale para contenidos iniciales, campos fórmula, condiciones, expresiones de procesos y cualquier otra fórmula.
- Agrupa los cambios en bloques lógicos (por ejemplo: "estructura de datos", "procesos", "interfaz"). Al acabar cada bloque, **reinicia la solución** (apartado 2.1) y después ejecuta `velneo38-inspector-errores` y `velneo38-revisar`.
- Si una herramienta del MCP falla de forma que parece un fallo de Velneo (no de tus parámetros), hace algo distinto de lo que dice su descripción o devuelve datos incorrectos, no lo tapes con un apaño: prepara el reporte para **soporte@velneo.com** como indica `CLAUDE.md` ("Dónde se reportan los hallazgos").

### 2.1 Reiniciar la solución (obligatorio)

Ningún cambio hecho por el MCP se da por bueno hasta reiniciar la solución.

1. Avisa al usuario en una frase: "Reinicio la solución para aplicar los cambios". En **producción** pide confirmación expresa.
2. Reinicia con la herramienta del MCP de vServer que lo haga (búscala en la lista de herramientas: `mcp-herramientas.md`) o, si no la hay, con la API REST de Administración (`velneo38-api-admin`).
3. Comprueba que el reinicio terminó bien (estado de la solución o de la instancia). Si falla, **para**: no verifiques, no pruebes ni digas que el cambio está bien; informa del error exacto.
4. Después del reinicio, vuelve a leer los objetos cambiados y confirma que siguen como se esperaba.
5. Regístralo en `registro-cambios.md` con la acción **"reinicio de solución"** y la herramienta usada.

### 2.2 Mostrar, ocultar, activar o desactivar controles (ciclo de apertura)

Sigue la regla de oro del ciclo de apertura de `CLAUDE.md` (Pre-Inicialización → Post-inicialización → On show; en el On show se vuelven a evaluar la condición de visible y la de activo, y después se ejecuta el manejador conectado al On show).

1. Antes de programar la visibilidad o la activación de un control, **lee sus condiciones** por el MCP (`searchObjectsProperties` con `full:true`): condición de visible y condición de activo.
2. **Si no tiene condición**: crea un manejador de evento con los comandos para mostrar u ocultar (o activar o desactivar), conectado al **On show** o a un evento posterior (cambio de ficha, cambio de un campo…). Nunca a la Pre- ni a la Post-inicialización: el On show lo sobrescribiría. En la Pre-Inicialización no uses comandos sobre controles.
   **Excepción**: para activar o desactivar un **botón** o para ocultar una **columna de rejilla** esos comandos no funcionan ([comandos de control](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso/interfaz/control)). Usa su condición, apoyada en una variable local si hace falta un cálculo.
3. **Si ya tiene condición**: para y pregunta al usuario si prefiere mantener la condición o pasar a un manejador.
   - Si elige **la condición**: ajusta la condición (con paréntesis, regla de las fórmulas).
   - Si elige **el manejador**: prográmalo como en el punto 2 y pregúntale también si se quita la condición, para que no haya dos reglas sobre el mismo control.
4. Anota en `registro-cambios.md` lo que eligió el usuario.

## 3. Reglas de oro: cambios de identificador (ID)

En Velneo todo se relaciona por el ID. **Un cambio de ID nunca se hace sin la aceptación expresa del programador**, aunque esté en el plan aprobado: pide la confirmación justo antes de aplicarlo.

Antes de pedirla:
1. Busca **dónde se usa** el objeto con la herramienta de referencias del MCP (busca en la lista de herramientas una del tipo "dónde se usa" o "referencias"). Si no existe, revisa los objetos relacionados del mapa de la aplicación.
2. Explica al programador qué objetos quedan afectados y qué pasa con los datos, según el tipo de objeto:

| Objeto | Qué debes decirle al programador |
|---|---|
| **Tabla** | ⚠️ Los datos existentes **no se migran solos**. Después del cambio tendrá que **recuperarlos a mano**, cambiando en el servidor el identificador del fichero de datos de la tabla para que coincida con el nuevo ID. Sin eso, la tabla aparecerá vacía. |
| **Campo** | ⚠️ El campo nuevo empieza vacío. **Sugiere crear un traspaso de campo** del ID antiguo al nuevo para conservar los datos (consulta en `velneo38-documentacion` cómo se define el traspaso en Velneo 38). Si el programador no lo quiere, apúntalo como riesgo aceptado. |
| **Otros objetos** (índices, procesos, formularios…) | Lista de objetos que lo referencian y si se actualizan solos o hay que corregirlos. |

3. Solo con un "sí" claro del programador, aplica el cambio y regístralo en `registro-cambios.md` con la acción **"cambio de ID"**, el ID antiguo y el nuevo, quién lo aceptó y lo acordado sobre los datos (fichero de datos de la tabla a renombrar, traspaso de campo creado o descartado).
4. Pasa el inspector de errores enseguida para detectar referencias rotas.

Usa siempre los ID **exactamente** como los da el programador, carácter a carácter.

## 4. Lo que no se puede hacer por el MCP

Si el MCP no ofrece la operación necesaria:
1. Díselo al usuario y explica qué falta. Si crees que el MCP debería ofrecerlo, propón reportarlo a **soporte@velneo.com** (ver `CLAUDE.md`).
2. Propón una alternativa: hacerlo en **vDevelop por VNC** (`velneo38-vnc`), con su permiso, o darle los pasos manuales para que lo haga él.
3. Si lo haces por VNC, regístralo igual en `registro-cambios.md` (Herramienta: "vDevelop por VNC").

### 4.1 Comentar (desactivar) líneas `Rem` y `Libre`

El MCP de vServer **no permite comentar líneas de proceso**: `editarPasos` solo borra, cambia o inserta pasos. En vDevelop, en cambio, el editor de procesos permite **Activar/Desactivar línea** (tecla **Shift + F6**): la línea queda comentada y no se ejecuta ([editor de procesos](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso), [teclas aceleradoras](https://doc.velneo.com/velneo-vdevelop/lista-de-teclas-aceleradoras-de-velneo-vdevelop#editor-de-procesos)).

Cuando haya que comentar las líneas `Rem` o las líneas vacías (sin comando o con el comando `Libre`) de un proceso, función o manejador de evento:
1. **No lo intentes por el MCP** ni lo sustituyas por borrar las líneas: borrar no es lo mismo que comentar.
2. Localiza las líneas con `searchObjectsProperties` (`type` del objeto, `id`, `full:true`). Mira los **subobjetos de tipo instrucción** de cada manejador (`eventoslot`) o proceso: cada uno trae su `Comando` (`rem`, `libre`…) y, si ya está comentado, la propiedad **`"Desactivada": true`**. El listado resumido de pasos (`eventos[].pasos`) no muestra esa propiedad, así que no te fíes de él para esto.
   - Revisa **todos** los manejadores del formulario, no solo los conectados a eventos (`eventoconnect`): los que se lanzan desde botones también son `eventoslot`. Recorre también los pasos anidados (dentro de `si`, `sinoSi`, bucles…).
   - Descarta las líneas que **ya están desactivadas** y dile al usuario **cuántas quedan por comentar y dónde** (objeto, manejador y número de paso). Si no queda ninguna, díselo y no abras vDevelop.
3. **Pregunta al usuario si quiere hacerlo por vDevelop.** Explícale que el MCP no lo permite y que lo harías tú en vDevelop por VNC.
4. **Si responde que sí**, hazlo tú en **vDevelop por VNC**, siguiendo `velneo38-vnc` (apartado "Comentar líneas en vDevelop"). Si responde que no, no lo hagas: déjalo anotado y, si quiere, dale los pasos manuales.
5. Regístralo en `registro-cambios.md` (Herramienta: "vDevelop por VNC"), **reinicia la solución** (apartado 2.1) y vuelve a leer el objeto por el MCP. Guarda la lectura de antes y compárala con la de después: solo deben cambiar las líneas indicadas, y solo en la propiedad `Desactivada` (que pasa a `true`). El resto del objeto debe quedar igual.

Comentar una línea `Rem` o `Libre` no cambia lo que hace el proceso. Comentar cualquier otra línea **sí** lo cambia: eso solo se hace si está en el plan aprobado.

## 5. Al terminar

- Todos los pasos del plan aparecen en `registro-cambios.md`.
- La solución se ha **reiniciado después del último cambio** y el reinicio terminó bien.
- Cada objeto cambiado se ha vuelto a leer por el MCP después del reinicio y muestra lo esperado (regla de la evidencia de `CLAUDE.md`).
- El inspector de errores no muestra errores nuevos (o están aceptados).
- La revisión (`velneo38-revisar`) no tiene hallazgos propios pendientes.
- Resume al usuario en pocas líneas qué se creó o modificó, y continúa con las pruebas (`velneo38-probar`).
