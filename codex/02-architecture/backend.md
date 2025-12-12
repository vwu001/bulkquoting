# Backend Architecture

## Responsibilities
- Validate and store incoming events (if applicable)
- Provide query APIs for UI
- Enforce idempotency and ordering constraints
- Observability (logs/metrics/traces)

## Idempotency
Define your dedupe key strategy:
- eventId
- (entityId, eventType, eventTime)
- hash(payload)

## Error handling
Define retry policies and poison-queue behavior (if any).
