---
name: velneo38-jira
description: Gestiona las peticiones que llegan por Jira para el asistente Velneo 38 — leer la incidencia completa, comentar el plan aprobado, mover la tarea por los estados configurados y dejarla "Lista para validar" al terminar (nunca la cierra). Úsala cuando el usuario pase una clave o enlace de Jira, diga "trabaja el jira X", "qué jiras tengo asignados", o al empezar y terminar cada fase de una petición de Jira.
---

# Peticiones por Jira

Requiere `config.json → jira.habilitado: true` y herramientas de Jira disponibles (por ejemplo, el conector de Atlassian). Si no hay herramientas de Jira, trabaja la petición como si viniera del chat y dile al usuario que actualice el Jira a mano.

## 1. Leer la petición

- Lee la incidencia completa: título, descripción, criterios de aceptación si los hay, comentarios, adjuntos y subtareas.
- Guarda un resumen en `peticiones/<CLAVE>/peticion.md`, con el enlace.
- Si la petición no está clara, pregunta en el chat. Si el usuario lo prefiere, publica las preguntas como comentario en el Jira.

Para "qué jiras tengo": busca las incidencias del proyecto configurado asignadas al usuario y sin resolver, y muéstralas en una tabla corta.

## 2. Estados (transiciones configurables)

Los nombres de los estados cambian en cada empresa: están en `config.json → jira.transiciones`.

1. Antes de mover la tarea, consulta las transiciones disponibles de la incidencia.
2. Usa la que coincida con el nombre configurado. Si no existe o el nombre no coincide, **no adivines**: pregunta al usuario cuál usar y ofrécete a actualizar `config.json`.
3. Si un campo de la configuración está vacío, no muevas la tarea en esa fase.

| Momento | Transición configurada |
|---|---|
| Empieza el análisis | `al_empezar_analisis` |
| Plan aprobado, empieza el desarrollo | `al_empezar_desarrollo` |
| Empiezan las pruebas | `al_empezar_pruebas` |
| Trabajo terminado | `al_terminar` → **Listo para validar** |

**Nunca** cierres ni resuelvas la tarea: la valida una persona.

## 3. Comentarios

Publica comentarios cortos y comprensibles:
- **Plan aprobado**: "Plan aprobado el <fecha> por <usuario>. Resumen: … Criterios de aceptación: …".
- **Al terminar**: qué se hizo (3-5 puntos), resultado de las pruebas (N criterios OK), versión guardada (comentario de vVersion), errores del inspector aceptados (si los hay) y qué debe validar la persona.
- Si `adjuntar_informe` es true y la herramienta lo permite, adjunta `informe.html`. Si no se puede adjuntar, indica dónde está el informe.

No pongas nunca credenciales, URLs internas con tokens ni datos personales en los comentarios.

## 4. Si la tarea vuelve con correcciones

Cuando quien valida devuelve la tarea con comentarios:
1. **Lee todos** los comentarios nuevos antes de tocar nada.
2. **Reformula** cada punto con tus palabras en `peticion.md`, numerado.
3. **Compruébalo contra la aplicación**: lee los objetos y, si hace falta, reprodúcelo por VNC. Distingue entre lo que es un fallo de lo que se entregó, un cambio nuevo y un malentendido.
4. Si algún punto no está claro, **pregunta antes de cambiar nada**, también lo de los demás puntos, porque pueden estar relacionados.
5. Si un punto contradice la documentación oficial o rompería algo, dilo con argumentos y un enlace. No lo apliques sin más.
6. Lo que sea un cambio nuevo, fuera del plan aprobado, vuelve a `velneo38-disenar`. Lo que esté dentro del plan, se corrige punto a punto, probando cada uno.
7. Responde en el Jira punto por punto: qué se hizo y cómo se comprobó, o por qué no se hizo.
