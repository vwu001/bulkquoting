# REST Contracts

List your API endpoints and their contracts.

## Conventions
- Pagination:
- Sorting:
- Filtering:
- Errors:

## Endpoints
### GET /health
Response:
```json
{ "ok": true }
```

### GET /v1/items
Query params:
- `status`
- `since`

Response:
```json
{ "items": [], "nextCursor": null }
```
