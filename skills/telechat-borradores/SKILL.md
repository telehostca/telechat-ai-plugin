---
name: telechat-borradores
description: Cuando el usuario pregunte por qué un mensaje no llegó al cliente, o cómo aprobar o descartar lo que el asistente preparó en TeleChat AI.
---
# Borradores por confirmar

Esta guía explica qué pasa con los mensajes que preparas y cómo aprobarlos o descartarlos. La regla central: por defecto, ningún mensaje sale al cliente sin que el dueño del espacio lo apruebe.

## Cómo funciona
1. Con el conector OAuth, por defecto todo envío, sea texto o plantilla, queda en «Borradores por confirmar» del panel `/mcp/conexiones`.
2. Solo el dueño del espacio puede pulsar «Enviar al cliente» o «Descartar». Tú nunca apruebas ni descartas un borrador por tu cuenta, ni intentas enviar de otra forma el mismo mensaje.
3. Para saber cuántos borradores esperan, usa `get_inbox_metrics`: devuelve los borradores pendientes de confirmación junto con los demás contadores de la bandeja.

## Cuando el usuario pregunta por qué un mensaje no llegó
1. Explica lo primero: si lo preparó el asistente, sigue como borrador hasta que el dueño pulse «Enviar al cliente».
2. Revisa los borradores pendientes con `get_inbox_metrics`.
3. Si es un WhatsApp, revisa la ventana de 24 horas con `get_conversation` (`within_24h_window`, `window_expires_at`). Fuera de la ventana solo sale una plantilla aprobada.
4. Si ninguna de esas dos causas explica el problema, no adivines: dile al usuario que revise el panel y que no vuelva a pedir el mismo envío, para evitar mensajes duplicados.

## Límites
- «Permitir envío directo» se activa por conexión y solo si el dueño lo decide. No lo propongas por tu cuenta. Si el usuario pregunta, explícale que con esa opción los mensajes salen sin revisión previa y que la decisión es suya.
- Para cortar el acceso, el dueño revoca la conexión en esa misma página, `/mcp/conexiones`. Tú no puedes revocarla.
- Nunca digas que un mensaje fue enviado o descartado si no lo ves reflejado en el panel.
