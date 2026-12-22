# Chatvolt AI: Get Datastore

Retrieves a datastore from Chatvolt AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/chatvoltAI/actions/datastores-get/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatvolt AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatvoltAI/actions/datastores-get/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatvoltAI/actions/datastores-get/run', {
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
| `id` | string | yes | ID of the datastore to be retrieved. |
| `search` | string | no | Term to search for datasources by name (case-insensitive). Optional. |
| `status` | string | no | Filters datasources by status. Optional. |
| `type` | string | no | Filters datasources by type. Optional. |
| `offset` | number | no | Number of pages to skip for datasource pagination. Optional. |
| `limit` | number | no | Maximum number of datasources to return per page. Optional. |
| `groupId` | string | no | Filtra datasources por um ID de grupo específico. Opcional. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "id": "string",
      "isPublic": true,
      "name": "Ava Chen",
      "pluginDescriptionForHumans": "string",
      "pluginName": "Ava Chen",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Description. |
| `id` | string | Id. |
| `isPublic` | boolean | IsPublic. |
| `name` | string | Name. |
| `pluginDescriptionForHumans` | string | PluginDescriptionForHumans. |
| `pluginName` | string | PluginName. |
| `type` | string | Type. |

## Native endpoint

Through the native Chatvolt AI API, this operation is `GET /datastores/{id}` (base URL `https://api.chatvolt.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/datastores-get.md) for the provider-specific parameters and requirements.

