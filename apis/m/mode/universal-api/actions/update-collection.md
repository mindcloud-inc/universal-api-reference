# Mode: Update Collection

Update a collection in a Mode workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/mode/actions/update-collection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mode/actions/update-collection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "space": "string",
    "spaceBody": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mode/actions/update-collection/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "space": "string",
      "spaceBody": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `space` | string | yes | Mode collection token. |
| `spaceBody` | object | yes | Collection fields to update. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "defaultAccessLevel": "string",
      "description": "string",
      "Forms": {},
      "freeDefault": true,
      "id": "string",
      "Links": {},
      "name": "Ava Chen",
      "restricted": true,
      "schemaName": "Ava Chen",
      "spaceType": "string",
      "state": "string",
      "token": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `defaultAccessLevel` | string | Default collection access level. |
| `description` | string | Collection description. |
| `Forms` | object | Mode HAL forms. |
| `freeDefault` | boolean | Whether the collection is the free default collection. |
| `id` | string | Mode collection ID. |
| `Links` | object | Mode HAL links. |
| `name` | string | Collection name. |
| `restricted` | boolean | Whether the collection is restricted. |
| `schemaName` | string | Collection schema name. |
| `spaceType` | string | Collection type. |
| `state` | string | Collection state. |
| `token` | string | Mode collection token. |

## Native endpoint

Through the native Mode API, this operation is `PATCH /spaces/[:space]` (base URL `https://app.mode.com/api/{{credentials.workspace}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-collection.md) for the provider-specific parameters and requirements.

