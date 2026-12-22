# Klenty: List Prospects By Last Updated Date

Retrieves prospects from Klenty by last updated date.

```
POST https://connect.mindcloud.co/v2/universal/apps/klenty/actions/list-prospects-by-last-updated-date/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Klenty `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/klenty/actions/list-prospects-by-last-updated-date/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lastUpdatedDateStart": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/klenty/actions/list-prospects-by-last-updated-date/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lastUpdatedDateStart": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lastUpdatedDateEnd` | string | no | End date for the prospect last-updated filter. Runtime expects yyyy/mm/dd for this endpoint when provided. |
| `lastUpdatedDateStart` | string | yes | Start date for the prospect last-updated filter. Runtime expects yyyy/mm/dd for this endpoint. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Klenty API returns.

## Native endpoint

Through the native Klenty API, this operation is `GET /prospects` (base URL `https://api.klenty.com/apis/v1/user/{{credentials.username}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-prospects-by-last-updated-date.md) for the provider-specific parameters and requirements.

