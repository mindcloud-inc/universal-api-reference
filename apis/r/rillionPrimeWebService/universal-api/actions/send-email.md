# Rillion Prime Web Service: Send Email

Send an email through Rillion Prime. Side-effectful — Prime delivers the email to its recipients.

```
POST https://connect.mindcloud.co/v2/universal/apps/rillionPrimeWebService/actions/send-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rillion Prime Web Service `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rillionPrimeWebService/actions/send-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "messageItem": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rillionPrimeWebService/actions/send-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "messageItem": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `messageItem` | object | yes | Fill in the fields below, or use Use Variables ({}) on this object to map the whole payload from a previous step. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `messageItem.emailFrom` | string | no |  |
| `messageItem.emailTo` | string | no |  |
| `messageItem.emailCc` | string | no |  |
| `messageItem.subject` | string | no |  |
| `messageItem.message` | string | no |  |
| `messageItem.source` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Rillion Prime Web Service API returns.

## Native endpoint

Through the native Rillion Prime Web Service API, this operation is `POST` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-email.md) for the provider-specific parameters and requirements.

