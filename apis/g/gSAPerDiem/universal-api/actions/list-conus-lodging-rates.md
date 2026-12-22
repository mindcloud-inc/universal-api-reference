# GSA Per Diem: List CONUS Lodging Rates

Retrieves CONUS lodging rates from GSA Per Diem.

```
POST https://connect.mindcloud.co/v2/universal/apps/gSAPerDiem/actions/list-conus-lodging-rates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GSA Per Diem `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gSAPerDiem/actions/list-conus-lodging-rates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "year": "2026"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gSAPerDiem/actions/list-conus-lodging-rates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "year": "2026"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `year` | string | yes | Fiscal year of travel. GSA documents up to three years available. Example: `2026`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Apr": "string",
      "Aug": "string",
      "City": "string",
      "County": "string",
      "Dec": "string",
      "DID": "string",
      "Feb": "string",
      "Jan": "string",
      "Jul": "string",
      "Jun": "string",
      "Mar": "string",
      "May": "string",
      "Meals": "string",
      "Nov": "string",
      "Oct": "string",
      "Sep": "string",
      "State": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Apr` | string | April lodging rate per day. |
| `Aug` | string | August lodging rate per day. |
| `City` | string | Destination city or Standard Rate. |
| `County` | string | Destination county or counties. |
| `Dec` | string | December lodging rate per day. |
| `DID` | string | Destination ID for the city/state pair. |
| `Feb` | string | February lodging rate per day. |
| `Jan` | string | January lodging rate per day. |
| `Jul` | string | July lodging rate per day. |
| `Jun` | string | June lodging rate per day. |
| `Mar` | string | March lodging rate per day. |
| `May` | string | May lodging rate per day. |
| `Meals` | string | Meal rate per day. |
| `Nov` | string | November lodging rate per day. |
| `Oct` | string | October lodging rate per day. |
| `Sep` | string | September lodging rate per day. |
| `State` | string | Destination state. |

## Native endpoint

Through the native GSA Per Diem API, this operation is `GET /rates/conus/lodging/:year` (base URL `https://api.gsa.gov/travel/perdiem/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-conus-lodging-rates.md) for the provider-specific parameters and requirements.

