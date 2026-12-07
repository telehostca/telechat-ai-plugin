---
name: telechat-ventas
description: Cuando el usuario pida ver o mover prospectos en el embudo de ventas, o crear, consultar o editar presupuestos en TeleChat AI.
---
# Ventas en TeleChat AI

Esta guía te dice cómo consultar el embudo, mover prospectos de etapa y preparar presupuestos. Ningún presupuesto llega al cliente sin que una persona lo apruebe.

## Herramientas que usas aquí
- Prospectos: `list_leads` (filtra por `status`, `limit` de hasta 50), `update_lead_status` y `get_contact`.
- Presupuestos: `list_quotes`, `get_quote`, `create_quote` y `update_quote`.
- Para avisarle algo al cliente: `draft_reply` (queda como borrador; ver la guía `telechat-borradores`).

## Etapas del embudo
En el panel de TeleChat AI las etapas son seis (confirmado en la bandeja unificada de ai.telehost.lat): Nuevo, Contactado, Propuesta, Negociación, Ganado y Perdido. Al hablar con el usuario usa esos nombres.

Para mover un prospecto, `update_lead_status` acepta estos valores, y debes enviarlos tal cual: `new`, `contacted`, `proposal`, `negotiation`, `won` y `lost`.

La herramienta también acepta `qualified`. Esa etapa no aparece en el panel. No la ofrezcas como destino y no inventes una columna «Calificado». Si una llamada la devuelve, repórtala tal cual.

## Pasos para prospectos
1. Antes de cambiar nada, consulta lo que ya existe con `list_leads` (y `get_contact` si tienes el `conversation_id` o el teléfono). Así no trabajas sobre el prospecto equivocado.
2. Para mover una etapa, `update_lead_status` pide el `conversation_id` de la conversación del prospecto y la etapa nueva.
3. Confirma la etapa destino con el usuario cuando no la haya nombrado con claridad. Confirma siempre antes de pasar un prospecto a `won` o `lost`.
4. Después del cambio, di cuál era la etapa anterior y cuál es la nueva.

## Pasos para presupuestos
1. Ubica la conversación del cliente y revisa con `list_quotes` si ya hay un presupuesto para no duplicarlo.
2. Reúne todas las líneas con su descripción, cantidad y precio unitario. Si falta un precio, pregúntalo. Nunca lo inventes ni lo estimes.
3. Crea el presupuesto con `create_quote`. Queda en borrador y no se envía al cliente. Si la herramienta responde que la cuenta no tiene presupuestos activos, díselo al usuario y detente.
4. Para corregir un presupuesto que sigue en borrador usa `update_quote`: manda la lista completa de líneas, porque reemplaza las anteriores. Un presupuesto ya enviado no se edita por aquí.
5. `get_quote` devuelve las líneas, pero no el enlace público ni el archivo PDF.
6. Reporta montos y números de presupuesto tal como los devuelve la herramienta, sin redondear ni inventar.

## Límites
- Los presupuestos no se envían solos. Cualquier mensaje al cliente sobre un presupuesto se prepara como borrador con `draft_reply` y lo aprueba una persona en «Borradores por confirmar».
- No tienes una herramienta para crear prospectos. Si el usuario te lo pide, explícale que desde aquí solo puedes consultarlos y moverlos de etapa.
- No muevas varios prospectos de etapa en un solo paso sin que el usuario haya visto la lista y la haya aprobado.
