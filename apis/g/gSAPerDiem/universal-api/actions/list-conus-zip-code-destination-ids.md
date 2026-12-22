# GSA Per Diem: List CONUS ZIP Code Destination IDs

Retrieves CONUS ZIP code destination IDs from GSA Per Diem.

```
POST https://connect.mindcloud.co/v2/universal/apps/gSAPerDiem/actions/list-conus-zip-code-destination-ids/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GSA Per Diem `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gSAPerDiem/actions/list-conus-zip-code-destination-ids/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gSAPerDiem/actions/list-conus-zip-code-destination-ids/run', {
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
      "DID": "string",
      "ST": "string",
      "Zip": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `DID` | string | Destination ID for the ZIP/state pair. |
| `ST` | string | State abbreviation associated with the destination ID. |
| `Zip` | string | ZIP code associated with the destination ID. |

## Native endpoint

Through the native GSA Per Diem API, this operation is `GET /rates/conus/zipcodes/:year` (base URL `https://api.gsa.gov/travel/perdiem/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-conus-zip-code-destination-ids.md) for the provider-specific parameters and requirements.

