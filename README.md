# TeleChat AI

Plugin con el conector de TeleChat AI para Grok Bot y Claude. Lee tus conversaciones de WhatsApp, Instagram y Facebook, mueve tu embudo y prepara respuestas y presupuestos. Por defecto, nada sale al cliente sin que una persona lo apruebe.

## Qué incluye

- Conector MCP por HTTP: https://mcp.telehost.lat/mcp, con OAuth 2.1 (PKCE y registro dinámico). Sin campos de configuración: entras con tu cuenta de TeleChat AI como dueño del espacio.
- 20 herramientas: bandeja y conversaciones (`search_conversations`, `get_conversation`, `get_contact`, `get_inbox_metrics`, `get_campaign_metrics`, `get_tenant_metadata`), canales y módulos de solo lectura (`list_channels`, `list_modules`), respuestas (`draft_reply`, `send_text_message`, `send_template`), notas, asignación y etiquetas (`add_note`, `assign_conversation`, `set_labels`), prospectos (`list_leads`, `update_lead_status`) y presupuestos (`list_quotes`, `get_quote`, `create_quote`, `update_quote`).
- Tres guías (skills): `telechat-inbox`, `telechat-ventas` y `telechat-borradores`.
- Límites por minuto y por conexión: 60 lecturas, 20 escrituras y 10 envíos o vistas previas.
- Categoría principal: Ventas. Secundaria: Comunicación. El conector es gratuito para todos los espacios de TeleChat AI.

## Instalación

Cuando el plugin esté en el catálogo de conectores de Grok Bot, se instala desde ahí e inicia sesión en TeleChat AI. También se puede agregar de forma manual con la dirección https://mcp.telehost.lat/mcp.

## Privacidad, términos y soporte

- Política de privacidad: https://ai.telehost.lat/privacy
- Términos de servicio: https://ai.telehost.lat/terms
- Soporte: ayuda@telehost.net

TeleChat AI y TeleHost son marcas de Allspay LLC.

## Estructura del paquete

- `.cursor-plugin/plugin.json`: manifiesto para el marketplace de Grok Bot y Cursor (`logo` = `assets/icon.png`).
- `.claude-plugin/plugin.json`: manifiesto para Claude.
- `mcp.json` (Grok Bot y Cursor) y `.mcp.json` (Claude): misma dirección del conector.
- `skills/`: las tres guías.
- `assets/`: ícono (`icon.png` 512 px, `icon.svg`, y copias de 256 y 128 px).
- `LICENSE`: MIT, copyright Allspay LLC.
