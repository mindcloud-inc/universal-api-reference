# Zillow MLS Data: Get property (OData)

Retrieves a property record from Zillow MLS Data using OData.

```
POST https://connect.mindcloud.co/v2/universal/apps/zillowMLSData/actions/get-property-o-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zillow MLS Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zillowMLSData/actions/get-property-o-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dataset": "string",
    "listingKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zillowMLSData/actions/get-property-o-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dataset": "string",
      "listingKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dataset` | string | yes | Bridge dataset code that contains the OData property. |
| `listingKey` | string | yes | OData property identifier from Bridge. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "BathroomsTotalDecimal": 1,
      "BathroomsTotalInteger": 1,
      "BedroomsTotal": 1,
      "City": "string",
      "ListAgentFullName": "Ava Chen",
      "ListingKey": "string",
      "ListOfficeName": "Ava Chen",
      "ListPrice": 1,
      "LivingArea": 1,
      "MlsStatus": "string",
      "ModificationTimestamp": "2026-05-07T12:00:00.000Z",
      "OriginatingSystemName": "Ava Chen",
      "PostalCode": "string",
      "PropertyType": "string",
      "StandardStatus": "string",
      "StateOrProvince": "string",
      "UnparsedAddress": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `BathroomsTotalDecimal` | number | Decimal bathroom count. |
| `BathroomsTotalInteger` | number | Integer bathroom count. |
| `BedroomsTotal` | number | Total bedrooms. |
| `City` | string | Listing city. |
| `ListAgentFullName` | string | Listing agent full name. |
| `ListingKey` | string | Primary listing key. |
| `ListOfficeName` | string | Listing office name. |
| `ListPrice` | number | Current list price. |
| `LivingArea` | number | Living area. |
| `MlsStatus` | string | MLS status. |
| `ModificationTimestamp` | date | Last listing modification timestamp. |
| `OriginatingSystemName` | string | Originating system name. |
| `PostalCode` | string | Listing postal code. |
| `PropertyType` | string | Property type. |
| `StandardStatus` | string | Standardized listing status. |
| `StateOrProvince` | string | Listing state or province. |
| `UnparsedAddress` | string | Full unparsed street address. |

## Native endpoint

Through the native Zillow MLS Data API, this operation is `GET /OData/:dataset/Properties(':listingKey')` (base URL `https://api.bridgedataoutput.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-property-o-data.md) for the provider-specific parameters and requirements.

