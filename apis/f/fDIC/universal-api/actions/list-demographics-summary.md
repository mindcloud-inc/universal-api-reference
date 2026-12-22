# FDIC: List Demographics Summary

Retrieves demographic banking data from FDIC.

```
POST https://connect.mindcloud.co/v2/universal/apps/fDIC/actions/list-demographics-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FDIC `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fDIC/actions/list-demographics-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fDIC/actions/list-demographics-summary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filters` | string | no | Elastic Search query string filter for demographics records. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CBSANAME": "Ava Chen",
      "CERT": 1,
      "DIVISION": 1,
      "ID": "string",
      "OFFNDOM": 1,
      "OFFSTATE": 1,
      "OFFTOT": 1,
      "REPDTE": "string",
      "SIMS_LAT": 1,
      "SIMS_LONG": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CBSANAME` | string |  |
| `CERT` | number |  |
| `DIVISION` | number |  |
| `ID` | string |  |
| `OFFNDOM` | number |  |
| `OFFSTATE` | number |  |
| `OFFTOT` | number |  |
| `REPDTE` | string |  |
| `SIMS_LAT` | number |  |
| `SIMS_LONG` | number |  |

## Native endpoint

Through the native FDIC API, this operation is `GET /demographics` (base URL `https://api.fdic.gov/banks`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-demographics-summary.md) for the provider-specific parameters and requirements.

