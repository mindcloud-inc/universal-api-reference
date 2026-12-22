# <img src="https://images.mindcloud.co/apps/icons/layer4_1776088192832.png" alt="Layer4 logo" width="28" height="28"> Layer4: Universal API

Create tokens, manage wallets, and store immutable records

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/layer4/latest
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.layer4.app/
- **Vendor API docs:** https://www.layer4.app/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Wallets](actions/list-wallets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/layer4/actions/list-wallets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (14)

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Record](actions/create-record.md) | create | Creates a new record in a Layer4 bucket. |
| [Get Record](actions/get-record.md) | read | Retrieves a record from a Layer4 bucket. |
| [List Records](actions/list-records.md) | read | Retrieves records from a Layer4 bucket. |

### Record Request

| Action | Operation | Description |
| --- | --- | --- |
| [Async Create Record](actions/async-create-record.md) | create | Creates a new record asynchronously in a Layer4 bucket. |
| [Get Record Request](actions/get-record-request.md) | read | Retrieves a record request from a Layer4 bucket. |

### Recordrequest

| Action | Operation | Description |
| --- | --- | --- |
| [List Record Requests](actions/list-record-requests.md) | read | Retrieves record requests from a Layer4 bucket. |

### Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create Token](actions/create-token.md) | create | Creates a new token in a Layer4 bucket. |
| [Get Token](actions/get-token.md) | read | Retrieves a token from a Layer4 bucket. |
| [List Tokens](actions/list-tokens.md) | read | Retrieves tokens from a Layer4 bucket. |

### Tokenmetadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Token Metadata](actions/get-token-metadata.md) | read | Retrieves the metadata of a Layer4 token. |

### Tokenrequest

| Action | Operation | Description |
| --- | --- | --- |
| [Get Token Request](actions/get-token-request.md) | read | Retrieves a token request from a Layer4 bucket. |
| [List Token Requests](actions/list-token-requests.md) | read | Retrieves token requests from a Layer4 bucket. |

### Tokensupply

| Action | Operation | Description |
| --- | --- | --- |
| [Get Token Supply](actions/get-token-supply.md) | read | Retrieves the supply of a Layer4 token. |

### Wallet

| Action | Operation | Description |
| --- | --- | --- |
| [List Wallets](actions/list-wallets.md) | read | Retrieves wallets from Layer4. |

