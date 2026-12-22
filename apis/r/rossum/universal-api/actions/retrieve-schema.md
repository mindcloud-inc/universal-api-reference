# Rossum: Retrieve Schema

Retrieves a schema from Rossum.

```
POST https://connect.mindcloud.co/v2/universal/apps/rossum/actions/retrieve-schema/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rossum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rossum/actions/retrieve-schema/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "schemaID": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rossum/actions/retrieve-schema/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "schemaID": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `schemaID` | number | yes | ID of the schema to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": [
        {
          "category": "string",
          "children": [
            {
              "category": "string",
              "constraints": {
                "required": true
              },
              "defaultValue": {},
              "id": "string",
              "label": "string",
              "type": "string",
              "uiConfiguration": {
                "edit": "string",
                "type": "string"
              }
            }
          ],
          "icon": {},
          "id": "string",
          "label": "string"
        }
      ],
      "id": 1,
      "modifiedAt": "string",
      "modifiedBy": "string",
      "name": "Ava Chen",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content[].category` | string |  |
| `content[].children[].category` | string |  |
| `content[].children[].constraints.required` | boolean |  |
| `content[].children[].defaultValue` | object |  |
| `content[].children[].id` | string |  |
| `content[].children[].label` | string |  |
| `content[].children[].type` | string |  |
| `content[].children[].uiConfiguration.edit` | string |  |
| `content[].children[].uiConfiguration.type` | string |  |
| `content[].icon` | object |  |
| `content[].id` | string |  |
| `content[].label` | string |  |
| `id` | number |  |
| `modifiedAt` | string |  |
| `modifiedBy` | string |  |
| `name` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Rossum API, this operation is `GET /schemas/:schemaID` (base URL `https://mindcloud.rossum.app/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-schema.md) for the provider-specific parameters and requirements.

