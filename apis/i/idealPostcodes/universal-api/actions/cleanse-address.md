# Ideal Postcodes: Cleanse Address

Finds the closest matching address in Ideal Postcodes.

```
POST https://connect.mindcloud.co/v2/universal/apps/idealPostcodes/actions/cleanse-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ideal Postcodes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/idealPostcodes/actions/cleanse-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "10 Downing Street, London, SW1A 2BN"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/idealPostcodes/actions/cleanse-address/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "10 Downing Street, London, SW1A 2BN"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Freeform address input to cleanse. Default: `10 Downing Street, London, SW1A 2BN`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `postcode` | string | no | Optional postcode for the address. |
| `postTown` | string | no | Optional town or city component for the address. |
| `county` | string | no | Optional county or state component for the address. |
| `context` | string | no | Country context to use when cleansing the address, for example GBR. |
| `tags` | string | no | Comma-separated tags used to annotate the request context. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "confidence": 1,
      "count": 1,
      "fit": 1,
      "localityMatch": "string",
      "match": {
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
      },
      "organisationMatch": "string",
      "postcodeMatch": "string",
      "postTownMatch": "string",
      "premiseMatch": "string",
      "query": "string",
      "thoroughfareMatch": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `confidence` | number |  |
| `count` | number |  |
| `fit` | number |  |
| `localityMatch` | string |  |
| `match.administrativeCounty` | string |  |
| `match.buildingName` | string |  |
| `match.buildingNumber` | string |  |
| `match.country` | string |  |
| `match.countryIso` | string |  |
| `match.countryIso2` | string |  |
| `match.county` | string |  |
| `match.countyCode` | string |  |
| `match.dataset` | string |  |
| `match.deliveryPointSuffix` | string |  |
| `match.departmentName` | string |  |
| `match.dependantLocality` | string |  |
| `match.dependantThoroughfare` | string |  |
| `match.district` | string |  |
| `match.doubleDependantLocality` | string |  |
| `match.eastings` | number |  |
| `match.id` | string |  |
| `match.language` | string |  |
| `match.latitude` | number |  |
| `match.line1` | string |  |
| `match.line2` | string |  |
| `match.line3` | string |  |
| `match.longitude` | number |  |
| `match.northings` | number |  |
| `match.organisationName` | string |  |
| `match.poBox` | string |  |
| `match.postalCounty` | string |  |
| `match.postcode` | string |  |
| `match.postcodeInward` | string |  |
| `match.postcodeOutward` | string |  |
| `match.postcodeType` | string |  |
| `match.postTown` | string |  |
| `match.premise` | string |  |
| `match.subBuildingName` | string |  |
| `match.suOrganisationIndicator` | string |  |
| `match.thoroughfare` | string |  |
| `match.traditionalCounty` | string |  |
| `match.udprn` | number |  |
| `match.umprn` | string |  |
| `match.uprn` | string |  |
| `match.ward` | string |  |
| `organisationMatch` | string |  |
| `postcodeMatch` | string |  |
| `postTownMatch` | string |  |
| `premiseMatch` | string |  |
| `query` | string |  |
| `thoroughfareMatch` | string |  |

## Native endpoint

Through the native Ideal Postcodes API, this operation is `POST /cleanse/addresses` (base URL `https://api.ideal-postcodes.co.uk/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cleanse-address.md) for the provider-specific parameters and requirements.

