# HigherGov: List Agencies

Retrieves agencies from HigherGov.

```
POST https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-agencies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HigherGov `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-agencies/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-agencies/run', {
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
| `agencyKey` | string | no | HigherGov Agency key |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agency_abbreviation": "string",
      "agency_key": 1,
      "agency_name": "Ava Chen",
      "agency_type": "string",
      "defense_flag": true,
      "path": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agency_abbreviation` | string | Agency abbreviation |
| `agency_key` | number | HigherGov Agency key |
| `agency_name` | string | Agency name |
| `agency_type` | string | Agency type |
| `defense_flag` | boolean | Whether the agency is defense-related |
| `path` | string | HigherGov path |

## Native endpoint

Through the native HigherGov API, this operation is `GET /api-external/agency/` (base URL `https://www.highergov.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-agencies.md) for the provider-specific parameters and requirements.

