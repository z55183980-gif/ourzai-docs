---
id: mcp
title: MCP para Claude Code y Codex
description: Conecta Claude Code, Codex y otros agentes de programación con IA a ZaiDrama mediante Streamable HTTP MCP para generar imágenes, videos y producciones completas con pago por uso.
sidebar_position: 6
update_docs: engine-b
---

# MCP para Claude Code y Codex {#mcp}

ZaiDrama ([zaidrama.com](https://zaidrama.com/)) ofrece un punto de conexión nativo **Streamable HTTP MCP** (`https://zaidrama.com/mcp/`) para que **Claude Code**, **Codex** y otros clientes MCP ejecuten directamente generación de imágenes y videos con IA de pago por uso, carga de imágenes de referencia y flujos estructurados de producción de microdramas o anuncios. Consulta [skill.md](https://zaidrama.com/skill.md) para ver el esquema de herramientas en vivo y [llms.txt](https://zaidrama.com/llms.txt) para el resumen del producto y los precios actualizados.

## 1. Qué puedes hacer {#overview}

Con ZaiDrama MCP y un único saldo en USD sin suscripción mensual, tu asistente de IA puede:

- **Generar imágenes y videos independientes**: estimar costos (`zai_media_quote`), generar imágenes o clips con los principales modelos (`zai_media_generate`), esperar la finalización y obtener enlaces de vista previa y descarga;
- **Usar imágenes de referencia**: subir archivos locales para imagen a imagen, imagen a video o video con múltiples referencias;
- **Ejecutar flujos estructurados de microdramas y anuncios (ClipOrder)**: crear proyectos, escribir textos fuente, gestionar activos compartidos `ClipAsset` (`zai_clip_asset_upsert`) y `ClipOrder` (`zai_clip_edit`), solicitar una cotización real e iniciar la producción tras tu confirmación (`zai_clip_start`), y ensamblar/exportar `Cut` (`zai_cut_edit` / `zai_cut_export`).

## 2. Tokens de acceso personales y permisos {#access-tokens}

Crea un token de acceso personal en ZaiDrama desde **Settings -> Access Tokens** (formato `zdr-...`; el texto completo solo se muestra una vez al crearlo o rotarlo) y envíalo en el encabezado `Authorization`:

```http
Authorization: Bearer zdr-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

Los permisos se bloquean con privilegio mínimo al crear el token (rotar o renombrar nunca amplía los permisos):

| Scope | Descripción | Facturable |
| --- | --- | --- |
| `account:read` | Verificar conexión y resumen del esquema (`zai_connection`), consultar saldo en USD y modelos disponibles (`zai_account`) | No |
| `projects:read` | Listar proyectos, leer texto fuente, brief creativo, ClipAssets compartidos, ClipOrders, Cuts y estado de ejecución (`zai_clip_read`) | No |
| `projects:write` | Crear proyectos, escribir fuentes, actualizar briefs, registrar ClipAssets (`zai_clip_asset_upsert`), editar ClipOrders (`zai_clip_edit`) y editar/exportar listas Cut (`zai_cut_edit`, `zai_cut_export`) | No |
| `media:read` | Estimar precios de imágenes/videos (`zai_media_quote`), esperar tareas y obtener enlaces de vista previa | No |
| `media:upload` | Subir imágenes de referencia locales a `POST https://zaidrama.com/api/v1/creative-canvases/media` | No |
| `media:generate` | Generar imágenes o videos independientes (`zai_media_generate`) y cancelar tareas en cola | Sí |
| `projects:produce` | Cotizar, iniciar, repetir tomas, pausar, reanudar o cancelar ejecuciones de ClipOrder (`zai_clip_start`) tras aprobar la cotización | Sí |

## 3. Conexión desde Claude Code {#claude-code}

Ejecuta el siguiente comando para registrar ZaiDrama como servidor HTTP MCP de usuario en Claude Code:

```bash
claude mcp add --transport http --scope user zaidrama "https://zaidrama.com/mcp/" \
  --header "Authorization: Bearer <YOUR_TOKEN>"
```

## 4. Conexión desde Codex {#codex}

Asigna tu token `zdr-...` a la variable de entorno `ZAIDRAMA_MCP_API_KEY` y añade ZaiDrama en `~/.codex/config.toml` (`%USERPROFILE%\.codex\config.toml` en Windows):

```toml
[mcp_servers.zaidrama]
url = "https://zaidrama.com/mcp/"
bearer_token_env_var = "ZAIDRAMA_MCP_API_KEY"
tool_timeout_sec = 600
```

También puedes descargar el paquete preconfigurado en **Settings -> Access Tokens**, o configurar `.mcp.json` manualmente:

```json
{
  "mcpServers": {
    "zaidrama": {
      "url": "https://zaidrama.com/mcp/",
      "bearer_token_env_var": "ZAIDRAMA_MCP_API_KEY",
      "tool_timeout_sec": 600
    }
  }
}
```

## 5. Herramientas MCP principales y flujos recomendados {#tools}

Todas las operaciones de escritura o con costo requieren una clave de idempotencia `client_request_id` generada por el cliente; reutiliza la misma clave al reintentar para evitar cobros duplicados:

1. **Verificar cuenta y modelos**: llama a `zai_connection` y `zai_account` para comprobar permisos, saldo en USD y modelos de imagen/video disponibles.
2. **Generación independiente de imagen o video**: llama a `zai_media_quote` para estimar el costo, luego `zai_media_generate`, y después `zai_media_wait` y `zai_media_preview` para obtener el archivo final.
3. **Producción completa de microdrama o anuncio (ClipOrder)**: ejecuta `zai_project_create` → `zai_source_write` → `zai_clip_asset_upsert` / `zai_clip_edit` → `zai_clip_start` (`quote_only=true` para obtener la cotización real y `quote_id`); tras la confirmación del usuario vuelve a llamar a `zai_clip_start` con `quote_id` y un nuevo `client_request_id`, consulta el avance con `zai_clip_read`, y ensambla/exporta con `zai_cut_edit` y `zai_cut_export`.

## 6. Facturación, colaboración en equipo y límites de modelos {#billing-and-models}

- **Pago por uso**: todas las llamadas MCP de generación de imagen, video y producción de ClipOrder se descuentan de tu saldo en USD según el uso real, sin suscripción obligatoria. Consulta [Modelos y capacidades](./models.md).
- **Modelos sin restricciones opcionales**: los modelos estándar se usan por defecto. Las cuentas adultas elegibles (18+) pueden contactar con el soporte en línea para activar los modelos de imagen y video sin restricciones (Uncensored) y, una vez habilitados, elegir una política por proyecto o por lienzo (`off`, `on_demand` o `prefer_uncensored`), con cotización previa y confirmación explícita.
- **Colaboración en equipo y estudio**: en las aplicaciones web y de escritorio, ZaiDrama también incluye [Creative Canvas](./canvas.md) colaborativo en tiempo real (enlaces de invitación por rol, saldo compartido del equipo y límites por miembro) junto con los [Flujos creativos](./workflows.md).
