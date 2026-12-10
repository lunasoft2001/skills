# WhatsApp MCP — Guía de Instalación

Usa esta guía cuando el usuario intente usar el MCP de WhatsApp y no esté disponible (tool no encontrada, error de conexión, o healthcheck falla).

## Requisitos previos

- VS Code con GitHub Copilot (o Claude Desktop, Cursor…)
- Node.js ≥ 18 (`node --version`)
- Git

## Instalación paso a paso

### 1. Clonar y compilar

```bash
git clone https://github.com/lunasoft2001/mcp.git whatsapp-mcp-server
cd whatsapp-mcp-server/whatsapp
npm install
npm run build
cp .env.example .env   # y ajustar DEFAULT_COUNTRY_CODE
```

Confirmar que se generó `dist/index.js`:
```bash
ls dist/index.js
```

`npm install` descarga también el Chrome que usa puppeteer. Si falla o prefieres tu Chrome, define `WA_CHROME_PATH` en `.env`.

### 2. Configurar en VS Code

`Cmd+Shift+P` → "MCP: Open User Configuration" y añadir:

```json
"whatsapp": {
  "type": "stdio",
  "command": "/ruta/completa/whatsapp-mcp-server/start.sh"
}
```

`start.sh` calcula sus rutas solo, lee `whatsapp/.env` y cierra cualquier instancia o Chrome anterior antes de arrancar. Solo hace falta sustituir `/ruta/completa/`.

> Si VS Code no encuentra `node` (pasa en macOS al abrirlo desde el Dock), añade
> `"env": { "PATH": "/ruta/a/node/bin:/usr/local/bin:/usr/bin:/bin" }`.
> Ruta de node: `node -e "console.log(process.execPath)"`
>
> En Windows, en vez de `start.sh`: `"command": "node", "args": ["C:\\ruta\\whatsapp-mcp-server\\whatsapp\\dist\\index.js"]`

### 3. Recargar VS Code

`Cmd+Shift+P` → "Developer: Reload Window"

### 4. Vincular WhatsApp (solo la primera vez)

Pide al agente que ejecute `get_whatsapp_qr`: devuelve el QR como imagen. En el móvil: WhatsApp → Dispositivos vinculados → Vincular un dispositivo → escanear.

Alternativas si el cliente no muestra imágenes:
- Abrir el PNG que se guarda en `whatsapp/.wwebjs_auth/qr.png`
- Poner `WA_QR_TERMINAL=1` en `.env` para ver el QR en el log del servidor
- Desde terminal, con VS Code cerrado y **desde la raíz del clon** (el paso 1 te deja en `whatsapp/`, así que sube un nivel):
  ```bash
  cd /ruta/completa/whatsapp-mcp-server
  ./start.sh --kill && node whatsapp/authenticate.mjs
  ```

La sesión queda guardada en `whatsapp/.wwebjs_auth` y no hay que volver a escanear.

### 5. Verificar

```
healthcheck_whatsapp → { "whatsapp": "ready", "me": "43660…" }
```

---

## Problemas comunes

> Los comandos `./start.sh …` de esta tabla se ejecutan desde la raíz del clon (`whatsapp-mcp-server/`), no desde `whatsapp/`.

Mira siempre primero `lastError` y `hint` en `healthcheck_whatsapp`.

| Síntoma | Causa probable | Solución |
|---|---|---|
| Tool no aparece en Copilot | MCP no arrancó | "MCP: List Servers" → whatsapp → Show Output |
| `initializing` mucho rato | Primer arranque de Chrome / muchos chats | Esperar 30-60 s |
| `qr_pending` | No hay sesión vinculada | `get_whatsapp_qr` y escanear |
| `qr_expired` | Nadie escaneó el QR en ~2 min (el servidor se pausa, no hay bucle) | `get_whatsapp_qr` cuando tengas el móvil a mano |
| `logged_out` | Se quitó el dispositivo desde el móvil | `get_whatsapp_qr` y escanear de nuevo |
| `disconnected` más de 2 min | Reconexión atascada | `reconnect_whatsapp` |
| `disconnected` con `already running` | Otro Chrome usa la sesión (otra ventana de VS Code, `authenticate.mjs`) | Cerrar la otra ventana o ejecutar `./start.sh --kill` desde la raíz del clon |
| `auth_failure` | Sesión corrupta | `reconnect_whatsapp` con `resetSession: true`, luego `get_whatsapp_qr` |
| "El número … no tiene WhatsApp" | Prefijo de país incorrecto | Pasar el número con `+` y código de país, o revisar `DEFAULT_COUNTRY_CODE` |
| Error `node: command not found` | PATH incorrecto | Añadir `env.PATH` (paso 2) |
| Se queda en "Sesión aceptada. Cargando WhatsApp..." | whatsapp-web.js no consigue inyectarse en WhatsApp Web (suele pasar tras cambios de WhatsApp). El servidor se reinicia solo a los 2 min | Si acaba en `auth_stuck`: `npm update whatsapp-web.js && npm run build` y recargar |

> Solo puede haber **un** servidor por sesión: si abres dos ventanas de VS Code con el MCP activo, la segunda cierra a la primera.

## Actualizar el servidor

```bash
cd whatsapp-mcp-server
git pull origin main
cd whatsapp
npm install
npm run build
```

Luego recargar VS Code.
