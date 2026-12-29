---
name: velneo38-revisar
description: Revisor de lo programado en Velneo 38. Comprueba los objetos creados o modificados contra las reglas de oro del asistente — sobre todo que TODAS las fórmulas (contenidos iniciales, campos fórmula, condiciones, filtros, expresiones de procesos, columnas…) estén agrupadas con paréntesis, porque Velneo no aplica precedencia de operadores — además de cambios de ID, nomenclatura y alcance del plan. Úsala después de cada bloque de cambios (junto al inspector de errores), antes de pasar a pruebas, o cuando el usuario diga "revisa lo programado", "revisa las fórmulas".
---

# Revisión de lo programado

El inspector de errores detecta errores que Velneo reconoce. Esta revisión detecta lo que **Velneo da por bueno pero calcula o funciona mal**. Se ejecuta después de cada bloque de cambios, junto a `velneo38-inspector-errores`.

## Alcance

- **Siempre**: los objetos de `registro-cambios.md` de la petición en curso.
- **Bajo petición del usuario**: un proyecto o toda la solución. En ese caso los hallazgos en objetos que no se tocaron se **informan**, no se corrigen sin permiso (ver apartado 1.4).

Lee los objetos con herramientas de **lectura** del MCP de vServer. Para localizar fórmulas, busca en la lista de herramientas una de búsqueda por propiedades o de exportación del objeto completo.

## 1. Fórmulas: paréntesis obligatorios (regla de oro)

Velneo **no contempla la precedencia de operadores**: calcula **de izquierda a derecha** y solo los paréntesis agrupan.

| Fórmula escrita | Cómo la calcula Velneo | Resultado | Forma correcta |
|---|---|---|---|
| `2 + 3 * 4` | `(2 + 3) * 4` | 20 (no 14) | `2 + (3 * 4)` |
| `#PRECIO - #PRECIO * #DTO / 100` | `((#PRECIO - #PRECIO) * #DTO) / 100` | 0 | `#PRECIO - ((#PRECIO * #DTO) / 100)` |
| `#A = 1 & #B = 2` | `((#A = 1) & #B) = 2` | incorrecto | `(#A = 1) & (#B = 2)` |
| `#TOTAL > 0 \| #ESTADO = 3` | `((#TOTAL > 0) \| #ESTADO) = 3` | incorrecto | `(#TOTAL > 0) \| (#ESTADO = 3)` |

### 1.1 Dónde buscar fórmulas

Revisa **cualquier propiedad que contenga una fórmula**, entre otras:
- Contenido inicial de campos.
- Campos fórmula.
- Condiciones: de visibilidad, de activación, de filtro, condiciones de procesos y eventos.
- Expresiones de comandos de proceso (asignar valores, modificar campos, condicionales, bucles…).
- Columnas de rejillas, controles de formulario, informes, búsquedas y filtros.
- Cualquier otra propiedad de tipo fórmula que muestre el objeto.

### 1.2 Qué es un hallazgo

Es un hallazgo **toda fórmula con más de un operador** (aritmético, de comparación o lógico) en la que **alguna operación no esté agrupada con paréntesis**.
Aunque el resultado de izquierda a derecha coincida con el deseado (por ejemplo, `#A + #B + #C`), se agrupa igualmente: `(#A + #B) + #C`. Así la intención queda escrita y no se rompe si alguien la amplía después.

No es hallazgo: una sola operación (`#A * 2`), una función con argumentos simples (por ejemplo, redondear `#IMPORTE` a 2 decimales), o fórmulas ya agrupadas por completo.
Las funciones cuentan como un operando, pero **sus argumentos se revisan por separado** con la misma regla.

### 1.3 Corregir fórmulas propias (de esta petición)

- Agrupa según **lo que se quiere calcular** (lo que dice el plan), no según cómo se calcula hoy.
- Si la intención no está clara, pregunta al usuario antes de corregir.
- Corrige con `velneo38-programar` y apúntalo en `registro-cambios.md`.
- **Al escribir fórmulas nuevas, agrúpalas desde el principio**: la revisión no debería encontrar nada en lo que acabas de programar.

### 1.4 Fórmulas que ya existían

Una fórmula antigua sin paréntesis **puede estar calculando hoy algo distinto de lo que parece**, y puede que los usuarios ya cuenten con ese resultado. Por eso:
1. **No la cambies por tu cuenta.** Informa: objeto, fórmula actual, cómo la calcula Velneo en realidad y la propuesta agrupada según la intención probable.
2. Si al agruparla cambiaría el resultado actual, **dilo de forma explícita** ("hoy calcula X; con la corrección calculará Y; afecta a los datos ya guardados").
3. Corrígela solo si el usuario lo aprueba. Si cambia el alcance, pasa por `velneo38-disenar`.

## 2. Otras comprobaciones

| Comprobación | Qué mirar |
|---|---|
| **Uso según la documentación** | Cada comando, función y propiedad usados en lo programado figura en `documentacion.md` y se usa como dice la documentación oficial (parámetros, tipos, valor de retorno). Lo que no se haya consultado, se consulta ahora. |
| **Cambios de ID** | Todo cambio de ID de `registro-cambios.md` tiene aceptación expresa anotada y lo acordado sobre los datos (fichero de datos de la tabla o traspaso de campo). Ver las reglas de oro de `CLAUDE.md`. |
| **Alcance** | Todo lo modificado corresponde a un paso del plan aprobado. Si hay algo fuera del plan, se informa. |
| **Nomenclatura** | Los objetos nuevos siguen `normas-cliente.md` y la nomenclatura del `mapa-aplicacion.md`. |
| **Ciclo de apertura de formularios** | Es hallazgo: un manejador conectado a la Pre- o a la Post-inicialización que muestre, oculte, active o desactive un control (el On show lo anula); un manejador de la Pre-Inicialización que actúe sobre controles; o un control con condición de visible o de activo y, además, un manejador que lo cambie, sin que el usuario lo haya decidido. Ver la regla de oro de `CLAUDE.md`. |
| **Referencias** | Lo que se renombró o borró no sigue referenciado en otros objetos. |

### 2.1 Revisión técnica

Si está instalada, pasa también la lista de **`velneo38-bp-revision`** sobre los mismos objetos: ámbito, triggers, transacciones, planos, índices, rendimiento y nombres. No repitas lo ya comprobado en los apartados 1 y 2.
Anota sus hallazgos en la misma tabla del apartado 3, con su nivel (rompe / degrada / mantener) al principio de la columna "Hallazgo". En objetos previos se informa, no se corrige sin permiso.

## 3. Resultado

Guarda la revisión en `peticiones/<ID>/revision-<n>.md`:

```markdown
# Revisión <n> — <ID>
| # | Objeto | Propiedad | Hallazgo | Actual | Propuesta | Tipo (propio / previo) | Estado (corregido / pendiente / aceptado) |
```

Resume al usuario en una línea, por ejemplo: "Revisión: 3 fórmulas agrupadas (propias, corregidas), 1 fórmula antigua con riesgo (pendiente de tu decisión), sin otros hallazgos".
No se pasa a pruebas con hallazgos **propios** sin corregir; los de nivel "mantener" pueden quedar aceptados por el usuario. Los hallazgos previos pueden quedar pendientes si el usuario lo decide, y se anotan en el informe.
