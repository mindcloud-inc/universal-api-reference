# WeBeHome: Get Measurement Data



```
POST https://connect.mindcloud.co/v2/universal/apps/weBeHome/actions/get-measurement-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WeBeHome `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weBeHome/actions/get-measurement-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "BaseUnitID": "18993",
    "FromDT": "2026-04-09"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weBeHome/actions/get-measurement-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "BaseUnitID": "18993",
      "FromDT": "2026-04-09"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `SubUnitID` | string | no | One ID, a comma-separated list of IDs, or empty. |
| `BaseUnitID` | string | yes | Base unit ID. Default: `18993`. |
| `FromDT` | string | yes | Start date in yyyy-mm-dd. Empty means the last 7 days. Default: `2026-04-09`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "BUID": 1,
      "DID": 1,
      "DT": "string",
      "SUID": 1,
      "VAL": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `BUID` | number |  |
| `DID` | number |  |
| `DT` | string |  |
| `SUID` | number |  |
| `VAL` | number |  |

## Native endpoint

Through the native WeBeHome API, this operation is `GET WebAPI.aspx` (base URL `https://webehome.com/API`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-measurement-data.md) for the provider-specific parameters and requirements.

