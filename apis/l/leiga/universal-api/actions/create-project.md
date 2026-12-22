# Leiga: Create Project

Creates a new project in Leiga.

```
POST https://connect.mindcloud.co/v2/universal/apps/leiga/actions/create-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leiga `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leiga/actions/create-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateCode": "string",
    "projectName": "Ava Chen",
    "leaderId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leiga/actions/create-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateCode": "string",
      "projectName": "Ava Chen",
      "leaderId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `templateCode` | string | yes | Project Template Code |
| `projectName` | string | yes | Project Name |
| `leaderId` | number | yes | Project Leader ID |
| `description` | string | no | Project Description |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | Project ID. |

## Native endpoint

Through the native Leiga API, this operation is `POST /project/add` (base URL `https://app.leiga.com/openapi/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-project.md) for the provider-specific parameters and requirements.

