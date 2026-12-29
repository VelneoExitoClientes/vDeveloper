---
name: velneo38-bp-nomenclatura
description: Cómo nombrar, ubicar y comentar en Velneo. Cubre identificadores de tablas, campos, índices, objetos, variables y constantes, abreviaturas de tres letras, sufijos de módulo, organización en carpetas y semáforo, estilo de comentarios con Rem y Libre, nombres y alias de proyectos. Úsala al crear, copiar o renombrar cualquier objeto, subobjeto, campo o variable de una solución Velneo, al decidir en qué carpeta va, al comentar un proceso o al revisar si un proyecto sigue un criterio homogéneo.
---

# Nomenclatura, carpetas y comentarios

El identificador es la referencia que usa todo el código: un mal nombre se paga en cada fórmula. Y cambiarlo después es caro.

- [references/abreviaturas.md](references/abreviaturas.md): diccionario de abreviaturas de vERP. Léelo al inventar cualquier identificador.
- [references/carpetas.md](references/carpetas.md): orden de carpetas y objetos. Léelo al crear objetos en un módulo nuevo.

## Lo primero: el criterio del proyecto

Antes de aplicar nada de lo que sigue, mira diez objetos del mismo módulo. Si el proyecto tiene un criterio, se sigue ese aunque sea distinto. Mezclar dos criterios es peor que cualquiera de los dos. Lo de aquí es para proyectos nuevos o sin criterio.

## Reglas imprescindibles

1. **[BP] Abreviaturas de tres caracteres separadas por `_`**, sin preposiciones ni conjunciones: `VTA_PED_LIN_DET`, no `LINEA_DE_PEDIDO_DE_VENTA`. Reduce el tamaño del proyecto y el identificador se ve completo en el árbol de propiedades. Se admiten más cortas (`A`, `OK`). ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/identificadores)) En vERP se cumple casi siempre: unos 23.900 fragmentos de tres caracteres frente a unos 200 más largos (recuento sobre todos los objetos de vERP_2).

2. **[BP] Un único diccionario.** El mismo concepto se abrevia siempre igual; que no convivan `FAC`, `FACT` y `FRA`. Si falta una abreviatura, créala y anótala. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/identificadores))

3. **[BP] El identificador de la tabla es el prefijo de los objetos con ese origen**: `VTA_FAC_G_ABO` es un proceso con origen `VTA_FAC_G`. Así se conoce el origen sin abrir el objeto. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/identificadores)) En vERP lo cumplen el 97 % de las rejillas, el 91 % de acciones y búsquedas y el 90 % de formularios.

4. **[BP] Sin tipo de objeto en el nombre.** Nada de `FRM_`, `PROC_`, `ACC_`: el icono ya lo dice y Velneo permite el mismo identificador en objetos de distinto tipo. El formulario y el alternador de lista de facturas se llaman los dos `VTA_FAC_G`. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/identificadores))

5. **[BP] Lo común delante**: `VTA_PED`, no `PED_VTA`. Las tablas de un submódulo quedan juntas en orden alfabético. Máximo tres abreviaturas por tabla. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/identificadores))

6. **[BP] Sufijo de módulo en tablas, tablas estáticas y variables globales**: `_G` gestión, `_C` contabilidad, `_M` maestros, `_W` configuración. No es estética: si dos proyectos con una tabla del mismo nombre se instancian en la misma carpeta, chocan los ficheros. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/identificadores))

7. **[BP] Sin sufijo en campos, índices ni actualizaciones.** El puntero a `ART_M` se llama `ART`. Al crear un enlace, el asistente propone el nombre completo: quítaselo. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/identificadores))

8. **[BP] Varios punteros a la misma tabla se nombran por su papel**: `FPG_COB` y `FPG_PAG` a `FPG_M`; `CLT` y `CMR` a la tabla de entidades. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/identificadores))

9. **[BP] Origen y destino distintos se unen con `_TO_`**: `ART_M_TO_ART_PRV` (vERP). Copia en la misma tabla: `_DUP`. Hacia la tabla en memoria equivalente: `_MEM`. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/identificadores))

10. **[BP] Control igual que campo.** El control que edita `FCH` se llama `FCH` y su etiqueta lleva el prefijo `TXT`. Los nombres que pone el asistente (`EDIT12`) no se dejan. ([doc](https://doc.velneo.com/velneo-verp/manual-del-programador))

11. **[BP] Alias del proyecto desde el primer día.** JavaScript y la personalización de objetos componen las referencias con él. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-organizacion/proyectos))

12. **[LÍMITE] No renombres sin permiso expreso.** Cambiar el identificador de una tabla deja los datos en el fichero antiguo; cambiar el de un campo exige un traspaso de campo. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla)) ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/proyecto-de-datos/tabla/traspaso-de-campo))

## Sufijos y prefijos funcionales

Observados en vERP **[vERP]**; útiles si el proyecto no tiene los suyos:

| Patrón | Significado |
|---|---|
| `_3P` | Proceso pensado para 3º plano |
| `_LST` | Opera sobre la lista o la selección |
| `_SEL` | Selección, o cesta con lo seleccionado |
| `_MEN`, `_TLB` | Menú, toolbar |
| `_INS` | Punto de inserción sin origen |
| `_INS_TAB` | Punto de inserción con origen en la tabla |
| `_PRT`, `_ALT`, `_VAC` | Impresión, alta, vista para lista vacía |
| `_CHG` en variables | «¿Ha cambiado este campo?» (`FCH_CHG`) |
| `BTN_`, `LAY_`, `TXT_` en controles | Botón, layout, etiqueta |

Constantes, por uso **[BP]**, con subcarpetas por letra inicial si pasan de 30 ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-variables-globales)): `ERR_` errores, `MSG_` mensajes, `PRG_` preguntas, `TXT_` textos generales. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-rendimiento/buenas-practicas-base-de-datos/bp-variables-globales)) vERP usa `%1` como hueco para el valor variable: «La cuenta auxiliar del apunte %1 es incorrecta» (vERP: constante ERR_APU_AUX).

Variables locales **[LÍMITE]**: mayúsculas y números, sin empezar por un número y sin usar el nombre de una variable del sistema. En las fórmulas van sin marca: si empiezan por cifra, se leen como un número. El tipo debe casar con lo que guardan: un texto asignado a una numérica no guarda nada. ([doc](https://doc.velneo.com/velneo-vdevelop/proyectos-objetos-y-editores/de-aplicacion-y-datos/variable-local))

## Descripciones y comentarios

- **[BP] Toda descripción rellena, breve y propia.** Tras copiar un objeto, lo primero es cambiarla. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/documenta)) Visto en vERP, no copiar: `AUTOEXEC_PRE_INI` se describe como «Código a ejecutar en el POS_INI», y 957 acciones y 290 formularios no tienen nombre.
- **[BP] Todo proceso, función y manejador empieza con un `Rem`** que dice qué hace. No es redundante: al leer el código no se ven las propiedades. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/documenta))
- **[BP] Comenta el porqué, no el qué.** `Rem ( Modificar la fecha )` sobre un `Modificar campo ( FCH, … )` sobra. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/documenta)) Buen ejemplo real: «Guardamos el régimen de IVA ya que al cambiar la serie el contenido inicial puede cambiar el ya grabado por el usuario» (vERP: tabla VTA_FAC_G, trigger M3).
- **[BP] Las líneas `Rem` y `Libre` se desactivan (se «comentan»)**: quedan en verde y no se evalúan. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/documenta))
- **[BP] Una `Libre` desactivada antes del comentario que abre bloque**, salvo en la primera línea de un bloque sangrado o si el comentario solo afecta a la línea siguiente. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/documenta))
- **[BP] No dejes `Libre` activas en el código terminado**: se evalúan y parecen código a medias. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/documenta)) Excepción: el subproceso obligatorio que queda vacío, como el de `Disparar objeto`, lleva una `Libre` activa; así lo hace vERP (vERP: tabla VTA_FAC_G, trigger M1).

```
// Rem ( Refrescar en las líneas los cambios de cabecera )
¿Ha cambiado el campo? ( FCH, FCH_CHG )
If ( FCH_CHG )
    // Rem ( Dentro del recorrido #FCH es la de la línea )
    Set ( FCH, #FCH )
    Cargar plurales ( MOV_G_VTA_FAC )
        Recorrer lista lectura/escritura
            Modificar campo ( FCH, FCH )
// Libre
// Rem ( La división también se guarda en los vencimientos )
¿Ha cambiado el campo? ( EMP_DIV, EMP_DIV_CHG )
```

(`//` indica línea desactivada.)
Si trabajas por MCP, puede que no permita desactivar líneas. No las borres ni las des por desactivadas: sigue `velneo38-programar`, apartado 4.1, si está instalada, o pide al usuario que lo haga en vDevelop con Shift + F6.

- **[BP] Al código antiguo se le aplica el estilo cuando se edita**, no en una pasada general. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/documenta)) Un cambio que mezcla lógica y estética no se puede revisar.
- **[BP] Registro de cambios en el código, solo si hace falta:** una o varias líneas `Rem` tras el comentario inicial, separadas de él por una `Libre` desactivada. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/documenta))
- Un `Rem` largo se parte en varias líneas para que se lea sin desplazarse. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/documenta))

## Proyectos y soluciones

- **[BP]** Nombre corto con sufijo que distinga datos y aplicación (`miapp_dat`, `miapp_app`). El nombre aparece junto a cada identificador en las propiedades. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-organizacion/proyectos))
- **[BP]** Nombre único, sin caracteres especiales y sin siglas que nadie recuerde. Con o sin espacios, pero igual en todos. El de la solución crea una carpeta en disco. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-organizacion/proyectos))

  | Mal | Por qué | Bien |
  |---|---|---|
  | `Gestión Integrada` | Genérico, y no dice si es datos o aplicación | `Ejemplosa_GESINT_app` |
  | `Gestión Integrada #1 app` | Caracteres especiales | `eGESINT dat` |
  | `Gestión Integrada para Industrias Derivadas del Proceso Lácteo app` | Tapa los identificadores en las propiedades | `vERP_2_app` |
- **[BP]** Misma estructura de carpetas en datos y aplicación, organizada por funcionalidad y no por tipo de objeto: para eso ya está el inspector. ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-organizacion/organizacion-de-carpetas))

## Si dudas

| Duda | Decisión |
|---|---|
| ¿Nombre corto o que se entienda solo? | Corto en el identificador; la explicación, en la descripción |
| ¿Dos conceptos con la misma abreviatura? | Desvía el menos usado: `IMP` importe, `PRT` imprimir ([doc](https://doc.velneo.com/velneo-vdevelop/buenas-practicas-de-programacion/buenas-practicas-de-codificacion/identificadores)) |
| ¿Tabla propia que amplía vERP? | Sufijo tuyo que vERP no use, nunca `_G`, `_C`, `_M`, `_W`, `_T` |
| ¿El identificador pasa de cuatro abreviaturas? | Revisa si el objeto hace más de una cosa |

## Errores típicos de una IA

- Nombrar en `camelCase`, en inglés o con palabras completas dentro de un proyecto que abrevia.
- Prefijar con el tipo: `FRM_CLIENTES`, `PROC_CALCULAR`.
- Crear el puntero como `ART_M` en vez de `ART`.
- Inventar una abreviatura nueva teniendo una en uso: busca primero en los campos existentes.
- Dejar vacía la descripción o los controles con el nombre del asistente.
- Llenar de comentarios que repiten el comando.

## Comprobación final

- [ ] Los identificadores nuevos se parecen a los de al lado.
- [ ] Cada abreviatura existe en el diccionario del proyecto o la he añadido.
- [ ] Tablas, estáticas y globales con sufijo; campos e índices sin él.
- [ ] Descripción rellena y, si es copia, cambiada.
- [ ] `Rem` inicial; ninguna `Libre` activa sobrante.
- [ ] El objeto está en su carpeta y en su orden.
