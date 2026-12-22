# OTO: Check Coverage

Checks delivery coverage in the OTO API.

```
POST https://connect.mindcloud.co/v2/universal/apps/oTO/actions/check-coverage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OTO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oTO/actions/check-coverage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lat": "string",
    "lon": "string",
    "city": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oTO/actions/check-coverage/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lat": "string",
      "lon": "string",
      "city": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lat` | string | yes | Delivery latitude to check. |
| `lon` | string | yes | Delivery longitude to check. |
| `city` | string | yes | City name used in the coverage lookup. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "branchCoverage": true,
      "bulletDelivery": true,
      "courierDelivery": true,
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `branchCoverage` | boolean |  |
| `bulletDelivery` | boolean |  |
| `courierDelivery` | boolean |  |
| `success` | boolean |  |

## Native endpoint

Through the native OTO API, this operation is `POST /checkCoverage` (base URL `https://api.tryoto.com/rest/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-coverage.md) for the provider-specific parameters and requirements.

