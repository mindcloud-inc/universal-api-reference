# Quentn: Retrieve Email



```
POST https://connect.mindcloud.co/v2/universal/apps/quentn/actions/retrieve-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quentn `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quentn/actions/retrieve-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email_id": "123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quentn/actions/retrieve-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email_id": "123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email_id` | number | yes | The numeric Quentn email id to retrieve. Example: `123`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bodyHtml": "string",
      "bodyText": "string",
      "context": "string",
      "id": "string",
      "senderId": 1,
      "subject": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bodyHtml` | string |  |
| `bodyText` | string |  |
| `context` | string |  |
| `id` | string |  |
| `senderId` | number |  |
| `subject` | string |  |

## Native endpoint

Through the native Quentn API, this operation is `GET /mail/:email_id` (base URL `https://tbg6y3.us-1.quentn.com/public/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-email.md) for the provider-specific parameters and requirements.

