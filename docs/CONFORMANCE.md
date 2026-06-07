# Agent Currency Conformance

Every ValueEvent must contain:

- event id
- tenant id
- actor id
- subject id
- currency unit
- quantity
- pricing reference
- timestamp
- trace id

Required properties:

- attributable
- authorized
- auditable
- traceable
- replayable

Forbidden:

- anonymous settlement
- unmetered spending
- irreversible autonomous value movement

All value events must be immutable.
