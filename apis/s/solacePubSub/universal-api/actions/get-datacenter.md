# Solace PubSub+: Get Datacenter

Retrieves a datacenter from Solace PubSub+.

```
POST https://connect.mindcloud.co/v2/universal/apps/solacePubSub/actions/get-datacenter/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Solace PubSub+ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/solacePubSub/actions/get-datacenter/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/solacePubSub/actions/get-datacenter/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Datacenter identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "available": true,
      "datacenterType": "string",
      "id": "string",
      "location": {},
      "name": "Ava Chen",
      "operState": "string",
      "provider": "string",
      "type": "string",
      "visible": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `available` | boolean |  |
| `datacenterType` | string |  |
| `id` | string |  |
| `location` | object |  |
| `name` | string |  |
| `operState` | string |  |
| `provider` | string |  |
| `type` | string |  |
| `visible` | boolean |  |

## Native endpoint

Through the native Solace PubSub+ API, this operation is `GET /api/v2/missionControl/datacenters/{id}` (base URL `https://api.solace.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-datacenter.md) for the provider-specific parameters and requirements.

