# Verificaremails: Get Email Credits

Retrieves available email verification credits from Verificaremails.

```
POST https://connect.mindcloud.co/v2/universal/apps/verificaremails/actions/get-email-credits/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Verificaremails `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verificaremails/actions/get-email-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/verificaremails/actions/get-email-credits/run', {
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
      "credits": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `credits` | string | Available credits for the email verification service. |

## Native endpoint

Through the native Verificaremails API, this operation is `GET /email/credits` (base URL `https://dashboard.verificaremails.com/myapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-email-credits.md) for the provider-specific parameters and requirements.

