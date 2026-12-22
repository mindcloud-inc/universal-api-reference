# Documenso: Get Field

Retrieves a field from Documenso.

```
POST https://connect.mindcloud.co/v2/universal/apps/documenso/actions/get-field/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Documenso `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documenso/actions/get-field/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fieldId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documenso/actions/get-field/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fieldId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fieldId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "envelopeId": "string",
      "envelopeItemId": "string",
      "fieldMeta": {},
      "height": "string",
      "id": 1,
      "inserted": true,
      "page": 1,
      "positionX": "string",
      "positionY": "string",
      "recipientId": 1,
      "secondaryId": "string",
      "type": "string",
      "width": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `envelopeId` | string |  |
| `envelopeItemId` | string |  |
| `fieldMeta` | object |  |
| `height` | string |  |
| `id` | number |  |
| `inserted` | boolean |  |
| `page` | number |  |
| `positionX` | string |  |
| `positionY` | string |  |
| `recipientId` | number |  |
| `secondaryId` | string |  |
| `type` | string |  |
| `width` | string |  |

## Native endpoint

Through the native Documenso API, this operation is `GET /envelope/field/:fieldId` (base URL `https://app.documenso.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-field.md) for the provider-specific parameters and requirements.

