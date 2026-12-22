# Open Charge Map: Get Reference Data By Country ID



```
POST https://connect.mindcloud.co/v2/universal/apps/openChargeMap/actions/get-reference-data-by-country-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Open Charge Map `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openChargeMap/actions/get-reference-data-by-country-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "countryId": "2"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openChargeMap/actions/get-reference-data-by-country-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "countryId": "2"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `countryId` | string | yes | Optional numeric country ID filter for Open Charge Map reference data. Default: `2`. Example: `2`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ChargePoint": {},
      "ChargerTypes": [
        {}
      ],
      "CheckinStatusTypes": [
        {}
      ],
      "ConnectionTypes": [
        {}
      ],
      "Countries": [
        {}
      ],
      "CurrentTypes": [
        {}
      ],
      "Operators": [
        {}
      ],
      "StatusTypes": [
        {}
      ],
      "UsageTypes": [
        {}
      ],
      "UserCommentTypes": [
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
| `ChargePoint` | object |  |
| `ChargerTypes` | array<object> |  |
| `CheckinStatusTypes` | array<object> |  |
| `ConnectionTypes` | array<object> |  |
| `Countries` | array<object> |  |
| `CurrentTypes` | array<object> |  |
| `Operators` | array<object> |  |
| `StatusTypes` | array<object> |  |
| `UsageTypes` | array<object> |  |
| `UserCommentTypes` | array<object> |  |

## Native endpoint

Through the native Open Charge Map API, this operation is `GET /referencedata` (base URL `https://api.openchargemap.io/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-reference-data-by-country-id.md) for the provider-specific parameters and requirements.

