---
name: velneo38-guia-configuracion
description: Prepara guías paso a paso, en lenguaje sencillo, para configurar lo que el asistente Velneo 38 necesita y no está listo — MCP de vServer, acceso VNC, API REST de Administración, API REST de Instancia, vVersion, MCP de documentación, Jira, instancia de pruebas — basándose en la documentación oficial. También puede hacerlo el propio agente por VNC en vAdmin si el usuario lo pide. Úsala cuando algo no esté configurado o el usuario diga "cómo configuro X", "dame una guía", "configúralo tú".
---

# Guías de configuración

Casi todo lo que necesita el asistente (MCP, APIs REST, accesos) se configura en **vAdmin**, con direcciones y puertos propios de cada servidor. Por eso las guías se preparan con la documentación oficial y con los datos reales del cliente.

## 1. Ofrecer las dos formas

Cuando falte algo, pregunta:
> "¿Te preparo una **guía paso a paso** para que lo configures tú, o prefieres que **lo configure yo** entrando por VNC en vAdmin?"

## 2. Modo guía

1. Mira si ya existe la guía en `.velneo-agente/guias/<tema>.md`. Si existe, revisa que siga siendo válida y entrégala.
2. Si no existe, búscala en `velneo38-documentacion` y redacta la guía con esta estructura:

```markdown
# Cómo <configurar X> en Velneo 38

**Para qué sirve:** <1-2 frases>
**Necesitas:** <permisos, accesos, datos previos>
**Tiempo aproximado:** <minutos>

## Pasos
1. Abre … → pulsa … (qué deberías ver: …)
2. …

## Cómo comprobar que funciona
- …

## Si algo falla
- <síntoma> → <qué revisar>

## Qué datos debes pasarle al asistente
- <URL, puerto…> (las claves no: te las pediré cuando haga falta)

_Fuente: <enlaces a doc.velneo.com>_
```

3. Guárdala en `.velneo-agente/guias/` y muéstrala en el chat.
4. Acompaña al usuario mientras la sigue: si te dice en qué paso está o qué ve, ayúdale.
5. Al terminar, pide los datos resultantes, actualiza `config.json` y vuelve a ejecutar la comprobación de `velneo38-entorno`.

## 3. Modo "hazlo tú" (por VNC)

1. Explica en 3-4 líneas qué vas a cambiar y su impacto, y **pide confirmación**.
2. Conéctate por VNC (`velneo38-vnc`), abre **vAdmin** y pide las credenciales de administración.
3. Sigue los pasos de la guía, con una captura antes de cada confirmación importante.
4. Comprueba que funciona, actualiza `config.json` y guarda la guía igualmente (sirve de documentación de lo que se hizo).

## Temas habituales

| Tema (fichero en `guias/`) | Qué cubre |
|---|---|
| `documentacion-velneo.md` | Añadir el MCP `https://doc.velneo.com/~gitbook/mcp` al cliente de IA |
| `mcp-vserver.md` | Activar y configurar el MCP de vServer en vAdmin, permisos y cómo conectarlo al cliente de IA |
| `vnc.md` | Acceso VNC al servidor: activarlo, usuario y clave, qué componentes quedan disponibles |
| `api-admin.md` | Habilitar la API REST de Administración y crear su credencial |
| `api-instancia.md` | Habilitar la API REST de una instancia, qué tablas exponer y credencial |
| `vversion.md` | Instalar vVersion en el servidor y comprobar que vDevelop lo ve |
| `instancia-pruebas.md` | Tener una instancia de desarrollo o pruebas separada de producción |
| `repositorio.md` | Activar el MCP en el servidor de repositorio, usuario con permisos de administración, crear la solución y sus proyectos allí, y conectarlo al cliente de IA como `vserver-repositorio` |
| `jira.md` | Conectar Jira al cliente de IA y averiguar los nombres de las transiciones |

Si el usuario pide una guía de algo que no está en la tabla, prepárala igual con el mismo formato.
