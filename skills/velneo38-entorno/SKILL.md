---
name: velneo38-entorno
description: Comprueba y prepara el entorno de trabajo del asistente Velneo 38 — configuración, MCP de documentación, MCP de vServer, acceso VNC, API REST de Administración, API REST de Instancia, vVersion y Jira. Úsala la primera vez que se usa el asistente en un proyecto, al empezar una sesión, cuando el usuario diga "comprueba el entorno", "qué tengo configurado", "configura el asistente", o cuando otra skill no encuentre algo que necesita.
---

# Comprobar y preparar el entorno

Objetivo: saber qué herramientas están disponibles **de verdad** en este momento y dejar `.velneo-agente/config.json` completo, sin claves.

## 1. Carpeta de trabajo

Si no existe `.velneo-agente/` (o le falta algo), créala con:
- `config.json` (copia de `.velneo-agente/plantillas/config.example.json`),
- `normas-cliente.md` y `errores-aceptados.md` (copias de las plantillas del mismo nombre),
- carpetas `peticiones/` y `guias/`.

Si no encuentras las plantillas, crea los ficheros con la misma estructura descrita en `CLAUDE.md`.

## 2. Rellenar la configuración

Pregunta al usuario lo que falte, **de una vez y agrupado**, no campo a campo. Para cada dato, si el usuario no lo sabe, ofrece la guía correspondiente de `velneo38-guia-configuracion`:

| Dato | Dónde se configura en Velneo |
|---|---|
| Servidor, solución e instancia de pruebas | vAdmin |
| URL del MCP de vServer | vAdmin (configuración del servicio MCP) |
| Host y puerto del VNC, y qué se ve en la sesión | vAdmin / administrador del servidor |
| URL base de la API REST de Administración | vAdmin |
| URL base de la API REST de Instancia | vAdmin (habilitar la API en la instancia) |
| vVersion instalado | Servidor |
| Jira: URL, proyecto y nombres exactos de las transiciones | Administrador del Jira |
| Servidor de repositorio (opcional): alias, URL de su MCP, solución y proyectos | vAdmin del servidor de repositorio |

**Nunca** guardes claves en `config.json`. Si el usuario quiere que no se le pidan cada vez, explícale cómo definir las variables de entorno indicadas en los campos `*_env`: las de los MCP y las API, la del VNC (`vnc.usuario_env`, `vnc.clave_env`) y las del usuario y la clave de cada componente (`credenciales_velneo`: vClient, vDevelop, vAdmin, vDataClient y repositorio). Con ellas, el asistente entra solo por VNC (`velneo38-vnc`, apartado 2.2).

En Windows, el usuario las define él mismo en su terminal (nunca a través del asistente, para que el valor no pase por la conversación):
```powershell
[Environment]::SetEnvironmentVariable("VELNEO_VCLIENT_CLAVE", "<clave>", "User")
```
Después hay que reiniciar el cliente de IA para que las lea.

## 3. Comprobaciones

Haz cada comprobación y anota el resultado:

1. **Documentación de Velneo**: haz una búsqueda sencilla con el MCP `velneo-docs` (por ejemplo "procesos"). Si no está, explica cómo añadir `https://doc.velneo.com/~gitbook/mcp` como servidor MCP.
2. **MCP de vServer**: lista sus herramientas y guárdalas en `.velneo-agente/mcp-herramientas.md` (nombre, para qué sirve, parámetros principales, fecha de la lectura). Haz una llamada de solo lectura (por ejemplo, listar proyectos de la solución). Sin MCP de vServer **no se puede programar**.
3. **VNC**: comprueba que el puerto responde. No pidas la clave todavía si no se va a usar en esta sesión.
4. **API REST de Administración**: si está habilitada, haz una consulta de solo lectura (estado o versión del servidor).
5. **API REST de Instancia**: si está habilitada, haz una consulta de solo lectura.
6. **vVersion**: confirma con el usuario que está instalado en el servidor. Se comprobará al guardar la primera versión.
7. **Jira**: si está habilitado, comprueba que hay herramientas de Jira disponibles y que se puede leer el proyecto.
8. **Servidor de repositorio**: si `repositorio.habilitado`, lista las herramientas de su MCP y haz una llamada de solo lectura (listar los proyectos de la solución). Comprueba que existen las de descarga y subida de proyectos (ver `velneo38-repositorio`).
9. **Credenciales Velneo**: comprueba qué variables de `vnc.*_env` y `credenciales_velneo` están definidas, **sin ver su valor** (`[ -n "${VAR+x}" ] && echo definida || echo falta`; una clave definida pero vacía es válida: usuario sin clave). Las que falten se pedirán en la sesión cuando hagan falta.

Las herramientas MCP se descubren siempre en el momento: si `mcp-herramientas.md` tiene más de un día o una llamada falla porque una herramienta no existe, vuelve a listarlas.

## 4. Resumen para el usuario

Muestra una tabla corta:

| Herramienta | Estado | Qué falta |
|---|---|---|
| Documentación Velneo | ✅ / ❌ | … |
| MCP de vServer | … | … |
| VNC | … | … |
| API Administración | … | … |
| API Instancia | … | … |
| vVersion | … | … |
| Jira | … | … |
| Repositorio | … | … |
| Credenciales Velneo | definidas / faltan | qué variables faltan (nunca su valor) |

Para cada ❌, ofrece: "¿Te doy la guía paso a paso o lo configuro yo por VNC en vAdmin?" (ver `velneo38-guia-configuracion`).
