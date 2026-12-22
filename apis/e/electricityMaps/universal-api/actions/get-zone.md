# Electricity Maps: Get Zone



```
POST https://connect.mindcloud.co/v2/universal/apps/electricityMaps/actions/get-zone/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Electricity Maps `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/electricityMaps/actions/get-zone/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "zone": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/electricityMaps/actions/get-zone/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "zone": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `zone` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "countryCode": "string",
      "countryName": "Ava Chen",
      "isCommerciallyAvailable": true,
      "subZoneKeys": [
        "string"
      ],
      "tier": "string",
      "zoneKey": "string",
      "zoneName": "Ava Chen",
      "zoneParentKey": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countryCode` | string |  |
| `countryName` | string |  |
| `isCommerciallyAvailable` | boolean |  |
| `subZoneKeys` | array |  |
| `tier` | string |  |
| `zoneKey` | string |  |
| `zoneName` | string |  |
| `zoneParentKey` | string |  |

## Native endpoint

Through the native Electricity Maps API, this operation is `GET /zone` (base URL `https://api.electricitymaps.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-zone.md) for the provider-specific parameters and requirements.

