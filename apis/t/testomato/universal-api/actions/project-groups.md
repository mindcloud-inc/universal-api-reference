# Testomato: Project groups

Retrieves project groups from Testomato.

```
POST https://connect.mindcloud.co/v2/universal/apps/testomato/actions/project-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Testomato `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testomato/actions/project-groups/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/testomato/actions/project-groups/run', {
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
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "name": "Ava Chen",
      "nextRun": 1,
      "options": {},
      "period": true,
      "periodInt": 1,
      "projectId": "string",
      "public": true,
      "rules": [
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
| `id` | string |  |
| `name` | string |  |
| `nextRun` | number |  |
| `options` | object |  |
| `period` | boolean |  |
| `periodInt` | number |  |
| `projectId` | string |  |
| `public` | boolean |  |
| `rules` | array<object> |  |

## Native endpoint

Through the native Testomato API, this operation is `GET /project/:id/areas` (base URL `https://testomato.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/project-groups.md) for the provider-specific parameters and requirements.

