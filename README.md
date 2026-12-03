# Messenger Web

**A React and TypeScript client for a multi-platform messenger.** It combines real-time conversations, media, calls, notes, and tasks with an account-scoped message cache that can recover after a network interruption.

![Sending and receiving media in Messenger Web](docs/media/demo.gif)

*Recorded with QA accounts and sample media.*

[Open the hosted client](https://madmaks00.github.io/messenger-react/) · [Read the architecture guide](docs/architecture.md)

## How it fits together

```mermaid
flowchart LR
    View["React views and composer"] <--> State["Zustand stores"]
    State <--> Cache["Dexie / IndexedDB"]
    State <--> API["ASP.NET Core HTTP API"]
    State <-->|"Commands and events"| Hub["SignalR chat and game hubs"]
    State --> Calls["Browser WebRTC service"]
    Calls <-->|"Audio, video, screen sharing"| Peer["Web or Windows peer"]
```

Select a conversation and the client can render cached history immediately. The HTTP API fills in older messages and changes missed while disconnected. SignalR handles live events and message commands, and the browser's WebRTC connections carry call media.

| From the UI | What happens underneath |
| --- | --- |
| Open or scroll a conversation | Read the local timeline and page older messages into it as needed |
| Send an attachment | Save a pending message locally, upload any missing chunks, then send the message with the resulting attachment reference |
| Restore the connection | Catch up from the last completed sync window and revisit eligible messages in the outgoing queue |
| Read a message | Advance the relevant read state and apply updates from the server |
| Start or join a call | Negotiate WebRTC through SignalR, then exchange media over peer connections |

## Run the client

Use Node.js 24. A local session needs access to the companion ASP.NET Core API or another authorized instance.

```bash
npm ci
npm run dev
```

Open the URL printed by Vite. The default API URL is `https://localhost:7214`. Set `VITE_API_URL` in `.env.local` to use a different server. Set the matching browser origin in the server's CORS configuration and trust the local HTTPS certificate when developing against a local backend. See [.env.example](.env.example) and [vite.config.ts](vite.config.ts).

```bash
npm run build
npm run lint
```

Vite writes the production build to `dist/` with the base path `/messenger-react/`. The hosted UI uses the backend configured at build time.

## Start with these files

| Area | Source |
| --- | --- |
| App setup and navigation | [App.tsx](src/App.tsx) |
| Timeline, composer, and message state | [Chat workspace](src/components/chat/ChatWorkspaceView.tsx) · [Chat store](src/stores/chatStore.ts) |
| Local persistence and recovery | [IndexedDB schema](src/db/localDb.ts) · [Chat service](src/services/chat.service.ts) |
| Requests and real-time state | [API client](src/services/apiClient.ts) · [SignalR service](src/services/signalr.service.ts) |
| Audio, video, and screen sharing | [Call store](src/stores/callsStore.ts) · [WebRTC service](src/services/webRtcCallService.ts) |

The [architecture guide](docs/architecture.md) follows the session, timeline, media upload, reconnect, call, and secret chat paths in detail. The Windows client and ASP.NET Core backend are in companion repositories with restricted access.

[License](LICENSE)
