# Memento Database: List Libraries

Retrieves all libraries from Memento Database.

```
POST https://connect.mindcloud.co/v2/universal/apps/mementoDatabase/actions/list-libraries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Memento Database `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mementoDatabase/actions/list-libraries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mementoDatabase/actions/list-libraries/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "libraries": [
        {}
      ],
      "nextPageToken": "string",
      "revision": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `libraries` | array<object> |  |
| `nextPageToken` | string |  |
| `revision` | number |  |

## Native endpoint

Through the native Memento Database API, this operation is `GET /libraries` (base URL `https://api.mementodatabase.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-libraries.md) for the provider-specific parameters and requirements.

