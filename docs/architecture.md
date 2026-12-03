# Messenger Web architecture

[Back to the README](../README.md)

The browser owns the visible state and the local cache. The backend owns shared conversation state, access decisions, and server message IDs. Zustand connects React views to the HTTP and SignalR services, while Dexie persists account data in IndexedDB.

## 1. Session and startup

```mermaid
sequenceDiagram
    participant UI as React app
    participant Auth as Auth store
    participant API as HTTP API
    participant DB as Account IndexedDB
    participant Hub as SignalR
    UI->>Auth: Sign in or restore the saved session
    Auth->>API: Authenticate or validate the session
    API-->>Auth: Session result
    Auth->>DB: Open the active account database
    Auth->>Hub: Initialize or reuse the connection
    UI->>API: Load sidebar and workspace data
    Hub-->>UI: Live events
```

The [auth store](../src/stores/authStore.ts) handles saved accounts and session changes. The [API client](../src/services/apiClient.ts) attaches the active token and treats unauthorized responses in the context of the account that started the request. The [database factory](../src/db/localDb.ts) switches the IndexedDB instance with the active account. The app can start SignalR early when a session is available. Socket initialization and HTTP validation may run concurrently.

## 2. Timeline, scroll, and read state

Opening a chat combines the selected chat in the [chat store](../src/stores/chatStore.ts), cached history from the [chat service](../src/services/chat.service.ts), and any missing server data. The [workspace](../src/components/chat/ChatWorkspaceView.tsx) and its [layout engine](../src/utils/chatLayoutEngine.ts) turn message data into visible rows. Loading older history and catching up after a disconnect are separate operations. Older history extends the viewed timeline. Catch-up applies newer edits, removals, and arrivals to the cache.

```mermaid
flowchart LR
    Select["Open a conversation"] --> Read["Read recent cached messages"]
    Read --> Render["Measure and render timeline rows"]
    Render --> Older["Scroll toward older messages"]
    Older --> Page["Read older cached rows or fetch history"]
    Page --> Render
    Live["Incoming SignalR event"] --> Merge["Update local and visible state"]
    Merge --> Render
```

Ordinary read state goes through SignalR and is distinct from delivery to the server. Presence is also separate. The client combines status events with snapshots and orders overlapping responses using the [presence state helper](../src/services/userPresenceState.ts).

## 3. Outgoing messages, media, and retries

```mermaid
sequenceDiagram
    participant UI as Composer
    participant DB as IndexedDB
    participant HTTP as Upload API
    participant Hub as SignalR
    UI->>DB: Save pending message and any local originals
    opt Local attachments
        UI->>HTTP: Check upload status
        loop Missing file chunks
            UI->>HTTP: Upload next multipart chunk
        end
        HTTP-->>UI: Attachment metadata
    end
    UI->>Hub: SendMessage with text and attachment references
    alt Server returns a positive message ID
        Hub-->>UI: Server ID
        UI->>DB: Reconcile the pending row and any echo
    else Upload or send fails
        UI->>DB: Record retry schedule or show failure
    end
```

- **Local ID and server ID.** The UI can display the pending row as soon as the user sends it. A positive server ID marks it as accepted by the server. Receiving an event for the sender's own message can race with the RPC result, so the cache reconciles both paths.
- **Resumable attachments.** The [chat service](../src/services/chat.service.ts) computes a file hash, checks upload status, then transfers only the missing chunks. It replays the final chunk when a legacy response lists all chunks without marking the upload complete. A usable cached original can restore an older pending attachment.
- **Retries.** [The send policy](../src/services/messageSendPolicy.ts) schedules transient failures with backoff, stops after five failures, and exposes explicit server rejections as an error. A manual retry resets that policy. [Message send coordination](../src/services/messageSendCoordinator.ts) prevents the same local item from being actively sent twice within one client instance.
- **Downloads.** The backend controls access to attachment bytes. [The media URL renewal helper](../src/services/mediaUrlRenewal.ts) handles eligible expired links. Media and image viewers can reuse browser-cached content.

Upload completion, server acceptance of the message, and the other user's read state occur at different times. This matters when debugging a pending icon or a single check mark.

## 4. Catch up after a reconnect

```mermaid
sequenceDiagram
    participant Hub as SignalR connection
    participant Sync as Chat sync
    participant API as HTTP API
    participant DB as IndexedDB
    Hub-->>Sync: Connection established or restored
    Sync->>DB: Read the previous completed checkpoint
    Sync->>API: GET delta-page with lower bound
    API-->>Sync: Page and fixed sync-window end
    loop While there are more pages
        Sync->>DB: Apply page changes in a transaction
        Sync->>API: Request next page with time and ID cursor
        API-->>Sync: Next page
    end
    Sync->>DB: Apply final page and save the checkpoint
    Sync->>Hub: Retry eligible pending messages
```

The server orders changes by update time and message ID. A fixed upper bound keeps the pagination window stable while the user continues to receive live updates. The client advances the completed checkpoint after processing the window, including deletion records. Group and note features also have their own history or workspace endpoints.

## 5. Calls and secret chats

```mermaid
flowchart LR
    Browser["Browser call service"] <-->|"Invite, accept, SDP, and ICE"| Hub["SignalR"]
    Hub <-->|"Signaling and call state"| Remote["Remote call service"]
    Browser <-->|"WebRTC peer connection"| Remote
```

The [call store](../src/stores/callsStore.ts) tracks the call UI and participants. The [WebRTC service](../src/services/webRtcCallService.ts) manages peer connections for audio and for camera or screen sharing where active. In a group call, clients maintain connections per remote participant. Connectivity depends on browser permissions and network reachability.

Secret chat messages use the separate [client crypto service](../src/services/secretChatCrypto.service.ts). The clients exchange public handshake material and send an encrypted message payload through the secret chat hub methods. They maintain local session state for that conversation. The server can queue ciphertext for an offline recipient. This describes the secret message path. Normal chats use the regular message and media APIs.

## 6. Workspace features

| Feature | State and server interaction |
| --- | --- |
| Sidebar and folders | The [sidebar store](../src/stores/sidebarChatsStore.ts) renders the conversation list and previews. The [folder store](../src/stores/chatFolderStore.ts) manages folder definitions and selection. |
| Notes | The [notes store](../src/stores/notesStore.ts) handles the note workspace and discussion. A note discussion carries a note ID instead of a chat recipient. |
| Tasks | The [to-do store](../src/stores/todoStore.ts) loads task lists and sends updates through the task API. |
| Stories | The [stories store](../src/stores/storiesStore.ts) coordinates feed, viewer, and publishing state. |
| Games | The [game SignalR service](../src/services/gameSignalr.service.ts) uses the game hub for room and play events. |

## 7. Verify the whole path locally

| Scenario | What to check on two test accounts |
| --- | --- |
| Send a text message | The pending row receives a server ID, the recipient sees the message, and opening the chat updates read state |
| Send a photo or document | The upload finishes, the message is accepted, and the recipient can open the attachment after reloading |
| Reconnect | Send a message while the receiving client is disconnected, then check that the receiving cache catches up |
| Edit or delete while offline on the other client | Confirm that reconnect applies the new content or removes the appropriate message |
| Start a call | Confirm that both clients can negotiate and have the required audio, camera, or screen permissions |

Use the browser's Network view to tell apart upload, HTTP history, and SignalR problems. Use the application storage view to inspect pending rows only in a test profile.
