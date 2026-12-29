---
name: velneo38-depurar
description: Busca la causa de un fallo en una aplicación Velneo 38 antes de arreglarlo, con un método fijo. Úsala con los Jiras de tipo error, cuando una prueba falla o cuando algo se comporta de forma inesperada, antes de proponer ningún arreglo.
---

# Depurar un fallo

**Regla: no se arregla nada sin conocer la causa.** Arreglar el síntoma no vale.

## 1. Reproducir

1. Reproduce el fallo por VNC (`velneo38-vnc`) con pasos exactos, y guarda la captura en `capturas/antes-<n>.png`.
2. Anota en `peticiones/<ID>/depuracion.md` los pasos, lo esperado, lo obtenido y el mensaje de error exacto.
3. Si no se reproduce siempre, recoge más datos (usuario, ficha, plataforma, versión). No supongas.

## 2. Buscar la causa

1. Lee los objetos implicados por el MCP: el formulario, sus manejadores y conexiones de evento, los procesos que lanza y los campos que usa.
2. Revisa primero las causas típicas de Velneo:
   - No se reinició la solución después del último cambio.
   - Fórmulas sin paréntesis (Velneo calcula de izquierda a derecha).
   - El ciclo de apertura: un comando en la Pre- o la Post-inicialización que el On show anula.
   - Herencia: el objeto se ha cambiado en un proyecto distinto del que se ejecuta.
   - Plano de ejecución: el proceso corre en otro plano y no ve las variables o la ficha que esperas.
   - Cambios recientes: mira `registro-cambios.md` y, si hace falta, la versión anterior en vVersion.
   Si está instalada, mira también la skill `velneo38-bp-*` del área; si el fallo es de lentitud, `velneo38-bp-rendimiento`.
3. Busca un objeto parecido que **sí** funcione y anota todas las diferencias, por pequeñas que sean.
4. Consulta la documentación oficial de cada comando o función implicada (`velneo38-documentacion`).

## 3. Una hipótesis cada vez

1. Escribe en `depuracion.md`: "Creo que la causa es X porque Y".
2. Comprueba esa hipótesis con la lectura o la prueba más pequeña posible. No cambies varias cosas a la vez.
3. Si no se confirma, descártala y plantea otra. No acumules arreglos.
4. Si no entiendes algo, dilo y pregunta. No lo supongas.

## 4. Arreglar

1. El arreglo tiene que estar en el plan aprobado. Si no lo está, vuelve a `velneo38-disenar` con la causa encontrada.
2. Haz un solo cambio, dirigido a la causa, con `velneo38-programar` (reinicio incluido).
3. Repite el escenario del punto 1 y guarda `capturas/despues-<n>.png`. Solo si ya no falla está corregido (regla de la evidencia de `CLAUDE.md`).

## 5. Si tres arreglos no funcionan, para

Después de tres intentos fallidos no hagas un cuarto. Explícale al usuario qué has probado y qué descartaste, y decidid juntos. Puede que el problema esté en el diseño, o que sea un fallo de Velneo (en ese caso, prepara el correo a soporte@velneo.com como dice `CLAUDE.md`).
