# MiniRAFT — Project Context

## What This Is
A distributed real-time collaborative drawing board (whiteboard) with Mini-RAFT consensus. University cloud computing project (team of 4).

## Architecture
4 Docker services on a shared bridge network (`raft-net`):
- **3 Replicas** (`replica1`, `replica2`, `replica3`) — identical Node.js/Express code differentiated by env vars (`REPLICA_ID`, `PORT`, `PEERS`). Implement simplified RAFT: leader election, log replication, heartbeats, catch-up sync.
- **1 Gateway** — WebSocket server (port 4000) accepting browser connections. Forwards strokes to the current RAFT leader via HTTP, broadcasts committed strokes to all clients.
- **Frontend** — Vanilla HTML5 Canvas served as static files by the Gateway.

## Data Flow
```
Browser → WebSocket → Gateway → POST /submit-stroke → Leader
Leader → AppendEntries → Followers (majority ack = commit)
Leader → committed stroke → Gateway → WebSocket broadcast → all Browsers
```

## Code Layout
- `replica/` — Single shared codebase for all 3 replicas (symlinked as `replica1/`, `replica2/`, `replica3/`)
  - `src/raft/state.js` — RaftNode class: term, votedFor, log[], commitIndex, role, timers
  - `src/raft/election.js` — Election timer (500-800ms random), startElection(), vote counting
  - `src/raft/heartbeat.js` — Leader heartbeat sender (150ms interval), follower receiver
  - `src/raft/replication.js` — AppendEntries send/receive, majority tracking, commit logic
  - `src/raft/sync.js` — Catch-up: /sync-log for restarted nodes
  - `src/routes/` — Express route handlers for each RPC endpoint
  - `src/utils/config.js` — Env var parsing (REPLICA_ID, PORT, PEERS)
  - `src/utils/logger.js` — Structured logging with replica ID prefix
- `gateway/src/` — leaderTracker.js (polls /status), wsManager.js (client tracking), forwarder.js (stroke routing)
- `frontend/` — index.html + js/canvas.js, js/websocket.js, js/app.js

## RAFT Protocol Parameters
- Election timeout: random 500-800ms
- Heartbeat interval: 150ms
- Majority quorum: 2 out of 3
- States: Follower → Candidate → Leader

## RPC Endpoints (Replica)
- `POST /request-vote` — `{ term, candidateId, lastLogIndex, lastLogTerm }` → `{ term, voteGranted }`
- `POST /append-entries` — `{ term, leaderId, prevLogIndex, prevLogTerm, entries[], leaderCommitIndex }` → `{ term, success, matchIndex }`
- `POST /heartbeat` — `{ term, leaderId }` → `{ term, success }`
- `POST /sync-log` — `{ term, leaderId, entries[], leaderCommitIndex }` → `{ term, success }`
- `POST /submit-stroke` — `{ stroke }` → `{ success, commitIndex }` (leader only)
- `GET /status` — `{ replicaId, role, term, leaderId, logLength, commitIndex }`

## WebSocket Messages (Gateway ↔ Client)
- Client → Gateway: `{ type: "stroke", stroke: { id, points, color, width } }`
- Gateway → Client: `{ type: "stroke_committed", stroke: {...} }`
- Gateway → Client: `{ type: "full_sync", strokes: [...] }`

## Catch-Up Protocol
1. Restarted node starts as follower with empty log
2. Leader's AppendEntries fails (prevLogIndex mismatch)
3. Leader sends full log via /sync-log
4. Follower appends all entries, updates commitIndex, participates normally

## Docker
- `docker-compose.yml` defines all 4 services + `raft-net` bridge network
- Replicas bind-mount `replica/src/` for nodemon hot-reload
- Health checks on `/status` endpoint
- Gateway depends on all 3 replicas being healthy

## Tech Stack
- Node.js 20, Express, axios, ws, uuid
- Docker + docker-compose + nodemon
- Vanilla HTML5 Canvas (no framework)

## Key Safety Rules
- Committed entries must never be overwritten
- Higher term always wins (stale leaders step down)
- Split votes retry with new random timeout
- Gateway queues strokes briefly during election transitions
- Strokes have UUIDs for deduplication

## Running
```bash
docker compose up --build        # Full cluster
# Gateway at http://localhost:4000, replicas at :3001, :3002, :3003
```

## Conventions
- All inter-replica communication is HTTP POST (not WebSocket)
- The Gateway is the only service with WebSocket connections to browsers
- Logging should include replica ID, term, role for every RAFT event
- No external databases — stroke log is in-memory (restarted nodes catch up from leader)
