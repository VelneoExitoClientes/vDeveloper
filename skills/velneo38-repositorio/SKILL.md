---
name: velneo38-repositorio
description: Integra en un servidor de repositorio (otro vServer) los objetos cambiados en el servidor de desarrollo de Velneo 38, y al revés. Detecta qué objetos son nuevos, cambiados, eliminados o están en conflicto comparando desarrollo, repositorio y una versión base; si el repositorio no ha cambiado, envía los proyectos completos por el MCP de vServer, y si hay cambios en los dos lados o se quieren objetos sueltos, hace la integración con la extensión Repositorios de vDevelop por VNC. Úsala cuando el usuario diga "sube los cambios al repositorio", "integra en el repositorio", "qué diferencias hay con el repositorio", "trae los cambios del repositorio" o "envía a producción/preproducción" desde el servidor de desarrollo.
---

# Integrar cambios entre el servidor de desarrollo y el repositorio

## 0. Qué hay que saber antes de empezar

- **Servidor de desarrollo**: el vServer donde se programa (el de `velneo38-programar`).
- **Servidor de repositorio**: otro vServer que guarda la versión "oficial" de la solución (de integración, de preproducción, del cliente…). Lo que se integra allí es lo que verán los demás.
- **Versión base**: copia local de cómo estaba el repositorio la última vez que se sincronizó. Sirve para saber **quién** cambió cada objeto (desarrollo, repositorio o los dos) y detectar conflictos.
- **Al empezar cada petición** (Fase 1 de `velneo38-asistente`), si el repositorio está habilitado, se usa esta skill para detectar los cambios (apartado 5) y **proponer** traer los del repositorio. Solo se traen con el sí del usuario.

Cómo funciona Velneo por dentro (comprobado en el código de la extensión Repositorios de vDevelop):
- Los proyectos viajan entre servidores **completos**, como ficheros binarios `.vca` (aplicación) y `.vcd` (datos). No se transfieren objetos sueltos.
- Integrar **objetos sueltos** de forma fiel solo lo hace la extensión **Repositorios de vDevelop** (copia binaria del objeto completo). El MCP de vServer **no** tiene hoy una herramienta equivalente.
- Por eso esta skill tiene dos caminos:
  - **Camino A (automático, por el MCP)**: cuando solo ha cambiado un lado, se pasa el proyecto completo.
  - **Camino B (por VNC, con la extensión Repositorios)**: cuando han cambiado los dos lados o el usuario quiere integrar solo algunos objetos.

**Nunca** intentes reconstruir objetos en el destino con `addObjects`/`modObjects` a partir del JSON de `getObjectJson`: esas herramientas trabajan con propiedades de alto nivel y el resultado no es una copia fiel (se pierde estado interno). Si no hay otra vía, usa el camino B.

## 1. Requisitos

1. `config.json → repositorio.habilitado: true` con los datos del apartado 2.
2. **Dos servidores MCP** configurados en el cliente de IA: el de desarrollo (`vserver.mcp.nombre_servidor_mcp`) y el del repositorio (`repositorio.mcp.nombre_servidor_mcp`). Cada uno con su credencial en su variable de entorno.
3. El usuario de cada MCP necesita **permisos de administración** (la descarga y la subida de proyectos son herramientas de admin).
4. La **solución ya tiene que existir** en el repositorio con los mismos proyectos (mismo ID). La subida no crea soluciones ni instancias: si falta, díselo al usuario y usa el camino B o vAdmin.
5. Para recargar el repositorio no puede haber clientes enganchados a esa solución (ver apartado 6).

Si falta algo, díselo al usuario y ofrece la guía de `velneo38-guia-configuracion`.

## 2. Configuración

En `.velneo-agente/config.json`:

```json
"repositorio": {
  "habilitado": true,
  "alias": "preproduccion",
  "es_produccion": false,
  "solucion": "",
  "mcp": { "nombre_servidor_mcp": "vserver-repositorio", "url": "", "token_env": "VELNEO_MCP_REPO_TOKEN" },
  "proyectos": [],
  "confirmar_antes_de_enviar": true
}
```

- `solucion`: nombre de la solución en el repositorio (si se deja vacío, la misma que en desarrollo).
- `proyectos`: IDs de los proyectos que se sincronizan. Vacío = todos los de la solución.
- `es_produccion: true` obliga a pedir confirmación expresa, avisando del riesgo, antes de cualquier escritura.

Datos locales, en `.velneo-agente/repositorio/<alias>/`:

```
base/<proyecto>.vca|.vcd        versión base: proyectos tal y como estaban en el repositorio
base/objetos/<proyecto>/<tipo>-<id>.json   volcado de getObjectJson de cada objeto en la base
copias/<fecha>/<proyecto>.vca|.vcd   copia de lo que había en el destino antes de sobrescribirlo
diferencias.md                  último informe de diferencias
historial.md                    qué se envió o recibió, cuándo, quién lo aprobó
```

Estos ficheros son binarios de la solución del cliente: no los subas a ningún repositorio público ni los adjuntes a Jira.

## 3. Descubrir las herramientas

Como en `velneo38-programar`, **no supongas nombres**: lista las herramientas de los dos MCP y lee su descripción y parámetros. A día de hoy las que se usan son:

| Para… | Herramienta (catálogo actual) |
|---|---|
| Listar proyectos y su tipo (`isApp` → `.vca`, `isData` → `.vcd`) | `listProjects` |
| Listar objetos de un proyecto | `listObjects` |
| Volcar un objeto completo a JSON (para comparar) | `getObjectJson` |
| Descargar un proyecto completo (base64) | `downloadProjectFile` |
| Subir un proyecto completo a una solución que ya existe | `uploadProjectFile` |
| Aplicar lo subido (recarga los proyectos desde disco) | `restartSolution` (o `reinitProject` por proyecto) |
| Ver y cortar clientes enganchados | `listConnections`, `disconnectSolutionConnections` |

Si alguna no existe en el servidor, díselo al usuario: el camino A no es posible y queda el camino B.

## 4. Primera vez: crear la versión base

Si no existe `repositorio/<alias>/base/`:
1. Explica al usuario que se toma **el repositorio actual** como punto de partida.
2. En el MCP del **repositorio**: `downloadProjectFile` de cada proyecto → guárdalo en `base/` (decodificado de base64, con su extensión `.vca`/`.vcd`).
3. Con `listObjects` + `getObjectJson`, guarda el volcado de cada objeto en `base/objetos/`.
4. Apúntalo en `historial.md` ("Base creada desde el repositorio el …").

Si el usuario sabe que desarrollo y repositorio están ahora mismo iguales, puede tomarse la base desde cualquiera de los dos; si no lo sabe, usa siempre el repositorio.

## 5. Detectar los cambios

Para cada proyecto a sincronizar:

1. **Comparación rápida** de ficheros completos:
   - Descarga el proyecto de **desarrollo** y del **repositorio** con `downloadProjectFile`.
   - Compara los bytes con `base/<proyecto>`:
     - Desarrollo = base → desarrollo no ha cambiado ese proyecto.
     - Repositorio = base → el repositorio no ha cambiado ese proyecto.
     - Si son distintos, puede haber cambios (o solo metadatos): pasa al detalle.
2. **Detalle por objeto** (solo en los proyectos distintos):
   - `listObjects` en desarrollo y en repositorio; `getObjectJson` de cada objeto y compáralo con su volcado de `base/objetos/`.
   - Clasifica cada objeto igual que la extensión Repositorios:

| Desarrollo frente a base | Repositorio frente a base | Resultado |
|---|---|---|
| Cambiado / nuevo / eliminado | Igual | **Cambio de desarrollo** → se puede enviar |
| Igual | Cambiado / nuevo / eliminado | **Cambio del repositorio** → se puede recibir |
| Cambiado | Cambiado, y desarrollo ≠ repositorio | **Conflicto** → decide el usuario |
| Cambiado | Cambiado, pero desarrollo = repositorio | Sin acción (los dos hicieron lo mismo) |

   - Compara también las propiedades del proyecto (nombre, versión, herencias) y los ficheros adjuntos o de script si la herramienta los ofrece.
3. Si la petición viene de un trabajo del asistente, cruza el resultado con `registro-cambios.md`: los objetos tocados deberían aparecer como "cambio de desarrollo". Avisa de cualquier objeto cambiado que no esté en el registro (puede ser trabajo de otra persona).

Escribe `diferencias.md`:

```markdown
# Diferencias con el repositorio <alias> — <fecha>
| Proyecto | Tipo | Objeto (ID) | Desarrollo | Repositorio | Resultado | Decisión |
|---|---|---|---|---|---|---|
| vERP_app | formulario | FICHA_CLIENTE | cambiado | igual | enviar | — |
```

Resume al usuario en pocas líneas: cuántos cambios de cada lado, cuántos conflictos y qué camino propones.

## 6. Camino A — proyecto completo por el MCP

Solo cuando, en ese proyecto, **ha cambiado un único lado**. Si hay conflictos o el usuario quiere solo algunos objetos de un proyecto, ese proyecto va por el camino B.

### A1. Enviar (desarrollo → repositorio)

Condición: el proyecto del repositorio es **idéntico** a la base. Si no lo es, **no envíes**: vuelve al apartado 5.

1. **Confirma con el usuario**: qué proyectos se envían, qué objetos cambian según `diferencias.md`, y que el proyecto del repositorio se va a **sustituir entero**. En producción (`repositorio.es_produccion`), confirmación expresa avisando del riesgo.
2. **Copia de seguridad**: descarga el proyecto actual del repositorio y guárdalo en `copias/<fecha>/`.
3. Justo antes de subir, **vuelve a comprobar** que el repositorio sigue igual a la base (alguien puede haber cambiado algo mientras tanto).
4. Descarga el proyecto de desarrollo con `downloadProjectFile` y súbelo al repositorio con `uploadProjectFile` (misma solución, mismo nombre de fichero `.vca`/`.vcd`).
5. **Reinicia la solución del repositorio** con `restartSolution` (con `restartInheritance: true` si el proyecto es heredado por otros). Es obligatorio: sin reiniciar, el repositorio sigue usando el proyecto anterior.
   - Si falla porque hay clientes enganchados: muéstrale al usuario quién está conectado (`listConnections`) y **pide permiso** antes de desconectarlos con `disconnectSolutionConnections`; después reintenta.
   - Si no se puede reiniciar, **no des el envío por bueno** y explícale cómo dejarlo como estaba (subir la copia de `copias/`).
6. **Verifica**: vuelve a volcar con `getObjectJson` los objetos que cambiaban y comprueba que en el repositorio son iguales a los de desarrollo.
7. **Actualiza la base**: copia el proyecto enviado a `base/` y regenera sus volcados.
8. Apúntalo en `historial.md` y, si forma parte de una petición, en su `registro-cambios.md`.

### A2. Recibir (repositorio → desarrollo)

Condición: el proyecto de desarrollo es **idéntico** a la base.

Mismos pasos que A1 pero al revés: copia de seguridad del proyecto de desarrollo, `downloadProjectFile` en el repositorio, `uploadProjectFile` en desarrollo, **reinicio de la solución de desarrollo** (regla de `CLAUDE.md`), verificación, actualización de la base e historial.
Avisa antes: si había alguien trabajando en desarrollo sobre ese proyecto, perderá lo que no haya guardado.

## 7. Camino B — objetos sueltos o conflictos, con la extensión Repositorios por VNC

Para proyectos con conflictos, o cuando el usuario quiere integrar solo algunos objetos.

1. **Decisiones previas**: para cada conflicto de `diferencias.md`, pregunta al usuario qué versión se queda (desarrollo o repositorio) y anótalo en la columna "Decisión". No decidas tú.
2. Conéctate por VNC (`velneo38-vnc`), abre **vDevelop** conectado al **servidor de desarrollo** con la solución.
3. Abre la extensión **Repositorios** (menú Ver o barra principal). Si el repositorio no está dado de alta, créalo en la propia extensión (tipo Velneo, dirección del servidor de repositorio, solución, y usuario y clave de las variables de `credenciales_velneo.repositorio`, tecleados como en `velneo38-vnc` apartado 2.2, o, si no están definidas, los que te dé el usuario: no los escribas en ningún fichero).
4. Pulsa **Obtener última versión** y entra en el repositorio. Comprueba que las diferencias que muestra coinciden con `diferencias.md`; si no coinciden, para y díselo al usuario (puede que la versión base de la extensión no sea la misma que la nuestra).
5. **Resolver conflictos**: en cada objeto en conflicto, elige con doble clic la versión acordada en el paso 1.
6. **Traer al desarrollo** lo que viene del repositorio: selecciona esos objetos y usa **Integrar (recibir) los seleccionados**. Guarda los proyectos de desarrollo y **reinicia la solución de desarrollo** (regla de `CLAUDE.md`).
7. **Enviar al repositorio** lo de desarrollo: selecciona esos objetos y usa **Enviar los seleccionados**, confirmando antes con el usuario. Después reinicia la solución del repositorio (apartado 6, paso 5).
8. Haz una captura de cada paso importante en `capturas/`.
9. **Verifica** con el MCP (volcados de `getObjectJson` en los dos servidores) que los objetos quedaron como se decidió.
10. Actualiza la versión base: en la extensión, **Actualizar versión base**, y en local repite el apartado 4 desde el repositorio. Apúntalo en `historial.md`.

Si la extensión da un error o hace algo distinto de lo esperado (por ejemplo, al añadir un proyecto nuevo o al enviar seleccionados), no lo rodees con un apaño: prepara el reporte para **soporte@velneo.com** como indica `CLAUDE.md`.

## 8. Resultado para el usuario

Resume en pocas líneas:
- Qué se envió y qué se recibió (proyectos u objetos), por qué camino.
- Conflictos y cómo se resolvieron.
- Que los dos servidores se reiniciaron y la verificación salió bien.
- Dónde está la copia de seguridad por si hay que deshacer.

## Reglas

- **Nunca escribas en un servidor sin confirmación** del usuario, con la lista de lo que cambia. En producción, confirmación expresa avisando del riesgo.
- **Nunca sustituyas un proyecto** si el destino ha cambiado desde la base: eso borraría el trabajo de otra persona.
- Haz siempre la **copia de seguridad** del destino antes de sobrescribirlo.
- Toca solo los proyectos de `repositorio.proyectos` (o los que pida el usuario).
- Tras cualquier escritura, **reinicia** la solución afectada y **verifica**.
- Las claves de los servidores no se escriben en ficheros, informes ni en el chat.
