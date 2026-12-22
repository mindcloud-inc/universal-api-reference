# Tolstoy: Get Project

Retrieves a specific project from Tolstoy.

```
POST https://connect.mindcloud.co/v2/universal/apps/tolstoy/actions/get-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tolstoy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tolstoy/actions/get-project/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tolstoy/actions/get-project/run', {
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
| `id` | string | yes | Project id |

## Response

```json
{
  "success": true,
  "data": [
    {
      "project": {
        "appKey": "string",
        "createdAt": "string",
        "id": "string",
        "name": "Ava Chen",
        "owner": "string",
        "publishId": "string",
        "stepsCount": 1,
        "stepsOrder": [
          "string"
        ],
        "tolstoyType": "string",
        "typeKey": "string",
        "updatedAt": "string",
        "verticalOrientation": true
      },
      "steps": [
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
| `project` | object |  |
| `project.appKey` | string |  |
| `project.createdAt` | string |  |
| `project.id` | string |  |
| `project.name` | string |  |
| `project.owner` | string |  |
| `project.publishId` | string |  |
| `project.stepsCount` | number |  |
| `project.stepsOrder` | array<string> |  |
| `project.tolstoyType` | string |  |
| `project.typeKey` | string |  |
| `project.updatedAt` | string |  |
| `project.verticalOrientation` | boolean |  |
| `steps` | array<object> |  |

## Native endpoint

Through the native Tolstoy API, this operation is `GET /projects/:id` (base URL `https://api.gotolstoy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project.md) for the provider-specific parameters and requirements.

