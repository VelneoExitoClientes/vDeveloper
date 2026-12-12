---
name: velneo38-vversion
description: Guarda una versión de la solución Velneo con vVersion abriendo vDevelop por VNC (esta acción todavía no está disponible en el MCP de vServer). Pide al usuario el comentario de la versión. Úsala al terminar un desarrollo probado, antes de empezar cambios si se quiere un punto de restauración, o cuando el usuario diga "guarda versión", "haz una versión", "vVersion".
---

# Guardar versión con vVersion

vVersion debe estar **instalado en el servidor**. De momento, guardar una versión **no se puede hacer por el MCP de vServer**: se hace desde **vDevelop** por VNC.

> Antes de empezar, revisa la lista de herramientas del MCP (`mcp-herramientas.md`, o vuelve a listarlas). Si en el futuro aparece una herramienta para guardar versión, úsala en lugar de este procedimiento.

## 1. Pedir el comentario

1. Propón un comentario basado en la petición, por ejemplo:
   `ABC-123 — Descuento por volumen en pedidos de venta (campo, cálculo y aviso en la ficha)`
2. Pregunta al usuario: "¿Guardo la versión con este comentario o prefieres otro?".
3. Usa exactamente el comentario que confirme el usuario.

## 2. Abrir vDevelop y la solución

1. Conéctate por VNC (`velneo38-vnc`), con las variables de `vnc.*_env` o, si no están definidas, pidiendo usuario y clave del VNC.
2. Abre **vDevelop** (según `vnc.que_hay_en_el_escritorio`).
3. Conéctate al vServer de `config.json`. Entra con el **usuario y la clave de desarrollo** de las variables de `credenciales_velneo.vdevelop` (`velneo38-vnc`, apartado 2.2) o, si no están definidas, pídeselos al usuario.
4. Abre la solución `config.json → vserver.solucion`.

## 3. Guardar la versión

1. Busca en vDevelop la opción de **guardar versión de la solución** (vVersion). Si no la encuentras, consulta `velneo38-documentacion` ("vVersion guardar versión") antes de buscar al azar.
2. Escribe el comentario confirmado y acepta.
3. Haz una captura de la confirmación y guárdala en `peticiones/<ID>/capturas/` (por ejemplo `90-version-guardada.png`).
4. Si aparece un error (vVersion no instalado, sin permisos, solución bloqueada…), haz una captura, explícaselo al usuario y ofrece la guía de `velneo38-guia-configuracion` ("vVersion").

## 4. Registrar y cerrar

- Añade en `registro-cambios.md` una línea con la fecha, el comentario de la versión y quién lo aprobó.
- Cierra la solución y vDevelop si los abriste tú, y desconecta el VNC.
- El comentario y la fecha de la versión aparecen en el informe final (`velneo38-informe`).
