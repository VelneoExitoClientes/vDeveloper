---
name: velneo38-vnc
description: Conecta por VNC al entorno Velneo 38 para ver y controlar vClient, vAdmin, vDataClient y vDevelop — probar la aplicación, revisar datos, configurar el servidor desde vAdmin o hacer en vDevelop lo que el MCP no permite (por ejemplo, guardar versión con vVersion). Pide SIEMPRE usuario y clave al conectar. Úsala cuando haya que "abrir el vClient", "entrar en vAdmin", "ver los datos en vDataClient", "abrir vDevelop" o probar visualmente.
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

## Problemas habituales

- **No conecta**: comprueba host, puerto y que el VNC está activo en el servidor (guía en `velneo38-guia-configuracion`).
- **Pantalla negra o sin texto**: espera unos segundos y vuelve a capturar; puede estar cargando.
- **Clics desplazados**: comprueba que la resolución de la captura coincide con la de la sesión.
- El VNC suele admitir **un solo usuario a la vez**: avisa si el usuario también está conectado.
