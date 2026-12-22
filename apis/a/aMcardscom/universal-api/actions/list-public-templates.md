# AMcards.com: List Public Templates

Retrieves public card templates from AMcards.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/aMcardscom/actions/list-public-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AMcards.com `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aMcardscom/actions/list-public-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aMcardscom/actions/list-public-templates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `categoryId` | number | no | Filter public templates by category ID. |
| `nameContains` | string | no | Filter public templates whose name contains the given text. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": [
        "string"
      ],
      "deprecated": true,
      "envelopeFont": {},
      "envelopeSpecialMessage": {},
      "hasMessageOnDefaultPanel": "string",
      "id": 1,
      "isBlast": true,
      "lastModified": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "nameWithGifts": "Ava Chen",
      "resourceUri": "string",
      "thumbnail": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category[]` | string<string> |  |
| `deprecated` | boolean |  |
| `envelopeFont` | object |  |
| `envelopeSpecialMessage` | object |  |
| `hasMessageOnDefaultPanel` | string |  |
| `id` | number |  |
| `isBlast` | boolean |  |
| `lastModified` | date |  |
| `name` | string |  |
| `nameWithGifts` | string |  |
| `resourceUri` | string |  |
| `thumbnail` | string |  |

## Native endpoint

Through the native AMcards.com API, this operation is `GET /publictemplate/` (base URL `https://amcards.com/.api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-public-templates.md) for the provider-specific parameters and requirements.

