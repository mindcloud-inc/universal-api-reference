# GenderAPI.io: Get Remaining Credits

Retrieves remaining API credits from GenderAPI.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/genderAPIio/actions/get-remaining-credits/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GenderAPI.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/genderAPIio/actions/get-remaining-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/genderAPIio/actions/get-remaining-credits/run', {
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
      "expiresAt": 1,
      "remaining": 1,
      "status": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `expiresAt` | number | Unix timestamp for the current credit package expiration. |
| `remaining` | number | The number of API credits remaining. |
| `status` | boolean | Whether the quota request was successful. |

## Native endpoint

Through the native GenderAPI.io API, this operation is `GET /api/remaining` (base URL `https://api.genderapi.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-remaining-credits.md) for the provider-specific parameters and requirements.

