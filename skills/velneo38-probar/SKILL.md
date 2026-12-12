---
name: velneo38-probar
description: Prueba un desarrollo Velneo 38 contra los criterios de aceptación del plan aprobado — de forma visual en vClient por VNC y, si hace falta, comprobando datos con la API REST de Instancia o vDataClient. Guarda las evidencias (capturas) y el resultado en pruebas.md. Úsala tras programar, o cuando el usuario diga "prueba", "verifica", "comprueba que funciona".
---

# Probar el desarrollo

## 1. Preparar

1. Lee los **criterios de aceptación** y la tabla "Cómo lo vamos a probar" de `plan.md`.
2. **Comprueba que la solución se reinició después del último cambio** hecho por el MCP (mira `registro-cambios.md`). Si no consta, reiníciala antes de probar (`velneo38-programar`, apartado 2.1). Sin ese reinicio, la prueba no vale.
   Comprueba también que la instancia de pruebas (`config.json → vserver.instancia_pruebas`) tiene los cambios.
3. Prepara los datos de prueba:
   - Preferible: crearlos desde vClient, como haría un usuario.
   - Alternativa: con la API REST de Instancia (`velneo38-api-instancia`), **solo en desarrollo/pruebas**.
   - Apunta los datos de prueba creados para poder limpiarlos al final si el usuario quiere.

## 2. Ejecutar

Para cada criterio de aceptación:
1. Conéctate por VNC (`velneo38-vnc`) y abre **vClient** con la instancia de pruebas. Entra con las variables de `credenciales_velneo.vclient` (`velneo38-vnc`, apartado 2.2) o, si no están definidas, pide usuario y clave.
2. Reproduce el escenario paso a paso como lo haría el usuario final.
3. Comprueba el resultado **en pantalla** y, si aplica, también en los datos (API de Instancia o vDataClient).
4. Guarda la captura que lo demuestra en `capturas/`.
5. Prueba también algún caso límite razonable (campo vacío, valor negativo, registro sin enlace…).
6. Si la petición es un error, repite el escenario exacto que lo reproducía y guarda la captura de "después" junto a la de "antes", para que el informe muestre las dos.

Anota cualquier cosa extraña que veas aunque no forme parte de la prueba: va en "Otros hallazgos".

## 3. Registrar en `pruebas.md`

```markdown
# Pruebas — <ID>
Fecha: … · Instancia: … · Usuario de prueba: <solo el nombre, nunca la clave>

| Criterio | Qué se hizo | Qué se esperaba | Qué pasó | Resultado | Evidencia |
|---|---|---|---|---|---|
| CA1 | … | … | … | ✅ OK / ❌ KO | capturas/01-….png |

## Otros hallazgos (no pedidos)
- … (o "Ninguno")

## Datos de prueba creados
- …
```

## 4. Si algo falla

- Si un criterio falla y la causa no es evidente, usa **`velneo38-depurar`** antes de tocar nada.
- Si un control no se ve o no está activo como esperabas, revisa primero el ciclo de apertura (regla de oro de `CLAUDE.md`): sus condiciones de visible y de activo, y en qué señal se ejecuta el manejador que lo cambia. Un comando en la Pre- o la Post-inicialización lo anula el refresco del On show. Descártalo antes de dar el caso por fallido o de reportarlo a soporte como fallo de Velneo.
- Si la causa está dentro de lo aprobado: corrige con `velneo38-programar`, pasa el inspector y **repite la prueba completa del criterio**.
- Si el arreglo cambia el alcance: vuelve a `velneo38-disenar`.
- Si la corrección se hace por el MCP, **reinicia la solución** antes de repetir la prueba.
- Si parece un fallo de la plataforma Velneo, del MCP o de otra herramienta: avisa al usuario y prepárale el correo para **soporte@velneo.com** con:
  1. Qué sucede (esperado frente a obtenido, versión, herramienta y mensaje de error exacto).
  2. Pasos numerados para reproducirlo.
  3. Si es posible, un `.vin` de ejemplo que lo reproduzca.
  Anótalo también en "Otros hallazgos" de `pruebas.md`.

## 5. Resultado

No se pasa a guardar versión e informe hasta que todos los criterios estén en ✅, salvo que el usuario decida aceptar alguno en ❌ (apúntalo en `pruebas.md` con su motivo).
Cada ✅ o ❌ de `pruebas.md` tiene que tener su evidencia (captura o lectura) obtenida después del último cambio. Si un criterio no se ha podido comprobar, ponlo como **sin comprobar**, no como ✅.
