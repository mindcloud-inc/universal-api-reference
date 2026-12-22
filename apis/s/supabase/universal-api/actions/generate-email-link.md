# Supabase: Generate Email Link

Generates a Supabase Auth email action link.

```
POST https://connect.mindcloud.co/v2/universal/apps/supabase/actions/generate-email-link/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Supabase `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/supabase/actions/generate-email-link/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/supabase/actions/generate-email-link/run', {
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
      "actionLink": "https://example.com",
      "emailOtp": "ava@example.com",
      "hashedToken": "string",
      "redirectTo": "string",
      "verificationType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actionLink` | string |  |
| `emailOtp` | string |  |
| `hashedToken` | string |  |
| `redirectTo` | string |  |
| `verificationType` | string |  |

## Native endpoint

Through the native Supabase API, this operation is `POST /auth/v1/admin/generate_link` (base URL `{{credentials.projectUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-email-link.md) for the provider-specific parameters and requirements.

