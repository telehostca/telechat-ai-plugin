---
name: telechat-inbox
description: Cuando el usuario pida buscar conversaciones, leer un hilo, ver las métricas de la bandeja o preparar una respuesta para un cliente en TeleChat AI.
---
# Bandeja de TeleChat AI

Esta guía te dice cómo buscar y leer conversaciones, ver los contadores de la bandeja y preparar respuestas. Tú preparas; la persona dueña del espacio decide qué sale al cliente.

## Herramientas que usas aquí
- Buscar y leer: `search_conversations`, `get_conversation`, `get_contact`.
- Métricas: `get_inbox_metrics` (conversaciones abiertas, no leídas, sin asignar y borradores pendientes) y `get_campaign_metrics` (requiere el `campaign_id` de la campaña).
- Preparar respuestas: `draft_reply` (la opción normal) y `send_template` (solo fuera de la ventana de 24 horas).
- Solo si el usuario lo pide: `add_note`, `set_labels`, `assign_conversation`.
- Solo lectura sobre la cuenta: `get_tenant_metadata` (datos de la cuenta y líneas de WhatsApp), `list_channels` (canales conectados con su estado: `active`, `needs_reconnect`, `disconnected` o `disabled`, y el asistente de IA asignado) y `list_modules` (qué módulos están encendidos: presupuestos, agenda, tienda, borradores de envío y propuestas). Ninguna conecta ni cambia nada.

## Pasos
1. Ubica la conversación. Con un texto o un estado, usa `search_conversations` (`q`, `status`, `limit` de hasta 50). Si el usuario te da un teléfono o ya tienes el `conversation_id`, usa `get_contact`.
2. Lee antes de proponer. Abre la conversación con `get_conversation` y, para ver la ficha y los últimos mensajes, usa `get_contact`. No redactes una respuesta sin haber leído el hilo.
3. Revisa la ventana de 24 horas de WhatsApp. `get_conversation` devuelve `within_24h_window` y `window_expires_at`.
   - Dentro de la ventana: prepara la respuesta con `draft_reply`.
   - Fuera de la ventana: solo se puede usar una plantilla aprobada con `send_template`. Pídele al usuario el nombre y el idioma de la plantilla; no los inventes.
4. Muéstrale al usuario el texto antes de guardarlo y guarda la respuesta con `draft_reply` (máximo 4096 caracteres).
5. Dile claramente qué pasó: la respuesta quedó como borrador y el dueño del espacio debe confirmarla en «Borradores por confirmar», en `/mcp/conexiones`.
6. Para las métricas, entrega los números tal como los devuelve la herramienta, sin redondear ni estimar.

## Límites
- Nunca envíes un mensaje al cliente por tu cuenta. Con el conector OAuth, por defecto cualquier envío queda como borrador hasta que el dueño lo aprueba.
- `send_text_message` y `send_template` solo se usan si el usuario te pidió enviar de forma expresa y aprobó el texto exacto. `send_text_message` va en dos pasos: primero sin `confirmation_token` (devuelve una vista previa y el token); muéstrale la vista previa al usuario y solo con su confirmación llama de nuevo con ese token.
- Nunca digas que un mensaje salió al cliente hasta que el panel lo muestre como enviado. Mientras tanto, di que «quedó como borrador».
- Las notas de `add_note` son internas y no llegan al cliente. `set_labels` reemplaza todas las etiquetas de la conversación: confirma la lista completa con el usuario antes de usarla.
- Si `list_channels` muestra un canal en `needs_reconnect`, díselo al usuario tal cual: la reconexión la hace él desde el panel de TeleChat AI. Si `list_modules` muestra un módulo apagado (por ejemplo, presupuestos), no intentes usar las herramientas de ese módulo.
- El conector tiene límites por minuto y por conexión: 60 lecturas, 20 escrituras y 10 envíos o vistas previas. Si una herramienta responde que se alcanzó el límite, espera y vuelve a intentar; no reintentes en bucle.
- No inventes datos del cliente, de la conversación ni de las métricas. Si una herramienta falla o no devuelve algo, dilo y no lo completes por tu cuenta.
