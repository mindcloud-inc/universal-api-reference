# ITM Platform: Search Project Issues



```
POST https://connect.mindcloud.co/v2/universal/apps/iTMPlatform/actions/search-project-issues/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ITM Platform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iTMPlatform/actions/search-project-issues/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iTMPlatform/actions/search-project-issues/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | The ITM Platform project ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "changeInProjectCost": {},
      "changeInProjectScheduleDays": 1,
      "description": "string",
      "id": 1,
      "managementCost": {},
      "managementHours": "string",
      "name": "Ava Chen",
      "type": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `changeInProjectCost` | object |  |
| `changeInProjectScheduleDays` | number |  |
| `description` | string |  |
| `id` | number |  |
| `managementCost` | object |  |
| `managementHours` | string |  |
| `name` | string |  |
| `type` | object |  |

## Native endpoint

Through the native ITM Platform API, this operation is `GET /v2/Projects/{ProjectId}/Issues/Search` (base URL `https://api.itmplatform.com/{{credentials.company}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-project-issues.md) for the provider-specific parameters and requirements.

