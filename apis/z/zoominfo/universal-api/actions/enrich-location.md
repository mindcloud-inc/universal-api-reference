# Zoominfo: Enrich Location

Enriches a location with ZoomInfo data.

```
POST https://connect.mindcloud.co/v2/universal/apps/zoominfo/actions/enrich-location/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoominfo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zoominfo/actions/enrich-location/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zoominfo/actions/enrich-location/run', {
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
| `companyId` | string | no | The id of the parent company for which you want to find locations |

## Response

```json
{
  "success": true,
  "data": [
    {
      "city": "string",
      "company": {
        "addressStatus": "string",
        "id": 1,
        "locationEmployeeCount": 1,
        "locationName": "Ava Chen",
        "subUnitType": "string"
      },
      "country": "string",
      "fax": "string",
      "phone": "string",
      "state": "string",
      "street": "string",
      "zipCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `city` | string |  |
| `company.addressStatus` | string |  |
| `company.id` | number |  |
| `company.locationEmployeeCount` | number |  |
| `company.locationName` | string |  |
| `company.subUnitType` | string |  |
| `country` | string |  |
| `fax` | string |  |
| `phone` | string |  |
| `state` | string |  |
| `street` | string |  |
| `zipCode` | string |  |

## Native endpoint

Through the native Zoominfo API, this operation is `POST enrich/location` (base URL `https://api.zoominfo.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/enrich-location.md) for the provider-specific parameters and requirements.

