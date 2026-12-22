# Doppler Marketing Automation: Get Subscriber

Retrieves a subscriber from Doppler Marketing Automation.

```
POST https://connect.mindcloud.co/v2/universal/apps/dopplerMarketingAutomation/actions/get-subscriber/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Doppler Marketing Automation `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dopplerMarketingAutomation/actions/get-subscriber/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "subscriber@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dopplerMarketingAutomation/actions/get-subscriber/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "subscriber@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | Subscriber email address. Example: `subscriber@example.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_links": [
        {}
      ],
      "belongsToLists": [
        "string"
      ],
      "canBeReactivated": true,
      "email": "ava@example.com",
      "fields": [
        {}
      ],
      "isBeingReactivated": true,
      "manualUnsubscriptionReason": "string",
      "score": 1,
      "status": "string",
      "unsubscribedDate": "2026-05-07T12:00:00.000Z",
      "unsubscriptionComment": "string",
      "unsubscriptionType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_links` | array<object> |  |
| `belongsToLists` | array<string> |  |
| `canBeReactivated` | boolean |  |
| `email` | string |  |
| `fields` | array<object> |  |
| `isBeingReactivated` | boolean |  |
| `manualUnsubscriptionReason` | string |  |
| `score` | number |  |
| `status` | string |  |
| `unsubscribedDate` | date |  |
| `unsubscriptionComment` | string |  |
| `unsubscriptionType` | string |  |

## Native endpoint

Through the native Doppler Marketing Automation API, this operation is `GET /accounts/:accountName/subscribers/:email` (base URL `https://restapi.fromdoppler.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-subscriber.md) for the provider-specific parameters and requirements.

