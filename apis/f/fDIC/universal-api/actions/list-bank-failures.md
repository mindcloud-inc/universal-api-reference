# FDIC: List Bank Failures

Retrieves failed bank records from FDIC.

```
POST https://connect.mindcloud.co/v2/universal/apps/fDIC/actions/list-bank-failures/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FDIC `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fDIC/actions/list-bank-failures/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fDIC/actions/list-bank-failures/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filters` | string | no | Elastic Search query string filter for bank failure records, for example FAILYR:2023. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fields` | string | no | Comma-delimited uppercase FDIC fields to include in the response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CERT": 1,
      "CITY": "string",
      "COST": 1,
      "FAILDATE": "string",
      "FAILYR": "string",
      "ID": "string",
      "NAME": "Ava Chen",
      "PSTALP": "string",
      "QBFASSET": 1,
      "QBFDEP": 1,
      "RESTYPE": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CERT` | number |  |
| `CITY` | string |  |
| `COST` | number |  |
| `FAILDATE` | string |  |
| `FAILYR` | string |  |
| `ID` | string |  |
| `NAME` | string |  |
| `PSTALP` | string |  |
| `QBFASSET` | number |  |
| `QBFDEP` | number |  |
| `RESTYPE` | string |  |

## Native endpoint

Through the native FDIC API, this operation is `GET /failures` (base URL `https://api.fdic.gov/banks`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-bank-failures.md) for the provider-specific parameters and requirements.

