# Seafile: Get Default Library

Retrieves the default library from Seafile.

```
POST https://connect.mindcloud.co/v2/universal/apps/seafile/actions/get-default-library/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seafile `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seafile/actions/get-default-library/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seafile/actions/get-default-library/run', {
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
      "exists": true,
      "repo_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `exists` | boolean |  |
| `repo_id` | string |  |

## Native endpoint

Through the native Seafile API, this operation is `GET https://plus.seafile.com/api2/default-repo/` (base URL `https://plus.seafile.com/api2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-default-library.md) for the provider-specific parameters and requirements.

