# Trolley: Get Recipient Verifications

Retrieves recipient verification results from Trolley.

```
POST https://connect.mindcloud.co/v2/universal/apps/trolley/actions/get-recipient-verifications/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Trolley `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trolley/actions/get-recipient-verifications/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trolley/actions/get-recipient-verifications/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `recipientId` | string | no | Recipient ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "business": [
        {}
      ],
      "individual": [
        {}
      ],
      "ok": true,
      "phone": [
        {}
      ],
      "watchlist": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `business` | array<object> |  |
| `individual` | array<object> |  |
| `ok` | boolean |  |
| `phone` | array<object> |  |
| `watchlist` | array<object> |  |

## Native endpoint

Through the native Trolley API, this operation is `POST /v1/verifications/get` (base URL `https://api.trolley.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-recipient-verifications.md) for the provider-specific parameters and requirements.

