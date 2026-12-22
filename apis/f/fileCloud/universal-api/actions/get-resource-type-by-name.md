# FileCloud: Get Resource Type by Name

Retrieves a resource type from FileCloud by name.

```
POST https://connect.mindcloud.co/v2/universal/apps/fileCloud/actions/get-resource-type-by-name/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FileCloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fileCloud/actions/get-resource-type-by-name/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fileCloud/actions/get-resource-type-by-name/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Resource type name. Verified values include User and Group. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "endpoint": "string",
      "id": "string",
      "meta": {},
      "name": "Ava Chen",
      "schema": "string",
      "schemaExtensions": [
        {}
      ],
      "schemas": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `endpoint` | string |  |
| `id` | string |  |
| `meta` | object |  |
| `name` | string |  |
| `schema` | string |  |
| `schemaExtensions` | array<object> |  |
| `schemas` | array<string> |  |

## Native endpoint

Through the native FileCloud API, this operation is `GET /scim/ResourceTypes/:name` (base URL `https://mindcloud.filecloudtrial.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-resource-type-by-name.md) for the provider-specific parameters and requirements.

