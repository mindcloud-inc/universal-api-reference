# Currents: Search Spec Files



```
POST https://connect.mindcloud.co/v2/universal/apps/currents/actions/search-spec-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Currents `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/currents/actions/search-spec-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dateEnd": "string",
    "dateStart": "string",
    "projectId": "string",
    "specNameFilter": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/currents/actions/search-spec-files/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dateEnd": "string",
      "dateStart": "string",
      "projectId": "string",
      "specNameFilter": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dateEnd` | string | yes |  |
| `dateStart` | string | yes |  |
| `projectId` | string | yes |  |
| `specNameFilter` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "list": [
          {}
        ],
        "nextPage": true,
        "total": 1
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.list` | array<object> |  |
| `data.nextPage` | boolean |  |
| `data.total` | number |  |
| `status` | string |  |

## Native endpoint

Through the native Currents API, this operation is `GET /spec-files/:projectId` (base URL `https://api.currents.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-spec-files.md) for the provider-specific parameters and requirements.

