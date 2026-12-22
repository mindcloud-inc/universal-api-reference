# Excuser: Fetch Random Excuse



```
POST https://connect.mindcloud.co/v2/universal/apps/excuser/actions/fetch-random-excuse/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Excuser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/excuser/actions/fetch-random-excuse/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/excuser/actions/fetch-random-excuse/run', {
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
      "": [
        {
          "category": "string",
          "excuse": "string",
          "id": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `[]` | array<object> | Excuse records. |
| `[].category` | string | Excuse category. |
| `[].excuse` | string | Excuse text. |
| `[].id` | number | Excuse identifier. |

## Native endpoint

Through the native Excuser API, this operation is `GET /v1/excuse` (base URL `https://excuser-three.vercel.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-random-excuse.md) for the provider-specific parameters and requirements.

