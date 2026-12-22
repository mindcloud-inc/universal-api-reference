# ActivityInfo: Pivot Query

Retrieves pivot query results from ActivityInfo.

```
POST https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/pivot-query/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ActivityInfo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/pivot-query/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sources": {},
    "model": {},
    "showHidden": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/pivot-query/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sources": {},
      "model": {},
      "showHidden": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sources` | object | yes | Pivot data sources. |
| `model` | object | yes | Pivot analysis model. |
| `showHidden` | boolean | yes | Whether to include hidden fields. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ActivityInfo API returns.

## Native endpoint

Through the native ActivityInfo API, this operation is `POST /resources/query/pivot` (base URL `https://www.activityinfo.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/pivot-query.md) for the provider-specific parameters and requirements.

