# Responsr: Get Default Project



```
POST https://connect.mindcloud.co/v2/universal/apps/responsr/actions/get-default-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Responsr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/responsr/actions/get-default-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/responsr/actions/get-default-project/run', {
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
      "appType": "string",
      "appTypeId": 1,
      "description": "string",
      "integrationKey": "string",
      "lifeTime": "string",
      "name": "Ava Chen",
      "participants": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appType` | string |  |
| `appTypeId` | number |  |
| `description` | string |  |
| `integrationKey` | string |  |
| `lifeTime` | string |  |
| `name` | string |  |
| `participants` | array<object> |  |

## Native endpoint

Through the native Responsr API, this operation is `GET /api/v1.0/projects/default` (base URL `https://app.responsr.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-default-project.md) for the provider-specific parameters and requirements.

