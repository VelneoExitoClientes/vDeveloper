---
name: velneo38-conocer-app
description: Explora la solución Velneo del cliente a través del MCP de vServer y mantiene un mapa de la aplicación (proyectos, tablas, campos clave, procesos, formularios, relaciones y nomenclatura) en .velneo-agente/mapa-aplicacion.md. Úsala antes de diseñar un cambio, cuando el usuario pregunte "cómo está hecha la app", "qué tablas hay", "dónde se calcula X", o cuando el mapa esté desactualizado.
---

# Conocer la aplicación del cliente

Antes de proponer un cambio hay que saber cómo está construida la aplicación. El mapa se guarda para no explorar todo cada vez.

## 1. ¿Hay mapa?

- Si existe `.velneo-agente/mapa-aplicacion.md`, léelo.
- Si no existe, o la petición toca una parte que no aparece en él, explora esa parte (paso 2).
- No hace falta mapear toda la solución de golpe: mapea lo que necesite la petición y amplía el mapa poco a poco.

## 2. Explorar por el MCP de vServer

Usa solo herramientas **de lectura** del MCP de vServer (consulta `.velneo-agente/mcp-herramientas.md`; si una herramienta no existe, vuelve a listarlas):

- Proyectos de la solución y su herencia (proyectos de datos y de aplicación).
- Tablas implicadas: campos, índices, enlaces (plurales, maestros) y eventos.
- Procesos, funciones y demás objetos relacionados con la petición.
- Formularios, rejillas y menús donde el usuario ve esa funcionalidad.
- Nomenclatura real que usa el cliente (prefijos, idioma), para seguirla.

Si algún concepto no está claro, consulta `velneo38-documentacion`.
Si la solución hereda de vERP y está instalada `velneo38-bp-verp`, léela: explica cómo ampliarlo sin tocarlo.

## 3. Actualizar el mapa

Mantén `mapa-aplicacion.md` con esta estructura, breve y fácil de leer:

```markdown
# Mapa de la aplicación — <solución>
_Última actualización: <fecha> (petición <ID>)_

## Proyectos
- <proyecto> — <para qué sirve> — hereda de: …

## Áreas funcionales
### <Área, por ejemplo Ventas>
- Tablas: <TABLA> (<qué guarda>; enlaces: …)
- Procesos clave: <PROCESO> (<qué hace>)
- Pantallas: <FORMULARIO / REJILLA>

## Nomenclatura observada
- …

## Cosas a tener en cuenta
- …
```

## 4. Resultado

Resume al usuario, en 3-5 líneas, qué partes de la aplicación afectan a la petición. Esta información alimenta `velneo38-disenar`.
