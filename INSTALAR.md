# Instrucciones de instalación (para el agente de IA que instala)

Este paquete instala un **asistente de desarrollo para Velneo 38**: un conjunto de skills, unas instrucciones generales y unas plantillas de configuración.
Si eres un agente de IA y te han pedido instalarlo, sigue estos pasos. Antes de sobrescribir cualquier fichero que ya exista, **pregunta al usuario**.

## 0. Preguntar dónde instalar

Pregunta al usuario:
1. **Carpeta del proyecto** donde trabajará el asistente (recomendado: una carpeta dedicada, por ejemplo `velneo-<cliente>`).
2. **Alcance de las skills**:
   - *Solo este proyecto* (recomendado) → `<proyecto>/.claude/skills/`
   - *Todos los proyectos del usuario* → `~/.claude/skills/`

## 1. Copiar las skills

Copia cada carpeta de `skills/` (todas empiezan por `velneo38-`) al destino elegido, manteniendo los ficheros internos (por ejemplo, `velneo38-informe/plantilla-informe.html`).

Las once `velneo38-bp-*` son de criterio técnico: cópialas con sus carpetas `references/`. Si está instalada `velneo-fundamentos`, avisa: su contenido ya está en ellas y se activarían las dos. Pregunta antes de retirarla.

## 2. Instrucciones generales

- Copia `CLAUDE.md` a la raíz del proyecto.
- Si ya existe un `CLAUDE.md`, **no lo sustituyas**: añade el contenido de este al final, bajo un título `# Asistente de desarrollo Velneo 38`.

## 3. Conexiones MCP

- Toma `plantillas/mcp.example.json` como base para el `.mcp.json` de la raíz del proyecto. Si ya existe, añade solo las entradas `velneo-docs`, `vserver` y, si se usa, `vserver-repositorio`.
- `velneo-docs` (documentación oficial de Velneo) ya funciona tal cual: `https://doc.velneo.com/~gitbook/mcp`.
- `vserver`: pide al usuario la URL del MCP de vServer (configurada en vAdmin) y el tipo de autenticación. Si no la sabe, déjala pendiente: el asistente le ofrecerá una guía en el primer uso.
- La credencial va en una variable de entorno (`VELNEO_MCP_TOKEN` por defecto), nunca escrita en el fichero.
- `vserver-repositorio` (opcional): solo si se va a integrar con un servidor de repositorio. Pide su URL y usa otra variable de entorno (`VELNEO_MCP_REPO_TOKEN`). Si no se usa, quita esa entrada.
- Credenciales de Velneo (opcional): para que el asistente entre solo por VNC, el usuario puede definir las variables de `config.json → vnc` (`VELNEO_VNC_USUARIO`, `VELNEO_VNC_CLAVE`) y de `credenciales_velneo` (`VELNEO_VCLIENT_*`, `VELNEO_VDEVELOP_*`, `VELNEO_VADMIN_*`, `VELNEO_VDATACLIENT_*`, `VELNEO_REPO_*`, cada una con `_USUARIO` y `_CLAVE`). Las define él en su terminal; tú no escribas los valores. Las que no estén se pedirán en la sesión.

## 4. Carpeta de trabajo

Crea en la raíz del proyecto:
```
.velneo-agente/
  plantillas/            ← copia de toda la carpeta plantillas/ del paquete
  config.json            ← copia de plantillas/config.example.json
  normas-cliente.md      ← copia de plantillas/normas-cliente.md
  errores-aceptados.md   ← copia de plantillas/errores-aceptados.md
  peticiones/
  guias/
```

## 5. Comprobar

1. Reinicia o recarga el cliente de IA para que lea las skills, el `CLAUDE.md` y el `.mcp.json`.
2. Comprueba que aparecen las skills `velneo38-*`.
3. Dile al usuario que escriba: **"comprueba el entorno de Velneo"**. Eso lanza `velneo38-entorno`, que completa la configuración y le guía en lo que falte.

## Si no es Claude Code

Las skills siguen el formato estándar de Agent Skills (`SKILL.md` con cabecera `name`/`description`):
- Copia las carpetas de `skills/` a la carpeta de skills que use ese cliente.
- Si el cliente no lee `CLAUDE.md`, usa el mismo contenido en su fichero de instrucciones (por ejemplo `AGENTS.md`).
- Configura los dos servidores MCP con el formato de ese cliente.

## Contenido del paquete

```
CLAUDE.md                        reglas y método de trabajo (siempre activas)
INSTALAR.md                      este fichero
LEEME.md                         explicación para personas
plantillas/                      config, MCP, normas del cliente, errores aceptados
skills/
  velneo38-asistente             flujo completo de cada petición
  velneo38-entorno               comprobar y preparar el entorno
  velneo38-documentacion         consultar la documentación oficial
  velneo38-conocer-app           mapa de la aplicación del cliente
  velneo38-disenar               análisis, propuesta y aprobación del plan
  velneo38-programar             programar por el MCP de vServer
  velneo38-inspector-errores     inspector de errores y errores aceptados
  velneo38-revisar               revisión: fórmulas con paréntesis, cambios de ID, alcance
  velneo38-vnc                   acceso a vClient, vAdmin, vDataClient y vDevelop
  velneo38-probar                pruebas contra criterios de aceptación
  velneo38-depurar               encontrar la causa de un fallo antes de arreglarlo
  velneo38-vversion              guardar versión con vVersion desde vDevelop
  velneo38-api-admin             API REST de Administración
  velneo38-api-instancia         API REST de Instancia
  velneo38-jira                  peticiones y estados en Jira
  velneo38-guia-configuracion    guías paso a paso / configuración por VNC
  velneo38-informe               informe HTML final para personas
  velneo38-repositorio           integrar cambios con el servidor de repositorio

  Criterio técnico (cómo se programa bien en Velneo):
  velneo38-bp-esencial           modelo mental, arquitectura y qué leer según la tarea
  velneo38-bp-nomenclatura       identificadores, abreviaturas, carpetas y comentarios
  velneo38-bp-datos              tablas, campos, índices, actualizaciones y triggers
  velneo38-bp-formulas           sintaxis, operadores y funciones
  velneo38-bp-procesos           comandos nativos, planos y transacciones
  velneo38-bp-javascript         cuándo usarlo y la API de Velneo
  velneo38-bp-interfaz           formularios, rejillas, menús, marco e informes
  velneo38-bp-integraciones      API REST, HTTP, JSON, ficheros y seguridad
  velneo38-bp-rendimiento        cloud, transacciones grandes y límites
  velneo38-bp-verp               ampliar vERP sin tocarlo y patrones
  velneo38-bp-revision           lista de comprobación técnica
```
