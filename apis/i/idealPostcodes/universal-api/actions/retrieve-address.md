# Ideal Postcodes: Retrieve Address

Retrieves a US address from Ideal Postcodes by address ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/idealPostcodes/actions/retrieve-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ideal Postcodes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/idealPostcodes/actions/retrieve-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "address": "usps_V118834572|310||3191"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/idealPostcodes/actions/retrieve-address/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "address": "usps_V118834572|310||3191"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `address` | string | yes | Address suggestion ID to retrieve in US format. Default: `usps_V118834572\|310\|\|3191`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tags` | string | no | Comma-separated tags to associate with the retrieval request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addressSecondaryAbbreviation": "string",
      "baseAlternateCode": "string",
      "buildingOrFirmName": "Ava Chen",
      "carrierRouteId": "string",
      "carrierRouteRateSortation": "string",
      "city": "string",
      "cityAbbreviation": "string",
      "cityStateMailingNameIndicator": "ava@example.com",
      "cityStateNameFacilityCode": "Ava Chen",
      "congressionalDistrictNumber": 1,
      "country": "string",
      "countryIso": "string",
      "countryIso2": "string",
      "county": "string",
      "countyNumber": 1,
      "dataset": "string",
      "financeNumber": 1,
      "governmentBuildingIndicator": "string",
      "id": "string",
      "lacsStatusIndicator": "string",
      "language": "string",
      "lastLine": "string",
      "line1": "string",
      "line2": "string",
      "municipalityCityStateKey": "string",
      "plus4Code": "string",
      "preferredCity": "string",
      "preferredLastLineCityStateKey": "string",
      "primaryNumber": "string",
      "recordTypeCode": "string",
      "secondaryNumber": "string",
      "state": "string",
      "stateAbbreviation": "string",
      "streetName": "Ava Chen",
      "streetPostDirectionalAbbreviation": "string",
      "streetPreDirectionalAbbreviation": "string",
      "streetSuffixAbbreviation": "string",
      "updateKeyNumber": "string",
      "urbanizationCityStateKey": "string",
      "zipClassificationCode": "string",
      "zipCode": "string",
      "zipPlus4Code": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addressSecondaryAbbreviation` | string |  |
| `baseAlternateCode` | string |  |
| `buildingOrFirmName` | string |  |
| `carrierRouteId` | string |  |
| `carrierRouteRateSortation` | string |  |
| `city` | string |  |
| `cityAbbreviation` | string |  |
| `cityStateMailingNameIndicator` | string |  |
| `cityStateNameFacilityCode` | string |  |
| `congressionalDistrictNumber` | number |  |
| `country` | string |  |
| `countryIso` | string |  |
| `countryIso2` | string |  |
| `county` | string |  |
| `countyNumber` | number |  |
| `dataset` | string |  |
| `financeNumber` | number |  |
| `governmentBuildingIndicator` | string |  |
| `id` | string |  |
| `lacsStatusIndicator` | string |  |
| `language` | string |  |
| `lastLine` | string |  |
| `line1` | string |  |
| `line2` | string |  |
| `municipalityCityStateKey` | string |  |
| `plus4Code` | string |  |
| `preferredCity` | string |  |
| `preferredLastLineCityStateKey` | string |  |
| `primaryNumber` | string |  |
| `recordTypeCode` | string |  |
| `secondaryNumber` | string |  |
| `state` | string |  |
| `stateAbbreviation` | string |  |
| `streetName` | string |  |
| `streetPostDirectionalAbbreviation` | string |  |
| `streetPreDirectionalAbbreviation` | string |  |
| `streetSuffixAbbreviation` | string |  |
| `updateKeyNumber` | string |  |
| `urbanizationCityStateKey` | string |  |
| `zipClassificationCode` | string |  |
| `zipCode` | string |  |
| `zipPlus4Code` | string |  |

## Native endpoint

Through the native Ideal Postcodes API, this operation is `GET /autocomplete/addresses/:address/usa` (base URL `https://api.ideal-postcodes.co.uk/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-address.md) for the provider-specific parameters and requirements.

