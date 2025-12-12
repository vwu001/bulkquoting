# Event Contracts

Define event names, payloads, ordering, and delivery semantics.

## Conventions
- Events are immutable.
- Delivery is at-least-once; consumers must be idempotent.
- Ordering is per-entity (define which entity).

## Event: <example.event.name>
### When emitted
- …

### Payload (JSON)
```json
{
  "eventId": "uuid",
  "eventTime": "2025-01-01T00:00:00Z",
  "entity": { "id": "…" }
}
```

### Dedupe key
- eventId
