---
name: velneo38-vnc
description: Conecta por VNC al entorno Velneo 38 para ver y controlar vClient, vAdmin, vDataClient y vDevelop — probar la aplicación, revisar datos, configurar el servidor desde vAdmin o hacer en vDevelop lo que el MCP no permite (por ejemplo, guardar versión con vVersion). Pide SIEMPRE usuario y clave al conectar. Úsala cuando haya que "abrir el vClient", "entrar en vAdmin", "ver los datos en vDataClient", "abrir vDevelop" o probar visualmente. Si no hay escritorio VNC, puede lanzar vClient como servidor VNC con el plugin qvnc.
---

# Acceso por VNC a los componentes de Velneo

## 1. Datos de conexión

- Host y puerto: `config.json → vnc`.
- **Usuario y clave: pídelos SIEMPRE al usuario** al conectar. No los guardes en ningún fichero ni los repitas en el chat.
- Si además hay que entrar en un componente de Velneo (vClient, vAdmin, vDevelop…), pide también el usuario y la clave de Velneo de ese componente, si son distintos.

## 2. Formas de ver la pantalla

Usa la que indique `config.json → vnc.modo_visualizacion`, o la primera que funcione:

**A) noVNC en el navegador del agente (recomendada si tienes herramientas de navegador).**
Si el servidor ya publica un noVNC, abre su URL. Si no, crea un puente local:
```bash
pip install websockify
# noVNC: https://github.com/novnc/noVNC (descargar la versión estable)
websockify --web=<ruta-a-noVNC> 6080 <host-vnc>:<puerto-vnc>
# Abrir: http://127.0.0.1:6080/vnc.html?host=127.0.0.1&port=6080&autoconnect=1
```
Después, con las herramientas del navegador: captura de pantalla, clic, escribir y teclas.

**B) vncdotool por línea de comandos (si no tienes navegador).**
```bash
pip install vncdotool
vncdo -s <host>::<puerto> -p "<clave>" capture pantalla.png       # ver
vncdo -s <host>::<puerto> -p "<clave>" move 400 300 click 1       # clic
vncdo -s <host>::<puerto> -p "<clave>" type "texto" key enter     # escribir
```
Pasa la clave por una variable de entorno para que no quede en el historial. Mira cada captura antes de la siguiente acción.

**C) Visor del usuario.** El usuario abre su visor VNC y el agente le guía paso a paso ("pulsa…", "¿qué ves ahora?").

## 2.1 Si no hay escritorio VNC: lanzar vClient como servidor VNC (plugin qvnc)

Si el servidor no tiene un escritorio VNC con los componentes abiertos, o quieres una sesión limpia solo para probar, puedes arrancar **vClient sin interfaz gráfica** y que él mismo sirva su pantalla por VNC, con el plugin de plataforma **qvnc** de Qt.

1. **Requisitos**:
   - El plugin qvnc tiene que estar disponible junto a vClient (plugins de plataforma de Qt). Si no está, díselo al usuario: no se puede usar este modo.
   - El usuario de Velneo con el que se entra necesita **permiso de ejecución sobre la instancia** de la aplicación.
2. **Arrancar vClient** con la plataforma VNC, indicando tamaño de pantalla y puerto, y la conexión a la instancia:
   ```bash
   vClient -platform vnc:size=1280x800:port=5901 vatps://<usuario>@<host>/<INSTANCIA_APP>
   ```
   - `size=AnchoxAlto`: resolución de la sesión. Usa la misma al interpretar las capturas para que los clics no se desplacen.
   - `port=N`: puerto VNC por el que se servirá vClient. Elige uno libre y distinto del de otras sesiones.
   - `vatps://usuario@host/INSTANCIA_APP`: servidor, usuario e instancia de **aplicación** (la de pruebas de `config.json`). La **clave** no va en la línea de comandos: se escribe en la pantalla de acceso de vClient por VNC, o la teclea el usuario.
   - Lanza vClient en segundo plano y apunta el proceso para cerrarlo al terminar.
3. **Conectarse** a `<host>:<puerto>` con cualquiera de las formas del apartado 2 (noVNC con websockify apuntando a ese puerto, vncdotool o el visor del usuario).
4. **Comprobar que cargó**: haz una captura. Si vClient muestra **«No se ha podido cargar la aplicación»**, lo normal es que el usuario no tenga permiso de ejecución sobre la instancia o que el nombre de la instancia no sea exacto: revísalo (vAdmin o `velneo38-api-admin`) antes de seguir.
5. **Al terminar**, cierra ese vClient (el proceso que lanzaste) y el puente websockify si lo creaste.

Ten en cuenta:
- **Varios a la vez**: con qvnc, varios clientes VNC pueden ver y manejar la **misma** sesión simultáneamente. Es útil para que el usuario mire en directo lo que haces, pero avísale para que no toque mientras pruebas.
- **Sin cifrar**: el protocolo VNC (RFB) de qvnc va sin cifrar. Úsalo solo en local o en una red de confianza (o a través de un túnel SSH/VPN). No lo expongas a Internet.
- **Sin OpenGL**: lo que dependa de OpenGL (algunos controles gráficos o visores 3D) puede no verse o verse distinto. Si una prueba depende de ello, dilo y pruébalo en un escritorio real o con el usuario.

## 3. Componentes

Lo que muestra la sesión VNC está descrito en `config.json → vnc.que_hay_en_el_escritorio`. Si no está descrito, haz una captura, descríbelo y guárdalo ahí.

| Componente | Para qué lo usa el asistente |
|---|---|
| **vClient** | Probar la aplicación como un usuario final |
| **vAdmin** | Configurar el servidor: MCP, APIs REST, instancias, usuarios… (siempre con confirmación) |
| **vDataClient** | Ver y comprobar datos de las tablas |
| **vDevelop** | Guardar versión con vVersion, revisar objetos y hacer lo que el MCP no permite |

## 4. Forma de trabajar

- **Mira antes de actuar**: captura → decide → una acción → captura de comprobación.
- Si no encuentras una opción en la pantalla, consulta `velneo38-documentacion` antes de probar al azar.
- Antes de pulsar algo irreversible (borrar, aceptar cambios en vAdmin, parar servicios), pide confirmación.
- Guarda las capturas útiles como evidencia en `.velneo-agente/peticiones/<ID>/capturas/` con nombres descriptivos (`03-ficha-cliente-descuento-ok.png`).
- Al terminar, cierra lo que hayas abierto (componentes, puente websockify) y díselo al usuario.

## 5. Comentar líneas en vDevelop

Para lo que el MCP no permite, como comentar (desactivar) líneas `Rem` o `Libre` de un proceso o manejador (ver `velneo38-programar`, apartado 4.1). Solo con el **sí** del usuario.

1. Abre **vDevelop** por VNC y abre la solución (botón «Abrir solución…» de la pantalla de inicio). **Revisa el diálogo de conexión antes de pulsar «Conectar»**: puede traer cargado el último servidor y usuario que se usaron en ese equipo, que no tienen por qué ser los de `config.json`. Corrígelos y pide la clave de desarrollo si hace falta.
2. Abre el proyecto y busca el objeto con el buscador del proyecto. En un formulario, ve al panel **Subobjetos**, pestaña **«Manejadores de eventos»** (no «Conexiones de eventos»), y abre con doble clic el manejador que corresponda: se abre el editor de procesos.
3. Haz una captura antes. Para cada línea `Rem` o `Libre` indicada: clic derecho sobre la línea → **«Activar/Desactivar línea»**. La línea queda en verde y cursiva. Haz una captura después.
4. Comprueba en la captura que **solo** cambiaron las líneas indicadas.
5. **Guarda el proyecto** (menú **Proyectos → Guardar proyecto**) y cierra vDevelop. Si sigue abierto, el reinicio de la solución puede fallar por «enganches en curso».
6. Vuelve a `velneo38-programar` (apartado 4.1, paso 5): registro, reinicio de la solución y comprobación por el MCP.

Particularidades de vDevelop por noVNC (comprobadas con vDevelop lanzado con el plugin qvnc):
- **Shift + F6 no llega bien**: llega como F6 y abre el diálogo «Crear objeto». Si pasa, pulsa **Cancelar** (no crea nada) y usa el menú contextual de la línea.
- **Las combinaciones con Ctrl no llegan bien** (Ctrl+V llegó como una «v»; usa los menús) y **el guion bajo `_` no se escribe**. Para escribir un identificador como `EML_W_MEN`, ponlo en el portapapeles de noVNC y pégalo con clic derecho → «Pegar» en el campo.
- **No hay gestor de ventanas**: si separas un panel (doble clic en su título), queda flotando sin barra de título y es difícil volver a acoplarlo. Mejor no separarlos. Si un panel es demasiado estrecho, arrastra su borde.

## Problemas habituales

- **No conecta**: comprueba host, puerto y que el VNC está activo en el servidor (guía en `velneo38-guia-configuracion`).
- **Pantalla negra o sin texto**: espera unos segundos y vuelve a capturar; puede estar cargando.
- **Clics desplazados**: comprueba que la resolución de la captura coincide con la de la sesión.
- **Varios usuarios**: depende del servidor VNC. Un escritorio VNC normal suele admitir una sola conexión (o desconecta a la anterior); con vClient lanzado con **qvnc** varios pueden ver y manejar la misma sesión a la vez. En ambos casos, avisa si el usuario también está conectado.
- **«No se ha podido cargar la aplicación»** al abrir vClient: falta permiso de ejecución del usuario sobre la instancia, o el nombre de la instancia no es exacto (ver apartado 2.1).
