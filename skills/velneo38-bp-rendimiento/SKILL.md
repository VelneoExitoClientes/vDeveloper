---
name: velneo38-bp-rendimiento
description: Rendimiento y escalabilidad en Velneo, sobre todo en cloud. Cubre viajes al servidor, caché de fichas, elección de plano de ejecución, transacciones grandes, rejillas y formularios que tardan en abrir, totales, variables globales en disco y en memoria, importaciones masivas, tareas de mantenimiento, medición y límites de la plataforma. Úsala cuando algo vaya lento, cuando un proceso vaya a tocar miles de registros, cuando la aplicación se use en cloud, al dimensionar tablas o al revisar si un diseño aguantará el crecimiento.
---

# Rendimiento en Velneo

La regla que explica casi todo: **el enemigo es el número de viajes entre cliente y servidor**, no la cantidad de cálculo. En local la latencia no se nota y tapa el problema; en cloud cada petición la paga el usuario. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/arquitectura/programa-en-cloud))

- [references/limites.md](references/limites.md): límites y cifras de la plataforma. Léelo al dimensionar tablas, ficheros en base de datos, colas o memoria.

## Mide antes de cambiar nada

**[BP]** No optimices por intuición. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/medir-antes-de-optimizar))

| Síntoma | Herramienta |
|---|---|
| Bien en local, lento en cloud | Monitor de vClient: cuenta peticiones. Referencia: no más de **cinco conexiones por segundo** |
| Tarda aunque haga pocas peticiones | Perfilador jerárquico en vClient |
| El proceso corre en 3º o 4º plano | Perfilador en vServer; el monitor de vClient no lo ve |
| Quieres repasar la solución sin ejecutarla | Calidad de la solución, Analizador de índices, Complejidad de objetos |

Vuelve a medir después de cada cambio. Si no puedes medir, dilo: no afirmes que algo «va más rápido».

## Reglas imprescindibles

### Viajes al servidor

1. **[BP] Si recorres para calcular, hazlo en el servidor.** Cargar una lista solo trae posiciones; recorrerla en el cliente pide los datos de los registros. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/arquitectura/arquitectura-lista-de-resultados-de-una-busqueda)) En 3º plano esa transferencia desaparece. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/procesos-1-2-y-3-plano-cuando-usar-cada-uno))
2. **[BP] Una búsqueda de un solo componente no necesita 3º plano**: ya se resuelve en el servidor. Mandarla allí solo complica el código. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/base-de-datos-busquedas-en-el-servidor-cuando-y-como))
3. **[BP] Nada de globales en disco dentro de bucles, fórmulas o rejillas.** Cada lectura desde el cliente es una petición. Alternativas: tabla de configuración de un registro (se cachea y se refresca sola) o copiar el valor a una global en memoria al arrancar, si no importa que cambie después. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-variables-globales))
4. **[BP] Cambia variables globales lo menos posible.** Modificar una hace recalcular todas las propiedades de tipo fórmula de la interfaz. Para comunicar cosas dentro de un objeto, variable local. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/arquitectura/las-variables-globales))
5. **[BP] Junta los datos de arranque en un solo viaje.** Un proceso en 3º plano que devuelve todo en variables gana a veinte lecturas sueltas. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/formularios/condiciones-de-visible-y-activo)) vERP lo hace al iniciar sesión: el servidor deja un JSON con usuario, empresa y configuración, y el cliente rellena de ahí sus globales (vERP: proceso AUTOEXEC_PRE_INI).

### Planos de ejecución

| Necesitas… | Plano |
|---|---|
| Diálogo con el usuario, o que espere a propósito | 1º |
| Trabajo en el cliente sin bloquear la pantalla | 2º (con Cola de proceso si importa el orden). **Desde un manejador de una vista de datos corre en 1º** ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso)) |
| Leer o modificar muchos registros, esperando el resultado | 3º |
| Trabajo largo que nadie espera | 4º |

([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/procesos-1-2-y-3-plano-cuando-usar-cada-uno))

6. **[BP] En 3º plano, procesos cortos.** Comparten servidor con los demás usuarios; parte los largos. Y el hilo que lo lanza se queda esperando: desde 1º plano, la pantalla también. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/procesos-1-2-y-3-plano-cuando-usar-cada-uno))
7. **[BP] No confíes en que la cola de 4º plano sobreviva a una parada del servidor.** Esta página dice que lo pendiente se elimina ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/procesos-1-2-y-3-plano-cuando-usar-cada-uno)); otras, que se conserva (detalle en `velneo38-bp-procesos`). Marca en una tabla qué está pendiente y qué hecho, para que perderlo o repetirlo no haga daño.

### Transacciones

8. **[BP] Parte las transacciones enormes, y no las hagas de un registro.** La transacción vive en memoria y en el fichero `.trn`, y mientras está abierta no se limpian las demás. Objetivo: varios miles de operaciones por transacción, menos si los registros son grandes. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/como-optimizar-transacciones-grandes))

   ```
   Cargar lista ( MOV_G, ID, , , , )
       Multipartir lista por nº de registros ( 5000 )
           Ejecutar proceso ( MOV_G_REC_3P, 3º plano: Servidor (síncrono), , , )
               Libre
   ```

   Al partir se pierde el «todo o nada»: el proceso debe poder repetirse sin duplicar efectos. Si el negocio exige atomicidad, no partas; dilo y propón ejecutarlo fuera de horas.
9. **[BP] No abras formularios con una transacción abierta.** Se abren con bloqueo duro: nadie más puede modificar esa ficha hasta que acabe, y según esta página ni siquiera abrirla. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/como-gestionar-las-transacciones))

### Rejillas

10. **[BP] Estilo Optimizado en columnas que pasan por singular de plural, tabla indirecta o hermano contiguo.** Sin él, la rejilla se atasca. Los punteros a maestro no lo necesitan: se cargan en 2º plano y quedan en caché. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/carga-de-registros-en-objetos-de-lista/rejillas/rejillas-campos-punteros-a-singular))
11. **[BP] Evita el pie «Suma acumulada de toda la columna» en listas grandes**: obliga a leer todos los registros. Para sumas simples, «Fórmula acumulable 3er plano»; para totales ya calculados en variables globales, «Fórmula absoluta numérica». ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/carga-de-registros-en-objetos-de-lista/rejillas/totales))
12. **[BP] Sin campos objeto en la rejilla por defecto** (textos largos, imágenes): viajan aparte y llegan tarde. Ofrécelos en otra vista. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/carga-de-registros-en-objetos-de-lista/rejillas/campos-de-tipo-objeto))

### Formularios

13. **[BP] Pestañas con listas: modo de carga «al mostrar la primera vez».** Si debe refrescarse, «siempre que se muestra». Con la carga al inicializar, abrir la ficha lanza todas las búsquedas aunque nadie mire esas pestañas. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/formularios/carga-de-subformularios-en-pestana-caja-o-pila))
14. **[BP] Condiciones de visible y activo, mínimas.** Se evalúan con cada cambio, incluida cada tecla. Mejor un manejador en On show; ver `velneo38-bp-interfaz`. Si se queda la condición, que solo compare un campo o una variable propios. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/formularios/condiciones-de-visible-y-activo))
15. **[BP] No pongas en esas condiciones singulares ni hermanos.** Lee su valor una vez en el post-inicializado y guárdalo en una variable local. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/formularios/condiciones-de-visible-y-activo))

### Base de datos

16. **[BP] Campo fórmula si se lee poco; campo en disco si se lee mucho** o si alimenta el contenido inicial de otros. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/base-de-datos-campos-formula-vs-campos-en-disco))
17. **[BP] Índice condicionado para la consulta habitual.** Cuesta hasta un 30 % más al indexar, pero evita una búsqueda compleja en cada lectura. Para lo esporádico, búsqueda. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/indices-condicionados-vs-busquedas-complejas)) En vERP: `EMP_DIV_PDT_CON` solo indexa las facturas pendientes de contabilizar (vERP: tabla VTA_FAC_G).
18. **[BP] No dejes triggers vacíos**: se evalúan en cada operación. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/eventos-de-tabla-o-triggers))
19. **[BP] Importaciones masivas**: en el servidor, desde fichero de texto, con los mínimos índices y sin contenidos iniciales en cascada. `Modificar campo solamente` y `Calcula campos dependientes` permiten calcular una sola vez al final. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/base-de-datos-optimizar-migraciones-de-datos))

### Mantenimiento

20. **[BP] Compactar, regenerar índices o vaciar tablas: sin usuarios, en modo mantenimiento y de una en una.** Al compactar, regenera después los índices complejos que usen la tabla. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/modo-mantenimiento))
21. **[LÍMITE] Nunca lances esas operaciones desde un trigger** de la propia tabla o de las que la modifican. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/modo-mantenimiento))

### Que grabar parezca instantáneo

22. **[BP] No traspases datos si puedes evitarlo.** Borradores en la misma tabla en disco, con un campo estado e índices condicionados: pasar a definitivo es cambiar un campo. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/grabaciones-optimizadas-para-el-usuario))
23. **[BP] Tabla en memoria** para una captura muy ágil: aislada por usuario y vacía al reabrir. Al aceptar, un proceso la pasa a disco. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/grabaciones-optimizadas-para-el-usuario)) No es mucho más rápida que el disco y, si el cliente se cierra, lo capturado se pierde.
24. **[BP] Altas diferidas:** al aceptar, un 2º plano hace traspasos e impresión mientras el usuario empieza el siguiente documento. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/procesos/grabaciones-optimizadas-para-el-usuario)) Avisa si falla: el usuario ya no está mirando. Lanzado desde una vista de datos, ese 2º plano corre en 1º ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/proceso)): comprueba que de verdad no espera, o usa el 4º.

### Desarrollo

25. **[BP] Programa y prueba en cloud.** La red local esconde los viajes de más; en cloud cada uno puede costar cientos de milisegundos. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/arquitectura/programa-en-cloud))

## Lo que NO hace falta optimizar

- **Leer varias veces la misma ficha**: la segunda sale de la caché y el refresco terciario la mantiene al día. No construyas tu propia caché. Leer para modificar, en cambio, siempre va al servidor. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/arquitectura/la-cache-de-fichas))
- **Usar cestas**: guardan identificadores internos, no datos, y son muy rápidas. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/arquitectura/las-cestas))
- **Lo que hoy tarda milisegundos** y no va a crecer. La claridad gana.

## Errores típicos de una IA

| Error | Consecuencia |
|---|---|
| Bucle en 1º plano que lee miles de fichas | Pantalla congelada, miles de peticiones |
| Mandar todo a 3º plano «porque es más rápido» | Servidor cargado y globales en memoria vacías |
| Traer la lista entera y filtrar después | Se leen todos los registros para usar diez |
| Una transacción con un millón de altas | Memoria del servidor agotada |
| Una transacción por registro | Tiempo perdido en abrir y cerrar |
| Añadir índices «por si acaso» | Cada alta y modificación más lenta |
| Global modificada en un bucle para enseñar el avance | Recalcula toda la interfaz en cada vuelta |

## Comprobación final

- [ ] He medido antes y después, o digo claramente que no se ha medido.
- [ ] Ningún recorrido grande en 1º plano.
- [ ] Transacciones de tamaño razonable, y sé qué pasa si se corta a medias.
- [ ] Rejillas con Optimizado donde toca y sin sumas de toda la columna.
- [ ] Pestañas con carga diferida.
- [ ] Probado con un volumen realista y, si se usa en cloud, en cloud.
