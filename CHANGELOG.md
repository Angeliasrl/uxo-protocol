# Changelog

All notable changes to UXO Protocol will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.1] — 2026-04-10

### Added
- Formal definition of **situated condition**: a computable proposition that becomes true only at a point in space-time and releases a non-repeatable act
- Four fundamental acts: ACTIVATE, CONSUME, EXPIRE, REJECT — each atomic, certified, and non-reversible
- JSON Schema (`schema/uxo.schema.json`) for UXO object validation
- Position Paper v1.1 with protocol positioning relative to MCP and A2A
- Autonomous vehicle certified delivery example

### Defined
- Complete lifecycle state machine: ARMED → TRIGGERED → SPENT / EXPIRED / REJECTED
- Cryptographic proof layer integration via SIGILLO (Ed25519, TSA RFC 3161)
- Offline operation capability via self-contained HTML documents

## [1.0] — 2026-03-15

### Added
- Initial protocol concept: single-life machines with spatio-temporal activation
- Core lifecycle: emit, arm, activate, consume
- Basic situated condition model
