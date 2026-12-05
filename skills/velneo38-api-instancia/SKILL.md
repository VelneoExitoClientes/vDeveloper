---
name: velneo38-api-instancia
description: Usa la API REST de Instancia de Velneo 38 para leer y escribir datos de una instancia — consultar registros, crear datos de prueba, comprobar resultados de procesos. Incluye cómo habilitar la API para una instancia o proyecto (se configura en vAdmin). Úsala para verificar datos durante las pruebas, preparar datos de ejemplo, o cuando el usuario pida "consulta los datos de X", "habilita la API", "crea registros de prueba".
---

# API REST de Instancia

## 1. ¿Está habilitada?

- URL base: `config.json → api_instancia.url_base`. Credencial: variable de `api_instancia.credencial_env` o se pide al usuario en la sesión.
- Si la API no está habilitada para la instancia o el proyecto que necesitas, ofrece dos opciones:
  1. Guía paso a paso para habilitarla en vAdmin (`velneo38-guia-configuracion`, guía "API REST de Instancia").
  2. Habilitarla tú por VNC en vAdmin (`velneo38-vnc`), con confirmación previa.
- Al habilitarla, limita el acceso a lo necesario (tablas y operaciones) y recuerda al usuario que es una vía de acceso a datos.

## 2. Descubrir los endpoints (dinámico)

1. Si la instancia publica una especificación OpenAPI/Swagger, léela: es la referencia de tablas y operaciones expuestas.
2. Si no, consulta `velneo38-documentacion` ("API REST").
3. Guarda lo descubierto en `.velneo-agente/api-instancia-endpoints.md`.

## 3. Uso

| Operación | ¿Confirmación? |
|---|---|
| Leer datos (GET) | No |
| Crear, modificar o borrar datos en **desarrollo/pruebas** | Una confirmación al inicio, indicando qué datos y cuántos |
| Cualquier escritura en **producción** | Sí, cada vez y con aviso explícito |
| Borrados masivos | Siempre, con el número de registros afectados |

Buenas prácticas:
- Antes de escribir, lee el registro para conocer su estado.
- Marca los datos de prueba de forma reconocible (por ejemplo, el prefijo `PRUEBA-IA` en un campo de texto) y apúntalos en `pruebas.md`.
- No muestres datos personales completos en el chat ni en los informes: resume o enmascara.

## 4. Resultado

Explica lo encontrado en lenguaje claro. Si sirve como evidencia de una prueba, guarda la respuesta resumida en `pruebas.md`.
