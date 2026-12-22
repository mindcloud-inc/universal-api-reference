# Zillow Econ: Get region metadata

Retrieves region metadata from Zillow Econ.

```
POST https://connect.mindcloud.co/v2/universal/apps/zillowEcon/actions/get-region-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zillow Econ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zillowEcon/actions/get-region-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "stateCodeFIPS": "48"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zillowEcon/actions/get-region-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "stateCodeFIPS": "48"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `stateCodeFIPS` | string | yes | Two-digit state FIPS code for the region metadata lookup. Default: `48`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "municipalCodeFIPS": "string",
      "region": "string",
      "regionCity": "string",
      "regionCounty": "string",
      "regionID": 1,
      "regionMetro": "string",
      "regionState": "string",
      "stateCodeFIPS": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `municipalCodeFIPS` | string | Three-digit FIPS municipal code. |
| `region` | string | Region name. |
| `regionCity` | string | City containing the region. |
| `regionCounty` | string | County containing the region. |
| `regionID` | number | Primary identifier for the region. |
| `regionMetro` | string | Metro area containing the region. |
| `regionState` | string | State abbreviation containing the region. |
| `stateCodeFIPS` | string | Two-digit FIPS state code. |

## Native endpoint

Through the native Zillow Econ API, this operation is `GET /zgecon/region` (base URL `https://api.bridgedataoutput.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-region-metadata.md) for the provider-specific parameters and requirements.

