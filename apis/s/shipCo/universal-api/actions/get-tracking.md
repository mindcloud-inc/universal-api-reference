# Ship&Co: Get Tracking



```
POST https://connect.mindcloud.co/v2/universal/apps/shipCo/actions/get-tracking/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ship&Co `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shipCo/actions/get-tracking/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "carrier": "string",
    "trackingNumber": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shipCo/actions/get-tracking/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "carrier": "string",
      "trackingNumber": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `carrier` | string | yes | Carrier code such as dhl, ups, fedex, japanpost, sagawa, yamato, or yuupack. |
| `trackingNumber` | string | yes | Carrier tracking number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "carrier": "string",
      "events": [
        {}
      ],
      "status": "string",
      "tracking_number": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `carrier` | string |  |
| `events` | array<object> |  |
| `status` | string |  |
| `tracking_number` | string |  |

## Native endpoint

Through the native Ship&Co API, this operation is `GET /tracking/:carrier/:trackingNumber` (base URL `https://api.shipandco.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tracking.md) for the provider-specific parameters and requirements.

