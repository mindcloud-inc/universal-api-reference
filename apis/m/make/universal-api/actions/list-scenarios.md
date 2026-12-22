# Make: List Scenarios

Lists scenarios for the specified team.

```
POST https://connect.mindcloud.co/v2/universal/apps/make/actions/list-scenarios/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Make `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/make/actions/list-scenarios/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/make/actions/list-scenarios/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | number | yes | The ID of the Make team whose scenarios should be listed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "isActive": true,
      "name": "Ava Chen",
      "organizationId": 1,
      "teamId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `isActive` | boolean |  |
| `name` | string |  |
| `organizationId` | number |  |
| `teamId` | number |  |

## Native endpoint

Through the native Make API, this operation is `GET /scenarios` (base URL `https://us2.make.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-scenarios.md) for the provider-specific parameters and requirements.

