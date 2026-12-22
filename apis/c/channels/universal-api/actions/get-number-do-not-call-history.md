# Channels: Get Number Do Not Call History

Retrieves do-not-call history for a phone number in Channels.

```
POST https://connect.mindcloud.co/v2/universal/apps/channels/actions/get-number-do-not-call-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Channels `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/channels/actions/get-number-do-not-call-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "msisdn": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/channels/actions/get-number-do-not-call-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "msisdn": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `msisdn` | string | yes | Phone number whose Do Not Call List history should be returned. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "": [
        {
          "eventDate": "2026-05-07T12:00:00.000Z",
          "msisdn": "string",
          "status": "string",
          "userId": 1,
          "username": "Ava Chen"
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
| `[].eventDate` | date |  |
| `[].msisdn` | string |  |
| `[].status` | string |  |
| `[].userId` | number |  |
| `[].username` | string |  |

## Native endpoint

Through the native Channels API, this operation is `GET /api/v1/dnclist/{msisdn}` (base URL `https://api.channels.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-number-do-not-call-history.md) for the provider-specific parameters and requirements.

