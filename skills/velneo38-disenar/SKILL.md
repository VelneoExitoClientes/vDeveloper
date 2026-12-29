---
name: velneo38-disenar
description: Analiza una petición de desarrollo Velneo y presenta al usuario una propuesta comprensible con su plan (qué se hará, cómo, qué objetos se tocan, criterios de aceptación, pruebas y riesgos) ANTES de programar. Itera con las correcciones del usuario hasta su aprobación explícita. Úsala tras recibir una petición (Jira o chat), cuando el usuario diga "diseña", "propón cómo hacerlo", "qué plan tienes", o cuando haya que cambiar el alcance de un trabajo en curso.
---

# Diseñar y aprobar el plan

**Regla de oro: sin plan aprobado no se modifica la solución.**

## 1. Analizar

1. Lee `peticion.md`, `normas-cliente.md` y la parte relevante de `mapa-aplicacion.md`.
2. Confirma con `velneo38-documentacion` la forma correcta de resolverlo en Velneo. Consulta la página de cada comando, función y tipo de objeto que piensas usar: el plan no puede apoyarse en algo que no esté comprobado en la documentación oficial.
3. Si están instaladas, lee `velneo38-bp-esencial` y las `velneo38-bp-*` del área afectada (tabla de `CLAUDE.md`) y aplica su criterio al plan. Si el plan se aparta de una de sus reglas, di por qué en Riesgos.
4. Si el cambio muestra, oculta, activa o desactiva controles, diséñalo según el ciclo de apertura de `CLAUDE.md`: manejadores de evento con los comandos correspondientes, conectados al **On show** (o a un evento posterior), nunca a la Pre- ni a la Post-inicialización. Si algún control afectado ya tiene condición de visible o de activo, incluye entre las dudas del punto 5 si el usuario prefiere la condición o el manejador (y, si elige el manejador, si se quita la condición). Refleja la respuesta en el plan técnico.
5. Si hay dudas que cambian el diseño, pregunta **antes** de escribir el plan. Junta las preguntas en un solo mensaje y propón una respuesta por defecto para cada una.

## 2. Escribir `plan.md`

Guárdalo en `.velneo-agente/peticiones/<ID>/plan.md` con esta estructura:

```markdown
# Plan — <ID>: <título corto>
Estado: BORRADOR v1   (BORRADOR vN → APROBADO vN)

## Lo que entendemos que necesitas
<2-4 frases en lenguaje llano, sin tecnicismos>

## Cómo lo vamos a resolver
<la idea explicada para una persona no técnica: qué verá el usuario final y qué cambia en su día a día>

## Plan técnico
| # | Paso | Objetos afectados (crear / modificar) | Proyecto |
|---|------|----------------------------------------|----------|
| 1 | …    | …                                      | …        |

## Lo que NO entra en este trabajo
- …

## Criterios de aceptación
- [ ] CA1: <cuando hago X, debe pasar Y>
- [ ] CA2: …
- [ ] (Solo en errores) Con los pasos que lo reproducían, el fallo ya no ocurre.

## Cómo lo vamos a probar
| Prueba | Criterio | Cómo (VNC en vClient / API de Instancia / vDataClient) | Datos de prueba |
|---|---|---|---|

## Riesgos y cosas a tener en cuenta
- <impacto en datos existentes, rendimiento, otras pantallas, permisos…>

## Referencias
- <enlaces a la documentación de Velneo consultada>
```

Pautas:
- Pasos pequeños y comprobables. Cada paso del plan técnico se podrá marcar como hecho en `registro-cambios.md`.
- Si el cambio afecta a datos existentes (nuevos campos obligatorios, recálculos, migraciones), dilo de forma explícita en Riesgos.
- **Evita cambiar identificadores (ID).** En Velneo todo se relaciona por el ID. Si la petición lo requiere, el paso debe decir claramente "Cambio de ID: <antiguo> → <nuevo>" e incluir en Riesgos:
  - **Tabla**: los datos no se migran solos; el programador tendrá que recuperarlos a mano cambiando en el servidor el identificador del fichero de datos de la tabla.
  - **Campo**: propuesta de **traspaso de campo** del ID antiguo al nuevo para no perder datos.
  - Objetos que referencian el ID y cómo quedan.
  Aprobar el plan **no sustituye** a la aceptación expresa que se pide justo antes de aplicar el cambio de ID (ver `velneo38-programar`).
- Si algo no se puede hacer por el MCP de vServer, indícalo en el paso y di cómo se hará (vDevelop por VNC o manual).

## 3. Presentar

En el chat, muestra **solo** las secciones "Lo que entendemos", "Cómo lo vamos a resolver", el plan técnico resumido, los criterios de aceptación y los riesgos. Indica dónde está el plan completo.
Termina con una pregunta clara: "¿Lo apruebas así o quieres cambiar algo?".

## 4. Iterar hasta la aprobación

- Con cada corrección, actualiza `plan.md`, sube la versión (BORRADOR v2, v3…) y presenta solo lo que cambió.
- Cuando el usuario apruebe de forma explícita, cambia el estado a `APROBADO vN`, apunta quién lo aprobó y cuándo, y continúa el flujo de `velneo38-asistente`.
- Si la petición viene de Jira, publica en el Jira un comentario con el resumen del plan aprobado (ver `velneo38-jira`).

## 5. Cambios después de aprobar

Si durante el desarrollo o las pruebas aparece algo que cambia el alcance, **para**, explica el motivo, actualiza el plan (APROBADO v1 → BORRADOR v2) y vuelve a pedir la aprobación.
