# Billetweb: List Accounting Entries

Retrieves accounting entries from your Billetweb account.

```
POST https://connect.mindcloud.co/v2/universal/apps/billetweb/actions/list-accounting-entries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Billetweb `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billetweb/actions/list-accounting-entries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "start": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/billetweb/actions/list-accounting-entries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "start": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `start` | number | yes | Return entries modified after this Unix timestamp. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `end` | number | no | Optionally return entries modified before this Unix timestamp. |
| `canal` | string | no | Optionally limit results to web sales (web) or offline sales (other). |
| `event` | number | no | Optionally filter to a specific event id. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Billetweb API returns.

## Native endpoint

Through the native Billetweb API, this operation is `GET /accounting` (base URL `https://www.billetweb.fr/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-accounting-entries.md) for the provider-specific parameters and requirements.

