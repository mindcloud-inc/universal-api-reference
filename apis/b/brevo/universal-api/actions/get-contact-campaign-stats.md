# Brevo: Get Contact Campaign Stats



```
POST https://connect.mindcloud.co/v2/universal/apps/brevo/actions/get-contact-campaign-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brevo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brevo/actions/get-contact-campaign-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brevo/actions/get-contact-campaign-stats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | string | yes | The email address or contact id. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clicked": 1,
      "messagesSent": 1,
      "opened": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clicked` | number | The number of clicks. |
| `messagesSent` | number | The number of messages sent to the contact. |
| `opened` | number | The number of opens. |

## Native endpoint

Through the native Brevo API, this operation is `GET /v3/contacts/:identifier/campaignStats` (base URL `https://api.brevo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact-campaign-stats.md) for the provider-specific parameters and requirements.

