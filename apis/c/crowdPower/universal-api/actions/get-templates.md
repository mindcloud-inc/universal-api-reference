# CrowdPower: Get Templates

Retrieves templates from CrowdPower.

```
POST https://connect.mindcloud.co/v2/universal/apps/crowdPower/actions/get-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CrowdPower `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crowdPower/actions/get-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crowdPower/actions/get-templates/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | no | Search query for templates. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "background_color": "string",
      "blocks": [
        {}
      ],
      "created_at": 1,
      "format": "string",
      "id": "string",
      "is_default": true,
      "name": "Ava Chen",
      "updated_at": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `background_color` | string |  |
| `blocks` | array<object> |  |
| `created_at` | number |  |
| `format` | string |  |
| `id` | string |  |
| `is_default` | boolean |  |
| `name` | string |  |
| `updated_at` | number |  |

## Native endpoint

Through the native CrowdPower API, this operation is `GET projects/{{credentials.projectId}}/templates` (base URL `https://api.crowdpower.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-templates.md) for the provider-specific parameters and requirements.

