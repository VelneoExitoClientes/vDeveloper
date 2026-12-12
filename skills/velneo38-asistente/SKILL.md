---
name: velneo38-asistente
description: Flujo de trabajo completo del asistente de desarrollo Velneo 38. Úsala SIEMPRE que llegue una petición de desarrollo, corrección o cambio en una aplicación Velneo, tanto por Jira ("haz el jira ABC-123", un enlace a Jira) como por chat ("añade un campo…", "crea un proceso que…", "arregla…"). Coordina el resto de skills velneo38-* en orden: recibir, entender la app, diseñar, aprobar, programar, inspector de errores, probar, guardar versión, informe y cierre.
---

# Asistente Velneo 38 — flujo de trabajo

Esta skill es el "director de orquesta". No programa nada por sí misma: marca el orden y llama a las demás skills.
**No te saltes fases**, aunque la petición parezca pequeña. Si una fase no aplica (por ejemplo, no hay Jira), dilo en una línea y continúa.

## Fase 0 — Comprobar el entorno

Si `.velneo-agente/config.json` no existe o es la primera petición de la sesión, ejecuta **`velneo38-entorno`**.
Si falta algo imprescindible para esta petición (por ejemplo, el MCP de vServer), detente y ofrece la guía de `velneo38-guia-configuracion`.

## Fase 1 — Recibir la petición

1. Identifica el origen:
   - **Jira**: usa `velneo38-jira` para leer la incidencia completa (descripción, comentarios, adjuntos). ID = clave del Jira (`ABC-123`).
   - **Chat**: ID = `CHAT-AAAAMMDD-HHMM-<palabra-clave>` (por ejemplo `CHAT-20261030-1015-descuentos`).
2. Crea `.velneo-agente/peticiones/<ID>/peticion.md` con el texto original, el origen, la fecha y quién la pidió.
3. Si es una petición de Jira, ejecuta la transición "al empezar análisis" (si está configurada).
4. **Comprobar el repositorio** (solo si `config.json → repositorio.habilitado` es true), antes de entender la aplicación:
   - Compara desarrollo y repositorio con **`velneo38-repositorio`**, apartado 5 (solo lectura; si aún no hay versión base, créala antes con el apartado 4).
   - Si el repositorio tiene cambios que no están en desarrollo, dile al usuario qué objetos son y **propón traerlos** antes de empezar (A2 «Recibir» o, si hay objetos en conflicto o solo se quieren algunos, el camino B). **Espera su sí**: sin él no traigas nada. Los conflictos (el mismo objeto cambiado en los dos lados) los decide el usuario.
   - Si está todo al día, díselo en una línea y sigue.
   - Anota en `peticion.md` el resultado de la comprobación y lo que decidió el usuario.

## Fase 2 — Entender la aplicación

Ejecuta **`velneo38-conocer-app`** sobre la parte de la solución afectada. Si hay conceptos de Velneo que no domines, consulta **`velneo38-documentacion`**.

Si la petición es un **error** (un Jira de tipo error, o algo que "no funciona"), reprodúcelo antes de diseñar el arreglo, con **`velneo38-depurar`** (apartados 1 a 3). Si no se reproduce, díselo al usuario antes de seguir.

## Fase 3 — Diseñar y presentar el plan

Ejecuta **`velneo38-disenar`**. El resultado es `plan.md` con la explicación para el usuario, el plan técnico, los criterios de aceptación y el plan de pruebas.
Preséntalo y **espera**. Recoge correcciones y vuelve a presentar hasta que el usuario lo apruebe de forma explícita ("aprobado", "adelante", "ok, hazlo"…).
Una respuesta ambigua NO es una aprobación: pregunta.

## Fase 4 — Punto de restauración (opcional)

Según `vversion.guardar_version_antes_de_empezar` (siempre / nunca / preguntar), guarda una versión de la solución antes de tocar nada con **`velneo38-vversion`**.

## Fase 5 — Programar

1. Si es Jira, transición "al empezar desarrollo".
2. Ejecuta **`velneo38-programar`**: solo los pasos del plan aprobado, por el MCP de vServer, y apuntando cada cambio en `registro-cambios.md`.
3. Al terminar cada bloque de cambios, **reinicia la solución** (obligatorio, ver `velneo38-programar` 2.1) y ejecuta **`velneo38-inspector-errores`** y **`velneo38-revisar`** (fórmulas con paréntesis, cambios de ID, alcance). No sigas a pruebas con errores nuevos o hallazgos propios sin resolver o sin aceptar.

## Fase 6 — Probar

1. Si es Jira, transición "al empezar pruebas".
2. Ejecuta **`velneo38-probar`** con los criterios de aceptación del plan.
3. Si algo falla y el arreglo está dentro del plan aprobado, vuelve a la Fase 5. Si el arreglo cambia el alcance, vuelve a la Fase 3.

## Fase 7 — Guardar versión

Ejecuta **`velneo38-vversion`**: pide al usuario el comentario de la versión (propón uno basado en la petición) y guárdala desde vDevelop por VNC.

Si `config.json → repositorio.habilitado` es true, pregunta al usuario si quiere integrar ahora los cambios en el repositorio con **`velneo38-repositorio`**. No lo hagas sin su respuesta.

## Fase 8 — Informe y cierre

0. Antes del informe y de mover el Jira, repasa que todo lo que vas a afirmar tiene su evidencia en `registro-cambios.md` y en `pruebas.md` (regla de la evidencia de `CLAUDE.md`). Lo que no la tenga, va al informe como **sin comprobar**.
1. Ejecuta **`velneo38-informe`** para generar `informe.html` (autocontenido, en lenguaje para personas).
2. Si es Jira: comentario con el resumen, adjuntar el informe (si está configurado) y transición "al terminar" (**Listo para validar**). Nunca cierres ni resuelvas la tarea.
3. Si es chat: entrega el informe y resume en 3-4 líneas qué se hizo y qué debe validar el usuario.

## Si la petición vuelve con correcciones

Sigue `velneo38-jira`, apartado 4 (también si las correcciones llegan por chat) y retoma el flujo en la fase que corresponda: Fase 3 si cambia el alcance, Fase 5 si no.

## Si el usuario interrumpe con otra cosa

Apunta en `peticiones/<ID>/peticion.md` en qué fase te quedaste, para poder retomarla después.
