# Límites y cifras de la plataforma

Todo de la página de límites ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/conoce-los-limites)) salvo que se indique otra.

## Base de datos

| Concepto | Límite |
|---|---|
| Tablas por instancia | 65.535 |
| Tablas en el servidor | 2.147.483.648 |
| Instancias en el servidor | 32.768 (el cociente de las dos anteriores) |
| Variable alfabética | 2 GB |
| Variable numérica | 10 bytes, el mismo rango que un campo |
| Objeto dentro del contenedor | 512 MB, y esa misma memoria libre en el servidor al meterlo o sacarlo |
| Objetos por contenedor | 2.176.782.335 |

### El contenedor se gasta con las modificaciones

Cada alta **y cada modificación** de un campo objeto (texto, texto enriquecido, binario, imagen) consume una etiqueta nueva. No se recuperan al borrar ni al compactar. Al agotarse, el servidor bloquea la escritura en ese campo.

Consumo ≈ registros × campos objeto × (1 + modificaciones medias).

Consecuencia al diseñar: un proceso que reescribe a menudo el mismo campo objeto, como un registro de actividad o un estado en JSON, es mal candidato. Usa campos alfa o una tabla de líneas.

### Precisión numérica

La misma página da dos cifras: dice que los cálculos internos usan 34 dígitos significativos y, al hablar del control de edición numérica, que en campos, procesos y fórmulas se garantizan 64. Para importes normales es indiferente; si dependes de más de 30 dígitos, compruébalo.

El control de **edición numérica** trabaja con `double`: para números muy largos, edición alfabética.

## Procesos

| Concepto | Valor |
|---|---|
| Colas de 4º plano por defecto | 9, configurables; se recomienda no pasar del número de núcleos |
| Procesos en espera por cola | 268.435.456 |
| Registros que precarga una rejilla | 65.000 ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/carga-de-registros-en-objetos-de-lista/rejillas/totales)) |

La página de planos describe el 4º plano como una cola secuencial ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/procesos-1-2-y-3-plano-cuando-usar-cada-uno)) y la de límites habla de varias concurrentes. No des por hecho ni el orden ni el paralelismo: mira la configuración de colas del servidor.

## Red

| Concepto | Tolerancia |
|---|---|
| Latencia | 300 ms |
| Dispersión de la latencia | 20 % |
| Pérdida de paquetes | 10 % |

Con valores peores no se garantiza el funcionamiento correcto.

## Memoria en vClient

- La caché se limita a unos 600 MB en total y 500 MB por tabla.
- Con el equipo por encima del 70 % de memoria usada empieza a limpiarla; cerca del 80 % casi deja de usarla.
- Consecuencia: un escritorio remoto con muchos vClient y poca memoria hace muchas más peticiones al servidor. Si «va lento solo en el RDP», mira la memoria antes que el código.

## Memoria en vServer

- Deja al menos un 25 % libre.
- Un proyecto puede ocupar en memoria ocho veces o más lo que ocupa en disco.
- Las transacciones en curso y los procesos en 3º y 4º plano la consumen mientras duran.
- El ideal tras arrancar es un 75 % libre. Regenerar índices puede usar hasta el 80 % de la memoria física.
- Máquina dedicada y, si es virtual, sin memoria dinámica.

### Estimar cuánta necesita

1. **N**: memoria del proceso vServer con las soluciones instaladas y sin instancias.
2. **M**: lo que sube al crear una instancia y mostrar tres tablas principales con volumen realista, más un 20 %. Cuantas más instancias midas, mejor.
3. Total: `( instancias * M ) + N`. Ejemplo de la documentación con vERP: `( 10 * 25 MB ) + 150 MB = 400 MB`.
4. Suma margen para procesos: al menos 0,5 GB, y 1 GB por cada 4 GB usados.

En la práctica mandan los procesos y las transacciones grandes, no las instancias.

### Vigilar el contenedor

Si un campo objeto se reescribe mucho, compara de vez en cuando su etiqueta con el máximo, `zzzzzz` en base 36. Se ve en vDataClient o en JavaScript con `oldFieldToString("CAMPO")`. Si se acerca, reparte los objetos en varias tablas.
