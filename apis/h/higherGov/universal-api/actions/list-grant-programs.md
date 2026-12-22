# HigherGov: List Grant Programs

Retrieves grant programs from HigherGov.

```
POST https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-grant-programs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HigherGov `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-grant-programs/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-grant-programs/run', {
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
| `cfdaProgramNumber` | string | no | CFDA program number for the grant program |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "cfda_objective": "string",
      "cfda_program_number": "string",
      "date_modified": "string",
      "path": "string",
      "popular_program_title": "string",
      "primary_agency": {},
      "program_title": "string",
      "type_of_assistance": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `cfda_objective` | string |  |
| `cfda_program_number` | string |  |
| `date_modified` | string |  |
| `path` | string |  |
| `popular_program_title` | string |  |
| `primary_agency` | object |  |
| `program_title` | string |  |
| `type_of_assistance` | string |  |

## Native endpoint

Through the native HigherGov API, this operation is `GET /api-external/grant-program/` (base URL `https://www.highergov.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-grant-programs.md) for the provider-specific parameters and requirements.

