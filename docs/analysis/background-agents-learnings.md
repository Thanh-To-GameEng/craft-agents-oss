# Background Agents Architecture Analysis

## Executive Summary

This document analyzes [ColeMurray/background-agents](https://github.com/ColeMurray/background-agents) (Open-Inspect), an open-source system for running coding agents in the background. The analysis identifies architectural patterns and learnings applicable to Vesper's multi-agent orchestration capabilities.

---

## Open-Inspect Architecture Overview

### Two-Plane Architecture

Open-Inspect separates concerns into distinct operational planes:

```
┌─────────────────────────────────────────────────────────────────┐
│                        CONTROL PLANE                            │
│                    (Cloudflare Workers)                         │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐   │
│  │  API Gateway │  │   WebSocket  │  │   Durable Objects    │   │
│  │   (Routes)   │  │     Hub      │  │   (Session State)    │   │
│  └──────────────┘  └──────────────┘  └──────────────────────┘   │
│                            │                    │               │
│                            │         SQLite per session         │
│                            ▼                    ▼               │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  Tables: session | participants | messages | events |    │    │
│  │          artifacts | sandbox | ws_client_mapping        │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                              │
                    WebSocket Bridge
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                         DATA PLANE                              │
│                         (Modal.com)                             │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    SANDBOX                                │   │
│  │  ┌─────────────┐ ┌─────────────┐ ┌──────────────────┐    │   │
│  │  │ Supervisor  │ │  OpenCode   │ │     Bridge       │    │   │
│  │  │   (PID 1)   │ │   Server    │ │  (WS to Control) │    │   │
│  │  └─────────────┘ └─────────────┘ └──────────────────┘    │   │
│  │                                                          │   │
│  │  Environment: Node.js 22, Python 3.12, Git, Playwright   │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Snapshot System: 30-min refresh, dependency pre-caching        │
└─────────────────────────────────────────────────────────────────┘
```

### Key Architectural Decisions

| Decision | Open-Inspect | Rationale |
|----------|--------------|-----------|
| **State Management** | Durable Objects + SQLite | Persistent per-session state survives restarts |
| **Real-time Comms** | WebSocket with hibernation | Cost-effective long-lived connections |
| **Execution Isolation** | Modal sandboxes | Full dev environment per session |
| **Multi-client Support** | Web, Slack, Chrome extension | Meet users where they are |
| **Token Separation** | App tokens for ops, User tokens for attribution | Security boundary + proper attribution |

---

## Session State Machine

Open-Inspect manages sessions through a well-defined state machine:

```
SessionStatus: created → active → completed → archived
                         │
                         └──→ (can be paused/resumed)

SandboxStatus: pending → warming → syncing → ready → running → stopped
                                                          │
                                                          └──→ failed
```

### Event-Driven Architecture

Every sandbox action emits typed events:

```typescript
interface SandboxEvent {
  type: EventType;           // tool_call | tool_result | token | error | git_sync
  sandboxId: string;
  timestamp: number;
  messageId?: string;        // Correlate to prompt
  content?: string;
  tool?: string;             // Tool being executed
  args?: Record<string, any>;
  callId?: string;           // Track tool call lifecycle
  result?: string;
  error?: string;
  sha?: string;              // Git operations
  artifactType?: string;     // PR, screenshot, etc.
  participantId?: string;    // Who triggered this
}
```

---

## Comparison: Open-Inspect vs Vesper

### Architecture Comparison

| Aspect | Open-Inspect | Vesper | Analysis |
|--------|--------------|--------|----------|
| **Deployment** | Cloud (Cloudflare + Modal) | Desktop (Electron) | Different paradigms - Vesper has local-first advantage |
| **State Persistence** | Durable Objects + SQLite | JSONL files | Vesper simpler but less queryable |
| **Real-time** | WebSocket Hub | Electron IPC | Vesper tighter integration |
| **Multi-agent** | Single agent per sandbox | Claude Code Dispatch skill | Vesper more sophisticated |
| **Collaboration** | Multi-user presence | Single-user sessions | Gap in Vesper |
| **Token Management** | App + User token separation | Single credential per source | Open-Inspect more granular |

### Session Management Comparison

**Open-Inspect Sessions:**
- Persistent via Durable Objects (survives restarts)
- Multi-user collaborative editing
- WebSocket hibernation for idle connections
- Explicit state machine (created → active → completed)

**Vesper Sessions:**
- JSONL persistence per session
- Single-user per session
- Always-on while app running
- Permission mode as primary state axis

---

## Learnings Applicable to Vesper

### 1. Sandbox Lifecycle Management

**Pattern:** Explicit sandbox state machine with warming/snapshots

**Open-Inspect Implementation:**
```
pending → warming → syncing → ready → running → stopped
```

**Vesper Application:**
Vesper could benefit from explicit agent subprocess state tracking:

```typescript
interface AgentSubprocessState {
  status: 'initializing' | 'ready' | 'executing' | 'idle' | 'terminated';
  lastActivity: number;
  resourceUsage?: { memory: number; cpu: number };
  taskListId?: string;
}
```

**Recommendation:** Add subprocess state tracking to `VesperAgent` for better visibility into Claude Code SDK subprocess lifecycle.

---

### 2. Event Streaming Architecture

**Pattern:** Typed event system with correlation IDs

**Open-Inspect:**
- Every action emits a `SandboxEvent`
- Events correlate to messages via `messageId`
- Tool calls tracked with `callId` for lifecycle
- Participant attribution on every event

**Vesper Current State:**
- Tool tracking via `toolToParentMap`
- Limited event correlation
- No standardized event schema

**Recommendation:** Implement a unified event bus:

```typescript
interface VesperAgentEvent {
  id: string;
  type: 'tool_start' | 'tool_end' | 'agent_spawn' | 'agent_complete' | 'error';
  sessionId: string;
  messageId?: string;
  toolName?: string;
  toolCallId?: string;
  parentToolCallId?: string;
  subagentId?: string;
  timestamp: number;
  payload: Record<string, unknown>;
}

class AgentEventBus extends EventEmitter {
  emit(event: VesperAgentEvent): void;
  subscribe(filter: Partial<VesperAgentEvent>, handler: Function): void;
}
```

This would enable:
- Better debugging of complex multi-agent workflows
- Progress visualization across nested agent calls
- Audit logging for compliance

---

### 3. Multi-Client Architecture

**Pattern:** Unified backend supporting multiple client interfaces

**Open-Inspect Clients:**
- Web application (primary)
- Slack bot (async updates)
- Chrome extension (quick access)
- GitHub integration (PR triggers)

**Vesper Current State:**
- Electron desktop app only
- IPC-bound communication

**Recommendation:** Consider extracting session management to a standalone service:

```
┌────────────────────┐     ┌────────────────────┐
│  Electron App      │     │   CLI Interface    │
└─────────┬──────────┘     └─────────┬──────────┘
          │                          │
          ▼                          ▼
┌──────────────────────────────────────────────┐
│           Session Service (HTTP/WS)          │
│  - Session CRUD                              │
│  - Agent lifecycle                           │
│  - Real-time updates                         │
└──────────────────────────────────────────────┘
```

This would enable:
- CLI access for power users
- Remote monitoring capabilities
- API-driven integrations

---

### 4. WebSocket Hibernation Pattern

**Pattern:** Long-lived connections with hibernation support

**Open-Inspect:**
- WebSocket connections hibernate after 60s idle
- `ws_client_mapping` table persists connection state
- Clients can resume without data loss
- Ping/pong health checks every 30s

**Vesper Application:**
While Vesper uses IPC (not WebSockets), the hibernation concept applies to background task monitoring:

```typescript
interface BackgroundTaskMonitor {
  // Start monitoring with exponential backoff for idle periods
  startMonitoring(taskListId: string, options: {
    activeInterval: number;    // 500ms when activity detected
    idleInterval: number;      // 5000ms when idle
    maxIdleTime: number;       // Stop monitoring after 10min idle
  }): void;

  // Resume monitoring from last known state
  resumeMonitoring(taskListId: string): void;
}
```

**Recommendation:** Apply to `ProgressMonitor` in orchestration system for more efficient resource usage.

---

### 5. Token Scope Separation

**Pattern:** Different tokens for different operations

**Open-Inspect:**
| Token | Scope | Usage |
|-------|-------|-------|
| GitHub App | Repo access | Clone, push operations |
| User OAuth | User identity | PR creation, attribution |
| WebSocket | Session | Real-time auth |

**Vesper Current State:**
- Single OAuth token per source
- MCP credentials stored encrypted

**Recommendation:** For multi-agent workflows, consider separating:
- **Agent execution tokens:** Limited scope for automated operations
- **User delegation tokens:** Full scope for user-initiated actions
- **Session tokens:** Temporary, scoped to specific task lists

This would enable safer autonomous operations while preserving attribution.

---

### 6. Collaborative Session Features

**Pattern:** Real-time multi-user presence and collaboration

**Open-Inspect Features:**
- Multiple users in same session
- Typing indicators
- Presence tracking (active/idle/away)
- Per-prompt author attribution
- Git commits attributed to prompt author

**Vesper Gap:**
Vesper sessions are currently single-user. For team scenarios:

**Recommendation:** Consider adding:

```typescript
interface SessionParticipant {
  userId: string;
  role: 'owner' | 'collaborator' | 'viewer';
  presence: 'active' | 'idle' | 'away';
  joinedAt: number;
  lastSeenAt: number;
}

interface CollaborativeSession extends Session {
  participants: SessionParticipant[];
  pendingPrompts: Array<{ content: string; authorId: string }>;
  sharedPermissionMode: PermissionMode;
}
```

This would enable team pair-programming with AI assistance.

---

### 7. Artifact Management

**Pattern:** First-class artifact tracking

**Open-Inspect Artifacts:**
- Pull requests with metadata
- Screenshots during execution
- Structured storage with retrieval API

**Vesper Current State:**
- Artifacts embedded in session history
- No dedicated artifact store

**Recommendation:** Add artifact registry:

```typescript
interface SessionArtifact {
  id: string;
  sessionId: string;
  type: 'pull_request' | 'file' | 'screenshot' | 'report';
  title: string;
  url?: string;
  metadata: Record<string, unknown>;
  createdAt: number;
  createdByToolCallId?: string;
}

class ArtifactRegistry {
  create(artifact: Omit<SessionArtifact, 'id'>): SessionArtifact;
  list(sessionId: string): SessionArtifact[];
  getByType(sessionId: string, type: string): SessionArtifact[];
}
```

---

## Implementation Priority Matrix

| Learning | Impact | Effort | Priority |
|----------|--------|--------|----------|
| Event streaming architecture | High | Medium | **P1** |
| Subprocess state tracking | High | Low | **P1** |
| Artifact management | Medium | Low | **P2** |
| Token scope separation | Medium | Medium | **P2** |
| WebSocket hibernation pattern | Low | Low | **P3** |
| Multi-client architecture | High | High | **P3** |
| Collaborative sessions | Medium | High | **P4** |

---

## Recommended Next Steps

### Immediate (P1)

1. **Add AgentSubprocessState to VesperAgent**
   - Track subprocess lifecycle explicitly
   - Expose state via IPC for UI visibility
   - Enable better error recovery

2. **Implement VesperAgentEvent bus**
   - Standardize event schema
   - Add correlation IDs
   - Enable event replay for debugging

### Short-term (P2)

3. **Create ArtifactRegistry**
   - Track PRs, files, and outputs
   - Integrate with session view
   - Enable artifact search

4. **Consider token scope separation**
   - Especially for MCP sources with elevated permissions
   - Enable safer autonomous operations

### Long-term (P3-P4)

5. **Evaluate multi-client architecture**
   - Extract session service
   - Enable CLI access
   - Consider remote monitoring

6. **Explore collaborative sessions**
   - Team coding assistance
   - Shared context and permissions

---

## Conclusion

Open-Inspect provides a solid reference architecture for background agent systems. While Vesper's desktop-first approach differs fundamentally from Open-Inspect's cloud-native design, several patterns translate well:

1. **Event-driven architecture** enhances observability
2. **Explicit state machines** improve reliability
3. **Artifact tracking** enables workflow automation
4. **Token separation** increases security

The most impactful improvements for Vesper would be implementing the event streaming architecture and subprocess state tracking, as these directly enhance the multi-agent coordination capabilities that Vesper is already building with the Claude Code Dispatch skill integration.

---

## References

- [ColeMurray/background-agents](https://github.com/ColeMurray/background-agents)
- [Modal.com Documentation](https://modal.com/docs)
- [Cloudflare Durable Objects](https://developers.cloudflare.com/durable-objects/)
- [Vesper Orchestration System](../packages/shared/src/orchestrate/)
