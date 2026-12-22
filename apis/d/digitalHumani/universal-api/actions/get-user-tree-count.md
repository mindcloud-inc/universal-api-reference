# Digital Humani: Get User Tree Count

Retrieves a user's tree count from Digital Humani.

```
POST https://connect.mindcloud.co/v2/universal/apps/digitalHumani/actions/get-user-tree-count/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Digital Humani `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digitalHumani/actions/get-user-tree-count/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "user": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digitalHumani/actions/get-user-tree-count/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "user": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `user` | string | yes | The user whose tree count you want to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "enterpriseId": "string",
      "user": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `enterpriseId` | string |  |
| `user` | string |  |

## Native endpoint

Through the native Digital Humani API, this operation is `GET /tree` (base URL `https://api.digitalhumani.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-tree-count.md) for the provider-specific parameters and requirements.

