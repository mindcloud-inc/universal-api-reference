# Scoro: List Event Resources

Retrieves event resources from Scoro.

```
POST https://connect.mindcloud.co/v2/universal/apps/scoro/actions/list-event-resources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scoro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scoro/actions/list-event-resources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scoro/actions/list-event-resources/run', {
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
      "modified_date": "string",
      "resource_color": "string",
      "resource_id": 1,
      "resource_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `modified_date` | string |  |
| `resource_color` | string |  |
| `resource_id` | number |  |
| `resource_name` | string |  |

## Native endpoint

Through the native Scoro API, this operation is `POST eventsResources/list` (base URL `{{credentials.subdomain}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-event-resources.md) for the provider-specific parameters and requirements.

