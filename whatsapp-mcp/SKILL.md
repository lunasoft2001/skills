---
name: whatsapp-mcp
description: "Send WhatsApp messages, files (PDF, images, VCF), and manage groups and contacts using the WhatsApp MCP server (whatsapp-web.js). Use this skill when the user wants to send a WhatsApp message, find a contact, list groups, send a document or image via WhatsApp, add/remove group members, or get chat history. Also use when the user asks how to install or configure the WhatsApp MCP. Triggers on: send WhatsApp, mensaje WhatsApp, mandar por WhatsApp, enviar archivo WhatsApp, grupo WhatsApp, contacto WhatsApp, instalar MCP WhatsApp."
license: MIT
author: lunasoft2001 <https://github.com/lunasoft2001>
---

# WhatsApp MCP Skill

Este skill permite enviar mensajes, archivos y gestionar grupos de WhatsApp desde GitHub Copilot usando el servidor MCP `whatsapp-mcp-server` (basado en whatsapp-web.js).

## Paso 0 — Verificar si el MCP está disponible

Antes de cualquier operación, ejecuta `healthcheck_whatsapp`. Interpreta el resultado:

| Resultado | Acción |
|---|---|
| `"whatsapp": "ready"` | Continúa normalmente |
| `"initializing"` | Arrancando Chrome. Espera 20-30 s y reintenta; si sigue así más de 2 min → `reconnect_whatsapp` (aquí no hay reinicio automático) |
| `"authenticating"` | Sesión aceptada, cargando WhatsApp. Con muchos chats puede tardar 1-2 min; si pasa de 2 min el servidor se reinicia solo conservando la sesión |
| `"qr_pending"` / `"qr_expired"` / `"logged_out"` | Llama a `get_whatsapp_qr` y muestra el QR al usuario para que lo escanee |
| `"disconnected"` | El servidor reintenta solo. Si sigue así más de 1-2 min → `reconnect_whatsapp` |
| `"auth_failure"` | Pedir confirmación al usuario → `reconnect_whatsapp` con `resetSession: true` → `get_whatsapp_qr` |
| `"auth_stuck"` | Se quedó cargando tras aceptar la sesión, incluso tras reiniciarse solo. Probar `reconnect_whatsapp`; si se repite, sugerir actualizar whatsapp-web.js y, con confirmación, `resetSession: true` |
| Error / tool no disponible | Guía al usuario con [references/install.md](references/install.md) |

El campo `hint` del healthcheck indica qué hacer en cada estado.

El QR **no se repite en bucle**: se renueva unas pocas veces (~2 min) y, si nadie lo escanea, el servidor se pausa (`qr_expired`) hasta que se vuelva a llamar a `get_whatsapp_qr`. Llamar a `get_whatsapp_qr` solo cuando el usuario esté listo para escanear.

## Flujo principal

### Enviar mensaje de texto
1. Buscar contacto: `find_whatsapp_contact` con nombre o número
2. Usar el `id` que termina en `@c.us` como `chatId`/`phoneNumber`
3. Llamar sin `dryRun` (por defecto es `true`): devuelve la preview **y comprueba que el número tiene WhatsApp**
4. Con confirmación del usuario: repetir la llamada con `dryRun: false`

### Enviar archivo (PDF, imagen, VCF, etc.)
1. Verificar que el archivo existe en disco (ruta absoluta)
2. Si hay que convertir HTML→PDF: usar Chrome headless:
   ```bash
   /Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome \
     --headless=new --disable-gpu --no-sandbox \
     --print-to-pdf="/ruta/output.pdf" --print-to-pdf-no-header \
     "file:///ruta/input.html"
   ```
3. `dryRun: true` → confirmar → `send_media_message` con `dryRun: false`

### Grupos
- Listar grupos: `list_whatsapp_groups`
- Añadir miembro: `add_group_participant` (necesita número normalizado)
- Eliminar miembro: `remove_group_participant`
- Link de invitación: `get_group_invite_link`

### Historial de chat
- `get_chat_messages` con `chatId` y `limit` (máx 100)
- ⚠️ Los mensajes contienen datos personales (números de teléfono, texto de conversaciones). No almacenar ni exponer más allá de lo necesario para la operación actual.

## Normalización de números de teléfono

El MCP normaliza automáticamente los números antes de usarlos. Formato interno: `<dígitos>@c.us`.

| Formato de entrada | Resultado | Caso de uso |
|---|---|---|
| `+34619880445` | `34619880445@c.us` | Número español con `+` |
| `0043 699 1234567` | `436991234567@c.us` | Prefijo internacional `00` |
| `34619880445` | `34619880445@c.us` | Número español sin `+` |
| `069912294428` | `4369912294428@c.us` | Número local austriaco (comienza con `0`) |
| `43699123456` | `43699123456@c.us` | Número austriaco completo |
| `16505551234` | `16505551234@c.us` | Número USA |
| `619880445` | `34619880445@c.us` *(si `DEFAULT_COUNTRY_CODE=34`)* | Local sin `+`/`00`/`0`, 9 dígitos o menos |

**Reglas de normalización (`normalizePhoneToWaId`):**
1. Se eliminan espacios, guiones y paréntesis.
2. `+` o `00` iniciales → número internacional, se quitan.
3. Si empieza con un solo `0` → número local (ej. Austria `069x`) → se reemplaza el `0` por `DEFAULT_COUNTRY_CODE` (`43` por defecto).
4. Solo si el número se escribió **sin** `+`, sin `00` y sin `0` inicial, y tiene 9 dígitos o menos → se antepone `DEFAULT_COUNTRY_CODE` (ej. móvil español `619880445`). Los números con `+` o `00` nunca reciben prefijo, aunque sean cortos: `+298211234` → `298211234@c.us`.
5. En otro caso ya lleva código de país (ej. `34...`, `1...`) → **no se modifica**.
6. Antes de enviar, el MCP comprueba con WhatsApp que el número existe (`getNumberId`). Si no, devuelve un error claro en vez de fallar en silencio.

## Reglas importantes

- **Siempre preview primero**: todas las tools que envían o modifican tienen `dryRun: true` por defecto. Solo pasar `dryRun: false` tras la confirmación explícita del usuario.
- Los `chatId` para contactos terminan en `@c.us`, para grupos en `@g.us`.
- Para números no austriacos (ej. españoles `34...`, americanos `1...`): pasar el número completo con código de país. El MCP lo detecta automáticamente y **no** le añade el `43`.
- PDFs e imágenes: `send_media_message` acepta ruta absoluta en disco del servidor (también rutas de Windows). Máx. 100 MB.
- Si el contacto no aparece: probar con apellido/nombre invertidos o variantes de mayúsculas.

## Referencia de tools

Ver [references/tools.md](references/tools.md) para descripción completa de cada tool MCP disponible.

## Instalación del MCP

Si el MCP no está disponible, ver [references/install.md](references/install.md) para guiar al usuario paso a paso.
