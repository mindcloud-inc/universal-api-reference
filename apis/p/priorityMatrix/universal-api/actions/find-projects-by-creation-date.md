# Priority Matrix: Find Projects By Creation Date

Finds Priority Matrix projects by creation date.

```
POST https://connect.mindcloud.co/v2/universal/apps/priorityMatrix/actions/find-projects-by-creation-date/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Priority Matrix `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/priorityMatrix/actions/find-projects-by-creation-date/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "creationDateGt": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/priorityMatrix/actions/find-projects-by-creation-date/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "creationDateGt": 1
    },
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
| `creationDateGt` | number | yes | Creation date lower bound as epoch seconds. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creationDate": 1,
      "idd": 1,
      "name": "Ava Chen",
      "resource_uri": "string",
      "state": 1,
      "webLink": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creationDate` | number |  |
| `idd` | number |  |
| `name` | string |  |
| `resource_uri` | string |  |
| `state` | number |  |
| `webLink` | string |  |

## Native endpoint

Through the native Priority Matrix API, this operation is `GET /api/v1/project/` (base URL `https://sync.appfluence.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/find-projects-by-creation-date.md) for the provider-specific parameters and requirements.

