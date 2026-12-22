# smsmode: Send RCS Message



```
POST https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/send-rcs-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a smsmode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/send-rcs-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": "string",
    "campaignId": "string",
    "recipient": {},
    "body": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/send-rcs-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelId": "string",
      "campaignId": "string",
      "recipient": {},
      "body": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channelId` | string | yes | Channel ID path parameter from the smsmode API route. |
| `campaignId` | string | yes | Campaign ID path parameter from the smsmode API route. |
| `recipient` | object | yes | Recipient request body field documented by the smsmode API. |
| `body` | object | yes | Body request body field documented by the smsmode API. |
| `from` | string | no | Sender request body field documented by the smsmode API. |
| `sentDate` | date | no | Send Date request body field documented by the smsmode API. |
| `validity` | object | no | Validity request body field documented by the smsmode API. |
| `refClient` | string | no | Client Reference request body field documented by the smsmode API. |
| `callbackUrlStatus` | string | no | Status Callback URL request body field documented by the smsmode API. |
| `callbackUrlMo` | string | no | MO Callback URL request body field documented by the smsmode API. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "body": {
        "type": "string"
      },
      "callbackUrlMo": "https://example.com",
      "callbackUrlStatus": "https://example.com",
      "from": "string",
      "recipient": {
        "to": "string"
      },
      "refClient": "string",
      "sentDate": "2026-05-07T12:00:00.000Z",
      "validity": {
        "amount": 1,
        "timeUnit": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `body.type` | string |  |
| `callbackUrlMo` | string |  |
| `callbackUrlStatus` | string |  |
| `from` | string |  |
| `recipient.to` | string |  |
| `refClient` | string |  |
| `sentDate` | date |  |
| `validity.amount` | number |  |
| `validity.timeUnit` | string |  |

## Native endpoint

Through the native smsmode API, this operation is `POST rcs/v1/channels/:channelId/campaigns/:campaignId/messages` (base URL `https://rest.smsmode.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-rcs-message.md) for the provider-specific parameters and requirements.

