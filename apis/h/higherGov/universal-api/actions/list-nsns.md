# HigherGov: List NSNs

Retrieves national stock numbers from HigherGov.

```
POST https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-nsns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HigherGov `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-nsns/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-nsns/run', {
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
| `cageCode` | string | no | Supplier CAGE |
| `nsn` | string | no | National Stock Number |
| `partNumber` | string | no | Part number |

## Response

```json
{
  "success": true,
  "data": [
    {
      "awards": "string",
      "fsc": "string",
      "niin": "string",
      "nomenclature": "string",
      "nsn": "string",
      "opp_count": 1,
      "part_numbers": "string",
      "suppliers": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `awards` | string |  |
| `fsc` | string |  |
| `niin` | string |  |
| `nomenclature` | string |  |
| `nsn` | string |  |
| `opp_count` | number |  |
| `part_numbers` | string |  |
| `suppliers` | string |  |

## Native endpoint

Through the native HigherGov API, this operation is `GET /api-external/nsn/` (base URL `https://www.highergov.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-nsns.md) for the provider-specific parameters and requirements.

