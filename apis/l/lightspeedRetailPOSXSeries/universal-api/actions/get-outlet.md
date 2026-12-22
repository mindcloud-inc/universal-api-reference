# Lightspeed Retail POS (X-Series): Get Outlet

Retrieves an outlet from Lightspeed Retail POS (X-Series).

```
POST https://connect.mindcloud.co/v2/universal/apps/lightspeedRetailPOSXSeries/actions/get-outlet/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lightspeed Retail POS (X-Series) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightspeedRetailPOSXSeries/actions/get-outlet/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "outletId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lightspeedRetailPOSXSeries/actions/get-outlet/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "outletId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `outletId` | string | yes | The Lightspeed outlet ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": "string",
      "currency": "string",
      "currencySymbol": "string",
      "defaultTaxId": "string",
      "deletedAt": "string",
      "displayPrices": "string",
      "email": "ava@example.com",
      "id": "string",
      "latitude": "string",
      "longitude": "string",
      "name": "Ava Chen",
      "phone": "string",
      "physicalAddress1": "string",
      "physicalAddress2": "string",
      "physicalCity": "string",
      "physicalCountryId": "string",
      "physicalPostcode": "string",
      "physicalState": "string",
      "physicalSuburb": "string",
      "timeZone": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes` | string |  |
| `currency` | string |  |
| `currencySymbol` | string |  |
| `defaultTaxId` | string |  |
| `deletedAt` | string |  |
| `displayPrices` | string |  |
| `email` | string |  |
| `id` | string |  |
| `latitude` | string |  |
| `longitude` | string |  |
| `name` | string |  |
| `phone` | string |  |
| `physicalAddress1` | string |  |
| `physicalAddress2` | string |  |
| `physicalCity` | string |  |
| `physicalCountryId` | string |  |
| `physicalPostcode` | string |  |
| `physicalState` | string |  |
| `physicalSuburb` | string |  |
| `timeZone` | string |  |
| `version` | string |  |

## Native endpoint

Through the native Lightspeed Retail POS (X-Series) API, this operation is `GET /api/2.0/outlets/:outlet_id` (base URL `https://{{credentials.authorizeRequest.domain_prefix}}.retail.lightspeed.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-outlet.md) for the provider-specific parameters and requirements.

