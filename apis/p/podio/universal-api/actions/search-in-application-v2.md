# Podio: Search in Application v2

Finds results in a Podio application.

```
POST https://connect.mindcloud.co/v2/universal/apps/podio/actions/search-in-application-v2/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Podio `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/podio/actions/search-in-application-v2/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "12345"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/podio/actions/search-in-application-v2/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "12345"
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
| `appId` | string | yes | The ID of the application to search. Example: `12345`. |
| `query` | string | no | The text to search for. Example: `project kickoff`. |
| `refType` | list<string> | no | Restrict the search to a specific object type. One of: `app`, `conversation`, `file`, `item`, `profile`, `status`, `task`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `counts` | boolean | no | Return counts for each result type. |
| `highlights` | boolean | no | Return highlighted matches for each result. |
| `searchFields[]` | array<string> | no | The list of fields to search in. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "counts": {},
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `counts` | object |  |
| `results` | array<object> |  |

## Native endpoint

Through the native Podio API, this operation is `GET /search/app/:app_id/v2` (base URL `https://api.podio.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-in-application-v2.md) for the provider-specific parameters and requirements.

