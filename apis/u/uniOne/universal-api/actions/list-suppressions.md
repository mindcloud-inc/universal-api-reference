# UniOne: List Suppressions

Retrieves suppressions from UniOne with optional filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/uniOne/actions/list-suppressions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UniOne `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uniOne/actions/list-suppressions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uniOne/actions/list-suppressions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cause` | string | no | Optional suppression cause filter. Example: `unsubscribed`. |
| `source` | string | no | Optional suppression source filter. Example: `user`. |
| `startTime` | string | no | Optional UTC start time in YYYY-MM-DD hh:mm:ss format. Example: `2026-04-02 00:00:00`. |
| `cursor` | string | no | Continuation cursor from the previous suppression list response. Example: `Ajfb6Hvdkn3hdhhvG57xbdufhG5`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native UniOne API returns.

## Native endpoint

Through the native UniOne API, this operation is `POST suppression/list.json` (base URL `https://api.unione.io/en/transactional/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-suppressions.md) for the provider-specific parameters and requirements.

