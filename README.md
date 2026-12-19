![iCLARE 360 for Hermes](assets/banner.png)

# iCLARE 360 for Hermes

Connect [Hermes Agent](https://hermesagent.com) to **[iCLARE 360](https://www.iclare360.com)**, the business management system for small and medium businesses in Colombia and Latin America. Hermes works inside your company with your own permissions.

*Versión en español más abajo.*

## What Hermes can do

- Summarize your day: project tasks, to-dos that are due, and your calendar.
- Find clients and show their record, quotes, invoices and balance due.
- Create and update projects, tasks and to-dos, and assign them to your team.
- Prepare quotes and purchase orders **as drafts** for a person to review and send from iCLARE.
- Log expenses (also from a receipt photo) and summarize them by category or project.
- Manage the CRM: leads, deals, stages and follow-ups.
- Search Drive files, save documents, and write notes and meeting minutes.

You choose which modules the connection can use, and whether it can only read or also create. Nothing is ever deleted: records are voided or archived, and sales and purchase documents stay in draft. Every change is recorded in iCLARE's audit log and signed by the connection's own agent user (for example, "Hermes · agent of Ana").

## What this package contains

This repository holds no code. It only declares the remote MCP server (`mcp.json`) and the package metadata (`plugin.json`):

- Server: `iclare360`, Streamable HTTP, `https://www.iclare360.com/api/mcp`.
- No local processes, no background jobs, no telemetry, and no files are read from your computer.
- The tool list comes from iCLARE's server at runtime and depends on the access you grant.

## Requirements

- An iCLARE 360 account. [Create one](https://www.iclare360.com).
- Hermes Agent 1.0.6 or later.

## Connect

### Option A: personal token (recommended)

1. In iCLARE, go to **Configuración → Integraciones → Hermes → Conectar**. Choose the modules and the access level (read, or read and create), and copy the token (`icl_…`).
2. Save it in `~/.hermes/.env`:

   ```bash
   ICLARE_TOKEN=icl_your_token
   ```

3. Add the header in `~/.hermes/config.yaml`, under the same server name:

   ```yaml
   mcp_servers:
     iclare360:
       url: "https://www.iclare360.com/api/mcp"
       headers:
         Authorization: "Bearer ${ICLARE_TOKEN}"
   ```

4. Run `/reload-mcp` in Hermes.

If you connected iCLARE by hand before under another name (for example `iclare`), remove that entry so the tools don't show up twice.

### Option B: sign in with your iCLARE account (OAuth)

iCLARE also supports OAuth 2.1 with PKCE and dynamic client registration. If your Hermes version supports signing in to plugin servers, run:

```bash
hermes mcp login iclare360
```

A browser window opens. Sign in to iCLARE, choose the modules and the access level, and accept.

## Try it

- "What tasks do I have this week in iCLARE?"
- "Show me the draft quotes and which client each one is for."
- "How much did we spend this month, by category?"

## Privacy and security

- Every tool call goes to `www.iclare360.com`. What Hermes reads from iCLARE is sent to the model provider you use with Hermes, under that provider's data policy. With a local model, it stays on your computer.
- The connection can never see more than your iCLARE user can, and it is limited to the modules and actions you allowed.
- Change access or revoke the connection at any time in **Configuración → Asistentes IA**. Changes apply on the next call.
- [Privacy policy](https://www.iclare360.com/privacidad) · [Terms](https://www.iclare360.com/terminos) · [Full guide](https://www.iclare360.com/docs/mcp/hermes) · [Tool reference](https://www.iclare360.com/docs/mcp/herramientas)

## Support

soporte@iclare360.com · [iclare360.com/ayuda](https://www.iclare360.com/ayuda)

---

## En español

Conecta Hermes a **iCLARE 360** y trabaja tu empresa desde el chat: proyectos, tareas, clientes, CRM, agenda, Drive, notas, cotizaciones, gastos y órdenes de compra, con tus mismos permisos.

**Conectar:** crea un token personal en **Configuración → Integraciones → Hermes** y agrégalo como se explica arriba (opción A). Si tu versión de Hermes lo permite, también puedes iniciar sesión con tu cuenta: `hermes mcp login iclare360`.

Tú eliges qué módulos usa y si solo consulta o también crea. Nada se borra, las cotizaciones y órdenes de compra quedan en borrador y cada cambio queda en el historial firmado por el agente de la conexión.

Guía completa: [iclare360.com/docs/mcp/hermes](https://www.iclare360.com/docs/mcp/hermes)
