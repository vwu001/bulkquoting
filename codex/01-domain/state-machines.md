# State Machines

State machines define *allowed transitions*. The UI and backend must follow these rules.

## State Machine: <Thing>
### States
- NEW
- …

### Allowed transitions
- NEW -> IN_PROGRESS
- IN_PROGRESS -> DONE
- IN_PROGRESS -> ERROR

### Terminal states
- DONE
- CANCELED

### Notes
- Events are delivered at-least-once; consumers must be idempotent.
