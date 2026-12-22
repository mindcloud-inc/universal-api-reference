# Optimizely: Get Environment

Retrieves environment details from the Optimizely API.

```
POST https://connect.mindcloud.co/v2/universal/apps/optimizely/actions/get-environment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Optimizely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/optimizely/actions/get-environment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "environmentId": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/optimizely/actions/get-environment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "environmentId": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `environmentId` | string | yes | The environment id. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "created": "string",
      "description": "string",
      "hasRestrictedPermissions": true,
      "id": 1,
      "isPrimary": true,
      "key": "string",
      "lastModified": "string",
      "name": "Ava Chen",
      "priority": 1,
      "projectId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `created` | string |  |
| `description` | string |  |
| `hasRestrictedPermissions` | boolean |  |
| `id` | number |  |
| `isPrimary` | boolean |  |
| `key` | string |  |
| `lastModified` | string |  |
| `name` | string |  |
| `priority` | number |  |
| `projectId` | number |  |

## Native endpoint

Through the native Optimizely API, this operation is `GET /environments/{environmentId}` (base URL `https://api.optimizely.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-environment.md) for the provider-specific parameters and requirements.

