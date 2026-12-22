# Documenso: Get Recipient

Retrieves a recipient from Documenso.

```
POST https://connect.mindcloud.co/v2/universal/apps/documenso/actions/get-recipient/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Documenso `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documenso/actions/get-recipient/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "recipientId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documenso/actions/get-recipient/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "recipientId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `recipientId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "envelopeId": "string",
      "fields": [
        {}
      ],
      "id": 1,
      "name": "Ava Chen",
      "readStatus": "string",
      "role": "string",
      "sendStatus": "string",
      "signingOrder": 1,
      "signingStatus": "string",
      "token": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `envelopeId` | string |  |
| `fields` | array<object> |  |
| `id` | number |  |
| `name` | string |  |
| `readStatus` | string |  |
| `role` | string |  |
| `sendStatus` | string |  |
| `signingOrder` | number |  |
| `signingStatus` | string |  |
| `token` | string |  |

## Native endpoint

Through the native Documenso API, this operation is `GET /envelope/recipient/:recipientId` (base URL `https://app.documenso.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-recipient.md) for the provider-specific parameters and requirements.

