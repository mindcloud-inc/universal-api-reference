# Statistics Netherlands CBS Universal API Arguments

Arguments are the inputs a Statistics Netherlands CBS action needs. Each [action page](README.md#actions-61) lists its exact keys, types, and required fields. Keys are case-sensitive, and requests with missing or invalid required arguments fail instead of guessing.

## Request format

Send every action with `POST` and a JSON body:

| Piece | Where it goes |
| --- | --- |
| Action fields | Inside the `arguments` object of the JSON body. |
| `connectionId` | JSON body, beside `arguments`. Optional when the app has a default connection or only one valid connection. |
| `limit`, `offset`, `where`, `sort`, `fields` | JSON body, beside `arguments`. |

## Data types

| Type | Meaning |
| --- | --- |
| `string` | Text value |
| `number` | Integer or float |
| `boolean` | `true` or `false` |
| `date` | ISO 8601 date-time string |
| `list` | One value from a fixed set (allowed values are listed on the action page) |
| `array` | JSON array; item type noted on the action page |
| `object` | Nested JSON object |
| `file` | File content or reference |

Arguments marked **advanced** are optional tuning knobs; the primary arguments are enough for typical calls. Required arguments are marked on each action page.

## Universal request controls

Beyond each action's own arguments, these body fields work uniformly:

| Body field | Purpose | Details |
| --- | --- | --- |
| `connectionId` | Which connection to act through | [authentication.md](authentication.md) |
| `limit` / `offset` | Pagination on list actions | [pagination.md](pagination.md) |
| `where` | RSQL filter on list actions | [filtering.md](filtering.md) |
| `sort` | Result ordering on list actions | [sorting.md](sorting.md) |
| `fields` | Response field selection, e.g. `"fields": "id,name,profile.email"` | Works on any read action |

## Field selection

Use the `fields` body field to return only the response fields your code reads. Separate fields with commas and use dot notation for nested values:

`"fields": "id,name,profile.email"`

Selection is applied to each row in `data`. The `id` field is retained whenever it exists so rows remain identifiable.

## Responses and errors

Every Statistics Netherlands CBS response uses the same envelope. Single-record actions still return one item inside `data`:

```json
{
  "success": true,
  "data": [
    { "id": "1042", "name": "Ava" }
  ],
  "meta": {}
}
```

Failed requests return `success: false` and an `error` with a stable `code` your application can branch on, a human-readable `message`, and usually the specific cause in `details.reason`:

```json
{
  "success": false,
  "error": {
    "code": "NOT_FOUND",
    "message": "Connection \"conn_123\" was not found for the authenticated company. List connections with GET /v2/connections.",
    "details": { "reason": "CONNECTION_NOT_FOUND" }
  }
}
```

Check the HTTP status first: `400` means the request shape is invalid, `401` or `403` indicates an authentication or authorization problem, `404` means the action or connection was not found, and `5xx` means MindCloud could not complete the upstream action.
