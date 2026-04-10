# UXO Protocol

**A protocol for situated activation of autonomous acts.**

> *A machine that behaves differently depending on the time and space in which it finds itself, and produces concrete, coordinated acts.*

## The Problem

In 2026, AI agents, robots, autonomous vehicles, and RAG systems perform acts in the real world. Existing protocols solve access, connectivity, and orchestration. One fundamental question remains open:

**When can an autonomous system truly perform an act — in that place, at that moment, under those conditions?**

## Positioning

| Protocol | What it solves | Domain |
|----------|---------------|--------|
| MCP | Connection of models to data and tools | Access and context |
| A2A | Interoperability between agents | Communication and collaboration |
| **UXO Protocol** | **Situated activation of autonomous acts** | **Condition, place, time, evidence** |

- **MCP** gives context to models.
- **A2A** gives interoperability to agents.
- **UXO** gives situated activation to autonomous acts.

## What is a UXO?

A UXO is not a file, not a workflow, not a reminder. It is a **single-life machine**:

1. **Emitted** — before the act, when intention is defined and free
2. **Armed** — until a spatio-temporal condition becomes true
3. **Activated once** — releasing the act at the moment and place where it is expected
4. **Consumed** — becoming inert evidence of the act performed
5. **Expired or Rejected** — if the condition is not met within defined constraints

The machine does not act because it receives a command: **it activates because the world has reached the condition that releases it.**

## Lifecycle

```
ARMED → TRIGGERED → SPENT
                  ↘ EXPIRED
                  ↘ REJECTED
```

| Act | Semantics |
|-----|-----------|
| **ACTIVATE** | The situated condition is verified as true. UXO transitions from ARMED to TRIGGERED. |
| **CONSUME** | The act is performed. UXO transitions from TRIGGERED to SPENT. The machine becomes inert evidence. It cannot be re-armed. |
| **EXPIRE** | The time window closes before the condition becomes true. No effect produced. History is certified and consultable. |
| **REJECT** | The condition is evaluated but rejected — missing authorization, spatial constraint violation, or authorized agent intervention. No act produced. |

## Difference from Similar Systems

| System | What it does | UXO difference |
|--------|-------------|----------------|
| Reminder | Reminds you to act | UXO **acts**, without your intervention |
| Geofence | Reacts to position | UXO carries a **preordained intention** to that position |
| Workflow | Executes a sequence | UXO **consumes itself** in a single, non-repeatable act |
| Smart contract | Operates on blockchain | UXO operates in **physical space**, offline, on any device |

## Example

An autonomous vehicle must make a certified delivery. The operator emits a UXO:

- **delivery_zone**: GeoJSON polygon — authorized unloading area
- **time_window**: 14:00–14:30 of the current day
- **act**: `CERTIFIED_DELIVERY` — digital signature + timestamp
- **constraint**: vehicle must be stationary for at least 30 seconds in the area

The vehicle enters the area at 14:17 and stops. The situated condition becomes true: **ACTIVATE**. Thirty seconds later, the act is performed: **CONSUME**. The SPENT file contains payload hash, GPS coordinates, TSA timestamp, and execution node signature. Inert evidence, verifiable by anyone, non-reproducible.

If the vehicle arrives at 14:31, one minute after the window closes, the UXO is already **EXPIRED**. No act. No certified delivery. The history is intact.

## Schema

The formal JSON Schema for UXO objects is available at [`schema/uxo.schema.json`](schema/uxo.schema.json).

## Documentation

- [Position Paper v1.1 (PDF)](docs/UXO_Protocol_Position_Paper_v1.1.pdf) — formal protocol definition

## Implementation Status

UXO Protocol is currently implemented in real operational environments, with SIGILLO cryptographic proof layer. Current implementations use Ed25519 signatures, TSA RFC 3161 timestamps, and verifiable cryptographic chains.

It also exists as a self-contained HTML document, operational offline, that carries the machine directly on the executing device.

## Production Deployment — NEXUM Multi-Agent System

UXO Protocol is implemented in production in the **NEXUM multi-agent orchestration system** (Cloudflare Workers + D1).

Each critical inter-domain action requires a single-use certified delegation token before execution:

1. A authorized agent (Garante) emits an ARMED token for a validated intent
2. No second token can be emitted while one is ARMED — replay attacks are structurally impossible
3. The consuming agent transitions the token ARMED → SPENT and the intent → authorized atomically
4. A second consume attempt is rejected — the token no longer exists as an active entity
5. The full audit trail (who emitted, who consumed, when) is permanently recorded in D1

This resolves the **meaningful human control** requirement of EU AI Act Art. 9 for high-risk autonomous systems: no irreversible inter-agent action can proceed without a certified, non-replayable delegation.

**Live since: April 10, 2026.**

## Author

**Francesco Riva** — ANGELIA srl SB | francesco.riva@angelia.cloud

SIGILLO Certified — TSA certain date — April 2026

## License

This work is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
