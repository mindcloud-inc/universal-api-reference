# Flexopus: List Buildings

Retrieves a list of buildings from Flexopus.

```
POST https://connect.mindcloud.co/v2/universal/apps/flexopus/actions/list-buildings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flexopus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flexopus/actions/list-buildings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flexopus/actions/list-buildings/run', {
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
      "data": [
        {
          "address": "string",
          "id": 1,
          "locations": [
            {
              "code": "string",
              "id": 1,
              "name": "Ava Chen"
            }
          ],
          "name": "Ava Chen"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `data[].address` | string |  |
| `data[].id` | number |  |
| `data[].locations` | array<object> |  |
| `data[].locations[].code` | string |  |
| `data[].locations[].id` | number |  |
| `data[].locations[].name` | string |  |
| `data[].name` | string |  |

## Native endpoint

Through the native Flexopus API, this operation is `GET /buildings` (base URL `{{credentials.tenantBaseUrl}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-buildings.md) for the provider-specific parameters and requirements.

