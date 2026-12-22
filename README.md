# MiniRAFT — Distributed Real-Time Drawing Board

A fault-tolerant collaborative whiteboard powered by a simplified RAFT consensus protocol. Multiple users draw on a shared canvas in real time, while a cluster of 3 replicas maintains a consistent stroke log through leader election, log replication, and automatic failover — all with zero downtime.

## Architecture

```
Browser(s) <--WebSocket--> Gateway <--HTTP--> Leader Replica
                                                  |
                                          AppendEntries (HTTP)
                                           /           \
                                     Follower1       Follower2
```

- **Gateway** — WebSocket server that accepts browser connections, forwards strokes to the current leader, and broadcasts committed strokes to all clients
- **3 Replicas** — Identical Node.js services implementing Mini-RAFT consensus (leader election, log replication, heartbeats, catch-up sync)
- **Frontend** — HTML5 Canvas drawing app with real-time WebSocket sync

## Tech Stack

- **Backend**: Node.js, Express, axios
- **WebSockets**: `ws` library
- **Frontend**: Vanilla HTML5 Canvas + JavaScript
- **Containerization**: Docker, docker-compose, nodemon (hot-reload)

## Project Structure

```
MiniRAFT/
├── docker-compose.yml          # Orchestrates all 4 services
├── replica/                    # Shared codebase for all replicas
│   ├── Dockerfile
│   ├── package.json
│   └── src/
│       ├── index.js            # Express server entry point
│       ├── raft/
│       │   ├── state.js        # RAFT state machine (term, log, role)
│       │   ├── election.js     # Leader election & voting
│       │   ├── heartbeat.js    # Heartbeat sender/receiver
│       │   ├── replication.js  # Log replication & commit logic
│       │   └── sync.js         # Catch-up sync for restarted nodes
│       ├── routes/             # HTTP RPC endpoints
│       └── utils/              # Config & logging
├── replica1 -> replica/        # Symlinks for Docker bind-mount
├── replica2 -> replica/
├── replica3 -> replica/
├── gateway/                    # WebSocket gateway service
│   ├── Dockerfile
│   ├── package.json
│   └── src/
│       ├── index.js
│       ├── wsManager.js        # Client connection management
│       ├── leaderTracker.js    # Leader discovery & failover
│       └── forwarder.js        # Stroke forwarding to leader
└── frontend/                   # Browser drawing app
    ├── index.html
    ├── style.css
    └── js/
        ├── canvas.js           # Drawing & rendering
        ├── websocket.js        # WebSocket client
        └── app.js              # Application wiring
```

## Mini-RAFT Protocol

### Node States
- **Follower** — waits for leader heartbeats; becomes candidate on timeout
- **Candidate** — increments term, requests votes from peers
- **Leader** — sends heartbeats (150ms), handles stroke commits via majority quorum

### Key Parameters
| Parameter | Value |
|---|---|
| Election timeout | 500–800ms (random) |
| Heartbeat interval | 150ms |
| Majority quorum | 2 out of 3 nodes |

### RPC Endpoints
| Endpoint | Purpose |
|---|---|
| `POST /request-vote` | Candidate requests vote during election |
| `POST /append-entries` | Leader replicates log entries to followers |
| `POST /heartbeat` | Leader heartbeat to prevent election timeout |
| `POST /sync-log` | Leader sends full log to a restarted follower |
| `POST /submit-stroke` | Gateway forwards a drawing stroke to the leader |
| `GET /status` | Health check returning role, term, leader, log length |

### Catch-Up Protocol (Restarted Nodes)
1. Restarted node starts as follower with empty log
2. Leader's AppendEntries fails (prevLogIndex mismatch)
3. Leader sends all committed entries via `/sync-log`
4. Follower appends entries and resumes normal participation

## Getting Started

### Prerequisites
- Docker & Docker Compose
- Node.js 20+ (for local development)

### Run with Docker

```bash
docker compose up --build
```

This starts all 4 services:
- **Gateway**: `http://localhost:4000` (WebSocket + serves frontend)
- **Replica 1**: `http://localhost:3001`
- **Replica 2**: `http://localhost:3002`
- **Replica 3**: `http://localhost:3003`

Open `http://localhost:4000` in multiple browser tabs to start drawing collaboratively.

### Run Locally (without Docker)

```bash
# Terminal 1 — Replica 1
cd replica && REPLICA_ID=replica1 PORT=3001 PEERS=localhost:3002,localhost:3003 node src/index.js

# Terminal 2 — Replica 2
cd replica && REPLICA_ID=replica2 PORT=3002 PEERS=localhost:3001,localhost:3003 node src/index.js

# Terminal 3 — Replica 3
cd replica && REPLICA_ID=replica3 PORT=3003 PEERS=localhost:3001,localhost:3002 node src/index.js

# Terminal 4 — Gateway
cd gateway && PORT=4000 REPLICAS=localhost:3001,localhost:3002,localhost:3003 node src/index.js
```

### Hot-Reload (Docker)

Edit any file in `replica/src/` — nodemon detects the change, restarts the container, and the RAFT cluster automatically re-elects a leader if needed. Clients stay connected through the Gateway.

## Testing Fault Tolerance

```bash
# Kill the current leader
docker stop replica1

# Watch logs — a new leader is elected within ~1 second
docker compose logs -f

# Restart the stopped replica — it catches up automatically
docker start replica1
```

## Failure Scenarios Handled

- **Leader crash**: Remaining replicas elect a new leader; Gateway re-routes strokes
- **Follower crash**: System continues with 2/3 majority; restarted follower syncs via catch-up
- **Hot-reload**: File edit triggers nodemon restart; new instance joins cluster seamlessly
- **Split votes**: Election retries with randomized timeouts
- **Stale leader**: Higher-term messages cause outdated leaders to step down

## License

MIT
