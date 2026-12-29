# Asistente de desarrollo para Velneo 38

Un asistente de IA que trabaja con tu aplicación Velneo 38 de la misma forma que un desarrollador del equipo: recibe una petición, la entiende, te propone cómo hacerla, la programa cuando tú la apruebas, la prueba y te entrega un informe para validarla.

## Cómo trabaja

1. **Le pides algo**, por el chat o con un Jira.
2. **Estudia tu aplicación** y la documentación oficial de Velneo. Trabaja siempre de la mano de la documentación: antes de usar un comando, una función o una propiedad, consulta cómo funciona.
3. **Te presenta una propuesta**: qué ha entendido, cómo lo resolverá, qué va a tocar y cómo lo probará. Tú la corriges hasta que te convenza.
4. **Programa solo lo que apruebes**, a través del MCP de vServer, y revisa la solución con el inspector de errores. Si hay algún error que prefieras mantener, se lo dices y lo recuerda. Además revisa lo programado: por ejemplo, que todas las fórmulas lleven paréntesis, porque Velneo calcula de izquierda a derecha sin precedencia de operadores.
5. **Lo prueba** en vClient por VNC (con las credenciales de tus variables de entorno o, si no las tienes, te las pedirá), con capturas como evidencia.
6. **Guarda una versión** de la solución con vVersion, con el comentario que tú le indiques.
7. **Te entrega un informe** en HTML, fácil de leer, con todo lo que hizo y cómo comprobarlo. Si la petición vino de Jira, deja la tarea **lista para validar**.

## Qué necesita

| Herramienta | Para qué | Dónde se configura |
|---|---|---|
| MCP de documentación de Velneo | Saber cómo funciona Velneo | Ya incluido |
| MCP de vServer | Programar | vAdmin |
| Acceso VNC | Probar y usar vClient, vAdmin, vDataClient y vDevelop | Servidor / vAdmin |
| vVersion | Guardar versiones de la solución | Instalado en el servidor |
| API REST de Administración | Consultar y gestionar el servidor | vAdmin |
| API REST de Instancia | Consultar y preparar datos | vAdmin |
| MCP del servidor de repositorio (opcional) | Integrar los cambios en otro vServer (integración, preproducción, cliente) | vAdmin del servidor de repositorio |
| Jira (opcional) | Recibir tareas y actualizar su estado | Conector de Jira del cliente de IA |

Si falta algo, el asistente te lo dice y te ofrece una **guía paso a paso** o configurarlo él mismo por VNC.

## Frases útiles

- "Comprueba el entorno de Velneo"
- "Trabaja el jira ABC-123"
- "Quiero que en la ficha de cliente se vea el total facturado este año"
- "Dame una guía para habilitar la API REST de instancia"
- "Pasa el inspector de errores" / "Lista los errores aceptados"
- "Qué diferencias hay con el repositorio" / "Sube los cambios al repositorio"
- "Revisa las fórmulas del proyecto X"
- "Guarda versión"
- "Hazme el informe"

## Personalizarlo

- `.velneo-agente/config.json`: direcciones, instancia de pruebas, estados de Jira…
- `.velneo-agente/normas-cliente.md`: vuestras convenciones de nombres, lo que no se toca, etc.
- `CLAUDE.md` y las skills se pueden editar para adaptar el método a tu equipo.

## Criterio técnico

Las skills `velneo38-bp-*` reúnen buenas prácticas de programación en Velneo 38: datos, fórmulas, procesos, JavaScript, interfaz, integraciones y rendimiento. El asistente lee solo las del área que toca. Cada regla indica su origen:

- **[LÍMITE]** lo impone la plataforma.
- **[BP]** lo recomienda la documentación oficial.
- **[vERP]** es costumbre de vERP; solo se sigue si tu proyecto no tiene otra.
- **[EQUIPO]** y **[CRITERIO]** son reglas de quienes mantienen las skills, no de la documentación.

Tus `normas-cliente.md` mandan sobre todas menos sobre los límites de la plataforma. Los ejemplos de vERP son de vERP_2, versión 37.0.

## Seguridad

- Las claves no se guardan nunca en ficheros: se piden cuando hacen falta o se leen de variables de entorno.
- Trabaja contra el entorno de desarrollo o pruebas. Para tocar producción, pide confirmación expresa.
- Pide permiso antes de borrar objetos o datos, reiniciar servicios o cambiar la configuración en vAdmin.
- Después de cambiar la solución por el MCP, **la reinicia siempre** antes de probar o dar el cambio por bueno (en desarrollo te avisa en una frase).
- Si encuentra un fallo de Velneo, del MCP o de otra herramienta de la plataforma, te prepara el correo para **soporte@velneo.com** con qué sucede, los pasos para reproducirlo y, si es posible, un `.vin` de ejemplo.
- **Nunca cambia un identificador (ID) sin tu aceptación expresa.** Si se cambia el ID de una tabla, te avisa de que tendrás que recuperar los datos a mano renombrando su fichero de datos en el servidor. Si es el de un campo, te propone un traspaso de campo para no perder datos.

Instalación: ver `INSTALAR.md` (se le puede pasar directamente a otra IA para que lo instale).
