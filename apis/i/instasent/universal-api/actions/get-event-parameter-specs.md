# Instasent: Get Event Parameter Specs



```
POST https://connect.mindcloud.co/v2/universal/apps/instasent/actions/get-event-parameter-specs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instasent `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instasent/actions/get-event-parameter-specs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project": "string",
    "eventType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instasent/actions/get-event-parameter-specs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project": "string",
      "eventType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `project` | string | yes | Instasent project uid. Use the uid value from List Projects, not the internal project id. |
| `eventType` | string | yes | Event type slug to inspect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "entities": [
        {
          "dataType": "string",
          "description": "string",
          "icon": "string",
          "maxLength": {},
          "multiValue": 1,
          "parameter": "string",
          "required": true,
          "title": "string",
          "visualType": "string"
        }
      ],
      "metadata": {
        "event": {
          "attribution": true,
          "automation": true,
          "category": "string",
          "description": "string",
          "emoji": "string",
          "icon": "string",
          "important": true,
          "name": "Ava Chen",
          "uid": "string"
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entities[].dataType` | string |  |
| `entities[].description` | string |  |
| `entities[].icon` | string |  |
| `entities[].maxLength` | object |  |
| `entities[].multiValue` | number |  |
| `entities[].parameter` | string |  |
| `entities[].required` | boolean |  |
| `entities[].title` | string |  |
| `entities[].visualType` | string |  |
| `metadata.event.attribution` | boolean |  |
| `metadata.event.automation` | boolean |  |
| `metadata.event.category` | string |  |
| `metadata.event.description` | string |  |
| `metadata.event.emoji` | string |  |
| `metadata.event.icon` | string |  |
| `metadata.event.important` | boolean |  |
| `metadata.event.name` | string |  |
| `metadata.event.uid` | string |  |

## Native endpoint

Through the native Instasent API, this operation is `GET /project/:project/specs/events/:eventType` (base URL `https://api.instasent.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event-parameter-specs.md) for the provider-specific parameters and requirements.

