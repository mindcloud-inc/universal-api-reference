# AppWright: Search SQL

Retrieves AppWright data with a SQL select query.

```
POST https://connect.mindcloud.co/v2/universal/apps/appWright/actions/search-sql/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AppWright `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appWright/actions/search-sql/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "SQL": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appWright/actions/search-sql/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "SQL": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `SQL` | string | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native AppWright API returns.

## Native endpoint

Through the native AppWright API, this operation is `POST awAPI/awAPI.asp` (base URL `https://{{credentials.clientId}}.AppWright.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-sql.md) for the provider-specific parameters and requirements.

