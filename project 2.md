# CODEFUSION — ALL INTERVIEW QUESTIONS
### Every possible question they can ask about this project

---

# BASIC LEVEL — Definitely asked

---

**Q: What is CodeFusion? Explain simply.**

A: CodeFusion is a real-time collaborative code editor. Multiple users can join a room and write or edit code together simultaneously — like Google Docs but for code. It uses the same editor that powers VS Code, and changes made by one user appear instantly on everyone else's screen.

---

**Q: Why did you build CodeFusion?**

A: I wanted to understand how real-time collaboration works technically — how does Google Docs sync between users so fast? Building CodeFusion was my way of learning WebSockets and real-time systems hands-on. It also solves a real problem — when students are pair programming or debugging together remotely, sharing a screen on a video call is clunky. CodeFusion lets multiple people edit the same code directly.

---

**Q: What tech stack did you use and why?**

A:
- **React** — frontend, component-based UI
- **Node.js + Express** — backend server
- **Socket.io** — handles WebSocket connections for real-time communication
- **Monaco Editor** — the code editor (same one used in VS Code)
- **Vercel** — deployment

I chose Socket.io over raw WebSockets because it handles reconnection, room management, and fallbacks automatically. Monaco over a basic textarea because you need syntax highlighting, line numbers, and language support for a real code editor.

---

**Q: What is a WebSocket? How is it different from HTTP?**

A: Normal HTTP — client asks, server responds, connection closes. Every request is separate.

WebSocket — client and server establish one persistent connection and can send messages to each other at any time, in both directions. The connection stays open.

For CodeFusion this is essential — when User A types, the server needs to instantly push that change to User B without User B asking for it. HTTP can't do that. WebSocket can.

---

**Q: What is Socket.io?**

A: Socket.io is a library built on top of WebSockets that makes real-time communication easier. It adds:
- **Rooms** — group sockets together so you can broadcast to a specific group
- **Auto-reconnection** — if connection drops, it automatically reconnects
- **Fallback** — if WebSockets aren't supported, falls back to HTTP long-polling
- **Event-based system** — you emit and listen to named events, cleaner than raw WebSocket messages

---

**Q: Is CodeFusion deployed? Where?**

A: Yes — codefusion-collaborative-editor.vercel.app. Deployed on Vercel for the frontend. The Node.js backend is deployed separately.

---

# TECHNICAL LEVEL

---

**Q: Explain the real-time flow end to end. What happens when User A types?**

A:
1. User A types in the Monaco Editor
2. Monaco fires an `onChange` event
3. Frontend emits a `code-change` event to the server via Socket.io — sends the updated code and room ID
4. Server receives the event
5. Server broadcasts it to all other sockets in the same room using `socket.to(roomId).emit('code-change', code)`
6. User B's frontend receives the event
7. User B's Monaco Editor value is updated

This happens in milliseconds over the persistent WebSocket connection.

---

**Q: What are Socket.io rooms? Why do you need them?**

A: Rooms are how you group sockets together on the server. When a user joins CodeFusion, they join a specific room by its ID — `socket.join(roomId)`.

Without rooms — if User A types, the server would broadcast to every single user on the entire server. User in Room 1 would see code from Room 2. That's completely wrong.

With rooms — `socket.to(roomId).emit(...)` sends only to users in that specific room. Isolated, clean.

---

**Q: What's the difference between these three broadcasts?**

A:
```
io.emit('event', data)              → sends to ALL connected users on server
io.to(roomId).emit('event', data)   → sends to everyone in that room INCLUDING sender
socket.to(roomId).emit('event', data) → sends to everyone in room EXCLUDING sender
```

For code changes I use `socket.to(roomId)` — no point sending your own keystrokes back to yourself.

---

**Q: What is Monaco Editor? Why not just use a textarea?**

A: Monaco Editor is the same editor that powers VS Code. It gives you:
- Syntax highlighting for 80+ languages
- Line numbers
- Code folding
- Auto-completion
- Multiple cursor support
- Theme support

A textarea is just a plain text box — no syntax awareness, no line numbers, nothing. For a code editor product, textarea is not acceptable.

The tradeoff: Monaco is heavy — around 5MB. I handle this with lazy loading — Monaco only loads when the user navigates to the editor page, not on the initial page load.

---

**Q: What happens when a new user joins a room where someone is already coding?**

A: When a new socket joins, I send them the current code state immediately.

Server maintains the current code for each room in memory. When a `join-room` event fires, the server responds with the current code via a callback — so the new user's editor is pre-filled with whatever code is already there.

```javascript
socket.on('join-room', ({ roomId }, callback) => {
  const room = activeRooms.get(roomId);
  socket.join(roomId);
  callback({ success: true, code: room.code });
});
```

Without this, new users would see an empty editor even if others have been coding for 20 minutes.

---

**Q: What was the hardest bug in CodeFusion?**

A: Exactly this — new users joining a room saw an empty editor.

The bug: I was only broadcasting code changes to existing room members. When a new user joined, they received the `join-room` confirmation but not the current code state. There was no mechanism to send them "here's what the room looks like right now."

Debugging it: I console.logged every Socket.io event. I could see the new user's socket was joining the room successfully — but no code was being sent to them specifically.

Fix: On the server, I maintain the current code for each room in a Map. When a new socket joins, I immediately send them the latest code via the join-room callback. Simple fix once I understood the problem — the hard part was building the mental model of how Socket.io events flow.

---

**Q: What is the simultaneous edit problem? Does CodeFusion handle it?**

A: If User A and User B type at exactly the same time:
- Both send `code-change` events to the server
- Server receives them in some order and broadcasts each
- One user's change overwrites the other's
- Both users end up seeing different code — state has diverged

CodeFusion currently does **not** handle this correctly. It's a last-write-wins system. For a production product, the fix is either:
- **OT (Operational Transformation)** — what Google Docs uses. Transforms conflicting operations so both are applied correctly.
- **CRDTs** — a data structure that automatically resolves conflicts. Yjs is a popular library for this that integrates with Monaco Editor.

I'm aware this is a gap. For a learning project it demonstrates real-time sync well. For production, Yjs would be the next step.

---

**Q: What happens if the server crashes? Is the code lost?**

A: Yes, currently it is. Room state is stored in memory on the server — if the server crashes, everything is gone.

The fix is persistence — save the code to Redis on every change (debounced so we're not writing on every keystroke), and restore from Redis when a user joins a room after a crash.

```javascript
// Save to Redis, debounced by 500ms
const saveCode = debounce((roomId, code) => {
  redis.setEx(`room:${roomId}`, 86400, code); // TTL: 24 hours
}, 500);
```

This is a known limitation I haven't implemented yet.

---

**Q: What is debouncing? Where did you use it?**

A: Debouncing means — wait until the user stops doing something for X milliseconds, then fire. Instead of firing on every single event.

In CodeFusion, if I saved to a database on every `onChange` from Monaco — a fast typist fires 10+ events per second. That's 10+ database writes per second per user. At scale, that kills the database.

With 500ms debounce — if the user keeps typing, nothing saves. Only when they pause for 500ms does it save. Much more manageable.

Also used for the code-change broadcast — prevents flooding the server with events on every single keystroke.

---

**Q: How does room creation work?**

A:
1. User clicks "Create Room"
2. Frontend emits `create-room` event to server
3. Server generates a unique room ID (UUID)
4. Server creates a room entry in memory — stores room ID, language, initial code
5. Server adds the creator's socket to the room via `socket.join(roomId)`
6. Server sends the room ID back to the frontend
7. Frontend displays the room ID — user shares it with collaborators

When a second user enters the room ID and clicks "Join Room":
1. Frontend emits `join-room` with the room ID
2. Server checks if room exists — if not, returns error
3. If yes, adds their socket to the room, sends them the current code

---

**Q: What is lazy loading? How did you use it for Monaco?**

A: Lazy loading means — don't load something until it's actually needed.

Monaco Editor is ~5MB. If it loads on the initial page load, the app takes 4-5 seconds to become usable on slow connections.

Fix:
```javascript
const Editor = lazy(() => import('./components/CodeEditor'));

// Wrap in Suspense — shows a loader while Monaco downloads
<Suspense fallback={<div>Loading editor...</div>}>
  <Editor roomId={roomId} />
</Suspense>
```

Now Monaco only downloads when the user navigates to the editor page. Initial load is fast — under 100KB. Monaco loads in the background.

---

# ARCHITECTURE LEVEL

---

**Q: Explain CodeFusion's architecture.**

A:
```
Frontend (React)
  └── Monaco Editor — user types here
  └── Socket.io client — sends/receives events
  └── Room UI — create/join room, user list

Backend (Node.js + Express)
  └── Socket.io server — manages all connections
  └── activeRooms Map — stores current code per room in memory
  └── Event handlers — join-room, code-change, disconnect

Communication
  └── WebSocket connection — persistent, bidirectional
  └── Events: join-room, code-change, user-joined, user-left
```

Flow: User types → Monaco onChange → socket.emit → server receives → server broadcasts to room → other users' Monaco updates.

---

**Q: What would you change if 10,000 users used CodeFusion simultaneously?**

A: Single Node.js server can handle roughly 10,000 WebSocket connections. At 10,000 simultaneous users across many rooms we'd be right at that limit.

Problems and fixes:

1. **Multiple server instances needed** — but Socket.io rooms are in memory per server. If User A is on Server 1 and User B is on Server 2, they can't communicate.
   Fix: Redis adapter for Socket.io — events publish through Redis so all server instances stay in sync.

2. **Sticky sessions** — users in the same room should ideally connect to the same server.
   Fix: Nginx with ip_hash routing.

3. **Room state loss on crash** — covered by Redis persistence.

4. **Rate limiting** — one user could spam code-change events and flood the server.
   Fix: limit to max 10 events/second per socket.

---

**Q: What are the current limitations of CodeFusion?**

A:
1. No simultaneous edit conflict resolution — last write wins
2. Room state lost if server crashes — no persistence
3. No user authentication — anyone with the room ID can join
4. Monaco bundle is heavy — mitigated by lazy loading but still ~5MB
5. No code execution — users can write code but can't run it
6. No chat — can't communicate with collaborators within the app

---

**Q: What would you add to CodeFusion next?**

A: In order of priority:
1. **Yjs CRDT** — fix the simultaneous edit problem properly
2. **Redis persistence** — save room state so server crashes don't lose code
3. **Code execution** — run the code directly in the browser (using a sandboxed environment or an API like Judge0)
4. **In-app chat** — text chat alongside the editor
5. **User authentication** — named users instead of anonymous sockets

---

# RAPID FIRE

```
Q: What protocol does WebSocket use?       A: TCP
Q: HTTP is stateless, WebSocket is?        A: Stateful — connection stays open
Q: Socket.io fallback if WS unavailable?   A: HTTP long-polling
Q: What is a UUID?                         A: Universally Unique Identifier — for room IDs
Q: What does socket.join() do?             A: Adds a socket to a named room
Q: What does socket.to().emit() do?        A: Broadcasts to room excluding sender
Q: What is debouncing?                     A: Fire only after X ms of inactivity
Q: What is lazy loading?                   A: Load resource only when needed
Q: Monaco Editor alternative?             A: CodeMirror, Ace Editor
Q: What is Yjs?                            A: CRDT library for real-time collaboration
Q: Is CodeFusion deployed?                 A: Yes — codefusion-collaborative-editor.vercel.app
Q: Hardest bug?                            A: New users seeing empty editor — fixed with room state on join
```

---

*CodeFusion complete Q&A | Must know cold: real-time flow, hardest bug, simultaneous edit problem*
