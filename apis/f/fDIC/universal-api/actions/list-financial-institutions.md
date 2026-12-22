# FDIC: List Financial Institutions

Retrieves financial institutions from FDIC.

```
POST https://connect.mindcloud.co/v2/universal/apps/fDIC/actions/list-financial-institutions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FDIC `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fDIC/actions/list-financial-institutions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fDIC/actions/list-financial-institutions/run', {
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
| `filters` | string | no | Elastic Search query string filter, for example STALP:IA AND ACTIVE:1. |
| `search` | string | no | Flexible text search against institution names, for example NAME:Island. |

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
      "ACTIVE": 1,
      "ASSET": 1,
      "CERT": 1,
      "CITY": "string",
      "DATEUPDT": "string",
      "DEP": 1,
      "NAME": "Ava Chen",
      "OFFICES": 1,
      "STALP": "string",
      "STNAME": "Ava Chen",
      "WEBADDR": "string",
      "ZIP": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ACTIVE` | number | FDIC active institution flag. |
| `ASSET` | number | Total assets. |
| `CERT` | number | FDIC certificate number. |
| `CITY` | string | Institution city. |
| `DATEUPDT` | string | Last updated date. |
| `DEP` | number | Total deposits. |
| `NAME` | string | Institution name. |
| `OFFICES` | number | Office count. |
| `STALP` | string | State abbreviation. |
| `STNAME` | string | State name. |
| `WEBADDR` | string | Institution website address. |
| `ZIP` | string | ZIP code. |

## Native endpoint

Through the native FDIC API, this operation is `GET /institutions` (base URL `https://api.fdic.gov/banks`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-financial-institutions.md) for the provider-specific parameters and requirements.

