# System Overview

## Topology
Describe the system at a high level.

### Mermaid diagram (edit as needed)
```mermaid
flowchart LR
  UI[Web UI] -->|HTTPS| API[Backend API]
  API --> DB[(Database)]
  API --> Q[(Queue/Event Bus)]
  Q --> API
```

## Data flow
1. …
2. …
3. …

## Derived state principle
Document whether state is derived from events, computed on read, or stored as projections.
