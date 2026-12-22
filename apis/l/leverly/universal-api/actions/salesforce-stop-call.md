# Leverly: Salesforce Stop Call



```
POST https://connect.mindcloud.co/v2/universal/apps/leverly/actions/salesforce-stop-call/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leverly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leverly/actions/salesforce-stop-call/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "phone": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leverly/actions/salesforce-stop-call/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "phone": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Salesforce lead ID sent in the outbound message. |
| `phone` | string | yes | Lead primary phone number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "soapenv:Envelope": {
        "soapenv:Body": {
          "notifications": {
            "Ack": "string"
          }
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `soapenv:Envelope.soapenv:Body.notifications.Ack` | string | SOAP acknowledgment returned by Leverly for the Salesforce stop-call notification. |

## Native endpoint

Through the native Leverly API, this operation is `POST /salesforce/unpark` (base URL `https://app.leverly.com/main`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/salesforce-stop-call.md) for the provider-specific parameters and requirements.

