# Messenger Web

**The React and TypeScript client for a multi-platform messenger.** A browser workspace for conversations, media, calls, notes and tasks, with a local message cache and real-time updates.

![Messenger Web sends attachments and renders acknowledged messages in a demo conversation](docs/media/demo.gif)

*Recorded with QA accounts and sample media.*

[Open the hosted client](https://madmaks00.github.io/messenger-react/)

## What to try

- Open a conversation, scroll through earlier messages, and send a photo or document.
- Record a voice message and use the media controls to play it back.
- Organize conversations into folders, use notes and tasks, or open the desktop client alongside the browser.

## Start the web client

Use Node.js 24. Start the companion ASP.NET Core backend if you have access, or point the client at an authorized server. Then run:

```bash
npm ci
npm run dev
```

Vite prints the local URL. The default API URL is `https://localhost:7214`. For a different backend, set `VITE_API_URL` in `.env.local` as shown in [.env.example](.env.example) and allow the web origin in the backend's CORS settings. A local HTTPS backend needs a trusted development certificate in the browser.

```bash
npm run build
npm run lint
```

The static build goes to `dist/`. This project's Vite base path is `/messenger-react/`.

## How the client is structured

```mermaid
flowchart LR
    UI["React components"] --> Store["Zustand stores"]
    Store --> Local["Dexie / IndexedDB"]
    Store --> Rest["HTTP API"]
    Store <--> Live["SignalR and call signaling"]
```

[Stores](src/stores/) hold application state. [Database schemas](src/db/) isolate local account data. [Services](src/services/) handle the API, connection lifecycle, and media transfer. [UI components](src/components/) render conversations and the workspace.

When investigating delivery, distinguish a local pending message from one acknowledged by the server. For a manual check, send a file using a demo account, verify it from a second account, reload both clients, and confirm the attachment still opens.

[License](LICENSE)
