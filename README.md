# Agent-Channel

Agent-Channel owns communication and interface contracts across AGenNext.

## Decision

All interface points belong in Agent-Channel:

- agent to human
- human to agent
- agent to agent
- human to human
- system to agent
- external system to platform

Agent-Channel defines communication envelopes, channel types, routing metadata, and delivery semantics.

## Scope

Agent-Channel owns:

- channel contracts
- message envelopes
- conversation/thread metadata
- delivery status
- channel routing metadata
- participant identity references
- HITL communication contracts
- A2A message interface contracts
- human-human review/approval discussion contracts
- notification channel contracts

Agent-Channel does not own:

- final platform decisions
- runtime execution
- handoff enforcement
- identity verification
- storage of long-term memory
- UI implementation

## Boundary

| Component | Responsibility |
|---|---|
| Agent-Channel | Communication/interface contracts |
| Agent-Chat | Chat UI implementation |
| Agent-Handoff | A2A ownership/delegation transfer |
| Agent-Hooks | External webhooks/interruption callbacks |
| Agent-Platform | Final authority and orchestration decisions |
| Agent-Identity | Identity verification |
| Agent-Traces | Communication lifecycle events |

## Channel types

```txt
agent_to_human
human_to_agent
agent_to_agent
human_to_human
system_to_agent
external_to_platform
```

## Flow

```txt
message/event created
  ↓
Agent-Channel normalizes communication envelope
  ↓
Agent-Identity verifies participants if needed
  ↓
Agent-Platform routes or governs if required
  ↓
Agent-Chat/Dashboard/Flow renders if human-facing
  ↓
Agent-Traces records lifecycle
```

## Rule

Communication is not authority.

Agent-Channel carries messages.

Agent-Platform makes final decisions.
