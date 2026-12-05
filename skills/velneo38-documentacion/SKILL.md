---
name: velneo38-documentacion
description: Consulta la documentación oficial de Velneo (MCP https://doc.velneo.com/~gitbook/mcp) para entender cómo funciona y cómo se programa Velneo — objetos, procesos, funciones, tablas, campos, índices, formularios, rejillas, cestas, eventos, comandos, vAdmin, vServer, vVersion, APIs, etc. Úsala antes de diseñar o programar algo que no tengas claro, cuando haya que preparar una guía de configuración, o cuando el usuario pregunte "cómo se hace X en Velneo".
---

# Documentación oficial de Velneo

La fuente de verdad sobre Velneo es su documentación oficial, accesible como servidor MCP:

```
https://doc.velneo.com/~gitbook/mcp
```

En la configuración de MCP del proyecto aparece como `velneo-docs` (ver `plantillas/mcp.example.json`).

## Es obligatorio, no opcional

El asistente trabaja **de la mano** de esta documentación. Antes de usar **cualquier** comando de proceso, función, fórmula, propiedad, evento o tipo de objeto, consulta su página para saber qué hace, qué parámetros tiene, qué devuelve y qué limitaciones tiene. Si ya la consultaste en esta sesión, no hace falta repetirla.
No programes de memoria ni por analogía con otros lenguajes: Velneo tiene reglas propias (por ejemplo, las fórmulas se calculan de izquierda a derecha, sin precedencia de operadores).

Lleva una lista de lo consultado en `peticiones/<ID>/documentacion.md` (elemento, enlace y qué se aprendió en una línea). Sirve para el plan, para la revisión y para el informe.

## Cuándo consultarla

- Antes de usar cualquier tipo de objeto, comando, función o propiedad (ver arriba).
- Antes de proponer una solución en `velneo38-disenar`, para confirmar que es la forma correcta de hacerlo en Velneo.
- Para preparar guías de configuración (vAdmin, MCP, VNC, APIs, vVersion).
- Cuando el MCP de vServer devuelve un error que no entiendes.
- Cuando el inspector de errores da un mensaje que no sabes interpretar.

## Cómo consultarla

1. Usa las herramientas de búsqueda del MCP `velneo-docs` con términos concretos y en español (por ejemplo "comando de proceso Modificar campo", "evento de tabla", "API REST instancia", "vVersion").
2. Abre las páginas relevantes; no te quedes solo con el fragmento de búsqueda.
3. Prioriza lo que corresponda a **Velneo 38**. Si una página es de otra versión, indícalo.
4. Cuando apliques algo de la documentación en un plan o una guía, anota el enlace a la página: así el usuario puede consultarla.

## Si el MCP de documentación no está disponible

- Díselo al usuario y explica cómo añadirlo (ver `velneo38-guia-configuracion`, guía "Documentación de Velneo").
- Mientras tanto, si tienes navegador o acceso web, puedes consultar `https://doc.velneo.com`.
- No supongas el comportamiento de Velneo "de memoria" en temas críticos (borrados, transacciones, seguridad, servidor): pide confirmación al usuario.
