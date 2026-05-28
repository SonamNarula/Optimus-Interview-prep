# 🎯 SONAM NARULA — ULTRA-DEEP SDE INTERN MOCK INTERVIEW
### Senior Interviewer | Product-Based Company | No Mercy Edition
#### Part 1 of 3: Introduction + Projects + OOP + DBMS + SQL

---

> **Interviewer Mode:** You're sitting across from someone who has interviewed 300+ candidates. They have your resume printed. They've already found three things to attack. They will not accept "basically" or "kind of." Every answer gets a follow-up. You either know it or you don't — and if you don't, HOW you handle not knowing is also being evaluated.

---

# ═══════════════════════════════════════
# SECTION 1 — TELL ME ABOUT YOURSELF
# ═══════════════════════════════════════

---

## Q1.1 — Walk me through yourself in under 2 minutes.

**IDEAL ANSWER:**
> "I'm Sonam Narula, a third-year B.Tech CSE student at JECRC University, Jaipur, graduating in 2027. I'm focused on frontend engineering and full-stack development.
>
> My two most significant projects: Trackify — a student analytics dashboard in React + TypeScript + Chart.js with real-time visualizations, and CodeFusion — a live collaborative code editor using WebSockets and Monaco Editor, which is the same editor powering VS Code.
>
> Leadership-wise, I was DSA Captain of Devcrest — JECRC's developer community of 400+ members — where I ran structured coding contests and peer mentorship programs. I've contributed to open source through GSSoC 2024, interned at Smart India Hackathon 2024 as a Student Point of Contact, and I hold a 365-day LeetCode streak.
>
> I'm here because I want to work on real engineering problems, not assignments. I've been building things in my room — I want to see what I can build with a team and real infrastructure."

---

**INTERVIEWER CROSS-QUESTION 1:** You said you're "focused on frontend." But your resume has Node.js, Socket.io, Express — that's backend. Pick a lane: are you frontend, backend, or full-stack? And which one will you actually be useful as on day one?

**IDEAL ANSWER:**
> "Honest answer: I'm a frontend engineer who understands enough backend to build full features without blocking myself on a backend engineer. My strongest skills are React, TypeScript, state management, and UI architecture. I built the Node.js/Express layer in CodeFusion because the feature required it — not because I'm a backend specialist.
>
> On day one, I'd be most immediately useful on the frontend. But I won't create tickets like 'waiting for API' — I can mock it, build the UI, and integrate when the real API is ready. I know what a REST endpoint looks like from both sides."

---

**INTERVIEWER CROSS-QUESTION 2:** You've maintained a 365-day LeetCode streak. Impressive stat. But LeetCode and real engineering are very different. Convince me the streak means something practical.

**IDEAL ANSWER:**
> "You're right that they're different. Here's what the streak actually gave me:
>
> 1. **Pattern recognition speed** — when I see a problem, I immediately categorize it: sliding window, two pointers, BFS/DFS, DP. This directly speeds up technical interviews and algorithm design discussions.
>
> 2. **Discipline under constraint** — maintaining a streak means solving problems when you don't feel like it, on bad days, when you're sick. That discipline transfers to shipping features under pressure.
>
> 3. **Edge case sensitivity** — LeetCode taught me to think about empty arrays, single elements, negative numbers, overflow. This made my production code more defensive.
>
> What it doesn't give me: distributed systems intuition, code review experience, production debugging at scale. I'm aware of that gap."

---

**INTERVIEWER CROSS-QUESTION 3:** Your campus ambassador role was from July to September 2025 — only 2 months. That's not leadership, that's marketing. Why is this on your resume?

**IDEAL ANSWER:**
> "Fair challenge. It's on the resume because it represents measurable outcome — I expanded takeUforward's reach to 200+ students on campus through structured sessions. But you're right that it's the lightest item here. It's the weakest line on my resume and if I had to cut one thing, that would be it. I included it because I was proud of the outcome, but I understand that in terms of engineering depth, it doesn't compare to the DSA Captain role or the projects."

---

**COMMON MISTAKES:**
- Rehearsed robotic delivery — sounds like you're reading from a script
- Saying "basically" and "kind of" too much — signals uncertainty
- Defending every resume item defensively when challenged — own the weak ones
- Not having a clear answer on "frontend vs. backend" — shows lack of self-awareness
- Claiming LeetCode = real-world engineering equivalence

**WHAT INTERVIEWER EXPECTS:**
Self-awareness > fake confidence. A candidate who knows their strengths AND weaknesses concretely, who has built something real, who can take a punch without crumbling.

---

# ═══════════════════════════════════════
# SECTION 2 — PROJECT DEEP DIVE: TRACKIFY
# ═══════════════════════════════════════

---

## Q2.1 — Describe Trackify's full architecture from data input to chart output.

**IDEAL ANSWER:**
> "Trackify is a client-side SPA built with React + TypeScript, bundled with Vite.
>
> **Data layer:** Structured JSON data representing student records — each record has fields like `taskName`, `hoursStudied`, `dsaTopicCompleted`, `placementStatus`, `date`. This comes from a local JSON file (no backend currently).
>
> **State layer:** A central React context holds the raw data array and filter state (selected date range, student name). Child components subscribe to this context.
>
> **Processing layer:** Pure TypeScript utility functions take raw records and produce aggregated summaries — weekly study averages, DSA completion percentages, streak calculations. These are `useMemo`-wrapped to avoid recomputation on every render.
>
> **Visualization layer:** Each chart section (StudyStreakChart, DSAProgressChart, TaskCompletionChart) receives processed data as props and renders via Chart.js inside a canvas element.
>
> **Layout layer:** Tailwind CSS for responsive grid layout — 2-column on desktop, single column on mobile."

---

**INTERVIEWER CROSS-QUESTION 1:** You said you use a React Context. Why Context and not Redux? What does Context not give you that Redux does?

**IDEAL ANSWER:**
> "I chose Context because Trackify is a small app — one page, one user, relatively simple state shape. Context + useReducer covers that without introducing Redux's boilerplate (actions, reducers, store, selectors, middleware setup).
>
> What Redux gives you that Context doesn't:
> 1. **DevTools** — Redux DevTools lets you time-travel through state changes. Context has no equivalent.
> 2. **Middleware** — Redux Thunk or Redux Saga handle async flows elegantly. Context requires manual async handling.
> 3. **Performance** — Context re-renders ALL consumers when ANY value changes. Redux uses selectors to subscribe components to only the slice they need. At scale, Context causes unnecessary re-renders.
> 4. **Predictability** — Redux enforces a strict unidirectional data flow. Context is more flexible, which means more ways to misuse it.
>
> For Trackify's scope, Context was correct. If Trackify grew to multi-page, multi-user with complex async flows, I'd introduce Redux Toolkit."

---

**INTERVIEWER CROSS-QUESTION 2:** You said utility functions are `useMemo`-wrapped. Show me exactly what that looks like in code and explain what happens WITHOUT the useMemo.

**IDEAL ANSWER:**
```typescript
// WITHOUT useMemo — this runs every render, even if data/dateRange didn't change
const weeklyAverages = calculateWeeklyAverages(data, dateRange);

// WITH useMemo — only recalculates when data or dateRange reference changes
const weeklyAverages = useMemo(() => {
  return calculateWeeklyAverages(data, dateRange);
}, [data, dateRange]);

// The calculateWeeklyAverages function:
function calculateWeeklyAverages(
  records: StudentRecord[], 
  range: DateRange
): WeeklyAverage[] {
  const filtered = records.filter(r => 
    r.date >= range.start && r.date <= range.end
  );
  
  const grouped: Record<string, number[]> = {};
  
  for (const record of filtered) {
    const weekKey = getWeekKey(record.date); // e.g., "2024-W42"
    if (!grouped[weekKey]) grouped[weekKey] = [];
    grouped[weekKey].push(record.hoursStudied);
  }
  
  return Object.entries(grouped).map(([week, hours]) => ({
    week,
    average: hours.reduce((a, b) => a + b, 0) / hours.length
  }));
}
```
> "Without useMemo: on every parent state change (even unrelated ones, like a modal opening), this function re-runs. For 1000 records, it's a non-trivial computation. With useMemo, it only re-runs when `data` or `dateRange` actually changes."

---

**INTERVIEWER CROSS-QUESTION 3:** You said TypeScript. Show me a real TypeScript interface you used in Trackify and explain why you chose TypeScript over JavaScript.

**IDEAL ANSWER:**
```typescript
// Types defined for Trackify data model
interface StudentRecord {
  id: string;
  studentName: string;
  date: string;            // ISO 8601: "2024-10-15"
  hoursStudied: number;
  dsaTopicsCompleted: string[];
  tasksCompleted: number;
  totalTasks: number;
  placementStatus: 'not_started' | 'in_progress' | 'placed' | 'rejected';
}

interface DateRange {
  start: string;
  end: string;
}

interface WeeklyAverage {
  week: string;            // "2024-W42"
  average: number;
  recordCount: number;
}

// Component props type
interface StudyStreakChartProps {
  data: WeeklyAverage[];
  isLoading: boolean;
  onWeekSelect: (week: string) => void;
}
```
> "Why TypeScript: When I was refactoring the chart components, TypeScript caught three bugs at compile time that would have been silent runtime failures in JavaScript — I was passing `hoursStudied` as a string from JSON (since JSON.parse doesn't know types), and my calculation was doing string concatenation instead of addition. TypeScript flagged `number + string` immediately. That alone justified it."

---

**INTERVIEWER CROSS-QUESTION 4:** Vite vs Create React App — what's the actual difference? Be specific, not marketing.

**IDEAL ANSWER:**
> "**CRA (Create React App):**
> - Uses Webpack under the hood
> - Cold start: 15-30 seconds for medium projects (Webpack bundles EVERYTHING upfront)
> - HMR (Hot Module Replacement): slow on large projects
> - Opinionated, hard to customize without ejecting
> - Ejecting exposes 1000+ lines of config you now own forever
>
> **Vite:**
> - Uses ES Modules natively in development — browser loads modules on demand
> - Cold start: ~300ms regardless of project size (no upfront bundling)
> - HMR: near-instant because only the changed module is reloaded
> - Configuration via `vite.config.ts` — clean and simple
> - Uses Rollup for production builds (optimized)
>
> For Trackify: Vite cold start is ~400ms vs what would've been ~20s with CRA. During development, this matters — I'm not waiting 20s every time I make a change."

---

**INTERVIEWER CROSS-QUESTION 5:** Your live URL is trackify.wasmer.app. What is Wasmer? Why not Vercel or Netlify?

**IDEAL ANSWER:**
> "Wasmer is a WebAssembly runtime platform that also offers static site hosting. I initially deployed there while experimenting with their platform.
>
> Honest assessment: Vercel would have been the better choice for a React app. Vercel gives you:
> - Automatic preview deployments on every PR
> - Edge CDN globally
> - Zero-config for Vite projects
> - Analytics and performance monitoring
>
> I've since used Vercel for CodeFusion (`codefusion-collaborative-editor.vercel.app`). If I were redoing Trackify today, I'd deploy on Vercel. The Wasmer choice was exploratory — trying a new platform — which I'd note as a learning, not a strong architectural decision."

---

## Q2.2 — Deep: What was the most technically challenging part of building Trackify?

**IDEAL ANSWER:**
> "The hardest part was **Chart.js lifecycle management with React's rendering cycle**. They're two different systems that don't natively understand each other.
>
> The specific bug: I had a date-range filter. When a user changed the filter, React re-rendered the chart component. Chart.js, however, stores its instance on a canvas DOM element. If I created a new Chart.js instance on a canvas that already had one, Chart.js threw: `Error: Canvas is already in use. Chart with ID 0 must be destroyed before the canvas with ID "" can be reused.`
>
> My initial fix (wrong): I tried calling `chart.destroy()` inside the render function. But render in React is supposed to be a pure function with no side effects — this caused infinite loops.
>
> **Correct fix:**
```typescript
const chartRef = useRef<HTMLCanvasElement>(null);
const chartInstanceRef = useRef<Chart | null>(null);

useEffect(() => {
  if (!chartRef.current) return;
  
  // Destroy existing instance before creating new one
  if (chartInstanceRef.current) {
    chartInstanceRef.current.destroy();
  }
  
  // Create new Chart instance
  chartInstanceRef.current = new Chart(chartRef.current, {
    type: 'line',
    data: chartData,
    options: chartOptions,
  });
  
  // Cleanup on unmount
  return () => {
    chartInstanceRef.current?.destroy();
  };
}, [chartData]); // Re-run when data changes

return <canvas ref={chartRef} />;
```
> "Key insight: `useRef` for the Chart instance because refs persist across renders without triggering re-renders. The `useEffect` cleanup function handles both the filter-change case (dependency array) and the unmount case (return function)."

---

**INTERVIEWER CROSS-QUESTION:** Why not just use Recharts instead of fighting Chart.js lifecycle issues?

**IDEAL ANSWER:**
> "That's exactly what I'd do if starting today. Recharts is built as React components — it handles its own mounting and unmounting natively. No canvas lifecycle issues. No refs needed.
>
> Why I used Chart.js: I started Trackify when I was more comfortable with vanilla Chart.js from a prior tutorial. The migration cost mid-project was higher than fixing the bug.
>
> Recharts tradeoffs: Recharts renders SVG instead of Canvas. SVG is better for interactivity (hover states, accessibility) but worse for performance with very large datasets (thousands of points). Chart.js canvas is faster for data-heavy visualizations.
>
> For Trackify's dataset size (~hundreds of records), Recharts would've been the right call. Lesson learned."

---

## Q2.3 — Scalability: Design Trackify for 50,000 students at a university.

**IDEAL ANSWER:**
> "This requires a complete architectural shift. Here's my design:
>
> **Database: PostgreSQL**
```sql
-- Students table
CREATE TABLE students (
  student_id UUID PRIMARY KEY,
  name VARCHAR(100),
  enrollment_no VARCHAR(20) UNIQUE,
  department VARCHAR(50),
  batch_year INT
);

-- Daily logs (partitioned by date for performance)
CREATE TABLE daily_logs (
  log_id UUID PRIMARY KEY,
  student_id UUID REFERENCES students(student_id),
  log_date DATE NOT NULL,
  hours_studied DECIMAL(4,2),
  dsa_topics_completed TEXT[],
  tasks_completed INT,
  total_tasks INT
) PARTITION BY RANGE (log_date);

-- Create monthly partitions
CREATE TABLE daily_logs_2024_10 
  PARTITION OF daily_logs 
  FOR VALUES FROM ('2024-10-01') TO ('2024-11-01');

-- Indexes for common query patterns
CREATE INDEX idx_logs_student_date ON daily_logs(student_id, log_date);
CREATE INDEX idx_logs_date ON daily_logs(log_date);
```
>
> **Caching layer: Redis**
> - Cache aggregated weekly/monthly summaries per student (TTL: 1 hour)
> - Cache leaderboard data (TTL: 15 minutes)
> - Pattern: `student:{id}:weekly:2024-W42` → JSON summary
>
> **API layer: Node.js + Express** (or Go for better performance)
> - REST endpoints: `GET /api/students/:id/analytics?range=weekly`
> - Check Redis first → if miss, query Postgres → store in Redis → return
>
> **Background jobs: Bull Queue**
> - Nightly job computes and pre-caches analytics for all 50k students at 2 AM
> - Morning dashboards load from cache → near-zero DB load
>
> **Frontend: No change needed** — just swap JSON file reads for API calls
>
> **What breaks first at 50k users:**
> 1. Single Postgres instance on complex queries → read replicas
> 2. Redis running hot on leaderboard queries → dedicated Redis cluster
> 3. Node.js single instance → PM2 cluster mode + Nginx load balancer"

---

# ═══════════════════════════════════════
# SECTION 3 — PROJECT DEEP DIVE: CODEFUSION
# ═══════════════════════════════════════

---

## Q3.1 — Explain Socket.io rooms. How are they different from just broadcasting to everyone?

**IDEAL ANSWER:**
> "Socket.io has three levels of broadcasting:
>
> 1. **Global broadcast** — `io.emit('event', data)` — sends to ALL connected sockets, every user on the entire server. In CodeFusion, this would mean User A's keystrokes go to every user on every room. Completely wrong.
>
> 2. **Room broadcast** — `io.to('room-id').emit('event', data)` — sends only to sockets in that specific room. This is what CodeFusion uses.
>
> 3. **Exclusive broadcast** — `socket.to('room-id').emit('event', data)` — sends to all sockets in the room EXCEPT the sender. This is what I use for code-change events — no point sending your own keystrokes back to yourself.
>
> **How rooms work internally:**
> Socket.io maintains a Map of `{roomId → Set<socketId>}`. When you call `socket.join('room-abc')`, it adds your socket ID to that Set. When you broadcast to the room, it iterates the Set and delivers to each socket. Rooms are purely in-memory on the server — no persistence, which is why crash = state loss."

---

**INTERVIEWER CROSS-QUESTION 1:** How do you prevent two users from joining a room that doesn't exist? Where does room creation logic live?

**IDEAL ANSWER:**
```javascript
// Server-side room management
const activeRooms = new Map(); // roomId → { createdBy, language, createdAt }

io.on('connection', (socket) => {
  
  // Create room
  socket.on('create-room', ({ language }, callback) => {
    const roomId = generateUUID();
    activeRooms.set(roomId, {
      createdBy: socket.id,
      language: language || 'javascript',
      createdAt: Date.now(),
      code: '// Start coding...'
    });
    socket.join(roomId);
    callback({ success: true, roomId });
  });

  // Join existing room
  socket.on('join-room', ({ roomId }, callback) => {
    if (!activeRooms.has(roomId)) {
      callback({ success: false, error: 'Room not found' });
      return;
    }
    
    const room = activeRooms.get(roomId);
    socket.join(roomId);
    
    // Send current room state to the joining user
    callback({ 
      success: true, 
      code: room.code, 
      language: room.language 
    });
    
    // Notify others
    socket.to(roomId).emit('user-joined', { socketId: socket.id });
  });

  // Cleanup on disconnect
  socket.on('disconnect', () => {
    // Remove empty rooms after last user leaves
    for (const [roomId, room] of activeRooms.entries()) {
      const socketsInRoom = io.sockets.adapter.rooms.get(roomId);
      if (!socketsInRoom || socketsInRoom.size === 0) {
        activeRooms.delete(roomId);
      }
    }
  });
});
```

---

**INTERVIEWER CROSS-QUESTION 2:** The server crashes. All room state is gone. A user refreshes. What do they see? How do you fix it?

**IDEAL ANSWER:**
> "**Current behavior:** User sees an empty editor. 30 minutes of collaborative code — gone. This is a critical data loss bug.
>
> **Fix — Persistence with Redis:**
```javascript
const redis = require('redis');
const client = redis.createClient();

// On every code change — DEBOUNCED to avoid overwhelming Redis
const saveToRedis = debounce(async (roomId, code) => {
  await client.setEx(
    `room:${roomId}:code`,    // key
    86400,                     // TTL: 24 hours
    code                       // value
  );
}, 500); // Save at most once per 500ms per room

socket.on('code-change', async ({ roomId, code }) => {
  // Update in-memory state
  if (activeRooms.has(roomId)) {
    activeRooms.get(roomId).code = code;
  }
  
  // Persist to Redis (debounced)
  saveToRedis(roomId, code);
  
  // Broadcast to room
  socket.to(roomId).emit('code-change', { code });
});

// On join-room: check Redis if not in memory
socket.on('join-room', async ({ roomId }, callback) => {
  let room = activeRooms.get(roomId);
  
  if (!room) {
    // Server restarted — try to restore from Redis
    const savedCode = await client.get(`room:${roomId}:code`);
    if (!savedCode) {
      callback({ success: false, error: 'Room expired or not found' });
      return;
    }
    // Restore room state
    room = { code: savedCode, language: 'javascript' };
    activeRooms.set(roomId, room);
  }
  
  socket.join(roomId);
  callback({ success: true, code: room.code });
});
```
> "The debounce is critical — without it, a fast typist triggers a Redis write on every keystroke (10+ writes/second). With 500ms debounce, at most 2 writes/second per room."

---

**INTERVIEWER CROSS-QUESTION 3:** Two users type simultaneously. Walk me through the EXACT sequence of events and tell me precisely what goes wrong.

**IDEAL ANSWER:**
> "Timeline (milliseconds):
```
t=0:    User A types 'h', sends code-change event: "hello" → "heloh"  [A's local state]
t=0:    User B types 'x', sends code-change event: "hello" → "hellox" [B's local state]
t=5ms:  Server receives A's event first: broadcasts "heloh" to B
t=6ms:  Server receives B's event: broadcasts "hellox" to A
t=10ms: A's editor shows "hellox" (B's version overwrote A's)
t=10ms: B's editor shows "heloh"  (A's version overwrote B's)
Result: A and B see DIFFERENT text. State diverged. Neither sees "heloхh".
```
>
> This is called the **Lost Update Problem** — concurrent writes with no conflict resolution.
>
> **The real fix — Operational Transformation (OT):**
> Each operation is tagged with a revision number. The server holds the canonical state at revision N. When it receives operations at revision N from two clients simultaneously, it transforms one against the other before applying both.
>
> ```
> A's op: INSERT 'h' at position 4, revision 5
> B's op: INSERT 'x' at position 5, revision 5
> 
> Server transforms B's op against A's:
>   A's insert at position 4 shifts B's position by 1
>   B's op becomes: INSERT 'x' at position 6, revision 6
>
> Final result: "helloxh" — consistent on both clients
> ```
>
> **Library to use:** Yjs (CRDT-based, used by platforms like Gitpod and Codesandbox) or ShareDB (OT-based, used by Google Docs). Integrating Yjs with Monaco Editor is well-documented."

---

**INTERVIEWER CROSS-QUESTION 4:** Your Monaco Editor loads ~5MB. That's huge. How do you measure this and what do you do about it?

**IDEAL ANSWER:**
> "**Measuring:** Vite's build output shows chunk sizes. `vite build --report` generates a visual bundle analysis. Monaco is typically split into multiple chunks: the main editor, language workers, and syntax highlighting grammars.
>
> **Problems with 5MB:**
> - First load: user stares at blank screen for 2-4s on slow connections
> - Not cached initially: no benefit from browser cache on first visit
>
> **Solutions I implemented:**
```javascript
// 1. Lazy loading Monaco — only load when the editor page is visited
const Editor = lazy(() => import('./components/CodeEditor'));

// In the route:
<Suspense fallback={<LoadingSpinner />}>
  <Editor roomId={roomId} />
</Suspense>
```
>
> **Additional optimizations:**
```javascript
// 2. Only load languages the user needs — don't load ALL Monaco language workers
import { loader } from '@monaco-editor/react';
loader.config({
  paths: { vs: 'https://cdn.jsdelivr.net/npm/monaco-editor@0.44.0/min/vs' }
});
// Using CDN: browser caches Monaco across sites — if user visited VS Code Web, 
// Monaco is already cached.

// 3. Define only used languages to reduce grammar bundle
import { languages } from 'monaco-editor/esm/vs/editor/editor.api';
// Import only javascript, python, cpp — not all 50+ languages
```
>
> **Result:** Initial page load ~100KB (no Monaco). Monaco loads in background. Editor ready when user navigates to it. Perceived performance: near-instant."

---

## Q3.2 — System Design: Scale CodeFusion to 100,000 concurrent users.

**IDEAL ANSWER:**
> "Let's think about what 100,000 concurrent users means:
> - If avg room size = 3 users → ~33,000 active rooms
> - Each room generates ~5-10 WebSocket events/second → ~200,000 events/second total
>
> **Single Node.js instance handles ~10,000 WebSocket connections**. We're 10× over that.
>
> **Architecture:**
```
                    ┌─────────────────────────────────┐
                    │           Load Balancer          │
                    │    (Nginx with sticky sessions)  │
                    └──────────┬──────────┬───────────┘
                               │          │
                    ┌──────────▼──┐  ┌────▼──────────┐
                    │  Node.js    │  │   Node.js     │
                    │  Server 1   │  │   Server 2    │
                    │ (25k conns) │  │  (25k conns)  │
                    └──────┬──────┘  └──────┬────────┘
                           │                │
                    ┌──────▼────────────────▼────────┐
                    │          Redis Cluster          │
                    │  - Room state (code snapshots) │
                    │  - Pub/Sub adapter for Socket  │
                    │  - Session storage             │
                    └────────────────────────────────┘
                           │
                    ┌──────▼─────────┐
                    │   PostgreSQL   │
                    │  (permanent    │
                    │   storage)     │
                    └────────────────┘
```
>
> **Key decisions:**
>
> 1. **Sticky sessions (ip_hash in Nginx):** Socket.io rooms are in-memory per server. Users in the same room must connect to the same server instance. Nginx's ip_hash directive routes same IP to same server.
>
> 2. **Redis Pub/Sub Adapter:** When User A on Server 1 edits code, Server 2 needs to know (for User B in the same room). Socket.io's Redis adapter handles this — Server 1 publishes to Redis channel `room:abc`, Server 2 subscribed to that channel receives and broadcasts to B.
>
> 3. **Horizontal scaling:** Add servers as load increases. Each server: 2-core VM, 4GB RAM handles ~25,000 WebSocket connections comfortably.
>
> 4. **Rate limiting:** Throttle `code-change` events per socket to max 10/second using a token bucket algorithm. Prevents a single malicious user from flooding the system.
>
> 5. **Room TTL:** Rooms expire after 24 hours of inactivity. Redis TTL handles this automatically."

---

# ═══════════════════════════════════════
# SECTION 4 — OOP IN C++ (DEEP)
# ═══════════════════════════════════════

---

## Q4.1 — Explain the four pillars with actual C++ code, not definitions.

**IDEAL ANSWER:**
```cpp
#include <iostream>
#include <string>
#include <vector>
using namespace std;

// ═══ ENCAPSULATION ═══
// Data + methods bundled. Private data only accessible via public interface.
class UserSession {
private:
    string userId;           // Cannot be accessed directly
    int accessLevel;         // Cannot be modified directly
    vector<string> auditLog;

public:
    UserSession(string id, int level) : userId(id), accessLevel(level) {}
    
    bool canEdit() const {
        return accessLevel >= 2;  // Business logic encapsulated
    }
    
    void logAction(const string& action) {
        auditLog.push_back(action);  // Controlled modification
    }
    
    string getUserId() const { return userId; }  // Getter — read-only access
};

// ═══ ABSTRACTION ═══
// Hide implementation complexity. User calls simple interface.
class CodeEditor {
public:
    virtual void format() = 0;    // User just calls format() — doesn't care HOW
    virtual void lint() = 0;
};

class JavaScriptEditor : public CodeEditor {
public:
    void format() override {
        // Internally: runs Prettier with specific config, handles AST, etc.
        runPrettier();
        applyESLintFixes();
    }
    void lint() override { runESLint(); }
    
private:
    void runPrettier() { /* complex implementation */ }
    void runESLint() { /* complex implementation */ }
    void applyESLintFixes() { /* complex implementation */ }
};

// ═══ INHERITANCE ═══
// Reuse and extend base class behavior
class BaseEditor {
protected:
    string content;
    string language;
    
public:
    BaseEditor(string lang) : language(lang), content("") {}
    
    void setContent(const string& code) { content = code; }
    string getContent() const { return content; }
    
    virtual void highlight() {
        cout << "Basic highlighting for " << language << endl;
    }
};

class CollaborativeEditor : public BaseEditor {
private:
    string roomId;
    vector<string> collaborators;
    
public:
    CollaborativeEditor(string lang, string room) 
        : BaseEditor(lang), roomId(room) {}
    
    // Inherits setContent, getContent, highlight from BaseEditor
    // Adds collaboration-specific behavior:
    void broadcastChange(const string& code) {
        setContent(code);           // from BaseEditor
        // emit WebSocket event...
        cout << "Broadcasting to room: " << roomId << endl;
    }
    
    void addCollaborator(const string& userId) {
        collaborators.push_back(userId);
    }
};

// ═══ POLYMORPHISM ═══
// Same interface, different behavior at runtime
class Renderer {
public:
    virtual string render(const string& code) = 0;
    virtual ~Renderer() {}
};

class MarkdownRenderer : public Renderer {
public:
    string render(const string& code) override {
        return "# Markdown: " + code;  // Parse markdown
    }
};

class HTMLRenderer : public Renderer {
public:
    string render(const string& code) override {
        return "<div>" + code + "</div>";  // Parse HTML
    }
};

class CodeRenderer : public Renderer {
public:
    string render(const string& code) override {
        return "<pre><code>" + code + "</code></pre>";
    }
};

// Polymorphic usage — runtime decision based on object type
void renderContent(Renderer* r, const string& content) {
    cout << r->render(content) << endl;  // Calls correct version at runtime
}

int main() {
    Renderer* renderers[] = {
        new MarkdownRenderer(),
        new HTMLRenderer(), 
        new CodeRenderer()
    };
    
    for (auto r : renderers) {
        renderContent(r, "Hello World");  // Different output each time
        delete r;
    }
}
```

---

**INTERVIEWER CROSS-QUESTION 1:** What's the vtable? How does C++ know which `render()` to call at runtime?

**IDEAL ANSWER:**
> "When a class has virtual functions, the compiler creates a **vtable (virtual dispatch table)** — an array of function pointers, one entry per virtual function.
>
> Each object of a class with virtual functions has a hidden pointer called the **vptr** (virtual pointer) — it points to the class's vtable.
```
Memory layout of a CodeRenderer object:
┌─────────────┐
│   vptr      │ → points to CodeRenderer's vtable
├─────────────┤
│  (members)  │
└─────────────┘

CodeRenderer's vtable:
┌─────────────────────────────────┐
│ [0]: &CodeRenderer::render()    │
│ [1]: &CodeRenderer::~CodeRenderer() │
└─────────────────────────────────┘
```
> When you call `r->render(content)` through a base pointer:
> 1. Follow `r`'s vptr to get the vtable
> 2. Look up index 0 (render)
> 3. Call that function pointer
>
> This is called **dynamic dispatch** — the decision happens at runtime based on the actual object type, not the pointer type. Cost: one extra pointer dereference. That's why virtual function calls are slightly slower than non-virtual."

---

**INTERVIEWER CROSS-QUESTION 2:** When would you NOT use virtual functions?

**IDEAL ANSWER:**
> "Virtual functions have overhead: vptr storage per object + one extra indirection per call + prevents inlining by the compiler.
>
> Avoid virtual when:
> 1. **Performance-critical loops** — calling a virtual function 10M times in a tight loop is measurably slower than non-virtual. Use templates (compile-time polymorphism) instead via CRTP (Curiously Recurring Template Pattern).
> 2. **Simple classes not designed for inheritance** — if you never intend the class to be subclassed, don't add virtual overhead.
> 3. **Embedded/real-time systems** — some embedded systems have rules against virtual dispatch entirely.
>
> Alternative: **CRTP (compile-time polymorphism)**"
```cpp
template<typename Derived>
class Renderer {
public:
    string render(const string& code) {
        return static_cast<Derived*>(this)->doRender(code);
        // Resolved at compile time — zero runtime overhead
    }
};

class CodeRenderer : public Renderer<CodeRenderer> {
public:
    string doRender(const string& code) {
        return "<pre>" + code + "</pre>";
    }
};
```

---

**INTERVIEWER CROSS-QUESTION 3:** Explain copy constructor vs assignment operator. What's the Rule of Three/Five?

**IDEAL ANSWER:**
```cpp
class Buffer {
private:
    int* data;
    int size;

public:
    // Constructor
    Buffer(int n) : size(n) {
        data = new int[n];
    }
    
    // ═══ RULE OF THREE ═══
    // If you define any one of these, define all three:
    
    // 1. Destructor — release heap memory
    ~Buffer() {
        delete[] data;
    }
    
    // 2. Copy Constructor — deep copy (invoked on: Buffer b2 = b1; or pass-by-value)
    Buffer(const Buffer& other) : size(other.size) {
        data = new int[size];
        for (int i = 0; i < size; i++) data[i] = other.data[i];
        // WITHOUT this: both objects point to SAME memory → double-free crash on destructor
    }
    
    // 3. Copy Assignment Operator — deep copy (invoked on: b2 = b1; after both exist)
    Buffer& operator=(const Buffer& other) {
        if (this == &other) return *this;  // Self-assignment check!
        delete[] data;                     // Free existing memory
        size = other.size;
        data = new int[size];
        for (int i = 0; i < size; i++) data[i] = other.data[i];
        return *this;
    }
    
    // ═══ RULE OF FIVE (C++11) — adds move semantics ═══
    // 4. Move Constructor — steal resources (invoked on: Buffer b2 = std::move(b1);)
    Buffer(Buffer&& other) noexcept : data(other.data), size(other.size) {
        other.data = nullptr;  // Prevent double-free: original no longer owns data
        other.size = 0;
    }
    
    // 5. Move Assignment Operator
    Buffer& operator=(Buffer&& other) noexcept {
        if (this == &other) return *this;
        delete[] data;
        data = other.data;
        size = other.size;
        other.data = nullptr;
        return *this;
    }
};
```
> "Rule of Three: if you manage resources manually (heap memory, file handles, sockets), you must define destructor, copy constructor, and copy assignment. Otherwise, C++'s default shallow copy creates two objects pointing to the same memory — double-free crash when both destructors run.
>
> Rule of Five adds move constructor and move assignment for efficiency — instead of copying resources, we transfer ownership. Moving a large buffer is O(1); copying is O(n)."

---

**INTERVIEWER CROSS-QUESTION 4:** What's a smart pointer? When do you use unique_ptr vs shared_ptr?

**IDEAL ANSWER:**
```cpp
#include <memory>

// unique_ptr — SINGLE ownership. Non-copyable. Auto-deleted when out of scope.
unique_ptr<Buffer> buf1 = make_unique<Buffer>(1024);
// unique_ptr<Buffer> buf2 = buf1;  // ERROR — can't copy unique ownership
unique_ptr<Buffer> buf2 = move(buf1);  // Transfer ownership — buf1 is now null

// shared_ptr — SHARED ownership. Reference counted. Deleted when last owner dies.
shared_ptr<Buffer> shared1 = make_shared<Buffer>(1024);
shared_ptr<Buffer> shared2 = shared1;  // Both own the buffer. Ref count = 2.
// shared1 goes out of scope: ref count = 1
// shared2 goes out of scope: ref count = 0 → destructor called

// weak_ptr — NON-owning reference to a shared_ptr. Prevents circular references.
weak_ptr<Buffer> weak = shared1;  // Doesn't increase ref count
if (auto locked = weak.lock()) {  // Check if resource still alive
    // use locked (a shared_ptr)
}
```
> "**Use unique_ptr by default** — zero overhead, single ownership is the right model 90% of the time.
> **Use shared_ptr** when multiple owners genuinely need to share the resource lifetime — e.g., a DOM node referenced by both a parent and an event listener.
> **Never use raw `new/delete` in modern C++** — it's a memory leak waiting to happen."

---

# ═══════════════════════════════════════
# SECTION 5 — DBMS (DEEP)
# ═══════════════════════════════════════

---

## Q5.1 — Explain normalization. Why would you DE-normalize? Give real examples.

**IDEAL ANSWER:**
> "Normalization is the process of organizing a database to reduce redundancy and improve data integrity. There are multiple Normal Forms:
>
> **1NF (First Normal Form):**
> Each column must contain atomic values (no arrays, no comma-separated lists).
```sql
-- VIOLATES 1NF:
students | id | name | courses
         | 1  | Sonam | 'DSA, React, SQL'  ← Not atomic

-- 1NF compliant:
student_courses | student_id | course_name
                | 1          | DSA
                | 1          | React
                | 1          | SQL
```
>
> **2NF (Second Normal Form):**
> Must be in 1NF + no partial dependencies (every non-key column must depend on the WHOLE primary key, not just part of it).
```sql
-- VIOLATES 2NF (composite key: student_id + course_id):
enrollment | student_id | course_id | student_name | grade
-- student_name depends only on student_id, not on (student_id, course_id)

-- 2NF compliant: split into students table + enrollments table
```
>
> **3NF (Third Normal Form):**
> Must be in 2NF + no transitive dependencies.
```sql
-- VIOLATES 3NF:
students | student_id | dept_id | dept_name
-- dept_name depends on dept_id, which depends on student_id
-- This is a transitive dependency: student_id → dept_id → dept_name

-- 3NF compliant:
students    | student_id | dept_id
departments | dept_id    | dept_name
```
>
> **When to DENORMALIZE:**
> Normalization means joins. Joins have performance cost. At scale, you sometimes denormalize deliberately:
>
> Example: Trackify analytics. Every dashboard load queries daily_logs joining students. With 50,000 students × 365 days = 18.25M rows, the join is expensive.
> 
> Denormalized approach: Add `student_name` directly to `daily_logs`. Yes, it's redundant. But the dashboard query needs no join — just `SELECT * FROM daily_logs WHERE student_id = ? AND date > ?`. 10× faster query.
>
> Tradeoff: If a student changes their name, you update TWO places. That's the data integrity cost of denormalization. Acceptable for read-heavy analytics systems."

---

**INTERVIEWER CROSS-QUESTION 1:** What is a transaction? Implement one in SQL. What's the difference between COMMIT and ROLLBACK?

**IDEAL ANSWER:**
```sql
-- Scenario: Transfer 500 study-coins between two students
-- This MUST be atomic — can't debit without crediting

BEGIN TRANSACTION;

    -- Debit student 1
    UPDATE student_wallet 
    SET coins = coins - 500 
    WHERE student_id = 'student-1';
    
    -- Check if debit succeeded (balance not negative)
    -- In application code, check rows affected and balance
    
    -- Credit student 2  
    UPDATE student_wallet 
    SET coins = coins + 500 
    WHERE student_id = 'student-2';

COMMIT;  -- Make both changes permanent

-- If anything fails between BEGIN and COMMIT:
ROLLBACK;  -- Undo ALL changes since BEGIN — as if nothing happened
```
>
> "COMMIT: Writes the transaction to disk. Changes become permanent and visible to other sessions.
> ROLLBACK: Undoes all operations in the current transaction. Database returns to the state before BEGIN.
>
> SAVEPOINT: A checkpoint within a transaction — you can rollback to a SAVEPOINT without rolling back the entire transaction."
```sql
BEGIN;
    UPDATE ...;
    SAVEPOINT after_debit;
    
    UPDATE ...;  -- This fails
    
    ROLLBACK TO SAVEPOINT after_debit;  -- Undo only the second update
    -- First update is still pending
COMMIT;
```

---

**INTERVIEWER CROSS-QUESTION 2:** Explain isolation levels. What's a dirty read, phantom read, and non-repeatable read?

**IDEAL ANSWER:**
> "SQL defines 4 isolation levels, trading consistency for performance:
>
> **READ UNCOMMITTED (lowest):**
> Transaction A can read data that Transaction B has modified but NOT yet committed.
> Problem: **Dirty Read** — if B rolls back, A read invalid data.
> Example: A reads a balance that B is currently modifying. B then rollbacks. A made a decision based on a value that never officially existed.
>
> **READ COMMITTED:**
> A can only read data that B has committed. Fixes dirty reads.
> Problem: **Non-Repeatable Read** — A reads a row, B updates and commits, A reads same row again → different value.
>
> **REPEATABLE READ:**
> Once A reads a row, it sees the same data for the rest of the transaction. Fixes non-repeatable reads.
> Problem: **Phantom Read** — A queries 'students WHERE score > 90', gets 5 rows. B inserts a new student with score 95 and commits. A re-runs the same query → 6 rows. 'Ghost' appeared.
>
> **SERIALIZABLE (highest):**
> Transactions execute as if they were serial — no concurrency issues. Fixes phantoms.
> Cost: Highest locking overhead, lowest throughput.
>
> PostgreSQL default: READ COMMITTED. MySQL InnoDB default: REPEATABLE READ."

---

**INTERVIEWER CROSS-QUESTION 3:** What's a deadlock? Give me a CodeFusion-specific scenario and how you prevent it.

**IDEAL ANSWER:**
> "**Deadlock:** Transaction A holds lock on resource X and waits for lock on Y. Transaction B holds lock on Y and waits for lock on X. Both wait forever — circular dependency.
>
> **CodeFusion scenario:**
```
Transaction A (User saves code to room A and wants to fork into room B):
  LOCK room A's snapshot record
  ... wants to LOCK room B's snapshot record

Transaction B (User in room B is doing the same to room A):
  LOCK room B's snapshot record  
  ... wants to LOCK room A's snapshot record

Result: DEADLOCK
```
>
> **Prevention strategies:**
>
> 1. **Consistent lock ordering:** Always acquire locks in the same order. Always lock lower room_id first. Both transactions would lock room A first — second transaction waits instead of deadlocking.
>
> 2. **Lock timeout:** `SET lock_timeout = '3s'`. If A waits more than 3 seconds, it gives up, rolls back, and retries. Not ideal but prevents indefinite hang.
>
> 3. **Optimistic locking:** Don't lock at all during the transaction. Before committing, check if the data was modified by someone else (using a version number/timestamp). If yes, retry.
```sql
-- Optimistic locking with version number
ALTER TABLE code_snapshots ADD COLUMN version INT DEFAULT 0;

-- Read with version
SELECT code, version FROM code_snapshots WHERE room_id = ? 
-- Returns: code='...', version=5

-- Update only if version matches (atomic check-and-set)
UPDATE code_snapshots 
SET code = ?, version = version + 1 
WHERE room_id = ? AND version = 5;
-- If another transaction already updated (version=6), this updates 0 rows
-- Application detects 0 rows → retry with fresh read
```"

---

# ═══════════════════════════════════════
# SECTION 6 — SQL DEEP (Advanced)
# ═══════════════════════════════════════

---

## Q6.1 — Write complex SQL for Trackify analytics

**SCENARIO:** Find students who have studied for MORE than the average hours studied in their department, along with their department rank.

**IDEAL ANSWER:**
```sql
WITH dept_avg AS (
  -- Step 1: Calculate average hours per department
  SELECT 
    s.department,
    AVG(dl.hours_studied) AS avg_hours
  FROM students s
  JOIN daily_logs dl ON s.student_id = dl.student_id
  WHERE dl.log_date >= CURRENT_DATE - INTERVAL '30 days'
  GROUP BY s.department
),

student_totals AS (
  -- Step 2: Calculate total hours per student in last 30 days
  SELECT 
    s.student_id,
    s.name,
    s.department,
    SUM(dl.hours_studied) AS total_hours,
    RANK() OVER (
      PARTITION BY s.department 
      ORDER BY SUM(dl.hours_studied) DESC
    ) AS dept_rank
  FROM students s
  JOIN daily_logs dl ON s.student_id = dl.student_id
  WHERE dl.log_date >= CURRENT_DATE - INTERVAL '30 days'
  GROUP BY s.student_id, s.name, s.department
)

-- Step 3: Join and filter students above their dept average
SELECT 
  st.student_id,
  st.name,
  st.department,
  st.total_hours,
  st.dept_rank,
  da.avg_hours AS department_avg,
  ROUND(st.total_hours - da.avg_hours, 2) AS hours_above_avg
FROM student_totals st
JOIN dept_avg da ON st.department = da.department
WHERE st.total_hours > da.avg_hours
ORDER BY st.department, st.dept_rank;
```

---

**INTERVIEWER CROSS-QUESTION 1:** What is a Window Function? Explain `RANK()`, `DENSE_RANK()`, and `ROW_NUMBER()`. How do they differ?

**IDEAL ANSWER:**
```sql
-- Sample data: students with scores
-- Alice=90, Bob=85, Charlie=85, David=80

SELECT 
  name, 
  score,
  ROW_NUMBER() OVER (ORDER BY score DESC) AS row_num,
  RANK()       OVER (ORDER BY score DESC) AS rnk,
  DENSE_RANK() OVER (ORDER BY score DESC) AS dense_rnk
FROM students;

-- Results:
-- name    | score | row_num | rnk | dense_rnk
-- Alice   | 90    | 1       | 1   | 1
-- Bob     | 85    | 2       | 2   | 2      ← Bob and Charlie tied
-- Charlie | 85    | 3       | 2   | 2      ← same rank
-- David   | 80    | 4       | 4   | 3      ← RANK skips 3, DENSE_RANK doesn't
```
>
> "**ROW_NUMBER():** Assigns unique sequential integers. Ties get different numbers (arbitrary order). Use when you need exactly one row at each position.
>
> **RANK():** Ties get the same rank. Next rank SKIPS (2,2,4). Like Olympic medals — two silvers means no bronze.
>
> **DENSE_RANK():** Ties get the same rank. Next rank does NOT skip (2,2,3). Use when you want true ranking without gaps."

---

**INTERVIEWER CROSS-QUESTION 2:** What's the difference between a subquery and a CTE (Common Table Expression)? When would you prefer one over the other?

**IDEAL ANSWER:**
```sql
-- ═══ SUBQUERY ═══
SELECT student_id, name
FROM students
WHERE student_id IN (
  SELECT DISTINCT student_id 
  FROM daily_logs 
  WHERE hours_studied > 8
);

-- ═══ CTE (Common Table Expression) ═══
WITH heavy_studiers AS (
  SELECT DISTINCT student_id 
  FROM daily_logs 
  WHERE hours_studied > 8
)
SELECT s.student_id, s.name
FROM students s
JOIN heavy_studiers hs ON s.student_id = hs.student_id;
```
>
> "**When to use CTEs:**
> 1. The same subquery is referenced multiple times — CTE is computed once (in most DBs)
> 2. Readability — CTEs are named and read top-to-bottom like code
> 3. Recursive queries — only CTEs support `WITH RECURSIVE`
>
> **When to use subqueries:**
> - Simple, one-off filter: subquery is more concise
> - Correlated subqueries (reference outer query's row): CTEs can't be correlated
>
> **Performance:** In PostgreSQL, CTEs are 'optimization fences' by default — the planner can't push predicates into them. In PostgreSQL 12+, use `WITH ... AS NOT MATERIALIZED` to let the planner optimize through. Subqueries don't have this limitation."

---

**INTERVIEWER CROSS-QUESTION 3:** Write a recursive SQL query to find all students in a mentor chain (mentor → mentee → mentee's mentee).

**IDEAL ANSWER:**
```sql
-- Schema: students with self-referential mentor_id
-- students: student_id | name | mentor_id (NULL if no mentor)

WITH RECURSIVE mentor_chain AS (
  -- Base case: start with the root mentor (Sonam, mentor_id = NULL)
  SELECT 
    student_id, 
    name, 
    mentor_id, 
    0 AS depth,
    name::TEXT AS chain_path
  FROM students
  WHERE student_id = 'sonam-id'  -- Starting point
  
  UNION ALL
  
  -- Recursive case: find all mentees of current level
  SELECT 
    s.student_id,
    s.name,
    s.mentor_id,
    mc.depth + 1,
    mc.chain_path || ' → ' || s.name
  FROM students s
  JOIN mentor_chain mc ON s.mentor_id = mc.student_id
  WHERE mc.depth < 10  -- Prevent infinite loops (safety guard)
)

SELECT student_id, name, depth, chain_path
FROM mentor_chain
ORDER BY depth, name;

-- Output:
-- Sonam (depth 0): Sonam
-- Alice  (depth 1): Sonam → Alice
-- Bob    (depth 1): Sonam → Bob
-- Carol  (depth 2): Sonam → Alice → Carol
```

---

**COMMON SQL MISTAKES:**
- Using `WHERE` with aggregate functions instead of `HAVING`
- Forgetting `NOT IN` returns empty set when subquery contains NULLs
- Not understanding that CTEs in PostgreSQL are optimization fences
- Confusing `RANK` vs `DENSE_RANK` when gaps matter
- Not using indexes on JOIN columns — makes JOIN O(n×m) instead of O(n+m)
- Selecting `SELECT *` in production queries — loads unnecessary columns
- Forgetting that `NULL != NULL` in SQL (use `IS NULL`, not `= NULL`)

**WHAT INTERVIEWER EXPECTS:**
You can write more than basic SELECT. You know WHY to choose one approach over another. You know the edge cases (NULL in NOT IN). You've thought about performance.

---

*[Continued in Part 2: DSA + Web Development + Git + Behavioral + HR + Pressure + Rapid Fire]*
