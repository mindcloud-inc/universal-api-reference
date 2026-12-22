# Bridgit Bench: Get Account Integration



```
POST https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/get-account-integration/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bridgit Bench `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/get-account-integration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1,
    "view": "All"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/get-account-integration/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": 1,
      "view": "All"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | number | yes | The account ID (must be greater than zero). |
| `view` | list<string> | yes | Which slice to return: `all` (whole marketplace) or `mine` (the account's integrations and enabled products). One of: `All`, `Mine`. |
| `search` | string | no | Optional free-text search over the integration name. |
| `objectTypes` | list<string> | no | Optional object-type filter (comma-delimited): people / projects / opportunities. Matches integrations exposing any of the given types. One of: `Opportunities`, `People`, `Projects`. Accepts multiple values in one string, delimited by `,`. |
| `connectionStatus` | list<string> | no | Optional filter: connected / disconnected. One of: `Connected`, `Disconnected`, `ReadyToConnect`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Bridgit Bench API returns.

## Native endpoint

Through the native Bridgit Bench API, this operation is `GET /rp/api/v1/accounts/:accountId/integrations` (base URL `https://bench.gobridgit.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-account-integration.md) for the provider-specific parameters and requirements.

