---
name: velneo38-api-admin
description: Usa la API REST de Administración de Velneo 38 para consultar y gestionar el servidor — estado, instancias, solución, usuarios, sesiones, etc. Las consultas son libres; cualquier acción que cambie el servidor (parar, arrancar o reiniciar instancias, cambiar configuración) requiere confirmación. Úsala cuando el usuario pregunte por el estado del servidor, haya que reiniciar la solución tras cambios por el MCP o refrescar o reiniciar la instancia de pruebas, o para comprobaciones de administración.
---

# API REST de Administración

## 1. Conexión

- URL base: `config.json → api_admin.url_base` (se configura en vAdmin, cambia en cada servidor).
- Credencial: variable de entorno indicada en `api_admin.credencial_env`. Si no existe, pídesela al usuario para esta sesión y no la guardes.
- Si la API no está habilitada o no sabes la URL, ofrece la guía "API REST de Administración" de `velneo38-guia-configuracion`.

## 2. Descubrir los endpoints (dinámico)

No supongas rutas. En este orden:
1. Si el servidor publica una especificación OpenAPI/Swagger, léela.
2. Consulta `velneo38-documentacion` ("API REST de administración").
3. Guarda lo descubierto en `.velneo-agente/api-admin-endpoints.md` (método, ruta, para qué sirve, si es de lectura o de escritura) para reutilizarlo.

## 3. Uso

```bash
curl -s -H "<cabecera de autenticación según la documentación>" "<url_base>/<endpoint>"
```
(o la herramienta HTTP que tengas disponible). No escribas la credencial literal en el comando: usa la variable de entorno.

| Tipo de operación | ¿Confirmación? |
|---|---|
| Consultar (GET): estado, versión, instancias, sesiones… | No |
| Refrescar o reiniciar la instancia **de pruebas** | Sí (una frase basta) |
| Reiniciar la solución **de desarrollo** tras cambios por el MCP | Obligatorio: basta con avisar en una frase |
| Parar o arrancar servicios, cambiar configuración, usuarios | Sí, explicando el impacto |
| Cualquier acción sobre **producción** | Sí, con aviso explícito del riesgo |

## 4. Resultado

Muestra al usuario el resultado en lenguaje claro (no el JSON en bruto, salvo que lo pida). Si la acción forma parte de una petición, apúntala en `registro-cambios.md`.
