# Recreation.gov: Update Facility

Updates an existing facility in Recreation.gov.

```
POST https://connect.mindcloud.co/v2/universal/apps/recreationgov/actions/update-facility/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recreation.gov `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recreationgov/actions/update-facility/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1,
    "name": "Ava Chen",
    "description": "string",
    "directions": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recreationgov/actions/update-facility/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1,
      "name": "Ava Chen",
      "name": "Ava Chen",
      "description": "string",
      "description": "string",
      "directions": "string",
      "directions": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes |  |
| `orgId` | number | no |  |
| `orgId` | number | no |  |
| `recAreaId` | number | no |  |
| `recAreaId` | number | no |  |
| `orgRefId` | string | no |  |
| `orgRefId` | string | no |  |
| `name` | string | yes |  |
| `name` | string | yes |  |
| `description` | string | yes |  |
| `description` | string | yes |  |
| `typeDescription` | string | no |  |
| `typeDescription` | string | no |  |
| `feeDescription` | string | no |  |
| `feeDescription` | string | no |  |
| `directions` | string | yes |  |
| `directions` | string | yes |  |
| `accessibilityText` | string | no |  |
| `accessibilityText` | string | no |  |
| `phone` | string | no |  |
| `phone` | string | no |  |
| `email` | string | no |  |
| `email` | string | no |  |
| `reservationUrl` | string | no |  |
| `reservationUrl` | string | no |  |
| `mapUrl` | string | no |  |
| `mapUrl` | string | no |  |
| `adaAccess` | string | no |  |
| `adaAccess` | string | no |  |
| `longitude` | number | no |  |
| `longitude` | number | no |  |
| `latitude` | number | no |  |
| `latitude` | number | no |  |
| `stayLimit` | string | no |  |
| `stayLimit` | string | no |  |
| `enabled` | boolean | no |  |
| `enabled` | boolean | no |  |
| `reservable` | boolean | no |  |
| `reservable` | boolean | no |  |
| `keywords` | string | no |  |
| `keywords` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "MESSAGE": "string",
      "STATUSCODE": 1,
      "SUCCESS": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `MESSAGE` | string |  |
| `STATUSCODE` | number |  |
| `SUCCESS` | boolean |  |

## Native endpoint

Through the native Recreation.gov API, this operation is `PUT /facilities/{id}` (base URL `https://ridb.recreation.gov/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-facility.md) for the provider-specific parameters and requirements.

