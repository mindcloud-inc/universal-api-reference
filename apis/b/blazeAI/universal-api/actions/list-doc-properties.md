# Blaze AI: List Doc Properties

Retrieves document properties from Blaze AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/blazeAI/actions/list-doc-properties/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Blaze AI `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blazeAI/actions/list-doc-properties/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspace_id": "994619",
    "doc_id": "4981633"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blazeAI/actions/list-doc-properties/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspace_id": "994619",
      "doc_id": "4981633"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspace_id` | number | yes | Blaze workspace ID. Default: `994619`. |
| `doc_id` | number | yes | Blaze document ID. Default: `4981633`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "id": 1,
          "property": {
            "defaultForArticles": true,
            "id": 1,
            "name": "Ava Chen",
            "type": "string"
          },
          "value": "string"
        }
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].id` | number |  |
| `data[].property.defaultForArticles` | boolean |  |
| `data[].property.id` | number |  |
| `data[].property.name` | string |  |
| `data[].property.type` | string |  |
| `data[].value` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Blaze AI API, this operation is `GET /api/v1/w/:workspace_id/docs/:doc_id/properties` (base URL `https://api.blaze.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-doc-properties.md) for the provider-specific parameters and requirements.

