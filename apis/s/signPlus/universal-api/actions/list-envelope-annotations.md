# Sign.Plus: List Envelope Annotations



```
POST https://connect.mindcloud.co/v2/universal/apps/signPlus/actions/list-envelope-annotations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sign.Plus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signPlus/actions/list-envelope-annotations/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signPlus/actions/list-envelope-annotations/run', {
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
      "checkbox": {},
      "datetime": {},
      "document_id": "string",
      "height": 1,
      "id": "string",
      "initials": {},
      "page": 1,
      "recipient_id": "string",
      "required": true,
      "signature": {},
      "text": {},
      "type": "string",
      "width": 1,
      "x": 1,
      "y": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `checkbox` | object |  |
| `datetime` | object |  |
| `document_id` | string |  |
| `height` | number |  |
| `id` | string |  |
| `initials` | object |  |
| `page` | number |  |
| `recipient_id` | string |  |
| `required` | boolean |  |
| `signature` | object |  |
| `text` | object |  |
| `type` | string |  |
| `width` | number |  |
| `x` | number |  |
| `y` | number |  |

## Native endpoint

Through the native Sign.Plus API, this operation is `GET /envelope/:envelope_id/annotations` (base URL `https://restapi.sign.plus/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-envelope-annotations.md) for the provider-specific parameters and requirements.

