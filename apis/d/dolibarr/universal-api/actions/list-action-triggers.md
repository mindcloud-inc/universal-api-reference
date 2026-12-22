# Dolibarr: List Action Triggers

Retrieves a list of action triggers from Dolibarr.

```
POST https://connect.mindcloud.co/v2/universal/apps/dolibarr/actions/list-action-triggers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dolibarr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dolibarr/actions/list-action-triggers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dolibarr/actions/list-action-triggers/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "description": "string",
      "elementtype": "string",
      "id": "string",
      "label": "string",
      "rang": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string | Trigger code. |
| `description` | string | Trigger description. |
| `elementtype` | string | Element type the trigger belongs to. |
| `id` | string | Dolibarr action trigger id. |
| `label` | string | Trigger label. |
| `rang` | string | Trigger display order. |

## Native endpoint

Through the native Dolibarr API, this operation is `GET /setup/actiontriggers` (base URL `https://mindcloud-dolibarr-0421.with7.dolicloud.com/api/index.php`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-action-triggers.md) for the provider-specific parameters and requirements.

