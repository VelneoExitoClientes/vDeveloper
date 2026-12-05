---
name: velneo38-inspector-errores
description: Ejecuta el inspector de errores de Velneo sobre la solución durante el desarrollo, clasifica los errores (nuevos por el cambio, previos, aceptados), corrige los que corresponda y permite al usuario mantener errores concretos registrándolos en errores-aceptados.md. Úsala después de cada bloque de cambios, antes de pasar a pruebas, o cuando el usuario diga "pasa el inspector", "revisa errores", "qué errores tiene la solución".
---

# Inspector de errores

## 1. Ejecutar el inspector

1. **Por el MCP de vServer (preferido)**: busca en la lista actual de herramientas del MCP una que ejecute el inspector o la validación de la solución (por ejemplo, con "inspector", "error", "validar" o "check" en el nombre o la descripción). Úsala sobre los proyectos afectados o sobre toda la solución.
2. **Por vDevelop (alternativa)**: si el MCP no la ofrece, abre vDevelop por VNC (`velneo38-vnc`), abre la solución y lanza el **inspector de errores**. Lee la lista de errores de la pantalla (haz captura).

Guarda el resultado en `peticiones/<ID>/inspector-<n>.md` (n = número de pasada).

## 2. Clasificar cada error

| Tipo | Cómo se reconoce | Qué hacer |
|---|---|---|
| **Nuevo** | Está en un objeto de `registro-cambios.md` o no aparecía en la pasada anterior | Corregirlo (paso 3) |
| **Previo** | Ya existía antes del cambio y no está en objetos tocados | Informar; proponer arreglo solo si el usuario quiere |
| **Aceptado** | Coincide (objeto + mensaje) con una fila de `.velneo-agente/errores-aceptados.md` | No volver a proponerlo |

La primera vez en una petición, si no hay pasada anterior, ejecuta el inspector **antes** de programar para tener la referencia.

## 3. Corregir

- Para cada error nuevo, entiende la causa (consulta `velneo38-documentacion` si el mensaje no es claro) y corrígelo con `velneo38-programar`.
- Si la corrección se sale del plan aprobado, pregunta antes.
- Vuelve a pasar el inspector hasta que no queden errores nuevos sin decidir.

## 4. Convivir con un error (decisión del usuario)

Si el usuario decide mantener un error:
1. Pide el motivo en una frase.
2. Añade una fila en `errores-aceptados.md` con: objeto, mensaje resumido, motivo, quién lo aceptó, fecha e ID de la petición.
3. A partir de ahí no se propone como pendiente, pero **avisa si su mensaje cambia** o si aparecen errores nuevos en el mismo objeto.

El usuario puede pedir en cualquier momento "lista los errores aceptados" o "deja de aceptar el error X" (se elimina la fila).

## 5. Resumen

Muestra al usuario una línea por tipo: "Nuevos: 0 · Previos: 3 (sin cambios) · Aceptados: 1". El resumen final aparece en el informe.
