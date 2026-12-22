# Action1: Get Endpoint Group

Retrieves an endpoint group from Action1 by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/action1/actions/get-endpoint-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Action1 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/action1/actions/get-endpoint-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orgId": "string",
    "groupId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/action1/actions/get-endpoint-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orgId": "string",
      "groupId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orgId` | string | yes | Provide an organization ID. |
| `groupId` | string | yes | Provide an endpoint group ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contents": "string",
      "description": "string",
      "exclude_filter": "string",
      "exclude_filter_logic": "string",
      "id": "string",
      "include_filter": "string",
      "include_filter_logic": "string",
      "name": "Ava Chen",
      "self": "string",
      "type": "string",
      "uptime_alerts": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contents` | string |  |
| `description` | string |  |
| `exclude_filter` | string |  |
| `exclude_filter_logic` | string |  |
| `id` | string |  |
| `include_filter` | string |  |
| `include_filter_logic` | string |  |
| `name` | string |  |
| `self` | string |  |
| `type` | string |  |
| `uptime_alerts` | string |  |

## Native endpoint

Through the native Action1 API, this operation is `GET /endpoints/groups/:orgId/:groupId` (base URL `https://app.action1.com/api/3.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-endpoint-group.md) for the provider-specific parameters and requirements.

