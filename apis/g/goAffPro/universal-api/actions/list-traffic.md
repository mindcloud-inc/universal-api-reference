# GoAffPro: List Traffic

Retrieves affiliate traffic data from GoAffPro.

```
POST https://connect.mindcloud.co/v2/universal/apps/goAffPro/actions/list-traffic/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoAffPro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goAffPro/actions/list-traffic/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fields[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goAffPro/actions/list-traffic/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fields[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `affiliateId` | string | no | Only return traffic for this affiliate ID. |
| `fields[]` | array<string> | yes | Fields to include in returned traffic records. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "affiliateId": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "ipAddress": "string",
      "landingPage": "string",
      "referringPage": "string",
      "userAgent": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `affiliateId` | number |  |
| `createdAt` | date |  |
| `id` | number |  |
| `ipAddress` | string |  |
| `landingPage` | string |  |
| `referringPage` | string |  |
| `userAgent` | string |  |

## Native endpoint

Through the native GoAffPro API, this operation is `GET /admin/traffic` (base URL `https://api.goaffpro.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-traffic.md) for the provider-specific parameters and requirements.

