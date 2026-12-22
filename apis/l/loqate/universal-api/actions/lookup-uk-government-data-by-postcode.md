# Loqate: Lookup UK Government Data By Postcode

Retrieves UK government data from Loqate by postcode.

```
POST https://connect.mindcloud.co/v2/universal/apps/loqate/actions/lookup-uk-government-data-by-postcode/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Loqate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loqate/actions/lookup-uk-government-data-by-postcode/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "postcode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loqate/actions/lookup-uk-government-data-by-postcode/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "postcode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `postcode` | string | yes | The postcode to search with. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cCGAreaCode": "string",
      "cCGAreaName": "Ava Chen",
      "cCGCode": "string",
      "cCGName": "Ava Chen",
      "cCGRegionCode": "string",
      "cCGRegionName": "Ava Chen",
      "countryCode": "string",
      "countryName": "Ava Chen",
      "countyCode": "string",
      "countyName": "Ava Chen",
      "districtCode": "string",
      "districtName": "Ava Chen",
      "easting": 1,
      "governmentOfficeCode": "string",
      "governmentOfficeName": "Ava Chen",
      "latitude": 1,
      "leaCode": "string",
      "leaName": "Ava Chen",
      "longitude": 1,
      "lSOACode": "string",
      "lSOAName": "Ava Chen",
      "mSOACode": "string",
      "mSOAName": "Ava Chen",
      "newCountryCode": "string",
      "newCountyCode": "string",
      "newDistrictCode": "string",
      "newNhsPctCode": "string",
      "newNhsShaCode": "string",
      "newWardCode": "string",
      "nhsPctCode": "string",
      "nhsPctName": "Ava Chen",
      "nhsShaCode": "string",
      "nhsShaName": "Ava Chen",
      "northing": 1,
      "osGrid": "string",
      "wardCode": "string",
      "wardName": "Ava Chen",
      "westminsterConstituencyCode": "string",
      "westminsterConstituencyCode2010": "string",
      "westminsterConstituencyName": "Ava Chen",
      "westminsterConstituencyName2010": "Ava Chen",
      "westminsterMP": "string",
      "westminsterParty": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cCGAreaCode` | string |  |
| `cCGAreaName` | string |  |
| `cCGCode` | string |  |
| `cCGName` | string |  |
| `cCGRegionCode` | string |  |
| `cCGRegionName` | string |  |
| `countryCode` | string |  |
| `countryName` | string |  |
| `countyCode` | string |  |
| `countyName` | string |  |
| `districtCode` | string |  |
| `districtName` | string |  |
| `easting` | number |  |
| `governmentOfficeCode` | string |  |
| `governmentOfficeName` | string |  |
| `latitude` | number |  |
| `leaCode` | string |  |
| `leaName` | string |  |
| `longitude` | number |  |
| `lSOACode` | string |  |
| `lSOAName` | string |  |
| `mSOACode` | string |  |
| `mSOAName` | string |  |
| `newCountryCode` | string |  |
| `newCountyCode` | string |  |
| `newDistrictCode` | string |  |
| `newNhsPctCode` | string |  |
| `newNhsShaCode` | string |  |
| `newWardCode` | string |  |
| `nhsPctCode` | string |  |
| `nhsPctName` | string |  |
| `nhsShaCode` | string |  |
| `nhsShaName` | string |  |
| `northing` | number |  |
| `osGrid` | string |  |
| `wardCode` | string |  |
| `wardName` | string |  |
| `westminsterConstituencyCode` | string |  |
| `westminsterConstituencyCode2010` | string |  |
| `westminsterConstituencyName` | string |  |
| `westminsterConstituencyName2010` | string |  |
| `westminsterMP` | string |  |
| `westminsterParty` | string |  |

## Native endpoint

Through the native Loqate API, this operation is `GET /GovernmentData/Postzon/RetrieveByPostcode/v1.50/json6.ws` (base URL `https://api.addressy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-uk-government-data-by-postcode.md) for the provider-specific parameters and requirements.

