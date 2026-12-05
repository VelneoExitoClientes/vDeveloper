---
name: velneo38-informe
description: Genera, al terminar cada petición, un informe HTML autocontenido (un solo fichero, con las capturas incrustadas) que explica en lenguaje sencillo qué se pidió, qué se hizo, cómo se probó, la versión guardada y qué debe validar una persona. Úsala al cerrar una petición, o cuando el usuario diga "hazme el informe", "genera el resumen para validar", "documenta lo que hiciste".
---

# Informe final para personas

El informe lo lee alguien que **valida** el trabajo, no necesariamente un programador. Debe entenderse sin conocer Velneo por dentro.

## 1. Reunir la información

De `.velneo-agente/peticiones/<ID>/`:
- `peticion.md` → qué se pidió y quién lo pidió.
- `plan.md` → qué se entendió, cómo se resolvió, criterios de aceptación y quién aprobó el plan.
- `registro-cambios.md` → qué se creó o modificó (para el anexo técnico).
- `inspector-*.md` y `errores-aceptados.md` → estado de errores.
- `revision-*.md` → hallazgos de la revisión (fórmulas, cambios de ID, alcance).
- `pruebas.md` y `capturas/` → resultados y evidencias.
- Versión guardada con vVersion (comentario y fecha).

## 2. Escribir con lenguaje humano

- Frases cortas. Habla de lo que **ve y hace el usuario** ("ahora, al guardar un pedido de más de 100 unidades, se aplica un 5 % de descuento"), no de objetos internos.
- Evita la jerga: en lugar de "se ha añadido un campo de tipo numérico en la tabla PED_CAB", escribe "los pedidos guardan ahora el porcentaje de descuento". El detalle técnico va **solo** en el anexo plegable.
- Sé honesto: si algo no se pudo hacer o quedó con matices, dilo claramente arriba.
- Nunca incluyas credenciales ni datos personales completos.

## 3. Generar el HTML

1. Parte de `plantilla-informe.html` (en la carpeta de esta skill) y sustituye los marcadores `{{…}}`. Las secciones con varios elementos (pruebas, cambios, pasos) se repiten con el mismo marcado del ejemplo.
2. **Incrusta las capturas** como `data:image/png;base64,…` para que el fichero sea autocontenido (sin enlaces a ficheros externos). Si son muchas, incluye solo las que demuestran cada criterio. Para no superar unos pocos MB, reduce las capturas grandes a un ancho de unos 1200 px si tienes forma de hacerlo.
3. Guarda el resultado en `.velneo-agente/peticiones/<ID>/informe.html`.
4. Ábrelo o entrégalo al usuario según el cliente de IA (enviar el fichero, abrirlo en el navegador…).

## 4. Secciones del informe (en este orden)

1. **Cabecera**: título de la petición, ID (con enlace al Jira si lo hay), fecha y veredicto global (✅ Listo para validar / ⚠️ Con matices / ❌ Incompleto).
2. **En resumen**: 3-5 líneas con lo más importante.
3. **Lo que se pidió**: la petición original, resumida.
4. **Lo que hemos hecho**: explicación en lenguaje llano, por puntos, de lo que cambia para el usuario.
5. **Cómo lo hemos probado**: una tarjeta por criterio de aceptación, con resultado, explicación breve y captura.
6. **Cómo puedes validarlo tú**: pasos numerados para que la persona lo compruebe en vClient.
7. **Cosas a tener en cuenta**: riesgos, efectos en datos existentes, lo que no entraba en el trabajo, otros hallazgos. **Si hubo cambios de ID, van aquí los primeros y bien visibles**: ID antiguo y nuevo, quién lo aceptó y qué queda pendiente (por ejemplo, "hay que renombrar en el servidor el fichero de datos de la tabla X" o "se creó un traspaso del campo A al campo B").
8. **Calidad**: resumen del inspector de errores y errores aceptados con su motivo, y resumen de la revisión (`revision-*.md`): fórmulas agrupadas y, sobre todo, fórmulas antiguas que pueden estar calculando mal y quedaron pendientes de decisión.
9. **Versión guardada**: comentario y fecha de vVersion.
10. **Anexo técnico** (plegado): objetos creados o modificados, por proyecto, y referencias a la documentación.
