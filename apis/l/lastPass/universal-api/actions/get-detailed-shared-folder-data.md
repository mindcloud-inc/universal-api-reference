# LastPass: Get Detailed Shared Folder Data

Retrieves detailed shared folder data from LastPass.

```
POST https://connect.mindcloud.co/v2/universal/apps/lastPass/actions/get-detailed-shared-folder-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LastPass `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lastPass/actions/get-detailed-shared-folder-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lastPass/actions/get-detailed-shared-folder-data/run', {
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
      "give": true,
      "groups": [
        {}
      ],
      "id": "string",
      "name": "Ava Chen",
      "readonly": true,
      "sites": [
        {}
      ],
      "users": [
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
| `give` | boolean |  |
| `groups` | array<object> |  |
| `id` | string |  |
| `name` | string |  |
| `readonly` | boolean |  |
| `sites` | array<object> |  |
| `users` | array<object> |  |

## Native endpoint

Through the native LastPass API, this operation is `POST /enterpriseapi.php` (base URL `https://lastpass.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-detailed-shared-folder-data.md) for the provider-specific parameters and requirements.

