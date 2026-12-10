# WhatsApp MCP — Tools Reference

Todas las tools disponibles en el servidor MCP `whatsapp-mcp-server`.

## Mensajes

### `send_direct_message`
Envía un mensaje de texto privado a un número de teléfono.
- `phoneNumber` (string): número en cualquier formato (`+43 660…`, `0043…`, `0660…`). Se normaliza y se comprueba que tiene WhatsApp, también en la preview
- `message` (string): texto del mensaje
- `dryRun` (bool, **default true**): preview sin enviar; pasar `false` para enviar

### `send_group_message`
Envía un mensaje de texto a un grupo de WhatsApp.
- `chatId` (string): ID del grupo (termina en `@g.us`)
- `message` (string): texto del mensaje
- `dryRun` (bool, **default true**)

### `send_media_message`
Envía un archivo (PDF, imagen, VCF, etc.) a un grupo o contacto.
- `chatId` (string): ID destino (`@c.us` o `@g.us`)
- `filePath` (string): ruta absoluta al archivo en disco
- `caption` (string, opcional): texto que acompaña al archivo
- `dryRun` (bool, **default true**)

> PDFs y no-imágenes se envían automáticamente como documento (`sendMediaAsDocument: true`).

### `get_chat_messages`
Devuelve los últimos mensajes de un chat.
- `chatId` (string): ID del chat
- `limit` (int, 1-100, default 20): número de mensajes a recuperar
- Cada mensaje: `id`, `from`, `author` (en grupos, quién lo escribió), `body`, `timestamp` (ISO), `isMe`, `type`, `hasMedia`

---

## Contactos

### `find_whatsapp_contact`
Busca contactos por nombre o número.
- `search` (string): nombre parcial o número
- Devuelve array con `id`, `number`, `name`, `pushname`, `isMyContact`
- Usar el `id` que termina en `@c.us` para enviar mensajes

---

## Grupos

### `list_whatsapp_groups`
Lista todos los grupos en los que participa la cuenta.
- Sin parámetros
- Devuelve `id` (@g.us), `name`, `participantsCount`

### `find_whatsapp_group`
Busca grupos por nombre.
- `search` (string): nombre parcial del grupo

### `list_group_members`
Lista los miembros de un grupo.
- `chatId` (string): ID del grupo (`@g.us`)
- Devuelve array con `id`, `number`, `name` (de la agenda, si existe), `isAdmin`

### `add_group_participant`
Añade un participante a un grupo.
- `chatId` (string): ID del grupo (`@g.us`)
- `phoneNumber` (string): número del nuevo miembro (sin `+`)
- `dryRun` (bool, **default true**)

### `remove_group_participant`
Elimina un participante de un grupo.
- `chatId` (string): ID del grupo (`@g.us`)
- `phoneNumber` (string): número del miembro a eliminar
- `dryRun` (bool, **default true**)

### `get_group_invite_link`
Obtiene el enlace de invitación de un grupo.
- `chatId` (string): ID del grupo (`@g.us`)

---

## Sistema

### `healthcheck_whatsapp`
Devuelve el estado del servidor MCP y del cliente WhatsApp.
- Sin parámetros
- Respuesta: `{ mcpServer, whatsapp, uptime, readySince, me, lastError, hint }`
- Estados posibles de `whatsapp`: `initializing`, `qr_pending`, `qr_expired` (en pausa), `authenticating`, `ready`, `disconnected` (reintenta solo), `logged_out` (en pausa), `auth_failure` (en pausa), `auth_stuck` (en pausa: atascado cargando tras aceptar la sesión)

### `get_whatsapp_qr`
Devuelve el QR como imagen PNG para vincular el móvil.
- Sin parámetros
- Si el servidor estaba en pausa (`qr_expired`, `logged_out`), lo reactiva y espera hasta ~45 s al QR nuevo
- El QR caduca en ~20 s; si el escaneo falla, volver a llamar
- Tras ~2 min sin escanear, el servidor se pausa (no hay bucle de QR)
- También se guarda en `<WA_SESSION_PATH>/qr.png` y, en macOS, se abre en Vista Previa (`WA_QR_OPEN=0` lo desactiva)

### `reconnect_whatsapp`
Fuerza la reconexión cerrando y reabriendo el navegador interno.
- `resetSession` (bool, default false): si `true`, **archiva la sesión guardada** (`session-…backup-<fecha>`) y obliga a vincular con QR. Pedir confirmación al usuario
- Devuelve el estado tras reconectar (espera hasta ~45 s)
