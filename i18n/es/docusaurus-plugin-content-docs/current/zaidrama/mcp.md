---
id: mcp
title: MCP para Claude Code y Codex
description: Conecta Claude Code, Codex y agentes de programación con IA compatibles a ZaiDrama mediante Streamable HTTP MCP para generar imágenes y vídeos con IA y producir piezas audiovisuales con pago por uso.
sidebar_position: 6
update_docs: engine-b
---

# MCP para Claude Code y Codex {#mcp}

ZaiDrama ([zaidrama.com](https://zaidrama.com/)) ofrece un punto de conexión nativo **Streamable HTTP MCP** (`https://zaidrama.com/mcp/`) para que **Claude Code**, **Codex** y otros clientes MCP ejecuten directamente generación de imágenes con IA, generación de vídeos con IA, subida de referencias y flujos estructurados de producción de dramas cortos o anuncios con pago por uso. Consulta [skill.md](https://zaidrama.com/skill.md) para ver el esquema de herramientas en vivo y [llms.txt](https://zaidrama.com/llms.txt) para la descripción del producto y los precios actualizados de modelos en pago por uso.

## 1. Qué puedes hacer {#overview}

Al usar ZaiDrama MCP con un único saldo en USD y sin suscripción mensual, tu asistente de IA puede:

- **Generar imágenes y vídeos independientes**: Estimar costes (`zai_media_quote`), generar imágenes o clips de vídeo con los principales modelos (`zai_media_generate`), esperar a que finalicen y obtener enlaces de previsualización y descarga;
- **Usar imágenes de referencia**: Subir recursos de referencia locales para generación de imagen a imagen, imagen a vídeo o vídeo multirreferencia;
- **Ejecutar flujos estructurados de dramas cortos y anuncios (ClipOrder)**: Crear proyectos, escribir texto fuente de novela/guion/brief, gestionar `ClipAsset` compartidos (`zai_clip_asset_upsert`) y `ClipOrder` (`zai_clip_edit`), solicitar un presupuesto real previo e iniciar la producción tras la confirmación (`zai_clip_start`), y después montar y exportar `Cut` (`zai_cut_edit` / `zai_cut_export`).

## 2. Tokens de acceso personal y alcances {#access-tokens}

Crea un token de acceso personal en ZaiDrama en **Ajustes -> Tokens de acceso** (formato: `zdr-...`; el texto sin cifrar completo se muestra una sola vez al crearlo o rotarlo) y envíalo en la cabecera `Authorization`:

```http
Authorization: Bearer zdr-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

Los alcances del token quedan fijados al principio de mínimo privilegio en el momento de su creación (rotar o renombrar nunca amplía los alcances):

| Alcance | Descripción | Facturable |
| --- | --- | --- |
| `account:read` | Verificar la conectividad y el resumen del esquema (`zai_connection`), consultar el saldo en USD y los modelos disponibles (`zai_account`) | No |
| `projects:read` | Listar proyectos, leer texto fuente, propuesta creativa, ClipAsset compartidos, ClipOrder, Cut y estado de ejecución (`zai_clip_read`) | No |
| `projects:write` | Crear proyectos, escribir texto fuente, actualizar propuestas, crear o actualizar ClipAsset compartidos (`zai_clip_asset_upsert`), editar ClipOrder (`zai_clip_edit`) y editar o exportar listas de montaje Cut (`zai_cut_edit`, `zai_cut_export`) | No |
| `media:read` | Estimar precios de imagen/vídeo independiente (`zai_media_quote`), esperar trabajos y obtener URL de previsualización | No |
| `media:upload` | Subir imágenes de referencia locales a `POST https://zaidrama.com/api/v1/creative-canvases/media` | No |
| `media:generate` | Generar imágenes o vídeos independientes (`zai_media_generate`) y cancelar tareas en cola | Sí |
| `projects:produce` | Presupuestar, iniciar, repetir, pausar, reanudar o cancelar ejecuciones de ClipOrder (`zai_clip_start`) después de que el usuario confirme un presupuesto | Sí |

## 3. Conectar desde Claude Code {#claude-code}

Ejecuta el siguiente comando para registrar ZaiDrama como servidor HTTP MCP a nivel de usuario en Claude Code:

```bash
claude mcp add --transport http --scope user zaidrama "https://zaidrama.com/mcp/" \
  --header "Authorization: Bearer <YOUR_TOKEN>"
```

## 4. Conectar desde Codex {#codex}

Define `ZAIDRAMA_MCP_API_KEY` con tu token `zdr-...` y añade ZaiDrama a `~/.codex/config.toml` (`%USERPROFILE%\.codex\config.toml` en Windows):

```toml
[mcp_servers.zaidrama]
url = "https://zaidrama.com/mcp/"
bearer_token_env_var = "ZAIDRAMA_MCP_API_KEY"
tool_timeout_sec = 600
```

También puedes descargar el paquete de complemento preconfigurado desde **Ajustes -> Tokens de acceso**, o configurar `.mcp.json` manualmente:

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

## 5. Herramientas MCP principales y flujos de trabajo {#tools}

Todas las llamadas de escritura y facturables requieren una clave de idempotencia generada por quien realiza la llamada (`client_request_id`); reutiliza la misma clave en los reintentos para evitar cobros duplicados:

1. **Verificar cuenta y modelos**: Llama a `zai_connection` y `zai_account` para confirmar los alcances, el saldo en USD y los modelos abiertos de imagen/vídeo.
2. **Generación independiente de imagen o vídeo**: Llama a `zai_media_quote` para estimar el coste, después a `zai_media_generate`, seguido de `zai_media_wait` y `zai_media_preview` para obtener el recurso terminado.
3. **Producción completa de drama corto o anuncio (ClipOrder)**: Ejecuta `zai_project_create` → `zai_source_write` → `zai_clip_asset_upsert` / `zai_clip_edit` → `zai_clip_start` (`quote_only=true` para obtener un presupuesto real en USD y un `quote_id`); tras la aprobación explícita del usuario, vuelve a llamar a `zai_clip_start` con `quote_id` y un nuevo `client_request_id`, sigue el progreso con `zai_clip_read` y monta/exporta con `zai_cut_edit` y `zai_cut_export`.

## 6. Facturación, colaboración en equipo y límites de modelos {#billing-and-models}

- **Facturación de pago por uso**: Todas las generaciones de imagen, vídeo y ejecuciones de producción de `ClipOrder` mediante MCP se descuentan de tu saldo en USD por uso, sin suscripción obligatoria. Consulta [Modelos y capacidades](./models.md).
- **Modelos sin restricciones opcionales**: De forma predeterminada se utilizan modelos estándar. Las cuentas elegibles de mayores de edad (18+) pueden contactar con el soporte en línea para activar modelos sin restricciones de imagen y vídeo y, una vez habilitados, elegir una política por proyecto o por lienzo (`off`, `on_demand` o `prefer_uncensored`), con presupuestos previos y avisos de confirmación.
- **Colaboración en equipo y espacio de estudio**: En la web y las aplicaciones de escritorio, ZaiDrama también ofrece [Lienzos creativos](./canvas.md) multijugador (enlaces de invitación de equipo por rol, carteras compartidas de equipo y asignaciones por miembro) junto con todos los [Flujos de trabajo creativos](./workflows.md).
