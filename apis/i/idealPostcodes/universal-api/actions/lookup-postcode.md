# Ideal Postcodes: Lookup Postcode

Retrieves addresses from Ideal Postcodes for a UK postcode.

```
POST https://connect.mindcloud.co/v2/universal/apps/idealPostcodes/actions/lookup-postcode/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ideal Postcodes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/idealPostcodes/actions/lookup-postcode/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "postcode": "SW1A 2AA"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/idealPostcodes/actions/lookup-postcode/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "postcode": "SW1A 2AA"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `postcode` | string | yes | UK postcode to look up. Default: `SW1A 2AA`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | string | no | Comma-separated whitelist of address fields to return. |
| `page` | number | no | Zero-indexed page of results to return. |
| `tags` | string | no | Comma-separated tags to associate with the lookup. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "administrativeCounty": "string",
      "buildingName": "Ava Chen",
      "buildingNumber": "string",
      "country": "string",
      "countryIso": "string",
      "countryIso2": "string",
      "county": "string",
      "countyCode": "string",
      "dataset": "string",
      "deliveryPointSuffix": "string",
      "departmentName": "Ava Chen",
      "dependantLocality": "string",
      "dependantThoroughfare": "string",
      "district": "string",
      "doubleDependantLocality": "string",
      "eastings": 1,
      "id": "string",
      "language": "string",
      "latitude": 1,
      "line1": "string",
      "line2": "string",
      "line3": "string",
      "longitude": 1,
      "northings": 1,
      "organisationName": "Ava Chen",
      "poBox": "string",
      "postalCounty": "string",
      "postcode": "string",
      "postcodeInward": "string",
      "postcodeOutward": "string",
      "postcodeType": "string",
      "postTown": "string",
      "premise": "string",
      "subBuildingName": "Ava Chen",
      "suOrganisationIndicator": "string",
      "thoroughfare": "string",
      "traditionalCounty": "string",
      "udprn": 1,
      "umprn": "string",
      "uprn": "string",
      "ward": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `administrativeCounty` | string |  |
| `buildingName` | string |  |
| `buildingNumber` | string |  |
| `country` | string |  |
| `countryIso` | string |  |
| `countryIso2` | string |  |
| `county` | string |  |
| `countyCode` | string |  |
| `dataset` | string |  |
| `deliveryPointSuffix` | string |  |
| `departmentName` | string |  |
| `dependantLocality` | string |  |
| `dependantThoroughfare` | string |  |
| `district` | string |  |
| `doubleDependantLocality` | string |  |
| `eastings` | number |  |
| `id` | string |  |
| `language` | string |  |
| `latitude` | number |  |
| `line1` | string |  |
| `line2` | string |  |
| `line3` | string |  |
| `longitude` | number |  |
| `northings` | number |  |
| `organisationName` | string |  |
| `poBox` | string |  |
| `postalCounty` | string |  |
| `postcode` | string |  |
| `postcodeInward` | string |  |
| `postcodeOutward` | string |  |
| `postcodeType` | string |  |
| `postTown` | string |  |
| `premise` | string |  |
| `subBuildingName` | string |  |
| `suOrganisationIndicator` | string |  |
| `thoroughfare` | string |  |
| `traditionalCounty` | string |  |
| `udprn` | number |  |
| `umprn` | string |  |
| `uprn` | string |  |
| `ward` | string |  |

## Native endpoint

Through the native Ideal Postcodes API, this operation is `GET /postcodes/:postcode` (base URL `https://api.ideal-postcodes.co.uk/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-postcode.md) for the provider-specific parameters and requirements.

