# Sign.Plus: List Envelope Documents



```
POST https://connect.mindcloud.co/v2/universal/apps/signPlus/actions/list-envelope-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sign.Plus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signPlus/actions/list-envelope-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "envelopeId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signPlus/actions/list-envelope-documents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "envelopeId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `envelopeId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "documents": [
        {
          "filename": "Ava Chen",
          "id": "string",
          "name": "Ava Chen",
          "page_count": 1,
          "pages": [
            {
              "height": 1,
              "width": 1
            }
          ]
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `documents` | array<object> |  |
| `documents[].filename` | string |  |
| `documents[].id` | string |  |
| `documents[].name` | string |  |
| `documents[].page_count` | number |  |
| `documents[].pages` | array<object> |  |
| `documents[].pages[].height` | number |  |
| `documents[].pages[].width` | number |  |

## Native endpoint

Through the native Sign.Plus API, this operation is `GET /envelope/:envelope_id/documents` (base URL `https://restapi.sign.plus/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-envelope-documents.md) for the provider-specific parameters and requirements.

